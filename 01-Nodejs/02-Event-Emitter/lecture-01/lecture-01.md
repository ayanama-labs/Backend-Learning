# Lecture 1: Event-Driven Programming Fundamentals

## 1. What is an event?

An **event** is a signal that something has happened. It carries a name (like `'login'` or `'data'`) and optionally some data about what happened.

- Real-world analogy: a doorbell. The ring is the event, and whoever hears it decides what to do (open the door, ignore it, check the camera).
- In software: a click, an incoming HTTP request, a file finishing reading, a user signing up.
- The one who announces the event doesn't need to know who is listening or what they will do.

## 2. Event-driven vs sequential programming

|         | Sequential                         | Event-driven                         |
| ------- | ---------------------------------- | ------------------------------------ |
| Flow    | Top to bottom, in a fixed order    | Reacts to things as they happen      |
| Control | The program decides what runs next | Events decide what runs next         |
| Waiting | Often blocks until a step finishes | Registers a reaction and moves on    |
| Example | Read file, process, print          | "When the file is ready, process it" |

```js
// Sequential: fixed order, each step waits for the previous one
step1();
step2();
step3();

// Event-driven: define reactions first, they run when events occur
emitter.on("step1Done", step2);
emitter.on("step2Done", step3);
```

Node.js is built around this model, which is why it handles many connections efficiently without blocking.

## 3. Event producers and consumers

- **Producer (emitter):** the code that announces "this happened."
- **Consumer (listener/handler):** a function that runs in response.
- One event can have **many consumers**, and one producer can emit **many different events**.
- They are **loosely coupled**: the producer doesn't import or call the consumers directly.

## 4. Publisher-subscriber pattern

A design pattern where:

1. **Subscribers** register interest in a named event.
2. **Publishers** announce the event by name.
3. All subscribers of that name get notified.

```
Publisher ──emit('order:placed', data)──▶ [ Event channel ] ──▶ Email service
                                                            ──▶ Inventory service
                                                            ──▶ Analytics
```

**Benefits:** decoupling, easy to add or remove reactions without touching the publisher, and cleaner, more modular code.

## 5. Why do we need EventEmitter?

Without it, you'd hard-wire everything:

```js
function placeOrder(order) {
  saveOrder(order);
  sendEmail(order); // placeOrder must know about every consequence
  updateInventory(order);
  logAnalytics(order);
}
```

Adding a new reaction means editing `placeOrder`. With EventEmitter, `placeOrder` just emits `'order:placed'` and other code subscribes independently.

EventEmitter is Node's **built-in implementation** of the publisher-subscriber pattern. Many core modules (`http`, `fs` streams, `net`, `process`) inherit from it, so understanding it explains how much of Node works.

## 6. EventEmitter architecture and basic working

Conceptually, an emitter keeps a **registry** that maps event names to arrays of listener functions:

```
{
  'login':  [listenerA, listenerB],
  'logout': [listenerC],
}
```

- `.on(name, fn)` adds `fn` to the array for `name`.
- `.emit(name, ...args)` looks up the array and calls each listener **in order, synchronously**, passing the arguments.
- If nothing is listening, `emit` does nothing and returns `false`. If listeners exist, it returns `true`.

## 7. Creating an EventEmitter instance

```js
const EventEmitter = require("node:events"); // CommonJS
// or: import EventEmitter from 'node:events'; // ES modules

const emitter = new EventEmitter();
```

Common pattern: extend it so your own class can emit events.

```js
class Notifier extends EventEmitter {}
const notifier = new Notifier();
```

## 8. First event with `.on()` and `.emit()`

```js
const EventEmitter = require("node:events");
const emitter = new EventEmitter();

// Subscribe
emitter.on("greet", (name) => {
  console.log(`Hello, ${name}!`);
});

// Publish
emitter.emit("greet", "Asha"); // Hello, Asha!
```

Key points to remember:

- **Register the listener before emitting.** An event emitted with no listeners is simply lost.
- Event names are usually strings (symbols also work).
- Extra arguments to `emit` are passed to the listener in order.
- `emit` runs listeners **synchronously**: the line after `emit()` runs only after all listeners finish.

```js
emitter.on("ping", () => console.log("listener"));
console.log("before");
emitter.emit("ping");
console.log("after");
// before → listener → after
```

## Practice: basic notification system

```js
const EventEmitter = require("node:events");
const notifier = new EventEmitter();

// Consumers
notifier.on("notify", (user, message) => {
  console.log(`[Console] ${user}: ${message}`);
});

notifier.on("notify", (user) => {
  console.log(`[Log] Notification delivered to ${user}`);
});

// Producer
function sendNotification(user, message) {
  notifier.emit("notify", user, message);
}

sendNotification("Asha", "Your order has shipped");
sendNotification("Ravi", "New message received");
```

**Try extending it:** add a second listener that only reacts to a specific user, and emit a second event type like `'alert'` with its own listener.

## Quick revision

- Event = a named signal that something happened.
- Event-driven = flow is controlled by events, not a fixed line of steps.
- Producers emit, consumers listen, and neither needs to know about the other.
- EventEmitter = Node's built-in pub-sub: `new EventEmitter()`, `.on()` to subscribe, `.emit()` to publish.
- Listeners run synchronously, in registration order, and must be registered before the emit.
