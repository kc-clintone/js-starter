← [Back to Projects](../README.md)

# Project 7: Habit Tracker

## 🎯 Goal

Build an app that tracks daily habits on a calendar grid and calculates streaks.

## 📖 New Concepts

- Working with the JavaScript **`Date`** object
- Generating a calendar grid dynamically for the current month
- Storing completion data keyed by date (e.g. `"2026-07-07"`)
- Calculating a **streak** (consecutive days completed)

## ✅ Features Checklist

- [ ] Add a new habit (e.g. "Drink Water", "Read", "Exercise")
- [ ] Calendar grid for the current month per habit
- [ ] Click a day to toggle it complete/incomplete
- [ ] Shows current streak for each habit
- [ ] Data persists via `localStorage`

## 🛠️ Step-by-Step Build Guide

### Step 1 — Data shape

Store habits with their completions as a lookup keyed by date string:

```javascript
let habits = JSON.parse(localStorage.getItem("habits")) || [];

function createHabit(name) {
    return {
        id: crypto.randomUUID(),
        name,
        completions: {} // e.g. { "2026-07-01": true, "2026-07-02": true }
    };
}
```

### Step 2 — Generate the days of the current month

```javascript
function getDaysInMonth(year, month) {
    // month is 0-indexed (0 = January)
    const daysCount = new Date(year, month + 1, 0).getDate();
    return Array.from({ length: daysCount }, (_, i) => {
        const day = i + 1;
        const date = new Date(year, month, day);
        return date.toISOString().split("T")[0]; // "YYYY-MM-DD"
    });
}
```

### Step 3 — Render a habit's calendar row

```javascript
const habitsContainer = document.querySelector("#habits-container");

function renderHabits() {
    const today = new Date();
    const days = getDaysInMonth(today.getFullYear(), today.getMonth());

    habitsContainer.innerHTML = "";

    habits.forEach(habit => {
        const row = document.createElement("div");
        row.className = "habit-row";

        const daysHTML = days.map(date => {
            const isDone = habit.completions[date];
            return `<button class="day ${isDone ? "done" : ""}" data-habit="${habit.id}" data-date="${date}">${date.slice(-2)}</button>`;
        }).join("");

        row.innerHTML = `
            <h3>${habit.name} <span class="streak">🔥 ${calculateStreak(habit)} day streak</span></h3>
            <div class="days">${daysHTML}</div>
        `;
        habitsContainer.appendChild(row);
    });

    localStorage.setItem("habits", JSON.stringify(habits));
}
```

### Step 4 — Toggle a day and calculate streaks

```javascript
habitsContainer.addEventListener("click", (event) => {
    if (!event.target.classList.contains("day")) return;

    const { habit: habitId, date } = event.target.dataset;
    const habit = habits.find(h => h.id === habitId);

    habit.completions[date] = !habit.completions[date];
    renderHabits();
});

function calculateStreak(habit) {
    let streak = 0;
    let cursor = new Date();

    while (true) {
        const dateStr = cursor.toISOString().split("T")[0];
        if (habit.completions[dateStr]) {
            streak++;
            cursor.setDate(cursor.getDate() - 1); // go back one day
        } else {
            break;
        }
    }

    return streak;
}
```

### Step 5 — Add new habits

```javascript
document.querySelector("#add-habit-form").addEventListener("submit", (event) => {
    event.preventDefault();
    const input = document.querySelector("#habit-name-input");
    if (!input.value.trim()) return;

    habits.push(createHabit(input.value.trim()));
    input.value = "";
    renderHabits();
});

renderHabits();
```

## 💪 Challenge

Add a "longest streak ever" stat per habit, not just the current streak.

## 🚀 Stretch Goals

- Add a month navigator (previous/next month buttons)
- Color-code streak length (e.g. gold for 7+ days)
- Add a delete-habit button

## 📝 Recap

You practiced working with JavaScript's `Date` object, generating dynamic calendar grids, and writing streak-calculation logic — a genuinely tricky but very common real-world pattern.
