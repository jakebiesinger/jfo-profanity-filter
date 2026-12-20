# Star Wars Jedi: Fallen Order — Profanity Removal Mod Design & Implementation

## 1. Engine & Asset Architecture

*Star Wars Jedi: Fallen Order* runs on **Unreal Engine 4.21** (`V4.21.2.0`) and packages all runtime assets into **PAK v7** archives inside `SwGame/Content/Paks/`. Because Unreal Engine's virtual filesystem mounts higher-priority `_P.pak` patch archives over base chunks, a non-destructive mod only needs to ship modified overrides inside a single `pakchunk99-ProfanityFilter_P.pak` archive placed in `SwGame/Content/Paks/~mods/` (or directly in `SwGame/Content/Paks/`).

Profanity in the game (ESRB Teen: *Mild Language* — primarily *damn*, *hell*, *bastard*, *ass*, *crap*, *piss*) surfaces through two independent runtime pipelines:

| Layer | Asset Format | Runtime Path in PAK | Patching Strategy |
| :--- | :--- | :--- | :--- |
| **Subtitles, Codex & UI** | UE4 `.locres` (v1 Compact) | `SwGame/Content/Localization/Game/en/Game.locres` | Lossless binary rewrite of the Localized String Array while preserving all `SourceStringHash` values |
| **Spoken Dialogue** | Audiokinetic Wwise `.wem` & `.bnk` | `SwGame/Content/WwiseAudio/...` | Word-timestamped transcription (`whisper`) + surgical `ffmpeg` fade-ramped muting/bleeping + `.bnk` `DIDX`/`DATA` re-injection |

---

## 2. Subtitle & Text Layer (`src/text/locres.ts`, `src/text/scrubber.ts`)

### Binary Preservation of `.locres`
UE4 validates localized entries at runtime by comparing each key's stored `SourceStringHash` against the compiled asset's source string. If a modder rebuilds a `.locres` from scratch without exact hashes, Unreal silently falls back to the uncensored source text.

`src/text/locres.ts` avoids this completely:
1. Parses the 16-byte UE4 `.locres` magic (`0E 14 74 75 67 4A 03 FC 4A 15 90 9D C3 37 7F 1B`), format version (`1` Compact for JFO UE4.21, plus `2`/`3` Optimized), `LocalizedStringArrayOffset`, namespace/key tables, and the string array (handling both ASCII/UTF-8 positive-length `FString`s and UTF-16LE negative-length `FString`s).
2. Scrubs only the localized text strings while preserving every namespace, key, key hash, `SourceStringHash`, and `RefCount` verbatim.
3. Recomputes `LocalizedStringArrayOffset` and writes a valid `.locres` alongside a JSON audit report listing every modified `(namespace, key, original, scrubbed)` tuple.

### Safe Profanity Matching
`src/text/scrubber.ts` prevents false positives and broken UI formatting:
- **UE4 Rich-Text Protection**: Splits strings around `{FormatArg}` and `<RichTextTag>` tokens so gameplay placeholders and subtitle styling tags are never touched.
- **Allowlist & Word Boundaries**: Uses strict `\b` boundaries plus a Star Wars/English allowlist (`scrapper`, `assassin`, `shell`, `class`, `compass`, etc.).
- **Three Replacement Modes**:
  - `lore-friendly` (default): swaps profanity for Star Wars-consistent terms (*damn* → *blast*, *hell* → *blazes*, *bastard* → *scoundrel*, *crap* → *junk*) while matching original capitalization (`DAMN` → `BLAST`).
  - `redact`: replaces characters with asterisks (`d***`).
  - `remove`: strips matched words and normalizes surrounding whitespace/punctuation.

---

## 3. Voice Audio Layer (`src/audio/wwise-bnk.ts`, `src/audio/audio-patcher.ts`, `src/audio/pipeline.ts`)

Unlike games that use UE4's native `USoundWave`, *Jedi: Fallen Order* routes all dialogue through **Audiokinetic Wwise**, storing roughly 19,000 voice streams as numeric media IDs (`.wem` files, either loose or embedded inside `.bnk` SoundBanks) with no human-readable filenames.

### Stage 1 — Discovery & Timestamping (`scan-audio`)
1. Walks `SwGame/Content/WwiseAudio/`, handling both loose `.wem` files and `.wem` streams embedded inside `.bnk` SoundBanks (`DIDX`/`DATA` chunks).
2. Decodes each `.wem` to PCM `.wav` via `vgmstream-cli`.
3. Runs local `whisper --word_timestamps True` and matches recognized words against `ProfanityScrubber.matchSingleWord()`.
4. Emits an editable `audio-manifest.json` containing `{ wemId, relativePakPath, containerType, sourceBnkPakPath, transcript, hits: [{ word, startSec, endSec }] }`.

### Stage 2 — Surgical Patching & `.bnk` Re-Injection (`patch-audio`)
1. **Zero Lip-Sync Drift**: Rather than cutting or shortening voice clips (which breaks cutscene timing and facial animation), `src/audio/audio-patcher.ts` applies an `ffmpeg` `volume` filtergraph with configurable padding (`35 ms`) and smooth linear fade-out/fade-in ramps (`15 ms`) across only the exact `[startSec, endSec]` profanity window — or blends a 1000 Hz censor tone in `bleep` mode. Total clip duration remains sample-exact.
2. **Wwise Re-Encoding**: Generates a `.wsources` batch XML from `wwise/convert-vorbis.wsources` and invokes `WwiseConsole.exe convert-external-source` to re-encode patched `.wav` files back to Wwise Vorbis `.wem`.
3. **Lossless `.bnk` Rebuild**: For `.wem` streams embedded inside `.bnk` archives, `src/audio/wwise-bnk.ts` rewrites only the `DIDX` (12-byte `{ wemId, offset, size }` table) and `DATA` (16-byte aligned media blobs) chunks while copying `BKHD`, `HIRC`, and all other chunks byte-for-byte untouched. Because Wwise `HIRC` dialogue events bind by `wemId`, all in-game triggers remain intact.

---

## 4. Packaging & Deployment (`src/pak/packer.ts`)

`src/pak/packer.ts` packages the staged `SwGame/` tree into a **UE 4.21 PAK v7** archive using either `repak pack --version V7` or UE 4.21's `UnrealPak.exe`:

```text
staging/
└── SwGame/
    └── Content/
        ├── Localization/Game/en/Game.locres
        └── WwiseAudio/Windows/... (patched .wem / .bnk overrides only)
```

Dropping the resulting `pakchunk99-ProfanityFilter_P.pak` into `SwGame/Content/Paks/~mods/` overrides only the patched localization and audio files, keeping mod size minimal and uninstall trivial.
