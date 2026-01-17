# Recap Seluruh Course - Reusable Code with TypeScript

## 1. Inti Pembahasan (TL;DR)
Video ini adalah **recap final** yang merangkum semua konsep penting yang telah dipelajari sepanjang course tentang **Reusable Code** dengan TypeScript. Instruktur meninjau kunci konsep: **Enums** untuk set of values, **Tuples** untuk ordered types, **Generics** untuk flexible types, **Inheritance** dengan abstract classes, dan **Composition** sebagai alternative yang lebih baik. Project analisis data pertandingan football digunakan sebagai case study nyata untuk membandingkan inheritance vs composition.

---

## 2. Visualisasi Konsep (Journey Map)

### Roadmap Pembelajaran Course

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              TYPESCRIPT REUSABLE CODE - LEARNING JOURNEY                   │
└─────────────────────────────────────────────────────────────────────────────┘

SECTION 1: FOUNDATION
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  1. Enums                                                                   │
│     → Mendefinisikan set of values yang closely related                     │
│     → Communication tool untuk engineers                                    │
│     → Contoh: MatchResult (HomeWin, AwayWin, Draw)                         │
│                                                                             │
│  2. Tuples                                                                  │
│     → Mendefinisikan ordered types dalam array                              │
│     → Describe structure of data                                            │
│     → Contoh: MatchData tuple [Date, string, string, number, number, ...]  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
SECTION 2: INHERITANCE APPROACH
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  3. Abstract Classes                                                        │
│     → Base class dengan defined & undefined methods                         │
│     → Shared functionality untuk child classes                             │
│                                                                             │
│  4. Generics                                                                │
│     → Type arguments untuk classes                                          │
│     → "Function untuk types"                                               │
│     → Configure types on-the-fly                                           │
│     → Contoh: CsvFileReader<T>                                             │
│                                                                             │
│  5. Inheritance Pattern                                                     │
│     → MatchReader extends CsvFileReader<MatchData>                         │
│     → Tight coupling antara parent dan child                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
SECTION 3: COMPOSITION APPROACH
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  6. Interfaces                                                              │
│     → Define contracts untuk classes                                       │
│     → Decoupling antara components                                         │
│     → Contoh: Analyzer, OutputTarget interfaces                            │
│                                                                             │
│  7. Composition Pattern                                                     │
│     → MatchReader has-a DataReader (bukan is-a)                            │
│     → Summary has-a Analyzer dan has-a OutputTarget                        │
│     → Flexible, loosely coupled                                            │
│                                                                             │
│  8. Static Methods                                                         │
│     → Factory methods untuk pre-configured instances                       │
│     → Reduce boilerplate code                                              │
│     → Contoh: MatchReader.fromCSV(), Summary.winsWithHTML()                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
FINAL OUTCOME: Clean, maintainable, reusable code
```

### Perbandingan Besar: Inheritance vs Composition

```
┌─────────────────────────────────────────────────────────────────────────────┐
│           INHERITANCE vs COMPOSITION - THE GREAT DEBATE                     │
└─────────────────────────────────────────────────────────────────────────────┘

INHERITANCE (Approach 1)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  CsvFileReader<MatchData> (Abstract Parent)                               │
│           ▲                                                                 │
│           │                                                                 │
│           │ extends                                                         │
│           │                                                                 │
│  MatchReader (Child)                                                       │
│  - Mewarisi semua functionality dari parent                                │
│  - Tight coupling dengan parent                                            │
│  - Hard to change parent implementation                                    │
│  - "Is-a" relationship (MatchReader IS-A CsvFileReader)                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
                      PROBLEM:
                      - Tidak flexible
                      - Tight coupling
                      - Hard to test
                            ↓
                        SOLUSI?
                            ↓
COMPOSITION (Approach 2)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  ┌─────────────────┐     has-a     ┌──────────────────┐                   │
│  │  MatchReader    │──────────────→│  DataReader      │                   │
│  │                 │               │  (interface)     │                   │
│  └─────────────────┘               └──────────────────┘                   │
│                                                                             │
│  ┌─────────────────┐     has-a     ┌──────────────────┐                   │
│  │  Summary        │──────────────→│  Analyzer        │                   │
│  │                 │               │  (interface)     │                   │
│  └─────────────────┘               └──────────────────┘                   │
│                                                                             │
│  ┌─────────────────┐     has-a     ┌──────────────────┐                   │
│  │  Summary        │──────────────→│  OutputTarget    │                   │
│  │                 │               │  (interface)     │                   │
│  └─────────────────┘               └──────────────────┘                   │
│                                                                             │
│  - Loose coupling melalui interfaces                                       │
│  - Flexible - easy ganti components                                        │
│  - Easy to test dengan mocks                                               │
│  - "Has-a" relationship (MatchReader HAS-A DataReader)                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Tabel: Inheritance vs Composition

