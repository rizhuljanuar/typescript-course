# Model Change Events & Auto Re-render

## 1. Inti Pembahasan (TL;DR)

Masalah yang dihadapi: Ketika kita mengubah data pada Model (misalnya mengubah `age` user), HTML di halaman tidak otomatis terupdate. Kita perlu mekanisme agar setiap kali Model berubah, View otomatis me-render ulang template dan menampilkan data terbaru.

Solusi: Manfaatkan **Event System** yang sudah dibuat sebelumnya. Setiap kali properti pada Model diubah melalui method `set()`, event `change` akan di-trigger. View akan "mendengarkan" (listen) event ini dan memanggil method `render()` ulang secara otomatis.

---

## 2. Visualisasi Konsep (Event-Driven Re-render)

### Alur Kerja Model → View Communication

```
┌──────────────────────────────────────────────────────────────────┐
│                    SEBELUM IMPLEMENTASI                           │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐         ┌──────────────┐                       │
│  │   Button    │────────▶│  setRandom   │                       │
│  │   Click     │         │     Age()    │                       │
│  └─────────────┘         └──────┬───────┘                       │
│                                  │                               │
│                         mengubah data model                      │
│                                  │                               │
│                                  ▼                               │
│                         ┌──────────────┐                        │
│                         │   Model      │  Data berubah ❗        │
│                         │   age = 25   │                         │
│                         └──────────────┘                         │
│                                  │                               │
│                                  ▼                               │
│                      ┌─────────────────────┐                     │
│                      │     HTML View       │                     │
│                      │   (TIDAK UPDATE)    │ ❌ MASIH LAMA        │
│                      │   age masih 10      │                     │
│                      └─────────────────────┘                     │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                  SESUDAH IMPLEMENTASI                             │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐         ┌──────────────┐                       │
│  │   Button    │────────▶│  setRandom   │                       │
│  │   Click     │         │     Age()    │                       │
│  └─────────────┘         └──────┬───────┘                       │
│                                  │                               │
│                         mengubah data model                      │
│                                  │                               │
│                                  ▼                               │
│  ┌─────────────────────────────────────────────────────┐        │
│  │                    MODEL CLASS                       │        │
│  │  ┌───────────────────────────────────────────┐      │        │
│  │  │  set(propertyName, value) {               │      │        │
│  │  │    this.data[property] = value;           │      │        │
│  │  │    this.events.get('change')?.forEach();  │◀─────┼─────┐  │
│  │  │  }                                        │      │     │  │
│  │  └───────────────────────────────────────────┘      │     │  │
│  │          │                                          │     │  │
│  │          │ EMITS "change" EVENT                     │     │  │
│  └──────────┼──────────────────────────────────────────┘     │  │
│             │                                                 │  │
│             │ LISTENER                                       │  │
│             ▼                                                 │  │
│  ┌───────────────────────────────────────────────────┐       │  │
│  │              VIEW CLASS (UserForm)                 │       │  │
│  │  ┌───────────────────────────────────────────┐    │       │  │
│  │  │  constructor() {                          │    │       │  │
│  │  │    this.bindModel();                      │    │       │  │
│  │  │  }                                        │    │       │  │
│  │  │                                           │    │       │  │
│  │  │  bindModel() {                            │    │       │  │
│  │  │    this.model.on('change', () => {       │◀────┼─────┼──┘  │
│  │  │      this.render();  // AUTO RE-RENDER!  │    │     │     │
│  │  │    });                                    │    │     │     │
│  │  │  }                                        │    │     │     │
│  │  └───────────────────────────────────────────┘    │     │     │
│  │          │                                          │     │     │
│  │          │ CALLS RENDER                            │     │     │
│  │          ▼                                          │     │     │
│  │  ┌───────────────────────────────────────────┐    │     │     │
│  │  │  render() {                                │    │     │     │
│  │  │    this.parent.innerHTML = '';  // CLEAR!  │    │     │     │
│  │  │    // Generate new template                │    │     │     │
│  │  │    // Re-bind events                       │    │     │     │
│  │  │    // Insert new HTML                      │     │     │     │
│  │  │  }                                         │     │     │     │
│  │  └───────────────────────────────────────────┘     │     │     │
│  └────────────────────────────────────────────────────┘     │     │
│             │                                                 │     │
│             │                                                 │     │
│             ▼                                                 │     │
│  ┌─────────────────────────────────────────────────────┐     │     │
│  │     HTML VIEW (TERUPDATE) ✅                         │     │     │
│  │     age = 25 (DATA BARU!)                           │     │     │
│  └─────────────────────────────────────────────────────┘     │     │
│                                                              │     │
└──────────────────────────────────────────────────────────────┘     │
             │                                                     │
             ▼                                                     │
      TAMPILAN BERHASEL DIPERBARUI                                 │
```

