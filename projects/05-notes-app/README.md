← [Back to Projects](../README.md)

# Project 5: Notes App

## 🎯 Goal

Build a notes app with full CRUD (Create, Read, Update, Delete) and persistence.

## 📖 New Concepts

- Full **CRUD** pattern (you've done C/R/D in TaskFlow — this adds **U**pdate)
- Generating unique IDs (`crypto.randomUUID()`) instead of relying on array index, which breaks when items are deleted
- Editing text directly using `contenteditable`
- Auto-saving as the user types (`input` event + light debouncing)

## ✅ Features Checklist

- [ ] Create a new note
- [ ] View all notes in a grid or list
- [ ] Edit a note's title and content in place
- [ ] Delete a note
- [ ] Auto-saves to `localStorage` as you type
- [ ] Notes persist after refresh

## 🛠️ Step-by-Step Build Guide

### Step 1 — Why unique IDs matter

In TaskFlow, you deleted tasks using their array **index**. That works fine — but once you allow editing individual notes out of order, indexes get error-prone. Instead, give each note a real ID:

```javascript
function createNote() {
    return {
        id: crypto.randomUUID(),
        title: "Untitled Note",
        content: "",
        updatedAt: Date.now()
    };
}
```

### Step 2 — State + storage

```javascript
let notes = JSON.parse(localStorage.getItem("notes")) || [];

function saveNotes() {
    localStorage.setItem("notes", JSON.stringify(notes));
}
```

### Step 3 — Render notes

```javascript
const notesGrid = document.querySelector("#notes-grid");

function renderNotes() {
    notesGrid.innerHTML = "";

    notes
        .sort((a, b) => b.updatedAt - a.updatedAt)
        .forEach(note => {
            const card = document.createElement("div");
            card.className = "note-card";
            card.innerHTML = `
                <h3 contenteditable="true" data-id="${note.id}" data-field="title">${note.title}</h3>
                <p contenteditable="true" data-id="${note.id}" data-field="content">${note.content}</p>
                <button data-id="${note.id}" class="delete-btn">Delete</button>
            `;
            notesGrid.appendChild(card);
        });
}
```

### Step 4 — Editing (Update) with `contenteditable`

```javascript
notesGrid.addEventListener("input", (event) => {
    const { id, field } = event.target.dataset;
    if (!id || !field) return;

    const note = notes.find(n => n.id === id);
    note[field] = event.target.textContent;
    note.updatedAt = Date.now();
    saveNotes();
});
```

> Notice we don't call `renderNotes()` here — re-rendering on every keystroke would move the cursor and disrupt typing! We update the data silently and only re-render on structural changes (add/delete).

### Step 5 — Create and Delete

```javascript
document.querySelector("#add-note-btn").addEventListener("click", () => {
    notes.push(createNote());
    saveNotes();
    renderNotes();
});

notesGrid.addEventListener("click", (event) => {
    if (event.target.classList.contains("delete-btn")) {
        const id = event.target.dataset.id;
        notes = notes.filter(note => note.id !== id);
        saveNotes();
        renderNotes();
    }
});

renderNotes();
```

## 💪 Challenge

Add a "last edited X minutes ago" label to each note, updating live using `note.updatedAt`.

## 🚀 Stretch Goals

- Add note search (like TaskFlow's search)
- Add color labels/tags for notes
- Add a "pin to top" feature

## 📝 Recap

You practiced full CRUD, why unique IDs beat array indexes once editing is involved, and how to update data without disrupting the DOM while a user is actively typing.
