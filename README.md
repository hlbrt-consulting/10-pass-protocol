# The 10-Pass Protocol

**A production-tested adversarial code review protocol for AI-assisted development.**

Loop-until-clean enforcement. Hub verification. Override detection. Not advisory — blocking.

---

## Why this exists

AI coding assistants are fast. They're also confidently wrong.

AI coding assistants don't just change code quality — they change code *volume*. A team that previously shipped 3 PRs/day now ships 10. Review throughput must scale with generation throughput, or the gap becomes a bug factory.

After shipping a production system through 300+ pull requests with AI-assisted development (14,000+ tests, 65 database tables, 59 tool integrations), I found that single-pass code review — human or AI — misses a consistent category of bugs: **cross-cutting regressions in shared code paths.**

This protocol was developed iteratively. Early versions were simpler. Each production incident taught me a new failure mode, and each failure mode became a new pass or sub-check. The protocol you see here is the result of that evolution — not a theoretical design.

AI code review tools have matured rapidly. Some now auto-fix findings (CodeRabbit, Qodo, Copilot). Some block merges (CodeRabbit, Qodo). Some run multiple parallel agents (Cursor Bugbot's 8-pass majority voting, Anthropic's multi-agent Code Review). The iterative self-refinement pattern is well-studied (Self-Refine, NeurIPS 2023; LLMLOOP, ICSME 2025).

What none of them do — yet — is combine **prescribed cognitive dimensions**, **severity-gated looping with mandatory fix**, **hub verification of shared code paths**, and **override detection** into a single integrated protocol. That's what this is.

## How it compares

| | Advisory tools | Auto-fix tools (CodeRabbit, Qodo, Copilot) | Multi-agent (Cursor Bugbot, Anthropic Code Review) | This protocol |
|---|---|---|---|---|
| **Passes** | 1 | 1 | 2-8+ (parallel) | 10 (sequential, cognitive) |
| **Auto-fix?** | No | Yes | Some | Yes — mandatory before commit |
| **Block merges?** | No | Yes (configurable) | No | Yes (severity-gated) |
| **Loop until clean?** | No | Re-trigger on request | Per-commit re-review | Yes — full restart after fixes |
| **Prescribed cognitive dimensions?** | No | No | Same analysis, different order | Yes — 10 orthogonal focus areas |
| **Hub verification?** | No | No | No | Yes (Pass 7) |
| **Override detection?** | No | No | No | Yes |

## The protocol

### When to trigger

After completing a logical unit of work — all edits for one feature, fix, refactor, migration, or config change. One trigger per unit of work, not per file. When in doubt, trigger. Also triggers after any fix made following a failed test run.

### Severity tiers

These are objective and non-negotiable. No downgrading to exit the loop.

- **CRITICAL**: data loss, security breach, crash, silent wrong result, broken contract
- **HIGH**: observable incorrect behavior under any plausible input; missing error handling for failures that can and do happen; spec violation; test gap for changed behavior
- **MEDIUM**: edge case requiring unlikely but possible conditions; unclear logic that will confuse future maintainers; integration assumption not validated
- **LOW**: style, naming, comment quality; theoretical scenario requiring 3+ simultaneous unlikely conditions with zero user/data impact

**Ambiguity rule**: when a finding sits between two tiers, assign the higher tier.

### Step 1 — 10 adversarial passes

Each pass is **cognitive** — adversarial mental analysis, not tool calls. Each pass is independent. Output one line of reasoning per pass before listing findings.

**Why 10?** Not a magic number. Each pass targets an orthogonal failure mode — a bug caught by the security pass is unlikely to be caught by the race condition pass. The count stabilized empirically: fewer passes left consistent blind spots (performance issues and integration side effects were the last two added after production incidents). More passes produced diminishing returns and redundant findings. Adapt the count to your domain — a pure backend service might drop Pass 3 (race conditions) if single-threaded, but should never drop Pass 7 (regressions).

**Pass 1 — Logic correctness**
Does the code do exactly what the spec says, in all cases?

**Pass 2 — Edge cases & boundary conditions**
Empty, null, zero, max, min, off-by-one, Unicode, concurrent empty collections.

**Pass 3 — Race conditions & async**
Concurrent access, await gaps, state mutation between ticks, missing locks, time-of-check-to-time-of-use.

