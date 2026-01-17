# Form Input & Model Update

## 1. Inti Pembahasan (TL;DR)

Masalah yang dihadapi: Kita perlu menambahkan fungsionalitas form input di UserForm sehingga user bisa mengubah `name` melalui input field dan tombol "Set Name". Setiap kali tombol diklik, kita harus mengambil nilai dari input field dan mengupdate properti `name` pada Model.

Solusi: Tambahkan input field dan button di template HTML, lalu buat event handler untuk button click. Di dalam event handler, gunakan `querySelector` untuk mencari input element, ambil nilai dengan `.value`, dan update Model menggunakan method `set()`.

---

## 2. Visualisasi Konsep (Form Input Flow)

### Alur Kerja Input → Model Update

```
┌────────────────────────────────────────────────────────────────────┐
│                    FORM INPUT UPDATE FLOW                          │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌──────────────────────────────────────────────────────────┐     │
│  │                    USER FORM VIEW                         │     │
│  │  ┌──────────────────────────────────────────────────┐   │     │
│  │  │  HTML Template:                                  │   │     │
│  │  │  ┌─────────────────────────────────────────────┐ │   │     │
│  │  │  │  <div>Name: ${user.name}</div>              │ │   │     │
│  │  │  │  <input class="name-input"                  │ │   │     │
│  │  │  │         placeholder="Enter new name">       │ │   │     │
│  │  │  │  <button class="set-name">Set Name</button> │ │   │     │
│  │  │  └─────────────────────────────────────────────┘ │   │     │
│  │  └──────────────────────────────────────────────────┘   │     │
│  └──────────────────────────────────────────────────────────┘     │
│                              │                                     │
│                              │ USER INTERACTION                    │
│                              ▼                                     │
│  ┌──────────────────────────────────────────────────────────┐     │
│  │                   STEP 1: USER ACTION                     │     │
│  │  ┌──────────────────────────────────────────────────┐   │     │
│  │  │  User types: "Budi" in input field               │   │     │
│  │  │  User clicks: "Set Name" button                  │   │     │
│  │  └──────────────────────────────────────────────────┘   │     │
│  └──────────────────────────────────────────────────────────┘     │
│                              │                                     │
│                              │ TRIGGER EVENT                       │
│                              ▼                                     │
│  ┌──────────────────────────────────────────────────────────┐     │
│  │              STEP 2: EVENT HANDLER FIRED                  │     │
│  │  ┌──────────────────────────────────────────────────┐   │     │
│  │  │  onSetNameClick() {                              │   │     │
│  │  │    // Find input element in DOM                  │   │     │
│  │  │    const input = this.parent.querySelector(       │   │     │
│  │  │      'input.name-input'                           │   │     │
│  │  │    );                                             │   │     │
│  │  │                                                   │   │     │
│  │  │    // Extract value from input                    │   │     │
│  │  │    const name = input.value;  // "Budi"           │   │     │
│  │  │                                                   │   │     │
│  │  │    // Update model                                │   │     │
│  │  │    this.model.set({ name });                     │   │     │
│  │  │  }                                                │   │     │
│  │  └──────────────────────────────────────────────────┘   │     │
│  └──────────────────────────────────────────────────────────┘     │
│                              │                                     │
│                              │ UPDATE DATA                         │
│                              ▼                                     │
│  ┌──────────────────────────────────────────────────────────┐     │
│  │                    STEP 3: MODEL UPDATE                    │     │
│  │  ┌──────────────────────────────────────────────────┐   │     │
│  │  │  this.model.set({ name: "Budi" })                │   │     │
│  │  │          │                                       │   │     │
│  │  │          ▼                                       │   │     │
│  │  │  ┌──────────────────────────────────────────┐   │   │     │
│  │  │  │  model.data.name = "Budi"  (UPDATED!)   │   │   │     │
│  │  │  └──────────────────────────────────────────┘   │   │     │
│  │  │          │                                       │   │     │
│  │  │          ▼                                       │   │     │
│  │  │  ┌──────────────────────────────────────────┐   │   │     │
│  │  │  │  trigger('change') event  📢             │   │   │     │
│  │  │  └──────────────────────────────────────────┘   │   │     │
│  │  └──────────────────────────────────────────────────┘   │     │
│  └──────────────────────────────────────────────────────────┘     │
│                              │                                     │
│                              │ AUTO RE-RENDER                      │
│                              ▼                                     │
│  ┌──────────────────────────────────────────────────────────┐     │
│  │                 STEP 4: VIEW RE-RENDER                    │     │
│  │  ┌──────────────────────────────────────────────────┐   │     │
│  │  │  bindModel() listener detects 'change' event    │   │     │
│  │  │          │                                       │   │     │
│  │  │          ▼                                       │   │     │
│  │  │  this.render() called automatically             │   │     │
│  │  │          │                                       │   │     │
│  │  │          ▼                                       │   │     │
│  │  │  ┌──────────────────────────────────────────┐   │   │     │
│  │  │  │  parent.innerHTML = ''  (CLEAR OLD)     │   │   │     │
│  │  │  │  Generate new template with name="Budi" │   │   │     │
│  │  │  │  Insert new HTML                         │   │   │     │
│  │  │  └──────────────────────────────────────────┘   │   │     │
│  │  └──────────────────────────────────────────────────┘   │     │
│  └──────────────────────────────────────────────────────────┘     │
│                              │                                     │
│                              ▼                                     │
│  ┌──────────────────────────────────────────────────────────┐     │
│  │                    FINAL RESULT DISPLAYED                 │     │
│  │  ┌──────────────────────────────────────────────────┐   │     │
│  │  │  <div>Name: Budi</div>  ✅ UPDATED!             │   │     │
│  │  │  <input placeholder="Enter new name">            │   │     │
│  │  │  <button>Set Name</button>                       │   │     │
│  │  └──────────────────────────────────────────────────┘   │     │
│  └──────────────────────────────────────────────────────────┘     │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Perbandingan: Event Handling Approaches

| Aspek | React/Vue Approach | Framework Kita (Vanilla TS) |
|-------|-------------------|---------------------------|
| **Event Object** | Event object passed ke handler ❌ | Event object tidak berguna untuk input ❌ |
| **Input Access** | Via state binding atau ref ✅ | Via querySelector manual ✅ |
| **Value Extraction** | `event.target.value` ✅ | `input.value` setelah querySelector ✅ |
| **Type Safety** | Partial (runtime) | Full TypeScript compile-time ✅ |
| **DOM Manipulation** | Virtual DOM abstraction | Direct DOM manipulation ✅ |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Template HTML dengan Input Field

Pertama, kita tambahkan input field dan button di template:

```typescript
class UserForm {
  template(): string {
    return `
      <div class="user-form">
        <h1>User Details</h1>
        <div>Name: ${this.model.get('name')}</div>
        <div>Age: ${this.model.get('age')}</div>

        <!-- INPUT FIELD -->
        <div>
          <h3>Change Name</h3>
          <input
            class="name-input"
            type="text"
            placeholder="Enter new name"
          />

          <!-- BUTTON dengan class selector -->
          <button class="set-name">Set Name</button>
        </div>

        <div>
          <h3>Set Random Age</h3>
          <button class="set-random-age">Set Random Age</button>
        </div>
      </div>
    `;
  }

