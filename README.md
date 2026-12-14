# Map Studio

[![Checks](https://github.com/carlosrudriguez/map-studio/actions/workflows/checks.yml/badge.svg)](https://github.com/carlosrudriguez/map-studio/actions/workflows/checks.yml)

Turn one of 57 SVG maps into an interactive guide in WordPress. Add a story, address or photo to each region, then publish the map with a shortcode. Visitors can select a region or find it by name.

**[Explore the live demo](https://carlosrudriguez.github.io/map-studio/)** · [Download the plugin](https://github.com/carlosrudriguez/map-studio/releases/latest) · [Release history](CHANGELOG.md) · [Contribute](CONTRIBUTING.md)

[![Flavors of Mexico demo showing a click on Sonora, zoom reset and a search for Yucatán](showcase/tour.gif)](https://carlosrudriguez.github.io/map-studio/)

In the demo, try searching for `yucatan` to find **Yucatán**. The map uses the plugin’s frontend scripts with a custom page theme that highlights the ten states with recipes.

## Publish your first map

1. Download the plugin ZIP from the [latest release](https://github.com/carlosrudriguez/map-studio/releases/latest). In WordPress, go to **Plugins → Add Plugin → Upload Plugin**, install the ZIP and activate Map Studio.
2. Open **Map Studio → Maps** and add a map. Give it a title and choose a base map in **Map Setup**.
3. In **Region Content**, select a region and add content. Only regions with content become clickable. Use **Appearance** to set individual region colors.
4. To let visitors search, enable **Region list** and **Region search**. Choose a sidebar position and a search placeholder.
5. Publish the map and copy its shortcode into a Shortcode block in a page or post. Replace `123` below with your map’s ID.

```text
[map_studio id="123"]
```

<details>
<summary>View the WordPress editor and the finished map</summary>

### WordPress editor

![Map Setup in WordPress with Mexico selected, region search enabled and the sidebar on the right](showcase/editor.png)

### Visitor view

![Flavors of Mexico with ten states highlighted and a searchable list](showcase/frontend.png)

</details>

## Working with regions

- **Find a region.** Use **Filter regions** in the editor to search the whole map. The visitor list only includes regions with content.
- **Explain the colors.** Add a map legend and choose whether the region list starts collapsed. A color alone does not make a region clickable.
- **Reuse a map.** Choose **Duplicate** under a map title to create a draft with the same content, colors, legend and sidebar settings.
- **Compare maps.** Each shortcode has its own styles, zoom and controls, so several maps can share a page.

<details>
<summary>Browse all 57 included maps and their IDs</summary>

- Africa (`AFRICA`)
- Argentina (`AR`)
- Asia (`ASIA`)
- Australia (`AU`)
- Austria (`AT`)
- Belgium (`BE`)
- Brazil (`BR`)
- Bulgaria (`BG`)
- Canada (`CA`)
- China (`CN`)
- Continents (`CONTINENTS`)
- Croatia (`HR`)
- Cyprus (`CY`)
- Czechia (`CZ`)
- Denmark (`DK`)
- Egypt (`EG`)
- Estonia (`EE`)
- Europe (`EUROPE`)
- Finland (`FI`)
- France (`FR`)
- Germany (`DE`)
- Greece (`GR`)
- Hungary (`HU`)
- Iceland (`IS`)
- India (`IN`)
- Indonesia (`ID`)
- Ireland (`IE`)
- Israel (`IL`)
- Italy (`IT`)
- Japan (`JP`)
- Latvia (`LV`)
- Lithuania (`LT`)
- Malaysia (`MY`)
- Mexico (`MX`)
- Netherlands (`NL`)
- New Zealand (`NZ`)
- Norway (`NO`)
- Poland (`PL`)
- Portugal (`PT`)
- Romania (`RO`)
- Russia (`RU`)
- Saudi Arabia (`SA`)
- Serbia (`RS`)
- Slovakia (`SK`)
- Slovenia (`SI`)
- South Africa (`ZA`)
- South Korea (`KR`)
- Spain (`ES`)
- Sweden (`SE`)
- Switzerland (`CH`)
- Thailand (`TH`)
- Turkey (`TR`)
- Ukraine (`UA`)
- United Arab Emirates (`AE`)
- United Kingdom (`GB`)
- United States (`US`)
- World (`WORLD`)

</details>

## Requirements

WordPress with plugin support and PHP 8.0 or newer. No build step, Composer or npm installation is required.

## Development

Run `php tests/contracts.php` from a Git checkout. The [contribution guide](CONTRIBUTING.md) covers setup, syntax checks, the local demo and pull requests.

## License

Map Studio is licensed under the GPL-3.0-or-later. See `LICENSE` for the full license text.
