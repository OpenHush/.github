# Contributing to OpenHush

Thanks for your interest in OpenHush. The project is open at every layer —
firmware, hardware, the card format, and the docs — and contributions are
welcome at any of them.

## Before you start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md). Participation in any
  OpenHush space (issues, PRs, discussions) implies agreement.
- The project is in **early alpha**. Architecture, APIs, and the Whisper
  format are all subject to breaking changes.

## Picking where to contribute

Each repository has its own focus and (usually) its own `CONTRIBUTING.md`
with build instructions:

- [`hush-firmware`](https://github.com/OpenHush/hush-firmware) — device firmware
- [`hush-hardware`](https://github.com/OpenHush/hush-hardware) — schematics and PCB
- [`whispers-spec`](https://github.com/OpenHush/whispers-spec) — card format
- [`hush-companion`](https://github.com/OpenHush/hush-companion) — companion app
- [`docs`](https://github.com/OpenHush/docs) — project-wide docs

If you're not sure where something belongs, open an issue in
[`docs`](https://github.com/OpenHush/docs) and we'll help triage.

## Reporting issues

Please use the issue templates. The more of the following you can include,
the faster we can help:

- The repository and version (or commit) you're on.
- Steps to reproduce.
- What you expected, what happened.
- For hardware: which board and revision.
- For audio issues: source format, sample rate, codec.

## Pull requests

1. **Open an issue first** for non-trivial changes. It saves rework if the
   approach needs discussion.
2. **One PR, one concern.** Refactors and feature changes shouldn't share a
   PR.
3. **Conventional Commits** are preferred: `feat:`, `fix:`, `docs:`,
   `chore:`, `refactor:`, `test:`, `build:`, `ci:`.
4. **Sign off your commits** with `git commit -s`. We use the
   [Developer Certificate of Origin](https://developercertificate.org/).
5. **Update docs** in the same PR as the code change.
6. **Tests, where they exist,** must pass.

## Content contributions (Whispers)

Stories, music, and other audio content distributed through Whispers go
through additional review:

- **Suitability.** Content must be appropriate for the target age range
  declared on the card.
- **Representation.** We pay attention to cultural representation and avoid
  stereotypes.
- **Accessibility.** Provide transcripts and clear metadata.
- **Rights.** You must own the content or hold a license compatible with
  CC BY-SA 4.0 for everything you submit, including voices, music, and
  sound effects.

See `whispers-spec` for the full content guidelines.

## Licensing of contributions

By submitting a contribution, you agree to license it under the project's
license for that layer:

- Software contributions → Apache License 2.0
- Hardware contributions → CERN-OHL-S v2
- Documentation and content → CC BY-SA 4.0

## Security

Please don't report security issues in public. See [SECURITY.md](SECURITY.md).

## Contact

For anything that doesn't fit an issue, see [GOVERNANCE.md](GOVERNANCE.md)
or reach out at `TODO: add contact`.
