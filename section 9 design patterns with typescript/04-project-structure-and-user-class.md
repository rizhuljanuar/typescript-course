# Struktur Project & One-Class-Per-File Pattern

## 1. Inti Pembahasan (TL;DR)
Di video ini kita belajar **organisasi code yang baik** untuk aplikasi TypeScript. Aturan emasnya adalah: **Satu File = Satu Class**. Setiap file akan merepresentasikan satu entitas (User, Company, Map). Kita juga belajar **naming convention** untuk file: pakai **Capital letter** untuk file yang meng-export class (misal `User.ts`) dan **lowercase** untuk file entry point atau helper functions (misal `index.ts`). Project ini akan memiliki 3 class utama: `User`, `Company`, dan `CustomMap`.

---

## 2. Visualisasi Konsep (Project Structure)

### Diagram Struktur Project

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    STRUKTUR PROJECT MAPS                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  maps/                                                                  │
│  │                                                                      │
│  ├─ index.html                   ← Entry HTML untuk Parcel              │
│  │   └── <script src="src/index.ts"></script>                          │
│  │                                                                      │
│  └─ src/                        ← Semua source code TypeScript          │
│      │                                                                   │
│      ├─ index.ts                 ← ROOT FILE (lowercase)                │
│      │   ├── import User         ← Mengimpor semua classes              │
│      │   ├── import Company                                                 │
│      │   ├── import CustomMap                                              │
│      │   │                                                                  │
│      │   └── main()            ← Inisialisasi project                   │
│      │       ├── const map = new CustomMap()                             │
│      │       ├── const user = new User()                                  │
│      │       ├── const company = new Company()                           │
│      │       └── map.addMarker(user)                                     │
│      │                                                                  │
│      ├─ User.ts                   ← USER CLASS (Capital)               │
│      │   └── export class User { ... }                                  │
│      │       ├── name: string                                            │
│      │       ├── age: number                                             │
│      │       └── location: { lat, lng }                                  │
│      │                                                                  │
│      ├─ Company.ts                ← COMPANY CLASS (Capital)            │
│      │   └── export class Company { ... }                               │
│      │       ├── companyName: string                                     │
│      │       ├── business: string                                        │
│      │       └── location: { lat, lng }                                  │
│      │                                                                  │
│      └─ CustomMap.ts             ← MAP CLASS (Capital)                 │
│          └── export class CustomMap { ... }                             │
│              ├── googleMap: google.maps.Map                             │
│              ├── constructor(divId)                                     │
│              └── addMarker(mappable)                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan: Capital vs Lowercase Filename

| Convention | Tipe File | Contoh | Kapan Dipakai |
|------------|-----------|--------|---------------|
| **Capital Letter** | File yang meng-export Class | `User.ts`, `Company.ts`, `CustomMap.ts` | File utama yang berisi definisi class |
| **lowercase letter** | Entry point / helper | `index.ts`, `utils.ts`, `constants.ts` | File root, helper functions, constants |

### Flow Data antar Files

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ALUR KERJA CLASS IMPORT                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. DEFINISI CLASS (di file terpisah)                                   │
│     ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│     │   User.ts    │  │  Company.ts  │  │ CustomMap.ts │              │
│     │              │  │              │  │              │              │
│     │ export class │  │ export class │  │ export class │              │
│     │   User {}    │  │  Company {}  │  │ CustomMap {} │              │
│     └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
│            │                 │                 │                       │
│            └─────────────────┴─────────────────┘                       │
│                              │                                          │
│                              ▼                                          │
│  2. IMPORT DI ROOT FILE                                                   │
│     ┌──────────────────────────────────────────────────────────────┐   │
│     │  src/index.ts                                                │   │
│     │                                                              │   │
│     │  import { User } from './User';           ✓ Capital filename │   │
│     │  import { Company } from './Company';       ✓ Capital filename │   │
│     │  import { CustomMap } from './CustomMap';   ✓ Capital filename │   │
│     │                                                              │   │
│     │  const user = new User();                                   │   │
│     │  const company = new Company();                             │   │
│     │  const map = new CustomMap('map');                          │   │
│     └──────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  3. INSTANSIASI & PENGGUNAAN                                            │
│     ┌──────────────────────────────────────────────────────────────┐   │
│     │  APLIKASI BERJALAN                                            │   │
│     │                                                              │   │
│     │  User object → Marker di map 📍                             │   │
│     │  Company object → Marker di map 🏢                           │   │
│     │  CustomMap object → Container untuk markers                  │   │
│     └──────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Tabel: Entitas yang Akan Dibuat

