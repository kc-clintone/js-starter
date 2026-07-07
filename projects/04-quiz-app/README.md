← [Back to Projects](../README.md)

# Project 4: Quiz App

## 🎯 Goal

Build a multiple-choice quiz that tracks the user's score and shows a results screen at the end.

## 📖 New Concepts

- Storing structured data as an **array of question objects**
- Tracking progress (current question index) and score as app state
- Conditionally showing/hiding sections of the UI ("screens")
- Basic timers per question (optional, using `setTimeout`)

## ✅ Features Checklist

- [ ] Shows one question at a time with multiple-choice answers
- [ ] Highlights correct/incorrect answer after selection
- [ ] Tracks score across all questions
- [ ] Shows a "Next Question" button
- [ ] Shows a final results screen with score out of total
- [ ] "Restart Quiz" button

## 🛠️ Step-by-Step Build Guide

### Step 1 — Question data

```javascript
const questions = [
    {
        question: "Which company created JavaScript?",
        answers: ["Microsoft", "Netscape", "Apple", "Google"],
        correctIndex: 1
    },
    {
        question: "Which keyword declares a constant?",
        answers: ["let", "var", "const", "static"],
        correctIndex: 2
    },
    {
        question: "What does DOM stand for?",
        answers: ["Document Object Model", "Data Object Method", "Display Object Mode", "Document Order Map"],
        correctIndex: 0
    }
];
```

### Step 2 — App state

```javascript
let currentQuestionIndex = 0;
let score = 0;

const questionEl = document.querySelector("#question");
const answersEl = document.querySelector("#answers");
const nextBtn = document.querySelector("#next-btn");
const resultsEl = document.querySelector("#results");
const quizEl = document.querySelector("#quiz");
```

### Step 3 — Render the current question

```javascript
function renderQuestion() {
    nextBtn.disabled = true;
    const current = questions[currentQuestionIndex];
    questionEl.textContent = current.question;
    answersEl.innerHTML = "";

    current.answers.forEach((answer, index) => {
        const button = document.createElement("button");
        button.textContent = answer;
        button.addEventListener("click", () => selectAnswer(index, button));
        answersEl.appendChild(button);
    });
}
```

### Step 4 — Handle answer selection

```javascript
function selectAnswer(selectedIndex, button) {
    const current = questions[currentQuestionIndex];
    const allButtons = answersEl.querySelectorAll("button");

    allButtons.forEach(btn => btn.disabled = true);

    if (selectedIndex === current.correctIndex) {
        button.classList.add("correct");
        score++;
    } else {
        button.classList.add("incorrect");
        allButtons[current.correctIndex].classList.add("correct");
    }

    nextBtn.disabled = false;
}
```

### Step 5 — Move to the next question or show results

```javascript
nextBtn.addEventListener("click", () => {
    currentQuestionIndex++;

    if (currentQuestionIndex < questions.length) {
        renderQuestion();
    } else {
        showResults();
    }
});

function showResults() {
    quizEl.classList.add("hidden");
    resultsEl.classList.remove("hidden");
    resultsEl.innerHTML = `
        <h2>You scored ${score} / ${questions.length}</h2>
        <button id="restart-btn">Restart Quiz</button>
    `;

    document.querySelector("#restart-btn").addEventListener("click", () => {
        currentQuestionIndex = 0;
        score = 0;
        resultsEl.classList.add("hidden");
        quizEl.classList.remove("hidden");
        renderQuestion();
    });
}

renderQuestion();
```

## 💪 Challenge

Add a 15-second timer per question. If time runs out, automatically mark it as incorrect and move on (hint: `setTimeout` + `clearTimeout`).

## 🚀 Stretch Goals

- Load questions from a public trivia API like [Open Trivia DB](https://opentdb.com/) instead of a hardcoded array
- Add difficulty levels
- Show a review screen listing every question with the user's answer vs. the correct one

## 📝 Recap

You practiced managing multi-screen app state (quiz vs. results), rendering dynamic UI from an array of objects, and building a scoring system.
