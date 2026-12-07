# Lecture 1 Exercises: Event-Driven Programming Fundamentals

**How to use:** Try each question on your own first, without looking at the notes. Run the code when it asks you to "predict the output". Check the answer key at the end only after you have answered.

**Sections:** A. True or False, B. Short answers, C. Predict the output, D. Coding tasks, E. Answer key

**Setup for code questions:**

```js
const EventEmitter = require("node:events");
const e = new EventEmitter();
```

---

## A. True or False (10) ✅

1. An event emitted before any listener is registered will be delivered to a listener added later.
2. `emit()` runs its listeners asynchronously.
3. One event can have many listeners.
4. A producer must import and directly call its consumers.
5. EventEmitter is built into Node.js, so no `npm install` is needed.
6. Event names must always be strings.
7. Extra arguments passed to `emit()` are passed to the listeners in order.
8. Calling `emit()` on an event with no listeners throws an error.
9. Many Node.js core modules (streams, `http`, `net`) inherit from EventEmitter.
10. In event-driven programming, the program follows a fixed top-to-bottom order of steps.

---

# B. Short Answers

### 1. What is an event? Give one real-world and one software example.

An **event** is an action or occurrence that something can detect and respond to.

- Real-world: A doorbell rings, notifying someone that a visitor has arrived.
- Software: A user clicks a button, triggering a click event.

### 2. State two differences between sequential and event-driven programming.

| Sequential Programming                             | Event-Driven Programming                 |
| -------------------------------------------------- | ---------------------------------------- |
| Executes instructions in a predetermined order.    | Executes handlers in response to events. |
| The next step generally follows the previous step. | Execution depends on which events occur. |

### 3. What is the difference between an event producer and a consumer? Why does loose coupling matter?

- **Producer:** Generates and emits events.
- **Consumer:** Listens for and responds to events.

Loose coupling means the producer doesn't need to know which consumers are listening. This makes the application easier to maintain, extend and modify.

### 4. Name the three roles in the publisher-subscriber pattern and what each does.

1. **Publisher:** Generates and publishes events.
2. **Subscriber:** Registers interest in specific events and handles them.
3. **Event Broker:** Maintains subscriptions and delivers events to the appropriate subscribers.

_Note: In a simple Node.js EventEmitter implementation, the emitter handles the event registration and delivery._

### 5. What problem appears if `placeOrder()` directly calls `sendEmail()`, `updateInventory()` and `logAnalytics()`?

This creates tight coupling. The `placeOrder()` function must know about every dependent function.

Consequences:

- Adding new functionality requires modifying `placeOrder()`.
- Changes to dependent functions can affect the producer.
- Testing and maintaining the code become harder.

**Solution:** Emit an `orderPlaced` event and let independent consumers handle their respective tasks.

### 6. Describe how an emitter conceptually stores its listeners.

An EventEmitter maintains an internal mapping between event names and their registered listeners.

Conceptually:

```text
EventEmitter
    |
    |-- "notify"
    |      |-- Listener 1
    |      |-- Listener 2
    |
    |-- "login"
    |      |-- Listener 1
    |
    |-- "logout"
           |-- Listener 1
```

Each event name maps to one or more listener functions.

### 7. Show two ways to create an emitter: one plain instance and one custom class.

**Method 1: Plain instance**

```javascript
const { EventEmitter } = require("node:events");

const emitter = new EventEmitter();
```

**Method 2: Custom class**

```javascript
const { EventEmitter } = require("node:events");

class Notifier extends EventEmitter {}

const notifier = new Notifier();
```

### 8. Why must you register a listener before the event is emitted?

EventEmitter does not store or replay past events. If an event is emitted before a listener is registered, that listener will miss it.

```javascript
emitter.emit("hello");

emitter.on("hello", () => {
  console.log("Hello!");
});

// No output
```

### 9. What does `emit()` return, and in which two cases?

`emit()` returns a Boolean:

- `true`: At least one listener was called.
- `false`: No listeners were registered for that event.

```javascript
emitter.on("hello", () => {});

console.log(emitter.emit("hello")); // true
console.log(emitter.emit("bye")); // false
```

**Note:** An unhandled `'error'` event throws an exception instead of simply returning `false`.

