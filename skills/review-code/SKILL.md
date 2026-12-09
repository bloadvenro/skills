---
name: review-code
description: Review a requested code diff, commit, working changes, or named files for correctness and compliance with requirements and architecture. Use for explicit code-review tasks, not automatic review after every implementation task.
---

# Review Code

Deliver an evidence-backed review of the agreed scope. This is a standalone review workflow:
it does not require another skill, repair product code, commit, publish, approve, or merge.

## 1. Establish the review contract

Keep four dimensions distinct: **subject**, **allowed actions**, **available capabilities**,
and **evidence actually obtained**. Start with user criteria, apply governing project rules,
assess feasible isolated execution, then select checks for the risks in the agreed scope.
“Full review” covers that scope; it does not imply an exhaustive repository or security audit.

- “Only architecture” limits the subject; execution may still help establish a dependency.
- “No tests” excludes tests; it does not automatically exclude an allowed static analyzer.
- “No execution” excludes analyzers and test/reproduction commands too; use source inspection.
- “Read-only” can be ambiguous when tools write caches. Clarify only a consequential ambiguity
  that context cannot resolve; continue independent allowed work meanwhile.

Do not repeat approval requests for authorized steps. Review permission does not imply permission
to install dependencies, download artifacts, start services, use external accounts, or publish.
Honor the active authority rules for remote repositories, hosting, CI, and trackers. An explicitly
requested remote PR review permits necessary related reads within that task, not comments,
approvals, branch updates, or merges. Local-only scope does not authorize a remote lookup.
If inputs or capabilities are missing, complete allowed work and report the material gap.

## 2. Freeze the subject and applicable rules

Verify the actual repository root, checkout, current branch, and revision before relying on labels.
Record the requested paths, exact base/head SHAs where applicable, diff semantics, selected dirty
overlay, dependency versions/lockfiles, and any relevant build flags. Never assume `origin/main`
exists or is current. Resolve a material base ambiguity before calling the result a full review.

- For a branch review, use its agreed integration base and merge-base semantics when appropriate.
- For an exact endpoint comparison, compare those endpoints; for a commit, identify its parent
  (or the requested parent of a merge). Do not apply triple-dot universally.
- For working changes, distinguish staged, unstaged, and untracked content according to the
  request. Freeze the selected combination; do not silently include unrelated changes.
- For named files, preserve their exact versions and enough surrounding code to follow effects.

Use a frozen patch/source artifact with a manifest or digest. Include deleted code and the baseline
needed to reason about regressions; inspect affected callers, consumers, and shared state beyond
the changed lines. Read cross-repository code only at available, authorized, pinned revisions.
If a dependency or consumer cannot be inspected, state that boundary instead of assuming its behavior.

Read [project-rules.md](references/project-rules.md) when establishing repository requirements.
Map each material rule to its scope, authoritative source, and check. Distinguish instructions
governing this run from policy edits being reviewed; preserve accepted exceptions.

Do not change the reviewed checkout, its HEAD, index, refs, or configuration. Use read-only Git
operations with optional locks disabled where needed. Keep notes and probes outside that checkout.
Check for drift before synthesis; changed source, rules, or dependencies invalidate affected
conclusions. Re-freeze and recheck the affected scope, or explicitly limit the report to the frozen
artifact. Never transfer an old verdict to a new revision.

## 3. Run four independent discovery contexts

Read [reviewers.md](references/reviewers.md) before launching reviewers. The default is an
orchestrator plus **four fresh reviewer contexts**, even for a small diff:

| Reviewer | Full review emphasis | Starting strategy |
|---|---|---|
| A1 | Correctness | Inputs, control flow, errors, returned and external results |
| A2 | Correctness | State, all writers/readers, concurrency, lifecycle, resources |
| B1 | Requirements and architecture | Acceptance criteria, applicable rules, layers, dependencies |
| B2 | Requirements and architecture | Contracts, consumers, compatibility, integration, test adequacy |