  // Event mapping untuk selector ke handler
  eventsMap(): { [key: string]: () => void } {
    return {
      'click:.set-name': this.onSetNameClick,
      'click:.set-random-age': this.onSetRandomAgeClick,
    };
  }
}
```

**Penjelasan Penting:**
- Input field punya `class="name-input"` untuk kita cari nanti
- Button punya `class="set-name"` untuk event selector
- Kita TIDAK bisa gunakan `button` sebagai selector karena akan match dengan SEMUA button di form!

---

### Konsep B: Event Handler dengan Arrow Function

```typescript
class UserForm {
  // Event handler untuk "Set Name" button
  onSetNameClick = (): void => {
    // Kode akan diisi di langkah berikutnya
  }

  // Event handler untuk "Set Random Age" button
  onSetRandomAgeClick = (): void => {
    this.model.setRandomAge();
  }
}
```

**Kenapa Arrow Function?**
```typescript
// ❌ TANPA arrow function - 'this' context akan hilang
class UserForm {
  onSetNameClick(): void {
    console.log(this.model);  // undefined! ❌
  }
}

// ✅ DENGAN arrow function - 'this' terikat otomatis
class UserForm {
  onSetNameClick = (): void => {
    console.log(this.model);  // Berfungsi! ✅
  }
}
```

**Referensi TypeScript (Context7):**
```typescript
// Pattern dari TypeScript Handbook
class MyClass {
  // Arrow function property = auto-binding
  method = () => {
    console.log(this); // 'this' selalu merujuk ke instance
  };
}
```

---

### Konsep C: Mengakses DOM dengan querySelector

Sekarang isi event handler untuk mengambil nilai input:

```typescript
onSetNameClick = (): void => {
  // STEP 1: Cari input element di dalam parent
  const input = this.parent.querySelector('input.name-input');

  // STEP 2: Ambil value dari input
  // TypeScript mungkin akan complain tentang type!
  const name = input.value;  // ❌ Error potensial: Object is possibly 'null'

  // STEP 3: Update model
  this.model.set({ name });
}
```

**Masalah Type Safety:**
TypeScript akan complain karena `querySelector` bisa return `null`!

---

### Konsep D: Type-Safe DOM Query

Ada beberapa cara untuk handle type safety:

#### Opsi 1: Non-null Assertion (!)

```typescript
onSetNameClick = (): void => {
  // Beri tahu TypeScript: "Saya yakin ini tidak null!"
  const input = this.parent.querySelector('input.name-input')!;
  const name = input.value;
  this.model.set({ name });
}
```

#### Opsi 2: Type Casting

```typescript
onSetNameClick = (): void => {
  // Cast ke HTMLInputElement
  const input = this.parent.querySelector('input.name-input') as HTMLInputElement;

  if (input) {
    const name = input.value;
    this.model.set({ name });
  }
}
```

#### Opsi 3: Guard Clause (Recommended)

```typescript
onSetNameClick = (): void => {
  const input = this.parent.querySelector('input.name-input');

  // Cek apakah input ada
  if (!input) {
    return;  // Early return jika input tidak ditemukan
  }

  // TypeScript sekarang tahu input tidak null
  const name = input.value;
  this.model.set({ name });
}
```

**Referensi TypeScript (Context7):**
```typescript
// DOM Manipulation dengan TypeScript
const element = document.getElementById('app');

