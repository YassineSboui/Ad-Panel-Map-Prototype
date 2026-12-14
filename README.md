# Ad Panel Map Prototype

A React and Mapbox prototype for a billboard-booking platform. Pins mark advertising panels on a map of Tunis. Click a pin to see the panel, then open a side panel with its details and an availability form. This mock-up later became Aleria-Consulting-Web-App (a private repository).

It is front end only: the pins come from a static GeoJSON file and nothing is sent to a server.

## What it does

- Full-screen Mapbox map centred on Tunis, with 8 pins loaded from `src/data/skateboard-parks.json`.
- Clicking a pin opens a popup with the panel's photo, address, price per 10 seconds, a score out of 10 shown as a circular gauge, and a "More details" button. Escape closes the popup.
- "More details" narrows the map and opens a side panel with:
  - an image preview of the panel,
  - address, price and score,
  - a dimension and resolution table,
  - an availability form: from and to dates, start and end times, a recurrence number, and a "Verifier Disponibilité" button.
- The left-arrow icon in the side panel closes it and restores the full-width map.
- Labels are in French (Adresse, Prix, Heure, Recurrance).

## Stack

React 17 (Create React App, react-scripts 4.0.3), react-map-gl 6 for Mapbox, React Bootstrap with Bootstrap CSS from a CDN, react-circular-progressbar, react-icons, body-scroll-lock.

## Project structure

```
public/
  Marker.png                pin icon
  Photos/                   8 panel photos used in the popup and preview
src/
  App.js                    map and side panel layout, shared state
  Components/
    Map.js                  Mapbox map, pins and popup
    Popup.js                popup content: address, price, score
    Form.js                 side panel
    Details.js              address, price, score
    Caracteristique.js      dimension and resolution table
    Disponibilité.js        availability form
    CSS/todo.css
  data/skateboard-parks.json   8 sample pins (GeoJSON)
```

## Run locally

You need Node, npm and a Mapbox access token.

1. Install dependencies:

   ```
   npm install
   ```

2. Set your token. It is written directly in `src/Components/Map.js`, not read from an environment variable:

   ```
   mapboxApiAccessToken="YOUR_MAPBOX_TOKEN"
   ```

   `mapStyle` in the same file points to a draft style in the author's Mapbox account. If it does not load with your token, use a public style such as `mapbox://styles/mapbox/streets-v11`.

3. Start the dev server:

   ```
   npm start
   ```

   The app opens on http://localhost:3000. react-scripts 4 uses webpack 4, so on Node 17 or newer start it with `NODE_OPTIONS=--openssl-legacy-provider`, or use Node 16.

`npm run build` writes a production build to `build/`.

## Notes

- The pin data is built on a skate-park GeoJSON sample (the file name and most field names come from it). The points sit in Tunis and carry `Score` and `Prix` fields for this prototype. Dimension and resolution still show the sample's facility-type values as placeholders.
- The availability form keeps its values in component state only. The "Verifier Disponibilité" button has no handler yet.
- `src/App.test.js` is still the Create React App sample test and does not match this app.
