# Event Handling Concept - eventsMap Pattern

## 1. Inti Pembahasan (TL;DR)

Instruktur memperkenalkan sistem **event handling** untuk View classes menggunakan `eventsMap()` method yang mengembalikan **object dengan key-value pairs**. Key format: `"event:selector"` (contoh: `"click:button"`), value: **event handler function**. Pendekatan ini berbeda dari React/Angular yang meng-embed event handlers di HTML (seperti `onClick={...}`). Kita menggunakan **string-based declarative mapping** yang kemudian di-parse saat runtime untuk bind events. Render method flow ditambah satu step: parse HTML string → insert ke template → **bind events** → append ke DOM.

## 2. Visualisasi Konsep

### Tabel: React Approach vs Our Approach

| Aspect | React/Angular Approach | Our Framework Approach |
|--------|------------------------|------------------------|
| **Syntax** | `<button onClick={handler}>` | `eventsMap()` method |
| **Location** | Embedded di HTML/JSX | Separate method dengan object |
| **Implementation** | Parse JSX, extract handlers | Parse string key, bind events |
| **Complexity** | Complex (need custom parser) | Simple (string split) |
| **Type Safety** | Built-in | Custom type annotations |
| **Example** | `<button onClick={this.handleClick}>` | `'click:button': this.handleClick` |

### Diagram: Updated Render Flow dengan Event Binding

