# Lecture 2 Exercises: EventEmitter Core API

**How to use:** Try each question on your own first, without looking at the notes. Run the code when it asks you to "predict the output". Check the answer key at the end only after you have answered.

**Sections:** A. True or False, B. Short answers, C. Predict the output, D. Find the bug, E. Coding tasks, F. Answer key

**Setup for code questions:**

```js
const EventEmitter = require("node:events");
const e = new EventEmitter();
```

(Use a fresh `e` for each question.)

---

# A. True or False (10)

### 1. `.on()` returns the emitter, so calls can be chained.

**True.** `.on()` returns the emitter instance, allowing multiple listeners to be registered in one statement.

```javascript
e.on("login", callback1).on("login", callback2);
```

### 2. `e.off('x', () => console.log('A'))` removes a listener that was registered with an identical-looking arrow function.

**False.** Both arrow functions have different references, even though their code is identical.

```javascript
e.on("x", () => console.log("A"));
e.off("x", () => console.log("A")); // Does not remove it
```

### 3. A `.once()` listener runs twice if the event is emitted twice.

**False.** `.once()` executes the listener only once, then automatically removes it.

```javascript
e.once("login", () => console.log("Welcome"));

e.emit("login"); // Welcome
e.emit("login"); // No output
```

### 4. Registering the same function twice for an event makes it run twice per emit.

**True.** Each registration creates a separate listener entry.

```javascript
function greet() {
  console.log("Hello");
}

e.on("greet", greet);
e.on("greet", greet);

e.emit("greet");

// Hello
// Hello
```

### 5. `removeAllListeners()` with no arguments removes listeners for every event.

**True.** Without an event name, it removes all listeners from the emitter.

```javascript
e.removeAllListeners();
```

To remove listeners for only one event:

```javascript
e.removeAllListeners("login");
```

### 6. `emit()` returns the number of listeners that were called.

**False.** It returns a Boolean, not a number.

```javascript
e.on("login", () => {});

console.log(e.emit("login")); // true
console.log(e.emit("logout")); // false
```

### 7. Every listener of an event receives the same arguments.

**True.** Every listener receives the arguments passed through `emit()` in the same order.

```javascript
e.on("user", (name, age) => console.log(name, age));
e.on("user", (name, age) => console.log(age, name));

e.emit("user", "Asha", 25);

// Asha 25
// 25 Asha
```

### 8. The return value of one listener is passed to the next listener.

**False.** EventEmitter ignores listener return values.

```javascript
e.on("test", () => {
  return "Hello";
});

e.on("test", (value) => {
  console.log(value);
});

e.emit("test");

// undefined
```

The second listener does not receive the first listener's return value.

### 9. `.off()` removes all registered instances of a function in one call.

**False.** It removes only one matching instance per call (the most recently added matching instance).

```javascript
function greet() {
  console.log("Hello");
}

e.on("greet", greet);
e.on("greet", greet);

e.off("greet", greet);

e.emit("greet");

// Hello (one listener remains)
```

### 10. Multiple listeners for one event run in parallel.

**False.** Listeners execute synchronously, one after another, in registration order by default.

```javascript
e.on("test", () => console.log("First"));
e.on("test", () => console.log("Second"));

e.emit("test");

// First
// Second
```

---

# B. Short Answers (10)

### 1. What is the difference between `.on()` and `.once()`?

`.on()` executes the listener every time the event is emitted, whereas `.once()` executes it only the first time.

```javascript
e.on("login", () => console.log("on"));
e.once("login", () => console.log("once"));

e.emit("login"); // on, once
e.emit("login"); // on
```

### 2. Why can't an anonymous function be removed with `.off()`?

Because `.off()` needs the exact same function reference that was registered; a newly created anonymous function has a different reference.

```javascript
e.on("x", () => console.log("A"));
e.off("x", () => console.log("A")); // Does not remove it
```

### 3. What does `emit()` return?

It returns a Boolean: `true` if at least one listener exists for the event, otherwise `false`.

```javascript
e.on("hello", () => {});

console.log(e.emit("hello")); // true
console.log(e.emit("bye")); // false
```

### 4. In what order do multiple listeners of the same event run?

They execute synchronously in the order they were registered.

