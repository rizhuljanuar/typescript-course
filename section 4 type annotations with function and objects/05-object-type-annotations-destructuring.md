# Object Type Annotations dan Destructuring

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan cara memberikan **type annotation pada object sebagai function argument** menggunakan object literal pattern `{ prop: type }`, dan bagaimana menggunakannya bersamaan dengan **destructuring**. Destructuring dan annotation adalah dua statement terpisah yang dipisahkan dengan titik dua (`:`) - destructuring dulu, kemudian annotation.

---

## 2. Visualisasi Konsep (Type System)

### Tabel: Object Annotation Biasa vs dengan Destructuring

| Fitur | Tanpa Destructuring | Dengan Destructuring |
|-------|---------------------|----------------------|
| **Syntax** | `(obj: { prop: type })` | `({ prop }: { prop: type })` |
| **Access** | `obj.prop` | Langsung `prop` |
| **Keuntungan** | Jelas object-nya | Lebih singkat |
| **Penggunaan** | Object banyak properties | Ambil properties tertentu |

### Diagram Object Annotation untuk Function Arguments

```
┌─────────────────────────────────────────────────────────────────────────┐
│         OBJECT TYPE ANNOTATION PADA FUNCTION ARGUMENTS                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  CONTOH DATA:                                                           │
│  ─────────────                                                          │
│  const forecast = {                                                     │
│    date: Date,                                                          │
│    weather: string                                                      │
│  };                                                                     │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  CARA 1: TANPA DESTRUCTURING                                           │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  const logWeather = (forecast: { date: Date; weather: string; }): void => {│
│    console.log(forecast.date);                                          │
│    console.log(forecast.weather);                                       │
│  };                                                                     │
│  ──────┬───────┬───┬──────────────────────────────┬─────┬───┬───┐        │
│        │       │   │                              │     │   │        │
│     const   nama   Argument                       Return =>  Body     │
│             function  (object annotation)          void               │
│                                                                         │
│  Annotation Detail:                                                     │
│  ────────────────────────────────────────────────────────────────────  │
│  forecast: { date: Date; weather: string; }                            │
│  ────┬───┬ ───┬────────────────────────────┬──┘                         │
│      │     │                              │                            │
│   Arg   Object literal dengan             │                            │
│   name  properties dan tipe-nya           │                            │
│                                         │                            │
│  Structure object:                                                      │
│  {                                                                      │
│    date: Date;        ← property dengan tipe                          │
│    weather: string;   ← property dengan tipe                          │
│  }                                                                      │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  CARA 2: DENGAN DESTRUCTURING                                          │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  const logWeather = ({ date, weather }: { date: Date; weather: string; }): void => {│
│    console.log(date);                                                   │
│    console.log(weather);                                                │
│  };                                                                     │
│  ──────┬───────┬───┬──────────────┬────┬───────────────────────────┬───┬───┐│
│        │       │   │              │    │                           │   │   ││
│     const   nama   Destructuring  :    Object annotation            Return=> Body│
│             function   properties                type                 void       │
│                                                                         │
│  Annotation Detail:                                                     │
│  ────────────────────────────────────────────────────────────────────  │
│  { date, weather }: { date: Date; weather: string; }                   │
│  ──────┬────────┘   ───┬────────────────────────────┬──┘              │
│        │               │                              │                │
│    Destructuring   : sebagai pemisah          Object annotation       │
│    properties                                (sama seperti cara 1)     │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  PERBEDAAN UTAMA:                                                       │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TANPA Destructuring:                                                   │
│  • Menerima object lengkap                                              │
│  • Access properties dengan namaObjek.namaProperty                     │
│  • console.log(forecast.date)                                          │
│                                                                         │
│  DENGAN Destructuring:                                                  │
│  • Langsung ambil properties dari object                               │
│  • Access properties langsung dengan nama                              │
│  • console.log(date)                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram Alur Destructuring + Annotation

```
┌─────────────────────────────────────────────────────────────────────────┐
│        CARA KERJA DESTRUCTURING + ANNOTATION                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SYNTAX PATTERN:                                                        │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ({ prop1, prop2 }: { prop1: type1; prop2: type2; })                  │
│   └─────┬─────┘  ────────┬───────────────┘                             │
│         │                 │                                             │
│      Destructuring     Annotation (object literal)                     │
│      properties                                                       │
│                                                                         │
│  Urutan eksekusi TypeScript:                                            │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. TypeScript baca destructuring: { date, weather }                    │
│     "Function akan destruct object dan ambil properti date & weather"   │
│                        │                                                │
│                        ▼                                                │
│  2. TypeScript baca annotation setelah :                                │
│     { date: Date; weather: string; }                                    │
│     "Object yang didestruct harus punya date (Date) & weather (string)" │
│                        │                                                │
│                        ▼                                                │
│  3. TypeScript validasi object yang dilewatkan:                         │
│     - Harus punya property date dengan tipe Date                        │
│     - Harus punya property weather dengan tipe string                   │
│     - Properties lain diabaikan                                         │
│                        │                                                │
│                        ▼                                                │
│  4. Function bisa langsung gunakan date dan weather tanpa namaObjek    │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  CONTOH PERBANDINGAN:                                                   │
│  ────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  // Object yang akan dilewatkan                                         │
│  const todaysWeather = {                                                │
│    date: new Date(),                                                    │
│    weather: "Sunny",                                                    │
│    humidity: 65,      ← Property extra                                 │
│    wind: 10            ← Property extra                                 │
│  };                                                                     │
│                                                                         │
│  // CARA 1: Tanpa destructuring                                        │
│  const log1 = (forecast: { date: Date; weather: string; }): void => {  │
│    console.log(forecast.date);     // ✅ new Date()                    │
│    console.log(forecast.weather); // ✅ "Sunny"                        │
│    // forecast.humidity tidak accessible (tidak dideklarasikan)        │
│  };                                                                     │
│                                                                         │
│  // CARA 2: Dengan destructuring                                        │
│  const log2 = ({ date, weather }: { date: Date; weather: string; }): void => {│
│    console.log(date);     // ✅ new Date()                             │
│    console.log(weather); // ✅ "Sunny"                                 │
│    // humidity dan wind tidak diambil                                  │
│  };                                                                     │
│                                                                         │
│  // Keduanya sama-sama valid!                                          │
│  log1(todaysWeather);                                                   │
│  log2(todaysWeather);                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Object Type Annotation untuk Function Arguments