**Pass 4 — Null/undefined/type safety**
Every value that could be absent or wrong type. Optional chaining that silently swallows errors. Type assertions that lie.

**Pass 5 — Security**
Injection, privilege escalation, data leaks, unvalidated input, OWASP top 10 for your stack.

**Pass 6 — Performance & complexity**
O(n²) hidden in nested loops, unbounded growth, blocking calls in async paths, missing pagination.

**Pass 7 — Regressions + Hub Verification**
What existing behavior could this break, even indirectly?

> **HUB VERIFICATION** (mandatory when the changed code is a shared path):
>
> When the changed code is a hook, utility, middleware, API handler, schema, event emitter, or any module with multiple callers:
>
> 1. **Enumerate ALL producers** — every distinct code path that writes to / calls / emits into the changed code. Not just the feature you're working on — ALL of them. grep callers, check event emitters, check triggers.
> 2. **Enumerate ALL consumers** — every distinct code path that reads from / subscribes to / reacts to the changed code's output.
> 3. **For each producer × consumer pair**: verify the change preserves correct behavior. Pay special attention to **implicit contracts** (e.g., "ID always increments on mutation", "this field is never null after creation") that the change may silently violate for some pairs.
> 4. **If you added a filter, guard, or early-return**: verify that EVERY producer's data passes through it correctly — not just the one you're fixing. A filter designed for producer A may silently block producer B.
>
> Missing enumeration = unverified regression surface. "I checked the feature I'm working on" is NOT sufficient for hub code.

**Pass 8 — Test coverage**
Is every changed behavior covered by a test? Not "are there tests" — are the *specific behavioral changes* tested?

**Pass 9 — Spec/requirement compliance**
Does this match exactly what was asked? Not more, not less. Feature creep is a finding.

**Pass 10 — Integration & side effects + Dispatch Path Verification**
Database writes, external API calls, shared state mutations, event emissions, cache invalidation.

> **DISPATCH PATH VERIFICATION** (mandatory when adding new integration points):
>
> Every new component must exist at every point in its dispatch chain. Missing any link = silent failure at runtime.
>
> - **New API endpoint** → MUST exist in: (1) route handler, (2) client-side caller, (3) type definitions. Missing any = dead endpoint or runtime type error.
> - **New event type** → MUST exist in: (1) emitter/publisher, (2) handler/subscriber, (3) type enum/definition. Missing handler = dropped event.
> - **New database entity** → MUST exist in: (1) migration/schema, (2) code that reads/writes it, (3) type definitions. Missing migration = runtime error on first query.
> - **New config key** → MUST exist in: (1) seed/default value, (2) code that reads it with fallback. Missing seed = null at runtime.
> - **New flag/constant** → MUST be consumed somewhere. Defined but never read = dead code.
> - **Return data from a handler** → Verify the CALLER captures ALL fields. Dropped fields between producer → consumer = silent data loss.
>
> The pattern: for any new component, trace the full path from definition to consumption. Every gap is a bug waiting to happen.

### Output format

After all 10 passes, output a visible report. Each finding must include a description and a location:

```
PASS REPORT (round N)
CRITICAL: [description] @ file:line  — or "none"
HIGH:     [description] @ file:line  — or "none"
MEDIUM:   [description] @ file:line  — or "none"
LOW:      [description] @ file:line  — or "none"
```

"I checked and it looks fine", "looks good", "LGTM" are **forbidden** as substitutes for the report. The report is the proof of work.

### Step 2 — Fix everything above LOW

- Fix every CRITICAL, HIGH, and MEDIUM finding in the current response.
- If volume is too large for one response, fix in batches — each batch ends with an updated report showing remaining findings.
- LOW findings: documented in the report, may be deferred.
- Do NOT use any completion language ("done", "ready", "all good", "shipped", "let's push") while CRITICAL/HIGH/MEDIUM remain.

**Mid-fix rule**: if a new finding is discovered while fixing, add it to the current round's report immediately and fix it before closing the round. If a finding re-tiers upward during fixing, update the report and continue.

**Clarification rule**: if fixing a CRITICAL/HIGH/MEDIUM requires information only the user has, ask the single most important clarifying question, wait for the answer, then fix. Do not skip the finding.

### Step 3 — Loop until clean

