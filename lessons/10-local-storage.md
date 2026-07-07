← [Back to Course Home](../README.md) | ← [Previous: Modules](09-modules.md)

# Lesson 10 – Local Storage

## 🎯 Goal

Save data so it survives a page refresh.

## 📖 New Concepts

`localStorage` lets you save data in the browser, but it only stores **strings**. To store objects/arrays, convert them to and from text using `JSON`:

| Method | What it does |
|--------|---------------|
| `localStorage.setItem(key, value)` | saves a value |
| `localStorage.getItem(key)` | retrieves a value |
| `JSON.stringify(obj)` | converts an object/array into a string |
| `JSON.parse(str)` | converts a string back into an object/array |

## 🧪 Examples

```javascript
const tasks = [{ title: "Study", completed: false }];

// Save
localStorage.setItem("tasks", JSON.stringify(tasks));

// Load
const savedTasks = JSON.parse(localStorage.getItem("tasks"));
console.log(savedTasks);
```

## 🛠️ Project Step

Create `storage.js`:

```javascript
// storage.js
export function saveTasks(tasks) {
    localStorage.setItem("tasks", JSON.stringify(tasks));
}

export function loadTasks() {
    const saved = localStorage.getItem("tasks");
    return saved ? JSON.parse(saved) : [];
}
```

In `app.js`, load tasks on startup and save them after every change:

```javascript
import { saveTasks, loadTasks } from "./storage.js";

let tasks = loadTasks();

// ... after adding/deleting/completing a task:
saveTasks(tasks);
```

Now refresh the page — your tasks should still be there!

## 💪 Challenge

Save your favorite color to `localStorage`, refresh the page, and load it back into the console.

## 📝 Recap

Today you learned:

- What `localStorage` is and why it's useful
- How to convert objects/arrays to and from strings with `JSON.stringify` and `JSON.parse`
- How to make TaskFlow's tasks persist between sessions

**Next up:** [Lesson 11 – Async JavaScript →](11-async-javascript.md)
