---
layout: page
title: Arrays & Objects
permalink: /javascript/arrays-and-objects/
nav_order: 5
has_children: true
---

# Arrays & Objects

Almost all data in frontend apps (and JSON returned by **FastAPI**) is made of **arrays** and **objects**.

## Object Basics

```javascript
const user = {
  id: 1,
  name: "Anu Menon",
  role: "student",
  skills: ["HTML", "CSS", "JavaScript"],
};

console.log(user.name);       // "Anu Menon"
console.log(user["role"]);    // "student"
console.log(user.skills[0]);  // "HTML"
```

## Property Shorthand

When a variable name matches the object key name, write it once:

```javascript
const title = "Learn React";
const done = false;

const task = { title, done }; // Same as { title: title, done: done }
console.log(task);
```

## Optional Chaining (`?.`)

Safely read nested properties from API data without crashing if something is `null` or `undefined`:

```javascript
const apiUser = { id: 1, name: "Anu" };

// Without ?. this crashes: TypeError: Cannot read properties of undefined
console.log(apiUser.address?.city);           // undefined (safe!)
console.log(apiUser.address?.city ?? "Kochi"); // "Kochi" (fallback!)
```

## Arrays of Objects (The Shape of API Data)

```javascript
const tasks = [
  { id: 1, title: "Setup FastAPI", done: true },
  { id: 2, title: "Learn JavaScript", done: false },
];

console.log(tasks.length);     // 2
console.log(tasks[1].title);   // "Learn JavaScript"
```

Next, learn the **two biggest React superpowers**: [Destructuring & Spread]({{ '/javascript/destructuring-and-spread/' | relative_url }}) and [Array Methods (`map`, `filter`, `find`)]({{ '/javascript/array-methods-for-react/' | relative_url }}).

## Run & Test

Save as `data.js` and run:

```bash
node data.js
```
