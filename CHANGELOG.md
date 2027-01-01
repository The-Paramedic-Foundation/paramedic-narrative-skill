# Changelog

Notable changes to Paramedic-Narrative, newest first. Each version links to its full release notes, including upgrade steps. Dates are Mountain Time.

## [3.1.0] - 2026-12-31

Changes drafting behavior. No clinical threshold, criterion, or scoring instrument changed.

### Changed
- The full draft now comes first, followed by one short list of blanks.
- The provider's latest statement governs, then earlier statements, then ePCR screenshots. A differing ePCR field is listed once as a notice, and the assistant no longer asks the provider to justify or reconsider clinical decisions.
- Screenshots plus a brief dictation is the main documented workflow. Screenshots are no longer read back, so check values in the draft.
- An abnormal vital sign the provider has not addressed is mentioned once as an optional item instead of being tagged [VERIFY].
- Router conditions for six topic files were narrowed; an ordinary transported call in the default format is meant to use `WHEN-DRAFTING.md` alone.
- The retrospective handoff example is now off by default: it appears on request, or where the agency configuration sets it ON.

### Fixed
- Skill description shortened to fit Claude's 1,024-character limit for organization skills (from 3.0.1, which was not released separately).

## [3.0.0] - 2026-08-15

**Breaking change to the file layout.** No clinical content changed.

### Changed
- One always-loaded block, identical on every platform, plus seventeen `WHEN-*.md` topic files in `paramedic-narrative/references/`.
- `system-prompt.md`, `chatgpt-instructions.md`, `claude-project-instructions.md`, and `SKILL.md` are generated from `src/` by `build.py`, and a verifier gates the build.

### Removed
- `documentation-standards-primer.md` and `narrative-formats.md`. Their content was deduplicated into the topic files. Remove old copies when upgrading.

## [2.1.1] - 2026-08-14

No change to clinical content, thresholds, or standards.

### Fixed
- Restored safety-critical text that paraphrasing had dropped from platform files, including forensic triggers, the standing disclaimer, the camera-metadata PHI rule, controlled substance audit elements, and the neonate temperature threshold. The neonate omission was reported by @kaju-skribh (#2, #3).

## [2.1.0] - 2026-08-14

Install 2.1.1 or later rather than this version; see the fixes under 2.1.1.

### Added
- Attribution and Data-Integrity Boundary: care by another agency, care before the crew arrived, and interventions prepared but not performed are carried in the narrative.
- Agency configuration Section 4A, Structured-Field Scope and Attribution Boundary.
- `claude-project-instructions.md`.

### Changed
- A structured entry must be confirmed to exist before the narrative references it.

## [2.0.1] - 2026-07-23

### Added
- Incident and patient workspace isolation.

### Fixed
- Cut-off footer on the mobile reference card image.

## [2.0.0] - 2026-07-23

### Added
- Dictation references in wallet-card and phone-image sizes.
- A grouped check of open items before a full after-the-fact narrative.

### Changed
- Agency configuration Section 2 is now Chief Paramedic Endorsement.
- Consistent rule for photographs: redact identifiers before taking the photo.

### Fixed
- Clinical reference corrections to the adult respiratory rate range, HEART and CURB-65, PERC, stroke scales, and ACS Field Triage.

## [1.5.0] - 2026-07-23

### Added
- Prearrival notification note on request, with matching agency configuration settings.

## [1.4.0] - 2026-07-23

### Added
- IMIST-AMBO handoff prep during transport and a retrospective handoff training example.

## [1.3.0] - 2026-07-23

### Added
- Fourteen narrative formats.
- Photo plus dictation intake.
- Documentation across sessions and delayed recall support.
- A 12-point dictation skeleton with a printable pocket card.

## [1.2.0] - 2026-05-22

### Added
- Microsoft Copilot support.
- Mobile setup instructions for iOS and Android.

## [1.1.0] - 2026-05-22

### Added
- `chatgpt-instructions.md` for a two-file ChatGPT setup.

## [1.0.0] - 2026-05-21

Initial public release.

[3.1.0]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v3.1.0
[3.0.0]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v3.0.0
[2.1.1]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v2.1.1
[2.1.0]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v2.1.0
[2.0.1]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v2.0.1
[2.0.0]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v2.0.0
[1.5.0]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v1.5.0
[1.4.0]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v1.4.0
[1.3.0]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v1.3.0
[1.2.0]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v1.2.0
[1.1.0]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v1.1.0
[1.0.0]: https://github.com/The-Paramedic-Foundation/paramedic-narrative-skill/releases/tag/v1.0.0
