# Report template

## Writing

- One fact per line:
  - a field with one fact stays inline: `- Cost: one new monitor`
  - a field with 2+ facts keeps its label alone, with one sub-bullet per fact
- No semicolon chain, in a bullet or a table cell.
- A table cell holds a value, a name, or a condition. A cell with 2+ facts puts each on its own
  line (`<br>• `). The reasoning lives in the challenge.
- One question per challenge.
- Cut any fact the question does not need.

## Monitoring status

| Status | Meaning |
| --- | --- |
| `covered` | An alert fires on this kind of failure |
| `partial: <n>` | An alert exists, but misses this failure |
| `missing: <n>` | No alert |
| `unknown: <n>` | The alert source could not be read (UI-only monitors, another repository) |

`<n>` names the item about that row: a challenge, or the open question asking where the alert
lives. With no such item, drop the pointer.

What "fails" means for each kind of behavior:

| Behavior | Fails when |
| --- | --- |
| Endpoint | • error rate rises<br>• latency rises |
| Job | • it stops running<br>• a run fails |
| Consumer | • lag grows<br>• the dead-letter queue fills |
| External call | • errors rise<br>• timeouts rise |

`covered` needs an alert on that failure: a generic 5xx alert does not cover a job that stops
running.

## Local report

```markdown
## Context

- Intent: <what the PR does, one line>
- Trigger:
  - <route, job, consumer>
  - `path:line`
- Runs on:
  - <runtime>
  - <concurrency, memory, and timeout limits>
- Data:
  - <stores>
  - <sizes>
  - <capacity limits>
- Downstream:
  - <services>
  - <rate, timeout, and quota limits>
- Consumers: <who reads what it writes>
- Decisions: <ADRs, docs, tickets that constrain it>

## Volumes

Window: <one window for every measured value>

| Quantity | Value | Source |
| --- | --- | --- |
| Peak requests, hour | 40/s | measured<br>• APM `<query>` |
| Peak requests, minute | 120/s | measured<br>• APM `<query>` |
| Runs per hour | 12 | enforced<br>• cron at `path:line` |
| Rows per hour | about 6k | derived<br>• batch of 500 at `path:line` × 12 runs |
| Retry wait per call | 0.4 to 0.8 s | derived<br>• 50 ms × (1+2+4+8)<br>• jitter 0.5 to 1× |
| Rows per export | at most 100 | claimed<br>• PR body<br>• not enforced: see 3 |
| Write capacity | 1,000 WCU per partition | documented<br>• `<doc url>`, read `<date>` |
| Tenants | unknown | see 4 |
| Growth | unknown | question 1 |

## Monitoring

| New behavior | Signal that proves it works | Alert when it fails | Status |
| --- | --- | --- | --- |
| `POST /exports` | • `exports.created` counter<br>• `path:line` | none | missing: 2 |

## Open questions

1. <a missing number or constraint no challenge rests on, one line>

## Challenges

### Now

2. 🟠 high · confirmed · <Lens> · <title> · <`path:line` or component>

   - Observation: <what the PR adds or changes>
   - Risk:
     - <the failure>
     - <the volume or threshold that triggers it>
     - <another lens on the same cause, only when grouped>
   - Impact: <who or what is hit, and how badly>
   - Suggestion: <the change>
   - Cost: <what adopting it takes>
   - Question: <one question for the author>

### Volume unknown

4. 🟡 medium · conditional · <Lens> · <title> · <`path:line` or component>

   - Observation: <what the PR adds or changes>
   - Risk: <the failure above the threshold, e.g. above about 18k tenants the job times out>
   - Impact: <who or what is hit, and how badly>
   - Suggestion: <the change>
   - Cost: <what adopting it takes>
   - Question: <the ask for the unknown value>

### At 10x

5. 🟠 high · conditional · <Lens> · Antipattern: <known name> · <`path:line` or component>

   - Observation: <what the PR adds or changes>
   - Risk: <the failure, tied to a volume or a threshold>
   - Impact: <who or what is hit, and how badly>
   - Acceptable when: <the condition>
   - Suggestion: <the change>
   - Cost: <what adopting it takes>
   - Question: <one question for the author>

### Later

6. ⚪ low · confirmed · <Lens> · Best practice: <name> · <`path:line` or component>

   - Observation: <what the PR does instead>
   - Risk: <the debt it builds>
   - Impact: <who or what pays for it, and how much>
   - How here: <the change, with the existing example at `path:line` when one exists>
   - Cost: <what adopting it takes>
   - Question: <one question for the author>

## Still open from earlier reviews

- still open from <short sha>: <title>

## Considered, not raised

- <candidate>: <the refuting `path:line` or reason>
  - e.g. bounded at `path:line`, mitigated at `path:line`, pre-existing and not worsened, the
    author would not act on it
- cut by cap: <severity> <title>

## Notes for you

- head `<headRefOid>`
- code source: worktree (created or reused), scratchpad clone, or API
- live tools queried, with their windows
- entry points left out of the map
- open questions over the cap of 3
- correctness bugs spotted on the way, to raise with `pr-review`

## Draft comment

<the comment as posted>
```

## Draft comment

For the PR author. Same numbers, severities, and fields as the local report, without the
context map, the verdicts, **Considered, not raised**, or **Notes for you**. The Source column
becomes a short Basis column. Omit an empty section.

```markdown
Architecture challenge at <short sha>: questions on scale and operations, not on correctness.

### Numbers these challenges rest on

Measured over <window>. Correct me where they are wrong.

| Quantity | Value | Basis |
| --- | --- | --- |
| Peak requests, minute | 120/s | measured |
| Rows per hour | about 6k | derived: 500 × 12 runs |
| Runs per hour | 12 | cron at `path:line` |

### Monitoring

| New behavior | Signal that proves it works | Alert when it fails | Status |
| --- | --- | --- | --- |

### Open questions

1. ...

### Challenges

#### Now

2. 🟠 high · ...

#### Volume unknown

#### At 10x

#### Later

### Still open from <short sha>

- <title>
```

The numbers table holds every value a challenge rests on, except `enforced` values the diff
itself shows. Any other number used in a challenge but missing from the table is added to it, or
cut. Drop the "Measured over" sentence when no value is measured.

The draft keeps the `Architecture challenge at` prefix: the next run finds earlier challenge
reviews by it.
