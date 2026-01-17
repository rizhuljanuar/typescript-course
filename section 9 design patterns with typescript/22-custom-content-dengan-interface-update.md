# Custom Content dengan Interface Update

## 1. Inti Pembahasan (TL;DR)

Video ini meng-upgrade **InfoWindow content** dari teks generik menjadi informasi spesifik dengan menambahkan method `markerContent()` ke interface `Mappable`. Setiap class (User dan Company) sekarang harus mengimplementasikan method ini yang mengembalikan string/HTML untuk ditampilkan di popup. Ini mendemonstrasikan bagaimana **Interface bisa di-evolve** dengan menambahkan requirements baru.

## 2. Visualisasi Konsep

### Evolution of Mappable Interface

```
┌─────────────────────────────────────────────────────────────────┐
│           INTERFACE EVOLUTION                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  VERSI 1 (SEBELUM):                                            │
│  ┌──────────────────────────────────────┐                      │
│  │ interface Mappable {                │                      │
│  │   location: { lat, lng };            │                      │
│  │ }                                    │                      │
│  └──────────────────────────────────────┘                      │
│                                                                 │
│  ↓ UPDATE - Menambah requirement baru!                         │
│                                                                 │
│  VERSI 2 (SEKARANG):                                           │
│  ┌──────────────────────────────────────┐                      │
│  │ interface Mappable {                │                      │
│  │   location: { lat, lng };            │ ← Requirement lama  │
│  │   markerContent(): string;           │ ← Requirement BARU! │
│  │ }                                    │                      │
│  └──────────────────────────────────────┘                      │
│                                                                 │
│  DAMPAK:                                                        │
│  - User dan Company harus punya markerContent()                 │
│  - TypeScript error jika tidak ada!                            │
│  - Interface memaksa implementasi method                        │
└─────────────────────────────────────────────────────────────────┘
```

### Contract Enforcement - Interface sebagai Police

```
┌─────────────────────────────────────────────────────────────────┐
│           INTERFACE SEBAGAI CONTRACT ENFORCER                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Interface Mappable berkata:                                   │
│  "Hei, semua class yang ingin jadi Mappable, wajib punya:      │
│   1. location: { lat, lng }                                     │
│   2. markerContent(): string"                                   │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐                            │
│  │    USER      │  │   COMPANY    │                            │
│  │  location ✅  │  │  location ✅ │                            │
│  │  markerContent() ❌  │  markerContent() ❌                    │
│  └──────────────┘  └──────────────┘                            │
│         │                  │                                    │
│         └────────┬─────────┘                                    │
│                   │                                             │
│                   ▼                                             │
│  TypeScript: ❌ "ERROR! Property markerContent missing!"        │
│                                                                 │
│  User dan Company SEGERA menambahkan method:                   │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐                            │
│  │    USER      │  │   COMPANY    │                            │
│  │  location ✅  │  │  location ✅ │                            │
│  │  markerContent() ✅ │  markerContent() ✅                    │
│  └──────────────┘  └──────────────┘                            │
│         │                  │                                    │
│         └────────┬─────────┘                                    │
│                   │                                             │
│                   ▼                                             │
│  TypeScript: ✅ "Good! You satisfy Mappable interface!"         │
└─────────────────────────────────────────────────────────────────┘
```

### Marker Content - User vs Company

