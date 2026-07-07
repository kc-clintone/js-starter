← [Back to Course Home](../README.md) | ← [Previous: Conditionals](03-conditionals.md)

# Lesson 4 – Loops

## 🎯 Goal

Repeat code efficiently instead of copy-pasting it.

## 📖 New Concepts

### The `for` Loop

```javascript
for (let i = 0; i < 5; i++) {
    console.log(i);
}
```

This prints `0, 1, 2, 3, 4`. Let's break down the three parts:

- `let i = 0` — start counting at 0
- `i < 5` — keep looping while this is true
- `i++` — add 1 to `i` after each loop

### Looping Through Arrays

```javascript
const fruits = ["Apple", "Orange", "Banana"];

for (const fruit of fruits) {
    console.log(fruit);
}
```

This prints each fruit, one per line — no need to track an index manually.

## 🧪 Examples

```javascript
const numbers = [10, 20, 30];

for (const number of numbers) {
    console.log(number * 2);
}
// 20
// 40
// 60
```

## 🛠️ Project Step

Display every task in your `tasks` array using a loop:

```javascript
const tasks = ["Study", "Exercise", "Sleep"];

for (const task of tasks) {
    console.log(task);
}
```

## 💪 Challenge

Print numbers from 1 to 20 using a `for` loop.

## 📝 Recap

Today you learned:

- The `for` loop
- Looping through arrays with `for...of`

**Next up:** [Lesson 5 – Arrays →](05-arrays.md)
