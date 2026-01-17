# Implementasi LinkedList untuk Sorting Data Structure Kompleks

## 1. Inti Pembahasan (TL;DR)

Kita membuat **LinkedList** class yang mengimplementasikan Sortable interface untuk membuktikan kekuatan interface: sorting linked list menjadi mudah karena hanya perlu implementasi `length`, `compare()`, dan `swap()`. Instruktur menekankan bahwa interface hanya menjamin **struktur** (nama method dan tipe data), bukan **kebenaran logic** di dalam method. LinkedList terdiri dari dua class: Node (setiap elemen) dan LinkedList (container dengan berbagai method).

## 2. Visualisasi Konsep (LinkedList Structure)

### Struktur LinkedList

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    LINKED LIST DATA STRUCTURE                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  LinkedList adalah rangkaian NODE yang saling terhubung:                │
│                                                                         │
│  ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐                  │
│  │ 10  │───▶│  3  │───▶│ -5  │───▶│  0  │───▶│  7  │───▶ null        │
│  └─────┘    └─────┘    └─────┘    └─────┘    └─────┘                  │
│   Node1      Node2      Node3      Node4      Node5                   │
│   (head)                                                   │
│                                                                         │
│  Setiap Node punya:                                                     │
│  - value: number  ← Data yang disimpan                                │
│  - next: Node | null  ← Reference ke node berikutnya                   │
│                                                                         │
│  LinkedList punya:                                                      │
│  - head: Node | null  ← Reference ke node pertama                      │
│  - Methods: add(), length, at(index), compare(), swap(), print()       │
└─────────────────────────────────────────────────────────────────────────┘
```

### Class Structure

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        TWO CLASSES                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  NODE CLASS (tidak di-export, hanya dipakai internal)           │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  Properties:                                                     │   │
│  │  - data: number    ← Nilai yang disimpan dalam node             │   │
│  │  - next: Node | null  ← Reference ke node berikutnya            │   │
│  │                                                                 │   │
│  │  Constructor:                                                    │   │
│  │  constructor(data: number) {                                     │   │
│  │    this.data = data;                                             │   │
│  │    this.next = null;  // Default: belum terhubung ke node lain  │   │
│  │  }                                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  LINKED LIST CLASS (di-export, mengimplementasi Sortable)       │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  Properties:                                                     │   │
│  │  - head: Node | null  ← Reference ke node pertama               │   │
│  │                                                                 │   │
│  │  Methods (implements Sortable):                                 │   │
│  │  - get length(): number           ← Menghitung jumlah node       │   │
│  │  - compare(leftIndex, rightIndex): boolean  ← Bandingkan 2 node  │   │
│  │  - swap(leftIndex, rightIndex): void      ← Tukar 2 node value   │   │
│  │                                                                 │   │
│  │  Additional Helper Methods:                                     │   │
│  │  - add(data: number): void          ← Tambah node baru          │   │
│  │  - at(index: number): Node          ← Ambil node di index       │   │
│  │  - print(): void                   ← Print semua node values    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi Method add()

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ADD METHOD: Menambah Node Baru                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SITUASI AWAL:                                                          │
│  ─────────────────                                                       │
│  head → ┌─────┐    ┌─────┐         ┌─────┐                            │
│         │ 10  │───▶│  3  │───▶ ... │  7  │───▶ null                   │
│         └─────┘    └─────┘         └─────┘                            │
│                                                                         │
│  PANGGIL: linkedList.add(2)                                             │
│  ──────────────────────────                                              │
│  1. Buat Node baru dengan value 2                                       │
│  2. Cari node terakhir (tail)                                           │
│  3. Hubungkan tail ke node baru                                         │
│                                                                         │
│  LANGKAH-DETAIl:                                                        │
│  ───────────────────────────────────────────────────────────────────   │
│  Step 1: Buat Node baru                                                 │
│  ───────────────────────────────────────────────────────────────────   │
│  const node = new Node(2);                                              │
│                                                                         │
│  ┌─────┐                                                               │
│  │  2  │───▶ null                                                       │
│  └─────┘                                                               │
│  node (baru)                                                           │
│                                                                         │
│  Step 2: Cari node terakhir dengan while loop                           │
│  ───────────────────────────────────────────────────────────────────   │
│  let tail = this.head;  // Mulai dari head                             │
│                                                                         │
│  while (tail.next) {                                                   │
│    tail = tail.next;  // Maju ke node berikutnya                       │
│  }                                                                      │
│                                                                         │
│  Perjalanan:                                                            │
│  tail → Node(10) → Node(3) → ... → Node(7)                             │
│                           (berhenti di sini, karena next = null)       │
│                                                                         │
│  Step 3: Hubungkan tail ke node baru                                    │
│  ───────────────────────────────────────────────────────────────────   │
│  tail.next = node;                                                      │
│                                                                         │
│  HASIL AKHIR:                                                           │
│  ─────────────────                                                       │
│  head → ┌─────┐    ┌─────┐         ┌─────┐    ┌─────┐                │
│         │ 10  │───▶│  3  │───▶ ... │  7  │───▶│  2  │───▶ null       │
│         └─────┘    └─────┘         └─────┘    └─────┘                │
│                                                    ↑                  │
│                                                 node baru             │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi Method at(index)

```
┌─────────────────────────────────────────────────────────────────────────┐
│              AT METHOD: Ambil Node pada Index Tertentu                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SITUASI:                                                                │
│  ────────                                                                │
│  head → ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐                      │
│         │ 10  │───▶│  3  │───▶│ -5  │───▶│  0  │───▶ null           │
│         └─────┘    └─────┘    └─────┘    └─────┘                      │
│         index 0     index 1     index 2     index 3                    │
│                                                                         │
│  PANGGIL: linkedList.at(2)                                              │
│  ──────────────────────────                                              │
│  Target: Node pada index 2 (Node dengan value -5)                       │
│                                                                         │
│  ALGORITMA:                                                              │
│  ───────────────────────────────────────────────────────────────────   │
│  let counter = 0;                                                       │
│  let node: Node | null = this.head;                                     │
│                                                                         │
│  while (node) {                                                         │
│    if (counter === index) {                                             │
│      return node;  // Ketemu!                                          │
│    }                                                                    │
│    counter++;                                                           │
│    node = node.next;                                                    │
│  }                                                                      │
│                                                                         │
│  throw new Error('Index out of bounds');                                │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│  TRACE EKSEKUSI:                                                        │
│  ───────────────────────────────────────────────────────────────────   │
│  Iterasi 1:                                                             │
│    counter = 0, node = Node(10)                                        │
│    0 === 2? FALSE → counter++, node = node.next                        │
│                                                                         │
│  Iterasi 2:                                                             │
│    counter = 1, node = Node(3)                                         │
│    1 === 2? FALSE → counter++, node = node.next                        │
│                                                                         │
│  Iterasi 3:                                                             │
│    counter = 2, node = Node(-5)                                        │
│    2 === 2? TRUE → return node  ← KEMBALIKAN NODE INI!                 │
│                                                                         │
│  HASIL: Node(-5)                                                        │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi Method swap() - Value Swapping

