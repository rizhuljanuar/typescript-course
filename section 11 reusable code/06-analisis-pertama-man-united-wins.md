# Analisis Pertama: Man United Wins

## 1. Inti Pembahasan (TL;DR)
Kita melakukan analisis pertama: **menghitung jumlah kemenangan Manchester United** dengan mengiterasi array pertandingan dan mengecek kondisi di mana Man United menang sebagai home team (index 1 = "Man United" dan index 5 = "H") atau sebagai away team (index 2 = "Man United" dan index 5 = "A"). Hasilnya: **18 kemenangan**. Ini adalah versi "bad code" dengan pendekatan JavaScript style - tanpa type safety dan struktur yang baik.

---

## 2. Visualisasi Konsep (Logika Analisis)

### Struktur Data per Row (Array of Strings)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│           STRUKTUR DATA SATU PERTANDINGAN (ARRAY OF STRINGS)               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   match: string[]                                                           │
│                                                                             │
│   ┌─────────┬─────────┬─────────┬──────────┬──────────┬─────────┬─────────┐│
│   │ Index 0 │ Index 1 │ Index 2 │ Index 3  │ Index 4  │ Index 5 │ Index 6 ││
│   ├─────────┼─────────┼─────────┼──────────┼──────────┼─────────┼─────────┤│
│   │ Date    │ Home    │ Away    │ HomeGoals│ AwayGoals│ Winner  │ Referee ││
│   ├─────────┼─────────┼─────────┼──────────┼──────────┼─────────┼─────────┤│
│   │"2018-   │"Arsenal"│"Man     │"0"       │"2"       │"A"      │"M       ││
│   │ 08-11"  │         │" City"  │          │          │         │ Oliver" ││
│   └─────────┴─────────┴─────────┴──────────┴──────────┴─────────┴─────────┘│
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Logika Kemenangan Man United

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              KONDISI KEMENANGAN MAN UNITED                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   KONDISI 1: Menang sebagai HOME TEAM                                      │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                 │      │
│   │  match[1] === "Man United"  &&  match[5] === "H"                │      │
│   │  └───────────┬────────────────┘    └───────────┬───────────────┘      │
│   │              │                                  │                     │
│   │        Home Team adalah                    Winner adalah             │      │
│   │        Man United                          Home (H)                  │      │
│   │                                                                 │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                  ✓                                         │
│                                                                             │
│   KONDISI 2: Menang sebagai AWAY TEAM                                      │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                                                                 │      │
│   │  match[2] === "Man United"  &&  match[5] === "A"                │      │
│   │  └───────────┬────────────────┘    └───────────┬───────────────┘      │
│   │              │                                  │                     │
│   │        Away Team adalah                    Winner adalah             │      │
│   │        Man United                          Away (A)                  │      │
│   │                                                                 │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                  ✓                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Alur Program: Load → Parse → Analyze → Report

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ALUR PROGRAM LENGKAP                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐           │
│   │   LOAD  │────▶│  PARSE  │────▶│ ANALYZE │────▶│ REPORT  │           │
│   │         │     │         │     │         │     │         │           │
│   │ Baca    │     │ Split   │     │ Hitung  │     │ Console │           │
│   │ file    │     │ & map   │     │ Man Utd │     │ log     │           │
│   │ CSV     │     │ ke array│     │ wins    │     │ hasil   │           │
│   └─────────┘     └─────────┘     └─────────┘     └─────────┘           │
│                                                                             │
│   Hasil: "Man United won 18 games"                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Tujuan Analisis**

Menghitung berapa kali **Manchester United** menang pertandingan:
- Sebagai **Home Team** (tuan rumah) → Winner = "H"
- Sebagai **Away Team** (tamu) → Winner = "A"

### 📊 **Data yang Dianalisis**

Dari file CSV, contoh baris pertama:
```csv
2018-08-11,Man United,Leicester,2,1,H,M Dean
```

