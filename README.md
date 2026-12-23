# JavaScript & React Field Guide: Conventions, Foundations & Quirks

A practical reference on writing clean JavaScript, understanding what the language is *actually* doing under the hood, and structuring React projects without painting yourself into a corner.

JavaScript (officially **ECMAScript**) gets a new spec every June. **ES6 (ES2015)** was the massive turning point that gave us modern JS, and every release since (all the way through **ES2025/ES2026**) has quietly sanded down old rough edges. Instead of old ES6 compatibility tables, check [MDN's Baseline status](https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility) or [Can I Use](https://caniuse.com/) before using brand-new features on a live site.

### Interactive Companion Labs (Built on CodePen)
Click through any of these live sandboxes as you read:
* [Loop Closure & Scope Simulator](https://codepen.io/editor/rforcier2/pen/01a2a13c-4006-7eab-951c-dc75274bb92d) — `var` vs. `let` in loops & private closure counters
* [Reference vs. Copy Sandbox](https://codepen.io/editor/rforcier2/pen/01a2a136-a897-7815-9019-8ef64c227840) — `=`, `{ ...spread }`, `structuredClone()`, `Object.freeze()`, and `.sort()` vs. `.toSorted()`
* [JS Equality & Coercion Workbench](https://codepen.io/editor/rforcier2/pen/01a2a12e-1d3d-709c-8111-16d2a4d36158) — `===`, `==`, `Object.is()`, `??` vs. `||`, and `["10", "10", "10"].map(parseInt)`
* [Async Race Track](https://codepen.io/editor/rforcier2/pen/01a29f9e-8707-7b3a-9626-e2cd32740121) — sequential `await`, `Promise.all()`, `Promise.allSettled()`, `Promise.race()`, and `AbortController`

### Good JavaScript & Web Resources
* [MDN Web Docs (JavaScript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript) — The gold standard reference.
* [The Modern JavaScript Tutorial (javascript.info)](https://javascript.info/) — Way better than W3Schools for understanding *why* things work.
* [Can I Use](https://caniuse.com/) — Browser support at a glance.
* **More of my working examples:** [CodePen (@rforcier2)](https://codepen.io/rforcier2) · [GitHub portfolio (@rforcier2)](https://rforcier2.github.io/)  · [GitHub (@rforcier2)](https://github.com/rforcier2)

### Good React & React Native Resources
* [React Official Docs (react.dev)](https://react.dev/) — Written around function components, Hooks, and React 19.
* [React Native Docs](https://reactnative.dev/docs/getting-started) — Core native APIs and the modern New Architecture.
* [Expo](https://docs.expo.dev/) — The go-to starting point for building universal React Native + Web apps.
* [React Native for Web](https://necolas.github.io/react-native-web/) — Sharing React Native UI primitives in the browser.
* [Redux Toolkit](https://redux-toolkit.js.org/) & [Zustand](https://zustand-demo.pmnd.rs/) — Modern state management without the old boilerplate.
* [TanStack Query](https://tanstack.com/query) — Handles API fetching, caching, and syncing so you don't cram server data into global state.

---

## Table of Contents
1. [Style, Naming & Readable Code](#1-style-naming--readable-code)
2. [Core JavaScript Foundations](#2-core-javascript-foundations)
   * [Avoiding Global Scope & Actually Understanding Closures](#a-avoid-global-scope-and-actually-understand-closures)
   * [`const`, `let`, `var` & Where to Declare Them](#b-const-let-var--where-to-declare-them)
   * [Primitives vs. Objects (And Never `new String()`)](#c-primitives-vs-objects-and-never-new-string)
   * [Dynamic Typing & Coercion](#d-dynamic-typing--coercion)
   * [Equality: `===`, `==`, and `Object.is()`](#e-equality---and-objectis)
3. [Modern JavaScript You'll Actually Use Every Day](#3-modern-javascript-youll-actually-use-every-day)
   * [Arrows, Destructuring & Spread](#arrows-destructuring--spread)
   * [Optional Chaining (`?.`) & Nullish Coalescing (`??`)](#optional-chaining--nullish-coalescing-)
   * [Classes, Private Fields, `this` & Prototypes](#classes-private-fields-this--prototypes)
   * [Iterators, `for...of`, `for...in` & Generators](#iterators-forof-forin--generators)
   * [Non-Mutating Array Methods, `Map` & `Set`](#non-mutating-array-methods-map--set)
   * [Promises, `async / await` & Real-World `fetch`](#promises-async--await--real-world-fetch)
   * [Two Small-Project Habits That Pay Off Later](#two-small-project-habits-that-pay-off-later)
4. [React, State & Organizing Your Workspace](#4-react-state--organizing-your-workspace)
5. [The "Wait, Why Did It Do That?" Corner (Traps & Clever Tricks)](#5-the-wait-why-did-it-do-that-corner-traps--clever-tricks)

---

# 1. Style, Naming & Readable Code

Comments should explain **why** a piece of code exists—especially weird edge cases, tradeoffs, or workarounds—not narrate obvious syntax or give your life story. Good code tells the reader *what* is happening; a good comment tells them *why you didn't do it the other way*.

P.S. Don't be afraid of whitespace. And on any project with more than a couple of files, let a formatter like **Prettier** and a linter like **ESLint** handle spacing and semicolons automatically so your brain stays free for actual logic.

### Naming Conventions
* **`camelCase`** for variables, functions, methods, and object properties (`toCelsius`, `totalPrice`).
* **`PascalCase`** for Classes and React Components (`Rectangle`, `HeaderButton`).
* **`UPPER_SNAKE_CASE`** for true module-level constants and config values (`MAX_RETRIES`, `STORAGE_KEY`).
* **Boolean prefixes:** Name booleans like yes/no questions (`isLoading`, `hasError`, `canSubmit`).
* **No hyphens:** Hyphens mean subtraction in JavaScript (`first-name` is invalid).

### Spaces, Arrays & Trailing Commas
Put spaces around operators (`=`, `+`, `-`, `*`, `/`) and after commas.

Unlike the old IE8 days, **trailing commas in multi-line JavaScript arrays, objects, and parameter lists are now considered good practice**. When you add a new item later, Git only shows one changed line instead of two. *(Just remember: **JSON** still forbids trailing commas.)*

```js
const total = subtotal + tax;

const cars = [
  "Volvo",
  "Saab",
  "Fiat", // Trailing comma: valid JS, cleaner Git diffs!
];

console.log(cars); // ["Volvo", "Saab", "Fiat"]
```

### General Rules for Statements
* Put the opening `{` at the end of the first line with one space before it.
* Put the closing `}` on its own line.
* Don't put a semicolon after blocks like `if`, `for`, or function declarations—do put one after variable assignments and object expressions.

#### Functions
```js
// Function declaration (hoisted to the top of its scope)
function toCelsius(fahrenheit) {
  return (5 / 9) * (fahrenheit - 32);
}

// Arrow function with implicit return (runs top-to-bottom like any const)
const toCelsiusArrow = (f) => (5 / 9) * (f - 32);
```

A few quick notes on arrow functions:
* Single parameters don't *require* parentheses (`f => ...`), though keeping `(f) => ...` stays consistent if you later add a default value or TypeScript type. Zero or multiple parameters always need `()`.
* Omit `{}` for a single expression to return it automatically. Add `{}` and an explicit `return` once you need multiple steps.
* **Handy trick for returning objects:** Wrap the object in `()` so JavaScript doesn't mistake `{` for a function body:

```js
const createUser = (name, role = "member") => ({
  name, // Shorthand for name: name
  role,
  createdAt: Date.now(),
});

const greet = (name, title) => {
  const year = new Date().getFullYear();
  return `Hello ${title} ${name}, welcome to ${year}.`; // Template literals beat '+' soup
};
```

#### Loops & Conditionals
Always declare loop counters with `let`—forgetting it silently creates a global variable!

```js
let sum = 0;
for (let i = 0; i < 5; i++) {
  sum += i;
}

const greeting = time < 20 ? "Good day" : "Good evening";

// Use a full if/else once branches do more than pick a simple value
if (time < 20) {
  greetingMessage = "Good day";
} else {
  greetingMessage = "Good evening";
}
```

#### Objects
```js
const person = {
  firstName: "John",
  lastName: "Doe",
  age: 50,
  eyeColor: "blue",
};
```

---

# 2. Core JavaScript Foundations

*(Need the full list of reserved keywords like `async`, `yield`, `typeof`, `in`, or `instanceof`? Bookmark [MDN's Lexical Grammar](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#keywords) rather than trying to memorize all 40.)*

## A. Avoid Global Scope (And Actually Understand Closures)

Variables declared at the top level of a classic `<script>` become **global**—any script, third-party widget, or browser extension on the page can read or overwrite them.

```js
// Fragile: anything on the page can accidentally overwrite `count`
let count = 0;
function add() {
  count += 1;
}
```

To keep state private, wrap it in a function scope or an **ES Module** (`<script type="module">`, which automatically gives every file its own private scope). When you're working in a classic script (like an older CodePen setup without `type="module"`), an **IIFE** (*Immediately Invoked Function Expression*) keeps everything off `window`:

```js
const createCounter = (start = 0) => {
  let count = start; // Private — unreachable from outside

  return () => {
    count += 1;
    return count;
  };
};

const nextCount = createCounter();
console.log(nextCount()); // 1
console.log(nextCount()); // 2
```

> **A closure is a function that remembers variables from the scope where it was created, even after that outer function has finished running.**

Notice what happened above: `createCounter()` ran once and returned an inner function. Even though `createCounter` is done, that returned function still holds a live reference to `count`. Nobody else can touch `count` directly—they can only go through `nextCount()`.

* **Try it live:** [Loop Closure & Scope Simulator](https://codepen.io/editor/rforcier2/pen/01a2a13c-4006-7eab-951c-dc75274bb92d) · [Finger Guessing Game](https://codepen.io/rforcier2/pen/mZooNq)

Wiring a closure to the DOM cleanly looks like this (using `addEventListener` so we don't clobber other click handlers, and `textContent` instead of `innerHTML` so we stay XSS-safe):

```html
<button id="countButton" type="button">Count!</button>
<p id="number">0</p>

<script type="module">
  const countButton = document.getElementById("countButton");
  const numberEl = document.getElementById("number");

  const nextCount = (() => {
    let count = 0;
    return () => ++count;
  })();

  countButton.addEventListener("click", () => {
    numberEl.textContent = nextCount();
  });
</script>
```

### Classic Closure Trap: `var` vs. `let` in Loops
If you've ever seen a JS puzzle with `setTimeout` inside a loop, this is why it behaves so weirdly (step through it live in the [Loop Closure & Scope Simulator](https://codepen.io/editor/rforcier2/pen/01a2a13c-4006-7eab-951c-dc75274bb92d)):

```js
// With var: one shared `i` for the whole function — logs 3, 3, 3
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var:", i), 10);
}

// With let: JavaScript creates a fresh `i` binding per iteration — logs 0, 1, 2
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log("let:", i), 10);
}
```

## B. `const`, `let`, `var` & Where to Declare Them

| Keyword | Scope | Can Reassign? | Hoisted? | When to Use |
| :--- | :--- | :--- | :--- | :--- |
| **`const`** | Block `{}` | No | Yes (TDZ) | **Default choice** for almost everything |
| **`let`** | Block `{}` | Yes | Yes (TDZ) | Counters, accumulators, values that truly change |
| **`var`** | Function | Yes | Yes (`undefined`) | Legacy code only — avoid in new code |

**Old habit vs. modern habit:** You used to hear *"declare all variables at the top of the function."* That was a survival tactic for `var` because `var` ignores `{}` blocks and hoists to the top of the function anyway. With `const` and `let`, declare variables **as close to where you use them as possible**, inside the smallest block that needs them.

```js
if (true) {
  var leaked = 5;
  let contained = 5;
}
console.log(leaked);    // 5 (escaped the if-block!)
console.log(contained); // ReferenceError: contained is not defined
```

**Two subtle things that will save you a lot of head-scratching:**

1. **The Temporal Dead Zone (TDZ):** `let` and `const` *are* technically hoisted—the engine knows they exist in that block—but you aren't allowed to touch them until execution passes their declaration line. Reading them early throws a `ReferenceError` instead of silently handing you `undefined`.
2. **`const` locks the variable binding, not the object inside it:**

```js
const config = { theme: "dark" };
config.theme = "light"; // Allowed — we mutated the object, not the binding
// config = {};         // TypeError: Assignment to constant variable

// Want a genuinely read-only flat object? Freeze it:
const MODES = Object.freeze({ EDIT: "edit", PREVIEW: "preview" });

// Want a true deep copy before modifying nested data? Use built-in structuredClone():
const draftCopy = structuredClone(config);
```

## C. Primitives vs. Objects (And Never `new String()`)

Never wrap primitives in `new String()`, `new Number()`, or `new Boolean()`. It turns a lightweight primitive into a boxed object and breaks equality checks in bizarre ways:

```js
const a = "John";
const b = new String("John");

console.log(typeof a); // "string"
console.log(typeof b); // "object"
console.log(a === b);  // false
```

Stick to literals:
```js
const obj = {};
const str = "";
const num = 0;
const bool = false;
const arr = [];
const regex = /\d+/;
const fn = () => {};
```

**Value vs. Reference:** Primitives (`string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`) are compared by **value**. Objects, arrays, and functions are compared by **reference** (whether two variables point to the exact same slot in memory):

```js
const obj1 = { key: "value" };
const obj2 = { key: "value" };
const obj3 = obj1;

console.log(obj1 === obj2); // false (two separate objects that happen to look alike)
console.log(obj1 === obj3); // true  (same reference)
```

* **Try it live:** [Reference vs. Copy Sandbox on CodePen](https://codepen.io/editor/rforcier2/pen/01a2a136-a897-7815-9019-8ef64c227840) — watch memory boxes update in real time across `=`, `{ ...spread }`, `structuredClone()`, and `Object.freeze()`.

## D. Dynamic Typing & Coercion

JavaScript is dynamically typed—a variable doesn't lock to a type, only its current value has a type:

```js
let answer = 42;
answer = "Thanks for all the fish..."; // Completely valid in JS
```

That flexibility is great for prototyping, and it's also why people eventually reach for **TypeScript** once a project grows beyond a few files. Even in plain JS, keep a variable's type consistent over its lifetime so the next reader (probably you in six months) isn't guessing what `answer` holds.

## E. Equality: `===`, `==`, and `Object.is()`

* `==` (loose equality) converts mismatched types using a notoriously quirky rulebook before comparing.
* `===` (strict equality) checks **both type and value** with zero coercion. Use `===` and `!==` by default.

```js
"1" == 1;           // true  (coerced)
0 == false;         // true  (coerced)
"" == 0;            // true  (coerced)
null == undefined;  // true

"1" === 1;          // false
0 === false;        // false
null === undefined; // false
```

**Two clever equality tools worth knowing:**

1. **The ONE time `==` is a clean shortcut:** `value == null` is `true` for *both* `null` and `undefined`, and `false` for everything else (`0`, `""`, `false`, `NaN`):
```js
if (userInput == null) {
  // Runs ONLY if userInput is null or undefined
}
```

2. **`Object.is()` for the edge cases `===` misses:**
```js
NaN === NaN;         // false (even though both are NaN!)
Object.is(NaN, NaN); // true

+0 === -0;           // true
Object.is(+0, -0);   // false
```
Fun fact: `Object.is()` is the exact check React uses internally to decide whether a `useState` update actually changed your state.

* **Try it live:** [JS Equality & Coercion Workbench on CodePen](https://codepen.io/editor/rforcier2/pen/01a2a12e-1d3d-709c-8111-16d2a4d36158) — test any pair of values side by side across `===`, `==`, `Object.is()`, `??`, `||`, and `+`.

---

# 3. Modern JavaScript You'll Actually Use Every Day

## Arrows, Destructuring & Spread
Destructuring pulls values out of arrays and objects without repetitive boilerplate:

```js
const materials = ["Hydrogen", "Helium", "Lithium", "Beryllium"];
const lengths = materials.map((el) => el.length); // [8, 6, 7, 9]

// Object destructuring with renaming & defaults
const response = { temp: 74, humidity: 58 };
const { temp: temperature, humidity, wind = 0 } = response;

// Clean variable swap with array destructuring (no temp variable needed!)
let a = 10;
let b = 25;
[a, b] = [b, a]; // a is 25, b is 10
```

## Optional Chaining (`?.`) & Nullish Coalescing (`??`)
These two operators eliminated half of the defensive `if (a && a.b && a.b.c)` code in modern JS.

```js
const city = user?.address?.city ?? "Unknown";
```

**Why `??` beats `||` for defaults:**
`||` falls back on *any* falsy value (`0`, `""`, `false`, `NaN`). `??` falls back **only** on `null` or `undefined`.

```js
const retriesFromConfig = 0;

const bad  = retriesFromConfig || 3; // 3 (oops! 0 was a valid choice)
const good = retriesFromConfig ?? 3; // 0 (respects 0, "", and false)
```

## Classes, Private Fields, `this` & Prototypes

JavaScript classes are clean syntax over JavaScript's prototype system. Modern JS also supports real **private fields** prefixed with `#` (enforced by the engine, not just a naming convention) and built-in math helpers like `Math.hypot()`:

```js
class Rectangle {
  #width;
  #height;

  constructor(width, height) {
    this.#width = width;
    this.#height = height;
  }

  // Getters act like read-only computed properties
  get area() {
    return this.#width * this.#height;
  }

  get perimeter() {
    return 2 * (this.#width + this.#height);
  }

  get diagonal() {
    // Math.hypot(a, b) computes sqrt(a^2 + b^2) cleanly and avoids overflow
    return Math.hypot(this.#width, this.#height);
  }

  // Returning `this` enables method chaining
  scale(factor) {
    this.#width *= factor;
    this.#height *= factor;
    return this;
  }
}

const mySquare = new Rectangle(20, 20);
console.log(mySquare.area);                        // 400
console.log(mySquare.perimeter);                   // 80
console.log(Number(mySquare.diagonal.toFixed(2))); // 28.28
```

*(Note: Unlike older advice, a class does **not** require you to write an empty `constructor() {}`—JavaScript supplies a default one automatically if you omit it.)*

### How `this` Actually Works
* Inside a **regular function/method**, `this` depends on **how the function is called** (usually the object to the left of the dot: `mySquare.scale(2)`). If you detach a method and pass it as a callback (`setTimeout(mySquare.scale, 100)`), `this` gets lost.
* Inside an **arrow function**, there is no own `this`—it inherits `this` from the surrounding scope where it was written. That's why arrow functions are so handy inside event handlers and callbacks.

### Prototypes — And Why You Shouldn't Monkey-Patch Built-Ins
Every method you define inside a `class` automatically lives on `ClassName.prototype`—so 10,000 instances share **one** copy of the method in memory instead of duplicating it 10,000 times.

JavaScript *will* technically let you tack custom methods onto built-in prototypes like `String.prototype` or `Array.prototype`—**don't do it.** It's called *monkey-patching*, and it causes nasty collisions with third-party libraries and future ECMAScript updates (a famous example happened when `Array.prototype.flatten` had to be renamed `.flat()` because an older library had already patched `.flatten`).

Instead, write a plain, reusable helper function:

```js
// Avoid:
// String.prototype.lastIndex = function () { return this.length - 1; };

// Prefer: predictable, testable, zero collision risk
const lastIndex = (str) => str.length - 1;
console.log(lastIndex("people love me")); // 13
```

## Iterators, `for...of`, `for...in` & Generators

* **`for...of`** loops over **values** of any *iterable* (Arrays, Strings, Maps, Sets, NodeLists, Generators). This is almost always what you want.
* **`for...in`** loops over **enumerable string keys** of an object—including inherited keys from its prototype chain. Avoid using `for...in` on arrays!

```js
const scores = [10, 20, 30];

for (const value of scores) {
  console.log(value + 1); // 11, 21, 31
}

// Trap: `key` here is a STRING ("0", "1", "2"), NOT a number!
for (const key in scores) {
  console.log(key + 1);   // "01", "11", "21" (string concatenation!)
}

// Need keys + values of a plain object? Use Object.entries():
for (const [key, val] of Object.entries({ a: 1, b: 2 })) {
  console.log(key, val);
}
```

### Clever Pattern: Generators (`function*`)
A generator function can **pause** mid-loop with `yield` and hand control back to the caller until `.next()` is called again. This is one of the cleanest ways in JavaScript to separate *algorithm logic* from *UI animation or timing* (I use this in my [Sorting Studio on CodePen](https://codepen.io/editor/rforcier2/pen/01a29c62-9458-792a-a715-acdeab1da77c) so the same pure sorting code can either animate step-by-step at 60fps or benchmark silently in under a millisecond):

```js
function* countdown(start) {
  for (let n = start; n > 0; n--) {
    yield n; // Pauses right here until the caller asks for the next value
  }
  return "Liftoff!";
}

const timer = countdown(3);
console.log(timer.next()); // { value: 3, done: false }
console.log(timer.next()); // { value: 2, done: false }
console.log(timer.next()); // { value: 1, done: false }
console.log(timer.next()); // { value: "Liftoff!", done: true }
```

*(Bonus: ES2025 added lazy **Iterator helpers** like `.map()`, `.filter()`, and `.take()` directly onto iterators and generators—so you can pull the first 5 matching items from a massive or even infinite generator without building a giant intermediate array!)*

## Non-Mutating Array Methods, `Map` & `Set`

One of JavaScript's classic landmines is that `.sort()` and `.reverse()` **mutate the original array in place**—and `.sort()` converts numbers to strings by default (`[10, 2, 1].sort()` gives `[1, 10, 2]`!).

Modern JS gives us copy-safe equivalents (`.toSorted()`, `.toReversed()`, `.toSpliced()`, `.with()`), plus `Object.groupBy()`:

```js
const nums = [10, 2, 1, 25];

const sorted = nums.toSorted((a, b) => a - b); // [1, 2, 10, 25]
console.log(nums);                             // [10, 2, 1, 25] (untouched!)

const updated = nums.with(1, 99);              // [10, 99, 1, 25]
```

* **Try it live:** Test `.sort()` vs. `.toSorted()` and `.with()` in the bottom panel of the [Reference vs. Copy Sandbox](https://codepen.io/editor/rforcier2/pen/01a2a136-a897-7815-9019-8ef64c227840).

And reach for **`Map`** and **`Set`** when plain objects or arrays start fighting you:
* **`Map`** is purpose-built for dynamic key/value lookups and caches—keys can be any type, `.size` is instant, and there are no prototype keys to collide with. *(ES2026 even added `map.getOrInsert(key, defaultValue)` so you don't have to write `if (!map.has(k)) map.set(k, v)` anymore.)*
* **`Set`** stores unique values with O(1) `.has()` checks, and ES2025 gave it real math operations: `.union()`, `.intersection()`, and `.difference()`:

```js
const frontend = new Set(["JS", "CSS", "HTML"]);
const backend = new Set(["JS", "SQL", "Go"]);

const overlap = frontend.intersection(backend); // Set(1) { "JS" }
```

## Promises, `async / await` & Real-World `fetch`
*(I still give Promises extra room because they rock—and `async / await` makes them read like normal top-to-bottom code.)*

In the old days, chained async tasks devolved into callback hell:
```js
doSomething((result) => {
  doSomethingElse(result, (next) => {
    doThirdThing(next, (final) => {
      console.log(`Got: ${final}`);
    }, handleError);
  }, handleError);
}, handleError);
```

Promise chaining flattened that pyramid:
```js
doSomething()
  .then((result) => doSomethingElse(result))
  .then((next) => doThirdThing(next))
  .then((final) => console.log(`Got: ${final}`))
  .catch(handleError);
```

And **`async / await`** (which is built directly on top of Promises) makes it even cleaner to read and debug:

```js
async function runPipeline() {
  try {
    const result = await doSomething();
    const next = await doSomethingElse(result);
    const final = await doThirdThing(next);
    console.log(`Got: ${final}`);
  } catch (err) {
    handleError(err);
  }
}
```

### Two Real-World `fetch()` Habits Worth Building Early

1. **`fetch()` does NOT reject on HTTP 404 or 500.** It only rejects if the network itself dies. Always check `response.ok`.
2. **Prevent race conditions & hanging requests with `AbortController`:** If a user types "Athens, Greece" and half a second later clicks "Athens, GA", the first slow response could finish *last* and overwrite the screen with the wrong city. Canceling the previous request—and pairing it with `AbortSignal.timeout()`—solves both problems cleanly:

```js
let activeController = null;

async function fetchJson(url) {
  // Cancel any still-in-flight request from an earlier click
  activeController?.abort();
  activeController = new AbortController();

  // Fail if manually aborted OR if the server hangs past 8 seconds
  const signal = AbortSignal.any([
    activeController.signal,
    AbortSignal.timeout(8000),
  ]);

  const response = await fetch(url, { signal });
  if (!response.ok) {
    throw new Error(`Request failed (${response.status})`);
  }
  return response.json();
}
```

**Running promises in parallel:** Don't `await` independent requests one after another if they don't depend on each other!
* `await Promise.all([fetchUser(), fetchPosts()])` — runs both at once; rejects if either fails.
* `await Promise.allSettled([fetchUser(), fetchPosts()])` — runs both and gives you every result (fulfilled *or* rejected) without aborting the whole batch.

**Try it live on CodePen:**
* [Async Race Track](https://codepen.io/editor/rforcier2/pen/01a29f9e-8707-7b3a-9626-e2cd32740121) — watch sequential `await`, `Promise.all()`, `Promise.allSettled()`, `Promise.race()`, and `AbortController` race in real time
* [Get the Weather](https://codepen.io/rforcier2/pen/PrLjEO)
* [Get your GitHub](https://codepen.io/rforcier2/pen/LKdmNy)

## Two Small-Project Habits That Pay Off Later
Even in small weekend projects (no frameworks needed), two simple habits make your code way easier to come back to later:

1. **Unidirectional Data Flow (`state -> persist -> render`):** Keep your app's data in a plain JavaScript object/array, save pure JSON to `localStorage` (with a `version` field for future changes, never raw HTML strings!), and render the DOM *from* that state. Never scrape your data back out of the DOM.
2. **The Strategy Pattern:** Instead of stuffing a loop with `if (mode === "smart") ... else if (mode === "naive") ...`, put each behavior behind the same tiny interface (e.g., `cpu.nextGuess()` or `algorithm.steps(array)`). The UI code stays blissfully unaware of which strategy is plugged in.

---

# 4. React, State & Organizing Your Workspace

## Function Components & Props
Class components (`class App extends Component`) are legacy React. Modern React uses **function components** and **Hooks**—less boilerplate, no `this` binding headaches, and much easier to compose.

*Quick JSX tip:* Don't put `// comments` directly inside JSX markup—JSX renders them as literal text! Wrap JSX comments in `{/* like this */}`.

**App.jsx**
```jsx
import "./App.css";
import Header from "./Header";
import Button from "./Button";

export default function App() {
  return (
    <div className="App">
      {/* Props pass data down from parent to child */}
      <Header name="Student" />
      <Button label="Log In" onClick={() => console.log("Logging in")} />
      <Button label="Subscribe" onClick={() => console.log("Subscribed")} />
    </div>
  );
}
```

**Header.jsx**
```jsx
export default function Header({ name }) {
  return <h1>Welcome, {name}!</h1>;
}
```

**Button.jsx**
```jsx
export default function Button({ label, onClick }) {
  return (
    <button type="button" onClick={onClick}>
      {label}
    </button>
  );
}
```

By passing props (`label`, `onClick`), one `Button` component can be reused across your entire app with consistent styling and accessibility.

## Core Hooks & State Rules

Most of your day-to-day React code comes down to three hooks:
* **`useState`** stores data that changes over time and triggers a re-render when updated.
* **`useEffect`** syncs your component with something outside React (like `document.title`, a timer, or a browser event listener)—always return a cleanup function if you set up a timer or listener.
* **`useContext`** lets deeply nested components read shared values (like a dark/light theme or logged-in user) without passing props through every layer in between.

A few state habits that save hours of debugging:

1. **Never mutate state directly.** Always update via the setter from `useState`, passing a new array/object when updating collections:

```jsx
import { useState, useEffect } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  // Syncs the browser tab title whenever `count` changes
  useEffect(() => {
    document.title = `Clicked ${count} times`;
  }, [count]);

  // Pass an updater function when the next value depends on the previous one
  const increment = () => setCount((prev) => prev + 1);

  return <button onClick={increment}>Clicked {count} times</button>;
}
```

2. **Don't put derived values in state.** If you have `firstName` and `lastName` in state, you do **not** need a `fullName` state variable or a `useEffect` to sync it—just compute `` const fullName = `${firstName} ${lastName}`; `` right during render.
3. **What's new in React 19:** Modern React streamlines a lot of old ceremony—**Actions** (`useActionState`, `useOptimistic`) handle async form pending/error states cleanly, `ref` is now a normal prop (no more `forwardRef` wrappers), `use()` can read Promises or Context directly, and the **React Compiler** automatically handles most memoization that used to require manual `useMemo` / `useCallback`.

## Using `<StrictMode>`
Wrapping your app in `<StrictMode>` is a development-only safety net (zero overhead when you ship). It intentionally double-invokes component renders and `useEffect` setup/cleanup in dev mode to expose impure renders, missing cleanup functions, and deprecated APIs early.

```jsx
import { StrictMode } from "react";

export default function Root() {
  return (
    <StrictMode>
      <App />
    </StrictMode>
  );
}
```

## State Management Today (What Happened to Flux & Redux?)
Years ago, "React + Redux" was almost treated as one word, and people debated Flux vs. Redux constantly. Flux is mostly historical now and a good rule of thumb is **use the simplest tool that actually fits the job**:

1. **Local state (`useState` / `useReducer`):** Start here. Most state belongs right inside the component (or its closest shared parent).
2. **Shared UI state (React Context or [Zustand](https://zustand-demo.pmnd.rs/)):** Great for themes, auth user, or sidebar toggles without prop-drilling.
3. **Server / API data ([TanStack Query](https://tanstack.com/query) or framework loaders):** Caching, refetching, and loading states for API data shouldn't be hand-rolled in Redux anymore.
4. **Complex client state ([Redux Toolkit](https://redux-toolkit.js.org/)):** Great if an app grows big enough that lots of unrelated pieces need to share and update complex state—and RTK eliminates the old manual action-type/switch-statement boilerplate.

## Modularizing the Workspace (Feature-First Architecture)
Don't over-engineer small projects—start with a flat folder and only split things up once it starts feeling crowded. When an app *does* grow, grouping by **feature** instead of file type keeps everything a feature needs: its UI, hooks, API calls, styles, and tests, living together:

```text
src/
  components/            # Truly shared UI primitives (Button, Modal, Input)
    Button/
      Button.jsx
      Button.module.css
      Button.test.jsx

  features/              # Self-contained features
    auth/
      components/
        LoginForm.jsx
      hooks/
        useSession.js
      api.js
      index.js           # Public exports for this feature

    notifications/
      components/
        NotificationToast.jsx
      useNotifications.js

  lib/                   # Shared non-React utilities (formatters, API client)
    apiClient.js
    formatDate.js

  App.jsx
  main.jsx
```

> Each feature owns everything it needs to work on its own. If you ever delete a feature, you delete **one folder**—not twenty scattered files.

## Quick React Native Note
Skip unnecessary destructuring of `StyleSheet` objects—referencing `styles.textStyle` directly right inside `style={...}` keeps components clean and obvious to scan:

```jsx
import { View, Text, StyleSheet } from "react-native";

export default function Header({ title }) {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>{title}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16 },
  title: { fontSize: 20, fontWeight: "600" },
});
```

---

# 5. The "Wait, Why Did It Do That?" Corner (Traps & Clever Tricks)

If you made it this far, you either love reading documentation or you're actively hunting a bug. Either way, here are the classic JavaScript landmines—and the clean fixes.

### 1. Assignment Inside an `if` (`=` vs. `===`)
```js
let x = 0;
if (x = 10) {   // BUG: sets x to 10, which is truthy! Always runs.
  // ...
}

if (x === 10) { // Comparing type AND value
  // ...
}
```

### 2. The Automatic Semicolon Insertion (ASI) `return` Trap
JavaScript tries to guess where semicolons belong at line breaks. Put a newline right after `return`, and JS silently inserts a semicolon for you—throwing away the object on the next line:

```js
// BUG: returns undefined!
function getStatusBroken() {
  return
  {
    ok: true,
  };
}

// FIXED: opening brace on the same line as return
function getStatus() {
  return {
    ok: true,
  };
}
```

### 3. Addition vs. Concatenation (And the Infamous `map(parseInt)` Trick)
The `+` operator concatenates if *either* side is a string; `-`, `*`, and `/` convert strings into numbers:

```js
console.log(4 + "4");               // "44" (string concatenation)
console.log("4" - 2);               // 2    (numeric subtraction)
console.log(Number("28.28"));       // 28.28 (exact number conversion)
console.log(parseInt("28.28", 10)); // 28 (truncates decimals; always pass radix 10)
```

**Clever JS party trick — why does `["10", "10", "10"].map(parseInt)` return `[10, NaN, 2]`?!**
Because `.map()` passes **three** arguments to its callback: `(value, index, array)`. `parseInt(string, radix)` treats that second `index` argument as the number base!
* `parseInt("10", 0)` → `10` (radix `0` defaults to base 10)
* `parseInt("10", 1)` → `NaN` (there is no base-1!)
* `parseInt("10", 2)` → `2` (`10` in binary is 2!)

**The fix:** Always wrap multi-argument functions or use `Number` (step through it interactively in the [JS Equality & Coercion Workbench](https://codepen.io/editor/rforcier2/pen/01a2a12e-1d3d-709c-8111-16d2a4d36158)):
```js
["10", "10", "10"].map(Number); // [10, 10, 10]
```

### 4. Floating-Point Math (`0.1 + 0.2 !== 0.3`)
JavaScript numbers are IEEE-754 binary floats, so decimal fractions like `0.1` can't be represented with exact binary precision:

```js
console.log(0.1 + 0.2);          // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);  // false!
```
**Fixes:** For money, store and calculate in **integer cents** (`10 + 20 === 30`) and format to dollars only when displaying. For general comparisons, check against a tiny tolerance (`Math.abs(a - b) < Number.EPSILON`), or use ES2026's `Math.sumPrecise(values)` when summing lists of floats.

### 5. `switch` Uses Strict Equality (`===`) — And Falls Through
```js
const x = 10;
switch (x) {
  case "10":
    console.log("Won't run — string !== number");
    break;
  case 10:
    console.log("Matches!");
    break; // Forget this and execution falls straight into the next case
}
```
*(Bonus tip: If a `switch` is just mapping one value to another, a plain lookup object or `Map` is shorter and immune to forgotten `break` statements.)*

### 6. Never Use Named Indexes on Arrays
Arrays in JavaScript are technically objects, so JS won't stop you from writing `arr["city"] = "Orlando"`. The catch: it attaches a hidden property without updating `arr.length`, so `.map()`, `.filter()`, and `JSON.stringify()` will completely ignore it. Use `{}` or `Map` for named keys, and keep arrays strictly for ordered numeric lists.

### 7. `typeof null === "object"` & Checking Empty Values
One of JavaScript's oldest permanent bugs (from 1995, kept forever so the web doesn't break) is that `typeof null` returns `"object"`.

```js
typeof null; // "object" (famous JS quirk)

// Only need `typeof` if the variable might not even be declared:
if (typeof maybeGlobal !== "undefined") { /* ... */ }

// For any declared variable, check both null and undefined cleanly:
if (myObj != null) {
  // Guaranteed not null and not undefined
}
```

### 8. `textContent` vs. `innerHTML` (Quick Security Habit)
Never drop user input or API strings into `element.innerHTML`—if someone enters `<img src=x onerror=alert(1)>`, the browser executes it (Cross-Site Scripting / XSS). Use `element.textContent` whenever you're inserting plain text. It's both safer *and* faster because the browser skips the HTML parser.

---

### Quick Cheat Sheet
```js
// Declarations
const MAX_SCORE = 100;             // Module constant
let score = 0;                     // Reassignable block variable

// Functions
function roar() {
  const hero = "Rexxar";
  console.log(hero);
}

const emote = () => {
  console.log("Me Go Face, Taunt is Cheat");
};

// Safe defaults & lookups
const display = user?.nickname ?? "Guest";

// Non-mutating sort
const ascending = [42, 7, 100].toSorted((a, b) => a - b);
```

That wraps up the core conventions, mental models, and quirks of modern JavaScript and React that actually pay off day-to-day. Whether you're just getting your footing or revisiting fundamentals on a weekend build, keeping these habits automatic is what makes code a joy to come back to later.
