# Perbandingan Interface vs Abstract Class - Kapan Menggunakan Yang Mana?

## 1. Inti Pembahasan (TL;DR)

Interface dan Abstract Class sama-sama bisa membuat kontrak antar class, tapi tujuannya berbeda. **Interface** untuk objek yang sangat berbeda (loose coupling), sementara **Abstract Class** untuk objek yang sangat mirip dan berkaitan erat (inheritance). Gunakan **interface dulu** sebagai solusi default, kecuali objek-objek tersebut sangat closely related, baru gunakan **abstract class**.

## 2. Visualisasi Konsep (Interface vs Abstract Class)

### Tabel Perbandingan: Interface vs Abstract Class

| Aspek | Interface | Abstract Class |
|-------|-----------|----------------|
| **Tujuan Utama** | Kontrak untuk objek berbeda | Kontrak + implementasi untuk inheritance |
| **Coupling** | Loose coupling (longgar) | Strong coupling (erat) |
| **Hubungan Class** | Class bisa sangat berbeda | Class harus closely related |
| **Implementasi** | Hanya signature method | Bisa punya method dengan implementasi |
| **Multiple Inheritance** | ✅ Bisa implement banyak interface | ❌ Hanya bisa extend satu class |
| **Instansiasi** | ❌ Tidak bisa diinstansiasi | ❌ Tidak bisa diinstansiasi |
| **Keyword** | `interface` | `abstract class` |
| **Penggunaan Method** | Class harus implementasi sendiri | Bisa reuse method dari parent |
| **Contoh Klasik** | Google Maps + User + Company | Sorter + Collection classes |

### Diagram: Interface untuk Objek Berbeda (Google Maps Example)

```
┌─────────────────────────────────────────────────────────────────┐
│                    INTERFACE - MAPPABLE                         │
│                 (Kontrak untuk objek berbeda)                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  interface Mappable {                                            │
│    markerContent(): string;                                      │
│  }                                                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
         ▲                    ▲                    ▲
         │                    │                    │
         │ implements         │ implements         │ implements
         │                    │                    │
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│     USER        │  │    COMPANY      │  │  CUSTOM REPORT  │
│  (Very Different)│  │  (Very Different)│  │  (Very Different)│
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ • name          │  │ • companyName    │  │ • reportTitle   │
│ • email         │  │ • catchPhrase    │  │ • data          │
│ • location      │  │ • address        │  │ • author        │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ markerContent() │  │ markerContent() │  │ markerContent() │
│   return name   │  │ return company  │  │ return report   │
└─────────────────┘  └─────────────────┘  └─────────────────┘

Keuntungan:
✅ Loose coupling - User/Company tidak saling bergantung
✅ Bisa digunakan sendiri tanpa yang lain
✅ Fleksibel - mudah tambah class baru
✅ Setiap class punya implementasi unik
```

### Diagram: Abstract Class untuk Objek Mirip (Sorting Example)

```
┌─────────────────────────────────────────────────────────────────┐
│              ABSTRACT CLASS - SORTER                            │
│           (Kontrak + Inheritance untuk mirip)                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  abstract class Sorter {                                         │
│    sort(): void { /* Reusable implementation */ }               │
│    abstract compare(): boolean;                                  │
│    abstract swap(): void;                                        │
│    abstract length: number;                                      │
│  }                                                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
                           ▲           ▲           ▲
                           │           │           │
                           │ extends   │ extends   │ extends
                           │           │           │
┌─────────────────────┐  ┌───────────────┐  ┌──────────────┐
│ NumbersCollection   │  │CharactersColl.│  │  LinkedList   │
│  (Very Similar)     │  │ (Very Similar)│  │ (Very Similar)│
├─────────────────────┤  ├───────────────┤  ├──────────────┤
│ • data: number[]    │  │ • data: string │  │ • node: Node  │
│ • Collection of     │  │ • Collection of│  │ • Collection  │
│   numbers           │  │   characters   │  │   of nodes    │
├─────────────────────┤  ├───────────────┤  ├──────────────┤
│ compare() ✅        │  │ compare() ✅   │  │ compare() ✅  │
│ swap() ✅           │  │ swap() ✅      │  │ swap() ✅     │
│ length ✅           │  │ length ✅      │  │ length ✅     │
│ sort() [inherited] ✅│  │ sort() [inherited] ✅│ sort() [inherited] ✅│
└─────────────────────┘  └───────────────┘  └──────────────┘

Keuntungan:
✅ Code reuse - sort() hanya ditulis sekali
✅ Strong coupling - tapi OK karena sangat related
✅ Shared functionality - semua punya sort()
✅ Enforced contract - child harus implementasi abstract method
```

