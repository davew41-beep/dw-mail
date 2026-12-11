# Changelog

## 1.4 — 11 December 2026

First public release.

- Gmail over standard SMTP and IMAP, with a Google App Password. No browser
  sign-in, no Google library in the middle.
- Folders: Inbox, Starred, Sent, Drafts, Trash, Spam, All Mail.
- Read plain text and HTML, with clickable links and a mailto: link that opens a
  new message. Select, copy and print.
- Write with To, Cc, Bcc, signature, drafts, attachments, Ctrl+Enter send, and
  address autocomplete.
- Multi-select, archive, spam, move to folder, empty trash and spam, and undo for
  a move or a delete.
- Local search with `from:`, `subject:` and `has:attachment`, an optional Gmail
  server search, and quick filters for All, Unread, Starred and Attachments.
- Automatic check, with every message cached as an `.eml` file.
- Shortcuts: F5, Del, Ctrl+R, Ctrl+Shift+R, Ctrl+Shift+F, Ctrl+Z.
- Settings in `%APPDATA%\DW MAIL\config.json`, and the cache in
  `%APPDATA%\DW MAIL\cache`.
