# Lecture 2 Practicals: EventEmitter Core API

**How to use:** Build each practical yourself first, in its own file (for example `p1.js`). Run it, compare with the expected output, and only then read the solution at the end. Each practical takes about 20 to 30 minutes.

**Setup:** every file starts with:

```js
const EventEmitter = require("node:events");
```

**Practicals:**

1. Newsletter subscription system
2. Todo list with events, statistics and cleanup
3. Login guard (`once`, self-removing listener)
4. A tiny emitter utility library with tests
5. Stock price alerts

---

## Practical 1: Newsletter subscription system

**Goal:** Use `.on()`, `.off()` with stored function references, and `.emit()` return values.

**Requirements:**

1. Create `class Newsletter` that owns an internal `EventEmitter`.
2. `subscribe(email)` registers a **separate listener per subscriber** that prints `  -> <email> received "<title>"`. Subscribing the same email twice must not create a duplicate. Return `true` or `false` to say whether a subscription was created.
3. `unsubscribe(email)` removes that subscriber's listener.
4. `publish(title)` prints `Publishing "<title>"`, emits the `'article'` event and returns the result of `emit`.
5. A getter `count` returns the number of active subscribers.
6. Script: subscribe Asha, Ravi, Meera (and Asha again), publish one article, unsubscribe Ravi, publish another, unsubscribe everyone else, publish a third and print what `publish` returned.

---

## Practical 2: Todo list with events, statistics and cleanup

**Goal:** Combine several event types, `once`, shared statistics, and `removeAllListeners()`.

**Requirements:**

1. `class TodoList extends EventEmitter` with `add(text)`, `complete(id)` and `remove(id)`. Ids start at 1. Methods emit `'added'`, `'completed'`, `'removed'` with `(id, text)`. `complete` and `remove` return `false` (and emit nothing) for unknown ids, and `complete` returns `false` if the item is already done.
2. Three logging listeners printing `+ #<id> <text>`, `✓ #<id> <text>`, `- #<id> <text>`.
3. A statistics object `{ added, completed, removed }` updated by listeners registered in a **loop** over its keys.
4. A `once('added', ...)` listener printing `Congrats on your first todo!`.
5. Script: add two items, complete the first, remove the second, try to complete id 99, print the statistics.
6. Finally call `removeAllListeners()`, add another item, and show that nothing prints and `eventNames()` is empty.

---

## Practical 3: Login guard

**Goal:** Use `once`, a named listener that removes itself, and listeners that emit further events.

**Requirements:**

1. `class LoginGuard extends EventEmitter` with `attempt(password)`: the correct password is `'secret'`. It emits `'success'` or `'failure'`.
2. A logger listener on `'failure'` printing `Login failed`.
3. A **named** function `countFailures` on `'failure'` that increments a counter and prints `  failures: <n>`. On the third failure it removes itself and emits `'locked'`.
4. A `'success'` listener that resets the counter and prints `Login ok`.
5. A `once('success', ...)` listener printing `First successful login!`.
6. A `'locked'` listener printing `Account locked`.
7. Script (in order): wrong, correct, wrong, wrong, wrong, wrong, correct.

---

## Practical 4: Emitter utility library

**Goal:** Write reusable helpers on top of `on`, `off` and `listenerCount`, and verify them with `assert`.

**Requirements:** create `emitter-utils.js` exporting:

1. `onTimes(emitter, event, n, fn)`: runs `fn` for the first `n` emits, then removes itself. Returns an unsubscribe function.
2. `subscribe(emitter, event, fn)`: registers `fn`, returns an unsubscribe function.
3. `onceIf(emitter, event, predicate, fn)`: runs `fn` the **first time** `predicate(...args)` is true, then removes itself. Returns an unsubscribe function.
4. `offAll(emitter, event, fn)`: removes **every** registered instance of `fn` for `event`.

Write a test script using `node:assert` that checks all four, including that `listenerCount` returns to the expected value.

---

## Practical 5: Stock price alerts

**Goal:** Build a realistic use of self-removing listeners with conditions and cancellation.

**Requirements:**

1. `class PriceFeed extends EventEmitter` with `update(symbol, price)` emitting `'price'` with `(symbol, price)`.
2. `alertWhenAbove(feed, symbol, target, label)` registers a listener that fires **once**, the first time `symbol` reaches `target` or more. It prints `ALERT [<label>] <symbol> reached <price> (target <target>)` and removes itself. It returns a function that cancels the alert.
3. Script:
   - alerts: A (INFY, 1500), B (INFY, 1520), C (TCS, 3600), D (TCS, 3700), then cancel D;
   - updates: INFY 1490, INFY 1505, TCS 3650, INFY 1530, INFY 1540, TCS 3800;
   - finally print how many `'price'` listeners remain.

---

---