### Alur Keputusan: Interface vs Abstract Class

```
MULAI: Butuh kontrak antar class
         │
         ▼
┌─────────────────────────────────────────┐
│ Apakah objek-objek ini SANGAT BERBEDA?  │
│ (User vs Company vs Map vs Report)       │
└─────────────────────────────────────────┘
         │
         ├── YA ──→ GUNAKAN INTERFACE
         │           ✅ Loose coupling
         │           ✅ Fleksibel
         │           ✅ Bisa implement banyak
         │
         └── TIDAK ──→ Lanjut
                      │
                      ▼
         ┌───────────────────────────────────────┐
         │ Apakah objek-objek ini SANGAT MIRIP?  │
         │ (Numbers vs Characters vs Linked List) │
         └───────────────────────────────────────┘
                      │
                      ├── YA ──→ GUNAKAN ABSTRACT CLASS
                      │           ✅ Code reuse
                      │           ✅ Shared logic
                      │           ✅ Inheritance
                      │
                      └── TIDAK ──→ Pertimbangkan lagi
                                    atau gunakan Interface
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep A: Interface untuk Loose Coupling

**Definisi dari transkrip:**
> "Interface allows us to easily set up a contract between different classes"
> "Interfaces generally promote very loose coupling"

**Apa itu Loose Coupling:**
- Class yang bergantung satu sama lain tapi tidak secara langsung
- Class bisa berdiri sendiri (independent)
- Perubahan di satu class tidak mempengaruhi class lain secara drastis
- Hubungan seperti "kontrak" bukan "ketergantungan"

**Contoh: Google Maps + User + Company**
```typescript
interface Mappable {
  markerContent(): string;
}

class User implements Mappable {
  constructor(public name: string, public email: string, public location: Location) {}

  markerContent(): string {
    return `User Name: ${this.name}`;
  }
}

class Company implements Mappable {
  constructor(public companyName: string, public catchPhrase: string, public location: Location) {}

  markerContent(): string {
    return `Company Name: ${this.companyName}`;
  }
}
```

**Kenapa cocok pakai interface:**
1. **User dan Company sangat berbeda:**
   - User punya name, email
   - Company punya companyName, catchPhrase
   - Tujuan mereka berbeda

2. **Loose coupling:**
   - User bisa digunakan tanpa Company
   - Company bisa digunakan tanpa User
   - Keduanya bisa digunakan tanpa Map

3. **Fleksibilitas:**
   - Bisa tambah class baru (misalnya `Restaurant`) yang implements Mappable
   - Tidak perlu mengubah User atau Company

### Konsep B: Abstract Class untuk Strong Coupling

**Definisi dari transkrip:**
> "Abstract class makes it really easy for us to set up a contract... but this is way more about inheritance"
> "It really strongly couples different classes together"

**Apa itu Strong Coupling:**
- Class sangat bergantung satu sama lain
- Child class tidak bisa berfungsi tanpa parent class
- Parent class tidak berguna tanpa child class
- Hubungan inheritance yang erat

**Contoh: Sorter + Collection Classes**
```typescript
abstract class Sorter {
  sort(): void {
    // Reusable implementation
  }

