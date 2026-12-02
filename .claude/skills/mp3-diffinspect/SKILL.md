---
name: mp3-diffinspect
description: Maintain MP3 DiffInspect, the VB.NET .NET Framework 4.8.1 WinForms application for exact MP3 frame comparisons, selected ID3 metadata, embedded artwork, PropertyGrid highlighting and file inspection. Use for code review, bug fixes, tests, NAudio, TagLibSharp, DevCase adapter, resource ownership, UI, build, documentation and releases. Usar también para revisar, refactorizar y corregir regresiones de este repositorio.
---

# MP3 DiffInspect

Use for all work on this repository. Respond in Spanish; use English for code, comments, XML documentation, new UI text and commit proposals. Current explicit owner instructions take precedence; specific project contracts override general defaults.

## Required workflow

1. Read [coding standards](references/coding-standards.md) completely before editing code, tests or scripts. Read [repository and standards](references/repository-and-standards.md); confirm the actual supplied revision and project configuration.
2. Before domain changes, read [comparison semantics](references/comparison-semantics.md), [MP3 model and resource ownership](references/mp3-model-and-resources.md), and/or [UI and highlighting](references/ui-and-highlighting.md) as applicable. Review callers, existing tests and lifetime boundaries.
3. Read [lessons and regressions](references/lessons-and-regressions.md) before fixing bugs or refactoring. Historical proposals are evidence, not automatically current contracts.
4. Read [testing and verification](references/testing-and-verification.md) before choosing checks and [delivery and release](references/delivery-and-release.md) before packaging changes. Honor static-only requests; distinguish portable, Windows integration and visual results.
5. Keep changes scoped; never rewrite user media, weaken assertions, change dependencies or redesign unrelated controls without authorization. Automate repetitive work safely when useful.

## Invariants

- Comparison is read-only and exact for the supported compressed frames, selected metadata fields and serialized BMP cover representation; not acoustic fingerprinting, decoded PCM equivalence, whole-file equality or equality of every ID3 tag.
- Preserve the stream-property short-circuit, frame order/count/content equality, ordinal tag comparisons and the stable result summary/display-name order.
- Keep Mp3Comparer UI-independent and Mp3ComparisonResult immutable. Do not move business logic back into Form1 or use the hidden normalized filename as an audio identity criterion.
- Preserve independent top/bottom file selection, synchronized highlights, native PropertyGrid input, cover preview and deterministic ownership. Failures must not leave the UI disabled or destroy a valid previously loaded comparison.

## Definition of done

Check project registration, net481 compatibility, regression coverage, resource and error paths, encoding, native UI behavior where relevant, and actual test outcomes. Disclose skipped, blocked and unexecuted checks. Preserve unrelated work and provide the requested delivery with an English commit title/body for code changes. Do not claim a runtime or visual fix based only on static analysis.
