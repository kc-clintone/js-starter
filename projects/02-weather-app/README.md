← [Back to Projects](../README.md)

# Project 2: Weather App

## 🎯 Goal

Build an app that shows the current weather for any city, using a real public API — no API key required.

## 📖 New Concepts

- Calling a **public API** ([Open-Meteo](https://open-meteo.com/)) with `fetch`
- Chaining two API calls: one to convert a city name into coordinates (**geocoding**), one to get the weather for those coordinates
- Using the browser's **Geolocation API** to detect the user's current location
- Handling **errors** gracefully (city not found, network failure, permission denied)

## ✅ Features Checklist

- [ ] Search weather by city name
- [ ] "Use My Location" button using Geolocation
- [ ] Displays temperature, conditions, and wind speed
- [ ] Shows a loading state while fetching
- [ ] Shows a friendly error message if the city isn't found

## 🛠️ Step-by-Step Build Guide

### Step 1 — HTML structure

```html
<div class="weather-app">
    <input id="city-input" placeholder="Enter a city...">
    <button id="search-btn">Search</button>
    <button id="location-btn">Use My Location</button>

    <div id="result"></div>
</div>
```

### Step 2 — Geocode the city name

Open-Meteo's geocoding API turns a city name into latitude/longitude, no key needed:

```javascript
async function getCoordinates(city) {
    const url = `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(city)}&count=1`;
    const response = await fetch(url);
    const data = await response.json();

    if (!data.results || data.results.length === 0) {
        throw new Error("City not found");
    }

    const { latitude, longitude, name, country } = data.results[0];
    return { latitude, longitude, name, country };
}
```

### Step 3 — Fetch the weather

```javascript
async function getWeather(latitude, longitude) {
    const url = `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current_weather=true`;
    const response = await fetch(url);
    const data = await response.json();
    return data.current_weather;
}
```

### Step 4 — Tie it together with error handling

```javascript
const resultDiv = document.querySelector("#result");

async function showWeatherFor(city) {
    resultDiv.textContent = "Loading...";

    try {
        const location = await getCoordinates(city);
        const weather = await getWeather(location.latitude, location.longitude);

        resultDiv.innerHTML = `
            <h2>${location.name}, ${location.country}</h2>
            <p>🌡️ ${weather.temperature}°C</p>
            <p>💨 Wind: ${weather.windspeed} km/h</p>
        `;
    } catch (error) {
        resultDiv.textContent = `⚠️ ${error.message}`;
    }
}

document.querySelector("#search-btn").addEventListener("click", () => {
    const city = document.querySelector("#city-input").value.trim();
    if (city) showWeatherFor(city);
});
```

### Step 5 — Add "Use My Location"

The Geolocation API doesn't use `fetch` — it uses a callback-based method, so wrap it in a Promise to use `await` cleanly:

```javascript
function getCurrentPosition() {
    return new Promise((resolve, reject) => {
        navigator.geolocation.getCurrentPosition(resolve, reject);
    });
}

document.querySelector("#location-btn").addEventListener("click", async () => {
    resultDiv.textContent = "Locating you...";
    try {
        const position = await getCurrentPosition();
        const { latitude, longitude } = position.coords;
        const weather = await getWeather(latitude, longitude);
        resultDiv.innerHTML = `
            <h2>Your Location</h2>
            <p>🌡️ ${weather.temperature}°C</p>
            <p>💨 Wind: ${weather.windspeed} km/h</p>
        `;
    } catch (error) {
        resultDiv.textContent = "⚠️ Couldn't get your location.";
    }
});
```

## 💪 Challenge

Add a 3-day forecast using Open-Meteo's `daily=temperature_2m_max,temperature_2m_min` parameters.

## 🚀 Stretch Goals

- Show a different weather icon/emoji based on conditions
- Remember the last searched city with `localStorage`
- Add unit toggle (°C / °F)

## 📝 Recap

You practiced chaining multiple async API calls, wrapping a callback-based browser API (Geolocation) in a Promise, and handling real-world errors like "city not found."
