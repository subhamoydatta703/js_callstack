# JavaScript Call Stack & API Practice 🧠🌐

This practice code explores **how JavaScript executes functions (call stack)** and handles **asynchronous API requests** using `async/await` and `axios`.  
It also includes simple DOM manipulation and event handling.

---

## 🧩 Topics Practiced

- Function execution and the **Call Stack**
- **Return values** and how nested functions execute
- **JSON parsing** and object access
- **Asynchronous programming** with `async/await`
- **API fetching** using `axios`
- **Event handling** in the DOM
- Using **`setTimeout()`** to visualize delayed execution

---

## 📜 Code Overview

### 🔹 Call Stack Practice
```js
function one() {
  console.log('This is function one');
  return 1;
}

function two() {
  console.log('This is function two');
  return one() + one();
}

function three() {
  let ans = two() + one();
  console.log('This is function three', ans);
}