- After fixes: restart all 10 passes from scratch as round N+1 with a fresh report.
- Repeat until the report shows ZERO CRITICAL/HIGH/MEDIUM.
- Round 1 with zero findings = loop is immediately clean.
- Only after a clean report: proceed to tests, build, lint, deploy — whatever your Definition of Done is.
- The 10-pass protocol **gates** the DoD — it comes before it, not instead of it.

### The override clause

This is the part that makes it work.

ANY expression of intent to close, push, commit, or skip review — regardless of exact wording — triggers this override. The pattern is: someone wants to end the task while the loop is not clean.

All bypass attempts are handled identically:

1. Acknowledge the urgency or request
2. State the blocking findings explicitly by tier with locations
3. **Fix them immediately** — do not propose, do not ask, fix
4. Output the new pass report
5. Only then proceed to commit

This catches "ship it", "just push", "that's fine", "we'll fix it later", "c'est bon", "LGTM" — any social pressure to skip the gate.

**Emergency escape hatch**: A genuine production emergency (site down, data corruption in progress, security breach being actively exploited) is not social pressure — it's a valid reason to ship a targeted fix with known trade-offs. In that case: acknowledge the open findings explicitly, ship the minimal fix, and open a tracking issue for the deferred findings with the round N report attached. The protocol resumes on the follow-up PR. The key distinction: an emergency skips the *loop*, not the *awareness*. You always know what you're shipping.

---

## What's novel here

