---
layout: page
title: Functions & Arrow Functions
permalink: /javascript/functions-and-arrows/
nav_order: 4
---

# Functions, Arrow Functions & Callbacks

Every modern React component, event handler, and `.map()` callback is a **function** (usually an arrow function).

## 1. Function Declaration vs Arrow Function

```javascript
// Traditional declaration
function add(a, b) {
  return a + b;
}

// Arrow function (block body)
const multiply = (a, b) => {
  return a * b;
};

// Arrow function (implicit return — single expression!)
const double = (n) => n * 2;

console.log(add(2, 3));      // 5
console.log(multiply(3, 4)); // 12
console.log(double(5));      // 10
```

### Gotcha: Returning an Object with Implicit Return

Wrap the object in parentheses `({ ... })` so JavaScript doesn't confuse `{}` with a function body:

```javascript
const makeTask = (title) => ({ title, done: false });

console.log(makeTask("Learn React")); // { title: "Learn React", done: false }
```

## 2. Default Parameters

```javascript
const greet = (name = "Student") => `Hello, ${name}!`;

console.log(greet("Anu")); // "Hello, Anu!"
console.log(greet());      // "Hello, Student!"
```

## 3. Callbacks (Passing Functions as Arguments)

A **callback** is a function passed into another function to be called later — used everywhere in event handlers (`onClick={() => ...}`), timers, and array methods:

```javascript
const runWithLog = (fn, value) => {
  console.log("Running function...");
  return fn(value);
};

console.log(runWithLog((x) => x + 10, 5)); // 15
```

## 4. Brief Intro to Closures

A function remembers variables from where it was created — that's why React event handlers inside a component can read the component's state:

```javascript
const createCounter = () => {
  let count = 0;
  return () => {
    count += 1;
    return count;
  };
};

const inc = createCounter();
console.log(inc()); // 1
console.log(inc()); // 2
```

---

## Run & Test

Save as `functions.js` and run:

```bash
node functions.js
```
