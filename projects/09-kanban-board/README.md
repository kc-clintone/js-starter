← [Back to Projects](../README.md)

# Project 9: Kanban Board

## 🎯 Goal

Build a Trello-style board where cards can be dragged between columns.

## 📖 New Concepts

- The browser's native **Drag and Drop API** (`dragstart`, `dragover`, `drop`)
- Nested data structures (columns containing arrays of cards)
- Re-rendering an entire board from a single source of truth

## ✅ Features Checklist

- [ ] Three columns: "To Do", "In Progress", "Done"
- [ ] Add a new card to any column
- [ ] Drag a card from one column to another
- [ ] Delete a card
- [ ] Board persists via `localStorage`

## 🛠️ Step-by-Step Build Guide

### Step 1 — Data shape

```javascript
let board = JSON.parse(localStorage.getItem("board")) || {
    todo: [],
    "in-progress": [],
    done: []
};

function saveBoard() {
    localStorage.setItem("board", JSON.stringify(board));
}
```

### Step 2 — Render columns and cards

```javascript
function renderBoard() {
    Object.keys(board).forEach(columnId => {
        const columnEl = document.querySelector(`#${columnId} .cards`);
        columnEl.innerHTML = "";

        board[columnId].forEach(card => {
            const cardEl = document.createElement("div");
            cardEl.className = "card";
            cardEl.textContent = card.text;
            cardEl.draggable = true;
            cardEl.dataset.id = card.id;
            cardEl.dataset.column = columnId;
            columnEl.appendChild(cardEl);
        });
    });

    saveBoard();
}
```

### Step 3 — Add and delete cards

```javascript
document.querySelectorAll(".add-card-form").forEach(form => {
    form.addEventListener("submit", (event) => {
        event.preventDefault();
        const input = form.querySelector("input");
        const columnId = form.dataset.column;

        if (!input.value.trim()) return;

        board[columnId].push({ id: crypto.randomUUID(), text: input.value.trim() });
        input.value = "";
        renderBoard();
    });
});

document.querySelectorAll(".cards").forEach(columnEl => {
    columnEl.addEventListener("dblclick", (event) => {
        if (!event.target.classList.contains("card")) return;
        const { id, column } = event.target.dataset;
        board[column] = board[column].filter(card => card.id !== id);
        renderBoard();
    });
});
```

> We used double-click to delete here just to keep drag-and-drop (single click + hold) from conflicting with delete. Feel free to use a dedicated delete button instead.

### Step 4 — Drag and drop: the dragged card

```javascript
let draggedCardId = null;
let draggedFromColumn = null;

document.addEventListener("dragstart", (event) => {
    if (!event.target.classList.contains("card")) return;
    draggedCardId = event.target.dataset.id;
    draggedFromColumn = event.target.dataset.column;
});
```

### Step 5 — Drag and drop: the drop target

```javascript
document.querySelectorAll(".cards").forEach(columnEl => {
    columnEl.addEventListener("dragover", (event) => {
        event.preventDefault(); // required to allow dropping
    });

    columnEl.addEventListener("drop", (event) => {
        event.preventDefault();
        const targetColumn = columnEl.closest(".column").id;

        if (targetColumn === draggedFromColumn) return;

        const card = board[draggedFromColumn].find(c => c.id === draggedCardId);
        board[draggedFromColumn] = board[draggedFromColumn].filter(c => c.id !== draggedCardId);
        board[targetColumn].push(card);

        renderBoard();
    });
});

renderBoard();
```

## 💪 Challenge

Add the ability to reorder cards *within* the same column, not just move them between columns.

## 🚀 Stretch Goals

- Add card colors/labels
- Add due dates to cards, with overdue cards highlighted in red
- Support touch devices (native HTML5 drag-and-drop doesn't work on mobile by default — you'd need a library or custom touch handlers)

## 📝 Recap

You practiced the native Drag and Drop API and managing a nested data structure (columns of cards) as a single source of truth that the whole board re-renders from.