```javascript
e.on("test", () => console.log("First"));
e.on("test", () => console.log("Second"));

e.emit("test");

// First
// Second
```

### 5. When would you pass one object to `emit()` instead of several positional arguments?

When passing multiple related pieces of data, an object makes the event data easier to organize, read and extend.

```javascript
e.emit("user", {
  name: "Asha",
  age: 25,
  role: "admin",
});

e.on("user", (user) => {
  console.log(user.name, user.role);
});
```

### 6. Why is `removeAllListeners()` (without an argument) risky on a shared emitter?

It removes every listener for every event, including listeners registered by other parts of the application.

```javascript
e.on("login", loginHandler);
e.on("logout", logoutHandler);

// Removes both listeners
e.removeAllListeners();
```

### 7. What is `.removeListener()` an alias of (or what is it an alias for)? Name the pair.

`.removeListener()` and `.off()` are aliases of each other; both remove a specific registered listener.

```javascript
e.off("login", handler);

// Equivalent to:
e.removeListener("login", handler);
```

### 8. How can a listener remove itself after a condition is met?

Use `off()` with the same function reference inside the listener.

```javascript
function check(value) {
  if (value === "stop") {
    console.log("Condition met");
    e.off("check", check);
  }
}

e.on("check", check);

e.emit("check", "start");
e.emit("check", "stop"); // Condition met
e.emit("check", "stop"); // No output
```

### 9. A function was registered 3 times for `'x'` and you call `e.off('x', fn)` once. How many remain, and which one is removed?

Two listeners remain. `.off()` removes only the most recently added matching instance.

```javascript
function fn() {
  console.log("Hello");
}

e.on("x", fn);
e.on("x", fn);
e.on("x", fn);

e.off("x", fn); // Removes one instance

e.emit("x");

// Hello
// Hello
```

### 10. What happens to extra arguments that a listener does not declare?

They are passed to the listener but are simply ignored if the listener doesn't use or access them.

```javascript
e.on("user", (name) => {
  console.log(name);
});

e.emit("user", "Asha", 25, "Admin");

// Asha
```

The listener receives all three arguments, but only uses the first.

---

# C. Predict the Output (10)

### C1. Multiple listeners and `.once()`

**Question:**

```javascript
e.on("x", () => console.log("A"));
e.once("x", () => console.log("B"));
e.on("x", () => console.log("C"));

e.emit("x");
e.emit("x");
```

**Predicted Output:**

```text
A
B
C
A
C
```

**Explanation:** All three listeners execute during the first emission. The `"B"` listener is automatically removed after running once, so only A and C execute the second time.

---

### C2. Duplicate function registration and `.off()`

**Question:**

```javascript
function f() {
  console.log("f");
}

e.on("x", f);
e.on("x", f);

e.emit("x");
e.off("x", f);
e.emit("x");
```

**Predicted Output:**

```text
f
f
f
```

**Explanation:** The same function is registered twice, so the first emission prints `f` twice. `.off()` removes only one matching registration, leaving one listener.

---

### C3. Different function references

**Question:**

```javascript
e.on("x", () => console.log("A"));
e.off("x", () => console.log("A"));

e.emit("x");
```

**Predicted Output:**

```text
A
```

**Explanation:** The two arrow functions have different references. Therefore, `.off()` cannot remove the originally registered listener.

---

### C4. Return value of `emit()` with `.once()`

**Question:**

```javascript
console.log(e.emit("x"));

e.once("x", () => {});

console.log(e.emit("x"));
console.log(e.emit("x"));
```

**Predicted Output:**

```text
false
true
false
```

**Explanation:**

- First emission: No listener exists, so `false`.
- Second emission: The once-listener exists, so `true`.
- Third emission: The once-listener has already been removed, so `false`.

---

### C5. Sharing and modifying an object

**Question:**

```javascript
const obj = { count: 0 };

e.on("x", (o) => {
  o.count++;
});

e.on("x", (o) => {
  console.log(o.count);
});

e.emit("x", obj);

console.log(obj.count);
```

**Predicted Output:**

```text
1
1
```

**Explanation:**

- Both listeners receive the same object reference.
- The first listener increments `count` from 0 to 1.
- The second listener reads the updated value.
- The original object is also modified because objects are passed by reference.

---

### C6. Removing listeners for a specific event

