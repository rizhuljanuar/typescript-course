# Introduction dan Project Overview - Aplikasi Pertama

## 1. Inti Pembahasan (TL;DR)
Setelah mempelajari syntax dasar TypeScript, sekarang saatnya membangun **aplikasi pertama**! Kita akan fokus pada **design patterns** - bagaimana menggunakan TypeScript secara efektif dalam aplikasi nyata dan menulis **reusable code** dengan classes dan interfaces. Project pertama adalah web app yang menampilkan **User** dan **Company** yang di-generate secara random pada **Google Map** berdasarkan koordinat location (latitude & longitude). Kita akan menggunakan **Parcel Bundler** untuk menjalankan TypeScript di browser dengan mudah (pengganti `ts-node`).

---

## 2. Visualisasi Konsep (Project Overview)

### Diagram Aplikasi yang Akan Dibangun

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    APLIKASI PERTAMA - GOOGLE MAP                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     GOOGLE MAP (BROWSER)                        │   │
│  │                                                                 │   │
│  │     📍 User Marker          🏢 Company Marker                   │   │
│  │     (Random Position)       (Random Position)                   │   │
│  │                                                                 │   │
│  │     ┌──────────────┐      ┌──────────────┐                     │   │
│  │     │   John Doe   │      │   Acme Corp  │                     │   │
│  │     │   Age: 28    │      │   Tech       │                     │   │
│  │     │   Loc: x,y   │      │   Loc: a,b   │                     │   │
│  │     └──────────────┘      └──────────────┘                     │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    DATA FLOW                                     │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │  1. Generate Random Data                                        │   │
│  │     → User: {name, lastName, age, location: {lat, lng}}        │   │
│  │     → Company: {companyName, business, location: {lat, lng}}   │   │
│  │                                                                 │   │
│  │  2. Create Markers on Map                                       │   │
│  │     → User marker di lokasi random                              │   │
│  │     → Company marker di lokasi random                           │   │
│  │                                                                 │   │
│  │  3. Display Info                                                │   │
│  │     → Klik marker untuk melihat detail                          │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Tabel Perbandingan: Sebelum vs Sesudah Section Ini

| Aspek | Sebelum (Section 1-8) | Sesudah (Section 9+) |
|--------|----------------------|---------------------|
| **Fokus** | Syntax dasar TypeScript | Design patterns & aplikasi nyata |
| **Tool** | `ts-node` (terminal) | Parcel Bundler (browser) |
| **Output** | Console log | Web app dengan Google Map |
| **Tujuan** | Paham syntax | Paham reusable code dengan classes/interfaces |
| **Scale** | Kode snippets | Aplikasi lengkap |

### Tabel Struktur Data Aplikasi

| Entity | Properties | Contoh |
|--------|------------|--------|
| **User** | `name`, `lastName`, `age`, `location: {lat, lng}` | `{name: "John", lastName: "Doe", age: 28, location: {lat: 40.7, lng: -74.0}}` |
| **Company** | `companyName`, `business`, `location: {lat, lng}` | `{companyName: "Acme Corp", business: "Tech", location: {lat: 40.8, lng: -73.9}}` |
| **Location** | `lat` (latitude), `lng` (longitude) | `{lat: 40.7128, lng: -74.0060}` (New York) |

---

## 3. Penjelasan Detail (Step-by-Step)

### Transisi dari Syntax ke Aplikasi
- **Section 1-8**: Syntax dasar TypeScript (types, interfaces, classes, methods, fields)
- **Section 9+**: Design patterns dan aplikasi nyata
- Tujuan: Memahami cara menggunakan TypeScript secara **efektif** dalam aplikasi

### Fokus Utama: Design Patterns
- Bagaimana menggunakan TypeScript dengan baik di dalam aplikasi
- Memanfaatkan features TypeScript untuk **reusable code**
- **Classes** dan **Interfaces** sebagai primary tools

### Project Overview: Map Application
Aplikasi web yang berjalan di browser dengan fitur:
1. **Random Generation**:
   - User dengan data random (nama, last name, age)
   - Company dengan data random (company name, business type)
   
2. **Location Data**:
   - Setiap entity punya location (latitude & longitude)
   - Koordinat di-generate secara random

3. **Google Map Integration**:
   - Menampilkan markers untuk User dan Company
   - Posisi markers berdasarkan location data
   - User dan Company bisa muncul di posisi berbeda setiap kali

### Tujuan Pembelajaran
- **Familiar dengan Classes**: Menggunakan classes dalam aplikasi nyata
- **Interfaces secara Efektif**: Memahami code reuse dengan interfaces
- **Design Patterns**: Pola-pola yang umum dipakai dalam pengembangan aplikasi

