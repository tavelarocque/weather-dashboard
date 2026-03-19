[weather-dashboard-README.md](https://github.com/user-attachments/files/26127075/weather-dashboard-README.md)
# SkyWatch — Weather Dashboard

A responsive weather dashboard that displays real-time conditions, a 5-day forecast, and live local time for any city in the world. The background dynamically shifts colours based on current weather conditions.

![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![OpenWeatherMap](https://img.shields.io/badge/OpenWeatherMap_API-orange?style=flat)

## Live Demo

[View on GitHub Pages](https://tavelarocque.github.io/weather-dashboard)

## Features

- **Real-time weather data** — fetches current conditions using the OpenWeatherMap API
- **5-day forecast** — displays high/low temperatures for the next five days
- **Dynamic backgrounds** — sky gradient and star visibility change based on weather (Clear, Rain, Thunderstorm, Snow, etc.)
- **°C / °F toggle** — switch between Celsius and Fahrenheit instantly
- **Live local time** — calculates and displays the current time in the searched city using timezone offsets
- **Responsive layout** — works on desktop and mobile
- **Persistent API key** — saves your OpenWeatherMap key to localStorage so you only enter it once

## Tech Used

- Vanilla JavaScript (ES6+) — async/await, Promise.all, localStorage
- HTML5 / CSS3 — CSS variables, animations, flexbox/grid
- [OpenWeatherMap API](https://openweathermap.org/api) — current weather + 5-day forecast endpoints
- Google Fonts — Syne + DM Sans

## Getting Started

1. Clone the repo
   ```bash
   git clone https://github.com/tavelarocque/weather-dashboard.git
   cd weather-dashboard
   ```

2. Open `index.html` in your browser (no build step needed)

3. Get a free API key at [openweathermap.org](https://home.openweathermap.org/users/sign_up) and paste it into the dashboard

4. Search any city and explore!

## Project Structure

```
weather-dashboard/
├── index.html   # All HTML, CSS, and JavaScript in one file
└── README.md
```

## What I Learned

- Making parallel API requests with `Promise.all` for faster load times
- Using timezone offset data from the API to display accurate local times
- Managing dynamic UI state (backgrounds, unit conversion) without a framework
- Storing user preferences in `localStorage`
