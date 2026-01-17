# Getter Syntax Shorthand dan Initialization Order

## 1. Inti Pembahasan (TL;DR)

Instruktur menunjukkan **syntax shorthand** untuk class properties yang bisa menggantikan getter methods. Alih-alih membuat getter method `on() { return this.events.on() }`, kita bisa langsung assign property: `on = this.events.on`. Namun, trik ini **hanya berfungsi** jika properties diinisialisasi menggunakan **parameter properties** di constructor (`constructor(private events: Events)`), BUKAN di constructor body. Ini karena **order of operations** TypeScript: parameter properties di-initialize SEBELUM constructor body dijalankan.

## 2. Visualisasi Konsep

### Tabel: Getter Method vs Property Assignment

| Aspek | Getter Method (Sebelum) | Property Assignment (Sesudah) |
|-------|------------------------|-------------------------------|
| **Syntax** | `on() { return this.events.on() }` | `on = this.events.on` |
| **Jumlah Baris** | 3 baris | 1 baris |
| **Penggunaan** | `user.on('change', fn)` | `user.on('change', fn)` |
| **Performance** | Sama | Sama |

### Diagram: Initialization Order

```
ORDER OF OPERATIONS:
1. Parameter Properties: this.events = events
2. Class Body: on = this.events.on ✅
3. Constructor Body: (kode tambahan)
```

## 3. Penjelasan Detail

### Sebelum: Getter Methods

```typescript
export class Model<T extends HasId> {
  constructor(private events: Events) {}

  on(eventName: string, callback: Callback): void {
    this.events.on(eventName, callback);
  }
}
```

### Sesudah: Property Assignment

```typescript
export class Model<T extends HasId> {
  constructor(private events: Events) {}

  on = this.events.on;
}
```

### Kenapa Hanya Bisa Sekarang?

**Dulu:** Manual initialization di constructor body → shorthand tidak bisa
**Sekarang:** Parameter properties → initialization terjadi duluan

### Problem Tanpa Parameter Properties

```typescript
class Car {
  private engine: Engine;
  start = this.engine.start; // ❌ undefined!

  constructor() {
    this.engine = new Engine(); // Terlambat!
  }
}
```

### Solusi dengan Parameter Properties

```typescript
class Car {
  start = this.engine.start; // ✅ Aman!

  constructor(private engine: Engine) {}
}
```

## 4. Kode Lengkap

```typescript
export class Model<T extends HasId> {
  constructor(
    private attributes: ModelAttributes<T>,
    private events: Events,
    private sync: Sync<T>
  ) {}

  // Shorthand - 83% lebih pendek!
  on = this.events.on;
  trigger = this.events.trigger;
  get = this.attributes.get;
  set = this.attributes.set;
  fetch = this.sync.fetch;
  save = this.sync.save;
}
```

## Ringkasan

✅ Shorthand 83% lebih pendek
✅ Hanya bekerja dengan parameter properties
⚠️ Brittle - mudah break jika refactor constructor
