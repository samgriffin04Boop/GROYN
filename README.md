# VYBE

A premium, dark-mode media discovery and playback app for **iPhone and iPad**, built on the open-source Nuvio Mobile project.

> **Brand:** VYBE  
> **Repository:** GROYN  
> **Status:** Upstream source imported; VYBE visual rebrand in progress; iOS build not yet verified

## Design direction

VYBE uses a premium black-and-purple visual identity:

- Near-black app backgrounds: `#09070F`
- Elevated surfaces: `#191323`
- Primary violet: `#7938E8`
- Soft lavender highlight: `#B58AFF`
- High-contrast white typography with muted lavender secondary text
- Cinematic artwork, restrained gradients, subtle violet glow, and minimal navigation

See [BRANDING.md](./BRANDING.md) for the initial design tokens.

## Universal Apple app

VYBE is being developed as one universal iOS app for iPhone and iPad:

- The Xcode target includes both iPhone and iPad device families (`TARGETED_DEVICE_FAMILY = "1,2"`).
- The iOS navigation layer distinguishes iPhone from iPad and uses a tablet-specific floating tab-bar presentation on iPad.
- The same app codebase and feature set will be used across both device types.
- Layouts and playback controls must be checked on real iPhone and iPad screen sizes before release.

## Product direction

- Discover movies and TV shows.
- Search and browse a media catalogue.
- Play media from sources the user is authorised to access.
- Save compatible source downloads for offline viewing, where the source permits downloading.
- Import personal video files through the iOS/iPadOS Files picker and manage them in one Downloads library.
- Offer Data Saver, Standard, and High download choices when a source exposes matching downloadable versions; do not imply that VYBE can shrink a protected or single fixed-quality stream.
- Support profiles, watchlists, viewing history, continue watching, subtitles, and playback controls.
- Preserve the underlying Nuvio media functionality where appropriate.

VYBE does not aim to bypass commercial streaming services' access controls or playback restrictions.

## Foundation and licensing

This project is intended to be based on [Nuvio Mobile](https://github.com/NuvioMedia/NuvioMobile), which is licensed under **GNU GPL-3.0**.

The upstream source is imported from the `cmp-rewrite` branch of Nuvio Mobile. Preserve its copyright notices and licence files, identify VYBE modifications, and make the complete corresponding source available under GPL-3.0 when distributing covered builds. Review the upstream licence and all bundled assets before distributing builds.

## Development status

The Nuvio Mobile foundation is present on the `import/nuvio-mobile-cmp-rewrite` branch. VYBE theme colours, app display name, launch-screen styling, and initial cinematic home/detail treatments have been applied. The Xcode project is configured for both iPhone and iPad. No iOS build has been produced or tested yet.

The upstream project uses Kotlin Multiplatform and Compose Multiplatform. iOS builds require macOS and Xcode.

## Next milestones

1. Finish the VYBE app icon and audit remaining user-facing Nuvio branding.
2. Refine the home catalogue, poster cards, navigation, and movie/series detail experience for phone and tablet layouts.
3. Audit the upstream GPL-3.0 notices and bundled assets before distribution.
4. Add and test personal video imports and source-supported download quality selection in the shared Downloads library.
5. Build and test the iOS app in Xcode on macOS, then distribute beta builds through TestFlight for iPhone and iPad testing.
