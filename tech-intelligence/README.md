<p align="center">
  <img src="assets/banner.png" alt="Firmable Tech Intelligence examples" width="100%">
</p>

# Firmable Tech Intelligence Examples

Five runnable examples for the [Firmable Tech Intelligence API](https://docs.firmable.com/api-reference/tech-intelligence.md). Tech Intelligence lists the technologies Firmable has observed at a company, with confidence, recency, the last date observed and, optionally, the evidence behind each one.

Every example has a Python and a TypeScript implementation that produce the same results. They call Firmable's REST endpoint (`GET /tech-intel`) with an API key and apply rules you can read and change in each configuration file.

> **This is API code with no LLM integration.** The examples do not call OpenAI, Anthropic or any other model provider, use no agent framework, and do not use MCP. For sales workflows across several Firmable APIs, see the [GTM recipes](../gtm).

**Who it is for:** product, partnerships and market research teams who want to understand technology ecosystems across a list of companies, and sales teams who want to tier accounts and prepare talking points from observed stacks.

## Table of contents

- [Examples](#examples)
- [Get started](#get-started)
- [Plan mode and live mode](#plan-mode-and-live-mode)
- [How a run works](#how-a-run-works)
- [Command-line options](#command-line-options)
- [Output files](#output-files)
- [Credits](#credits)
- [Interpreting the results](#interpreting-the-results)
- [Repository layout](#repository-layout)
- [Testing](#testing)
- [Documentation](#documentation)
- [Supported versions](#supported-versions)
- [Contributing and security](#contributing-and-security)

## Examples

| Example | For | What it does | Example input, up to |
| - | - | - | - |
| [ecosystem-explorer](recipes/ecosystem-explorer) | Flagship, research | Shows which technologies appear across your company list and which appear together, in an interactive explorer with company drilldowns | 30 credits |
| [stack-comparison](recipes/stack-comparison) | Research | Compares the observed stacks of up to 20 companies: shared, different and unknown | 15 credits |
| [integration-audience-map](recipes/integration-audience-map) | Research, partnerships | Finds the companies in your list whose observed stacks include the technologies you integrate with | 25 credits |
| [tech-fit-tiers](recipes/tech-fit-tiers) | Sales | Assigns accounts to outreach tiers with ordered rules on observed technologies | 25 credits |
| [stack-talk-tracks](recipes/stack-talk-tracks) | Sales | Fills your talking-point templates from each account's observed technologies, kept separate from the facts | 15 credits |

The last column is the most credits a plan-mode run of the bundled example input could use. Technology lookups are the largest cost in this folder, so check the plan before a live run. Each example folder has a README with its question, inputs, the endpoint and fields it uses, rules, cost and commands, plus `python/README.md` and `typescript/README.md`.

## Get started

You need Python 3.11 to 3.13 or Node.js 22 or 24. One language is enough. Use a separate Python environment for each folder of this repository: the `gtm` folder and the other three folders each ship their own copy of the shared client, and both copies install the Python module `firmable_client`.

```bash
git clone https://github.com/Firmable/firmable-api-gtm-starter-kit.git && cd firmable-api-gtm-starter-kit/tech-intelligence

# Python
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt

# TypeScript
npm ci && npm run build
```

Run the flagship on the sample list. Nothing is sent and no key is needed:

```bash
cd recipes/ecosystem-explorer
firmable-ecosystem-explorer --input examples/input.csv --config config.example.json --out out
# or
node typescript/dist/src/cli.js --input examples/input.csv --config config.example.json --out out
```

It prints the calls a live run could make and their upper-bound cost, and writes `out/plan.json`:

```text
ecosystem-explorer: 6 input row(s)
  GET /tech-intel        up to   90 request(s), up to 30 credits  Up to 15 page(s) of Tech Intel for each unique valid company
Published estimate, upper bound: 30 credits
Reservation this code would hold, upper bound: 30 credits
```

To run it live:

1. Create a developer key at [platform.firmable.com](https://platform.firmable.com). See [docs/authentication.md](docs/authentication.md).
2. `export FIRMABLE_API_KEY=fbl_dev_...`, or copy `.env.example` to `.env` and load it in your shell. Never commit it.
3. Add `--live --max-credits N`, with N at least the reservation plan mode printed:

   ```bash
   firmable-ecosystem-explorer --input examples/input.csv --config config.example.json --out out --live --max-credits 30
   ```

4. Open `out/report.html` in a browser. Replace `examples/input.csv` with your own list of companies.

## Plan mode and live mode

Every run is plan mode unless you add `--live`. There is no demo mode with sample data.

| | Plan mode (default) | Live mode |
| - | - | - |
| Calls the API | No | Yes |
| Needs a key | No | `FIRMABLE_API_KEY` |
| Spends credits | No | Up to `--max-credits` |
| Writes | `plan.json`: the calls and the most credits they could use | `report.html`, `results.csv` and `results.json` |

## How a run works

```mermaid
flowchart LR
    classDef input fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#0f172a
    classDef step fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef plan fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#0f172a
    classDef api fill:#ccfbf1,stroke:#0d9488,stroke-width:1.5px,color:#0f172a
    classDef output fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#0f172a

    IN("<b>Input</b><br/>CSV or JSON of<br/>companies<br/>+ config file"):::input
    V["<b>Validate</b><br/>Strict config,<br/>unique row ids,<br/>domain or company id"]:::step
    L{"<b>--live?</b>"}:::step
    PLAN("<b>plan.json</b><br/>Planned calls<br/>and max credits<br/>No API call, no key"):::plan
    BUD["<b>Credit budget</b><br/>Checked before<br/>every request"]:::step
    API[["<b>Firmable API</b><br/>GET /tech-intel<br/>Page by page"]]:::api
    RULES["<b>Recipe rules</b><br/>Counts, overlaps,<br/>tiers, talk tracks"]:::step
    OUT("<b>Results</b><br/>report.html<br/>results.csv<br/>results.json"):::output

    IN --> V --> L
    L -- "no (default)" --> PLAN
    L -- "yes" --> BUD --> API --> RULES --> OUT
```

Everything except the API call runs on your machine. The shared client sits behind the budget check. It uses a fixed base URL, a bearer key from the environment and an explicit timeout. It never retries and refuses redirects. A per-run cache answers repeat requests, so duplicate input rows do not cost twice. Every request, including refused, failed and cached ones, goes to a ledger without the key. Details: [docs/architecture.md](docs/architecture.md).

## Command-line options

All five examples take the same options.

| Option | Required | Meaning |
| - | - | - |
| `--input` | Yes | CSV or JSON input file |
| `--config` | Yes | JSON configuration file. Unknown keys are rejected. |
| `--out` | No | Output folder. Default `out`. |
| `--live` | No | Call the Firmable API and spend credits. Without it the run is plan mode. |
| `--max-credits` | With `--live` | Credit limit for the run |
| `--timeout` | No | Seconds to wait for each response |

The command names are `firmable-ecosystem-explorer`, `firmable-stack-comparison`, `firmable-integration-audience-map`, `firmable-tech-fit-tiers` and `firmable-stack-talk-tracks`. The TypeScript equivalent of each is `node typescript/dist/src/cli.js` inside the recipe folder.

## Output files

| File | For | Contents |
| - | - | - |
| `report.html` | People | A readable report. Open it in a browser. |
| `results.csv` | Spreadsheets | One row per input row, in input order. |
| `results.json` | Code and audit | Everything, including the request and response ledger. |
| `plan.json` | Plan mode | The calls a live run could make and the most credits they could use. |

See [docs/understanding-results.md](docs/understanding-results.md).

## Credits

- Live runs spend developer credits. Published prices are in [docs/credits-and-pricing.md](docs/credits-and-pricing.md). `GET /tech-intel` costs 1 credit per technology, up to 5 credits per company, and each company is paid once. Asking for evidence adds 0.2 credits per request, on every page.
- Later pages without evidence are free, so a higher `max_pages` raises the number of requests but not the credits. Companies your organisation has already paid for cost nothing without evidence.
- `--max-credits` is a limit enforced by this code before each request. It is not a cap on your Firmable account.
- A timeout or server error on a paid call may still have been charged. Reports count these separately. Nothing is retried automatically.
- New developer accounts get 100 free credits, and 40 more on the 1st of each month.

## Interpreting the results

- Every count and percentage applies to the companies in your input file. It does not describe a market, sector or population. The REST API has no general company search, so every cohort is the list you supply.
- `unknown` means Firmable does not hold the fact. It is never treated as no.
- Not observed in the retrieved data does not mean it does not exist.
- Two technologies observed at the same company do not show that they are integrated, compatible or used together.
- A detected technology does not prove buying intent, spend or active use.
- Recipes flag data problems they can detect. They do not correct upstream data.

## Repository layout

```text
tech-intelligence/
├── recipes/<name>/
│   ├── README.md               question, inputs, endpoint, rules, cost, commands
│   ├── config.example.json     the rules you can change
│   ├── examples/input.csv      sample input
│   ├── curl/requests.sh        the underlying requests, with curl
│   ├── python/                 package firmable-<name>
│   └── typescript/             package firmable-<name>
├── shared/
│   ├── python/                 firmable-api-client: client, budget, ledger, pricing, io, report, cli
│   └── typescript/             the same modules in TypeScript, linked with npm workspaces
├── tests/
│   ├── fixtures/<name>/        synthetic scenarios shared by both languages
│   ├── parity/                 checks Python and TypeScript produce the same results
│   └── smoke/                  runs every documented plan-mode command
├── docs/                       getting started, authentication, credits, API, results, architecture
├── assets/banner.png           README banner
└── .env.example                FIRMABLE_API_KEY placeholder
```

## Testing

Every test runs offline with synthetic fixtures. No test calls the Firmable API or needs a key, and CI runs the same commands.

```bash
pytest -q shared/python/tests recipes/*/python/tests   # Python unit and recipe tests
npm test                                               # TypeScript build, type check and tests
python tests/parity/run_parity.py                      # Python and TypeScript produce the same results
python tests/smoke/plan_all.py                         # every documented plan-mode command runs in both languages
```

See [docs/testing.md](docs/testing.md).

## Documentation

- [Getting started](docs/getting-started.md)
- [Authentication](docs/authentication.md)
- [Credits and pricing](docs/credits-and-pricing.md)
- [API reference](docs/api-reference.md)
- [Understanding results](docs/understanding-results.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Architecture](docs/architecture.md)
- [Testing](docs/testing.md)

## Supported versions

| Runtime | Versions tested in CI |
| - | - |
| Python | 3.11, 3.12, 3.13 |
| Node.js | 22, 24 |

## Contributing and security

See [CONTRIBUTING.md](../CONTRIBUTING.md) and [SECURITY.md](../SECURITY.md).
