# VYBE brand tokens

Initial visual system for the VYBE iPhone app.

## Palette

| Token | Hex | Intended use |
|---|---|---|
| `background` | `#09070F` | Main app background |
| `surface` | `#191323` | Cards, sheets, navigation surfaces |
| `surfaceRaised` | `#241A33` | Elevated panels and selected surfaces |
| `primary` | `#7938E8` | Primary actions, active navigation, focus |
| `primaryDeep` | `#5421A8` | Gradient depth and pressed states |
| `accent` | `#B58AFF` | Highlights, secondary accents |
| `textPrimary` | `#FFFFFF` | Main text |
| `textSecondary` | `#B9AFC9` | Supporting text |
| `divider` | `#30263D` | Borders and separators |

## Visual principles

- Keep most surfaces near-black; purple should provide emphasis rather than fill every component.
- Use violet gradients sparingly for hero actions and selected states.
- Prefer cinematic poster artwork and large, clean imagery.
- Use rounded cards and consistent spacing.
- Keep typography clear and high contrast.
- Avoid excessive neon, heavy borders, and clutter.

## Interface direction

- **Home:** featured cinematic title, continue-watching row, curated movie and TV rows.
- **Discover:** category filters, search, trending and genre collections.
- **Library:** watchlist and viewing history.
- **Profiles:** profile switching and profile-specific activity.
- **Player:** clean playback controls, subtitle selection, and source selection where supported.

## Implementation status

The palette is mapped into the shared Compose theme system in `composeApp/src/commonMain/kotlin/com/nuvio/app/core/ui/ThemeColors.kt`. The VYBE violet theme is selected as the default in the theme access and settings repositories. The iOS launch background, accent color, launch symbol, and app display name also use the VYBE identity.

Existing Nuvio package names, internal identifiers, and integration callback schemes are intentionally retained where changing them could break compatibility. User-facing product labels should use VYBE when referring to the app itself; third-party service names and upstream attribution should remain accurate.

This is a visual rebrand of the imported GPL-3.0 codebase, not a completed native iOS build. Build and runtime verification still require macOS and Xcode.
