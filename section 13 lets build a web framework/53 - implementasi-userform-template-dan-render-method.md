# Implementasi UserForm - Template dan Render Method

## 1. Inti Pembahasan (TL;DR)

Instruktur mulai mengimplementasi class `UserForm` dengan struktur dasar yang terdiri dari **satu property** (`parent`) dan **dua methods** (`template()` dan `render()`). `parent` adalah reference ke HTML element yang sudah ada di DOM. `template()` method mengembalikan **string HTML** yang berisi markup yang ingin ditampilkan (bentuk UI). `render()` method bertugas mengambil HTML dari `template()` dan **insert** ke dalam DOM menggunakan `parent` sebagai container. Pendekatan ini **sederhana** (bukan Virtual DOM seperti React) tapi **efektif** untuk kebutuhan framework kita.

## 2. Visualisasi Konsep

### Tabel: Struktur UserForm Class

| Member | Type | Purpose | Contoh |
|--------|------|---------|--------|
| `parent` | `Element` | Reference ke DOM element container | `<div id="app"></div>` |
| `template()` | `(): string` | Method yang return HTML string | `<div><h1>User Form</h1></div>` |
| `render()` | `(): void` | Method yang insert HTML ke DOM | `parent.innerHTML = this.template()` |

### Diagram: Flow Template → Render → DOM

