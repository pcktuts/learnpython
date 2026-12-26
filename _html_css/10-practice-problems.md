---
layout: page
title: Practice Problems
permalink: /html-css/practice-problems/
nav_order: 15
---

# Practice Problems (HTML & CSS)

Try building each exercise inside a local `index.html` + `style.css` before opening the solution. Always resize your browser window to test mobile widths!

---

## Problem 1: Centered Profile Card
Create a card centered horizontally on the page with:
* Max width of `320px`
* A circular avatar image (`border-radius: 50%`)
* Name, short bio, and a **Follow** button with a `:hover` color change
* Clean padding, subtle border, rounded corners, and soft shadow

<details markdown="1">
<summary>Show Solution</summary>

```html
<article class="profile-card">
  <img src="https://placehold.co/120x120" alt="Anu Menon avatar">
  <h2>Anu Menon</h2>
  <p>Learning HTML, CSS, and Python.</p>
  <button type="button">Follow</button>
</article>
```

```css
* {
  box-sizing: border-box;
}

.profile-card {
  width: 90%;
  max-width: 320px;
  margin: 3rem auto;
  padding: 2rem;
  text-align: center;
  border: 1px solid #e5e7eb;
  border-radius: 14px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.06);
  font-family: system-ui, sans-serif;
}

.profile-card img {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  object-fit: cover;
  margin: 0 auto 1rem;
  display: block;
}

.profile-card button {
  background-color: #2563eb;
  color: #ffffff;
  border: none;
  border-radius: 8px;
  padding: 0.6rem 1.5rem;
  cursor: pointer;
}

.profile-card button:hover {
  background-color: #1d4ed8;
}
```

</details>

---

## Problem 2: Responsive Flexbox Navbar
Build a header with a logo on the left and 3 links (`Home`, `About`, `Contact`) on the right on tablet/desktop (`>= 768px`), and neatly **stacked vertically** on mobile.

<details markdown="1">
<summary>Show Solution</summary>

```html
<header class="navbar">
  <a class="logo" href="#">LPM</a>
  <nav class="links">
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
  </nav>
</header>
```

```css
.navbar {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem 1.5rem;
  background-color: #111827;
}

.navbar a {
  color: #ffffff;
  text-decoration: none;
}

.links {
  display: flex;
  gap: 1.25rem;
}

@media (min-width: 768px) {
  .navbar {
    flex-direction: row;
    justify-content: space-between;
  }
}
```

</details>

---

## Problem 3: Auto-Responsive Photo Gallery (CSS Grid)
Display 6 images in a gallery that automatically fits as many columns as possible with a minimum card width of `220px` and a `1rem` gap — **without** using any `@media` query.

<details markdown="1">
<summary>Show Solution</summary>

```html
<div class="gallery">
  <img src="https://placehold.co/400x300?text=1" alt="Gallery item 1">
  <img src="https://placehold.co/400x300?text=2" alt="Gallery item 2">
  <img src="https://placehold.co/400x300?text=3" alt="Gallery item 3">
  <img src="https://placehold.co/400x300?text=4" alt="Gallery item 4">
  <img src="https://placehold.co/400x300?text=5" alt="Gallery item 5">
  <img src="https://placehold.co/400x300?text=6" alt="Gallery item 6">
</div>
```

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
  padding: 1rem;
}

.gallery img {
  width: 100%;
  height: auto;
  display: block;
  border-radius: 10px;
}
```

</details>

---

## Problem 4: 3-Tier Pricing Cards
Build 3 pricing cards (**Free**, **Pro**, **Team**) side by side on desktop and stacked on mobile. Highlight the **Pro** card with a thicker colored border.

<details markdown="1">
<summary>Show Solution</summary>

```html
<section class="pricing">
  <div class="plan">
    <h3>Free</h3>
    <p class="price">₹0</p>
    <ul>
      <li>Basic Lessons</li>
      <li>Community Forum</li>
    </ul>
  </div>
  <div class="plan featured">
    <h3>Pro</h3>
    <p class="price">₹499/mo</p>
    <ul>
      <li>All Courses</li>
      <li>Live Q&amp;A Sessions</li>
    </ul>
  </div>
  <div class="plan">
    <h3>Team</h3>
    <p class="price">₹1,999/mo</p>
    <ul>
      <li>5 Student Seats</li>
      <li>Mentor Support</li>
    </ul>
  </div>
</section>
```

```css
.pricing {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.25rem;
  max-width: 900px;
  margin: 2rem auto;
  padding: 0 1rem;
}

.plan {
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: 1.5rem;
}

.plan.featured {
  border: 2px solid #2563eb;
  box-shadow: 0 8px 20px rgba(37, 99, 235, 0.12);
}

.price {
  font-size: 1.75rem;
  font-weight: 700;
  margin: 0.5rem 0 1rem;
}
```

</details>

---

## Problem 5: Mobile-First Two-Column About Section
Create an **About** section with an image and text side by side on desktop (`>= 768px`), and stacked with the image on top on mobile.

<details markdown="1">
<summary>Show Solution</summary>

```html
<section class="about">
  <img src="https://placehold.co/500x350" alt="Students coding together">
  <div class="about-text">
    <h2>About Our Class</h2>
    <p>We teach programming step by step with hands-on projects and clear examples.</p>
  </div>
</section>
```

```css
.about {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
  align-items: center;
  width: 90%;
  max-width: 960px;
  margin: 3rem auto;
}

.about img {
  width: 100%;
  height: auto;
  display: block;
  border-radius: 12px;
}

@media (min-width: 768px) {
  .about {
    grid-template-columns: 1fr 1fr;
    gap: 2.5rem;
  }
}
```

</details>