**Syntax Dasar:**
```typescript
function namaFunction(arg: { prop1: type1; prop2: type2; }): returnType {
  // body
}
```

**Contoh Praktis:**
```typescript
const forecast = {
  date: new Date(),
  weather: "Sunny"
};

// Function dengan object annotation
const logWeather = (forecast: { date: Date; weather: string; }): void => {
  console.log(forecast.date);
  console.log(forecast.weather);
};
```

**Penjelasan:**
1. Argument `forecast` akan menerima object
2. Object harus punya property `date` dengan tipe `Date`
3. Object harus punya property `weather` dengan tipe `string`
4. Return `void` karena tidak return value
5. Access properties dengan `forecast.propertyName`

---

### B. Destructuring pada Function Arguments

**Syntax JavaScript (ES2015):**
```typescript
// Tanpa annotation (JavaScript murni)
const logWeather = ({ date, weather }) => {
  console.log(date);
  console.log(weather);
};
```

**Dengan TypeScript Annotation:**
```typescript
const logWeather = ({ date, weather }: { date: Date; weather: string; }): void => {
  console.log(date);
  console.log(weather);
};
```

**Penjelasan Penting:**
> **Destructuring dan annotation adalah dua statement terpisah!**

**Struktur:**
```
({ prop1, prop2 }: { prop1: type1; prop2: type2; })
 └─────┬─────┘   └───────┬───────────────┘
       │                 │
    Destructuring     Annotation
    (properties)      (object literal)
```

---

### C. Aturan Destructuring + Annotation

**Poin Kunci:**
1. Destructuring dulu, kemudian annotation
2. Dipisahkan dengan titik dua (`:`)
3. Annotation menggunakan object literal pattern
4. Properties di destructuring harus cocok dengan annotation

**Contoh Benar:**
```typescript
// ✅ BENAR - Destructuring dan annotation terpisah
const log = ({ name, age }: { name: string; age: number }): void => {
  console.log(name, age);
};
```

**Contoh Salah (Jangan Dilakukan):**
```typescript
// ❌ SALAH - Jangan gabung destructuring dengan annotation
const log = ({ name: string, age: number }): void => {
  // Ini akan menyebabkan name di-rename menjadi 'string'!
};
```

---

### D. Keuntungan Destructuring dengan Annotation

**Lebih Singkat:**
```typescript
// Tanpa destructuring
const log1 = (forecast: { date: Date; weather: string; }): void => {
  console.log(forecast.date);
  console.log(forecast.weather);
};

// Dengan destructuring
const log2 = ({ date, weather }: { date: Date; weather: string; }): void => {
  console.log(date);      // Lebih pendek!
  console.log(weather);   // Lebih jelas!
};
```

**Lebih Fokus:**
```typescript
// Destructuring memperjelas apa yang digunakan
const log = ({ date, weather }: { date: Date; weather: string; }): void => {
  // Jelas: hanya menggunakan date dan weather
  console.log(date, weather);
};
```

---

### E. Multiple Properties dengan Destructuring

**Contoh Complex:**
```typescript
const user = {
  name: "John",
  age: 30,
  email: "john@example.com",
  address: {
    street: "123 Main St",
    city: "NYC"
  }
};

// Ambil hanya beberapa properties
const printUser = ({ name, age, address }: {
  name: string;
  age: number;
  address: { street: string; city: string; }
}): void => {
  console.log(`${name} is ${age} years old`);
  console.log(`Lives at ${address.street}, ${address.city}`);
};
```

