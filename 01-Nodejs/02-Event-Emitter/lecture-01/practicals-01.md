# Lecture 1 Practicals: Event-Driven Programming Fundamentals

**How to use:** Build each practical yourself first, in its own file (for example `p1.js`). Run it, compare with the expected output, and only then read the solution at the end. Each practical takes about 15 to 25 minutes.

**Setup:** Node.js installed, then create a working folder. Every file starts with:

```js
const EventEmitter = require("node:events");
```

**Practicals:**

1. First events: `.on()`, `.emit()` and the return value
2. Refactor tightly coupled code into events
3. A class that emits events (`Switch`)
4. Chat room with a welcome bot
5. Sensor monitor with chained events

---

## Practical 1: First events

**Goal:** Get comfortable with `.on()`, `.emit()`, arguments, and the fact that early events are lost.

**Requirements:**

1. Create an emitter and register **two** listeners for `'greet'`: one prints `Hello, <name>!`, the other prints `Namaste, <name>!`.
2. Emit `'greet'` for three names.
3. Print the return value of `emit('greet', ...)` and of `emit('unknown')`.
4. Emit `'late'` **before** registering its listener, then register the listener and emit again. Show that only the second emit is received.

---

## Practical 2: Refactor tightly coupled code

**Goal:** Experience why the publisher-subscriber pattern makes code easier to extend.

**Starting code:**

```js
function saveOrder(order) {
  console.log(`Saved order ${order.id}`);
}
function sendEmail(order) {
  console.log(`Emailed receipt for ${order.id}`);
}
function updateInventory(order) {
  console.log(`Inventory updated for ${order.id}`);
}
function logAnalytics(order) {
  console.log(`Analytics logged for ${order.id}`);
}

function placeOrder(order) {
  saveOrder(order);
  sendEmail(order);
  updateInventory(order);
  logAnalytics(order);
}

placeOrder({ id: 101 });
```

**Requirements:**

1. Rewrite `placeOrder` so it only saves the order and emits `'order:placed'` with the order as the payload.
2. Register the three reactions as separate listeners.
3. Add a **new** reaction (`awardLoyaltyPoints`) **without editing `placeOrder`**.
4. Place two orders and check that the output is the same as before, plus the new reaction.

---

## Practical 3: A class that emits events

**Goal:** Extend `EventEmitter` so that your own class announces what happens to it.

**Requirements:**

1. Create `class Switch extends EventEmitter` with a `toggle()` method and a boolean `isOn` state (starts as `false`).
2. `toggle()` flips the state and emits `'on'` or `'off'`, followed by a general `'change'` event with the new state.
3. Attach listeners: one logs `Light is ON/OFF`, another counts how many times the switch changed.
4. Toggle five times and print the count.

---

## Practical 4: Chat room with a welcome bot

**Goal:** Practise multiple event types and see that listeners can trigger further events.

**Requirements:**

1. Create `class ChatRoom extends EventEmitter` with methods `join(user)`, `say(user, text)` and `leave(user)`. Each only emits an event (`'join'`, `'message'`, `'leave'`) and does not print anything itself.
2. Add listeners that print `* Asha joined`, `Asha: hello`, `* Asha left`.
3. Add a separate "bot" listener on `'join'` that calls `room.say('Bot', 'Welcome, <user>!')`.
4. Run: Asha joins, Asha says "hello", Ravi joins, Ravi says "hi Asha", Asha leaves.
5. Before running, predict the exact order of the printed lines for the two joins.

---

## Practical 5: Sensor monitor

**Goal:** Build a small producer and consumer system where one consumer produces a new event.

**Requirements:**

1. Create `class Sensor extends EventEmitter` with a method `feed(readings)` that emits `'reading'` with each value, then emits `'done'` after the last one.
2. Listener 1 on `'reading'`: prints `Reading: <value>°C`.
3. Listener 2 on `'reading'`: if the value is above 30, emits `'alert'` with the value.
4. A listener on `'alert'` prints `ALERT: <value>°C exceeds 30°C` and counts alerts.
5. A listener on `'done'` prints a summary: total readings and number of alerts.
6. Feed `[22, 28, 35, 31, 25]`.

---

---

# Solutions

## Solution 1: First events

```js
const EventEmitter = require("node:events");
const emitter = new EventEmitter();

emitter.on("greet", (name) => console.log(`Hello, ${name}!`));
emitter.on("greet", (name) => console.log(`Namaste, ${name}!`));

["Asha", "Ravi", "Meera"].forEach((name) => emitter.emit("greet", name));

console.log("emit(greet) returned:", emitter.emit("greet", "Test"));
console.log("emit(unknown) returned:", emitter.emit("unknown"));

emitter.emit("late", 1); // no listener yet: lost
emitter.on("late", (n) => console.log("late received", n));
emitter.emit("late", 2); // received
```

**Expected output:**

