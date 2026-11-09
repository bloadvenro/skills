# Independent discovery and challenge

## Shared packet

The orchestrator verifies a frozen review packet before dispatch. Include the user's literal
scenario, expected behavior and exclusions; authority/execution boundaries; base/head or snapshot
identifiers; raw diff and source access; dependency/build context; governing requirements and their
source paths. Give all reviewers equal access to the same relevant raw material. A curated summary
is not a substitute for the diff, deleted code, or requirements.

Use fresh contexts without inherited author discussion, proposed conclusions, suspected bug lists,
or other reviewer results. When the harness offers history controls, disable inherited history.
Pass necessary governing instructions explicitly. If the harness cannot isolate history, disclose
that limitation; a new role label does not remove contamination. Do not let a preferred model or
provider become a dependency, and do not configure accounts or routes to manufacture independence.

The orchestrator schedules four contexts by default, queuing them when slots are limited. Discovery
outputs stay private until all scheduled drafts are frozen. Do not reuse a completed context as a
supposedly fresh second discovery reviewer. Reviewers do not delegate recursively. Exec-capable
reviewers receive separate verified disposable copies or execute sequentially in a restored copy;
agent context isolation does not establish filesystem isolation.

## Reviewer assignments

All assignments say: “Review the entire agreed scope; report any material issue. Your starting
strategy changes search order, not responsibility. Trace beyond the diff where needed. Challenge
your own strongest suspicion before reporting it. Do not fix product code or publish findings.”

- **A1 — correctness:** begin with representative and boundary inputs, conditions, early returns,
  error propagation, outputs, and side effects. Follow failures through the actual call path.
- **A2 — correctness:** begin with state transitions and ownership. Find all relevant writers and
  readers, then examine lifetime, cleanup, retry, cancellation, resource and concurrent paths.
- **B1 — requirements/architecture:** begin with acceptance criteria and the rule map. Trace layer
  boundaries, imports, dependency direction, and whether the change implements the requested behavior.
- **B2 — requirements/architecture:** begin with public contracts and real consumers. Check
  compatibility, integration assumptions, migration paths, and whether tests protect those contracts.

Each draft returns: scope/artifact identity; material candidates with exact locations and causal or
rule evidence; checks actually run and results; strongest attempted refutation; unresolved risks and
coverage gaps. A draft may contain no findings. Do not demand an issue quota or reward agreement.

## Challenge after all drafts are frozen

Make all scheduled drafts available together. Have existing reviewers challenge candidates originating
in another context, for example A1 ↔ B2 and A2 ↔ B1. The author of a candidate may explain evidence
but is not its sole challenger. Distinguish a refuted premise from a conclusion supported by other
facts. A static counterargument cannot erase an observed failure without explaining that observation.

Run a missing-scenario pass within the existing contexts: identify an important unexamined path,
guard, consumer, baseline, or requirement; investigate it if allowed. New candidates from this pass
still require evidence and challenge. This is a bounded completion pass, not recursive reviewer
creation. Do not repeatedly spawn fresh waves until everyone agrees.

The orchestrator resolves candidates from source and observations, recording the actual evidence
behind acceptance or rejection. One supported finding survives three empty drafts or objections
that do not refute it. Consensus, reviewer count, and model diversity are never proof.

There is no automatic fifth validator. If a material question cannot be independently challenged
within these contexts, name the missing expertise or independence before adding a specialist.
The specialist receives the fixed artifact and precise question; existing authority limits remain.

## Degraded modes

An explicit user count override replaces the default count. Otherwise, unavailable tools, context
limits, or an explicit ban on delegation may prevent four fresh contexts. State the actual count,
which emphases were covered, and the independence lost; do not silently call sequential self-review
four reviewers. Preserve a distinct skeptical pass and useful evidence within permitted resources.
If challenge independence is unavailable, say so rather than inventing external validation.
Missing capability narrows the confidence/coverage report, not the requested subject silently.