| Aspek | Inheritance | Composition |
|-------|------------|-------------|
| **Relationship** | "Is-a" (Child is-a Parent) | "Has-a" (Container has-a Component) |
| **Coupling** | Tight coupling | Loose coupling |
| **Flexibility** | Rigid | Flexible |
| **Code Reuse** | Through inheritance | Through composition |
| **Testing** | Hard to test | Easy to test with mocks |
| **Changes Impact** | High (affects child classes) | Low (isolated changes) |
| **Complexity** | Simpler at first | More setup but cleaner |
| **Best For** | Clear hierarchy | Flexible behavior |

---

## 3. Penjelasan Detail (Recap Per Konsep)

### Konsep 1: Enums - Set of Related Values

#### Apa itu Enums?

Instruktur menjelaskan:

> "We created an enum. Remember, enums describe a set of values that are all closely related. Enums don't really carry a lot of intrinsic value inside them. Their real goal is just to communicate to other engineers that, Hey, here's a set of values that are all closely related."

#### Visualisasi Enum:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          ENUM: MatchResult                                  │
└─────────────────────────────────────────────────────────────────────────────┘

BEFORE ENUM (Magic Strings):
┌─────────────────────────────────────────────────────────────────────────────┐
│  if (match[5] === 'H') {  // ← Apa itu 'H'?                                │
│    // Home win                                                              │
│  } else if (match[5] === 'A') {  // ← Apa itu 'A'?                          │
│    // Away win                                                              │
│  } else if (match[5] === 'D') {  // ← Apa itu 'D'?                          │
│    // Draw                                                                  │
│  }                                                                          │
│                                                                             │
│  Masalah:                                                                   │
│  - Magic strings tidak jelas                                               │
│  - Mudah typo ('H' vs 'h')                                                 │
│  - No autocomplete                                                         │
│  - No type safety                                                          │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
                        SOLUSI
                            ↓
AFTER ENUM (Type-Safe):
┌─────────────────────────────────────────────────────────────────────────────┐
│  enum MatchResult {                                                         │
│    HomeWin = 'H',                                                           │
│    AwayWin = 'A',                                                           │
│    Draw = 'D'                                                               │
│  }                                                                          │
│                                                                             │
│  if (match[5] === MatchResult.HomeWin) {  // ← Jelas!                      │
│    // Home win                                                              │
│  }                                                                          │
│                                                                             │
│  Keuntungan:                                                                │
│  ✅ Self-documenting code                                                   │
│  ✅ Type safe                                                               │
│  ✅ Autocomplete support                                                    │
│  ✅ Compile-time checking                                                   │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Tujuan Enums:

| Tujuan | Penjelasan |
|--------|-----------|
| **Communication** | Memberi tahu engineer lain tentang set of values yang related |
| **Type Safety** | Mencegah invalid values di compile-time |
| **Documentation** | Self-documenting code |
| **Grouping** | Mengorganisasi related constants |

#### Kapan Gunakan Enums?

✅ **Gunakan enum ketika:**
- Ada set of values yang closely related
- Values bersifat mutually exclusive
- Ingin type safety dan compile-time checking
- Ingin communicate relationships ke other engineers

❌ **Jangan gunakan enum ketika:**
- Values tidak closely related
- Butuh dynamic values
- Values bisa berubah di runtime

---

### Konsep 2: Tuples - Ordered Types

#### Apa itu Tuples?

Instruktur menjelaskan:

> "We also saw a very practical example of using tuples, so we created a tuple to describe a single row of a CSV file. Remember when we made use of the tuple? There was kind of two separate steps going on. On the one hand, we had to actually convert the string, so we're coming in from that CSV file to the appropriate type. Once all those values were in the appropriate type, we could then describe the entire row using the tuple. So just creating the tuple didn't actually convert any values for us. We had to do the conversion manually. Making the tuple just allows us to describe the ordered types inside of the array looking thing."

#### Visualisasi Tuple:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       TUPLE: MatchData Type                                 │
└─────────────────────────────────────────────────────────────────────────────┘

RAW CSV DATA (Strings):
┌─────────────────────────────────────────────────────────────────────────────┐
│  ["28/10/2018","Man United","Arsenal","2","2","H","A Marriner"]             │
│     ↑        ↑           ↑        ↑    ↑  ↑      ↑                          │
│   string    string     string   string string string string                │
│                                                                             │
│  Masalah: Semua adalah string!                                             │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
                    STEP 1: TYPE CONVERSION
                            ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│  [                                                                     ]   │