---

## 4. Bedah Kode & Error

### Contoh 1: Object Annotation Tanpa Destructuring ✅

```typescript
const forecast = {
  date: new Date(),
  weather: "Sunny"
};

const logWeather = (forecast: { date: Date; weather: string; }): void => {
  console.log(forecast.date);     // new Date()
  console.log(forecast.weather);  // "Sunny"
};

logWeather(forecast);  // ✅ Works!
```

---

### Contoh 2: Object Annotation dengan Destructuring ✅

```typescript
const forecast = {
  date: new Date(),
  weather: "Sunny"
};

const logWeather = ({ date, weather }: { date: Date; weather: string; }): void => {
  console.log(date);     // new Date()
  console.log(weather);  // "Sunny"
};

logWeather(forecast);  // ✅ Works!
```

---

### Contoh 3: Object yang Salah ❌

```typescript
const forecast = {
  date: new Date(),
  weather: "Sunny"
};

const logWeather = ({ date, weather }: { date: Date; weather: string; }): void => {
  console.log(date);
  console.log(weather);
};

// ❌ Salah - property tidak cocok
const wrongForecast = {
  date: new Date(),
  temperature: 25  // 'weather' tidak ada!
};

logWeather(wrongForecast);
// TypeScript Error:
// ❌ Property 'weather' is missing
```

---

### Contoh 4: Property Extra pada Object ✅

```typescript
const logWeather = ({ date, weather }: { date: Date; weather: string; }): void => {
  console.log(date, weather);
};

// ✅ OK - property extra diperbolehkan
const forecast = {
  date: new Date(),
  weather: "Sunny",
  humidity: 65,    // ← Property extra (tidak masalah)
  wind: 10         // ← Property extra (tidak masalah)
};

logWeather(forecast);  // ✅ Works!
// humidity dan wind diabaikan
```

---

### Contoh 5: Destructuring dengan Alias ❌

```typescript
// ⚠️ Hati-hati! Ini bukan annotation
const log = ({ name: username }: { name: string }): void => {
  // username adalah alias untuk name
  console.log(username);
};

// Annotation yang benar:
const log = ({ name }: { name: string }): void => {
  console.log(name);
};
```

**Penjelasan:**
- `{ name: username }` adalah destructuring dengan alias (rename)
- Bukan type annotation!
- Annotation tetap di luar: `: { name: string }`

---

### Contoh 6: Nested Object Destructuring ✅

```typescript
const user = {
  name: "John",
  address: {
    city: "NYC",
    zip: "10001"
  }
};

const logUser = ({ name, address }: {
  name: string;
  address: { city: string; zip: string; }
}): void => {
  console.log(name);           // "John"
  console.log(address.city);   // "NYC"
  console.log(address.zip);    // "10001"
};

logUser(user);  // ✅ Works!
```

---

### Contoh 7: Return Object dari Function ✅

```typescript
const createForecast = (date: Date, weather: string): { date: Date; weather: string; } => {
  return { date, weather };
};

const forecast = createForecast(new Date(), "Sunny");
console.log(forecast.date);     // new Date()
console.log(forecast.weather);  // "Sunny"
```

---

## Ringkasan

| Konsep | Syntax | Keterangan |
|--------|--------|------------|
| **Object Annotation** | `(arg: { prop: type })` | Annotasi object sebagai argument |
| **Destructuring + Annotation** | `({ prop }: { prop: type })` | Destructuring dengan annotation terpisah |
| **Nested Object** | `{ prop: { nested: type } }` | Object di dalam object |
| **Property Extra** | Diperbolehkan | Object boleh punya properties lain |

**Aturan Emas:**
1. ✅ Object annotation gunakan pattern `{ prop: type }`
2. ✅ Destructuring dan annotation dipisahkan dengan `:`
3. ✅ Properties di destructuring harus cocok dengan annotation
4. ⚠️ Jangan gabung destructuring alias dengan annotation
5. ✅ Property extra pada object diperbolehkan

**Best Practice:**
- Gunakan destructuring untuk memperjelas dependencies
- Tulis annotation secara eksplisit untuk clarity
- Pisahkan destructuring dan annotation dengan jelas
- Gunakan destructuring hanya untuk properties yang dibutuhkan

**Poin Penting:**
1. Object annotation menggunakan kurung kurawal `{}`
2. Setiap property diberi tipe: `prop: type`
3. Destructuring dan annotation adalah dua statement terpisah
4. Destructuring dulu, annotation setelahnya (dipisah `:`)
5. Properties yang tidak didestruct tetap ada di object asli
6. Type checking hanya untuk properties yang dideklarasikan di annotation
