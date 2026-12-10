# claudio-craft

Engineering craft plugin for Claude Code: TDD discipline, skill testing, doc/code consistency, and a suite of read-only review agents that validate a change against best practices.

## Components

### Skills

- **`tdd`** — Test-driven development workflow. Enforces the red-green-refactor
  cycle and the Iron Law (no production code without a failing test first).
  Auto-triggers on requests to implement, build, fix, or write production code.
  - `SKILL.md` — core rules, exceptions checklist, red flags table.
  - `testing-anti-patterns.md` — common pitfalls (mock-behavior tests,
    test-only methods in production, mocking without understanding,
    incomplete mocks).
  - `references/typescript.md`, `references/rust.md` — language-specific
    walkthroughs.

- **`skill-testing`** — Author LLM-as-judge behavioral evals for agent skills.
  Auto-triggers on requests to add evals, golden examples, or behavioral tests
  to a skill.
  - `references/golden-examples-schema.md` — YAML schema for test scenarios.
  - `templates/eval.sh` — multi-backend (claude / opencode) eval harness with
    dual judge mode (behavioral + command-routing).

- **`writing-style`** — Explicit prose style: concise, bullet-first, straight to
  the point, no AI slop. Two modes: write (author under the rules) and review
  (audit an existing text against a banned-pattern table, then rewrite it).
  Explicit-invocation only, it never auto-triggers.
  - `SKILL.md` — density/tone/structure rules, banned-pattern table, review pass.

- **`pr-triage`** — Address review feedback on an existing pull request: fetch
  the PR diff and its comments, verify each claim against the code, classify it
  (valid / invalid / out-of-scope / unclear), fix the valid ones test-first, and
  hand back at "ready to commit" with draft replies.
  - `SKILL.md` — scope resolution, classification table, workflow, red flags.

- **`pr-review`**: review someone else's pull request. Stops on a closed or merged
  PR and asks before reviewing a draft. Reads the code from a
  detached worktree at the PR head when a local clone exists (API otherwise),
  writes the intent it understands from the diff before reading the description, then
  scores the description against it (1 to 5, main gap), and drafts a comment asking for a
  clearer description at 3 or below. Checks each unresolved thread
  against the code (addressed / not addressed / unclear),
  reviews the diff, including the `CLAUDE.md` / `AGENTS.md` rules scoped to each changed
  file (flagged only with the rule quoted). Tries to disprove each finding (reachability,
  guards, tests, relevance), through a `verify-adversary` agent when the user accepts and a
  worktree exists, and tags it confirmed (drafted as a claim) or plausible (drafted as a question),
  and drops findings an existing thread already covers (a resolved
  thread whose concern still holds is surfaced, not dropped). Asks before running code
  from a fork, and installs with lifecycle scripts disabled. Drafts severity-tagged findings
  (emoji severity, risk, impact, fix, repro when run, a committable suggestion when 5
  lines or fewer fix it entirely, head-pinned permalinks for code outside the diff). Posts inline
  comments and the summary as one review, plus thread replies, only after an
  explicit `post` command naming the approved items and a freshness check.
  - `SKILL.md`: iron rule, eligibility, code source, repository rules, blind intent and description score, thread re-review, finding verification, dedupe, report layout, validation and posting.