│   Date           string       string      number    number    Enum      str │
│    ↓             ↓            ↓           ↓         ↓        ↓         ↓   │
│  [28/10/2018, "Man United", "Arsenal",    2,        2,    "H", "Marriner"] │
│                                                                             │
│  Manual conversion di map():                                               │
│  - dateStringToDate(row[0])  → Date                                        │
│  - parseInt(row[3])           → number                                      │
│  - parseInt(row[4])           → number                                      │
│  - row[5] as MatchResult     → Enum                                         │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
                    STEP 2: DESCRIBE WITH TUPLE
                            ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│  type MatchData = [                                                         │
│    Date,      // Index 0: Tanggal pertandingan                             │
│    string,    // Index 1: Tim Home                                         │
│    string,    // Index 2: Tim Away                                         │
│    number,    // Index 3: Skor Home                                        │
│    number,    // Index 4: Skor Away                                        │
│    MatchResult, // Index 5: Hasil pertandingan                             │
│    string     // Index 6: Nama wasit                                        │
│  ];                                                                        │
│                                                                             │
│  TUPLE memberi kita:                                                        │
│  ✅ Type safety untuk setiap index                                         │
│  ✅ Clear documentation                                                     │
│  ✅ Autocomplete support                                                   │
│  ✅ Compile-time checking                                                   │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Important Note dari Instruktur:

> "Making the tuple just allows us to describe the ordered types inside of the array looking thing. I don't want to use the word tuple again."

**Key Point:**
- Tuple TIDAK mengconvert types secara otomatis
- Manual conversion masih diperlukan
- Tuple hanya untuk describe structure
- Tuple seperti "documentation" untuk array structure

#### Tabel: Array vs Tuple

| Aspek | Array | Tuple |
|-------|-------|-------|
| **Type** | Single type untuk semua elements | Different types per index |
| **Order** | Flexible | Fixed, ordered |
| **Use Case** | Collection of similar items | Fixed structure data |
| **Example** | `string[]` | `[Date, string, number]` |
| **Access** | `arr[i]` dengan type yang sama | `arr[i]` dengan type berbeda per index |

---

### Konsep 3: Generics - Type Arguments

#### Apa itu Generics?

Instruktur menjelaskan:

> "We created the abstract class CSV file reader and we made this thing a generic class. We only spoke about generics very briefly, so we're still going to do a lot more with them inside this course. We used a generic here because we wanted to configure the types inside this class definition on the fly. Remember, you can think of this generic definition as being like a function for types."

#### Visualisasi Generics:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GENERICS: FUNCTION FOR TYPES                             │
└─────────────────────────────────────────────────────────────────────────────┘

NON-GENERIC (Fixed Type):
┌─────────────────────────────────────────────────────────────────────────────┐
│  class CsvFileReader {                                                      │
│    data: string[][] = [];  // ← Hanya bisa string[][]                        │
│                                                                             │
│    read(): void {                                                           │
│      // Read and parse CSV                                                 │
│      this.data = /* ... */;  // Must be string[][]                         │
│    }                                                                        │
│  }                                                                          │
│                                                                             │
│  Masalah:                                                                   │
│  ❌ Tidak flexible                                                          │
│  ❌ Harus buat class berbeda untuk type berbeda                             │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
                        GENERIC SOLUTION
                            ↓
GENERIC (Flexible Type):
┌─────────────────────────────────────────────────────────────────────────────┐
│  class CsvFileReader<T> {                                                   │
│    data: T[] = [];  // ← Type T flexible!                                   │
│                                                                             │
│    read(): void {                                                           │
│      // Read and parse CSV                                                 │
│      this.data = /* ... */;  // Type T                                      │
│    }                                                                        │
│  }                                                                          │
│                                                                             │
│  Penggunaan:                                                                │
│  const csv1 = new CsvFileReader<string[][]>();  // String data             │
│  const csv2 = new CsvFileReader<MatchData[]>();   // Match data            │
│  const csv3 = new CsvFileReader<number[]>();     // Number data            │
│                                                                             │
│  Keuntungan:                                                                │
│  ✅ Flexible - configure type on-the-fly                                    │
│  ✅ Type safe - T tetap type safe                                           │
│  ✅ Reusable - satu class untuk banyak type                                 │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Analogi Generics:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              GENERICS SEBAGAI "FUNCTION UNTUK TYPES"                        │
└─────────────────────────────────────────────────────────────────────────────┘

REGULAR FUNCTION:
┌─────────────────────────────────────────────────────────────────────────────┐
│  function add(a: number, b: number): number {                              │
│    return a + b;                                                            │
│  }                                                                          │
│                                                                             │
│  // Pass values                                                             │
│  const result = add(1, 2);                                                  │
│  ^^^^    ^^^   ^^^^  ^                                                     │
│  return  func  arg1  arg2                                                  │
└─────────────────────────────────────────────────────────────────────────────┘

