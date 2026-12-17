# Infrawise — AI instructions

## Project goal

**Genesis pain:** Developers had to copy-paste DynamoDB schemas, RDS table definitions, and Lambda trigger shapes from the AWS console into their AI coding assistant every single session. Manual, repetitive, breaks flow, and still produces wrong code because the pasted context is incomplete.

**What Infrawise is:** The canonical tool for infra-aware AI coding. When a developer thinks "how does my AI assistant know my DynamoDB schema without me pasting it?" — the answer should be Infrawise. The positioning goal is to own the "infra-aware AI coding" category the way Prettier owns formatting or Husky owns git hooks.

**Two product pillars:**

*Context* (developer experience) — AI coding assistants know your live infrastructure. Exact partition keys, sort keys, GSIs, Lambda trigger event shapes, queue DLQ coverage, API routes and their Lambda bindings. The developer never looks at the AWS console mid-coding again. Write correct code the first time because the AI already knows the schema.

*Guard* (mistake prevention) — Surface costly infra mistakes before they ship. Wrong SQS visibility timeout causing duplicate Lambda processing. Missing DLQ silently dropping failed messages. A Lambda scanning a DynamoDB table without a GSI. RDS queries on unindexed columns. These are expensive to discover in production. Infrawise warns at coding time, not incident time.

**What it covers today:**
- AWS: DynamoDB, Lambda, SQS, SNS, SSM Parameter Store, Secrets Manager, EventBridge, RDS, API Gateway, S3, CloudWatch Logs, Cognito, Kinesis, MSK (clusters), ElastiCache, CloudFront, CloudWatch metrics (opt-in runtime signals)
- Databases: PostgreSQL, MySQL, MongoDB
- Messaging: Apache Kafka via `kafkajs` (TS/JS) and kafka-python/confluent-kafka (Python) — broker-agnostic (self-hosted, Confluent, Redpanda, or Amazon MSK). Producer/consumer-to-topic mapping is extracted from application code (AST scan, always-on, no config key) and surfaced as topic nodes via `get_topic_details`. Distinct from the Amazon MSK *Lambda trigger* (detected from the event-source ARN, with event shape `event.records[topic][0].value`).
- IaC: Terraform, CDK, CloudFormation (local file parsing for drift detection, plus stack outputs / cross-stack exports)
- Code scanning: TypeScript/JavaScript (ts-morph) and Python (bundled stdlib-ast scanner run via python3 subprocess, requires python3 on PATH) — auto-detected by file signal, no config. Python detection: boto3 clients and `dynamodb.Table()` resources, `cursor.execute`/SQLAlchemy `text()` SQL, pymongo collections, kafka-python/confluent-kafka

**How it works:** `infrawise analyze` extracts infrastructure into an in-memory graph, runs rule-based analyzers to generate findings, then either prints a report (CLI) or serves 22 MCP tools (server mode) that AI assistants call to get precise context before writing code.

**Strategic bets:**
- MCP is the primary integration surface (Claude Code, Cursor, any MCP-capable editor). `infrawise check` is the standalone CI/CD gate — runs a fresh analysis and exits non-zero when findings reach `--fail-on` severity (default high), reaching teams not yet using AI editors.
- TypeScript/Node is the runtime; the cloud extraction layer is language-agnostic. AST scanning covers TypeScript/JavaScript (ts-morph) and Python (stdlib-ast subprocess); Go and others can follow the same subprocess pattern over time.
- Zero-config fast path is the unlock for adoption. The "aha moment" must happen in under 2 minutes from install — `npx infrawise start` auto-discovers AWS credentials and infra, no infrawise.yaml required. `start` is the entry point; do not add new setup commands (`init`, `doctor`, etc.) that front-load friction.
- The command surface is deliberately five verbs, one per user need: `start` (onboard), `analyze` (full report), `check` (CI gate), `serve` (MCP server — `--stdio` for editors, HTTP by default), `doctor` (diagnostic escape hatch). `stdio` is a hidden backcompat alias for `serve --stdio` (older `.mcp.json` files invoke it). The interactive wizard lives in `src/cli/interactive-setup.ts` (`runInit`), reachable only via `start --interactive`; it is not its own command. Do not re-add `init`, `auth`, or `dev` as commands — their jobs are subsumed by `start`/`serve`.

**Who uses it:** Solo project. One developer (Sidd) is the only contributor. No team conventions apply.

## Pre-release checklist — NO EXCEPTIONS

Before running `pnpm release <patch|minor|major>`, every item below must be current. Check each one — do not skip.

Run `pnpm check:docs` — it fails if the version (`package.json`/`server.json`/website) or the MCP tool list in `README.md`/`AGENTS.md`/`llms.txt` drifted from `src/server/index.ts`. Fix the docs; do not release with it red.

**Files to verify are in sync:**

| File | What to check |
|---|---|
| `README.md` | CLI reference table, MCP tools table, Analysis capabilities table, Configuration section |
| `AGENTS.md` | MCP tool reference section — all tools, inputs, return shape, when to call |
| `llms.txt` | Quick start commands, MCP tools list (count + names match `src/server/index.ts`) |
| `src/server/index.ts` | Tool descriptions — purpose + when to call + when NOT to call (TDQS criteria) |
| `server.json` | Description must stay accurate and must NOT hardcode a tool count (it goes stale on the MCP Registry) |

**Auto-updated by `pnpm release` — no action needed:**
- `package.json` — version
- `server.json` — version (MCP Registry manifest)
- `website/src/pages/index.astro` — `softwareVersion` in the `SoftwareApplication` JSON-LD schema (release.js aborts if the field is missing)
- `docs/architecture.svg` — regenerated from `docs/architecture.yml` before commit
- Git commit, tag, push, draft GitHub release

