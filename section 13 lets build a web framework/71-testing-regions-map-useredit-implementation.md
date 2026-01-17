# Testing Regions Map - Implementasi UserEdit dan Verifikasi DOM References

## 1. Inti Pembahasan (TL;DR)

Dalam video ini, kita **menguji implementasi regions** yang sudah dibuat di video sebelumnya dengan mengimplementasikannya di class `UserEdit`. Tujuan utamanya adalah memverifikasi bahwa sistem regions berfungsi dengan benar: saat kita render `UserEdit`, method `mapRegions()` akan otomatis mencari elemen-elemen DOM berdasarkan selectors yang didefinisikan di `regionsMap()` dan menyimpan references ke elemen-elemen tersebut di property `regions`.

Hasil yang diharapkan: Setelah render, property `this.regions` akan berisi object dengan keys `'userShow'` dan `'userForm'`, di mana masing-masing value adalah reference ke actual DOM elements (div elements) yang ada di dalam template.

---

## 2. Visualisasi Konsep (Override & Testing)

### Override Pattern: regionsMap() di Child Class

```
┌────────────────────────────────────────────────────────────────────┐
│              METHOD OVERRIDE PATTERN: regionsMap()                  │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  BASE CLASS (View.ts)                                             │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  export abstract class View<T, K> {                    │    │
│  │                                                         │    │
│  │    // ✅ DEFAULT IMPLEMENTATION                          │    │
│  │    regionsMap(): { [key: string]: string } {             │    │
│  │      return {};  // ← Default: no regions               │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  CHILD CLASS (UserEdit.ts) - OVERRIDE                             │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  export class UserEdit extends View<User, UserProps> {  │    │
│  │                                                         │    │
│  │    // ✅ OVERRIDE: Custom regions                       │    │
│  │    regionsMap(): { [key: string]: string } {             │    │
│  │      return {                                            │    │
│  │        userShow: '.user-show',  ← Region name + selector│    │
│  │        userForm: '.user-form'   ← Region name + selector│    │
│  │      };                                                  │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  POLYMORPHISM: Saat render() dipanggil                             │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  const userEdit = new UserEdit(root, user);              │    │
│  │  userEdit.render();                                      │    │
│  │                                                         │    │
│  │  // Di dalam render():                                  │    │
│  │  mapRegions(fragment);                                  │    │
│  │                                                         │    │
│  │  // mapRegions() akan call:                             │    │
│  │  const regionMap = this.regionsMap();  ← POLYMORPHISM!  │    │
│  │  // Karena userEdit adalah UserEdit, ini akan call      │    │
│  │  // UserEdit.regionsMap(), BUKAN View.regionsMap()      │    │
│  │                                                         │    │
│  │  // regionMap = {                                       │    │
│  │  //   userShow: '.user-show',                           │    │
│  │  //   userForm: '.user-form'                            │    │
│  │  // }                                                  │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Alur Lengkap: Dari Template ke Regions Property

```
┌────────────────────────────────────────────────────────────────────┐
│         COMPLETE FLOW: USEREDIT → REGIONS → DOM REFERENCES         │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  STEP 1: DEFINE USEREDIT CLASS                                     │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  class UserEdit extends View<User, UserProps> {         │    │
│  │                                                         │    │
│  │    // Override regionsMap                               │    │
│  │    regionsMap(): { [key: string]: string } {             │    │
│  │      return {                                            │    │
│  │        userShow: '.user-show',                          │    │
│  │        userForm: '.user-form'                           │    │
│  │      };                                                  │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │    // Template HTML                                     │    │
│  │    template(): string {                                 │    │
│  │      return `                                            │    │
│  │        <div class="user-edit">                           │    │
│  │          <div class="user-show"></div>  ← Target 1       │    │
│  │          <div class="user-form"></div>  ← Target 2       │    │
│  │        </div>                                             │    │
│  │      `;                                                   │    │
│  │    }                                                      │    │
│  │  }                                                       │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 2: CREATE INSTANCE & RENDER                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  const user = User.buildUser({ name: 'John', age: 30 });  │    │
│  │  const userEdit = new UserEdit(root, user);               │    │
│  │  userEdit.render();  // ← Trigger seluruh proses          │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 3: RENDER() METHOD EXECUTION                                │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  render(): void {                                        │    │
│  │    // 1. Clear parent                                    │    │
│  │    this.parent.innerHTML = '';                            │    │
│  │                                                         │    │
│  │    // 2. Parse template                                  │    │
│  │    const templateElement = document.createElement('template');│    │
│  │    templateElement.innerHTML = this.template();            │    │
│  │    const fragment = templateElement.content;               │    │
│  │                                                         │    │
│  │    // 3. MAP REGIONS (KEY STEP!)                         │    │
│  │    this.mapRegions(fragment);                             │    │
│  │    // ↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓           │    │
│  │    // mapRegions akan:                                     │    │
│  │    // - Get regionsMap dari UserEdit                     │    │
│  │    // - Loop setiap key-selector pair                    │    │
│  │    // - Query element dengan selector                    │    │
│  │    // - Simpan ke this.regions[key] = element             │    │
│  │                                                         │    │
│  │    // 4. Insert ke DOM                                   │    │
│  │    this.parent.appendChild(fragment);                    │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 4: mapRegions() INTERNAL EXECUTION                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  mapRegions(fragment: DocumentFragment): void {          │    │
│  │    const regionMap = this.regionsMap();                  │    │
│  │    // regionMap = {                                      │    │
│  │    //   userShow: '.user-show',                          │    │
│  │    //   userForm: '.user-form'                           │    │
│  │    // }                                                  │    │
│  │                                                         │    │
│  │    for (let key in regionMap) {                          │    │
│  │      const selector = regionMap[key];                    │    │
│  │      const element = fragment.querySelector(selector);    │    │
│  │                                                         │    │
│  │      if (element) {                                      │    │
│  │        this.regions[key] = element;                     │    │
│  │      }                                                  │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 5: REGIONS PROPERTY POPULATED ✅                            │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  userEdit.regions = {                                   │    │
│  │    userShow: <div class="user-show">,  ← Reference!     │    │
│  │    userForm: <div class="user-form">   ← Reference!     │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  // Verify dengan console.log                            │    │
│  │  console.log(userEdit.regions);                         │    │
│  │  // Output di browser console:                           │    │
│  │  // {                                                    │    │
│  │  //   userShow: div.user-show,                           │    │
│  │  //   userForm: div.user-form                            │    │
│  │  // }                                                  │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 6: VERIFIKASI DI BROWSER CONSOLE                            │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  console.log(userEdit);                                  │    │
│  │                                                         │    │
│  │  // Browser akan tampilkan:                              │    │
│  │  UserEdit {                                              │    │
│  │    parent: div#root,                                     │    │
│  │    model: User { ... },                                  │    │
│  │    regions: {                                            │    │
│  │      userShow: div.user-show,      ← DOM Element!       │    │
│  │      userForm: div.user-form       ← DOM Element!       │    │
│  │    }                                                     │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  // Mouse over element untuk inspect di DevTools        │    │
│  │  // Browser akan highlight elemen di page!              │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Perbandingan: Default vs Override regionsMap()

```
┌────────────────────────────────────────────────────────────────────┐
│          DEFAULT vs OVERRIDE: regionsMap() Method                  │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  DEFAULT IMPLEMENTATION (View Base Class)                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  class SimpleView extends View {                        │    │
│  │    // TIDAK override regionsMap()                        │    │
│  │    // Akan pakai default dari View                       │    │
│  │                                                         │    │
│  │    template(): string {                                 │    │
│  │      return '<div>Simple</div>';                         │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  const simpleView = new SimpleView(root, user);          │    │
│  │  simpleView.render();                                   │    │
│  │                                                         │    │
│  │  console.log(simpleView.regions);                       │    │
│  │  // Output: {}  ← Empty object, no regions              │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  OVERRIDE IMPLEMENTATION (UserEdit Class) ✅                      │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  class UserEdit extends View {                          │    │
│  │    // ✅ OVERRIDE regionsMap()                           │    │
│  │    regionsMap(): { [key: string]: string } {             │    │
│  │      return {                                            │    │
│  │        userShow: '.user-show',                           │    │
│  │        userForm: '.user-form'                            │    │
│  │      };                                                  │    │
│  │    }                                                    │    │
│  │                                                         │    │
│  │    template(): string {                                 │    │
│  │      return `                                            │    │
│  │        <div class="user-edit">                           │    │
│  │          <div class="user-show"></div>                  │    │
│  │          <div class="user-form"></div>                  │    │
│  │        </div>                                             │    │
│  │      `;                                                   │    │
│  │    }                                                      │    │
│  │  }                                                       │    │
│  │                                                         │    │
│  │  const userEdit = new UserEdit(root, user);              │    │
│  │  userEdit.render();                                     │    │
│  │                                                         │    │
│  │  console.log(userEdit.regions);                         │    │
│  │  // Output: {                                            │    │
│  │  //   userShow: div.user-show,                           │    │
│  │  //   userForm: div.user-form                            │    │
│  │  // }  ← Populated dengan DOM element references!       │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  PERBEDAAN:                                                        │
│  ❌ Default: regions = {} (empty)                                 │
│  ✅ Override: regions = { userShow: element, userForm: element }  │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Override regionsMap() di UserEdit Class

Instruktur mulai dengan membuka file `UserEdit.ts` dan mengoverride method `regionsMap()`:

```typescript
// File: src/views/UserEdit.ts

import { View } from './View';
import { User, UserProps } from '../models/User';

/**
 * UserEdit View - Container untuk UserShow dan UserForm
 */
export class UserEdit extends View<User, UserProps> {
  // ==========================================
  // REGIONS MAP OVERRIDE
  // ==========================================

  /**
   * Override regionsMap() untuk define regions
   * 
   * Instruktur: "Inside of user edit, I want to nest user form and user show.
   * And I want to nest them inside of that div and that div right there."
   * 
   * @returns { [key: string]: string } Object dengan region names dan selectors
   */
  regionsMap(): { [key: string]: string } {
    return {
      // Instruktur: "I'll give it a key of user show and that's going to have 
      // a selector for that div right there. So I'll write in a selector of dot user show."
      userShow: '.user-show',
      
      // Instruktur: "And then I'll do another one for user form and I'll provide 
      // a selector for that element right there. So that would be dot user form."
      userForm: '.user-form'
    };
  }

  // ==========================================
  // TEMPLATE
  // ==========================================

  /**
   * Template HTML dengan container divs untuk nested views
   * 
   * Instruktur: "Remember inside of user edit, I want to nest user form and user show.
   * And I want to nest them inside of that div and that div right there."
   */
  template(): string {
    return `
      <div class="user-edit">
        <!-- Container untuk UserShow view -->
        <div class="user-show"></div>
        
        <!-- Container untuk UserForm view -->
        <div class="user-form"></div>
      </div>
    `;
  }
}
```

**Penjelasan Detail:**

1. **Override Pattern:**
   - Instruktur: *"The method that we added over here of regions map... if we want to we can override it inside of the child class"*
   - Ini mengikuti pattern yang sama dengan `eventsMap()` yang sudah ada
   - Child class bisa override method untuk customize behavior

2. **Return Type:**
   - Instruktur: *"It'll be the exact same thing. So it's going to be an object with some unknown keys that are going to point to strings"*
   - Return type sama persis dengan base class: `{ [key: string]: string }`
   - Key: nama region (string)
   - Value: CSS selector (string)

3. **Region Definitions:**
   - `userShow: '.user-show'` → Region bernama 'userShow' akan mencari elemen dengan class 'user-show'
   - `userForm: '.user-form'` → Region bernama 'userForm' akan mencari elemen dengan class 'user-form'

4. **Template Structure:**
   - Template menyediakan dua div elements dengan classes yang sesuai
   - Div ini akan menjadi "containers" atau "parents" untuk nested views nanti

**Referensi TypeScript (Context7):**
```typescript
// Method override di TypeScript
// Source: TypeScript documentation

class Base {
  // Method dengan default implementation
  regionsMap(): { [key: string]: string } {
    return {};
  }
}

class Derived extends Base {
  // Override dengan custom implementation
  regionsMap(): { [key: string]: string } {
    return {
      region1: '.selector1',
      region2: '.selector2'
    };
  }
}

// Polimorfisme: method yang dipanggil tergantung instance type
const instance: Base = new Derived();
console.log(instance.regionsMap()); // Derived.regionsMap() dipanggil
```

---

### Step 2: Memahami Alur Eksekusi

Instruktur menjelaskan apa yang akan terjadi saat kita render UserEdit:

```typescript
// File: src/views/View.ts (Base class)

export abstract class View<T extends Model<K>, K> {
  regions: { [key: string]: Element } = {};

  /**
   * Render view ke DOM
   * 
   * Instruktur: "So now as soon as we render user edit to the DOM, the render method 
   * that we just put together is going to call map regions."
   */
  render(): void {
    // Clear parent
    this.parent.innerHTML = '';

    // Parse template
    const templateElement = document.createElement('template');
    templateElement.innerHTML = this.template();
    
    /**
     * KEY STEP: Map regions
     * 
     * Instruktur: "Map regions is going to run it's going to look up the regions map 
     * that we just defined inside of user edit"
     */
    this.mapRegions(templateElement.content);
    
    /**
     * Polimorfisme: this.regionsMap() akan call UserEdit.regionsMap()
     * karena this adalah instance dari UserEdit
     * 
     * Instruktur: "it's going to loop through both those key value properties and 
     * attempt to find some element in the DOM that matches both those selectors"
     */
    
    // Insert ke DOM
    this.parent.appendChild(templateElement.content);
    this.bindEvents();
  }

  /**
   * Map regions dari regionsMap ke regions property
   * 
   * Instruktur: "Once it finds those elements, it's going to add all of them to 
   * this regions property, this regions object."
   */
  mapRegions(fragment: DocumentFragment): void {
    const regionsMap = this.regionsMap();
    // regionsMap = { userShow: '.user-show', userForm: '.user-form' }

    for (let key in regionsMap) {
      const selector = regionsMap[key];
      const element = fragment.querySelector(selector);

      if (element) {
        this.regions[key] = element;
      }
    }
  }
}
```

**Penjelasan Detail:**

1. **Trigger:**
   - Saat kita call `userEdit.render()`, seluruh proses dimulai

2. **Polimorfisme:**
   - Instruktur: *"look up the regions map that we just defined inside of user edit"*
   - `this.regionsMap()` akan call method yang di-override di `UserEdit`
   - Bukan default implementation dari `View`

3. **Loop dan Query:**
   - Instruktur: *"loop through both those key value properties and attempt to find some element in the DOM that matches both those selectors"*
   - Loop setiap key-value pair di regionsMap
   - Untuk setiap selector, query element di DOM

4. **Populate regions:**
   - Instruktur: *"Once it finds those elements, it's going to add all of them to this regions property"*
   - Jika element ditemukan, simpan ke `this.regions[key]`

5. **Result:**
   - `this.regions` sekarang berisi references ke actual DOM elements

**Flow Diagram:**
```
userEdit.render() dipanggil
  ↓
Parse template ke DocumentFragment
  ↓
Call mapRegions(fragment)
  ↓
  Get regionsMap dari UserEdit (override)
  ↓
  regionsMap = { userShow: '.user-show', userForm: '.user-form' }
  ↓
  Loop iteration 1: key='userShow', selector='.user-show'
    ↓
    Query element: fragment.querySelector('.user-show')
    ↓
    Element ditemukan: <div class="user-show">
    ↓
    Simpan: this.regions['userShow'] = element
  ↓
  Loop iteration 2: key='userForm', selector='.user-form'
    ↓
    Query element: fragment.querySelector('.user-form')
    ↓
    Element ditemukan: <div class="user-form">
    ↓
    Simpan: this.regions['userForm'] = element
  ↓
End of mapRegions()
  ↓
Insert fragment ke DOM
  ↓
Bind events
  ↓
Render complete!
```

---

### Step 3: Testing dengan Console.log

Instruktur kemudian menguji implementasi dengan console.log:

```typescript
// File: src/index.ts

import { User } from './models/User';
import { UserEdit } from './views/UserEdit';

/**
 * Setup User instance
 */
const user = User.buildUser({
  name: 'John Doe',
  age: 30
});

/**
 * Create UserEdit instance
 * 
 * Instruktur: "And I'll get that from the import name and the file.
 * And then when we actually create an instance down here, I'm going to 
 * make an instance of user edit."
 */
const userEdit = new UserEdit(document.querySelector('#root')!, user);

/**
 * Render ke DOM
 * 
 * Instruktur: "And then after we rendered that thing to the DOM, 
 * I'll then do a console.log."
 */
userEdit.render();

/**
 * Verify regions property
 * 
 * Instruktur: "Remember, the goal right now is just to make sure that 
 * we've got a regions property that is an object with references to 
 * DOM elements inside of it."
 */
console.log('UserEdit instance:', userEdit);
console.log('Regions property:', userEdit.regions);
```

**Penjelasan Detail:**

1. **Import UserEdit:**
   - Instruktur: *"I'll get that from the import name and the file"*
   - Mengganti import dari UserForm ke UserEdit

2. **Create Instance:**
   - Membuat instance dari UserEdit dengan root element dan user model

3. **Render:**
   - Memanggil `render()` untuk trigger seluruh proses

4. **Console.log:**
   - Instruktur: *"the goal right now is just to make sure that we've got a regions property"*
   - Verify bahwa `regions` property berisi references ke DOM elements

---

### Step 4: Verifikasi di Browser Console

Instruktur membuka browser console dan melihat hasilnya:

```typescript
// Browser Console Output

// Output 1: Console log seluruh instance
UserEdit {
  parent: div#root,
  model: User { data: { name: 'John Doe', age: 30 } },
  regions: {
    userShow: div.user-show,      // ← DOM Element reference!
    userForm: div.user-form       // ← DOM Element reference!
  }
}

// Output 2: Console log hanya regions property
{
  userShow: div.user-show,
  userForm: div.user-form
}
```

**Instruktur's Observation:**
Instruktur berkata: *"So here's user edit. It has a regions property. Has a key of user form that is a reference to an element inside the DOM. As a matter of fact, I can mouse over it and see that it's a essentially div with no height right now. And the same thing for users show as well or user show."*

**Penjelasan Detail:**

1. **UserEdit Instance:**
   - Console menampilkan seluruh object instance
   - Termasuk `parent`, `model`, dan `regions` properties

2. **Regions Property:**
   - Berisi object dengan dua keys: `userShow` dan `userForm`
   - Setiap value adalah reference ke actual DOM element

3. **DOM Element References:**
   - `div.user-show` → Reference ke `<div class="user-show">`
   - `div.user-form` → Reference ke `<div class="user-form">`

4. **Mouse Over Highlight:**
   - Instruktur: *"I can mouse over it and see that it's a essentially div with no height"*
   - Saat mouse over element reference di console, browser highlight elemen di page
   - Ini memudahkan debugging dan verification

5. **Div dengan No Height:**
   - Instruktur: *"essentially div with no height right now"*
   - Div elements masih kosong (belum ada content)
   - Height = 0 karena tidak ada content atau padding
   - Ini normal karena kita belum me-mount nested views

---

### Step 5: Persiapan untuk Langkah Selanjutnya

Instruktur menutup dengan menjelaskan langkah selanjutnya:

```typescript
// Next Steps (akan diimplementasikan di video berikutnya)

/**
 * Setelah regions populated, langkah selanjutnya adalah:
 * 
 * Instruktur: "So now the last thing we have to do is somehow put together 
 * a system that's going to create an instance of user form, an instance of 
 * user show and pass both those things in as parent elements."
 */

// Pseudocode untuk langkah selanjutnya:
class UserEdit extends View<User, UserProps> {
  regionsMap(): { [key: string]: string } {
    return {
      userShow: '.user-show',
      userForm: '.user-form'
    };
  }

  template(): string {
    return `
      <div class="user-edit">
        <div class="user-show"></div>
        <div class="user-form"></div>
      </div>
    `;
  }

  // Akan ditambahkan di video berikutnya:
  // renderNestedViews(): void {
  //   // Create UserShow instance dengan regions['userShow'] sebagai parent
  //   const userShow = new UserShow(this.regions['userShow'], this.model);
  //   userShow.render();
  //   
  //   // Create UserForm instance dengan regions['userForm'] sebagai parent
  //   const userForm = new UserForm(this.regions['userForm'], this.model);
  //   userForm.render();
  // }
}
```

**Instruktur's Preview:**
Instruktur berkata: *"So we've now got references to these two elements. So now the last thing we have to do is somehow put together a system that's going to create an instance of user form, an instance of user show and pass both those things in as parent elements. And that's it, believe it or not."*

**Penjelasan Detail:**

1. **Step 1 Selesai:** ✅
   - Regions sudah populated dengan DOM element references
   - Terverifikasi di browser console

2. **Step 2 Selanjutnya:**
   - Buat instance dari `UserShow` dengan `this.regions['userShow']` sebagai parent
   - Buat instance dari `UserForm` dengan `this.regions['userForm']` sebagai parent
   - Render kedua views tersebut ke regions

3. **Result Akhir:**
   - UserShow akan me-render content ke dalam `<div class="user-show">`
   - UserForm akan me-render form ke dalam `<div class="user-form">`
   - Kita akan punya fully nested view structure!

---

## 4. Bedah Kode & Error

### Kode Lengkap: UserEdit dengan regionsMap Override

```typescript
// File: src/views/UserEdit.ts

import { View } from './View';
import { User, UserProps } from '../models/User';

/**
 * UserEdit View - Container View untuk UserShow dan UserForm
 * 
 * Instruktur: "Remember inside of user edit, I want to nest user form and user show.
 * And I want to nest them inside of that div and that div right there."
 */
export class UserEdit extends View<User, UserProps> {
  // ==========================================
  // REGIONS MAP OVERRIDE
  // ==========================================

  /**
   * Override regionsMap() untuk define regions untuk nested views
   * 
   * Instruktur: "So here's the process we would normally go through inside of 
   * user edit I would add in a method to override. The method that we added 
   * over here of regions map."
   * 
   * Pattern sama dengan eventsMap():
   * - Base class provide default implementation
   * - Child class bisa override untuk customize
   * 
   * @returns { [key: string]: string } Object dengan region names dan CSS selectors
   */
  regionsMap(): { [key: string]: string } {
    return {
      /**
       * Region 'userShow'
       * 
       * Instruktur: "I'll give it a key of user show and that's going to have 
       * a selector for that div right there. So I'll write in a selector of 
       * dot user show."
       * 
       * Key: 'userShow' - nama region untuk reference
       * Value: '.user-show' - CSS selector untuk cari element di template
       */
      userShow: '.user-show',
      
      /**
       * Region 'userForm'
       * 
       * Instruktur: "And then I'll do another one for user form and I'll provide 
       * a selector for that element right there. So that would be dot user form."
       * 
       * Key: 'userForm' - nama region untuk reference
       * Value: '.user-form' - CSS selector untuk cari element di template
       */
      userForm: '.user-form'
    };
  }

  // ==========================================
  // TEMPLATE
  // ==========================================

  /**
   * Template HTML untuk UserEdit
   * 
   * Instruktur: "Remember inside of user edit, I want to nest user form and user show.
   * And I want to nest them inside of that div and that div right there."
   * 
   * Template menyediakan container divs untuk nested views:
   * - div.user-show: Container untuk UserShow view
   * - div.user-form: Container untuk UserForm view
   */
  template(): string {
    return `
      <div class="user-edit">
        <!-- 
          Container untuk UserShow View 
          Class: user-show (matches selector di regionsMap)
          Purpose: Parent element untuk UserShow nested view
        -->
        <div class="user-show"></div>
        
        <!-- 
          Container untuk UserForm View 
          Class: user-form (matches selector di regionsMap)
          Purpose: Parent element untuk UserForm nested view
        -->
        <div class="user-form"></div>
      </div>
    `;
  }
}
```

---

### Kode Testing: index.ts

```typescript
// File: src/index.ts

import { User } from './models/User';
import { UserEdit } from './views/UserEdit';

/**
 * Setup DOM Element
 */
const root = document.querySelector('#root')!;

/**
 * Build User instance dengan data awal
 */
const user = User.buildUser({
  name: 'John Doe',
  age: 30
});

/**
 * Create UserEdit instance
 * 
 * Instruktur: "And then when we actually create an instance down here, 
 * I'm going to make an instance of user edit. I'm going to update the 
 * instance variable name just for fun."
 */
const userEdit = new UserEdit(root, user);

/**
 * Render UserEdit ke DOM
 * 
 * Ini akan trigger:
 * 1. Clear parent element
 * 2. Parse template ke DocumentFragment
 * 3. Call mapRegions() - KEY STEP!
 * 4. Insert fragment ke DOM
 * 5. Bind events
 */
userEdit.render();

/**
 * Verify regions property
 * 
 * Instruktur: "And then after we rendered that thing to the DOM, I'll then 
 * do a console.log. Remember, the goal right now is just to make sure that 
 * we've got a regions property that is an object with references to DOM 
 * elements inside of it."
 */

// Log seluruh instance
console.log('=== UserEdit Instance ===');
console.log(userEdit);

// Log hanya regions property
console.log('=== Regions Property ===');
console.log(userEdit.regions);

// Log individual regions
console.log('=== Individual Regions ===');
console.log('UserShow region:', userEdit.regions['userShow']);
console.log('UserForm region:', userEdit.regions['userForm']);

// Verify elements are actually in DOM
console.log('=== DOM Verification ===');
console.log('UserShow is connected:', userEdit.regions['userShow']?.isConnected);
console.log('UserForm is connected:', userEdit.regions['userForm']?.isConnected);

// Verify element classes
console.log('=== Element Classes ===');
console.log('UserShow class:', userEdit.regions['userShow']?.className);
console.log('UserForm class:', userEdit.regions['userForm']?.className);
```

---

### Error yang Mungkin Terjadi

#### Error 1: Region Elements Not Found

```typescript
// ❌ ERROR: Selector tidak match dengan element di template
class UserEdit extends View<User, UserProps> {
  regionsMap(): { [key: string]: string } {
    return {
      userShow: '.user-show',  // ← Benar
      userForm: '.wrong-class' // ← Salah! Tidak ada di template
    };
  }

  template(): string {
    return `
      <div class="user-edit">
        <div class="user-show"></div>
        <div class="user-form"></div>  ← Ada di sini, tapi selector salah!
      </div>
    `;
  }
}

// Result:
console.log(userEdit.regions);
// Output:
// {
//   userShow: div.user-show,    ← Found
//   userForm: undefined         ← NOT FOUND!
// }
```

**Solusi:**
```typescript
// ✅ SOLUSI: Pastikan selector match dengan class di template
class UserEdit extends View<User, UserProps> {
  regionsMap(): { [key: string]: string } {
    return {
      userShow: '.user-show',  // ← Match!
      userForm: '.user-form'   // ← Match!
    };
  }
}
```

---

#### Error 2: Template Elements Have Different Classes

```typescript
// ❌ ERROR: Element di template punya class berbeda
class UserEdit extends View<User, UserProps> {
  regionsMap(): { [key: string]: string } {
    return {
      userShow: '.user-show',
      userForm: '.user-form'
    };
  }

  template(): string {
    return `
      <div class="user-edit">
        <div class="show-user"></div>  ← Salah class name!
        <div class="form-user"></div>  ← Salah class name!
      </div>
    `;
  }
}
```

**Solusi:**
```typescript
// ✅ SOLUSI 1: Update regionsMap untuk match template
class UserEdit extends View<User, UserProps> {
  regionsMap(): { [key: string]: string } {
    return {
      userShow: '.show-user',  // ← Match dengan template
      userForm: '.form-user'   // ← Match dengan template
    };
  }
}

// ✅ SOLUSI 2: Update template untuk match regionsMap
class UserEdit extends View<User, UserProps> {
  regionsMap(): { [key: string]: string } {
    return {
      userShow: '.user-show',
      userForm: '.user-form'
    };
  }

  template(): string {
    return `
      <div class="user-edit">
        <div class="user-show"></div>  ← Match dengan regionsMap
        <div class="user-form"></div>  ← Match dengan regionsMap
      </div>
    `;
  }
}
```

---

#### Error 3: Forgetting to Call render()

```typescript
// ❌ ERROR: Lupa call render()
const userEdit = new UserEdit(root, user);

// Lupa call render()!
// userEdit.render();  ← Tidak dipanggil

console.log(userEdit.regions);
// Output: {}  ← Empty! Regions belum populated!
```

**Solusi:**
```typescript
// ✅ SOLUSI: Pastikan call render() sebelum akses regions
const userEdit = new UserEdit(root, user);
userEdit.render();  // ← Wajib dipanggil!

console.log(userEdit.regions);
// Output: { userShow: div.user-show, userForm: div.user-form }  ← Populated!
```

---

#### Error 4: Accessing Regions Before render()

```typescript
// ❌ ERROR: Akses regions sebelum render()
const userEdit = new UserEdit(root, user);

// Akses regions sebelum render()
console.log(userEdit.regions['userShow']);  // ← undefined!

userEdit.render();
```

**Solusi:**
```typescript
// ✅ SOLUSI: Akses regions SETELAH render()
const userEdit = new UserEdit(root, user);

userEdit.render();  // ← Render dulu!

// Sekarang aman untuk akses regions
console.log(userEdit.regions['userShow']);  // ← div.user-show
```

---

### Testing Scenarios

**Test 1: Regions Property Populated After render()**
```typescript
// Setup
const user = User.buildUser({ name: 'John', age: 30 });
const userEdit = new UserEdit(root, user);

// Test: Regions kosong sebelum render
console.log('Before render:', userEdit.regions);
// Expected: {}  ← Empty object

// Render
userEdit.render();

// Test: Regions populated setelah render
console.log('After render:', userEdit.regions);
// Expected: { userShow: div.user-show, userForm: div.user-form }

// Test: Individual regions
console.log('UserShow:', userEdit.regions['userShow']);
// Expected: <div class="user-show">

console.log('UserForm:', userEdit.regions['userForm']);
// Expected: <div class="user-form">
```

**Test 2: Regions Are Actual DOM Elements**
```typescript
const userEdit = new UserEdit(root, user);
userEdit.render();

// Test: Regions adalah actual DOM elements
const userShowRegion = userEdit.regions['userShow'];
const userFormRegion = userEdit.regions['userForm'];

// Test: Element type
console.log('UserShow is Element:', userShowRegion instanceof Element);
// Expected: true ✅

console.log('UserForm is Element:', userFormRegion instanceof Element);
// Expected: true ✅

// Test: Element is connected to DOM
console.log('UserShow isConnected:', userShowRegion.isConnected);
// Expected: true ✅

console.log('UserForm isConnected:', userFormRegion.isConnected);
// Expected: true ✅

// Test: Element has correct class
console.log('UserShow class:', userShowRegion.className);
// Expected: "user-show" ✅

console.log('UserForm class:', userFormRegion.className);
// Expected: "user-form" ✅
```

**Test 3: Regions Persist Across Re-renders**
```typescript
const userEdit = new UserEdit(root, user);

// First render
userEdit.render();
const userShow1 = userEdit.regions['userShow'];
console.log('First render:', userShow1);

// Trigger re-render (model change)
user.set({ name: 'Jane' });
// render() akan dipanggil otomatis karena model change event

const userShow2 = userEdit.regions['userShow'];
console.log('Second render:', userShow2);

// Note: Regions adalah references ke elemen BARU setelah re-render
// karena DOM di-rebuild setiap render()
console.log('Same element?', userShow1 === userShow2);
// Expected: false  ← Berbeda! Element baru setelah re-render
```

**Test 4: Regions Work with Multiple Instances**
```typescript
// Create dua instances
const user1 = User.buildUser({ name: 'John', age: 30 });
const user2 = User.buildUser({ name: 'Jane', age: 25 });

const userEdit1 = new UserEdit(root, user1);
const userEdit2 = new UserEdit(root2, user2);

// Render keduanya
userEdit1.render();
userEdit2.render();

// Test: Regions tidak overlap
console.log('UserEdit1 regions:', userEdit1.regions);
console.log('UserEdit2 regions:', userEdit2.regions);

// Test: Regions adalah elements berbeda
console.log('Same userShow?', userEdit1.regions['userShow'] === userEdit2.regions['userShow']);
// Expected: false  ← Berbeda! Elements terpisah
```

---

### Browser Console Verification

**Console Output yang Diharapkan:**

```javascript
// Browser Console
▼ UserEdit {parent: div#root, model: User, regions: {...}}
  ▼ parent: div#root
  ▼ model: User {data: {...}}
  ▼ regions: Object {userShow: div.user-show, userForm: div.user-form}
    ▼ userShow: div.user-show
      className: "user-show"
      id: ""
      innerHTML: ""
      isConnected: true
      ▼ __proto__: HTMLDivElement.prototype
    ▼ userForm: div.user-form
      className: "user-form"
      id: ""
      innerHTML: ""
      isConnected: true
      ▼ __proto__: HTMLDivElement.prototype
    ▼ __proto__: Object
  ▼ __proto__: View
```

**Mouse Over Highlight:**
Saat mouse over element reference di console:
```
▼ userShow: div.user-show  ← Mouse over ini
```
Browser akan highlight elemen `<div class="user-show">` di page!

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Method Override:** Mengoverride `regionsMap()` di child class untuk define custom regions
2. **Polimorfisme:** `this.regionsMap()` akan call method yang di-override, bukan default implementation
3. **CSS Selectors:** Menggunakan CSS selectors (`.class-name`) untuk mencari elements di template
4. **DOM Element References:** `regions` property menyimpan references ke actual DOM elements
5. **Verification:** Menggunakan `console.log()` untuk verify regions populated dengan benar

**Konsep Kunci:**

- **Override Pattern:** Child classes override method untuk customize behavior
- **Index Signature:** `{ [key: string]: string }` untuk flexible object keys
- **querySelector:** Mencari elements di DOM dengan CSS selectors
- **Element References:** Menyimpan references untuk digunakan nanti (nested views)
- **Console Debugging:** Menggunakan browser console untuk verify implementation

**Hasil yang Dicapai:**

✅ `UserEdit.regionsMap()` di-override dengan dua regions
✅ `mapRegions()` otomatis mencari elements berdasarkan selectors
✅ `UserEdit.regions` property populated dengan DOM element references
✅ Diverifikasi di browser console bahwa regions berisi actual elements

**Langkah Implementasi:**
1. ✅ Override `regionsMap()` di `UserEdit` class
2. ✅ Define selectors untuk `userShow` dan `userForm` regions
3. ✅ Render `UserEdit` untuk trigger `mapRegions()`
4. ✅ Verify dengan `console.log()` bahwa regions populated
5. ✅ Confirm di browser console bahwa elements adalah actual DOM elements

**Next Up:**
Sekarang kita punya sistem regions yang bekerja dengan baik! Langkah selanjutnya adalah **menggunakan regions ini untuk me-mount nested views** (UserShow dan UserForm) ke dalam regions tersebut. Ini adalah langkah terakhir untuk mencapai fully nested view structure!

Seperti yang instruktur katakan: *"So now the last thing we have to do is somehow put together a system that's going to create an instance of user form, an instance of user show and pass both those things in as parent elements. And that's it, believe it or not."*

---

## Referensi Tambahan (TypeScript - Context7)

### 1. Method Override

```typescript
// Method override di TypeScript
// Source: TypeScript documentation

class Base {
  // Method dengan default implementation
  greet(): string {
    return 'Hello from Base';
  }
}

class Derived extends Base {
  // Override dengan custom implementation
  greet(): string {
    return 'Hello from Derived';
  }
}

const instance: Base = new Derived();
console.log(instance.greet());  // "Hello from Derived" - Polimorfisme!
```

### 2. Console.log Debugging

```typescript
// Console.log untuk debugging
// Source: JavaScript/TypeScript best practices

const object = {
  name: 'John',
  age: 30,
  address: {
    city: 'Jakarta'
  }
};

// Log seluruh object
console.log(object);

// Log dengan label
console.log('User object:', object);

// Log individual properties
console.log('Name:', object.name);
console.log('Age:', object.age);

// Log dengan table view untuk objects
console.table(object);
```

### 3. DOM Element Verification

```typescript
// Verify DOM elements
// Source: TypeScript DOM types

const element = document.querySelector('.my-class');

if (element) {
  // Check jika element terhubung ke DOM
  console.log('Is connected:', element.isConnected);
  
  // Check element class
  console.log('Class name:', element.className);
  
  // Check element tag
  console.log('Tag name:', element.tagName);
  
  // Check jika element adalah specific type
  console.log('Is div:', element instanceof HTMLDivElement);
}
```

### 4. Object Property Access

```typescript
// Safe property access dengan optional chaining
// Source: TypeScript documentation

const regions: { [key: string]: Element } = {
  userShow: document.createElement('div'),
  userForm: document.createElement('div')
};

// Safe access
const userShow = regions['userShow'];
const userForm = regions['userForm'];

// Optional chaining untuk undefined keys
const undefinedRegion = regions['undefined'];
console.log(undefinedRegion);  // undefined

// Nullish coalescing untuk default value
const region = regions['someKey'] ?? defaultElement;
```

### 5. Type Annotations for Object Returns

```typescript
// Explicit return type annotation untuk object methods
// Source: TypeScript documentation

interface RegionMap {
  [key: string]: string;
}

class View {
  // Explicit return type
  regionsMap(): RegionMap {
    return {
      userShow: '.user-show',
      userForm: '.user-form'
    };
  }
  
  // Atau dengan inline type
  regionsMap2(): { [key: string]: string } {
    return {};
  }
}
```