### Perbandingan: Sebelum vs Sesudah Auto Re-render

| Aspek | Sebelum Auto Re-render | Sesudah Auto Re-render |
|-------|----------------------|------------------------|
| **Update Data** | `user.set('age', 25)` ✅ | `user.set('age', 25)` ✅ |
| **Event Trigger** | Event `change` di-trigger ✅ | Event `change` di-trigger ✅ |
| **View Listener** | Tidak ada ❌ | View mendengarkan event `change` ✅ |
| **Render Call** | Manual (tidak ada) ❌ | Otomatis via listener ✅ |
| **HTML Update** | HTML tetap lama ❌ | HTML berubah otomatis ✅ |
| **Hasil Akhir** | Data di Model baru, tapi tampilan lama ❌ | Data dan tampilan sinkron ✅ |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Event "Change" pada Model

Ingat kembali pada **Model Class** yang sudah dibuat di video sebelumnya:

```typescript
class Model {
  // Properties dan constructor...
  private events: Eventing = new Eventing();

  set(propertyName: string, value: any): void {
    // 1. Update data
    this.data[propertyName] = value;

    // 2. Trigger event "change" untuk memberitahu bagian lain app
    this.events.trigger('change');
  }

  // Method untuk mendengarkan event
  on(eventName: string, callback: Callback): void {
    this.events.on(eventName, callback);
  }
}
```

**Penjelasan Santai:**
- Setiap kali kita panggil `user.set('age', 25)`, data diubah DAN event `change` di-trigger
- Event ini seperti "pengumuman" ke seluruh aplikasi: "Halo! Data aku udah berubah nih!"

---

### Konsep B: View Mendengarkan Event (Binding)

Sekarang kita butuh agar **View Class** mendengarkan event tersebut:

```typescript
class UserForm {
  constructor(public parent: Element, public model: User) {
    this.bindModel();  // ← Mulai mendengarkan event sejak awal
  }

  bindModel(): void {
    // Setiap kali model berubah, render ulang view
    this.model.on('change', () => {
      this.render();
    });
  }

  render(): void {
    // Logic untuk me-render template...
  }
}
```

**Kenapa Kita Perlu Helper Method `bindModel()`?**
- **Tanpa Helper:**
  ```typescript
  constructor(public parent: Element, public model: User) {
    this.model.on('change', () => {
      this.render();
    });
  }
  ```
  Constructor jadi berantakan dan sulit dibaca.

- **Dengan Helper:**
  ```typescript
  constructor(public parent: Element, public model: User) {
    this.bindModel();  // Bersih dan jelas!
  }
  ```
  Constructor tetap sederhana. Kita tahu persis apa yang terjadi saat instance dibuat: data binding di-setup.

**Referensi TypeScript (Context7):**
TypeScript menggunakan **Arrow Functions** untuk menjaga context `this` agar tetap merujuk ke instance class yang benar. Ini penting untuk event listeners!

```typescript
// Pattern dari TypeScript Handbook
class MyClass {
  name = "MyClass";

  // Arrow function property = otomatis bind this
  getName = () => {
    return this.name;
  };
}

const c = new MyClass();
const g = c.getName;
// Aman! 'this' tetap merujuk ke instance MyClass
console.log(g());
```

---

### Konsep C: Render & Replace (Masalah Duplikasi HTML)

Setelah kita implementasi auto re-render, muncul **MASALAH BARU**:

```
Klik "Set Random Age" →
├─ Render pertama: Menampilkan UserForm dengan age=25
├─ Render kedua:   Menampilkan UserForm BARU dengan age=40  ❌
├─ Render ketiga:  Menampilkan UserForm BARU dengan age=17  ❌
└─ Hasil: Halaman penuh dengan UserForm duplikat!
```

**Solusi: Bersihkan Parent Element Sebelum Render**

```typescript
render(): void {
  // 1. Kosongkan parent element dulu
  this.parent.innerHTML = '';

  // 2. Buat template baru
  const template = `
    <div>
      <h1>User Form</h1>
      <div>Name: ${this.model.get('name')}</div>
      <div>Age: ${this.model.get('age')}</div>
      <button>Set Random Age</button>
    </div>
  `;

  // 3. Bind events ke elemen dalam template
  // 4. Masukkan template ke parent
  this.parent.insertAdjacentHTML('afterbegin', template);
}
```

