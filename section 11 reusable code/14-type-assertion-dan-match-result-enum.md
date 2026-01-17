# Type Assertion dan MatchResult Enum

## 1. Inti Pembahasan (TL;DR)
Kita menyelesaikan konversi MatchResult string ke enum dengan **Type Assertion**. Karena `MatchResult` enum ada di `index.ts`, kita memindahkannya ke file terpisah (`MatchResult.ts`) agar bisa di-import di mana saja. Type Assertion (`as MatchResult`) digunakan untuk memberitahu TypeScript bahwa string "H", "A", atau "D" adalah salah satu nilai dari enum MatchResult. Ini adalah cara kita mengambil alih inferensi tipe otomatis TypeScript.

---

## 2. Visualisasi Konsep (Type Assertion)

### Masalah: String vs Enum Type

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         MASALAH: STRING TIDAK DIKENAL SEBAGAI ENUM                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   DATA DARI CSV:                                                           │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  ["28/10/2018", "Man United", "Chelsea", "2", "1", "H", "M Arteta"]   │      │
│   │                                                             │      │
│   │  row[5] = "H"  ← TypeScript hanya tahu ini STRING, bukan enum! │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   MATCHRESULT ENUM:                                                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  enum MatchResult {                                             │      │
│   │    HomeWin = "H",                                               │      │
│   │    AwayWin = "A",                                               │      │
│   │    Draw = "D"                                                   │      │
│   │  }                                                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   ❌ MASALAH:                                                              │
│   TypeScript melihat row[5] sebagai string, bukan MatchResult enum          │
│   Type safety hilang!                                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Solusi: Type Assertion

```
┌─────────────────────────────────────────────────────────────────────────────┐
│            SOLUSI: TYPE ASSERTION                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SEBELUM TYPE ASSERTION:                                                  │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  row[5]  → TypeScript: "H" adalah string                        │      │
│   │           → Tidak ada koneksi ke MatchResult enum               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   SESUDAH TYPE ASSERTION:                                                  │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  row[5] as MatchResult  → TypeScript: "H" adalah MatchResult    │      │
│   │                          → Type safety aktif kembali!            │      │
│   │                          → Hanya bisa "H", "A", atau "D"         │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   CARA KERJA TYPE ASSERTION:                                               │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                  │      │
│   │  Syntax: value as Type                                          │      │
│   │                                                                  │      │
│   │  row[5] as MatchResult                                          │      │
│   │   │      │                                                    │      │
│   │   │      └─→ Tipe yang kita ingin pakai (override)            │      │
│   │   │                                                            │      │
│   │   └──────→ Nilai yang ingin di-override type-nya               │      │
│   │                                                                  │      │
│   │  Hasil: TypeScript percaya bahwa row[5] adalah MatchResult     │      │
│   │                                                                  │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Struktur File: MatchResult.ts

```
┌─────────────────────────────────────────────────────────────────────────────┐
│         REFACTOR: MEMINDAH ENUM KE FILE TERPISAH                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SEBELUM (Enum di index.ts):                                              │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  // src/index.ts                                                │      │
│   │                                                                  │      │
│   │  enum MatchResult {                                             │      │
│   │    HomeWin = "H",                                               │      │
│   │    AwayWin = "A",                                               │      │
│   │    Draw = "D"                                                   │      │
│   │  }                                                               │      │
│   │                                                                  │      │
│   │  // Menggunakan enum                                            │      │
│   │  const result: MatchResult = ...;                                │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   SESUDAH (Enum di MatchResult.ts):                                        │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  // src/MatchResult.ts  ← FILE BARU!                           │      │
│   │                                                                  │      │
│   │  export enum MatchResult {                                       │      │
│   │    HomeWin = "H",                                               │      │
│   │    AwayWin = "A",                                               │      │
│   │    Draw = "D"                                                   │      │
│   │  }                                                               │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   IMPORT DI SEMUA FILE:                                                    │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │  // src/index.ts                                                │      │
│   │  import { MatchResult } from './MatchResult';                   │      │
│   │                                                                  │      │
│   │  // src/CsvFileReader.ts                                        │      │
│   │  import { MatchResult } from './MatchResult';                   │      │
│   │                                                                  │      │
│   │  // Bisa di-import di file lain juga!                           │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   KENAPA FILE TERPISAH?                                                    │
│   ✅ Bisa di-import di banyak file (reusable)                             │
│   ✅ Tidak terikat ke index.ts (convention: jangan export dari index.ts)  │
│   ✅ Lebih mudah di-maintain dan di-test                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Masalah: Enum Tidak Bisa Di-Import**