GENERIC "FUNCTION":
┌─────────────────────────────────────────────────────────────────────────────┐
│  class CsvFileReader<T> {                                                   │
│    // ...                                                                   │
│  }                                                                          │
│                                                                             │
│  // Pass TYPES                                                              │
│  const reader = new CsvFileReader<MatchData[]>();                          │
│                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^                               │
│                  Pass MatchData[] as type argument                          │
└─────────────────────────────────────────────────────────────────────────────┘

COMPARISON:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  Function:    add(number, number) → number                                │
│                    ↑      ↑        ↑                                       │
│                   arg1   arg2    return                                    │
│                                                                             │
│  Generic:     CsvFileReader<T>  (T = type argument)                       │
│                    ↑                                                    │
│                   type argument                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Naming Convention:

Instruktur menjelaskan:

> "So any time we reference CSV file reader, like any time we have to pass in essentially an argument for t, remember. T. There's nothing special about calling this thing. T Really? You can imagine this thing is instead called like type or data. But convention is to just call it T. So that's how you can imagine it. But all the documentation, all the blog posts you're going to see, there's going to call it T as a shortcut."

**Conventions:**

| Convention | Usage | Example |
|-----------|-------|---------|
| `T` | Generic type | `class Foo<T>` |
| `T`, `U` | Multiple generics | `class Foo<T, U>` |
| `K`, `V` | Key, Value pairs | `Map<K, V>` |
| Descriptive names | Complex scenarios | `class DataReader<TDataType>` |

#### Tabel: Generic vs Non-Generic

| Aspek | Non-Generic | Generic |
|-------|-------------|---------|
| **Type** | Fixed type | Configurable type |
| **Flexibility** | Low | High |
| **Reusability** | Limited | High |
| **Type Safety** | Yes | Yes |
| **Complexity** | Simpler | Slightly more complex |
| **Best For** | Specific use cases | Reusable components |

---

### Konsep 4: Inheritance vs Composition

#### Instruktur's Summary:

> "So inside of here we extended CSV file reader and notice that's how we provided eventually a type to our generic. And we eventually decided that, hey, you know, this approach was good, but we want to try out something different than just inheritance. And so that's when we started looking at composition."

#### Visualisasi Perbandingan:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│           INHERITANCE APPROACH (di folder inheritance/)                     │
└─────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────┐
│  CsvFileReader<MatchData>        │ ← Abstract Parent
│  (Abstract Class)                │
│  - data: MatchData[]             │
│  + read(): void                  │
│  + mapRow(): MatchData           │
└──────────────────────────────────┘
              ▲
              │ extends
              │
┌──────────────────────────────────┐
│  MatchReader                     │ ← Child Class
│  - matches: MatchData[]          │
│  + load(): void                  │
└──────────────────────────────────┘

Masalah dengan Inheritance:
❌ MatchReader TIED ke CsvFileReader
❌ Tidak bisa ganti data source (API, database, dll)
❌ Hard to test (tight coupling)
❌ Changes di parent affect child
                            ↓
                        ALTERNATIVE?
                            ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│           COMPOSITION APPROACH (Final Implementation)                       │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  Interface: DataReader                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  + read(): void                                                     │   │
│  │  + data: MatchData[]                                                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│           ▲                        ▲                                        │
│           │ implements              │ implements                            │
│           │                        │                                        │
│  ┌─────────────────┐      ┌─────────────────┐                              │
│  │ CsvFileReader   │      │ ApiDataReader  │ (future)                      │
│  │ - read CSV      │      │ - read API      │                              │
│  └─────────────────┘      └─────────────────┘                              │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────┐    │
│  │ MatchReader                                                       │    │
│  │ - reader: DataReader  ← Composition, bukan inheritance!           │    │
│  │ - load(): void                                                    │    │
│  └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Keuntungan Composition:                                                   │
│  ✅ Loose coupling - MatchReader tidak peduli implementasi DataReader     │
│  ✅ Flexible - mudah ganti CsvFileReader dengan ApiDataReader            │
│  ✅ Easy to test - bisa mock DataReader                                   │
│  ✅ Changes isolated - perubahan di satu tempat tidak affect yang lain   │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Komposisi di Summary:

Instruktur menyebut:

