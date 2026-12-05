# Stack: gpui
A native desktop app in Rust on GPUI Kit (Longbridge's framework on Zed's GPUI), storing its data locally in SQLite, with Arabic and English from day one and a Linux release package.

| part | role |
|---|---|
| Rust 1.100, edition 2024 | toolchain, pinned in `rust-toolchain.toml` with rustfmt and clippy |
| GPUI Kit 0.12 (`gpui-kit`) | the one UI dependency: re-exports GPUI (`gpui-pre` snapshot), `gpui-base` and the styled `gpui-component` catalog, plus Lucide icons (`assets` feature) |
| GPUI Kit `test-support` | headless UI integration tests: `#[gpui_kit::test]`, `TestAppContext`, `gpui_kit::test::TestWindowExt` |
| rusqlite 0.43 (`bundled`) + rusqlite_migration 2.9 | local storage: one SQLite file in the OS data folder, SQL migrations embedded in the binary and applied at startup |
| directories 6 | the per-OS data folder from the app id |
| rust-i18n 4.2 + sys-locale 0.3 | `en` and `ar` strings in `locales/app.yml`, the OS language as the starting locale |
| just | the commands people and agents run |

No server and no database server: Postgres and Redis from /setup are not used.
Not in this stack: sync to a server, sign-in, auto-update, code signing, macOS and Windows installers, WebAssembly, the `gpui-shell` JavaScript runtime. Add them per project; GPUI Kit's Packaging and Auto Update guides cover the first steps.
GPUI Kit is pre-1.0 and has shipped a breaking release every week (0.8 to 0.12 between 2026-10-26 and 2026-11-30). Pin it exactly and upgrade on purpose, one release at a time, with the release notes.
GPUI Kit translates strings but does not mirror the layout for right-to-left languages. Its docs say so: "GPUI Kit does not expose an application-wide RTL layout switch". The app mirrors its own layout (goal 6).
Network: crates.io, GitHub (the GPUI Kit skills at the release tag).

## Names used below
| name | means |
|---|---|
| `<title>`, `<one_liner>`, `<slug>` | from the project's status.json |
| `<pkg>` | the Cargo package and binary name: slug with `-` replaced by `_` |
| `<parent>`, repo folder | the parent folder the user chose, and `<parent>/<slug>` |
| data folder | where the app keeps `<pkg>.sqlite3`: `APP_DATA_DIR` when set, else `directories::ProjectDirs::from(<app_id>)`'s data folder |
| `<x>` | the answer to input `x` from the table below |