**Penjelasan Logic:**
1. `this.parent.innerHTML = ''` → Hapus semua HTML yang ada di parent
2. Generate template baru dengan data terbaru dari model
3. Re-bind semua event listeners (karena HTML baru = event lama hilang)
4. Insert HTML baru ke parent

**Hasil:**
- Klik "Set Random Age" → Hapus HTML lama → Tampilkan HTML baru dengan data terbaru ✅
- Tidak ada lagi duplikasi!

---

### Konsep D: Efisiensi Re-render

Instruktur mengakui pendekatan ini **TIDAK PALING EFEISIEN**:

```
APPROACH KITA (Simple Framework):
├─ Setiap model change → Hapus SEMUA HTML
├─ Generate ulang SELURUH template
└─ Replace SEMUA DOM

MODERN FRAMEWORKS (React/Angular):
├─ Setiap model change → Compare HTML lama vs baru
├─ Update HANYA elemen yang berubah (Virtual DOM)
└─ Lebih efisien untuk aplikasi besar
```

**Tapi untuk framework kita yang sedang dibangun?**
- ✅ Simpel dan mudah dipahami
- ✅ Cukup efisien untuk aplikasi kecil-menengah
- ✅ Cocok untuk belajar konsep dasar reactivity

**Referensi TypeScript DOM (Context7):**
TypeScript menyediakan type definitions untuk DOM manipulation:

```typescript
// DOM Manipulation di TypeScript
const app = document.getElementById("app");

// innerHTML memiliki type string
app.innerHTML = '<p>Hello World</p>';  // ✅ Valid

// TypeScript akan error jika kita salah type
app.innerHTML = 123;  // ❌ Error: Type 'number' is not assignable to type 'string'
```

---

## 4. Bedah Kode & Error

### Kode Lengkap: UserForm dengan Auto Re-render

```typescript
import { User } from './User';
import { Model } from './Model';

export class UserForm {
  // Constructor menerima parent element dan model
  constructor(public parent: Element, public model: User) {
    // Setup event binding sejak awal
    this.bindModel();
  }

  /**
   * Helper method untuk mendengarkan perubahan model
   * Setiap kali model berubah, view akan me-render ulang
   */
  bindModel(): void {
    this.model.on('change', () => {
      this.render();
    });
  }

  /**
   * Render template dengan data terbaru dari model
   */
  render(): void {
    // STEP 1: Kosongkan parent element untuk menghindari duplikasi
    this.parent.innerHTML = '';

    // STEP 2: Buat template HTML dengan data dari model
    const template = `
      <div>
        <h1>User Details</h1>
        <div>Name: ${this.model.get('name')}</div>
        <div>Age: ${this.model.get('age')}</div>

        <div>
          <h3>Set Random Age</h3>
          <button class="set-random-age">Set Random Age</button>
        </div>
      </div>
    `;

    // STEP 3: Bind events ke elemen dalam template
    // Kita harus bind events setelah template dimasukkan ke DOM
    this.parent.insertAdjacentHTML('afterbegin', template);

    // STEP 4: Cari elemen button dan bind event click
    const button = this.parent.querySelector('.set-random-age') as HTMLButtonElement;

    if (button) {
      button.addEventListener('click', () => {
        // Panggil method setRandomAge dari model
        this.model.setRandomAge();
        // Setelah ini, event 'change' akan di-trigger
        // Dan bindModel akan otomatis memanggil render() lagi
      });
    }
  }
}
```

### Kode: Model dengan Event System

```typescript
import { Eventing } from './Eventing';

export interface UserProps {
  id?: number;
  name?: string;
  age?: number;
}

// Type alias untuk callback function
type Callback = () => void;

export class User extends Model<UserProps> {
  // Constructor akan menerima data awal user
  constructor(data: UserProps) {
    super(data);
  }

  // Method untuk set random age
  setRandomAge(): void {
    const age = Math.round(Math.random() * 100);
    // Panggil method set dari parent class (Model)
    // Ini akan trigger event 'change'
    this.set({ age });
  }
}

// Base Model Class
export class Model<T extends {}> {
  private events: Eventing = new Eventing();

  constructor(private data: T) {}

  get(key: keyof T): any {
    return this.data[key];
  }

  set(update: T): void {
    // Update data
    Object.assign(this.data, update);

    // TRIGGER EVENT 'CHANGE'
    this.events.trigger('change');
  }

  // Method untuk mendengarkan event
  on(eventName: string, callback: Callback): void {
    this.events.on(eventName, callback);
  }
}

// Eventing Class untuk manajemen event
export class Eventing {
  events: { [key: string]: Callback[] } = {};

  on(eventName: string, callback: Callback): void {
    const handlers = this.events[eventName] || [];
    handlers.push(callback);
    this.events[eventName] = handlers;
  }

  trigger(eventName: string): void {
    const handlers = this.events[eventName];

    if (!handlers || handlers.length === 0) {
      return;
    }

    // Jalankan semua callbacks yang terdaftar untuk event ini
    handlers.forEach(callback => {
      callback();
    });
  }
}
```

