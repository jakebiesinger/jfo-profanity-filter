# jfo-profanity-filter

Automated subtitle (`.locres`) and Wwise voice audio (`.bnk` / `.wem`) profanity removal mod builder for **Star Wars Jedi: Fallen Order** (Unreal Engine 4.21, PAK v7).

Because copyrighted EA/Respawn game assets cannot be redistributed, this tool patches your local installation cleanly and emits a ready-to-install `pakchunk99-ProfanityFilter_P.pak` override mod.

## Prerequisites

1. **Node.js 18+** (`npm install && npm run build`)
2. **PAK Unpacker / Packer**: [FModel](https://fmodel.app/) or [repak](https://github.com/trumank/repak) (or UE 4.21 `UnrealPak.exe`)
3. **Audio Pipeline (optional, for voice muting/bleeping)**:
   - `vgmstream-cli` (decodes Wwise `.wem` → `.wav`)
   - `ffmpeg` (surgical word-window mute/bleep with 15 ms fade ramps)
   - `whisper` (local word-level speech-to-text timestamps)
   - Audiokinetic `WwiseConsole.exe` + a blank Wwise project with a Vorbis conversion preset (re-encodes patched `.wav` → `.wem`)

## Quick Start

```bash
npm install
npm run build
npm test
```

### 1. Subtitles-Only Build (Fastest)

Extract `SwGame/Content/Localization/Game/en/Game.locres` from your game's PAKs into `./unpacked/`, then run:

```bash
node dist/cli.js build \
  --unpacked ./unpacked \
  --staging ./staging \
  --output ./out/pakchunk99-ProfanityFilter_P.pak \
  --mode lore-friendly
```

Modes: `lore-friendly` (default, swaps profanity for Star Wars terms like *blast*, *blazes*, *scoundrel*), `redact` (`d***`), or `remove`.

### 2. Full Subtitle + Voice Audio Build

```bash
node dist/cli.js scan-audio \
  --unpacked ./unpacked \
  --work ./work \
  --manifest ./work/audio-manifest.json

node dist/cli.js build \
  --unpacked ./unpacked \
  --staging ./staging \
  --output ./out/pakchunk99-ProfanityFilter_P.pak \
  --manifest ./work/audio-manifest.json \
  --wwise-project ./wwise/JfoConvert.wproj \
  --audio-mode mute
```

Inspect `./work/audio-manifest.json` before running `build` if you want to review or fine-tune detected timestamps.

### 3. Install the Mod

Copy `pakchunk99-ProfanityFilter_P.pak` into:

- **Steam**: `...\Steam\steamapps\common\Jedi Fallen Order\SwGame\Content\Paks\~mods\`
- **EA App**: `...\EA Games\Jedi Fallen Order\SwGame\Content\Paks\~mods\`
- **Epic Games**: `...\Epic Games\JediFallenOrder\SwGame\Content\Paks\~mods\`

Create the `~mods` folder if it does not exist. If your install ignores `~mods`, place the `.pak` directly in `SwGame\Content\Paks\`. Remove the `.pak` file at any time to uninstall.
