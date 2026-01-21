# Kompleksitas Inisialisasi State

## 1. Inti Pembahasan (TL;DR)

Video ini menunjukkan **perilaku mengejutkan** saat menginisialisasi state di React + TypeScript. Ada **dua cara** menginisialisasi state: (1) **Property initialization** di class body, atau (2) **Constructor initialization**. Di JavaScript React, kedua cara ini **100% equivalent**, tapi di TypeScript mereka **sangat berbeda**! Jika menggunakan constructor, Anda **WAJIB** memberikan type annotation untuk state sebagai generic parameter kedua `React.Component<Props, State>`. Jika tidak, TypeScript akan menganggap state sebagai **empty object** dan error akan muncul.

---

## 2. Visualisasi Konsep

### Dua Cara Inisialisasi State: JavaScript vs TypeScript

```
┌─────────────────────────────────────────────────────────────────┐
│                  JAVASCRIPT REACT                              │
│                                                                 │
│  Cara 1: Property Initialization                               │
│  ┌──────────────────────────────────────────────────────┐      │
│  │ class App extends React.Component {                  │      │
│  │   state = { counter: 0 };  // ✅ Works              │      │
│  │ }                                                    │      │
│  └──────────────────────────────────────────────────────┘      │
│                          ↓                                     │
│  Cara 2: Constructor Initialization                            │
│  ┌──────────────────────────────────────────────────────┐      │
│  │ class App extends React.Component {                  │      │
│  │   constructor(props) {                               │      │
│  │     super(props);                                    │      │
│  │     this.state = { counter: 0 }; // ✅ Works         │      │
│  │   }                                                  │      │
│  │ }                                                    │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                 │
│  💡 Kedua cara 100% EQUIVALENT di JavaScript!                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                  TYPESCRIPT REACT                              │
│                                                                 │
│  Cara 1: Property Initialization                               │
│  ┌──────────────────────────────────────────────────────┐      │
│  │ class App extends React.Component {                  │      │
│  │   state = { counter: 0 };  // ✅ Works              │      │
│  │ }                                                    │      │
│  └──────────────────────────────────────────────────────┘      │
│                          ↓                                     │
│  Cara 2: Constructor Initialization (TANPA State Type!)        │
│  ┌──────────────────────────────────────────────────────┐      │
│  │ class App extends React.Component {                  │      │
│  │   constructor(props: AppProps) {                     │      │
│  │     super(props);                                    │      │
│  │     this.state = { counter: 0 }; // ❌ ERROR!        │      │
│  │   }                                                  │      │
│  │ }                                                    │      │
│  └──────────────────────────────────────────────────────┘      │
│                          ↓                                     │
│  Error: Property 'counter' does not exist on type 'Readonly<{}>'│
│                                                                 │
│  💡 Di TypeScript, kedua cara SANGAT BERBEDA!                 │
└─────────────────────────────────────────────────────────────────┘
```

### Generic Parameters: React.Component<Props, State>

```
React.Component<P, S>
                ↑ ↑
                │ │
                │ └─ S = State (Tipe data state component)
                │
                └─── P = Props (Tipe data props component)

┌─────────────────────────────────────────────────────────────┐
│ class App extends React.Component<AppProps, AppState> {    │
│                                              ↑        ↑    │
│                                           Props    State   │
└─────────────────────────────────────────────────────────────┘

Default Values:
┌─────────────────────────────────────────────────────────────┐
│ React.Component<{}, {}>                                     │
│                  ↑    ↑                                     │
│               Props State                                   │
│               (empty) (empty)                                │
│                                                              │
│ Jika tidak diberikan, defaultnya adalah EMPTY OBJECT!      │
└─────────────────────────────────────────────────────────────┘
```

### Override Mechanism

