# Object Annotations dan Destructuring (Lanjutan)

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan penggunaan **type annotation pada objects** yang berisi **nested objects** dan **methods**, serta cara melakukan **destructuring dengan annotation**. Poin penting: saat destructuring dengan annotation, kita harus menulis **struktur object lengkap** pada annotation, bukan hanya tipe dari variabel destructured.

---

## 2. Visualisasi Konsep (Type System)

### Tabel: Destructuring dengan Annotation

| Skenario | Syntax Annotation | Keterangan |
|----------|-------------------|------------|
| **Destructuring tunggal** | `{ age }: { age: number }` | Mirror struktur object |
| **Destructuring multiple** | `{ age, name }: { age: number; name: string }` | Semua properti yang diambil |
| **Nested destructuring** | `{ coords: { lat, lng } }: { coords: { lat: number; lng: number } }` | Structure mengikuti nesting |

### Diagram Struktur Object Profile

```
┌─────────────────────────────────────────────────────────────────────────┐
│              STRUKTUR OBJECT PROFILE YANG kompleks                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  const profile = {                                                      │
│    name: "Alex",                                                        │
│    age: 20,                                                             │
│    coords: {                                                            │
│      lat: 0,                                                            │
│      lng: 0                                                             │
│    },                                                                   │
│    setAge(newAge: number): void {                                      │
│      this.age = newAge;                                                 │
│    }                                                                    │
│  };                                                                     │
│                                                                         │
│  Visualisasi Struktur:                                                  │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  profile                                                                │
│  └─ name: string                                                       │
│  └─ age: number                                                        │
│  └─ coords: object                                                     │
│      └─ lat: number                                                    │
│      └─ lng: number                                                    │
│  └─ setAge(): method (function)                                        │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  METHOD DI DALAM OBJECT                                                 │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  setAge(newAge: number): void {                                        │
│    this.age = newAge;                                                   │
│  }                                                                      │
│  ─────┬──────────┬───┬──────┐                                           │
│       │          │   │      │                                           │
│    Method    Argument  Return                                           │
│    name       type      type                                           │
│                                                                         │
│  Syntax sama seperti function biasa, tapi di dalam object!              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram Destructuring dengan Annotation

```
┌─────────────────────────────────────────────────────────────────────────┐
│        DESTRUCTURING DENGAN ANNOTATION: ALUR PIKIR                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  CONTOH 1: DESTRUCTURING SEDERHANA                                      │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  const profile = { age: 20, name: "Alex" };                            │
│                                                                         │
│  // Kode:                                                               │
│  const { age }: { age: number } = profile;                              │
│  ──────┬──────┘  ────────┬──────────┘                                  │
│        │                 │                                             │
│    Destructuring     Annotation                                        │
│    (ambil age)       (struktur object)                                 │
│                                                                         │
│  Pertanyaan: Kenapa tidak cukup `{ age }: number`?                     │
│  Jawaban: Karena jika destruct 2 properties dengan tipe berbeda:       │
│                                                                         │
│  const { age, name }: ??? = profile;                                    │
│        └────┬────┘                                                      │
│             │                                                          │
│             ├── age: number                                           │
│             └── name: string                                          │
│                                                                         │
│  "number" atau "string" yang dimaksud?                                  │
│  Jadi harus tulis struktur lengkap: `{ age: number; name: string }`     │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  CONTOH 2: DESTRUCTURING NESTED OBJECT                                 │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  const profile = {                                                      │
│    coords: { lat: 0, lng: 0 }                                           │
│  };                                                                     │
│                                                                         │
│  // Kode:                                                               │
│  const { coords: { lat, lng } }: { coords: { lat: number; lng: number } } = profile;│
│  ────────┬──────────────────┘  ───────────────────────────┬───────────┘  │
│          │                                                      │         │
│      Nested destructuring                                   Annotation   │
│      (ambil lat, lng dari coords)                           (mirror)      │
│                                                                         │
│  Pattern Annotation:                                                   │
│  ────────────────────────────────────────────────────────────────────  │
│  {                                                                      │
│    coords: {                                                            │
│      lat: number;                                                       │
│      lng: number;                                                       │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│  SAMA PERSIS dengan struktur object asli!                               │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  ATURAN EMAS:                                                           │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Saat destructuring dengan annotation:                                 │
│  Annotation harus MIRROR struktur object asli!                         │
│                                                                         │
│  Destructuring:    { coords: { lat, lng } }                             │
│                      ↓                                                  │
│  Annotation:      { coords: { lat: number; lng: number } }             │
│                                                                         │
│  BUKAN hanya tipe dari lat dan lng!                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Object dengan Method dan Nested Object

**Struktur Object:**
```typescript
const profile = {
  name: "Alex",
  age: 20,
  coords: {
    lat: 0,
    lng: 0
  },
  setAge(newAge: number): void {
    this.age = newAge;
  }
};
```

**Penjelasan:**
1. `name` dan `age` = properties sederhana
2. `coords` = nested object (ada di dalam profile)
3. `setAge` = method (function di dalam object)

---

### B. Method dalam Object dengan Annotation

**Syntax:**
```typescript
const objectName = {
  methodName(arg: type): returnType {
    // body
  }
};
```

**Contoh Praktis:**
```typescript
const profile = {
  age: 20,
  setAge(newAge: number): void {
    // ─────┬──────┬───┬──────┐
    //      │      │   │      │
    //   Method  Arg  Return
    //   name    type  type
    this.age = newAge;
  }
};
```

**Penjelasan:**
1. Method di dalam object menggunakan syntax ES2015
2. Tidak perlu keyword `function`
3. Annotation sama seperti function biasa
4. Gunakan `this` untuk mengakses properties object

---

### C. Destructuring Sederhana dengan Annotation

**Tanpa Annotation:**
```typescript
const profile = { age: 20, name: "Alex" };

const { age } = profile;
console.log(age);  // 20
```

**Dengan Annotation:**
```typescript
const profile = { age: 20, name: "Alex" };

const { age }: { age: number } = profile;
// ──────┬──────┘  ────────┬──────────┘
//       │                 │
//   Destructuring     Annotation
//   (ambil age)       (struktur)
console.log(age);  // 20
```

**Kenapa Harus Struktur Lengkap?**
```typescript
// Jika destruct multiple properties:
const { age, name }: ??? = profile;

// age: number
// name: string

// Tidak bisa tulis hanya ": number" atau ": string"
// Harus tulis struktur lengkap:
const { age, name }: { age: number; name: string } = profile;
```

---

### D. Destructuring Nested Object dengan Annotation

**Object Profile:**
```typescript
const profile = {
  coords: {
    lat: 0,
    lng: 0
  }
};
```

**Destructuring Nested:**
```typescript
// Tanpa annotation
const { coords: { lat, lng } } = profile;

// Dengan annotation
const { coords: { lat, lng } }: {
  coords: {
    lat: number;
    lng: number;
  }
} = profile;
```

**Penjelasan:**
1. Destructuring: `{ coords: { lat, lng } }`
2. Annotation: harus mirror struktur di atas
3. `{ coords: { lat: number; lng: number } }`
4. SAMA PERSIS dengan struktur object asli!

---

### E. Destructuring Complex dengan Annotation

**Full Object:**
```typescript
const profile = {
  name: "Alex",
  age: 20,
  coords: {
    lat: 0,
    lng: 0
  }
};
```

**Destructuring Lengkap:**
```typescript
const {
  age,
  name,
  coords: { lat, lng }
}: {
  age: number;
  name: string;
  coords: {
    lat: number;
    lng: number;
  }
} = profile;
```

**Pattern yang Konsisten:**
- Destructuring kiri: `{ age, name, coords: { lat, lng } }`
- Annotation kanan: `{ age: number; name: string; coords: { lat: number; lng: number } }`
- SAMA PERSIS struktur-nya!

---

## 4. Bedah Kode & Error

### Contoh 1: Object dengan Method ✅

```typescript
const profile = {
  age: 20,
  setAge(newAge: number): void {
    this.age = newAge;
  }
};

// Menggunakan method
console.log(profile.age);  // 20
profile.setAge(25);
console.log(profile.age);  // 25
```

---

### Contoh 2: Destructuring Sederhana ✅

```typescript
const profile = { age: 20, name: "Alex" };

const { age }: { age: number } = profile;

console.log(age);  // 20

// TypeScript tahu age adalah number
age.toFixed(2);  // ✅ "20.00"
```

---

### Contoh 3: Destructuring Multiple Properties ✅

```typescript
const profile = {
  age: 20,
  name: "Alex"
};

const { age, name }: { age: number; name: string } = profile;

console.log(age);   // 20 (number)
console.log(name);  // "Alex" (string)

// TypeScript tahu tipe masing-masing
age + 5;           // ✅ 25
name.toUpperCase(); // ✅ "ALEX"
```

---

### Contoh 4: Destructuring Nested Object ✅

```typescript
const profile = {
  coords: {
    lat: 40.7128,
    lng: -74.0060
  }
};

const { coords: { lat, lng } }: {
  coords: {
    lat: number;
    lng: number;
  }
} = profile;

console.log(lat);  // 40.7128
console.log(lng);  // -74.0060

// TypeScript tahu keduanya number
lat.toFixed(2);  // ✅ "40.71"
lng.toFixed(2);  // ✅ "-74.01"
```

---

### Contoh 5: Destructuring Semua Properties ✅

```typescript
const profile = {
  name: "Alex",
  age: 20,
  coords: {
    lat: 0,
    lng: 0
  }
};

const {
  name,
  age,
  coords: { lat, lng }
}: {
  name: string;
  age: number;
  coords: {
    lat: number;
    lng: number;
  }
} = profile;

// Semua tipe terdeteksi dengan benar
console.log(name);  // "Alex" (string)
console.log(age);   // 20 (number)
console.log(lat);   // 0 (number)
console.log(lng);   // 0 (number)
```

---

### Contoh 6: Annotation yang Salah ❌

```typescript
const profile = { age: 20, name: "Alex" };

// ❌ SALAH - Tidak mirror struktur
const { age }: number = profile;

// TypeScript Error:
// ❌ Type 'number' is not a valid annotation for destructuring
```

**Penjelasan:**
- Tidak bisa tulis hanya `: number`
- Harus tulis struktur lengkap: `{ age: number }`

---

### Contoh 7: Method Return Value ✅

```typescript
const calculator = {
  add(a: number, b: number): number {
    return a + b;
  },
  subtract(a: number, b: number): number {
    return a - b;
  }
};

// Menggunakan methods
console.log(calculator.add(5, 3));      // 8
console.log(calculator.subtract(5, 3)); // 2
```

---

### Contoh 8: Method dengan This ✅

```typescript
const counter = {
  count: 0,
  increment(): void {
    this.count++;  // Mengakses property object
  },
  getCount(): number {
    return this.count;
  }
};

console.log(counter.getCount());  // 0
counter.increment();
console.log(counter.getCount());  // 1
counter.increment();
console.log(counter.getCount());  // 2
```

---

## Ringkasan

| Konsep | Syntax | Keterangan |
|--------|--------|------------|
| **Method dalam object** | `methodName(arg: type): returnType {}` | Function di dalam object |
| **Destructuring sederhana** | `{ prop }: { prop: type }` | Mirror struktur object |
| **Destructuring multiple** | `{ p1, p2 }: { p1: type1; p2: type2 }` | Semua properti yang diambil |
| **Destructuring nested** | `{ obj: { prop } }: { obj: { prop: type } }` | Ikuti nesting object |

**Aturan Emas:**
1. ✅ Method annotation sama seperti function biasa
2. ✅ Destructuring annotation harus MIRROR struktur object
3. ✅ Annotation mencakup SEMUA properties yang didestructure
4. ❌ Jangan tulis hanya tipe variabel destructured
5. ✅ Gunakan `this` untuk mengakses properties object dalam method

**Best Practice:**
- Gunakan method annotation untuk type safety
- Saat destructuring dengan annotation, tulis struktur lengkap
- Destructuring membuat kode lebih bersih dan fokus
- Annotation pada destructuring hanya jika diperlukan (3 skenario)

**Poin Penting:**
1. Method dalam object menggunakan syntax ES2015
2. Annotation method: `(arg: type): returnType`
3. Destructuring annotation = struktur object lengkap
4. Bukan hanya tipe dari variabel yang didestructure
5. Nested destructuring = nested annotation (mirror)
6. Gunakan `this` dalam method untuk akses properties
7. TypeScript memvalidasi konsistensi annotation dengan object asli

**Ringkasan Section 4: Type Annotations dengan Functions dan Objects**
- Functions: Selalu annotate arguments dan return type
- Variables: Gunakan inference, kecuali 3 skenario
- Objects: Gunakan annotation untuk destructuring jika diperlukan
- Methods: Sama seperti functions, tapi di dalam object
- Destructuring: Annotation harus mirror struktur object
