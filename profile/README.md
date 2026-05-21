<p align="center">
  <img src="../assets/logo.svg" alt="OpenHush" width="180">
</p>

<h1 align="center">OpenHush</h1>

<p align="center"><em>Hush the room. Listen to the whispers.</em></p>

<p align="center">
  <img src="https://img.shields.io/badge/status-early%20alpha-c2410c" alt="Status: early alpha">
  <img src="https://img.shields.io/badge/firmware-Apache%202.0-1d4ed8" alt="Firmware: Apache 2.0">
  <img src="https://img.shields.io/badge/hardware-CERN--OHL--S%20v2-c2820d" alt="Hardware: CERN-OHL-S v2">
  <img src="https://img.shields.io/badge/content-CC%20BY--SA%204.0-15803d" alt="Content: CC BY-SA 4.0">
</p>

---

OpenHush is an open-source storyteller for children. A small device — **Hush** —
plays audio stories when a tagged card — a **Whisper** — is placed on top of
it. No screen. No cloud. No tracking.

It draws inspiration from products like Toniebox and Toto, but everything
here is open: the hardware, the firmware, the card format, and the tooling.

## Why

- **Privacy by design.** No accounts, no telemetry, no cloud. What happens
  in the room stays in the room.
- **Open everything.** Hardware schematics, firmware, the Whispers
  specification, and the companion tooling are all under permissive open
  licenses.
- **Made to last.** Repairable, hackable, no vendor lock-in. Cards you make
  today should still work in ten years.
- **Responsible by default.** Children are the audience. We pay attention to
  content suitability, cultural representation, and accessibility.

## Status

Early alpha. Expect breaking changes across firmware, hardware revisions,
and the Whisper format until v1.0. If you build on top of OpenHush today,
expect to keep up.

## Hardware

The current target is the Raspberry Pi family — likely a Pi Zero 2 W class
board. ESP32 is on the table as a possible secondary target later. Neither
choice is final; see [`hush-hardware`](https://github.com/OpenHush/hush-hardware)
for the live state.

## Repositories

| Repo | What it is | Status |
|---|---|---|
| [`hush-protocol`](https://github.com/open-hush/hush-protocol) | OpenAPI 3.1 spec — source of truth for every API consumer | ![spec](https://img.shields.io/badge/spec-OpenAPI%203.1-blue) |
| [`hush-device`](https://github.com/open-hush/hush-device) | Firmware (Rust `no_std`, embassy) for the XIAO ESP32-S3 | ![device](https://img.shields.io/badge/firmware-Rust-orange) |
| [`hush-backend`](https://github.com/open-hush/hush-backend) | Backend API (Rust + axum) and dashboard (Next.js 15 + TS) | ![backend](https://img.shields.io/badge/backend-axum-blueviolet) |
| [`hush-app`](https://github.com/open-hush/hush-app) | Mobile app (Expo / React Native + TypeScript) | ![app](https://img.shields.io/badge/app-Expo-black) |
| [`.github`](https://github.com/open-hush/.github) | Org metadata (this repo) | — |

---

## Roadmap

1. **Spec** — `hush-protocol`: OpenAPI 3.1 frozen, validated in CI, docs on GitHub Pages.
2. **Hardware bring-up** — `hush-device`: LED + RFID + I2S audio + WiFi running.
3. **Backend skeleton** — `hush-backend`: device registration, audio upload, transcoding.
4. **Dashboard MVP** — `hush-backend/dashboard`: manage devices, audios, card assignments.
5. **Mobile app + pairing** — `hush-app`: BLE pairing (Improv-WiFi), card assignment.
6. **OTA + observability** — production hardening, multi-tenant.

Detailed phase plans live in each repo's `PLAN.md`.

---


## License

All Hush repositories are released under the [MIT License](https://opensource.org/licenses/MIT).

## Get involved

🛠️  Build something — pick an issue labelled `good first issue`.
📖  Improve the docs — typos and clarifications are always welcome.
🎙️  Propose a story — open a story request in `whispers-spec`.
🐛  Found a bug — open an issue in the repository it belongs to.
🔒  Found a vulnerability — see [SECURITY.md](../SECURITY.md).

Before sending your first patch, please read [CONTRIBUTING.md](../CONTRIBUTING.md)
and the [Code of Conduct](../CODE_OF_CONDUCT.md).