# Solutions

## Solution 1: Newsletter subscription system

```js
const EventEmitter = require("node:events");

class Newsletter {
  constructor() {
    this.bus = new EventEmitter();
    this.subs = new Map(); // email -> listener function
  }

  subscribe(email) {
    if (this.subs.has(email)) return false;
    const listener = (title) =>
      console.log(`  -> ${email} received "${title}"`);
    this.subs.set(email, listener);
    this.bus.on("article", listener);
    return true;
  }

  unsubscribe(email) {
    const listener = this.subs.get(email);
    if (!listener) return false;
    this.bus.off("article", listener);
    this.subs.delete(email);
    return true;
  }

  publish(title) {
    console.log(`Publishing "${title}"`);
    return this.bus.emit("article", title);
  }

  get count() {
    return this.bus.listenerCount("article");
  }
}

const news = new Newsletter();
console.log(news.subscribe("asha@example.com")); // true
console.log(news.subscribe("ravi@example.com")); // true
console.log(news.subscribe("meera@example.com")); // true
console.log(news.subscribe("asha@example.com")); // false (duplicate)
console.log("subscribers:", news.count); // 3

news.publish("Intro to Events");
news.unsubscribe("ravi@example.com");
news.publish("Pub/Sub Pattern");

news.unsubscribe("asha@example.com");
news.unsubscribe("meera@example.com");
console.log("publish returned:", news.publish("Nobody Reads This"));
```

**Expected output:**

```
true
true
true
false
subscribers: 3
Publishing "Intro to Events"
  -> asha@example.com received "Intro to Events"
  -> ravi@example.com received "Intro to Events"
  -> meera@example.com received "Intro to Events"
Publishing "Pub/Sub Pattern"
  -> asha@example.com received "Pub/Sub Pattern"
  -> meera@example.com received "Pub/Sub Pattern"
Publishing "Nobody Reads This"
publish returned: false
```

The key idea: each subscriber has its **own stored function reference**, which is what makes `off` possible.

## Solution 2: Todo list

```js
const EventEmitter = require("node:events");

class TodoList extends EventEmitter {
  constructor() {
    super();
    this.items = new Map();
    this.nextId = 1;
  }
  add(text) {
    const id = this.nextId++;
    this.items.set(id, { text, done: false });
    this.emit("added", id, text);
    return id;
  }
  complete(id) {
    const item = this.items.get(id);
    if (!item || item.done) return false;
    item.done = true;
    this.emit("completed", id, item.text);
    return true;
  }
  remove(id) {
    const item = this.items.get(id);
    if (!item) return false;
    this.items.delete(id);
    this.emit("removed", id, item.text);
    return true;
  }
}

const todos = new TodoList();
const stats = { added: 0, completed: 0, removed: 0 };

todos.on("added", (id, text) => console.log(`+ #${id} ${text}`));
todos.on("completed", (id, text) => console.log(`✓ #${id} ${text}`));
todos.on("removed", (id, text) => console.log(`- #${id} ${text}`));

for (const type of Object.keys(stats)) {
  todos.on(type, () => {
    stats[type]++;
  });
}

todos.once("added", () => console.log("Congrats on your first todo!"));

const first = todos.add("Buy milk");
const second = todos.add("Write notes");
todos.complete(first);
todos.remove(second);
console.log(todos.complete(99)); // false
console.log("stats:", stats);

todos.removeAllListeners();
todos.add("Silent item"); // nothing printed
console.log("events left:", todos.eventNames());
```

**Expected output:**

```
+ #1 Buy milk
Congrats on your first todo!
+ #2 Write notes
✓ #1 Buy milk
- #2 Write notes
false
stats: { added: 2, completed: 1, removed: 1 }
events left: []
```

The congratulation prints right after the first `+` line because `once` was registered after the logger, so it runs second.

## Solution 3: Login guard

```js
const EventEmitter = require("node:events");

class LoginGuard extends EventEmitter {
  attempt(password) {
    if (password === "secret") this.emit("success");
    else this.emit("failure", password);
  }
}

const guard = new LoginGuard();
let failures = 0;

guard.on("failure", () => console.log("Login failed"));

function countFailures() {
  failures++;
  console.log(`  failures: ${failures}`);
  if (failures >= 3) {
    guard.off("failure", countFailures); // remove itself
    guard.emit("locked");
  }
}
guard.on("failure", countFailures);

guard.on("success", () => {
  failures = 0;
  console.log("Login ok");
});
guard.once("success", () => console.log("First successful login!"));
guard.on("locked", () => console.log("Account locked"));

["wrong", "secret", "wrong", "wrong", "wrong", "wrong", "secret"].forEach(
  (pw) => guard.attempt(pw),
);
```

**Expected output:**

```
Login failed
  failures: 1
