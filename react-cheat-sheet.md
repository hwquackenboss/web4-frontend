# React.js Cheat Sheet

## 1. Basic Setup

```jsx
import React from "react";
```

### Functional Component

```jsx
function Hello() {
  return <h1>Hello World</h1>;
}

export default Hello;
```

### Arrow Function Component

```jsx
const Hello = () => <h1>Hello World</h1>;
```

---

## 2. JSX Basics

```jsx
const name = "Alex";

<h1>Hello {name}</h1>
<p>{2 + 2}</p>
```

### Conditional Rendering

```jsx
{isLoggedIn ? <Dashboard /> : <Login />}
```

```jsx
{items.length > 0 && <List />}
```

---

## 3. Props

```jsx
function Welcome({ name }) {
  return <h1>Hello {name}</h1>;
}

<Welcome name="Sam" />
```

### Default Props

```jsx
function Button({ text = "Click me" }) {
  return <button>{text}</button>;
}
```

---

## 4. State (`useState`)

```jsx
import { useState } from "react";

const Counter = () => {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
};
```

---

## 5. Effects (`useEffect`)

```jsx
import { useEffect } from "react";

useEffect(() => {
  console.log("Component mounted");

  return () => {
    console.log("Cleanup");
  };
}, []);
```

### Run on State Change

```jsx
useEffect(() => {
  fetchData();
}, [id]);
```

---

## 6. Events

```jsx
<button onClick={handleClick}>Click</button>

<input onChange={(e) => setValue(e.target.value)} />
```

---

## 7. Lists & Keys

```jsx
{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}
```

---

## 8. Forms

```jsx
const [value, setValue] = useState("");

<form onSubmit={handleSubmit}>
  <input
    value={value}
    onChange={e => setValue(e.target.value)}
  />
</form>
```

---

## 9. Inline Styles & Classes

### Inline Style

```jsx
<div style={{ color: "red", fontSize: "20px" }} />
```

### Conditional Class

```jsx
<div className={isActive ? "active" : ""} />
```

---

## 10. Fragments

```jsx
<>
  <h1>Title</h1>
  <p>Text</p>
</>
```

---

## 11. Refs (`useRef`)

```jsx
import { useRef } from "react";

const inputRef = useRef(null);

<input ref={inputRef} />
```

---

## 12. Context API

```jsx
const ThemeContext = React.createContext();

<ThemeContext.Provider value="dark">
  <App />
</ThemeContext.Provider>
```

```jsx
const theme = useContext(ThemeContext);
```

---

## 13. Custom Hooks

```jsx
function useCounter() {
  const [count, setCount] = useState(0);
  return { count, setCount };
}
```

---

## 14. Common Patterns

### Lifting State Up

State lives in the nearest common parent.

### Controlled Component

```jsx
<input value={state} onChange={...} />
```

---

## 15. Project Structure (Typical)

```
src/
 ├─ components/
 ├─ hooks/
 ├─ pages/
 ├─ services/
 ├─ App.jsx
 └─ main.jsx
```

---

## 16. Useful Tips

* One-way data flow
* Components should be small & reusable
* Prefer hooks over class components
* Always use keys in lists
* Avoid unnecessary `useEffect`

---
