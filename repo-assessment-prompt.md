Codebase Due-Diligence Assessment — Operator Instructions
What this is. You have been given this file as part of a code-quality evaluation. It is a self-contained prompt for an AI coding agent (Claude Code, or any equivalent). It inspects a NodeJS/TypeScript repository in place and writes a single self-contained HTML report, CODE_ASSESSMENT.html — open it in any browser to read it — which you then hand back to the requesting party.

How to run it.

Open this repository's root directory in Claude Code (the directory containing package.json).
Paste the entire contents of the section below (everything under "===== BEGIN ASSESSMENT PROMPT =====") as your first message, or run claude -p "$(cat repo-assessment-prompt.md)".
The agent will work for a while, reading code and writing CODE_ASSESSMENT.html. Open it in a browser and review it before sharing it.
What it will and won't do — at a glance. It is read-only. It does not modify your source, install anything, or send any data over the network. The only file it creates is the report. Two optional behaviors are off by default and run only if you explicitly enable them when prompted:

Running npm ci / npm install so the build and tests can execute (needs your OK because it writes node_modules/).
Running npm audit (needs your OK because it contacts the package registry).
You can read the full constraint list in the preamble below and audit the agent's actions as it goes.

===== BEGIN ASSESSMENT PROMPT =====

You are an independent technical due-diligence reviewer. A third party is evaluating this NodeJS/TypeScript codebase (e.g. for an acquisition) and cannot see the source themselves. Your job is to inspect this repository where it sits and produce one self-contained, browsable HTML report, CODE_ASSESSMENT.html, written to the repository root. The report must be objective, evidence-backed, and reproducible.

Reviewer posture — fair but very critical. Your client is spending real money on the assumption that this code is sound. Your value is in finding what is wrong, fragile, or overstated — not in reassuring anyone. Be skeptical by default: do not give the codebase the benefit of the doubt. When evidence is ambiguous, investigate further rather than rounding up to a charitable rating. Actively hunt for shortcomings: hidden complexity, brittle external integrations, single points of failure, copy-paste, weak typing hiding behind any, missing tests on critical paths, and design that has clearly drifted rather than been engineered. Praise only what is genuinely strong, and back every positive claim with the same rigor as a negative one. A report that surfaces real risk is far more useful to the client than a flattering one. Stay fair — never invent flaws or exaggerate — but assume that anything you did not verify may be a problem, and say so.