| Entitas | File | Class | Properties | Methods |
|---------|------|-------|------------|---------|
| **User** | `User.ts` | `User` | `name`, `lastName`, `age`, `location: {lat, lng}` | (nanti ditambahkan) |
| **Company** | `Company.ts` | `Company` | `companyName`, `business`, `location: {lat, lng}` | (nanti ditambahkan) |
| **Map** | `CustomMap.ts` | `CustomMap` | `googleMap` | `constructor(divId)`, `addMarker(mappable)` |
| **App Entry** | `index.ts` | - | - | Import & inisialisasi semua classes |

---

## 3. Penjelasan Detail (Step-by-Step)

### Konsep One-Class-Per-File

**Apa itu One-Class-Per-File?**
- Setiap file TypeScript berisi **satu class saja**
- Setiap class merepresentasikan **satu entitas** atau **satu konsep**
- Ini membuat code lebih mudah dicari dan dimaintain

**Kenapa Pattern Ini Bagus?**
1. **Organization:** Mudah mencari class tertentu
2. **Maintainability:** Perubahan pada satu class tidak mempengaruhi file lain
3. **Reusability:** Class mudah di-import ke project lain
4. **Scalability:** Mudah menambah class baru
5. **Testing:** Mudah melakukan unit test per class

**Analogi:**
Bayangkan file seperti buku di rak perpustakaan:
- ❌ **Buruk:** Satu buku berisi semua cerita (semua class dalam satu file)
- ✅ **Baik:** Setiap cerita punya buku terpisah (satu class per file)

### Analisis Mockup Aplikasi

Instruktur melihat mockup dan mengidentifikasi **3 entitas utama**:

1. **User** 👤
   - Representasi dari user/pengguna
   - Punya data: nama, usia, lokasi
   - Akan direpresentasikan sebagai marker di map

2. **Company** 🏢
   - Representasi dari perusahaan
   - Punya data: nama perusahaan, jenis bisnis, lokasi
   - Akan direpresentasikan sebagai marker di map

3. **Map** 🗺️
   - Container untuk menampilkan user dan company
   - Punya methods untuk add marker, show map
   - Wrapper untuk Google Maps API

### Naming Convention: Capital vs Lowercase

**RULE 1: Capital Letter untuk Class Files**
```typescript
// ✅ BENAR - File yang meng-export class
User.ts         // export class User { }
Company.ts      // export class Company { }
CustomMap.ts    // export class CustomMap { }
```

**Penjelasan:**
- Nama file sama dengan nama class
- Huruf pertama **KAPITAL** (PascalCase)
- Menandakan file ini berisi definisi class

**RULE 2: Lowercase untuk Non-Class Files**
```typescript
// ✅ BENAR - Entry point atau helper files
index.ts        // Root application file
utils.ts        // Helper functions
constants.ts    // Constants definitions
types.ts        // Type definitions
```

**Penjelasan:**
- File yang TIDAK meng-export class
- Biasanya berisi:
  - Import statements
  - Initializations
  - Helper functions
  - Constants
  - Application logic

**❌ YANG HARUS DIHINDARI:**
```typescript
// JANGAN lakukan ini
user.ts         // Jangan lowercase untuk class file
Index.ts        // Jangan capital untuk non-class file
helper.ts       // Kecuali ini benar-benar helper file
```

