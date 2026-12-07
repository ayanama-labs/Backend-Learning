# Lecture 2: EventEmitter Core API

**Objective:** Master the fundamental EventEmitter methods.

```js
const EventEmitter = require("node:events");
const emitter = new EventEmitter();
```

---

## 1. `.on()`: registering listeners

`emitter.on(eventName, listener)` adds a listener to the end of the listeners array for `eventName`.

```js
emitter.on("greet", (name) => {
  console.log(`Hello, ${name}!`);
});
```

- `.addListener()` is an alias of `.on()`.
- Returns the emitter itself, so calls can be **chained**:

```js
emitter
  .on("start", () => console.log("started"))
  .on("stop", () => console.log("stopped"));
```

- Nothing checks for duplicates. Registering the **same function twice** means it runs twice per emit.

## 2. `.emit()`: emitting events

`emitter.emit(eventName, ...args)` calls every listener of `eventName`, in registration order, synchronously.

```js
const had = emitter.emit("greet", "Asha"); // Hello, Asha!
console.log(had); // true
console.log(emitter.emit("unknown")); // false
```

- Returns `true` if the event had listeners, `false` otherwise.
- Emitting an event nobody listens to is silently ignored (except the special `'error'` event, covered in Lecture 4).

## 3. `.once()`: one-time listeners

Runs the listener **at most once**, then removes it automatically.

```js
emitter.once("connect", () => console.log("Connected!"));

emitter.emit("connect"); // Connected!
emitter.emit("connect"); // (nothing)
```

- The listener is removed **before** it is called, so it cannot run twice even if the event is emitted again from inside the listener.
- Useful for: initialisation, "ready" signals, first-response handling.

## 4. `.off()` and `.removeListener()`

Removes a specific listener. `.off()` is an alias of `.removeListener()`.

```js
function onMsg(text) {
  console.log(text);
}

emitter.on("msg", onMsg);
emitter.emit("msg", "hi"); // hi

emitter.off("msg", onMsg);
emitter.emit("msg", "hi"); // (nothing)
```

Important rules:

- You must pass the **same function reference** that was registered. Anonymous functions can't be removed this way.

```js
emitter.on("x", () => console.log("A"));
emitter.off("x", () => console.log("A")); // does NOT remove anything (different function)
```

- If the same function was added multiple times, one call removes **only one instance** (the most recently added).
- Returns the emitter (chainable).
- Removing a `.once()` listener before it fires works using the original function reference.

## 5. `.removeAllListeners()`

```js
emitter.removeAllListeners("msg"); // removes all listeners for 'msg'
emitter.removeAllListeners(); // removes ALL listeners for ALL events
```

- Use with care. Removing everything can break other parts of the code (especially on shared or built-in emitters like streams or sockets).
- Returns the emitter.

## 6. Passing arguments to listeners

Every argument after the event name is passed to the listeners, in order.

```js
emitter.on("order", (id, item, qty) => {
  console.log(`Order ${id}: ${qty} x ${item}`);
});

emitter.emit("order", 101, "Keyboard", 2); // Order 101: 2 x Keyboard
```

Tips:

- You can pass **any number** of arguments.
- Passing a single **object** is often cleaner than many positional arguments:

```js
emitter.emit("order", { id: 101, item: "Keyboard", qty: 2 });
```

- Every listener of the event receives the **same arguments**. If you pass an object, all listeners share the same reference, so mutations are visible to the others.

## 7. Multiple listeners for the same event

```js
emitter.on("signup", (user) => console.log(`Welcome email to ${user}`));
emitter.on("signup", (user) => console.log(`Analytics: new user ${user}`));
emitter.on("signup", (user) => console.log(`Audit log: ${user} created`));

emitter.emit("signup", "asha@example.com");
// Welcome email to asha@example.com
// Analytics: new user asha@example.com
// Audit log: asha@example.com created
```

- Listeners run in **registration order**.
- They run **one after another** (synchronously), not in parallel.
- One listener's return value is ignored and has no effect on the others.

## 8. Practical combinations

**Chaining + `once` + `on`:**

```js
emitter
  .once("ready", () => console.log("Init done"))
  .on("job", (n) => console.log(`Job ${n}`));
```

**Self-removing listener after a condition (manual "off" inside a listener):**

```js
function limited(n) {
  console.log("Got", n);
  if (n >= 3) emitter.off("count", limited);
}
emitter.on("count", limited);

[1, 2, 3, 4, 5].forEach((n) => emitter.emit("count", n));
// Got 1, Got 2, Got 3  (then stops)
```

**Cleanup pattern:**

```js
const handler = (data) => console.log(data);
emitter.on("data", handler);
// ... later, when done
emitter.off("data", handler);
```

---

## Practice: custom event-based notification system

```js
const EventEmitter = require("node:events");
const notifier = new EventEmitter();

// Multiple event types
notifier.on("message", (from, text) => {
  console.log(`[Message] ${from}: ${text}`);
});

notifier.on("alert", (level, text) => {
  console.log(`[ALERT:${level}] ${text}`);
});

// One-time event
notifier.once("welcome", (user) => {
  console.log(`[Welcome] Hello ${user}, glad you're here!`);
});

// Multiple listeners on one event
notifier.on("message", (from) => {
  console.log(`[Log] message received from ${from}`);
});

// Removable listener
function badge(from) {
  console.log(`[Badge] +1 from ${from}`);
}
notifier.on("message", badge);

notifier.emit("welcome", "Asha");
notifier.emit("welcome", "Asha"); // ignored
notifier.emit("message", "Ravi", "Hi there");
notifier.off("message", badge);
notifier.emit("message", "Ravi", "Again"); // no badge this time
notifier.emit("alert", "HIGH", "Server down");
```

**Challenges:**

1. Add an `'unsubscribe'` event that removes a user's listener.
2. Track how many times each event was emitted.
3. Make `'alert'` listeners only react to `HIGH` level.

---

## Quick revision

| Method                            | Purpose                                  | Returns        |
| --------------------------------- | ---------------------------------------- | -------------- |
| `on(evt, fn)`                     | Add listener                             | emitter        |
| `emit(evt, ...args)`              | Call listeners                           | `true`/`false` |
| `once(evt, fn)`                   | Add one-time listener                    | emitter        |
| `off` / `removeListener(evt, fn)` | Remove one listener                      | emitter        |
| `removeAllListeners([evt])`       | Remove all (for an event, or everything) | emitter        |

- Listeners run **in order** and **synchronously**.
- Removal needs the **same function reference**.
- All listeners of an event receive the **same arguments**.
- Registering the same function twice calls it twice.