- **`pr-challenge`**: challenge a pull request as an architect. Assumes the code
  is correct and asks whether it holds in production:
  - maps the context first (trigger, frequency, runtime, data, downstream,
    consumers, existing signals)
  - challenges what the PR adds or worsens, plus pre-existing problems that limit
    its stated goal, one challenge per pattern and per root cause
  - sizes it with source-tagged volumes (`measured`, `enforced`, `claimed`,
    `documented`, `derived`, `unknown`), queried from a connected observability
    tool when available (aggregates only)
  - reads a production database only after asking for each batch, metadata only
    (planner statistics, plain `EXPLAIN`), on a replica or a read-only session
  - turns a volume that stays unknown into a threshold ("above N, X happens"),
    never an invented number
  - questions the change through 8 lenses: volumetry, scalability, performance,
    monitoring, failure modes, data lifecycle, cost, alternatives
  - maps every new behavior to the signal that proves it works and the alert
    that fires when it fails (`covered`, `partial`, `missing`, `unknown`)
  - names antipatterns (when acceptable) and missing best practices (how, cost)
  - tries to disprove each challenge (bound, mitigation, precondition, relevance)
    and tags it confirmed or conditional
  - rates each challenge by risk and impact (emoji severity), and places it on a
    horizon (`now`, `volume unknown`, `10x`, `later`)
  - keeps at most 8 challenges, highest severity first, and at most 3 open
    questions, zero is valid
  - carries items still open from an earlier challenge review without re-posting them
  - stops early on a PR with no runtime impact
  - posts one review comment only after an explicit `post` command and a
    freshness check
  - `SKILL.md`: stance, context map, volumes, grouping, disproof, rating, validation and posting.
  - `references/lenses.md`: the 8 lenses, with questions and code signals.
  - `references/report-template.md`: writing rules, Monitoring status and failure kinds, local report, draft comment.

- **`verify-findings`**: check findings a review agent already produced, before acting on them.
  - normalizes each finding into a neutral claim (defect and location, no impact) tagged
    `runtime`, `structural`, or `absence`
  - merges duplicates across agents and sorts claims by source severity
  - hands all claims to one `verify-adversary` agent, never a fork
  - withholds the reviewer's reasoning, severity, source, and fix
  - static only: tests are read, never run
  - reads every cited line, re-runs one search per search-based verdict, and reads the whole
    path for a high or critical finding it would clear
  - tags each finding `confirmed`, `plausible`, `unverified`, `stale`, `not relevant`, or
    `refuted`, with evidence and the source's fix
  - recomputes each source agent's verdict when a finding changes it
  - `SKILL.md`: iron rule, normalization, code pinning, dispatch, adversary check table, report.

### Agents