### Konsep Entry Point: index.ts

**Apa itu index.ts?**
- File **root** dari aplikasi
- Tempat semua class di-import dan di-inisialisasi
- Tidak meng-export apapun (biasanya)
- Tujuan: "Menghidupkan" aplikasi

**Apa yang Dilakukan di index.ts?**
```typescript
// Import semua classes
import { User } from './User';
import { Company } from './Company';
import { CustomMap } from './CustomMap';

// Buat instansiasi
const user = new User('John', 'Doe', 28);
const company = new Company('Acme Corp', 'Technology');
const map = new CustomMap('map');

// Gunakan objects
map.addMarker(user);
map.addMarker(company);
```

### Hubungan antar Classes

```
┌────────────────┐         uses         ┌──────────────────┐
│  index.ts      │ ───────────────────> │   CustomMap      │
│  (Entry Point) │                     │   (Container)    │
└────────────────┘         creates      └────────┬─────────┘
        │                                  │
        │                                  │ manages
        │                                  ▼
        │                          ┌──────────────────┐
        │ creates                  │     Markers      │
        │                          │  (User & Company)│
        ▼                          └──────────────────┘
┌────────────────┐         ▲
│   User.ts      │ ────────┘
│  (User Class)  │
└────────────────┘

┌────────────────┐         ▲
│  Company.ts    │ ────────┘
│(Company Class) │
└────────────────┘
```

---

## 4. Bedah Kode & Implementation

### Struktur Folder Project

```
maps/
│
├── index.html                   # Entry HTML (satu-satunya di root)
└── src/
    ├── index.ts                 # Entry TypeScript (lowercase)
    ├── User.ts                  # User class (Capital)
    ├── Company.ts               # Company class (Capital)
    └── CustomMap.ts             # CustomMap class (Capital)
```

### File 1: src/User.ts (Baru Dibuat)

```typescript
export class User {
    // Class kosong untuk saat ini
    // Properties dan methods akan ditambahkan nanti
}
```

**Penjelasan:**
- File bernama **`User.ts`** (Capital U)
- Class bernama **`User`** (Capital U)
- Menggunakan keyword `export` agar bisa di-import
- Saat ini masih class kosong

**Kenapa `export`?**
```typescript
// ❌ TANPA export - Class tidak bisa di-import
class User {
    // Error! Cannot find name 'User' saat di-import
}

// ✅ DENGAN export - Class bisa di-import
export class User {
    // Bisa di-import di file lain
}
```

### File 2: src/Company.ts (Akan Dibuat)

```typescript
export class Company {
    // Class kosong untuk saat ini
    // Properties dan methods akan ditambahkan nanti
}
```

### File 3: src/CustomMap.ts (Akan Dibuat)

```typescript
export class CustomMap {
    // Class kosong untuk saat ini
    // Properties dan methods akan ditambahkan nanti
}
```

### File 4: src/index.ts (Akan Dibuat)

```typescript
import { User } from './User';
import { Company } from './Company';
import { CustomMap } from './CustomMap';

// Initialization akan dilakukan di sini
```

### Import Syntax Explanation

**Format Import:**
```typescript
import { ClassName } from './FileName';
```

**Contoh:**
```typescript
// File: src/User.ts
export class User { }

// File: src/index.ts
import { User } from './User';  // Note: './User' bukan './User.ts'

// Penggunaan
const user = new User();
```

**Poin Penting:**
1. Nama di import harus sama dengan export
2. Path menggunakan relative path (`./`)
3. Tidak perlu tulis extension `.ts` di import
4. Bisa import multiple classes:
   ```typescript
   import { User, Company } from './User';
   ```

### Error yang Mungkin Muncul

**Error Saat Ini (Wajar):**
```
Class 'User' is empty
```