**If you change the architecture diagram:**
1. Edit `docs/architecture.yml` — the single source of truth for all diagram variants
2. Run `pnpm build-arch` — generates two outputs:
   - `docs/architecture.svg` — static SVG for the GitHub README
   - `website/public/arch-web.svg` — inlined by the website's `ArchDiagram.astro` component
3. The website diagram automatically gets flowing-light edge animations and `font-family` from the page; no extra steps needed
4. Commit both generated SVG files alongside your YAML change

**After `pnpm release` — four required steps:**

1. **Publish GitHub release** — go to the draft release on GitHub and publish it → triggers npm CI publish
2. **MCP Registry** — `mcp-publisher publish server.json`
3. **Glama** — admin page → Releases → click Sync → Glama auto-creates the release from the GitHub tag
4. **Smithery** — `pnpm publish-smithery` (after the npm publish from step 1 is live — the script verifies this and fails otherwise). Rebuilds the MCPB bundle from the published npm package, regenerates the serverCard from the live `tools/list`, and publishes to https://smithery.ai/server/pandeysiddharth27/infrawise. Smithery has no scan stage for stdio bundles, so a stale serverCard means stale tools on the page — always rerun after a release that touches tools. Auth: `SMITHERY_TOKEN` set to a Smithery dashboard API key. The `npx @smithery/cli auth login` token lacks `servers:write` and gets a 403.

---

## Releasing to the MCP Registry

After every release, update the MCP registry listing:

```bash
mcp-publisher login github   # first time only
mcp-publisher publish server.json
```

`server.json` is bumped automatically by the release script — just run `publish` after `pnpm release`.

---

## Standing rules

- Follow KISS + SOLID. Simplest shape that works. Complexity must earn its place.
- No comments unless the WHY is non-obvious. No docstrings.
- **NO source code changes for local emulators — period.** `src/` is written for real AWS only. LocalStack and Floci are both reached through a standard AWS profile the user adds to their global `~/.aws/config` + `~/.aws/credentials` (with `endpoint_url = http://localhost:4566` + `test`/`test` creds) — `localstack` for one demo, `floci` for the other. Each demo's `infrawise.yaml` sets `profile:` accordingly and `.env` sets `AWS_PROFILE`; the AWS SDK resolves credentials, region, and `endpoint_url` from that profile. infrawise just selects a profile like any other. Never add an `endpoint` config key, dummy credentials, port-4566 probe, or any `localstack`/`floci`/`4566` reference to `src/`. Setup is documented in `demo/localstack/README.md` and `demo/floci/README.md`.
- **Always ask before committing or pushing. Never commit without explicit user approval.**
- Do NOT manually run `pnpm format`/`lint`/`typecheck`/`test` just before a commit — the `pre-commit` hook runs all four automatically (and re-stages only the files already in the commit after prettier). Running them by hand right before committing is wasted work; if the hook fails, fix and re-commit. Run them during development whenever you want to validate a change in progress.
- When adding a new feature (new service type, new adapter, new tool): update the demos, always, without being asked. Code-level features go in `demo/local/app/` (plus `demo/local/infrawise.yaml` if needed). A new AWS service goes in `demo/localstack/seed/aws-seed.sh` when the LocalStack community image emulates it, otherwise in `demo/floci/seed/aws-seed.sh` — the Floci seed sources the LocalStack one, so shared resources belong in the LocalStack script and never in both. Add the config key to every demo `infrawise.yaml` that should exercise it.
- **A new config key goes in one place: `InfrawiseConfigSchema` in `src/core/config.ts`.** `InfrawiseConfig` is `z.input` of that schema and `types.ts` only re-exports it, so the type follows automatically. (There used to be a hand-written interface in `types.ts` too; a key added to only one of the two was stripped by Zod with no error and the feature silently never activated. Do not reintroduce it.)
- **After every implementation, always update all three docs — no exceptions, no need to be asked:**
  - `README.md` — CLI reference table (including `start` flags), MCP tools table, "Using with AI coding assistants" section, configuration section, `--severity` flag docs
  - `AGENTS.md` — MCP tool reference section, source layout, recommended usage patterns, expected LocalStack findings count
  - `llms.txt` — quick start commands, tool count, tool list, AWS services description line
- **Version must be in sync everywhere on every release.** `package.json` is the source of truth. `src/server/index.ts` reads it dynamically — no manual update needed there. `server.json` (MCP Registry manifest, committed) is bumped automatically by the release script.

## Approach

- Read existing files before writing. Don't re-read unless changed.
- Thorough in reasoning, concise in output.
- Skip files over 100KB unless required.
- No sycophantic openers or closing fluff.
- No emojis or em-dashes.
- Do not guess APIs, versions, flags, commit SHAs, or package names. Verify by reading code or docs before asserting.

## Running the emulator demos

Two demos validate the adapter stack against emulated AWS. No AWS account needed for either.

`demo/floci` is the one to reach for when a change touches adapters, analyzers, or MCP tools: Floci emulates every service infrawise supports, so a single run exercises the whole stack. `demo/localstack` runs on the LocalStack community image, which lacks Cognito, ElastiCache, API Gateway v2, RDS, MSK, and CloudFront in this demo. The current community demo does extract Kinesis. Both listen on port 4566 — run only one at a time.

### LocalStack

**Prerequisites:** Docker Desktop running, AWS CLI installed, and a `localstack` AWS profile in `~/.aws` (one-time setup — see `demo/localstack/README.md`).