```
┌─────────────────────────────────────────────────────────────────────────┐
│            USERFORM CLASS - TEMPLATE & RENDER FLOW                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📝 DEFINISI CLASS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  export class UserForm {                                        │   │
│  │    // ⭐ PROPERTY: Reference ke DOM element                    │   │
│  │    constructor(public parent: Element) {}                      │   │
│  │                                                                  │   │
│  │    // ⭐ METHOD 1: Return HTML string                          │   │
│  │    template(): string {                                         │   │
│  │      return `                                                    │   │
│  │        <div>                                                     │   │
│  │          <h1>User Form</h1>                                     │   │
│  │          <input type="text" />                                  │   │
│  │        </div>                                                    │   │
│  │      `;                                                          │   │
│  │    }                                                             │   │
│  │                                                                  │   │
│  │    // ⭐ METHOD 2: Insert HTML ke DOM                          │   │
│  │    render(): void {                                             │   │
│  │      // TODO: Call template() dan insert ke parent             │   │
│  │    }                                                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔄 EXECUTION FLOW:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1️⃣ CREATE INSTANCE:                                            │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  const parent = document.querySelector('#app');         │    │   │
│  │  │  const form = new UserForm(parent);  ⭐ Pass DOM element│    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                           │                                         │   │
│  │                           ▼                                         │   │
│  │  2️⃣ CALL RENDER():                                               │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  form.render();  ⭐ Render HTML ke DOM                 │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                           │                                         │   │
│  │                           ▼                                         │   │
│  │  3️⃣ RENDER CALLS TEMPLATE():                                     │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  render() {                                             │    │   │
│  │  │    const html = this.template();  ⭐ Get HTML string   │    │   │
│  │  │    // TODO: Insert html ke parent                       │    │   │
│  │  │  }                                                       │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                           │                                         │   │
│  │                           ▼                                         │   │
│  │  4️⃣ TEMPLATE RETURNS HTML:                                        │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  template(): string {                                   │    │   │
│  │  │    return `                                             │    │   │
│  │  │      <div>                                              │    │   │
│  │  │        <h1>User Form</h1>                               │    │   │
│  │  │        <input type="text" />                            │    │   │
│  │  │      </div>                                              │    │   │
│  │  │    `;                                                    │    │   │
│  │  │  }                                                       │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                           │                                         │   │
│  │                           ▼                                         │   │
│  │  5️⃣ INSERT INTO DOM:                                              │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  // TODO di render():                                   │    │   │
│  │  │  this.parent.innerHTML = html;  ⭐ Insert ke parent    │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                           │                                         │   │
│  │                           ▼                                         │   │
│  │  6️⃣ RESULT IN BROWSER:                                           │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  <!-- BEFORE -->                                        │    │   │
│  │  │  <div id="app">                                         │    │   │
│  │  │    <!-- Empty -->                                       │    │   │
│  │  │  </div>                                                  │    │   │
│  │  │                                                          │    │   │
│  │  │  <!-- AFTER form.render() -->                            │    │   │
│  │  │  <div id="app">                                         │    │   │
│  │  │    <div>                                                │    │   │
│  │  │      <h1>User Form</h1>                                 │    │   │
│  │  │      <input type="text" />                              │    │   │
│  │  │    </div>                                                │    │   │
│  │  │  </div>                                                  │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Visualisasi Parent Element

```
┌─────────────────────────────────────────────────────────────────────────┐
│              PARENT ELEMENT - CONTAINER CONCEPT                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  🌳 DOM STRUCTURE:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <html>                                                          │   │
│  │    <head>...</head>                                              │   │
│  │    <body>                                                        │   │
│  │      <div id="app">  ⭐ PARENT ELEMENT (already exists)         │   │
│  │        <!-- UserForm HTML will be inserted here -->              │   │
│  │      </div>                                                       │   │
│  │    </body>                                                        │   │
│  │  </html>                                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔗 PARENT PROPERTY:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // DI JAVASCRIPT/TYPESCRIPT:                                    │   │
│  │  const parentElement = document.querySelector('#app');          │   │
│  │                                                                  │   │
│  │  // Pass ke UserForm constructor                                │   │
│  │  const userForm = new UserForm(parentElement);                 │   │
│  │  //                        ^^^^^^^^^^^^^^                       │   │
│  │  //                        this.parent = parentElement           │   │
│  │                                                                  │   │
│  │  // parent sekarang reference ke <div id="app">                │   │
│  │  console.log(userForm.parent);  // <div id="app"></div>        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  📦 TYPE 'ELEMENT' (DARI CONTEXT7):                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dari TypeScript DOM Types:                                      │   │
│  │  "Element is the most general base class from which all          │   │
│  │   objects in a document inherit."                                │   │
│  │                                                                  │   │
│  │  Artinya:                                                        │   │
│  │  • Element adalah base class untuk semua HTML elements          │   │
│  │  • Bisa reference <div>, <span>, <input>, <button>, dll        │   │
│  │  • Type generic, cocok untuk container elements                │   │
│  │                                                                  │   │
│  │  Contoh:                                                         │   │
│  │  parent: Element;  // Bisa <div>, <section>, <main>, dll       │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Hierarchy (dari Context7):                             │    │   │
│  │  │                                                         │    │   │
│  │  │  Element (base class)                                  │    │   │
│  │  │    ├─ HTMLElement                                      │    │   │
│  │  │    │   ├─ HTMLDivElement  → <div>                      │    │   │
│  │  │    │   ├─ HTMLInputElement → <input>                   │    │   │
│  │  │    │   ├─ HTMLButtonElement → <button>                 │    │   │
│  │  │    │   └─ ... (other HTML elements)                    │    │   │
│  │  │    │                                                     │    │   │
│  │  │  └─────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ✨ GLOBAL TYPES - TIDAK PERLU IMPORT:                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Instruktur menunjukkan bahwa tipe DOM seperti 'Element'        │   │
│  │  sudah available secara GLOBAL di TypeScript!                   │   │
│  │                                                                  │   │
│  │  // ❌ TIDAK PERLU import ini:                                  │   │
│  │  // import { Element } from 'dom';  // Tidak ada file seperti ini│   │
│  │                                                                  │   │
│  │  // ✅ CUKUP GUNAKAN LANGSUNG:                                  │   │
│  │  parent: Element;  // Otomatis available                       │   │
│  │                                                                  │   │
│  │  Other global DOM types:                                        │   │
│  │  • Element                                                     │   │
│  │  • HTMLElement                                                 │   │
│  │  • HTMLDivElement                                             │   │
│  │  • HTMLInputElement                                            │   │
│  │  • Document                                                    │   │
│  │  • Window                                                      │   │
│  │  • Node                                                        │   │
│  │  • Event                                                       │   │
│  │  • ... (dan banyak lagi)                                       │   │
│  │                                                                  │   │
│  │  Semua ini available di global scope TypeScript!               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram: Template vs Render Method