```
┌─────────────────────────────────────────────────────────────────┐
│           MARKER CONTENT - CUSTOMIZED INFO                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  USER MARKER CONTENT:                                          │
│  ┌──────────────────────────────────────┐                      │
│  │ markerContent(): string {            │                      │
│  │   return `User Name: ${this.name}`; │                      │
│  │ }                                    │                      │
│  └──────────────────────────────────────┘                      │
│           ↓                                                      │
│  ┌─────────────────┐                                           │
│  │ User Name: Nick │ ← Plain text string                       │
│  └─────────────────┘                                           │
│                                                                 │
│  COMPANY MARKER CONTENT:                                        │
│  ┌──────────────────────────────────────┐                      │
│  │ markerContent(): string {            │                      │
│  │   return `                           │                      │
│  │     <div>                             │                      │
│  │       <h1>${this.companyName}</h1>   │                      │
│  │       <h3>${this.catchPhrase}</h3>   │                      │
│  │     </div>                            │                      │
│  │   `;                                 │                      │
│  │ }                                    │                      │
│  └──────────────────────────────────────┘                      │
│           ↓                                                      │
│  ┌─────────────────────────┐                                   │
│  │  ┌─────────────────┐     │                                   │
│  │  │ King Group      │     │ ← HTML dengan heading tags       │
│  │  │ Persistent      │     │                                   │
│  │  │ directional     │     │                                   │
│  │  │ function        │     │                                   │
│  │  └─────────────────┘     │                                   │
│  └─────────────────────────┘                                   │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Menambah Requirement ke Interface

**Langkah 1: Update Interface**
```typescript
// SEBELUM
export interface Mappable {
  location: {
    latitude: number;
    longitude: number;
  };
}

// SESUDAH - Menambah method requirement
export interface Mappable {
  location: {
    latitude: number;
    longitude: number;
  };
  
  markerContent(): string;  // ← Requirement baru!
}
```

**Langkah 2: TypeScript Error Muncul**
```typescript
// TypeScript otomatis mengecek:
// - User punya markerContent()? → ❌ Tidak!
// - Company punya markerContent()? → ❌ Tidak!

// Error yang muncul:
// "Property 'markerContent' is missing in type 'User' 
//  but required in type 'Mappable'"
```

**Langkah 3: Implementasi Method**
```typescript
// User.ts
export class User {
  // ... properties
  
  markerContent(): string {  // ← Implement method
    return `User Name: ${this.name}`;
  }
}

// Company.ts
export class Company {
  // ... properties
  
  markerContent(): string {  // ← Implement method
    return `
      <div>
        <h1>${this.companyName}</h1>
        <h3>${this.catchPhrase}</h3>
      </div>
    `;
  }
}
```

### Konsep B: Contract-Based Development

**Apa itu Contract-Based Development?**
- Interface mendefinisikan "kontrak" atau "syarat"
- Class yang mengikuti interface HARUS memenuhi kontrak
- TypeScript memastikan kontrak dipatuhi

**Kontrak Mappable:**
```typescript
interface Mappable {
  // Requirement 1: Punya location
  location: { latitude: number; longitude: number; };
  
  // Requirement 2: Punya method markerContent
  markerContent(): string;
}
```

**Jika ingin jadi Mappable, class HARUS:**
1. Punya property `location` dengan struktur yang sesuai
2. Punya method `markerContent()` yang mengembalikan string
3. KEDUANYA wajib, tidak bisa pilih salah satu!

### Konsep C: Template Literal untuk Dynamic Content

**Template Literal Syntax:**
```typescript
// Backticks (`) untuk template literal
const name = 'Nick';
const message = `Hello, ${name}!`;
//                      ^^^^^^
//                      Interpolation

// Hasil: "Hello, Nick!"
```

**User markerContent:**
```typescript
markerContent(): string {
  // Template literal untuk inject nama
  return `User Name: ${this.name}`;
  //                      ^^^^^^^^^^
  //                      Property name di-inject
}
```

**Company markerContent:**
```typescript
markerContent(): string {
  // Multi-line template literal dengan HTML
  return `
    <div>
      <h1>${this.companyName}</h1>
      <h3>${this.catchPhrase}</h3>
    </div>
  `;
  // ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  // Multi-line string dengan HTML tags
}
```

**Keuntungan Template Literal:**
1. Bisa inject variable dinamis
2. Support multi-line
3. Bisa campur HTML
4. Lebih mudah dibaca daripada string concatenation

### Konsep D: HTML Content dalam InfoWindow

**InfoWindow mendukung HTML:**

**Plain Text (User):**
```typescript
return `User Name: ${this.name}`;
// Hasil: "User Name: Nick"
// Tampilan: Plain text
```

**HTML (Company):**
```typescript
return `
  <div>
    <h1>King Group</h1>
    <h3>Persistent directional function</h3>
  </div>
`;
// Tampilan: Dengan formatting (bold, headings, dll)
```

**HTML Tags yang umum:**
```typescript
// Heading
<h1>Title</h1>  ← Besar
<h2>Subtitle</h2> ← Sedang
<h3>Text</h3>   ← Kecil

