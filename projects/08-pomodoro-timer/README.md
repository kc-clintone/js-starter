← [Back to Projects](../README.md)

# Project 8: Pomodoro Timer

## 🎯 Goal

Build a focus timer that alternates between work sessions and breaks.

## 📖 New Concepts

- `setInterval()` and `clearInterval()` for running code repeatedly
- Managing a simple **state machine** ("work" mode vs. "break" mode)
- Formatting seconds as `MM:SS`
- Browser **Notifications API** (optional) to alert the user when time's up

## ✅ Features Checklist

- [ ] Start, pause, and reset the timer
- [ ] Counts down from 25:00 (work) automatically
- [ ] Switches to a 5-minute break when work session ends
- [ ] Switches back to work after the break
- [ ] Shows which mode is active ("Focus" or "Break")
- [ ] Plays a sound or shows a notification when a session ends

## 🛠️ Step-by-Step Build Guide

### Step 1 — State

```javascript
const WORK_MINUTES = 25;
const BREAK_MINUTES = 5;

let mode = "work"; // "work" or "break"
let secondsRemaining = WORK_MINUTES * 60;
let timerId = null; // holds the interval ID so we can stop it later
let isRunning = false;
```

### Step 2 — Display the time

```javascript
const timeDisplay = document.querySelector("#time-display");
const modeDisplay = document.querySelector("#mode-display");

function updateDisplay() {
    const minutes = Math.floor(secondsRemaining / 60);
    const seconds = secondsRemaining % 60;
    timeDisplay.textContent = `${String(minutes).padStart(2, "0")}:${String(seconds).padStart(2, "0")}`;
    modeDisplay.textContent = mode === "work" ? "Focus Time" : "Break Time";
}

updateDisplay();
```

### Step 3 — Start/pause with `setInterval`

```javascript
const startBtn = document.querySelector("#start-btn");

function tick() {
    secondsRemaining--;
    updateDisplay();

    if (secondsRemaining <= 0) {
        switchMode();
    }
}

function startTimer() {
    if (isRunning) return;
    isRunning = true;
    timerId = setInterval(tick, 1000);
    startBtn.textContent = "Pause";
}

function pauseTimer() {
    isRunning = false;
    clearInterval(timerId);
    startBtn.textContent = "Start";
}

startBtn.addEventListener("click", () => {
    isRunning ? pauseTimer() : startTimer();
});
```

> ⚠️ Always pair `setInterval` with `clearInterval`. Forgetting to clear it is one of the most common bugs in timer apps — it keeps running invisibly, sometimes creating multiple overlapping timers.

### Step 4 — Switch between work and break

```javascript
function switchMode() {
    pauseTimer();
    mode = mode === "work" ? "break" : "work";
    secondsRemaining = (mode === "work" ? WORK_MINUTES : BREAK_MINUTES) * 60;
    updateDisplay();
    notifyUser();
    startTimer(); // auto-continue into the next session
}
```

### Step 5 — Reset button + optional notification

```javascript
document.querySelector("#reset-btn").addEventListener("click", () => {
    pauseTimer();
    mode = "work";
    secondsRemaining = WORK_MINUTES * 60;
    updateDisplay();
});

function notifyUser() {
    if (Notification.permission === "granted") {
        new Notification(mode === "work" ? "Break's over — back to work!" : "Nice work! Take a break.");
    }
}

// Ask for notification permission once, on first load
if ("Notification" in window && Notification.permission === "default") {
    Notification.requestPermission();
}
```

## 💪 Challenge

Add a settings panel that lets the user customize work/break lengths instead of the hardcoded 25/5.

## 🚀 Stretch Goals

- Track completed Pomodoro sessions per day (persisted with `localStorage`)
- Add a "long break" every 4th work session (the real Pomodoro Technique)
- Add a subtle sound effect when a session ends

## 📝 Recap

You practiced `setInterval`/`clearInterval`, building a small state machine with two modes, and (optionally) using the browser's Notification API.
