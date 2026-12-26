```text
██╗  ██╗██╗     ███████╗███████╗███╗   ██╗███████╗██╗  ██╗
██║ ██╔╝██║     ██╔════╝██╔════╝████╗  ██║██╔════╝╚██╗██╔╝
█████╔╝ ██║     █████╗  █████╗  ██╔██╗ ██║█████╗   ╚███╔╝
██╔═██╗ ██║     ██╔══╝  ██╔══╝  ██║╚██╗██║██╔══╝   ██╔██╗
██║  ██╗███████╗███████╗███████╗██║ ╚████║███████╗██╔╝ ██╗
╚═╝  ╚═╝╚══════╝╚══════╝╚══════╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝
```

<div align="center">

[![Shell](https://img.shields.io/badge/Shell-Bash-121011?style=for-the-badge\&logo=gnubash\&logoColor=white)](https://www.gnu.org/software/bash/)
[![Platform](https://img.shields.io/badge/Platform-1337_Ubuntu%20%2F%20Linux-E95420?style=for-the-badge\&logo=ubuntu\&logoColor=white)](.)
[![Type](https://img.shields.io/badge/Type-Cleanup%20Utility-1E90FF?style=for-the-badge)](.)
[![Status](https://img.shields.io/badge/Status-Beta-success?style=for-the-badge)](.)
[![Mode](https://img.shields.io/badge/Mode-Dry--Run%20Support-gold?style=for-the-badge)](.)

</div>

# Kleenex

> *Wipe away the clutter.*

Safe, evidence-based disk cleanup for **1337/42 Ubuntu PCs** (any Linux desktop works). Made by Bilal Rouane (42 intra: `brouane`). Bash only, version 2.

- **Detects, never assumes.** Every app is looked up as APT/native, Flatpak (user *and* system), Snap and AppImage, and its real data location is resolved. A missing `~/.var/app/<id>` never means "not installed".
- **Plans first, then acts.** One plan (absolute paths, sizes, reasons) is built. `--safe-dry-run` prints it; a real run executes that same plan. Overlapping targets are collapsed, never counted twice.
- **Allow-list + independent guard.** Only named, known-disposable cache/log/temp folders are ever planned, and a second guard refuses anything protected, both when planning and right before each deletion.
- **Never your data.** Logins, cookies, history, bookmarks, sessions, extensions and their data, settings, vaults, game instances, virtualenvs and your files are never targeted by a cleanup. Only `--wipe` can remove an app's data, and only for apps you name.

## Clone & setup

```bash
git clone https://github.com/RowanSe7en/04P_Kleenex
cd 04P_Kleenex
chmod +x Kleenex
```

The recommended routine is look, preview, run:

```bash
./Kleenex --analyze      # 1. what is installed, where its data lives, what could be cleaned, what is protected
./Kleenex -sdr           # 2. the exact plan, nothing deleted
./Kleenex --safe         # 3. do it
```

Running with no arguments (or `--help`) shows the usage. It works from bash, zsh, fish or a launcher: it re-executes itself under bash and finds its tools even with an incomplete `PATH`. It refuses to run as root.

## Options

| Flag | Short | Description |
|---|---|---|
| `--safe` | `-s` | Clean every category (Trash excluded). See [what it cleans](#what---safe---s-cleans) |
| `--safe-dry-run` | `-sdr` | Same as `--safe`, but only print the exact plan. Deletes nothing |
| `--only CAT[,CAT]` | `-o` | Clean only these categories (repeatable, `--only=CAT` also works) |
| `--trash` | | Also empty the Trash (irreversible, asks first). Used alone: only the Trash |
| `--analyze` | `-a` | Read-only report: disk, detected apps/profiles/caches, candidates, protected data |
| `--wipe` | `-w` | **DANGEROUS.** Remove an app's whole data. Needs explicit apps, see [Wipe mode](#wipe-mode---wipe--w) |
| `--chrome` `--brave` `--firefox` `--discord` `--spotify` `--zen` `--vscode` | | With `--wipe`: the app(s) to wipe |
| `--all` | | With `--wipe`: wipe every supported app (typed confirmation required) |
| `--with-extensions` | | With `--wipe --vscode`: also remove installed extensions |
| `--print` | `-p` | List every target during a real run (a dry-run always lists them) |
| `--yes` | `-y` | Pre-answer the Trash prompt and the prompts for explicitly named wipe apps |
| `--verbose` | `-v` | Show read warnings collected while scanning |
| `--no-color` | | Disable colors (also: `NO_COLOR`, or output that is not a terminal) |
| `--help` / `--version` | `-h` | Usage / version |

Categories for `--only`: `general python tmp vscode chrome brave firefox discord spotify zen obsidian prism trash`.

### Examples

```bash
./Kleenex                              # no args: shows usage, does nothing
./Kleenex --analyze                    # report only
./Kleenex -sdr                         # preview the full clean
./Kleenex --safe                       # full clean
./Kleenex -s -p                        # full clean, print every target
./Kleenex -o chrome,vscode             # only Chrome and VS Code
./Kleenex --only=zen -sdr              # preview Zen only
./Kleenex --trash                      # empty the Trash (asks first)
./Kleenex -s --trash                   # full clean + Trash
./Kleenex -a -s                        # report first, then the full clean
./Kleenex --wipe --chrome              # DANGEROUS: wipe Chrome's data (asks first)
./Kleenex -sdr --wipe --brave          # preview what a Brave wipe would remove
./Kleenex --wipe --all                 # DANGEROUS: every app (you must type "wipe all")
```

### How options combine

- **An action is required.** `--print`, `--yes`, `--verbose` on their own are rejected: nothing runs.
- `--analyze` alone only reports. With another action it reports first, then runs it.
- `--only X` narrows `--safe` to X (`-s -o chrome` = only Chrome). `--only` together with `--wipe` is rejected as ambiguous.
- `--safe-dry-run` makes the whole run a preview, including a wipe.
- `--safe --wipe --chrome` runs the safe clean first, then the wipe, each with its own plan.
- App flags, `--all` and `--with-extensions` are rejected without `--wipe`.
- `--wipe` with no app flag and no `--all` is rejected **even with `--yes`**. It never silently means "every app".
- `--all` with named apps is rejected. `--all` ignores `--yes` and always asks for a typed `wipe all` on a terminal.
- `--deep` (from earlier drafts) no longer exists: its targets are part of `--safe`. Using it prints a pointer to `-sdr`.

Exit codes: `0` success, `1` usage error or some targets failed to delete, `2` refused to start (running as root, bad `HOME`), `3` a required tool (`rm du df find mktemp`) is missing.

## Where it looks

| App | APT / native | Flatpak (`~/.var/app/<id>/…`, user or system install) | Snap |
|---|---|---|---|
| Chrome | `~/.config/google-chrome`, `~/.cache/google-chrome` | `com.google.Chrome` | none |
| Brave | `~/.config/BraveSoftware/Brave-Browser`, `~/.cache/BraveSoftware/Brave-Browser` | `com.brave.Browser` | `~/snap/brave` |
| VS Code | `~/.config/Code`; extensions in `~/.vscode` (protected) | `com.visualstudio.code` | classic snap = native paths |
| Firefox | profiles from `profiles.ini` in `~/.mozilla/firefox` or `~/.config/mozilla/firefox`; cache `~/.cache/mozilla/firefox` | `org.mozilla.firefox` | `~/snap/firefox/common` |
| Zen Browser | profiles from `profiles.ini` in `~/.zen` or `~/.config/zen`; cache `~/.cache/zen` | `app.zen_browser.zen` | none |
| Discord | `~/.config/discord` | `com.discordapp.Discord` | `~/snap/discord` |
| Spotify | `~/.config/spotify` | `com.spotify.Client` | `~/snap/spotify` |
| Obsidian | `~/.config/obsidian` (AppImages are found in `$HOME`, `~/Applications`, `~/Downloads`, `/opt`…) | `md.obsidian.Obsidian` | `~/snap/obsidian` |
| Prism Launcher | `~/.local/share/PrismLauncher` | `org.prismlauncher.PrismLauncher` | none |

Installs are detected through `dpkg-query` (APT), executables, `flatpak list`, Flatpak/Snap folders and AppImage files. An app can have several installs at once; each is reported by `--analyze`. If an app is installed but its data cannot be found, Kleenex says so (for example "Flatpak installed, no user data dir yet", or "Firefox installed, no profile could be confirmed") instead of calling it "not installed". Docker is never touched.

## Reading the output

```text
  ▌ Google Chrome  SAFE   Caches & crash/metrics data  (profiles, logins, extensions kept)
    · Google Chrome via apt (/usr/bin/google-chrome)
    ◦     4.0M  safe   /home/you/.config/google-chrome/BrowserMetrics
      └ scratch usage-metrics files
    ◦   448.2M  extra  /home/you/.config/google-chrome/Default/Service Worker/CacheStorage
      └ site-managed offline cache: may reset offline web apps · profile "Default"
    ◦ 26 items · 1.2G would be freed

  ▌ Firefox        SAFE   Caches only  (profiles, logins, extensions kept)
    · Firefox via apt (/usr/bin/firefox)
      ⚠ installed, but no profile could be confirmed (no usable profiles.ini under …)
    ✔ Nothing to clean
```

- **Header:** `▌ Name  TAG  what it cleans`. The tag is `SAFE`, `TRASH` (irreversible) or `WIPE`.
- **Install lines:** how each app was detected, plus a warning when data or a profile is missing.
- **Item lines:** `icon  size  tier  absolute path`, with the reason on the line below. `✔` removed, `◦` would be removed (dry-run), `✖` failed, `↷` skipped with the reason (protected, symlink, covered by a larger target, app running).
- **Tiers:** `safe` rebuilds itself invisibly. `extra` is re-downloadable or site-managed data (offline site caches, downloaded models, Prism game files); it is included in `--safe` but only while its app is **closed**.
- **Subtotal and summary:** every category ends with a count and size. The summary table shows found vs. freed (`Would free` in a dry-run). The storage block shows available space before and after, the disk delta, and the sum of per-target measurements.
- Deletion failures are listed with the error, and the exit code becomes `1`.

Colors use a blue accent (green ok, amber caution, red danger) and switch off automatically when the output is not a terminal, or when `NO_COLOR` is set. `FORCE_COLOR=1` keeps them in a pipe.

## What `--safe` / `-s` cleans

Only the paths below can ever be planned. Missing paths are skipped. Symlinks are never followed or removed.

### `general`

- `~/.zcompdump*` (zsh rebuilds it)
- `~/.cache/`: only `thumbnails`, `mesa_shader_cache`, `mesa_shader_cache_db`, `fontconfig`, `gstreamer-1.0`, `babl`, `gegl-0.4`, `gnome-software`, `qtshadercache-*`, `event-sound-cache.tdb.*`, `clipboard-history@alexsaveau.dev`; plus `~/.thumbnails`
- `extra`: `~/.cache/tracker3` (GNOME search index, rebuilt in the background)
- GNOME Extension Manager's Flatpak cache
- Desktop leftovers: `Piscine Rules *.mp4`, `PLAY_ME.webloc`, `.DS_Store` (up to 3 levels deep)
- Not touched: everything else in `~/.cache` (`--analyze` lists it as "left alone")

### `python`

- Tool caches: `~/.cache/{pip,mypy,ruff,uv,yarn,pytest,jedi,pnpm}`, `~/.local/share/virtualenv`, `~/.npm/_cacache`, `~/.gem/ruby/*/cache`, and `~/.nvm/.cache` (installed Node versions are kept)
- `extra`: `~/.local/share/pnpm/store`, `~/.cargo/registry/cache`, `~/.cache/huggingface`
- Per-project `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache` anywhere under `$HOME`, **except** inside any virtualenv (any folder containing `pyvenv.cfg`, whatever its name) and inside `.git`, `node_modules`, `.cache`, `.config`, `.local`, `.var`, `.npm`, `.nvm`, `.pyenv`, `.cargo`, `.rustup`, `snap`, `.vscode`, `.mozilla`, `.docker`, `.oh-my-zsh`
- Never touched: `~/.local/share/uv` (Python installs and tools), pip `--user` packages, stray `.pyc` files outside `__pycache__`

### `tmp`

Your own regular files and folders directly in `/tmp`, untouched for 7+ days. Skipped: `krb5cc*`, `*.lock`, `*.sock`, `*.pid`, `.X*`, `.ICE*`, `ssh-*`, `systemd-private-*`, `dbus-*`, `pulse-*`, `keyring-*`, browser temp folders, symlinks, and any folder that contains something recent or a socket/pipe.

### `vscode`

- `safe`: `Cache`, `CachedData`, `CachedProfilesData`, `GPUCache`, `Code Cache`, `DawnWebGPUCache`, `DawnGraphiteCache`, `logs`, `CachedExtensionVSIXs`, `Crashpad/completed`, `Crashpad/pending`
- `extra`: `Service Worker/CacheStorage`, `Service Worker/ScriptCache`, `chatDictationRuntime`
- Never touched: `User/` (settings, keybindings, snippets, `History`, `workspaceStorage`, `globalStorage`), `Backups`, `Local Storage`, `WebStorage`, the extensions folder

### `chrome` and `brave`

Profiles are discovered, not assumed: every folder with a `Preferences` file (`Default`, `Profile N`, `System Profile`, future names), plus the matching folders under the cache root.

- Root level: `ShaderCache`, `GrShaderCache`, `GraphiteDawnCache`, `GPUPersistentCache`, `component_crx_cache`, `BrowserMetrics`, `BrowserMetrics-spare.pma`, `Crash Reports`
- Per profile: `Cache`, `Code Cache`, `GPUCache`, `DawnWebGPUCache`, `DawnGraphiteCache`, `Media Cache`, `Shared Dictionary/cache`
- `extra`: `Service Worker/CacheStorage`, `Service Worker/ScriptCache`, `blob_storage`, `Application Cache`, `optimization_guide_model_store`, `OnDeviceHeadSuggestModel`, `segmentation_platform`, `WasmTtsEngine`
- Never touched: the `Service Worker` folder itself and `ServiceWorkerDatabase` (registrations of every extension's background worker), `File System`, `IndexedDB`, `Local Storage`, `Session Storage`, `Sessions`, `Extensions`, `Extension State`, `Local Extension Settings`, `Extension Scripts`, `History`, `Bookmarks`, `Cookies`, `Login Data`, `Web Data`, `Preferences`, `Local State`, `Safe Browsing`, `extensions_crx_cache` (extension bookkeeping)
- Chrome's remaining space is mostly website data (`File System`, `IndexedDB`). Remove big sites yourself from `chrome://settings/content/all`.

### `firefox` and `zen`

Profiles come only from `profiles.ini` (nothing is guessed; no profile means "skipped, with the reason").

- Per profile and per matching cache folder: `cache2`, `startupCache`, `shader-cache`, `thumbnails`; `extra`: `OfflineCache`
- Never touched: `storage/`, `places.sqlite`, `logins.json`, `key4.db`, cookies, session store, `prefs.js`, extensions

### `discord`, `spotify`, `obsidian`

- `Cache`, `Code Cache`, `GPUCache`, `DawnWebGPUCache`, `DawnGraphiteCache`, `Crash Reports` (Obsidian also `Shared Dictionary/cache`)
- `extra`: `Service Worker/CacheStorage`, `Service Worker/ScriptCache`, `blob_storage`
- Never touched: logins and settings; Spotify's offline music (`~/.cache/spotify/Storage`); Obsidian vaults and `.obsidian` folders

### `prism`

- `safe`: `logs`, `cache`. `extra`: `assets`, `libraries`, `java` (re-downloaded at the next game launch, so internet is needed)
- Never touched: `instances` (worlds, mods), `accounts.json`, `prismlauncher.cfg`

### `trash` (only with `--trash` or `-o trash`)

Empties `Trash/files`, `Trash/info` and `Trash/expunged` but keeps the folders. It lists what goes and asks first; without a terminal and without `--yes` it answers no.

## Wipe mode (`--wipe` / `-w`)

`--wipe` is the only mode that deletes an app's real data (logins, history, sessions, settings). It never runs as part of `--safe`, never uninstalls the app, and **never targets an app you did not name**.

| App flag | What is removed |
|---|---|
| `--chrome` | Flatpak: `~/.var/app/com.google.Chrome`. Native: `~/.config/google-chrome` and `~/.cache/google-chrome` |
| `--brave` | Flatpak: `~/.var/app/com.brave.Browser`. Native: `~/.config/BraveSoftware/Brave-Browser` and its cache |
| `--firefox` | Flatpak: `~/.var/app/org.mozilla.firefox`. Native: the profile folder (`~/.mozilla/firefox`) and `~/.cache/mozilla/firefox` |
| `--zen` | Flatpak: `~/.var/app/app.zen_browser.zen`. Native: `~/.zen` and `~/.cache/zen` |
| `--discord` | Flatpak: `~/.var/app/com.discordapp.Discord`. Native: `~/.config/discord` and `~/.cache/discord` |
| `--spotify` | Flatpak: `~/.var/app/com.spotify.Client`. Native: `~/.config/spotify` and `~/.cache/spotify` |
| `--vscode` | Flatpak: `~/.var/app/com.visualstudio.code`. Native: `~/.config/Code` (extensions in `~/.vscode` only with `--with-extensions`) |

Obsidian and Prism cannot be wiped (they hold vaults and worlds). Snap installs are wiped from their `~/snap/<name>` config and cache folders.

- Before deleting, it lists every path with its size and asks `y/N` per app. `--yes` pre-answers this **only for apps you named**.
- `--all` wipes every supported app: it ignores `--yes`, needs a terminal, and requires you to type `wipe all`.
- An app that is **running is never wiped** ("close it first, skipped").
- `--safe-dry-run` previews a wipe without any prompt or deletion.

```text
  ▌ Wipe           WIPE   Removes an app's whole local data  (history, logins, sessions, settings)
    !    1.1G  wipe  /home/you/.config/BraveSoftware/Brave-Browser
      └ full wipe of Brave data (apt)
    ? Wipe Brave? Its history, logins and settings are gone for good. [y/N]
```

## Safety guarantees

- **Allow-list, not wildcards.** The old rules that matched live state are gone: `~/.42*`, "everything in `~/.cache`", "every `*.log` under `$HOME`" (LevelDB stores name live data files `*.log`), stray `.pyc` files, and blanket `/tmp` deletion.
- **Independent guard.** Every target must pass `guard_target` twice (planning and just before deletion): absolute path, no `..`, parent directory resolves inside your home (or `/tmp` for temp files), never `$HOME` or a top-level folder, never a profile/config root, extension folder, vault, virtualenv or personal folder (`Documents`, `Downloads`…), never a protected file name (`Login Data`, `Cookies`, `places.sqlite`, `*.ldb`, `krb5cc*`, `*.sock`…), never inside protected data directories (`IndexedDB`, `Extensions`, `workspaceStorage`, `instances`…).
- **Symlinks** are skipped, never followed. Paths with spaces and unusual characters are handled exactly.
- **Apps that are running:** `extra` items are skipped; wipes are refused.
- **Dry-run equals the plan.** `--safe-dry-run` performs no deletion at all and counts overlapping targets once.
- **Honest numbers.** Freed space is measured per target (disk blocks), failures are reported with the error and exit code `1`, and the real disk delta is shown separately.
- **Robust environment.** System tools are resolved from standard directories first, so a broken `PATH` (or `env -i`, or a graphical launcher) still works. Shell config files are never read or modified. No Python or other runtime is needed.
- **No app is ever uninstalled.** Docker is never touched.
- `--analyze` only reads.

## Tests

`Kleenex-tests/run_tests.sh` runs 91 checks against mock machines built by `fixture.sh` (never your real home): syntax and ShellCheck, `PATH` variants, missing tools and apps, APT/Flatpak/AppImage detection, paths with spaces, broken symlinks, overlapping targets, dry-runs leaving the tree byte-identical, rejected `--wipe` combinations, running-app handling, a 57-case guard table, and real runs that verify every protected file survives. Results are in `Kleenex-tests/results.txt`.

## Limitations

- Snap and Brave-Snap paths, and system Flatpak installations other than the default ones, are built from documented layouts and have not been verified on a real install.
- Detection of an AppImage relies on its file name containing the app name.
- The `~/.42*` cleanup was removed because no safe 42-specific path could be verified; the allow-list can be extended in the planners.
