# Media Offload

A lightweight Antigravity plugin that prevents **upload bandwidth snowballing** and context bloat in long-running conversations by isolating binary media I/O (images, videos, audio, and visual PDFs) into short-lived subagents.

---

## Why Use Media Offload?

When the primary agent calls `read_file` directly on high-resolution images, videos, or scanned PDFs during a multi-step conversation, those binary payloads stay inside the conversation history and get re-sent on subsequent turns.

The cumulative upload traffic grows roughly linearly with the number of remaining turns:

```text
Cumulative Media Upload ≈ Σ (Asset_Size_i × Remaining_Turns_i)
```

For example, reading a single 8 MB PNG screenshot early in a 50-turn session can result in **400 MB of raw binary** (**~533 MB** after Base64 JSON encoding) re-uploaded before the session ends.

**Media Offload** eliminates this snowball effect while preserving full visual and audio QA accuracy.

---

## How It Works (3-Step Isolation Loop)

```text
Main Conversation (Text-Only)
  │
  │ 1. Delegates media task (≤ 3 assets/batch) via invoke_subagent
  ▼
Disposable `media-worker` Subagent (2–3 turns total)
  │ 2. Reads target images OR runs ffprobe + 480px ffmpeg keyframes
  │    Performs visual/audio QA & writes accepted outputs to disk
  │ 3. Returns compact plain-text verdict (PASS / NEEDS_RETRY / BLOCKED)
  ▼
Main Conversation (Receives ~1–2 KB text only; subagent context discarded)
  │
  └─► Presents local `file:///` links or `contact-sheet.html` for user review
```

### Bundled Components

| Component | Path | Role |
| --- | --- | --- |
| **Always-On Rule** | `rules/AGENTS.md` | Keeps multi-step main conversations text-only, enforces small-batch delegation (at most 3 items per subagent), recommends `ffprobe` + `480px` keyframe inspection for videos, and routes user visual review to local `file:///` links or `contact-sheet.html`. |
| **Isolated Subagent** | `agents/media-worker.md` | A short-lived multimedia specialist (`subagent: true`, `mainAgent: false`) that executes media reads, generation, and QA inside a disposable context and returns only a structured plain-text verdict (`Status`, `Output Path(s)`, `Specs`, `Visual / Audio Verdict`, `Next Action`). |

> **Trivial one-shot exception**: For a single small image lookup with no multi-turn follow-up expected, the rule allows direct reading to avoid unnecessary subagent overhead.

---

## Bandwidth Savings: Example Benchmarks

### Case 1 — Long-Running Multi-Page UI Design & Visual QA (77-Turn Session)

In a 77-turn UI design and visual QA session, the agent inspected **15 high-resolution PNG captures** (2.31 MB – 8.74 MB each, **83.95 MB** total across 6 QA checkpoints):

| Checkpoint | Assets Inspected | Batch Size (Raw) | Main Turns Left | Without Plugin (Raw / Base64) | With `media-offload` (2 Subagent Turns) |
| --- | --- | --- | --- | --- | --- |
| 1. Style & Palette Reference | 3 PNG references | 9.53 MB | 51 | 485.8 MB / 647.8 MB | 19.1 MB / 25.4 MB |
| 2. Primary View Captures | 3 desktop captures | 24.44 MB | 35 | 855.4 MB / 1,140.5 MB | 48.9 MB / 65.2 MB |
| 3. Interactive State Captures | 3 state captures | 21.16 MB | 35 | 740.7 MB / 987.6 MB | 42.3 MB / 56.4 MB |
| 4. Layout Composition Check | 2 captures | 17.43 MB | 30 | 522.9 MB / 697.2 MB | 34.9 MB / 46.5 MB |
| 5. First-Pass Visual QA | 2× 1080p renders | 5.70 MB | 17 | 96.8 MB / 129.1 MB | 11.4 MB / 15.2 MB |
| 6. Final Polish QA | 2× 1080p renders | 5.70 MB | 12 | 68.4 MB / 91.1 MB | 11.4 MB / 15.2 MB |
| **Total** | **15 PNG reads** | **83.95 MB** | — | **2,769.9 MB raw (~3.61 GB Base64)** | **167.9 MB raw (~223.9 MB Base64)** |

**Result:**
- **Upload traffic saved**: **~2.54 GB raw (~3.39 GB Base64 wire payload)** in a single session
- **Reduction**: **93.9% less traffic (16.5× smaller)**
- **Main conversation media reads**: **0** (all 6 subagents returned plain-text `PASS` / `NEEDS_RETRY` verdicts and ended in 3 turns)

### Case 2 — Video QA Workflow (15 MB MP4 in a 30-Turn Session)

Inspecting a 15 MB `.mp4` clip with 20 conversation turns remaining:

| Approach | What Gets Uploaded | Total Upload (Raw / Base64) |
| --- | --- | --- |
| **Without `media-offload`** | Full 15 MB `.mp4` stays in main chat for 20 turns | **300.0 MB raw (~400.0 MB Base64)** |
| **With `media-offload`** | `ffprobe` metadata (~2 KB text) + 4× `480px` JPEG keyframes (~160 KB) × 2 subagent turns | **0.32 MB raw (~0.43 MB Base64)** |

**Result**: **99.9% reduction (~937× smaller)** while still verifying resolution, frame rate, duration, audio tracks, and visual framing.

### Quick Savings Overview

| Typical Workflow | Without Plugin (Base64) | With `media-offload` (Base64) | Traffic Saved |
| --- | --- | --- | --- |
| Short 1-shot lookup (1× 0.5 MB image) | ~0.7 MB | ~0.7 MB (direct read allowed) | — |
| Medium 25-turn UI QA (6× 3 MB PNGs) | ~360 MB | ~48 MB | **~87%** |
| Long 77-turn UI design & QA (15 PNGs) | **~3.61 GB** | **~224 MB** | **93.9%** |
| 30-turn video QA (2× 15 MB MP4s) | **~800 MB** | **~0.85 MB** | **99.9%** |

> **Note**: Exact network wire savings depend on whether your client/provider re-transmits inline media per turn or uses remote file handles. Even when server-side prompt caching is active, offloading keeps visual tokens out of the main context window and avoids paying repeated visual context overhead on unrelated follow-up turns.

---

## Prerequisites

- **Images, audio, and PDFs**: Works out of the box with zero extra dependencies.
- **Low-bandwidth video inspection (optional)**: Install `ffmpeg` and `ffprobe` on your `PATH` so `media-worker` can inspect container metadata and extract compact `480px` JPEG keyframes instead of loading full video binaries.

---

## Installation

### From GitHub via Antigravity CLI

```bash
agy plugin install https://github.com/nels-ai-source/antigravity-plugin-media-offload
```

### From a Local Directory

```bash
agy plugin install ./antigravity-plugin-media-offload
```

---

## Usage & Example Prompts

Once enabled, the rule works **automatically** in the background — you do not need special commands for everyday multi-step tasks. You can also invoke `media-worker` explicitly:

- *"Use media-worker to visually inspect these images for style and layout consistency."*
- *"Use media-worker to check this video's metadata, audio tracks, and 480px keyframes."*
- *"Use media-worker to generate a cover image, verify quality, and save it to the project."*

---

## Managing This Plugin

Enable, disable, or uninstall anytime from **Customizations > Installed** in the Antigravity App, or from your terminal:

```bash
agy plugin enable media-offload
agy plugin disable media-offload
agy plugin uninstall media-offload
```
