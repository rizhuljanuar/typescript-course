# Kapan Gunakan Type Annotations? (Skenario 1)

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan **skenario pertama** di mana kita harus menggunakan type annotation secara manual: ketika sebuah function mengembalikan tipe `any`. Tipe `any` berarti TypeScript tidak memiliki informasi sama sekali tentang tipe data tersebut, sehingga TypeScript tidak bisa melakukan pengecekan error. Contoh konkretnya adalah `JSON.parse()` yang selalu mengembalikan `any` karena TypeScript tidak bisa menebak hasil parsing dari string JSON yang dinamis.

---

## 2. Visualisasi Konsep (Type System)

### Tabel Perbandingan: Known Type vs Any Type

| Fitur | Known Type (`string`, `number`, dll) | Any Type |
|-------|--------------------------------------|----------|
| **Error Checking** | ✅ Aktif - TypeScript bisa validasi | ❌ Tidak ada - TypeScript buta |
| **Auto Complete** | ✅ TypeScript sarankan properti yang ada | ❌ Tidak ada saran |
| **Type Safety** | ✅ Aman - error ketahuan sebelum runtime | ❌ Bahaya - error muncul di runtime |
| **Contoh** | `const speed: string = "fast";` | `const coordinates: any = JSON.parse(...);` |

### Diagram Perilaku JSON.parse()

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  BEHAVIOR JSON.parse() DENGAN INFERENCE                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  INPUT (String JSON)           OUTPUT (Ideal)        OUTPUT (TypeScript)│
│  ──────────────────           ──────────────        ───────────────────  │
│                                                                         │
│  '"false"'                     boolean               any ❌             │
│  ───────┬───┘                  ────┬────             ──┬─               │
│         │                          │                   │                │
│         ▼                          ▼                   ▼                │
│  JSON.parse('"false"')    →    false          →    (tidak terdeteksi)  │
│                                                                         │
│  '"4"'                         number                any ❌             │
│  ──┬──┘                        ───┬───               ──┬─              │
│    │                               │                   │               │
│    ▼                               ▼                   ▼               │
│  JSON.parse('"4"')         →    4              →    (tidak terdeteksi)  │
│                                                                         │
│  '{"value": 5}'               { value: number }      any ❌             │
│  ─────┬───────┘               ───────┬───────        ──┬─              │
│       │                              │                  │               │
│       ▼                              ▼                  ▼               │
│  JSON.parse('{"value":5}')   →    {value:5}      →    (tidak terdeteksi)  │
│                                                                         │
│  ═════════════════════════════════════════════════════════════════════  │
│                                                                         │
│  MASALAH:                                                              │
│  ────────────                                                          │
│  TypeScript TIDAK BISA menebak output JSON.parse() karena:             │
│  1. Input adalah string dinamis (bisa berbeda setiap saat)             │
│  2. TypeScript tidak akan membaca isi string untuk menebak output      │
│  3. Terlalu rumit untuk memprediksi semua kemungkinan                 │
│                                                                         │
│  SOLUSI TypeScript:                                                     │
│  ────────────────                                                      │
│  "Aku tidak bisa menebak, jadi aku akan return 'any' saja!"            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Diagram Masalah Tipe `any`

