<p align="center">
  <img src="../assets/logo.svg" alt="OpenHush" width="180">
</p>

<h1 align="center">OpenHush</h1>

<p align="center"><em>Hush the room. Listen to the whispers.</em></p>

<p align="center">
  <img src="https://img.shields.io/badge/status-early%20alpha-c2410c" alt="Status: early alpha">
  <img src="https://img.shields.io/badge/license-MIT-1d4ed8" alt="License: MIT">
</p>

---

OpenHush is an open-source storyteller intended for home and family use. A
small device — **Hush** — plays audio when a tagged card — a **Whisper** —
is placed on top of it. No screen, no third-party tracking, no vendor
lock-in.

It belongs to the family of card-and-figurine audio players, but everything
here is open: the firmware, the card format, and the companion tooling.

## Why

- **Privacy by design.** No accounts on third-party services, no telemetry
  phoned home, and the backend is self-hostable. Your audio never has to
  leave a server you control.
- **Open everything.** Firmware, the Whispers specification, and the
  companion tooling are released under a permissive open-source license
  (MIT).
- **Made to last.** Repairable, hackable, no vendor lock-in. The Whisper
  format is designed with backward compatibility in mind so the cards you
  make today keep working as the project evolves.
- **Responsible by default.** OpenHush is intended for home use by families.
  Until the device passes the certifications required for a consumer toy
  (CE EN 71 / EN 62115, FCC, etc.) it should be treated as a developer kit,
  not a certified children's product. We do, however, pay attention to
  content suitability, cultural representation, and accessibility from day
  one.

## Status

Early alpha. Expect breaking changes across firmware, hardware revisions,
and the Whisper format until v1.0. If you build on top of OpenHush today,
expect to keep up.

## Hardware

The current target is the **Seeed Studio XIAO ESP32-S3** (8 MB PSRAM),
paired with a MAX98357A I2S amplifier, an MFRC522 RFID reader for the
Whisper cards, a microSD slot for local audio, a rotary encoder + two
tactile buttons, an RGB status LED and a 3.7 V Li-Po battery charged over
USB-C. The canonical pin map and bill of materials live in
[`hush-device`](https://github.com/open-hush/hush-device).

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
🎙️  Propose a story — open a story request in any repo using the
    "Story request" issue template defined here in `.github`.
🐛  Found a bug — open an issue in the repository it belongs to.
🔒  Found a vulnerability — see [SECURITY.md](../SECURITY.md).

Before sending your first patch, please read [CONTRIBUTING.md](../CONTRIBUTING.md)
and the [Code of Conduct](../CODE_OF_CONDUCT.md).