```
┌─────────────────────────────────────────────────────────────────────────┐
│           UPDATED RENDER METHOD - WITH EVENT BINDING                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🔄 RENDER METHOD FLOW (UPDATED):                                        │
│                                                                         │
│  1️⃣ CALL TEMPLATE()                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  render(): void {                                                │   │
│  │    const htmlString = this.template();  ⭐ Get HTML string      │   │
│  │    // "<div><button>Click Me</button></div>"                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  2️⃣ CREATE TEMPLATE ELEMENT                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  const templateElement = document.createElement('template');    │   │
│  │  templateElement.innerHTML = htmlString;  ⭐ Insert HTML       │   │
│  │                                                                  │   │
│  │  // Result:                                                      │   │
│  │  // <template>                                                  │   │
│  │  //   <div>                                                      │   │
│  │  //     <button>Click Me</button>                               │   │
│  │  //   </div>                                                     │   │
│  │  // </template>                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  3️⃣ ⭐ BIND EVENTS (NEW STEP!) ⭐                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Get events mapping                                          │   │
│  │  const eventsMap = this.eventsMap();  ⭐ Get event handlers    │   │
│  │                                                                  │   │
│  │  // Parse dan bind events:                                      │   │
│  │  // {                                                           │   │
│  │  //   'click:button': this.onButtonClick,                      │   │
│  │  //   'hover:h1': this.onHeaderHover                           │   │
│  │  // }                                                           │   │
│  │                                                                  │   │
│  │  for (const [key, handler] of Object.entries(eventsMap)) {      │   │
│  │    // Parse key: "click:button"                                │   │
│  │    const [eventName, selector] = key.split(':');               │   │
│  │                                                                  │   │
│  │    // Find element in template                                  │   │
│  │    const element = templateElement.content.querySelector(selector); │   │
│  │                                                                  │   │
│  │    // Bind event                                                │   │
│  │    element?.addEventListener(eventName, handler);                │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Hasil: Events ter-bind ke elements di template!            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  4️⃣ APPEND TO DOM                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  this.parent.append(templateElement.content);  ⭐ Insert       │   │
│  │                                                                  │   │
│  │  // Result di browser:                                           │   │
│  │  // <div id="root">                                             │   │
│  │  //   <div>                                                      │   │
│  │  //     <button>Click Me</button>  ← Dengan event listener!    │   │
│  │  //   </div>                                                     │   │
│  │  // </div>                                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 USER INTERACTION:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  User clicks button → Click event triggered → onButtonClick()  │   │
│  │  executed → "hi there" logged to console                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: eventsMap Pattern - String Key Parsing

```
┌─────────────────────────────────────────────────────────────────────────┐
│            EVENTSMAP PATTERN - KEY STRUCTURE & PARSING                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📋 EVENTSMAp() METHOD STRUCTURE:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  eventsMap(): { [key: string]: () => void } {                   │   │
│  │    return {                                                     │   │
│  │      'click:button': this.onButtonClick,                       │   │
│  │      'hover:h1': this.onHeaderHover,                           │   │
│  │      'drag:div': this.onDivDrag                                │   │
│  │    };                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔑 KEY FORMAT - "EVENT:SELECTOR":                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  'click:button'                                                 │   │
│  │   ^^^^^^ ^^^^^^^                                                │   │
│  │   │      │                                                       │   │
│  │   │      └─ Selector: CSS selector untuk target element       │   │
│  │   │              • 'button' = <button> elements                 │   │
│  │   │              • '.btn' = class="btn"                        │   │
│  │   │              • '#submit' = id="submit"                      │   │
│  │   │              • 'input[type="text"]' = attribute selector    │   │
│  │   │                                                              │   │
│  │   └─ Event Name: DOM event name                                  │   │
│  │       • 'click' = click event                                   │   │
│  │       • 'hover' = hover event                                   │   │
│  │       • 'change' = change event                                 │   │
│  │       • 'submit' = submit event                                 │   │
│  │       • 'keydown', 'keyup', dll.                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔍 PARSING PROCESS - SPLIT BY COLON:                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  const key = 'click:button';                                    │   │
│  │                                                                  │   │
│  │  // Step 1: Split string by colon                               │   │
│  │  const [eventName, selector] = key.split(':');                 │   │
│  │                                                                  │   │
│  │  // Result:                                                     │   │
│  │  // eventName = 'click'                                        │   │
│  │  // selector = 'button'                                        │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Visual Representation:                                 │    │   │
│  │  │                                                         │    │   │
│  │  │  'click:button'                                         │    │   │
│  │  │         │                                                │    │   │
│  │  │         ▼ split(':')                                     │    │   │
│  │  │                                                         │    │   │
│  │  │  ['click', 'button']  ← Array destructuring            │    │   │
│  │  │    │        │                                            │    │   │
│  │  │    │        └─ selector (index 1)                       │    │   │
│  │  │    └─ eventName (index 0)                                │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 EXAMPLES - KEY VARIATIONS:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Key                    │ Event │ Selector                      │   │
│  │  ───────────────────────┼───────┼──────────────────────────  │   │
│  │  'click:button'         │ click │ <button>                     │   │
│  │  'click:.btn'           │ click │ class="btn"                  │   │
│  │  'click:#submit'        │ click │ id="submit"                  │   │
│  │  'input:input'          │ input │ <input>                      │   │
│  │  'change:select'        │ change│ <select>                     │   │
│  │  'hover:h1'             │ hover │ <h1>                         │   │
│  │  'drag:div'             │ drag  │ <div>                        │   │
│  │  'submit:form'          │ submit│ <form>                       │   │
│  │  'keydown:input[name="email"]'│keydown│<input name="email">   │   │
│  │  'click:button.submit'  │ click │ <button class="submit">     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 VALUE - EVENT HANDLER FUNCTION:                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  'click:button': this.onButtonClick                           │   │
│  │                   ^^^^^^^^^^^^^^^^^^^^                          │   │
│  │                   Event Handler Function                        │   │
│  │                                                                  │   │
│  │  // Handler definition:                                         │   │
│  │  onButtonClick = (): void => {                                 │   │
│  │    console.log('hi there');                                    │   │
│  │  };                                                             │   │
│  │                                                                  │   │
│  │  // Type: () => void                                            │   │
│  │  // • No parameters                                            │   │
│  │  // • No return value                                          │   │
│  │  // • Arrow function untuk maintain 'this' binding              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔄 COMPLETE BINDING PROCESS:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // 1. Get events map                                          │   │
│  │  const events = this.eventsMap();                              │   │
│  │  // { 'click:button': this.onButtonClick }                    │   │
│  │                                                                  │   │
│  │  // 2. Loop through entries                                     │   │
│  │  for (const [key, handler] of Object.entries(events)) {         │   │
│  │    // key = 'click:button'                                     │   │
│  │    // handler = this.onButtonClick                             │   │
│  │                                                                  │   │
│  │    // 3. Parse key                                              │   │
│  │    const [eventName, selector] = key.split(':');               │   │
│  │    // eventName = 'click', selector = 'button'                 │   │
│  │                                                                  │   │
│  │    // 4. Find target element in template                        │   │
│  │    const element = templateElement.content                     │   │
│  │      .querySelector(selector);                                 │   │
│  │                                                                  │   │
│  │    // 5. Bind event listener                                    │   │
│  │    element?.addEventListener(eventName, handler);               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // ✅ Events sekarang bound ke elements!                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: React Approach vs Our Approach

```
┌─────────────────────────────────────────────────────────────────────────┐
│          REACT/APPROACH VS OUR APPROACH - COMPARISON                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ⚛️ REACT/ANGULAR APPROACH (INSTRUKTUR TIDAK PAKAI):                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // React JSX dengan embedded event handlers:                   │   │
│  │  function MyComponent() {                                       │   │
│  │    const handleClick = () => {                                  │   │
│  │      console.log('clicked!');                                   │   │
│  │    };                                                           │   │
│  │                                                                  │   │
│  │    return (                                                     │   │
│  │      <button onClick={handleClick}>Click Me</button>  ⭐ JSX   │   │
│  │      //        ^^^^^^^^^^^^^^^^^^^^                           │   │
│  │      //        Embedded handler                                │   │
│  │    );                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // ⚠️ PROBLEM:                                                  │   │
│  │  // • Butuh JSX parser untuk extract onClick                   │   │
│  │  // • Butuh transform JSX → JS                                 │   │
│  │  // • Complex implementation                                    │   │
│  │  // • Butuh build step                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 OUR APPROACH - STRING-BASED DECLARATIVE MAPPING                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // String HTML (tanpa embedded handlers):                      │   │
│  │  template(): string {                                           │   │
│  │    return `                                                     │   │
│  │      <button>Click Me</button>  ⭐ Plain HTML, no handlers     │   │
│  │    `;                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Event mapping di separate method:                           │   │
│  │  eventsMap(): { [key: string]: () => void } {                   │   │
│  │    return {                                                     │   │
│  │      'click:button': this.onButtonClick  ⭐ Declarative        │   │
│  │    };                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Handler function:                                           │   │
│  │  onButtonClick = (): void => {                                 │   │
│  │    console.log('clicked!');                                    │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // ✅ ADVANTAGE:                                               │   │
│  │  // • Tidak butuh custom parser                                 │   │
│  │  // • Simple string split untuk parse                          │   │
│  │  // • Declarative mapping                                       │   │
│  │  // • Easy to implement                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📊 COMPARISON TABLE:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Aspect                │ React          │ Our Framework         │   │
│  │  ──────────────────────┼────────────────┼────────────────────  │   │
│  │  Handler Location      │ In JSX/HTML    │ Separate object       │   │
│  │  Syntax                │ onClick={...}  │ 'click:button': ...  │   │
│  │  Implementation         │ JSX parser     │ String split         │   │
│  │  Complexity            │ High           │ Low ⭐               │   │
│  │  Build Step            │ Required       │ Optional              │   │
│  │  Type Safety           │ Built-in       │ Custom annotation    │   │
│  │  Learning Curve        │ Steep          │ Gentle                │   │
│  │                                                                  │   │
│  │  Instruktur's Choice:                                          │   │
│  │  "Framework kita pakai string mapping untuk simplicity"        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🏛️ HISTORICAL CONTEXT:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Instruktur menjelaskan:                                         │   │
│  │  "This is actually how a lot of event handling used to be      │   │
│  │   taken care of way back in the day."                           │   │
│  │                                                                  │   │
│  │  Early Web Development (2000s):                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  // Inline onclick attribute (old school):              │    │   │
│  │  │  <button onclick="handleClick()">Click</button>         │    │   │
│  │  │                                                         │    │   │
│  │  │  // Or object mapping (jQuery era):                    │    │   │
│  │  │  $('#button').on('click', handleClick);               │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Modern Approach (Our Framework):                               │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  // Declarative mapping dengan string keys:             │    │   │
│  │  │  eventsMap() {                                           │    │   │
│  │  │    'click:button': this.handleClick                    │    │   │
│  │  │  }                                                      │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Pattern ini proven, simple, dan effective!                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Type Annotation untuk eventsMap

```
┌─────────────────────────────────────────────────────────────────────────┐
│           TYPESCRIPT TYPE ANNOTATION - INDEX SIGNATURE                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🔢 PROBLEM: Dynamic Keys di Object                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Issue: Keys tidak diketahui saat compile time                │   │
│  │  eventsMap() {                                                  │   │
│  │    return {                                                     │   │
│  │      'click:button': this.onButtonClick,  // Key 1              │   │
│  │      'hover:h1': this.onHeaderHover,     // Key 2              │   │
│  │      'drag:div': this.onDivDrag          // Key 3              │   │
│  │      // ... bisa ditambah lebih banyak keys                   │   │
│  │    };                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // ⚠️ TypeScript tidak tahu keys apa saja yang ada!          │   │
│  │  // Bagaimana memberi type pada object ini?                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✅ SOLUTION: Index Signature                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  eventsMap(): { [key: string]: () => void } {                  │   │
│  │  //             ^^^^^^^^^^^^^^  ^^^^^^^^^^                    │   │
│  │  //             │                  │                            │   │
│  │  //             │                  └─ Value type               │   │
│  │  //             │                                               │   │
│  │  //             └─ Index signature (dynamic keys)              │   │
│  │                                                                  │   │
│  │    return {                                                     │   │
│  │      'click:button': this.onButtonClick,                       │   │
│  │      'hover:h1': this.onHeaderHover                            │   │
│  │    };                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📝 BREAKDOWN TYPE ANNOTATION:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  { [key: string]: () => void }                                  │   │
│  │   ^^^^^^^^^^^^^^^^  ^^^^^^^^^^^^                                │   │
│  │                                                                  │   │
│  │  PART 1: [key: string] - Index Signature                       │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │                                                         │    │   │
│  │  │  [key: string] artinya:                                  │    │   │
│  │  │  • Object ini memiliki dynamic keys                     │    │   │
│  │  │  • Semua keys bertipe string                             │    │   │
│  │  │  • Keys tidak diketahui saat compile time                │    │   │
│  │  │  • Bisa ada berapapun keys                               │    │   │
│  │  │                                                         │    │   │
│  │  │  Examples:                                              │    │   │
│  │  │  { 'click:button': handler }  ✅ OK                     │    │   │
│  │  │  { 'hover:h1': handler }     ✅ OK                     │    │   │
│  │  │  { 'any:string': handler }    ✅ OK                     │    │   │
│  │  │  { 123: handler }             ❌ Error (not string)     │    │   │
│  │  │                                                         │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  PART 2: () => void - Value Type                                 │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │                                                         │    │   │
│  │  │  () => void artinya:                                    │    │   │
│  │  │  • Setiap value adalah function                         │    │   │
│  │  │  • Function tidak menerima parameters                  │    │   │
│  │  │  • Function tidak mengembalikan nilai (void)            │    │   │
│  │  │                                                         │    │   │
│  │  │  Examples valid values:                                 │    │   │
│  │  │  () => { console.log('hi'); }    ✅ OK                  │    │   │
│  │  │  function() { alert('hello'); }  ✅ OK                  │    │   │
│  │  │  () => void { return; }          ✅ OK                  │    │   │
│  │  │                                                         │    │   │
│  │  │  Examples invalid values:                               │    │   │
│  │  │  'string'                     ❌ Error (not function)   │    │   │
│  │  │  123                         ❌ Error (not function)   │    │   │
│  │  │  (x: number) => void          ❌ Error (has params)    │    │   │
│  │  │  () => number                 ❌ Error (returns value)  │    │
│  │  │                                                         │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 COMPLETE TYPE EXAMPLE:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Type alias untuk clarity (optional):                        │   │
│  │  type EventsMap = { [key: string]: () => void };                │   │
│  │                                                                  │   │
│  │  // Method signature:                                           │   │
│  │  eventsMap(): EventsMap {                                       │   │
│  │    return {                                                     │   │
│  │      'click:button': () => console.log('click'),               │   │
│  │      'hover:h1': () => console.log('hover')                    │   │
│  │    };                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Valid assignments:                                          │   │
│  │  const map1: EventsMap = {                                     │   │
│  │    'any:key': () => {}                                         │   │
│  │  };                                                             │   │
│  │                                                                  │   │
│  │  // Invalid assignments:                                        │   │
│  │  const map2: EventsMap = {                                     │   │
│  │    'valid': () => {},                                          │   │
│  │    123: () => {}  ❌ Error, key must be string                │   │
│  │  };                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 REFERENSI CONTEXT7 - TEMPLATE LITERAL TYPES:                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Context7 menunjukkan advanced pattern dengan template        │   │
│  │  literals untuk type-safe event handling:                      │   │
│  │                                                                  │   │
│  │  type PropEventSource<T> = {                                   │   │
│  │    on<K extends string & keyof T>(                             │   │
│  │      eventName: `${K}Changed`,  ⭐ Template literal           │   │
│  │      callback: (newValue: T[K]) => void                        │   │
│  │    ): void;                                                     │   │
│  │  };                                                             │   │
│  │                                                                  │   │
│  │  // Ini lebih advanced dari yang kita pakai                    │   │
│  │  // Kita pakai simple index signature                          │   │
│  │                                                                  │   │
│  │  // Framework kita:                                             │   │
│  │  eventsMap(): { [key: string]: () => void }                    │   │
│  │                                                                  │   │
│  │  // Context7 pattern (lebih strict, type-safe):                │   │
│  │  on(eventName: `${string & keyof T}Changed`, ...)              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Masalah - Button Tidak Merespon Click

Instruktur memodifikasi template untuk menambahkan button:

```typescript
// UserForm.ts - Updated template
template(): string {
  return `
    <div>
      <h1>User Form</h1>
      <input />
      <button>Click Me</button>  ⭐ Button added
    </div>
  `;
}
```

**Hasil di Browser:**
- Button muncul ✅
- Tapi saat diklik: **nothing happens** ❌

**Masalah:**
- Tidak ada event handler ter-bind ke button
- Kita butuh cara untuk handle click events

### Langkah 2: Instruktur's Idea - Event Binding di Render Flow

Instruktur menjelaskan di mana event binding harus terjadi:

```typescript
// Render method flow yang akan diimplementasi:
render(): void {
  // 1. Get HTML string
  const htmlString = this.template();

  // 2. Insert ke template (convert string → DOM)
  const templateElement = document.createElement('template');
  templateElement.innerHTML = htmlString;

  // 3. ⭐ BIND EVENTS (NEW!)
  // Parse eventsMap dan bind ke elements

  // 4. Append ke DOM
  this.parent.append(templateElement.content);
}
```

**Kenapa di Poin 3?**
- HTML sudah di-convert ke DOM elements
- Elements ada di dalam template element
- Belum di-append ke final DOM (parent)
- Perfect time untuk bind events!

### Langkah 3: Kenapa Tidak Embed di HTML Seperti React?

Instruktur menjelaskan mengapa tidak meng-embed event handlers di HTML:

**React Approach:**
```typescript
// React JSX dengan embedded handlers
<button onClick={this.handleClick}>Click Me</button>
//        ^^^^^^^^^^^^^^^^^^^^
//        Handler embedded di JSX
```

**Masalah dengan Pendekatan Ini:**
1. Butuh **custom parser** untuk extract handlers dari HTML string
2. Harus **parse JSX/HTML** secara manual
3. Deteksi `onClick`, `onHover`, dll secara otomatis
4. Associate handler dengan element
5. **Sangat complex untuk diimplementasi**

**Instruktur's Solution:**
> "This is actually a lot harder to implement than you might think. We're going to take a much easier approach."

### Langkah 4: Introduce eventsMap() Method

Instruktur memperkenalkan `eventsMap()` method:

```typescript
export class UserForm {
  constructor(public parent: Element) {}

  // Event handler method
  onButtonClick = (): void => {
    console.log('hi there');
  }

  // ⭐ NEW - eventsMap method
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:button': this.onButtonClick
    };
  }

  template(): string { ... }
  render(): void { ... }
}
```

**Penjelasan Structure:**
- `eventsMap()` mengembalikan object
- Key: `"click:button"` (event + selector)
- Value: `this.onButtonClick` (handler function)

### Langkah 5: Deklarasi Event Handler

Instruktur membuat handler method:

```typescript
onButtonClick = (): void => {
  console.log('hi there');
}
```

**Style:**
- **Arrow function** (property)
- Bukan method biasa
- Alasannya: **maintain `this` binding**

**Perbandingan:**

| Approach | Syntax | `this` Binding |
|----------|--------|----------------|
| Arrow function property | `handler = () => {}` | ✅ Auto-bound to instance |
| Regular method | `handler() {}` | ❌ Needs manual binding |

**Kenapa Arrow Function?**
```typescript
// ❌ REGULAR METHOD - this binding issue
class UserForm {
  onButtonClick() {  // Method biasa
    console.log(this);  // undefined atau wrong context
  }
}

// ✅ ARROW FUNCTION PROPERTY - auto-bound
class UserForm {
  onButtonClick = () => {  // Arrow function
    console.log(this);  // UserForm instance ✅
  }
}
```

### Langkah 6: Struktur Key - "Event:Selector"

Instruktur menjelaskan format key:

```typescript
'click:button'
//  ^^^^^^ ^^^^^^^
//  │      │
//  │      └─ Selector (CSS selector untuk element)
//  │
//  └─ Event Name (DOM event name)
```

**Examples:**
```typescript
'click:button'      // Click event pada <button>
'hover:h1'          // Hover event pada <h1>
'drag:div'          // Drag event pada <div>
'input:input'       // Input event pada <input>
'change:select'     // Change event pada <select>
```

**Selector Examples:**
```typescript
'button'            // Tag selector
'.btn'              // Class selector
'#submit'           // ID selector
'input[type="text"]' // Attribute selector
'button.primary'    // Combined selector
```

### Langkah 7: Multiple Events Example (Theoretical)

Instruktur menunjukkan kemungkinan multiple events:

```typescript
eventsMap(): { [key: string]: () => void } {
  return {
    'click:button': this.onButtonClick,
    'hover:h1': this.onHeaderHover,      // ← Extra example
    'drag:div': this.onDivDrag           // ← Extra example
  };
}
```

**Tapi untuk sekarang, cuma satu event:**
```typescript
eventsMap(): { [key: string]: () => void } {
  return {
    'click:button': this.onButtonClick
  };
}
```

### Langkah 8: Type Annotation - Index Signature

Instruktur memberikan type annotation:

```typescript
eventsMap(): { [key: string]: () => void } {
  //             ^^^^^^^^^^^^^^  ^^^^^^^^^^^^
  //             Index signature  Value type
  return {
    'click:button': this.onButtonClick
  };
}
```

**Breakdown:**

**Part 1: `[key: string]` - Index Signature**
- Menandakan object dengan **dynamic keys**
- Semua keys bertipe `string`
- Keys tidak ditentukan saat compile time
- Bisa ada berapapun keys

**Part 2: `() => void` - Value Type**
- Function type
- Tidak menerima parameters
- Tidak mengembalikan nilai (void)
- Event handler signature

**Kenapa Index Signature?**
```typescript
// TypeScript tidak tahu keys apa saja yang ada:
{
  'click:button': handler,
  'hover:h1': handler,
  // ... bisa ditambah lebih banyak
}

// Jadi gunakan index signature:
{ [key: string]: () => void }
// Artinya: "Object dengan string keys apa saja, values adalah functions"
```

### Langkah 9: Preparation untuk Implementation

Instruktur menyiapkan untuk implementasi di next video:

**Yang Sudah Dibuat:**
- ✅ `onButtonClick` handler method
- ✅ `eventsMap()` method dengan proper type
- ✅ Key structure: `"click:button"`
- ✅ Value: `this.onButtonClick`

**Yang Akan Dilakukan (Next Video):**
- ⏳ Parse key string (split by colon)
- ⏳ Find element in template
- ⏳ Bind event with addEventListener
- ⏳ Test click di browser

**Preview Implementation:**
```typescript
// Preview - akan dijelaskan di next video:
render(): void {
  const htmlString = this.template();
  const templateElement = document.createElement('template');
  templateElement.innerHTML = htmlString;

  // ⭐ NEW - Event binding logic
  const eventsMap = this.eventsMap();
  for (const [key, handler] of Object.entries(eventsMap)) {
    const [eventName, selector] = key.split(':');
    const element = templateElement.content.querySelector(selector);
    element?.addEventListener(eventName, handler);
  }

  this.parent.append(templateElement.content);
}
```

### Langkah 10: Historical Context

Instruktur memberikan konteks historis:

> "This is actually how a lot of event handling used to be taken care of way back in the day."

**Early Web Development:**
- Inline handlers: `<button onclick="handler()">`
- jQuery: `$('#button').on('click', handler)`
- Object mapping pattern

**Modern Framework (Ours):**
- Declarative string-based mapping
- Simple parsing (split by colon)
- Proven pattern dari early web development

**Instruktur's Insight:**
> "These days we've got way more fancy technologies like React or Angular. But this pattern used to be basically how we did it, and I expect it'll actually work out pretty well."

## 4. Bedah Kode & Error

### Kode Lengkap UserForm.ts (Dengan eventsMap):

```typescript
// views/UserForm.ts

export class UserForm {
  constructor(public parent: Element) {}

  // Event handler - arrow function property
  onButtonClick = (): void => {
    console.log('hi there');
  }

  // Event mapping - declarative string keys
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:button': this.onButtonClick
    };
  }

  // Template - dengan button
  template(): string {
    return `
      <div>
        <h1>User Form</h1>
        <input />
        <button>Click Me</button>
      </div>
    `;
  }

  // Render (akan di-update di next video)
  render(): void {
    const templateElement = document.createElement('template');
    templateElement.innerHTML = this.template();
    // TODO: Bind events here (next video)
    this.parent.append(templateElement.content);
  }
}
```

### Type Safety Breakdown:

```typescript
eventsMap(): { [key: string]: () => void }
//            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
//            Return type annotation

// Breakdown:
{ [key: string]: () => void }
//  ^^^^^^^^^^^^^^   ^^^^^^^^^^^
//  Index Sig        Value Type

// Index signature: [key: string]
// • Object dengan dynamic string keys
// • Keys tidak known saat compile time

// Value type: () => void
// • Function tanpa parameters
// • Return void (tidak mengembalikan nilai)

// Valid examples:
() => { console.log('hi'); }              ✅
() => void { return; }                    ✅
function() { alert('hello'); }            ✅

// Invalid examples:
'not a function'                           ❌
123                                       ❌
(x: number) => void                       ❌
() => number                              ❌
```

### Error yang Mungkin Terjadi:

**Error 1: Wrong Handler Type**

```typescript
// ❌ ERROR - Handler returns value:
eventsMap(): { [key: string]: () => void } {
  return {
    'click:button': () => {
      return 42;  ❌ Error: Type 'number' is not assignable to type 'void'
    }
  };
}

// ✅ FIX - Handler returns void:
eventsMap(): { [key: string]: () => void } {
  return {
    'click:button': () => {
      console.log(42);  ✅ OK
    }
  };
}
```

**Error 2: Wrong Key Type**

```typescript
// ❌ ERROR - Non-string key:
eventsMap(): { [key: string]: () => void } {
  return {
    123: this.onButtonClick  ❌ Error: Type 'number' is not assignable to type 'string'
  };
}

// ✅ FIX - String key:
eventsMap(): { [key: string]: () => void } {
  return {
    'click:button': this.onButtonClick  ✅ OK
  };
}
```

**Error 3: Using Regular Method (this binding issue)**

```typescript
// ❌ POTENTIAL ISSUE - Regular method:
export class UserForm {
  onButtonClick(): void {  ⚠️ Method biasa
    console.log(this);  // Bisa undefined!
  }
}

// Saat dipanggil sebagai event handler:
element.addEventListener('click', this.onButtonClick);
//                                              ^^^^^^^^^^^^^^^^
//                                              this binding hilang!

// ✅ FIX - Arrow function property:
export class UserForm {
  onButtonClick = (): void => {  ✅ Arrow function property
    console.log(this);  // UserForm instance ✅
  }
}
```

**Error 4: Wrong Return Type Annotation**

```typescript
// ❌ ERROR - Missing return type:
eventsMap() {
  return {
    'click:button': this.onButtonClick
  };
}
// Implicit 'any' type (if noImplicitAny: true)

// ✅ FIX - Add return type:
eventsMap(): { [key: string]: () => void } {
  return {
    'click:button': this.onButtonClick
  };
}
```

### Contoh Advanced eventsMap:

```typescript
// Multiple events dengan berbagai selectors:
eventsMap(): { [key: string]: () => void } {
  return {
    // Button events
    'click:.submit-btn': this.onSubmitClick,
    'hover:.cancel-btn': this.onCancelHover,

    // Input events
    'input:input[name="email"]': this.onEmailInput,
    'change:select': this.onSelectChange,

    // Form events
    'submit:form': this.onFormSubmit,
    'reset:form': this.onFormReset
  };
}

// Corresponding handlers:
onSubmitClick = (): void => { console.log('Submit clicked'); }
onCancelHover = (): void => { console.log('Cancel hovered'); }
onEmailInput = (): void => { console.log('Email input'); }
onSelectChange = (): void => { console.log('Select changed'); }
onFormSubmit = (): void => { console.log('Form submitted'); }
onFormReset = (): void => { console.log('Form reset'); }
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Event Handling** | Sistem untuk handle user interactions (click, hover, dll) |
| **eventsMap()** | Method yang mengembalikan object dengan event mappings |
| **Key Format** | `"event:selector"` (contoh: `"click:button"`) |
| **Value** | Event handler function dengan tipe `() => void` |
| **Index Signature** | `[key: string]` untuk dynamic keys di object |
| **Render Flow Update** | Tambah step bind events setelah parse HTML |
| **Arrow Function Property** | Handler sebagai property untuk maintain `this` binding |

**Key Takeaways:**
1. ✅ Event handling ditambahkan ke UserForm class
2. ✅ `eventsMap()` method untuk declarative event mapping
3. ✅ Key format: `"event:selector"` (event + colon + selector)
4. ✅ Value: handler function dengan tipe `() => void`
5. ✅ Type annotation: `{ [key: string]: () => void }`
6. ✅ Handler sebagai arrow function property untuk `this` binding
7. ✅ Render flow akan ditambah step bind events
8. ✅ Simpler approach dari React/Angular (no JSX parser needed)

**Render Method Flow (Updated):**
```
1. template() → HTML string
2. Create template element
3. Insert HTML (innerHTML)
4. ⭐ Bind events (parse eventsMap)
5. Extract content
6. Append to parent
7. HTML visible with working events!
```

**Next Steps:**
- ⏳ Implement event binding logic di render()
- ⏳ Parse key string (split by colon)
- ⏳ Find element dengan querySelector
- ⏳ Bind event dengan addEventListener
- ⏳ Test click di browser

---

*Video ini memperkenalkan konsep event handling dengan eventsMap pattern. Pendekatan string-based declarative mapping lebih simple dari embedded handlers seperti React. Next video akan mengimplementasikan binding logic.*