```bash
cd demo/localstack
cp .env.example .env        # add your free LocalStack auth token from app.localstack.cloud
./start.sh                  # starts LocalStack + seeds all resources
```

Then in a new terminal from the same directory:

```bash
source .env                 # sets AWS_PROFILE=localstack — required every session
infrawise analyze --config infrawise.yaml
```

Extraction shows a live `n/19 sources` counter while it runs.

Expected: 43 findings, graph 33 nodes / 9 edges (verified 2026-10-20 with the current community image), across DynamoDB (missing GSI, IaC drift), SQS (missing DLQs, visibility timeout mismatch), Lambda (128 MB default, 300s timeout), Secrets Manager (rotation disabled), CloudWatch Logs (retention), S3 (missing versioning, verify public access), API Gateway (1 REST API, 4 routes extracted), and Kinesis (1 stream). API Gateway source health is partial because the combined extractor cannot read HTTP/WebSocket APIs on this community license. The demo source directory has no application operations; the source count is not proof of runtime coverage. Note: Kinesis-triggered Lambdas no longer produce the SQS-style missing-DLQ finding (kinesis trigger sources are now stream nodes, not queue placeholders), and a queue that is another queue's dead-letter target (orders-dlq) is not itself flagged for missing a DLQ.

### Floci

No auth token and no account — just a `floci` AWS profile in `~/.aws` (see `demo/floci/README.md`).

```bash
cd demo/floci
cp .env.example .env
./start.sh                  # starts Floci + seeds all resources
```

`demo/floci/seed/aws-seed.sh` sources the LocalStack seed unchanged, then adds the Floci-only services. Keep the shared resources in the LocalStack seed so both demos stay in step; put anything LocalStack community cannot emulate in the Floci seed.

Expected on top of the LocalStack findings: Cognito (1 user pool), Kinesis (1 stream), ElastiCache (1 cluster, transit encryption finding), RDS (`demo-postgres`, all five RDS analyzers), MSK (`demo-events`), API Gateway (2 APIs, 4 routes). **56 findings total, graph 47 nodes / 15 edges** — verified 2026-10-20 against a fresh emulator.

Two Floci gaps the numbers already account for, so neither is an infrawise regression:

- **CloudFront reports 0 distributions.** Floci accepts `create-distribution` and then returns nothing from `list-distributions`, so the `/api/*` allow-all finding never fires. The seed checks for this and prints `! this emulator did not retain the distribution`. Only real AWS exercises the CloudFront path.
- **All 4 API Gateway routes come from the HTTP API.** Floci's `get-resources` returns no `resourceMethods` for the REST API, so `demo-api` extracts as an API with zero routes.

Both seeds are idempotent — re-running `aws-seed.sh` against a live emulator leaves the counts unchanged. Resources whose name is not an identity (REST API, HTTP API, Cognito user pool, Lambda event source mappings) are looked up before they are created; without that, a second seed silently doubled the API and pool counts and every trigger-derived finding.

`demo/floci/app/` is scanned as application code and covers the two things only a code scan can show:

- `orders.ts` exports `handler`, and `terraform/main.tf` declares the deployed Lambda `processOrders` with handler `orders.handler`. The two names share no string, so `analyze_function` with `handler` must return `resolvedLambda: { lambda: "processOrders", confidence: "proven" }` along with that Lambda's SQS and S3 triggers. An empty `triggers` array there is the regression.
- `events.ts` produces to and consumes from the Kafka topic `order-placed`, which must appear in `get_topic_details` with `provider: "kafka"`, its producer and consumer function names, and `encrypted: null` — never `false`, which would assert broker TLS state no scan ever read. Two local-file fixtures need no emulator and are the regression cases for per-stack CDK staleness and route-to-Lambda attribution:

- `demo/floci/cdk.out/` — `manifest.json` lists only `PaymentsStack`; `LegacyBillingStack.template.json` is an orphan, so its resources are excluded and its output returns `stale: true`
- the HTTP API integrations use a bare function ARN and an aliased ARN, the two forms CDK's `HttpLambdaIntegration` emits — `get_api_routes` must name both Lambdas and return `null` for the integration-less route

To start the MCP server against either emulator:

```bash
infrawise serve --config infrawise.yaml    # HTTP transport, keeps server running in foreground
# or for stdio-based editors:
infrawise start --config infrawise.yaml    # writes .mcp.json, then open your editor
```

Stop when done:

```bash
docker compose down
```

**When to run:** After refactoring adapters, adding a new adapter, or changing the analysis pipeline — confirms real extraction + finding generation end-to-end. Prefer `demo/floci` for full coverage.

---

## MCP tools — keep AGENTS.md current

Any time you add, remove, or change an MCP tool in `src/server/index.ts`, update the tool reference section below to match:

- New tool → add a section with name, inputs, return shape, and when to call it
- Removed tool → delete its section
- Changed inputs or behavior → update the section
- New usage pattern → add it to "Recommended usage patterns"

The tool table in `README.md` (under "Using with Claude Code") must also be kept in sync.

## Source layout

Single flat package under `src/`. No workspace packages, no tsup, no monorepo tooling.

```
src/
  types.ts    shared type definitions
  core/       config, logger, cache
  graph/      graph engine
  adapters/
    aws/      extractors (dynamodb, logs, services — SQS/SNS/SSM/Secrets/Lambda/EventBridge/RDS/APIGateway/Cognito/Kinesis/MSK/ElastiCache/CloudFront, s3, metrics — CloudWatch runtime signals)
    db/       extractors (postgres, mysql, mongodb)
    iac/      extractors (terraform, CDK, CloudFormation — local file parsing)
  analyzers/  rule-based analyzers
  context/    AST scanners (ts-morph for TS/JS, scanner.py subprocess for Python; sql.ts normalizes SQL predicates)
              inputs.ts selects source paths without loading dependency ASTs
              incremental.ts retains per-file operations and dependency paths, not compiler projects
  server/     Fastify MCP server (@modelcontextprotocol/sdk, Streamable HTTP)
  cli/        CLI commands (loaded on demand; mcp-boot.ts holds the serve/stdio bootstrap)
```

