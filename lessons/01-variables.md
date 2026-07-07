← [Back to Course Home](../README.md) | ← [Previous: Setup](00-setup.md)

# Lesson 1 – Variables

## 🎯 Goal

Learn how JavaScript stores information.

## 📖 New Concepts

### What is a Variable?

A variable is a container that stores information. Think of it like a labeled box:

```
Name
--------
Alice
```

```javascript
let name = "Alice";
```

### `let` vs `const`

Use **`let`** when the value might change later:

```javascript
let score = 0;
score = 10; // this is allowed
```

Use **`const`** when the value should never change:

```javascript
const appName = "TaskFlow";
// appName = "Something else"; // ❌ this would cause an error
```

> 💡 **Tip:** Default to `const`. Only use `let` when you know the value needs to change.

### Data Types

**Strings** (text), wrapped in quotes:

```javascript
let city = "Nairobi";
```

**Numbers**:

```javascript
let age = 25;
```

**Booleans** (true or false):

```javascript
let completed = false;
```

## 🧪 Examples

```javascript
let city = "Nairobi";
let age = 25;
let completed = false;

console.log(city);
console.log(age);
console.log(completed);
```

## 🛠️ Project Step

In `script.js`, create these variables and print each one to the console:

```javascript
const appName = "TaskFlow";
let totalTasks = 0;
let appRunning = true;

console.log(appName);
console.log(totalTasks);
console.log(appRunning);
```

## 💪 Challenge

Create three variables:

- Your name
- Your favorite food
- Your age

Print all three to the console.

## 📝 Recap

Today you learned:

- Variables
- Strings, Numbers, and Booleans
- `let` and `const`

**Next up:** [Lesson 2 – Functions →](02-functions.md)