```
┌─────────────────────────────────────────────────────────────────────────┐
│           TEMPLATE vs RENDER METHOD - RESPONSIBILITIES                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📋 TEMPLATE METHOD:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  template(): string {                                           │   │
│  │    return `...HTML...`;  ⭐ Return HTML string                 │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Responsibility:                                                │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  1. Define WHAT HTML to show                            │    │   │
│  │  │     • Struktur markup                                   │    │   │
│  │  │     • HTML tags dan attributes                          │    │   │
│  │  │     • Content (text, labels, dll)                       │    │   │
│  │  │                                                          │    │   │
│  │  │  2. Return sebagai STRING                               │    │   │
│  │  │     • Bukan HTMLElement object                          │    │   │
│  │  │     • Hanya teks HTML biasa                             │    │   │
│  │  │     • Menggunakan template literals (backticks)         │    │   │
│  │  │                                                          │    │   │
│  │  │  3. Tidak berhubungan dengan DOM                       │    │   │
│  │  │     • Murni return string                               │    │   │
│  │  │     • Tidak ada DOM manipulation                        │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Contoh:                                                         │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  template(): string {                                   │    │   │
│  │  │    return `                                             │    │   │
│  │  │      <div class="user-form">                            │    │   │
│  │  │        <h1>User Form</h1>                               │    │   │
│  │  │        <label>Name:</label>                             │    │   │
│  │  │        <input type="text" name="name" />               │    │   │
│  │  │        <button>Save</button>                            │    │   │
│  │  │      </div>                                              │    │   │
│  │  │    `;                                                    │    │   │
│  │  │  }                                                       │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🖥️ RENDER METHOD:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  render(): void {                                               │   │
│  │    const html = this.template();  ⭐ Get HTML string           │   │
│  │    // TODO: Insert html ke this.parent                        │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Responsibility:                                                │   │
│  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  1. Call template() to get HTML                       │    │   │
│  │  │     • Ambil string HTML dari template()               │    │   │
│  │  │     • Simpan di variable                              │    │   │
│  │  │                                                          │    │   │
│  │  │  2. Insert HTML into DOM                               │    │   │
│  │  │     • Gunakan this.parent sebagai container            │    │   │
│  │  │     • Manipulate DOM                                    │    │   │
│  │  │     • Update actual webpage                             │    │   │
│  │  │                                                          │    │   │
│  │  │  3. Return void (no return value)                      │    │   │
│  │  │     • Fokus pada side effect (DOM update)               │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Contoh (TODO di video ini):                                    │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  render(): void {                                       │    │   │
│  │  │    const html = this.template();                       │    │   │
│  │  │                                                          │    │   │
│  │  │    // NEXT VIDEO: Implementasi DOM insertion           │    │   │
│  │  │    // this.parent.innerHTML = html;                    │    │   │
│  │  │  }                                                       │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  🔄 COLLABORATION:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Template dan Render bekerja sama:                              │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  render() calls template()                             │    │   │
│  │  │                                                         │    │   │
│  │  │  render() ───────► template()                          │    │   │
│  │  │                    │                                    │    │   │
│  │  │                    ▼                                    │    │   │
│  │  │                 "HTML string"                           │    │   │
│  │  │                    │                                    │    │   │
│  │  │                    ▼                                    │    │   │
│  │  │  render() inserts string into DOM                     │    │   │
│  │  │                                                         │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Separation of Concerns:                                         │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  template()  → WHAT (apa yang ditampilkan)             │    │   │
│  │  │  render()    → HOW (bagaimana memasukkan ke DOM)       │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi: Template Literal (Backticks)

```
┌─────────────────────────────────────────────────────────────────────────┐
│            TEMPLATE LITERALS - BACKTICKS SYNTAX                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ⚠️ PENTING: Gunakan BACKTICKS (`), bukan SINGLE QUOTES (')!            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ❌ SALAH - Single Quotes:                                      │   │
│  │                                                                  │   │
│  │  template(): string {                                           │   │
│  │    return '                                                     │   │
│  │      <div>                                                      │   │
│  │        <h1>User Form</h1>                                       │   │
│  │      </div>                                                     │   │
│  │    ';  ❌ ERROR: Tidak bisa multiline                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Error:                                                     │   │
│  │  // "Unexpected token"                                         │   │
│  │  // Single quotes tidak support multiline strings              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✅ BENAR - Backticks:                                          │   │
│  │                                                                  │   │
│  │  template(): string {                                           │   │
│  │    return `  ⭐ Perhatikan: backtick character               │   │
│  │      <div>                                                      │   │
│  │        <h1>User Form</h1>                                       │   │
│  │      </div>                                                     │   │
│  │    `;  ⭐ Backtick penutup                                     │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // OK: Backticks support multiline strings                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ⌨️ KEYBOARD POSITION:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Backtick (`) ada di tombol yang sama dengan tilde (~)          │   │
│  │  Biasanya di kiri angka 1 (di keyboard US)                      │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Keyboard Layout (US):                                  │    │   │
│  │  │                                                         │    │   │
│  │  │  ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐            │    │   │
│  │  │  │ ` │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │ 0 │            │    │   │
│  │  │  └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘            │    │   │
│  │  │    ⭐                                                       │    │   │
│  │  │    Backtick ada di sini                                    │    │   │
│  │  │                                                         │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Shortcut: SHIFT + ` (untuk dapat tilde ~)                      │   │
│  │  Normal: ` (untuk dapat backtick)                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  💡 TEMPLATE LITERAL BENEFITS:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Multiline Strings                                           │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  const html = `                                          │    │   │
│  │  │    <div>                                                 │    │   │
│  │  │      <p>Line 1</p>                                       │    │   │
│  │  │      <p>Line 2</p>                                       │    │   │
│  │  │    </div>                                                │    │   │
│  │  │  `;                                                      │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  2. String Interpolation (nanti akan dipakai)                   │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  const name = "John";                                    │    │   │
│  │  │  const html = `                                          │    │   │
│  │  │    <p>Hello, ${name}!</p>  ⭐ Interpolation             │    │   │
│  │  │  `;                                                      │    │   │
│  │  │  // Result: <p>Hello, John!</p>                         │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  3. Expression Embedding                                         │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  const age = 30;                                         │    │   │
│  │  │  const html = `                                          │    │   │
│  │  │    <p>Age: ${age + 5}</p>  ⭐ Expression               │    │   │
│  │  │  `;                                                      │    │   │
│  │  │  // Result: <p>Age: 35</p>                              │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Langkah 1: Rencana Implementasi UserForm

Instruktur menjelaskan rencana untuk class `UserForm`:

**Struktur yang direncanakan:**
```typescript
export class UserForm {
  // 1 Property
  parent: Element;

