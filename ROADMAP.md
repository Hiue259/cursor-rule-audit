# Contributor roadmap

These are actionable feature ideas, not claims about existing user reports.

- **Good first issue: per-code finding summary.** Add an opt-in text footer listing each warning/error code and count, sorted by code. Retain the existing default output and JSON schema. Acceptance: duplicate warnings aggregate correctly; zero findings print no footer; CLI test covers opt-in behavior.
- **Good first issue: improve glob help.** Document ten supported/unsupported pattern examples and add parameterized unittest cases for every documented example. Keep semantics unchanged.
- **Help wanted: Git ignore awareness.** Design an optional explicit Git-derived inventory mode confined to the selected workspace, using path names only and handling unusual filenames safely. Acceptance: fixtures for ignored/generated files, nested ignore files, no Git installed, and non-Git workspaces; no implicit shell execution; existing scan mode unchanged. Discuss the approach before implementation.
