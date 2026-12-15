# Sidebar and toolbar unification: issue #51

Implementation: `998d3c5678f0b7cc2ca157b5e2b6eaaa105bd0a6` on `ui/issue-51-unified-chrome`.
Baseline: `6753727e6a7df65fb938524e3c8a30f0d1cdd7a8`.

`demo.mp4` is a genuine 74-second silent browser screencast of the submitted
React implementation using the repository's seeded MockBridge. It shows tab
selection, full-URL editing and Escape, collapsed rails on both sides, Light
and Dark themes, native React chrome components, density/text/reduced-motion
preferences, and 360/600px layouts. Original screencast timestamps are retained;
narrow captures are letterboxed to 1280x720. No generated UI frames are used.
The visible test controls identify the preview and its seeded data.

This is **not a native Linux/GTK runtime recording**. Native window placement,
pointer capture, toolbar auto-hide timers and WebKitGTK rendering remain
unverified. Docker Desktop's Linux engine returned HTTP 500 on this Windows
host. No application sandbox or repository policy was disabled.

## Evidence

- `before-wide.jpg`, `before-rail.jpg`, `before-narrow.jpg`: original application.
- `after-wide.jpg`: shared chrome and non-colour active-tab indicator.
- `after-light-right.jpg`, `after-right-rail.jpg`: mirrored layout and light theme.
- `after-360.jpg`, `after-600.jpg`: controls remain reachable in narrow layouts.
- `after-native-components.jpg`: real SidebarChrome/ToolbarChrome rendering with
  an independently themed iframe; not a GTK host emulation.
- `browser-validation.json`: actual DOM measurements, URL selection, theme
  media-query checks and tab-count observations. Final geometry checks use the
  `final-` prefix; keyboard/theme/list checks were collected during development.
- `capture-timing.json`, `recording.json`: original screencast timing, source-frame
  hashes and exported MP4 hash. Each frame was privacy-reviewed before publication.
- `install.log`, `test.log`, `build.log`, `diff.log`: actual final command output.
  Local user-directory names are replaced with `<local-user>`.

## Reproduce

From `ui/`, use Bun 1.4.5:

```sh
bun install --frozen-lockfile
bun test tests
bun run build
bun run dev --host 127.0.0.1
```

Open `/tests/fixtures/chrome.html`. The fixture renders production components
with the existing MockBridge and is not imported by the production application.
See its README for test controls and native-runtime limitations.

Actual result: 16 tests passed, 0 failed, 77 assertions. TypeScript checking,
Vite production build and `git diff --check -- ui` passed. No new dependencies,
Rust changes, stored-format changes or security-boundary changes.

Rust formatting/tests/release build and native Linux smoke checks were not run.
No CPU, memory, startup or native animation performance measurement is claimed.
This evidence branch is separate from the upstream code PR.
