---
name: google-vids-hub-access
description: Connect to and verify editable access to the live Google Vids web editor through the local browser CDP hub without using the built-in browser, installing extra plugins, or downloading video files. Use when the user shares a docs.google.com/videos URL and wants an agent to open, attach to, inspect readiness of, or cleanly close a Google Vids editor session via the local CDP hub. Do not trigger for general video-editing tutorials, local MP4/FFmpeg editing, Drive-only file sharing/renaming, or non-Vids Google Docs, Sheets, or Slides.
---

# Google Vids Hub Access

Use this workflow to attach to a native Google Vids web document (`application/vnd.google-apps.vid`) directly inside the live Google Vids editor (`https://docs.google.com/videos/d/<VIDEO_ID>/edit`) via the local hub's authenticated Chromium/Brave CDP daemon and Playwright.

## Why Use the Local CDP Hub
- Native Google Vids files have no public scene-editing REST API; Drive CLIs can inspect metadata/permissions (`canEdit`) but cannot open or mutate scenes.
- Reusing the local hub's Google-authenticated CDP browser profile avoids signing into an unauthenticated built-in browser, installing new plugins, or downloading/re-uploading MP4 files.

## Prerequisites & Machine Assumptions
- **Local CDP hub daemon (machine-specific):** A local browser CDP daemon CLI (`<CDP_DAEMON_CLI>`) backed by a dedicated Google-authenticated Chromium/Brave profile exposing a localhost CDP endpoint (`<CDP_ENDPOINT>`, default `http://127.0.0.1:9333`).
- **Playwright runtime (machine-specific):** Node.js with Playwright (`<PLAYWRIGHT_MODULE>`) able to call `chromium.connectOverCDP('<CDP_ENDPOINT>')`.
- **Target URL:** A Google Vids share or editor URL (`https://docs.google.com/videos/d/<VIDEO_ID>/play...` or `/edit`).
- **Authorization:** Only connect to and modify the specific `<VIDEO_ID>` requested by the user. Past permission does not carry over as standing permission.

## Procedure

1. **Normalize the URL to editor mode.**
   - Convert any `/play` URL (`https://docs.google.com/videos/d/<VIDEO_ID>/play?usp=sharing`) to:
     `https://docs.google.com/videos/d/<VIDEO_ID>/edit`
   - Optional pre-check: if a read-only Drive CLI is already configured, verify `mimeType` is `application/vnd.google-apps.vid` and `canEdit: true` before launching the browser. Do not install new plugins solely to reach the web editor.

2. **Start the local headless CDP daemon.**
   ```sh
   node <CDP_DAEMON_CLI> daemon start
   ```
   - Use headless mode by default. Only launch a visible window if the user explicitly asks to inspect visually or complete sign-in/verification interactively.

3. **Attach over CDP and clear stray restored tabs.**
   - Connect via `chromium.connectOverCDP('<CDP_ENDPOINT>')` and grab `context = browser.contexts()[0]`.
   - Check `context.pages()` immediately and **close every extra page beyond page `0`**. This prevents accumulated restored tabs from launching parallel page-load storms that trigger rate limits or anti-bot checks.
   - Set viewport on page `0` to `1440×900` (fits stage, timeline, and right rail cleanly).

4. **Navigate to the Google Vids editor and verify access.**
   - Navigate page `0` to `https://docs.google.com/videos/d/<VIDEO_ID>/edit` (`waitUntil: 'domcontentloaded'`) and wait up to `20s` for editor hydration.
   - Check the final URL and DOM state before handing off to editor work:
     - **Blocked by auth or anti-bot:** Final URL redirects to `accounts.google.com`, `google.com/sorry`, or any verification screen -> stop immediately (see Stop Conditions).
     - **View-only:** Page shows `"View only"` or `"Request edit access"` -> stop immediately without clicking `"Request edit access"`.
     - **Editable editor ready:** Confirm all three signals:
       - Menubar active (`[role="menubar"] [role="menuitem"]`: `File`, `Edit`, `View`, `Insert`, `Format`, `Scene`, `Arrange`, `Tools`, `Help`).
       - Cloud save indicator present (`[aria-label*="Saved to Drive"]` or `[aria-label*="Document status"]`).
       - Timeline scene cards mounted (`[role="button"][aria-label^="Scene "][aria-label*=" of "]`).
   - Click `[aria-label="Zoom to fit timeline"]` once loaded so off-screen scenes are visible and clickable on the timeline.

5. **Hand off safely and verify cloud save after edits.**
   - If destructive edits will be performed in this session, create a named restore point first via **File → Version history → Name current version**.
   - After any editing script completes, wait until the status indicator confirms `Document status: Saved to Drive.` before closing or disconnecting.

6. **Reset the tab and tear down the CDP daemon cleanly (mandatory).**
   - Navigate page `0` back to `about:blank` **before** calling `browser.close()` so the browser profile does not save an active Google Vids tab into session restore.
   - Disconnect Playwright (`await browser.close()` — disconnects CDP without corrupting the profile).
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
- **View-only permissions:** Stop, tear down CDP, and report the permission gap instead of requesting access automatically.
- **Profile locked (`profileLockedByExternalProcess: true`):** Stop and ask the user to close the other browser window holding that profile; never kill unrelated user browser processes.
- **Session-restore bloat (`Default/Sessions`):** Do not modify or delete browser profile files outside the workspace without explicit user authorization; rely on closing stray pages on attach and navigating to `about:blank` before disconnect.
- **Unsaved changes:** If `Saved to Drive` does not appear after edits, do not force-kill the browser; report the exact document status so edits are not lost.
- **Hub CDP unavailable:** Fall back to reporting the blocker (or read-only Drive metadata inspection if configured) rather than silently switching to an unauthenticated built-in browser or downloading video files.

## Verified vs. Untested Scope
- **Verified live (Windows 11, PowerShell 5.1, headless Brave CDP):** Daemon startup, stray-tab closing, `/play` → `/edit` navigation, editability/menubar/timeline/`Saved to Drive` verification, `Zoom to fit timeline`, Version History naming, `about:blank` reset, and clean daemon teardown (`running: false`, `profileLockedByExternalProcess: false`).
- **Untested:** Non-Windows hosts, multi-account Google switching (`?authuser=N`), and non-Playwright CDP clients. Verify these in a safe test before relying on them.
