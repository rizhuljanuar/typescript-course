# Selector Specificity - Event Binding dengan Class Names

## 1. Inti Pembahasan (TL;DR)

Instruktur mengatasi masalah **event specificity** di mana binding berdasarkan tag name (`click:button`) meng-bind ke **SEMUA** buttons. Solusi: Gunakan **class names** atau **IDs** untuk selector specificity. Process: Tambah button "Set Random Age" dengan class `set-age` → Update eventsMap dengan `'click:.set-age'` → Hapus event handler generik (`click:button`) → Buat handler spesifik `onSetAgeClick`. Hasil: Hanya button dengan class `set-age` yang punya event listener, button lain tidak ter-trigger.

## 2. Visualisasi Konsep

### Tabel: Tag Selector vs Class Selector

| Selector Type | Syntax | Scope | Example | specificity |
|---------------|--------|-------|---------|-------------|
| **Tag Selector** | `button` | ALL buttons | `'click:button'` | Low (semua buttons) |
| **Class Selector** | `.classname` | Elements dengan class tersebut | `'click:.set-age'` | High (spesifik class) |
| **ID Selector** | `#idname` | Element dengan ID tersebut | `'click:#submit-btn'` | Highest (single element) |

### Diagram: Masalah Tag Selector - Event Binding ke Semua Buttons

