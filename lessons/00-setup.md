← [Back to Course Home](../README.md)

# Lesson 0 – Setting Up Your Environment

## 🎯 Goal

Prepare your computer for JavaScript development.

## 📖 New Concepts

- Installing Visual Studio Code
- Creating project folders
- Understanding the roles of HTML, CSS, and JavaScript
- Opening Developer Tools
- Using the Console

### HTML, CSS, and JavaScript — what does each one do?

Think of a web page like a house:

- **HTML** is the structure — the walls, rooms, and doors.
- **CSS** is the decoration — paint, furniture, style.
- **JavaScript** is the electricity — it makes things move, react, and function.

## 🧪 Examples

### Your First JavaScript

Open your browser, right-click anywhere on a page, and choose **Inspect** (or press `F12`). Click the **Console** tab, then type:

```javascript
console.log("Hello, JavaScript!");
```

Press Enter. You should see:

```
Hello, JavaScript!
```

Congratulations — you just ran your first JavaScript program!

## 🛠️ Project Step

Create the TaskFlow project folder with this structure, and open it in VS Code:

```
taskflow/
    index.html
    style.css
    script.js
```

You can create these files however you like — through VS Code's Explorer panel, or via the terminal:

```bash
mkdir taskflow
cd taskflow
touch index.html style.css script.js
```

Add this basic starter to `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>TaskFlow</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>TaskFlow</h1>

    <script src="script.js"></script>
</body>
</html>
```

Open `index.html` in your browser, then open the Console. You shouldn't see any errors yet — just a blank console, ready for you to use.

## 💪 Challenge

In `script.js`, print your name in the console:

```javascript
console.log("My name is ...");
```

Refresh the page and check the console to confirm it printed.

## 📝 Recap

Today you learned:

- How JavaScript runs in the browser
- How to use VS Code to organize a project
- How to open and use the browser console

**Next up:** [Lesson 1 – Variables →](01-variables.md)
