# Final Nesting - Implementasi onRender Lifecycle Hook untuk View Nesting

## 1. Inti Pembahasan (TL;DR)

Dalam video ini, kita menyelesaikan implementasi **view nesting** dengan menambahkan lifecycle hook bernama `onRender()`. Tujuan utamanya adalah memberikan cara untuk child views (UserShow dan UserForm) di-render secara manual di dalam regions yang sudah didefinisikan sebelumnya.

Masalah yang diselesaikan: Bagaimana cara me-mount nested views ke dalam regions yang sudah kita temukan menggunakan sistem regions? Kita perlu cara untuk otomatis membuat instances dari UserShow dan UserForm, lalu render mereka ke regions yang sesuai setiap kali UserEdit di-render.

Solusi: Tambahkan **`onRender()`** lifecycle hook di View base class dengan default implementation (empty function). Child classes yang butuh view nesting bisa override method ini dan secara manual membuat instances dari child views, passing regions sebagai parent elements, lalu render mereka.

---

## 2. Visualisasi Konsep (Lifecycle Hook)

### onRender() Lifecycle Hook Pattern

```
┌────────────────────────────────────────────────────────────────────┐
│              ONRENDER LIFECYCLE HOOK PATTERN                        │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  RENDER FLOW DENGON ONRENDER                                      │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│                                                                    │
│  render() dipanggil                                                │
│    ↓                                                               │
│  1. Clear parent element                                          │
│    ↓                                                               │
│  2. Parse template ke DocumentFragment                            │
│    ↓                                                               │
│  3. mapRegions(fragment) → Populate this.regions                  │
│    ↓                                                               │
│  4. onRender() ← LIFECYCLE HOOK! (BARU!)                         │
│    │                                                              │
│    │  Instruktur: "this is kind of like an event handler for     │
│    │  render. So it's going to be a method that gets called      │
│    │  right before our element gets shoved into the dom"          │
│    │                                                              │
│    │  Di sinilah kita:                                            │
│    │  - Buat instances dari child views                          │
│    │  - Pass regions sebagai parent elements                     │
│    │  - Render child views ke regions                            │
│    │                                                              │
│    ↓                                                              │
│  5. Append fragment ke DOM                                        │
│    ↓                                                               │
│  6. Bind events                                                   │
│    ↓                                                               │
│  Render complete!                                                  │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Implementasi onRender() di Base Class

```
┌────────────────────────────────────────────────────────────────────┐
│           BASE CLASS: View.ts - onRender() Hook                    │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  export abstract class View<T, K> {                              │
│    regions: { [key: string]: Element } = {};                     │
│                                                                 │
│    // ... existing methods                                      │
│                                                                 │
│    // ==========================================                 │
│    // ONRENDER LIFECYCLE HOOK (DEFAULT)                          │
│    // ==========================================                 │
│                                                                 │
│    /**                                                          │
│     * Lifecycle hook yang dipanggil sebelum element di-insert   │
│     * ke DOM. Default implementation adalah empty function.     │
│     *                                                            │
│     * Instruktur: "We just don't want to see that error. The   │
│     * other reason that we are adding in on render right here,  │
│     * we could define this as an abstract method, but remember,  │
│     * if we define it as abstract, then all child classes would  │
│     * be required to implement on render as well."               │
│     *                                                            │
│     * Kenapa bukan abstract?                                     │
│     * - Tidak semua views butuh view nesting                    │
│     * - Tidak ingin force semua child classes implement          │
│     * - Optional hook, bukan required method                    │
│     */                                                           │
│    onRender(): void {                                            │
│      // Default: do nothing                                      │
│    }                                                             │
│                                                                 │
│    /**                                                          │
│     * Render view ke DOM                                        │
│     *                                                            │
│     * Instruktur: "So right after we map all those regions and  │
│     * right before we render the stuff to the DOM, I'm going to │
│     * call a helper function called on render."                  │
│     */                                                           │
│    render(): void {                                              │
│      this.parent.innerHTML = '';                                 │
│                                                                 │
│      const templateElement = document.createElement('template');││
│      templateElement.innerHTML = this.template();                │
│                                                                 │
│      // 1. Map regions                                          │
│      this.mapRegions(templateElement.content);                   │
│                                                                 │
│      // 2. Call onRender lifecycle hook                        │
│      this.onRender();  ← BARU! Lifecycle hook                   │
│                                                                 │
│      // 3. Insert ke DOM                                        │
│      this.parent.appendChild(templateElement.content);          │
│      this.bindEvents();                                          │
│    }                                                             │
│  }                                                               │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Override onRender() di Child Class