**Question:**

```javascript
e.on("a", () => console.log("a"));
e.on("b", () => console.log("b"));

e.removeAllListeners("a");

e.emit("a");
e.emit("b");
```

**Predicted Output:**

```text
b
```

**Explanation:** `removeAllListeners("a")` removes only listeners associated with event `"a"`. The listener for `"b"` remains unaffected.

---

### C7. Return values of `.on()` and `emit()`

**Question:**

```javascript
console.log(e.on("x", () => {}) === e);
console.log(e.emit("x") === e);
```

**Predicted Output:**

```text
true
false
```

**Explanation:**

- `.on()` returns the emitter instance, so the first comparison is `true`.
- `emit()` returns a Boolean, not the emitter instance, so the second comparison is `false`.

---

### C8. Removing a listener from inside itself

**Question:**

```javascript
function h(n) {
  console.log(n);

  if (n === 2) {
    e.off("c", h);
  }
}

e.on("c", h);

[1, 2, 3].forEach((n) => e.emit("c", n));
```

**Predicted Output:**

```text
1
2
```

**Explanation:**

- First emission: Prints `1`.
- Second emission: Prints `2`, then removes the listener.
- Third emission: No listener exists, so nothing happens.

---

### C9. Removing a once-listener before execution

**Question:**

```javascript
function f() {
  console.log("f");
}

e.once("x", f);
e.off("x", f);

console.log(e.emit("x"));
```

**Predicted Output:**

```text
false
```

**Explanation:** `.off()` removes the registered once-listener before it executes. Therefore, `emit()` finds no listener and returns `false`.

---

### C10. Removing all listeners for every event

**Question:**

```javascript
e.on("a", () => console.log("a"));
e.on("b", () => console.log("b"));

e.removeAllListeners();

console.log(e.emit("a"), e.emit("b"));
```

**Predicted Output:**

```text
false false
```

**Explanation:** Calling `removeAllListeners()` without an event name removes every registered listener. Both subsequent emissions return `false`.

---

## D. Find the bug (5)

Each snippet has a bug. Explain what goes wrong and fix it.

**D1**

```js
function handler() {
  console.log("data");
}
e.on("data", handler());
```

**D2**

```js
e.on("x", () => console.log("hi"));
// ... later
e.off("x", () => console.log("hi"));
```

**D3**

```js
e.emit("ready");
e.once("ready", start);
```

**D4** (expects no listeners left on `'tick'`)

```js
function onTick() {}
for (let i = 0; i < 3; i++) e.on("tick", onTick);
e.off("tick", onTick);
console.log(e.listenerCount("tick")); // expected 0
```

**D5**

```js
e.on("user", (name, age) => console.log(name, age));
e.emit("user", { name: "Asha", age: 25 });
```

---

## E. Coding tasks (5)

**E1. `onTimes(emitter, event, n, fn)`**
Runs `fn` for the first `n` emits of `event`, then automatically removes itself.

**E2. `subscribe(emitter, event, fn)`**
Registers `fn` and returns an **unsubscribe function**. Test by emitting before and after unsubscribing.

**E3. Newsletter system**
Build a small system with these functions or methods: `subscribe(email)`, `unsubscribe(email)`, `publish(article)`. Every subscriber must receive each published article, and an unsubscribed email must stop receiving. (Hint: keep a map from email to its listener function.)

**E4. `CountingEmitter`**
Create `class CountingEmitter extends EventEmitter` that tracks how many times each event has been emitted (`counts` object). It should still behave like a normal emitter.

**E5. Multi-channel notifications**
Implement events `'email'`, `'sms'` and `'push'` with their own listeners. Add:

- a `'welcome'` event that fires only once,
- a listener for `'push'` that you later remove,
- a final check that prints which emits returned `true` or `false`.

---

## F. Answer key

### A. True or False

1. **True.**
2. **False.** The two arrow functions are different objects. Nothing is removed.
3. **False.** It runs once, then is removed.
4. **True.** There is no duplicate check.
5. **True.**
6. **False.** It returns `true` or `false` (whether the event had listeners).
7. **True.**
8. **False.** Return values are ignored.
9. **False.** Only one instance is removed per call (the most recently added).
10. **False.** They run one after another, synchronously.

### B. Short answers

