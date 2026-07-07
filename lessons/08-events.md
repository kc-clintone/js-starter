← [Back to Course Home](../README.md) | ← [Previous: The DOM](07-the-dom.md)

# Lesson 8 – Events

## 🎯 Goal

Respond to user actions like clicks and keystrokes.

## 📖 New Concepts

Common events you'll use:

| Event | Fires when... |
|-------|----------------|
| `click` | an element is clicked |
| `submit` | a form is submitted |
| `keydown` | a key is pressed |

### Listening for Events

```javascript
button.addEventListener("click", addTask);
```

This tells the browser: "when `button` is clicked, run the `addTask` function."

## 🧪 Examples

```javascript
const button = document.querySelector("#my-button");

button.addEventListener("click", () => {
    console.log("Button was clicked!");
});
```

## 🛠️ Project Step

Update `index.html` with an input and button for adding tasks, plus buttons for each task to complete/delete it:

```html
<input id="task-input" type="text" placeholder="New task...">
<button id="add-task-btn">Add Task</button>
<ul id="task-list"></ul>
```

In `script.js`, wire up the interactions:

```javascript
const tasks = [
    { title: "Study", completed: false },
    { title: "Exercise", completed: false }
];

const taskList = document.querySelector("#task-list");
const input = document.querySelector("#task-input");
const addButton = document.querySelector("#add-task-btn");

function renderTasks() {
    taskList.innerHTML = "";

    tasks.forEach((task, index) => {
        const listItem = document.createElement("li");
        listItem.textContent = task.title;
        if (task.completed) {
            listItem.style.textDecoration = "line-through";
        }

        const completeBtn = document.createElement("button");
        completeBtn.textContent = "✓";
        completeBtn.addEventListener("click", () => {
            tasks[index].completed = !tasks[index].completed;
            renderTasks();
        });

        const deleteBtn = document.createElement("button");
        deleteBtn.textContent = "✕";
        deleteBtn.addEventListener("click", () => {
            tasks.splice(index, 1);
            renderTasks();
        });

        listItem.appendChild(completeBtn);
        listItem.appendChild(deleteBtn);
        taskList.appendChild(listItem);
    });
}

addButton.addEventListener("click", () => {
    if (input.value.trim() === "") return;
    tasks.push({ title: input.value, completed: false });
    input.value = "";
    renderTasks();
});

renderTasks();
```

Now users can add, complete, and delete tasks directly in the browser!

## 💪 Challenge

Create a button that changes the text of a paragraph when clicked.

## 📝 Recap

Today you learned:

- How to listen for events with `addEventListener`
- How to connect user actions (clicks) to changes in your data and UI

**Next up:** [Lesson 9 – Modules →](09-modules.md)
