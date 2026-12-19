# The Weather Desk — Task 6

A live weather report built with vanilla JavaScript and the Fetch API.

## Assignment requirements
- Fetch data from a public API.
- Display returned data dynamically.
- Show a loading state while requests are running.
- Handle failed requests and missing search results.
- Keep the interface functional and usable.

## What this project does
Search a town using Open-Meteo Geocoding, then request current conditions, hourly readings and a seven-day outlook from Open-Meteo Forecast. Temperature and wind units can be switched between Celsius/km/h and Fahrenheit/mph. Browser location is optional.

## API endpoints
- Geocoding: `https://geocoding-api.open-meteo.com/v1/search`
- Forecast: `https://api.open-meteo.com/v1/forecast`

No API key is needed for this demonstration. The interface includes a visible loading/error status, handles empty search results and ignores stale requests.

## Run
Open `index.html` in a modern browser with internet access. Geolocation needs HTTPS or localhost and the user's permission.

## Files
- `index.html` — report structure
- `style.css` — responsive editorial layout
- `script.js` — API requests, state and rendering

**Data:** Open-Meteo · **Author:** Majid Qasim