## Tools
| tool | check | fix |
|---|---|---|
| rustup, cargo | `rustup --version && cargo --version` | `/ensure-installed rust` |
| Rust 1.100 | `rustc --version` prints `1.100` or later (the repo's `rust-toolchain.toml` pins it once it exists) | `rustup toolchain install 1.100 --component rustfmt clippy` |
| GPUI's native libraries (Linux) | `pkg-config --exists fontconfig wayland-client xkbcommon-x11 x11-xcb webkit2gtk-4.1 openssl libzstd vulkan && command -v clang` | Ubuntu 24.04: `sudo apt install -y gcc g++ clang libfontconfig-dev libwayland-dev libwebkit2gtk-4.1-dev libxkbcommon-x11-dev libx11-xcb-dev libssl-dev libzstd-dev vulkan-validationlayers libvulkan1`. Arch: `sudo pacman -S --needed gcc clang fontconfig wayland libxkbcommon-x11 libx11 webkit2gtk-4.1 openssl zstd vulkan-icd-loader`. macOS: `xcode-select --install`. Windows: Visual Studio 2022 Build Tools with "Desktop development with C++", CMake, the MSVC Rust toolchain. |
| a desktop session | `[ -n "$WAYLAND_DISPLAY$DISPLAY" ]` on Linux, with a working Vulkan driver | none: checks that open a window are then not verified. Headless tests still run. |
| just | `just --version` | `/ensure-installed just` |
| jq, curl, tar | `command -v jq curl tar` | install with the system package manager |

## Inputs
| key | means | recommend |
|---|---|---|
| app_id | reverse-DNS application id: data folder, desktop entry, GPUI app identity. Never changes after the first release. | `io.github.<setup.json github.login lowercased>.<pkg>` |
| default_locale | locale used when the OS asks for neither | `en`. Choices: en, ar |
| ci | CI provider | `Github`. Choices: Github, None |

## Source: how the repo is generated
GPUI Kit has no project generator. Its Getting Started guide starts from `cargo new`, and so does this stack:
```
cargo new <repo folder> --bin --name <pkg> --edition 2024 --vcs none
cd <repo folder>
cargo add gpui-kit@=0.12.0
```
Then replace `src/main.rs` with the window from GPUI Kit's Getting Started guide (`application().with_assets(assets::Assets).run(...)`, `init(cx)`, `open_window(...)` with one `Label` and one primary `Button`), with `<title>` as the label. The bootstrap creates the repo itself, hence `--vcs none`. Then the agent adapts the app until every goal passes.

Traps:
- `gpui-kit` brings GPUI in as `gpui-pre =0.3.15`. Never add `gpui`, `gpui-pre` or `gpui-component` as separate dependencies; use `gpui_kit::*` and `gpui_kit::component`.
- The first build compiles GPUI and takes several minutes. That is not a hang.

## Baseline: in the first commit
These go into the first commit on `main`, so its first CI run is green. Everything else waits for the Goals branch.
Traps last verified: none. No bootstrap run has happened, so every trap below comes from GPUI Kit's docs, CI and source at tag `v0.12.0` (read 2026-12-05), with `gpui-kit` 0.12.0, `gpui-pre` 0.3.15, Rust 1.100 and `actions/checkout` v7. The first run replaces this line with the versions it verified, and records what it hit as traps.

**B1. Toolchain and checks.** `rust-toolchain.toml` pins `channel = "1.100"` with `components = ["rustfmt", "clippy"]`. `Cargo.toml` pins `gpui-kit` with `=0.12.0`. A justfile has `fmt` (`cargo fmt`), `check` (`cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings`, `cargo test --locked`) and `dev` (`APP_DATA_DIR=.data cargo run`). `migrate` joins in goal 3, `package` in goal 10, `reset` in goal 11.
CI (from the `ci` input) is one GitHub workflow on pull requests and pushes to `main`, on `ubuntu-24.04`: `actions/checkout@v7`, `rustup toolchain install` (no arguments; reads `rust-toolchain.toml`), `Swatinem/rust-cache@v2`, `rui314/setup-mold@v1`, the Ubuntu packages from Tools in one `apt-get install` step, `taiki-e/install-action@v2` with `tool: just`, then `just check`. No display server, no `xvfb`, no Docker. If `ci=None`, there is no CI: report this goal as not verified.
```
just check                                                 # passes on the bare scaffold
grep -nE '^gpui-kit.*"=0\.12\.0"' Cargo.toml               # pinned exactly
grep -niE 'xvfb|docker|services:' <CI file>                # nothing
```
Lint the workflow with `actionlint`, or `docker run --rm -v $PWD:/repo -w /repo rhysd/actionlint` if it is not installed.

Traps:
- `gpui-pre-macros` 0.3.15 calls `str::trim_prefix`, stable since Rust 1.100. An older toolchain fails with `E0658`.
- `rustup show` no longer installs the pinned toolchain since rustup 1.28. Use `rustup toolchain install` with no arguments.
- GPUI Kit's own CI runs its headless UI tests on `ubuntu-latest` after installing the packages above and nothing else; a test that needs a display is a test that opened a real window.

**B2. `.gitignore`.** Ignores `target/`, `.data/` and `dist/`. Does not ignore `Cargo.lock`, `.zed/` or `locales/`.
```
git check-ignore --no-index target/x .data/x dist/x | wc -l    # 3
git check-ignore --no-index Cargo.lock .zed/tasks.json         # exits 1
```

## Goals
A window check means running `just dev` in the desktop session and using the app the way a person would: click, type, resize, switch language and theme. A screenshot of the window helps when the agent can take one (`grim` on Wayland, `import -window root` on X11, `screencapture` on macOS). Never write a script that drives the window from outside; behaviour is checked by goal 9's in-process tests. With no desktop session, report a window check as not verified.

### Dependencies
**1. Crates and versions.** Every crate is added with `cargo add <crate>@<version>` and removed with `cargo remove`; never edit `[dependencies]` by hand. `gpui-kit` stays pinned with `=0.12.0` and is the only GPUI crate listed. Runtime crates: `rusqlite@0.43` with `bundled`, `rusqlite_migration@2.9`, `directories@6`, `rust-i18n@4.2`, `sys-locale@0.3`, `anyhow@1`. Dev: `cargo add --dev gpui-kit@=0.12.0 --features test-support` and `tempfile@3`. `[profile.dev.package]` sets `opt-level = 3` for `gpui-pre`, `gpui-pre-platform`, `gpui-component`, `gpui-kit`, `gpui-kit-assets`, `rustybuzz`, `taffy` and `ttf-parser`, as GPUI Kit's Installation guide recommends; proc-macro crates stay out.
```
cargo tree -d --depth 1 | grep -E 'gpui|rusqlite'          # nothing: one version each
cargo tree -e features -i gpui-kit | grep test-support     # only under dev-dependencies
grep -cE '^gpui(-pre|-component)? *=' Cargo.toml           # 0
```

Traps:
- `rusqlite_migration` 2.9 requires `rusqlite ^0.43`. Bump them together or Cargo resolves two `libsqlite3-sys`, which refuses to link twice.
- Debug builds of GPUI render slowly; the profile override fixes runtime speed, not compile time.

### App
**2. Startup and layout of the source.** `src/main.rs` only parses arguments and calls into `src/lib.rs`. `<pkg> --version` prints `<pkg> <version>` and `<pkg> migrate` applies migrations and prints the schema version; neither opens a window. With no argument, startup runs in this order: `rust_i18n::extend!(gpui_component)` (with `use gpui_kit::component as gpui_component`), `gpui_kit::init(cx)`, `cx.set_app_identity("<app_id>", "<title>")`, open the database (goal 3), load stored settings, open the window. A database error opens no window; it prints the data folder and the error, and exits non-zero. One folder per feature (`src/notes/`: model, view, store), plus `src/app.rs` (window and navigation), `src/db.rs`, `src/settings.rs`, `src/l10n.rs`. Views follow GPUI Kit's Coding Guides: an `Entity` owns retained state and subscriptions; `RenderOnce` only for pieces whose caller owns the state.
```
./target/debug/<pkg> --version                             # <pkg> 0.1.0, no window
APP_DATA_DIR=/nonexistent/x ./target/debug/<pkg> migrate   # exits non-zero, names the folder
```

**3. Local SQLite storage.** `src/db.rs` opens `<data folder>/<pkg>.sqlite3`, creating the folder, with `journal_mode = WAL`, `foreign_keys = ON` and a busy timeout. Migrations are numbered SQL files in `migrations/` (`0001_notes.sql`, ...), embedded with `include_str!` into one `rusqlite_migration::Migrations` value, and applied at every start before the window opens. One example table, `note` (`id INTEGER PRIMARY KEY`, `body TEXT NOT NULL CHECK (length(trim(body)) > 0)`, `created_at TEXT NOT NULL`), so the app has one real read and write. A test calls `MIGRATIONS.validate()`. `just migrate` runs `APP_DATA_DIR=.data cargo run --quiet -- migrate`.
```
just migrate; just migrate                                 # same schema version twice, second applies nothing
sqlite3 .data/<pkg>.sqlite3 'pragma user_version'          # the number of migration files
```

Traps:
- An applied migration is never edited: `rusqlite_migration` tracks progress in `user_version` by position, so an edited file is silently skipped on existing databases. Add a new file.
- `bundled` compiles SQLite into the binary, so the package needs no system `libsqlite3`; leave it on.

**4. The window, navigation and pages.** One main window, `<title>` in a GPUI Kit `TitleBar`, a minimum size, opened centred. A `Sidebar` with Notes and About, the active item shown, and the language and theme controls at its foot. Content in a scrollable area with a max width. Notes: an `Input` and an Add button (Enter adds too), the list newest first, each row showing body and relative time; empty, loading and error states; labelled as example data. About: a placeholder that says so. A `ctrl-n` / `cmd-n` keybinding focuses the input through a GPUI action. Every control is a GPUI Kit component; nothing hand-rolls one the catalog ships.
Check, in a window: add a note with Enter and one with the button, both appear at the top; empty input adds nothing and says why; switch to About and back, the active item follows; resize to the minimum size, nothing clips or overflows.

**5. Database work off the UI thread.** Every query runs inside `cx.background_spawn` on owned data and returns a `Send` result; the view applies it in the foreground and calls `cx.notify()`. `rusqlite` is only named in `src/db.rs` and the `store` modules. The store owns a connection per task (or a small pool), never a `Connection` shared across threads through a lock held while rendering.
```
grep -rln 'rusqlite' src/ | grep -vE 'src/db.rs|/store'    # nothing
grep -rn 'background_spawn' src/notes/                     # at least the list and the insert
```

**6. Arabic and English.** `rust_i18n::i18n!("locales", fallback = "en")` in `src/lib.rs`, one `locales/app.yml` with `_version: 2`, app keys outside the `gpui_component` namespace. Every user-facing string goes through `t!`, `<pkg> --version` excepted. The starting locale is the stored choice, then `sys_locale::get_locale()` reduced to `en` or `ar`, then `<default_locale>`. The language control calls `gpui_kit::component::set_locale`, stores the choice and calls `cx.refresh_windows()`. `src/l10n.rs` exposes the layout direction of the current locale, and every horizontal row the app builds goes through it: children in reading order, start and end alignment, padding and margins by start and end, and directional icons (chevrons, arrows) swapped. A test fails when a key in `locales/app.yml` lacks `en` or `ar`.
```
cargo test l10n                                            # every key has en and ar
grep -rnE '\.(child|label|placeholder|title)\("[A-Za-z]' src/   # nothing: no literal copy
```
Check, in a window: in Arabic the title bar, sidebar, form and list read right to left, Arabic text renders in Arabic glyphs, and switching language keeps the page.

Traps:
- `set_locale` is a global outside GPUI's change tracking: without `cx.refresh_windows()` (or `cx.notify()` on the view) nothing repaints.
- `t!` in app code reads only the app's locale files; `t!("gpui_component...")` returns the key. Component strings translate themselves once `extend!` ran before `init`.
- GPUI Kit's built-in component strings cover `en`, `zh-CN`, `zh-HK`, `zh-TW` and `it`, not `ar`. Calendar, DatePicker and similar components show English in Arabic unless the app adds `ar` values under `gpui_component` in `locales/app.yml`. Add them for every component the app shows.
- A font family can load and still lack Arabic glyphs. If Arabic renders as boxes, embed Noto Sans Arabic (OFL, with its license) with `include_bytes!` and `cx.text_system().add_fonts(...)` before the window opens, and use it as a fallback.
- No RTL support in GPUI Kit: components lay out left to right inside. Mirror the app's own rows; do not fight a component's internals.

**7. Light and dark.** Two themes; there is no "system" choice. With nothing stored, `Theme::sync_system_appearance(Some(window), cx)` picks the starting theme, and a `window.observe_window_appearance` subscription follows later OS changes; once the user switches, that choice is stored and wins, and OS changes are ignored. Theme changes go through `Theme::change(mode, Some(window), cx)`, never a raw `Theme::global_mut` edit. The control is one GPUI Kit `Button` with a sun or moon icon and a label. Every colour comes from `cx.theme()`; no hex literals in views.
```
grep -rnE 'rgb\(0x|hsla\(|#[0-9a-fA-F]{6}' src/            # nothing outside a theme file
```
Check, in a window: with nothing stored the app follows the OS setting; switch to Dark, quit and start again: dark from the first frame; in both themes, in both languages, nothing is unreadable or unstyled.

**8. Settings persist.** Theme and language live in a `setting` table (`key TEXT PRIMARY KEY`, `value TEXT NOT NULL`) added by a second migration, read at startup before the window opens, written on change from a background task.
Check: change both, restart with the same `APP_DATA_DIR`, both stay.

**9. Tests.** `cargo test` covers, with no database mocks and every test on its own SQLite file in a `tempfile::TempDir`:
- the store: a note added and listed first, an empty note refused by the store and by the `CHECK`, migrations valid and applied twice without change
- the UI, with `#[gpui_kit::test]` and `gpui_kit::test::TestWindowExt` on the production views: typing into the notes input and pressing Enter shows the note first and clears the input; an empty submit shows the validation message; switching to Arabic changes a visible label; the theme button flips the mode
- the startup paths: `--version`, and `migrate` on a fresh folder
Controls are found by `ElementId` (`Input::new(...).id("note-body")`, `Button::new("add-note")`), never by position. Test modules import `gpui_kit` items by name, not `use gpui_kit::*;`, which would shadow `#[test]`.
```
just check                                                 # passes, no display needed
env -u DISPLAY -u WAYLAND_DISPLAY cargo test --locked      # passes
```

Traps:
- An `InputState` created inside `render` loses its text on the next frame; the view keeps it in a field and subscribes once in its constructor. GPUI Kit's settings recipe test catches exactly this: type, force an unrelated redraw, type again.
- A dropped `Subscription` silently stops events. Keep subscriptions in a `_subscriptions: Vec<Subscription>` field.
- These tests check state, focus, layout and accessibility, not pixels or what a screen reader says. Goal 4 and 6's window checks stay.

### Delivery
**10. Linux release package.** `just package` runs `cargo build --release --locked` and writes `dist/<slug>-<version>-linux-<arch>.tar.gz` with one top folder, `<slug>-<version>/`, holding the binary, a `<app_id>.desktop` entry (`Exec=<pkg>`, `Icon=<app_id>`, `Categories=Utility;`), an SVG icon named `<app_id>.svg`, README and the license notices for embedded fonts, plus an `install.sh` that copies them into `~/.local/bin` and `~/.local/share/{applications,icons/hicolor/scalable/apps}`. No `.deb`, macOS or Windows packaging here; GPUI Kit's Packaging guide covers them per project.
```
just package
tar -tzf dist/<slug>-*-linux-*.tar.gz                      # binary, .desktop, .svg, install.sh, README
tmp=$(mktemp -d) && tar -xzf dist/<slug>-*.tar.gz -C $tmp && $tmp/*/<pkg> --version
desktop-file-validate $tmp/*/<app_id>.desktop              # if installed; otherwise say so
```
Check, in a window: the extracted binary starts from that folder with a fresh `APP_DATA_DIR`, and creates its database there.

**11. Dev workflow.** justfile recipes: `dev` (`APP_DATA_DIR=.data cargo run`), `check`, `fmt`, `test` (`cargo test --locked`), `migrate`, `seed` (inserts the example notes into `.data`, idempotent, through `<pkg> seed`), `reset` (deletes `.data` after naming it), `package`. `.zed/tasks.json` is committed with one task per recipe people start by hand: dev, test, check. Every task sets `"cwd": "$ZED_WORKTREE_ROOT"`, `"use_new_terminal": true`, `"reveal": "always"`, `"hide": "never"`.
Check: `just reset && just migrate && just seed && just seed` leaves exactly the example notes once; `jq` parses the tasks file, and every command is a just recipe.

**12. A fresh clone passes CI.** A clone with no `.data` and no `APP_DATA_DIR`, with `DISPLAY` and `WAYLAND_DISPLAY` unset, passes `just check`. Nothing in the tests touches the real OS data folder: `ls <OS data folder for app_id>` before and after shows no change. For GitHub, lint the workflow with `actionlint`; otherwise report not verified.

**13. GPUI Kit skills and docs for agents.** The `gpui-kit` and `gpui-kit-design-guides` skills from GPUI Kit's `skills/` folder **at tag `v0.12.0`** (not `main`, which tracks newer APIs) are committed under `.agents/skills/`, each linked from `.claude/skills/<name>` as `../../.agents/skills/<name>`:
```
tmp=$(mktemp -d)
curl -sL https://codeload.github.com/longbridge/gpui-kit/tar.gz/refs/tags/v0.12.0 | tar -xz -C $tmp gpui-kit-0.12.0/skills
cp -R $tmp/gpui-kit-0.12.0/skills/gpui-kit $tmp/gpui-kit-0.12.0/skills/gpui-kit-design-guides .agents/skills/
```
In an existing repo with the app in a subfolder, they go into the repo root's `.agents/skills/` and `.claude/skills/`, like step 9's skills; a name already there is a clash, as in step 2. Each skill's `SKILL.md` gets one line under its title: `Vendored from longbridge/gpui-kit v0.12.0 (Apache-2.0). Replace from the matching tag when gpui-kit is upgraded.`
```
test -f .agents/skills/gpui-kit/SKILL.md && test -L .claude/skills/gpui-kit-design-guides
```

Traps:
- `npx skills add longbridge/gpui-kit` and the Claude Code plugin both install from `main`. After a GPUI Kit release that is newer than the pin, they teach APIs the app does not have.

**14. README and AGENTS.md.** README has the title, the one-liner and how to run it: the native libraries from Tools, `just dev`, where the data lives (`APP_DATA_DIR`, else the OS data folder for `<app_id>`), and `just package`. AGENTS.md has the stack, the commands (including the Zed tasks), the folder layout, points at the two GPUI Kit skills, and these rules:
- crates only through `cargo add <crate>@<version>`; `gpui-kit` stays pinned with `=`, is the only GPUI crate, and upgrades one release at a time in its own commit, with the vendored skills replaced from the same tag
- schema changes only as a new file in `migrations/`; never edit an applied one
- database work only in `store` modules, run through `cx.background_spawn`, never in `render`
- every user-facing string through `t!`, with `en` and `ar`; rows through the direction helper; `ar` values for every GPUI Kit component the app shows
- colours only from `cx.theme()`; controls only from `gpui_kit::component`; never hand-roll one it ships
- retained state (inputs, subscriptions, tasks) lives in entity fields, never created in `render`
- tests find controls by `ElementId`, use real SQLite files, and never open a real window or touch the OS data folder
- pages and files are named for what they are to the user, never for a UI mechanism and never numbered
- after UI changes, run the app and look at it: minimum and large window size, light and dark, `en` and `ar`
- working rules: no comments that narrate the code, Conventional Commits with no trailers, `just check` before each commit
Check: `grep -nE '\.bootstrap|artifacts|bootstrapper' README.md AGENTS.md` finds nothing; `grep -ciE 'cargo add|migrations/|background_spawn|t!|cx.theme|ElementId|narrat|trailer' AGENTS.md` is at least 7.

## Versions
`gpui-kit` 0.12.0, pinned exactly; it pins `gpui-pre` 0.3.15 itself. Rust 1.100 in `rust-toolchain.toml` (the floor `gpui-pre-macros` 0.3.15 sets). `rusqlite` 0.43 with `bundled` and `rusqlite_migration` 2.9, which move together. `rust-i18n` 4.2 (GPUI Kit's i18n needs 4.2 or later), `sys-locale` 0.3, `directories` 6, `anyhow` 1, `tempfile` 3 (dev). Other crates: `cargo add <crate>@<major.minor>`; resolved versions live in `Cargo.lock`, which is committed. Vendored skills: GPUI Kit tag `v0.12.0`.

## Database
No database server. The app's SQLite file is created and migrated by the app itself on first start, in its data folder. There is nothing to create on Postgres: step 7 of the skill is skipped without asking, and that is not `db-skipped`. `just migrate` creates `.data/<pkg>.sqlite3` for development; tests make their own files in temporary folders.

## Run
- `cd <repo folder> && just dev` (opens the window; data in `.data/`)
- schema: add a file to `migrations/`, then `just migrate`
- checks: `just check`
- release: `just package`, then `dist/<slug>-*-linux-*.tar.gz`
