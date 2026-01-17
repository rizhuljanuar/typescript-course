# Regions - Otomasi View Nesting dengan Region Map

## 1. Inti Pembahasan (TL;DR)

Dalam video ini, kita memperluas sistem **Region** yang sudah ada di View base class. Tujuannya adalah untuk mengotomatisasi proses pencarian dan penyimpanan references ke DOM elements yang akan menjadi parent untuk nested views. 

Masalah yang diselesaikan: Bagaimana cara otomatis menemukan elemen-elemen di template yang akan menjadi "wadah" (container) untuk child views tanpa harus melakukan querySelector manual setiap kali.

Solusi: Implement **regionsMap()** method yang mengembalikan object dengan pasangan key-value (nama region → CSS selector), dan **mapRegions()** method yang otomatis mencari elemen berdasarkan selector tersebut dan menyimpannya di property `regions`.

---

## 2. Visualisasi Konsep (Type System)

### Region Map Type System

```
┌────────────────────────────────────────────────────────────────────┐
│                    TYPE SYSTEM: REGIONS MAP                        │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  TypeScript Type Annotations                                      │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│                                                                    │
│  1. REGIONS PROPERTY TYPE                                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  regions: { [key: string]: Element } = {}                │    │
│  │                                                         │    │
│  │  Penjelasan:                                             │    │
│  │  - [key: string]: Index signature dengan string keys     │    │
│  │  - Element: DOM Element reference                       │    │
│  │  - {}: Inisialisasi sebagai empty object                │    │
│  │                                                         │    │
│  │  Contoh values:                                         │    │
│  │  {                                                      │    │
│  │    userShow: <div class="user-show">,                  │    │
│  │    userForm: <div class="user-form">                   │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  2. REGIONS MAP RETURN TYPE                                        │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  regionsMap(): { [key: string]: string }                 │    │
│  │                                                         │    │
│  │  Penjelasan:                                             │    │
│  │  - [key: string]: Index signature dengan string keys     │    │
│  │  - string: CSS selector (bukan Element)                 │    │
│  │                                                         │    │
│  │  Contoh return value:                                   │    │
│  │  {                                                      │    │
│  │    userShow: '.user-show',    ← CSS selector            │    │
│  │    userForm: '.user-form'     ← CSS selector            │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  3. MAP REGIONS METHOD SIGNATURE                                   │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  mapRegions(fragment: DocumentFragment): void            │    │
│  │                                                         │    │
│  │  Penjelasan:                                             │    │
│  │  - fragment: DocumentFragment dari template             │    │
│  │  - void: Tidak return value (mutate this.regions)       │    │
│  │                                                         │    │
│  │  Logic:                                                 │    │
│  │  1. Get regionsMap()                                    │    │
│  │  2. Loop setiap key-selector pair                       │    │
│  │  3. Query element dari fragment                         │    │
│  │  4. Simpan ke this.regions[key] = element               │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Alur Data: Dari regionsMap ke regions Property

```
┌────────────────────────────────────────────────────────────────────┐
│           DATA FLOW: REGIONS MAP → REGIONS PROPERTY                │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  STEP 1: Child Class Define regionsMap()                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  class UserEdit extends View {                          │    │
│  │    regionsMap(): { [key: string]: string } {             │    │
│  │      return {                                            │    │
│  │        userShow: '.user-show',  ← Key: 'userShow'       │    │
│  │        userForm: '.user-form'   ← Value: '.user-form'   │    │
│  │      };                                                  │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 2: mapRegions() Process regionsMap                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  mapRegions(fragment: DocumentFragment): void {          │    │
│  │    const regionsMap = this.regionsMap();                 │    │
│  │    // regionsMap = { userShow: '.user-show', ... }       │    │
│  │                                                         │    │
│  │    for (let key in regionsMap) {                        │    │
│  │      const selector = regionsMap[key];                   │    │
│  │      // key = 'userShow', selector = '.user-show'        │    │
│  │                                                         │    │
│  │      const element = fragment.querySelector(selector);    │    │
│  │      // element = <div class="user-show">                │    │
│  │                                                         │    │
│  │      if (element) {                                     │    │
│  │        this.regions[key] = element;                     │    │
│  │      }                                                  │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 3: regions Property Populated                                │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  this.regions = {                                       │    │
│  │    userShow: <div class="user-show">,  ← Element ref   │    │
│  │    userForm: <div class="user-form">   ← Element ref   │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  // Type: { [key: string]: Element }                    │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Perbandingan: JavaScript vs TypeScript Type Safety

```
┌────────────────────────────────────────────────────────────────────┐
│         JAVASCRIPT vs TYPESCRIPT: TYPE SAFETY                      │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  JAVASCRIPT (Tanpa Type Annotations)                              │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  class View {                                           │    │
│  │    regions = {};  // ❌ No type info                    │    │
│  │                                                         │    │
│  │    mapRegions(fragment) {  // ❌ No parameter type       │    │
│  │      const regionsMap = this.regionsMap();               │    │
│  │      // ❌ Tidak jelas return type regionsMap()          │    │
│  │                                                         │    │
│  │      for (let key in regionsMap) {                      │    │
│  │        const selector = regionsMap[key];                 │    │
│  │        const element = fragment.querySelector(selector);  │    │
│  │        // ❌ Tidak tahu element bisa null               │    │
│  │                                                         │    │
│  │        this.regions[key] = element;  // ❌ Bisa error!  │    │
│  │      }                                                  │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  TYPESCRIPT (Dengan Type Annotations) ✅                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  class View {                                           │    │
│  │    // ✅ Explicit type annotation                       │    │
│  │    regions: { [key: string]: Element } = {};            │    │
│  │                                                         │    │
│  │    // ✅ Parameter dan return types                     │    │
│  │    mapRegions(fragment: DocumentFragment): void {       │    │
│  │      const regionsMap = this.regionsMap();               │    │
│  │      // ✅ Return type jelas: { [key: string]: string } │    │
│  │                                                         │    │
│  │      for (let key in regionsMap) {                      │    │
│  │        const selector = regionsMap[key];                 │    │
│  │        const element = fragment.querySelector(selector);  │    │
│  │        // ✅ TypeScript tahu querySelector return null  │    │
│  │                                                         │    │
│  │        if (element) {  // ✅ Type guard untuk null      │    │
│  │          this.regions[key] = element;  // ✅ Type safe  │    │
│  │        }                                                │    │
│  │      }                                                  │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  KEUNTUNGAN TYPESCRIPT:                                           │
│  ✅ Type safety saat assign element ke regions                    │
│  ✅ Autocomplete untuk property access                            │
│  ✅ Compile-time error checking                                   │
│  ✅ Null safety dengan type guard                                 │
│  ✅ Self-documenting code                                         │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Menambahkan regions Property ke View Class

Instruktur mulai dengan menambahkan property baru bernama `regions` ke View class:

```typescript
// File: src/views/View.ts

export abstract class View<T extends Model<K>, K> {
  constructor(
    public parent: Element,
    public model: T
  ) {
    this.bindModel();
  }

  // ==========================================
  // REGIONS PROPERTY
  // ==========================================

  /**
   * Property untuk menyimpan references ke DOM elements
   * yang akan menjadi parent untuk nested views
   * 
   * Type: Object dengan string keys dan Element values
   * - Key: Nama region (contoh: 'userShow', 'userForm')
   * - Value: DOM Element reference
   */
  regions: { [key: string]: Element } = {};

  // ... rest of implementation
}
```

**Penjelasan Detail:**

1. **Index Signature:** `{ [key: string]: Element }`
   - Ini adalah TypeScript **index signature**
   - Artinya: Object ini bisa memiliki **apa saja** sebagai property name (selama string)
   - Setiap property harus memiliki value bertipe `Element`

2. **Generic Key Definition:**
   - Instruktur mengatakan: *"I don't really know what the different keys of this object are going to be right away"*
   - Karena kita tidak tahu nama-nama region di awal (setiap child class bisa punya regions berbeda), kita gunakan index signature
   - Ini memungkinkan fleksibilitas untuk region dengan nama apa saja

3. **Inisialisasi:** `= {}`
   - Di-initialize sebagai empty object
   - Akan di-populate oleh `mapRegions()` method

**Referensi TypeScript (Context7):**
```typescript
// String index signature untuk dictionary objects
// Source: TypeScript documentation

// Index signature memungkinkan object dengan dynamic keys
const regions: { [key: string]: Element } = {};

// Menambah property dengan dynamic keys
regions['userShow'] = element1;
regions['userForm'] = element2;

// Access dengan dynamic keys
const regionName = 'userShow';
const element = regions[regionName];

// Equivalent dengan Record utility type
type Regions = Record<string, Element>;
const regions2: Regions = {};
```

---

### Step 2: Menambahkan regionsMap() Method

Selanjutnya, instruktur menambahkan method `regionsMap()` dengan default implementation:

```typescript
// File: src/views/View.ts

export abstract class View<T extends Model<K>, K> {
  regions: { [key: string]: Element } = {};

  // ... existing methods

  // ==========================================
  // REGIONS MAP METHOD
  // ==========================================

  /**
   * Default implementation untuk regionsMap
   * Child classes TIDAK WAJIB override jika tidak butuh regions
   * 
   * @returns { [key: string]: string } Object dengan region names dan selectors
   * 
   * Format:
   * {
   *   regionName: 'css-selector',
   *   anotherRegion: '.another-class'
   * }
   * 
   * Contoh:
   * {
   *   userShow: '.user-show',
   *   userForm: '.user-form'
   * }
   */
  regionsMap(): { [key: string]: string } {
    return {};
  }

  abstract template(): string;
  eventsMap(): EventsMap { return {}; }
}
```

**Penjelasan Detail:**

1. **Return Type:** `{ [key: string]: string }`
   - Mirip dengan `regions` property, tapi value-nya adalah **string** (CSS selector), bukan `Element`
   - Key: Nama region
   - Value: CSS selector untuk mencari elemen

2. **Default Implementation:** `return {}`
   - Instruktur mengatakan: *"We're going to define a default implementation"*
   - Return empty object berarti tidak ada regions secara default
   - Child classes bisa override method ini untuk define regions mereka

3. **Optional Method:**
   - Instruktur menjelaskan: *"since this is a default implementation, I'll return an empty object"*
   - Child classes TIDAK WAJIB override jika tidak butuh regions
   - Jika child class tidak override, regions akan empty

4. **Consistent Naming:**
   - Instruktur: *"We might call this regions map since events map is plural as well. Let's just call it regions map just to stay consistent"*
   - Mengikuti pattern `eventsMap()` yang sudah ada
   - Konsistensi naming memudahkan pemahaman

**Referensi TypeScript (Context7):**
```typescript
// Method dengan object return type
// Source: TypeScript documentation

interface RegionMap {
  [key: string]: string;
}

function regionsMap(): RegionMap {
  return {
    userShow: '.user-show',
    userForm: '.user-form'
  };
}

// Atau dengan inline type annotation
function regionsMap2(): { [key: string]: string } {
  return {};
}

// Type inference dengan const assertion
const myRegions = {
  userShow: '.user-show',
  userForm: '.user-form'
} as const;
```

---

### Step 3: Menambahkan mapRegions() Method

Instruktur kemudian menambahkan helper method `mapRegions()` untuk memproses regionsMap:

```typescript
// File: src/views/View.ts

export abstract class View<T extends Model<K>, K> {
  regions: { [key: string]: Element } = {};

  // ... existing methods

  // ==========================================
  // MAP REGIONS METHOD
  // ==========================================

  /**
   * Helper method untuk memproses regionsMap dan populate regions
   * 
   * Proses:
   * 1. Get regionsMap dari child class
   * 2. Loop setiap region definition
   * 3. Query element dengan selector yang diberikan
   * 4. Simpan element reference ke regions property
   * 
   * @param fragment - DocumentFragment dari template yang sudah di-parse
   */
  mapRegions(fragment: DocumentFragment): void {
    // STEP 1: Get regionsMap dari child class
    const regionsMap = this.regionsMap();
    // regionsMap = { userShow: '.user-show', userForm: '.user-form', ... }

    // STEP 2: Loop setiap key di regionsMap
    for (let key in regionsMap) {
      // Get selector untuk region ini
      const selector = regionsMap[key];
      // key = 'userShow', selector = '.user-show'

      // STEP 3: Query element dengan selector
      const element = fragment.querySelector(selector);

      // STEP 4: Simpan reference ke regions (HANYA jika element ditemukan)
      if (element) {
        this.regions[key] = element;
      }
    }
  }

  // ... rest of implementation
}
```

**Penjelasan Detail:**

1. **Parameter:** `fragment: DocumentFragment`
   - Instruktur mengatakan: *"this thing is going to take something that we'll call a fragment as a argument, and that is of type document fragment"*
   - `DocumentFragment` adalah tipe untuk template yang sudah di-parse
   - Ini adalah tempat kita mencari elemen dengan `querySelector`

2. **Return Type:** `void`
   - Instruktur: *"as a return value, we're going to not return anything"*
   - Method ini tidak return value
   - Sebaliknya, ia **mutate** `this.regions` property

3. **Iterasi dengan for...in:**
   - Instruktur: *"Then I'm going to iterate through that object and find all the different selectors inside there"*
   - Menggunakan `for (let key in regionsMap)` untuk loop setiap key
   - Untuk setiap key, kita get corresponding selector

4. **querySelector:**
   - Instruktur: *"I need to actually find that element inside of my template"*
   - Menggunakan `fragment.querySelector(selector)` untuk mencari elemen
   - Return element atau `null` jika tidak ditemukan

5. **Null Check:**
   - Instruktur menemukan error dan menjelaskan: *"This is going to be for a somewhat familiar reason. So any time we call a query selector, we might get a result. In some cases we might find an element. In other cases we won't find an element"*
   - `querySelector` bisa return `null`
   - Kita harus cek sebelum assign ke `regions`

6. **Conditional Assignment:**
   - Instruktur: *"a better way to do this would be to say that we're going to only add in an element or a key value pair of regions if we actually found something with query selector"*
   - Hanya assign ke `this.regions[key]` jika `element` tidak null
   - Ini mencegah error type mismatch

**Referensi TypeScript (Context7):**
```typescript
// querySelector return type dan null handling
// Source: TypeScript documentation

const fragment = document.createDocumentFragment();

// querySelector return Element | null
const element = fragment.querySelector('.my-class');

// Type guard untuk null check
if (element) {
  // Di sini, TypeScript tahu element tidak null
  console.log(element.tagName);
}

// Non-null assertion operator (jika yakin element ada)
const element2 = fragment.querySelector('.my-class')!;
// TypeScript percaya element2 tidak null

// Type assertion ke specific element type
const div = fragment.querySelector('.my-class') as HTMLDivElement;
div.dataset.name = 'test';
```

---

### Step 4: Memanggil mapRegions() di render()

Terakhir, instruktur memanggil `mapRegions()` di dalam `render()` method:

```typescript
// File: src/views/View.ts

export abstract class View<T extends Model<K>, K> {
  // ... properties dan methods

  /**
   * Render view ke DOM
   */
  render(): void {
    // STEP 1: Clear parent
    this.parent.innerHTML = '';

    // STEP 2: Insert template
    const templateElement = document.createElement('template');
    templateElement.innerHTML = this.template();
    const fragment = templateElement.content;

    // STEP 3: Map regions (BARU!)
    this.mapRegions(fragment);
    // Setelah ini, this.regions sudah populated dengan element references

    // STEP 4: Insert ke DOM
    this.parent.appendChild(fragment);

    // STEP 5: Bind events
    this.bindEvents();
  }

  // ... rest of implementation
}
```

**Penjelasan Detail:**

1. **Insert Template First:**
   - Kita harus insert template ke DOM dulu
   - Atau setidaknya parse template ke `DocumentFragment`
   - Baru setelah itu kita bisa query elements di dalamnya

2. **Call mapRegions:**
   - Instruktur: *"I'm going to add a call to a helper method that I'm going to call map regions. So I'm going to call this dot Map regions and I'm going to pass in a reference to the current template that we are working with"*
   - Memanggil `this.mapRegions(fragment)` dengan fragment sebagai parameter
   - Fragment berisi template yang sudah di-parse

3. **Pass Template Element:**
   - Instruktur: *"pass in a reference to the current template that we are working with. So template element. Not content"*
   - Membuat perbedaan antara `templateElement` dan `templateElement.content`
   - Kita pass fragment (content), bukan template element itu sendiri

4. **Regions Populated:**
   - Setelah `mapRegions()` selesai, `this.regions` sudah populated
   - Siap digunakan untuk nested views

**Flow Lengkap:**
```
render() dipanggil
  ↓
Clear parent (innerHTML = '')
  ↓
Parse template ke DocumentFragment
  ↓
Call mapRegions(fragment)
  ↓
  Get regionsMap dari child class
  ↓
  Loop setiap region definition
  ↓
  Query element dengan selector
  ↓
  Simpan ke this.regions[key]
  ↓
Insert fragment ke DOM
  ↓
Bind events
```

**Instruktur's Note:**
Instruktur mengatakan: *"I know this is nasty stuff. Let's just write the code and get through it"*

Dia mengakui bahwa implementasi ini agak rumit, tapi memastikan kita akan paham setelah melihatnya berjalan di browser. Dia juga berkata: *"I'm pretty confident that as soon as you see this running inside the browser, you're going to say, oh, okay, I get it, I understand what's going on"*

---

## 4. Bedah Kode & Error

### Kode Lengkap: View dengan Regions

```typescript
// File: src/views/View.ts

import { Model } from '../models/Model';

type EventsMap = { [key: string]: () => void };

/**
 * Abstract base View class dengan Regions support
 */
export abstract class View<T extends Model<K>, K> {
  constructor(
    public parent: Element,
    public model: T
  ) {
    this.bindModel();
  }

  // ==========================================
  // PROPERTIES
  // ==========================================

  /**
   * Property untuk menyimpan region element references
   * Akan di-populate oleh mapRegions()
   */
  regions: { [key: string]: Element } = {};

  // ==========================================
  // ABSTRACT METHODS
  // ==========================================

  abstract template(): string;

  // ==========================================
  // CONCRETE METHODS (Dengan Default Implementations)
  // ==========================================

  /**
   * Default implementation untuk regionsMap
   * Child classes TIDAK WAJIB override jika tidak butuh regions
   */
  regionsMap(): { [key: string]: string } {
    return {};
  }

  /**
   * Default implementation untuk eventsMap
   */
  eventsMap(): EventsMap {
    return {};
  }

  /**
   * Process regionsMap dan populate regions property
   */
  mapRegions(fragment: DocumentFragment): void {
    const regionsMap = this.regionsMap();

    for (let key in regionsMap) {
      const selector = regionsMap[key];
      const element = fragment.querySelector(selector);

      if (element) {
        this.regions[key] = element;
      }
    }
  }

  /**
   * Render view ke DOM
   */
  render(): void {
    this.parent.innerHTML = '';

    const templateElement = document.createElement('template');
    templateElement.innerHTML = this.template();
    
    this.mapRegions(templateElement.content);
    
    this.parent.appendChild(templateElement.content);
    this.bindEvents();
  }

  /**
   * Bind events ke DOM elements
   */
  bindEvents(): void {
    const eventsMap = this.eventsMap();

    for (let eventKey in eventsMap) {
      const [eventName, eventSelector] = eventKey.split(':');

      const elements = this.parent.querySelectorAll(eventSelector);

      elements.forEach(element => {
        element.addEventListener(eventName, eventsMap[eventKey]);
      });
    }
  }

  /**
   * Bind model changes ke auto-render
   */
  bindModel(): void {
    this.model.on('change', () => {
      this.render();
    });
  }
}
```

---

### Error yang Mungkin Terjadi

#### Error 1: Type 'null' is not assignable to type 'Element'

```typescript
// ❌ ERROR: querySelector bisa return null
mapRegions(fragment: DocumentFragment): void {
  const regionsMap = this.regionsMap();

  for (let key in regionsMap) {
    const selector = regionsMap[key];
    const element = fragment.querySelector(selector);

    // ❌ Error: Type 'null' is not assignable to type 'Element'
    this.regions[key] = element;
  }
}
```

**Instruktur's Explanation:**
Instruktur menjelaskan: *"So any time we call a query selector, we might get a result. In some cases we might find an element. In other cases we won't find an element. So query selector returns either element or null"*

**Solusi:**
```typescript
// ✅ SOLUSI 1: Type guard dengan if statement
mapRegions(fragment: DocumentFragment): void {
  const regionsMap = this.regionsMap();

  for (let key in regionsMap) {
    const selector = regionsMap[key];
    const element = fragment.querySelector(selector);

    // ✅ Type guard: TypeScript tahu element tidak null di sini
    if (element) {
      this.regions[key] = element;
    }
  }
}

// ✅ SOLUSI 2: Non-null assertion (jika yakin element ada)
mapRegions(fragment: DocumentFragment): void {
  const regionsMap = this.regionsMap();

  for (let key in regionsMap) {
    const selector = regionsMap[key];
    const element = fragment.querySelector(selector)!; // ← Assertion

    // ✅ TypeScript percaya element tidak null
    this.regions[key] = element;
  }
}

// ✅ SOLUSI 3: Update type regions untuk mengizinkan null
class View {
  regions: { [key: string]: Element | null } = {};

  mapRegions(fragment: DocumentFragment): void {
    const regionsMap = this.regionsMap();

    for (let key in regionsMap) {
      const selector = regionsMap[key];
      this.regions[key] = fragment.querySelector(selector);
      // ✅ OK karena regions bisa menerima null
    }
  }
}
```

Instruktur memilih solusi pertama (type guard) karena lebih aman: *"a better way to do this would be to say that we're going to only add in an element or a key value pair of regions if we actually found something with query selector"*

---

#### Error 2: Property 'regions' does not exist on type 'View'

```typescript
// ❌ ERROR: Lupa define regions property
class View {
  // regions: { [key: string]: Element } = {};  ← Lupa define!

  mapRegions(fragment: DocumentFragment): void {
    const element = fragment.querySelector('.user-show');

    // ❌ Error: Property 'regions' does not exist on type 'View'
    this.regions['userShow'] = element;
  }
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Define regions property
class View {
  regions: { [key: string]: Element } = {};  // ← Define property

  mapRegions(fragment: DocumentFragment): void {
    const element = fragment.querySelector('.user-show');

    // ✅ OK
    this.regions['userShow'] = element;
  }
}
```

---

#### Error 3: Type 'string' is not assignable to type 'Element'

```typescript
// ❌ ERROR: Salah return type di regionsMap
class View {
  regions: { [key: string]: Element } = {};

  // ❌ Error: Return type salah
  regionsMap(): { [key: string]: Element } {  // ← Salah!
    return {
      userShow: '.user-show',  // ❌ Error: string tidak assignable to Element
    };
  }
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Perbaiki return type
class View {
  regions: { [key: string]: Element } = {};

  // ✅ Return type yang benar: string (CSS selector), bukan Element
  regionsMap(): { [key: string]: string } {  // ← Benar!
    return {
      userShow: '.user-show',  // ✅ OK
    };
  }
}
```

---

#### Error 4: Element not found (Runtime Warning)

```typescript
// ❌ WARNING: Selector tidak match dengan element di template
class UserEdit extends View {
  regionsMap(): { [key: string]: string } {
    return {
      userShow: '.wrong-class-name',  // ← Salah selector!
    };
  }

  template(): string {
    return `
      <div class="user-show"></div>  ← Ada di sini, tapi selector salah!
    `;
  }
}
```

**Console Output:**
```
Warning: Region "userShow" not found with selector ".wrong-class-name"
```

**Solusi:**
```typescript
// ✅ SOLUSI: Pastikan selector match dengan element di template
class UserEdit extends View {
  regionsMap(): { [key: string]: string } {
    return {
      userShow: '.user-show',  // ← Harus sama dengan class di template
    };
  }

  template(): string {
    return `
      <div class="user-show"></div>  ← Match!
    `;
  }
}
```

---

### Testing dan Debugging

**Test 1: Regions Property Populated**
```typescript
// Setup
const user = User.buildUser({ name: 'John', age: 30 });
const userEdit = new UserEdit(root, user);
userEdit.render();

// Test: Check regions populated
console.log('Regions:', userEdit.regions);
// Expected output:
// {
//   userShow: <div class="user-show">,
//   userForm: <div class="user-form">
// }

// Test: Access specific region
const userShowElement = userEdit.regions['userShow'];
console.log('UserShow element:', userShowElement);
console.log('Class name:', userShowElement.className);  // "user-show" ✅

// Test: Verify element is actually in DOM
console.log('Is connected:', userShowElement.isConnected);  // true ✅
```

**Test 2: RegionsMap Returns Empty Object (Default)**
```typescript
// Setup: View tanpa regionsMap override
class SimpleView extends View<User, UserProps> {
  template(): string {
    return `<div>Simple View</div>`;
  }

  // Tidak override regionsMap() - pakai default
}

const simpleView = new SimpleView(root, user);
simpleView.render();

// Test: regions harus empty object
console.log('Regions:', simpleView.regions);
// Expected output: {}  ← Empty object ✅

// Test: regionsMap() harus return empty object
console.log('Regions map:', simpleView.regionsMap());
// Expected output: {}  ← Empty object ✅
```

**Test 3: Multiple Regions**
```typescript
// Setup: View dengan multiple regions
class DashboardView extends View<User, UserProps> {
  regionsMap(): { [key: string]: string } {
    return {
      header: '.dashboard-header',
      sidebar: '.dashboard-sidebar',
      content: '.dashboard-content',
      footer: '.dashboard-footer'
    };
  }

  template(): string {
    return `
      <div class="dashboard">
        <div class="dashboard-header"></div>
        <div class="dashboard-sidebar"></div>
        <div class="dashboard-content"></div>
        <div class="dashboard-footer"></div>
      </div>
    `;
  }
}

const dashboard = new DashboardView(root, user);
dashboard.render();

// Test: All regions populated
console.log('Header:', dashboard.regions['header']);
console.log('Sidebar:', dashboard.regions['sidebar']);
console.log('Content:', dashboard.regions['content']);
console.log('Footer:', dashboard.regions['footer']);

// Expected: Semua return Element reference ✅
```

**Test 4: Regions dengan ID Selector**
```typescript
// Setup: Regions dengan ID selector
class ProfileView extends View<User, UserProps> {
  regionsMap(): { [key: string]: string } {
    return {
      avatar: '#user-avatar',      // ID selector
      bio: '#user-bio',            // ID selector
      details: '.user-details'     // Class selector
    };
  }

  template(): string {
    return `
      <div class="profile">
        <img id="user-avatar" src="" />
        <div id="user-bio"></div>
        <div class="user-details"></div>
      </div>
    `;
  }
}

const profile = new ProfileView(root, user);
profile.render();

// Test: All selectors work
console.log('Avatar:', profile.regions['avatar']);  // <img id="user-avatar"> ✅
console.log('Bio:', profile.regions['bio']);        // <div id="user-bio"> ✅
console.log('Details:', profile.regions['details']); // <div class="user-details"> ✅
```

---

### Type Safety dan TypeScript Features

**1. Index Signature:**
```typescript
// Index signature memungkinkan dynamic keys
const regions: { [key: string]: Element } = {};

// Bisa add property dengan nama apa saja
regions['userShow'] = element1;
regions['userForm'] = element2;
regions['anyCustomName'] = element3;

// Type tetap aman
const element = regions['userShow'];  // Type: Element
```

**2. Type Guard untuk Null:**
```typescript
// TypeScript narrow type dengan conditional check
const element = fragment.querySelector('.my-class');

// Di sini, element bertipe Element | null
if (element) {
  // Di dalam if, TypeScript tahu element tidak null
  // Type narrowed to Element
  this.regions['key'] = element;  // ✅ OK
}
```

**3. DocumentFragment Type:**
```typescript
// DocumentFragment adalah tipe khusus untuk DOM fragments
function mapRegions(fragment: DocumentFragment): void {
  // fragment memiliki method querySelector seperti Element
  const element = fragment.querySelector('.my-class');
  // Return type: Element | null
}
```

**4. Optional Override Pattern:**
```typescript
// Base class provides default implementation
class View {
  regionsMap(): { [key: string]: string } {
    return {};  // Default
  }
}

// Child class bisa override (opsional)
class UserEdit extends View {
  regionsMap(): { [key: string]: string } {
    return {
      userShow: '.user-show'
    };
  }
}
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Regions Property:** Object dengan index signature `{ [key: string]: Element }` untuk menyimpan references ke DOM elements
2. **regionsMap() Method:** Optional method yang child classes gunakan untuk define region names dan CSS selectors
3. **mapRegions() Method:** Helper method yang otomatis mencari elemen berdasarkan selectors dan menyimpannya ke `regions` property
4. **Type Safety:** Menggunakan TypeScript type annotations untuk memastikan type safety saat bekerja dengan DOM elements dan null values
5. **Null Safety:** Menggunakan type guards untuk menangani kemungkinan null dari `querySelector`

**Konsep Kunci:**

- **Index Signature:** `{ [key: string]: Type }` untuk object dengan dynamic keys
- **DocumentFragment:** Tipe untuk template DOM yang belum di-insert ke document
- **querySelector:** Return `Element | null`, perlu null check
- **Type Guard:** Conditional statement untuk narrow type
- **Optional Method:** Default implementation yang bisa di-override

**Langkah Implementasi:**
1. ✅ Tambah `regions: { [key: string]: Element } = {}` property
2. ✅ Tambah `regionsMap(): { [key: string]: string }` dengan default return `{}`
3. ✅ Implement `mapRegions(fragment: DocumentFragment): void` method
4. ✅ Update `render()` untuk call `mapRegions()`
5. ✅ Child classes override `regionsMap()` untuk define regions

**Next Up:**
Sekarang kita punya sistem regions yang sudah otomatis di-populate. Di video berikutnya, kita akan menggunakan regions ini untuk **me-mount nested views** (UserShow dan UserForm) ke dalam regions tersebut!

Seperti yang instructor katakan: *"I'm pretty confident that as soon as you see this running inside the browser, you're going to say, oh, okay, I get it, I understand what's going on"*

---

## Referensi Tambahan (TypeScript - Context7)

### 1. Index Signatures

```typescript
// String index signature untuk dictionary objects
// Source: TypeScript documentation

const movieWatchCount: { [key: string]: number } = {};

function watchMovie(title: string) {
  movieWatchCount[title] = (movieWatchCount[title] ?? 0) + 1;
}

// Atau dengan Record utility type
type RegionMap = Record<string, string>;
const myRegions: RegionMap = {
  userShow: '.user-show',
  userForm: '.user-form'
};
```

### 2. querySelector Return Type

```typescript
// querySelector return element atau null
// Source: TypeScript DOM types

const element = document.querySelector('.my-class');
// Type: Element | null

if (element) {
  // Type narrowed to Element
  console.log(element.tagName);
}

// Non-null assertion
const element2 = document.querySelector('.my-class')!;
// Type: Element (tanpa null)
```

### 3. DocumentFragment Type

```typescript
// DocumentFragment adalah lightweight DOM container
// Source: TypeScript DOM types

const fragment = document.createDocumentFragment();
const element = fragment.querySelector('.my-class');
// Return type: Element | null (sama seperti querySelector pada Element)
```

### 4. Type Guard Pattern

```typescript
// Type guard untuk null checking
// Source: TypeScript handbook

function processElement(element: Element | null) {
  // Type guard
  if (element !== null) {
    // Di sini TypeScript tahu element tidak null
    console.log(element.tagName);
  }
}

// Atau dengan truthy check
function processElement2(element: Element | null) {
  if (element) {
    // Type narrowed
    console.log(element.textContent);
  }
}
```

### 5. Optional Method Override Pattern

```typescript
// Base class dengan default implementation
abstract class Base {
  // Default implementation
  configure(): void {
    console.log('Default configuration');
  }
}

// Child class bisa override (opsional)
class Derived extends Base {
  // Override dengan custom implementation
  configure(): void {
    console.log('Custom configuration');
  }
}

// Atau tidak override, pakai default
class Derived2 extends Base {
  // Tidak override configure()
  // Akan pakai default dari Base
}
```