// Division (container)
<div>Content</div>

// Paragraph
<p>Text</p>

// Bold/Italic
<strong>Bold</strong>
<em>Italic</em>

// List
<ul><li>Item 1</li><li>Item 2</li></ul>
```

### Konsep E: TypeScript Limitation - Type vs Content

**Yang TypeScript cek:**
```typescript
markerContent(): string;  ← Return type HARUS string
```

**Yang TIDAK dicek TypeScript:**
```typescript
// Isi string BENAR atau SALAH
return "gibberish nonsense";  // TypeScript: ✅ OK (ini string!)
return "<bad>html>";           // TypeScript: ✅ OK (ini juga string!)
```

**TypeScript tidak bisa:**
- Cek apakah HTML valid
- Cek apakah konten sesuai bisnis logic
- Cek apakah formatting benar
- Validasi semantic content

**Yang tetap jadi tanggung jawab developer:**
- Validasi HTML secara manual
- Memastikan konten masuk akal
- Testing di browser
- Quality assurance manual

### Konsep F: Method Naming - Interface Contract

**Penting: Nama method harus PERSIS sama!**

```typescript
interface Mappable {
  markerContent(): string;  // ← Nama: markerContent
}

// ❌ SALAH - Nama berbeda
class User {
  getMarkerInfo(): string {     // Beda nama!
    return this.name;
  }
}
// Error: Property 'markerContent' is missing

// ❌ SALAH - Typo
class User {
  markercontent(): string {      // Huruf kecil semua!
    return this.name;
  }
}
// Error: Property 'markerContent' is missing

// ✅ BENAR - Nama persis sama
class User {
  markerContent(): string {     // Persis markerContent
    return `User Name: ${this.name}`;
  }
}
// Success! Interface satisfied
```

## 4. Bedah Kode & Implementasi

### File: CustomMap.ts - Interface Update

```typescript
/// <reference types="@types/google.maps" />

// INTERFACE UPDATE - Menambah method requirement
export interface Mappable {
  location: {
    latitude: number;
    longitude: number;
  };
  
  markerContent(): string;  // ← REQUIREMENT BARU!
}

export class CustomMap {
  private googleMap: google.maps.Map;

  constructor(divId: string) {
    this.googleMap = new google.maps.Map(
      document.getElementById(divId),
      {
        zoom: 1,
        center: { lat: 0, lng: 0 }
      }
    );
  }

  addMarker(mappable: Mappable): void {
    const marker = new google.maps.Marker({
      map: this.googleMap,
      position: {
        lat: mappable.location.latitude,
        lng: mappable.location.longitude
      }
    });

    marker.addListener('click', () => {
      const infoWindow = new google.maps.InfoWindow({
        // BUKAN hardcoded content lagi!
        content: mappable.markerContent()
        //         ^^^^^^^^^^^^^^^^^^^^^^^^
        //         Panggil method dari mappable
      });

      infoWindow.open(this.googleMap, marker);
    });
  }
}
```

### File: User.ts - Method Implementation

```typescript
import faker from 'faker';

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

  // IMPLEMENTASI method dari interface Mappable
  markerContent(): string {
    // Template literal dengan inject this.name
    return `User Name: ${this.name}`;
  }
}
```

### File: Company.ts - Method Implementation dengan HTML

```typescript
import faker from 'faker';

export class Company {
  companyName: string;
  catchPhrase: string;
  location: {
    latitude: number;
    longitude: number;
  };

  constructor() {
    this.companyName = faker.company.companyName();
    this.catchPhrase = faker.company.catchPhrase();
    this.location = {
      latitude: parseFloat(faker.address.latitude()),
      longitude: parseFloat(faker.address.longitude())
    };
  }

  // IMPLEMENTASI method dari interface Mappable
  markerContent(): string {
    // Multi-line template literal dengan HTML
    return `
      <div>
        <h1>${this.companyName}</h1>
        <h3>${this.catchPhrase}</h3>
      </div>
    `;
  }
}
```

### File: index.ts - Tidak Berubah

```typescript
/// <reference types="@types/google.maps" />