```
┌────────────────────────────────────────────────────────────────────┐
│        CHILD CLASS: UserEdit.ts - Override onRender()              │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  import { UserShow } from './UserShow';                           │
│  import { UserForm } from './UserForm';                           │
│                                                                 │
│  export class UserEdit extends View<User, UserProps> {          │
│    regionsMap(): { [key: string]: string } {                      │
│      return { userShow: '.user-show', userForm: '.user-form' };   │
│    }                                                             │
│                                                                 │
│    template(): string {                                           │
│      return `                                                     │
│        <div class="user-edit">                                    │
│          <div class="user-show"></div>  ← Region 1                │
│          <div class="user-form"></div>  ← Region 2                │
│        </div>                                                     │
│      `;                                                           │
│    }                                                             │
│                                                                 │
│    // ==========================================                 │
│    // ONRENDER OVERRIDE: VIEW NESTING LOGIC                      │
│    // ==========================================                 │
│                                                                 │
│    /**                                                          │
│     * Override onRender untuk implement view nesting             │
│     *                                                            │
│     * Instruktur: "And now inside of here we can define an on   │
│     * render method and remember this thing is going to be      │
│     * called automatically. So inside of here is where we're    │
│     * going to do our nesting."                                  │
│     *                                                            │
│     * Proses:                                                     │
│     * 1. Create instance UserShow dengan regions['userShow']    │
│     * 2. Render UserShow                                        │
│     * 3. Create instance UserForm dengan regions['userForm']    │
│     * 4. Render UserForm                                        │
│     */                                                           │
│    onRender(): void {                                             │
│      // ========================================                 │
│      // NEST UserShow VIEW                                       │
│      // ========================================                 │
│                                                                 │
│      /**                                                         │
│       * Create UserShow instance                                 │
│       *                                                          │
│       * Instruktur: "So I'll pass in this dot regions dot user  │
│       * show. That's going to be the reference to the element   │
│       * where we want to show user show."                        │
│       *                                                          │
│       * Arg 1: parent element = this.regions['userShow']        │
│       * Arg 2: model = this.model (shared User model)            │
│       */                                                         │
│      new UserShow(                                               │
│        this.regions['userShow'],  ← Parent element!             │
│        this.model                   ← Shared model              │
│      ).render();  ← Immediate render!                           │
│                                                                 │
│      // ========================================                 │
│      // NEST UserForm VIEW                                       │
│      // ========================================                 │
│                                                                 │
│      /**                                                         │
│       * Create UserForm instance                                 │
│       *                                                          │
│       * Instruktur: "So I'll say new user form. I'll pass in   │
│       * the region of where I want to render this thing. So     │
│       * this dot regions dot user form. And then the second     │
│       * argument will be this model. And then I'll call the     │
│       * render method on it."                                    │
│       *                                                          │
│       * Arg 1: parent element = this.regions['userForm']        │
│       * Arg 2: model = this.model (shared User model)            │
│       */                                                         │
│      new UserForm(                                               │
│        this.regions['userForm'],  ← Parent element!             │
│        this.model                   ← Shared model              │
│      ).render();  ← Immediate render!                           │
│    }                                                             │
│  }                                                               │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Alur Lengkap View Nesting

```
┌────────────────────────────────────────────────────────────────────┐
│         COMPLETE FLOW: VIEW NESTING DENGAN ONRENDER               │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  STEP 1: USEREDIT INSTANCE CREATED                                 │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  const user = User.buildUser({ name: 'John', age: 30 });  │    │
│  │  const userEdit = new UserEdit(root, user);               │    │
│  │                                                          │    │
│  │  UserEdit {                                               │    │
│  │    parent: div#root,                                      │    │
│  │    model: User { name: 'John', age: 30 },                │    │
│  │    regions: {}  ← Masih empty                             │    │
│  │  }                                                        │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 2: CALL userEdit.render()                                    │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  userEdit.render();                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 3: TEMPLATE PARSED                                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  <div class="user-edit">                                 │    │
│  │    <div class="user-show"></div>                         │    │
│  │    <div class="user-form"></div>                         │    │
│  │  </div>                                                  │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 4: MAPREGIONS() POPULATES REGIONS                           │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  userEdit.regions = {                                   │    │
│  │    userShow: <div class="user-show">,  ← Ready!         │    │
│  │    userForm: <div class="user-form">   ← Ready!         │    │
│  │  }                                                       │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 5: ONRENDER() CALLED - VIEW NESTING HAPPENS HERE!          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  onRender(): void {                                     │    │
│  │    // Create UserShow instance                          │    │
│  │    new UserShow(                                        │    │
│  │      this.regions['userShow'],  ← Parent: div.user-show│    │
│  │      this.model                                        │    │
│  │    ).render();                                          │    │
│  │                                                         │    │
│  │    // Create UserForm instance                          │    │
│  │    new UserForm(                                        │    │
│  │      this.regions['userForm'],  ← Parent: div.user-form│    │
│  │      this.model                                        │    │
│  │    ).render();                                          │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 6: NESTED VIEWS RENDERED TO REGIONS                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  <div class="user-edit">                                │    │
│  │    <div class="user-show">                              │    │
│  │      <!-- UserShow content di sini! -->                 │    │
│  │      <h1>User: John</h1>                                │    │
│  │      <div>Name: John, Age: 30</div>                     │    │
│  │    </div>                                               │    │
│  │    <div class="user-form">                              │    │
│  │      <!-- UserForm content di sini! -->                 │    │
│  │      <input name="name" value="John">                   │    │
│  │      <input name="age" value="30">                      │    │
│  │      <button>Save</button>                              │    │
│  │    </div>                                               │    │
│  │  </div>                                                 │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  STEP 7: COMPLETE USEREDIT APPENDED TO DOM                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  <div id="root">                                        │    │
│  │    <div class="user-edit">                              │    │
│  │      <div class="user-show">                            │    │
│  │        <h1>User: John</h1>                              │    │
│  │        <div>Name: John, Age: 30</div>                   │    │
│  │      </div>                                             │    │
│  │      <div class="user-form">                            │    │
│  │        <input name="name" value="John">                 │    │
│  │        <input name="age" value="30">                    │    │
│  │        <button>Save</button>                            │    │
│  │      </div>                                             │    │
│  │    </div>                                               │    │
│  │  </div>                                                 │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### Step 1: Menambahkan onRender() ke View Base Class

Instruktur mulai dengan menambahkan lifecycle hook `onRender()` ke View base class:

```typescript
// File: src/views/View.ts

export abstract class View<T extends Model<K>, K> {
  regions: { [key: string]: Element } = {};

  // ... existing methods

  // ==========================================
  // ONRENDER LIFECYCLE HOOK
  // ==========================================

  /**
   * Lifecycle hook yang dipanggil sebelum element di-insert ke DOM
   * 
   * Instruktur: "Now right away we get an error message. So I'm going to define 
   * a default implementation of on render inside of view. So I'll provide 
   * a default implementation like so we don't actually have to do anything 
   * inside of here. We just don't want to see that error."
   * 
   * Kenapa Default Implementation, bukan Abstract?
   * Instruktur: "The other reason that we are adding in on render right here, 
   * we could define this as an abstract method, but remember, if we define it 
   * as abstract, then all child classes would be required to implement on 
   * render as well."
   * 
   * Instruktur: "But I don't really want every view class that we create to 
   * have to implement on render. On render is essentially going to be the 
   * prime location to do view nesting and because not every view we create 
   * is going to want to nest anything. I don't want to require anyone to 
   * have to define on render. It's completely optional."
   * 
   * Pattern: Optional Hook (bukan Abstract Method)
   * - Views yang butuh nesting: override onRender()
   * - Views yang tidak butuh: pakai default (kosong)
   */
  onRender(): void {
    // Default implementation: do nothing
    // Child classes bisa override untuk implement view nesting
  }

  /**
   * Render view ke DOM
   * 
   * Instruktur: "So right after we map all those regions and right before 
   * we render the stuff to the DOM, I'm going to call a helper function 
   * called on render."
   */
  render(): void {
    // Clear parent
    this.parent.innerHTML = '';

    // Parse template
    const templateElement = document.createElement('template');
    templateElement.innerHTML = this.template();

    // Map regions - populate this.regions
    this.mapRegions(templateElement.content);

    // Call onRender lifecycle hook - VIEW NESTING HAPPENS HERE!
    this.onRender();

    // Insert ke DOM
    this.parent.appendChild(templateElement.content);
    this.bindEvents();
  }
}
```

**Penjelasan Detail:**

1. **Default Implementation (kosong):**
   - Instruktur: *"We just don't want to see that error"*
   - Tidak melakukan apa-apa, hanya untuk mencegah error
   - Child classes yang butuh nesting akan override

2. **Kenapa Bukan Abstract Method?**
   - Instruktur: *"if we define it as abstract, then all child classes would be required to implement on render as well"*
   - Abstract method memaksa SEMUA child classes implement
   - Tidak semua views butuh view nesting

3. **Optional Hook Pattern:**
   - Instruktur: *"It's completely optional"*
   - Mirip dengan `regionsMap()` dan `eventsMap()`
   - Hanya override jika dibutuhkan

4. **Timing:**
   - Instruktur: *"right after we map all those regions and right before we render the stuff to the DOM"*
   - Dipanggil SETELAH `mapRegions()` (regions sudah populated)
   - Dipanggil SEBELUM append ke DOM (fragment masih bisa dimodifikasi)

**Referensi TypeScript (Context7):**
```typescript
// Optional method dengan default implementation
// Source: TypeScript documentation

abstract class Base {
  // Default implementation - child classes bisa override
  onRender(): void {
    // Do nothing by default
  }
}

class ViewWithNesting extends Base {
  // Override untuk implement custom logic
  onRender(): void {
    console.log('Implementing view nesting');
  }
}

class SimpleView extends Base {
  // Tidak override - pakai default (kosong)
}
```

---

### Step 2: Override onRender() di UserEdit

Selanjutnya, instruktur mengoverride `onRender()` di UserEdit class:

```typescript
// File: src/views/UserEdit.ts

import { View } from './View';
import { User, UserProps } from '../models/User';
import { UserShow } from './UserShow';
import { UserForm } from './UserForm';

/**
 * UserEdit View - Container View dengan View Nesting
 * 
 * Instruktur: "And now inside of here we can define an on render method 
 * and remember this thing is going to be called automatically. So inside 
 * of here is where we're going to do our nesting."
 */
export class UserEdit extends View<User, UserProps> {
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

  // ==========================================
  // ONRENDER OVERRIDE: VIEW NESTING
  // ==========================================

  /**
   * Override onRender untuk implement view nesting
   * 
   * Instruktur: "And now inside of here we can define an on render method 
   * and remember this thing is going to be called automatically. So inside 
   * of here is where we're going to do our nesting."
   * 
   * Instruktur: "So we're going to do it in a very manual fashion. So 
   * we're going to import in user form and user show. We're going to 
   * create instances of them. We're going to pass in our user model. 
   * And remember, we just went through all that hassle with regions to 
   * get a reference to that div right there and that div right there."
   */
  onRender(): void {
    // ========================================
    // NEST UserShow VIEW
    // ========================================

    /**
     * Create dan render UserShow instance
     * 
     * Instruktur: "So the parent element is going to be our reference to 
     * that div right there, which we just got through setting up that 
     * region system. Remember, the actual div reference is going to be 
     * on user edit regions user show. That's going to be the reference 
     * to the element where we want to show user show."
     * 
     * Argumen 1: Parent element
     * - this.regions['userShow'] = <div class="user-show">
     * - Ini adalah reference ke element yang akan menjadi parent
     * 
     * Argumen 2: Model
     * - this.model = User instance (shared model)
     * - Sama model yang dipakai UserEdit, UserShow, dan UserForm
     * 
     * Instruktur: "Now, right after creating this instance, we can assign 
     * it to a variable like so. And all we really want to do with this 
     * thing is just to render itself. That's pretty much it."
     * 
     * Instruktur: "Now. We don't actually need to use our show for anything 
     * else here. So actually, you know, we could just not assign it to a 
     * variable at all. And after we create an instance, just immediately 
     * call render on it like so."
     */
    new UserShow(
      this.regions['userShow'],  // Parent element: <div class="user-show">
      this.model                  // Shared User model
    ).render();  // Immediate render!

    // ========================================
    // NEST UserForm VIEW
    // ========================================

    /**
     * Create dan render UserForm instance
     * 
     * Instruktur: "So now we're going to repeat that same process for user 
     * form as well. So I'm going to say new user form. I'll pass in the 
     * region of where I want to render this thing. So this dot regions 
     * dot user form. And then the second argument will be this model. 
     * And then I'll call the render method on it."
     * 
     * Argumen 1: Parent element
     * - this.regions['userForm'] = <div class="user-form">
     * - Ini adalah reference ke element yang akan menjadi parent
     * 
     * Argumen 2: Model
     * - this.model = User instance (shared model)
     * - Sama model yang dipakai UserEdit, UserShow, dan UserForm
     */
    new UserForm(
      this.regions['userForm'],  // Parent element: <div class="user-form">
      this.model                  // Shared User model
    ).render();  // Immediate render!

    /**
     * Instruktur: "And that's it. That's nesting. That's all we got to do."
     */
  }
}
```

**Penjelasan Detail:**

1. **Import Child View Classes:**
   - Import `UserShow` dan `UserForm`
   - Kita akan membuat instances dari classes ini

2. **Create UserShow Instance:**
   - Argumen 1: `this.regions['userShow']` → Parent element
   - Argumen 2: `this.model` → Shared User model
   - Chain `.render()` untuk immediate render

3. **Create UserForm Instance:**
   - Argumen 1: `this.regions['userForm']` → Parent element
   - Argumen 2: `this.model` → Shared User model
   - Chain `.render()` untuk immediate render

4. **Immediate Render Pattern:**
   - Instruktur: *"We don't actually need to use our show for anything else here"*
   - Tidak perlu simpan reference ke variable
   - Langsung call render() setelah create instance

5. **Shared Model:**
   - Sama model dipakai untuk semua views
   - Perubahan di model akan trigger re-render semua views

**Referensi TypeScript (Context7):**
```typescript
// Immediate invocation pattern
// Source: TypeScript/JavaScript best practices

class UserShow extends View {
  constructor(parent: Element, model: User) {
    super(parent, model);
  }
}

// Pattern 1: Simpan ke variable, lalu render
const userShow = new UserShow(element, model);
userShow.render();

// Pattern 2: Immediate render (tidak perlu variable)
new UserShow(element, model).render();  // ← Dipakai di video!
```

---

### Step 3: Memahami Alur Eksekusi

Instruktur menjelaskan apa yang terjadi saat UserEdit di-render:

```typescript
// File: src/index.ts

const user = User.buildUser({ name: 'John', age: 30 });
const userEdit = new UserEdit(root, user);

// Trigger seluruh proses
userEdit.render();
```

**Flow Detail:**

```
userEdit.render() dipanggil
  ↓
1. Clear parent: root.innerHTML = ''
  ↓
2. Parse template:
   <div class="user-edit">
     <div class="user-show"></div>
     <div class="user-form"></div>
   </div>
  ↓
3. mapRegions() dipanggil:
   - Query '.user-show' → found <div class="user-show">
   - Query '.user-form' → found <div class="user-form">
   - this.regions['userShow'] = <div class="user-show">
   - this.regions['userForm'] = <div class="user-form">
  ↓
4. onRender() dipanggil ← VIEW NESTING!
   ↓
   a. new UserShow(this.regions['userShow'], this.model).render()
      - UserShow di-render ke <div class="user-show">
      - UserShow template di-insert ke div.user-show
   ↓
   b. new UserForm(this.regions['userForm'], this.model).render()
      - UserForm di-render ke <div class="user-form">
      - UserForm template di-insert ke div.user-form
  ↓
5. Append fragment ke root:
   <div id="root">
     <div class="user-edit">
       <div class="user-show">
         <!-- UserShow content here -->
         <h1>User: John</h1>
         <div>Name: John, Age: 30</div>
       </div>
       <div class="user-form">
         <!-- UserForm content here -->
         <input name="name" value="John">
         <input name="age" value="30">
         <button>Save</button>
       </div>
     </div>
   </div>
  ↓
6. Bind events
  ↓
Render complete!
```

---

### Step 4: Testing di Browser

Instruktur membuka browser dan melihat hasilnya:

```typescript
// Browser Testing

// 1. Initial render
userEdit.render();
// Result: UserShow dan UserForm muncul bersamaan

// 2. Update name via form
// - Ketik "Jane" di input name
// - Klik "Save" button
// Result: Name berubah di UserShow dan UserForm

// 3. Set random age
// - Klik "Set Random Age" button
// Result: Age berubah di UserShow dan UserForm
```

**Instruktur's Observation:**
Instruktur berkata: *"So now we should be able to change the name of our user, like new name, like change name and see the new name appear. And I should be able to do a set random age as well."*

Dan tentang auto-re-render: *"And the really interesting thing here is thanks to all that eventing stuff that we put together inside of our user model, remember, there's like no direct tie between these view classes and the model directly. Like nothing really to say. Not a whole lot of infrastructure there. The only kind of connection between all of them is that eventing system on the model where we said every single time that we update the user model, we're going to somehow notify these views that they should re render."*

**Penjelasan Detail:**

1. **Initial Render:**
   - UserShow dan UserForm muncul bersamaan
   - Keduanya menampilkan data dari shared User model

2. **Form Input:**
   - Ketik nama di UserForm
   - Klik Save
   - Model di-update
   - Event 'change' triggered
   - UserEdit re-render
   - onRender() dipanggil lagi
   - UserShow dan UserForm di-render ulang
   - Keduanya menampilkan data terbaru

3. **Set Random Age:**
   - Klik button di UserShow
   - Model age di-update
   - Event 'change' triggered
   - Seluruh proses re-render terulang
   - Age baru muncul di UserShow dan UserForm

4. **Event System:**
   - Tidak ada direct ties antara views
   - Hanya connection via event system di model
   - Setiap model change trigger re-render

---

## 4. Bedah Kode & Error

### Kode Lengkap: View dengan onRender Hook

```typescript
// File: src/views/View.ts

import { Model } from '../models/Model';

type EventsMap = { [key: string]: () => void };

/**
 * Abstract base View class dengan onRender lifecycle hook
 */
export abstract class View<T extends Model<K>, K> {
  constructor(
    public parent: Element,
    public model: T
  ) {
    this.bindModel();
  }

  regions: { [key: string]: Element } = {};

  // ==========================================
  // ABSTRACT METHODS
  // ==========================================

  abstract template(): string;

  // ==========================================
  // CONCRETE METHODS (DEFAULT IMPLEMENTATIONS)
  // ==========================================

  /**
   * Default implementation untuk regionsMap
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
   * Default implementation untuk onRender
   * 
   * Instruktur: "We just don't want to see that error"
   * 
   * Kenapa bukan abstract?
   * Instruktur: "if we define it as abstract, then all child classes 
   * would be required to implement on render as well"
   * 
   * Instruktur: "I don't really want every view class that we create 
   * to have to implement on render. On render is essentially going to 
   * be the prime location to do view nesting and because not every 
   * view we create is going to want to nest anything. I don't want to 
   * require anyone to have to define on render. It's completely optional."
   */
  onRender(): void {
    // Default: do nothing
    // Child classes bisa override untuk implement view nesting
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
   * 
   * Instruktur: "So right after we map all those regions and right before 
   * we render the stuff to the DOM, I'm going to call a helper function 
   * called on render."
   * 
   * Flow:
   * 1. Clear parent
   * 2. Parse template
   * 3. Map regions (populate this.regions)
   * 4. Call onRender() (view nesting happens here!)
   * 5. Insert ke DOM
   * 6. Bind events
   */
  render(): void {
    this.parent.innerHTML = '';

    const templateElement = document.createElement('template');
    templateElement.innerHTML = this.template();

    // Step 3: Map regions
    this.mapRegions(templateElement.content);

    // Step 4: Call onRender lifecycle hook
    this.onRender();

    // Step 5: Insert ke DOM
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

### Kode Lengkap: UserEdit dengan onRender Override

```typescript
// File: src/views/UserEdit.ts

import { View } from './View';
import { User, UserProps } from '../models/User';
import { UserShow } from './UserShow';
import { UserForm } from './UserForm';

/**
 * UserEdit View - Container View dengan View Nesting
 * 
 * Instruktur: "Now, the actual nesting process is not going to be 
 * something that is done automatically by the view base class. Instead, 
 * we're going to call a helper method that we can choose optionally to 
 * implement inside of any of our different view classes."
 */
export class UserEdit extends View<User, UserProps> {
  // ==========================================
  // REGIONS MAP OVERRIDE
  // ==========================================

  /**
   * Define regions untuk nested views
   */
  regionsMap(): { [key: string]: string } {
    return {
      userShow: '.user-show',
      userForm: '.user-form'
    };
  }

  // ==========================================
  // TEMPLATE
  // ==========================================

  /**
   * Template HTML dengan container divs
   */
  template(): string {
    return `
      <div class="user-edit">
        <div class="user-show"></div>
        <div class="user-form"></div>
      </div>
    `;
  }

  // ==========================================
  // ONRENDER OVERRIDE: VIEW NESTING
  // ==========================================

  /**
   * Override onRender untuk implement view nesting
   * 
   * Instruktur: "So we're going to do it in a very manual fashion. So 
   * we're going to import in user form and user show. We're going to 
   * create instances of them. We're going to pass in our user model. 
   * And remember, we just went through all that hassle with regions to 
   * get a reference to that div right there and that div right there."
   */
  onRender(): void {
    /**
     * Nest UserShow View
     * 
     * Instruktur: "So the parent element is going to be our reference to 
     * that div right there, which we just got through setting up that 
     * region system. Remember, the actual div reference is going to be 
     * on user edit regions user show. That's going to be the reference 
     * to the element where we want to show user show."
     */
    new UserShow(
      this.regions['userShow'],  // Parent element
      this.model                  // Shared model
    ).render();

    /**
     * Nest UserForm View
     * 
     * Instruktur: "So now we're going to repeat that same process for 
     * user form as well. So I'm going to say new user form. I'll pass 
     * in the region of where I want to render this thing. So this dot 
     * regions dot user form. And then the second argument will be this 
     * model. And then I'll call the render method on it."
     */
    new UserForm(
      this.regions['userForm'],  // Parent element
      this.model                  // Shared model
    ).render();

    /**
     * Instruktur: "And that's it. That's nesting. That's all we got to do."
     */
  }
}
```

---

### Error yang Mungkin Terjadi

#### Error 1: onRender is Not Defined

```typescript
// ❌ ERROR: Lupa define onRender di base class
class View {
  // onRender(): void {}  ← Lupa define!

  render(): void {
    this.mapRegions(fragment);
    this.onRender();  // ❌ Error: Property 'onRender' does not exist
    this.parent.appendChild(fragment);
  }
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Define onRender dengan default implementation
class View {
  onRender(): void {
    // Default: do nothing
  }

  render(): void {
    this.mapRegions(fragment);
    this.onRender();  // ✅ OK
    this.parent.appendChild(fragment);
  }
}
```

---

#### Error 2: Regions Not Populated

```typescript
// ❌ ERROR: mapRegions belum dipanggil sebelum onRender
class View {
  render(): void {
    this.parent.innerHTML = '';
    const fragment = this.parseTemplate();

    // this.mapRegions(fragment);  ← Lupa call mapRegions!

    this.onRender();  // ❌ regions masih empty!
  }
}

class UserEdit extends View {
  onRender(): void {
    new UserShow(
      this.regions['userShow'],  // ❌ undefined!
      this.model
    ).render();
  }
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Pastikan mapRegions dipanggil sebelum onRender
class View {
  render(): void {
    this.parent.innerHTML = '';
    const fragment = this.parseTemplate();

    this.mapRegions(fragment);  // ✅ Map regions dulu
    this.onRender();             // ✅ Baru call onRender
  }
}
```

---

#### Error 3: Wrong Parent Element

```typescript
// ❌ ERROR: Pass parent yang salah
class UserEdit extends View {
  onRender(): void {
    new UserShow(
      this.parent,  // ❌ Salah! Harusnya this.regions['userShow']
      this.model
    ).render();
  }
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Pass correct region sebagai parent
class UserEdit extends View {
  onRender(): void {
    new UserShow(
      this.regions['userShow'],  // ✅ Correct!
      this.model
    ).render();
  }
}
```

---

### Testing Scenarios

**Test 1: Initial Render dengan Nested Views**
```typescript
const user = User.buildUser({ name: 'John', age: 30 });
const userEdit = new UserEdit(root, user);
userEdit.render();

// Verify DOM structure
console.log(root.innerHTML);
// Expected:
// <div class="user-edit">
//   <div class="user-show">
//     <h1>User: John</h1>
//     <div>Name: John, Age: 30</div>
//   </div>
//   <div class="user-form">
//     <input name="name" value="John">
//     <input name="age" value="30">
//     <button>Save</button>
//   </div>
// </div>
```

**Test 2: Auto-Re-Render on Model Change**
```typescript
// Initial state
userEdit.render();
// UserShow shows: Name: John, Age: 30

// Update model
user.set({ name: 'Jane', age: 25 });
// Model triggers 'change' event
// UserEdit.render() dipanggil
// onRender() dipanggil
// UserShow dan UserForm di-render ulang
// UserShow shows: Name: Jane, Age: 25 ✅
```

**Test 3: Multiple Re-Render Cycles**
```typescript
userEdit.render();
console.log('Render count:', renderCount);  // 1

user.set({ name: 'Jane' });
console.log('Render count:', renderCount);  // 2

user.set({ age: 25 });
console.log('Render count:', renderCount);  // 3

// Setiap model change trigger re-render
// Setiap re-render trigger onRender
// onRender membuat instances baru dan render ulang
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Lifecycle Hook Pattern:** `onRender()` sebagai optional hook untuk view nesting
2. **Default Implementation:** Memberikan default empty implementation untuk optional hooks
3. **Manual Nesting:** Secara manual membuat instances dari child views di onRender()
4. **Region References:** Menggunakan `this.regions[key]` sebagai parent elements untuk nested views
5. **Shared Model:** Semua views (container + nested) share sama model instance
6. **Event-Driven Re-Render:** Model changes trigger re-render seluruh view hierarchy

**Konsep Kunci:**

- **Optional Hook:** Method dengan default implementation yang bisa di-override
- **Lifecycle Hooks:** Methods yang dipanggil di specific points selama render
- **View Nesting:** Manually creating dan rendering child views di specific regions
- **Shared State:** Multiple views sharing sama model instance
- **Event System:** Model changes trigger automatic re-renders

**Langkah Implementasi:**
1. ✅ Tambah `onRender()` default implementation ke View base class
2. ✅ Call `onRender()` di `render()` setelah `mapRegions()`
3. ✅ Override `onRender()` di UserEdit
4. ✅ Create instances UserShow dan UserForm di onRender()
5. ✅ Pass regions sebagai parent elements
6. ✅ Render nested views immediately
7. ✅ Verify auto-re-render on model changes

**Hasil Akhir:**

✅ **Fully Nested View Structure:**
- UserEdit (container)
  - UserShow (nested view di region 'userShow')
  - UserForm (nested view di region 'userForm')

✅ **Automatic Re-Rendering:**
- Model changes trigger re-renders
- Semua views update dengan data terbaru
- UserShow dan UserForm stay synchronized

✅ **Clean Separation:**
- Base class provides infrastructure
- Child classes define nesting logic
- Optional hooks untuk flexibility

**Instruktur's Closing Thought:**
Instruktur berkata: *"The big leap of faith I want you to take here was that we needed to provide some way for our view class to automatically find these different elements that are going to show up in the template. If we didn't go through this region system, then we would have had to write some code inside of here to essentially root through our current template and attempt to find like that div right there and that div right there."*

Dia menambahkan: *"So anyways, once we set up all the regions stuff, whenever this component is rendered to the screen, it's going to call on render. And inside of here we're going to create our child elements or child view classes pass in the reference to the div where this should be rendered model as the second argument and that's it."*

**Next Up:**
Project sudah hampir selesai! Instruktur menyebutkan akan menambahkan satu quick feature lagi untuk mendemonstrasikan framework capabilities, lalu akan wrap up seluruh project.

---

## Referensi Tambahan (TypeScript - Context7)

### 1. Optional Method Pattern

```typescript
// Optional method dengan default implementation
// Source: TypeScript documentation

abstract class Base {
  // Optional hook - child classes bisa override
  onRender(): void {
    // Default: do nothing
  }
}

class ViewWithNesting extends Base {
  // Override untuk implement custom logic
  onRender(): void {
    console.log('Implementing nesting');
  }
}

class SimpleView extends Base {
  // Tidak override - pakai default
}

// Usage
const view1 = new ViewWithNesting();
view1.onRender();  // "Implementing nesting"

const view2 = new SimpleView();
view2.onRender();  // (nothing happens)
```

### 2. Lifecycle Hook Pattern

```typescript
// Lifecycle hooks di render process
// Source: Framework patterns

class Component {
  /**
   * Lifecycle hooks dipanggil dalam urutan tertentu
   */
  render(): void {
    this.beforeRender();  // Hook 1
    this.renderContent(); // Actual rendering
    this.afterRender();   // Hook 2
  }

  protected beforeRender(): void {
    // Override untuk custom logic
  }

  protected renderContent(): void {
    // Actual rendering logic
  }

  protected afterRender(): void {
    // Override untuk custom logic
  }
}
```

### 3. Immediate Invocation Pattern

```typescript
// Create instance dan immediately call method
// Source: JavaScript/TypeScript idioms

class UserShow extends View {
  constructor(parent: Element, model: User) {
    super(parent, model);
  }

  render(): void {
    console.log('Rendering UserShow');
  }
}

// Pattern 1: Simpan ke variable
const userShow = new UserShow(element, model);
userShow.render();

// Pattern 2: Immediate invocation (no variable needed)
new UserShow(element, model).render();  // ← Dipakai di video!

// Pattern 3: IIFE (Immediately Invoked Function Expression)
(function() {
  console.log('IIFE');
})();
```

### 4. Shared Model Pattern

```typescript
// Multiple views sharing sama model instance
// Source: State management patterns

class Model {
  private data: any;
  private listeners: Function[] = [];

  get(): any {
    return this.data;
  }

  set(data: any): void {
    this.data = { ...this.data, ...data };
    this.notify();
  }

  private notify(): void {
    this.listeners.forEach(fn => fn());
  }

  onChange(callback: Function): void {
    this.listeners.push(callback);
  }
}

// Multiple views, satu model
const model = new Model();
const view1 = new View(element1, model);
const view2 = new View(element2, model);

// Saat model berubah, kedua views update
model.set({ name: 'John' });
// view1 dan view2 both re-render
```

### 5. Method Override dengan Super

```typescript
// Override method dan call super implementation
// Source: TypeScript inheritance

class Base {
  process(): void {
    console.log('Base processing');
    this.prepare();
    this.execute();
    this.cleanup();
  }

  protected prepare(): void {
    console.log('Default prepare');
  }

  protected execute(): void {
    console.log('Default execute');
  }

  protected cleanup(): void {
    console.log('Default cleanup');
  }
}

class Derived extends Base {
  protected execute(): void {
    console.log('Custom execute');
    super.execute();  // Call base implementation
  }
}

const derived = new Derived();
derived.process();
// Output:
// Base processing
// Default prepare
// Custom execute
// Default execute
// Default cleanup
```