> "The other big example of composition that we saw was inside of summary, and we just did a ton of stuff around this file. So I don't think I really need to repeat anything inside of here because you probably just heard me talk about this several times over."

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              SUMMARY - COMPOSITION OF TWO INTERFACES                        │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  Interface: Analyzer                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  + run(matches: MatchData[]): string                                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│           ▲                        ▲                                        │
│           │                        │                                        │
│  ┌─────────────────┐      ┌─────────────────┐                              │
│  │  WinsAnalysis   │      │ GoalsAnalysis   │ (future)                     │
│  │  - analyze wins │      │ - analyze goals │                              │
│  └─────────────────┘      └─────────────────┘                              │
│                                                                             │
│  Interface: OutputTarget                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  + print(report: string): void                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│           ▲                        ▲                                        │
│           │                        │                                        │
│  ┌─────────────────┐      ┌─────────────────┐                              │
│  │  HTMLReport     │      │  ConsoleReport  │                              │
│  │  - print to HTML │      │  - print to console│                           │
│  └─────────────────┘      └─────────────────┘                              │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │ Summary                                                              │  │
│  │                                                                     │  │
│  │  - analyzer: Analyzer      ← Composition                             │  │
│  │  - outputTarget: OutputTarget  ← Composition                         │  │
│  │                                                                     │  │
│  │  + buildAndPrintReport(matches): void                              │  │
│  │      this.outputTarget.print(this.analyzer.run(matches))          │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Contoh Konkret - Window vs Wall:

Instruktur memberikan analogi:

> "We had several different examples of composition going on inside this project. First off, we had our MatchReader. Here it is right here. So the match reader, we said we're going to provide a data reader to this thing when we create it. So the data reader was going to be the source of information. So data reader could have been coming from CSV file or an outside API or even like direct user input, whatever we want it to be."

**Analogi Window:**
```
INHERITANCE:
┌─────────────────────────────────────────────────────────────────────────────┐
│  Window                                                                    │
│    ▲                                                                        │
│    │                                                                        │
│  ┌─────────┬─────────┬─────────┐                                           │
│  │   Door  │  Glass  │  Shade  │  ← Semua extends Window                   │
│  └─────────┴─────────┴─────────┘                                           │
│                                                                             │
│  Masalah:                                                                   │
│  - Door punya behavior yang sama sekali berbeda dengan Glass               │
│  - Forced inheritance karena "is-a Window"                                 │
│  - Tight coupling                                                           │
└─────────────────────────────────────────────────────────────────────────────┘

COMPOSITION:
┌─────────────────────────────────────────────────────────────────────────────┐
│  Window                                                                    │
│    - has-a OpeningMechanism  (bukan inheritance)                           │
│    - has-a TransparentMaterial                                             │
│    - has-a Covering                                                        │
│                                                                             │
│  Bisa compose dengan berbagai cara:                                        │
│  - Window dengan Door mechanism                                            │
│  - Window dengan Glass transparency                                        │
│  - Window dengan Shade covering                                            │
│                                                                             │
│  Keuntungan:                                                                │
│  ✅ Flexible combinations                                                   │
│  ✅ Setiap component independent                                           │
│  ✅ Easy to modify / replace                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### Konsep 5: Static Methods - Factory Pattern

#### Recap Static Methods:

Instruktur tidak membahas static methods di detail di recap ini, tapi ini adalah konsep penting yang terakhir kita pelajari.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              STATIC METHODS - FACTORY PATTERN                               │
└─────────────────────────────────────────────────────────────────────────────┘

MANUAL CREATION (Verbose):
┌─────────────────────────────────────────────────────────────────────────────┐
│  const csv = new CsvFileReader('football.csv');                            │
│  const reader = new MatchReader(csv);                                      │
│                                                                             │
│  const analyzer = new WinsAnalysis('Man United');                          │
│  const reporter = new HTMLReport();                                        │
│  const summary = new Summary(analyzer, reporter);                          │
│                                                                             │
│  // Total: 6 baris setup                                                   │
└─────────────────────────────────────────────────────────────────────────────┘
                            ↓
                    STATIC FACTORY METHODS
                            ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│  const reader = MatchReader.fromCSV('football.csv');                       │
│  const summary = Summary.winsAnalysisWithHTMLReport('Man United');         │
│                                                                             │
│  // Total: 2 baris setup                                                    │
│  // Hemat: 67% baris kode                                                  │
└─────────────────────────────────────────────────────────────────────────────┘

IMPLEMENTATION:
┌─────────────────────────────────────────────────────────────────────────────┐
│  // MatchReader.ts                                                         │
│  static fromCSV(filename: string): MatchReader {                           │
│    const reader = new CsvFileReader(filename);                             │
│    return new MatchReader(reader);                                         │
│  }                                                                          │
│                                                                             │
│  // Summary.ts                                                             │
│  static winsAnalysisWithHTMLReport(team: string): Summary {                │
│    const analyzer = new WinsAnalysis(team);                                │
│    const reporter = new HTMLReport();                                      │
│    return new Summary(analyzer, reporter);                                 │
│  }                                                                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Proyek Final - Struktur Lengkap

### Final Architecture:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              FOOTBALL ANALYSIS PROJECT - FINAL STRUCTURE                    │
└─────────────────────────────────────────────────────────────────────────────┘

PROJECT ROOT
│
├── Types & Enums
│   ├── MatchData (Tuple type)
│   │   └── [Date, string, string, number, number, MatchResult, string]
│   └── MatchResult (Enum)
│       ├── HomeWin = 'H'
│       ├── AwayWin = 'A'
│       └── Draw = 'D'
│
├── Interfaces (Composition contracts)
│   ├── DataReader
│   │   ├── read(): void
│   │   └── data: MatchData[]
│   │
│   ├── Analyzer
│   │   └── run(matches: MatchData[]): string
│   │
│   └── OutputTarget
│       └── print(report: string): void
│
├── Implementations
│   ├── DataReader implementations
│   │   └── CsvFileReader implements DataReader
│   │       ├── read(): void (read CSV file)
│   │       └── data: MatchData[]
│   │
│   ├── Analyzer implementations
│   │   └── WinsAnalysis implements Analyzer
│   │       ├── constructor(team: string)
│   │       └── run(matches: MatchData[]): string
│   │
│   └── OutputTarget implementations
│       ├── ConsoleReport implements OutputTarget
│       │   └── print(report: string): void
│       └── HTMLReport implements OutputTarget
│           └── print(report: string): void
│
├── Composed Classes
│   ├── MatchReader
│   │   ├── reader: DataReader (composition)
│   │   ├── load(): void
│   │   ├── matches: MatchData[]
│   │   └── static fromCSV(filename: string): MatchReader
│   │
│   └── Summary
│       ├── analyzer: Analyzer (composition)
│       ├── outputTarget: OutputTarget (composition)
│       ├── buildAndPrintReport(matches: MatchData[]): void
│       └── static winsAnalysisWithHTMLReport(team: string): Summary
│
└── Entry Point
    └── index.ts
        ├── const reader = MatchReader.fromCSV('football.csv')
        ├── reader.load()
        ├── const summary = Summary.winsAnalysisWithHTMLReport('Man United')
        └── summary.buildAndPrintReport(reader.matches)
```

