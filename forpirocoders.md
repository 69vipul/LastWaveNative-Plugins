# Architecture Guide (`forpirocoders.md`)

Technical overview of the LastWave Native theme/skin system across both repositories:
- **Plugins / themes repo:** `Clash-Projects/LastWaveNative-Plugins`
- **Android host app:** `Clash-Projects/LastWave-Native`

> **Core invariant — Now Playing feature parity**
>
> Skins own presentation and layout, never feature availability. Do not remove any Now Playing control, dialog, or route from themes (including `quality` → Signal Path and `speed` → unified `AudioControlsSheet`). See [forwifecoders.md](forwifecoders.md) for the agent checklist.

## 1. Repository & Packaging Pipeline (`LastWaveNative-Plugins`)

```
skins/<id>/
  skin.json              # Declarative manifest (format 1)
  preview.png            # Required preview shown in Skins picker
  fonts/ img/ icons/     # Optional bundled assets (relative paths only)
  shaders/*.agsl         # Optional AGSL runtime shaders (Android 13+)
  sounds/                # Optional UI sound effects (tap/screen/open/close)
  code/src/**/*.java     # Optional skin code compiled against api/
tools/build.py           # Validation, javac + d8 dex compile, deterministic .lwp zip, index.json
tools/lint.py            # Static layout, contrast, shader, and Now Playing control checks
api/com/lastwave/skin/api/
  SkinCode.java          # Entry contract loaded by the host app
  SkinEvent.java         # Event payloads passed to skin code
  SkinFrame.java         # Per-frame playback/audio snapshot
  SkinHost.java          # Host callbacks exposed to skin code
```

### Build & release flow (`.github/workflows/build.yml`)
1. `test_build` + `python3 tools/build.py --out dist`:
   - Enforces manifest constraints (`FORMAT = 1`, folder name = `id`, dotted `version`, path traversal guards, extension allowlist, size caps: 300 files, 24 MB/file, 8 MB dex, 32 MB `.lwp`).
   - Refuses committed `.dex` files; compiles `code/src` with `javac` + `d8` against `api/`.
   - Packs deterministic `<id>-<version>-<sha12>.lwp` zips with fixed timestamps.
   - Emits `index.json` / `sounds.json` with SHA-256, size, and up to `MAX_OLDER = 5` prior versions.
2. `test_lint` + `python3 tools/lint.py`:
   - Non-fatal warning pass covering screen bounds/overlaps (portrait + landscape), color contrast, slider bounds, AGSL `resolution` guards, and required Now Playing controls (`CONTROLS` map in `tools/lint.py`).
3. On pushes to `main` (never PRs or `workflow_dispatch`):
   - Uploads new `.lwp` assets to the `lwp` GitHub release.
   - Commits updated `index.json` / `sounds.json`.
   - Deletes release assets no longer referenced by either index.

Because published filenames include their content hash, bumping `version` in `skin.json` guarantees clients fetch the new `.lwp` while older hashes remain immutable during rollout.

## 2. Host Skin Engine (`LastWave-native`)

### Parsing & storage (`app/src/main/java/com/lastwave/app/data/skin/`)
- **Manifest & model:** `Skin.kt` (core types + `SkinAction` enum), `SkinBlocks.kt`, `SkinMoreBlocks.kt`, `SkinPages.kt`, `SkinPlayers.kt`, `SkinChrome.kt`, `SkinSettings.kt`, `SkinAnimation.kt`, `SkinCondition.kt`, `SkinSurface.kt`.
- **Parsers:** `SkinParser.kt`, `SkinMotionParser.kt`, `SkinJson.kt`. Action names are normalized ignoring case, `_`, and `-`.
- **Storage & catalog:** `SkinStore.kt`, `OnlineSkins.kt`, `PluginCatalog.kt`, `GithubLink.kt`, `SkinGallery.kt`, `SkinHistory.kt`, `SkinSet.kt`, `SkinMedia.kt`.
- **Theme sync:** `SkinLooks.kt`, `SkinLookSync.kt`, `SkinLookRestore.kt`, `SkinListLooks.kt`.

