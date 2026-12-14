# Jarvis LVII — computer assistant upgrade

This ZIP contains the original LVII source with two extra auto-discovered tools:

- `actions/super_assistant.py` — YouTube search, play a numbered ordinary video,
  open an email draft, and attempt Discord logout by visually identifying its buttons.
- `actions/gmail_secure.py` — optional Gmail send by OAuth, with an unavoidable
  **local Yes/No confirmation** for every message. See `GMAIL_SETUP.md`.

## Installing on Windows

1. **Back up** your old `Mark-LVII-main` folder, then extract this ZIP to a new
   folder, e.g. `Jarvis-Upgraded`. Never overwrite your personal configuration.
2. In VS Code open the extracted project folder, open **Terminal > New Terminal**.
3. If you haven't installed dependencies before:

   ```powershell
   py -m pip install -r requirements.txt
   py -m playwright install chromium
   ```
4. Configure the Gemini provider as explained in the original `readme.md` and
   run using its original launch instructions (`py main.py` where applicable).
5. Try "Search YouTube for funny cats" and "Play the third YouTube result for
   funny cats". The first uses your default browser; the second selects the
   third **ordinary video**, excluding Shorts/ads where the selectors allow.
6. For Gmail: "Draft an email to ..." opens your default email application.
   To actually send from Gmail, follow `GMAIL_SETUP.md` and ask Jarvis to send;
   a physical local approval is required for every email.

## What works and what does not

- Existing LVII already includes `browser_control`, `computer_control`,
  `screen_processor` and `send_message`. These can work together to handle
  more multistep tasks when the connected LLM chooses the appropriate tools.
- YouTube numbered playback uses Playwright's Chromium automation to find a
  result, then opens the selected URL in the default browser. Video order is
  what YouTube displays to the automation session; it may vary from your normal
  browser. YouTube layout or cookie popups may make selectors fail.
- Discord logout uses its screen/desktop tools to attempt the sequence on the
  visible Windows Discord app. If a button cannot be located, it stops and
  reports uncertainty instead of claiming a completed logout.
- Live screen awareness is already present but depends on OS permissions and
  model connectivity; it is not continuous unattended screen sharing.
- This upgrade does **not** read stored passwords, bypass logins, automatically
  accept security dialogs, or guarantee control of every app. Use the browser's
  own password autofill manually when signing in.
- Do not give any assistant unrestricted admin privileges. Keep a manual
  approval step for sending, purchases, account actions, and destructive tasks.

## Problems

- If YouTube says Playwright missing: `py -m pip install playwright`, then
  `py -m playwright install chromium`.
- If Gmail says not configured: follow `GMAIL_SETUP.md`; for drafts use the
  `super_assistant` action instead.
- If desktop actions fail, make sure Windows desktop is unlocked, the target
  app is in the foreground, and required screen-control permissions are on.
- Tools are auto-discovered at app launch: **restart Jarvis** after adding them.
