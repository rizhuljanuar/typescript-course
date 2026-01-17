# Implementasi bindEvents Method - Event Binding Logic

## 1. Inti Pembahasan (TL;DR)

Instruktur mengimplementasi **bindEvents()** helper method yang menerima **DocumentFragment** dan meng-iterasi **eventsMap** untuk bind event handlers. Process: Loop key-value pairs dari eventsMap → split key dengan `:` → extract `eventName` dan `selector` → cari elements dengan `fragment.querySelectorAll()` → attach event listener dengan `addEventListener()`. Render method di-update untuk memanggil `bindEvents()` setelah template dibuat. Testing berhasil: **button click** dan **h1 mouseenter** events berfungsi!

## 2. Visualisasi Konsep

### Tabel: DocumentFragment Properties

| Property | Type | Description | Use Case |
|----------|------|-------------|----------|
| `.content` | `DocumentFragment` | HTML nodes dari template | Reference ke DOM elements |
| `querySelector()` | Method | Cari single element | Find first matching element |
| `querySelectorAll()` | Method | Cari all elements | Find all matching elements |

### Diagram: bindEvents() Method Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│           BINDEVENTS() METHOD - COMPLETE IMPLEMENTATION                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🎯 METHOD SIGNATURE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  bindEvents(fragment: DocumentFragment): void {                 │   │
│  │  //             ^^^^^^^^^^^^^^^^^^^^^^^^                        │   │
│  │  //             Parameter: DocumentFragment                      │   │
│  │                                                                  │   │
│  │    // 1. Get events map                                         │   │
│  │    const eventsMap = this.eventsMap();                          │   │
│  │                                                                  │   │
│  │    // 2. Loop through key-value pairs                           │   │
│  │    for (const eventKey in eventsMap) {                          │   │
│  │      // Parse key                                                │   │
│  │      // Bind events                                             │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔄 STEP-BY-STEP EXECUTION:                                             │
│                                                                         │
│  1️⃣ GET EVENTSMAP                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  const eventsMap = this.eventsMap();                            │   │
│  │                                                                  │   │
│  │  // Result:                                                      │   │
│  │  // {                                                           │   │
│  │  //   'click:button': () => console.log('hi there'),           │   │
│  │  //   'mouseenter:h1': () => console.log('h1 hovered')        │   │
│  │  // }                                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  2️⃣ LOOP THROUGH KEYS                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  for (const eventKey in eventsMap) {                            │   │
│  │    // eventKey = 'click:button' (iteration 1)                   │   │
│  │    // eventKey = 'mouseenter:h1' (iteration 2)                 │   │
│  │                                                                  │   │
│  │    // Get handler                                               │   │
│  │    const handler = eventsMap[eventKey];                         │   │
│  │                                                                  │   │
│  │    // TODO: Parse and bind                                      │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  3️⃣ SPLIT KEY - DESTRUCTURING                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  for (const eventKey in eventsMap) {                            │   │
│  │    // Split key by colon                                        │   │
│  │    const [eventName, selector] = eventKey.split(':');          │   │
│  │    //          ^^^^^^^^^^  ^^^^^^^^^                          │   │
│  │    //          destructuring  array destructuring               │   │
│  │                                                                  │   │
│  │    // Example:                                                   │   │
│  │    // 'click:button'.split(':') → ['click', 'button']         │   │
│  │    // eventName = 'click' (index 0)                            │   │
│  │    // selector = 'button' (index 1)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  4️⃣ FIND ELEMENTS IN FRAGMENT                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Find all elements matching selector                        │   │
│  │  const elements = fragment.querySelectorAll(selector);          │   │
│  │                                                                  │   │
│  │  // Example:                                                   │   │
│  │  // fragment.querySelectorAll('button')                         │   │
│  │  // Returns: NodeList[<button>] (all button elements)          │   │
│  │                                                                  │   │
│  │  // ⚠️ IMPORTANT: querySelectorAll, bukan querySelector!       │   │
│  │  // Kenapa? Karena MUNGKIN ada multiple elements               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  5️⃣ BIND EVENTS TO ELEMENTS                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Loop through each element                                  │   │
│  │  elements.forEach(element => {                                 │   │
│  │    element.addEventListener(eventName, handler);               │   │
│  │  });                                                           │   │
│  │                                                                  │   │
│  │  // Untuk setiap element yang ditemukan:                       │   │
│  │  // • Attach event listener                                    │   │
│  │  // • Event name (click, mouseenter, dll)                     │   │
│  │  // • Handler function dari eventsMap                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📊 COMPLETE EXAMPLE FLOW:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Iteration 1: 'click:button'                                │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  eventKey = 'click:button'                              │    │   │
│  │  │  ['click', 'button'] = eventKey.split(':')               │    │   │
│  │  │  eventName = 'click'                                     │    │   │
│  │  │  selector = 'button'                                     │    │   │
│  │  │                                                         │    │   │
│  │  │  elements = fragment.querySelectorAll('button')          │    │   │
│  │  │  // [<button>Click Me</button>]                         │    │   │
│  │  │                                                         │    │   │
│  │  │  elements.forEach(el => {                               │    │   │
│  │  │    el.addEventListener('click', onButtonClick);          │    │   │
│  │  │  });                                                     │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  // Iteration 2: 'mouseenter:h1'                               │   │
│  │  ┌────────────────────────────────────────────────────────┘    │   │
│  │  │  eventKey = 'mouseenter:h1'                              │    │   │
│  │  │  ['mouseenter', 'h1'] = eventKey.split(':')               │    │   │
│  │  │  eventName = 'mouseenter'                                │    │   │
│  │  │  selector = 'h1'                                         │    │   │
│  │  │                                                         │    │   │
│  │  │  elements = fragment.querySelectorAll('h1')                │    │   │
│  │  │  // [<h1>User Form</h1>]                                 │    │   │
│  │  │                                                         │    │   │
│  │  │  elements.forEach(el => {                               │    │   │
│  │  │    el.addEventListener('mouseenter', onHeaderHover);      │    │   │
│  │  │  });                                                     │    │   │
│  │  │  └────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Updated Render Method Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│           UPDATED RENDER METHOD - WITH BINDEVENTS CALL                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  render(): void {                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // 1. Get HTML string                                          │   │
│  │  const htmlString = this.template();                            │   │
│  │                                                                  │   │
│  │  // 2. Create template element                                  │   │
│  │  const templateElement = document.createElement('template');    │   │
│  │  templateElement.innerHTML = htmlString;                        │   │
│  │                                                                  │   │
│  │  // 3. ⭐ BIND EVENTS - NEW STEP! ⭐                          │   │
│  │  this.bindEvents(templateElement.content);  ⭐ Pass fragment  │   │
│  │                                                                  │   │
│  │  // 4. Append to DOM                                            │   │
│  │  this.parent.append(templateElement.content);                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 EXECUTION TIMELINE:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. template() → HTML string                                   │   │
│  │     "<div><h1>User Form</h1><button>Click Me</button></div>"   │   │
│  │                                                                  │   │
│  │  2. createElement('template') → Template element                │   │
│  │     <template></template>                                       │   │
│  │                                                                  │   │
│  │  3. innerHTML = htmlString → Parse HTML                        │   │
│  │     <template>                                                 │   │
│  │       <div>                                                    │   │
│  │         <h1>User Form</h1>                                     │   │
│  │         <button>Click Me</button>                              │   │
│  │       </div>                                                   │   │
│  │     </template>                                                │   │
│  │                                                                  │   │
│  │  4. ⭐ bindEvents(content) → Event binding                    │   │
│  │     • Get eventsMap                                           │   │
│  │     • Loop through keys                                        │   │
│  │     • Split keys                                               │   │
│  │     • Find elements                                            │   │
│  │     • Attach listeners                                         │   │
│  │                                                                  │   │
│  │  5. append(content) → Insert to DOM                           │   │
│  │     <div id="root">                                            │   │
│  │       <div>                                                    │   │
│  │         <h1>User Form</h1>  ← with mouseenter listener        │   │
│  │         <button>Click Me</button>  ← with click listener       │   │
│  │       </div>                                                   │   │
│  │     </div>                                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 KENAPA PASS CONTENT, BUKAN TEMPLATE ELEMENT?                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  this.bindEvents(templateElement.content);                     │   │
│  │  //                             ^^^^^^^                         │   │
│  │  //                             .content property                │   │
│  │                                                                  │   │
│  │  Kenapa .content?                                               │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  templateElement: HTMLTemplateElement                  │    │   │
│  │  │  • .innerHTML: string                                   │    │   │
│  │  │  • .content: DocumentFragment ← Yang kita butuh!        │    │   │
│  │  │                                                         │    │   │
│  │  │  DocumentFragment:                                      │    │   │
│  │  │  • Berisi actual DOM elements                           │    │   │
│  │  │  • Punya querySelector() dan querySelectorAll()        │    │   │
│  │  │  • Bisa dicari dengan CSS selectors                     │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Array Destructuring Explained

```
┌─────────────────────────────────────────────────────────────────────────┐
│          ARRAY DESTRUCTURING - ES6 FEATURE EXPLAINED                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📚 SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  const [eventName, selector] = eventKey.split(':');            │   │
│  │  //     ^^^^^^^^^^^^^^^^^^^^^^^^  ^^^^^^^^^^^^^^^^            │   │
│  │  //     Destructuring assignment   Method call                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔍 STEP-BY-STEP:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // STEP 1: Split string                                        │   │
│  │  const array = eventKey.split(':');                            │   │
│  │                                                                  │   │
│  │  // eventKey = 'click:button'                                  │   │
│  │  // array = ['click', 'button']  ← Array dengan 2 elements     │   │
│  │                                                                  │   │
│  │  // STEP 2: Destructuring                                      │   │
│  │  const [eventName, selector] = array;                         │   │
│  │  //       ^^^^^^^^^^^^^^^^^^^^^^^^                             │   │
│  │  //       Destructuring assignment                             │   │
│  │                                                                  │   │
│  │  // eventName = array[0]  → 'click'                            │   │
│  │  // selector = array[1]  → 'button'                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 ONE-LINER (CODE DI VIDEO):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  const [eventName, selector] = eventKey.split(':');            │   │
│  │  //                              ^^^^^^^^^^^^                    │   │
│  │  //                              Split here first              │   │
│  │  //                              Returns array                 │   │
│  │  //                              Then destructuring            │   │
│  │                                                                  │   │
│  │  // Equivalent to (verbose):                                   │   │
│  │  const array = eventKey.split(':');                            │   │
│  │  const eventName = array[0];                                   │   │
│  │  const selector = array[1];                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 MORE EXAMPLES:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Example 1:                                                  │   │
│  │  const [a, b] = ['click', 'button'];                            │   │
│  │  // a = 'click', b = 'button'                                  │   │
│  │                                                                  │   │
│  │  // Example 2:                                                  │   │
│  │  const [event, sel] = 'mouseenter:h1'.split(':');               │   │
│  │  // event = 'mouseenter', sel = 'h1'                           │   │
│  │                                                                  │   │
│  │  // Example 3:                                                  │   │
│  │  const [x, y] = 'drag:div'.split(':');                         │   │
│  │  // x = 'drag', y = 'div'                                      │   │
│  │                                                                  │   │
│  │  // Example 4: Skipping values                                  │   │
│  │  const [first, , third] = [1, 2, 3];                           │   │
│  │  // first = 1, third = 3 (second skipped)                      │   │
│  │                                                                  │   │
│  │  // Example 5: Rest operator                                    │   │
│  │  const [first, ...rest] = [1, 2, 3, 4];                        │   │
│  │  // first = 1, rest = [2, 3, 4]                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ⚠️ ERROR CASES:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // ERROR 1 - Not enough values:                                │   │
│  │  const [a, b] = [1];  ❌ Error: undefined                       │   │
│  │  // a = 1, b = undefined                                       │   │
│  │                                                                  │   │
│  │  // ERROR 2 - Wrong format (no colon):                          │   │
│  │  const [event, sel] = 'clickbutton'.split(':');                │   │
│  │  // ['clickbutton']  ← Array dengan 1 element!                 │   │
│  │  // event = 'clickbutton', sel = undefined ❌                  │   │
│  │                                                                  │   │
│  │  // FIX - Validate format:                                      │   │
│  │  const parts = eventKey.split(':');                             │   │
│  │  if (parts.length !== 2) {                                      │   │
│  │    throw new Error('Invalid event key format');                │   │
│  │  }                                                              │   │
│  │  const [eventName, selector] = parts;                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: querySelector vs querySelectorAll

```
┌─────────────────────────────────────────────────────────────────────────┐
│         QUERYSELECTOR VS QUERYSELECTORALL - NODELIST HANDLING           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🔍 QUERYSELECTOR (Single Element):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  const element = fragment.querySelector('button');              │   │
│  │  //                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^              │   │
│  │  //                   Returns: Element | null                  │   │
│  │                                                                  │   │
│  │  // Jika multiple buttons:                                      │   │
│  │  // → HANYA mengembalikan YANG PERTAMA                          │   │
│  │                                                                  │   │
│  │  // Problem:                                                    │   │
│  │  // • Hanya dapat first element                                 │   │
│  │  // • Event tidak ter-bind ke elements lain                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 QUERYSELECTORALL (All Elements) - YANG KITA PAKAI                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  const elements = fragment.querySelectorAll('button');           │   │
│  │  //                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^             │   │
│  │  //                   Returns: NodeList<Element>               │   │
│  │                                                                  │   │
│  │  // Jika multiple buttons:                                      │   │
│  │  // → Mengembalikan SEMUA elements                               │   │
│  │                                                                  │   │
│  │  // NodeList:                                                   │   │
│  │  // • Array-like object                                         │   │
│  │  // • Punya forEach() method                                   │   │
│  │  // • Bisa di-iterate                                          │   │
│  │  // • ALL elements ter-cover                                     │   │
│  │                                                                  │   │
│  │  // Dari Context7:                                              │   │
│  │  // "querySelectorAll returns a NodeListOf, which provides       │   │
│  │  //  properties like length, item(index), forEach, and          │   │
│  │  //  numeric indexing."                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📊 COMPARISON EXAMPLE:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  HTML:                                                          │   │
│  │  <div>                                                          │   │
│  │    <button class="btn">Button 1</button>                       │   │
│  │    <button class="btn">Button 2</button>                       │   │
│  │    <button class="btn">Button 3</button>                       │   │
│  │  </div>                                                         │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  querySelector:                                        │    │   │
│  │  │                                                         │    │   │
│  │  │  const element = fragment.querySelector('.btn');       │    │   │
│  │  │  // Returns: <button class="btn">Button 1</button>     │    │   │
│  │  │  // HANYA button pertama!                               │    │   │
│  │  │                                                         │    │   │
│  │  │  element.addEventListener('click', handler);             │    │   │
│  │  // ❌ Button 2 & 3 TIDAK punya event listener!            │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┘    │   │
│  │  │  querySelectorAll (KITA PAKAI):                          │    │   │
│  │  │                                                         │    │   │
│  │  │  const elements = fragment.querySelectorAll('.btn');      │    │   │
│  │  │  // Returns: NodeList[                                    │    │   │
│  │  │  //   <button class="btn">Button 1</button>,             │    │   │
│  │  │  //   <button class="btn">Button 2</button>,             │    │   │
│  │  │  //   <button class="btn">Button 3</button>              │    │   │
│  │  │  // ]                                                    │    │   │
│  │  │                                                         │    │   │
│  │  │  elements.forEach(el => {                                │    │   │
│  │  │    el.addEventListener('click', handler);                │    │   │
│  │  │  });                                                     │    │   │
│  │  │  // ✅ SEMUA buttons punya event listener!               │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 KEUNGGULAN QUERYSELECTORALL:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Comprehensive Coverage                                     │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  • Bind events ke ALL matching elements                 │    │   │
│  │  │  • Tidak ada element yang tertinggal                     │    │   │
│  │  │  • Cocok untuk dynamic content                           │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  2. Built-in forEach (from Context7)                           │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  elements.forEach(element => {                          │    │   │
│  │  │    element.addEventListener(eventName, handler);         │    │   │
│  │  │  });                                                     │    │   │
│  │  │                                                         │    │   │
│  │  │  • Clean syntax                                          │    │   │
│  │  │  • No need for manual loop                                │    │   │
│  │  │  • Type-safe iteration                                   │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  3. Scalable                                                   │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  • Bisa handle 1, 10, atau 100 elements                  │    │   │
│  │  │  • Tidak perlu modify code jika jumlah elements berubah   │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Buat bindEvents Helper Method

Instruktur membuat helper method:

```typescript
// Di atas render method
bindEvents(fragment: DocumentFragment): void {
  //                   ^^^^^^^^^^^^^^^^^^^^
  //                   Parameter: DocumentFragment
  // Implementation here
}
```

**Kenapa Helper Method?**
- Render method tetap clean
- Event logic terpisah
- Reusable jika needed
- Better organization

### Langkah 2: Get eventsMap

Instruktur mengambil eventsMap:

```typescript
bindEvents(fragment: DocumentFragment): void {
  // Get events mapping
  const eventsMap = this.eventsMap();
  // Result:
  // {
  //   'click:button': this.onButtonClick,
  //   'mouseenter:h1': this.onHeaderHover
  // }
}
```

### Langkah 3: Loop Through Keys

Instruktur menggunakan for..in loop:

```typescript
bindEvents(fragment: DocumentFragment): void {
  const eventsMap = this.eventsMap();

  // Loop through keys
  for (const eventKey in eventsMap) {
    // eventKey = 'click:button' (iteration 1)
    // eventKey = 'mouseenter:h1' (iteration 2)
  }
}
```

**For..In Loop:**
- Iterates over object keys (strings)
- eventKey adalah string
- Bisa akses value dengan `eventsMap[eventKey]`

### Langkah 4: Array Destructuring

Instruktur menggunakan ES6 destructuring:

```typescript
for (const eventKey in eventsMap) {
  // Split dan destructure dalam satu baris
  const [eventName, selector] = eventKey.split(':');
  //          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  //          Array destructuring assignment
}
```

**Penjelasan:**
1. `eventKey.split(':')` → `['click', 'button']`
2. Destructuring array ke variables
3. `eventName = 'click'` (index 0)
4. `selector = 'button'` (index 1)

**Equivalent Verbose Code:**
```typescript
// Tanpa destructuring:
const parts = eventKey.split(':');
const eventName = parts[0];
const selector = parts[1];

// Dengan destructuring:
const [eventName, selector] = eventKey.split(':');
```

### Langkah 5: Find Elements dengan querySelectorAll

Instruktur mencari elements:

```typescript
for (const eventKey in eventsMap) {
  const [eventName, selector] = eventKey.split(':');

  // Find ALL elements matching selector
  const elements = fragment.querySelectorAll(selector);
  //               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  //               querySelectorAll, bukan querySelector!
}
```

**Kenapa querySelectorAll?**
- MUNGKIN ada multiple elements
- Return `NodeList<Element>`
- Punya `forEach()` method
- Bind events ke SEMUA matching elements

**Dokumentasi Context7:**
> `querySelectorAll` returns a `NodeListOf`, which provides properties like `length`, `item(index)`, `forEach`, and numeric indexing.

### Langkah 6: Bind Events dengan forEach

Instruktur mengikat events:

```typescript
for (const eventKey in eventsMap) {
  const [eventName, selector] = eventKey.split(':');
  const elements = fragment.querySelectorAll(selector);

  // Loop through setiap element
  elements.forEach(element => {
    // Attach event listener
    element.addEventListener(eventName, eventsMap[eventKey]);
  });
}
```

**Breakdown:**
1. `elements.forEach()` - iterate NodeList
2. `element` - setiap Element dari NodeList
3. `addEventListener()` - DOM API method
4. `eventName` - event type (click, mouseenter, dll)
5. `eventsMap[eventKey]` - handler function

### Langkah 7: Update Render Method

Instruktur meng-update render:

```typescript
render(): void {
  const templateElement = document.createElement('template');
  templateElement.innerHTML = this.template();

  // ⭐ NEW - Bind events before append
  this.bindEvents(templateElement.content);
  //                    ^^^^^^^^^^^^^^^^^^^^
  //                    Pass DocumentFragment

  this.parent.append(templateElement.content);
}
```

**Kenapa Sebelum Append?**
- HTML ready di fragment
- Events bound ke elements
- Setelah itu baru masuk DOM
- Elements sudah memiliki listeners saat visible

### Langkah 8: Tambah Event Handler Baru

Instruktur menambah handler untuk h1:

```typescript
// Handler method
onHeaderHover = (): void => {
  console.log('h1 was hovered over');
}

// Update eventsMap
eventsMap(): { [key: string]: () => void } {
  return {
    'click:button': this.onButtonClick,
    'mouseenter:h1': this.onHeaderHover  ⭐ New event
  };
}
```

### Langkah 9: Correct Event Name

Instruktur memperbaiki event name:

**Salah Awalnya:**
```typescript
'hover:h1'  ❌
// Hover bukan DOM event name!
```

**Diperbaiki:**
```typescript
'mouseenter:h1'  ✅
// mouseenter adalah valid DOM event
```

**Valid Mouse Events:**
- `mouseenter` - Saat mouse enter element
- `mouseleave` - Saat mouse leave element
- `mouseover` - Saat mouse over element
- `mouseout` - Saat mouse out element

### Langkah 10: Testing di Browser

Instruktur menguji implementation:

**Test 1 - Button Click:**
```javascript
// User clicks button
// Console output:
"hi there"  ✅
```

**Test 2 - H1 Mouse Enter:**
```javascript
// User hovers over h1
// Console output:
"h1 was hovered over"  ✅
```

**Hasil:**
- ✅ Button click berfungsi
- ✅ H1 mouseenter berfungsi
- ✅ Event system bekerja dengan baik!

## 4. Bedah Kode & Error

### Kode Lengkap UserForm.ts (Final):

```typescript
// views/UserForm.ts

export class UserForm {
  constructor(public parent: Element) {}

  // Event handlers
  onButtonClick = (): void => {
    console.log('hi there');
  }

  onHeaderHover = (): void => {
    console.log('h1 was hovered over');
  }

  // Event mapping
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:button': this.onButtonClick,
      'mouseenter:h1': this.onHeaderHover
    };
  }

  // Template
  template(): string {
    return `
      <div>
        <h1>User Form</h1>
        <input />
        <button>Click Me</button>
      </div>
    `;
  }

  // Helper method - bind events
  bindEvents(fragment: DocumentFragment): void {
    const eventsMap = this.eventsMap();

    for (const eventKey in eventsMap) {
      const [eventName, selector] = eventKey.split(':');
      const elements = fragment.querySelectorAll(selector);

      elements.forEach(element => {
        element.addEventListener(eventName, eventsMap[eventKey]);
      });
    }
  }

  // Render - with bindEvents call
  render(): void {
    const templateElement = document.createElement('template');
    templateElement.innerHTML = this.template();

    // Bind events sebelum append
    this.bindEvents(templateElement.content);

    this.parent.append(templateElement.content);
  }
}
```

### Type Safety Breakdown:

```typescript
bindEvents(fragment: DocumentFragment): void {
  //              ^^^^^^^^^^^^^^^^^^^^
  //              Type: DocumentFragment
  //              - Built-in DOM type
  //              - Has querySelector() and querySelectorAll()
  //              - Lightweight container for DOM nodes

  const eventsMap = this.eventsMap();
  // Type: { [key: string]: () => void }

  for (const eventKey in eventsMap) {
    // eventKey: string

    const [eventName, selector] = eventKey.split(':');
    // eventName: string
    // selector: string

    const elements = fragment.querySelectorAll(selector);
    // Type: NodeList<Element>

    elements.forEach(element => {
      // element: Element

      element.addEventListener(eventName, eventsMap[eventKey]);
      //           ^^^^^^^^^^^^^^^^  ^^^^^^^^^^^^^^^^^^^^^^^^^
      //           string              () => void
    });
  }
}
```

### Error yang Mungkin Terjadi:

**Error 1: Wrong Event Name**

```typescript
// ❌ ERROR - Invalid event name:
eventsMap(): { [key: string]: () => void } {
  return {
    'hover:h1': this.onHeaderHover  ❌ 'hover' is not a valid event
  };
}

// ✅ FIX - Use correct event name:
eventsMap(): { [key: string]: () => void } {
  return {
    'mouseenter:h1': this.onHeaderHover  ✅ Valid event
  };
}
```

**Error 2: querySelector instead of querySelectorAll**

```typescript
// ❌ WRONG - Hanya first element:
bindEvents(fragment: DocumentFragment): void {
  const element = fragment.querySelector(selector);  ❌
  element?.addEventListener(eventName, handler);
  // Hanya element pertama yang dapat listener!
}

// ✅ CORRECT - Semua elements:
bindEvents(fragment: DocumentFragment): void {
  const elements = fragment.querySelectorAll(selector);  ✅
  elements.forEach(element => {
    element.addEventListener(eventName, handler);
  });
  // Semua elements dapat listener!
}
```

**Error 3: Forgetting to Call bindEvents**

```typescript
// ❌ ERROR - Lupa bindEvents:
render(): void {
  const templateElement = document.createElement('template');
  templateElement.innerHTML = this.template();

  // Lupa this.bindEvents()!

  this.parent.append(templateElement.content);
}
// Events tidak ter-bound!

// ✅ FIX - Call bindEvents:
render(): void {
  const templateElement = document.createElement('template');
  templateElement.innerHTML = this.template();

  this.bindEvents(templateElement.content);  ✅

  this.parent.append(templateElement.content);
}
```

**Error 4: Wrong Key Format**

```typescript
// ❌ ERROR - No colon separator:
eventsMap(): { [key: string]: () => void } {
  return {
    'clickbutton': this.onButtonClick  ❌
  };
}

// Saat split:
const [eventName, selector] = 'clickbutton'.split(':');
// ['clickbutton']  ← Array dengan 1 element!
// eventName = 'clickbutton'
// selector = undefined  ❌

// ✅ FIX - Correct format:
eventsMap(): { [key: string]: () => void } {
  return {
    'click:button': this.onButtonClick  ✅
  };
}
```

**Error 5: querySelectorAll Returns Empty NodeList**

```typescript
// ⚠️ ISSUE - Selector tidak match:
eventsMap(): { [key: string]: () => void } {
  return {
    'click:.non-existent': this.onButtonClick
  };
}

// querySelectorAll('.non-existent')
// Returns: NodeList[]  (empty)

// Elements.forEach tidak dijalankan
// Tidak ada error, tapi juga tidak ada event bound
```

### Contoh Advanced eventsMap:

```typescript
// Multiple events dengan berbagai selectors:
eventsMap(): { [key: string]: () => void } {
  return {
    // Button events
    'click:.submit-btn': this.onSubmit,
    'click:.cancel-btn': this.onCancel,

    // Input events
    'input:input[type="text"]': this.onTextInput,
    'change:select': this.onSelectChange,

    // Form events
    'submit:form': this.onFormSubmit,
    'reset:form': this.onFormReset,

    // Mouse events
    'mouseenter:.card': this.onCardHover,
    'mouseleave:.card': this.onCardLeave
  };
}

bindEvents(fragment: DocumentFragment): void {
  const eventsMap = this.eventsMap();

  for (const eventKey in eventsMap) {
    const [eventName, selector] = eventKey.split(':');
    const elements = fragment.querySelectorAll(selector);

    console.log(`Binding ${eventName} to ${selector} (${elements.length} elements)`);

    elements.forEach(element => {
      element.addEventListener(eventName, eventsMap[eventKey]);
    });
  }
}

// Output saat render:
// Binding click to .submit-btn (1 elements)
// Binding click to .cancel-btn (1 elements)
// Binding input to input[type="text"] (3 elements)
// Binding change to select (1 elements)
// Binding submit to form (1 elements)
// Binding mouseenter to .card (5 elements)
// Binding mouseleave to .card (5 elements)
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **bindEvents()** | Helper method untuk bind event handlers ke DOM elements |
| **DocumentFragment** | Lightweight container untuk DOM nodes sebelum append ke DOM |
| **Array Destructuring** | ES6 syntax untuk extract values dari array: `const [a, b] = array` |
| **querySelectorAll()** | Method untuk find ALL matching elements (returns NodeList) |
| **NodeList.forEach()** | Method untuk iterate NodeList elements |
| **addEventListener()** | DOM API untuk attach event listener ke element |
| **Event Name** | Valid DOM event names (click, mouseenter, change, dll) |

**Key Takeaways:**
1. ✅ `bindEvents()` helper method dibuat untuk event binding logic
2. ✅ Menerima `DocumentFragment` sebagai parameter
3. ✅ Loop `eventsMap` dengan for..in loop
4. ✅ Split key dengan `:` menggunakan array destructuring
5. ✅ Find elements dengan `querySelectorAll()` (bukan `querySelector`)
6. ✅ Bind events dengan `addEventListener()` di `forEach()`
7. ✅ Render method di-update untuk call `bindEvents()`
8. ✅ Testing berhasil: button click dan h1 mouseenter events work!

**bindEvents Flow:**
```
Get eventsMap → Loop keys → Split key → Find elements → Bind events → Done!
     ↓            ↓          ↓            ↓            ↓
  {object}    'click:.'  ['click','btn'] NodeList[]  addEventListener
```

**Complete Render Flow:**
```
1. template() → HTML string
2. createElement('template') → Template element
3. innerHTML = htmlString → Parse HTML
4. ⭐ bindEvents(content) → Bind all events
5. append(content) → Insert to DOM
6. ✅ HTML visible with working events!
```

**Next Steps:**
- ⏳ Integrate dengan Model
- ⏳ Handle form submissions
- ⏳ Add data binding
- ⏳ Implement UserShow dan UserEdit views

---

*Video ini menyelesaikan implementasi event binding system dengan bindEvents helper method. Event handling sekarang berfungsi sepenuhnya untuk UserForm. Next video akan menambahkan fitur baru atau integrasi dengan Model.*