### 10. Why is the event-driven model a good fit for Node.js?

Node.js is designed around asynchronous, non-blocking I/O. Event-driven programming allows it to respond to events such as incoming HTTP requests, completed file operations and incoming data without blocking the main JavaScript thread while waiting for I/O operations.

This makes it suitable for handling many concurrent connections efficiently.

---

# C. Predict the Output (8)

### C1. Synchronous Execution

**Question:**

```javascript
e.on("hi", () => console.log("A"));
console.log("1");
e.emit("hi");
console.log("2");
```

**Predicted Output:**

```text
1
A
2
```

**Explanation:** `emit()` executes listeners synchronously. Therefore, `"A"` is printed before `"2"`.

---

### C2. Event Emitted Before Listener Registration

**Question:**

```javascript
e.emit("ping");
e.on("ping", () => console.log("pong"));
```

**Predicted Output:**

```text
(No output)
```

**Explanation:** The event is emitted before the listener is registered. EventEmitter does not store or replay past events.

---

### C3. Passing Multiple Arguments

**Question:**

```javascript
e.on("sum", (a, b) => console.log(a + b));
e.emit("sum", 2, 3);
e.emit("sum", "2", 3);
```

**Predicted Output:**

```text
5
23
```

**Explanation:**

- `2 + 3` performs numeric addition, resulting in `5`.
- `"2" + 3` performs string concatenation, resulting in `"23"`.

---

### C4. Boolean Return Value of emit()

**Question:**

```javascript
console.log(e.emit("x"));
e.on("x", () => {});
console.log(e.emit("x"));
```

**Predicted Output:**

```text
false
true
```

**Explanation:**

- First `emit("x")`: No listener exists, so it returns `false`.
- Second `emit("x")`: A listener exists, so it returns `true`.

---

### C5. Multiple Events and Listener Registration Order

**Question:**

```javascript
e.on("a", () => console.log("a1"));
e.on("b", () => console.log("b1"));
e.on("a", () => console.log("a2"));
e.emit("b");
e.emit("a");
```

**Predicted Output:**

```text
b1
a1
a2
```

**Explanation:**

- `emit("b")` executes only the listener registered for `"b"`.
- `emit("a")` executes both listeners registered for `"a"`.
- Listeners execute in their registration order.

---

### C6. Missing and Extra Arguments

**Question:**

```javascript
e.on("greet", (name) => console.log(name));
e.emit("greet", "Asha", "Ravi");
e.emit("greet");
```

**Predicted Output:**

```text
Asha
undefined
```

**Explanation:**

- The first emission passes two arguments, but the listener accepts only the first parameter (`name`).
- The second emission passes no arguments, so `name` becomes `undefined`.

---

### C7. Class Inheritance

**Question:**

```javascript
class Notifier extends EventEmitter {}
const n = new Notifier();

n.on("msg", (t) => console.log("got", t));

console.log(n instanceof EventEmitter);
n.emit("msg", "hello");
```

**Predicted Output:**

```text
true
got hello
```

**Explanation:**

- `Notifier` extends `EventEmitter`, so its instances inherit from EventEmitter.
- `instanceof` confirms this inheritance relationship.
- `emit()` triggers the registered `"msg"` listener with `"hello"`.

---

### C8. Symbol vs String Event Names

**Question:**

```javascript
const sym = Symbol("s");

e.on(sym, () => console.log("symbol event"));
e.on("s", () => console.log("string event"));

e.emit(sym);
```

**Predicted Output:**

```text
symbol event
```

**Explanation:**

- `Symbol("s")` and `"s"` are two different event identifiers.
- `emit(sym)` triggers only the listener registered with that exact symbol.
- The string event listener is not executed.

---

## Quick Answer Key

| Question | Predicted output   |
| -------- | ------------------ |
| C1       | `1 → A → 2`        |
| C2       | No output          |
| C3       | `5 → 23`           |
| C4       | `false → true`     |
| C5       | `b1 → a1 → a2`     |
| C6       | `Asha → undefined` |
| C7       | `true → got hello` |
| C8       | `symbol event`     |

## Concepts Tested

