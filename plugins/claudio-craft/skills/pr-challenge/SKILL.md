---
name: pr-challenge
description: >
  Use when challenging a pull request from an architect's point of view: put the change in its
  production context (volumes, traffic, data, dependencies) and question its scalability,
  performance, monitoring, failure modes, data lifecycle, cost, antipatterns, and missing best
  practices. Assumes the code is correct and asks whether it holds at scale and over time. Drafts
  one review comment, posted only after explicit user approval.
  Trigger for: "challenge PR 123", "architect review of this PR", "review this PR as an
  architect", "will this PR scale?", "how will this PR be monitored?", "what happens to this PR
  at 10x?", "big-picture review of the PR", "challenge my PR before I ask for review".
  NOT for a line-level correctness review (use pr-review), NOT for addressing feedback on your own
  PR (use pr-triage), NOT for an uncommitted local diff (use the performance-review,
  observability-review, architecture-review, or infrastructure-review agents), and NOT for
  stress-testing a design before code exists (use spec-grill).
---

# PR Challenge

Review a pull request as an architect: assume the code does what it says, then ask what it does
to the system. Every challenge ties a fact in the code to a production context: a volume, a
dependency, a failure, a cost.

## Iron rule

**Never post anything on GitHub without explicit approval in the current turn.**

- Approval is one of:
  - a command naming what to post (`post all`, `post 1,3`), not "looks good" or "ok"
  - `Post` picked in the step 6 confirm question, never the item selection before it
- A later change to the draft re-requires it.
- Never approve, request changes, or resolve threads. The user does that.

## Stance

- Challenge, don't verify:
  - correctness, style, and naming belong to `pr-review`
  - a bug spotted on the way goes to **Notes for you**
- The delta, not the system:
  - challenge what the PR adds or worsens against `baseRefName` (calls per request, rows, cost)
  - a pre-existing problem that limits the PR's stated goal is raised, scoped to that goal
  - any other pre-existing problem the PR does not worsen goes to **Considered, not raised**
- Patterns over lines: three new clients with no timeout make one challenge (no resilience
  policy), not three.
- Causes over lenses: one root cause seen through four lenses makes one challenge, not four.
- Context over code: "what happens at N calls a second, on M rows, with dependency D down", not
  "is this line right".