```
┌─────────────────────────────────────────────────────────────────────────┐
│           MASALAH TAG SELECTOR - BROAD EVENT BINDING                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ❌ MASALAH: Event Binding Terlalu Broad                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Template dengan 2 buttons:                                  │   │
│  │  template(): string {                                           │   │
│  │    return `                                                     │   │
│  │      <button>Click Me</button>          ← Button 1             │   │
│  │      <button>Set Random Age</button>    ← Button 2             │   │
│  │    `;                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Event mapping dengan TAG selector:                         │   │
│  │  eventsMap(): { [key: string]: () => void } {                   │   │
│  │    return {                                                     │   │
│  │      'click:button': this.onButtonClick  ⭐ Tag selector      │   │
│  │    };                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔄 PROBLEM FLOW:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1️⃣ querySelectorAll('button')                                │   │
│  │     Finds: [<button>Click Me</button>,                         │   │
│  │             <button>Set Random Age</button>]                   │   │
│  │     ↑                                                      ↑     │   │
│  │     │                                                      │     │   │
│  │     Button 1                                          Button 2     │   │
│  │                                                                  │   │
│  │  2️⃣ forEach - Attach event ke BOTH buttons                        │   │
│  │     • Button 1 gets onButtonClick listener                    │   │
│  │     • Button 2 JUGA dapat onButtonClick listener ❌            │   │
│  │                                                                  │   │
│  │  3️⃣ RESULT - Both buttons trigger SAME handler                     │   │
│  │     • Click "Click Me" → Console: "hi there"                    │   │
│  │     • Click "Set Random Age" → Console: "hi there" ❌          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 VISUALISASI MASALAH:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Browser Display:                                               │   │
│  │  ┌───────────────────────────────────────────────────────┐     │   │
│  │  │  [Click Me]  [Set Random Age]                         │     │   │
│  │  │      ↑              ↑                                    │     │   │
│  │  │      │              │                                    │     │   │
│  │  │      │              └─ Click → "hi there" ❌            │     │   │
│  │  │      │                   (Salah handler!)                │     │   │
│  │  │      └─ Click → "hi there"                             │     │   │
│  │  │                                                          │     │   │
│  │  │  Masalah: Tidak bisa bedakan antara 2 buttons!           │     │   │
│  │  └───────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ❌ PERMASALAHAN:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Tidak ada specificity                                    │   │
│  │     • 'click:button' mengikat ke SEMUA buttons               │   │
│  │                                                                  │   │
│  │  2. Tidak bisa bedakan antar elements                      │   │
│  │     • Button 1 dan Button 2 punya handler yang sama           │   │
│  │                                                                  │   │
│  │  3. Sulit untuk scale                                         │   │
│  │     • Setiap button butuh unik logic                          │   │
│  │     • Tag selector tidak cukup spesifik                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Solusi - Class Selector untuk Specificity

```
┌─────────────────────────────────────────────────────────────────────────┐
│           SOLUSI - CLASS SELECTOR UNTUK SPECIFICITY                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ✅ PENDEKATAN BARU - Class-Based Event Binding                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // 1. Template dengan class attribute:                         │   │
│  │  template(): string {                                           │   │
│  │    return `                                                     │   │
│  │      <button>Click Me</button>                                  │   │
│  │      <button class="set-age">Set Random Age</button>  ⭐ Class│   │
│  │    `;                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // 2. Event mapping dengan CLASS selector:                     │   │
│  │  eventsMap(): { [key: string]: () => void } {                   │   │
│  │    return {                                                     │   │
│  │      'click:.set-age': this.onSetAgeClick  ⭐ Class selector   │   │
│  │    };                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 WORKING PRINCIPLE:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1️⃣ querySelectorAll('.set-age')                                │   │
│  │     Finds: [<button class="set-age">Set Random Age</button>]   │   │
│  │            ↑                                                      │   │
│  │            HANYA button dengan class "set-age"                  │   │
│  │                                                                  │   │
│  │  2️⃣ forEach - Attach event HANYA ke element dengan class itu     │   │
│  │     • Button "Click Me" (tanpa class) → Tidak ter-trigger ❌    │   │
│  │     • Button "Set Random Age" (dengan class) → Ter-trigger ✅   │   │
│  │                                                                  │   │
│  │  3️⃣ RESULT - HANYA button spesifik yang trigger                     │   │
│  │     • Click "Click Me" → Tidak ada output ❌                     │   │
│  │     • Click "Set Random Age" → Console: "button was clicked" ✅  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 VISUALISASI SOLUSI:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Browser Display:                                               │   │
│  │  ┌───────────────────────────────────────────────────────┐     │   │
│  │  │  [Click Me]  [Set Random Age]                         │     │   │
│  │  │      │              ↑                                    │     │   │
│  │  │      │              │                                    │     │   │
│  │  │      │              └─ Click → "button was clicked" ✅   │     │   │
│  │  │      │                   (Benar handler!)                │     │   │
│  │  │      └─ Click → (nothing happens)                        │     │   │
│  │  │                                                          │     │   │
│  │  │  Solusi: Setiap button punya unik class name              │     │   │
│  │  └───────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎨 CSS SELECTOR SYNTAX - DARI CONTEXT7:                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dari Context7 - querySelector documentation:                   │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  querySelector<E extends Element = Element>(           │    │   │
│  │  │    selectors: string                                      │    │   │
│  │  │  ): E | null;                                            │    │   │
│  │  │                                                         │    │   │
│  │  │  Supports:                                              │    │   │
│  │  │  • Tag selectors: 'button', 'div', 'input'             │    │   │
│  │  │  • Class selectors: '.classname', '.btn', '.set-age'  │    │   │
│  │  │  • ID selectors: '#submit-btn', '#my-id'               │    │   │
│  │  │  • Attribute selectors: '[type="text"]'                │    │   │
│  │  │  • Combined: 'button.btn.primary'                      │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Di framework kita:                                            │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  'click:button'     → Semua <button> elements           │    │   │
│  │  │  'click:.set-age'    → Elements dengan class="set-age"   │    │   │
│  │  │  'click:#submit'     → Element dengan id="submit"         │    │   │
│  │  │  'click:input[type="text"]' → Input elements type text  │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Selector Types Comparison

```
┌─────────────────────────────────────────────────────────────────────────┐
│              SELECTOR TYPES - COMPREHENSIVE COMPARISON                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📊 THREE MAIN SELECTOR TYPES:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1️⃣ TAG SELECTOR                                                   │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Syntax: 'tagname'                                       │    │   │
│  │  │                                                         │    │   │
│  │  │  Examples:                                               │    │   │
│  │  │  • 'button'  → Semua <button> elements                  │    │   │
│  │  │  • 'input'   → Semua <input> elements                    │    │   │
│  │  │  • 'div'     → Semua <div> elements                      │    │   │
│  │  │                                                         │    │   │
│  │  │  Scope: BROAD (semua elements dengan tag itu)           │    │   │
│  │  │  Use case: Jarang dipakai untuk events                 │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  2️⃣ CLASS SELECTOR ⭐ YANG KITA PAKAI                             │   │
│  │  ┌────────────────────────────────────────────────────────┘    │   │
│  │  │  Syntax: '.classname'                                     │    │   │
│  │  │                                                         │    │   │
│  │  │  Examples:                                               │    │   │
│  │  │  • '.btn'           → Semua elements class="btn"         │    │   │
│  │  │  • '.set-age'       → Elements class="set-age"          │    │   │
│  │  │  • '.submit-btn'    → Elements class="submit-btn"        │    │   │
│  │  │  • '.primary'       → Elements class="primary"           │    │   │
│  │  │                                                         │    │   │
│  │  │  Scope: SPECIFIC (hanya elements dengan class itu)      │    │   │
│  │  │  Use case: ⭐ RECOMMENDED untuk events                  │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  3️⃣ ID SELECTOR                                                    │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Syntax: '#idname'                                       │    │   │
│  │  │                                                         │    │   │
│  │  │  Examples:                                               │    │   │
│  │  │  • '#submit'       → Element dengan id="submit"           │    │   │
│  │  │  • '#my-button'    → Element dengan id="my-button"         │    │   │
│  │  │  • '#app'          → Element dengan id="app"               │    │   │
│  │  │                                                         │    │   │
│  │  │  Scope: VERY SPECIFIC (hanya satu element dengan ID itu)  │    │   │
│  │  │  Use case: Unique elements (form, container, dll)        │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🎯 PRACTICAL EXAMPLES:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  HTML:                                                          │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  <button>Button A</button>                               │    │   │
│  │  │  <button class="btn-primary">Button B</button>           │    │   │
│  │  │  <button class="btn-secondary">Button C</button>         │    │   │
│  │  │  <button id="unique-btn">Button D</button>               │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Selector Logic:                                                │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  'button'          → Finds: A, B, C, D (ALL buttons)      │    │   │
│  │  │  '.btn-primary'    → Finds: B (ONLY button B)            │    │   │
│  │  │  '.btn-secondary'  → Finds: C (ONLY button C)            │    │   │
│  │  │  '#unique-btn'     → Finds: D (ONLY button D)            │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 BEST PRACTICES:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✅ DO - Use Class Selectors for Events:                        │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  <button class="submit-btn">Submit</button>               │    │   │
│  │  │  eventsMap = { 'click:.submit-btn': handler }           │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  ✅ DO - Use ID Selectors for Unique Elements:                   │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  <form id="user-form">...</form>                          │    │   │
│  │  │  eventsMap = { 'submit:#user-form': handler }           │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  ❌ DON'T - Use Tag Selectors for Multiple Elements:            │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  <button>Button 1</button>                                │    │   │
│  │  │  <button>Button 2</button>                                │    │   │
│  │  │  eventsMap = { 'click:button': handler }  ❌ Too broad! │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Identifikasi Masalah - Tag Selector Terlalu Broad

Instruktur menambahkan button baru:

```typescript
// Template dengan 2 buttons
template(): string {
  return `
    <div>
      <h1>User Form</h1>
      <button>Click Me</button>                    ← Button 1
      <button>Set Random Age</button>             ← Button 2 (NEW)
    </div>
  `;
}
```

**Masalah:**
```typescript
// Event mapping dengan tag selector:
eventsMap(): { [key: string]: () => void } {
  return {
    'click:button': this.onButtonClick  ⭐ Tag selector
  };
}

// Result: KEDUA buttons dapat event listener yang sama!
// • Click "Click Me" → Console: "hi there"
// • Click "Set Random Age" → Console: "hi there" ❌
```

### Langkah 2: Solusi - Tambah Class Attribute

Instruktur menambahkan class ke button:

```typescript
// Template dengan class attribute
template(): string {
  return `
    <div>
      <h1>User Form</h1>
      <button>Click Me</button>
      <button class="set-age">Set Random Age</button>  ⭐ Class added
    </div>
  `;
}
```

**Penjelasan:**
- Button "Set Random Age" punya class "set-age"
- Button "Click Me" TIDAK punya class apapun
- Sekarang bisa bedakan antara 2 buttons

### Langkah 3: Update eventsMap dengan Class Selector

Instruktur meng-update eventsMap:

```typescript
// Dengan class selector
eventsMap(): { [key: string]: () => void } {
  return {
    'click:.set-age': this.onSetAgeClick  ⭐ Class selector
  };
}
```

**CSS Selector Syntax:**
- `.set-age` = Class selector
- `.` (dot) = Prefix untuk class selector
- `set-age` = Nama class (tanpa `-`, jadi `set-age` di HTML = `set-age` di selector)

**Dokumentasi Context7:**
> `querySelectorAll` supports CSS selectors including class selectors with `.` prefix, tag selectors without prefix, and ID selectors with `#` prefix.

### Langkah 4: Hapus Generic Event Handler

Instruktur menghapus handler generik:

```typescript
// Dihapus karena tidak dipakai:
eventsMap(): { [key: string]: () => void } {
  return {
    'click:button': this.onButtonClick  ❌ Dihapus
    'mouseenter:h1': this.onHeaderHover    ❌ Dihapus
  };
}

// Handler methods juga dihapus:
onButtonClick = (): void => { ... }      ❌ Dihapus
onHeaderHover = (): void => { ... }      ❌ Dihapus
```

**Alasan:**
- Tidak dipakai lagi
- Mengurangi clutter
- Fokus ke specific handler

### Langkah 5: Buat Handler Spesifik

Instruktur membuat handler baru:

```typescript
// Handler spesifik untuk set-age button
onSetAgeClick = (): void => {
  console.log('button was clicked');
}
```

**Untuk sementara:**
- Hanya log untuk testing
- Nanti akan diisi dengan logic set random age

### Langkah 6: Test Hasil

Instruktur menguji di browser:

```javascript
// Test 1: Click "Click Me" (tanpa class)
// Browser: Tidak ada output ❌
// Expected: Tidak ada output (benar!)

// Test 2: Click "Set Random Age" (dengan class set-age)
// Browser Console: "button was clicked" ✅
// Expected: Output muncul (benar!)
```

**Hasil:**
- ✅ Hanya button dengan class yang dapat event
- ✅ Selectivity berhasil!

### Langkah 7: Prinsip Selector Specificity

Instruktur menjelaskan prinsip:

**Key Principle:**
> "Instead of trying to select a very specific element by using its name, we can instead use a class name or an ID or anything else like that."

**Implementation:**
- `.classname` untuk class selector
- `#idname` untuk ID selector
- Tag name jarang dipakai untuk events

**Keuntungan:**
- Specificity - Bind ke elements spesifik
- Flexibility - Bisa target multiple atau single elements
- Scalability - Mudah menambah events tanpa konflik

### Langkah 8: Query Selector Mechanics

Instruktur menjelaskan cara kerja querySelector:

```typescript
// Di bindEvents method:
const elements = fragment.querySelectorAll(selector);
//                                        ^^^^^^^^
//                                        CSS selector string

// Jika selector = '.set-age':
// Maka querySelectorAll mencari:
// • Semua elements dengan class="set-age"
// • Menggunakan CSS selector syntax standar
// • Returns NodeList dengan matching elements
```

**Dokumentasi Context7:**
> `querySelectorAll` returns a list of elements that match selectors. The selector can be a CSS selector including class selectors (`.classname`), ID selectors (`#idname`), or tag selectors (`tagname`).

### Langkah 9: Pattern untuk Multiple Buttons

Instruktur menunjukkan pattern untuk multiple buttons:

```typescript
// Template dengan multiple buttons, each with unique class
template(): string {
  return `
    <div>
      <button class="btn-a">Button A</button>
      <button class="btn-b">Button B</button>
      <button class="btn-c">Button C</button>
    </div>
  `;
}

// Event mapping dengan class selectors
eventsMap(): { [key: string]: () => void } {
  return {
    'click:.btn-a': this.onButtonAClick,
    'click:.btn-b': this.onButtonBClick,
    'click:.btn-c': this.onButtonCClick
  };
}
```

**Result:**
- Button A → onButtonAClick
- Button B → onButtonBClick
- Button C → onButtonCClick
- Setiap button punya handler spesifik

## 4. Bedah Kode & Error

### Kode Lengkap UserForm.ts (Updated):

```typescript
// views/UserForm.ts

import { User } from '../models/User';

export class UserForm {
  constructor(
    public parent: Element,
    public model: User
  ) {}

  // Event handler spesifik untuk set-age button
  onSetAgeClick = (): void => {
    console.log('button was clicked');
    // TODO: Set random age logic (next video)
  }

  // Event mapping dengan class selector
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-age': this.onSetAgeClick  ⭐ Class selector
    };
  }

  // Template dengan class attribute
  template(): string {
    return `
      <div>
        <h1>User Form</h1>
        <div>Name: ${this.model.get('name')}</div>
        <div>Age: ${this.model.get('age')}</div>
        <button>Click Me</button>
        <button class="set-age">Set Random Age</button>  ⭐ Class
      </div>
    `;
  }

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

  render(): void {
    const templateElement = document.createElement('template');
    templateElement.innerHTML = this.template();
    this.bindEvents(templateElement.content);
    this.parent.append(templateElement.content);
  }
}
```

### CSS Selector Reference:

```typescript
// CSS Selector Types yang didukung:

// 1. TAG SELECTOR
'button'      // Semua <button> elements
'input'       // Semua <input> elements
'div'         // Semua <div> elements

// 2. CLASS SELECTOR ⭐ RECOMMENDED
'.btn'         // Elements dengan class="btn"
'.set-age'    // Elements dengan class="set-age"
'.primary'     // Elements dengan class="primary"

// 3. ID SELECTOR
'#submit'      // Element dengan id="submit"
'#my-button'   // Element dengan id="my-button"

// 4. ATTRIBUTE SELECTOR
'[type="text"]'          // Input elements dengan type="text"
'[data-id="123"]'         // Elements dengan data-id="123"
'[required]'              // Elements dengan required attribute

// 5. COMBINED SELECTOR
'button.btn'              // <button> elements dengan class="btn"
'button.primary'          // <button> elements dengan class="primary"
'input[type="text"].name'  // <input type="text" class="name">
'button#submit'            // <button id="submit">
```

### Error yang Mungkin Terjadi:

**Error 1: Lupa Titik untuk Class Selector**

```typescript
// ❌ ERROR - Lupa titik:
eventsMap(): { [key: string]: () => void } {
  return {
    'click:set-age': this.onSetAgeClick  ❌
  };
}
// Mencari element <set-age>, bukan class="set-age"

// ✅ FIX - Tambahkan titik:
eventsMap(): { [key: string]: () => void } {
  return {
    'click:.set-age': this.onSetAgeClick  ✅
  };
}
```

**Error 2: Salah Nama Class di HTML**

```typescript
// ❌ ERROR - Class name beda:
// HTML: class="setage"
// Selector: '.set-age'  ❌ (beda nama)

// ✅ FIX - Samakan nama:
// HTML: class="set-age"
// Selector: '.set-age'  ✅
```

**Error 3: Menggunakan Tag Selector untuk Multiple Elements**

```typescript
// ❌ PROBLEM - Tag selector untuk multiple buttons:
template(): string {
  return `
    <button>Button 1</button>
    <button>Button 2</button>
  `;
}

eventsMap(): { [key: string]: () => void } {
  return {
    'click:button': this.handler  ❌ Bind ke kedua buttons!
  };
}

// ✅ FIX - Gunakan class selector:
template(): string {
  return `
    <button class="btn-1">Button 1</button>
    <button class="btn-2">Button 2</button>
  `;
}

eventsMap(): { [key: string]: () => void } {
  return {
    'click:.btn-1': this.handler1  ✅
  };
}
```

**Error 4: Multiple Classes dalam Selector**

```typescript
// HTML:
<button class="btn primary">Submit</button>

// ❌ WRONG - Salah format:
'click:btn.primary': handler  ❌

// ✅ CORRECT - Gunakan titik:
'click:.btn.primary': handler  ✅

// Atau lebih spesifik:
'click:.primary': handler  ✅
```

### Contoh Advanced Selector Usage:

```typescript
// Complex template dengan berbagai selectors:
template(): string {
  return `
    <div>
      <!-- Berbagai buttons dengan classes -->
      <button class="submit-btn">Submit</button>
      <button class="cancel-btn">Cancel</button>
      <button class="save-btn primary">Save</button>

      <!-- Inputs dengan types -->
      <input type="text" class="name-input" />
      <input type="email" class="email-input" />

      <!-- Form -->
      <form id="user-form">
        <!-- form elements -->
      </form>

      <!-- Elements dengan data attributes -->
      <div data-role="user-card">User Info</div>
    </div>
  `;
}

// Event mapping dengan berbagai selector types:
eventsMap(): { [key: string]: () => void } {
  return {
    // Class selectors
    'click:.submit-btn': this.onSubmit,
    'click:.cancel-btn': this.onCancel,
    'click:.save-btn': this.onSave,
    'click:.primary': this.onPrimaryClick,

    // Attribute selectors
    'input:.name-input': this.onNameInput,
    'input:.email-input': this.onEmailInput,

    // ID selector
    'submit:#user-form': this.onFormSubmit,

    // Data attribute selector
    'click:[data-role="user-card"]': this.onCardClick
  };
}
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Tag Selector** | `'button'` - Semua elements dengan tag tersebut |
| **Class Selector** | `'.classname'` - Elements dengan class tersebut (RECOMMENDED) |
| **ID Selector** | `'idname'` - Element dengan ID tersebut |
| **Specificity** | Class selector lebih spesifik dari tag selector |
| **Dot Prefix** | `.` menandakan class selector (`.set-age`) |
| **Best Practice** | Gunakan class names untuk event binding specificity |

**Key Takeaways:**
1. ✅ Tag selector terlalu broad (meng-bind ke semua elements)
2. ✅ Class memberikan specificity untuk event binding
3. ✅ Gunakan `.` prefix untuk class selector: `'.set-age'`
4. ✅ Setiap button punya unik class name untuk unik handler
5. ✅ Hapus generic event handlers yang tidak dipakai
6. ✅ Testing berhasil: Hanya button dengan class yang trigger

**Selector Comparison:**
```
'click:button'        → ALL buttons (broad) ❌
'click:.set-age'      → ONLY buttons with class="set-age" (specific) ✅
'click:#submit-btn'   → ONLY button with id="submit-btn" (very specific) ✅
```

**Event Binding Flow:**
```
Template: class="set-age"
  ↓
eventsMap: 'click:.set-age'
  ↓
querySelectorAll('.set-age')
  ↓
addEventListener('click', handler)
  ↓
HANYA elements dengan class="set-age" yang dapat listener ✅
```

**Next Steps:**
- ⏳ Implement set random age logic
- ⏳ Update model properties
- ⏳ Re-render template on model change
- ⏳ Add form input handling

---

*Video ini menyelesaikan masalah event specificity dengan menggunakan class selectors. Hanya elements dengan class spesifik yang mendapatkan event listener. Next video akan mengimplementasikan logic untuk set random age.*
