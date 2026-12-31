# Florr Craft Simulator

[Play the simulator](https://llhleo.github.io/florr-craft-simulator/)

An unofficial standalone simulator. It does not connect to Florr servers or change game inventories.

- 133 petal IDs, with 213 base/rarity-aware SVG assets. Six new official base SVGs (128–133) were fetched from the public Florr.io petal endpoints; separate new rarity variants were not available at the tested URLs.
- Configurable material, result, probabilities, inventory, timing, and animation controls, outside the recorded panel.
- Standalone native-style crafting panel: prospective upgrade preview, target-rarity Craft button colors, Done state, three-layer button styling, original Ubuntu Bold font, eight fixed rarity columns, original English/Chinese sort keys, and inventory-based gray states. All displayed inventory is simulated.
- Silent export of only the crafting panel: MP4/H.264 where supported, WebM fallback; original panel aspect ratio (1080p height at 60 FPS tested in Chromium).
- Crafting timing, rotation, pulse, result preview, inventory logic, and effects statically traced from the archived 2026-12-30 Florr client. The layout and typography were compared to a recent official-game screenshot; exact live animation and physical iPhone Safari behavior have not been verified frame by frame.

Art belongs to the original Florr.io rights holders. Asset reference: [Nexus514/florr-assets-gallery](https://github.com/Nexus514/florr-assets-gallery) and [official public petal assets](https://florr.io/petals/128.svg). Ubuntu Bold is distributed under the Ubuntu Font Licence, included in the HTML. The project is not affiliated with the official game. No original game client or music is included.

The page is a self-contained static HTML file; open `index.html` locally or serve it over HTTPS.