### Tabel: Component Responsibilities

| Component | Responsibility | Pattern Used |
|-----------|---------------|--------------|
| **MatchResult (Enum)** | Define possible match outcomes | Type definition |
| **MatchData (Tuple)** | Define structure of match row | Type definition |
| **DataReader (Interface)** | Contract for data sources | Interface |
| **Analyzer (Interface)** | Contract for analysis logic | Interface |
| **OutputTarget (Interface)** | Contract for output | Interface |
| **CsvFileReader** | Read CSV files | Implements DataReader |
| **WinsAnalysis** | Analyze wins | Implements Analyzer |
| **HTMLReport/ConsoleReport** | Output reports | Implements OutputTarget |
| **MatchReader** | Load & convert match data | Composition |
| **Summary** | Build & print reports | Composition |

---

## 5. Key Takeaways dari Course

### 5.1. Type System Concepts

| Concept | Purpose | Example |
|---------|---------|---------|
| **Enums** | Group related values | `MatchResult.HomeWin` |
| **Tuples** | Define ordered types | `[Date, string, number]` |
| **Generics** | Flexible types | `CsvFileReader<T>` |
| **Interfaces** | Define contracts | `Analyzer`, `OutputTarget` |

### 5.2. Design Patterns

| Pattern | When to Use | Example in Project |
|---------|-------------|-------------------|
| **Abstract Class** | Partial implementation | `CsvFileReader<T>` (inheritance approach) |
| **Inheritance** | "Is-a" relationship | `MatchReader extends CsvFileReader` |
| **Composition** | "Has-a" relationship | `MatchReader has-a DataReader` |
| **Factory Method** | Pre-configured creation | `MatchReader.fromCSV()` |
| **Interface Segregation** | Split contracts | `Analyzer`, `OutputTarget` |

### 5.3. Best Practices Learned

**Type Safety:**
1. ✅ Gunakan enums untuk related constants
2. ✅ Gunakan tuples untuk fixed structure data
3. ✅ Gunakan generics untuk reusable components
4. ✅ Selalu gunakan type annotations di function signatures

**Code Organization:**
1. ✅ Gunakan interfaces untuk contracts
2. ✅ Pisahkan concerns (Analyzer vs OutputTarget)
3. ✅ Use composition over inheritance
4. ✅ Static methods untuk common creation patterns

**Design Principles:**
1. ✅ Single Responsibility - setiap class satu tanggung jawab
2. ✅ Open/Closed - open for extension, closed for modification
3. ✅ Dependency Inversion - depend on abstractions (interfaces)
4. ✅ DRY - Don't Repeat Yourself dengan generics dan composition

### 5.4. Common Mistakes to Avoid

| Mistake | Solution |
|---------|----------|
| ❌ Magic strings | ✅ Use enums |
| ❌ Tight coupling | ✅ Use interfaces & composition |
| ❌ Repetitive code | ✅ Use generics & static methods |
| ❌ Inheritance when composition better | ✅ Prefer composition |
| ❌ Unclear data structures | ✅ Use tuples & type aliases |

