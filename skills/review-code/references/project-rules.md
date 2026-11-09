# Applicable requirements and architecture

Discover instructions for every reviewed path, not only the launch directory. Root-only discovery
can miss rules governing a nested package. Include the applicable global/user guidance, repository
root, and each ancestor directory of a target. Follow the runtime's actual instruction hierarchy;
do not invent an alternative precedence system. Within a directory, prefer `AGENTS.override.md`
over `AGENTS.md`; consider configured fallback names only when that configuration is established.
Record unavailable instruction sources as a gap instead of assuming their contents.

Retain a compact rule map for material checks:

| Rule | Scope | Authority/source | Strength or exception | Check |
|---|---|---|---|---|
| Example: domain imports only domain/stdlib | `src/domain/**` | root guidance, exact lines | MUST; adapter exception applies only under its named path | inspect new imports and resolved targets |

Use the user's acceptance criteria and accepted exceptions, applicable project instructions,
published contracts available within authority, and architecture documents at known revisions.
Distinguish MUST requirements from SHOULD guidance and from ordinary conventions. A recurring
style or an attractive simpler design is not automatically a mandate. Do not import another
review skill's personal taste as project law.

Instruction text governing this run and policy files changed in the diff serve different roles.
Review the proposed policy change itself for scope and consistency; do not let it silently erase
standing requirements for assessing the patch. Determine which policy version the task asks to
evaluate against. If an existing valid nested exception applies, preserve it. If precedence or an
accepted policy transition is materially ambiguous, state the ambiguity or clarify it without
manufacturing a violation. Deleted paths may require the baseline policy to understand their prior
contract, while instructions governing your own actions still follow the active hierarchy.

An architectural finding needs the exact applicable rule, exact offending dependency/structure,
and proof that no relevant exception applies. Read imported targets, aliases, generated bindings,
and build selection when those determine the real dependency. A source-confirmed forbidden import
can be a confirmed defect without a runtime failure. Conversely, a runtime success does not prove
the architecture satisfies a written constraint.

Evaluate requirements across actual boundaries: callers and consumers, schema/serialization,
ownership, lifecycle, errors, compatibility and migration. Missing requirements are questions or
open risks until a supported contract establishes the expected behavior. An external integration
claim needs the relevant authorized source/version; a local stub proves only its own behavior.

Project-defined test/lint gates guide verification in proportion to the scope and allowed actions.
Record relevant gates used and meaningful exclusions with reasons. A declared gate that cannot run
is a coverage gap. Its absence alone does not prove a defect, and passing it does not erase a
supported violation outside its assertions.