import { User } from './User';
import { Company } from './Company';
import { CustomMap } from './CustomMap';

const user = new User();
const company = new Company();

const map = new CustomMap('map');

// Tidak ada perubahan di sini!
// Interface memastikan User dan Company punya method yang dibutuhkan
map.addMarker(user);
map.addMarker(company);

// Hasil:
// - User marker → Popup: "User Name: Nick"
// - Company marker → Popup: "King Group" + "Persistent directional function"
```

## 5. Testing - Hasil di Browser

```
Buka Browser → Refresh → Klik Marker

HASIL YANG DIHARAPAN:

┌─────────────────────────────────────────────────────────────┐
│  Klik User Marker:                                          │
│  ┌──────────────────┐                                       │
│  │ User Name: Nick  │ ← Plain text                          │
│  └──────────────────┘                                       │
│                                                             │
│  Klik Company Marker:                                       │
│  ┌──────────────────┐                                       │
│  │  King Group      │ ← H1 - besar & bold                  │
│  │  Persistent      │ ← H3 - sedang                         │
│  │  directional     │                                       │
│  │  function        │                                       │
│  └──────────────────┘                                       │
└─────────────────────────────────────────────────────────────┘

VERIFIKASI:
✅ User menampilkan nama yang unik (random)
✅ Company menampilkan nama dan catchphrase yang unik
✅ Setiap marker punya konten yang berbeda
✅ HTML formatting bekerja untuk Company
✅ Tidak ada error di console
```

## 6. Ringkasan Perubahan

| Aspect | Sebelum | Sesudah |
|--------|---------|---------|
| **Interface Mappable** | Hanya `location` | `location` + `markerContent()` |
| **InfoWindow Content** | Hardcoded "Hi there" | Dinamis dari method |
| **User Class** | Tidak punya `markerContent()` | Punya method untuk konten |
| **Company Class** | Tidak punya `markerContent()` | Punya method untuk konten |
| **Marker Popup** | Sama untuk semua | Berbeda untuk User vs Company |
| **Scalability** | Tidak customizable | Mudah customize per class |

## 7. Interface Requirements Checklist

```
MAPPABLE INTERFACE REQUIREMENTS:

✅ Requirement 1: LOCATION
  - location: { latitude: number, longitude: number }
  - User: ✅ Punya
  - Company: ✅ Punya

✅ Requirement 2: MARKER CONTENT METHOD
  - markerContent(): string
  - User: ✅ Punya - returns template literal
  - Company: ✅ Punya - returns HTML

STATUS:
  User dan Company sepenuhnya memenuhi interface Mappable!
  Tidak ada TypeScript error!
  Semua marker menampilkan konten yang sesuai!
```

## Kesimpulan

1. **Interface Evolution** - Interface bisa di-update dengan requirements baru
2. **Contract Enforcement** - TypeScript memastikan semua class memenuhi interface
3. **Method Implementation** - Setiap class mengimplementasikan `markerContent()` sesuai kebutuhan
4. **Template Literals** - Digunakan untuk inject data dinamis ke string
5. **HTML Content** - Company menggunakan HTML tags untuk formatting
6. **TypeScript Limitation** - Hanya cek tipe, tidak cek konten/validitas HTML

**Poin Utama:** Ini adalah contoh sempurna **power of interfaces**! Dengan menambahkan satu method ke interface, kita memaksa SEMUA class yang mengimplementasikannya untuk menyediakan konten mereka sendiri. User dan Company sekarang bertanggung jawab atas konten mereka masing-masing, dan CustomMap tinggal memanggil method tersebut tanpa perlu tahu detail implementasinya. Ini adalah **separation of concerns** yang sangat baik!

**Progress Project:** InfoWindow sekarang **personalized** dan **informative**! Setiap marker menampilkan informasi yang spesifik dan relevan. Interface `Mappable` terus berevolusi menambah requirements dan memaksa implementasi yang proper. Code semakin modular dan maintainable!