### Rendering & runtime (`app/src/main/java/com/lastwave/app/ui/skin/`)
- **Theming & chrome:** `SkinTheming.kt`, `SkinChromeLooks.kt`, `SkinAppBackground.kt`, `SkinGlass.kt`, `SkinShapes.kt`, `SkinPress.kt`, `SkinMotion.kt`, `SkinSounds.kt`.
- **Now Playing host:** `SkinPlayerScreen.kt`, `SkinPlayerPicker.kt`, `SkinFreePage.kt`, `SkinArranger.kt`, `SkinBlockViews.kt`, `SkinMoreBlockViews.kt`, `SkinMiniPlayer.kt`, `SkinMiniBlocks.kt`.
- **State & conditions:** `SkinState.kt`
  - `shows(element)` checks `element.group` and evaluates `element.conditions` via `state(name)`.
  - Unknown condition names return `null` (treated as `false`). That is why `"quality" -> "true"` is used for backward compatibility: older builds hide badges they cannot populate.
  - Tokens `{quality}`, `{qualityname}`, `{qualityformat}` delegate to `qualityBadgeText`, `qualityTitle`, and `songQualityLabel` in `playback/QualityBadge.kt` so badges match the default player verbatim (including live quality switches).
- **Lyrics & queue views:** `SkinLyricsView.kt`, `SkinLyricRows.kt`, `SkinLyricsTools.kt`, `SkinTerminalLyrics.kt`, `SkinQueueView.kt`, `SkinQueueReorder.kt`, `SkinTreeQueue.kt`.
- **Custom sheets & app pages:** `SkinSheets.kt`, `SkinAppPages.kt`, `SkinPageBlocks.kt`, `SkinPageAppBlocks.kt`, `SkinPagesViewModel.kt`.
- **Visuals, shaders & code:** `SkinShader.kt`, `SkinShaderSource.kt`, `SkinGlView.kt`, `SkinMovingBackground.kt`, `SkinMovingCover.kt`, `SkinBeat.kt`, `SkinElementMotion.kt`, `SkinIntro.kt`, `SkinCodeSurface.kt`, `SkinCodePad.kt`, `SkinCodeRow.kt`.
- **Built-in editor & marketplace:** `SkinsScreen.kt`, `SkinsViewModel.kt`, `SkinEditorScreen.kt`, `SkinEditorViewModel.kt`, `SkinEditorControls.kt`, `MarketplaceScreen.kt`, `PluginMarket.kt`.

## 3. Now Playing Action Parity (`SkinActions.kt`)

Both the default player (`ui/player/FullPlayer.kt`) and skinned players (`ui/skin/SkinActions.kt`) delegate native overlays to the exact same Compose hosts:

| Skin action | Host composable | Notes |
|---|---|---|
| `quality` | `SignalPathHost(player, done)` | Opens the Fidelity / Signal Path sheet (codec, route, direct output, bit-perfect, underruns, glitches). |
| `speed` | `AudioControlsSheet(player, state, ...)` | Opens the **unified** tray: in-app volume, speed/slowed, pitch, reverb (when available), plus Equalizer and Auto EQ below (and Music Haptics when enabled). Inherits the active skin's `MaterialTheme` and `SkinCornerShape`. |
| `equalizer` | `EqualizerDialog(...)` | Direct dialog — bypasses `AudioControlsSheet`. Do **not** use as the primary sound/EQ button in themes. |
| `auto_eq` / `autoEq` | `AutoEqDialog(...)` | Direct dialog — bypasses `AudioControlsSheet`. Do **not** use as the primary sound/EQ button in themes. |

### Sheet-switching guard
In `SkinActionHost`, `done` is defined as:

```kotlin
val done: () -> Unit = { if (actions.open == action) actions.open = null }
```

When `AudioControlsSheet` calls `onDismiss()` followed by `onOpenEqualizer()` / `onOpenAutoEq()`, the new `actions.open` value is preserved and never immediately closed.

## 4. Variant & Patch Resolution

Skins frequently define multiple player styles via `players[]` or `player.variants[]`, and theme presets via `settings[].choices[].patch` (JSON Merge Patch semantics: objects merge, `null` deletes, primitives/arrays replace). When auditing or adding controls:
- Check the base `player` **and** every `players[]` entry.
- Check `landscape` specs and `sheets[]`.
- Check every `settings[].choices[].patch` (some skins store minified single-line JSON patches).
- Check `menu` / `items` arrays (strings or objects).
- Normalize action strings by stripping `_`/`-` and lowercasing.

## 5. Reference Docs

- Manifest format: [docs/skins.md](docs/skins.md)
- Actions, tokens, and blocks: [docs/skins/blocks.md](docs/skins/blocks.md)
- Multiple players, sheets, menus, mini bar: [docs/skins/players.md](docs/skins/players.md)
- Settings & patches: [docs/skins/settings.md](docs/skins/settings.md)
- Shaders & motion: [docs/skins/shaders.md](docs/skins/shaders.md), [docs/skins/motion.md](docs/skins/motion.md)
- Skin code API: [docs/skins/code.md](docs/skins/code.md)
- Sound modules: [docs/sounds.md](docs/sounds.md)
