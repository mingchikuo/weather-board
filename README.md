# > WEATHER_BOARD

A Matrix-style terminal weather board for Taipei and Hsinchu, built as a single static page.

**Live board:** https://mingchikuo.github.io/weather-board/

## What it shows

- 7-day hourly forecast for three locations:
  - Nangang District, Taipei (25.055, 121.607)
  - Xinyi District, Taipei (25.033, 121.565)
  - Baoshan Township, Hsinchu (24.750, 121.030)
- For each hour: temperature (°C), precipitation probability (%), and precipitation (mm)
- Rainfall level tags: No rain / Drizzle / Light rain / Moderate rain / Heavy rain
- Today's already-passed hours are hidden automatically (Asia/Taipei)
- Loading state and a last-updated timestamp (Asia/Taipei) for each location

## How it works

`index.html` is the whole app — no backend, no build step, and no API key.

When the page loads, the browser fetches forecast data directly from the free
[Open-Meteo](https://open-meteo.com/) API:

```
https://api.open-meteo.com/v1/forecast?latitude=<lat>&longitude=<lon>&hourly=temperature_2m,precipitation_probability,precipitation&forecast_days=7&timezone=Asia%2FTaipei
```

Use the district buttons at the top to switch locations, and the date tabs to
switch days. If a fetch fails, the affected panel shows an error message instead
of a forecast.

## Run it locally

Open `index.html` in any modern browser, or serve the folder with any static
file server, for example:

```bash
python3 -m http.server
```

Then visit `http://localhost:8000/`.

## Tech

- Plain HTML, CSS, and JavaScript in a single file
- Open-Meteo forecast API (free, no key required)
- Hosted on GitHub Pages
- Matrix terminal styling: black background, `#00FF41` green glow, monospace type
