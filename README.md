# Weather Fieldnotes — Task 6

A responsive live weather dashboard built with the JavaScript Fetch API and Open-Meteo.

## What it does
Search a city, resolve its coordinates, then fetch current conditions, hourly outlook and a seven-day forecast. Switch between Celsius and Fahrenheit or request weather for the browser's current location.

## API integration
- Geocoding: `https://geocoding-api.open-meteo.com/v1/search`
- Forecast: `https://api.open-meteo.com/v1/forecast`

No API key is required. The app handles loading, HTTP failures, no matching place, incomplete responses and geolocation errors. A request counter prevents stale results replacing newer searches.

## Interface
Sky-and-field visual direction, editorial typography, relevant cloud photograph, readable forecast rows, responsive layout and a footer crediting Open-Meteo.

## Run
Open `index.html` in a browser with internet access. City search works on GitHub Pages. Browser geolocation requires HTTPS or localhost and permission.

## Files
- `index.html` — page structure
- `style.css` — responsive styling
- `script.js` — Fetch API requests and rendering
- `docs/API-AND-TESTING.md` — request flow and manual test plan

## Stack
HTML · CSS · JavaScript Fetch API · Open-Meteo

**Author:** Majid Qasim · Synent Technologies Web Development Internship