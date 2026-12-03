# Repository Guidelines

## Project Overview

TRMNL e-ink device plugin: "UK TV Guide for Trmnl". There is no application code — the plugin is a manifest (`src/settings.yml`), Liquid views, and an optional serverless transform, all orchestrated by the `trmnlp` CLI (`trmnl_preview` gem / `trmnl/trmnlp` Docker image). Repo is currently the stock `trmnlp init` scaffold: `polling_url` is empty and views are placeholders.

## Architecture & Data Flow

Framework-driven pipeline; the repo owns config and templates, the tool does the work:

```mermaid
flowchart LR
    A["src/settings.yml<br>(polling_url, custom_fields)"] --> B["framework polls API"]
    B --> C["src/transform.py<br>(optional, run(input))"]
    C --> D["Liquid views by screen size<br>full / half_horizontal / half_vertical / quadrant"]
    D --> E["TRMNL device<br>(trmnlp push)"]
```

- HTTP is declarative (`strategy: polling`, `polling_verb`, `polling_url` in `settings.yml`) — never write fetch code in the repo.
- Output is device-screen HTML using TRMNL framework CSS classes, not standalone JSON.

## Key Directories

| Path | Purpose |
|---|---|
| `src/` | Everything functional: `settings.yml` manifest, four `*.liquid` views, `shared.liquid` partial, `transform.py.example` stub |
| `tests/` | `plugin_spec.rb` — the whole suite |
| `bin/trmnlp` | Bash shim for the CLI: prefers gem-installed `trmnl_preview`, falls back to Docker `trmnl/trmnlp` |
| `.github/workflows/trmnl.yml` | CI: lint, dockerized test, manual push to device |
| `trmnl-tv-guide/` (nested) | Stray `.git` metadata only — never edit or treat as source |

## Development Commands

| Purpose | Command |
|---|---|
| Install deps | `bundle install` |
| Lint | `trmnlp lint` |
| Test | `trmnlp test --report report` (writes `report/`) |
| Re-record snapshots | `trmnlp test --report report --update` (writes `tests/snapshots/`) |
| Live preview | `trmnlp serve` (auto-reload per `.trmnlp.yml` `watch:` list) |
| Deploy | `trmnlp push --force` (needs `TRMNL_API_KEY`) |
| Sync hosted recipe | `trmnlp pull` (regenerates `src/settings.yml`) |

CI (`.github/workflows/trmnl.yml`) runs lint + dockerized tests on every PR/push to `main` (manual dispatch runs them on any branch); `trmnlp push --force` runs only on manual `workflow_dispatch` from `main`.

## Code Conventions & Common Patterns

- **View filenames are framework magic** (`full`, `half_horizontal`, `half_vertical`, `quadrant`): they map to device screen sizes. Never rename or delete one — the size→view mapping and the publishable-recipe test break.
- **Use TRMNL design-system classes** in views (`layout--col`, `layout--center`, `title--large`, `title_bar`); see existing placeholders in `src/full.liquid`.
- **`src/settings.yml` is a mirror of the hosted recipe** — `trmnlp pull` overwrites local edits. Intentional changes go through the TRMNL web UI or are accepted as regenerated.
- **`My Plugin` is a rename chain**: `settings.yml` `name:`, the `title_bar` `<span class="title">` in all four views, and `RSpec.describe 'My Plugin'` in `tests/plugin_spec.rb` must change together.
- **Custom fields** declared in `settings.yml` need values in two places: `.trmnlp.yml` `custom_fields:` and the `custom_fields` let in `tests/plugin_spec.rb`.
- `settings.yml` booleans are quoted strings (`dark_mode: 'no'`), not YAML bools.
- `transform.py.example` activates by **renaming** to `transform.py` (must define `def run(input)`); the `.example` file left in place means disabled.
- `.trmnlp.yml` `{{ env.VARIABLE }}` interpolation is the only environment mechanism.
- Ruby files start with `# frozen_string_literal: true`.

## Important Files

- `src/settings.yml` — plugin manifest: polling config, name, refresh cadence, custom fields
- `src/*.liquid` — device views; `src/shared.liquid` — partial shared across views
- `src/transform.py.example` — transform contract reference (`run(input)` receives polled JSON incl. `trmnl` namespace, returns JSON-serialisable value)
- `.trmnlp.yml` — local dev config: watch list, custom-field test values, variable overrides
- `tests/plugin_spec.rb` — suite entry; doc link `https://github.com/usetrmnl/trmnlp#testing-plugins`
- `bin/trmnlp` — CLI shim (pin Docker image tag `trmnl/trmnlp` here if pinning)

## Runtime/Tooling Preferences

- Ruby via mise (`mise.toml`: `ruby = "latest"`); CI pins 4.0. Bundler for deps (`Gemfile`, lock bundled with 4.x).
- The `trmnl_preview` gem (0.35.0) supplies RSpec, Capybara/Selenium rendering, and the preview server — there is **no in-repo rspec/rubocop config**; lint and test semantics are owned by the tool, not the repo.

## Testing & QA

- Single spec `tests/plugin_spec.rb`: `it_behaves_like 'a publishable recipe'` renders every view at all device sizes, simulates a failing API, iterates select options, and asserts no page errors or leaked values.
- HTTP stubbing is in-memory via the `mocks` let: URL glob → response, e.g. `{ 'https://api.example.com/*' => { json: { temperature: 21 } } }`. Currently `{}` — wire mocks before testing real API rendering.
- Snapshot pixel-regression is available (`expect(trmnl.render(mocks:, custom_fields:)).to match_snapshot`) but commented out; `--update` records to `tests/snapshots/`.
- No coverage tooling; the publishable-recipe gate in CI is the quality bar. Verification for template changes: `trmnlp test --report report`, inspect `report/` screenshots.