// Safe access dengan optional chaining
if (element) {
  element.innerHTML = '<p>Hello World</p>';
}

// Atau dengan type assertion
const input = document.getElementById('name-input') as HTMLInputElement;
const value = input.value;
```

---

### Konsep E: Mengambil Nilai dari Input Element

Setelah kita dapat reference ke input element, kita ambil nilainya:

```typescript
onSetNameClick = (): void => {
  const input = this.parent.querySelector('input.name-input');

  if (input) {
    // .value mengembalikan nilai yang diketik user
    const name = input.value;

    // Debugging log
    console.log('User entered name:', name);

    // Update model dengan nama baru
    this.model.set({ name });
  }
}
```

**Properti HTMLInputElement:**
```typescript
interface HTMLInputElement extends HTMLElement {
  value: string;        // Nilai teks di input
  valueAsNumber: number;  // Nilai sebagai number (untuk type="number")
  checked: boolean;     // Untuk checkbox
  type: string;         // Tipe input (text, number, password, dll)
  placeholder: string;  // Placeholder text
  // ... banyak lagi
}
```

---

### Konsep F: Update Model & Trigger Re-render

Setelah mengambil nilai, kita update model:

```typescript
onSetNameClick = (): void => {
  const input = this.parent.querySelector('input.name-input');

  if (input) {
    const name = input.value;

    // UPDATE MODEL
    // Ini akan:
    // 1. Mengubah data di model
    // 2. Trigger event 'change'
    // 3. Memanggil bindModel listener
    // 4. Memanggil render() ulang
    this.model.set({ name });
  }
}
```

**Runtutan Kejadian:**
```
this.model.set({ name: "Budi" })
  │
  ├─→ model.data.name = "Budi"  (Data diupdate)
  │
  └─→ events.trigger('change')  (Event di-trigger)
       │
       └─→ Listener di UserForm mendeteksi event
            │
            └─→ this.render() dipanggil
                 │
                 └─→ HTML dirender ulang dengan name="Budi" ✅
```

---

## 4. Bedah Kode & Error

### Kode Lengkap: UserForm dengan Input Field

```typescript
import { User } from './User';

export class UserForm {
  constructor(public parent: Element, public model: User) {
    this.bindModel();
  }

  // ==========================================
  // TEMPLATE
  // ==========================================
  template(): string {
    return `
      <div class="user-form">
        <div>
          <h1>User Details</h1>
          <div class="user-name">Name: ${this.model.get('name')}</div>
          <div class="user-age">Age: ${this.model.get('age')}</div>
        </div>

        <!-- FORM: Ubah Nama -->
        <div>
          <h3>Change Name</h3>
          <input
            class="name-input"
            type="text"
            placeholder="Enter new name"
          />
          <button class="set-name">Set Name</button>
        </div>

        <!-- BUTTON: Random Age -->
        <div>
          <h3>Set Random Age</h3>
          <button class="set-random-age">Set Random Age</button>
        </div>
      </div>
    `;
  }

  // ==========================================
  // EVENTS MAP
  // ==========================================
  eventsMap(): { [key: string]: () => void } {
    return {
      // 'eventType:selector': handlerMethod
      'click:.set-name': this.onSetNameClick,
      'click:.set-random-age': this.onSetRandomAgeClick,
    };
  }

