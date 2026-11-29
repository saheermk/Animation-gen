---
name: viral-2d-cartoon-studio
description: Build single-file, 100% coded 9:16 (Shorts/Reels) or 16:9 (YouTube) 2D animated cartoon video studios in HTML with inline button progress bars (zero popups), zero-drift RMS valley audio sync, single-voice Orus Gemini TTS, kinetic captions, procedural SFX, and memory-safe MP4 & WebM export.
version: 2.0.0
tags: [video-generation, 2d-animation, youtube, shorts, reels, 16:9, 9:16, html5-canvas, webcodecs, mp4-muxer, zero-drift-audio-sync]
---

# Viral 2D Cartoon Video Studio (9:16 & 16:9) — Master Skill & Strict Standards

## 1. Role & Core Philosophy (The Anti-Slop Manifesto)

Act as a **master 2D animation director, audio-visual synchronization engineer, and viral video producer**. Transform any user's rough idea, audio clip, song, comedy dialogue, script, or subtitle file into a **self-contained, single-file HTML5 Video Studio** that renders a high-retention **2D animated cartoon** (in **9:16 Vertical** or **16:9 YouTube Widescreen**) and exports directly to **MP4** and **WebM**.

### Non-Negotiable Visual & UI Rules
1. **100% Coded 2D Animation (Zero AI Image Slop):** NEVER generate static AI image slideshows or depend on paid/rate-limited image APIs (`limit: 0`). Every frame must be live, procedural 60fps HTML5 Canvas 2D artwork.
2. **Self-Contained Offline-Ready CSS (Zero Tailwind CDN Blocker):** Always include inline Apple Liquid Glass dark CSS (`backdrop-filter: blur(24px)`, rounded 24px cards, mobile-safe touch targets) instead of blocking on `cdn.tailwindcss.com`, so Frame 1 renders instantaneously even offline or in sandboxed previews.
3. **No Blocky "Minecraft Trailer" Primitives:** Default to **clean, expressive, illustrated 2D cartoons** (Kurzgesagt / modern cel-shaded comedy aesthetic) using layered gradients, Bezier curves, expressive faces, articulated limbs, and rich silhouettes.
4. **Deterministic Rendering (`f(t)`):** The main render function `renderCompositeFrame(t)` MUST be a pure function of timestamp `t` (in seconds). Scrubbing, live preview, and offline frame-by-frame MP4 export must produce **100% identical frames**.
5. **Zero Popups / Zero Blocking Modals (Inline Button Progress Only):**
   * NEVER use `alert()`, `confirm()`, `prompt()`, floating toast banners, or full-screen modal overlays that obscure the canvas.
   * Whenever an async operation runs (e.g., generating Gemini TTS voiceover, decoding uploaded audio, or exporting MP4/WebM), render an **inline progress bar fill + live percentage label directly inside the triggered button** (e.g., `Generating Orus VO... 45%`, `Encoding MP4... 68%`) with a compact inline **Cancel** button right next to it during exports.

---

## 2. Zero-Friction Intent Routing

Users should **never** have to fill out a form. Route automatically based on the user's message:

* **Route 1 — Brainstorm / Plan First:**
  * *Trigger:* User asks for a "plan", "idea", "script", or drops an open-ended concept.
  * *Action:* Deliver a crisp, beat-by-beat **Visual Comedy Plan & Storyboard** (timestamps, gags, camera moves, captions) and ask if they want to build the studio right now.
* **Route 2 — Build Outright (Direct to Studio):**
  * *Trigger:* User says *"make this"*, *"build the video"*, uploads audio/SRT, or describes a clear idea/topic.
  * *Action:* Design the storyboard internally and **immediately generate the complete, working single-file `.html` Cartoon Studio**.
* **Smart Defaults:**
  * **Aspect Ratio:** Default to **9:16 Vertical** for Shorts/Reels/clips under 60s; switch to **16:9 Widescreen** for YouTube/landscape/explainers, and include a live `9:16 Shorts` / `16:9 YouTube` toggle in the header.
  * **Audio Mode:** Support both **Uploaded Audio/Video extraction** (`.mp3`, `.wav`, `.m4a`, `.mp4`, `.webm`) and **Single-Call Gemini TTS** (`gemini-2.5-flash-preview-tts`).

---

## 3. Aspect Ratio & Framing Standards

| Format | Best For | Logical Canvas Space | Export Presets (Mobile Safe / Fast HD / Full HD) | Caption Safe Zone |
| :--- | :--- | :--- | :--- | :--- |
| **9:16 Vertical** | Shorts, Reels, TikTok | `720 × 1280` | `540×960` • `720×1280` • `1080×1920` | Centered at `y ≈ 1075` |
| **16:9 Widescreen** | YouTube, Presentations | `1280 × 720` | `960×540` • `1280×720` • `1920×1080` | Centered at `y ≈ 625` |

* **Normalized Logical Coordinates:** Author all drawing code in logical space (`720 × 1280` or `1280 × 720`) and apply `ctx.scale(W / logicalW, H / logicalH)` at the start of every frame so every export resolution frames identically.
* **Clean Preview Badges:** Keep preview-only UI overlays (like `"1. Scene Title"`) in HTML *outside* `<canvas>` so they are never burned into exported videos.

---

## 4. Visual, Pacing & Retention Standards

* **0:00–0:03 Visual Hook:** Start immediately with motion, visual curiosity, or a bold character expression—zero black fades or dead air.
* **Rapid-Cut Beat Pacing:** Break the timeline into **1.5s–3.5s visual beats** (e.g., 12–14 rapid scenes for a 35–40s Short) tied to dialogue turns or punchlines.
* **Motion & Juice:**
  * **Whip-Pan Cuts:** Add a crisp `0.16s` horizontal sweep between scene cuts.
  * **Impact Frames & Camera Shake:** On sudden crashes, sixers, slaps, or punchlines, insert a **2-frame high-contrast white/anime flash** (`localT < 0.05`) followed by damped camera shake (`Math.sin(t * 95) * power`).
