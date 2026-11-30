# Free LLM API Tracker

Tracks free-tier LLM API providers for changes to their free tier terms and produces an HTML status report. It keeps a provider list in `data/`, watches each provider's content for changes via a hash cache, and flags anything that changed for manual review. A discovery engine can suggest new providers to add.

The tracker runs as a CLI. You invoke an action, it reads the provider list, checks each provider, and writes results to disk.

## What it does

- Loads 13 seed providers (7 Western, 6 Chinese) on first run into `data/providers.json`
- Checks each provider for content changes using a file-backed hash cache
- Marks providers with changes as `needs_review` so a human can confirm the free tier terms
- Generates a standalone HTML report in `reports/`
- Optionally runs a discovery engine to find new provider candidates
- Ships a default theme and a `lain` theme for reports

## Architecture

The tracker depends on `tracker-core`, a shared library installed as a sibling. `main.py` imports the schema, adapters, scheduler, reporter, storage, cache, and discovery engine from it.

```mermaid
flowchart TD
    CLI[CLI: check / report / list / verify / discover]
    Tracker[FreeAPITracker]
    Store[(ProviderStorage<br/>data/providers.json)]
    Cache[FileCache .cache/]
    Adapter[Provider Adapter<br/>e.g. GoogleAIStudioAdapter]
    Report[HTML Reporter]
    Discovery[DiscoveryEngine]

    CLI --> Tracker
    Tracker --> Store
    Tracker --> Cache
    Tracker --> Adapter
    Tracker --> Report
    Tracker --> Discovery
    Adapter -->|raw content| Cache
    Report --> reports/*.html
    Discovery --> reports/discovery_candidates.json
```

Module layout:

```
free-api-tracker/
├── main.py              # CLI entry point and tracker logic
├── data/                # Provider storage (created on first run)
├── .cache/              # Content hash cache (created on first run)
├── reports/             # Generated HTML reports and discovery candidates
├── requirements.txt
├── setup.sh / setup.bat # Create a venv and install requirements
└── LICENSE              # MIT
```

The shared library lives in `../tracker-core` and holds the schema, adapters, pipeline stages, and scheduler.

## Requirements

- Python 3.11 or newer (tracker-core requires `>=3.11`; CI runs 3.12 and 3.13)
- `tracker-core` installed as a sibling of this repo

## Quickstart

Clone both repos into the same parent directory, then install tracker-core once. `main.py` resolves it via a relative `sys.path` insert, so the two must sit side by side.

```bash
# From your parent directory
git clone https://github.com/Eli-Mira/free-api-tracker.git
git clone https://github.com/Eli-Mira/tracker-core.git

cd tracker-core
pip install -e ".[dev]"   # installs tracker-core plus dev tools (pytest, ruff)

cd ../free-api-tracker
python main.py list       # load seeds and print the provider table
```

Use `setup.sh` (or `setup.bat` on Windows) instead if you want a venv:

```bash
cd free-api-tracker
./setup.sh                # creates .venv, installs requirements
source .venv/bin/activate
python main.py list
```

## Usage

```bash
# Check providers for changes and write results back to data/
python main.py check

# Generate an HTML report
python main.py report

# Generate a report with the lain theme
python main.py report --theme lain

# List all providers with status
python main.py list

# Mark a provider as verified
python main.py verify --name "Google AI Studio"

# Run the discovery engine and save candidates
python main.py discover
```

CLI options:

| Flag | Description |
|------|-------------|
| `action` | `check`, `report`, `list`, `verify`, or `discover` |
| `--theme` | Report theme: `default` or `lain` |
| `--name` | Provider name (required for `verify`) |
| `--data-dir` | Data directory (default `./data`) |
| `--reports-dir` | Reports directory (default `./reports`) |

## Data flow for `check`

1. Load the provider list from `data/providers.json`, or create it from the seed on first run.
2. For each provider, resolve an adapter. Only the Google AI Studio adapter exists today; unknown providers are skipped with a warning.
3. Fetch the provider page and compare its content hash against the cache.
4. If the hash changed, mark the provider `needs_review`, refresh the stored free tier details, and update the cache.
5. Save the updated provider list back to `data/providers.json`.

## Development

Run lint and tests from the `tracker-core` directory, since that is where the test suite and tooling live.

```bash
cd ../tracker-core
ruff check src/
pytest                    # 37 tests
```

New adapters go in `tracker-core/src/tracker_core/adapters/` and must implement the `BaseAdapter` interface (`fetch`, `parse`, `to_schema`). After writing one, register it in the `_get_adapter` dispatch in `main.py`.

## License

MIT. See [LICENSE](LICENSE).