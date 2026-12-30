# EX4WARE X Light AI — EX4WARE Edition

Community build made by **EX4WARE** (https://discord.gg/zJe4hQSc2G), based on
[Light AI](https://github.com/axiomgitt/Light-Probe-Clash-Royale-AI) by **axiomgitt** (MIT).

Light AI stays the engine: probe, deck reader, models, bridges and game logic are upstream.
This edition re-skins the launcher, adds EX4WARE links, tags the window with the edition
name and puts a guided onboarding layer in front of the launcher: loading screen →
language choice (Português / English) → main screen → mandatory quick-start tour.
Original author credits and the MIT licence remain in place.

## What changed

| Area | File | Change |
| --- | --- | --- |
| Launcher UI | `EX4WARE-Core/agent/ui/index.html` | EX4WARE purple/black theme, Orbitron display font, EX4WARE X mark, "EX4WARE EDITION" badge, edition credit block, Discord + source buttons, footer credit in Compact view; **Mastermind v1** highlighted as "Best model" / "Melhor modelo" (gold badge on the Mastermind bridge card and on the Mastermind v1 row); loads the onboarding layer (`ex-boot` gate, `ex4ware_onboarding.css`, `ex4ware_i18n.js`, `ex4ware_onboarding.js`) |
| Onboarding layer | `EX4WARE-Core/agent/ui/assets/ex4ware_onboarding.css`, `ex4ware_onboarding.js` | Loading screen with real backend status + Retry, language picker (PT-BR / EN), mandatory 6-step quick-start tour with spotlight, "Idioma e tutorial" box in Settings (replay tour, switch language) |
| Interface translation | `EX4WARE-Core/agent/ui/assets/ex4ware_i18n.js` | PT-BR dictionary + dynamic patterns + onboarding UI strings (EN/PT). Runtime swaps DOM text and `title`/`placeholder`/`aria-label` while the selected language is Português; composed backend log lines (`Check setup …`, `Check setup · name: detail → fix`, initial "EX4WARE AI ready" line) are translated part by part in `ex4ware_onboarding.js`. Upstream logic is untouched |
| EX4WARE Core de-branding | `EX4WARE-Core/agent/ui/index.html`, `agent/ui/assets/ex4ware_i18n.js`, `agent/model_catalog.py`, `agent/light_app.py` | Visible "Light Probe" / "Probe CR" / "Probe Nulls" names replaced by **EX4WARE Core** / **EX4WARE Core NR**; model labels **EX4WARE AI v7** / **EX4WARE AI v3**; bridge tag shown as **EX4WARE Core** (`TAG_LABEL` in UI, backend `bridge_tag` "Light V4" kept for compatibility); logs use EX4WARE Core wording |
| Assets | `EX4WARE-Core/agent/assets/ex4ware_mark.svg`, `ex4ware_mark.ico`, `agent/ui/assets/ex4ware_mark.svg` | EX4WARE X mark (vector + 256px icon) |
| Bridge | `EX4WARE-Core/agent/light_app.py` | Window titles, `#08060f` background, EX4WARE icon, `open_url` bridge (whitelist: EX4WARE Discord, Light AI GitHub), `EX4WARE_EDITION = True`; project folder renamed `Light_probev1` → `EX4WARE-Core` |
| Patch script | `tools/apply_ex4ware.py` | Reproducible patch on a clean v1.6.2 tree (UI, bridge and the PyInstaller script) plus `apply_onboarding()` (injects the onboarding layer into `index.html`, idempotent); originals kept in `_upstream/` |
| Build script | `EX4WARE-Core/outils/build_lightai.py` | Default exe name `EX4WARE-X-Light-AI`, icon `agent/assets/ex4ware_mark.ico` |

### Onboarding layer (loading → language → main screen → tutorial)

Files: `agent/ui/assets/ex4ware_onboarding.css`, `ex4ware_onboarding.js`, `ex4ware_i18n.js`
(injected by `tools/apply_ex4ware.py::apply_onboarding()`; run it again after pulling an upstream
tag — it is idempotent and says "onboarding layer already present" when the tags are there).

- **Loading screen** — `html.ex-boot` hides `#app`, `#cw-root`, `#toast` and `#dlg` until the
  bridge answers. The stage list follows the real state: surface boot → bridge
  (`pywebview.api.init()`, 5 attempts × 1800 ms) → engine (main app ready) → ready. The footer
  credit ("Build versão parceria de EX4WARE com Light AI") and the EX4WARE Discord / source
  buttons are on the loading screen too. If all 5 attempts fail, a panel shows
  "Could not reach the EX4WARE AI backend" / "Não foi possível conectar ao backend do EX4WARE AI"
  with **Retry** (`location.reload()`). The upstream `boot()` keeps running in parallel; the
  overlay only lifts after both succeed.
- **Language choice** — two cards: Português (Brasil) / English (EN default preview). Stored in
  `localStorage` (`ex4_lang` = `pt` | `en`, inside `runs/webview/EBWebView`). EX4WARE is a global
  build, so the picker is shown after **every** load (even when `ex4_lang` already exists; a
  fresh profile previews English); choosing a card saves the language and enters the app. The
  app DOM is left untouched while the chooser is open and after choosing English, so a profile
  with a saved `pt` never leaks Portuguese into an English session. Only when `pt` is actually
  chosen is the app DOM translated through the i18n runtime (`MutationObserver`, skips `.exob`,
  `.extut`, `script`, `style`, `textarea`, `code`; upstream inline scripts are never rewritten).
  While a backend call is being translated the runtime guards DOM writes (`withGuard`) so the
  app's own status updates are translated again when they land.
- **Mandatory quick-start tour** — `#ex-tut` with a spotlight hole (`#ex-tut-hole`, huge
  box-shadow) and a card that follows the target. PLAY (JOGAR) stays locked while the tour is
  open (clicks/toasts show `PLAY unlocks at the end of the tutorial`). Six steps, each one
  blocking until its action is done:
  1. **First: open MuMu Player** — step 0 checks the real state: if MuMu is already open the
     hint switches to `MuMu detected — press Continue`; otherwise **Open MuMu Player** searches
     the PC for MuMu and offers to launch it (handles not found / error / already running);
     after 8 s without MuMu the user may press Continue and confirm later in Check setup.
  2. **Open Clash Royale in MuMu** — Continue (game open, world selected on the left).
  3. **Open Setup & settings** — the user must click `.nav[data-p="settings"]` (only the hole
     is clickable; the rest is dimmed and inert).
  4. **Open Check setup** — the user must click the `Check setup` tab (`#st-check`).
  5. **Run the check** — the user must click `#su-run`; Continue unlocks when the button is
     back and the result list has items; the result line (`All set · 14:32` / `Tudo pronto · 14:32`)
     appears inside the card.
  6. **All set — unlock PLAY** — the user clicks **Finish and unlock PLAY** / **Concluir e liberar JOGAR**;
     `ex4_tut = 3` (current `TUT_VER`), overlay lifted, focus on PLAY.
  Escape is swallowed while the tour is open; there is no skip. Compact mode is toggled to
  full for the tour and restored afterwards.
- **Settings box** — "Language & tutorial" / "Idioma e tutorial" (`#ex-box`) is prepended to the
  Settings › App & updates tab: "Replay tutorial" / "Rever tutorial" and "Switch to Português" /
  "Mudar para English" (writes `ex4_lang` and reloads the window).
- **Accessibility / layout** — focus is moved to the spotlight target on interactive steps and
  to the card button otherwise; aria-modal dialog with live title/text; responsive rules for
  narrow (`< 900px`), short (`< 620px`) and `prefers-reduced-motion` screens.

State keys (localStorage, per WebView user data folder): `ex4_lang` (`pt`/`en`),
`ex4_tut` = `TUT_VER` (`3` = tour finished for this tour version). The tour auto-starts only
after the language is confirmed on the chooser and `ex4_tut` differs from `TUT_VER`; an old
value from a previous tour (`1`/`2`) replays the redesigned tour exactly once, and once `3` is
saved updates never replay it automatically. It can always be replayed from the settings box.
Telemetry and `launcher_prefs.json` are not touched by the onboarding layer. Reinstalling with
"delete user data" or removing `runs/webview` resets the saved language and enables the tour again.

### Upstream self-update is disabled on purpose

`light_app.py` sets `EX4WARE_EDITION = True`; `Api.check_update()` then reports "no update".
Installing a stock Light AI release would overwrite this interface and icon. Upstream fixes
must be merged by re-applying `tools/apply_ex4ware.py` to the new tag.

To pull upstream updates:

```powershell
# 1. download the new upstream tag (example v1.6.3) and extract it over a fresh copy
# 2. copy tools/, agent/assets/ex4ware_mark.* (already in the tree if you keep tools/ and assets)
python -X utf8 tools\apply_ex4ware.py
```

If an anchor in the script no longer matches, the script aborts before writing anything.

## What did NOT change

- AI models, probe, ADB/rootless reader, bridges, training/telemetry code: untouched.
- Telemetry (`telemetry.ofthevalley.cc`) still belongs to the upstream project and stays as-is.
- Upstream licence (`LICENSE`), third-party credits (`EX4WARE-Core/CREDITS.md`) and the
  "educational use only / no ladder / ban risk" notice remain in force.

## Run (same as upstream)

```powershell
cd EX4WARE-Core
.\install.bat
.\.venv\Scripts\python.exe agent\light_app.py
```

## EXE-only distribution (v1.6.2)

The only published artifact is `release\EX4WARE-X-Light-AI-1.6.2.exe`: one self-contained
windowed executable. No installer, no portable zip, no loose source tree, no updater package.

### How the single EXE works

1. The release EXE is a PyInstaller `--onefile --windowed` launcher (`tools/ex4_sfx_launcher.py`,
   tkinter splash, stdlib only). The application payload is appended after the launcher.
2. Payload layout:
   `[launcher bytes][ARCHIVE_MAGIC "EX4WAR01"][uint32 LE manifest_len][manifest JSON UTF-8][raw LZMA2 stream][footer]`
   where the 32-byte footer is `[PAYLOAD_MAGIC "EX4WARE-PAYLOAD!" 16B][uint64 LE launcher_len][uint64 LE archive_len]`.
3. The manifest lists every payload file with size and SHA-256 plus `id`, `version`, `runtime_id`,
   `dict` (LZMA2 dictionary size) and `uncompressed` size.
4. First run extracts to `%LOCALAPPDATA%\EX4WARE X Light AI\app` (atomic: `app.new` → swap via
   `app.old` → delete old), writes `state.json`, then launches `app\EX4WARE-X-Light-AI.exe`.
5. Later runs only verify `state.json` (`id` / `version`) and the window exe size + SHA-256, then
   launch the app directly without the splash or re-extraction.
6. App-owned Python (`agent`, `cr_ai`, `native_runner`, `outils`) ships as sourceless `.pyc`
   (`py_compile`, `optimize=2`, relative paths, no `.py`). `third_party/` and `buttercup/` stay as
   `.py` (buttercup hashes `live_bot/*.py` at class init; third-party dynamic loading), and the
   bundled Python runtime under `runtime/` is the upstream runtime (stdlib `.py` + `.pyc`).
7. One-time migration from the old EX4WARE Setup install (`%LOCALAPPDATA%\Programs\EX4WARE X Light AI`):
   copies missing `agent\launcher_prefs.json`, `local_account.json`, `telemetry_off.flag`,
   `agent\runs\` (incl. WebView localStorage with `ex4_lang` / `ex4_tut`), `recordings\` and
   `modele\*` (except `README.txt`), writes `migrated.flag`, then runs the legacy uninstaller
   silently and removes the leftover folder. Only happens for the default home and only once;
   skipped while the old window exe is still running.
8. `EX4WARE_HOME` or `--home <dir>` selects a different home and disables migration.
   Launcher flags: `--extract-only`, `--no-migrate`, `--archive <path>` (dev/testing).
   Diagnostics: `home\launcher.log` (only written on errors) and `home\state.json`.
9. Upstream auto-update stays disabled; a newer EX4WARE build ships as a new EXE that replaces
   `app\` on first run while keeping user data (`agent\runs`, `recordings`, `modele`).

### Build the EX4WARE release

Already built on this machine; outputs are in `release/`. Everything is reproducible:

```powershell
# 0. one-time prerequisites
#    Python 3.12 (C:\Users\me\AppData\Local\Programs\Python\python)
#    PyInstaller 6.11.1 inside EX4WARE-Core\.venv

# 1. dependencies (creates EX4WARE-Core\.venv)
cd EX4WARE-Core
.\install.bat
.\.venv\Scripts\python.exe -m pip install pyinstaller==6.11.1

# 2. frozen window EXE -> EX4WARE-Core\EX4WARE-X-Light-AI.exe
.\.venv\Scripts\python.exe -X utf8 outils\build_lightai.py

# 3. bundled Python 3.12 runtime -> .build\runtime (702 MB, 14,367 files, id 2a12063c)
cd ..
python -X utf8 tools\build_ex4ware_runtime.py `
  --python-home "C:\Users\me\AppData\Local\Programs\Python\python" `
  --site-packages "EX4WARE-Core\.venv\Lib\site-packages" `
  --out ".build\runtime"

# 4. single EXE -> .build\exeonly\out\EX4WARE-X-Light-AI.exe + build_summary.json
python -X utf8 tools\build_ex4ware_single.py --preset 6

# 5. release folder (EXE + SHA256SUMS.txt) -> release\
python -X utf8 tools\make_release.py
```

### Build tooling added by EX4WARE

| File | Purpose |
| --- | --- |
| `tools/upstream_files_1.6.2.json`, `tools/ex4ware_added_files.txt` | Staging list captured from the upstream v1.6.2 GitHub tree plus the EX4WARE files (exe, mark, onboarding CSS/JS, PT-BR dictionary); replaces `git ls-files` (no git needed) and keeps models, runs, prefs, logs and `.venv` out |
| `tools/ex4_sfx_launcher.py` | Single-EXE launcher source: payload parsing, tkinter splash, lock, extraction/swap, verification, migration + legacy uninstall, app launch |
| `tools/build_ex4ware_single.py` | Stages the app (reusing `build_ex4ware_setup.stage`), prunes dev dirs (`native_runner/tests`, `tools`, `probe` subdirs, `live`, `resource_compiler`, `README.md`, `requirements.txt`, `outils/get_frida_server.py`), compiles app Python to sourceless `.pyc`, copies `.build\runtime`, builds the launcher with PyInstaller, compresses solid LZMA2, assembles the EXE and writes `.build\exeonly\build_summary.json` |
| `tools/build_ex4ware_runtime.py` | Same output contract as upstream `build_runtime.py` (`runtime\python.exe`, `RUNTIME_ID`, `.files.json`, precompiled bytecode). Stores its manifest at `.build\runtime.files.json` (next to the runtime folder). Leak audit checks the real home path, so a short username like `me` does not false-positive on every `.py` |
| `tools/build_ex4ware_setup.py` | Legacy staging helper still used by `build_ex4ware_single.py` (`stage()`, `MUST`/`SKIP`/`NEVER`/`PERSONAL`, leak checks); its Inno Setup output is no longer part of the release |
| `tools/make_release.py` | Validates `.build\exeonly\out\EX4WARE-X-Light-AI.exe` against `build_summary.json` (size, SHA-256, version), wipes `release\`, copies the EXE as `EX4WARE-X-Light-AI-1.6.2.exe` and writes `SHA256SUMS.txt` |
| `LEIA-ME.txt` | End-user quick guide in pt-BR (single EXE, first-run extraction, migration, tutorial, telemetry prompt, no auto-update, uninstall, credits) |

Runtime ID is `2a12063c` (upstream formula: sha256 of `py3.12` + sorted `requirements.txt`).

### Release artifacts (`release\`, v1.6.2)

| File | Size | SHA-256 |
| --- | --- | --- |
| `EX4WARE-X-Light-AI-1.6.2.exe` | 192.5 MB (192,541,416 bytes) | `4710d71ae397c145057ee56cf75243c73806ee1712dd806c2490e7733bbd2404` |

`release\SHA256SUMS.txt` covers only `EX4WARE-X-Light-AI-1.6.2.exe`.

Notes:

- The EXE is **not code-signed**, so SmartScreen can warn on first run ("More info" → "Run anyway").
- The EXE includes **no models** (identical to upstream): the first run downloads
  `v7_upd_300.pt` (~65 MB) automatically, or you install one from Models & Bridges.
  The dev tree `EX4WARE-Core\modele\v7_upd_300.pt` is only a local cache from the smoke test and is never staged.
- User data lives in `%LOCALAPPDATA%\EX4WARE X Light AI` (app, prefs, runs, replays, models).
  The EXE itself can live anywhere; deleting the home folder resets the installation.
- `EX4WARE-Core\install.bat` + `.venv` stay for source runs only; they are not shipped.
- The old Inno Setup helpers (`tools/make_ex4ware_iss.py`, `tools/build_ex4ware_setup.py` release
  path) are kept in the tree for history; `make_release.py` no longer calls them.

## Links

- EX4WARE Discord: https://discord.gg/zJe4hQSc2G
- Light AI upstream: https://github.com/axiomgitt/Light-Probe-Clash-Royale-AI
- Light AI Discord: https://discord.gg/cQN77Ngv7

## Verification done while building

- `python -m py_compile EX4WARE-Core/agent/light_app.py` → OK
- `node --check` on the inline `<script>` of `index.html` → exit 0
- Headless Edge render of `index.html` at 1600×1000 and 400×720 (compact) → no overflow,
  theme/brand/credit visible
- `install.bat` → exit 0; `.venv` imports OK (`torch 2.5.1+cpu`, numpy, pyarrow, onnxruntime,
  yaml, orjson, PIL, zstandard, `webview`); PyInstaller 6.11.1 installed in `.venv`
- `outils\build_lightai.py` → exit 0, `EX4WARE-X-Light-AI.exe` 32,083,762 bytes (final rebuild, 21:50)
- Frozen exe launched from `EX4WARE-Core`: main window title `EX4WARE X Light AI - Clash Royale`,
  responding; PrintWindow capture showed the EX4WARE theme, X icon, edition badge and footer
  credit; first run downloaded the default model `v7_upd_300.pt` (67,697,811 bytes) and showed
  the telemetry opt-in prompt (prefs file has `auto_update: false`, `telemetry: false`)
- Bundled runtime `.build\runtime\python.exe -I` imports OK (same 12 packages, Python 3.12.16);
  runtime manifest 14,367 files; leak audit 0 hits
- `tools\make_ex4ware_iss.py` → `tools\ex4ware_setup.iss`; ISCC 7.1.1 compiled Update and Setup, exit 0
- Silent install test to a temp folder (`/VERYSILENT /NOICONS /DIR=...`): exit 0, 14,983 files,
  758 MB, runtime id `2a12063c`, `ex4ware_mark.ico` / `light_bridge.py` / `index.html` present
- Installed exe launched → title `EX4WARE X Light AI - Clash Royale`, responding; killed
- Silent uninstall → exit 0, uninstall registry key removed; only `launcher_prefs.json` and the
  downloaded model were kept (silent mode picks the default "keep data"); temp folder removed
- Portable zip: `testzip()` clean, 14,982 entries, required files present, no model/prefs/log/runs
- Update installer over the installed folder (`/VERYSILENT /DIR=...`) → exit 0; model, recordings,
  `launcher_prefs.json` and runtime all kept; installed exe still opens and reports v1.6.2
- Migration fixture: Setup `/VERYSILENT /OLDDIR=<fixture>` where the fixture holds `LightAI.exe`,
  `agent\light_bridge.py`, `modele\legacy_test.pt`, `recordings\replays.db`, a run folder and
  `launcher_prefs.json` → exit 0, all of them copied into the new folder; silent uninstall → exit 0,
  registry key removed, user data kept by design
- Real end-to-end run, installed build on MuMu Player 12 (VM "RoyaleMind-Autoplay", Android 15
  x86_64, 1080x2400, Clash Royale) through the bundled runtime:
  - `check_setup` → 9/9 items OK, "Everything is ready" (MuMu running, rootless reader instance 1,
    rootless touch ready, 1080x2400, game build 172612006, `v7_upd_300.pt`, bundled python.exe,
    torch 2.5.1+cpu, onnxruntime 1.32.0)
  - `start_ai` with `start_first` on → rootless probe attached (`[PROBE-ROOTLESS] attached ...
    build=172612006, abi=x86_64`), `[TOUCH-IPC] connected`, auto-ui tapped Battle, found an
    opponent (`Arena_fightholidayspirit`), confirmed side 1
  - Match 1 played from start to result: 693 decisions, 28 plays requested / 26 confirmed / 0
    failed, avg elixir 3.22, inference median 162.9 ms, placement 22 landings / 0 off-tile, battle
    saved as #1 in `recordings\replays.db` (1,431 ticks) — lost 0-1 on defence
  - Auto-play then tapped OK and Battle by itself, started match 2; "stop after this match"
    stopped the session cleanly (`AI exited (code 0)`), match 2 saved as #2 (1,340 ticks, lost 0-3)
  - Match history page listed both matches with deck, model, elixir and time; the EX4WARE
    WebView2 DOM showed the edition badge and the "based on Light AI by axiomgitt" credit
  - Bridge checks through the page API: `check_update()` → `{"ok": true, "state": "none"}`
    (upstream self-update disabled), `open_url("https://example.com/")` → `{"ok": false,
    "error": "link not allowed"}`, the EX4WARE Discord invite accepted
- Onboarding layer (final build, installed over the existing install at
  `C:\Users\me\AppData\Local\Programs\EX4WARE X Light AI`, checked over WebView2 CDP):
  - Fresh state (`ex4_lang` / `ex4_tut` cleared in the app's WebView localStorage) → loading overlay →
    language picker visible; `Português` chosen → PT-BR tour started at step 1
  - Mandatory 5-step tour driven through the real DOM: step 1 Continue → step 2 clicked the
    Settings nav (`#pg-settings.on`) → step 3 clicked `Verificar configuração` tab (`#st-check`) →
    step 4 clicked `✓ Verificar configuração` (`#su-run`), button re-enabled, 6 result rows rendered,
    card showed `2 problemas, 0 avisos · 21:54` → step 5 clicked `Começar a usar o EX4WARE`;
    `ex4_tut = 1`, `ex4_lang = pt`, tour overlay closed, Play page restored
  - Reload keeps `ex4_lang = pt`, `ex4_tut = 1`; no picker/tour reappears; header `Pronto para jogar`,
    status pill `OCIOSO · CLASH ROYALE`
  - Settings › App & updates shows the "Idioma e tutorial" box with `Rever tutorial` and
    `Mudar para English`
  - PT translation on the real app: `Todos os bridges`, `Auto (pelo modelo)`,
    `✓ Treinado no deck: Graveyard` (compact view `Deck treinado: Graveyard`), emote `Desligado`,
    difficulty `auto · Híbrido`, check-setup list items/details/fixes in PT, and log lines:
    `Light AI pronto. Escolha um mundo à esquerda, um modelo, e clique em JOGAR (F5).`,
    `Verificar configuração: olhando o MuMu, o jogo, o modelo e o PC (somente leitura)…`,
    `Verificar configuração · MuMu Player rodando: não está rodando → …`,
    `Verificar configuração: 2 problemas, 0 avisos.`; tooltips/aria-labels audited with 0 English
    leftovers for the translated set
  - Mock-DOM harness for the onboarding layer: `full` (fresh PT flow), `en` (English flow) and
    `fail` (bridge failure → Retry panel) scenarios passed; `node --check` on both onboarding
    scripts passed
- Silent reinstall of the final Setup over the existing install → exit 0, prefs preserved
  (`telemetry: false`, `telemetry_prompted: true`, `auto_update: false`)
- Single-EXE release build (`release\EX4WARE-X-Light-AI-1.6.2.exe`, 192,541,416 bytes,
  SHA-256 `4710d71ae397c145057ee56cf75243c73806ee1712dd806c2490e7733bbd2404`):
  - payload manifest: 14,806 files, 776,299,056 bytes uncompressed, `id 46b51161e2033db4`,
    version 1.6.2; app-owned `.py` in payload = 0 (only `runtime/`, `third_party/`, `buttercup/`
    keep `.py`); 189 app `.pyc` files
  - temp-home first run (`EX4WARE_HOME`): extraction in ~15 s, `state.json` written, window
    `EX4WARE AI - Clash Royale` visible with WebView2 child processes, no `launcher.log`
  - release EXE extraction verified file-by-file against manifest (14,806 files, size + SHA-256),
    second run ~1.4 s without re-extraction
  - real default home `%LOCALAPPDATA%\EX4WARE X Light AI`: first run extracted, migrated prefs
    (`launcher_prefs.json`, `local_account.json`), `agent\runs\` (both `2026-12-29_*` sessions +
    WebView localStorage with `ex4_lang=en`), `modele\v7_upd_300.pt` (67,697,811 bytes),
    `recordings\replays.db` (757,760 bytes), wrote `migrated.flag`, legacy uninstaller removed
    `%LOCALAPPDATA%\Programs\EX4WARE X Light AI`, window opened
  - second launch from the default home: window in ~2.9 s, no `launcher.log`, no re-extraction
  - release folder contains only `EX4WARE-X-Light-AI-1.6.2.exe` and `SHA256SUMS.txt`

### Not verified here

- Launching the final release EXE on another clean Windows machine without the dev toolchain.
- Installing next to a real stock Light AI install and using its old folder as migration source.
- Opening a newer EXE build over an existing `app\` (upgrade path replaces `app\`; logic reviewed
  but not exercised with two real versions).
- In-app "Install update" path (disabled in this edition by design).
- SmartScreen / antivirus reputation of the unsigned EXE.
- Onboarding layout on real WebView windows narrower than 900 px or shorter than 620 px (CSS
  breakpoints exist; full-flow screenshots were taken at 1920×1080 only).