```
PROPERTY INITIALIZATION (OVERRIDE):

┌───────────────────────────────────────────────────────────┐
│ React.Component (Base Class)                              │
│ ─────────────────────────────────────────                 │
│ state: Readonly<{}>  ← Empty object by default            │
└───────────────────────────────────────────────────────────┘
                        ↑
                        │ extends
                        │
┌───────────────────────────────────────────────────────────┐
│ App (Derived Class)                                        │
│ ─────────────────────────────────────────                 │
│ state = { counter: 0 }  ← OVERRIDE state property!        │
└───────────────────────────────────────────────────────────┘
                  ↓
        TypeScript mengerti:
        state adalah { counter: number }

CONSTRUCTOR INITIALIZATION (NO OVERRIDE):

┌───────────────────────────────────────────────────────────┐
│ React.Component (Base Class)                              │
│ ─────────────────────────────────────────                 │
│ state: Readonly<{}>  ← Empty object by default            │
└───────────────────────────────────────────────────────────┘
                        ↑
                        │ extends
                        │
┌───────────────────────────────────────────────────────────┐
│ App (Derived Class)                                        │
│ ─────────────────────────────────────────                 │
│ constructor(props: AppProps) {                            │
│   super(props);                                           │
│   this.state = { counter: 0 };  ← ASSIGN, bukan override! │
│ }                                                          │
└───────────────────────────────────────────────────────────┘
                  ↓
        TypeScript masih mengira:
        state adalah Readonly<{}> (empty object)
        
        Error: Property 'counter' does not exist!
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Masalah Utama: Unexpected Error

**Kode yang Berhasil (Property Initialization):**
```typescript
class App extends React.Component {
  state = {
    counter: 0
  };  // ✅ Works!
}
```

**Kode yang Gagal (Constructor Initialization tanpa State Type):**
```typescript
class App extends React.Component {
  constructor(props: AppProps) {
    super(props);
    this.state = {
      counter: 0  // ❌ Error!
    };
  }
}

// Error: Property 'counter' does not exist on type 'Readonly<{}>'
```

**Pertanyaan:** Kenapa yang satu works, yang lain error?

### 3.2 React.Component adalah Generic Class

**Mari kita lihat definisi `React.Component`:**

```typescript
class Component<P = {}, S = {}> {
  props: Readonly<P>;
  state: Readonly<S>;
  // ... methods
}
```

**Penjelasan:**
- `P` = Props (default: `{}` - empty object)
- `S` = State (default: `{}` - empty object)
- Keduanya adalah **generic parameters**

**Jika kita tidak memberikan generic:**
```typescript
class App extends React.Component { }
// Sama dengan:
class App extends React.Component<{}, {}> { }
//                                              ↑    ↑
//                                          Props  State
//                                        (empty)(empty)
```

### 3.3 Default State adalah Empty Object

**Masalah:**
```typescript
class App extends React.Component {
  constructor(props: AppProps) {
    super(props);
    this.state = { counter: 0 };  // TypeScript mengira state adalah {}
  }
}
```

**Kenapa Error?**
- `React.Component` tanpa generic = `React.Component<{}, {}>`
- State bertipe `Readonly<{}>` (empty object)
- Empty object tidak punya property `counter`
- TypeScript melihat kita mencoba assign property ke empty object → ERROR!

### 3.4 Kenapa Property Initialization Works?

**Kode:**
```typescript
class App extends React.Component {
  state = {
    counter: 0  // ✅ Works!
  };
}
```

**Kenapa Works?**
- `state = { counter: 0 }` adalah **property definition**
- Ini **OVERRIDE** state property dari `React.Component`
- TypeScript menginfer type dari nilai yang diberikan
- TypeScript mengerti: `state: { counter: number }`

**Perbedaan:**
```typescript
// PROPERTY INITIALIZATION (OVERRIDE)
state = { counter: 0 };
// TypeScript menginfer: state adalah { counter: number }

// CONSTRUCTOR INITIALIZATION (ASSIGNMENT)
constructor(props) {
  this.state = { counter: 0 };
}
// TypeScript pakai type dari base class: state adalah Readonly<{}>
```

### 3.5 Solusi: Berikan State Type sebagai Generic

**Kode dengan State Type:**
```typescript
// 1. Define interface untuk state
interface AppState {
  counter: number;
}

