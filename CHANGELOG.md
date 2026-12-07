# Changelog

All notable changes to this project are recorded here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-02

First release as a folder. Before this, the whole tool was one HTML file.

### Added
- `vendor/` folder with local copies of GSAP 3.12.5 and the Inter and IBM Plex Mono fonts, so the tool works fully offline and cannot be broken by a CDN change.
- `css/fonts.css` with `@font-face` rules for the bundled fonts.
- Documentation: `README.md`, `docs/USER_GUIDE.md`, `docs/LEARNING_GUIDE.md`, `docs/ARCHITECTURE.md`, `docs/VENDORED_LIBRARIES.md`.

### Changed
- Moved all styling out of `index.html` into `css/styles.css`. Rules are unchanged.
- Removed the Google Fonts and cdnjs links from `index.html`; it now loads everything from `vendor/`.
- The JavaScript is still inline at the bottom of `index.html`, unchanged apart from the fix below.

### Fixed
- Example E ("Unsafe Request & Rollback") was wrong. In the original data, P0's request of `[0, 2, 0]` was actually safe (a safe sequence such as `<P3, P1, P2, P0, P4>` still exists after granting it), so the example showed an approval while being described as a rejection, and test 5 failed. Example E now starts from the textbook state after P1 has been granted `[1, 0, 2]` (P1 allocation `[3, 0, 2]`, Available `[2, 3, 0]`). There, granting `[0, 2, 0]` leaves Available `[2, 1, 0]` and no process can finish, so the request is rejected and rolled back. The description and test 5 were updated to match. All 9 built-in tests now pass.