1. Synchronous execution of listeners.
2. Events are not stored or replayed.
3. JavaScript type coercion.
4. Boolean return value of `emit()`.
5. Multiple listeners and registration order.
6. Missing arguments produce `undefined`.
7. Class inheritance and `instanceof`.
8. Symbol event names versus string event names.

---

# D. Coding Tasks (5)

## D1. Greeter

**Problem:** Create an emitter with a `'greet'` event. Add two listeners: one prints an English greeting, the other prints a Hindi greeting (`Namaste, <name>!`). Emit the event for three different names.

**Solution:**

```javascript
const { EventEmitter } = require("node:events");

const greeter = new EventEmitter();

// English greeting listener
greeter.on("greet", (name) => {
  console.log(`Hello, ${name}!`);
});

// Hindi greeting listener
greeter.on("greet", (name) => {
  console.log(`Namaste, ${name}!`);
});

// Emit events
greeter.emit("greet", "Asha");
greeter.emit("greet", "Ravi");
greeter.emit("greet", "Ayan");
```

**Expected Output:**

```text
Hello, Asha!
Namaste, Asha!
Hello, Ravi!
Namaste, Ravi!
Hello, Ayan!
Namaste, Ayan!
```

**Explanation:**

- Two listeners are registered for the same `'greet'` event.
- Every time the event is emitted, both listeners execute.
- The name is passed as an argument to both listeners.

**Concepts practiced:** Multiple listeners, event arguments, synchronous execution.

---

## D2. Refactor Hard-Wired Code

**Problem:** Convert the following into an event-driven version, where `registerUser` only saves the user and emits an event, and three separate listeners react.

**Original Code:**

```javascript
function registerUser(user) {
  saveUser(user);
  sendWelcomeEmail(user);
  createProfile(user);
  logSignup(user);
}
```

**Solution:**

```javascript
const { EventEmitter } = require("node:events");

const userEvents = new EventEmitter();

// Consumer 1: Welcome email
userEvents.on("userRegistered", (user) => {
  sendWelcomeEmail(user);
});

// Consumer 2: Create profile
userEvents.on("userRegistered", (user) => {
  createProfile(user);
});

// Consumer 3: Analytics logging
userEvents.on("userRegistered", (user) => {
  logSignup(user);
});

// Producer
function registerUser(user) {
  saveUser(user);
  userEvents.emit("userRegistered", user);
}
```

**Example usage:**

```javascript
function saveUser(user) {
  console.log(`${user.name} saved to database`);
}

function sendWelcomeEmail(user) {
  console.log(`Welcome email sent to ${user.name}`);
}

function createProfile(user) {
  console.log(`Profile created for ${user.name}`);
}

function logSignup(user) {
  console.log(`Signup logged for ${user.name}`);
}

registerUser({ name: "Asha" });
```

**Expected Output:**

```text
Asha saved to database
Welcome email sent to Asha
Profile created for Asha
Signup logged for Asha
```

**Explanation:**

- `registerUser()` acts as the producer.
- It saves the user and emits `'userRegistered'`.
- Three independent listeners respond to the event.
- The producer doesn't need to know which listeners exist.

**Concepts practiced:** Producer-consumer separation, loose coupling, multiple subscribers.

---

## D3. Door

**Problem:** Create a class `Door extends EventEmitter` with methods `open()` and `close()`. They emit `'opened'` and `'closed'`. If the door is already open, calling `open()` should not emit anything. Attach listeners that log both events.

**Solution:**

```javascript
const { EventEmitter } = require("node:events");

class Door extends EventEmitter {
  constructor() {
    super();
    this.isOpen = false;
  }

  open() {
    if (this.isOpen) return;

    this.isOpen = true;
    this.emit("opened");
  }

  close() {
    if (!this.isOpen) return;

    this.isOpen = false;
    this.emit("closed");
  }
}

const door = new Door();

// Listeners
door.on("opened", () => {
  console.log("Door is now open");
});

door.on("closed", () => {
  console.log("Door is now closed");
});

// Test
door.open();
door.open();
door.close();
door.close();
door.open();
```

**Expected Output:**

```text
Door is now open
Door is now closed
Door is now open
```

**Explanation:**