// 2. Pass interface sebagai generic parameter kedua
class App extends React.Component<AppProps, AppState> {
  constructor(props: AppProps) {
    super(props);
    this.state = {
      counter: 0  // ✅ Works sekarang!
    };
  }
}
```

**Penjelasan:**
- `React.Component<AppProps, AppState>`
- Generic kedua (`AppState`) memberitahu TypeScript tipe state
- `state` sekarang bertipe `Readonly<AppState>`
- `AppState` punya property `counter: number`
- Assignment works!

### 3.6 Inspeksi Type State

**Tanpa State Generic:**
```typescript
class App extends React.Component {
  constructor(props: AppProps) {
    super(props);

    // Mouse over 'this.state':
    // TypeScript menampilkan: readonly state: Readonly<{}>
    console.log(this.state);  // Empty object!
  }
}
```

**Dengan State Generic:**
```typescript
interface AppState {
  counter: number;
}

class App extends React.Component<AppProps, AppState> {
  constructor(props: AppProps) {
    super(props);

    // Mouse over 'this.state':
    // TypeScript menampilkan: readonly state: Readonly<AppState>
    console.log(this.state);  // { counter: number }
  }
}
```

### 3.7 Bahaya: Mixing Kedua Cara

**Kode BERMASALAH:**
```typescript
interface AppState {
  counter: number;
}

class App extends React.Component<AppProps, AppState> {
  // Property override - mengabaikan generic!
  state = {
    number: 123  // Beda dengan interface!
  };

  constructor(props: AppProps) {
    super(props);
    // Error: Property 'counter' is missing
    this.state.counter = 0;
  }
}
```

**Masalah:**
- `state = { number: 123 }` OVERRIDE type dari generic
- `AppState` dari generic diabaikan
- TypeScript mengira state adalah `{ number: number }`
- Bukan `{ counter: number }` seperti di interface!

---

## 4. Bedah Kode Lengkap

### 4.1 Method 1: Property Initialization (Recommended by Instructor)

```typescript
import React from 'react';
import ReactDOM from 'react-dom';

interface AppProps {
  // Props interface (kosong untuk saat ini)
}

class App extends React.Component<AppProps> {
  // ✅ Property initialization - Override base class state
  state = {
    counter: 0
  };

  onIncrement = (): void => {
    this.setState({
      counter: this.state.counter + 1
    });
  };

  onDecrement = (): void => {
    this.setState({
      counter: this.state.counter - 1
    });
  };

  render() {
    return (
      <div>
        <button onClick={() => this.onIncrement()}>Increment</button>
        <button onClick={() => this.onDecrement()}>Decrement</button>
        <div>Counter: {this.state.counter}</div>
      </div>
    );
  }
}

ReactDOM.render(
  <App />,
  document.querySelector('#root')
);
```

**Keuntungan:**
- ✅ Lebih sederhana
- ✅ Tidak perlu constructor
- ✅ Tidak perlu define state interface
- ✅ TypeScript menginfer type otomatis
- ✅ Lebih concise

### 4.2 Method 2: Constructor Initialization dengan State Type

```typescript
import React from 'react';
import ReactDOM from 'react-dom';

interface AppProps {
  // Props interface
}

interface AppState {
  counter: number;
}

class App extends React.Component<AppProps, AppState> {
  // ✅ Constructor initialization
  constructor(props: AppProps) {
    super(props);
    this.state = {
      counter: 0
    };
  }

  onIncrement = (): void => {
    this.setState({
      counter: this.state.counter + 1
    });
  };

  onDecrement = (): void => {
    this.setState({
      counter: this.state.counter - 1
    });
  };

  render() {
    return (
      <div>
        <button onClick={() => this.onIncrement()}>Increment</button>
        <button onClick={() => this.onDecrement()}>Decrement</button>
        <div>Counter: {this.state.counter}</div>
      </div>
    );
  }
}

