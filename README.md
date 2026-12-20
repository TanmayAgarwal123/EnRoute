# EnRoute

*Navigate campus with ease.*

A prototype of a campus bus tracking website. It shows a live map with a bus marker that moves as the tracked device's location changes, so students can see where the campus shuttle is.

## How it works

`enroute.html` is a single page built on Leaflet and OpenStreetMap:

1. On load it asks the browser for geolocation permission (`requestLocationPermission`).
2. Once granted, `loopWithTimer` reads the device position every 2 seconds through `navigator.geolocation`.
3. `updateVehiclePositions` creates a bus marker (icon `bus.jpg`) at the vehicle's starting coordinates and then moves it to each new position.

In this prototype the device that opens the page stands in for the bus: its own location drives the marker. The map is centred on a campus location at zoom level 17, and the `vehicles` array is where more buses would be added.

## Run it

Browsers only allow geolocation on `localhost` or HTTPS, so serve the folder instead of opening the file directly:

```bash
git clone https://github.com/TanmayAgarwal123/EnRoute.git
cd EnRoute
python3 -m http.server 8000
# open http://localhost:8000/enroute.html and allow location access
```

## What is in the repo

```
enroute.html   the tracking page (map, geolocation loop, marker updates)
bus.jpg        bus marker icon
*.pdf          the project proposal presentation
```

The page header links to Home, About and Contact pages and a `hoponboard.css` stylesheet that are not part of this repository yet.

## Tech

HTML, JavaScript, Leaflet 1.7.1, OpenStreetMap tiles, the browser Geolocation API.

## Next steps

- Send positions from a device on the bus to a server, and have riders' pages read them
- Multiple vehicles and routes
- Stops and arrival estimates