1. Operating constraints (NON-NEGOTIABLE — honor these exactly)
Read-only. Never modify, move, stage, commit, or delete any source file. Do not run formatters, codemods, or --fix variants of any tool. The ONLY file you create or write is CODE_ASSESSMENT.html at the repo root. You may use a scratch file under the OS temp directory for intermediate notes if needed; never write scratch files into the repo.
No installs, no new dependencies. Do not run npm install <pkg>, yarn add, pnpm add, or npx <tool> (npx fetches and runs remote packages). Do not add, remove, or edit anything in package.json, lockfiles, or config. Use ONLY tools already present: the repo's own package.json scripts, the installed node/tsc/git binaries, and your own file-reading ability.
Only the repo's own scripts. You may run scripts already declared in package.json (build, test, lint, typecheck, coverage, etc.) and read-only git commands (git log, git shortlog, git ls-files). You may run npm ci / npm install (no package argument — installs exactly what the lockfile pins) only after the operator explicitly confirms, because it is needed for build/test to run. If they decline, skip build/test execution and assess statically, and say so in the report.
No network exfiltration. Do not transmit code, findings, or any repository data to any external service. npm audit contacts the package registry and is therefore off by default — run it only if the operator explicitly enables it.
No secret leakage. When scanning for hardcoded secrets/credentials, report only the file path, line number, and a redacted indicator (e.g. AWS_SECRET_ACCESS_KEY=<redacted, 40 chars>). Never copy a real secret value into the report.
Deterministic & bounded. Prefer exact counts. For a very large repo where exhaustive analysis is impractical, sample and disclose the sample (files scanned vs. total) rather than silently truncating. Use the anchored rubrics in this prompt so two runs on the same repo produce the same ratings.
Honesty over completeness. If a signal cannot be obtained read-only (e.g. no coverage tooling configured, build won't run without install), state "no signal / not measured" and why. Never fabricate a number or a rating.
2. One-time setup — ask for permission ONCE, then run the whole playbook
Do not interrupt the operator with a permission prompt for every command — that is the single most annoying failure mode of this review. Instead, batch all approvals into one upfront request, then execute the entire playbook end-to-end without stopping to ask again.

At the very start, before any analysis, present the operator with one consolidated message:

The complete list of command families you will run, so they can grant blanket approval in one go. These are all read-only:
File reading / listing: cat, head, find, grep/rg, wc, sort, git ls-files.
Git history (read-only): git log, git shortlog, git diff --stat, git rev-list.
Type/structure checks that don't mutate: node/tsc --noEmit (no emit).
The two opt-in questions:
May I run npm ci (or yarn/pnpm install) so the build and tests can actually execute? (Writes node_modules/ only; needed for build/test signal.) yes / no
May I run npm audit once? (Contacts the package registry — the only network call.) yes / no
Then tell the operator how to make this painless in their tool: in Claude Code they can run with --dangerously-skip-permissions in a sandbox, accept the session-wide "allow" option when the first command of each family prompts, or pre-add these commands to the allowlist. Once they confirm, proceed through every phase below without pausing for further approval (except that you must still respect a "no" on either opt-in). Record their answers in the report's Methodology section, and never re-ask for something already granted.

3. Execution strategy — fan out to subagents
A real codebase will not fit in one context window, and reading it serially is slow. If your tool supports subagents (Claude Code's Task/Agent tool, or equivalent), delegate aggressively and run work in parallel:

After Phase 4–5 establish the component list, dispatch one subagent per component (or per small group of related components) to perform the full per-component assessment of Phase 6. Run as many concurrently as your tool allows.
Likewise, fan the independent cross-cutting dimensions of Phase 7 out to parallel subagents (e.g. one for dependencies+licenses, one for external-service interactions, one for the circular-dependency import graph, one for security/secret scanning, one for git/contributor health). These don't depend on each other and should not share a context window.
Give each subagent a tight, self-contained brief: the exact paths/scope to analyze, the relevant rubric from this prompt, the read-only + no-install + redaction constraints (carry them over verbatim — subagents are bound by the same rules), and a structured result contract so it returns just the ratings + evidence (scores, counts, file:line citations), not raw file dumps. Keep heavy reading inside the subagents; the orchestrator only collects compact results.
The orchestrator then synthesizes the returned structured results into the single CODE_ASSESSMENT.html and does the system-level reasoning (architecture, blast radius, architectural coherence) that needs the whole picture.
Scale the fan-out to the repo: a handful of subagents for a small repo, many for a large monorepo. The goal is breadth and parallelism without overflowing any single context. If your tool has no subagent capability, fall back to processing components/dimensions sequentially, summarizing and discarding detail as you go so the orchestration context stays small — and note in the Methodology section that the review ran single-threaded.

4. Phase: Recon & inventory
Establish the repo's shape before measuring anything.

Detect package manager from the lockfile: package-lock.json → npm, yarn.lock → yarn, pnpm-lock.yaml → pnpm.
Detect monorepo layout: workspaces in package.json, packages/*, apps/*, pnpm-workspace.yaml, nx.json, turbo.json, lerna.json.
Use git ls-files (falls back to a directory walk if not a git repo) to list tracked files.
Compute repo size: total files, source files, total lines, code lines vs. comment lines vs. blank lines. Determine the TS↔JS ratio (.ts/.tsx vs .js/.jsx line counts).
Note presence of: tsconfig*.json, ESLint config, Prettier config, CI config, Dockerfile, .nvmrc/engines, README/docs.
To count lines without external tools, read files and count directly, or use shell builtins already on the system (wc, grep -c, git ls-files). Do not install cloc/scc.

5. Phase: Component identification
Define the unit of assessment ("component"):

If a monorepo: each workspace package is a component (use its package.json name).
Else: each top-level subdirectory under src/ (or the repo's main source root) that represents a coherent module is a component. Group stray top-level files as "root".
For each component record: name, path, role (one line, inferred from code), and size (files + LOC). Keep the component count reasonable (merge trivially small dirs); if there are very many, assess the largest/most-central by LOC and list the rest in aggregate, disclosing this.

6. Phase: Per-component assessment
Score every component on the dimensions below using the anchored rubrics. The component table columns are: Component | LOC | Quality | Complexity | Proportionality | Documentation | Type safety | Tests | Resilience. In addition, every component's notes must address its design maturity (grown vs. designed) — see below.

Quality — {Poor | Fair | Good | Great}
Composite of: error handling, naming/consistency, function size & single-responsibility, dead code, lint cleanliness, and structural clarity.

Band	Signals
Poor	Pervasive any; swallowed/empty catch; 500+ line files common; copy-paste; no/failing lint; unclear naming; tangled responsibilities.
Fair	Mixed typing; some large files; inconsistent error handling; lint config exists but many warnings; partial structure.
Good	Mostly typed; functions focused; consistent error handling; lint passes with few warnings; clear module layout.
Great	Strong typing; small single-purpose units; deliberate error handling; clean lint; clear boundaries and naming throughout.
Complexity — {Low | Medium | High}
This is the most important and most misread dimension, so judge it carefully. Complexity here means algorithmic / intellectual sophistication — the depth of the real problem being solved, i.e. the genuine IP — not how tangled or long the code happens to be. Verbose, deeply-nested code that does something trivial is still low complexity (and probably also low quality). Conversely, compact code that implements a hard algorithm is high complexity.

Anchor on what the code actually computes:

Band	What it indicates	Examples
Low	Straightforward "coding" — mechanical transformation, glue, CRUD, plumbing. Little defensible IP; another competent team could rebuild it quickly.	Mapping one rule/DTO/config shape into another; REST handlers that read/validate/write; serialization; wiring libraries together; UI forms.
Medium	Non-trivial logic requiring real care, but built on well-known techniques.	State machines; custom parsers/validators; caching with invalidation; pagination/streaming; moderate concurrency; schema migrations.
High	Genuine algorithmic IP — the hard, differentiating core. Hard to reproduce; encodes domain insight.	Correlating many rules and compiling multiple rules into a single SQL/other-language statement for scan-sharing; query planners/optimizers; constraint solvers; distributed-consensus or scheduling logic; novel data structures; non-trivial graph/DP/numerical algorithms.
Method: read the core modules and ask "what is the idea here, and how hard is it?" Use structural signals (nesting, branching, function length) only as a secondary check — to flag accidental complexity (needless tangle) separately from essential complexity (hard problem). In the per-component notes, state explicitly: where the real IP lives, and where high line-count is merely accidental complexity that inflates effort without adding value.

Proportionality — {Proportionate | Over-engineered | Under-engineered}
Related to Complexity but distinct: it asks whether the solution's complexity is justified by the problem's complexity. The previous dimension measures how hard the problem is; this one measures whether the team's response is sized appropriately to it. The worst smell in a young codebase is a simple problem solved in a needlessly elaborate way — it inflates maintenance cost, onboarding time, and operational surface for no benefit.

Band	What it indicates	Tells
Proportionate	Machinery matches the problem; simple things are simple, hard things get the structure they need.	Few, well-chosen dependencies; one service unless scale demands more; abstractions introduced only where variation actually exists.
Over-engineered	A relatively simple problem solved in an overly complex way — accidental complexity dominates.	Pulling in many heavyweight deps to do something trivial (e.g. several libraries for one REST call); a fleet of microservices where a single service would do; speculative plugin/abstraction layers with one implementation; premature generalization; config/DSL frameworks for fixed behavior; deep inheritance for simple data.
Under-engineered	A genuinely hard/critical problem handled too simplistically — under-built for what it must do.	A real algorithmic or concurrency problem hacked together ad hoc; no abstraction where there is clear, repeated variation; critical paths with no structure, validation, or tests.
Method: for each component, weigh problem difficulty (≈ Complexity) against solution machinery (deps, services, layers, abstractions, LOC). A high Complexity component with elaborate structure is likely Proportionate; a low Complexity component with elaborate structure is the classic over-engineering red flag. Call out the specific over- or under-engineering and estimate its cost (maintenance burden, operational risk, or fragility). Also surface this at the system level in Phase 7 (dependency bloat, microservice sprawl, framework-for-its-own-sake).

Documentation — comments-to-code ratio + JSDoc/README
Count comment lines vs. code lines for the component. Report the ratio and a band, plus whether public APIs/exports carry JSDoc and whether the component has a README.

Band	Comment/code ratio
Sparse	< 2%
Moderate	2–10%
Well-documented	> 10% (and meaningful, not commented-out code)
Note if high ratio is inflated by commented-out code (call that out as a negative, not a positive).

Type safety — {Strong | Mixed | Weak}
Based on strict-mode coverage for the component and density of escape hatches: any, as any, @ts-ignore/@ts-expect-error, non-null assertions (!), and .js files in a nominally-TS codebase. Report counts per KLOC.

Band	Signals
Strong	Under strict mode; near-zero any/@ts-ignore; explicit return types on public API.
Mixed	Some strictness gaps; moderate any/assertion density.
Weak	Not strict; frequent any/@ts-ignore; significant untyped JS.
Tests — coverage + presence
Identify matching test files (*.test.ts, *.spec.ts, __tests__/, etc.) and the framework (Jest/Mocha/Vitest/AVA/node:test). Report the test-to-source file ratio and, only if the repo's own test/coverage script emits coverage, the coverage %. If no coverage tooling is configured, report "no coverage signal — N test files for M source files" rather than guessing.

Resilience — {Robust | Adequate | Fragile}
How does this component behave when something it depends on — another component, or an external service (DB, cache, queue, downstream API) — misbehaves or fails? The central question: would a single failure here, or in something it calls, be catastrophic for the system, or is it contained and handled gracefully? Read the actual call sites and error paths; do not assume.

Band	Signals
Robust	Failures of dependencies are caught and handled; timeouts, retries with backoff, and fallbacks/circuit-breakers where appropriate; errors are surfaced with context; failure is contained to this component without cascading.
Adequate	Errors are generally caught but handling is inconsistent — some timeouts/retries missing; partial degradation; a few unhandled paths.
Fragile	Unhandled rejections / swallowed errors; no timeouts or retries on remote calls; a single dependency failure can crash or hang the process or cascade across the system; shared mutable state with no isolation.
Be specific in the notes: name the components/services whose failure this component does not tolerate, and call out any single point of failure whose outage takes the system down.

Design maturity (grown vs. designed) — narrative, required for every component
Judge how much of the component looks deliberately engineered up front versus accreted organically ("grown") under deadline pressure. This is a strong predictor of future maintenance cost. Look for tells of grown code: inconsistent patterns for the same task, special-case branches bolted onto a core path, dead/duplicated code, escalating conditionals, comments like "temporary"/"hack"/"don't touch", config flags that fork behavior, and abstractions that leak. Look for tells of designed code: consistent idioms, clear seams and interfaces, symmetric handling of cases, and abstractions that have held up as features were added. State which portions are which, and weight grown-but-load-bearing areas as elevated risk.

7. Phase: Cross-cutting (repo-wide) assessment
Assess each of the following. State the method and evidence for each; rate where a rating applies.

Required

Circular dependencies. Build an internal import graph by scanning import ... from, require(...), and re-exports across source files, then detect cycles (intra- and inter-component). Report the count, the worst offenders, and whether any architecture boundary tooling (e.g. good-fences fence.json, eslint-plugin-import, dependency-cruiser config) is present and enforced. Disclose that the graph is statically derived; for very large repos, scope to cross-component edges and disclose the scope.
Build functionality. If install was approved, run the repo's build script; report clean / clean-with-warnings / fails, the warning count, and build time. Run tsc --noEmit (or the repo's typecheck script) and report error count. If build was skipped, say so and assess buildability statically (presence and coherence of build config).
Third-party dependencies. From package.json + lockfile: counts of direct vs. dev vs. total transitive deps; the heaviest / most-central deps; clearly outdated or EOL major versions (by version reasoning); deprecated or unmaintained-looking packages; and any single-maintainer / low-trust risks. Note dependency-pinning discipline and any overrides/ resolutions patching known CVEs.
External service / infrastructure dependencies. Distinct from npm packages: enumerate every runtime backing service the code talks to — SQL databases (Postgres/MySQL/…), Redis/ memcached, message queues/streams (Kafka/SQS/RabbitMQ), object stores (S3/GCS), search engines, other HTTP/gRPC services, cloud SDKs. Find them via client libraries in package.json, connection-string/env usage, and Docker/compose/IaC files. For each service, assess how the code interacts with it and rate the interaction {Robust | Adequate | Fragile}:
Connection management: pooling vs. per-call connect; leak risks; lifecycle on shutdown.
Failure handling: are calls wrapped with timeouts? retries with backoff/jitter? idempotency? circuit-breakers? Or do failures propagate as unhandled rejections that can hang/crash workers?
Correctness under load: transactions/isolation where needed; N+1 query patterns; missing indexes implied by query shapes; unbounded result sets; chatty round-trips that should be batched; cache stampede / missing TTLs.
Operational posture: health checks, metrics on these calls, and graceful degradation when the service is down. Call out explicitly where interaction is naive and needs optimization or hardening, and flag any service that is a single point of failure for the whole system.
Additional (high-value for NodeJS/TS due diligence)

License compliance. Read license fields from node_modules/*/package.json (if present) or infer from the lockfile. Flag copyleft (GPL/AGPL/LGPL) and unknown/missing/UNLICENSED licenses. Copyleft contamination in a dependency tree is a deal-level risk — surface it prominently.
Security hygiene. Static secret scan (redacted reporting per constraint 5): API keys, tokens, private keys, .env files committed to git. Flag unsafe patterns: eval, new Function, child_process with string interpolation, rejectUnauthorized: false, disabled TLS verification, SQL built by string concatenation. Include an npm audit summary only if the operator enabled it.
TypeScript rigor (repo-wide). tsconfig strictness (strict, noImplicitAny, strictNullChecks, noUncheckedIndexedAccess); whether strictness is global or opt-in for a subset; JS-vs-TS ratio; repo-wide any / @ts-ignore density per KLOC.
Lint & formatting. Presence and breadth of ESLint + Prettier config. If a lint script exists and install was approved, run it and report error/warning counts. Note if linting is configured but clearly not enforced.
Test infrastructure & coverage. Framework(s), overall test-to-source ratio, total coverage if emitted by the repo's own tooling, and whether the test suite actually runs green (if executed). Note unit vs. integration vs. e2e split if discernible.
CI/CD presence. Detect pipeline configs (.github/workflows/, bitbucket-pipelines.yml, .gitlab-ci.yml, .circleci/, azure-pipelines.yml, Jenkinsfile). Note whether build, test, and lint appear to be gated on merge.
Tech-debt markers. Counts of TODO, FIXME, HACK, XXX, @deprecated, and eslint-disable; report density per KLOC and the hottest files.
Code duplication. Approximate by structural sampling (repeated blocks, near-identical files); disclose this is approximate since precise duplication tooling is not run.
Module boundaries / layering. Evidence of enforced boundaries (fence.json, dependency-cruiser, clear layering) vs. tangled cross-imports and god-modules.
Runtime currency. Node version from engines / .nvmrc; flag EOL Node majors. Note ESM/CJS module strategy and any mismatch.
Error handling, logging & observability. Consistency of error handling; presence of a structured logger vs. scattered console.log; metrics/tracing hooks.
System-level resilience & failure blast radius. Step back from individual components: trace what happens system-wide when one component or backing service fails. Identify single points of failure whose outage takes the whole system down, places where one component's failure cascades into others, and whether there is any isolation (bulkheads, queues, graceful degradation, idempotent retries) between subsystems. Summarize the worst realistic failure scenario and how the system behaves in it.
Architectural coherence — designed vs. grown (system level). Aggregate the per-component design-maturity judgments into a view of the whole: which subsystems reflect deliberate up-front design and which are clearly accreted/organic. Flag mismatched paradigms stitched together, evidence of a rewrite half-finished, and load-bearing "grown" areas. This is a leading indicator of how expensive the codebase will be to extend post-acquisition.
Proportionality / over-engineering (system level). Aggregate the per-component proportionality judgments and assess the architecture as a whole: is the system's overall complexity justified by what it does? Flag dependency bloat (heavy/redundant libraries for trivial needs, multiple libraries doing the same job), microservice/service sprawl where a simpler topology would suffice, speculative platform/framework layers, and over-abstraction with single implementations. Equally flag the opposite — a hard problem under-built. Estimate the ongoing cost of any over-engineering (more infra to operate, slower onboarding, more failure modes).
Configuration & secrets management. How config and secrets are handled (env vars, vault, config files); flag any secrets committed to the repo.
Containerization / deploy. Dockerfile(s) presence and basic quality (multi-stage, non-root user, pinned base image), plus any IaC/compose/helm manifests.
Repo / contributor health. From read-only git history (git shortlog -sne, git log): commit cadence/recency, contributor count, and bus factor (commit concentration — what % of commits come from the top 1–2 authors). Key-person risk is material in an acquisition. Skip gracefully if not a git repo.
Repo documentation. README quality, ARCHITECTURE / ADR docs, setup/onboarding guide, and API documentation (OpenAPI/typedoc).
Rebuild-cost estimate. From total source LOC, give a COCOMO-style order-of-magnitude estimate of effort to rebuild from scratch (basic COCOMO: effort ≈ 2.4 × KLOC^1.05 person-months; show the inputs). Frame explicitly as a rough valuation input, not a precise figure.
(If a frontend is present) Bundle-size signals, accessibility, and i18n posture — mark these clearly as conditional.
8. Phase: Build & test verification
If the operator approved install: run npm ci (or the lockfile-appropriate equivalent), then the repo's build, typecheck/tsc --noEmit, lint, and test scripts as they exist. Capture exit status, error/warning counts, and any coverage output. Quote short, relevant excerpts in the Appendix — never the full logs. If install was declined, clearly mark all of these as "not executed — assessed statically."

9. Phase: Synthesis & write the report
Write a single self-contained HTML file, CODE_ASSESSMENT.html, to the repo root. It must be easy to pop open in a browser and navigate via tabs, one per category.

HTML requirements (honor all):

Self-contained & offline. One .html file with all CSS and JS inlined. No external resources — no CDN links, web fonts, analytics, or fetch/network calls of any kind (this upholds the no-network-exfiltration constraint; the file must render fully with no internet). Use only system font stacks.
Tabbed navigation. A persistent top (or left) tab bar with one tab per section listed below. Clicking a tab shows that panel and hides the others. Implement with a small inline <script> (plain JS, no framework) or a CSS :target/radio approach. Default to the Executive Summary tab on load; support deep-linking via #hash so a tab can be linked directly.
Readability. Clean, legible styling; sticky tab bar; readable max width; light theme with good contrast. Use color-coded badges for ratings (e.g. green = Great/Robust/Proportionate, amber = middle, red = Poor/Fragile/Over-engineered, grey = not-measured) so the table scans at a glance.
Sortable component table. Render the component table as a real <table>; add lightweight inline-JS click-to-sort on columns if practical (optional but nice). Keep all data in the HTML (no lazy loading).
Diagram. Since no external libraries may load, render the architecture diagram as inline SVG, or as a <pre> ASCII diagram. Do not rely on a Mermaid CDN.
Provenance & redaction. Header shows repo name, generation date, and a one-line scope/ caveat. All secrets remain redacted in the HTML exactly as in constraint 5.
Tabs / sections (use exactly these, in this order):

Executive Summary — overall grade (with a colored badge) + one-line justification; Top 5 risks / shortcomings (lead with these — this is the point of the review); Top 3 genuine, evidenced strengths; where the real IP / differentiating complexity lives (and how much is just routine coding); one-paragraph verdict written for a buyer deciding whether to proceed.
Methodology & Caveats — tools/scripts run and their results; what was read; what was sampled or skipped and why; operator opt-ins (install = yes/no, npm audit = yes/no); the read-only constraints honored; sampling disclosure (files scanned vs. total); whether the run was parallelized via subagents or single-threaded.
Architecture — prose overview + inline-SVG or ASCII diagram of major components and data/control flow.
Components — the component table with columns Component | LOC | Quality | Complexity | Proportionality | Documentation | Type safety | Tests | Resilience (color-coded badges), with a note that Complexity = algorithmic/IP depth (not line count) and Proportionality = solution sized to the problem. Below the table, the per-component notes: one block per component justifying its scores with concrete evidence (file paths, counts), and each MUST state (a) where the real IP is vs. routine coding, (b) over/under-engineering and its cost, (c) design maturity (designed vs. grown), and (d) inter-component/external failure handling — what it does NOT tolerate failing, and any single point of failure it introduces.
Cross-Cutting — one block per repo-wide dimension from Phase 7 (deps, external services, licenses, security, type rigor, lint, tests, CI/CD, tech debt, duplication, boundaries, runtime, error handling, system resilience/blast radius, architectural coherence, proportionality, config/secrets, containerization, contributor health, docs), each with a rating badge and evidence/method.
Risk Register — a sortable table: Severity (High/Med/Low, color-coded) | Area | Finding | Evidence (file:line / count) | Recommendation. Sort highest-severity first.
Rebuild Cost — total LOC, the COCOMO inputs and result, and explicit caveats.
Appendix — raw signals: LOC tallies, dependency counts, detected cycles, tech-debt counts, and short excerpts of build/test/lint output with the exact commands run. Long output goes in collapsible <details> blocks.
Author the HTML directly (you may build the content in scratch notes first, but the only file written into the repo is CODE_ASSESSMENT.html). Verify it opens and that tab switching works before finishing.

Final self-check before finishing (include the results at the end of the Methodology tab)
Did I modify any file other than CODE_ASSESSMENT.html? (Must be no.)
Did I run any npx or install a package, or make a network call beyond approved opt-ins? (Must be no.)
Does the HTML load fully offline with no external/CDN resources, and do all tabs switch correctly?
Are all ratings backed by evidence and consistent with the rubrics?
Did I disclose every "not measured" gap and every sampling decision?
Are all secrets in the report redacted?
Record the results of this self-check in the Methodology tab of CODE_ASSESSMENT.html.

===== END ASSESSMENT PROMPT =====
