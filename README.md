# Leaflet Earthquake Lab

**[Live demo](https://akhilavg1425.github.io/leaflet-earthquake-lab/)**

A Leaflet lab map of one month of global earthquakes (19 January to 18 February 2026, 10,483 events from the USGS "All Earthquakes, Past Month" feed).

## Features

- Proportional circles sized by magnitude and colored by depth (shallow, intermediate, deep-focus)
- Rings on M5.0+ events
- Magnitude filter and a play-through time slider
- Plate boundary overlay
- Magnitude histogram (Chart.js) and a short scientific interpretation panel

## Data

- `data/earthquakes.geojson`: USGS earthquake feed snapshot, downloaded February 2026
- `data/plates.geojson`: plate boundaries from Bird (2003), PB2002 dataset via [fraxen/tectonicplates](https://github.com/fraxen/tectonicplates) (ODC-By 1.0)

## Structure

```
index.html    the map (Leaflet 1.9 and Chart.js from CDN)
data/         earthquake and plate GeoJSON
exercises/    Leaflet tutorial exercises completed for the lab
```

## Run locally

Serve the folder with a static server (`python -m http.server`) and open `index.html`.

## Author

Akhila Vattaluri Gangireddigari, UW–Madison. For a version that pulls live USGS data, see [earthquake-dashboard](https://github.com/Akhilavg1425/earthquake-dashboard).