```
┌─────────────────────────────────────────────────────────────────────┐
│                    MASALAH DENGAN TIPE 'any'                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Known Type (string)                                               │
│  ──────────────────────                                             │
│  const speed: string = "fast";                                      │
│                                                                     │
│  speed.blahBlahBlah;                                                │
│  ───────┬───────────                                                │
│         │                                                           │
│         ▼                                                           │
│  ❌ TypeScript: "Property 'blahBlahBlah' tidak ada di type string!" │
│     (Error ketahuan SEBELUM runtime ✅)                             │
│                                                                     │
│  ═════════════════════════════════════════════════════════════════  │
│                                                                     │
│  Any Type                                                          │
│  ─────────                                                         │
│  const coordinates: any = JSON.parse('{"x":10, "y":20}');          │
│                                                                     │
│  coordinates.blahBlahBlah;                                          │
│  ───────────┬───────────                                            │
│             │                                                      │
│             ▼                                                      │
│  ⚠️ TypeScript: "Diam saja / Tidak ada error"                      │
│     (BARU error di runtime - bahaya! ❌)                            │
│                                                                     │
│  ═════════════════════════════════════════════════════════════════  │
│                                                                     │
│  KESIMPULAN:                                                        │
│  any = TypeScript buta ❌                                           │
│  Known type = TypeScript bisa bantu ✅                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### A. Skenario 1: Function yang Return `any`

**Aturan:**
> Jika sebuah function mengembalikan tipe `any`, kita harus memberikan type annotation secara manual untuk membantu TypeScript.

**Contoh Konkret: `JSON.parse()`**

```typescript
const json = '{"x":10, "y":20}';
const coordinates = JSON.parse(json);
//                  ────────────┬───────────
//                              │
//                              └─ Function ini return 'any'!
```

**Apa yang Terjadi?**
1. `JSON.parse()` menerima string JSON
2. Outputnya BISA saja: boolean, number, object, dll
3. TypeScript tidak bisa menebak outputnya
4. TypeScript memutuskan untuk return `any`

---

### B. Apa itu Tipe `any`?

**Definisi:**
- `any` adalah tipe khusus di TypeScript
- Artinya: **"TypeScript tidak punya clue sama sekali tentang tipe ini"**
- Seperti JavaScript biasa - tidak ada type safety

**Cara Mendapatkan `any`:**
```typescript
// Cara 1: Deklarasi tanpa inisialisasi (auto menjadi any)
let anything;  // anything: any

// Cara 2: Function yang return any
const result = JSON.parse('{"x":10}');  // result: any

// Cara 3: Explicit annotation (jarang dilakukan)
const data: any = 123;
```

**Kenapa `any` Itu Buruk?**
- TypeScript TIDAK BISA melakukan error checking
- Tidak ada auto-complete property yang benar
- Typo tidak ketahuan sampai runtime
- Menghilangkan semua keuntungan TypeScript

---

### C. Masalah Praktis dengan `any`

**Contoh 1: Tidak Ada Error Checking**

```typescript
// Known type - TypeScript membantu
const speed: string = "fast";
speed.blahBlahBlah;  // ❌ Error: Property 'blahBlahBlah' does not exist

// Any type - TypeScript buta
const coordinates: any = JSON.parse('{"x":10, "y":20}');
coordinates.blahBlahBlah;  // ✅ Tidak ada error! (bahaya)
// Baru error saat runtime: Cannot read property 'blahBlahBlah' of undefined
```

**Contoh 2: Tidak Ada Auto-Complete**

```typescript
const coordinates: any = JSON.parse('{"x":10, "y":20}');

// Saat ketik "coordinates."
// TypeScript TIDAK akan menyarankan property apapun
// Karena TypeScript tidak tahu ada property 'x' atau 'y'

// Bandingkan dengan:
const point: { x: number; y: number; } = { x: 10, y: 20 };
// Saat ketik "point."
// TypeScript akan menyarankan: .x, .y
```

---

### D. Kenapa JSON.parse() Return `any`?

**Masalah yang Dihadapi TypeScript:**

```typescript
// Input bisa sangat bervariasi:
JSON.parse('"false"');     // Output: boolean
JSON.parse('"4"');         // Output: number
JSON.parse('{"x":10}');    // Output: object
JSON.parse('[1,2,3]');     // Output: array
```

**Kenapa TypeScript Tidak Bisa Menebak?**
1. Input adalah string yang dinamis
2. String bisa berbeda setiap kali dijalankan
3. TypeScript tidak akan membaca isi string untuk menejak
4. Terlalu rumit untuk memprediksi semua kemungkinan

**Solusi TypeScript:**
> "Terlalu rumit untuk menebak semua kemungkinan. Aku akan return `any` saja!"

---

### E. Contoh Kode Lengkap

```typescript
// Data JSON sebagai string
const json = '{"x":10, "y":20}';