```
┌─────────────────────────────────────────────────────────────────────────┐
│           SWAP METHOD: Tukar Value (Bukan Node)                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  CATATAN PENTING:                                                        │
│  ───────────────────────────────────────────────────────────────────   │
│  Swap NODE di linked list sangat rumit (harus repair references)       │
│  Solusi: Cukup tukar VALUE saja!                                        │
│                                                                         │
│  SITUASI:                                                                │
│  ────────                                                                │
│  head → ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐                      │
│         │ 10  │───▶│  3  │───▶│ -5  │───▶│  0  │───▶ null           │
│         └─────┘    └─────┘    └─────┘    └─────┘                      │
│         index 0     index 1     index 2     index 3                    │
│                                                                         │
│  PANGGIL: linkedList.swap(1, 3)                                         │
│  ─────────────────────────────────────                                   │
│  Target: Tukar value pada index 1 dan 3                                 │
│                                                                         │
│  ALGORITMA:                                                              │
│  ───────────────────────────────────────────────────────────────────   │
│  const leftNode = this.at(1);    // Node(3)                            │
│  const rightNode = this.at(3);   // Node(0)                            │
│                                                                         │
│  const leftHand = leftNode.data;      // leftHand = 3                  │
│  leftNode.data = rightNode.data;     // Node(3).data = 0               │
│  rightNode.data = leftHand;          // Node(0).data = 3               │
│                                                                         │
│  HASIL:                                                                  │
│  ─────                                                                   │
│  head → ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐                      │
│         │ 10  │───▶│  0  │───▶│ -5  │───▶│  3  │───▶ null           │
│         └─────┘    └─────┘    └─────┘    └─────┘                      │
│                      ↑                   ↑                             │
│                   value 0              value 3                          │
│                   (dari index 3)     (dari index 1)                    │
│                                                                         │
│  Node TIDAK berpindah, hanya VALUE yang ditukar!                        │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualisasi Method length() dengan While Loop

```
┌─────────────────────────────────────────────────────────────────────────┐
│              LENGTH GETTER: Hitung Jumlah Node                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SITUASI:                                                                │
│  ────────                                                                │
│  head → ┌─────┐    ┌─────┐    ┌─────┐                              │
│         │ 10  │───▶│  3  │───▶│ -5  │───▶ null                       │
│         └─────┘    └─────┘    └─────┘                              │
│                                                                         │
│  ALGORITMA:                                                              │
│  ───────────────────────────────────────────────────────────────────   │
│  if (!this.head) return 0;  // Empty list                              │
│                                                                         │
│  let length = 1;  // Mulai dari 1 (head sudah pasti ada)              │
│  let node = this.head;                                                 │
│                                                                         │
│  while (node.next) {                                                    │
│    length++;                                                            │
│    node = node.next;                                                    │
│  }                                                                      │
│                                                                         │
│  return length;                                                         │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│  TRACE EKSEKUSI:                                                        │
│  ───────────────────────────────────────────────────────────────────   │
│  Awal: length = 1, node = Node(10)                                      │
│                                                                         │
│  Iterasi 1:                                                             │
│    node.next (Node 3) ada? TRUE                                        │
│    length = 2, node = Node(3)                                          │
│                                                                         │
│  Iterasi 2:                                                             │
│    node.next (Node -5) ada? TRUE                                       │
│    length = 3, node = Node(-5)                                         │
│                                                                         │
│  Iterasi 3:                                                             │
│    node.next (null) ada? FALSE                                         │
│    Keluar dari while loop                                              │
│                                                                         │
│  Return: 3                                                              │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### Konsep Penting: Interface Contract vs Implementation Correctness

