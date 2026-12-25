# Quiet Water Finder

Find public land beside ponds, streams and springs in the US, ranked for photographing aquatic insects

## Live
https://briangooding.github.io/quiet-water-finder/

## What it does
Each stretch of water that touches public land becomes a spot. The **hidden score** goes up for unnamed water, springs and small ponds, distance from parking, and few iNaturalist records nearby. It goes down for big lakes, spots right by parking, and restricted access.

PAD-US access codes are a guide, not a permit. Check the land manager's rules before you go. A notice at the top of the panel (hidden for 30 days after **Got it**) and a note on every spot say the same: flags can be out of date, closures and fences are not shown, tell someone your plan and carry water.

## How to use
Open the Live link, search for a place, and pick a spot from the ranked list.

## Run locally
Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## How it's built
Everything runs in the browser, one `index.html` with no build step. Each search pulls live data from:

- **Public land:** USGS Protected Areas Database (PAD-US), with its public-access codes
- **Water:** USGS National Hydrography Dataset (1:24k streams, ponds, marshes, springs, waterfalls)
- **Parking and trailheads:** OpenStreetMap via Overpass (optional; the public servers are often busy)
- **Insect records and visitor counts:** iNaturalist
- **Place search:** Photon (OpenStreetMap data)

## Deploy
GitHub Pages serves the `main` branch. Pushing to `main` updates the live site.
