# Hush

> Open-source RFID-activated audio devices for children.

Hush is a fully open alternative to commercial RFID audio players like Toniebox and Yoto. A child taps a card on the device and it plays the linked audio: a song, a story, a lullaby. Everything — from the firmware to the dashboard, mobile app and API spec — is open source.

We build Hush because kids deserve audio devices that families can fix, extend, audit and own. No vendor lock-in. No DRM. No surveillance.

🌐 <https://open-hush.com> · 📚 <https://docs.open-hush.com>

---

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

## Contributing

We welcome contributions of all sizes. Start with [`CONTRIBUTING.md`](https://github.com/open-hush/.github/blob/main/CONTRIBUTING.md) and pick an issue tagged `good first issue` in any repo.

- **Conventional Commits** for commit messages.
- **English** in code, comments and PR descriptions.
- **MIT** license everywhere.

---

## License

All Hush repositories are released under the [MIT License](https://opensource.org/licenses/MIT).