**Poin krusial yang instruktur tekankan:**

> "Interface hanya menjamin STRUKTUR (nama method dan tipe), bukan KEBENARAN logic di dalamnya!"

**Apa yang interface jamin:**
- ✅ Method `compare()` ADA dengan signature yang benar
- ✅ Method `swap()` ADA dengan signature yang benar
- ✅ Property `length` ADA dengan tipe yang benar

**Apa yang interface TIDAK jamin:**
- ❌ `compare()` mengembalikan nilai yang BENAR
- ❌ `swap()` benar-benar menukar elemen
- ❌ Logic di dalam method bekerja dengan semestinya

**Contoh implementasi SALAH tapi tetap memenuhi interface:**
```typescript
class BadLinkedList implements Sortable {
  get length(): number {
    return 999;  // ❌ Salah! Selalu return 999
  }

  compare(leftIndex: number, rightIndex: number): boolean {
    return false;  // ❌ Salah! Selalu return false
  }

  swap(leftIndex: number, rightIndex: number): void {
    // ❌ Salah! Tidak melakukan apa-apa
  }
}
```

**TypeScript TIDAK akan complain** karena secara struktur sudah benar. Tapi sorting akan gagal!

### Step 1: Membuat Node Class

**Konsep:** Node adalah unit terkecil dalam linked list.

