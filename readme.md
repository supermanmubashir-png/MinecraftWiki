# Minecraft Wiki Remastered

Vanilla HTML/CSS/JavaScript PWA starter for a modern Minecraft reference covering Java and Bedrock editions.

## Files
- `index.html`: responsive interface, sample article library, filters, version selector, collapsible contents and edition comparison.
- `manifest.json`: PWA metadata; references `icon.png`, which you add separately.
- `sw.js`: app-shell/offline caching.
- `readme.md`: project notes.

## Article design
- Modern article layout with both large and compact image placements.
- Collapsible contents panel.
- Version selector: All versions, Latest version, Java 1.21.11 and Bedrock 1.21.130 (starter labels).
- Edition comparison supports side-by-side and selected-edition views.

## Limitations
This is a starter, not a complete Minecraft encyclopedia. The sample catalogue is small; version-specific statements are illustrative and require verification. Advanced crafting simulation, true 3D block models, seed database, full version history, shared comments and accounts are not implemented. Images are remote and may not be available offline. The app shell is cached for offline launch; the full media library is not.

## Deploy
Commit these files to the repository root and enable GitHub Pages on the `main` branch. Add your own `icon.png` because the manifest references it.
