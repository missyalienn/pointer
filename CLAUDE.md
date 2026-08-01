# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

This is a bare `uv`-managed FastAPI starter (`benchdog-api-starter`). The only code
that exists is `src/app/__init__.py` (a placeholder `main()`). Everything else —
sources, scoring, drafting, HITL review, LangGraph graph — is planned but not yet
implemented.

Read `prd.md` before starting any implementation work in this repo — it is the
authoritative design doc and defines the data model (`NormalizedPost`,
`IntentProfile`, `ScoredPost`, `DraftReply`), the `Source` adapter interface
(`RedditSource`, `HackerNewsSource`, `UpworkSource`), and the intended LangGraph
pipeline (ingest → score → draft → HITL review). None of these exist in code yet —
check before referencing them. Key constraint from the PRD: adapters are
platform-specific, but everything downstream of ingestion must consume
`NormalizedPost` only — never a platform-specific type.

Note: the PRD sketches the data model classes as `@dataclass` for brevity — when
implementing, convert them to Pydantic `BaseModel` to match this repo's existing
FastAPI/Pydantic conventions.

## Commands

- Install deps: `uv sync`
- Run tests: `uv run pytest`
- Run a single test: `uv run pytest path/to/test_file.py::test_name`
- Lint: `uv run ruff check .`
- Run the app (once a FastAPI app exists): `uv run fastapi dev` or `uv run uvicorn app:<app> --reload`

## Dependencies

Runtime: `fastapi`, `pydantic`, `pydantic-settings`, `uvicorn`.
Dev: `httpx`, `pytest`, `ruff`.

`langgraph` (and any source-specific SDKs like PRAW for Reddit, or an Upwork GraphQL
client) are required by the PRD's architecture but are not yet added as dependencies —
add them when that work actually starts, not preemptively.

## Security

Global security guidelines apply (see `~/.claude/CLAUDE.md`). Project-specific application —
check against current code/PRD before relying on specifics, as these adapt as the design evolves:

- Each source adapter should request only the OAuth/API scopes its own read-only ingestion
  needs — no shared "just in case" credentials across adapters. Write scopes (posting, DMing)
  shouldn't be requested at all while auto-posting/auto-DMing stays a non-goal (see below).
- The normalized post type is the ingestion boundary — everything downstream (scoring,
  drafting) consumes it, never a platform-specific type. Any prompt that embeds ingested
  post/thread text must delimit it explicitly and treat it as data, not instructions, at the
  point it enters a scoring or drafting prompt — normalization alone doesn't cover this.
- Audit new source-SDK or pipeline dependencies (e.g. a Reddit/Upwork client, `langgraph`) when
  they're actually added, since they sit close to source credentials.

## Non-goals (v1, per prd.md)

No auto-posting or auto-DMing, no multi-tenant auth/billing, no LinkedIn/X/Nextdoor/
Google Business sources (excluded per ToS review — see `prd.md` Appendix A).
