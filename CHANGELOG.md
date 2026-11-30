# Changelog

## Unreleased

- Fixed watched calendar meetings missing a conflict when a local focus block has the same ID.

- Made the local desktop pet the default launcher; the legacy clock has a separate launcher and preserved branch.
- Added an optional one-to-four-zone clock, local personalities, and bounded opt-in note persistence.

- Updated the README with the maintainer-provided Jeremias illustration.



- Added an optional, explicitly refreshed read-only Google Calendar snapshot for Today.
- Added an offline Activity window, durable meeting conflict checks, and separate pause and cancellation states.

- Added the offline meeting brief contract and scoped-source fixtures; no provider or calendar write is enabled.


- Added an offline qualification harness for a future optional OpenClaw meeting-brief pilot. No Gateway access or credentials are enabled.


- Added an offline Today panel for searchable notes, meetings and focus blocks.

- Added a repeatable Windows benchmark for first render, idle CPU and memory.

- Added an isolated Windows review launcher and a local mascot greeting that respects the Windows animation setting.
- Extracted the clock and Time Travel calculations for regression coverage. The inactivity countdown uses elapsed time.

- Imported the Time Travel desktop widget, including local sprite assets and experimental native pet docking.
- Translated UI and documentation to English; added ICO to opt-in startup shortcut.
- Added contribution, agent, architecture, security and test guidance, and Windows validation workflow.
- Windows runtime validation remains pending.
