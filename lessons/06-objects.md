← [Back to Course Home](../README.md) | ← [Previous: Arrays](05-arrays.md)

# Lesson 6 – Objects

## 🎯 Goal

Store related pieces of information together.

## 📖 New Concepts

An **object** groups related data using key-value pairs:

```javascript
const task = {
    title: "Study",
    completed: false
};
```

### Accessing Properties

```javascript
console.log(task.title); // "Study"
```

### Updating Properties

```javascript
task.completed = true;
```

## 🧪 Examples

```javascript
const task = {
    title: "Exercise",
    completed: false
};

console.log(task.title);       // "Exercise"
task.completed = true;
console.log(task.completed);   // true
```

## 🛠️ Project Step

Right now your tasks are just plain strings:

```javascript
const tasks = ["Study", "Exercise"];
```

Upgrade each task to an **object**, so you can track more than just the name:

```javascript
const tasks = [
    {
        title: "Study",
        completed: false
    },
    {
        title: "Exercise",
        completed: false
    }
];
```

This is a big step for TaskFlow — now every task can carry a `completed` status alongside its title, and later on we can add more properties (like due dates).

## 💪 Challenge

Create an object describing yourself, with at least three properties (e.g. `name`, `age`, `favoriteFood`). Print each property to the console.

## 📝 Recap

Today you learned:

- Objects and key-value pairs
- Accessing and updating object properties
- Why grouping related data (like a task's title *and* status) into one object is powerful

**Next up:** [Lesson 7 – The DOM →](07-the-dom.md)
