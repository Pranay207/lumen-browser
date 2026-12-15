# Native Linux validation for Lumen PRs #54 and #57

This report records actual checks of the immutable contribution heads on December 15, 2026.
It supplements the existing frontend recordings and browser checks.

| Contribution | Tested application commit |
| --- | --- |
| [PR #54](https://github.com/opencodeiiita/lumen-browser/pull/54) | `998d3c5678f0b7cc2ca157b5e2b6eaaa105bd0a6` |
| [PR #57](https://github.com/opencodeiiita/lumen-browser/pull/57) | `b8e2c299ace3938cb1f7beb3ab7ec1c1bd543ad7` |

The workflow commit is separate from the tested application commit. Each job checks
out its recorded application hash with credentials persistence disabled. The
fork-only push workflow uses `contents: read`, pins its three actions by commit,
and leaves the application sandbox and upstream Actions policy unchanged. Its
final gate fails if any of the seven recorded command outcomes is unsuccessful.
The continued step conclusions in the Actions API can hide individual failures;
`outcomes.json` and the final gate retain those failures.

## Actual outcomes

### ubuntu-24.04: [workflow run](https://github.com/Pranay207/lumen-browser/actions/runs/49550678323)

Workflow source: `281198c993ff4abf365176281d1744169f41027d`. Overall conclusion: **failure**.

| Check | PR #54 | PR #57 |
| --- | --- | --- |
| Frozen UI install | success | success |
| UI tests | success | success |
| TypeScript / production UI build | success | success |
| Rust formatting | failure | failure |
| Locked Rust tests | success | success |
| Native release build | success | success |
| Existing live-state harness | failure | failure |

- PR #54: 16 UI tests / 77 assertions and 41 Rust tests passed. [Environment](49550678323/chrome-51/environment.log), [outcomes](49550678323/chrome-51/outcomes.json), [native build](49550678323/chrome-51/native-build.log), [live-state log](49550678323/chrome-51/live-state.log).
- PR #57: 19 UI tests / 97 assertions and 41 Rust tests passed. [Environment](49550678323/library-52/environment.log), [outcomes](49550678323/library-52/outcomes.json), [native build](49550678323/library-52/native-build.log), [live-state log](49550678323/library-52/live-state.log).

### ubuntu-22.04: [workflow run](https://github.com/Pranay207/lumen-browser/actions/runs/49552857683)

Workflow source: `1832a040f38ef892aaa542231987a56b406a2b4c`. Overall conclusion: **failure**.

| Check | PR #54 | PR #57 |
| --- | --- | --- |
| Frozen UI install | success | success |
| UI tests | success | success |
| TypeScript / production UI build | success | success |
| Rust formatting | failure | failure |
| Locked Rust tests | success | success |
| Native release build | success | success |
| Existing live-state harness | success | success |

- PR #54: 16 UI tests / 77 assertions and 41 Rust tests passed. [Environment](49552857683/chrome-51/environment.log), [outcomes](49552857683/chrome-51/outcomes.json), [native build](49552857683/chrome-51/native-build.log), [live-state log](49552857683/chrome-51/live-state.log).
- PR #57: 19 UI tests / 97 assertions and 41 Rust tests passed. [Environment](49552857683/library-52/environment.log), [outcomes](49552857683/library-52/outcomes.json), [native build](49552857683/library-52/native-build.log), [live-state log](49552857683/library-52/live-state.log).

## Failures and coverage limits

- Ubuntu 24.04's live-state launch failed with `bwrap: setting up uid map: Permission denied`, followed by a `dbus-proxy` launch error. This is a failed native smoke check; the successful native compilation does not establish GUI success.
- The Ubuntu 24.04 formatting check reported a layout difference in `src/address.rs:69`. The complete native `src` tree, `Cargo.toml`, `Cargo.lock`, and the affected address file are identical between the baseline and both UI contributions. No unrelated native reformat was added to the UI PRs. See the recorded formatting log for each attempt's exact result.
- The existing live-state harness, when successful, checks unsaved drafts and nonzero scroll positions across two local fixture tabs in the real GTK/WebKitGTK application. It does not exercise every changed Settings or chrome control.
- Both Ubuntu 22.04 live-state checks passed with the application sandbox retained. Their logs also contain missing accessibility-bus and temporary shader-cache warnings; those warnings are preserved, and this is not a clean-startup or screen-reader claim.
- Native file/folder dialogs, actual deletion and persistence effects, compositor window placement, pointer capture, device permissions, screen-reader software and a human desktop review remain unverified. Existing Chromium/MockBridge recordings retain their original scope.
- The upstream PR-description workflow still has its separately documented startup-policy failure. These fork-only checks do not resolve or approve that upstream policy.

## Commands

The exact workflow is available at the immutable workflow source linked by each run.
The principal commands were:

```sh
cd ui
bun install --frozen-lockfile
bun test tests
bun run build
cd ..
cargo fmt --all -- --check
xvfb-run -a dbus-run-session -- cargo test --locked
cargo build --release --locked
timeout 60s xvfb-run -a --server-args='-screen 0 1400x900x24' \
  dbus-run-session -- env LUMEN_ACCEPTANCE=live-state \
  ./target/release/lumen-browser --local-fixtures --react-native --private
```

`verification.json` preserves the tested commits, native input hashes, outcomes,
test counts, successful live-state values and SHA-256 hashes of the included logs.
These logs come from the actual public fork workflow artifacts. Dependency download
logs and binaries are omitted from this report; the Actions artifacts retain the
full original check output for their configured retention period.

Substantial AI assistance was used for the contributions, verification and this report.