  abstract compare(leftIndex: number, rightIndex: number): boolean;
  abstract swap(leftIndex: number, rightIndex: number): void;
  abstract length: number;
}

class NumbersCollection extends Sorter {
  // Strongly coupled ke Sorter
  // Tidak bisa berfungsi tanpa Sorter
  compare(leftIndex: number, rightIndex: number): boolean { ... }
  swap(leftIndex: number, rightIndex: number): void { ... }
  get length(): number { ... }
}
```

**Kenapa cocok pakai abstract class:**
1. **Numbers, Characters, LinkedList sangat mirip:**
   - Semua adalah collection
   - Semua butuh sorting
   - Semua punya data structure yang mirip

2. **Strong coupling (tapi OK):**
   - NumbersCollection tidak bisa sort tanpa Sorter
   - Sorter tidak berguna tanpa NumbersCollection/CharactersCollection/LinkedList
   - Tapi ini OK karena mereka sangat related

3. **Code reuse:**
   - Method `sort()` hanya ditulis sekali
   - Semua child class dapat implementasi yang sama

### Konsep C: Perbedaan Utama - Coupling

**Tabel: Tingkat Coupling**

| Skenario | Interface | Abstract Class |
|----------|-----------|----------------|
| **Hubungan** | Longgar (Loose) | Erat (Strong) |
| **Kemandirian** | Class bisa berdiri sendiri | Class saling bergantung |
| **Dampak perubahan** | Minimal | Signifikan |
| **Pemisahan** | Bisa dipisah total | Sulit dipisah |

**Contoh Interface (Loose Coupling):**
```typescript
// User bisa digunakan sendiri
const user = new User("John", "john@email.com", location);
console.log(user.name); // ✅ Bisa

// Company bisa digunakan sendiri
const company = new Company("Acme Corp", "We do stuff", location);
console.log(company.companyName); // ✅ Bisa

// User tidak butuh Company untuk exist
// Company tidak butuh User untuk exist
```

**Contoh Abstract Class (Strong Coupling):**
```typescript
// NumbersCollection butuh Sorter untuk sort
const numbers = new NumbersCollection([10, 3, -5]);
numbers.sort(); // Memanggil method dari Sorter

// Tanpa Sorter, NumbersCollection tidak bisa sort
// Sorter tanpa child class tidak berguna
// Mereka saling membutuhkan
```

### Konsep D: Kapan Menggunakan Interface

**Gunakan INTERFACE ketika:**
1. ✅ Objek sangat berbeda (dissimilar objects)
2. ✅ Objek punya tujuan yang berbeda
3. ✅ Ingin loose coupling
4. ✅ Ingin fleksibilitas untuk implementasi berbeda
5. ✅ Perlu multiple inheritance (implement banyak interface)

**Contoh kasus:**
- Google Maps dengan User, Company, Restaurant, Hotel
- Payment system dengan CreditCard, PayPal, BankTransfer
- Notification dengan Email, SMS, PushNotification

### Konsep E: Kapan Menggunakan Abstract Class

**Gunakan ABSTRACT CLASS ketika:**
1. ✅ Objek sangat mirip (closely related)
2. ✅ Ada shared functionality yang bisa di-reuse
3. ✅ Ingin enforce kontrak + provide implementation
4. ✅ Membangun hirarki inheritance
5. ✅ Child class butuh method dari parent

**Contoh kasus:**
- Collection classes (Numbers, Characters, LinkedList)
- Shape classes (Circle, Rectangle, Triangle semua extends Shape)
- Animal classes (Dog, Cat, Bird semua extends Animal)

### Konsep F: Default Approach - Interface Dulu

**Rekomendasi dari transkrip:**
> "In general, we always want to first reach for interfaces as a solution to code reuse"

**Alur pikir:**
```
BUTUH KONTRAK ANTAR CLASS
         ↓
   GUNAKAN INTERFACE (Default)
         ↓
   ADA MASALAH?
         ↓
   ┌─────────────────────────────────┐
   │ Cek: Apakah objek sangat mirip? │
   │ Apakah ada code yang bisa reuse? │
   └─────────────────────────────────┘
         ↓
   YA → Pertimbangkan Abstract Class
   TIDAK → Tetap pakai Interface