ReactDOM.render(
  <App />,
  document.querySelector('#root')
);
```

**Keuntungan:**
- ✅ Explicit state type
- ✅ Self-documenting code
- ✅ Lebih verbose tapi jelas
- ✅ Bagus untuk complex state

### 4.3 Perbandingan: JavaScript vs TypeScript

**JavaScript React (Both Work):**
```javascript
// Method 1: Property
class App extends React.Component {
  state = { counter: 0 };
}

// Method 2: Constructor
class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = { counter: 0 };
  }
}

// ✅ Keduanya 100% equivalent di JavaScript!
```

**TypeScript React (Different Behavior):**
```typescript
// Method 1: Property - ✅ Works
class App extends React.Component {
  state = { counter: 0 };
}

// Method 2: Constructor tanpa type - ❌ Error
class App extends React.Component {
  constructor(props: AppProps) {
    super(props);
    this.state = { counter: 0 };  // Error!
  }
}

// Method 3: Constructor dengan type - ✅ Works
interface AppState {
  counter: number;
}

class App extends React.Component<AppProps, AppState> {
  constructor(props: AppProps) {
    super(props);
    this.state = { counter: 0 };  // Works!
  }
}
```

---

## 5. Advanced Scenarios

### 5.1 Complex State dengan Constructor

```typescript
interface AppState {
  counter: number;
  message: string;
  isActive: boolean;
  history: number[];
}

class App extends React.Component<AppProps, AppState> {
  constructor(props: AppProps) {
    super(props);
    this.state = {
      counter: 0,
      message: 'Hello',
      isActive: true,
      history: []
    };
  }

  render() {
    return (
      <div>
        <div>Counter: {this.state.counter}</div>
        <div>Message: {this.state.message}</div>
        <div>Active: {this.state.isActive.toString()}</div>
        <div>History: {this.state.history.join(', ')}</div>
      </div>
    );
  }
}
```

### 5.2 Complex State dengan Property Initialization

```typescript
class App extends React.Component {
  state = {
    counter: 0,
    message: 'Hello',
    isActive: true,
    history: [] as number[]  // Explicit type annotation
  };

  render() {
    return (
      <div>
        <div>Counter: {this.state.counter}</div>
        <div>Message: {this.state.message}</div>
        <div>Active: {this.state.isActive.toString()}</div>
      </div>
    );
  }
}
```

### 5.3 Partial State Updates

```typescript
interface AppState {
  counter: number;
  message: string;
}

class App extends React.Component<AppProps, AppState> {
  state: AppState = {
    counter: 0,
    message: 'Hello'
  };

  updateCounter = (): void => {
    // TypeScript tahu ini valid:
    this.setState({
      counter: this.state.counter + 1
      // message tetap ada (merge behavior)
    });
  };
}
```

---

## 6. Troubleshooting

### Error 1: Property does not exist on Readonly<{}>

**Problem:**
```typescript
class App extends React.Component {
  constructor(props: AppProps) {
    super(props);
    this.state = { counter: 0 };  // Error!
  }
}
```

**Solution 1: Property Initialization**
```typescript
class App extends React.Component {
  state = { counter: 0 };  // ✅
}
```

**Solution 2: Constructor with State Type**
```typescript
interface AppState {
  counter: number;
}

class App extends React.Component<AppProps, AppState> {
  constructor(props: AppProps) {
    super(props);
    this.state = { counter: 0 };  // ✅
  }
}
```

### Error 2: Type Mismatch in setState

**Problem:**
```typescript
interface AppState {
  counter: number;
}

class App extends React.Component<AppProps, AppState> {
  state: AppState = {
    counter: 0
  };

  updateState = () => {
    this.setState({
      counter: "not a number"  // Error!
    });
  };
}
```

**Solution:**
```typescript
this.setState({
  counter: 123  // ✅ Correct type
});
```

### Error 3: Missing Generic Parameters

**Problem:**
```typescript
class App extends React.Component {
  constructor(props) {
    super(props);
  }
}

// Error: Parameter 'props' implicitly has an 'any' type
```

**Solution:**
```typescript
interface AppProps {}