  // 2 Methods
  template(): string;
  render(): void;
}
```

**Rationale:**
- **parent**: Reference ke DOM element yang akan jadi container
- **template()**: Mendefinisikan APA HTML yang ingin ditampilkan
- **render()**: Mengatur BAGAIMANA cara memasukkan HTML ke DOM

### Langkah 2: Membuat Folder Structure

Instruktur membuat file baru:

```
src/
├── models/
│   ├── Model.ts
│   ├── User.ts
│   └── Collection.ts
│
└── views/              ⭐ Folder baru untuk View classes
    └── UserForm.ts    ⭐ File baru
```

**Why separate folder?**
- Organisasi code yang lebih baik
- Pemisahan antara Data Layer (models) dan View Layer (views)
- Mudah untuk scale (banyak view classes)

### Langkah 3: Define Class dengan Parent Property

Instruktur mulai membuat class:

```typescript
// views/UserForm.ts

export class UserForm {
  constructor(public parent: Element) {}
}
```

**Penjelasan:**
- `public parent`: Property yang accessible dari luar class
- `Element`: Type dari DOM (global type, tidak perlu import)
- Constructor menerima DOM element sebagai parameter

**Dokumentasi TypeScript Context7 tentang Element:**

> **Element** is the most general base class from which all objects in a document inherit. This means it can represent any HTML element like `<div>`, `<span>`, `<input>`, etc.

**Usage:**
```typescript
// Di consumer code:
const appElement = document.querySelector('#app');
const userForm = new UserForm(appElement);
//                      ^^^^^^^^^^^^^
//                      Pass DOM element sebagai parent
```

### Langkah 4: Autocomplete & Global Types

Instruktur menunjukkan fitur autocomplete TypeScript:

```typescript
// Saat mengetik "Element", TypeScript menampilkan autocomplete
parent: Element;

