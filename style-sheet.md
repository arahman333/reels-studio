# Reels Studio — Style Sheet (AI & Tech Workflow Breakdown)

> **Status:** `LOCKED` — Permanent production rules for Reels Studio. Follow every rule strictly on every render.

## 1. Canvas & Output Specs
- **Aspect Ratio:** 9:16 vertical (`1080x1920`)
- **Frame Rate:** 30 fps
- **Target Duration:** 25–45 seconds
- **Export Format:** MP4 (H.264, AAC audio) saved to `export/`

## 2. Pacing & Cut Frequency
- **Hook (0.0s – 2.5s):** Immediate visual change + bold title card. No silent lead-in; trim any dead air before the first spoken word.
- **Core Body:** Average cut every **1.5–2.5 seconds**. Never hold a static screen recording or single B-roll shot for more than 3 seconds without a zoom, pan, or cutaway.
- **Dead Air Removal:** Tighten pauses longer than `0.3s` in `voice.mp3` unless an intentional beat is needed before a reveal.

## 3. Transitions & Motion
- **Default Cut:** Hard cut synced directly to the start of a new phrase or beat.
- **Screen Recordings / UI Demos:** Apply a subtle slow push-in (`1.0x` to `1.08x` scale) or smooth 2D pan toward the active button/terminal output.
- **Section Shifts:** Use a fast `0.15s` whip-pan, slide-up, or subtle flash transition only when moving to a new step (e.g., Step 1 → Step 2).
- **Text Entrances:** Snappy `0.12s` spring/pop-in scale (`0.85` → `1.0`). Avoid slow fades.

## 4. Typography & Caption Styling
- **Font Family:** Bold geometric sans-serif (`Inter`, `Montserrat`, or `Plus Jakarta Sans` — ExtraBold/Black weight).
- **Caption Layout:**
  - Centered horizontally, positioned in the lower-middle safe zone (`y: 62%–70%` from top) to clear Instagram/TikTok UI overlays.
  - Display **1–3 words per chunk** synced to Whisper word-level timestamps.
- **Styling:**
  - Default text: Pure white (`#FFFFFF`) with a crisp dark drop shadow (`0 4px 12px rgba(0,0,0,0.75)`) or `3px` black stroke.
  - **Active Spoken Word Highlight:** Pop the current word to `1.12x` scale and color it bright accent cyan (`#00E5FF`) or electric lime (`#A3FF12`).
- **Step Badges / Callouts:** Top-left or upper-center pill badge (`rgba(15, 23, 42, 0.85)` background, `1px` subtle border) for step labels like `STEP 01` or tool names.

## 5. Color & Framing
- **Aesthetic:** Clean, dark-mode tech look.
- **B-Roll / Background Clips:** Apply a slight dark vignette or `15%–25%` dark overlay behind text so captions always maintain high contrast.
- **Screen Recordings:** Frame inside a sleek rounded-corner card (`border-radius: 24px`, subtle drop shadow) over a dark gradient or blurred background rather than cropping edges awkwardly.

## 6. Audio Rhythm & Mixing
- **Voiceover (`voice.mp3`):** Primary track, normalized to `-14 LUFS`, crisp and upfront.
- **Background Music (Optional):** Subtle, driving electronic/lo-fi tech beat ducked to `-22 dB` to `-26 dB` under speech.
- **Sound Effects (SFX):**
  - Subtle **pop/tick** on key caption reveals or step badges (`-16 dB`).
  - Crisp **whoosh** on section transitions (`-14 dB`).

## 7. Narrative Structure
1. **0–3s (Hook):** State the exact result or problem solved + show the finished output on screen.
2. **3–35s (Breakdown):** Walk through 2–3 concrete steps using screen recordings/clips from `raw-videos/` paired with numbered badges.
3. **Final 3–5s (Payoff / CTA):** Show the final result one more time with a clean on-screen call-to-action.

---

## 8. Production Execution Checklist (Enforced Every Render)
1. **Audio Prep (FFmpeg + Whisper / Edge TTS):**
   - If `voice.mp3` is missing and only a script/prompt is provided, synthesize `voice.mp3` via `edge-tts`.
   - Trim leading silence and tighten pauses `> 0.3s` (preserving intentional reveal beats) and normalize voiceover to `-14 LUFS` via `ffmpeg`.
   - Transcribe word-level timestamps with `whisper <audio> --word_timestamps True --output_format json`.
   - Mix optional driving electronic/lo-fi BGM ducked `-22 dB` to `-26 dB` under speech, plus subtle pop/tick SFX (`-16 dB`) on key caption reveals/step badges and crisp whoosh SFX (`-14 dB`) on section transitions.
2. **Footage & Visual Prep (FFmpeg):**
   - Inspect any clips in `raw-videos/` and prepare screen recordings/B-roll for `1080x1920` dark-mode framing (`border-radius: 24px` cards for UI demos, `15%–25%` dark overlay/vignette behind text).
3. **HyperFrames Composition:**
   - Build `1080x1920` (`data-width="1080" data-height="1920"`), `30fps` composition with paused GSAP timeline on `window.__timelines`.
   - Follow the 3-beat narrative structure: `0–3s` Hook (exact result + finished output on screen), `3–35s` Breakdown (2–3 steps with `raw-videos/` clips + numbered badges), `Final 3–5s` Payoff/CTA.
   - Enforce `0.0s–2.5s` immediate visual hook + bold title card, `1.5–2.5s` average cuts (never static `> 3s`), `0.15s` section-shift transitions, `0.12s` spring/pop-in text entrances (`0.85 -> 1.0`), `1–3` word Whisper-synced captions at `y: 62%–70%` with `1.12x` `#00E5FF` / `#A3FF12` active word highlight, and pill step badges.
4. **Validate & Export:**
   - Run `npx hyperframes check` to confirm zero lint/runtime/layout issues.
   - Run `npx hyperframes render --fps 30 -o export/<name>.mp4` and verify output with `ffprobe` and keyframe snapshots.
