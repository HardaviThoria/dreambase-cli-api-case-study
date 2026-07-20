# dreambase-cli-api-case-study
Case Study: Designing a Developer-First CLI, Public API, and MCP Integration Layer for Dreambase

*A technical proposal for how I would approach the CLI, public API, and integration marketplace at Dreambase — written as if this were day one on the job.*

## Why This Matters

Dreambase's pitch is that AI agents can generate dashboards and insights directly from a Supabase database with no pipelines and no SQL. That promise only holds if the layer developers touch, the CLI, the API, the connectors, is as thoughtful as the AI underneath it. A slow CLI or an API with breaking changes undoes the "no data team required" story fast. This document lays out how I'd design that layer.

## 1. The CLI: Fast, Predictable, Boringly Reliable

**Goals:** sub-200ms cold start for common commands, predictable output shapes, and zero surprises between versions.

- **Command structure** — `dreambase <noun> <verb>` (`dreambase db connect`, `dreambase dashboard generate`, `dreambase mcp add`), mirroring the mental model developers already have from tools like `gh` and `supabase`.
- **Machine-readable output by default when piped** — every command supports `--json`, since CLIs get scripted into CI long before anyone reads a changelog.
- **Config as code** — a `dreambase.config.json` (or `.toml`) checked into the repo, so `dreambase` behaves identically on a teammate's machine and in CI, not just in the developer's local session.
- **Distribution** — published as an **npm package** (`npx dreambase` for zero-install trials, global install for daily use), with binary fallbacks so it isn't blocked by Node version drift.
- **Errors as a first-class output** — every failure returns an actionable message and a stable error code, not a stack trace. If a Supabase connection string is malformed, the CLI should say exactly which field is wrong.

## 2. The Public API: Designed for the Next Five Years, Not the Next Demo

**Goals:** an API developers can build a real product on without fearing next month's release.

- **Versioning** — URL-based versioning (`/v1/...`) from day one, even before a `v2` is conceivable. Retrofitting versioning onto an unversioned API is one of the most expensive mistakes an early-stage API can make.
- **Backwards compatibility as a contract** — additive changes only within a major version (new fields, new endpoints); breaking changes always ship behind a new version with a documented deprecation window.
- **Consistent response design** — every endpoint returns the same envelope shape (`data`, `error`, `meta`), so a developer who has called one Dreambase endpoint already knows how to parse the next one.
- **Structured error handling** — machine-parseable error codes plus a human-readable message, modeled closely on how Stripe and Supabase's own PostgREST-backed API do it, since developers coming from Supabase will expect that shape.
- **OpenAPI as the source of truth** — the API is generated *from* an OpenAPI/Swagger spec, not documented after the fact, so the docs, the SDKs, and the server can never drift out of sync.

## 3. The Integration Marketplace: OpenAPI + MCP as the Connector Model

This is where Dreambase's differentiation lives — letting developers wire external APIs and AI agents into their analytics without writing glue code.

- **OpenAPI-driven connectors** — a developer pastes a Swagger/OpenAPI URL, Dreambase parses the spec, and generates an authenticated connector with validated request/response contracts. Contract validation at import time catches broken integrations before they hit production, not after.
- **MCP servers as the agent-facing layer** — every connector is exposed as an MCP server, so an AI agent inside Dreambase can call the Salesforce or Stripe integration the same way it queries the underlying Supabase Postgres instance. This is the piece that makes "AI-native" more than a tagline: the agent's tool access and the developer's integration marketplace are the same system, not two separate ones.
- **Auth handled once, reused everywhere** — OAuth2/OIDC credentials collected during connector setup are stored and refreshed centrally, so neither the developer nor the agent has to manage tokens per integration.

## 4. Where Supabase-Specific Knowledge Matters

- **PostgREST** — Dreambase's own API likely borrows patterns from PostgREST (filter operators in query params, resource embedding for joins). Understanding PostgREST's conventions means Dreambase's API can feel *familiar* to a Supabase developer instead of like a second API to learn.
- **Supabase Auth** — connectors and the CLI should support signing in with a user's existing Supabase Auth session where possible, rather than asking for a separate Dreambase-specific login.
- **Supabase Storage & Edge Functions** — dashboards and reports that reference files or run custom logic should be able to point at existing Storage buckets and Edge Functions rather than requiring developers to duplicate infrastructure they already have.

## 5. Documentation as a Shipping Requirement

Docs are generated from the same OpenAPI spec that powers the API and SDKs, reviewed in the same PR as the code change, and include a runnable example for every endpoint — because a code sample a developer can paste and run is worth more than three paragraphs of prose.

## What I'd Tackle First

1. Lock the request/response envelope and error-code taxonomy — every other API design decision depends on this being right before the second endpoint ships.
2. Ship the CLI's `connect` and `generate` commands end to end, even in a rough form, to validate the onboarding path a real developer would take.
3. Build the OpenAPI-import flow for one real external API (e.g., Stripe) as the reference implementation for the integration marketplace.

---
*Written by Hardavi Thoria as part of an application for the Software Engineer, CLI & API role at Dreambase.*
