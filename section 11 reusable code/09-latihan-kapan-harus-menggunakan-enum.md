# Latihan: Kapan Harus Menggunakan Enum?

## 1. Inti Pembahasan (TL;DR)
Kita belajar kapan harus menggunakan Enum dengan prinsip: **Small, Fixed Set of Values yang Diketahui saat Compile-Time**. Enum dipakai ketika kita TAHU semua nilai saat menulis kode (bukan dari runtime/network request). Instructor memberikan 6 contoh skenario untuk latihan: Primary Colors (✅ enum), Netflix Categories (❌), Blog Post Titles (❌), Drink Sizes (✅ enum), Years since 1750 (❌ terlalu banyak), Text Message Status (✅ enum).

---

## 2. Visualisasi Konsep (Prinsip Enum)

### Aturan Utama Penggunaan Enum

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              KAPAN GUNAKAN ENUM? (3 SYARAT)                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SYARAT 1: SMALL SET                                                       │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Jumlah nilai harus KECIL (biasanya ≤ 10-15 nilai)                │      │
│   │                                                                  │      │
│   │  ✅ GOOD: Primary Colors (3 nilai)                               │      │
│   │  ✅ GOOD: Drink Sizes (3 nilai: Small, Medium, Large)            │      │
│   │  ❌ BAD: Years since 1750 (275+ nilai - terlalu banyak!)         │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   SYARAT 2: FIXED SET                                                       │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Set nilai yang TETAP, tidak berubah-ubah                        │      │
│   │                                                                  │      │
│   │  ✅ GOOD: Text Message Status (Unread, Read, Sent)              │      │
│   │  ❌ BAD: Netflix Categories (selalu bertambah setiap hari)       │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   SYARAT 3: COMPILE-TIME KNOWLEDGE                                          │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  Kita TAHU semua nilai SAAT MENULIS KODE                         │      │
│   │  Bukan saat runtime (dari network request, database, dll)       │      │
│   │                                                                  │      │
│   │  ✅ GOOD: Match Results (Home, Away, Draw) - kita tahu dari CSV  │      │
│   │  ❌ BAD: Blog Post Titles - harus fetch dari API dulu           │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Enum vs Object vs Runtime Data

```
┌─────────────────────────────────────────────────────────────────────────────┐
│           PERBANDINGAN: ENUM vs RUNTIME DATA                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ENUM (COMPILE-TIME):                                                      │
│   ┌─────────────────────────────────────────────────────────────────┐     │
│   │  enum DrinkSize { Small, Medium, Large }                        │     │
│   │                                                                  │     │
│   │  Kita TAHU semua nilai saat menulis kode                         │     │
│   │  Nilai tidak berubah saat runtime                                │     │
│   └─────────────────────────────────────────────────────────────────┘     │
│                                  ✅                                          │
│                                                                             │
│   RUNTIME DATA (DYNAMIC):                                                   │
│   ┌─────────────────────────────────────────────────────────────────┐     │
│   │  const categories = await fetchNetflixCategories();             │     │
│   │  // ['Action', 'Comedy', 'Drama', 'Horror', ...]                │     │
│   │                                                                  │     │
│   │  Kita TIDAK TAHU nilai saat menulis kode                         │     │
│   │  Nilai bisa berubah setiap saat                                   │     │
│   │  Harus fetch dulu dari API saat runtime                          │     │
│   └─────────────────────────────────────────────────────────────────┘     │
│                                  ❌ Tidak pakai enum!                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Enum vs Regular Object (JavaScript)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              ENUM vs OBJECT - APA BEDANYA DI RUNTIME?                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   TYPESCRIPT (SOURCE CODE):                                                │
│   ┌─────────────────────────────────────────────────────────────────┐     │
│   │  enum MatchResult {                                             │     │
│   │    HomeWin = 'H',                                               │     │
│   │    AwayWin = 'A',                                               │     │
│   │    Draw = 'D'                                                   │     │
│   │  }                                                               │     │
│   └─────────────────────────────────────────────────────────────────┘     │
│                                  │                                         │
│                                  ▼ Compile                                 │
│                                                                             │
│   JAVASCRIPT (COMPILED):                                                   │
│   ┌─────────────────────────────────────────────────────────────────┐     │
│   │  var MatchResult;                                                │     │
│   │  (function (MatchResult) {                                       │     │
│   │    MatchResult["HomeWin"] = "H";                                 │     │
│   │    MatchResult["AwayWin"] = "A";                                 │     │
│   │    MatchResult["Draw"] = "D";                                    │     │
│   │  })(MatchResult || (MatchResult = {}));                          │     │
│   │                                                                  │     │
│   │  // Ini adalah OBJECT biasa di JavaScript!                       │     │
│   └─────────────────────────────────────────────────────────────────┘     │
│                                                                             │
│   KESIMPULAN:                                                             │
│   Di TypeScript: Enum untuk signaling                                    │
│   Di JavaScript: Enum menjadi object biasa                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📝 **Syntax Enum: Dengan dan Tanpa Nilai**

Instructor menunjukkan dua cara menulis enum:

#### Cara 1: Enum dengan Nilai (String Assignment)

```typescript
enum MatchResult {
  HomeWin = 'H',
  AwayWin = 'A',
  Draw = 'D'
}