```

**Kenapa interface dulu:**
1. **Lebih fleksibel** - Class bisa implement banyak interface
2. **Loose coupling** - Perubahan lebih mudah
3. **Clear separation** - Class lebih independent
4. **Better testing** - Mudah untuk mock dan test

### Konsep G: Interface vs Abstract Class di Project Ini

**Sebelumnya (Interface approach):**
```typescript
interface Sortable {
  compare(leftIndex: number, rightIndex: number): boolean;
  swap(leftIndex: number, rightIndex: number): void;
  length: number;
}

class NumbersCollection implements Sortable {
  // Implementasi semua method
}

// Usage
const collection = new NumbersCollection([10, 3, -5]);
const sorter = new Sorter(collection);
sorter.sort();
```

**Keuntungan Interface:**
- ✅ NumbersCollection bisa digunakan sendiri
- ✅ Sorter bisa digunakan dengan class lain
- ✅ Loose coupling antara Sorter dan Collections

**Sekarang (Abstract Class approach):**
```typescript
abstract class Sorter {
  sort(): void { /* implementation */ }
  abstract compare(leftIndex: number, rightIndex: number): boolean;
  abstract swap(leftIndex: number, rightIndex: number): void;
  abstract length: number;
}

class NumbersCollection extends Sorter {
  // Implementasi abstract method
  // sort() otomatis tersedia
}

// Usage
const collection = new NumbersCollection([10, 3, -5]);
collection.sort(); // Langsung panggil sort
```

**Keuntungan Abstract Class:**
- ✅ Method `sort` hanya ditulis sekali
- ✅ Code yang lebih bersih
- ✅ Enforced contract (child wajib implementasi)
- ✅ Shared logic di satu tempat

**Kenapa abstract class lebih cocok di sini:**
- NumbersCollection, CharactersCollection, LinkedList **sangat mirip**
- Semua adalah **collections**
- Semua butuh **sorting**
- Ada **shared logic** (method sort) yang bisa di-reuse

## 4. Bedah Kode & Error

### Kode: Interface untuk Objek Berbeda

```typescript
// Mappable.ts
export interface Mappable {
  markerContent(): string;
}

// User.ts
export class User implements Mappable {
  constructor(
    public name: string,
    public email: string,
    public location: Location
  ) {}

  markerContent(): string {
    return `User Name: ${this.name}`;
  }
}

// Company.ts
export class Company implements Mappable {
  constructor(
    public companyName: string,
    public catchPhrase: string,
    public location: Location
  ) {}

  markerContent(): string {
    return `Company Name: ${this.companyName}`;
  }
}

// Map.ts (penggunaan interface)
export class CustomMap {
  private googleMap: google.maps.Map;

  constructor(divId: string) {
    this.googleMap = new google.maps.Map(document.getElementById(divId), {
      zoom: 1,
      center: { lat: 0, lng: 0 }
    });
  }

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

// Usage
const user = new User("John", "john@email.com", location);
const company = new Company("Acme", "We do stuff", location);

const map = new CustomMap('map');
map.addMarker(user); // ✅ Bisa
map.addMarker(company); // ✅ Bisa

console.log(user.name); // ✅ User bisa digunakan sendiri
console.log(company.companyName); // ✅ Company bisa digunakan sendiri
```

**Keuntungan Interface:**
- User dan Company sangat berbeda tapi sama-sama bisa ditambahkan ke map
- User dan Company bisa digunakan sendiri tanpa map
- Bisa mudah tambah class baru (misalnya `Restaurant`) yang implements Mappable

### Kode: Abstract Class untuk Objek Mirip

```typescript
// Sorter.ts
export abstract class Sorter {
  // Shared implementation - reusable logic
  sort(): void {
    const { length } = this;

    for (let i = 0; i < length; i++) {
      for (let j = 0; j < length - i - 1; j++) {
        if (this.compare(j, j + 1)) {
          this.swap(j, j + 1);
        }
      }
    }
  }

