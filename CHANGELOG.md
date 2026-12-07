# Changelog — reel-reframe

All notable changes to this project are documented here. Dates are in
UTC as recorded in the commit history on `main`.

## [0.1.0] — 2026-12-07

First release.

### Added

- Reframe a 16:9 (or any) video to 1080x1920 vertical, with the crop
  following the speaker's face. Four modes: `track` (one face),
  `split` (two speakers side by side), `general` (centre crop, no
  face), `center` (static centre crop). Pure Python, no dependencies
  — ffmpeg does the cutting, and OpenCV is optional.
- CLI `reel-reframe`.
- Tests: `tests/test_reframe.py`.
- GitHub Actions CI workflow running the tests.
- Documentation: README, CONTRIBUTING, CODE_OF_CONDUCT,
  GOOD_FIRST_ISSUES, bug-report and feature-request issue templates,
  MIT LICENSE.