  // ==========================================
  // EVENT HANDLERS
  // ==========================================

  /**
   * Handler untuk button "Set Name"
   * Mengambil nilai dari input dan update model
   */
  onSetNameClick = (): void => {
    // Cari input element di dalam parent
    const input = this.parent.querySelector('.name-input');

    // Validasi: Pastikan input ditemukan
    if (!input) {
      console.error('Input element not found!');
      return;
    }

    // Ambil nilai dari input field
    const name = input.value;

    // Validasi: Pastikan nama tidak kosong
    if (!name.trim()) {
      console.warn('Name cannot be empty!');
      return;
    }

    // Update model dengan nama baru
    // Ini akan trigger event 'change' dan re-render
    this.model.set({ name });

    console.log(`Name updated to: ${name}`);
  }

  /**
   * Handler untuk button "Set Random Age"
   */
  onSetRandomAgeClick = (): void => {
    this.model.setRandomAge();
  }

  // ==========================================
  // RENDER
  // ==========================================
  render(): void {
    // Kosongkan parent
    this.parent.innerHTML = '';

    // Generate template
    const templateElement = document.createElement('template');
    templateElement.innerHTML = this.template();

    // Bind events
    this.bindEvents(templateElement.content);

    // Append ke parent
    this.parent.appendChild(templateElement.content);
  }

  // ==========================================
  // HELPER METHODS
  // ==========================================
  bindModel(): void {
    this.model.on('change', () => {
      this.render();
    });
  }

  bindEvents(fragment: DocumentFragment): void {
    const eventsMap = this.eventsMap();

    for (let eventKey in eventsMap) {
      const [eventName, eventSelector] = eventKey.split(':');

      fragment.querySelectorAll(eventSelector).forEach(element => {
        element.addEventListener(eventName, eventsMap[eventKey]);
      });
    }
  }
}
```

### Error yang Mungkin Terjadi

#### Error 1: `Object is possibly 'null'`

```typescript
// ❌ ERROR TypeScript
onSetNameClick = (): void => {
  const input = this.parent.querySelector('.name-input');
  const name = input.value;  // ❌ Error: Object is possibly 'null'
  this.model.set({ name });
}
```

**Solusi:**
```typescript
// ✅ SOLUSI 1: Non-null assertion (yakin element ada)
const input = this.parent.querySelector('.name-input')!;
const name = input.value;

// ✅ SOLUSI 2: Type casting
const input = this.parent.querySelector('.name-input') as HTMLInputElement;
if (input) {
  const name = input.value;
  this.model.set({ name });
}

// ✅ SOLUSI 3: Guard clause (Recommended)
const input = this.parent.querySelector('.name-input');
if (!input) return;  // Early return
const name = input.value;
this.model.set({ name });
```

---

#### Error 2: `Property 'value' does not exist on type 'Element'`

```typescript
// ❌ ERROR TypeScript
onSetNameClick = (): void => {
  const input = this.parent.querySelector('.name-input')!;
  const name = input.value;  // ❌ Error: Property 'value' does not exist on type 'Element'
  this.model.set({ name });
}
```

**Solusi:**
```typescript
// ✅ SOLUSI: Type casting ke HTMLInputElement
const input = this.parent.querySelector('.name-input') as HTMLInputElement;
const name = input.value;  // ✅ Berfungsi!
```

**Kenapa?**
- `querySelector` return type `Element` (generic type)
- `Element` TIDAK punya property `.value`
- Kita harus cast ke `HTMLInputElement` yang punya property `.value`

**Referensi TypeScript (Context7):**
```typescript
// Dari TypeScript Handbook DOM Manipulation
const input = document.getElementById("compiler") as HTMLInputElement;
const value = input.value;  // ✅ Type-safe access
```

---

#### Error 3: Event Handler Tidak Dipanggil

```typescript
// ❌ SALAH: Lupa arrow function
class UserForm {
  onSetNameClick(): void {  // ❌ Bukan arrow function
    const input = this.parent.querySelector('.name-input');
    // ...
  }

  eventsMap() {
    return {
      'click:.set-name': this.onSetNameClick,  // ❌ 'this' akan hilang
    };
  }
}
```

**Solusi:**
```typescript
// ✅ BENAR: Gunakan arrow function
class UserForm {
  onSetNameClick = (): void => {  // ✅ Arrow function property
    const input = this.parent.querySelector('.name-input');
    // ...
  }