// Penggunaan
console.log(MatchResult.HomeWin);  // Output: 'H'
console.log(MatchResult.Draw);     // Output: 'D'
```

#### Cara 2: Enum Tanpa Nilai (Auto-increment)

```typescript
enum Priority {
  Low,      // Auto: 0
  Medium,   // Auto: 1
  High      // Auto: 2
}

// Penggunaan
console.log(Priority.Low);     // Output: 0
console.log(Priority.Medium);  // Output: 1
console.log(Priority.High);    // Output: 2
```

**Penjelasan Auto-increment:**
- Tanpa assignment, enum akan pakai angka (bukan string)
- Nilai dimulai dari 0, lalu increment 1 untuk setiap member
- Ini default behavior dari TypeScript

**Kenapa instructor menunjukkan ini?**
- Untuk memberi tahu bahwa enum TANPA nilai juga mungkin
- Untuk video berikutnya, akan ada contoh penggunaannya

### 🔍 **Enum di Compile-Time: Menjadi Object**

Sangat penting untuk dipahami: **Enum di TypeScript = Object di JavaScript**

**TypeScript:**
```typescript
enum MatchResult {
  HomeWin = 'H',
  AwayWin = 'A',
  Draw = 'D'
}
```

**JavaScript (setelah compile):**
```javascript
var MatchResult;
(function (MatchResult) {
    MatchResult["HomeWin"] = "H";
    MatchResult["AwayWin"] = "A";
    MatchResult["Draw"] = "D";
})(MatchResult || (MatchResult = {}));
```

**Artinya:**
- Tidak ada "magic" di runtime
- Enum hanyalah **syntax sugar** di TypeScript
- Tujuannya: **Signaling** di compile-time, bukan fitur runtime

### 🎯 **Tujuan Utama Enum: Signaling, Bukan Performance**

Instructor menekankan berulang kali:

> "The entire goal of an enum is just to signal to other engineers that these are all very closely related values."

**Tidak ada advantage dari sisi:**
- ❌ Performance (sama seperti object)
- ❌ Runtime behavior (sama seperti object)
- ❌ TypeScript compiler features (hanya type annotation)

**Semua advantage ada di sisi:**
- ✅ **Code readability** (engineer lain langsung paham)
- ✅ **Code maintainability** (jelas tujuannya)
- ✅ **Type safety** (membuat type baru)

### 📚 **Prinsip: Compile-Time Knowledge**

**Pertanyaan Kunci:** Kapan kita TAHU semua nilai?

**Scenario 1: Kita TAHU saat compile-time (✅ Pakai Enum)**
```typescript
// Primary colors - kita TAHU saat menulis kode
enum PrimaryColor {
  Red = 'red',
  Yellow = 'yellow',
  Blue = 'blue'
}
```

**Scenario 2: Kita TIDAK TAHU sampai runtime (❌ Jangan Pakai Enum)**
```typescript
// Netflix categories - kita TIDAK TAHU saat menulis kode
// Harus fetch dari API dulu!
const categories = await fetchNetflixCategories();
// ['Action', 'Comedy', 'Drama', ...] - baru tahu saat runtime
```

**Kenapa compile-time knowledge penting?**
- Enum adalah **compile-time construct**
- Tidak bisa menambah member saat runtime
- Semua member harus ditulis manual saat coding

---

## 4. Bedah Kode & Latihan

### A. Latihan: 6 Scenario untuk Diputuskan

Instructor memberikan 6 scenario untuk latihan. Mari kita bahas satu per satu:

#### Scenario 1: Primary Colors on Color Picker

```typescript
// Primary Colors: Red, Yellow, Blue
enum PrimaryColor {
  Red = 'red',
  Yellow = 'yellow',
  Blue = 'blue'
}
```

**Analisis:**
- ✅ Small set: Hanya 3 nilai
- ✅ Fixed set: Tidak berubah-ubah
- ✅ Compile-time knowledge: Kita TAHU primary colors saat menulis kode

**Keputusan:** ✅ **YA, gunakan enum!**

---

#### Scenario 2: Movie Categories on Netflix

```typescript
// Netflix Categories: Action, Comedy, Drama, Horror, Thriller, ...
// Categories baru ditambahkan setiap hari!
```

**Analisis:**
- ❌ Not fixed: Categories selalu berubah
- ❌ No compile-time knowledge: Kita TIDAK TAHU semua categories saat menulis kode
- ❌ Must fetch from API: Butuh network request untuk tahu categories

**Keputusan:** ❌ **TIDAK, jangan gunakan enum!**

**Kode yang benar:**
```typescript
// Fetch dari API saat runtime
interface NetflixCategory {
  id: string;
  name: string;
}

