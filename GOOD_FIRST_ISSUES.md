# Seeded good-first-issues for reel-reframe

These are real, small, scoped issues to file on GitHub once the repo
exists. File them one at a time (not all at once), label each
`good first issue`, and keep each one finishable in a single PR.
Do not file fake issues — each of these is a genuine gap in the
package as shipped in v0.1.0.

1. **Configurable sticky time and sample rate** — `reframe_clip`
   hardcodes `sticky_seconds=1.0` (via `smooth_track`) and
   `sample_fps=2` (via `detect_faces`). Add `sticky_seconds` and
   `sample_fps` parameters to `reframe_clip` plus `--sticky-seconds`
   and `--sample-fps` CLI flags, with tests.
   Labels: `good first issue`, `enhancement`.
2. **Keep-audio option** — the output is always video-only (`-an`).
   Add a `keep_audio=True` parameter (and `--keep-audio` CLI flag)
   that drops `-an` and maps the source audio, with a test on a
   test video that has an audio track.
   Labels: `good first issue`, `enhancement`.
3. **Validate start/end in `reframe_clip`** — the CLI checks that
   `--end` is greater than `--start`, but the library function does
   not: `reframe_clip(v, 10, 5, out)` hands ffmpeg a negative
   duration and fails with a confusing ffmpeg error. Raise a clear
   `ValueError` in `reframe_clip` instead, with a test.
   Labels: `good first issue`, `bug`.
4. **Sticky "near" distance should scale with frame width** —
   `smooth_track` treats a face as "near" the chosen subject if its
   centre is within 400 pixels, whatever the source resolution. On
   a 4K source that is far too tight, on a 480p source far too
   loose. Scale the threshold to the frame width (pass it in or
   derive it from the samples), with tests.
   Labels: `good first issue`, `bug`.
5. **Verify the YuNet model download** — `ensure_model` downloads
   the ONNX file and trusts it. Add a SHA-256 check against the
   known hash of `face_detection_yunet_2023mar.onnx` (re-download
   on mismatch), with a test that a tampered file is rejected.
   Labels: `good first issue`, `enhancement`.
6. **Split mode should say when it is ignored for vertical sources**
   — when the source is already vertical, the blurred-background pad
   runs and `split` is silently dropped. Set `fallback` to say so
   when `mode="split"` on a vertical source, with a test.
   Labels: `good first issue`, `bug`.
7. **Configurable output size** — the output is always 1080x1920.
   Add an `output_size` parameter (default `(1080, 1920)`) and a
   `--size 720x1280` CLI flag, threading it through the scale
   filters (including the split halves and the blurred pad), with
   tests.
   Labels: `good first issue`, `enhancement`.
8. **Face-detection test with a fake cv2** — the test suite never
   exercises `detect_faces` because CI has no OpenCV. Add a test
   that monkeypatches a fake `cv2` module into `sys.modules`
   (fake `FaceDetectorYN` returning canned boxes, fake
   `VideoCapture` returning a blank frame) and checks the returned
   face coordinates are scaled to source pixels.
   Labels: `good first issue`, `tests`.
