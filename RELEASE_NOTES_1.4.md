DW MAIL 1.4 — first release.

A small, dark Gmail client for Windows. Standard SMTP and IMAP, a Google App
Password, and nothing else in the middle.

**File**

- `DW_MAIL_Setup.zip` — Windows 10 and 11, 64-bit. Unzip it, then run the setup
  inside.

Windows may show "Windows protected your PC", because the setup is not signed
with a paid certificate. Click **More info**, then **Run anyway**.

**What you need first**

Google removed "less secure apps", so you need an App Password:
`myaccount.google.com/security` → turn on 2-Step Verification → App passwords →
create one for "Mail". It is 16 characters, shown once, no spaces.

**What it does**

- Inbox, Starred, Sent, Drafts, Trash, Spam, All Mail.
- Read in plain text or HTML, with clickable links, copy and print.
- Write with Cc, Bcc, signature, drafts, attachments, and Ctrl+Enter to send.
- Archive, spam, move, empty trash, and undo a move or a delete.
- Search with `from:`, `subject:` and `has:attachment`, plus quick filters.
- Automatic check, with every message cached on disk as an `.eml`.
- Shortcuts: F5, Del, Ctrl+R, Ctrl+Shift+R, Ctrl+Shift+F, Ctrl+Z.

**About the password file**

The App Password is stored in plain text in `%APPDATA%\DW MAIL\config.json`, on
your own machine. Treat that file like a password.

Free to use. It is donationware: Venmo [@Davew41](https://account.venmo.com/u/Davew41).
Support: [dwhitepix.com](https://dwhitepix.com)