### Tool: Parcel Bundler
**Apa itu Parcel Bundler?**
- Command line tool untuk menjalankan TypeScript di browser
- Alternatif dari `ts-node` (yang hanya jalan di terminal)
- Mengotomasi banyak tooling configuration

**Kenapa Parcel?**
- Mudah digunakan ("nice and easy")
- Tidak perlu setup manual yang rumit
- Fokus pada coding, bukan configuration
- Nanti akan belajar setup manual TypeScript project

**Perbandingan:**
| Tool | Environment | Use Case |
|------|-------------|----------|
| `ts-node` | Terminal | Learning syntax, quick testing |
| **Parcel** | **Browser** | **Aplikasi web nyata** |

---

## 4. Bedah Kode & Struktur Project

### Struktur Project yang Akan Dibuat

```
project/
├── index.html              // Entry point HTML
├── src/
│   ├── User.ts             // Class User
│   ├── Company.ts          // Class Company
│   ├── CustomMap.ts        // Class untuk Google Map
│   └── index.ts            // Main application logic
├── package.json            // Dependencies
└── tsconfig.json           // TypeScript config
```

### Konsep Classes yang Akan Dibuat

#### 1. Class User
```typescript
class User {
  name: string;
  lastName: string;
  age: number;
  location: {
    lat: number;
    lng: number;
  };

  constructor(name: string, lastName: string, age: number) {
    this.name = name;
    this.lastName = lastName;
    this.age = age;
    this.location = {
      lat: Math.random() * 100,  // Random latitude
      lng: Math.random() * 100   // Random longitude
    };
  }
}
```

#### 2. Class Company
```typescript
class Company {
  companyName: string;
  business: string;
  location: {
    lat: number;
    lng: number;
  };

  constructor(companyName: string, business: string) {
    this.companyName = companyName;
    this.business = business;
    this.location = {
      lat: Math.random() * 100,  // Random latitude
      lng: Math.random() * 100   // Random longitude
    };
  }
}
```

#### 3. Interface untuk Reusable Code
```typescript
// Interface yang sama untuk User dan Company
interface Mappable {
  location: {
    lat: number;
    lng: number;
  };
  markerContent(): string;  // Method untuk isi popup marker
}

// User dan Company mengimplement interface yang sama
class User implements Mappable { ... }
class Company implements Mappable { ... }
```

#### 4. CustomMap Class
```typescript
class CustomMap {
  private googleMap: google.maps.Map;

  constructor(divId: string) {
    this.googleMap = new google.maps.Map(document.getElementById(divId), {
      zoom: 1,
      center: { lat: 0, lng: 0 }
    });
  }

  // Method reusable untuk menambah marker
  addMarker(mappable: Mappable): void {
    const marker = new google.maps.Marker({
      map: this.googleMap,
      position: mappable.location
    });

    marker.addListener('click', () => {
      const infoWindow = new google.maps.InfoWindow({
        content: mappable.markerContent()
      });
      infoWindow.open(this.googleMap, marker);
    });
  }
}
```

### Contoh Penggunaan di Main App

```typescript
// src/index.ts
const user = new User('John', 'Doe', 28);
const company = new Company('Acme Corp', 'Technology');

const map = new CustomMap('map');

// Code reuse! addMarker bisa untuk User dan Company
map.addMarker(user);     // Menampilkan user marker
map.addMarker(company);  // Menampilkan company marker
```

### Data Flow dalam Aplikasi

```
┌──────────────────────┐
│   index.html         │
│   <div id="map"></div>│
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   src/index.ts       │
│   - Create User      │
│   - Create Company   │
│   - Init Map         │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   CustomMap          │
│   addMarker(user)    │
│   addMarker(company) │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Google Maps API    │
│   - Show markers     │
│   - Click listeners  │
└──────────────────────┘
```

---

## Catatan Penting

🎯 **Fokus Section 9+:**
- Design patterns dengan TypeScript
- Membangun aplikasi nyata
- Code reuse dengan classes & interfaces

🗺️ **Project Pertama:**
- Web app dengan Google Maps
- Random User & Company generation
- Markers di map berdasarkan location

🛠️ **Tool Baru: Parcel Bundler**
- Pengganti `ts-node` untuk browser
- Otomasi tooling
- Setup mudah ("nice and easy")

📊 **Learning Goals:**
- Menggunakan classes dalam aplikasi
- Interfaces untuk code reuse
- Design patterns yang efektif

🔄 **Progress Kursus:**
- ✅ Syntax dasar (Section 1-8)
- 🔄 Design patterns (Section 9+)
- 🎯 Aplikasi nyata

🔜 **Langkah Berikutnya:**
Setup Parcel Bundler dan mulai building project!
