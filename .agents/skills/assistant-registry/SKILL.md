---
name: assistant-registry
description: Create or update a project's Assistant Registry when asked to track which agents own which assignments, where their chats are, what model and effort they use, and which work has been verified.
---

# Assistant Registry

Create or maintain `Assistant_Registry.md` in the project’s designated location. Reuse its canonical file; do not create a competing copy. Use an existing owner-approved schema if different. Do not use this skill to start assistants, rename chats, publish the registry, or advance a project stage unless separately authorized.

1. **Establish scope.** Read the current project brief, assignment decisions, and existing registry. Determine the approved work units (periods, stages, milestones, or deliverables) and who owns each. Do not split a period into individual years or turn supporting evidence into separate assignments. If the scope conflicts or an assignment cannot be verified, preserve the existing record and identify the ambiguity.
2. **Create the registry.** Use one row per assistant or role assignment and exactly four columns by default: **Assistant | Chat | Assignment | Current Status**. Use the agreed assistant name. Under Chat, link the verified existing thread if its audience is allowed to open it; otherwise use a non-sensitive chat label. In that same cell, add verified model, reasoning effort, and a short task-specific rationale. Record “Not exposed” or “Service-managed” where applicable, and distinguish a recommendation from an actual setting. If choosing settings is authorized, prefer the least costly effort adequate for the work; use higher effort for difficult evidence checks or reconciliation. Never infer a hidden model or effort from another chat’s settings.
3. **Keep the assignment stable.** In Assignment, put a short role summary first, then each full approved work unit on its own `<br>` line. If all researchers own all periods, list every period for each one. If reviewers own separate periods, list only their own. Repeat those units in the same order under Current Status, one per line prefixed `☐` (pending) or `☑` (verified complete). Escape literal pipe characters in cells. Do not add progress notes or a separate report inside the table.
4. **Update only verified status.** Update the relevant tick immediately after checking the required artifact, scope, and applicable handoff or approval. In ordinary progress updates, change only Current Status checkmarks; do not rewrite the assignment summary, change the periods, or add columns. Keep “submitted” and “verified complete” distinct. A reviewer who receives reports incrementally may review them immediately but stays pending until every required input is reconciled. A lead’s audit is not the owner’s approval. One assistant’s completed work does not complete another’s assignment. If a previous tick was wrong or the owner reopens the work, clear it and record the reason outside the registry.
5. **Verify and report.** Reopen the saved file, confirm the four columns, stable summaries, one-to-one assignment/status rows, working authorized chat references, and intended tick changes only. If two agents may edit the file, re-read the current version before applying a targeted update. If you cannot access the canonical file, provide a clearly labeled draft or proposed patch, and say it was not saved. Keep private links and tokens out of public destinations; never publish the registry just because the skill itself is public.

## Example

| Assistant | Chat | Assignment | Current Status |
| --- | --- | --- | --- |
| Avery Lane | Research chat<br>Model: Not exposed<br>Effort: Service-managed<br>Why: The research service manages source retrieval. | Research the approved periods.<br>1990–1999<br>2000–2009 | ☑ 1990–1999<br>☐ 2000–2009 |
