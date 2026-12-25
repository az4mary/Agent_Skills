---
name: gemini-web-deep-research
description: Run, review, monitor, cancel, and safely retry Deep Research tasks inside the Gemini Web app (`gemini.google.com/app`), including selecting the requested model and thinking level, reviewing the proposed research plan before clicking `Start research`, and avoiding duplicate runs or stale-tab confusion. Use when a user asks an agent to launch or manage a Deep Research session in Gemini Web. Assumes browser access to an authenticated Gemini Web session is already established; do not trigger for regular non-research Gemini chat turns, local CLI/hub connection setup, or web searches that do not use Gemini Deep Research.
---

# Gemini Web Deep Research

Use this workflow to operate Gemini Web's **Deep Research** mode reliably, with explicit model/thinking-level confirmation, a plan-review gate, clean async waiting, and safe retry handling.

> **Prerequisite:** This skill assumes you already have an authenticated Gemini Web session (`https://gemini.google.com/app`) via your environment's existing browser-access skill or CLI. Do **not** duplicate hub startup or login steps here.

## Inputs to Confirm Before Starting
- **Research brief / prompt:** Clear topic, scope, required sections, target date range, output format, and source/citation expectations.
- **Model & thinking level (`<MODEL>`, `<THINKING_LEVEL>`):** e.g., confirm explicitly whether the user wants `Neon High` or another tier instead of silently keeping whatever default is selected in the composer.
- **Plan-approval gate:** Confirm whether to pause at the proposed research plan (`--plan-only` / manual review) or click `Start research` immediately if the plan matches the brief.

## Procedure

1. **Select the exact model and thinking level first.**
   - Start from a fresh chat (`https://gemini.google.com/app`) unless continuing a specific `<THREAD_URL>`.
   - Verify the active model picker displays the exact requested `<MODEL>` and `<THINKING_LEVEL>` **before** submitting the prompt. Do not assume the previous chat's setting persisted.
   - If using a CLI wrapper, pass the explicit model/thinking flags and still visually confirm the live composer if accuracy matters.

2. **Enable Deep Research mode.**
   - Confirm the `Deep research` chip/toggle is active inside the composer (`aria-label` typically changes to `Deselect Deep research` when enabled).
   - If not visible directly in the composer, open the `+` menu (`More tools` → `Deep research`).

3. **Submit a structured prompt safely.**
   - For long or multi-section briefs, read from a UTF-8 file (`<PROMPT_FILE>`) or pass via clean editor input rather than fragile shell-quoted inline strings (especially on Windows PowerShell 5.1).
   - Record the resulting `<THREAD_URL>` (and thread alias, if supported) immediately so future checks return to the exact same conversation.

4. **Review the proposed research plan (`Edit plan` / `Start research` gate).**
   - Wait for Gemini to finish hydrating the proposed research plan (`Edit plan` and `Start research` buttons visible).
   - Check that every required section, scope boundary, and output format from the brief is represented.
   - If any major requirement is missing or off-target, use **`Edit plan`** (or ask the user to confirm edits) before starting.
   - Only click **`Start research`** once the plan is approved and the requested `<MODEL>` / `<THINKING_LEVEL>` is confirmed.

5. **Wait asynchronously—do not tight-loop poll or duplicate.**
   - Server-side Deep Research routinely takes **10–60 minutes** (`"Researching N websites..."`, `"feel free to leave this chat"`).
   - Do **not** launch a second run on the same topic while one is already active.
   - Do **not** spam refreshes or rapid polling loops. Use a scheduled one-shot timer (e.g., 10 minutes or the interval requested by the user) and end the turn to wait cleanly.

6. **Handle cancellation, model switches, or retries cleanly.**
   - If the user asks to switch `<MODEL>` / `<THINKING_LEVEL>` or restart:
     1. Cancel any active local background watcher/script first so it cannot click buttons or write stale output.
     2. Confirm the previous run shows **`Research cancelled`** / **`You stopped this task`** (or has been stopped by the user).
     3. Verify only **one** intended thread/run is active before launching again.

7. **Check live server state safely (avoiding stale-tab traps).**
   - A Gemini Web tab left open through long quiet periods can display a stale or wedged UI (for example, showing an older cancelled card or missing the latest progress) even though server-side research is still progressing or finished.
   - Do **not** assume an active `Stop response` button or blank panel means research failed; wait for hydration after navigation.
   - When the user asks to check fresh progress after waiting, a single **page reload** of `<THREAD_URL>` is safe—reloading does **not** cancel server-side Deep Research.
   - **Extraction boundary:** Do not extract, overwrite, or close the research report until the run has completed **and** the user has requested extraction (or explicitly authorized it for the task).

8. **Clean handoff when paused or complete.**
   - Report the exact `<THREAD_URL>`, active `<MODEL>` / `<THINKING_LEVEL>`, current visible state (`pending plan`, `researching`, `cancelled`, or `complete`), and any active timer or follow-up check scheduled.

## Shell & Automation Notes
- **Windows PowerShell 5.1:** Avoid fragile nested quoting inside `node -e "..."` for DOM selectors; put multi-line Playwright/DOM checks in a temporary `.mjs` script and delete it when done.
- **UI hydration:** Navigating directly to `<THREAD_URL>` can briefly render a nearly empty shell (`body.innerText` under a few hundred chars). Wait for hydration before concluding buttons or plans are missing.
- **Screenshots over CDP:** If standard screenshot calls hang waiting on web fonts, prefer direct CDP `Page.captureScreenshot`.

## Stop Conditions & Fallbacks
- **Wrong model or thinking level active:** Stop before clicking `Start research`, switch to the requested tier, and confirm visually.
- **Duplicate run risk:** Never start a second Deep Research chat for the same brief before cancelling or verifying the first run.
- **User asks to hold or not extract:** Respect the boundary immediately—leave the server-side run untouched and do not scrape partial results.
- **Ambiguous plan edits:** Pause at `Edit plan` and ask the user rather than guessing scope changes.

## Verified vs. Untested Scope
- **Verified live:** Composer `Deep research` toggle (`+ → More tools → Deep research`), plan-review gate (`Edit plan` / `Start research`), model/thinking confirmation (`Neon High`), live progress detection (`Researching 52 websites...`, `Stop response`), cancellation confirmation (`Research cancelled` / `You stopped this task`), duplicate-task cancellation, safe timer-based waiting, and safe hydration checks on `<THREAD_URL>`.
- **Untested / Not verified in this draft:** End-to-end automated report extraction and Markdown conversion after a completed `Neon High` Deep Research run (intentionally skipped per user instruction). Verify extraction selectors safely on a finished run before relying on them unattended.
