← [Back to Projects](../README.md)

# Project 10: Personal Portfolio

## 🎯 Goal

Build and **deploy** a personal portfolio site — the project you'll actually show to employers or clients.

## 📖 New Concepts

- Writing **semantic HTML** (`<header>`, `<section>`, `<nav>`, `<footer>`) instead of just `<div>` everywhere
- Responsive CSS with Flexbox/Grid and media queries (no JS needed for this part)
- Small interactive touches: mobile nav toggle, smooth scrolling, dark mode, simple form validation
- **Deploying** a static site for free (GitHub Pages)

This project is intentionally more design/HTML/CSS-heavy than the others — real portfolios are judged on first impressions as much as code.

## ✅ Features Checklist

- [ ] Hero section (your name, title, short intro)
- [ ] About section
- [ ] Projects section (link to TaskFlow and any other projects from this course!)
- [ ] Contact section with a simple validated form
- [ ] Mobile-responsive navigation
- [ ] Deployed live on GitHub Pages

## 🛠️ Step-by-Step Build Guide

### Step 1 — Semantic HTML skeleton

```html
<header>
    <nav>
        <div class="logo">Your Name</div>
        <button id="nav-toggle" aria-label="Toggle navigation">☰</button>
        <ul id="nav-links">
            <li><a href="#about">About</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>

<section id="hero">
    <h1>Hi, I'm Your Name 👋</h1>
    <p>I build things with JavaScript.</p>
</section>

<section id="about"> ... </section>
<section id="projects"> ... </section>
<section id="contact"> ... </section>

<footer>
    <p>&copy; 2026 Your Name. Built with HTML, CSS &amp; JavaScript.</p>
</footer>
```

### Step 2 — Mobile navigation toggle

```javascript
const navToggle = document.querySelector("#nav-toggle");
const navLinks = document.querySelector("#nav-links");

navToggle.addEventListener("click", () => {
    navLinks.classList.toggle("open");
});
```

```css
@media (max-width: 600px) {
    #nav-links {
        display: none;
        flex-direction: column;
    }
    #nav-links.open {
        display: flex;
    }
}
```

### Step 3 — Smooth scrolling for nav links

```css
html {
    scroll-behavior: smooth;
}
```

That's it — pure CSS, no JS required! Sometimes the simplest solution is the best one.

### Step 4 — Contact form validation

```javascript
const form = document.querySelector("#contact-form");

form.addEventListener("submit", (event) => {
    event.preventDefault();

    const email = form.querySelector("#email").value;
    const message = form.querySelector("#message").value;
    const statusEl = document.querySelector("#form-status");

    if (!email.includes("@")) {
        statusEl.textContent = "Please enter a valid email address.";
        return;
    }

    if (message.trim().length < 10) {
        statusEl.textContent = "Message should be at least 10 characters.";
        return;
    }

    statusEl.textContent = "Thanks! I'll get back to you soon.";
    form.reset();

    // Note: to actually send this somewhere, you'd need a backend or a
    // service like Formspree — that's outside the scope of this project.
});
```

### Step 5 — Deploy to GitHub Pages

1. Push this project folder to its own GitHub repository (or a `docs/` folder / `gh-pages` branch of an existing one).
2. In the repo, go to **Settings → Pages**.
3. Under "Source," choose the branch and folder containing your `index.html`.
4. Save — GitHub will give you a live URL like `https://your-username.github.io/portfolio/`.

Put that link at the top of your portfolio's own README and in your résumé!

## 💪 Challenge

Add a dark mode toggle (reuse the pattern from TaskFlow's Lesson 13) and remember the user's preference with `localStorage`.

## 🚀 Stretch Goals

- Add subtle scroll-triggered animations (`IntersectionObserver`)
- Add a downloadable PDF résumé link
- Add real project screenshots and short case-study write-ups for each project in this course

## 📝 Recap

You practiced semantic HTML, responsive design without JavaScript where possible, simple form validation, and — importantly — actually shipping a project live on the internet.
