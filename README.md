<p align="center">
  <img src="images/logo.png" alt="DW MAIL" width="150">
</p>

<h1 align="center">DW MAIL</h1>

<p align="center">
  <b>A small, dark Gmail client for Windows.</b><br>
  Standard SMTP and IMAP, a Google App Password, and nothing else in the middle.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?logo=windows&logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/price-free%20%C2%B7%20donationware-2ea44f" alt="Free and donationware">
  <img src="https://img.shields.io/badge/version-1.4-8a8f98" alt="Version 1.4">
</p>

---

## What it does

- **Folders**: Inbox, Starred, Sent, Drafts, Trash, Spam, All Mail.
- **Read**: plain text and HTML, with links you can click. A web link opens your
  browser; a `mailto:` link opens a new message. The body can be selected, copied
  and printed.
- **Write**: To, Cc, Bcc, signature, drafts, attachments by browse or drag-and-drop,
  Ctrl+Enter to send, and address autocomplete.
- **Organize**: multi-select, archive, spam, move to folder, empty trash and spam,
  and undo for a move or a delete.
- **Find**: local search with `from:`, `subject:` and `has:attachment`, an optional
  Gmail server search, and quick filters for All, Unread, Starred and
  Attachments.
- **Sync**: automatic check, with every message kept as an `.eml` file on disk.
- **Shortcuts**: F5 refresh, Del delete, Ctrl+R reply, Ctrl+Shift+R reply all,
  Ctrl+Shift+F forward, Ctrl+Z undo.

---

## First-time Gmail setup

Google removed "less secure apps" in 2022, so it must be an **App Password**.

1. Go to `myaccount.google.com/security`.
2. Turn on **2-Step Verification** — an App Password needs it.
3. In Security → **App passwords**, make one for "Mail". It is 16 characters and
   shown once. Copy it with no spaces.
4. In DW MAIL → **Settings**: your full Gmail address, the App Password, a display
   name. The servers are already filled in: `smtp.gmail.com:587` and
   `imap.gmail.com:993`.
5. Click **Test Connection**. A green dot means it works.

Settings live in `%APPDATA%\DW MAIL\config.json`.

**About that file:** the App Password is stored there in plain text, on your own
machine. Treat the file like a password and do not share it.

---

## Download

Go to [Releases](../../releases/latest) and take **`DW_MAIL_Setup.zip`**.

1. Unzip it.
2. Run the setup inside.
3. Fill in Settings, click Test Connection.

**A note about the blue box.** Windows may say "Windows protected your PC",
because the setup is not signed with a paid certificate. Click **More info**, then
**Run anyway**.

---

## What you need

- Windows 10 or 11, 64-bit.
- A Gmail account with 2-Step Verification and an App Password.
- No other software, no runtime to download.

---

## Free, and donationware

The program is free. No trial, no key, no countdown. If it earns its place on your
desk, you can send a little.

Venmo: [@Davew41](https://account.venmo.com/u/Davew41)

---

## Support

[dwhitepix.com](https://dwhitepix.com)

---

<p align="center">
  <b>BY W3VAD &amp; KC6MFX</b>
</p>