Login ok
First successful login!
Login failed
  failures: 1
Login failed
  failures: 2
Login failed
  failures: 3
Account locked
Login failed
Login ok
```

Notes: the first success resets the counter, so the lock only happens after three failures in a row. After the lock, `countFailures` is gone, so later failures only print `Login failed`. The `once` listener fired only for the first success. (A real system would also refuse further attempts once locked. Here we only practise the events.)

## Solution 4: Emitter utility library

**emitter-utils.js**

```js
function onTimes(emitter, event, n, fn) {
  let count = 0;
  function wrapper(...args) {
    count++;
    if (count >= n) emitter.off(event, wrapper);
    return fn.apply(this, args);
  }
  emitter.on(event, wrapper);
  return () => emitter.off(event, wrapper);
}

function subscribe(emitter, event, fn) {
  emitter.on(event, fn);
  return () => emitter.off(event, fn);
}

function onceIf(emitter, event, predicate, fn) {
  function wrapper(...args) {
    if (!predicate(...args)) return;
    emitter.off(event, wrapper);
    return fn.apply(this, args);
  }
  emitter.on(event, wrapper);
  return () => emitter.off(event, wrapper);
}

function offAll(emitter, event, fn) {
  while (emitter.listenerCount(event, fn) > 0) {
    emitter.off(event, fn);
  }
}

module.exports = { onTimes, subscribe, onceIf, offAll };
```

**test.js**

```js
const assert = require("node:assert");
const EventEmitter = require("node:events");
const { onTimes, subscribe, onceIf, offAll } = require("./emitter-utils");

// onTimes
{
  const e = new EventEmitter();
  const got = [];
  onTimes(e, "x", 2, (n) => got.push(n));
  [1, 2, 3].forEach((n) => e.emit("x", n));
  assert.deepStrictEqual(got, [1, 2]);
  assert.strictEqual(e.listenerCount("x"), 0);
}

// subscribe
{
  const e = new EventEmitter();
  const got = [];
  const unsubscribe = subscribe(e, "x", (n) => got.push(n));
  e.emit("x", 1);
  unsubscribe();
  e.emit("x", 2);
  assert.deepStrictEqual(got, [1]);
  assert.strictEqual(e.listenerCount("x"), 0);
}

// onceIf
{
  const e = new EventEmitter();
  const got = [];
  onceIf(
    e,
    "x",
    (n) => n > 10,
    (n) => got.push(n),
  );
  [1, 5, 11, 20].forEach((n) => e.emit("x", n));
  assert.deepStrictEqual(got, [11]);
  assert.strictEqual(e.listenerCount("x"), 0);
}

// offAll
{
  const e = new EventEmitter();
  function f() {}
  e.on("x", f);
  e.on("x", f);
  e.on("x", f);
  e.on("x", () => {});
  offAll(e, "x", f);
  assert.strictEqual(e.listenerCount("x"), 1);
}

console.log("All utility tests passed");
```

**Expected output:**

```
All utility tests passed
```

## Solution 5: Stock price alerts

```js
const EventEmitter = require("node:events");

class PriceFeed extends EventEmitter {
  update(symbol, price) {
    this.emit("price", symbol, price);
  }
}

function alertWhenAbove(feed, symbol, target, label) {
  function check(sym, price) {
    if (sym !== symbol || price < target) return;
    feed.off("price", check); // fire only once
    console.log(
      `ALERT [${label}] ${symbol} reached ${price} (target ${target})`,
    );
  }
  feed.on("price", check);
  return () => feed.off("price", check); // cancel function
}

const feed = new PriceFeed();

alertWhenAbove(feed, "INFY", 1500, "A");
alertWhenAbove(feed, "INFY", 1520, "B");
alertWhenAbove(feed, "TCS", 3600, "C");
const cancelD = alertWhenAbove(feed, "TCS", 3700, "D");
cancelD();

feed.update("INFY", 1490);
feed.update("INFY", 1505);
feed.update("TCS", 3650);
feed.update("INFY", 1530);
feed.update("INFY", 1540);
feed.update("TCS", 3800);

console.log("Remaining price listeners:", feed.listenerCount("price"));
```

**Expected output:**

```
ALERT [A] INFY reached 1505 (target 1500)
ALERT [C] TCS reached 3650 (target 3600)
ALERT [B] INFY reached 1530 (target 1520)
Remaining price listeners: 0
```

Alert D never fires because it was cancelled, and the others removed themselves after firing.

---

## Checklist after finishing

- [ ] I stored function references so that I could remove listeners later.
- [ ] I can explain why each subscriber in Practical 1 needs its own listener function.
- [ ] I used `once` and a self-removing named listener, and can explain the difference (Practical 3).
- [ ] I can write helper functions that return an unsubscribe function (Practicals 4 and 5).
