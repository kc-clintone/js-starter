← [Back to Course Home](../README.md) | ← [Previous: Loops](04-loops.md)

# Lesson 5 – Arrays

## 🎯 Goal

Learn how to store multiple values in a single variable.

## 📖 New Concepts

An **array** is an ordered list of values:

```javascript
const tasks = [
    "Study",
    "Exercise",
    "Sleep"
];
```

### Useful Array Methods

| Method | What it does |
|--------|---------------|
| `push()` | adds an item to the end |
| `pop()` | removes the last item |
| `shift()` | removes the first item |
| `unshift()` | adds an item to the start |
| `includes()` | checks if a value exists |
| `find()` | returns the first matching item |
| `filter()` | returns all matching items |
| `map()` | transforms every item into something new |

## 🧪 Examples

```javascript
const tasks = ["Study", "Exercise", "Sleep"];

tasks.push("Cook");
console.log(tasks); // ["Study", "Exercise", "Sleep", "Cook"]

console.log(tasks.includes("Sleep")); // true

const longTasks = tasks.filter(task => task.length > 5);
console.log(longTasks); // ["Exercise"]
```

## 🛠️ Project Step

Allow users to add new tasks to the array:

```javascript
const tasks = ["Study", "Exercise", "Sleep"];

function addTask(taskName) {
    tasks.push(taskName);
    console.log(tasks);
}

addTask("Cook");
```

## 💪 Challenge

Create an array containing five of your favorite movies, and print each one using a loop.

## 📝 Recap

Today you learned:

- What arrays are
- Common array methods: `push`, `pop`, `shift`, `unshift`, `includes`, `find`, `filter`, `map`

**Next up:** [Lesson 6 – Objects →](06-objects.md)