```
Hello, Asha!
Namaste, Asha!
Hello, Ravi!
Namaste, Ravi!
Hello, Meera!
Namaste, Meera!
Hello, Test!
Namaste, Test!
emit(greet) returned: true
emit(unknown) returned: false
late received 2
```

(The `Hello, Test!` and `Namaste, Test!` lines appear because the `emit` inside `console.log` runs its listeners before the `console.log` line itself prints.)

## Solution 2: Refactor tightly coupled code

```js
const EventEmitter = require("node:events");

const orders = new EventEmitter();

function saveOrder(order) {
  console.log(`Saved order ${order.id}`);
}
function sendEmail(order) {
  console.log(`Emailed receipt for ${order.id}`);
}
function updateInventory(order) {
  console.log(`Inventory updated for ${order.id}`);
}
function logAnalytics(order) {
  console.log(`Analytics logged for ${order.id}`);
}
function awardLoyaltyPoints(order) {
  console.log(`Loyalty points awarded for ${order.id}`);
}

orders.on("order:placed", sendEmail);
orders.on("order:placed", updateInventory);
orders.on("order:placed", logAnalytics);
orders.on("order:placed", awardLoyaltyPoints); // added without touching placeOrder

function placeOrder(order) {
  saveOrder(order);
  orders.emit("order:placed", order);
}

placeOrder({ id: 101 });
placeOrder({ id: 102 });
```

**Expected output (per order):**

```
Saved order 101
Emailed receipt for 101
Inventory updated for 101
Analytics logged for 101
Loyalty points awarded for 101
Saved order 102
...
```

`placeOrder` no longer knows about any reaction, so new reactions are just new `.on()` calls.

## Solution 3: A class that emits events

```js
const EventEmitter = require("node:events");

class Switch extends EventEmitter {
  constructor() {
    super();
    this.isOn = false;
  }
  toggle() {
    this.isOn = !this.isOn;
    this.emit(this.isOn ? "on" : "off");
    this.emit("change", this.isOn);
  }
}

const light = new Switch();
let changes = 0;

light.on("on", () => console.log("Light is ON"));
light.on("off", () => console.log("Light is OFF"));
light.on("change", () => {
  changes++;
});

for (let i = 0; i < 5; i++) light.toggle();
console.log("Total changes:", changes);
```

**Expected output:**

```
Light is ON
Light is OFF
Light is ON
Light is OFF
Light is ON
Total changes: 5
```

## Solution 4: Chat room with a welcome bot

```js
const EventEmitter = require("node:events");

class ChatRoom extends EventEmitter {
  join(user) {
    this.emit("join", user);
  }
  say(user, text) {
    this.emit("message", user, text);
  }
  leave(user) {
    this.emit("leave", user);
  }
}

const room = new ChatRoom();

room.on("join", (user) => console.log(`* ${user} joined`));
room.on("message", (user, text) => console.log(`${user}: ${text}`));
room.on("leave", (user) => console.log(`* ${user} left`));

// Bot registered AFTER the join printer, so it runs after it
room.on("join", (user) => room.say("Bot", `Welcome, ${user}!`));

room.join("Asha");
room.say("Asha", "hello");
room.join("Ravi");
room.say("Ravi", "hi Asha");
room.leave("Asha");
```

**Expected output:**

```
* Asha joined
Bot: Welcome, Asha!
Asha: hello
* Ravi joined
Bot: Welcome, Ravi!
Ravi: hi Asha
* Asha left
```

Why the order is like this: listeners of `'join'` run in registration order, so the "joined" line prints first. The bot listener then calls `say()`, which emits `'message'`, and that nested emit finishes completely (printing the bot line) before `join()` returns.

## Solution 5: Sensor monitor

```js
const EventEmitter = require("node:events");

class Sensor extends EventEmitter {
  feed(readings) {
    for (const value of readings) this.emit("reading", value);
    this.emit("done", readings.length);
  }
}

const sensor = new Sensor();
let alerts = 0;

sensor.on("reading", (v) => console.log(`Reading: ${v}°C`));

sensor.on("reading", (v) => {
  if (v > 30) sensor.emit("alert", v);
});

sensor.on("alert", (v) => {
  alerts++;
  console.log(`ALERT: ${v}°C exceeds 30°C`);
});

sensor.on("done", (total) => {
  console.log(`Summary: ${total} readings, ${alerts} alerts`);
});

sensor.feed([22, 28, 35, 31, 25]);
```

**Expected output:**

```
Reading: 22°C
Reading: 28°C
Reading: 35°C
ALERT: 35°C exceeds 30°C
Reading: 31°C
ALERT: 31°C exceeds 30°C
Reading: 25°C
Summary: 5 readings, 2 alerts
```

---

## Checklist after finishing

- [ ] I registered listeners before emitting.
- [ ] Producers only emit. They never call consumers directly.
- [ ] I can predict the output order, including nested emits (Practicals 4 and 5).
- [ ] I can explain why new reactions did not require editing the producer (Practical 2).