// Parsing JSON
const coordinates = JSON.parse(json);
//                  ────────────┬───────────
//                              │
//                              └─ Return any!

// Hasil: coordinates: any
// TypeScript tidak tahu bahwa ada property x dan y!

// Masalah 1: Tidak ada error checking
coordinates.blahBlah;  // Tidak error! (bahaya)

// Masalah 2: Tidak ada auto-complete
// Ketik "coordinates." → Tidak ada saran property

// Padahal sebenarnya:
console.log(coordinates);  // Output: { x: 10, y: 20 }
console.log(coordinates.x); // Output: 10
console.log(coordinates.y); // Output: 20
```

---

## 4. Bedah Kode & Error

### Contoh 1: Known Type dengan Error Checking ✅

```typescript
const speed: string = "fast";

// ✅ TypeScript membantu menangkap error
speed.toUpperCase();     // ✅ OK - property toUpperCase ada di string
speed.blahBlahBlah();    // ❌ Error: Property 'blahBlahBlah' does not exist
speed.randomMethod();    // ❌ Error: Property 'randomMethod' does not exist
```

**Penjelasan:**
- TypeScript tahu `speed` adalah string
- TypeScript tahu semua method yang ada di string
- Error ketahuan SEBELUM runtime (saat coding)

---

### Contoh 2: Any Type tanpa Error Checking ❌

```typescript
const coordinates: any = JSON.parse('{"x":10, "y":20}');

// ❌ TypeScript buta - tidak ada error
coordinates.blahBlahBlah;   // ✅ Tidak error! (padahal salah)
coordinates.randomMethod();  // ✅ Tidak error! (padahal salah)
coordinates.anything;        // ✅ Tidak error! (padahal salah)

// Baru error saat RUNTIME:
// TypeError: Cannot read properties of undefined
```

**Penjelasan:**
- TypeScript tidak tahu tipe `coordinates`
- TypeScript tidak bisa memvalidasi property
- Typo tidak ketahui sampai program dijalankan

---

### Contoh 3: Bandingkan dengan dan tanpa Annotation

```typescript
// TANPA annotation (any - bahaya)
const coordinates1 = JSON.parse('{"x":10, "y":20}');
coordinates1.wrongProperty;  // ✅ Tidak error

// DENGAN annotation (aman - akan dibahas di video berikutnya)
const coordinates2: { x: number; y: number; } = JSON.parse('{"x":10, "y":20}');
coordinates2.wrongProperty;  // ❌ Error: Property 'wrongProperty' does not exist
```

---

### Contoh 4: JSON.parse() dengan Berbagai Input

```typescript
// Semua return any!
const bool = JSON.parse('"false"');       // bool: any (padahal boolean)
const num = JSON.parse('"4"');            // num: any (padahal number)
const obj = JSON.parse('{"x":10}');       // obj: any (padahal object)
const arr = JSON.parse('[1,2,3]');        // arr: any (padahal array)

// TypeScript tidak bisa bedakan semuanya
// Semua dianggap "any" karena terlalu rumit untuk menebak
```

---

## Ringkasan

| Konsep | Penjelasan |
|--------|------------|
| **Skenario 1** | Function yang return `any` membutuhkan annotation |
| **`any` Type** | TypeScript tidak punya informasi tipe sama sekali |
| **Masalah `any`** | Tidak ada error checking, typo ketahuan di runtime |
| **Contoh Function** | `JSON.parse()` selalu return `any` |
| **Solusi** | Tambahkan annotation manual (akan dibahas video berikutnya) |

**Poin Penting:**
1. `any` adalah tipe yang berarti "TypeScript buta"
2. `JSON.parse()` return `any` karena tidak bisa menebak output
3. Dengan `any`, kita kehilangan semua keuntungan TypeScript
4. Skenario 1: Kita harus tambahkan annotation untuk function yang return `any`
5. Video berikutnya akan menjelaskan cara menambahkan annotation untuk kasus ini
