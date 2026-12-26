---
layout: page
title: Destructuring & Spread
permalink: /javascript/destructuring-and-spread/
nav_order: 1
parent: Arrays & Objects
---

# Destructuring & Spread (`...`) — React Superpower #1

You will write destructuring and spread in **almost every single React component**.

## 1. Object Destructuring (Used for React `props`!)

```javascript
const user = { id: 1, name: "Anu", city: "Kochi" };

// Pull properties directly into variables (with default value!)
const { name, city, role = "student" } = user;
console.log(name, city, role); // "Anu" "Kochi" "student"

// Directly inside function parameters (exact React component pattern!)
const ProfileCard = ({ name, city }) => `${name} lives in ${city}`;
console.log(ProfileCard(user)); // "Anu lives in Kochi"
```

## 2. Array Destructuring (Used for React `useState`!)

```javascript
const pair = [0, () => console.log("update state")];

// Names are up to you — position matters!
const [count, setCount] = pair;
console.log(count); // 0
```

*In React, this is literally:* `const [count, setCount] = useState(0);`

## 3. Spread Operator (`...`) for **Immutable Updates**

In React, **never mutate state directly** (`user.age = 22` or `tasks.push(newTask)`). Always create a **new copy** with `...`:

```javascript
// Copy & update an object immutably
const user = { name: "Anu", age: 21, city: "Kochi" };
const updatedUser = { ...user, age: 22 };

console.log(user.age);        // 21 (original untouched!)
console.log(updatedUser.age); // 22 (brand new object!)

// Add an item to an array immutably
const tasks = ["HTML", "CSS"];
const moreTasks = [...tasks, "JavaScript"];

console.log(tasks);     // ["HTML", "CSS"]
console.log(moreTasks); // ["HTML", "CSS", "JavaScript"]
```

## 4. Rest Operator (`...rest`)

Collect remaining properties or arguments:

```javascript
const fullTask = { id: 1, title: "Learn JS", secret: "internal" };
const { secret, ...publicTask } = fullTask;

console.log(publicTask); // { id: 1, title: "Learn JS" }
```

---

## Run & Test

Save as `destructure.js` and run:

```bash
node destructure.js
```