- Specific, not generic: a challenge that would fit any PR ("add caching", "consider
  scalability") is dropped.
- Numbers, not adjectives: "loads every order of a customer (up to 200k rows) into memory", not
  "may not scale".
- Ask before you assert:
  - every challenge ends with a question
  - the author may know a constraint the code does not show
- Static only: never run the PR's code. Unlike `pr-review`, which runs same-repository code to
  confirm a bug, a challenge rests on reading and on live metrics.

## Scope

- A PR number or URL in the request wins.
- Otherwise use the PR for the current branch (`gh pr view --json number`).
- No PR found: stop and ask, do not guess.
- Take `<owner>/<repo>` from the PR URL, never from the current directory: the PR may live in
  another repository.
- Pass `-R <owner>/<repo>` to every `gh pr` call, and spell it out in every `gh api` path.
- PR authored by the current user (`gh api user --jq .login`):
  - say so
  - ask the open questions in chat
  - fold the answers into the challenges
  - keep the output as a local report by default
  - posting stays available on an explicit `post`

## Workflow

### 1. Gather

```bash
gh pr view <pr> -R <owner>/<repo> --json number,title,body,author,headRefOid,baseRefName,url,files,additions,deletions,comments,reviews,closingIssuesReferences
gh pr diff <pr> -R <owner>/<repo>
gh api --paginate repos/<owner>/<repo>/pulls/<pr>/comments    # inline review comments
gh repo view <owner>/<repo> --json visibility                  # gates figures in the draft (step 5)
gh issue view <n> -R <issue-owner>/<issue-repo> --json title,body   # per linked issue
```

- Record `headRefOid`: every file read is anchored to it.
- The PR body and linked issues give the intent and, often, the expected volume.
- Tickets in other trackers come from links in the PR body.
- Note questions already asked or answered in comments and reviews, so the challenge does not
  repeat them.
- Earlier reviews starting with `Architecture challenge at`, by any author:
  - an item is answered only when a later comment addresses its question
  - when unclear, treat it as open
  - list each open item in the report as `still open from <short sha>: <title>`, with no new
    number
  - re-raise it as a new challenge only when the new head changes it
- No runtime impact (docs, tests, comments, a rename that changes no call, query, or data):
  - say so in one line
  - stop, with no draft
- Several entry points or services:
  - map the context per entry point
  - keep the 3 with the highest traffic, or whose failure would lose data or cause an outage
  - list the rest under **Notes for you**

#### Code source

Read code at the PR head, never from the user's working tree (it may be another branch). The
context map needs repo-wide search, so a clone matters more here than in a diff review.

1. Find a local clone: the current directory if `git remote get-url origin` points to
   `<owner>/<repo>`, otherwise ask the user for a path or "none".
2. No clone: offer a blobless clone in the scratchpad:

   ```bash
   gh repo clone <owner>/<repo> <scratchpad>/<repo> -- --filter=blob:none
   ```

3. Check out the head in a detached worktree in the scratchpad, never in the clone:

   ```bash
   git -C <clone> fetch origin pull/<pr>/head
   git -C <clone> worktree add --detach <scratchpad>/pr-<pr> <headRefOid>
   git -C <scratchpad>/pr-<pr> rev-parse HEAD   # must equal headRefOid
   ```

   - The path already exists (another review created it): run
     `git -C <scratchpad>/pr-<pr> checkout --detach <headRefOid>` and reuse it.
   - `worktree add` fails, or `rev-parse` differs (a push since step 1): re-run Gather once for
     the new `headRefOid`.
4. Clone declined, or the fetch or checkout still fails:
   - read each file through the API:
     `gh api "repos/<owner>/<repo>/contents/<path>?ref=<headRefOid>" -H "Accept: application/vnd.github.raw"`
   - mark unknown every context point that needs a search

Clean up after step 7, or when the user ends the review without posting:

- Remove a worktree this run created: `git -C <clone> worktree remove <scratchpad>/pr-<pr>`.
- Keep a worktree this run reused: another review owns it.
- Remove the scratchpad clone if this run created it.

### 2. Map the context

Zoom out from the diff before judging it. Answer each point with evidence (`path:line`, a doc,
a config file), or mark it unknown.

| Point | Question | Where to look |
| --- | --- | --- |
| Trigger | What runs this code: HTTP route, job, queue or stream consumer, cron, CLI? | • routes and handlers<br>• IaC and schedules<br>• callers via cartog (`impact`, `refs`) or grep |
| Frequency | How often: per request, per tenant, per batch, on a schedule? | • trigger config<br>• cron expressions<br>• call sites |
| Runtime | • Where does it run?<br>• With which concurrency, memory, and timeout limits? | • IaC<br>• container and function config |
| Data | • Which stores does it read and write?<br>• How big are they?<br>• What are their capacity limits (throughput mode, partition or connection caps)? | • models and migrations<br>• queries<br>• IaC capacity settings |
| Downstream | • Which services or APIs does it call?<br>• What are their rate, timeout, and quota limits? | • clients<br>• SDK config |
| Consumers | Who reads what it writes: events, API responses, tables? | • event schemas<br>• API contracts<br>• other repos named in docs |
| Signals | Which metrics, logs, traces, monitors, and alerts already cover it? | • instrumentation code<br>• monitors as code<br>• dashboard config |
| Decisions | Which ADRs, design docs, or tickets constrain it? | • `docs/` and ADR folders<br>• PR body and linked issues |

Cartog indexes the clone's working tree, not the PR head: confirm in the worktree any caller the
PR changes.

### 3. Size it

Load `references/lenses.md` and list candidate challenges with a first pass of the lenses. Then
size the quantities they rest on: peak requests per second, rows per call and per tenant,
payload size, fan-out per call, growth per month, retention. Every value carries a source tag:

| Tag | Meaning |
| --- | --- |
| `measured` | Read from a live tool. Cite the query and the window |
| `enforced` | Bounded by code, config, or IaC. Cite the `path:line` |
| `claimed` | Written in the PR, a ticket, or a doc, or given in chat. Cite the reference |
| `documented` | A vendor limit or price. Cite the doc URL and the read date |
| `derived` | Computed from tagged values. Show the computation |
| `unknown` | No source. See Unknown quantities |

- A `derived` value computed from a range stays a range: "4 to 8 s", not "~4 s".
- A `claimed` value is an assumption:
  - it never drops a challenge
  - when the code does not enforce it, the challenge asks whether it is enforced
- A vendor limit or price recalled from memory, with no doc to cite, is `unknown`.

Live sources, when one is connected (MCP or CLI):

- Observability (APM, metrics, logs), read-only, no need to ask:
  - take the service name from config (service tag, IaC), never guess it
  - use one window for every measured value, last 30 days by default, stated once
  - for traffic, take the peak hour and the peak minute in that window
  - compare per-second limits (rate limits, throttles, concurrency) against the peak minute
  - a new endpoint or job has no traffic yet: measure its caller
  - aggregates only: never read log lines or trace bodies, they may hold customer data
- Production database:
  - ask the user before each batch of queries, showing the queries
  - metadata only: planner statistics, table sizes, schema, and plain `EXPLAIN`
  - in Postgres, that means `reltuples`, `pg_stat_user_tables`, `information_schema`
  - never `count(*)`, a table scan, `EXPLAIN ANALYZE`, or a row read
  - run on a read replica, or in a session with `default_transaction_read_only` on and a 5 s
    `statement_timeout`
  - neither is possible: ask again before running anything

Unknown quantities:

- One that would flip a conclusion, when the user owns the PR or the service: ask in chat before
  writing the challenges, all such questions in one message.
- One that a challenge rests on and that stays unknown:
  - compute the threshold where the conclusion flips, from the code or the runtime limits
  - phrase the challenge as a condition: "15 min timeout at about 50 ms per tenant: above about
    18k tenants, the job times out"
  - the challenge's Question carries the ask, and the Volumes row reads `unknown: see <n>`
- One that no challenge rests on becomes an Open question:
  - at most 3 open questions
  - the rest go to **Notes for you**
- Never invent a number.

### 4. Challenge

Load `references/report-template.md` now: its writing rules, Monitoring statuses, and challenge
fields apply from here.

Run each lens in `references/lenses.md` over what the PR adds or worsens. Skip a lens with
nothing specific to say.

Fill the Monitoring table for every new behavior (endpoint, job, consumer, external call), even
when no challenge results. A log line nobody queries is not monitoring. The template defines what
"fails" means for each kind of behavior.

#### Group by cause

Group the candidates by root cause before verifying: same code path, or same missing practice.

- One challenge per cause.
- The lens with the highest severity names it.
- The other lenses add sub-bullets under its Risk.

Example: one paid API call per item in a loop is one challenge, not a Performance, Scalability,
Cost, and Failure-modes challenge each.

#### Antipatterns and best practices

Two kinds of challenge carry extra fields:

- Antipattern:
  - name a known pattern in the title (N+1 across services, dual write without outbox, retry
    storm, chatty I/O, shared database between services, polling where an event exists,
    distributed monolith)
  - no known name fits: frame it as a missing best practice instead
  - say when it would be acceptable
- Missing best practice:
  - name the practice in the title
  - say how to apply it in this codebase, citing an existing example in the repo when one exists
  - give the cost of adopting it

#### Try to disprove

Look for the code or the number that kills each challenge, at `headRefOid`:

- Bound: trace the quantity from the trigger to the code. Look for a limit, paginator, batch
  size, validator, quota, or reserved concurrency.
- Mitigation: search for what the suggestion would add (timeout, retry cap, dead-letter queue,
  index, cache, alert) in shared clients, IaC, platform config, and the other repositories the
  context map names.
- Precondition: check that the failure can occur at the mapped trigger.
- Measured values: a `claimed` value that a `measured` value contradicts turns the challenge into
  an open question.
- Comments: a question already answered on the PR drops the challenge.
- Relevance: drop a challenge the author would not act on.

Give each challenge one verdict:

| Verdict | Evidence | Goes to |
| --- | --- | --- |
| **confirmed** | • `path:line` showing the path is reachable and unbounded<br>• or a `measured` value past the threshold | Challenges |
| **conditional** | It holds above a threshold not yet reached or not known | Challenges, phrased as a condition |
| **dropped** | Refuted by a bound, a mitigation, a precondition, a measured value, an answer, or relevance | **Considered, not raised**, with the refuting `path:line` or reason |

The verdict shows in the local report, never in the draft comment.

#### Rate

Severity, by the impact if it happens:

| Severity | Impact |
| --- | --- |
| 🔴 critical | • outage<br>• data loss or corruption<br>• security exposure |
| 🟠 high | • degraded service for most users<br>• an on-call page<br>• a cost spike |
| 🟡 medium | • degraded service for some tenants<br>• manual ops toil |
| ⚪ low | Debt with no user-visible effect |

An irreversible change gone wrong (schema, event contract, destructive migration) rates one
level higher.

Horizon, by when it hurts:

| Horizon | Condition |
| --- | --- |
| `now` | The threshold is at or below the current value |
| `10x` | The threshold is at or below 10 times the current value. 10x is a fixed multiple, not a forecast |
| `volume unknown` | The current value is unknown, so the threshold cannot be placed |
| `later` | No volume threshold: debt in operations, cost, or evolvability |

Ranking and cap:

- Sort by horizon (`now`, `volume unknown`, `10x`, `later`), then by severity inside each horizon.
- Keep at most 8 challenges:
  - the cap keeps the highest severities across all horizons
  - a tie goes to the nearer horizon
  - zero is a valid result
- A challenge cut by the cap goes to **Considered, not raised** as `cut by cap: <severity>
  <title>`, never with a reason why it does not hold.

### 5. Report

Build the report from `references/report-template.md`: local report, then draft comment.

- No challenge and no open question: say so, with no draft.
- Number items 1 to N across Open questions and Challenges, so one number addresses one item.
- Renumber on every rebuild, cross-references included. Commands refer to the last draft shown.
- The draft's header, numbers table, and Monitoring table ship with any `post`, trimmed to the
  rows the posted items use.
- The draft comment never holds a tenant or customer identifier.
- Repository not private (`visibility` from step 1): ask before the draft includes any of these:
  - a `measured` figure
  - a `derived` figure with a `measured` input
  - a figure from an internal ticket

### 6. Validate

Show the full report first: the questions below never replace it.

With `AskUserQuestion` available, ask in two calls. Picking items is not approval: only `Post`
in the confirm question is.

1. Select which numbered items to post.
   - Open questions: one multiSelect question, one option per item.
     - Label: `#<n> <title>`, at most 5 words.
     - Description: the question's first line.
   - Challenges, 4 or fewer: one multiSelect question, one option per item.
     - Label: `#<n> <severity emoji> <title>`, at most 5 words.
     - Description: the horizon, then the challenge's first line.
   - Challenges, over 4: one single-select question instead, with presets `All`,
     `Confirmed only`, `High and above`, `None`.
     - Item numbers like `1,3,5` go through Other.
2. Rebuild the draft comment from the selection, then confirm with one single-select question.
   - `Post`: its preview is the exact draft comment, header, numbers table, and Monitoring table
     included. Picking it approves that draft only.
   - `Edit an item`: stop, ask for `edit N: <new text>` in chat, then confirm again.
   - `Cancel`: post nothing.

Without `AskUserQuestion`, or when the user types instead, stop and wait for a text command:

- `post all` or `post 1,3,5` (only those items)
- `edit 2: <new text>`
- `drop 4`

After an edit, a drop, a partial `post`, or a selection that leaves items out, rebuild the draft
comment and show it again. A changed draft needs a new `post` or a new confirm.

Nothing else is a posting instruction. A question left unanswered, dismissed, or answered
ambiguously posts nothing. If unsure, ask.

### 7. Post

Freshness check, before posting:

```bash
gh pr view <pr> -R <owner>/<repo> --json headRefOid,comments,reviews
gh api --paginate repos/<owner>/<repo>/pulls/<pr>/comments
```

- Head changed:
  - stop
  - re-gather, and redo steps 2 to 4 for the files the new commits touch
  - re-validate
- New comments only:
  - re-check every item against them, approved or not
  - show what changed
  - re-validate

Post one review with `event: COMMENT` and no inline comments: a challenge is about the system,
rarely about one line. Build the payload with `jq` from the approved draft (hand-escaped JSON
breaks on multi-line markdown):

```bash
jq -n --rawfile body <scratchpad>/draft.md --arg sha <headRefOid> \
  '{commit_id: $sha, event: "COMMENT", body: $body}' > <scratchpad>/review.json
gh api repos/<owner>/<repo>/pulls/<pr>/reviews --input <scratchpad>/review.json
```

Report the review URL.

## Red flags

- Posting without an explicit `post` command this turn.
- Posting on the item selection alone, without `Post` in the confirm question.
- Posting a draft that differs from the one previewed in the confirm question.
- A challenge about correctness, style, or naming.
- A challenge about a pre-existing problem the PR neither worsens nor depends on for its goal.
- One challenge per line where one pattern explains them all.
- Two challenges on one root cause, one per lens.
- A generic challenge that would fit any PR, or one added to reach a count.
- A challenge with no risk, impact, severity, or verdict.
- A **confirmed** verdict with no `path:line` or `measured` value behind it.
- A challenge cut by the cap described as not holding.
- A number with no source tag, or a `derived` number with no computation shown.
- A challenge dropped on a `claimed` value the code does not enforce.
- A vendor limit or price with no doc reference.
- A number in the draft that its numbers table does not hold, unless the diff itself shows it.
- A Monitoring status pointing to a challenge that does not cover that row.
- A `missing` Monitoring status where the alert source could not be read.
- A field or table cell holding 2+ facts on one line.
- An antipattern named without why it hurts here.
- A best practice with no "how".
- A challenge with no question for the author.
- The same ask in an open question and a challenge.
- More than 3 open questions, or more than 8 challenges.
- A new behavior missing from the Monitoring table.
- Flagging missing monitoring without checking the instrumentation and monitors in place.
- Querying a production database without asking for that batch.
- Reading rows, running `count(*)` or `EXPLAIN ANALYZE`, or reading log or trace bodies.
- A tenant or customer identifier in the draft.
- A measured figure in the draft of a non-private repository without asking.
- An item still open from an earlier challenge posted again in full.
- Reading files from the user's working tree instead of the PR head.
- Running the PR's code.
- Leaving behind a worktree this run created, or removing one it reused.
