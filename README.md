# 📡 NearTrace

> *Professional BLE & Wi-Fi scanner. See every radio around you.*

NearTrace is a privacy-respecting network discovery tool — scan, identify,
and track nearby BLE and Wi-Fi devices. This is the **free, open-source
tier** — what ships on every app store and what anyone can build from source.

For paid tiers see:
- 📡 **NearTrace Pro** — advanced filters, AR locate, attack-surface scoring,
  history export. Closed-source modules consumed by these apps at build time.
- 🦇 **NearTrace NSFAS** — monitor mode, packet injection, pcap export,
  deauth detection. License-gated sideload distribution. Read more about
  the lane at [docs.neartrace.app/nosferato](https://docs.neartrace.app/nosferato).
- 🦇 **NosferatOS** — the Pi Zero 2 W companion rig that runs the wireless
  layer phone OSes can't reach. Source: https://github.com/code-hartle-tech/nosferatos

## This repo

A **monorepo** for the Play-safe NearTrace builds across every platform.

```
.
├── apps/
│   ├── android/          # Play Store / Galaxy Store / Amazon
│   ├── ios/              # App Store
│   ├── macos/            # Mac App Store + notarized direct
│   ├── windows/          # Microsoft Store + Winget
│   ├── linux/            # Snap, Flatpak, distro repos, AppImage
│   └── web/              # PWA at neartrace.app
└── packages/
    ├── proto/            # Wire format (shared across platforms)
    ├── fingerprints/     # OUI database, device taxonomy
    ├── threat-rules/     # Stalker patterns, attack-surface heuristics
    └── design-tokens/    # Brand colors, typography, spacing
```

CI uses path filters — each `apps/*/` runs its own build matrix.
Per-platform release cadences via tag prefixes (e.g. `android-v1.2.3`,
`ios-v1.0.0`).

## Current state — May 2026

The Android app currently lives at [`code-hartle-tech/neartrace-android-mvp`](https://github.com/code-hartle-tech/neartrace-android-mvp).
Migration to `apps/android/` in this repo is queued behind the
[monetization decisions](https://github.com/code-hartle-tech/neartrace-android-mvp/issues?q=label%3A%22%F0%9F%92%B0+monetization%22)
on the [NearTrace Quest Board](https://github.com/orgs/code-hartle-tech/projects/1).

Other platforms (`ios`, `macos`, `windows`, `linux`, `web`) are forward-compat
placeholders. `.keep` files mark them as planned but unbuilt.

## Etymology

**Near** + **Trace** — see what's near, leave a trace of what you find.

The brand:
- 🟢 NearTrace (Play-safe) — cyan/teal cyberpunk-clean
- 🦇 Nosferato (NSFAS) — vampire-rat-NOS-racing motif (different identity entirely)

See `packages/design-tokens/` once populated.

## License

[AGPL-3.0](./LICENSE). Forks and derivatives must remain open. Pro / NSFAS
features in the closed modules are not affected.

## Project

**Quest board:** https://github.com/orgs/code-hartle-tech/projects/1
**Brand parent:** https://hartle.tech