// TypeScript tahu tentang 'Element' karena:
// 1. Ini adalah global type di TypeScript
// 2. Tidak perlu import statement
// 3. Available secara otomatis di semua TypeScript files
```

**Global DOM Types di TypeScript:**

| Type | Description | Example |
|------|-------------|---------|
| `Element` | Base class untuk semua HTML elements | `<div>`, `<span>`, dll |
| `HTMLElement` | Base class untuk HTML-specific elements | `<div>`, `<input>`, `<button>` |
| `HTMLDivElement` | Specific type untuk `<div>` elements | `document.createElement('div')` |
| `HTMLInputElement` | Specific type untuk `<input>` elements | `<input type="text">` |
| `Document` | Reference ke document object | `document.querySelector()` |
| `Window` | Reference ke window object | `window.alert()` |

**Tidak perlu import!**
```typescript
// ❌ Tidak perlu ini:
import { Element } from 'some-library';

// ✅ Cukup gunakan langsung:
parent: Element;  // Otomatis available
```

### Langkah 5: Define Template Method

Instruktur menambahkan `template()` method:

```typescript
export class UserForm {
  constructor(public parent: Element) {}

  template(): string {
    return `
      <div>
        <h1>User Form</h1>
        <input />
      </div>
    `;
  }
}
```

**Penjelasan Detail:**

**1. Return Type: `string`**
```typescript
template(): string
//         ^^^^^^^
//         Method ini mengembalikan string, bukan HTMLElement
```

**2. Template Literal (Backticks)**
```typescript
return `  ⭐ Backtick character
  ...
`;  ⭐ Backtick character
```

**3. Multiline String**
```typescript
// ✅ DENGAN BACKTICKS - Bisa multiline:
return `
  <div>
    <h1>Title</h1>
  </div>
`;

// ❌ DENGAN SINGLE QUOTES - Tidak bisa multiline:
return '
  <div>
    <h1>Title</h1>
  </div>
';
// ERROR: Unexpected token
```

**4. HTML Content**
```typescript
return `
  <div>           ⭐ Container div
    <h1>User Form</h1>  ⭐ Heading
    <input />      ⭐ Input element
  </div>
`;
```

**What's Next for Template:**
```typescript
// Nanti akan ditambahkan:
template(): string {
  return `
    <div>
      <h1>User Form</h1>

      <label>Name:</label>
      <input type="text" name="name" />

      <label>Age:</label>
      <input type="number" name="age" />

      <button>Save</button>
    </div>
  `;
}
```

### Langkah 6: Skeleton Render Method

Instruktur membuat skeleton untuk `render()` method:

```typescript
export class UserForm {
  constructor(public parent: Element) {}

  template(): string {
    return `
      <div>
        <h1>User Form</h1>
        <input />
      </div>
    `;
  }

  render(): void {
    // TODO di next video:
    // Implement DOM insertion logic
  }
}
```

**Penjelasan:**
- `render(): void` - Tidak mengembalikan nilai (side effect only)
- Method ini nanti akan:
  1. Call `this.template()` untuk dapat HTML string
  2. Insert HTML string ke `this.parent`
  3. Update DOM secara aktual

**Yang Akan Dilakukan di Next Video:**
```typescript
// Preview implementasi (akan dijelaskan di video berikutnya):
render(): void {
  const html = this.template();

  // Opsi 1: innerHTML (simple)
  this.parent.innerHTML = html;

  // Opsi 2: createElement + appendChild (more complex)
  // (akan dijelaskan nanti)
}
```

### Langkah 7: Code Review - Apa yang Sudah Dibuat

Instruktur mereview apa yang sudah dibuat:

```typescript
// views/UserForm.ts - COMPLETE CODE

