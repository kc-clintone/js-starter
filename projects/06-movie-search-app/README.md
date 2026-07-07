← [Back to Projects](../README.md)

# Project 6: Movie Search App

## 🎯 Goal

Build a movie search app using a real public API — no key required.

## 📖 New Concepts

- Using the free **iTunes Search API** to look up movies
- **Debouncing** — waiting until the user stops typing before firing a search, instead of searching on every keystroke
- Rendering a grid of dynamic results (posters, titles, dates)
- Handling "no results" and loading states

## ✅ Features Checklist

- [ ] Search box that searches as you type (debounced)
- [ ] Displays a grid of movie posters + titles
- [ ] Shows release date and short description on click
- [ ] Shows a "no results" message when appropriate
- [ ] Shows a loading indicator while fetching

## 🛠️ Step-by-Step Build Guide

### Step 1 — Understand the API

The iTunes Search API needs no key:

```
https://itunes.apple.com/search?term=matrix&media=movie&limit=12
```

Try that URL directly in your browser to see the JSON shape before writing any code.

### Step 2 — Fetch function

```javascript
async function searchMovies(query) {
    const url = `https://itunes.apple.com/search?term=${encodeURIComponent(query)}&media=movie&limit=12`;
    const response = await fetch(url);
    const data = await response.json();
    return data.results;
}
```

### Step 3 — Render results

```javascript
const resultsGrid = document.querySelector("#results-grid");

function renderMovies(movies) {
    resultsGrid.innerHTML = "";

    if (movies.length === 0) {
        resultsGrid.innerHTML = "<p>No movies found.</p>";
        return;
    }

    movies.forEach(movie => {
        const card = document.createElement("div");
        card.className = "movie-card";
        card.innerHTML = `
            <img src="${movie.artworkUrl100}" alt="${movie.trackName}">
            <h3>${movie.trackName}</h3>
            <p>${movie.releaseDate.slice(0, 4)}</p>
        `;
        resultsGrid.appendChild(card);
    });
}
```

### Step 4 — Debounce the search input

Without debouncing, you'd fire a network request on *every single keystroke*. Debouncing waits for a short pause before searching:

```javascript
function debounce(func, delay) {
    let timeoutId;
    return function (...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => func(...args), delay);
    };
}

const searchInput = document.querySelector("#search-input");

const handleSearch = debounce(async (event) => {
    const query = event.target.value.trim();
    if (query === "") {
        resultsGrid.innerHTML = "";
        return;
    }

    resultsGrid.innerHTML = "<p>Loading...</p>";
    const movies = await searchMovies(query);
    renderMovies(movies);
}, 500);

searchInput.addEventListener("input", handleSearch);
```

### Step 5 — Show details on click

```javascript
resultsGrid.addEventListener("click", (event) => {
    const card = event.target.closest(".movie-card");
    if (!card) return;

    const index = [...resultsGrid.children].indexOf(card);
    const movie = lastResults[index]; // see note below
    alert(`${movie.trackName}\n\n${movie.longDescription || "No description available."}`);
});
```

> 💡 To make `lastResults` available here, store the most recent search results in a variable outside the function (e.g. `let lastResults = [];`) and update it inside `renderMovies`.

## 💪 Challenge

Add genre and price info to each movie card (`primaryGenreName`, `trackPrice` fields from the API response).

## 🚀 Stretch Goals

- Add a "favorites" list using `localStorage`
- Add pagination ("Load More" button using the API's `limit`/`offset`)
- Let users switch between searching Movies, Music, and TV Shows (`media` parameter)

## 📝 Recap

You practiced calling a real public search API, debouncing input to avoid excessive requests, and rendering a dynamic grid of results.
