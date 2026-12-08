# Weather App

[Open the live app](https://bharadwajneelisetty-oss.github.io/Weather_app/).

Search for a city to view current conditions and a five-day forecast. If several locations match, select the city, region, and country you want.

- Current temperature, feels-like temperature, humidity, and wind speed
- Daily conditions and high and low temperatures in Celsius
- Forecast dates and current conditions shown in the selected city's local time

Built with HTML, CSS, and JavaScript. The [Open-Meteo Geocoding](https://open-meteo.com/en/docs/geocoding-api) and [Forecast](https://open-meteo.com/en/docs) APIs provide weather data on the free non-commercial tier. No API key or build step is required.

## Run locally

From the repository root, run `python3 -m http.server 8000` and open [http://localhost:8000](http://localhost:8000). An internet connection is required to fetch weather data.