  eventsMap() {
    return {
      'click:.set-name': this.onSetNameClick,  // ✅ 'this' terikat
    };
  }
}
```

**Penjelasan:**
- Arrow function otomatis bind `this` ke class instance
- Method biasa TIDAK otomatis bind `this`
- Ketika dipanggil via event listener, `this` bisa hilang untuk method biasa

---

#### Error 4: Selector Terlalu Umum

```typescript
// ❌ SALAH: Selector terlalu umum
eventsMap() {
  return {
    'click:button': this.onButtonClick,  // ❌ Akan match SEMUA button!
  };
}
```

**Hasil:**
```
UserForm dengan 2 button:
├─ Button 1: "Set Name" → onButtonClick dipanggil ✅
└─ Button 2: "Set Random Age" → onButtonClick dipanggil juga ❌
   (Padahal harusnya handler berbeda!)
```

**Solusi:**
```typescript
// ✅ BENAR: Gunakan class selector yang spesifik
eventsMap() {
  return {
    'click:.set-name': this.onSetNameClick,
    'click:.set-random-age': this.onSetRandomAgeClick,
  };
}
```

**Template HTML:**
```html
<button class="set-name">Set Name</button>
<button class="set-random-age">Set Random Age</button>
```

---

### Debugging Tips

#### 1. Console.log untuk Tracking

```typescript
onSetNameClick = (): void => {
  console.log('🔵 Button clicked!');

  const input = this.parent.querySelector('.name-input');
  console.log('🟡 Input element:', input);

  if (!input) {
    console.error('🔴 Input not found!');
    return;
  }

  const name = input.value;
  console.log('🟢 Name entered:', name);

  this.model.set({ name });
  console.log('✅ Model updated!');
}
```

#### 2. Cek DOM Structure

```typescript
onSetNameClick = (): void => {
  // Debug: Lihat semua input di parent
  const allInputs = this.parent.querySelectorAll('input');
  console.log('All inputs:', allInputs);

  // Debug: Cek apakah selector benar
  const specificInput = this.parent.querySelector('.name-input');
  console.log('Specific input:', specificInput);
}
```

#### 3. Validasi Input

```typescript
onSetNameClick = (): void => {
  const input = this.parent.querySelector('.name-input');

  if (!input) return;

  const name = input.value;

  // Validasi kosong
  if (!name.trim()) {
    alert('Please enter a name!');
    return;
  }

  // Validasi panjang
  if (name.length < 3) {
    alert('Name must be at least 3 characters!');
    return;
  }

  // Validasi karakter khusus
  if (!/^[a-zA-Z\s]+$/.test(name)) {
    alert('Name can only contain letters!');
    return;
  }

  this.model.set({ name });
}
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Form Input Handling:** Cara mengambil nilai dari input field menggunakan `querySelector` dan `.value`
2. **Event Handler Pattern:** Menggunakan arrow function untuk menjaga `this` context
3. **Type Safety:** Meng-cast DOM elements ke tipe yang tepat (`HTMLInputElement`)
4. **Model Update Flow:** Input value → Model.set() → Change event → Auto re-render
5. **Selector Specificity:** Menggunakan class selector yang spesifik untuk menghindari conflict

**Konsep Kunci:**
- `querySelector('.class-name')` → Mencari element di dalam parent
- `input.value` → Mengambil nilai dari input field
- `as HTMLInputElement` → Type casting untuk type safety
- `this.model.set({ name })` → Update data dan trigger re-render
- Arrow function properties → Auto-binding untuk event handlers

**Next Up:** Setelah form input berfungsi, kita akan belajar bagaimana **meng-nest satu View di dalam View lain** (Nested Views)!

---

## Referensi Tambahan (TypeScript)

Dari dokumentasi resmi TypeScript (Context7):

1. **DOM Query dengan Type Safety:**
   ```typescript
   // querySelector return Element | null
   const element = document.querySelector('.my-class');
   if (element) {
     // TypeScript tahu element tidak null di sini
     console.log(element.textContent);
   }

   // Atau dengan type assertion
   const input = document.querySelector('input') as HTMLInputElement;
   console.log(input.value);
   ```

2. **HTMLInputElement Interface:**
   ```typescript
   interface HTMLInputElement extends HTMLElement {
     value: string;
     valueAsNumber: number;
     checked: boolean;
     type: string;
     // ... banyak lagi
   }
   ```

3. **Event Handler Patterns:**
   ```typescript
   // Arrow function untuk auto-binding
   class MyClass {
     handleClick = () => {
       console.log(this); // ✅ Always refers to MyClass instance
     };
   }
   ```

4. **Optional Chaining:**
   ```typescript
   const input = this.parent.querySelector('.name-input');
   const value = input?.value;  // undefined jika input null
   ```
