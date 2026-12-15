# onehemisphere

An interactive map that lays the Northern and Southern hemispheres on top of each other, one flipped across the equator, so cities at the same latitude line up at the same height.

**Live page:** https://carcaralivre.github.io/overlaid-hemispheres/

- Click a city, or any point on the map, to see the cities in both hemispheres within a chosen tolerance of that latitude, with the difference in degrees and kilometres.
- **Merged** view (default): both hemispheres fused into one surface, coloured like a heat map — hottest at the equator, coolest at the pole. **Overlaid** view: the original two translucent colours (blue North, pink South).
- Choose which hemisphere is drawn the right way up (South by default); the other one is flipped onto it.
- Show or hide each hemisphere, search by city name, zoom and drag.

Everything is in a single `index.html` (HTML, CSS and JavaScript, no build step). About 200 cities are included; their coordinates are approximate, to about 0.1°.

Coastlines are simplified from [Natural Earth](https://www.naturalearthdata.com/) data via the [world-atlas](https://github.com/topojson/world-atlas) package.