**Dari Transkrip:**
> "So we currently have a string which is good, but we need to tell TypeScript that this string is going to be one of the possible values from our match result enum. In order to do that, we need to get access to the match result enum or that type inside of our CSV file reader. Currently that enum is defined inside of our index file."

**Masalah:**
- `MatchResult` enum ada di `index.ts`
- `CsvFileReader` butuh akses ke enum ini
- Tidak bisa import karena enum tidak di-export

**Solusi:**
Pindahkan enum ke file terpisah!

### 🏗️ **Step 1: Buat File MatchResult.ts**

**Dari Transkrip:**
> "So to fix this, I think we should move the enum definition into a new separate file. We can then import this enum into any other file inside of our project. Let's do that refactor right now. Inside of CRC, I'm going to make a new file called Match Results."

```typescript
// src/MatchResult.ts
export enum MatchResult {
  HomeWin = "H",
  AwayWin = "A",
  Draw = "D"
}
```

**Penjelasan:**
- File baru bernama `MatchResult.ts`
- Enum di-export agar bisa di-import di file lain
- Isi enum sama seperti sebelumnya

### ✂️ **Step 2: Pindahkan Enum dari index.ts**

**Dari Transkrip:**
> "I'll then go back over to index points. I'm going to cut the enum out of here. And then I'll paste it into match results."

**Sebelum (di index.ts):**
```typescript
// src/index.ts
enum MatchResult {
  HomeWin = "H",
  AwayWin = "A",
  Draw = "D"
}

const reader = new CsvFileReader('football.csv');
// ...
```

**Sesudah (di MatchResult.ts):**
```typescript
// src/MatchResult.ts
export enum MatchResult {
  HomeWin = "H",
  AwayWin = "A",
  Draw = "D"
}
```

### 📥 **Step 3: Import Enum di index.ts**

**Dari Transkrip:**
> "Over inside of indexes. I will import match result. From match result."

```typescript
// src/index.ts
import { MatchResult } from './MatchResult';
// Enum sekarang di-import, bukan defined di sini

const reader = new CsvFileReader('football.csv');
// ...
```

### 📥 **Step 4: Import Enum di CsvFileReader.ts**

**Dari Transkrip:**
> "And then I'll do the same thing inside of CSV file reader as well. So at the very top I will import match result. Rum match result."

```typescript
// src/CsvFileReader.ts
import fs from 'fs';
import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';  // ← Import enum

export class CsvFileReader {
  data: string[][] = [];
  constructor(public filename: string) {}

  read(): void {
    // ...
  }
}
```

### 🎯 **Step 5: Gunakan Type Assertion untuk MatchResult**

**Dari Transkrip:**
> "So we're going to take row at five, which you will recall is the match result. So like this string right here. So what we are trying to do right now is tell TypeScript that this string is going to be one of the possible values inside of the match result enum. To do so we're going to find row at five right here and then say as match result."

```typescript
// src/CsvFileReader.ts
read(): void {
  this.data = fs
    .readFileSync(this.filename, { encoding: 'utf-8' })
    .split('\n')
    .map((row: string): string[] => row.split(','))
    .map((row: string[]): any[] => {
      return [
        dateStringToDate(row[0]),  // Date object
        row[1],                    // Home Team (string)
        row[2],                    // Away Team (string)
        parseInt(row[3]),          // Home Goals (number)
        parseInt(row[4]),          // Away Goals (number)
        row[5] as MatchResult,     // ← TYPE ASSERTION!
        row[6]                     // Referee (string)
      ];
    });
}
```

### 💡 **Konsep: Type Assertion**

**Dari Transkrip:**
> "So this is what is known as a type assertion. A type assertion is where you and I, as the developers, are trying to override type scripts, default behavior or kind of tell TypeScript that, hey, we know what is going on here."

**Definisi:**
Type Assertion adalah cara untuk memberitahu TypeScript: "Percayalah, saya lebih tahu tipe dari nilai ini daripada inferensi otomatis Anda."

**Kenapa Perlu?**
- TypeScript hanya tahu `row[5]` adalah string
- Kita tahu `row[5]` adalah salah satu nilai dari `MatchResult` enum
- Type assertion memungkinkan kita meng-override inferensi TypeScript

**Dari Transkrip:**
> "So at present, TypeScript only knows that row at five is a string. We need to override that behavior and we need to tell TypeScript, hey, believe us, trust us. We're the developers. We know what's going on here. We want you, TypeScript, to consider row at five as one of the possible values out of that enum."

### 🔍 **Analogi Type Assertion**

**Tanpa Type Assertion:**
```typescript
const result = row[5];  // TypeScript: "Hmm, ini string"
// result = "H"
// TypeScript hanya tahu ini string, tidak ada koneksi ke MatchResult
```

