# Evidence and isolated execution

## Verify the execution boundary

Static inspection comes first: understand relevant paths and tool entrypoints before executing
them. Then use suitable existing analyzers/tests early, followed by targeted reproductions for
material behavior claims. Read scripts, test configuration and fixtures that can affect external
state. A review request is not permission for installations, downloads, service startup, remote
access, or credentials beyond the active authorization.

Create and validate an absolute disposable temporary root. All project execution and experimental
writes happen there, never in the reviewed checkout. Materialize the frozen artifact as a copy:

- Preserve the selected committed revision plus exactly the requested staged/unstaged/untracked
  overlay, including deletions, symlinks and relevant modes. An archive of HEAD omits dirty work;
  copying the whole live directory can include unrelated changes. Verify the copy against the
  frozen manifest and digest before using results.
- If Git metadata is needed, give the copy its own metadata. A linked worktree shares refs/config
  and is insufficient. Verify the actual root and Git/common directory; prevent hooks, inherited
  configuration or object/dependency links from writing back into the reviewed repository.
- Inspect symlinks, workspace links, editable packages, generated paths, caches, temp directories,
  and tool configuration. Dependencies and outputs must not resolve back to the live checkout.
  Use copied/isolated dependencies where needed and preserve their version identity.
- Check environment variables and service endpoints. Use known fixtures and permitted
  non-production services; contain network/process/file side effects. Bound time, resources and
  cleanup. Do not claim a filesystem copy enforces OS isolation: state what was actually verified
  or use a known enforcement mechanism when available.

If containment or prerequisites cannot be established within authority, stop dependent execution
and retain static progress. Report the unavailable check. Do not silently run in the source tree,
weaken isolation, install packages, or start infrastructure to satisfy the workflow.

For an executing reviewer, assign its absolute copy path and prohibited source paths explicitly.
Before accepting results, verify artifact identity and source-checkout state, including HEAD,
index/status, refs and relevant configuration when exposed to possible writes. A clean status
alone does not prove refs or configuration were untouched. Do not undo unrelated user changes.

## Check the instrument before the conclusion

Use project-native selectors and verify they select at least one known test. A zero-test success
is not a passing suite. Verify cwd, args, shell expansion, input/fixtures, runtime/dependency versions,
flags and observable outcome. Preserve decisive exit codes and the selected/passed/failed counts.
Audit the harness when observations are surprising rather than immediately attributing them to
the product. Repeated infrastructure failures need diagnosis, not unbounded retries.

Choose meaningful checks proportional to change risk, including relevant declared project gates.
Do not run a massive suite by default or repeat passing checks without changed source, failures,
or unresolved concerns. Distinguish syntax/type/build success from exercised behavior and end-to-end
results. Use a focused probe when a narrow invariant would otherwise remain untested.

## Classify evidence

Classify by what a claim asserts, not where its requirement is written. If confirmation depends on
runtime behavior, the runtime evidence gate takes precedence, including for user, AGENTS, or API
requirements. Without execution, that claim remains an open risk; calling it a requirement
violation does not establish static confirmation.

| Claim | Evidence required for a confirmed verdict |
|---|---|
| Runtime bug | Executed reproducer on the frozen reviewed artifact, meaningful inputs, expected contract, observed failure and reachable path |
| Structural/declarative violation, such as a forbidden import or incompatible schema declaration | Exact applicable rule/contract plus inspected code or artifact establishing violation without relying on runtime behavior, and absence of an applicable exception |
| Regression introduced by the change | Same relevant scenario on baseline and head, controlling input/environment; baseline succeeds and head fails |
| Behavior was already present | Zero-change baseline reproduces the behavior under equivalent inputs/environment |
| Tests protect against a bug | Targeted negative control or mutation fails for the intended reason, then restored baseline passes |
| Authorization/deny boundary works | Positive control reaches and passes the real decision point; negative control reaches it and is denied with evidence from that point |

For concurrency or environment-sensitive bugs, record the exercised schedule/topology and limits;
a single run does not establish all possible executions. Separate what was observed from the causal
explanation and test that explanation against plausible alternatives. A UI error can follow a
successful external write; trace the terminal state, not just the displayed result.

Reading a test proves only that assertions exist. A green suite proves its selected cases passed.
Neither alone proves protection against the suspected regression. Hypothetical fixes and mutations
may alter only the disposable copy. Label those results, restore the exact frozen artifact, and
keep baseline observations distinct. Do not present an untested fix direction as a verified repair.

When execution is forbidden or unavailable, a material runtime suspicion remains an **open risk**:
give its location, feasible trigger, source evidence, uncertainty, and the exact next reproduction
needed. It is not discarded merely because it cannot be executed, nor promoted to a confirmed
runtime bug. Confidence and priority are independent; a serious unverified risk deserves visibility.

## Finding and check records

For each material candidate keep: artifact identity and narrow location; requirement; literal input
and environment; trace through affected layers; observed outcome or exact source violation;
impact; assumptions; attempted refutation/guards; verification command/result; and remaining gap.
Prefer the smallest faithful reproducer. Preserve user-reported steps; do not invent missing steps
to fit a theory. If the literal scenario fails to reproduce, name the mismatch.

Assign priority by supported consequences: P0 for immediate critical impact, P1 for urgent major
breakage, P2 for a material normal-priority defect, P3 for a limited lower-priority defect. State
conditions that bound impact. Do not escalate based on an imagined environment or downgrade a
source-confirmed rule violation merely because it does not crash.

Record enough detail for another reviewer to rerun each check, including commands/selectors,
snapshot/version, relevant input/fixture, exit/result and test counts.
Include material failures, exclusions and unavailable checks. Avoid
invented completeness percentages. Confirmed blockers and incomplete evidence can coexist;
“no confirmed findings” describes discovered defects, not merge readiness or exhaustive coverage.