```typescript
class Node {
  constructor(public data: number) {}
  next: Node | null = null;
}
```

**Penjelasan:**
- `data`: Nilai yang disimpan dalam node (number)
- `next`: Reference ke node berikutnya, atau `null` jika node terakhir
- `next` tidak dimasukkan ke constructor karena:
  - Kita buat node dulu
  - Baru kemudian hubungkan ke node lain

**Kenapa tidak di-export?**
- Node hanya dipakai internal oleh LinkedList
- Tidak perlu diakses dari file lain

### Step 2: Membuat LinkedList Class dengan Property head

```typescript
export class LinkedList {
  head: Node | null = null;
}
```

**Penjelasan:**
- `head`: Reference ke node pertama
- Default `null` berarti linked list kosong

### Step 3: Implementasi add() Method

**Tujuan:** Menambah node baru ke akhir linked list.

```typescript
add(data: number): void {
  const node = new Node(data);

  // Case 1: Linked list kosong
  if (!this.head) {
    this.head = node;
    return;
  }

  // Case 2: Linked list sudah ada isinya
  let tail = this.head;
  while (tail.next) {
    tail = tail.next;
  }
  tail.next = node;
}
```

**While loop pattern:**
```typescript
let tail = this.head;     // Mulai dari head
while (tail.next) {       // Selama next bukan null
  tail = tail.next;       // Maju ke node berikutnya
}
// Sekarang tail adalah node terakhir
```

### Step 4: Implementasi length() Getter

**Tujuan:** Menghitung jumlah node dalam linked list.

```typescript
get length(): number {
  if (!this.head) {
    return 0;  // Empty list
  }

  let length = 1;  // Mulai dari 1 (head ada)
  let node = this.head;

  while (node.next) {
    length++;
    node = node.next;
  }

  return length;
}
```

**Penjelasan:**
- Jika `head` null, list kosong → return 0
- Mulai hitung dari 1 karena head sudah pasti ada
- Loop selama `node.next` ada
- Setiap iterasi increment counter

### Step 5: Implementasi at(index) Method

**Tujuan:** Mengambil node pada index tertentu (seperti array access).

```typescript
at(index: number): Node {
  if (!this.head) {
    throw new Error('Index out of bounds');
  }

  let counter = 0;
  let node: Node | null = this.head;

  while (node) {
    if (counter === index) {
      return node;
    }
    counter++;
    node = node.next;
  }

  throw new Error('Index out of bounds');
}
```

**Penjelasan:**
- Jika list kosong, langsung throw error
- Loop sampai ketemu index yang cocok
- Jika loop selesai tanpa return, throw error
- **Type annotation penting:** `let node: Node | null` karena `node.next` bisa null

### Step 6: Implementasi compare() Method

**Tujuan:** Membandingkan value dua node pada index tertentu.

```typescript
compare(leftIndex: number, rightIndex: number): boolean {
  if (!this.head) {
    throw new Error('List is empty');
  }

  return this.at(leftIndex).data > this.at(rightIndex).data;
}
```

**Penjelasan:**
- Gunakan method `at()` untuk mengambil node
- Bandingkan value (`.data`) dari kedua node
- Return `true` jika node kiri lebih besar dari node kanan

### Step 7: Implementasi swap() Method

**Tujuan:** Menukar value dua node pada index tertentu.

**PENTING:** Kita tukar VALUE, bukan NODE!