const categories: NetflixCategory[] = await fetchNetflixCategories();
// Data dinamis, bukan enum
```

---

#### Scenario 3: Blog Post Titles by User

```typescript
// Blog post titles dari user: "Hello World", "My First Post", ...
// Tiap user punya postingan berbeda, jumlahnya tidak terbatas
```

**Analisis:**
- ❌ Not small set: Bisa ratusan atau ribuan judul
- ❌ Not fixed: User bisa bikin post baru setiap saat
- ❌ No compile-time knowledge: Kita TIDAK TAHU judul saat menulis kode
- ❌ Must fetch from database: Butuh query untuk ambil semua postingan user

**Keputusan:** ❌ **TIDAK, jangan gunakan enum!**

**Kode yang benar:**
```typescript
interface BlogPost {
  id: string;
  title: string;
  authorId: string;
}

// Fetch dari database
const userPosts: BlogPost[] = await fetchUserPosts(userId);
// Data dinamis dari database
```

---

#### Scenario 4: Drink Sizes on Ordering Menu

```typescript
// Drink Sizes: Small, Medium, Large
enum DrinkSize {
  Small = 'small',
  Medium = 'medium',
  Large = 'large'
}
```

**Analisis:**
- ✅ Small set: Hanya 3 nilai
- ✅ Fixed set: Ukuran minuman standar
- ✅ Compile-time knowledge: Kita TAHU ukuran standar saat menulis kode

**Keputusan:** ✅ **YA, gunakan enum!**

---

#### Scenario 5: All Years Since 1750

```typescript
// Years: 1750, 1751, 1752, ..., 2024, 2025, ...
// Itu 275+ tahun! Terlalu banyak untuk enum
```

**Analisis:**
- ✅ Fixed set: Tahun-tahun ini tidak berubah
- ✅ Compile-time knowledge: Kita TAHU semua tahun sejak 1750
- ❌ **NOT small set**: 275+ nilai adalah TERLALU BANYAK untuk enum!

**Keputusan:** ❌ **TIDAK, jangan gunakan enum!**

**Alasan:**
- Enum untuk small set (≤ 10-15 nilai)
- 275 nilai terlalu banyak untuk di-maintain
- Lebih baik pakai `type` dengan number saja

**Kode yang benar:**
```typescript
// Type untuk tahun, bukan enum
type YearSince1750 = number;  // 1750 - infinity

