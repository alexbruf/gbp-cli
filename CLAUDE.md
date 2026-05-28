# gbp-cli — project notes for Claude

CLI to query Google Business Profile (GBP) data for many businesses.

## Why Windsor, not the GBP API
Google's GBP Performance API is gated behind access approval. Windsor.ai's
`google_my_business` connector already cleared that, so we read through Windsor's
REST API (`https://connectors.windsor.ai/google_my_business`). Tradeoff: Windsor
is metered per connection. The official GBP Performance API is the limit-free
long-term backend — the `DataSource` interface exists so it can drop in later.

## Stack & conventions
- Runtime: **bun** (run with `bun run gbp ...`). TypeScript, no build step.
- Use **bun**/`bunx` (not npm/npx) per global rules.
- Secrets: `WINDSOR_API_KEY` in `.env` (never committed; `.env` is in `.gitignore`).

## Layout
- `src/index.ts` — **commander** CLI: subcommands + options + help.
- `src/sources/types.ts` — `DataSource` contract (the pluggable seam).
- `src/sources/windsor.ts` — Windsor REST backend.
- `src/format.ts` — table / json / csv renderers.

## Selection rules
- Data commands (`metrics`/`reviews`/`keywords`/`raw`) **require** `-b <name|id>` or `--all`.
- `-b` resolves via `resolveBusiness()` in index.ts: exact id, else case-insensitive
  partial name match → concrete `location_id`. 0/many matches → error listing options.

## Connector facts
- Connector id: `google_my_business`. Each GBP **location is an "account"** in Windsor.
- Filter by business via `filter=[["location_title","eq",...]]` or `location_id`.
- Reviews / keywords are separate "tables" — selected implicitly by which fields are requested.
- REST limits: 600 req/min, 10k/day. Renderers: json (default), csv.
