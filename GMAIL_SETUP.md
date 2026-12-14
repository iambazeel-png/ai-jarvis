# Optional Gmail sending (OAuth, no passwords)

`super_assistant` can create email drafts without setup. To **send** mail using
`gmail_secure`, you must configure OAuth for your own Gmail account.

1. In Google Cloud Console create/select a project, enable **Gmail API**.
2. Configure OAuth consent screen. For a personal testing app, use *External / Testing*
   and add your own Google email as a test user. Google may require extra checks.
3. Under **Credentials**, create an **OAuth client ID** of type **Desktop app**.
4. Download the client JSON and save it as `config/gmail_oauth_client.json`.
   **Never upload or commit this file.** It is excluded by `.gitignore`.
5. Install dependencies with `python -m pip install -r requirements.txt`.
6. Ask Jarvis to send an email. A local **Windows Yes/No dialog** must be clicked
   before any email can be sent. The first time, Google will open a sign-in and
   permissions screen; sign in yourself. The OAuth token is stored at
   `~/.jarvis_gmail_oauth_token.json` on your computer; don't share it.

This workflow is not available unless you do the OAuth setup. Google may impose
verification requirements or API limits. Never enter your Gmail password into
Jarvis chat. For security, remove the local token file to revoke Jarvis's local
OAuth token, and revoke third-party access in Google Account settings too.

## Limits

- Sending requires a Windows desktop and manual local confirmation.
- It does not read Gmail or fetch passwords.
- WhatsApp calling and arbitrary third-party messaging are not enabled by this
  OAuth setup. The existing `send_message` action may automate supported web or
  desktop interfaces, but it must not claim success until verified.
