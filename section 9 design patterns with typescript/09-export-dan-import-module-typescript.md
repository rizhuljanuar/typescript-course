# Export dan Import Module di TypeScript

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan cara **mengekspor class** dari satu file dan **mengimpornya** ke file lain di TypeScript. Ada dua jenis export: **Named Export** (dengan kurung kurawal) dan **Default Export** (tanpa kurung kurawal). Komunitas TypeScript lebih menyarankan menggunakan Named Export karena lebih konsisten dan mengurangi kebingungan.

## 2. Visualisasi Konsep

### Perbedaan Named Export vs Default Export

```
┌─────────────────────────────────────────────────────────────┐
│                    FILE: User.ts                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  // NAMED EXPORT (disarankan di TypeScript)                │
│  export class User { ... }                                  │
│  export const red = "red";                                  │
│  export const blue = "blue";                                │
│                                                             │
│  // DEFAULT EXPORT (kurang disarankan)                     │
│  export default "default-value";                            │
└─────────────────────────────────────────────────────────────┘
           │
           │ 2 Cara Import yang BERBEDA
           ▼
┌─────────────────────────────────────────────────────────────┐
│                    FILE: index.ts                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  // Import Named Export → PAKAI KURUNG KURAWAL {}          │
│  import { User, red, blue } from './User';                 │
│                                                             │
│  // Import Default Export → TANPA KURUNG KURAWAL           │
│  import myDefault from './User';                            │
│  // Bisa pakai nama apa saja:                               │
│  // import color from './User';                             │
│  // import anything from './User';                          │
└─────────────────────────────────────────────────────────────┘
```

### Alur Ekspor dan Impor Class

```
📁 User.ts
┌─────────────────────────────────┐
│ export class User {             │  ← Step 1: Export class
│   name: string;                 │     dengan keyword "export"
│   location: { ... };            │
│   constructor() { ... }         │
│ }                               │
└─────────────────────────────────┘
          │
          │ Di-import
          ▼
📁 index.ts
┌─────────────────────────────────┐
│ import { User } from './User';  │  ← Step 2: Import class
│                                 │     dengan kurung kurawal
│ const user = new User();        │  ← Step 3: Buat instance
│ console.log(user);              │  ← Step 4: Gunakan object
└─────────────────────────────────┘
```

### Perbandingan Syntax Export/Import

| Jenis Export | Syntax di File Asal | Syntax Import | Kapan Dipakai |
|--------------|---------------------|---------------|---------------|
| **Named Export** | `export class User {}` | `import { User } from './file'` | Untuk export multiple item |
| **Named Export** | `export const red = "red"` | `import { red } from './file'` | Untuk export variabel/const |
| **Default Export** | `export default "value"` | `import name from './file'` | Untuk export satu nilai utama |
| **Mixed** | Keduanya bersamaan | `import { User }, name from './file'` | Kombinasi keduanya |

### Konvensi TypeScript vs React

```
┌─────────────────────────────────────────────────────────────┐
│              TYPESCRIPT CONVENTION                         │
│              (disarankan untuk kita)                        │
├─────────────────────────────────────────────────────────────┤
│  ✅ Selalu gunakan NAMED EXPORT                            │
│  ✅ Selalu pakai kurung kurawal {} saat import             │
│  ✅ Lebih konsisten dan mudah diingat                      │
│                                                             │
│  export class User { ... }                                 │
│  import { User } from './User';                            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              REACT CONVENTION                              │
│              (sering dipakai di React)                      │
├─────────────────────────────────────────────────────────────┤
│  ⚠️  Sering gunakan DEFAULT EXPORT                        │
│  ⚠️  Import tanpa kurung kurawal untuk default            │
│  ⚠️  Bisa membingungkan untuk pemula                      │
│                                                             │
│  export default class User { ... }                         │
│  import User from './User';  // Tidak pakai {}             │
└─────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Mengapa Perlu Export dan Import?

**Prinsip Organisasi Kode:**
- Satu file = satu class (umumnya di TypeScript)
- File class tidak boleh ada kode eksekusi langsung
- Class di-import ke file utama (seperti `index.ts`) untuk digunakan

**Analogi Sederhana:**
- File `User.ts` = Blueprint atau cetakan kue
- File `index.ts` = Dapur tempat kue dibuat
- Export = Membawa cetakan dari lemari ke dapur
- Import = Menggunakan cetakan untuk membuat kue

### Konsep B: Named Export (Export Biasa)

**Cara kerja Named Export:**
1. Tambahkan keyword `export` di depan class/variabel
2. Bisa export multiple item dalam satu file
3. Saat import, HARUS pakai kurung kurawal `{}`
4. Nama di import harus SAMA PERSIS dengan nama asli

**Contoh Named Export:**
```typescript
// File: User.ts
export class User { ... }
export const red = "red";
export const blue = "blue";

// File: index.ts
import { User, red, blue } from './User';
// Nama harus sama: User, red, blue
```

**Keuntungan Named Export:**
- ✅ Bisa export banyak hal sekaligus
- ✅ Nama import konsisten (tidak bisa diubah sembarangan)
- ✅ Lebih mudah ditrack mana yang di-import dari file mana
- ✅ Standar komunitas TypeScript

### Konsep C: Default Export

**Cara kerja Default Export:**
1. Gunakan keyword `export default` di depan nilai
2. Hanya boleh ada SATU default export per file
3. Saat import, TANPA kurung kurawal
4. Nama import BISA diubah sesuka hati

**Contoh Default Export:**
```typescript
// File: colors.ts
export default "red";  // Tidak ada nama, hanya nilai

