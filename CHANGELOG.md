# Changelog

All notable changes to this project are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows [SemVer](https://semver.org/).

## [0.7.0] - 2026-12-12

### Changed

- Investigate now starts from the rawest material available (source code, raw logs, primary data, the spec itself) rather than the digest handed over, and tries to reproduce a belief the user states from that material before building on it.
- Stress-test now names what, other than the agent or the user, would show the conclusion right — a reproduction, a test, held-out data — and runs it when it can. Once the known is reproduced, it looks for the signal nobody asked about and shows it holds on material it was not derived from.
- The `Chain-of-thought` hallucination-prevention technique is replaced by `Give the basis`: with each conclusion, state the evidence it rests on and the assumption that would overturn it.

## [0.6.0] - 2026-08-14

### Fixed

- Removed the unconditional closing `See REFERENCE.md` pointer, which contradicted the conditional load rule above it ("Do NOT load for single-source/conversational research") and pulled the reference into every run.
- The two `## NEVER` sections had identical headings, leaving it ambiguous which mode each governed. The second is now `## NEVER (multi-source mode)`, pairing with the single-source block.

## [0.5.0] - 2026-07-10

### Added

- Initial release: delve skill.

[0.7.0]: https://github.com/robcsaszar/delve/releases/tag/v0.7.0
[0.6.0]: https://github.com/robcsaszar/delve/releases/tag/v0.6.0
[0.5.0]: https://github.com/robcsaszar/delve/releases/tag/v0.5.0
