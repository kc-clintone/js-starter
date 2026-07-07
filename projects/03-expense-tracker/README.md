← [Back to Projects](../README.md)

# Project 3: Expense Tracker

## 🎯 Goal

Build an app that tracks income and expenses, shows a running balance, and persists between sessions.

## 📖 New Concepts

- Using `.reduce()` to total up an array of numbers
- Building a form and handling `submit` events (with `preventDefault()`)
- Formatting numbers as currency
- Categorizing transactions and summarizing by category

## ✅ Features Checklist

- [ ] Add a transaction (description, amount, type: income/expense)
- [ ] Delete a transaction
- [ ] Running balance updates automatically
- [ ] Shows total income and total expenses separately
- [ ] Data persists via `localStorage`
- [ ] Optional: category breakdown

## 🛠️ Step-by-Step Build Guide

### Step 1 — HTML form

```html
<form id="transaction-form">
    <input id="description" placeholder="Description" required>
    <input id="amount" type="number" placeholder="Amount" required>
    <select id="type">
        <option value="income">Income</option>
        <option value="expense">Expense</option>
    </select>
    <button type="submit">Add</button>
</form>

<h2 id="balance">Balance: $0.00</h2>
<p>Income: <span id="total-income">$0.00</span> | Expenses: <span id="total-expenses">$0.00</span></p>

<ul id="transaction-list"></ul>
```

### Step 2 — State + rendering

```javascript
let transactions = JSON.parse(localStorage.getItem("transactions")) || [];

const list = document.querySelector("#transaction-list");
const balanceEl = document.querySelector("#balance");
const incomeEl = document.querySelector("#total-income");
const expensesEl = document.querySelector("#total-expenses");

function formatMoney(amount) {
    return `$${amount.toFixed(2)}`;
}

function render() {
    list.innerHTML = "";

    transactions.forEach((transaction, index) => {
        const item = document.createElement("li");
        item.className = transaction.type;
        item.innerHTML = `
            <span>${transaction.description}</span>
            <span>${transaction.type === "expense" ? "-" : "+"}${formatMoney(transaction.amount)}</span>
            <button data-index="${index}">✕</button>
        `;
        list.appendChild(item);
    });

    updateSummary();
    localStorage.setItem("transactions", JSON.stringify(transactions));
}
```

### Step 3 — Calculate totals with `reduce`

```javascript
function updateSummary() {
    const income = transactions
        .filter(t => t.type === "income")
        .reduce((total, t) => total + t.amount, 0);

    const expenses = transactions
        .filter(t => t.type === "expense")
        .reduce((total, t) => total + t.amount, 0);

    incomeEl.textContent = formatMoney(income);
    expensesEl.textContent = formatMoney(expenses);
    balanceEl.textContent = `Balance: ${formatMoney(income - expenses)}`;
}
```

### Step 4 — Handle the form

```javascript
const form = document.querySelector("#transaction-form");

form.addEventListener("submit", (event) => {
    event.preventDefault(); // stop the page from reloading

    const description = document.querySelector("#description").value;
    const amount = parseFloat(document.querySelector("#amount").value);
    const type = document.querySelector("#type").value;

    transactions.push({ description, amount, type });
    form.reset();
    render();
});
```

### Step 5 — Delete a transaction (event delegation)

```javascript
list.addEventListener("click", (event) => {
    if (event.target.tagName === "BUTTON") {
        const index = Number(event.target.dataset.index);
        transactions.splice(index, 1);
        render();
    }
});

render();
```

## 💪 Challenge

Add a category dropdown (Food, Transport, Bills, Other) and show a summary of total spending per category.

## 🚀 Stretch Goals

- Add a simple bar chart showing spending by category (plain CSS bars, no library needed)
- Add a date field and let users filter transactions by month
- Add data export (download transactions as a `.csv` or `.json` file)

## 📝 Recap

You practiced form handling, `.reduce()` for totals, and the same delete-by-index pattern you used in TaskFlow — showing how these patterns repeat across projects.
