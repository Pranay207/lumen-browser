# Library regression preview

Run the normal Vite dev server from `ui/` and open
`/tests/fixtures/library.html`. The fixture renders production Settings and
library components with the existing MockBridge and visible test controls.

Use populated, empty and long-title datasets; theme/text/motion controls; and
normal page navigation, search, filters and dialogs. The footer records actual
commands dispatched through the bridge. It does not emulate native completion.
All data is disposable and no personal browser profile is used.

The fixture is not imported by the production entry point. MockBridge accepts an
optional cloned initial state solely to make these scenarios repeatable; its
default dataset and the installed app's bridge protocol are unchanged.

Native GTK window behavior, file opening/folder dialogs, WebKit website-data
clearing and persistence require a native Linux run. The preview exercises the
React presentation and command dispatch, without claiming those native outcomes.
