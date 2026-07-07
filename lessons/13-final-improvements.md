← [Back to Course Home](../README.md) | ← [Previous: APIs](12-apis.md)

# Lesson 13 – Final Improvements

## 🎯 Goal

Polish TaskFlow into a finished, portfolio-ready application.

## 📖 New Concepts & Features to Add

### 🔍 Search

```javascript
searchInput.addEventListener("input", () => {
    const query = searchInput.value.toLowerCase();
    const filtered = tasks.filter(task =>
        task.title.toLowerCase().includes(query)
    );
    renderTasks(filtered);
});
```

### 🧹 Filters (e.g. show only completed tasks)

```javascript
function getVisibleTasks(filter) {
    if (filter === "completed") {
        return tasks.filter(task => task.completed);
    }
    if (filter === "active") {
        return tasks.filter(task => !task.completed);
    }
    return tasks;
}
```

### 🌙 Dark Mode

```css
body.dark-mode {
    background-color: #121212;
    color: #f0f0f0;
}
```

```javascript
darkModeToggle.addEventListener("click", () => {
    document.body.classList.toggle("dark-mode");
});
```

### 📅 Due Dates

Add a `dueDate` property to each task object:

```javascript
{ title: "Study", completed: false, dueDate: "2026-07-10" }
```

### 🔢 Task Counter

```javascript
function updateTaskCounter() {
    const remaining = tasks.filter(task => !task.completed).length;
    counterElement.textContent = `${remaining} tasks remaining`;
}
```

### 🎨 Better Styling

Take some time to improve `style.css` — spacing, fonts, colors, hover states, and responsiveness for mobile screens.

## 🛠️ Project Step

Pick as many of the features above as you can and add them to TaskFlow. There's no single "right" order — work through them one at a time, testing in the browser after each change.

## 💪 Challenge

Add one feature that wasn't listed here — something you wish TaskFlow had. Some ideas: task priorities, categories/tags, drag-and-drop reordering, or an "undo delete" button.

## 🎉 Congratulations!

You have now built a real JavaScript application — from your very first `console.log` to fetching live data from an API. That's a genuine, complete project you can show off.

## ✅ Final Project Checklist

See [CHECKLIST.md](../CHECKLIST.md) to confirm TaskFlow has everything it needs.

## 🧭 Next Steps

Here are some great projects to build next, using everything you just learned:

1. Calculator
2. Weather App
3. Expense Tracker
4. Quiz App
5. Notes App
6. Movie Search App
7. Habit Tracker
8. Pomodoro Timer
9. Kanban Board
10. Personal Portfolio

> Remember: the best way to learn programming is by building. Every project teaches you something new, and every mistake is an opportunity to improve. Keep experimenting, stay curious, and most importantly — have fun coding! 🚀

[← Back to Course Home](../README.md)
