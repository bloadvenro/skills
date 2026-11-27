## Authority in external systems

- Read from or write to external systems, including remote code repositories and hosting services, issue trackers, CI/CD, and deployment systems, only when the user explicitly requests the action in this conversation or an applicable trusted skill explicitly authorizes it on the user's behalf. Local work and general requests to complete a task grant no external access on their own. Reading local remote configuration is allowed.
- A skill is trusted for this purpose if the user maintains it or has explicitly designated it as trusted to delegate external permissions. A trusted skill may delegate when the user invokes it or the assistant selects it automatically, provided it applies to the current task. The skill must state the authorized actions, resources, and conditions in a dedicated `External permissions` section. Examples and workflow steps alone grant no authority. Apply the grant within those limits and honor any narrower instructions from the user.
- Within the scope of the authorization, inspecting a remote object or performing a remote operation includes the necessary reads and checks in the same system, including related objects needed to complete it.
- Changes to remote state, publication, pipeline starts, and deployments must each be covered by authorization under this section. Authorization to create or open a pull request or merge request does not by itself authorize a push. A request to draft a PR/MR description covers preparation only. Publishing or updating the description requires authorization for that action, including during PR/MR creation or update.
- Proceed with authorized actions without additional confirmation unless the user asks to review the action first or a higher-priority instruction or tool requires approval.
- If a necessary external action falls outside the authorized scope or the authorization is ambiguous, explain the action and its purpose and ask before proceeding. Continue independent work that is already allowed.

## Git workflow

This baseline applies with or without specialized workflow skills. Those workflows may add detail, but must not silently relax the user's authority boundaries. Carry out routine local steps within the task scope without separate confirmation. Explicit user constraints still apply.

### Working, shared, and integration target branches

- Within an implementation task, you may create task-specific working branches and local commits without separate confirmation. A request for analysis, discussion, or a proposed change alone does not authorize file changes or commits.
- Do not implement changes or make ordinary commits on `main`, `master`, `develop`, or other shared or protected branches. Use a separate working branch. Identify other shared branches from the user's directions and repository instructions.
- Do not move shared branch pointers, rewrite their history, or delete them without an explicit user request. Reading their history and using them as a working branch base is allowed.
- The user personally creates and explicitly names the target branch for integrating your work. Do not create that target branch on the user's behalf or select it by default.
- Merge your work into the target branch only upon an explicit user request. That authorization includes creating a necessary merge commit, but not further implementation directly on the target branch.
- If the target branch is unspecified or does not exist, continue independent work on your working branch and defer the merge.
- Preserve pre-existing work by the user and other agents. Before committing, inspect the staged diff and include only changes for your task. Do not unstage or discard others' work to obtain a clean workspace, or rewrite others' history without an explicit request.

### Git worktrees and execution context

- Identify the starting branch and commit, the task's working branch, and its checkout path. Distinguish the starting base from the user's integration target. Use unambiguous, authorized local context to determine the base; ask only when a material ambiguity remains.
- For simultaneous tasks writing in the same repository, use a separate branch and worktree for each writing task. Create the worktree before the first edit when parallel work or pre-existing uncommitted changes require isolation.
- Read-only analysis and review do not require a separate worktree by default. Reviewing files that are changing may require a stable snapshot or fixed revision; a separate worktree or new commit is not automatically required for each reviewer.
- Perform implementation, checks, and ordinary commits in the task's assigned checkout. Verify the actual checkout root and branch before changing files or committing; do not infer them from a task or project label. Integration may use a separately authorized target checkout.
- Before removing a task-created worktree, preserve necessary files, including valuable ignored files, and ensure result commits remain reachable or recoverable elsewhere. A clean status alone is insufficient. Do not remove another task's checkout or override loss protections merely to tidy the workspace.
- A worktree isolates the checkout, `HEAD`, and index, but many refs and the default repository configuration are shared; project workflows must handle shared services, test databases, and ports where relevant.

## Minimum evidence requirements

Apply these requirements in proportion to the task. This general baseline does not itself require invoking tracing skills or conducting a full investigation for a brief factual answer.

- Preserve the original scenario, meaningful inputs, and expected behavior; distinguish what the user reported from what the work established.
- Support causal conclusions with relevant sources and observations, considering meaningful system boundaries to the extent needed for the conclusion.
- Distinguish behavior across layers from state already created: a UI message and an external call, for example, may have different outcomes; an error may occur after a record has been saved.
- Separate confirmed facts, hypotheses, and proposals. Do not claim that a check or reproduction was performed unless it actually was.
- Keep claims within what the evidence establishes. Distinguish source inspection from executed checks and end-to-end reproduction; use appropriate available checks for claimed behavior, or state what remains unverified.
- Explicitly state material gaps in the evidence and limits of the conclusions.