### Error yang Mungkin Terjadi

#### Error 1: `this` Context Lost

```typescript
// ❌ SALAH - 'this' tidak terikat dengan benar
class UserForm {
  constructor(public parent: Element, public model: User) {
    this.model.on('change', this.render);  // ❌ this context akan hilang!
  }

  render() {
    console.log(this.model);  // undefined! ❌
  }
}
```

**Solusi:** Gunakan Arrow Function atau `.bind()`

```typescript
// ✅ BENAR - Arrow function otomatis bind this
class UserForm {
  constructor(public parent: Element, public model: User) {
    this.model.on('change', () => {
      this.render();  // ✅ 'this' merujuk ke UserForm instance
    });
  }

  render() {
    console.log(this.model);  // ✅ berfungsi!
  }
}
```

**Referensi TypeScript (Context7):**
```typescript
// Arrow function property untuk auto-binding
class MyClass {
  render = () => {  // ← Perhatikan arrow function di sini
    console.log('render called');
  };
}
```

---

#### Error 2: Duplicate HTML Elements

```typescript
// ❌ TANPA mengosongkan parent
render(): void {
  // Langsung insert tanpa hapus yang lama
  this.parent.insertAdjacentHTML('afterbegin', template);
  // Hasil: Duplikasi setiap render!
}
```

**Solusi:** Selalu kosongkan parent dulu

```typescript
// ✅ DENGAN mengosongkan parent
render(): void {
  this.parent.innerHTML = '';  // ← Bersihkan dulu
  this.parent.insertAdjacentHTML('afterbegin', template);
  // Hasil: Hanya satu instance yang selalu terupdate
}
```

---

#### Error 3: Event Listeners Hilang Setelah Re-render

```typescript
// ❌ MASALAH
render(): void {
  this.parent.innerHTML = '';  // Hapus HTML lama
  // Event listeners yang di-bind ke elemen lama HILANG!

  this.parent.insertAdjacentHTML('afterbegin', template);
  // Harus bind ulang events ke elemen BARU
}
```

**Solusi:** Re-bind Events Setiap Render

```typescript
// ✅ SOLUSI
render(): void {
  this.parent.innerHTML = '';
  this.parent.insertAdjacentHTML('afterbegin', template);

  // Bind ulang events setiap kali render
  const button = this.parent.querySelector('.set-random-age');
  if (button) {
    button.addEventListener('click', () => {
      this.model.setRandomAge();
    });
  }
}
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Event-Driven Architecture:** Model memberitahu View tentang perubahan data melalui event system
2. **Auto Re-render:** View otomatis me-render ulang saat data model berubah
3. **DOM Replacement:** Untuk menghindari duplikasi, kita kosongkan parent element sebelum render ulang
4. **Event Re-binding:** Setiap kali HTML diganti, semua event listeners harus di-bind ulang

**Konsep Kunci:**
- `model.on('change', callback)` → Mendengarkan perubahan model
- `this.parent.innerHTML = ''` → Menghapus HTML lama
- `this.render()` → Me-render ulang template dengan data terbaru

**Pola ini digunakan oleh banyak frontend framework modern!** Meski pendekatannya lebih sederhana, konsep dasarnya sama: data binding dan automatic reactivity.

---

## Referensi Tambahan (TypeScript)

Dari dokumentasi resmi TypeScript (Context7):

1. **Arrow Functions untuk `this` Binding:**
   ```typescript
   // Arrow function otomatis capture 'this' dari surrounding scope
   class MyClass {
     method = () => {
       console.log(this); // 'this' selalu merujuk ke instance
     };
   }
   ```

2. **DOM Manipulation dengan TypeScript:**
   ```typescript
   // TypeScript menyediakan type safety untuk DOM
   const element = document.getElementById('app');
   if (element) {
     element.innerHTML = '<p>New content</p>';
   }
   ```

3. **Event Listeners:**
   ```typescript
   button.addEventListener('click', () => {
     console.log('Button clicked');
   });
   ```

**Next Up:** Di video selanjutnya, kita akan belajar bagaimana **meng-nest satu View di dalam View lain** (Nested Views)!