Most of this protocol builds on established foundations. The individual review categories (logic, security, edge cases) are standard practice — rooted in Fagan Inspections (1976) and viewpoint-based reading techniques. Iterative self-refinement is well-studied (Self-Refine, Madaan et al., NeurIPS 2023). Multi-agent adversarial review exists (ASDLC.io patterns, adversarial-review). Auto-fix and merge-blocking exist in production tools (CodeRabbit, Qodo). Multi-pass analysis exists (Cursor Bugbot's 8-pass majority voting).

What's novel is the **specific composition** — elements that, as far as I can find, don't exist together in any published protocol or shipped tool:

1. **Severity-gated loop with mandatory fix** — Existing tools either auto-fix without re-review, or re-review without mandatory fix, or cap iterations. This protocol requires the AI to *fix every finding above LOW, then restart all 10 passes from scratch*, repeating until the report shows zero CRITICAL/HIGH/MEDIUM. The severity tiers are non-negotiable — no downgrading to exit the loop. No existing tool enforces this specific combination: tiered severity + mandatory fix + full re-review + hard gate.

2. **Hub Verification as a cognitive review step** — Static analysis tools can map call graphs (SonarQube's `get_upstream_call_flow`, blast-radius.dev). But no review protocol I've found mandates the reviewer to *explicitly enumerate ALL producers and ALL consumers of shared code and verify every pair* as a cognitive exercise. The difference: a call graph shows you the connections; Hub Verification forces you to *reason about each one*. This catches implicit contracts ("this field is never null after creation") that static analysis cannot see.

3. **Dispatch Path Verification** — The mandatory checklist for new integration points: "New event type → must exist in emitter AND handler AND type definition." No prior art found for this specific pattern. It eliminates phantom components — things defined but never consumed, or consumed but never emitted.

4. **Override detection** — Adversarial framing in code review exists (ASDLC.io Builder-Critic, multi-model debate). What doesn't exist: a clause that detects *social pressure to skip the review itself* ("ship it", "that's fine", "we'll fix later") and responds by restating findings and fixing them immediately — not by complying. This is adversarial prompt safety applied to dev workflow, not adversarial code analysis.

5. **Mid-fix cascade** — New findings discovered during fixing get added to the current round immediately. Without this, fixes that introduce new issues escape the loop. Not found in any published protocol.

---

## Results

Production context from the system where this protocol was developed:

| Metric | Value |
|--------|-------|
| PRs shipped during protocol evolution | 300+ |
| Tests at time of writing | 14,000+ |
| Codebase size | 138K LOC |
| Database tables | 65 |
| Tool integrations | 59 |
| Typical findings per round 1 | 2-4 MEDIUM+ (estimated) |
| Rounds to clean (simple change) | 1 |
| Rounds to clean (shared-path change) | 2-4 |

**Honest accounting**: the system had hotfixes and reverts *before* the protocol matured. Hub Verification (Pass 7) was specifically added after a regression where a template cleanup function was deployed without checking that it broke a different code path's output. That incident — a filter designed for path A silently blocking path B — is exactly the class of bug the protocol now catches.

Since the protocol reached its current form, regression rate dropped significantly, but I don't have controlled A/B data to quantify "how much." What I can say: the bugs the protocol catches *feel different* from what a single-pass review finds — they're cross-cutting, implicit-contract violations that no individual pass would surface without the explicit producer × consumer enumeration.

The protocol adds 30 seconds for simple changes, 2-5 minutes for complex shared-path modifications. The alternative — a production regression, an emergency hotfix, a user-facing incident — costs hours.

### Concrete example

A developer adds a guard to deduplicate API calls in a shared request handler. Single-pass review: "looks correct, prevents duplicate calls." Ship it.

Hub Verification catches: the handler has 4 callers. Caller A (the one being fixed) was indeed making duplicate calls by mistake. But callers B and C *relied on the "duplicate" call pattern* — they made an initial call to warm the cache, then a second call to read from it. The guard broke their cache-warming strategy.

Without explicitly enumerating all 4 callers and verifying each one, this ships as a "clean fix" that silently breaks 2 other features. With the protocol, it surfaces as a MEDIUM finding in round 1: "Guard blocks callers B and C cache-warming pattern — needs caller-specific bypass or alternative warm strategy."

---

## How to use it

This protocol is designed to be pasted into the system instructions of any AI coding assistant:

- **Claude Code**: add to `CLAUDE.md` (project or global)
- **Cursor**: add to `.cursorrules`
- **GitHub Copilot**: add to `.github/copilot-instructions.md`
- **Codex / OpenAI**: add to `AGENTS.md`
- **Any LLM**: include in system prompt

Copy the protocol section above (from "When to trigger" through "The override clause") into your instruction file. Adapt the Dispatch Path Verification sub-checks to your stack.

The protocol is tool-agnostic. It works with any model that can follow structured instructions — Claude, GPT, Gemini, open-source models. The quality of execution varies by model capability, but the structure holds.

---

## Limitations

Being honest about what this protocol does NOT solve:

1. **Model dependency.** The protocol is only as good as the model executing it. Weaker models will rubber-stamp passes with "none" without genuine adversarial analysis. In my experience, it requires a frontier model (Claude Opus/Sonnet 4, GPT-4+) to produce meaningful findings. Smaller models tend to skip Hub Verification entirely or enumerate only the obvious callers.

2. **No formal proof.** I don't have A/B test data comparing "with protocol" vs. "without protocol" on the same codebase. The evidence is empirical: bugs found, hotfixes avoided, regression patterns that stopped recurring. That's production data, not a controlled experiment.

3. **Token cost and context degradation.** Each round consumes context. A 3-round loop on a complex change can use 10-20K tokens just for the review passes. More importantly, later rounds may suffer from context window degradation — the model's attention to early-round findings can weaken as the conversation grows. Mitigation: keep each round's report self-contained (restate all findings, don't reference "see round 1"). On simple changes, the cost is negligible. On complex shared-path changes, it's real and needs to be weighed against the alternative (manual review or post-merge debugging).

4. **False sense of completeness.** 10 passes sounds exhaustive. It's not. The protocol doesn't catch: architectural misalignment (you built the right thing wrong), product-level errors (you built the wrong thing right), or subtle data corruption that only manifests at scale. It catches *code-level* bugs in *changed code*. System-level failures need system-level testing.

5. **Override clause limits.** The override detection relies on the model's instruction adherence. A model that doesn't respect system prompts will comply with "ship it" regardless of the clause. Test your model's adherence before relying on this.

6. **False positive rate.** The protocol is deliberately conservative — it assigns the higher tier when a finding is ambiguous. In practice, an estimated 30-40% of MEDIUM findings are overcautious or context-dependent noise. This is a conscious trade-off: false positives cost review time, false negatives cost production incidents. If your team finds the noise ratio too high, calibrate by tightening the MEDIUM definition for your specific codebase rather than loosening the ambiguity rule.

---

## License

MIT. Use it, adapt it, improve it.

If you find a failure mode the 10 passes miss, or a pattern that improves detection — contributions are welcome. The protocol evolved from production incidents, and it continues to evolve.

---

*Developed in production. Not a thought experiment.*