**Artinya:**
- Tanggal: 11 Agustus 2018
- Home Team: Man United
- Away Team: Leicester
- Skor: 2-1
- Winner: H (Home/Man United menang) ✅
- Referee: M Dean

### 💻 **Kode Analisis (Versi "Bad Code")**

```typescript
import fs from 'fs';

// Step 1 & 2: Load & Parse CSV
const matches = fs
  .readFileSync('football.csv', { encoding: 'utf-8' })
  .split('\n')
  .map((row: string): string[] => row.split(','));

// Step 3: Analisis
let manUnitedWins = 0;

for (let match of matches) {
  // Kondisi 1: Menang sebagai Home Team
  if (match[1] === 'Man United' && match[5] === 'H') {
    manUnitedWins++;
  }
  // Kondisi 2: Menang sebagai Away Team
  else if (match[2] === 'Man United' && match[5] === 'A') {
    manUnitedWins++;
  }
}

// Step 4: Report
console.log(`Man United won ${manUnitedWins} games`);
```

**Output:**
```
Man United won 18 games
```

### 🔍 **Penjelasan For-Of Loop**

```typescript
for (let match of matches) {
  // match = array of strings (satu pertandingan)
  // matches = array of arrays (semua pertandingan)
}
```

**For-of loop** (ES2015):
- Iterasi setiap elemen dalam array
- `match` adalah setiap elemen dari `matches`
- Dalam kasus ini, `match` adalah `string[]` (array of strings)

**Perbedaan dengan for loop tradisional:**
```typescript
// For-of loop (lebih modern)
for (let match of matches) {
  console.log(match);
}

// For loop tradisional
for (let i = 0; i < matches.length; i++) {
  const match = matches[i];
  console.log(match);
}
```

### 📝 **Penjelasan Index Access**

```typescript
match[1]  // Home Team
match[2]  // Away Team
match[5]  // Winner
```

**Kenapa index ini?**
Ingat struktur array dari CSV parsing:
| Index | Kolom |
|-------|-------|
| 0 | Date |
| 1 | **Home Team** |
| 2 | **Away Team** |
| 3 | Home Goals |
| 4 | Away Goals |
| 5 | **Winner** |
| 6 | Referee |

### ⚡ **Logika If-Else If**

```typescript
if (match[1] === 'Man United' && match[5] === 'H') {
  manUnitedWins++;
}
else if (match[2] === 'Man United' && match[5] === 'A') {
  manUnitedWins++;
}
```

**Penjelasan:**
- **`&&` (AND operator)**: Kedua kondisi harus true
- **`===` (strict equality)**: Cek value dan tipe data
- **Kondisi 1**: Man United sebagai Home Team DAN Home Team menang
- **Kondisi 2**: Man United sebagai Away Team DAN Away Team menang

**Menggunakan `else if`, bukan `if` terpisah:**
```typescript
// ✅ Benar (else if)
if (match[1] === 'Man United' && match[5] === 'H') {
  manUnitedWins++;
}
else if (match[2] === 'Man United' && match[5] === 'A') {
  manUnitedWins++;
}

// Juga valid (dua if terpisah)
if (match[1] === 'Man United' && match[5] === 'H') {
  manUnitedWins++;
}
if (match[2] === 'Man United' && match[5] === 'A') {
  manUnitedWins++;
}
```

Dalam kasus ini, hasilnya sama karena satu pertandingan tidak bisa memenuhi kedua kondisi sekaligus.

---

## 4. Bedah Kode & Masalah

### A. Kode Lengkap dengan Hasil

```typescript
import fs from 'fs';

const matches = fs
  .readFileSync('football.csv', { encoding: 'utf-8' })
  .split('\n')
  .map((row: string): string[] => row.split(','));

let manUnitedWins = 0;

for (let match of matches) {
  if (match[1] === 'Man United' && match[5] === 'H') {
    manUnitedWins++;
  }
  else if (match[2] === 'Man United' && match[5] === 'A') {
    manUnitedWins++;
  }
}

console.log(`Man United won ${manUnitedWins} games`);
```

