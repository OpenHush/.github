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

- [`hush-protocol`](https://github.com/open-hush/hush-protocol) — OpenAPI
  3.1 spec (source of truth for every API consumer) and the Whispers card
  format.
- [`hush-device`](https://github.com/open-hush/hush-device) — firmware
  (Rust `no_std`, embassy) for the XIAO ESP32-S3.
- [`hush-backend`](https://github.com/open-hush/hush-backend) — backend API
  (Rust + axum) and the management dashboard (Next.js + TypeScript).
- [`hush-app`](https://github.com/open-hush/hush-app) — mobile app
  (Expo / React Native + TypeScript).
- [`.github`](https://github.com/open-hush/.github) — org-wide metadata,
  issue / PR templates, and these policy documents.

If you're not sure where something belongs, open an issue in
[`.github`](https://github.com/open-hush/.github) and we'll help triage.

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

See [`hush-protocol`](https://github.com/open-hush/hush-protocol) for the
full Whispers content guidelines.

## Licensing of contributions

By submitting a contribution, you agree to license it under the
[MIT License](LICENSE), the same license under which every OpenHush
repository is published. This applies uniformly to code, documentation, and
any other material you contribute through a pull request.

Audio content distributed through the Whispers library is handled
separately: by submitting a story you also agree to release that audio
under **CC BY-SA 4.0**. The exact requirements are listed in the
"Story request" issue template.

## Security

Please don't report security issues in public. See [SECURITY.md](SECURITY.md).

## Contact

For anything that doesn't fit an issue, see [GOVERNANCE.md](GOVERNANCE.md)
or reach the maintainers privately at **maintainers@open-hush.com**.
