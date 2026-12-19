# API notes and manual test plan

## Request flow
1. City name is sent to Open-Meteo Geocoding.
2. Coordinates from the first matching place are sent to the Forecast API.
3. Current conditions, eight hourly readings and seven daily summaries are rendered.
4. Celsius/Fahrenheit is calculated locally without another request.

## Error handling
- Non-success HTTP responses show a readable error.
- Empty geocoding results show a no-match message.
- Incomplete forecast payloads are rejected.
- A request counter prevents an older search replacing a newer one.
- Geolocation denial and failure have clear messages.

## Manual checks
- [ ] Initial page loads its default city.
- [ ] Search another city and confirm heading and data update.
- [ ] Search a made-up place and confirm no-results message.
- [ ] Switch °C/°F and confirm values update.
- [ ] Check hourly and seven-day forecast rows.
- [ ] Deny location permission; city search remains available.
- [ ] Allow location on HTTPS and confirm forecast loads.
- [ ] Disconnect network and search; confirm useful error.
- [ ] Test keyboard controls and mobile layout.

Data source: https://open-meteo.com/