**Output:**
```
Man United won 18 games
```

### B. Masalah dengan Kode Ini ("Bad Code")

Instructor menyebut ini sebagai **"bad code"** dengan pendekatan **JavaScript style**. Apa masalahnya?

#### Masalah 1: Magic Numbers

```typescript
match[1]  // Apa ini? Kenapa index 1?
match[2]  // Dan ini?
match[5]  // Bagaimana saya ingat index 5 = Winner?
```

**Masalah:** Tidak jelas apa arti index tanpa komentar
**Solusi:** Gunakan named constants atau enum (akan dibahas nanti)

#### Masalah 2: No Type Safety

```typescript
let match of matches  // match: string[] - tapi kita tidak pakai type
match[1] === 'Man United'  // String literal hardcode
```

**Masalah:** Tidak ada interface untuk mendefinisikan struktur Match
**Solusi:** Buat interface `Match` dengan proper types

#### Masalah 3: String Comparison

```typescript
if (match[1] === 'Man United')  // Hardcode string
```

**Masalah:** Mudah typo, tidak reusable untuk tim lain
**Solusi:** Konstanta atau configuration object

#### Masalah 4: Data Validation

```typescript
// Bagaimana jika match kurang dari 7 elemen?
match[1]  // Bisa undefined
match[5]  // Bisa undefined
```

**Masalah:** Tidak ada validasi panjang array
**Solusi:** Cek `match.length` sebelum access

#### Masalah 5: Header Row Terhitung

```typescript
// matches[0] adalah header!
["Date", "HomeTeam", "AwayTeam", "HomeGoals", "AwayGoals", "Winner", "Referee"]

// match[1] === "HomeTeam" (bukan nama tim)
// match[5] === "Winner" (bukan H/A/D)
```

**Masalah:** Baris pertama adalah header, bukan data pertandingan
**Solusi:** Skip row pertama atau filter out header

### C. Perbandingan: "Bad Code" vs "Good Code"

#### ❌ **Bad Code (Saat Ini)**

```typescript
for (let match of matches) {
  if (match[1] === 'Man United' && match[5] === 'H') {
    manUnitedWins++;
  }
  else if (match[2] === 'Man United' && match[5] === 'A') {
    manUnitedWins++;
  }
}
```

**Masalah:**
- Magic numbers (1, 2, 5)
- No type safety
- String hardcode
- Tidak reusable
- Tidak ada validasi

#### ✅ **Good Code (Akan Dibuat Nanti)**

```typescript
// Dengan proper types dan structure
interface Match {
  date: string;
  homeTeam: string;
  awayTeam: string;
  homeGoals: number;
  awayGoals: number;
  winner: 'H' | 'A' | 'D';
  referee: string;
}

const manUnitedWins = matches
  .filter((match: Match) => match.winner === 'H' && match.homeTeam === 'Man United')
  .length;
```

**Kelebihan:**
- Type safety
- Readable
- Reusable
- Mudah di-test

### D. Template String untuk Report

```typescript
console.log(`Man United won ${manUnitedWins} games`);
```

**Template String:**
- Menggunakan backticks (`` ` ``) bukan quotes
- `${variable}` untuk interpolation
- Lebih readable daripada string concatenation

```typescript
// ❌ Cara lama
console.log("Man United won " + manUnitedWins + " games");

// ✅ Cara baru (template string)
console.log(`Man United won ${manUnitedWins} games`);
```

---

## 5. Persiapan untuk Refactoring

### Checklist Masalah yang Akan Diperbaiki

Di video berikutnya, kita akan:
1. ✅ Membuat **interface Match** untuk type safety
2. ✅ Menghilangkan **magic numbers** dengan named constants
3. ✅ Menambahkan **data validation**
4. ✅ Memfilter **header row**
5. ✅ Membuat kode lebih **reusable**
6. ✅ Memperbaiki **string comparison**

**Status:** ✅ Analisis pertama selesai - Man United menang 18 kali! Selanjutnya: refactoring ke "good code" dengan TypeScript!