**Dengan Type Assertion:**
```typescript
const result = row[5] as MatchResult;  // TypeScript: "Oh, ini MatchResult!"
// result = "H"
// TypeScript sekarang tahu ini adalah salah satu nilai dari MatchResult enum
// result === MatchResult.HomeWin ✅
```

### 📝 **Step 6: Tambahkan Referee (String)**

**Dari Transkrip:**
> "So now the very last value we have to work with is the referee, which we're just going to leave as a string. All right. So the very last value inside of here will be row at six."

```typescript
// src/CsvFileReader.ts
.map((row: string[]): any[] => {
  return [
    dateStringToDate(row[0]),  // Date object
    row[1],                    // Home Team (string)
    row[2],                    // Away Team (string)
    parseInt(row[3]),          // Home Goals (number)
    parseInt(row[4]),          // Away Goals (number)
    row[5] as MatchResult,     // MatchResult enum (type assertion)
    row[6]                     // Referee (string)
  ];
});
```

### ✅ **Implementasi Lengkap (Sementara)**

```typescript
// src/CsvFileReader.ts
import fs from 'fs';
import { dateStringToDate } from './utils';
import { MatchResult } from './MatchResult';

export class CsvFileReader {
  data: string[][] = [];  // ← Masih string[][], akan diupdate nanti

  constructor(public filename: string) {}

  read(): void {
    this.data = fs
      .readFileSync(this.filename, { encoding: 'utf-8' })
      .split('\n')
      .map((row: string): string[] => row.split(','))
      .map((row: string[]): any[] => {  // ← Masih any, akan diupdate nanti
        return [
          dateStringToDate(row[0]),  // Date object
          row[1],                    // Home Team (string)
          row[2],                    // Away Team (string)
          parseInt(row[3]),          // Home Goals (number)
          parseInt(row[4]),          // Away Goals (number)
          row[5] as MatchResult,     // MatchResult enum
          row[6]                     // Referee (string)
        ];
      });
  }
}
```

---

## 4. Bedah Kode & Perbandingan

### A. Type Assertion: Syntax dan Penggunaan

#### **Syntax Dasar**
```typescript
value as Type
```

#### **Contoh Penggunaan**

**Example 1: String to Enum**
```typescript
// Tanpa type assertion
const result = "H";  // TypeScript: string

// Dengan type assertion
const result = "H" as MatchResult;  // TypeScript: MatchResult.HomeWin
```

**Example 2: Any to Specific Type**
```typescript
// Tanpa type assertion
const data: any = getValue();  // TypeScript: any

// Dengan type assertion
const data = getValue() as string;  // TypeScript: string
```

**Example 3: Element Access**
```typescript
// Tanpa type assertion
const row = ["28/10/2018", "Man United", "H"];
const result = row[2];  // TypeScript: string

// Dengan type assertion
const result = row[2] as MatchResult;  // TypeScript: MatchResult
```

### B. Perbandingan: Sebelum vs Sesudah Type Assertion

#### **Sebelum Type Assertion**

```typescript
// CsvFileReader.ts
.map((row: string[]): any[] => {
  return [
    dateStringToDate(row[0]),
    row[1],
    row[2],
    parseInt(row[3]),
    parseInt(row[4]),
    row[5],  // ← TypeScript lihat sebagai string
    row[6]
  ];
});
```

**Type Inferensi:**
- `row[5]` = "H" → Type: `string`
- Tidak ada koneksi ke `MatchResult` enum
- Tidak type-safe untuk operasi enum

#### **Sesudah Type Assertion**

```typescript
// CsvFileReader.ts
.map((row: string[]): any[] => {
  return [
    dateStringToDate(row[0]),
    row[1],
    row[2],
    parseInt(row[3]),
    parseInt(row[4]),
    row[5] as MatchResult,  // ← TypeScript tahu ini MatchResult!
    row[6]
  ];
});
```

**Type Inferensi:**
- `row[5]` = "H" → Type: `MatchResult`
- Terkoneksi ke `MatchResult` enum
- Type-safe untuk operasi enum

### C. Kenapa Tidak Langsung Parse ke Enum?

**Pertanyaan:** Kenapa tidak langsung `MatchResult.HomeWin`?

**Jawaban:** Karena kita tidak tahu nilai "H" adalah HomeWin atau bukan

```typescript
// ❌ Tidak bisa begini:
if (row[5] === "H") {
  return MatchResult.HomeWin;
}

// ✅ Lebih efisien dengan type assertion:
return row[5] as MatchResult;
// TypeScript percaya bahwa "H" adalah salah satu nilai dari MatchResult
```

**Catatan:** Ini bekerja karena kita TAHU bahwa data CSV selalu valid ("H", "A", atau "D")

### D. Perbandingan: File Structure