export class UserForm {
  constructor(public parent: Element) {}

  template(): string {
    return `
      <div>
        <h1>User Form</h1>
        <input />
      </div>
    `;
  }

  render(): void {
    // TODO: Implementasi DOM insertion
  }
}
```

**Status:**
- ✅ Class structure dibuat
- ✅ `parent` property didefinisikan
- ✅ `template()` method dibuat dengan HTML
- ⏳ `render()` method masih skeleton (akan diisi next video)

### Langkah 8: Konsep Primitive DOM Manipulation

Instruktur menekankan pendekatan yang dipilih:

**NOT React-Style Virtual DOM:**
```typescript
// ❌ TIDAK seperti React:
// React menggunakan Virtual DOM:
// 1. Render ke virtual DOM
// 2. Diff dengan actual DOM
// 3. Apply changes selectively
// - Kompleks
// - Butuh library besar
```

**YES Primitive Direct Insertion:**
```typescript
// ✅ PENDAKATAN KITA - Primitive tapi simple:
// 1. Generate HTML string (via template())
// 2. Insert langsung ke DOM (via render())
// - Simple
// - Mudah dipahami
// - Cukup untuk kebutuhan kita
```

**Trade-offs:**

| Approach | Kelebihan | Kekurangan |
|----------|-----------|------------|
| **React (Virtual DOM)** | • Efficient updates<br>• Optimized rendering | • Complex<br>• Large library |
| **Our Approach (Direct)** | • Simple<br>• Easy to understand<br>• No dependencies | • Less efficient<br>• Full re-renders |

**Instruktur's Choice:**
> "We're not going to do any fancy React-style DOM diffing. We're going to be basically inserting and removing snippets of HTML. This is pretty primitive, but it's going to be very easy for us to implement, certainly much easier than taking a React-style approach."

### Langkah 9: Preparation untuk Next Video

Instruktur menutup dengan preparation:

**Yang Sudah:**
- ✅ UserForm class structure
- ✅ parent property dengan type Element
- ✅ template() method yang return HTML string
- ✅ render() method skeleton

**Yang Akan Datang (Next Video):**
- ⏳ Implementasi lengkap render() method
- ⏳ DOM insertion logic
- ⏳ Test di browser
- ⏳ Lihat HTML muncul di layar

**Preview:**
```typescript
// Next video akan mengisi TODO ini:
render(): void {
  const html = this.template();
  this.parent.innerHTML = html;  // atau cara lain
}
```

## 4. Bedah Kode & Error

### Kode Lengkap UserForm.ts (Video Ini):

```typescript
// views/UserForm.ts

export class UserForm {
  constructor(public parent: Element) {}

  template(): string {
    return `
      <div>
        <h1>User Form</h1>
        <input />
      </div>
    `;
  }

  render(): void {
    // TODO: Implement DOM insertion
  }
}
```

### Type Annotation Breakdown:

```typescript
constructor(public parent: Element) {}
//            ^^^^^^ ^^^^^^ ^^^^^^^^
//            |      |       |
//            |      |       └─ Type: Element (DOM base class)
//            |      └─────────── Property name: parent
//            └────────────────── Public modifier (auto-create property)
```

**Equivalent to:**
```typescript
private parent: Element;

constructor(parent: Element) {
  this.parent = parent;
}
```

### Error yang Mungkin Terjadi:

**Error 1: Salah Character untuk Template**

```typescript
// ❌ ERROR - Single quotes:
template(): string {
  return '
    <div>User Form</div>
  ';
}
// Error: Unexpected token

// ✅ FIX - Use backticks:
template(): string {
  return `
    <div>User Form</div>
  `;
}
```

**Error 2: Lupa Return di Template**

```typescript
// ❌ ERROR:
template(): string {
  const html = '<div>User Form</div>';
  // Lupa return
}
// Error: A function whose declared type is not 'void' must return a value

// ✅ FIX:
template(): string {
  const html = '<div>User Form</div>';
  return html;  // Tambahkan return
}
```

**Error 3: Wrong Return Type**

```typescript
// ❌ ERROR:
template(): void {  // Salah: harus return string
  return '<div>User Form</div>';
}
// Error: Type 'string' is not assignable to type 'void'