---

## 6. Inheritance vs Composition - Deep Dive

### When to Use Inheritance?

✅ **Gunakan inheritance ketika:**
- Clear "is-a" relationship (Dog IS-A Animal)
- Child classes share core behavior
- Want to enforce common interface
- Hierarchical relationship is natural

❌ **Jangan gunakan inheritance ketika:**
- Just for code reuse
- "Has-a" relationship (Window HAS-A Door)
- Want flexibility
- Multiple inheritance scenarios needed

### When to Use Composition?

✅ **Gunakan composition ketika:**
- "Has-a" relationship (Summary HAS-A Analyzer)
- Want flexibility to swap components
- Want to test independently
- Multiple behaviors needed

❌ **Jangan gunakan composition ketika:**
- Over-engineering simple scenarios
- Performance critical (minor overhead)
- Very tight coupling actually needed

### Decision Tree:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│           INHERITANCE vs COMPOSITION - DECISION TREE                        │
└─────────────────────────────────────────────────────────────────────────────┘

Start: Do you need to relate two classes?
    │
    ├── Is it a "IS-A" relationship?
    │   ├─ YES → Use INHERITANCE
    │   │   Example: MatchReader IS-A CsvFileReader
    │   │
    │   └─ NO → Continue
    │
    ├── Is it a "HAS-A" relationship?
    │   ├─ YES → Use COMPOSITION
    │   │   Example: MatchReader HAS-A DataReader
    │   │
    │   └─ NO → Continue
    │
    ├── Do you want to share implementation?
    │   ├─ YES → Consider INHERITANCE
    │   │
    │   └─ NO → Continue
    │
    ├── Do you want flexibility to swap behavior?
    │   ├─ YES → Use COMPOSITION
    │   │   Example: Swap ConsoleReport ↔ HTMLReport
    │   │
    │   └─ NO → Consider INHERITANCE
    │
    └── Do you want to test components independently?
        ├─ YES → Use COMPOSITION
        │
        └─ NO → Either works
```

---

## 7. Final Project - Code Comparison

### Before (Procedural, No Type Safety):

```typescript
// Pseudocode - TANPA TypeScript features
function analyzeMatches() {
  const data = readCSV('football.csv');

  for (const row of data) {
    const date = row[0];  // String? Date? Who knows
    const homeTeam = row[1];  // Type apa?
    const awayTeam = row[2];  // Type apa?
    const homeScore = row[3];  // Number? String?
    const awayScore = row[4];  // Number? String?
    const result = row[5];  // 'H', 'A', 'D'? Magic string!

    // Logic analysis
    if (result === 'H') {  // Magic string!
      // ...
    }
  }

  // Generate report
  console.log('Man United wins: X');
}
```

### After (Type-safe, Composable, Reusable):

```typescript
// DENGAN TypeScript best practices
import { MatchReader } from './MatchReader';
import { Summary } from './Summary';

const reader = MatchReader.fromCSV('football.csv');
reader.load();

const summary = Summary.winsAnalysisWithHTMLReport('Man United');
summary.buildAndPrintReport(reader.matches);

