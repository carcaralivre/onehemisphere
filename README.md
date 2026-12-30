# onemisphere

An interactive map that lays the Northern and Southern hemispheres on top of each other, one flipped across the equator, so cities at the same latitude line up at the same height.

**Live page:** https://carcaralivre.github.io/onemisphere/

- Click a city, or any point on the map, to see the cities in both hemispheres within a chosen tolerance of that latitude, with the difference in degrees and kilometres.
- Views, chosen with the buttons above the map:
  - **Heat** (default): both hemispheres fused into one surface, coloured like a heat map, hottest at the equator and coolest at the pole.
  - **Terrain**: both hemispheres folded into one satellite picture, so deserts, forests, ice and ocean at the same latitude can be compared. Where both hemispheres have land, the two are blended.
  - **Climate zones**: Köppen–Geiger classes. Where both hemispheres have land, the two are drawn in alternating stripes. Each city's class is shown in the lists and the tooltip.
  - **Temperature**: annual mean air temperature, over land and sea, also striped where land overlaps.
  - **Lights at night**: city lights from both hemispheres (the brighter one wins where they overlap).
  - **Day & night**: pick a date and UTC time (or play the year) to see the day/night line in each hemisphere, where the sun is overhead, and the day length at the chosen latitude, north and south.
  - **Overlaid**: the original two translucent colours (blue North, pink South).
- Choose which hemisphere is drawn the right way up (South by default); the other one is flipped onto it.
- Show or hide each hemisphere, search by city name, zoom and drag.

Everything is in a single `index.html` (HTML, CSS and JavaScript, no build step). About 200 cities are included; their coordinates are approximate, to about 0.1°.

Coastlines are simplified from [Natural Earth](https://www.naturalearthdata.com/) data via the [world-atlas](https://github.com/topojson/world-atlas) package.

Data in `img/`:

- `earth.jpg`: [NASA Blue Marble](https://visibleearth.nasa.gov/collection/1484/blue-marble) (public domain), 2048×1024.
- `night.jpg`: NASA Earth at Night (public domain), 2048×1024.
- `koppen.png`: Köppen–Geiger climate classification at 0.5°, 1986–2010 (Kottek et al. 2006, *Meteorol. Z.* 15, 259–263; Rubel et al. 2017, *Meteorol. Z.*), via the `koppen-climate-lookup` package.
- `temperature.png`: annual mean air temperature at 1.5 m from the Met Office HadGEM2 climate model, pre-industrial control run (Iris sample data, Open Government Licence). It is a simulation, not observations, so expect differences of a degree or two from today's measured values.

The day/night line uses a simple solar model (no equation of time), accurate to a few minutes.

## License

The code is under the [MIT License](LICENSE). The images and data in `img/` and the coastlines keep the terms of their own sources, listed above.