// Atau dengan validation
function isValidYear(year: number): boolean {
  return year >= 1750 && year <= new Date().getFullYear();
}
```

---

#### Scenario 6: Read Status of Text Message

```typescript
// Text Message Status: Unread, Read, Sent, Failed
enum MessageStatus {
  Unread = 'unread',
  Read = 'read',
  Sent = 'sent',
  Failed = 'failed'
}
```

**Analisis:**
- ✅ Small set: Hanya 4 nilai
- ✅ Fixed set: Status pesan standar
- ✅ Compile-time knowledge: Kita TAHU status yang mungkin saat menulis kode

**Keputusan:** ✅ **YA, gunakan enum!**

---

### B. Summary Table: 6 Scenarios

| Scenario | Small Set? | Fixed Set? | Compile-time Knowledge? | Gunakan Enum? |
|----------|------------|------------|------------------------|---------------|
| **Primary Colors** | ✅ (3) | ✅ | ✅ | ✅ YA |
| **Netflix Categories** | ✅ | ❌ (berubah) | ❌ | ❌ Tidak |
| **Blog Post Titles** | ❌ (banyak) | ❌ | ❌ | ❌ Tidak |
| **Drink Sizes** | ✅ (3) | ✅ | ✅ | ✅ YA |
| **Years since 1750** | ❌ (275+) | ✅ | ✅ | ❌ Tidak |
| **Text Message Status** | ✅ (4) | ✅ | ✅ | ✅ YA |

---

## 5. Best Practices & Anti-Patterns

### ✅ DO: Gunakan Enum untuk...

```typescript
// 1. Status/State dengan fixed outcomes
enum OrderStatus {
  Pending = 'pending',
  Processing = 'processing',
  Shipped = 'shipped',
  Delivered = 'delivered',
  Cancelled = 'cancelled'
}

// 2. Directions dengan fixed set
enum Direction {
  North = 'north',
  South = 'south',
  East = 'east',
  West = 'west'
}

// 3. Days of week
enum DayOfWeek {
  Monday = 'monday',
  Tuesday = 'tuesday',
  Wednesday = 'wednesday',
  Thursday = 'thursday',
  Friday = 'friday',
  Saturday = 'saturday',
  Sunday = 'sunday'
}

// 4. Match outcomes (seperti proyek kita)
enum MatchResult {
  HomeWin = 'H',
  AwayWin = 'A',
  Draw = 'D'
}
```

### ❌ DON'T: Jangan Gunakan Enum untuk...

```typescript
// 1. Data yang harus fetch dari API/database
// ❌ SALAH
enum NetflixCategory {
  Action = 'action',
  Comedy = 'comedy',
  // Categories ini berubah setiap hari!
}
// ✅ BENAR: Interface + fetch
interface NetflixCategory {
  id: string;
  name: string;
}

// 2. User-generated content
// ❌ SALAH
enum BlogPostTitle {
  MyFirstPost = 'My First Post',
  Hello = 'Hello',
  // User bisa bikin judul apapun!
}
// ✅ BENAR: Interface + database
interface BlogPost {
  id: string;
  title: string;  // String bebas
}

// 3. Large sets (>15 values)
// ❌ SALAH
enum AllYearsSince1750 {
  Year1750 = 1750,
  Year1751 = 1751,
  Year1752 = 1752,
  // ... 275+ nilai!
}
// ✅ BENAR: Type dengan validation
type Year = number;
function isValidYear(y: number): boolean {
  return y >= 1750 && y <= new Date().getFullYear();
}
```

---

## 6. Kesimpulan

### Inti Pembelajaran

1. **Enum = Signaling**, bukan performance enhancement
2. **3 Syarat:** Small set, Fixed set, Compile-time knowledge
3. **Tidak ada magic** di runtime - enum jadi object biasa di JavaScript
4. **Gunakan dengan bijak** - jangan terlalu sering, hanya saat tepat

### Pengalaman Instructor

> "This is definitely one of those features of TypeScript where I don't really expect you will be using it that often."

Enum adalah fitur yang **spesifik** dan **jarang dipakai**, tapi penting untuk diketahui ketika situasinya tepat.

**Status:** ✅ Latihan selesai - Kita sekarang paham kapan harus menggunakan enum! Selanjutnya: kembali ke proyek analisis sepak bola dan terus refactoring.