Every reviewer examines the **entire agreed scope** and may report **any material issue**.
The strategies diversify discovery; they are not exclusive ownership of a defect category.
Give all four the same frozen raw artifacts and requirements, without author confidence, suspected
answers, inherited discussion, or another reviewer's findings. Queue fresh contexts if concurrency
is limited. A reviewer must not recursively launch reviewers.

Respect an explicit user reviewer-count override. If fresh contexts are unavailable, perform useful
allowed passes and disclose the actual context count and degraded independence. Repeated passes by
one agent are not independent reviewers. Never silently reduce the default because a diff is small.

## 4. Obtain evidence without touching the source checkout

Begin with static discovery; run suitable existing analyzers/tests early enough to inform the review
when permitted. Follow [evidence.md](references/evidence.md) before execution and when classifying
a finding. Execute project code, tests, analyzers, and reproductions only in a verified disposable
**copy**, with its own Git metadata and dependencies where needed. A worktree connected to the
reviewed repository is not that boundary. A directory copy is not an OS sandbox.

Verify the selected source overlay, test selector with at least one known test, fixtures, runtime,
non-production services, bounded commands, and side-effect containment. Do not run against the
live checkout or dependencies linked back into it. If safe execution is unavailable, state it.
Do not reroute execution to the source checkout just to obtain a green result.

Runtime-bug verdicts require an executed reproduction on the reviewed artifact. Structural or
declarative rule, schema, or architectural violations can be confirmed statically. A claim about
runtime behavior follows the reproduction gate even when stated as a user, AGENTS, or API
requirement; relabeling it cannot make it source-confirmed. With execution unavailable, retain
a material runtime candidate as an actionable open risk with its exact next check.
Keep priority independent of confidence and evidence strength. Reading tests does not prove coverage.

Review does not implement fixes. Hypothetical patches or mutations are allowed only in the
disposable copy as evidence probes; restore the frozen baseline before final baseline checks.
Do not claim an untested remedy works. No final suite in a live integration tree is required.
For Go changes, read [go.md](references/go.md) before accepting language-specific suspicions.

## 5. Freeze drafts, challenge, synthesize

Freeze all scheduled independent discovery drafts (four by default) before sharing findings. Use cross-refutation
and a missing-scenario pass as described in [reviewers.md](references/reviewers.md). No majority
vote: agreement is not evidence, and one supported finding survives dissent. Do not automatically
add a fifth validator. Add a specialist only for a named independence or expertise gap.

For each candidate, verify the contract, reachability, meaningful inputs, behavior or exact rule,
affected consumer, and strongest counterexample/guard. Separate a UI result from external calls
and state already written. Remove refuted, style-only, and speculative noise; preserve material
missing evidence. Merge duplicate symptoms by cause while retaining distinct consequences.
Assign each remaining confirmed issue a P0–P3 priority based on its demonstrated impact and urgency.

## 6. Substantiate the review result

Support the overall review conclusion with the following information.

- The reviewed scope and revisions, important rules and accepted exceptions, and a summary of how
  the change affects behavior.
- For each confirmed issue, its assigned priority, precise location, trigger, impact, and supporting
  trace or applicable rule. Include assumptions and evidence, why relevant guards do not prevent
  the issue, and a credible remedy direction.
- For each actionable open risk, its plausible consequence, missing evidence, and exact next check.
- For executed checks, the commands/selectors, versions, fixtures/inputs, results, and test counts.
  Include relevant failures and exclusions from declared project gates. Distinguish inspection from
  execution.
- Actual reviewer/context coverage, subject exclusions, and material unverified boundaries.

Assess defect status and coverage independently. A confirmed blocker may coexist with incomplete
testing. If no issue was confirmed, state that result for the reviewed scope and include any
actionable open risks and coverage limits. An incomplete review is not a clean verdict. Do not
promise absence of bugs, automatic approval, or readiness to merge. Return findings in chat
unless publication is authorized.
