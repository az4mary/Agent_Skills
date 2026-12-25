---
name: gemini-notebook-hub-access
description: Connect to and verify authenticated access and UI readiness for a Gemini Notebook (notebook.google.com / notebooklm.google.com) through the local browser CDP hub without using the built-in browser, installing extra plugins, or exporting files. Use when the user shares a notebook.google.com or notebooklm.google.com URL and wants an agent to open, attach to, inspect available panels/features in, or cleanly close a notebook session via the local CDP hub. Do not trigger for general NotebookLM tutorials, local Markdown/PDF synthesis, Google Drive-only file sharing, or Gemini Web chat threads.
---

# Gemini Notebook Hub Access

Use this workflow to attach to a Gemini Notebook web workspace (`https://notebook.google.com/notebook/<NOTEBOOK_ID>`) directly via the local hub's authenticated Chromium/Brave CDP daemon and Playwright.

## Why Use the Local CDP Hub
- Consumer Gemini Notebook workspaces have no public REST API for managing sources, chat state, or Studio tools.
- Reusing the local hub's Google-authenticated CDP browser profile avoids signing into an unauthenticated built-in browser, installing extra plugins, or manually exporting content.

## Prerequisites & Machine Assumptions
- **Local CDP hub daemon (machine-specific):** A local browser CDP daemon CLI (`<CDP_DAEMON_CLI>`) backed by a dedicated Google-authenticated Chromium/Brave profile exposing a localhost CDP endpoint (`<CDP_ENDPOINT>`, default `http://127.0.0.1:9333`).
- **Playwright runtime (machine-specific):** Node.js with Playwright (`<PLAYWRIGHT_MODULE>`) able to call `chromium.connectOverCDP('<CDP_ENDPOINT>')`.
- **Target URL:** A notebook URL such as `https://notebook.google.com/notebook/<NOTEBOOK_ID>` (preserve the exact host/path the user gives; note any redirect to `notebooklm.google.com` or `notebook.google.com`).
- **Authorization:** Only connect to the specific `<NOTEBOOK_ID>` requested by the user. Default to read-only inspection unless the user explicitly authorizes mutations (adding/deleting sources, sending chat turns, or generating Studio artifacts). Past permission does not carry over as standing permission.

## Procedure

1. **Start the local headless CDP daemon.**
   ```sh
   node <CDP_DAEMON_CLI> daemon start
   ```
   - Use headless mode by default. Only launch a visible window if the user explicitly asks to inspect visually or complete sign-in/verification interactively.

2. **Attach over CDP and clear stray restored tabs.**
   - Connect via `chromium.connectOverCDP('<CDP_ENDPOINT>')` and grab `context = browser.contexts()[0]`.
   - Check `context.pages()` immediately and **close every extra page beyond page `0`** so accumulated restored tabs do not trigger parallel reload storms or anti-bot checks.
   - Set viewport on page `0` to `1440×900` (renders Sources, Chat, and Studio panels simultaneously without collapsing panes).

3. **Navigate to the notebook and verify access & panel readiness.**
   - Navigate page `0` to `https://notebook.google.com/notebook/<NOTEBOOK_ID>` (`waitUntil: 'domcontentloaded'`) and wait up to `20s` for Angular components to hydrate.
   - Check the final URL and DOM state before reporting readiness or handing off to workspace tasks:
     - **Blocked by auth or anti-bot:** Final URL redirects to `accounts.google.com`, `google.com/sorry`, or any verification screen -> stop immediately (see Stop Conditions).
     - **Access denied / view-only:** Page shows `"Request access"`, `"You need access"`, or disabled title/query controls -> stop and report exact access state without clicking `"Request access"`.
     - **Authenticated workspace ready:** Inspect these four verified UI anchors:
       - **Header (`<notebook-header>`):** Editable notebook title `<input>` (`disabled === false && readOnly === false`), `+ Create notebook`, `Share notebook` (check enabled/disabled), `Notebook configuration`, `Settings`, and optional tier badge (`<pro-badge>`).
       - **Sources panel (left):** `<source-discovery-query-box>`, `+ Add sources`, `+ Create note`, source count, and `Select all` / per-source checkboxes.
       - **Chat panel (center, `<chat-panel>`):** `<query-box>` containing `textarea[aria-label="Query box"]` (`disabled === false`), `[aria-label="Open connected apps menu"]`, `[aria-label="Submit"]`, and existing summary/chat history.
       - **Studio panel (right, `<studio-panel>` & `<artifact-library>`):** Enabled Studio creation tiles (such as Audio Overview, Slide Deck, Video Overview, Mind Map, Reports, Flashcards, Quiz, Infographic, Sites, Comics) and any already-generated artifacts.

4. **Keep inspection non-destructive unless mutations are authorized.**
   - During access or capability checks, do **not** submit chat prompts, click Studio generation tiles, toggle/delete sources, or alter sharing controls.
   - If visual confirmation is needed, capture a temporary `1440×900` screenshot in `<SCRATCH_DIR>` and delete temporary scripts (and unwanted scratch images) during cleanup.

5. **Reset the tab and tear down the CDP daemon cleanly (mandatory).**
   - Navigate page `0` back to `about:blank` **before** calling `browser.close()` so the browser profile does not save active notebook tabs into session restore.
   - Disconnect Playwright (`await browser.close()`).
   - Stop the daemon and verify both process exit and profile unlock:
     ```sh
     node <CDP_DAEMON_CLI> daemon stop
     node <CDP_DAEMON_CLI> daemon status
     ```
   - Confirm `daemon status` reports `running: false` and `profileLockedByExternalProcess: false`.
   - Delete any temporary `.mjs` helper scripts from `<SCRATCH_DIR>`.

## Shell Notes
- **Windows PowerShell 5.1:** Do not chain commands with `&&` or `||`. Separate commands with `;` and check `$LASTEXITCODE` between steps.

## Stop Conditions & Fallbacks
- **Auth redirect (`accounts.google.com`) or anti-bot gate (`google.com/sorry`):** Stop immediately without attempting any bypass or CAPTCHA solve, tear down headless CDP, and ask the user to sign in or verify in a visible browser window.
- **Access denied or view-only:** Stop, tear down CDP, and report the exact permission state without clicking `"Request access"`.
- **Profile locked (`profileLockedByExternalProcess: true`):** Stop and ask the user to close the other browser window holding that profile; never kill unrelated user browser processes.
- **Session-restore bloat (`Default/Sessions`):** Do not modify or delete browser profile files outside the workspace without explicit user permission; rely on closing stray pages on attach and navigating to `about:blank` before disconnect.
- **Hub CDP unavailable:** Report the blocker rather than silently switching to an unauthenticated built-in browser or installing unrequested plugins.

## Verified vs. Untested Scope
- **Verified live (Windows 11, PowerShell 5.1, headless Brave CDP, read-only):** Daemon startup, stray-tab closing, `notebook.google.com/notebook/<NOTEBOOK_ID>` navigation, `<notebook-header>` / `<source-discovery-query-box>` / `<chat-panel>` / `<query-box>` / `<studio-panel>` / `<artifact-library>` readiness and feature inspection, `about:blank` reset, and clean daemon teardown (`running: false`, `profileLockedByExternalProcess: false`).
- **Untested:** Mutating or deleting sources via UI, submitting chat queries, triggering Studio artifact generation, creating new notebooks, `notebooklm.google.com` host redirect variations, non-Windows hosts, multi-account `?authuser=N` switching, and non-Playwright CDP clients. Verify these safely before relying on them.
