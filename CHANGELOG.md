# Changelog

All notable changes to PasteLoop. Versions follow [Semantic Versioning](https://semver.org).

## Unreleased

<!-- One line per entry: GitHub release notes keep line breaks. -->

- When another app already uses PasteLoop's shortcut, Settings says so under the shortcut, with a Try Again button for after you quit that app. Before, the shortcut did nothing and nothing said why.

## 1.3.0 — 2026-11-25

- Releases are signed with a Developer ID and notarized by Apple, so macOS opens a downloaded copy without the Open Anyway step. After updating from an earlier version, remove PasteLoop from the Accessibility list once and add it again; later updates keep the permission.

## 1.2.2 — 2026-11-16

- Security: the bundled SQLite is updated to 3.54.1 (CVE-2026-119375, RUSTSEC-2026-0459). Before, opening a crafted database together with its write-ahead log could return stale memory; PasteLoop opens databases it did not create when importing from Paste or restoring a backup.

## 1.2.1 — 2026-10-25

- Space types a space in the search field, the rename and text editor, and the collection name field. Before, it opened the preview, and in the editor it closed the edit unsaved.
- In the search field the arrow keys move through the cards, as they do when the cards have focus, instead of moving the text cursor.

## 1.2.0 — 2026-10-24

- File cards show the picture of an image file, such as a copied screenshot, with its name below. PasteLoop keeps a smaller copy, so the picture stays after the file is moved or deleted, and the text in it is searchable. Running the Paste import again adds the pictures Paste kept with file clips.
- Quitting is instant: the bar, menu-bar icon, and shortcuts go away at once, and the final iCloud backup finishes in the background. Reopening right away waits for it.
- Importing from Paste brings over images and files too: the importer now reads the clips Paste stores outside its database, which are most images and files and the longest texts. It also finds the Mac App Store edition of Paste, and running it again only adds what is missing, without duplicating collections.
- A copy that carries only HTML (from web views and Chromium browsers) becomes a text card with readable text instead of an empty one.

## 1.1.0 — 2026-10-23

- Optional backup to iCloud Drive, asked about once on first launch. It runs on its own after changes settle and before quitting, and a new Mac or a fresh macOS install restores history, collections, and settings automatically. The live database never syncs; a compressed snapshot (36 MB for 110k items) and the stored files do. `pasteloop backup` and `pasteloop restore --from <folder>` do the same from a terminal.
- Return now pastes text without its formatting, and Shift-Return pastes it with formatting. Images and files still paste as themselves on Return and as paths on Shift-Return. Settings → General → Paste text switches the default back. The context menu names the second paste for each kind of card ("Paste with Formatting", "Paste as Path").
- Copies from an iPhone (Universal Clipboard) are captured: PasteLoop waits for their types to arrive, and fetching them no longer blocks the bar. Links that carry only a URL are captured too.
- Every paste explains how to allow pasting into apps while Accessibility permission is missing, instead of silently copying; Don't Ask Again (or a Settings switch) turns that off.
- In any dialog, Return presses the highlighted button, so a second Return on the Accessibility explanation opens System Settings.
- The Settings window opens above the bar, shrunk to fit, instead of underneath it.
- The ignore list's box grows with its text instead of letting lines run below it.

## 1.0.0 — 2026-09-27

First public release.

- Clipboard history in a bar of cards along the bottom of the screen, shown with Shift-Cmd-V
  over any app without taking focus from it. The bar can be resized and wraps into several
  rows when tall enough.
- Captures text with its rich formatting, links, images, files, and colors. Skips concealed
  and transient entries from password managers and any application you ignore.
- Paste into the previous app with Return, as plain text with Shift-Return, or by number with
  Cmd-1 to Cmd-9. Plain-text paste of an image pastes the path of a PNG copy; of files, their
  paths.
- Instant search over 100k+ items: titles, text, link titles, app names, and text recognized
  inside images. Chips filter by type, app, date, and collection.
- Collections: named, colored lists whose items never expire.
- Paste Queue: copy several things, then paste them one Cmd-V at a time.
- Preview window for every kind, sized to the image up to 90% of the space above the bar.
- Reopening within a minute returns to the same list, search, and card.
- A rolling position counter in the toolbar; Up jumps to the first card.
- Import of text, link, and color history from the Paste app.
- `pasteloop` command line: search, get, recent, add, export, stats.
- Retention from one day to forever, pause capture, launch at login, hidden from screen
  sharing by default.