  // Contract yang harus dipenuhi child class
  abstract compare(leftIndex: number, rightIndex: number): boolean;
  abstract swap(leftIndex: number, rightIndex: number): void;
  abstract length: number;
}

// NumbersCollection.ts
export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();
  }

  get length(): number {
    return this.data.length;
  }

  compare(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }

  swap(leftIndex: number, rightIndex: number): void {
    const temp = this.data[leftIndex];
    this.data[leftIndex] = this.data[rightIndex];
    this.data[rightIndex] = temp;
  }
}

// CharactersCollection.ts
export class CharactersCollection extends Sorter {
  constructor(public data: string) {
    super();
  }

  get length(): number {
    return this.data.length;
  }

  compare(leftIndex: number, rightIndex: number): boolean {
    return (
      this.data[leftIndex].toLowerCase() > this.data[rightIndex].toLowerCase()
    );
  }

  swap(leftIndex: number, rightIndex: number): void {
    const characters = this.data.split('');
    const temp = characters[leftIndex];
    characters[leftIndex] = characters[rightIndex];
    characters[rightIndex] = temp;
    this.data = characters.join('');
  }
}

// Usage
const numbers = new NumbersCollection([10, 3, -5, 0]);
numbers.sort(); // ✅ Method sort dari parent class

const chars = new CharactersCollection('xaCFbD');
chars.sort(); // ✅ Method sort dari parent class

