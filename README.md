# gbp-cli

A small CLI to query **Google Business Profile** data across many businesses.

Google's official GBP Performance API is gated behind an access-approval process.
This tool sidesteps that by reading the same data through the **Windsor.ai**
`google_my_business` connector — which has already cleared GBP API access — via
Windsor's REST API. The data layer is pluggable (`src/sources/`), so a direct
GBP Performance API backend can drop in later behind the same interface.

## Setup

```bash
bun install
cp .env.example .env
# then edit .env and paste your Windsor API key
```

Get your API key at <https://onboard.windsor.ai/app/data-preview>.

## Usage

```bash
bun run gbp <command> [options]
# or, after `bun link`:  gbp <command> [options]
```

### Commands

| Command            | What it returns                                                       |
| ------------------ | --------------------------------------------------------------------- |
| `businesses`       | Connected GBP locations (id + name)                                   |
| `metrics`          | Impressions, call/website/direction clicks, bookings (daily)          |
| `reviews`          | Reviews: rating, text, reviewer, your reply                           |
| `keywords`         | Search keywords used to find each business (+ monthly volume)         |
| `raw <f1,f2,...>`  | Any connector fields (see `gbp fields`)                               |
| `fields`           | List all available connector fields                                   |

### Options

Data commands (`metrics`, `reviews`, `keywords`, `raw`) **require a business** —
pass `-b` or `--all`. Selecting a business by name is forgiving: a case-insensitive
partial match is enough (`-b acme` → "Acme Roofing").

| Option                     | Meaning                                                       |
| -------------------------- | ------------------------------------------------------------- |
| `-b, --business <name|id>` | Business to query — partial name, or `locations/...` id       |
| `--all`                    | Query every business (instead of `-b`)                        |
| `-s, --since <range|date>` | `30d` `12w` `6m` `1y` or `YYYY-MM-DD` (default `30d`)          |
| `-u, --until <date>`       | End date `YYYY-MM-DD` (with a `--since` date)                 |
| `-f, --format <fmt>`       | `table` (default) · `json` · `csv`                            |
| `-n, --limit <n>`          | Max rows                                                      |
| `--total`                  | `metrics`: sum per business instead of daily rows             |

### Examples

```bash
bun run gbp businesses
bun run gbp metrics -b acme --since 90d --total
bun run gbp metrics --all --since 30d
bun run gbp reviews -b "acme roofing" --since 6m --format csv > reviews.csv
bun run gbp keywords -b acme --since 3m
bun run gbp raw date,impressions_mobile_search -b acme -s 30d -f json
```

## Build

```bash
bun run build        # both outputs into dist/
bun run build:js     # dist/gbp.js  — single bundled JS (run: bun dist/gbp.js ...)
bun run build:bin    # dist/gbp     — standalone executable (bundles the Bun runtime)
```

- `dist/gbp.js` (~86 KB) — one self-contained file; run with `bun dist/gbp.js <command>`.
- `dist/gbp` (~57 MB) — native executable; run directly: `./dist/gbp <command>`. No Bun install needed on the target machine.

**The API key is never baked into either artifact.** Both read `WINDSOR_API_KEY`
from the environment. Bun auto-loads a `.env` from the **current working directory**,
so either run from a folder containing `.env`, or export it:

```bash
export WINDSOR_API_KEY=...      # then run ./dist/gbp from anywhere
# put dist/gbp on your PATH for a global `gbp` command
```

## Releases

A push of a `v*` tag triggers `.github/workflows/release.yml`, which cross-builds
binaries for Linux (x64/arm64), macOS (x64/arm64), and Windows (x64), plus the JS
bundle, and attaches them to a GitHub Release.

```bash
git tag v0.1.0
git push origin v0.1.0
```

Install from a release (example, macOS arm64):

```bash
curl -L -o gbp https://github.com/<owner>/gbp-cli/releases/latest/download/gbp-darwin-arm64
chmod +x gbp
export WINDSOR_API_KEY=...
./gbp businesses
```

## Adding more businesses

Connect another GBP account/location in Windsor (one manager account can expose
all locations under it). Then they appear automatically in `gbp businesses` and
can be filtered with `--business`.

## Architecture

```
GBP profiles ──OAuth──> Windsor (google_my_business) ──REST──> gbp-cli ──> table | json | csv
```

`src/sources/types.ts` defines the `DataSource` contract. `src/sources/windsor.ts`
implements it against Windsor's REST API. To switch to the official GBP
Performance API later, add `src/sources/gbp.ts` implementing the same interface
and select it in `src/index.ts`.
