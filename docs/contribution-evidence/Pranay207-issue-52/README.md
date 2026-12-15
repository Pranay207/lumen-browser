# Settings and browser library refresh: issue #52

Implementation: `b8e2c299ace3938cb1f7beb3ab7ec1c1bd543ad7` on `ui/issue-52-library-refresh`.
Baseline: `6753727e6a7df65fb938524e3c8a30f0d1cdd7a8`. This branch contains supporting evidence;
the upstream code PR has no media binaries.

## Genuine demonstration

`demo.mp4` is a silent 93-second screencast of actual production React components
using the repository's seeded MockBridge. The first 12 seconds show the baseline;
the remainder shows shared navigation/search, an optional settings preview,
Light/Dark themes, browsing-data and history confirmations, download filters,
bookmark list/removal review, 600px privacy search and 360px settings navigation.
Visible fixture controls identify the test data and actual bridge commands.

This is **not a native Linux/GTK runtime recording**. Native file/folder actions,
WebKit website-data clearing, permission effects and persistence remain unverified.
Docker Desktop's Linux engine returned HTTP 500 on this Windows host. Cargo is
not available on this host.
No sandbox, permission check or workflow policy was disabled.

The two real capture clips are joined in order. Original timing is retained on
the remaining footage, with a one-second hold at each clip's end. Four incomplete
viewport-resize repaint frames (and their 0.237 seconds) are cut. Narrow captures
are letterboxed without stretching to a 1280×800 playback canvas. No synthetic UI
frames or screenshot slideshow is used. All 82 original source frames were
reviewed for private data; `recording.json` lists their hashes, source timestamps
and the four exclusions. Its MP4 hash verifies the published artifact.

## Screenshots

The five `before-*.jpg` images show baseline production presentation with the
same disposable populated fixture. Their matching `after-*.jpg` images show the
submitted presentation. `after-light-settings.jpg` covers Light; the 360px images
cover long titles, large text and reduced motion; `after-600-privacy.jpg` covers a
tiled Light view. Empty bookmarks and a narrow clearing confirmation are also
included. Screenshots support the video and do not replace it.

## Actual validation

- `install.log`: Bun 1.4.5 frozen-lockfile install passed, no changes.
- `test.log`: 19 tests passed, 0 failed, 97 assertions; eight new regressions.
- `build.log`: TypeScript checking and Vite production build passed.
- `diff.log`: `git diff --check -- ui` passed.
- Repository PR-description validator: 15 tests passed.
- `browser-validation.json`: all five pages at 1280px and at 360/600px with long
  data, large text and reduced motion; no horizontal overflow. System responds
  to both colour-scheme media queries. Import errors preserve bookmarks; a
  valid import is included in a four-item JSON export. Keyboard search, safe
  initial dialog focus, focus trapping/restoration, settings search navigation,
  and the actual separate history/browsing-data commands were checked. No
  console errors/warnings were captured. Temporary viewport/media overrides
  were reset. The final shortcut guard was checked after recording.

Rust formatting/tests/release build and native Linux smoke checks were not run.
There is no quantitative CPU, memory, startup or native responsiveness claim.
No Rust, bridge-schema, stored-format, dependency, lockfile or security-boundary
changes are included. Local success does not establish GitHub Actions success.

## Reproduce

From `ui/`, with Bun 1.4.5:

```sh
bun install --frozen-lockfile
bun test tests
bun run build
bun run dev --host 127.0.0.1
```

Open `/tests/fixtures/library.html` and use the visible dataset/theme/text/motion
controls, normal page navigation, search, filters and dialogs. The fixture is
development-only and is not imported by the production entry point. Its README
describes the native limitations. Local user-directory names are removed from
the command logs; all browser data is disposable seeded data.
