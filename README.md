# VYBE

A premium, dark-mode media discovery and playback app for iPhone, built on the open-source Nuvio Mobile project.

> **Brand:** VYBE  
> **Repository:** GROYN  
> **Status:** Project setup / source import pending

## Design direction

VYBE uses a premium black-and-purple visual identity:

- Near-black app backgrounds: `#09070F`
- Elevated surfaces: `#191323`
- Primary violet: `#7938E8`
- Soft lavender highlight: `#B58AFF`
- High-contrast white typography with muted lavender secondary text
- Cinematic artwork, restrained gradients, subtle violet glow, and minimal navigation

See [BRANDING.md](./BRANDING.md) for the initial design tokens.

## Product direction

- Discover movies and TV shows.
- Search and browse a media catalogue.
- Play media from sources the user is authorised to access.
- Support profiles, watchlists, viewing history, continue watching, subtitles, and playback controls.
- Preserve the underlying Nuvio media functionality where appropriate.

VYBE does not aim to bypass commercial streaming services' access controls or playback restrictions.

## Foundation and licensing

This project is intended to be based on [Nuvio Mobile](https://github.com/NuvioMedia/NuvioMobile), which is licensed under **GNU GPL-3.0**.

When the Nuvio source is imported, retain its copyright notices and licence files, identify VYBE modifications, and make the complete corresponding source available under GPL-3.0 when distributing covered builds. This repository's source import and licence audit are still pending; do not treat this setup commit as a complete app implementation.

## Development status

This is the initial VYBE project scaffold. The upstream Nuvio Mobile source has not yet been copied into this repository, and no iOS build has been produced yet.

The upstream project uses Kotlin Multiplatform and Compose Multiplatform. iOS builds require macOS and Xcode.

## Next milestones

1. Import the Nuvio Mobile source into this separate repository while preserving its GPL-3.0 notices and history/attribution as practical.
2. Audit the app structure and identify the branding, navigation, theme, and asset entry points.
3. Apply VYBE's black-and-purple theme and replace Nuvio-facing branding.
4. Build and test the iOS app in Xcode.