```typescript
swap(leftIndex: number, rightIndex: number): void {
  const leftNode = this.at(leftIndex);
  const rightNode = this.at(rightIndex);

  const leftHand = leftNode.data;
  leftNode.data = rightNode.data;
  rightNode.data = leftHand;
}
```

**Kenapa tukar value, bukan node?**
- Mentukar node sangat rumit (harus repair semua references)
- Mentukar value sangat mudah (3 assignment)
- Cukup untuk keperluan sorting

### Step 8: Implementasi print() Method

**Tujuan:** Print semua value dalam linked list (untuk testing/verifikasi).

```typescript
print(): void {
  if (!this.head) {
    return;
  }

  let node: Node | null = this.head;
  while (node) {
    console.log(node.data);
    node = node.next;
  }
}
```

**Penjelasan:**
- Loop selama node tidak null
- Print value dari setiap node
- Maju ke node berikutnya

### Type Annotation Issue

**Problem yang muncul:**
```typescript
let node = this.head;  // TypeScript infer tipe: Node
while (node) {
  node = node.next;  // Error! node.next bisa Node | null
}
```

**Solusi:**
```typescript
let node: Node | null = this.head;  // Explicit type annotation
while (node) {
  node = node.next;  // ✅ OK
}
```

**Penjelasan:**
- `this.head` bertipe `Node | null`
- TypeScript menginfer `node` sebagai `Node` saja
- `node.next` juga bertipe `Node | null`
- Assignment `node = node.next` menyebabkan error type mismatch
- Solusi: Beri explicit type annotation `Node | null`

## 4. Bedah Kode & Error

### Kode Lengkap: LinkedList.ts

```typescript
// LinkedList.ts

// Node Class (tidak di-export)
class Node {
  constructor(public data: number) {}
  next: Node | null = null;
}

// LinkedList Class (di-export, implements Sortable)
export class LinkedList {
  head: Node | null = null;

  // Method untuk menambah node baru
  add(data: number): void {
    const node = new Node(data);

    // Case 1: List kosong
    if (!this.head) {
      this.head = node;
      return;
    }

    // Case 2: List sudah ada isinya
    let tail = this.head;
    while (tail.next) {
      tail = tail.next;
    }
    tail.next = node;
  }

  // Getter untuk panjang list (implements Sortable)
  get length(): number {
    if (!this.head) {
      return 0;
    }

    let length = 1;
    let node = this.head;

    while (node.next) {
      length++;
      node = node.next;
    }

    return length;
  }

  // Helper method untuk mengambil node pada index tertentu
  at(index: number): Node {
    if (!this.head) {
      throw new Error('Index out of bounds');
    }

    let counter = 0;
    let node: Node | null = this.head;

    while (node) {
      if (counter === index) {
        return node;
      }
      counter++;
      node = node.next;
    }

    throw new Error('Index out of bounds');
  }

  // Method compare (implements Sortable)
  compare(leftIndex: number, rightIndex: number): boolean {
    if (!this.head) {
      throw new Error('List is empty');
    }

    return this.at(leftIndex).data > this.at(rightIndex).data;
  }

  // Method swap (implements Sortable)
  swap(leftIndex: number, rightIndex: number): void {
    const leftNode = this.at(leftIndex);
    const rightNode = this.at(rightIndex);

    const leftHand = leftNode.data;
    leftNode.data = rightNode.data;
    rightNode.data = leftHand;
  }

  // Method print untuk debugging/verifikasi
  print(): void {
    if (!this.head) {
      return;
    }

    let node: Node | null = this.head;
    while (node) {
      console.log(node.data);
      node = node.next;
    }
  }
}
```

### Error yang Mungkin Terjadi

**Error 1: Type mismatch pada while loop**

```typescript
// ❌ SALAH: Type inference menyebabkan error
add(data: number): void {
  let tail = this.head;  // Type: Node | null
  while (tail.next) {    // Error! Object is possibly 'null'
    tail = tail.next;
  }
}
```