#### **Sebelum Refactor**

```
src/
├── index.ts           ← MatchResult enum di sini
├── CsvFileReader.ts   ← Tidak bisa import enum
└── utils.ts
```

**Masalah:**
- Enum terjebak di index.ts
- Tidak bisa export dari index.ts (konvensi)
- CsvFileReader tidak bisa akses enum

#### **Sesudah Refactor**

```
src/
├── index.ts                    ← Import MatchResult
├── CsvFileReader.ts            ← Import MatchResult
├── MatchResult.ts  ← Baru! Enum di sini
└── utils.ts
```

**Kelebihan:**
- Enum di file terpisah
- Bisa di-import di mana saja
- Mengikuti konvensi (tidak export dari index.ts)

---

## 5. Common Mistakes & Best Practices

### ✅ DO: Use Type Assertion When You Know Better

```typescript
// ✅ BENAR: Kita tahu data CSV selalu valid
row[5] as MatchResult
// Kita tahu row[5] selalu "H", "A", atau "D"
```

### ❌ DON'T: Use Type Assertion for Invalid Values

```typescript
// ❌ SALAH: Tidak valid jika data tidak trustworthy
const userInput = getValueFromUser() as MatchResult;
// Bagaimana kalau user input "X"? Type assertion tidak validasi!
```

### ✅ DO: Export Enums from Separate Files

```typescript
// ✅ BENAR: Enum di file terpisah
// src/MatchResult.ts
export enum MatchResult {
  HomeWin = "H",
  AwayWin = "A",
  Draw = "D"
}
```

### ❌ DON'T: Define Enums in Entry Files

```typescript
// ❌ KURANG BAIK: Enum di index.ts
// src/index.ts
enum MatchResult {
  HomeWin = "H",
  AwayWin = "A",
  Draw = "D"
}
// Sulit di-import di file lain
```

### ✅ DO: Use Type Assertion with Trustworthy Data

```typescript
// ✅ BENAR: Data dari source yang terpercaya
const csvValue = row[5] as MatchResult;
// CSV file kita kontrol, nilainya selalu valid
```

### ❌ DON'T: Use Type Assertion with Untrusted Data

```typescript
// ❌ BERBAHAYA: Data dari source tidak terpercaya
const apiResponse = fetchFromAPI() as MatchResult;
// API bisa return nilai yang tidak valid!
```

### ✅ DO: Import Enums in All Files That Need Them

```typescript
// ✅ BENAR: Import di setiap file yang butuh
// src/index.ts
import { MatchResult } from './MatchResult';

// src/CsvFileReader.ts
import { MatchResult } from './MatchResult';

// src/SomeOtherFile.ts
import { MatchResult } from './MatchResult';
```

### ❌ DON'T: Try to Export from index.ts

```typescript
// ❌ MELANGGAR KONVENSI: Export dari index.ts
// src/index.ts
export enum MatchResult { ... }

// Tidak dianjurkan untuk entry files!
```

---

## 6. Kesimpulan

### Apa yang Telah Kita Capai?

1. ✅ **Refactor Enum ke File Terpisah** - `MatchResult.ts` dibuat
2. ✅ **Import Enum di Multiple Files** - Bisa dipakai di index.ts dan CsvFileReader.ts
3. ✅ **Implement Type Assertion** - `row[5] as MatchResult`
4. ✅ **Selesaikan Konversi Semua Kolom** - Date, string, number, MatchResult
5. ⏳ **Update Return Type** - Masih `any`, akan diperbaiki di video berikutnya

### Prinsip yang Dipelajari

- **Separation of Concerns:** Enum di file terpisah untuk reusability
- **Type Assertion:** Developer knows better than TypeScript's inference
- **Convention:** Jangan export dari entry file (index.ts)

### Konsep Type Assertion

**Definisi:**
Type Assertion adalah cara untuk meng-override inferensi tipe otomatis TypeScript

**Kapan Digunakan:**
- Kita lebih tahu tipe nilai daripada TypeScript
- Data dari source yang terpercaya (CSV, config file, dll)
- Perlu mengubah tipe untuk operasi tertentu

**Syntax:**
```typescript
value as Type
```

### Langkah Berikutnya

**Dari Transkrip:**
> "So now the only big issue we have left inside here is that on this mapping function, we annotated its type as any, which is definitely not appropriate. So let's take a quick pause right here. We're going to come back to the next video and discuss how we're going to update this type annotation right here to some more appropriate type."

**Rencana:**
- Mengubah return type dari `any` ke proper tuple type
- Update property `data` type dari `string[][]` ke tuple type
- Definisikan `MatchData` type alias

**Status:** ✅ Type assertion untuk MatchResult selesai! Menunggu update proper type annotation.
