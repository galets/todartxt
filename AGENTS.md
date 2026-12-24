# AGENTS.md

Flutter UI for plain-text `todo.txt` targeting **Linux** and **Android**. Scope is a single `todo.txt` file (no `done.txt`).

## Architecture & storage

- **Parsing/serialization:** Use the `todo_txt` package (`Task.fromText` / `Task.toText`) rather than hand-rolling task regexes.
- **Storage seam:** `TaskRepository` works through `TodoStorage` (`lib/features/tasks/todo_storage.dart`), keeping UI/state transport-agnostic:
  - `FileTodoStorage` — Linux and legacy local `dart:io` paths (no SAF dependency).
  - `SafTodoStorage` — Android `content://` URIs via the `saf` plugin (`ACTION_OPEN_DOCUMENT` / `Saf().pickFile()`, isolated from Linux builds).
  - `GatefileTodoStorage` — thin bridge over `GatefileDocument` from `gatefile_dart`.
- **Gatefile rules:** Protocol logic (REST, SSE, ETag `If-Match`, reconnects) lives in `gatefile_dart`, not this app. Map `gatefile://` → `http://` and `gatefiles://` → `https://` in `storage_location.dart`. `AuthFailed` is fatal — surface to the user and do not retry with the same key. Skip focus-resume reloads for gatefile backends (SSE covers updates).
- **SAF conflict/offline rules:** Local mirror + check-then-write before overwriting remote changes; never auto-overwrite silently. Conflict dialog pre-selects **Keep mine** (owner decision).
- **Persistence:** Saving is fully automatic on every mutation (no manual Save button, no `Ctrl+S`, no save on dispose/lifecycle events).
- **Linux must stay unaffected by Android storage code:** Keep SAF imports and `SharedPreferences` SAF keys isolated from the Linux code path.

## Config & logging

- **Linux config:** `~/.config/todartxt.yaml` supports `todo_file` (path or `gatefile(s)://...`), `api_key`, and `log_level`.
- **Android config:** `api_key` and persisted SAF URI (`todo_txt_saf_uri`) live in `SharedPreferences` (set via the GUI config/storage dialog), not YAML.
- **Logging:** Write to `stderr` as `[level] message` (`debug`, `info`, `warning` default, `error`).

## UI conventions

- Single-window, light-theme, high-density layout in `lib/features/tasks/task_list_page.dart`.
- Responsive breakpoint: narrow layout when `maxWidth < 700` (sidebar becomes a `Drawer`, toolbar compacts with collapsible search).
- Completed tasks always sort last.
- Android 12+ splash uses a transparent system icon and renders the uncropped square icon inside Flutter during startup/loading.

## Build, run & test

```sh
flutter analyze
flutter test
flutter build linux
flutter run -d linux -- todo.txt
flutter build apk --release
```

- **Android toolchain:** See `docs/ANDROID.md` for local SDK/JDK env vars, `adb` deploy steps, and the `org.jetbrains.kotlin.android` plugin note in `android/app/build.gradle.kts`.
- **Packaging:** `flutter_distributor` jobs `stable-linux-deb` and `stable-android-apk` (see `docs/BUILD.md`).
- **Testing storage:** Cover `TodoStorage` behavior with unit/widget tests using `FakeTodoStorage`; real DocumentProvider/Drive testing is manual on `emulator-5554` (see `docs/STORAGE-access-framework.md` §5).

## Project docs

- `docs/USER-interface.md` — current UI layout, colors, toolbar, filters, and interactions
- `docs/SPECS.md` — platform, `todo_txt` library, and logging specs
- `docs/GATEFILE.md` — Gatefile URL mapping, `gatefile_dart` contract, and app wiring
- `docs/STORAGE-access-framework.md` — Android SAF design, offline mirror, conflict policy, dialogs, and test plan
- `docs/ANDROID.md` — Android toolchain setup, APK build, and `adb` deploy notes
- `docs/BUILD.md` — `flutter_distributor` release build commands

## Agent skills

### Issue tracker

Issues and specs are tracked in GitHub Issues (`galets/todartxt` via `gh`). See `docs/agents/issue-tracker.md`.

### Triage labels

Default canonical triage labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout (`GLOSSARY.md` + `docs/adr/` at the repo root). See `docs/agents/domain.md`.
