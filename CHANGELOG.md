# Changelog

All notable changes to this project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.2.0] - 2026-12-02

All skills were revised with [procedural-skill-creator](https://github.com/LeszekKantorek/agent-skills): shorter instructions, a description that names the requests to use another skill for, an Inputs section, a "Done when" line for every step, and a Report section.

### Added

- Claude Code marketplace file (`.claude-plugin/marketplace.json`) and install instructions in the README.
- **context-preserve:** analysis-only mode that proposes changes without editing.
- **context-preserve:** splits large supplied material across parallel subagents.
- **context-review-sessions:** one subagent per session writes an episode extract with copied fragments and file:line references; secrets are redacted.
- **context-review-sessions:** extracts are reviewed before grouping.
- **context-maintain:** a scan of documents and git history finds suspects before reading: broken references, code changed after its documentation, missing names, shared topics, and age.
- **context-map:** large collections are analyzed by area in parallel subagents.
- **context-compile:** writing rules for the produced skill, and parallel compilation of several procedures.

### Changed

- **context-review-sessions:** the lead never reads whole transcripts and explicitly hands grouped issues to context-preserve.
- **context-map**, **context-maintain**, **context-diagnose**, **context-compile:** checks run in a fresh subagent; the lead keeps the expected results.
- **context-diagnose:** cause and correction tables merged; Step 4 is a decision tree.
- **context-compile:** execution checks avoid irreversible effects, and generated skills keep one editing location.
- All skills now carry version 1.2.0.

### Fixed

- **context-map:** malformed code fences in the example tables.
- **context-search:** user-facing text at the top of the skill replaced with an Inputs section.

## [1.1.0] and earlier

See the git history.