Build: `pnpm build` → `tsc --noEmit false --outDir dist`
Typecheck: `pnpm typecheck` → `tsc`
Test: `pnpm test` → vitest, whole suite (~3s). CI runs `pnpm coverage`, which is
the same suite with instrumentation, so CI never runs it twice.

For narrower loops, vitest resolves affected tests from the import graph:
`pnpm test:staged` (tests reaching the staged files — this is what the
pre-commit hook runs) and `pnpm test:changed` (tests reaching the working-tree
changes). Both are development conveniences: a change to a widely imported
module such as `core/logger.ts` correctly pulls in the whole suite, and the full
suite is what gates CI and release regardless.

---

## MCP tool reference

Infrawise exposes 22 tools via MCP. Run `infrawise start` to analyze and write `.mcp.json` — your editor manages the server from there. For HTTP transport: `infrawise serve` starts the server at `POST http://localhost:3000/mcp`.

Every tool is annotated `readOnlyHint: true` and `openWorldHint: false` and carries a human-readable `title`: each answers from the analysis snapshot and none writes to infrastructure. In stdio mode, initialization and tool discovery do not load the snapshot or run analysis. The first infrastructure tool call loads the cache, or waits for one shared initial analysis when the cache is missing or expired; this initial analysis can read AWS or databases. After loading, tools answer from the snapshot without further cloud reads. File watching starts after that initial load, so it cannot replace unread cloud metadata with an empty snapshot. HTTP mode still loads before listening. The server also sends MCP `instructions` on connect (start with `get_infra_overview`, read `dataHealth` before trusting an empty result). A new tool must set `title` and `annotations: READ_ONLY`; the protocol test fails otherwise.

### `dataHealth` — on every response

Every tool response carries a `dataHealth` object with a fixed shape. Every key is always present; state lives in values, never in whether a key exists. `error` and `reason` are `null` rather than omitted, so nothing has to be inferred from absence.

| Field | Meaning |
|---|---|
| `analyzedAt` / `ageSeconds` | When the infrastructure was **read**, and how long ago. Not when the graph was rebuilt — editing code rebuilds the graph without re-reading AWS, and does not move this. |
| `suggestRefresh` | True past the configured threshold — 6h by default, tunable via `freshness.suggestRefreshAfterHours`. A coarse backstop only; judge `ageSeconds` against the question you are answering. |
| `refreshWith` | The command that refreshes: `infrawise analyze`. Always present, states how, never whether. |
| `requestedMaxAgeSeconds` / `withinRequestedAge` | Echoes the `maxAgeSeconds` you passed and whether the data meets it. Both `null` when you did not pass one. |
| `region` / `profile` | Which account context produced the snapshot. `null` when unknown. |
| `sources` | One entry per source this tool's answer rests on: `service`, `status` (`ok`/`failed`/`partial`/`disabled`), `error`. |
| `iac` | Whether `cdk.out` has been synthed since the analysis: `status` (`changed`/`unchanged`/`unknown`), `synthedAt`, `analyzedAt`, `reason`. |

**Reading it.** A source that is not `ok` means an empty result is "not read", not "none exist" — do not conclude a resource is absent, or that a queue has no DLQ or a secret has no rotation, from a response whose source failed. `get_table_schema` is the sharpest case: with a database listed as `failed` or `disabled`, `found: false` means "not looked for", not "no such table". An `iac.status` of `changed` means someone ran `cdk synth` after the analysis, so IaC-derived answers are behind; `unknown` means the check could not run and says nothing either way.

