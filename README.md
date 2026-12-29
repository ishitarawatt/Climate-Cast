# 🌦️ ClimateCast — Weather Forecast Web App

> Real-time weather and a 5-day forecast for any city, or for wherever you are right now.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## Overview

ClimateCast is a lightweight, responsive weather app built with vanilla JavaScript. It uses the **OpenWeatherMap API** for forecast data and the browser's **Geolocation API** for one-tap local weather.

## Features

- 🔎 Search weather by city name
- 📍 Use your current location (GPS)
- 🌡️ Temperature in Celsius
- 💧 Humidity, pressure, wind speed and wind gust
- 📅 5-day forecast
- ✨ Animated, responsive interface
- ⚡ No frameworks, fast to load

## Tech stack

HTML5 · CSS3 · Vanilla JavaScript · OpenWeatherMap API · Geolocation API

## Run locally

1. Clone the repo
   ```bash
   git clone https://github.com/ishitarawatt/Climate-Cast.git
   cd Climate-Cast
   ```
2. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api).
3. Copy `config.example.js` to `config.js` and paste your key there. Git ignores `config.js`, so the key is never committed.
4. Open `index.html` in your browser.

> The key is used in the browser, so anyone who opens a hosted copy can read it. To host this app, call the API from a small server and keep the key there.

## Project structure

```
Climate-Cast/
├── index.html
├── style.css
├── script.js
├── config.example.js
├── cc logo.svg
└── LICENSE
```

## License

MIT, see [LICENSE](LICENSE).