**Solusi:** Check null sebelum akses
```typescript
let tail = this.head;
if (!tail) return;  // Handle null case
while (tail.next) {
  tail = tail.next;
}
```

**Error 2: Lupa type annotation pada node variable**

```typescript
// ❌ SALAH
at(index: number): Node {
  let node = this.head;  // Type inferred as Node
  while (node) {
    node = node.next;  // Error! Type 'null' is not assignable to type 'Node'
  }
  throw new Error('Index out of bounds');
}
```

**Solusi:** Explicit type annotation
```typescript
let node: Node | null = this.head;
while (node) {
  node = node.next;  // ✅ OK
}
```

**Error 3: Return type mismatch**

```typescript
// ❌ SALAH
at(index: number): Node {
  let node: Node | null = this.head;
  while (node) {
    if (counter === index) {
      return node;  // Error! Type 'null' is not assignable to type 'Node'
    }
  }
  // Tidak ada return statement untuk path ini
}
```

**Solusi:** Pastikan semua path return value atau throw error
```typescript
at(index: number): Node {
  if (!this.head) {
    throw new Error('Index out of bounds');
  }

  let counter = 0;
  let node: Node | null = this.head;

  while (node) {
    if (counter === index) {
      return node;
    }
    counter++;
    node = node.next;
  }

  throw new Error('Index out of bounds');  // ← Penting!
}
```

### Power of Interface: LinkedList vs Sorting Algorithm

**Instruktur menekankan:**

> "Sorting linked list dari nol sangat sulit! Tapi dengan interface, kita hanya perlu implementasi compare() dan swap()!"

**Perbandingan:**

| Tanpa Interface | Dengan Interface |
|----------------|-----------------|
| Harus paham algoritma sort linked list | Cukup paham cara bandingkan 2 node |
| Harus handle pointer manipulation | Cukup tukar value |
| Risk bug sangat tinggi | Risk bug rendah (method sederhana) |
| Harus testing dari nol | Cukup testing 3 method kecil |

**Contoh complexity:**

```typescript
// ❌ SORTING LINKED LIST DARI NOL (sangat rumit!)
function sortLinkedList(head: Node): Node {
  // Harus implementasi:
  // - Node traversal
  // - Pointer manipulation
  // - Node reordering
  // - Reference repair
  // ... ratusan baris code!
}

// ✅ DENGAN INTERFACE (mudah!)
class LinkedList implements Sortable {
  compare(leftIndex, rightIndex) {
    return this.at(leftIndex).data > this.at(rightIndex).data;
  }

  swap(leftIndex, rightIndex) {
    // 3 baris swap logic
  }

  get length() {
    // while loop simple
  }
}
// Selesai! Sorter yang sama akan mengurutkan ini.
```

### Checklist Implementasi

✅ Node class dibuat dengan data dan next properties
✅ LinkedList class dibuat dengan head property
✅ add() method diimplementasikan
✅ length() getter diimplementasikan
✅ at(index) helper method diimplementasikan
✅ compare() method diimplementasikan (implements Sortable)
✅ swap() method diimplementasikan (implements Sortable)
✅ print() method diimplementasikan untuk debugging
✅ Type annotation issue diselesaikan
✅ LinkedList sekarang compatible dengan Sorter

### Apa Selanjutnya?

Menurut instruktur, kita akan:
- Testing LinkedList dengan Sorter
- Verifikasi bahwa linked list bisa di-sort tanpa mengubah Sorter
- Membuktikan kekuatan interface: sorting linked list menjadi mudah!

---

**Status Akhir:** LinkedList class selesai dibuat dengan semua method yang diperlukan! Ini adalah bukti paling kuat dari kekuatan interface: data structure kompleks seperti linked list bisa di-sort dengan algoritma yang sama, hanya dengan mengimplementasikan 3 method sederhana. Instruktur menekankan bahwa interface hanya menjamin struktur, bukan kebenaran logic — itu tanggung jawab developer!