// NumbersCollection tidak bisa digunakan tanpa Sorter
// (karena butuh method sort dari Sorter)
// Sorter tidak berguna tanpa child class
// (karena butuh implementasi compare, swap, length)
```

**Keuntungan Abstract Class:**
- Method `sort` hanya ditulis sekali
- Semua collection class mendapat sorting functionality yang sama
- Enforced contract - child class wajib implementasi abstract method

### Perbandingan: Kelebihan dan Kekurangan

### Tabel: Interface - Kelebihan & Kekurangan

| Aspek | Kelebihan | Kekurangan |
|-------|----------|-----------|
| **Coupling** | ✅ Loose coupling - class independent | ⚠️ Tidak ada shared logic |
| **Flexibility** | ✅ Bisa implement banyak interface | ⚠️ Harus implementasi semua sendiri |
| **Multiple** | ✅ Multiple inheritance of type | ❌ Single inheritance |
| **Code** | ⚠️ Duplikasi kode mungkin terjadi | ✅ Setiap class punya kontrol penuh |
| **Testing** | ✅ Mudah untuk mock | ✅ Mudah untuk test |
| **Changes** | ✅ Perubahan minimal impact | ⚠️ Perubahan interface impact semua |

### Tabel: Abstract Class - Kelebihan & Kekurangan

| Aspek | Kelebihan | Kekurangan |
|-------|----------|-----------|
| **Coupling** | ⚠️ Strong coupling - class dependent | ❌ Class tidak bisa berdiri sendiri |
| **Flexibility** | ⚠️ Hanya bisa extend satu class | ✅ Shared logic di parent |
| **Multiple** | ❌ Tidak bisa multiple inheritance | ✅ Single inheritance |
| **Code** | ✅ Code reuse - less duplication | ⚠️ Class terikat ke parent |
| **Testing** | ⚠️ Lebih sulit untuk mock | ⚠️ Butuh parent untuk test |
| **Changes** | ⚠️ Perubahan parent impact child | ✅ Perubahan centralised |

### Checklist: Memilih Antara Interface dan Abstract Class

**Gunakan INTERFACE jika:**
- [ ] Objek sangat berbeda (dissimilar)
- [ ] Ingin loose coupling
- [ ] Perlu multiple inheritance
- [ ] Tidak ada shared logic
- [ ] Ingin fleksibilitas maksimal

**Gunakan ABSTRACT CLASS jika:**
- [ ] Objek sangat mirip (closely related)
- [ ] Ada shared functionality yang bisa reuse
- [ ] Membangun hirarki class
- [ ] Ingin enforce contract + provide implementation
- [ ] Child class butuh method dari parent

### Poin Penting dari Transkrip

1. **"We don't actually need the interface anymore"**
   - Di project sorting, interface Sortable tidak digunakan lagi
   - Abstract class sudah menggantikan perannya
   - Tapi bukan berarti interface tidak penting

2. **"Interface allows us to easily set up a contract between different classes"**
   - Interface membuat kontrak tanpa implementasi
   - Setiap class implementasi sesuai kebutuhan
   - Sangat cocok untuk objek berbeda

3. **"Interfaces generally promote very loose coupling"**
   - Class tidak saling bergantung secara langsung
   - Bisa digunakan secara terpisah
   - Perubahan minimal impact

4. **"User and a company were very different from a map. Those were very dissimilar objects"**
   - Ini indikasi kuat untuk menggunakan interface
   - Objek dengan tujuan berbeda
   - Struktur data berbeda

5. **"Because a sorter was very closely related to the numbers collection... that was probably a better scenario to start thinking about inheritance and abstract classes"**
   - Sorter dan Collections sangat related
   - Semua adalah collections
   - Semua butuh sorting
   - Shared functionality ada

6. **"This is way more about inheritance and trying to make use of some methods from a parent class on a child"**
   - Abstract class fokus pada inheritance
   - Reuse method dari parent
   - Child class dapat functionality dari parent

7. **"It really strongly couples different classes together"**
   - Abstract class membuat strong coupling
   - Child class tidak bisa berfungsi tanpa parent
   - Parent class tidak berguna tanpa child

8. **"These child classes can't function correctly without the sorter. And likewise, the sorter by itself is pointless without those child classes"**
   - Mereka saling membutuhkan
   - Tidak bisa dipisah
   - Tapi ini OK karena sangat related

9. **"With the interface based approach, all those classes could really live separately and they would still be able to function appropriately"**
   - Dengan interface, class lebih independent
   - Bisa digunakan sendiri
   - NumbersCollection bisa digunakan tanpa Sorter

10. **"In general, we always want to first reach for interfaces as a solution to code reuse"**
    - Interface adalah solusi default/utama
    - Gunakan interface dulu
    - Pertimbangkan abstract class jika objek sangat related

### Rangkuman Keputusan

```
DECISION TREE: Interface vs Abstract Class
═══════════════════════════════════════════════════════════════════

SCENARIO 1: Google Maps Example
├── User, Company, Restaurant
├── Sangat berbeda (dissimilar)
├── Tujuan berbeda (untuk mapping saja)
└── SOLUSI: INTERFACE ✅
    └── Mappable interface

SCENARIO 2: Sorting Example
├── NumbersCollection, CharactersCollection, LinkedList
├── Sangat mirip (closely related)
├── Sama-sama collection, sama-sama butuh sort
├── Ada shared logic (method sort)
└── SOLUSI: ABSTRACT CLASS ✅
    └── Sorter abstract class

DEFAULT APPROACH:
└── Gunakan INTERFACE dulu
    └── Kecuali objek sangat closely related
        └→ Baru pertimbangkan ABSTRACT CLASS

KEY FACTORS:
1. Seberapa mirip objek-objeknya?
2. Apakah ada shared logic yang bisa reuse?
3. Seberapa erat coupling yang diinginkan?
4. Apakah perlu multiple inheritance?
```
