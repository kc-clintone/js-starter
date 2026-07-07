← [Back to Course Home](../README.md) | ← [Previous: Async JavaScript](11-async-javascript.md)

# Lesson 12 – APIs

## 🎯 Goal

Get information from the internet and bring it into your app.

## 📖 New Concepts

An **API** (Application Programming Interface) lets your app request data from another service. In the browser, you request that data using `fetch()`.

```javascript
fetch("https://jsonplaceholder.typicode.com/todos")
    .then(response => response.json())
    .then(data => console.log(data));
```

Using `async`/`await` instead (cleaner to read):

```javascript
async function getTodos() {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos");
    const data = await response.json();
    console.log(data);
}

getTodos();
```

## 🧪 Examples

```javascript
async function getFirstFiveTodos() {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos");
    const data = await response.json();
    console.log(data.slice(0, 5));
}

getFirstFiveTodos();
```

## 🛠️ Project Step

Fill in the `importTasksFromAPI` function from Lesson 11, and hook it up to a button:

```javascript
// tasks.js
export async function importTasksFromAPI() {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos");
    const data = await response.json();

    // Convert the API's shape into TaskFlow's task shape
    return data.slice(0, 10).map(item => ({
        title: item.title,
        completed: item.completed
    }));
}
```

```javascript
// app.js
import { importTasksFromAPI } from "./tasks.js";

importButton.addEventListener("click", async () => {
    const importedTasks = await importTasksFromAPI();
    tasks.push(...importedTasks);
    saveTasks(tasks);
    renderTasks();
});
```

Add the button to `index.html`:

```html
<button id="import-btn">Import Tasks from API</button>
```

```javascript
const importButton = document.querySelector("#import-btn");
```

## 💪 Challenge

After importing, print only the **completed** tasks to the console (hint: use `.filter()` from Lesson 5).

## 📝 Recap

Today you learned:

- What an API is
- How to use `fetch()` to request data
- How to combine `async`/`await` with `fetch()` to bring external data into TaskFlow

**Next up:** [Lesson 13 – Final Improvements →](13-final-improvements.md)
