# Gentrification Map Frankfurt

An interactive web map about gentrification in Frankfurt am Main. We made it in a team of five at the Data Dreams Summer School, held by NODE e.V. at display Frankfurt from 21 to 26 September 2026, for the exhibition at the end of the week. Visitors opened it with a QR code, mostly on their phones.

Live page: https://jhwisdom.github.io/flatwthite_gentrification/

The page asks visitors two questions. First, where in Frankfurt they think gentrification is strongest. They answer by clicking on a map, and the pin is shown on the second map. Second, what they see as a sign of gentrification. They type a word, and the map shows matching places from OpenStreetMap.

## What is on the map

- Places that people often link with gentrification: cafés, wine bars, pilates studios, galleries, coworking spaces, delis, design shops and bike shops. Each category can be switched on and off.
- A free search over all points of interest in the city.
- Residential location classes from the city's Wohnlagenverzeichnis ("good address").
- Reported vacant buildings from Leerstandsmelder.
- Net cold rent per square metre on a 100 m grid from the 2022 census.
- The visitors' own pins.

After a random number of clicks the page slowly turns black and ends with the message that the place has been gentrified, for example by a pilates studio or a café selling flat whites. Then it reloads. This ending is part of the exhibition idea and is not based on the data.

## Data

| File | Content | Source |
|---|---|---|
| `poi_frankfurt_points2.geojson` | Points of interest in Frankfurt | OpenStreetMap contributors |
| `location_areas.geojson` | Location classes 1 to 10 | Wohnlagenverzeichnis, Stadt Frankfurt am Main |
| `leerstandsmelder.geojson` | Locations of reported vacancies, as of 25 September 2026 (only the points, without reporter IDs, addresses or comments) | Leerstandsmelder.de |
| `nettokaltmiete.geojson` | Average net cold rent (EUR/m²), 100 m grid | Zensus 2022, Statistisches Bundesamt |

The base map comes from MapTiler and OpenStreetMap. The scripts we used to prepare the data are not part of this repository.

## How to run

The page is plain HTML, CSS and JavaScript with MapLibre GL JS. There is no build step.

Because the page loads the GeoJSON files with `fetch`, it has to be served by a web server. Opening `index.html` directly from disk does not work. For example:

```
python -m http.server 8000
```

Then open http://localhost:8000 in a browser.

The map style uses a MapTiler key in `script.js`. If you run your own copy, please use your own key.

## Files

- `index.html`, `styles.css`: page layout, also for mobile
- `script.js`: both maps, layers, search and category buttons
- `end_effect.js`: the darkening effect and the final message
- `apps-script/Code.gs`: Google Apps Script backend from an earlier prototype that stored pins in a Google Sheet. The current page does not use it.

## Limits

- Pins are saved only in the visitor's browser (localStorage). They are not shared between visitors.
- The categories are matched with simple tag and keyword rules, so some places are missed or counted wrongly.
- The POI file is large (about 37 MB), so the first load is slow on mobile.
- This is an exhibition prototype and is not maintained.

## Team

Carla Deyerberg, Helena Grzembke, Jihye Jeong, Azranur Enon, Liliana Amundaraín
