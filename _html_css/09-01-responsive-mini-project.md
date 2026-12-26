---
layout: page
title: Responsive Portfolio Page
permalink: /html-css/responsive-portfolio/
nav_order: 1
parent: Responsive Design
---

# Mini Project: Responsive Portfolio Page

Combine everything you learned — semantic HTML, box model, Flexbox, CSS Grid, and mobile-first media queries — into one clean portfolio page.

Create a new folder with two files: **`index.html`** and **`style.css`**.

## 1. `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Anu Menon — Beginner Web Developer</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container navbar">
      <a href="#" class="logo">Anu Menon</a>
      <nav aria-label="Primary" class="nav-links">
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-content">
        <h1>Hi, I build clean, responsive websites.</h1>
        <p>Learning HTML, CSS, and Python step by step with LPM Tutorials.</p>
        <a href="#projects" class="btn">View My Work</a>
      </div>
    </section>

    <section id="skills" class="section container">
      <h2>Skills</h2>
      <div class="card-grid">
        <article class="card">
          <h3>Semantic HTML</h3>
          <p>Accessible structure using clean HTML5 landmarks, tables, and forms.</p>
        </article>
        <article class="card">
          <h3>Modern CSS</h3>
          <p>Typography, colors, Box Model, Flexbox, and CSS Grid layouts.</p>
        </article>
        <article class="card">
          <h3>Responsive Design</h3>
          <p>Mobile-first pages that adapt smoothly from phones to desktops.</p>
        </article>
      </div>
    </section>

    <section id="projects" class="section section-alt">
      <div class="container">
        <h2>Projects</h2>
        <div class="card-grid">
          <article class="card">
            <h3>Student Profile Card</h3>
            <p>Centered profile card styled with padding, shadows, and rounded corners.</p>
          </article>
          <article class="card">
            <h3>Course Pricing Grid</h3>
            <p>Three-column responsive pricing cards using CSS Grid and <code>minmax()</code>.</p>
          </article>
          <article class="card">
            <h3>Contact Form</h3>
            <p>Accessible contact form with native HTML5 validation attributes.</p>
          </article>
        </div>
      </div>
    </section>

    <section id="contact" class="section container">
      <h2>Contact Me</h2>
      <form class="contact-form" action="#" method="post">
        <div>
          <label for="name">Name</label>
          <input type="text" id="name" name="name" placeholder="Your name" required>
        </div>
        <div>
          <label for="email">Email</label>
          <input type="email" id="email" name="email" placeholder="you@example.com" required>
        </div>
        <div>
          <label for="message">Message</label>
          <textarea id="message" name="message" rows="4" placeholder="Say hello..." required></textarea>
        </div>
        <button type="submit" class="btn">Send Message</button>
      </form>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>&copy; 2026 Anu Menon. Built with HTML &amp; CSS.</p>
    </div>
  </footer>
</body>
</html>
```

## 2. `style.css`

```css
/* Reset & base styles */
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #1f2937;
  background-color: #ffffff;
}

img {
  max-width: 100%;
  height: auto;
  display: block;
}

.container {
  width: 90%;
  max-width: 1050px;
  margin: 0 auto;
}

/* Header & Navigation (mobile-first: stacked) */
.site-header {
  background-color: #111827;
  color: #ffffff;
  padding: 1rem 0;
}

.navbar {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
}

.site-header a {
  color: #ffffff;
  text-decoration: none;
}

.logo {
  font-size: 1.25rem;
  font-weight: 700;
}

.nav-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1.25rem;
}

.nav-links a:hover {
  color: #93c5fd;
}

/* Hero */
.hero {
  background: linear-gradient(135deg, #eff6ff, #e0e7ff);
  padding: 4rem 0;
  text-align: center;
}

.hero h1 {
  font-size: clamp(1.85rem, 4.5vw, 3rem);
  line-height: 1.2;
  margin: 0 0 1rem;
}

.hero p {
  font-size: clamp(1rem, 1.8vw, 1.2rem);
  color: #4b5563;
  max-width: 600px;
  margin: 0 auto 1.75rem;
}

/* Button */
.btn {
  display: inline-block;
  background-color: #2563eb;
  color: #ffffff;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  text-decoration: none;
  cursor: pointer;
}

.btn:hover {
  background-color: #1d4ed8;
}

/* Sections & Cards */
.section {
  padding: 3.5rem 0;
}

.section-alt {
  background-color: #f9fafb;
}

.section h2 {
  font-size: 1.75rem;
  margin: 0 0 1.5rem;
  text-align: center;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.25rem;
}

.card {
  background-color: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
}

.card h3 {
  margin-top: 0;
}

/* Contact Form */
.contact-form {
  max-width: 520px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.contact-form label {
  display: block;
  font-weight: 600;
  margin-bottom: 0.35rem;
}

.contact-form input,
.contact-form textarea {
  width: 100%;
  padding: 0.65rem 0.75rem;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font: inherit;
}

/* Footer */
.site-footer {
  background-color: #111827;
  color: #d1d5db;
  text-align: center;
  padding: 1.5rem 0;
  font-size: 0.9rem;
}

/* Tablet and Desktop */
@media (min-width: 768px) {
  .navbar {
    flex-direction: row;
    justify-content: space-between;
  }

  .hero {
    padding: 5.5rem 0;
  }
}
```

## Challenge Ideas
1. Add your own profile photo inside the hero section using Flexbox (`flex-direction: column` on mobile, `row` on desktop).
2. Add a second accent color for links and hover states using CSS variables (`:root { --primary: #2563eb; }`).
3. Create a separate `about.html` page reusing the exact same `style.css`.
