# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

## 2026-12-29

### Added
- Delete button on each group in the sidebar: removes the whole group and its channels in one click (with a confirmation). Always visible (subtle, brighter on hover).

### Changed
- Big speed-up for large playlists: row clicks/edits use a single shared event handler, off-screen rows are skipped by the browser, hidden detail fields are only built when a row is expanded, and selecting channels no longer redraws the whole list (10,000 channels: group delete ~2.5s → ~1.7s in testing, selecting ~1.1s → ~0.3s).

### Fixed
- Large playlists no longer freeze the page: every redraw used to scan all channels once per row (quadratic). Loading a 40,000-channel list dropped from ~50s to ~9s in testing, and a 10,000-channel list redraws in ~2s.
- Group delete uses an in-page confirmation instead of the browser's native one, which browsers can silently block after the first use.

## 2026-09-28

### Added
- Initial publish of Playlist Bench — M3U Editor.
- Channel/group editing, drag-drop reordering, bulk find/replace, bulk group assignment, bulk stream URL http/https scheme fix, auto-clean names.
- GitHub-based logo matching with manual picks, hover-zoom preview, and a "needs review" filter.
- Multi-source XMLTV EPG matching with per-source fetch and combined now/next.
- Loading playlists from a local file, a URL, or an Xtream Codes portal.
- Integrated logo resizer (batch resize/pad/background/format, pull from playlist).
- Per-playlist settings memory (GitHub URL, Xtream credentials, load URL, resize defaults), stored per filename.
- Light/dark theme toggle.
- English/Portuguese language toggle.
- Built-in help modal.
- `index.html` redirect for GitHub Pages hosting.
