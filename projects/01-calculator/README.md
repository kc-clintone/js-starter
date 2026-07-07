← [Back to Projects](../README.md)

# Project 1: Calculator

## 🎯 Goal

Build a working calculator that supports addition, subtraction, multiplication, division, and keyboard input.

## 📖 New Concepts

- Building a "display + buttons" UI pattern
- Avoiding `eval()` (it's unsafe) by tracking numbers/operators yourself
- **Event delegation** — listening for clicks on a parent container instead of every single button
- Listening for keyboard input with `keydown`

## ✅ Features Checklist

- [ ] Display shows the current input
- [ ] Number buttons append digits
- [ ] Operator buttons (`+ − × ÷`) store the operation
- [ ] `=` calculates and shows the result
- [ ] `C` clears the display
- [ ] Keyboard input works (numbers, `+ - * /`, `Enter`, `Escape`)
- [ ] Handles divide-by-zero gracefully

## 🛠️ Step-by-Step Build Guide

### Step 1 — HTML structure

Build a display and a grid of buttons in `index.html`:

```html
<div class="calculator">
    <input id="display" type="text" disabled>
    <div class="buttons">
        <button data-action="clear">C</button>
        <button data-value="7">7</button>
        <button data-value="8">8</button>
        <button data-value="9">9</button>
        <button data-action="divide">÷</button>
        <!-- ...continue for 4-6, 1-3, 0, ., +, -, *, = -->
    </div>
</div>
```

Use `data-value` for digits and `data-action` for operations — this makes Step 3 much easier.

### Step 2 — Track calculator state

In `script.js`, keep the calculator's state in a plain object instead of scattered variables:

```javascript
const state = {
    displayValue: "0",
    firstOperand: null,
    operator: null,
    waitingForSecondOperand: false
};

const display = document.querySelector("#display");

function updateDisplay() {
    display.value = state.displayValue;
}

updateDisplay();
```

### Step 3 — Handle digit input (event delegation)

Instead of adding a listener to every button, add **one** listener to the button container:

```javascript
document.querySelector(".buttons").addEventListener("click", (event) => {
    const { value, action } = event.target.dataset;

    if (value) {
        inputDigit(value);
    } else if (action) {
        handleAction(action);
    }

    updateDisplay();
});

function inputDigit(digit) {
    if (state.waitingForSecondOperand) {
        state.displayValue = digit;
        state.waitingForSecondOperand = false;
    } else {
        state.displayValue = state.displayValue === "0" ? digit : state.displayValue + digit;
    }
}
```

### Step 4 — Handle operators and equals

```javascript
function handleAction(action) {
    if (action === "clear") {
        state.displayValue = "0";
        state.firstOperand = null;
        state.operator = null;
        return;
    }

    const inputValue = parseFloat(state.displayValue);

    if (action === "equals") {
        if (state.operator && state.firstOperand !== null) {
            state.displayValue = String(calculate(state.firstOperand, inputValue, state.operator));
            state.operator = null;
            state.firstOperand = null;
        }
        return;
    }

    // It's an operator: + - * /
    if (state.firstOperand === null) {
        state.firstOperand = inputValue;
    } else if (state.operator) {
        state.firstOperand = calculate(state.firstOperand, inputValue, state.operator);
        state.displayValue = String(state.firstOperand);
    }

    state.operator = action;
    state.waitingForSecondOperand = true;
}

function calculate(a, b, operator) {
    switch (operator) {
        case "add": return a + b;
        case "subtract": return a - b;
        case "multiply": return a * b;
        case "divide": return b === 0 ? "Error" : a / b;
        default: return b;
    }
}
```

### Step 5 — Keyboard support

```javascript
document.addEventListener("keydown", (event) => {
    const keyMap = {
        "+": "add",
        "-": "subtract",
        "*": "multiply",
        "/": "divide",
        "Enter": "equals",
        "Escape": "clear"
    };

    if (!isNaN(event.key)) {
        inputDigit(event.key);
        updateDisplay();
    } else if (keyMap[event.key]) {
        handleAction(keyMap[event.key]);
        updateDisplay();
    }
});
```

## 💪 Challenge

Add a `%` (percentage) button and a `+/-` (toggle sign) button.

## 🚀 Stretch Goals

- Support decimal points properly (don't allow two `.` in one number)
- Add a calculation history panel
- Style it to look like a real phone calculator app

## 📝 Recap

You practiced managing UI state in a single object, event delegation, and keyboard event handling — all patterns used constantly in real front-end apps.
