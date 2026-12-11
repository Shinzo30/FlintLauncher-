# FlintLauncher — Phase 1 branding plan

This fork is based on [Starling](https://github.com/starling-client/starling). Preserve the upstream Required Notice, Starling Additional Terms, and PolyForm Shield terms in `LICENSE`.

## Visual direction
- Dark charcoal surfaces.
- Flint-orange accent colour.
- Original FlintLauncher wordmark and app icon; do not reuse Starling's logo or icon.
- Consistent FlintLauncher identity across launcher screens and Android packaging.

## Compatibility requirements
- Preserve Microsoft sign-in and offline account behaviour.
- Preserve installed Minecraft versions, profiles, worlds, mods, resource packs, settings, and existing storage paths.
- Avoid changing game/runtime behaviour as part of the branding pass.

## Implementation checklist
- [ ] Trace existing theme tokens and launcher UI entry points.
- [ ] Add FlintLauncher brand tokens in the shared theme layer.
- [ ] Update Android application label and package identity safely, including all manifest and Java references.
- [ ] Add original launcher icon assets at the required Android densities.
- [ ] Update splash and launcher surfaces consistently.
- [ ] Build and run Android checks before publishing.

This document records the planned scope; it does not claim that the implementation or APK build is complete.