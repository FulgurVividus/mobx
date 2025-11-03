# MobX State Management

MobX is a **reactive state management library** that makes state management simple and scalable.

- ✅ State becomes **automatically reactive** — UI updates when data changes
- ✅ Minimal boilerplate
- ✅ Great TypeScript support
- ✅ Perfect for complex apps

---

## 📦 Install MobX

```bash
npm install mobx mobx-react-lite
```

> `mobx-react-lite` is the official bindings package for React (hooks only).

---

## 🧠 Core MobX Concepts

| Concept              | Meaning                                   |
| -------------------- | ----------------------------------------- |
| `observable`         | Reactive state                            |
| `computed`           | Derived values from state                 |
| `action`             | Modify state (recommended)                |
| `makeAutoObservable` | Makes everything observable automatically |

---

## 🏗️ Creating a Store (Separation of Concerns)

### ✅ `stores/counterStore.js`

```js
import { makeAutoObservable } from "mobx";

class CounterStore {
  count = 0;

  constructor() {
    makeAutoObservable(this); // Auto makes: observable + computed + actions
  }

  increment() {
    this.count++;
  }

  decrement() {
    this.count--;
  }

  reset() {
    this.count = 0;
  }

  get double() {
    return this.count * 2;
  }
}

export const counterStore = new CounterStore();
```

---

## 🎨 Using Store Inside Component

### ✅ `components/Counter.jsx`

```jsx
import { observer } from "mobx-react-lite";
import { counterStore } from "../stores/counterStore";

const Counter = observer(() => {
  return (
    <div>
      <h2>Count: {counterStore.count}</h2>
      <h3>Double: {counterStore.double}</h3>

      <button onClick={() => counterStore.increment()}>+</button>
      <button onClick={() => counterStore.decrement()}>-</button>
      <button onClick={() => counterStore.reset()}>Reset</button>
    </div>
  );
});

export default Counter;
```

> `observer()` tells MobX to re-render when state changes

---

## 🌐 Async Actions (Fetch Example)

### ✅ `stores/userStore.js`

```js
import { makeAutoObservable } from "mobx";

class UserStore {
  users = [];
  loading = false;

  constructor() {
    makeAutoObservable(this);
  }

  async fetchUsers() {
    this.loading = true;
    const res = await fetch("https://jsonplaceholder.typicode.com/users");
    this.users = await res.json();
    this.loading = false;
  }
}

export const userStore = new UserStore();
```

### ✅ `components/UserList.jsx`

```jsx
import { observer } from "mobx-react-lite";
import { userStore } from "../stores/userStore";
import { useEffect } from "react";

const UserList = observer(() => {
  useEffect(() => {
    userStore.fetchUsers();
  }, []);

  if (userStore.loading) return <p>Loading...</p>;

  return (
    <ul>
      {userStore.users.map((u) => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
});

export default UserList;
```

---

## 🧩 Root Store (Multiple Stores)

### ✅ `stores/rootStore.js`

```js
import { counterStore } from "./counterStore";
import { userStore } from "./userStore";

export const rootStore = {
  counterStore,
  userStore,
};
```

> In large apps you pass `rootStore` via React Context

---

## 🧠 Computed Values

`computed` runs only when state changes — very efficient.

Already seen in `double()` computed getter.

---

## 🧼 Resetting State

```js
counterStore.reset();
```

---

## 🔥 MobX Best Practices

✅ Use `makeAutoObservable` for simplicity
✅ Wrap React components in `observer()`
✅ Keep stores in separate folder
✅ Use async actions for API calls

❌ Don't mutate store inside JSX — call actions instead

---

## 📁 Folder Structure

```
src/
 └─ stores/
     ├─ counterStore.js
     ├─ userStore.js
     └─ rootStore.js
 └─ components/
     ├─ Counter.jsx
     └─ UserList.jsx
```

---

## 📚 Summary

| Feature            | ✅ Supported |
| ------------------ | ------------ |
| Simple API         | ✅           |
| Reactivity         | ✅ Auto      |
| Async actions      | ✅           |
| Computed values    | ✅           |
| Multiple stores    | ✅           |
| Zero boilerplate   | ✅           |
| TypeScript support | ✅           |

---

## 🎯 Final Words

MobX is perfect when you want:

- **Automatic UI updates**
- **Simple state logic**
- **Scalability with clean stores**

If React Context feels too manual and Redux feels too heavy — MobX is your sweet spot.
