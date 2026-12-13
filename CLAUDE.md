# CLAUDE.md

Context for Claude Code sessions in this fork. Read `ROADMAP.md` first: it holds the milestones and the agreed mind map conventions.

## About this fork

- Fork of [Renakoni/marktext-android](https://github.com/Renakoni/marktext-android) (MIT), forked at upstream commit `7eff407` (19 Sep 2026, after release v0.2.1).
- Owner: Dave (GitHub: TheStruggleForAntiSpaghetti). He uses the app on his Android phone with documents stored in Google Drive, and edits the same files on his laptop.
- Why the fork: upstream has been quiet since September, and the owner wants features upstream doesn't offer, starting with links between documents. Improvements may be offered back upstream as pull requests later, so keep changes clean and focused.
- Keep the MIT license and the attribution to MarkText / Muya intact.

## Working agreement

- Work milestone by milestone, in the order of `ROADMAP.md`. Don't start a new milestone or add features that aren't on the roadmap without asking.
- Make changes on a branch and explain what changed in plain language. The owner reviews before merging to `main`.
- The owner tests every change on a real phone. Touch selection, keyboard and IME behavior can't be verified in tests alone, so say clearly what he should try on the device.
- When the owner sends new items, add them to `ROADMAP.md` in the right milestone.
- If a file can't be updated because it's open or locked, say so clearly up front instead of silently skipping it.

## Platform independence (required for new features)

A Windows version is planned (Milestone 4, likely with Tauri), so new features must stay platform-independent:

- Feature code (links between documents, back navigation, mind map) must not call Capacitor plugins, Android APIs or `android/` code directly.
- Route file access, opening documents and opening external links through a small platform layer with a typed interface. Only that layer may contain Capacitor/Android-specific code; a Windows implementation will be added later.
- When existing code mixes features with Android calls, it's fine to leave it as is, but new or touched feature code goes through the platform layer.

## Project structure

- Web app (Vue 3 + TypeScript, Vite) wrapped as an Android app with Capacitor 8.
- Editor core: a vendored, modified copy of MarkText's Muya in `third_party/muya`. Prefer app-layer changes in `src/` over changes to Muya.
- Native Android project: `android/`.
- Cloud documents (Google Drive, OneDrive): `src/features/cloud-documents/`.
- Local documents (Android document picker / SAF): `src/features/android-documents/`.

## Commands

- `pnpm install` – install dependencies
- `pnpm test` – unit tests (Vitest)
- `pnpm test:muya` – Muya tests
- `pnpm typecheck`, `pnpm lint` – type check and lint (lint allows zero warnings)
- `pnpm build` – type check and build the web app
- `pnpm android:sync` – build and sync into the Android project; `pnpm android:open` opens it in Android Studio

Run `pnpm test`, `pnpm typecheck` and `pnpm lint` before pushing.

## Builds and installing on the phone

- Every push to `main` and every pull request runs the **Android Debug Build** workflow. The APK is uploaded as the artifact `marktext-android-debug-apk` (kept 14 days), downloadable from the workflow run on the Actions tab.
- The debug build uses the app ID `io.github.renakoni.marktextandroid.debug`, so it installs **next to** the original app instead of replacing it. That's the intended way to test.
- The release workflow needs a signing keystore in repository secrets, which this fork doesn't have yet. Don't rely on it until that's set up.

## Background for Milestone 1

- **Links between documents:** relative links (`notes.md`, `./notes.md`) are deliberately not openable upstream. See `src/features/editor/linkTargets.ts`: `getOpenableLinkTarget` only allows `http`, `https`, `mailto` and `tel`, and the link overlay (`src/features/editor/components/LinkActionOverlay.vue`) doesn't appear for anything else. Tests in `linkTargets.test.ts` assert this and will need updating.
  - Desired behavior: tapping a relative `.md` link opens that document in the editor, with a back action that returns to the previous document.
  - Local files: resolve relative to the open document's folder. Upstream issue #223 / PR #220 (relative image paths via a persisted SAF tree grant) solves a similar lookup and can be reused.
  - Google Drive: look up the file by name in the same Drive folder as the open document. Issue #223 explicitly excludes cloud providers, so this part is new work.
  - Keep the security boundary: links still must never pass `javascript:`, `file:`, `intent:` or `data:` to the Android launcher.
- **Paste bug:** when inserting a link, the link dialog doesn't offer a paste option for a URL on the clipboard. The dialog is opened via `openLinkSheet` (`src/features/editor/useEditorToolbar.ts`, `src/App.vue`). Not yet investigated.
