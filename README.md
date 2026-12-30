# Reels Studio

Automated vertical `9:16` (`1080x1920`, `30fps`) Reels production workspace powered by **HyperFrames**, **FFmpeg**, **Whisper**, and **Edge TTS**.

## Latest Export

- **Video:** [`export/automated-reels-3-steps.mp4`](./export/automated-reels-3-steps.mp4) (`1080x1920`, 30fps, H.264/AAC, 34.4s, 11.8 MB)
- **Title:** *"I Automated My Reels in 3 Steps"*
- **Google Drive Share Link:** https://drive.google.com/file/d/1vsbev4NeZ1cPOr2rsQOHCkdTer534tOE/view?usp=drivesdk

## Workspace Layout

- `style-sheet.md` — Locked production rules (canvas specs, pacing, transitions, typography, captions, audio mix, and narrative structure)
- `index.html` & `compositions/` — Modular HyperFrames scenes (`hook`, `step1`, `step2`, `step3`, `cta`) + Whisper word-synced `captions`
- `assets/` — Normalized voiceover (`-14 LUFS`), Whisper JSON transcript, dark-tech BGM, and SFX
- `raw-videos/` — Source clips and voiceover drop folder
- `style-reference/` — Reference Reels for style analysis
- `export/` — Final rendered vertical MP4 outputs

## Re-render Locally

```bash
npm install
npx hyperframes check --safe-zone reels
npx hyperframes render --fps 30 -o export/automated-reels-3-steps.mp4
```
