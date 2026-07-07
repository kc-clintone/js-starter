← [Back to Course Home](../README.md) | ← [Previous: Variables](01-variables.md)

# Lesson 2 – Functions

## 🎯 Goal

Learn how to reuse code.

## 📖 New Concepts

Instead of writing the same code repeatedly, place it inside a **function**.

```javascript
function greet() {
    console.log("Hello!");
}
```

Call it by adding parentheses:

```javascript
greet();
```

Output:

```
Hello!
```

### Parameters

Functions can receive information through **parameters**:

```javascript
function greet(name) {
    console.log("Hello " + name);
}

greet("John");
```

Output:

```
Hello John
```

### Returning Values

A function can hand back a result using `return`:

```javascript
function add(a, b) {
    return a + b;
}

let answer = add(5, 7);
console.log(answer); // 12
```

### Arrow Functions

A shorter way to write functions:

```javascript
const add = (a, b) => a + b;
```

## 🧪 Examples

```javascript
function multiply(a, b) {
    return a * b;
}

console.log(multiply(3, 4)); // 12

const square = (n) => n * n;
console.log(square(5)); // 25
```

## 🛠️ Project Step

In `script.js`, create and call this function:

```javascript
function displayWelcome() {
    console.log("Welcome to TaskFlow!");
}

displayWelcome();
```

## 💪 Challenge

Create a function that greets any person by name. Calling it with different names should produce output like:

```
Hello Sarah!
Hello David!
Hello Alex!
```

## 📝 Recap

Today you learned:

- Functions
- Parameters
- Return values
- Arrow functions

**Next up:** [Lesson 3 – Conditionals →](03-conditionals.md)
