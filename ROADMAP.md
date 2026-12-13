# Roadmap

Roadmap for this fork of [Renakoni/marktext-android](https://github.com/Renakoni/marktext-android).

Milestones are worked on in order. Each one is finished, built by GitHub Actions and tested on a real device before the next one starts.

## Milestone 1 – Editor fixes and links between documents

Goal: a reliable editor that can navigate between documents.

- **Paste bug in the link dialog:** inserting a link from the clipboard doesn't offer a paste option.
- **Open links to other documents:** tapping a relative link such as `[Notes](notes.md)` opens that document in the editor.
  - Local files: resolve the path relative to the open document's folder.
  - Google Drive: look up the file in the same Drive folder as the open document.
  - Related upstream work: issue [#223](https://github.com/Renakoni/marktext-android/issues/223) / PR [#220](https://github.com/Renakoni/marktext-android/pull/220) (relative image paths for local folders).
  - Background: upstream deliberately treats relative links as non-openable (`src/features/editor/linkTargets.ts`).
- **Back navigation:** a back action that returns to the document the link was opened from, like a browser.
- Further items: to be added from the owner's list.

## Milestone 2 – Read-only mind map view

Goal: show the current document as a mind map, generated from the Markdown text.

- The Markdown text is the single source; the mind map is a second view of the same document.
- Candidate library: [Markmap](https://markmap.js.org/) (MIT, web-based).

## Milestone 3 – Editable mind map

Goal: edit in the mind map (add, rename, move, delete nodes) and write the changes back to the Markdown without loss.

## Milestone 4 – Windows version

Goal: the same app, with the same features, on Windows.

- App shell: [Tauri](https://tauri.app/) (preferred: small, uses Windows' built-in WebView2) or Electron. Capacitor doesn't target Windows.
- Write the Windows implementation of the platform layer: open and save through normal file dialogs and folders.
- Google Drive on Windows: use the Google Drive for desktop folder, so relative links such as `notes.md` resolve as plain file paths. No Drive login inside the app needed.
- Reused unchanged: editor, toolbar, themes, settings, links and back navigation, mind map.

## Platform independence (applies to all milestones)

New features must not depend on Android directly, so Milestone 4 only needs a Windows platform layer instead of reworking features.

- Feature code (links, back navigation, mind map) uses a small platform layer for file access, opening documents and external links.
- Only the platform layer may call Capacitor or Android-specific APIs.

## Mind map conventions

Decided early, so documents written now open cleanly in the mind map later.

| Markdown | Mind map |
|---|---|
| The single `#` heading at the top of the document | Central node |
| No single top `#` heading (none, or several) | File name is the central node; `#` headings become main branches |
| Text before the first heading | Note of the central node |
| `##`, `###` … headings | Main branches, sub-branches |
| Nested list items | Sub-branches under their heading or parent item |
| Paragraphs, tables, code blocks, images under a heading or item | Note of that node (hidden in the map, kept intact in the text) |
| Order of siblings in the text | Order of branches around a node |
| Links between distant parts of the document | Ordinary Markdown links (no cross-links in the tree) |

Open questions for later:

- Where to store mind-map-only information (colors, collapsed branches, left/right placement): front matter or HTML comments.
- How to handle skipped heading levels (e.g. `#` followed directly by `###`).
- Text after a nested list follows Markdown's own indentation rules, so both views stay consistent.
