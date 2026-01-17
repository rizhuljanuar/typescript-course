# Contoh Konkret: Window & Wall - Inheritance vs Composition

## 1. Inti Pembahasan (TL;DR)
Video ini menggunakan contoh konkret Window dan Wall untuk menunjukkan **masalah inheritance** ketika ada variasi kecil (bentuk lingkaran vs persegi). Inheritance menyebabkan **code duplication** dan **class explosion** karena harus membuat hierarki paralel. **Composition** memecahkan masalah ini dengan memberikan referensi ke objek Shape (Rectangle/Circle) sehingga kode lebih reusable dan tidak perlu duplikasi untuk setiap variasi bentuk.

---

## 2. Visualisasi Masalah Inheritance

### Scenario Awal: Window dan Wall Persegi

#### Struktur Sederhana dengan Inheritance
```
┌─────────────────────────────────────────────────────────────┐
│              INHERITANCE AWAL (Masuk Akal)                  │
└─────────────────────────────────────────────────────────────┘

          Parent Class
┌─────────────────────────────────┐
│        Rectangle                │
├─────────────────────────────────┤
│  - height: number               │
│  - width: number                │
│  + area(): number               │
└────────────┬────────────────────┘
             │ extends
      ┌──────┴──────┐
      ▼             ▼
┌─────────────┐  ┌─────────────┐
│    Wall     │  │   Window    │
├─────────────┤  ├─────────────┤
│ - color     │  │ - open      │
└─────────────┘  │ - toggleOpen│
                 └─────────────┘

Hubungan:
- Wall IS-A Rectangle
- Window IS-A Rectangle
```

**Analisis:**
- ✅ Bagus! Menghindari duplikasi kode
- ✅ Wall dan Window mewarisi height, width, area()
- ✅ Masuk akal secara hierarki

### Masalah Muncul: Window Lingkaran

#### Inheritance Breaks Down
```
┌─────────────────────────────────────────────────────────────┐
│              MASALAH: Window Lingkaran                      │
└─────────────────────────────────────────────────────────────┘

 Hierarki 1: Persegi          Hierarki 2: Lingkaran
┌───────────────────┐         ┌───────────────────┐
│    Rectangle      │         │      Circle       │
├───────────────────┤         ├───────────────────┤
│ - height          │         │ - radius          │
│ - width           │         │ + area()          │
│ + area()          │         └────────┬──────────┘
└─────────┬─────────┘                  │
          │ extends                    │ extends
          ▼                            ▼
┌───────────────────┐         ┌───────────────────┐
│  RectangleWindow  │         │   CircleWindow    │
├───────────────────┤         ├───────────────────┤
│ - open: boolean   │         │ - open: boolean   │ ← DUPLIKASI!
│ + toggleOpen()    │         │ + toggleOpen()    │ ← DUPLIKASI!
└───────────────────┘         └───────────────────┘
          ↑                            ↑
          └────────────┬───────────────┘
                       │
            KEDUA CLASS INI
            ADALAH "WINDOW"
            TAPI HARUS DUPLIKASI:
            - open property
            - toggleOpen() method
```

### Visualisasi Code Duplication

#### Kode yang Terduplikasi
```typescript
// RectangleWindow.ts
class RectangleWindow extends Rectangle {
  open: boolean = false;
  toggleOpen(): void {
    this.open = !this.open;
  }
}

// CircleWindow.ts
class CircleWindow extends Circle {
  open: boolean = false;           // ← DUPLIKASI
  toggleOpen(): void {             // ← DUPLIKASI
    this.open = !this.open;
  }
}
```

