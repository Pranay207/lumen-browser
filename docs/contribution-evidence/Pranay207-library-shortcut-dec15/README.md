# Library shortcut integration follow-up

Application commit: `20654f72fb2f5b2ba0ae77c1b2ad67784a16fe9b`. Previous contribution head: `b8e2c299ace3938cb1f7beb3ab7ec1c1bd543ad7`.

Opening Settings, pressing Ctrl+K and closing Settings used to reveal a command
palette queued by the browser's window-level shortcut. The page-only fixture
does not mount that listener. The correction claims the handled key at the
document before it reaches the browser shortcut. It keeps safe confirmation
focus and preserves the command palette shortcut in the browser itself.

`demo.mp4` is a genuine 43.9-second before/after recording of the complete
production BrowserShell with the repository MockBridge in Chromium. The first
clip shows the unwanted palette after closing Settings; the second shows the
correction and the working browser command-palette shortcut. This is frontend
integration evidence; native GTK is not recorded. `recording.json` retains the
original frame timestamps and SHA-256 hashes. The whole MP4 was decoded without
errors after export. Only committed disposable mock data is visible.

The original [93-second full Settings/library design walkthrough](https://raw.githubusercontent.com/Pranay207/lumen-browser/6511a92ce0a0d1a09597b27e0b5bac3b4c5ea803/docs/contribution-evidence/Pranay207-issue-52/demo.mp4)
and its [recording provenance](https://github.com/Pranay207/lumen-browser/blob/6511a92ce0a0d1a09597b27e0b5bac3b4c5ea803/docs/contribution-evidence/Pranay207-issue-52/README.md) remain available; the
presentation is unchanged by this narrowly scoped shortcut correction.

## Checks

- Bun UI suite: 19 passed, 0 failed, 97 assertions (observed command output).
- TypeScript and production UI build passed; the captured build log is included.
- Nine actual full-shell browser checks passed: search focus, no queued palette
  after page closure for all five pages, the normal browser palette shortcut,
  and safe confirmation focus/closure. See `browser-checks.json`.
- `git diff --check` passed. The follow-up touches only the page shortcut
  handler and its manual regression instructions, within the existing PR scope.

## Native checks and remaining limits

The [previous native Linux results](https://github.com/Pranay207/lumen-browser/blob/c306073a19f9ad7986796ec35b77d9f4372372e8/docs/contribution-evidence/Pranay207-native-dec15/README.md) apply to the previous
immutable contribution head: 41 Rust tests, the release build and the live-state
harness passed on Ubuntu 22.04; Rust formatting failed in unchanged baseline
code. `native-inputs.json` verifies that `src`, `Cargo.toml` and `Cargo.lock` are
identical in this follow-up. Those native checks were not repeated for this
JavaScript event-handling change. Physical desktop behavior, native dialogs,
permission effects and screen-reader software retain their stated limitations.
The upstream PR-validation workflow's startup-policy failure also remains.

Substantial AI assistance was used for implementation, verification and documentation.
