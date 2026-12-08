# Global Media Offload Rule (Anti-Bandwidth-Snowball)

To prevent binary media (images, videos, audio, visual PDFs) from accumulating in long-running main conversations and being repeatedly re-uploaded on every subsequent API turn:

1. **Keep the Main Conversation Text-Only**
   - In the main conversation, **NEVER** call `read_file` directly on images (`.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.bmp`), videos (`.mp4`, `.mov`, `.webm`, `.mkv`), audio (`.mp3`, `.wav`, `.m4a`, `.ogg`), or image-heavy PDFs during multi-step tasks.
   - Only read a single small image directly in the main conversation if it is a trivial one-shot lookup with no multi-turn follow-up expected.

2. **Always Delegate Multimedia I/O to `media-worker`**
   - For ANY task involving reading, visually inspecting, comparing, generating, editing, or QA-checking images, videos, audio, or visual PDFs, delegate to a **short-lived subagent** via `invoke_subagent`:
     - Prefer `TypeName: "media-worker"` (provided by the `media-offload` plugin). If `media-worker` is not listed in available subagents for the current runtime, fall back to `TypeName: "self"` with the same short-lived isolation brief.
     - Spawn **one fresh subagent per asset or small batch (at most 3 items)** rather than reusing one long-lived subagent across many assets.
     - Instruct the subagent to copy accepted outputs to their target workspace paths and return **only a compact plain-text verdict** (paths, specs, and visual/audio check results).

3. **Prefer Metadata + 480px Keyframe Sampling for Videos**
   - When inspecting generated or local videos, instruct `media-worker` to check metadata and streams with `ffprobe` and sample 3–5 compact `480px` JPEG keyframes via `ffmpeg` rather than loading full multi-megabyte video files into context, unless audio content listening is explicitly requested.

4. **User Visual Review Uses Local Paths**
   - Present generated media to the user via clickable `file:///` links or local HTML preview sheets (`contact-sheet.html`) so the user inspects full-resolution assets locally with zero upload traffic.