**Masalah:**
- ❌ Dua class window dengan kode hampir sama
- ❌ Jika ada banyak variasi bentuk, akan banyak class
- ❌ Sulit memaintain kode duplikat
- ❌ Melanggar DRY principle (Don't Repeat Yourself)

---

## 3. Penjelasan Detail (Step-by-Step)

### Bagian 1: Model Awal dengan Inheritance

#### Class Rectangle (Parent)
```typescript
class Rectangle {
  constructor(
    public height: number,
    public width: number
  ) {}

  area(): number {
    return this.height * this.width;
  }
}
```

#### Class Wall (Child)
```typescript
class Wall extends Rectangle {
  constructor(
    height: number,
    width: number,
    public color: string
  ) {
    super(height, width);
  }
}

// Penggunaan
const wall = new Wall(10, 8, "blue");
console.log(wall.area()); // 80 (mewarisi dari Rectangle)
console.log(wall.color);  // "blue"
```

#### Class Window (Child)
```typescript
class Window extends Rectangle {
  constructor(
    height: number,
    width: number,
    public open: boolean = false
  ) {
    super(height, width);
  }

  toggleOpen(): void {
    this.open = !this.open;
  }
}

// Penggunaan
const window = new Window(5, 3);
console.log(window.area());       // 15 (mewarisi dari Rectangle)
console.log(window.open);         // false
window.toggleOpen();
console.log(window.open);         // true
```

**Analisis:**
- ✅ Struktur hierarki yang jelas
- ✅ Tidak ada duplikasi kode
- ✅ Mudah dipahami

### Bagian 2: Masalah Muncul - Circular Window

#### Tantangan: Window Lingkaran
```
Fakta:
- Rumah sering memiliki jendela lingkaran
- Jendela lingkaran memiliki properti yang SAMA dengan jendela persegi:
  - open (boolean)
  - toggleOpen() method
- Satu-satunya perbedaan: BENTUK (lingkaran vs persegi)
```

#### Solusi Inheritance: Class Explosion

**Solusi 1: Rename Existing Window**
```typescript
// RectangleWindow.ts
class RectangleWindow extends Rectangle {
  open: boolean = false;
  toggleOpen(): void {
    this.open = !this.open;
  }
}
```

**Solusi 2: Buat Circle dan CircleWindow**
```typescript
// Circle.ts
class Circle {
  constructor(public radius: number) {}

  area(): number {
    return Math.PI * this.radius * this.radius;
  }
}

// CircleWindow.ts
class CircleWindow extends Circle {
  constructor(
    radius: number,
    public open: boolean = false
  ) {
    super(radius);
  }

  toggleOpen(): void {
    this.open = !this.open;  // ← DUPLIKASI!
  }
}
```

**Perbandingan Kode:**
```typescript
// RectangleWindow
class RectangleWindow extends Rectangle {
  open: boolean = false;        // ← Duplikat
  toggleOpen(): void {          // ← Duplikat
    this.open = !this.open;
  }
}

// CircleWindow
class CircleWindow extends Circle {
  open: boolean = false;        // ← Duplikat
  toggleOpen(): void {          // ← Duplikat
    this.open = !this.open;
  }
}
```

### Bagian 3: Masalah Inheritance yang Lebih Besar

#### Explosion of Subclasses
```
Jika kita punya banyak variasi:

Window Bentuk × Fitur = Banyak Class

┌─────────────────────────────────────────────────────────┐
│         INHERITANCE: CLASS EXPLOSION                   │
└─────────────────────────────────────────────────────────┘

              RectangleWindow
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
  RectangleWindow  RectangleWindow  RectangleWindow
  (tanpa AC)      (dengan AC)     (dengan alarm)

              CircleWindow
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
    CircleWindow  CircleWindow    CircleWindow
    (tanpa AC)   (dengan AC)     (dengan alarm)

TriangleWindow
      │
  ┌───┴────┐
  ▼        ▼
... dan seterusnya...

HASIL: Puluhan class dengan kode duplikat!
```

---

## 4. Solusi dengan Composition

### Struktur Composition

#### Interface Shape
```typescript
interface Shape {
  area(): number;
}
```

#### Class Concrete Shapes
```typescript
class Rectangle implements Shape {
  constructor(
    public height: number,
    public width: number
  ) {}

  area(): number {
    return this.height * this.width;
  }
}

class Circle implements Shape {
  constructor(public radius: number) {}

  area(): number {
    return Math.PI * this.radius * this.radius;
  }
}
```

#### Class Wall dengan Composition
```typescript
class Wall {
  constructor(
    public color: string,
    public dimensions: Shape  // ← Composition
  ) {}

  area(): number {
    return this.dimensions.area();  // ← Delegation
  }
}

// Penggunaan
const rectangularWall = new Wall(
  "blue",
  new Rectangle(10, 8)
);

const circularWall = new Wall(
  "red",
  new Circle(5)
);

console.log(rectangularWall.area()); // 80
console.log(circularWall.area());    // 78.54
```

#### Class Window dengan Composition
```typescript
class Window {
  constructor(
    public dimensions: Shape,  // ← Composition
    public open: boolean = false
  ) {}

  area(): number {
    return this.dimensions.area();  // ← Delegation
  }

  toggleOpen(): void {
    this.open = !this.open;
  }
}

// Penggunaan
const rectangularWindow = new Window(
  new Rectangle(5, 3)
);

const circularWindow = new Window(
  new Circle(2)
);

console.log(rectangularWindow.area());  // 15
console.log(circularWindow.area());     // 12.57

rectangularWindow.toggleOpen();
console.log(rectangularWindow.open);    // true
```

### Visualisasi Composition

#### Struktur Composition
```
┌─────────────────────────────────────────────────────────────┐
│               COMPOSITION: FLEXIBLE                         │
└─────────────────────────────────────────────────────────────┘

        Interface Shape
┌─────────────────────────────────┐
│  + area(): number               │
└────────────┬────────────────────┘
             │ implements
      ┌──────┴──────┐
      ▼             ▼
┌─────────────┐  ┌─────────────┐
│  Rectangle  │  │   Circle    │
├─────────────┤  ├─────────────┤
│ - height    │  │ - radius    │
│ - width     │  │ + area()    │
│ + area()    │  └─────────────┘
└─────────────┘
      │             │
      │ used by     │ used by
      └──────┬──────┘
             ▼
┌─────────────────────────────────┐
│           Window                │
├─────────────────────────────────┤
│ - dimensions: Shape             │ ← Reference ke Shape
│ - open: boolean                 │
│ + toggleOpen()                  │
│ + area(): number {              │ ← Delegasi ke dimensions.area()
│     return this.dimensions      │
│              .area()            │
│   }                             │
└─────────────────────────────────┘

Penggunaan:
- Window dengan Rectangle → new Window(new Rectangle(5, 3))
- Window dengan Circle → new Window(new Circle(2))
- Window dengan Triangle → new Window(new Triangle(3, 4, 5))
- SAMA SEKALI tidak perlu ubah class Window!
```

### Perbandingan Kode

#### Inheritance (Masalah)
```typescript
// Perlu buat class terpisah untuk setiap bentuk
class RectangleWindow extends Rectangle {
  open: boolean = false;
  toggleOpen(): void { this.open = !this.open; }
}

class CircleWindow extends Circle {
  open: boolean = false;        // ← Duplikat
  toggleOpen(): void {          // ← Duplikat
    this.open = !this.open;
  }
}

class TriangleWindow extends Triangle {
  open: boolean = false;        // ← Duplikat lagi
  toggleOpen(): void {          // ← Duplikat lagi
    this.open = !this.open;
  }
}
```

#### Composition (Solusi)
```typescript
// Satu class Window untuk semua bentuk!
class Window {
  constructor(
    public dimensions: Shape,
    public open: boolean = false
  ) {}

  area(): number {
    return this.dimensions.area();
  }

  toggleOpen(): void {
    this.open = !this.open;
  }
}

// Penggunaan untuk berbagai bentuk
const rectWindow = new Window(new Rectangle(5, 3));
const circleWindow = new Window(new Circle(2));
const triangleWindow = new Window(new Triangle(3, 4, 5));
```

---

## 5. Hubungan dengan Kasus Kita (MatchReader)

### Parallel: Window ↔ MatchReader

```
CONTOH WINDOW/WALL                     KASUS KITA
-----------------------------------    ----------------------------------
Window                               MatchReader
├── dimensions: Shape                ├── reader: DataReader
├── open: boolean                    ├── matches: MatchData[]
└── area() delegasi ke dimensions    └── load() delegasi ke reader

Rectangle/Circle                     CSVFileReader/APIReader
├── area()                           ├── read()
└── implements Shape                 └── implements DataReader
```

### Visualisasi Parallel

#### Composition di MatchReader
```
┌─────────────────────────────────────────────────────────────┐
│            COMPOSITION DI MATCHREADER                       │
└─────────────────────────────────────────────────────────────┘

      Interface DataReader
┌─────────────────────────────────┐
│  + read(): void                 │
│  - data: string[][]             │
└────────────┬────────────────────┘
             │ implements
      ┌──────┴──────┐
      ▼             ▼
┌─────────────┐  ┌─────────────┐
│CSVFileReader│  │ APIReader   │
├─────────────┤  ├─────────────┤
│ - filename  │  │ - url       │
│ + read()    │  │ + read()    │
└─────────────┘  └─────────────┘
      │             │
      │ used by     │ used by
      └──────┬──────┘
             ▼
┌─────────────────────────────────┐
│        MatchReader              │
├─────────────────────────────────┤
│ - reader: DataReader            │ ← Reference ke DataReader
│ - matches: MatchData[]          │
│ + load(): void {                │ ← Delegasi ke reader.read()
│     this.reader.read();         │
│     this.matches = transform(); │
│   }                             │
└─────────────────────────────────┘

Penggunaan:
- MatchReader dengan CSV → new MatchReader(new CSVFileReader('file.csv'))
- MatchReader dengan API → new MatchReader(new APIReader('url'))
- MatchReader dengan DB → new MatchReader(new DatabaseReader('conn'))
```

### Fleksibilitas Composition

#### Mudah Menambahkan Reader Baru
```typescript
// Hari ini: CSV
const csvReader = new CSVFileReader('football.csv');
const matchReader = new MatchReader(csvReader);

// Bulan depan: API
const apiReader = new APIReader('https://api.football.com');
const matchReader = new MatchReader(apiReader);

// Kode MatchReader SAMA SEKALI tidak berubah!
```

#### Tidak Perlu Duplicate Code
```typescript
// Hanya SATU class MatchReader
class MatchReader {
  constructor(public reader: DataReader) {}
  load(): void { ... }
}

// Tidak perlu:
// class CSVMatchReader extends CSVFileReader { ... }
// class APIMatchReader extends APIReader { ... }
// class DBMatchReader extends DatabaseReader { ... }
// dll...
```

---

## 6. Kelebihan Composition

### 1. Menghindari Code Duplication
```
INHERITANCE:
- RectangleWindow: open + toggleOpen()
- CircleWindow: open + toggleOpen() ← Duplikat
- TriangleWindow: open + toggleOpen() ← Duplikat

COMPOSITION:
- Window: open + toggleOpen() ← Satu kali saja!
- Bisa pakai Rectangle, Circle, atau Triangle
```

### 2. Mudah Menambahkan Variasi
```typescript
// Inheritance: Perlu buat class baru
class EllipseWindow extends Ellipse {
  open: boolean = false;        // Duplikat lagi
  toggleOpen(): void { ... }    // Duplikat lagi
}

// Composition: Tinggal buat Shape baru
class Ellipse implements Shape {
  area(): number { ... }
}

// Langsung bisa dipakai!
const ellipseWindow = new Window(new Ellipse(...));
```

### 3. Runtime Flexibility
```typescript
// Bisa ganti shape di runtime
const window = new Window(new Rectangle(5, 3));
console.log(window.area()); // 15

window.dimensions = new Circle(2); // ← Ganti shape!
console.log(window.area()); // 12.57
```

### 4. Single Responsibility
- `Window` fokus pada logic window (open, toggle)
- `Rectangle/Circle` fokus pada logic geometry (area)
- Setiap class punya satu tanggung jawab

---

## 7. Checklist Pemahaman

✅ Masalah Inheritance:
- ✅ Class explosion ketika ada variasi
- ✅ Code duplication antar subclasses
- ✅ Rigid dan sulit diubah
- ✅ Tight coupling antara parent-child

✅ Solusi Composition:
- ✅ Satu class untuk berbagai variasi
- ✅ Tidak ada code duplication
- ✅ Flexible dan mudah diubah
- ✅ Loose coupling melalui interface
- ✅ Delegation of responsibility

✅ Parallel dengan Kasus Kita:
- ✅ Window ↔ MatchReader
- ✅ Shape ↔ DataReader
- ✅ Rectangle/Circle ↔ CSVFileReader/APIReader
- ✅ area() ↔ read()

⏳ Topik Berikutnya:
- ⏳ Diskusi lebih lanjut tentang composition vs inheritance
- ⏳ Best practices kapan menggunakan masing-masing