// File: index.ts
import color from './colors';      // Bisa dipanggil "color"
import red from './colors';        // Bisa dipanggil "red"
import anything from './colors';   // Bisa dipanggil apa saja!
```

**Kelemahan Default Export:**
- ❌ Hanya bisa export satu nilai utama per file
- ❌ Nama bisa diubah (membingungkan saat debugging)
- ❌ Sulit melihat apa yang di-export hanya dengan melihat import
- ❌ Tidak konsisten dengan named export

### Konsep D: Konvensi TypeScript - Hindari Default Export

**Alasan utama menghindari Default Export:**
1. **Konsistensi:** Semua import pakai kurung kurawal `{}`
2. **Mudah diingat:** Tidak perlu mikir "pakai {} atau tidak?"
3. **Mengurangi error:** Tidak salah paham antara named vs default
4. **Lebih jelas:** Dari import statement langsung kelihatan apa yang di-import

**Aturan praktis:**
- ✅ Untuk kode kita sendiri → Selalu gunakan Named Export
- ⚠️ Untuk library pihak ketiga → Ikuti saja konvensinya (bisa default)
- Contoh library dengan default export: `faker` di video ini

### Konsep E: Import dari Library Pihak Ketiga

**Perbedaan penting:**
- Kode kita sendiri → Gunakan Named Export
- Library npm/canonical → Bisa default atau named, tergantung pembuatnya

**Contoh dari video:**
```typescript
// Faker menggunakan default export (library pihak ketiga)
import faker from 'faker';  // Tanpa {}, karena default export
// Tidak bisa diganti jadi: import { faker } from 'faker';

// Kita gunakan User dengan named export (kode kita)
import { User } from './User';  // Pakai {}, karena named export
```

### Konsep F: Implementasi Lengkap

**Langkah 1: Export Class**
```typescript
// File: User.ts
export class User {
  name: string;
  location: {
    latitude: number;
    longitude: number;
  };

  constructor() {
    this.name = faker.name.firstName();
    this.location = {
      latitude: parseFloat(faker.address.latitude()),
      longitude: parseFloat(faker.address.longitude())
    };
  }
}
```

**Langkah 2: Import Class**
```typescript
// File: index.ts
import { User } from './User';  // Pakai {} karena named export
```

**Langkah 3: Gunakan Class**
```typescript
// File: index.ts
const user = new User();  // Buat instance baru
console.log(user);
// Output:
// User {
//   name: 'John',
//   location: { latitude: -6.2088, longitude: 106.8456 }
// }
```

## 4. Bedah Kode & Contoh

### Contoh 1: Named Export - Multiple Item

```typescript
// File: User.ts
export class User {
  constructor(public name: string) {}
}

export const MAX_USERS = 100;
export const isAdmin = true;

// File: index.ts
import { User, MAX_USERS, isAdmin } from './User';
// Semua import harus pakai kurung kurawal
```

### Contoh 2: Default Export - Single Value

```typescript
// File: config.ts
export default "production";
// Hanya bisa satu default export per file

// File: index.ts
import env from './config';  // Bisa dipanggil "env"
import environment from './config';  // Atau "environment"
import whatever from './config';  // Atau apa saja - BEBAS!
```

### Contoh 3: Kombinasi Named dan Default Export

```typescript
// File: mixed.ts
export class User { ... }      // Named export
export const count = 10;       // Named export
export default "config";       // Default export

// File: index.ts
import config, { User, count } from './mixed';
// Default import dulu (tanpa {}), lalu named import (dengan {})
```

### Contoh 4: Praktik Terbaik TypeScript

```typescript
// ❌ KURANG BAIK - Default export untuk class
// File: User.ts
export default class User { ... }

// File: index.ts
import User from './User';  // Tidak pakai {}, mudah lupa!


// ✅ LEBIH BAIK - Named export untuk class
// File: User.ts
export class User { ... }

// File: index.ts
import { User } from './User';  // Selalu pakai {}, konsisten!
```

### Contoh 5: Real-world dari Faker

```typescript
// Faker menggunakan default export (library pihak ketiga)
import faker from 'faker';  // Tidak pakai {}

// Kita menggunakan named export untuk class kita
export class User {
  name: string;
  location: { latitude: number; longitude: number; };

  constructor() {
    // Menggunakan faker (default import, tanpa {})
    this.name = faker.name.firstName();
    this.location = {
      latitude: parseFloat(faker.address.latitude()),
      longitude: parseFloat(faker.address.longitude())
    };
  }
}
```

## 5. Ringkasan Alur Kerja

```
1. Buat file dengan class/variabel
   ↓
2. Tambahkan keyword "export" (Named Export)
   ↓
3. Di file lain, import dengan kurung kurawal {}
   ↓
4. Buat instance dari class yang di-import
   ↓
5. Gunakan object sesuai kebutuhan
```

## Kesimpulan

1. **Named Export** adalah standar komunitas TypeScript untuk kode kita sendiri
2. **Selalu gunakan kurung kurawal `{}`** saat import named export
3. **Hindari Default Export** untuk kode kita sendiri guna konsistensi
4. **Library pihak ketiga** boleh menggunakan default atau named, ikuti konvensinya
5. **Satu file = satu class** adalah praktik umum di TypeScript, dengan export/import untuk digunakan di file lain

**Poin Utama:** Konsistensi adalah kunci! Gunakan Named Export untuk kode kita sendiri agar syntax import selalu sama dan mudah diingat.
