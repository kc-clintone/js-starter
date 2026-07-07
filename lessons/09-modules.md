← [Back to Course Home](../README.md) | ← [Previous: Events](08-events.md)

# Lesson 9 – Modules

## 🎯 Goal

Split a large program into smaller, organized files.

## 📖 New Concepts

As TaskFlow grows, keeping everything in one `script.js` file becomes messy. **Modules** let you split code across files and share it using `export` and `import`.

Target structure:

```
taskflow/
    index.html
    style.css
    app.js
    storage.js
    ui.js
    tasks.js
```

### Exporting

```javascript
// tasks.js
export function addTask(tasks, title) {
    tasks.push({ title, completed: false });
    return tasks;
}
```

### Importing

```javascript
// app.js
import { addTask } from "./tasks.js";
```

> ⚠️ To use modules in the browser, your `<script>` tag needs `type="module"`:
> ```html
> <script type="module" src="app.js"></script>
> ```

## 🧪 Examples

```javascript
// tasks.js
export function createTask(title) {
    return { title, completed: false };
}

// app.js
import { createTask } from "./tasks.js";

const task = createTask("Study");
console.log(task);
```

## 🛠️ Project Step

Reorganize TaskFlow into modules:

- **`tasks.js`** — functions for adding, deleting, and toggling tasks
- **`ui.js`** — functions for rendering tasks to the page
- **`storage.js`** — functions for saving/loading tasks (built in the next lesson)
- **`app.js`** — ties everything together and handles events

Update `index.html`:

```html
<script type="module" src="app.js"></script>
```

## 💪 Challenge

Move your `renderTasks` function from Lesson 8 into `ui.js`, export it, and import it into `app.js`.

## 📝 Recap

Today you learned:

- Why splitting code into modules keeps projects manageable
- How to use `export` and `import`

**Next up:** [Lesson 10 – Local Storage →](10-local-storage.md)