- `extends EventEmitter` gives the Door class event-handling capabilities.
- `super()` initializes the parent EventEmitter.
- `isOpen` tracks the current state of the door.
- `open()` emits an event only when the door is closed.
- `close()` emits an event only when the door is open.

**Concepts practiced:** Class inheritance, `super()`, state management, conditional event emission.

---

## D4. Notification System

**Problem:** Build a system with two event types, `'notify'` and `'alert'`. Add:

- A console listener for every `'notify'`.
- A listener that only reacts when the `user` argument is `'Asha'`.
- An `'alert'` listener that prints in uppercase.

**Solution:**

```javascript
const { EventEmitter } = require("node:events");

const notifier = new EventEmitter();

// Listener 1: Handles every notification
notifier.on("notify", (user, message) => {
  console.log(`[Console] ${user}: ${message}`);
});

// Listener 2: Handles only Asha's notifications
notifier.on("notify", (user, message) => {
  if (user === "Asha") {
    console.log(`[Special] Asha received: ${message}`);
  }
});

// Listener 3: Handles alerts in uppercase
notifier.on("alert", (message) => {
  console.log(message.toUpperCase());
});

// Emit notifications
notifier.emit("notify", "Asha", "Your order has shipped");
notifier.emit("notify", "Ravi", "You have a new message");

// Emit alert
notifier.emit("alert", "Server is down");
```

**Expected Output:**

```text
[Console] Asha: Your order has shipped
[Special] Asha received: Your order has shipped
[Console] Ravi: You have a new message
SERVER IS DOWN
```

**Explanation:**

- Both `'notify'` listeners receive every notification.
- The second listener uses a conditional to process only Asha's notifications.
- The `'alert'` event has a separate listener.
- `toUpperCase()` converts the alert message into uppercase.

**Concepts practiced:** Multiple event types, conditional filtering, event arguments.

---

## D5. Mini Chat Room

**Problem:** Create `ChatRoom extends EventEmitter` with `join(user)` and `say(user, message)`. Emit `'join'` and `'message'` events. Add listeners that print `Asha joined` and `Asha: hello`. Emit at least two messages from two users.

**Solution:**

```javascript
const { EventEmitter } = require("node:events");

class ChatRoom extends EventEmitter {
  join(user) {
    this.emit("join", user);
  }

  say(user, message) {
    this.emit("message", user, message);
  }
}

const chat = new ChatRoom();

// Join listener
chat.on("join", (user) => {
  console.log(`${user} joined`);
});

// Message listener
chat.on("message", (user, message) => {
  console.log(`${user}: ${message}`);
});

// Users join
chat.join("Asha");
chat.join("Ravi");

// Users send messages
chat.say("Asha", "hello");
chat.say("Ravi", "Hi Asha!");
chat.say("Asha", "How are you?");
```

**Expected Output:**

```text
Asha joined
Ravi joined
Asha: hello
Ravi: Hi Asha!
Asha: How are you?
```

**Explanation:**

- `ChatRoom` inherits EventEmitter functionality.
- `join()` emits a `'join'` event.
- `say()` emits a `'message'` event.
- Separate listeners handle joining and messaging.
- The chat room doesn't need to know how messages are displayed.

**Concepts practiced:** Custom EventEmitter classes, multiple event types, producer-consumer architecture, passing multiple arguments.

---

# Summary: Concepts Covered

| Task             | Main concepts                                                 |
| ---------------- | ------------------------------------------------------------- |
| D1. Greeter      | Multiple listeners, event arguments                           |
| D2. Refactor     | Loose coupling, producer-consumer pattern                     |
| D3. Door         | Inheritance, state management, conditional emission           |
| D4. Notification | Multiple events, conditional filtering                        |
| D5. Chat Room    | Custom classes, event-driven architecture, multiple arguments |

## Important Observations

1. `on()` registers a listener.
2. `emit()` triggers all listeners registered for that event.
3. Multiple listeners can subscribe to the same event.
4. Arguments passed through `emit()` are received by listeners in order.
5. `extends EventEmitter` allows custom classes to emit and listen to events.
6. `super()` initializes the parent EventEmitter.
7. EventEmitter executes listeners synchronously by default.
8. Event-driven architecture helps separate producers from consumers.

---