1. `.on()` keeps the listener until removed. `.once()` runs it at most once and then removes it automatically.
2. `.off()` matches by function identity. An anonymous function has no reference you can pass again.
3. `true` if the event had listeners, otherwise `false`.
4. In registration order (unless you used `prependListener`, covered in Lecture 4).
5. When there are many fields, when the shape may grow, or when you want self-describing data. It also avoids argument-order mistakes.
6. It removes other code's listeners too. On built-in emitters (streams, sockets) this can break internal behaviour.
7. `.off()` is the alias of `.removeListener()`.
8. Give the listener a name and call `emitter.off(event, thatFunction)` inside it once the condition is true.
9. Two remain. The most recently added instance is removed.
10. They are ignored. Missing arguments become `undefined`.

### C. Predict the output

- **C1:** `A B C` then `A C`.
- **C2:** `f f` then `f`. One instance is removed, so one remains.
- **C3:** `A`. The `off` call didn't match anything.
- **C4:** `false`, `true`, `false`. The once listener is gone after the first emit.
- **C5:** `1`, then `1`. Both listeners share the same object reference.
- **C6:** `b` only.
- **C7:** `true`, then `false` (`emit` returns a boolean, not the emitter).
- **C8:** `1`, `2`. After `2` the listener removes itself, so `3` prints nothing.
- **C9:** `false`. The once listener was removed by `off` using the original function, so nothing is left to run.
- **C10:** `false false`. Nothing is printed by listeners since they were all removed.

### D. Find the bug

- **D1:** `handler()` is called immediately and its return value (`undefined`) is passed as the listener. Node throws a `TypeError`. Fix: `e.on('data', handler);`.
- **D2:** A new arrow function is passed to `off`, so nothing is removed. Fix: store the function in a variable, register it, and pass the same variable to `off`.
- **D3:** The event is emitted before the listener exists, so it is lost. Fix: register first, then emit.
- **D4:** Three instances were added, but `off` removes only one, so `2` remain. Fix: call `off` three times, or use `e.removeAllListeners('tick')`, or avoid adding duplicates.
- **D5:** The object is passed as the first argument, so output is `{ name: 'Asha', age: 25 } undefined`. Fix: destructure (`({ name, age }) => ...`) or emit `e.emit('user', 'Asha', 25)`.

### E. Sample solutions

**E1**

```js
function onTimes(emitter, event, n, fn) {
  let count = 0;
  function wrapper(...args) {
    count++;
    if (count >= n) emitter.off(event, wrapper);
    fn.apply(this, args);
  }
  emitter.on(event, wrapper);
  return wrapper;
}
```

**E2**

```js
function subscribe(emitter, event, fn) {
  emitter.on(event, fn);
  return () => emitter.off(event, fn);
}

const unsub = subscribe(e, "tick", (n) => console.log("tick", n));
e.emit("tick", 1); // tick 1
unsub();
e.emit("tick", 2); // nothing
```

**E3 (outline)**

```js
class Newsletter {
  constructor() {
    this.bus = new EventEmitter();
    this.subs = new Map(); // email -> listener
  }
  subscribe(email) {
    if (this.subs.has(email)) return;
    const fn = (article) => console.log(`To ${email}: ${article}`);
    this.subs.set(email, fn);
    this.bus.on("article", fn);
  }
  unsubscribe(email) {
    const fn = this.subs.get(email);
    if (!fn) return;
    this.bus.off("article", fn);
    this.subs.delete(email);
  }
  publish(article) {
    this.bus.emit("article", article);
  }
}
```

**E4**

```js
class CountingEmitter extends EventEmitter {
  counts = {};
  emit(type, ...args) {
    this.counts[type] = (this.counts[type] || 0) + 1;
    return super.emit(type, ...args);
  }
}
```

**E5 (expected behaviour):** `emit('welcome')` returns `true` the first time and `false` the second. After removing the push listener, `emit('push')` returns `false`. `email` and `sms` keep returning `true`.

---

## Self-assessment

- **A + C score 16 or more out of 20:** you have the core API. Move to Lecture 3.
- **Missed D questions:** re-read the notes on removal rules (same function reference, one instance per call).
- **Missed C1 to C4:** re-read the notes on `.once()`, `.off()` and `emit()` return values.
