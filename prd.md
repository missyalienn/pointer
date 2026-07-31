# Pointer — Design Doc / PRD (v1)
**Owner:** Chip (Benchdog)
**Status:** Draft for Claude Code handoff
**Working name:** Pointer

---

## 1. Problem & Goals

Build a source-agnostic pipeline that:
1. Ingests content from multiple platforms (public forums + delegated-auth marketplaces)
2. Scores each item for buying/hiring intent against a configurable ICP
3. Drafts a candidate response
4. Routes drafts through human-in-the-loop review before anything is posted

**Dual purpose:**
- Production use: source qualified leads across multiple platforms for a configurable ICP
- Portfolio artifact: demonstrable agentic pipeline (LangGraph + HITL) for Benchdog's case study
- Long-term optionality: architecture should not block a future multi-tenant SaaS version

**Explicit non-goals for v1:**
- No auto-posting, no auto-DMing, no vote manipulation, no fake/aged accounts
- No multi-tenant auth/billing (single-user, personal instance)
- No LinkedIn, X, Nextdoor, or Google Business — excluded per ToS/API policy review (see Appendix A)

---

## 2. Architecture Overview

```
┌─────────────┐     ┌──────────────┐     ┌───────────┐     ┌────────────────┐
│   Sources   │ --> │ Intent Scorer│ --> │  Drafter  │ --> │  HITL Review   │
│ (adapters)  │     │  (LLM node)  │     │ (LLM node)│     │  Queue (human) │
└─────────────┘     └──────────────┘     └───────────┘     └────────────────┘
      │
      v
  NormalizedPost (shared schema, all sources map to this)
```

Built as a LangGraph graph. Each source adapter is independent; the scorer, drafter,
and review nodes are source-agnostic and operate only on `NormalizedPost` objects.

---

## 3. Core Data Model

```python
from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum
from typing import Optional


class AuthModel(str, Enum):
    CLIENT_CREDENTIALS = "client_credentials"  # app-level key, e.g. Reddit, HN
    DELEGATED_OAUTH = "delegated_oauth"        # 3-legged OAuth, e.g. Upwork


class IntentLabel(str, Enum):
    NOISE = "noise"
    PAIN_POINT = "pain_point"
    BUYING_SIGNAL = "buying_signal"
    JOB_MATCH = "job_match"  # Upwork-specific label


@dataclass
class NormalizedPost:
    id: str                     # source-native ID, prefixed e.g. "reddit:abc123"
    platform: str                # "reddit" | "hackernews" | "upwork"
    author: str
    text: str                    # title + body concatenated, or job description
    url: str
    created_at: datetime
    engagement_signals: dict     # e.g. {"upvotes": 12, "comments": 4} or {"budget": "$500"}
    raw_metadata: dict = field(default_factory=dict)  # source-specific extras, untouched


@dataclass
class IntentProfile:
    """Configurable per-campaign targeting — this is what makes scoring
    multi-vertical instead of hardcoded to Benchdog's ICP."""
    name: str                    # e.g. "benchdog_icp" or "upwork_marketplace_prefs"
    description: str             # free-text ICP / what counts as a match
    keywords: list[str]
    disqualifiers: list[str]     # patterns that should suppress a match
    subreddits_or_scopes: list[str] = field(default_factory=list)


@dataclass
class ScoredPost:
    post: NormalizedPost
    label: IntentLabel
    confidence: float
    rationale: str               # short LLM-generated justification, for review UI


@dataclass
class DraftReply:
    scored_post: ScoredPost
    draft_text: str
    status: str = "pending_review"  # pending_review | approved | rejected | edited
```

---

## 4. Source Interface

```python
from abc import ABC, abstractmethod


class Source(ABC):
    """Every adapter implements this. The rest of the pipeline never
    imports a platform-specific type — everything downstream consumes
    NormalizedPost only."""

    platform_name: str
    auth_model: AuthModel

    @abstractmethod
    def fetch(self, profile: IntentProfile, since: Optional[datetime] = None) -> list[NormalizedPost]:
        """Pull new content matching the given IntentProfile's keywords/scopes."""
        ...

    @abstractmethod
    def authenticate(self) -> None:
        """No-op for client_credentials after initial setup.
        For delegated_oauth, handles token refresh."""
        ...
```

### 4.1 Reddit adapter (client_credentials)