class App extends React.Component<AppProps> {
  constructor(props: AppProps) {  // ✅
    super(props);
  }
}
```

---

## 7. Best Practices dari Instruktur

### ✅ RECOMMENDED: Property Initialization

Instruktur memilih cara ini karena:
- ✅ Lebih sederhana
- ✅ Less verbose
- ✅ Tidak perlu constructor
- ✅ Tidak perlu define state interface
- ✅ TypeScript menginfer otomatis

**Pattern:**
```typescript
class App extends React.Component<Props> {
  state = {
    prop1: value1,
    prop2: value2
  };
}
```

### ⚠️ ALTERNATIVE: Constructor with State Type

Gunakan jika:
- Complex state yang perlu explicit documentation
- Perlu constructor untuk logic lain
- Lebih suka explicit types

**Pattern:**
```typescript
interface State {
  prop1: type1;
  prop2: type2;
}

class App extends React.Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = {
      prop1: value1,
      prop2: value2
    };
  }
}
```

### ❌ AVOID: Mixing Both Methods

**JANGAN lakukan ini:**
```typescript
interface AppState {
  counter: number;
}

class App extends React.Component<AppProps, AppState> {
  state = {
    different: 'structure'  // Override generic!
  };

  constructor(props: AppProps) {
    super(props);
    // Confusing!
  }
}
```

---

## 8. Decision Tree: Memilih Metode

```
Start
  ↓
Apakah Anda ingin constructor untuk logic lain?
  ↓ YES                      ↓ NO
Gunakan Constructor          Gunakan Property
  ↓                           ↓
Define State Interface       Define state property
  ↓                           ↓
Pass as Generic              TypeScript infer type
  ↓                           ↓
Initialize in constructor    Done!
  ↓
Done!
```

### Quick Reference

| Scenario | Method | Code |
|----------|--------|------|
| **Simple State** | Property | `state = { counter: 0 }` |
| **Complex State** | Property | `state = { counter: 0, items: [] }` |
| **Need Constructor** | Constructor + State Type | `React.Component<Props, State>` |
| **No Constructor Needed** | Property | `state = { ... }` |

---

## 9. Key Takeaways

### Poin-Poin Penting:

1. **JavaScript ≠ TypeScript**
   - Di React JavaScript, kedua cara equivalent
   - Di React TypeScript, mereka BERBEDA

2. **Default State adalah Empty Object**
   - `React.Component` = `React.Component<{}, {}>`
   - State bertipe `Readonly<{}>`

3. **Property Initialization = Override**
   - `state = { ... }` override base class state
   - TypeScript menginfer type dari nilai

4. **Constructor Initialization = Assignment**
   - `this.state = { ... }` assign ke existing state
   - TypeScript pakai type dari base class (empty object)

5. **Constructor Solution: State Generic**
   - Pass state type sebagai generic kedua
   - `React.Component<Props, State>`

6. **Choose One Method**
   - Property atau Constructor, bukan keduanya
   - Mixing leads to confusion and bugs

---

## 10. Summary Checklist

Setelah video ini, Anda harus bisa:

- [ ] ✅ Memahami perbedaan property vs constructor initialization
- [ ] ✅ Mengetahui bahwa `React.Component<Props, State>` memiliki dua generics
- [ ] ✅ Memahami default state adalah empty object `{}`
- [ ] ✅ Bisa memberikan state type sebagai generic parameter kedua
- [ ] ✅ Memahami override mechanism di property initialization
- [ ] ✅ Memilih satu method (property ATAU constructor)
- [ ] ✅ Menghindari mixing kedua methods
- [ ] ✅ Mengetahui rekomendasi instruktur: gunakan property initialization

**Final Choice dari Instruktur:**
```typescript
// ✅ RECOMMENDED by instructor
class App extends React.Component<Props> {
  state = {
    counter: 0
  };
}
```

**Next Steps:**
Sekarang kita sudah memahami cara yang tepat untuk menginisialisasi state! Di video berikutnya, kita akan melanjutkan dengan materi lain! 🚀