// ✅ FIX:
template(): string {  // Benar: return string
  return '<div>User Form</div>';
}
```

**Error 4: Menggunakan Non-Global Type**

```typescript
// ❌ ERROR - Attempting to import Element:
import { Element } from './types';  // Tidak perlu!

export class UserForm {
  constructor(public parent: Element) {}
}

// ✅ FIX - Use global type:
export class UserForm {
  constructor(public parent: Element) {}  // Element already global
}
```

**Error 5: Passing Wrong Type to Constructor**

```typescript
// ❌ ERROR:
const form = new UserForm('#app');
//                        ^^^^^^^
//                        String, bukan Element

// ✅ FIX 1 - Query selector:
const appElement = document.querySelector('#app');
const form = new UserForm(appElement);

// ✅ FIX 2 - Type assertion:
const appElement = document.querySelector('#app') as Element;
const form = new UserForm(appElement);
```

### Contoh Penggunaan:

```typescript
// index.ts atau file manapun yang akan menggunakan UserForm

// 1. Get parent element dari DOM
const appElement = document.querySelector('#app');

// 2. Check jika element exists
if (appElement) {
  // 3. Create instance UserForm
  const userForm = new UserForm(appElement);

  // 4. Render (next video)
  userForm.render();
}
```

### HTML Structure yang Diharapkan:

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
  <title>TypeScript Framework</title>
</head>
<body>
  <!-- Parent element untuk UserForm -->
  <div id="app">
    <!-- UserForm HTML akan di-insert di sini -->
  </div>

  <script src="bundle.js"></script>
</body>
</html>
```

### Template Examples - Progression:

```typescript
// VERSION 1 (di video ini):
template(): string {
  return `
    <div>
      <h1>User Form</h1>
      <input />
    </div>
  `;
}

// VERSION 2 (nanti akan ditambahkan):
template(): string {
  return `
    <div>
      <h1>User Form</h1>

      <div>
        <label>Name:</label>
        <input type="text" name="name" />
      </div>

      <div>
        <label>Age:</label>
        <input type="number" name="age" />
      </div>

      <button>Save</button>
    </div>
  `;
}

// VERSION 3 (dengan model data - nanti):
template(): string {
  return `
    <div>
      <h1>Edit User</h1>

      <div>
        <label>Name:</label>
        <input type="text" name="name" value="${this.model.get('name')}" />
      </div>

      <div>
        <label>Age:</label>
        <input type="number" name="age" value="${this.model.get('age')}" />
      </div>

      <button>Save</button>
    </div>
  `;
}
```

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **UserForm Class** | View class untuk menampilkan form edit user |
| **parent Property** | Reference ke DOM element yang akan jadi container |
| **Element Type** | Global TypeScript type untuk semua HTML elements (tidak perlu import) |
| **template() Method** | Return HTML string yang mendefinisikan UI |
| **render() Method** | Insert HTML dari template() ke dalam DOM |
| **Template Literals** | Menggunakan backticks (\`) untuk multiline strings |
| **Primitive Approach** | Direct DOM manipulation, bukan Virtual DOM seperti React |

**Key Takeaways:**
1. ✅ UserForm class dibuat dengan struktur: 1 property + 2 methods
2. ✅ `parent` adalah reference ke DOM element (type: Element)
3. ✅ `Element` adalah global type di TypeScript (tidak perlu import)
4. ✅ `template()` return HTML string menggunakan backticks
5. ✅ `render()` skeleton dibuat (implementasi di next video)
6. ✅ Pendekatan primitive: direct insertion, bukan Virtual DOM
7. ✅ Template literals pakai backticks (\`), bukan single quotes (')

**Next Steps:**
- ⏳ Implementasi lengkap `render()` method
- ⏳ DOM insertion logic
- ⏳ Test di browser
- ⏳ Lihat HTML muncul di layar

---

*Video ini memperkenalkan struktur dasar UserForm class dengan parent property dan template() method. Next video akan mengimplementasikan render() method untuk menampilkan HTML ke layar.*