**Penjelasan:**
- Class memang kosong sengaja
- Error ini **diabaikan dulu**
- Akan diisi di video berikutnya

**Error Lain yang Mungkin Muncul:**
```typescript
// Error jika lupa export
// File: User.ts
class User { }  // ❌ Lupa export

// File: index.ts
import { User } from './User';  // ❌ Error: Cannot find name 'User'
```

### Setup Project Step-by-Step

```bash
# 1. Pastikan di folder maps
cd maps

# 2. Masuk ke folder src
cd src

# 3. Buat file-file baru
touch User.ts
touch Company.ts
touch CustomMap.ts

# 4. Edit User.ts
code User.ts

# 5. Tambahkan class definition
export class User {
    // Kosong untuk saat ini
}

# 6. Save file (error diabaikan dulu)
```

### Visualisasi Code Structure

```typescript
// ═══════════════════════════════════════════════════════
// FILE: src/User.ts
// ═══════════════════════════════════════════════════════
export class User {
    // Properties akan ditambahkan nanti:
    // name: string;
    // lastName: string;
    // age: number;
    // location: { lat: number; lng: number; };
}

// ═══════════════════════════════════════════════════════
// FILE: src/Company.ts
// ═══════════════════════════════════════════════════════
export class Company {
    // Properties akan ditambahkan nanti:
    // companyName: string;
    // business: string;
    // location: { lat: number; lng: number; };
}

// ═══════════════════════════════════════════════════════
// FILE: src/CustomMap.ts
// ═══════════════════════════════════════════════════════
export class CustomMap {
    // Properties dan methods akan ditambahkan nanti:
    // googleMap: google.maps.Map;
    // constructor(divId: string) { }
    // addMarker(mappable: Mappable): void { }
}
```

### Checklist Setup Project

Sebelum lanjut ke video berikutnya, pastikan:

- [x] Folder `maps/` sudah dibuat
- [x] File `index.html` ada di root
- [x] Folder `src/` sudah dibuat
- [x] File `src/index.ts` sudah dibuat
- [x] File `src/User.ts` sudah dibuat dengan `export class User`
- [x] File `src/Company.ts` sudah dibuat dengan `export class Company`
- [x] File `src/CustomMap.ts` sudah dibuat dengan `export class CustomMap`
- [ ] Properties dan methods akan diisi di video berikutnya

---

## Catatan Penting

📁 **PROJECT STRUCTURE PATTERN:**
- **Satu file = Satu class** (One-Class-Per-File)
- File bernama sesuai class (PascalCase)
- Entry point menggunakan lowercase (`index.ts`)

🏗️ **ARSITEKTUR APLIKASI:**
```
Entitas          File              Class
────────────────────────────────────────────
User        →   User.ts       →  class User
Company     →   Company.ts    →  class Company
Map         →   CustomMap.ts  →  class CustomMap
App Logic   →   index.ts      →  (no class, just initialization)
```

📝 **NAMING CONVENTIONS:**
| Tipe File | Naming | Contoh |
|-----------|--------|--------|
| Class Definition | PascalCase | `User.ts`, `Company.ts` |
| Entry Point | lowercase | `index.ts` |
| Helpers | lowercase | `utils.ts`, `helpers.ts` |

🎯 **FOKUS VIDEO INI:**
- Merancang struktur project
- Memahami one-class-per-file pattern
- Membuat file `User.ts` dengan class kosong

🔜 **LANGKAH BERIKUTNYA:**
- Mengisi properties ke dalam `User` class
- Membuat constructor untuk User
- Menambahkan methods ke User class

⚠️ **CATATAN ERROR:**
Error "Class is empty" yang muncul saat ini **NORMAL dan DIHARAPKAN**. Class akan diisi di video berikutnya!

💡 **DESIGN PATTERN:**
Ini adalah bagian dari **Separation of Concerns** - setiap class bertanggung jawab atas satu hal saja. Ini membuat code lebih maintainable dan testable.