// Behind the scenes:
// - Type safe dengan MatchData tuple
// - Enum untuk MatchResult (no magic strings)
// - Generic CsvFileReader untuk reusability
// - Interface untuk loose coupling
// - Composition untuk flexibility
// - Static methods untuk clean API
```

### Improvement Summary:

| Aspect | Before | After | Improvement |
|--------|--------|-------|-------------|
| **Type Safety** | ❌ None | ✅ Full | Compile-time errors |
| **Reusability** | ❌ Low | ✅ High | Generic components |
| **Maintainability** | ❌ Low | ✅ High | Clean architecture |
| **Testability** | ❌ Hard | ✅ Easy | Interfaces & composition |
| **Flexibility** | ❌ Rigid | ✅ Flexible | Swappable components |
| **Code Clarity** | ❌ Unclear | ✅ Self-documenting | Types & interfaces |

---

## 8. Learning Journey Summary

### Modules Covered:

1. **Getting Started** - Project setup & TypeScript configuration
2. **Type System** - Type annotations & basic types
3. **Functions & Objects** - Typing functions and object structures
4. **Arrays** - Typed arrays
5. **Tuples** - Ordered type structures
6. **Interfaces** - Defining contracts
7. **Classes** - Object-oriented programming
8. **Design Patterns** - Reusable patterns
9. **Reusable Code** - This section!

### Skills Acquired:

✅ **Type System Mastery:**
- Enums for related values
- Tuples for structured data
- Generics for reusable components
- Interfaces for contracts

✅ **Design Patterns:**
- Abstract classes
- Inheritance vs Composition
- Factory methods
- Interface-based design

✅ **Best Practices:**
- Type safety first
- Composition over inheritance
- Single responsibility
- DRY principle

✅ **Practical Skills:**
- Real-world project experience
- Code refactoring
- Architectural decisions
- Clean code principles

---

## 9. Final Thoughts dari Instruktur

### Instruktur's Closing:

> "This was a really awesome project to highlight some benefits of composition. And even though it was a really long project, I hope you enjoyed getting a very practical comparison between inheritance and composition."

**Key Messages:**
1. **Practical Experience** - Project nyata untuk memahami konsep
2. **Comparison** - Langsung bandingkan inheritance vs composition
3. **Benefits of Composition** - Lihat keuntungan secara praktis
4. **Long but Worth It** - Project panjang tapi sangat berharga

### What's Next?

Instruktur menyebut:

> "So let's take a quick pause right here. We still have got a lot of work to do, so I'll see you in just a minute."

**Topics Mendatang (di luar scope course ini):**
- More advanced generics
- More design patterns
- Decorators
- Advanced type manipulation
- And more!

---

## 10. Checklist Pengetahuan

### Konsep yang Dikuasai:

✅ **TypeScript Fundamentals:**
- ✅ Type annotations
- ✅ Basic types (string, number, boolean, etc.)
- ✅ Arrays and tuples
- ✅ Enums
- ✅ Interfaces
- ✅ Classes
- ✅ Generics

✅ **Design Patterns:**
- ✅ Abstract classes
- ✅ Inheritance
- ✅ Composition
- ✅ Factory methods
- ✅ Interface-based design

✅ **Best Practices:**
- ✅ Type safety
- ✅ Code reusability
- ✅ Loose coupling
- ✅ Single responsibility
- ✅ DRY principle
- ✅ Composition over inheritance

✅ **Practical Skills:**
- ✅ Project setup
- ✅ Code refactoring
- ✅ Architectural decisions
- ✅ Problem-solving
- ✅ Code organization

### Ready for Next Level?

Jika Anda sudah menguasai semua ini, Anda siap untuk:
- Advanced TypeScript features
- More complex design patterns
- Larger scale applications
- Framework development
- Library creation

---

## 11. Resources Reminder

### Konsep yang Akan Datang (Future Topics):

Instruktur menyebut:

> "We only spoke about generics very briefly, so we're still going to do a lot more with them inside this course."

**Topics yang akan dipelajari lebih lanjut:**
- More advanced generics
- Generic constraints
- Conditional types
- Mapped types
- Template literal types
- And more!

---

## 12. Final Summary - The Big Picture

### Apa yang Telah Kita Bangun?

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              TYPESCRIPT REUSABLE CODE - THE COMPLETE JOURNEY                │
└─────────────────────────────────────────────────────────────────────────────┘

START: Raw CSV file (untyped, unsafe)
    ↓
STEP 1: Add Enums (MatchResult)
    ↓
STEP 2: Add Tuples (MatchData)
    ↓
STEP 3: Add Generics (CsvFileReader<T>)
    ↓
STEP 4: Add Abstract Classes (Inheritance approach)
    ↓
STEP 5: Refactor to Interfaces (Composition approach)
    ↓
STEP 6: Add Static Methods (Factory pattern)
    ↓
END: Clean, type-safe, reusable, maintainable code!

Keuntungan Akhir:
✅ Type safe di compile-time
✅ Reusable components (generics)
✅ Flexible architecture (composition)
✅ Easy to test (interfaces)
✅ Self-documenting (types)
✅ Maintainable (clean code)
```

### Instruktur's Final Message:

> "I hope you enjoyed getting a very practical comparison between inheritance and composition."

**Course ini memberikan:**
1. 🎯 **Practical comparison** - Bukan teori, tapi implementasi nyata
2. 🔨 **Hands-on experience** - Membangun project nyata dari awal
3. 📊 **Side-by-side comparison** - Lihat langsung perbedaan
4. 💡 **Real-world context** - Bukan contoh toy, tapi aplikasi nyata

---

## 13. Selamat! 🎉

Anda telah menyelesaikan section **"Reusable Code"** dari course TypeScript!

**Achievements Unlocked:**
- 🏆 Master Enums untuk type safety
- 🏆 Master Tuples untuk structured data
- 🏆 Master Generics untuk reusability
- 🏆 Memahami Inheritance vs Composition
- 🏆 Membangun architecture yang clean
- 🏆 Menerapkan design patterns
- 🏆 Refactoring code dengan best practices
- 🏆 Type-safe programming

**Next Steps:**
- Terus practicing dengan TypeScript
- Eksplorasi advanced features
- Build lebih banyak projects
- Apply patterns di real-world applications

**Remember:**
> "Composition over inheritance" bukan berarti inheritance buruk!
> Gunakan yang tepat untuk konteks yang tepat.

Happy coding! 🚀