Pass `maxAgeSeconds` for point-in-time questions ("does queue X have a DLQ right now") and omit it for architecture questions where a day-old snapshot is fine. It is advisory — the answer comes back either way, with `withinRequestedAge` reporting whether it met the tolerance. Nothing re-reads AWS on a tool call — run `infrawise analyze` to refresh. Age is a proxy for drift, not drift itself: a three-day-old snapshot of an untouched account is accurate, a five-minute-old one taken before a `terraform apply` is not. Full treatment in [How Infrawise handles staleness](https://sidd27.github.io/infrawise/guides/how-infrawise-handles-staleness/); field reference in [Data freshness](https://sidd27.github.io/infrawise/reference/data-freshness/).

A running MCP server checks the cache on every tool call, so an `infrawise analyze` in another terminal is visible to the next call the assistant makes — no restart, no reconnect.

`get_graph_summary` additionally marks every node with `source` and `sourceStatus`, so a node from a partly-read source is distinguishable from one read cleanly.

Resource listings and findings cover resources that were actually extracted from your account. A queue, secret, or table that appears only as a code reference (for example `QueueUrl: process.env.QUEUE_URL`, which has no resolvable name) is kept in `get_graph_summary` with `placeholder: true` and excluded everywhere else — infrawise will not report "no DLQ" or "no rotation" for a resource whose configuration it never read.

### `get_infra_overview`

**Start here.** Compact snapshot of everything — counts, all services, high-severity findings.

No inputs required.

Returns: summary counts (tables, functions, queues, topics, secrets, lambdas, buckets), list of databases, services, and buckets, high-severity findings with recommendations, and a `configured` flag. Freshness and source health come from the `dataHealth` block every tool carries; on this tool `dataHealth.sources` lists every source rather than one tool's. When `configured` is false the server booted without an infrawise.yaml (e.g. a remotely hosted instance with no access to your cloud account or code) so every tool returns empty results; a `setupHint` then explains how to run infrawise locally.

**When to call:** At the start of any database or infrastructure task to understand what's in scope.

---

### `get_graph_summary`

Extracted graph: observed resource nodes, recognized code edges, all findings, and unresolved recognized references.

No inputs required.

Returns: extracted `nodes`, recognized `edges` (SQL edges carry value-free `sqlAccess` predicate metadata), `unresolvedReferences`, all `findings`, and summary counts. Read `dataHealth.codeCoverage` before interpreting missing edges.

**When to call:** When you need the full picture or are tracing relationships across multiple services.

---

### `get_table_schema`

Column-level schema for specific tables or collections, on demand. **Row data is never included.**

| Input | Type | Required |
|---|---|---|
| `tables` | string[] (1-20) | yes |

Returns: per requested name — `found` flag, and `matches` (short names like "orders" match "public.orders", case-insensitive; a name can match tables in multiple databases). Each match: databaseType, columns (name, dataType, nullable), primaryKeys, foreignKeys (column → referencesTable.referencesColumn — join paths), indexes (relational indexes carry ordered `columns`, `method`, `partial`, and `valid`; DynamoDB indexes carry `indexType`, `partitionKey`, `sortKey` and `projectionType`, so you can tell whether an index covers a query before writing it), DynamoDB partitionKey/sortKey/billingMode/provisionedThroughput, MongoDB estimatedCount. DynamoDB matches include a `costSignal` string when `billingMode` is `PROVISIONED` (no billing API — a config-level heuristic, not real utilization data). Unknown names return up to 5 `suggestions`.

**When to call:** After `get_infra_overview`, when you need column-level detail to write a SQL query, DynamoDB expression, or MongoDB filter for specific tables. This is the progressive-disclosure path for large databases — fetch only the schemas you need instead of dumping everything with `get_graph_summary`.

---

### `analyze_function`

Analyze a single function for infrastructure issues, including trigger event shapes.

| Input | Type | Required |
|---|---|---|
| `function` | string | yes |
| `file` | string | no — binds the result to one source file |

Returns: **resolvedLambda** (`{ lambda, confidence, handlerSource, handlerDrift }`) when the deployed Lambda name differs from the function name and the link was resolved from the deployed handler, the IaC declaration, or name normalization — this is how a Lambda deployed as `processOrders` still returns triggers when you ask about the `handler` function in `orders.ts`. `handlerSource` is `deployed` or `declared` and says which source established a `proven` link; `handlerDrift` is `in_sync`, `modified` (both handlers were read and disagree) or `not_checked` (only one was read). **candidateLambdas** when several Lambdas share one handler path (`index.handler` across a stack) so no single one can be attributed — `triggers` is then absent, not an empty array, and the candidates are named instead of guessing, **unresolvedLambdas** when no Lambda could be linked to this function at all — one entry per Lambda that was considered, with `reason` (`no_match`, `multiple_functions`, `multiple_lambdas`) and `candidates`, so an empty `triggers` reads as "refused" rather than "not deployed"; `no_match` also covers a deployment whose handler names code outside the scan, **matches** (one entry per source file defining a function with this name — file path, all services/tables accessed with edge types under `accesses`, and **missingPermissions**: AWS service names the function accesses in code but the execution role does not allow, present only when IAM data is available), **ambiguous: true** when more than one file matched — `accesses` is then absent from every entry rather than empty, **fileMatched: false** with **requestedFile** and **availableFiles** when a `file` was given that matched nothing (`matches` is omitted, never filled with every candidate), **triggers** with correct handler event shape (e.g. `event.Records[0].body` for SQS), `batchSize` and `reportsBatchItemFailures` on batch-polling triggers, EventBridge rule name and event pattern when the trigger is EventBridge, related findings, deduplicated recommendations.

`found: false` with `reason: "not_in_recognized_graph"` means no recognized operation or Lambda node was found, not that the source function does not exist. Check code source health and coverage limitations.

Function nodes are file-scoped, so one name can legitimately match several files. Every candidate is returned rather than the first, so a same-named function in a scratch or experiments directory never silently stands in for the real one.

Pass `file` to bind the answer to the file you are editing. It matches a stored path exactly, or as a trailing fragment on a path-segment boundary — a bare `orders.ts` resolves against the absolute path the scanner recorded, while `ders.ts` does not. Path separators are normalized first; matching is case sensitive. Binding to exactly one file returns that entry alone with its `accesses` and no `ambiguous` flag, and the Lambda link, `triggers`, and `missingPermissions` are resolved for that file's function only — so `handler` in `orders.ts` and `handler` in `users.ts` each get their own Lambda's triggers instead of both being named as `candidateLambdas`.

While `ambiguous` is true, `accesses` is withheld from every entry — absent, not an empty array — so a refusal to attribute edges cannot be misread as a function that touches nothing. Re-call with `file` set rather than guessing between entries.

**When to call:** When writing or reviewing a Lambda handler — always call this first to get the correct event shape for the trigger source, confirm IAM permissions cover the services the function calls, and get all findings scoped to this function. Also use when a function touches a database, queue, or other service. When `ambiguous` is true, re-call with `file` set to the path you are editing; when `fileMatched` is false, retry with one of the returned `availableFiles`.

---

### `suggest_gsi`

Ready-to-use GSI definition for a DynamoDB table.

| Input | Type | Required |
|---|---|---|
| `table` | string | yes |
| `attribute` | string | yes |

Returns: `alreadyIndexed` plus either `existingIndex` (name, indexType, partitionKey, sortKey, projectionType) when an index on the table is already keyed on that attribute, or a proposed `index` (name, partition key, projection type, billing mode) with rationale and recommendation.

**When to call:** When a query pattern needs a GSI that doesn't exist, or analyzer flags a missing GSI. When `alreadyIndexed` is true, use `existingIndex.name` as the `IndexName` in your Query rather than creating a second index — a duplicate GSI costs write capacity on every write to the table.

---

### `postgres_index_suggestions`

Exact `CREATE INDEX` SQL for a PostgreSQL table column.

| Input | Type | Required |
|---|---|---|
| `table` | string | yes |
| `column` | string | yes |

Returns: `CREATE INDEX CONCURRENTLY` statement, rationale, partial index variant, ANALYZE reminder.

**When to call:** When analyzer flags a missing index, or writing a query that filters on a column.

---

### `suggest_mongo_index`

Exact `createIndex` command for a MongoDB collection field.

| Input | Type | Required |
|---|---|---|
| `collection` | string | yes |
| `field` | string | yes |

Returns: `db.collection.createIndex(...)` command, compound variant, text variant, explain query.

**When to call:** When a collection query lacks an index or a collection scan is flagged.

---

### `mysql_index_suggestions`

Exact `ALTER TABLE ADD INDEX` SQL for a MySQL table column.

| Input | Type | Required |
|---|---|---|
| `table` | string | yes |
| `column` | string | yes |

Returns: `ALTER TABLE ... ADD INDEX` statement, composite variant, EXPLAIN guidance.

**When to call:** When analyzer flags a missing MySQL index or full table scan.

---

### `get_queue_details`

All SQS queues with operational metadata.

No inputs required.

Returns: per-queue — name, provider, DLQ status, encryption, isFifo (bool), visibilityTimeoutSec, approximate message count, retention days, oldestMessageAgeSec (only when runtime signals are enabled), findings.

**When to call:** When reviewing messaging architecture, debugging backlogs, checking DLQ coverage, or verifying that the queue's visibility timeout is at least 6× the consumer Lambda's timeout (mismatches cause duplicate processing). A queue with no DLQ and the default 4-day retention is flagged separately: that window is the only thing between a failure and silent deletion. When `isFifo` is true, all `SendMessage` calls must include a `MessageGroupId` — omitting it causes a runtime error.

---

### `get_topic_details`

All SNS topics with subscription metadata and filter policies.

No inputs required.

Returns: per-topic — name, provider, subscription count, encryption status (`null` for a Kafka topic discovered in code: an AST scan cannot observe broker TLS), `producers` and `consumers` (function names that publish to / subscribe from the topic, from the code scan), filterPolicies (array of `{ subscriptionArn, protocol, requiredAttributes, scope }`). `requiredAttributes` lists the message attribute keys that subscription's filter policy requires — any publish call missing these attributes will have its message silently dropped by that subscription.

**When to call:** Before writing any SNS publish code to know which message attributes are required. Also when reviewing event fan-out patterns or subscription coverage.

---

### `get_secrets_overview`

All Secrets Manager secrets — names, rotation status, and key names inferred from application code. **Values are never included** — infrawise never calls `GetSecretValue`; key names come from static analysis of code that parses the secret (e.g. `JSON.parse(res.SecretString).password` or `json.loads(response['SecretString'])['password']`), not from AWS.

No inputs required.

Returns: per-secret — name, provider, rotation enabled, rotation interval days, `referencedKeys` (key names accessed in code, `[]` if none detected), findings.

**When to call:** When checking which secrets exist, whether rotation is configured, or before writing code that reads a secret — use `referencedKeys` to get the exact key name instead of guessing `secret.password` vs `secret.passwd`.

---

### `get_parameter_overview`

All SSM Parameter Store parameters — names, types, tiers only. **Values are never included.**

No inputs required.

Returns: per-parameter — name, provider, type (String/SecureString/StringList), tier (Standard/Advanced).

**When to call:** When checking which config parameters exist for a service.

---

### `get_lambda_overview`

All Lambda functions with configuration metadata and event source triggers.

No inputs required.

Returns: per-function — name, runtime, memory (MB), timeout (sec), env var key names (values never included), **roleArn** (execution role ARN), **handler** (the handler the deployment runs; absent when never read or when the function is an image), **declaredHandler** (the handler the IaC declares for it, when one was found), **reservedConcurrency** (a number when set, `null` when read and unset, absent when never read — only fetched for functions on a poll-based trigger), **unresolvedLink** (present only when no linker could attribute the Lambda to one source function: `reason` is `no_match` (nothing in the scanned code matched, including when the read handlers point at code the scan does not contain), `multiple_functions` with the candidate function node ids, or `multiple_lambdas` with the other Lambda names that normalize to the same key — `checkout-handler-prod` and `checkout-dev` both reduce to `checkout`, so neither is linked rather than both linking to the same file; absent means linked or never attempted), **triggers** (type, source name, correct handler event shape — includes S3 bucket notifications — plus `batchSize` and `reportsBatchItemFailures` for batch-polling sources), recentThrottles/recentErrors (only when runtime signals are enabled), `costSignal` (present when memory is 3008 MB+ and runtime signals are off — not enough evidence for a Finding, so it's advisory only; when signals are on and throttles are 0, this becomes a low-severity Finding instead, see `findings`), findings.

**When to call:** When reviewing Lambda config, checking for default memory (128 MB), high timeouts, or understanding what triggers each function and what event shape to use in the handler. S3-triggered Lambdas show `event.Records[0].s3.object.key` as the event shape.

---

### `get_eventbridge_details`

All EventBridge rules with schedule/event pattern and target functions.

No inputs required.

Returns: per-rule — name, state (ENABLED/DISABLED), scheduleExpression (for rate/cron rules), eventPattern (for event-driven rules), target Lambda function names.

**When to call:** When checking what schedules or events trigger which Lambda functions, or reviewing EventBridge rule coverage.

---

### `get_s3_overview`

All S3 buckets with versioning status, encryption, public access configuration, and security findings.

No inputs required.

Returns: per-bucket — name, provider, versioned, encrypted, publicAccessBlocked, findings. The three flags are `true`/`false` when read, and `null` when the sub-resource call failed — "not read", never "not configured". S3 answers "no encryption configured" and "no public access block" with an error rather than an empty body, so those two specific errors are reported as `false`, which is a fact rather than an absence. Buckets are listed with full pagination; no cap.

**When to call:** When checking which S3 buckets exist, reviewing bucket security posture, or before writing S3 upload/delete handlers. Check public access blocked status before assuming bucket contents are private.

---

### `get_api_routes`

All API Gateway APIs (REST, HTTP, WebSocket) with their routes and Lambda integrations.

No inputs required.

Returns: per-API — name, type (REST/HTTP/WEBSOCKET), routes (method, path, lambda name). Lambda name is null when the route has no Lambda integration. APIs, their routes, and their integrations are all listed with full pagination; no cap — so a null lambda name is a route with no integration, never one whose integration fell off the end of a page.

**When to call:** Before writing any API handler to confirm which Lambda backs a route, or when reviewing API surface area. Also use to check for routes with no Lambda integration (null lambda) that may need wiring.

---

### `get_log_errors`

CloudWatch log group metadata. **Log message bodies are never requested.** The legacy tool name is retained for compatibility.

| Input | Type | Required |
|---|---|---|
| `logGroup` | string | no — filters by name substring |

Returns: per-log-group — name, retention days, `errorCount: null`, `topErrorPatterns: []`, `errorsObserved: false`. Null means not observed, never zero errors.

**When to call:** When checking log retention policies. Do not use to diagnose runtime errors or infer error frequency.

---

### `get_stack_outputs`

Stack outputs and cross-stack exports parsed from local IaC files.

No inputs required.

Returns: per-output — name, description, exportName (CFN/CDK `Export.Name`), raw value expression, source (terraform/cloudformation/cdk), file path, and `stale` / `staleReason` when the output came from a CDK template that is no longer current.

CDK staleness is resolved against `cdk.out/manifest.json`, which `cdk synth` rewrites on every run and which lists exactly the stacks the app instantiates today (in every CDK language). A `*.template.json` the manifest does not reference is an orphan from a deleted or renamed stack: its **resources are excluded entirely** so deleted infrastructure never reaches the graph or the drift analyzer, while its outputs are kept and flagged, so a dead cross-stack export is visible rather than silently missing. A template whose mtime lags the newest template in `cdk.out` by more than an hour is flagged too (weaker signal — resources are kept), since `cdk synth` rewrites every template each run. With no readable manifest, no cross-check is possible and nothing is flagged.

**When to call:** When wiring cross-stack references (`Fn::ImportValue`, `terraform_remote_state`) or when you need the exported name of a resource defined in another stack. Not for live resource attributes — outputs come from local IaC files, not the deployed stack. Never rely on an output marked `stale` without re-running `cdk synth`.

---

### `get_cognito_overview`

All Cognito user pools with app client configuration. **Client secret values and user data are never included.**

No inputs required.

Returns: per-pool — name, id, mfaConfiguration, clients (clientName, clientId, authFlows, oauthFlows, oauthScopes, callbackUrls, generatesSecret, token validity + units).

**When to call:** Before writing any Cognito sign-in, sign-up, or token-refresh code — use an allowed auth flow, and send `SECRET_HASH` when `generatesSecret` is true.

---

### `get_stream_details`

All Kinesis data streams and Amazon MSK clusters.

No inputs required.

Returns: streams (name, status, shardCount, retentionHours, encrypted, mode PROVISIONED/ON_DEMAND) and kafkaClusters (name, state, clusterType, kafkaVersion, brokerNodes).

**When to call:** When writing Kinesis producer/consumer code, checking capacity mode before PutRecord calls, or reviewing streaming architecture. For Kafka topic-level producer/consumer mappings from application code, use `get_topic_details` instead.

---

### `get_cache_overview`

All ElastiCache clusters. **Cached data is never read or included.**

No inputs required.

Returns: per-cluster — id, engine, engineVersion, nodeType, numNodes, transitEncryption, atRestEncryption, replicationGroupId, automaticFailover, `costSignal` (present when numNodes > 3 — no billing API, just a node-count heuristic), findings.

**When to call:** Before writing cache client code (TLS required when transit encryption is on — `rediss://` for Redis) or when reviewing cache availability and security posture.

---

### `get_cloudfront_overview`

All CloudFront distributions with their origins and cache behaviors.

No inputs required.

Returns: per-distribution — id, comment, domainName, aliases, enabled, origins (id, domainName, originType `s3`/`custom`, originPath, and `api` — the API Gateway name resolved from an `<apiId>.execute-api.*` origin domain), behaviors (pathPattern, origin, originDomain, cachePolicy resolved to its name, viewerProtocolPolicy, allowedMethods, isDefault), findings.

Behaviors are returned in CloudFront match order: ordered cache behaviors first, the default behavior (`pathPattern: "*"`, `isDefault: true`) last. The first pattern that matches a request path wins, so read the list top-down to answer which behavior serves a path.

**When to call:** To answer which distribution and behavior serves a given path and which origin it hits, before changing a path-based routing rule, or when reviewing edge caching and HTTPS enforcement across a front door that fans out to several APIs.

---

## Recommended usage patterns

**Large repository scanning:** TS/JS source paths feed a lazy async generator consumed sequentially in batches of up to 32 files or 512 KiB; a larger supported file runs alone. Compiler dependencies, standard libraries, declaration files, dependency directories, and common build outputs are excluded before AST creation. Each batch forgets its ASTs. Files above 2 MiB produce partial code source health with their paths, retaining readable operations; `check` exits 2 unless incomplete analysis is explicitly allowed. Run `pnpm test:memory` to exercise full/incremental scanning and the real CLI under a 256 MiB heap. Operations and graph memory still grow with extracted data. MCP tool inputs and shapes and emulator finding counts are unchanged.

**During a coding session:** `serve` and `serve --stdio` batch source saves for two seconds. After the first refresh initializes a scanner, only changed files and transitive TS/JS importers are rescanned; import paths are re-indexed only for changed files, since their importers' paths have not changed. Python scans receive the changed file paths. Deletions remove old operations, and saves during an active refresh are queued. A `tsconfig*.json` change rebuilds the scanner. IaC extraction, graph construction, and analyzers still run in full against cached cloud metadata, so the MCP tool contracts and expected emulator findings counts are unchanged. Run `infrawise analyze` to re-read infrastructure.

**Tracing a request path through a CloudFront front door:**
1. `get_cloudfront_overview` → find the first behavior whose pathPattern matches, read its origin
2. `get_api_routes` → when that origin resolves to an API, confirm the route and its Lambda
3. `analyze_function` on that Lambda → trigger event shape and findings

**Before writing a query:**
1. `get_infra_overview` → understand what tables/services exist
2. `analyze_function` on the relevant function → check existing patterns
3. `suggest_gsi` or `postgres_index_suggestions` if an index is needed

**Before writing an SNS publish call:**
1. `get_topic_details` → check for filter policies on the target topic
2. Include all `requiredAttributes` as `MessageAttributes` in the publish call — missing any will silently drop the message for that subscription

**Text-to-SQL / query-writing agents (large databases):**
1. `get_infra_overview` once per session → compact table inventory (names + database type); it also reports data health, including how long ago the infrastructure was read
2. When the task needs specific tables: `get_table_schema` with just those names → columns, types, PKs, FKs for joins
3. Never dump the full schema into the prompt — `get_graph_summary` is the escape hatch, not the default

**Before writing Cognito auth code:**
1. `get_cognito_overview` → check the app client's allowed auth flows
2. Use one of the allowed flows; include `SECRET_HASH` when `generatesSecret` is true

**Reviewing an entire service:**
1. `get_graph_summary` → full graph
2. Review high-severity findings
3. `analyze_function` for each flagged function

**Infrastructure health check:**
1. `get_infra_overview` → high-severity findings
2. `get_queue_details` → missing DLQs, visibility timeout mismatches
3. `get_secrets_overview` → rotation disabled
4. `get_lambda_overview` → default memory / high timeout
5. `get_s3_overview` → public access verify, missing versioning/encryption
6. `get_api_routes` → route-to-Lambda coverage
7. `get_log_errors` → log group retention metadata

## What infrawise never does

- Never reads secret values or parameter values
- Never reads Cognito user data or client secret values
- Never reads cached data from ElastiCache
- Never reads raw log messages
- Never writes to AWS or your database
- Never executes DDL
- No telemetry — everything stays local

## Analysis confidence contract

`check`: exit 0 means no blocking findings and no failed/partial sources; exit 1 means blocking findings; exit 2 means incomplete extraction or analyzer failures. `--allow-incomplete` permits exit 0 for incomplete reads only when there are no blocking findings. Code and IaC scan failures participate in source health.

`dataHealth.codeCoverage` always reports scope `recognized_patterns_only`, recognized operation count, unresolved reference count, unsupported SQL count, and limitations. Counts are null when no coverage record exists. `get_graph_summary.unresolvedReferences` identifies recognized accesses whose resource is unresolved. These are not a complete inventory of undetected code paths.

`get_table_schema` relational indexes include ordered `columns`, `method`, `partial`, and `valid`. Missing-index findings compare simple SQL equality/range predicates with usable leading columns. Unsupported predicates, partial/expression indexes, and unknown legacy index metadata are not proof of absence; request EXPLAIN rather than claiming a proven sequential scan. Python SQL predicates use the same normalization as TS/JS and do not retain literal values.

`freshness.refreshIntervalMinutes` optionally schedules full background analysis after snapshot loading, 1–1440 minutes, disabled by default. Refreshes are serialized with source updates and pause after config changes until restart. This reduces age but does not detect actual drift; use `infrawise analyze` after deployments. These changes do not add MCP tools or alter the seeded LocalStack/Floci infrastructure findings counts; rerun demos to verify extraction.

Assistant evaluations live in `evals/`, with the scorer in `scripts/evaluate-assistant.mjs`; performance fixtures are generated by `scripts/benchmark.mjs`. The assistant workflow is `docs/assistant-workflow.md`. Keep fixture results separate from real-model measurements.

`dataHealth.codeCoverage.refreshError` reports a failed session refresh while the previous graph is retained; a successful refresh or new snapshot clears it. If Python scanning fails during full analysis, TS operations are retained with source `code` marked partial, and CI exits 2 by default.

Incomplete runtime metric reads are recorded in source health and block `check` by default; they are not interpreted as zero activity.
