← [Back to Course Home](../README.md) | ← [Previous: Local Storage](10-local-storage.md)

# Lesson 11 – Async JavaScript

## 🎯 Goal

Understand code that takes time to complete.

## 📖 New Concepts

Some tasks (like fetching data from the internet) don't finish instantly. JavaScript handles this with:

- **Promises** — an object representing a value that will be available *eventually*
- **`async`** — marks a function as asynchronous
- **`await`** — pauses execution until a Promise finishes, without freezing the whole page

### Why This Matters

Without async handling, your app would freeze while waiting for slow operations (like a network request). `async`/`await` lets JavaScript keep working while it waits.

## 🧪 Examples

```javascript
async function getData() {
    console.log("Fetching...");
    // imagine this takes 2 seconds
    console.log("Done!");
}

getData();
```

A more realistic shape, using `await` with a Promise-returning function:

```javascript
function wait(seconds) {
    return new Promise(resolve => setTimeout(resolve, seconds * 1000));
}

async function delayedGreeting() {
    console.log("Waiting...");
    await wait(2);
    console.log("Hello, 2 seconds later!");
}

delayedGreeting();
```

## 🛠️ Project Step

Prepare TaskFlow for talking to an API by writing an empty `async` function you'll fill in next lesson:

```javascript
// tasks.js
export async function importTasksFromAPI() {
    // We'll fetch real data here in Lesson 12
}
```

## 💪 Challenge

Write an `async` function called `countdown` that logs `"3"`, waits one second, logs `"2"`, waits one second, logs `"1"`, waits one second, then logs `"Go!"`. (Hint: reuse the `wait()` helper above.)

## 📝 Recap

Today you learned:

- Why some code takes time to run
- Promises, `async`, and `await`
- How to write a function that pauses without freezing the app

**Next up:** [Lesson 12 – APIs →](12-apis.md)
