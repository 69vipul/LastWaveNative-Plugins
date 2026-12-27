# For Vibe Coders & AI Agents (`forwifecoders.md`)

Read this before creating or editing any theme in `LastWaveNative-Plugins`.

> **NON-NEGOTIABLE RULE — NEVER REMOVE ANY NOW PLAYING COMPONENT**
>
> A theme may restyle, move, resize, or restage LastWave's Now Playing screen — it must **never** strip away built-in Now Playing features. Every theme's primary player page (and landscape layout, if defined) must keep **all** core controls and dialogs reachable and working.

## Required Now Playing checklist

Keep every one of these on the first player page (portrait **and** landscape):

| Component | Required action / block |
|---|---|
| Play / Pause | `play` (or `controls`) |
| Previous / Next | `previous`, `next` (or `controls`) |
| Seekbar | `seekbar`, or `progress` with `"seek": true` |
| Shuffle & Repeat | `shuffle`, `repeat` (or `actions`) |
| Like | `like` (or `actions`) |
| Lyrics | `lyrics` (or `topbar`, `actions`, `bottombar`, `applyrics`) |
| Queue | `queue` (or `topbar`, `bottombar`, `appqueue`) |
| Close / Collapse | `collapse` (or `topbar`) |
| Song menu | `menu` |
| Best part | `"action": "best_part", "when": "bestpart"` |
| Quality badge / Signal Path | `"action": "quality", "when": "quality"` with `{quality}` (or `{qualityname}` / `{qualityformat}`) |
| Audio controls tray | `"action": "speed"` — **never** use direct `"equalizer"`, `"auto_eq"`, or `"autoEq"` buttons |

### Why `"action": "speed"` instead of `"equalizer"` / `"auto_eq"`?

In `LastWave-native`, `"action": "speed"` opens the exact same unified `AudioControlsSheet` as the default player:
- **In-App Volume**
- **Speed (slowed) & Pitch**
- **Reverb** (when available)
- **Equalizer** & **Auto EQ** buttons below (plus **Music Haptics** when enabled)

Using `"equalizer"`, `"auto_eq"`, or `"autoEq"` directly bypasses that tray and hides in-app volume, pitch, slowed, and reverb. Always route sound/EQ/tune buttons to `"action": "speed"`.

### Why `"when": "quality"` on the quality badge?

Older app builds do not know the `"quality"` condition and cleanly hide a badge they cannot fill. New builds return `"true"`, render `{quality}` (e.g. `Hi-Res Lossless • 24/96kHz`), and open the full Signal Path / Fidelity pane when tapped.

## How to create a new theme

1. **Read the docs first**: [docs/skins.md](docs/skins.md), [docs/skins/blocks.md](docs/skins/blocks.md), [docs/skins/players.md](docs/skins/players.md), and [docs/skins/looks.md](docs/skins/looks.md).
2. **Create a folder** `skins/<id>/` where `<id>` matches `^[a-z0-9][a-z0-9._-]{0,47}$`.
3. **Add `skin.json`** with:
   - `"format": 1`
   - `"id"` matching the folder name
   - `"name"`, `"author"`, dotted `"version"` (e.g. `"1.0"`)
   - `"description"` and `"preview": "preview.png"`
4. **Include all required Now Playing components** from the checklist above on page 0 (and on `landscape` if provided, and in every player variant / setting patch).
5. **Respect package limits** (`tools/build.py`):
   - Only allowed extensions: `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.json`, `.ttf`, `.otf`, `.agsl`, `.ogg`, `.wav`, `.mp3`, `.mp4`, `.dex`, `.txt`
   - No committed `.dex` files (Java sources go under `skins/<id>/code/src/`; CI compiles them)
   - Keep paths relative and inside `skins/<id>/`
6. **Never edit `index.json` or `sounds.json` by hand** — CI generates and commits them.
7. **Always bump `"version"`** on every update so installed apps fetch the new `.lwp`.
8. **Use original or permissively licensed assets only** (include font license `.txt` files).

## Editing an existing theme

- Keep the diff minimal; preserve formatting and unrelated settings/players.
- Check **all** players, `variants`, `landscape` layouts, `sheets`, `menu` arrays, and minified `"patch"` objects inside `settings`.
- Watch out for action name aliases: actions ignore case, `_`, and `-` (so `"autoEq"` and `"auto_eq"` are identical).
- Do not remove any existing Now Playing capability.

## Verification

- Open a PR or push and let **GitHub Actions (`.github/workflows/build.yml`)** run:
  - `test_build` + `tools/build.py` (schema checks, Java/d8 compile, `.lwp` packing)
  - `test_lint` + `tools/lint.py` (checks overlaps, contrast, and missing Now Playing controls)
- Confirm your skin prints `ok   skins/<id>` and `0 warning(s)` in the CI log before merging.
- For architecture details across both repos, see [forpirocoders.md](forpirocoders.md).
