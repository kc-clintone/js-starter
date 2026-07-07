← [Back to Course Home](../README.md) | ← [Previous: Objects](06-objects.md)

# Lesson 7 – The DOM

## 🎯 Goal

Make JavaScript change what appears on a web page.

## 📖 New Concepts

The **DOM** (Document Object Model) is the browser's representation of your HTML page as objects that JavaScript can read and change.

### Key Tools

| Method/Property | What it does |
|------------------|---------------|
| `document.querySelector()` | finds an element on the page |
| `createElement()` | creates a brand-new HTML element |
| `appendChild()` | adds an element into the page |
| `textContent` | reads or sets an element's text |
| `innerHTML` | reads or sets an element's HTML content |

## 🧪 Examples

```javascript
const heading = document.querySelector("h1");
heading.textContent = "TaskFlow";
```

Creating a new element and adding it to the page:

```javascript
const listItem = document.createElement("li");
listItem.textContent = "Study";
document.querySelector("ul").appendChild(listItem);
```

## 🛠️ Project Step

Update `index.html` to include a place to show your tasks:

```html
<h1>TaskFlow</h1>
<ul id="task-list"></ul>
```

Then, in `script.js`, display all tasks on the page:

```javascript
const tasks = [
    { title: "Study", completed: false },
    { title: "Exercise", completed: false }
];

const taskList = document.querySelector("#task-list");

for (const task of tasks) {
    const listItem = document.createElement("li");
    listItem.textContent = task.title;
    taskList.appendChild(listItem);
}
```

Refresh the page — you should see your tasks listed!

## 💪 Challenge

Change the page's `<title>` tag using JavaScript (hint: `document.title = "..."`).

## 📝 Recap

Today you learned:

- What the DOM is
- How to select, create, and modify HTML elements from JavaScript
- How to render your `tasks` array onto the actual web page

**Next up:** [Lesson 8 – Events →](08-events.md)