All agents are **read-only** by default: they report findings and suggested
fixes but do not edit code unless explicitly asked. Each takes an optional path
and otherwise reviews the current diff vs the base branch (or the repo's docs).
Each uses a severity scale (critical / high / medium / low) and a verdict.

- **`doc-vs-code-review`** — Reviews documentation drift against the current
  codebase. Reports stale references, broken commands, and undocumented
  behavior. Triggers on "is the doc still accurate?", "review docs vs code",
  post-refactor verification.

**Best-practice review agents**: one per engineering dimension. Each carries a
self-contained checklist (with per-language idiom tables for Rust, TS/JS, Ruby,
Python, Java, Go), so it is portable across repos and machines. Run them
individually, or fan them out in parallel for a full-spectrum review.

- **`architecture-review`** — *Code* architecture: layering, dependency
  direction, coupling, cohesion, and boundary discipline. Reads source
  (imports, module graph, manifests). Infers the intended pattern (layered,
  hexagonal, MVC, …) and flags violations. Triggers on "review the
  architecture", "check layering", "is this coupled?".
- **`infrastructure-review`** — *Infrastructure* and deployment architecture
  across any substrate: deployment model, network exposure, access scope,
  secrets, event/failure wiring, service supervision, config drift, resilience,
  scaling, and cost. Reads IaC (Terraform, CDK/SAM/CloudFormation, Serverless,
  Pulumi, K8s/Helm, Docker), config management (Ansible/Chef/Puppet), and
  self-managed VPS/on-prem (systemd, nginx, firewall, cron), not source.
  Cloud-native and bare-VPS alike. Triggers on "review the infra architecture",
  "review the Terraform/serverless.yml/Ansible playbook",
  "is anything publicly exposed?", "check our IaC".
- **`observability-review`** — Structured logging, metrics, tracing,
  correlation IDs, error context, and log hygiene (no secrets/PII in logs).
  Triggers on "is this observable?", "can we debug this in prod?".
- **`performance-review`** — N+1 queries, algorithmic complexity, allocations,
  blocking I/O, missing pagination/indexes. Reasons about complexity and data
  volume, not micro-benchmarks. Triggers on "review performance",
  "check for N+1", "will this scale?".
- **`security-review`** — Injection, secret handling, auth/authorization, input
  validation at boundaries, and unsafe data flow. Describes risk and fix; never
  prints exploits. Triggers on "review security", "is this safe?",
  "audit this endpoint".
- **`quality-review`** — Code quality and maintainability: dead code, real
  duplication, function/file size, naming, error-message context, comment
  discipline, and over-engineering (YAGNI). Triggers on "review code quality",
  "is this maintainable?", "is this over-engineered?".
- **`documentation-review`** — Documentation *quality*: completeness, clarity,
  structure, and coverage of public APIs/config/breaking changes. Complements
  `doc-vs-code-review` (which checks drift against code). Triggers on
  "are these docs clear/complete?", "is the README good?".
- **`test-review`** — Test suite quality: coverage of new behavior, correct test
  level (unit/integration/functional/e2e), assertion quality, determinism, and
  anti-patterns (mock-only assertions, branching in tests, retried-into-green).
  Judges whether the suite would catch a regression, not a coverage percentage.
  Complements the `tdd` skill (which writes tests); this reviews them.
  Triggers on "are these tested?", "review the tests", "any flaky tests?".

**Internal agents**: dispatched by a skill, not by a user request.

- **`verify-adversary`**: dispatched by `verify-findings` and `pr-review`. Gets neutral
  claims, looks for counter-evidence first, and returns a verdict per claim with the evidence its kind requires.
  Tools are Read, Glob, and Grep only, so it cannot edit or run code.

## Install

Via the claudio marketplace:

```
/plugin install claudio-craft@claudio-power
```

## Usage

- TDD: invoke implicitly (any implementation task) or explicitly via skill
  recognition.
- Skill testing: ask "create evals for skill X" or "add golden examples to skill Y".
- Writing style: `/writing-style`, or "apply my writing style" / "rewrite this without AI slop".
- PR review: `/pr-review 123`, or "review PR 123" / "re-review the PR".
- PR challenge: `/pr-challenge 123`, or "challenge PR 123" / "will this PR scale?".
- Verify findings: `/verify-findings`, or "verify these findings" / "any false positives?"
  after a review agent reports.
- Doc review: ask "review docs vs code" or "@doc-vs-code-review docs/architecture.md".
- Best-practice review: invoke a single dimension (e.g.
  "@performance-review src/api" or "@security-review") or ask for several at
  once ("review this change for architecture, security, and performance"). With
  no path, each agent reviews the current diff vs the base branch.

## Recipes

Agents are dispatched by intent, not by a hook: nothing fires automatically.
Describe the *outcome* you want and the matching agents fan out in parallel, or
name them explicitly with `@`. With no path, each reviews the diff vs the base
branch.

| I want to… | Say this | Fans out to |
| --- | --- | --- |
| Ship a new feature properly | "I built feature X. Make sure it is documented, well organized, performant, and tested." | `documentation-review` + `doc-vs-code-review` + `architecture-review` + `quality-review` + `performance-review` + `test-review` |
| Pre-merge gate | "Is this ready to merge?" | `quality-review` + `security-review` + `test-review` + `doc-vs-code-review` |
| Pre-deploy gate | "Is this safe to deploy?" | `infrastructure-review` + `security-review` + `observability-review` |
| Post-refactor check | "I refactored X, did I break the structure or the docs?" | `architecture-review` + `doc-vs-code-review` + `test-review` |
| Inherited legacy code | "Audit this module before I touch it." | `architecture-review` + `quality-review` + `test-review` + `security-review` |
| Debug-readiness | "Will we see this fail in prod?" | `observability-review` |
| Full spectrum | "Full craft review of this change." | all nine |

### Worked example

You just finished a feature and want it held to the whole standard:

```
I finished the invoice export feature. Review it: documented, well organized,
performant, and tested.
```

That maps onto six agents, each with a distinct claim:

- `documentation-review` — is the new export flag/config documented, can a
  newcomer use it?
- `doc-vs-code-review` — do existing docs still match after the change?
- `architecture-review` — does the export sit in the right layer, no boundary
  leak?
- `quality-review` — dead code, duplication, function size, error context.
- `performance-review` — N+1 on the export query, unbounded result set,
  blocking I/O.
- `test-review` — is the new behavior covered, at the right level, with
  assertions that would catch a regression?

Scope it to a path when you know it:

```
@test-review src/invoices
@performance-review src/invoices/export.ts
```

### Note on "tested"

Two components split this concern:

- The **`tdd` skill** fires *while you implement*: it enforces a failing test
  before production code.
- The **`test-review` agent** fires *after*: it judges whether the resulting
  suite would actually catch a regression.

Asking "make sure it is tested" after the fact routes to `test-review`.

## Running evals

Both eval harnesses below (routing and TDD) require `claude` or `opencode` CLI,
`python3 + pyyaml`, `jq`, and `perl`.

### Routing evals

`tests/` holds an LLM-as-judge suite for agent **routing**: given only the
`description` frontmatter of every agent in `agents/` (exactly what a dispatcher
sees), does a request reach the right agent(s)? It does not test what an agent
concludes once dispatched.

```bash
# All 16 scenarios (default: claude backend, sonnet model)
bash tests/eval.sh

# Filter by id or tag
bash tests/eval.sh --id fanout_post_feature_full
bash tests/eval.sh --tag disambiguation

# Dry run (prints prompts only, no API calls)
bash tests/eval.sh --dry-run

# Alternate backend
bash tests/eval.sh --backend opencode --model anthropic/claude-sonnet-4-6
```

Tags: `single` (one clear winner), `fanout` (compound requests and gates),
`disambiguation` (overlapping pairs), `negative-routing` (must reach a skill,
not an agent), `boundary` (must not over-select).

The judge scores **set membership**, not ordering. Over-selection fails when a
scenario forbids a specific agent, so "dispatch everything to be safe" does not
pass.

Run these after editing any agent `description`: the descriptions are the
routing contract, and they are easy to break by accident. Two scenarios
(`fanout_pre_merge_gate`, `disambig_docs_quality_vs_drift`) caught real
over-selection and mis-routing during authoring.

### TDD evals

```bash
# All scenarios (default: claude backend, sonnet model)
bash skills/tdd/tests/eval.sh

# Filter by id or tag
bash skills/tdd/tests/eval.sh --id write_test_before_code
bash skills/tdd/tests/eval.sh --tag iron-law

# Dry run (prints prompts only)
bash skills/tdd/tests/eval.sh --dry-run

# Alternate backend
bash skills/tdd/tests/eval.sh --backend opencode --model anthropic/claude-sonnet-4-6
```

## Layout

```
claudio-craft/
  .claude-plugin/plugin.json
  agents/
    doc-vs-code-review.md
    architecture-review.md
    infrastructure-review.md
    observability-review.md
    performance-review.md
    security-review.md
    quality-review.md
    documentation-review.md
    test-review.md
    verify-adversary.md      # internal, dispatched by verify-findings and pr-review
  tests/
    eval.sh                  # routing eval harness (agent descriptions)
    golden_examples.yaml     # 16 routing scenarios
  skills/
    tdd/
      SKILL.md
      testing-anti-patterns.md
      references/{typescript,rust}.md
      tests/{eval.sh,golden_examples.yaml}
    skill-testing/
      SKILL.md
      references/golden-examples-schema.md
      templates/eval.sh
    writing-style/
      SKILL.md
    pr-triage/
      SKILL.md
    pr-review/
      SKILL.md
    pr-challenge/
      SKILL.md
      references/{lenses,report-template}.md
    verify-findings/
      SKILL.md
```