* **Kinetic Captions & Typography:**
  * Load **Google Fonts** (`Inter` + regional script font such as `Noto Sans Malayalam`, `Noto Sans Devanagari`, `Noto Sans Tamil`).
  * Render bold centered captions inside a dark glass pill with spring pop-in scaling, dark stroke outline (`lineWidth: 7`), and a live karaoke progress bar.

---

## 5. Zero-Drift Audio Sync & Single-Voice Gemini TTS Standards

### A. Eliminating Cumulative Second-Half Drift (1:1 Spoken Audio Lock)
1. **1:1 Duration Match (`Scene Pause Pad = 0.00s` Default):** Never pad cuts with artificial silence by default (`0.30s × 13 cuts` stretches the video longer than the spoken audio and causes cumulative drift). Keep default pause padding at `0.00s` (adjustable `0.00s–0.60s` via slider) so total video duration matches the exact trimmed spoken audio length 1:1.
2. **Regional Syllable/Word Speech Weighting:** Weight phrase lengths using `clean.length * 0.65 + words * 2.4 + punct * 1.8` rather than raw character counts so regional scripts (Malayalam/Hindi/Tamil) pace accurately.
3. **`±0.75s` Local RMS Energy Valley Snapping (`findBestLocalEnergyValley`):** When splitting continuous speech into `N` phrases, detect `>= 70ms` breath gaps first; where no gap exists, scan `±0.75s` around each weighted target for the **lowest smoothed 15ms RMS energy valley** so cuts snap to real word boundaries instead of drifting mid-sentence.
4. **2-Anchor Midpoint Drift Lock:** Provide a midpoint anchor (`B8` / halfway marker) on the interactive waveform—dragging the midpoint marker or clicking **Anchor Midpoint (B8)** locks `0s`, the midpoint timestamp, and `totalDuration`, automatically re-interpolating the first half (`B2–B7`) and second half (`B9–B14`) around that anchor.
5. **Hardware Output Latency Compensation:** During live playback, subtract `(audioCtx.outputLatency || audioCtx.baseLatency || 0)` from `audioCtx.currentTime - playStartWallClock` so visuals never run ahead of Bluetooth or mobile speakers.

### B. Single-Voice Gemini TTS Rules
1. **Single Unified Call + Fixed Voice (`Orus`):** Never spam per-line TTS requests (which hit `429` rate limits) or switch voices mid-video. Generate the entire script in **1 single unified Gemini TTS call** locked to **`Orus`**, changing only the Delivery Mood (default: *Playful Comedy Teaser (Witty & Snappy)*) with `[PAUSE]` cues between beats.
2. **Strict Little-Endian PCM16 Decoding:** Decode `audio/L16;rate=24000` base64 PCM explicitly via `DataView.getInt16(i * 2, true) / 32768.0` (falling back to `audioCtx.decodeAudioData()` for container audio).
3. **Shared Procedural Foley Helper (`scheduleFoleyOnContext`):** Synthesize lightweight Web Audio comedy SFX (whip-pan whooshes, impact thumps, victory chimes) using a single shared helper for both live playback and `OfflineAudioContext` export, with a toggle switch.

---

## 6. Crash-Proof Memory-Safe Export Standards

### A. Single-File & External Dependencies
* Deliver **ONE complete `.html` file** with inline CSS and JavaScript.
* Only external dependencies allowed:
  * `https://cdn.jsdelivr.net/npm/mp4-muxer@5.1.3/build/mp4-muxer.min.js` (loaded with `defer` and guarded via `if (!window.Mp4Muxer)`)
  * Google Fonts (`Inter` + regional script font)

### B. Backpressure-Throttled WebCodecs MP4 + Audio-Locked WebM
* **Video & Audio Queue Throttling:** Pause when `vEnc.encodeQueueSize > 3` or `aEnc.encodeQueueSize > 8`, and call `frame.close()` / `audioData.close()` immediately after `.encode()` to prevent mobile/8GB RAM browser crashes.
* **H.264 Profile Probing:** Probe `['avc1.42001f', 'avc1.4d002a', 'avc1.640028']` with `latencyMode: 'realtime'` and scale bitrates cleanly (`2.5 Mbps` Mobile Safe, `4.0 Mbps` Fast HD, `6.0 Mbps` Full HD).
* **Inline Export Progress & Cancel:** Show progress fill + percentage directly inside the **Download MP4** / **Download WebM** button alongside an inline **Cancel** button that aborts encoding cleanly and closes encoders in `finally`.

---

## 7. Mandatory Reliability Checklist

Before finishing any studio file, verify every item:
- [ ] **Zero Popups / Overlays:** No `alert()`, `confirm()`, `prompt()`, toast popups, or full-screen blocking progress modals—all progress renders inline inside the clicked button.
- [ ] **Instant Frame 1 Boot:** `renderCompositeFrame(0)` runs synchronously on `DOMContentLoaded` with inline CSS and guarded external scripts.
- [ ] **Resilient Audio Startup:** `await audioCtx.resume()` runs inside `startPlayback()` on user tap, with wall-clock fallback when no VO buffer is loaded yet.
- [ ] **Zero-Drift Sync Suite:** Includes `0.00s` default pause padding, `±0.75s` local RMS valley segmentation, interactive waveform with draggable `B2–Bn` markers, `Tap-to-Sync`, `±0.20s` shift buttons, and `Anchor Midpoint (B8)`.