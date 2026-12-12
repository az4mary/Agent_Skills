---
name: assistant-registry
description: Set up an Assistant Registry from scratch or maintain an existing one for any project. Infer the roster and work units from the brief, give assistants distinct human-style names, choose task-appropriate models and reasoning effort, and track verified completion.
---

# Assistant Registry

Use this for a new project even if it has no task list, named assistants, chats, or registry. A request to create the registry is enough to design the roster and assign responsibilities and settings in it. Don't ask the owner to supply names, pick models, or restate information already available.

## Find where it belongs

1. Use the current project folder, as identified by the active project or the user's explicit selection. For a new registry, create `Assistant_Registry.md` directly in that folder, not in a docs subfolder or an enclosing repository. For updates, reuse the existing canonical registry if there is one. Resolve the folder from project context; do not ask the user for an exact path when the current project is clear.
2. Respect any binding instruction requiring an explicit target path or prohibiting writes. If it blocks the write, first prepare the full registry and state the proposed path; ask only for the confirmation or input that is actually required. If there is no identifiable project or writable location, deliver the populated Markdown as an unsaved draft and identify the blocker. Never default to an unrelated project.

## Create the roster and choose settings

3. Translate the brief into concrete work units and acceptance checks. Derive the smallest useful roster from the actual work: give each assistant a distinct, natural human-style first and last name (an alias, not a claim about a real identity), a clear role, and ownership of exact deliverables or ranges. Keep existing identities and assignments when updating. Add a reviewer or lead when actual dependencies or evidence risk warrant it, not by default. If scope is thin, make and label reasonable assumptions in the accompanying message instead of returning an empty template. Only ask questions that would materially change the roster or scope.
4. For every assistant, decide the model and effort from options actually available on the intended host. Use a fast model and low effort for routine extraction, formatting, or scripted checks; a capable general model and medium effort for drafting and bounded synthesis; a stronger reasoning model and higher effort for conflicting evidence, tricky dependencies, or high-stakes audits. Choose a specialized mode when the task needs its tools. Give one short why tied to that assignment. If options aren't exposed, assign a model class and effort target as **Planned**, or say **Service-managed** where the mode controls them. Don't invent model IDs or report planned settings as applied.
5. If the user requested staffing or launch as well as the registry, reuse matching chats, set the chosen settings at launch where supported, give each assistant its name and assignment, and set its chat title to that name where supported. Verify the settings and chat before marking them live. Creating the registry alone does not authorize starting work or renaming unrelated chats: use **Not started** and record the assigned settings as **Planned** for roles not yet launched.

## Write and maintain the file

6. Use one row per assistant and these four columns unless the owner explicitly requests another schema: **Assistant | Chat | Assignment | Current Status**. Put chat link or label, model, effort, and short rationale on separate `<br>` lines in **Chat**. Link only the verified existing chat and only if the audience is authorized. In **Assignment**, put a short stable task summary first and list each approved work unit on its own `<br>` line. Use exactly the intended ranges or milestones; don't split them into smaller reporting units. Repeat those same work units under **Current Status**, in the same order, each prefixed `☐` (pending) or `☑` (verified complete). Escape literal Markdown pipes in cells.
7. For ordinary progress, change only the relevant tick and do it promptly after verifying the output, exact scope, and any required handoff or review. Never mark an entire workload complete because one input arrived. Allow incremental review, but keep the reviewer pending until all required inputs are reconciled. Preserve owner approval as its own gate where required. If a tick is wrong or the work reopens, clear it and record why outside the table. Don't rewrite stable assignment summaries unless the owner changes the scope.
8. Reopen the saved registry (or validate the draft). Check the roster is useful, each assistant has a natural name and task-specific settings with rationale, chat status is honest, every assignment has a matching tick, and no unauthorized work or publication occurred. Report the saved location or clearly say the draft was not saved.

## Fresh-project example

For “Create an Assistant Registry for this onboarding project” in an identified project with a brief but no assistants or file, create the registry directly in the current project folder rather than asking for a path or names. If the brief calls for an inventory and a policy review, the tasks should get different settings:

| Assistant | Chat | Assignment | Current Status |
| --- | --- | --- | --- |
| Avery Lane | Not started<br>Model: Fast general model (planned)<br>Effort: Low (planned)<br>Why: Inventory is repeatable extraction. | Inventory the current documentation.<br>Source inventory | ☐ Source inventory |
| Priya Shah | Not started<br>Model: Stronger reasoning model (planned)<br>Effort: High (planned)<br>Why: Resolve contradictions in policy sources. | Reconcile conflicting onboarding policies.<br>Policy reconciliation | ☐ Policy reconciliation |
