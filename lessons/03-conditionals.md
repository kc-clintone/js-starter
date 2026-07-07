← [Back to Course Home](../README.md) | ← [Previous: Functions](02-functions.md)

# Lesson 3 – Conditionals

## 🎯 Goal

Teach the computer how to make decisions.

## 📖 New Concepts

### `if` Statements

```javascript
let age = 20;

if (age >= 18) {
    console.log("Adult");
}
```

### `if...else`

```javascript
let completed = false;

if (completed) {
    console.log("Task Finished");
} else {
    console.log("Task Pending");
}
```

### Comparison Operators

| Operator | Meaning |
|----------|---------|
| `>` | greater than |
| `<` | less than |
| `>=` | greater than or equal to |
| `<=` | less than or equal to |
| `===` | equal to |
| `!==` | not equal to |

> 💡 Always use `===` and `!==` in JavaScript instead of `==` and `!=` — they compare both value *and* type, which avoids confusing bugs.

### Logical Operators

| Operator | Meaning |
|----------|---------|
| `&&` | AND — both conditions must be true |
| `\|\|` | OR — at least one condition must be true |
| `!` | NOT — flips true/false |

## 🧪 Examples

```javascript
let score = 92;

if (score > 80 && score <= 100) {
    console.log("Excellent!");
} else {
    console.log("Keep Practicing!");
}
```

## 🛠️ Project Step

Add logic so that:

- If there are no tasks, print `"No Tasks Yet"`
- Otherwise, display all the tasks

```javascript
const tasks = [];

if (tasks.length === 0) {
    console.log("No Tasks Yet");
} else {
    console.log(tasks);
}
```

## 💪 Challenge

Write a check where:

- If `score` is greater than 80, print `"Excellent!"`
- Otherwise, print `"Keep Practicing!"`

## 📝 Recap

Today you learned:

- `if` and `if...else`
- Comparison operators
- Logical operators (`&&`, `||`, `!`)

**Next up:** [Lesson 4 – Loops →](04-loops.md)