```python
class RedditSource(Source):
    platform_name = "reddit"
    auth_model = AuthModel.CLIENT_CREDENTIALS

    def __init__(self, client_id: str, client_secret: str, user_agent: str):
        ...  # PRAW client init

    def fetch(self, profile, since=None) -> list[NormalizedPost]:
        # search profile.subreddits_or_scopes for profile.keywords
        # map submissions -> NormalizedPost
        ...
```

### 4.2 Hacker News adapter (client_credentials, no auth needed)

```python
class HackerNewsSource(Source):
    platform_name = "hackernews"
    auth_model = AuthModel.CLIENT_CREDENTIALS

    def fetch(self, profile, since=None) -> list[NormalizedPost]:
        # query Algolia HN Search API (https://hn.algolia.com/api)
        # no auth required; filter by profile.keywords
        ...

    def authenticate(self) -> None:
        pass  # no auth needed
```

### 4.3 Upwork adapter (delegated_oauth)

```python
class UpworkSource(Source):
    platform_name = "upwork"
    auth_model = AuthModel.DELEGATED_OAUTH

    def __init__(self, oauth_token_store):
        self.token_store = oauth_token_store  # handles refresh_token lifecycle

    def authenticate(self) -> None:
        # refresh access_token if expired, via token_store
        ...

    def fetch(self, profile, since=None) -> list[NormalizedPost]:
        # GraphQL query against api.upwork.com/graphql
        # listing search scoped to the authenticated account's marketplace view
        ...
```

---

## 5. LangGraph Node Sketch

```python
from langgraph.graph import StateGraph
from langgraph.types import interrupt


class PipelineState(TypedDict):
    profile: IntentProfile
    raw_posts: list[NormalizedPost]
    scored_posts: list[ScoredPost]
    drafts: list[DraftReply]
    approved: list[DraftReply]


def ingest_node(state: PipelineState) -> PipelineState:
    sources: list[Source] = [RedditSource(...), HackerNewsSource(...), UpworkSource(...)]
    posts = []
    for source in sources:
        source.authenticate()
        posts.extend(source.fetch(state["profile"]))
    return {**state, "raw_posts": posts}


def score_node(state: PipelineState) -> PipelineState:
    # one LLM call per post (or batched), using state["profile"].description
    # to determine IntentLabel + confidence + rationale
    ...


def draft_node(state: PipelineState) -> PipelineState:
    # for posts labeled pain_point / buying_signal / job_match above threshold,
    # generate a candidate reply
    ...


def review_node(state: PipelineState) -> PipelineState:
    # interrupt() here — human reviews state["drafts"], approves/edits/rejects
    decision = interrupt({"drafts": state["drafts"]})
    return {**state, "approved": decision["approved"]}


graph = StateGraph(PipelineState)
graph.add_node("ingest", ingest_node)
graph.add_node("score", score_node)
graph.add_node("draft", draft_node)
graph.add_node("review", review_node)
graph.add_edge("ingest", "score")
graph.add_edge("score", "draft")
graph.add_edge("draft", "review")
```

Posting itself is manual/out-of-graph: an approved `DraftReply` is posted by the
operator from their own real, authenticated account. No `post_node` in v1.

---

## 6. V1 Scope (build order)

1. `NormalizedPost` / `IntentProfile` / `ScoredPost` / `DraftReply` schemas
2. `RedditSource` adapter + test against one real subreddit
3. `HackerNewsSource` adapter (fastest — no auth) — **prove source-agnosticism early**
4. `score_node` — single IntentProfile hardcoded to Benchdog ICP first
5. `draft_node`
6. `review_node` with `interrupt()` — reuse pattern from support-agent repo
7. `UpworkSource` adapter (delegated_oauth) — second IntentProfile (marketplace listing matching)
8. Simple CLI or notebook-based review UI (no web UI needed for v1)

## 7. Explicitly deferred (v2+)

- Multi-tenant support (per-customer IntentProfile storage, billing)
- Additional sources: Google Places (firmographic search), Quora, Nextdoor (if/when a
  compliant use case exists), niche forums
- Web-based review dashboard
- Auto-posting (never, without re-evaluating ToS/ethics explicitly)

---

## Appendix A: Sources evaluated and excluded

| Source | Status | Reason |
|---|---|---|
| Nextdoor Search API | Excluded | Explicitly disallows lead-generation use case in application terms |
| Google Business Profile API | Excluded | Manages owned listings only; not a cross-business search API; Q&A API shut down Nov 2025 |
| LinkedIn | Excluded | ToS hostile to automation/scraping; ToS risk too high for a compliance-first product |
| Thumbtack API | Not applicable | Lead-distribution API for existing "Supply Partners" (CRMs), not a content-search source |