# Pointer - Terminal File Manager

<img src="img/pointer.svg" align="left" width="150" height="150">

![Rust](https://img.shields.io/badge/language-Rust-f74c00) ![License](https://img.shields.io/badge/license-Unlicense-green) ![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS-blue) ![Stay Amazing](https://img.shields.io/badge/Stay-Amazing-important) [![Energy class A](https://raw.githubusercontent.com/isene/grade/HEAD/badges/A.svg "Energy class A")](https://github.com/isene/grade#grades-measured)

A fast, feature-rich terminal file manager written in Rust. Two-pane layout with syntax-highlighted previews, inline image display, archive browsing, SSH remote access, async file operations, OpenAI integration, and comprehensive undo. Feature clone of [RTFM](https://github.com/isene/RTFM).

Built on [crust](https://github.com/isene/crust) (TUI) and [glow](https://github.com/isene/glow) (images). Single binary, ~3.6MB, ~50ms startup.

<br clear="left"/>

## Quick Start

```bash
# Download from releases (Linux/macOS, x86_64/aarch64)
# Or build from source:
git clone https://github.com/isene/pointer
cd pointer
cargo build --release

# Run
./target/release/pointer

# Start in specific directory
pointer ~/Documents

# Use as file picker
pointer --pick=/tmp/selected.txt

# Start with a clean slate (don't restore cursor positions)
pointer --fresh
```

Press `?` for built-in help. Press `q` to quit (saves state).

---

## Screenshots

| Directory browsing | File preview with bat |
|:---:|:---:|
| ![Directory browsing](img/screenscrot1.png) | ![File preview](img/screenscrot2.png) |
| **Image preview** | |
| ![Image preview](img/screenscrot3.png) | |

---

## Key Features

- **Two-pane layout** with configurable width ratio and border styles
- **LS_COLORS support** for consistent terminal theming
- **Syntax highlighting** built-in (20+ languages, plus dedicated Markdown/LaTeX/plaintext renderers with URL/TODO detection) with 6 themes, bat as optional toggle
- **Image preview** via kitty/sixel/w3m protocols (using glow)
- **Archive browsing and editing** (zip, tar, gz, bz2, xz, rar, 7z as virtual directories — enter with ENTER/→, then `d` to delete, `D` to extract, `p` to paste in files tagged before entering)
- **SSH/SFTP remote browsing** (Ctrl-E)
- **Async file operations** with progress for large copy/move
- **Folder sizes** (`B`): what every folder takes on disk, biggest first, and still there as you move into them
- **Open with** (`Ctrl-X`): pick the program for a file, or make one the default for its type
- **Comprehensive undo** (delete, move, rename, copy, symlink, permissions, bulk rename)
- **Trash system** with toggle and browser
- **Tab management** (create, close, switch, duplicate, rename)
- **Bookmarks** with instant single-key jump
- **Search** (filename), **grep** (content), **filter** (extension/regex)
- **fzf** and **navi** integration
- **locate** with jump-to-result
- **Bulk rename** (regex, case conversion, extension change, prefix/suffix)
- **File comparison** (diff between two tagged files)
- **Git status** display
- **Directory hashing** (SHA1 change detection)
- **Claude integration** (`I` = one-shot `claude -p` file description; `Ctrl+A` = full Claude session, follows you to a directory you ask it to open)
- **Plugin system** (JSON manifests, external commands)
- **Script evaluator** (`@` mode with full context via env vars)
- **Top bar color matching** (path-based, like RTFM's @topmatch)
- **File picker mode** (`--pick=/path` for external tool integration)
- **Scrolloff** (3-line margin) and **wrap-around** navigation

## Keyboard Reference

![Keyboard reference](img/pointer-kb.svg)

> **Deletion is a two-step flag-then-purge** (same convention as
> [kastrup](https://github.com/isene/kastrup), so muscle memory carries
> between the two): press **`d`** to *flag* the current item (or all
> tagged items) for deletion — flagged entries render in dark red with a
> `D` prefix and `d` toggles the flag off. Nothing is removed until you
> press **`<`** to *purge* every flagged item (single-key confirm by
> default; set `confirm_delete: false` to skip it, moving to trash when
> enabled). So `t` to tag, `d` to flag, `<` to purge.
> `d` is now safe to press by reflex — it never deletes on its own.

### Quick Reference

| Key | Action | Key | Action |
|-----|--------|-----|--------|
| **Navigation** | | **View** | |
| j/k | Move down/up | a | Toggle hidden files |
| h/l | Go up / enter | A | Toggle long format |
| PgDn/PgUp | Page down/up | o | Cycle sort mode |
| HOME/END | First/last | i | Invert sort |
| ~ | Home directory | - | Toggle preview |
| ' | Jump to mark | _ | Toggle images |
| > | Follow symlink | b | Toggle bat/internal syntax |
| x | Open in the default app | B | Folder sizes, biggest first |
| Ctrl-X | Open with: pick the program | | |
| **Tags** | | **Search** | |
| t | Tag/untag | / | Search filenames |
| T | Show tagged | n/N | Next/prev match |
| u | Clear tags | \\ | Clear search & filter |
| Ctrl-T | Tag by pattern | f/F | Filter ext/regex |
| | | g | Grep file contents |
| | | Ctrl-F | fzf fuzzy finder |
| **File Ops** | | **Tabs** | |
| p | Copy here | ] / [ | New / close tab |
| P | Move here | J/K | Prev/next tab |
| d | Flag for deletion | 1-9 | Switch to tab |
| < | Purge (delete flagged) | | |
| c | Rename | { / } | Rename / duplicate |
| s | Create symlink | **Command** | |
| = | Create directory | : | Shell command |
| E | Bulk rename | ; | Command history |
| X | Compare (2 tagged) | @ | Script evaluator |
| U | Undo | + | Add to interactive |
| **Marks** | | **UI** | |
| m | Set mark | w/W | Pane width fwd/back |
| M | Show marks | Ctrl-B | Cycle border |
| r | Recent files/dirs | C | Preferences editor |
| **Clipboard** | | **Info** | |
| y | Yank to primary | e | File properties |
| Y | Yank to clipboard | G | Git status |
| Ctrl-Y | Copy right pane | H | Hash directory |
| Ctrl-A | Claude session | S | System info |
| Ctrl-L/Ctrl-R | Redraw/Refresh | I | Describe file (claude -p) |

### Folder sizes (B)

`B` counts the tree under the folder you are in and sorts the list by what each row takes on disk, biggest first.

- The count runs beside pointer, so the keys keep working. The status line shows how far it is, and `B` stops it.
- Move into a folder and its rows are sized already: one count covers the whole tree.
- `i` puts the smallest first. `B` turns the sizes off.
- The numbers are disk space, the way `du` counts. Links are not followed and other disks are not entered.
- A count is a picture of the disk at that time. Press `B` twice to count again.

### Open with (Ctrl-X)

`Ctrl-X` on a file lists the programs that say they open its type, the default first.

- A number opens the file with that program.
- `o` lets you type any command; the file is added at its end.
- `d` and a number makes that program the default for the type, so `x` and Enter use it from then on.
- A program that needs the terminal gets it, when its desktop file says so or it is on the `interactive` list.

### Right Pane Scrolling

| Key | Action |
|-----|--------|
| Shift-Down/Up | Scroll line |
| TAB / Shift-TAB | Page down/up |
| ENTER | Refresh preview |

## Configuration

Config: `~/.pointer/conf.json` (auto-created on first run)
State: `~/.pointer/state.json` (marks, history, recent files)
Trash: `~/.pointer/trash/`
Plugins: `~/.pointer/plugins/`

### Config Options

```json
{
  "width": 4,
  "border": 2,
  "preview": true,
  "trash": true,
  "confirm_delete": true,
  "bat": true,
  "show_hidden": false,
  "long_format": false,
  "sort_mode": "name",
  "sort_invert": false,
  "interactive": ["vim", "less", "top", "htop", "fzf", "navi"],
  "c_top_fg": 0, "c_top_bg": 249,
  "c_status_fg": 252, "c_status_bg": 236,
  "topmatch": [["Projects", 171], ["Work", 72], ["", 249]],
  "syntax_theme": "monokai",
  "remember_positions": true
}
```

`confirm_delete` (default `true`) asks a single-key y/n before `<` purges the delete-flagged items. Set it `false` to purge immediately — handy with `trash` on, where `d d d <` flags three files and deletes them in one keystroke, recoverable from `~/.pointer/trash/`.

`remember_positions` (default `true`) persists the cursor position per directory across sessions. Toggle at runtime with `r` in the `C` config screen, or launch with `pointer --fresh` to bypass restoration for a single session.

### Script Evaluator (@)

Press `@` to run a shell command with pointer context as environment variables:

| Variable | Content |
|----------|---------|
| `POINTER_SELECTED` | Full path of selected item |
| `POINTER_DIR` | Current working directory |
| `POINTER_TAGGED` | Newline-separated tagged paths |
| `POINTER_INDEX` | Selected index (0-based) |
| `POINTER_COUNT` | Number of files |
| `POINTER_CONTEXT` | JSON with all above |

Scripts can control pointer via stderr directives: `cd:/path`, `select:filename`, `status:message`.

### Plugin System

Plugins live in `~/.pointer/plugins/`. Each plugin is a JSON manifest (`.json` file) describing an external command bound to a key.

**Manifest format:**

```json
{
  "name": "Git",
  "description": "Interactive git client",
  "key": "C-G",
  "command": "bash ~/.pointer/plugins/git.sh",
  "interactive": true
}
```

| Field | Description |
|-------|-------------|
| `name` | Display name shown in help |
| `description` | Short description |
| `key` | Trigger key (e.g. `F5`, `C-G` for Ctrl-G) |
| `command` | Shell command to execute |
| `interactive` | If `true`, runs in raw terminal (full TUI). Default: `false` |

**Non-interactive** plugins run in the background; their stdout appears in the right pane. **Interactive** plugins take over the terminal (like vim or lazygit) and pointer restores its screen on exit.

Commands receive `POINTER_CONTEXT` env var with JSON state. Unmatched keys fall through to plugin dispatch, so plugins can bind any free key.

An interactive plugin can tell pointer where to go when it quits. It gets a file path in `POINTER_PICK` and may write three lines there: the folder, the name to put the cursor on, and `open` when that item should open. The 3D city [neon](https://github.com/isene/neon) uses this on `Ctrl-W`.

## Part of the Rust Terminal Suite (Fe2O3)

See the [Fe₂O₃ suite overview](https://github.com/isene/fe2o3) and the [landing page](https://isene.org/fe2o3/) for the full list of projects.

| Tool | Clones | Type |
|------|--------|------|
| [rush](https://github.com/isene/rush) | [rsh](https://github.com/isene/rsh) | Shell |
| [crust](https://github.com/isene/crust) | [rcurses](https://github.com/isene/rcurses) | TUI library |
| [glow](https://github.com/isene/glow) | [termpix](https://github.com/isene/termpix) | Image display |
| **[pointer](https://github.com/isene/pointer)** | **[RTFM](https://github.com/isene/RTFM)** | **File manager** |
| [kastrup](https://github.com/isene/kastrup) | [Heathrow](https://github.com/isene/heathrow) | Messaging |
| [tock](https://github.com/isene/tock) | [Timely](https://github.com/isene/timely) | Calendar |
| [scroll](https://github.com/isene/scroll) | [brrowser](https://github.com/isene/brrowser) | Browser |

## Dependencies

**Build**: Rust toolchain (cargo)

**Runtime** (optional, for full features):
- `bat` or `batcat` for external syntax highlighting (optional, built-in highlighter is default)
- `fzf` for fuzzy finding
- `ImageMagick` (`convert`, `identify`) for image preview
- `pdftotext` for PDF preview
- `git` for git status
- `xclip` for clipboard (also uses OSC 52)
- `locate` for file search
- `navi` for cheatsheets
- `curl` for AI integration

## Energy

The energy badge at the top works like the label on a fridge.
[grade](https://github.com/isene/grade#grades-measured) measured pointer while nobody used the laptop. It used under 0.1 mW, which is class A.
The classes run from A, under 1 mW, to G, over 300 mW.

## License

[Unlicense](https://unlicense.org/) - public domain.

## Credits

Created by Geir Isene (https://isene.org) with extensive pair-programming with Claude Code.
