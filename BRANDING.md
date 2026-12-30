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

## Implementation note

These are framework-independent design tokens. Map them into the existing Nuvio theme system after the upstream source is imported and its theme architecture is inspected.
