# Component State dan Event Handlers

## 1. Inti Pembahasan (TL;DR)

Video ini mendemonstrasikan cara menggunakan **component-level state** di React dengan TypeScript. Instruktur membuat **counter component** dengan dua tombol (increment dan decrement) yang memperbarui state. State diinisialisasi dengan property `counter`, dan event handlers ditambahkan menggunakan **arrow functions** untuk memastikan proper binding ke `this`. Ada **kompleksitas tersembunyi** dalam kode ini yang akan dibahas di video berikutnya.

---

## 2. Visualisasi Konsep

### Counter Component Structure

```
┌───────────────────────────────────────────────────────────┐
│                   Counter Component                        │
│                                                           │
│  ┌─────────────────────────────────────────────────┐     │
│  │  State: { counter: 0 }                          │     │
│  └─────────────────────────────────────────────────┘     │
│                           ↓                               │
│  ┌─────────────────────────────────────────────────┐     │
│  │              Render Output                       │     │
│  │                                                  │     │
│  │  ┌─────────┐  ┌─────────┐                       │     │
│  │  │  (+)    │  │  (-)    │  Buttons              │     │
│  │  │Increment│  │Decrement│                       │     │
│  │  └─────────┘  └─────────┘                       │     │
│  │                                                  │     │
│  │           Counter: 0                             │     │
│  │           (Current state value)                  │     │
│  └─────────────────────────────────────────────────┘     │
└───────────────────────────────────────────────────────────┘
```

### Flow State Updates

```
INITIAL STATE:
┌──────────────────────┐
│ state = { counter: 0 }│
└──────────────────────┘
           ↓
USER CLICKS INCREMENT:
┌─────────────────────────────────────────────────┐
│ onClick Handler                                  │
│   → this.onIncrement()                          │
│     → this.setState({ counter: state.counter + 1 })│
└─────────────────────────────────────────────────┘
           ↓
STATE UPDATE:
┌──────────────────────┐
│ state = { counter: 1 }│  ← State berubah
└──────────────────────┘
           ↓
RE-RENDER:
┌─────────────────────────────────────────────────┐
│ Component re-renders dengan state baru          │
│ Counter: 1 ditampilkan di layar                 │
└─────────────────────────────────────────────────┘
```

### Event Handlers dengan Arrow Functions

```
WHY ARROW FUNCTIONS?

Regular Function:
┌─────────────────────────────────────────────┐
│ class App {                                 │
│   onIncrement() {  ❌ Problem!              │
│     console.log(this); // undefined!        │
│   }                                        │
│ }                                          │
└─────────────────────────────────────────────┘
          ↓
    'this' tidak ter-otomatis bind ke class

Arrow Function:
┌─────────────────────────────────────────────┐
│ class App {                                 │
│   onIncrement = () => {  ✅ Solution!       │
│     console.log(this); // Class instance    │
│   }                                        │
│ }                                          │
└─────────────────────────────────────────────┘
          ↓
    'this' otomatis ter-bind ke class instance
```

### Component Lifecycle: State Update

```
1. INITIAL RENDER
   state = { counter: 0 }
   └─→ Render: Counter shows 0

2. USER CLICKS INCREMENT
   onClick={() => this.onIncrement()}
   └─→ Handler executes
       └─→ this.setState({ counter: 1 })

3. STATE UPDATE
   React merges new state with existing state
   oldState = { counter: 0 }
   newState = { counter: 1 }
   mergedState = { counter: 1 }

4. RE-RENDER
   Component re-renders with new state
   └─→ Render: Counter shows 1

5. REPEAT for each click
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Menginisialisasi State

**Kode:**
```typescript
class App extends React.Component {
  state = {
    counter: 0
  };
}
```

**Penjelasan:**
- `state` = property khusus di React class component
- Diinisialisasi sebagai **object** dengan property `counter`
- Nilai awal `counter` adalah `0`
- Ini adalah **class property** (bukan di dalam constructor)

**Alternatif dengan Constructor:**
```typescript
class App extends React.Component {
  constructor(props: {}) {
    super(props);
    this.state = {
      counter: 0
    };
  }
}
```

**Kenapa Menggunakan Class Property?**
- Lebih concise dan modern
- Tidak perlu constructor
- Lebih mudah dibaca
- Supported di TypeScript dengan proper configuration

### 3.2 Mengakses State di Render Method

**Kode:**
```typescript
render() {
  return (
    <div>
      <button onClick={() => this.onIncrement()}>Increment</button>
      <button onClick={() => this.onDecrement()}>Decrement</button>
      <div>Counter: {this.state.counter}</div>
    </div>
  );
}
```

**Penjelasan:**
- `this.state.counter` = mengakses nilai counter dari state
- Menggunakan curly braces `{}` untuk embedding JavaScript expression di JSX
- Setiap kali state berubah, component akan **re-render** dengan nilai baru

### 3.3 Event Handlers: Increment

**Kode:**
```typescript
onIncrement = () => {
  this.setState({
    counter: this.state.counter + 1
  });
};
```

**Penjelasan Setiap Bagian:**

1. **`onIncrement =`**
   - Class property arrow function
   - Otomatis bind `this` ke class instance

2. **`() => { ... }`**
   - Arrow function syntax
   - Memastikan `this` merujuk ke class, bukan global scope

3. **`this.setState({ ... })`**
   - Method dari React.Component
   - Memperbarui state component
   - Memicu re-render

4. **`counter: this.state.counter + 1`**
   - Mengambil nilai counter saat ini
   - Menambah 1
   - Meng-update state dengan nilai baru

### 3.4 Event Handlers: Decrement

**Kode:**
```typescript
onDecrement = () => {
  this.setState({
    counter: this.state.counter - 1
  });
};
```

**Penjelasan:**
- Mirip dengan `onIncrement`
- Mengurangi 1 dari counter
- Menggunakan `setState` untuk update state

### 3.5 Menghubungkan Handlers ke Buttons

**Kode:**
```typescript
<button onClick={() => this.onIncrement()}>Increment</button>
<button onClick={() => this.onDecrement()}>Decrement</button>
```

**Penjelasan:**
- `onClick` = event handler untuk click events
- `() => this.onIncrement()` = arrow function yang memanggil handler
- Bisa juga ditulis: `onClick={this.onIncrement}` (tapi hati-hati dengan binding!)

### 3.6 Kenapa Arrow Functions untuk Handlers?

**Masalah dengan Regular Functions:**

```typescript
class App extends React.Component {
  state = { counter: 0 };

  // ❌ PROBLEM: 'this' akan undefined
  onIncrement() {
    console.log(this); // undefined!
    this.setState({ counter: this.state.counter + 1 }); // Error!
  }

  render() {
    return (
      <button onClick={this.onIncrement}>Increment</button>
    );
  }
}
```

**Solusi 1: Arrow Function (Used in Video)**
```typescript
class App extends React.Component {
  state = { counter: 0 };

  // ✅ SOLUTION: Arrow function auto-binds 'this'
  onIncrement = () => {
    console.log(this); // Class instance ✅
    this.setState({ counter: this.state.counter + 1 });
  };

  render() {
    return (
      <button onClick={this.onIncrement}>Increment</button>
    );
  }
}
```

**Solusi 2: Bind di Constructor**
```typescript
class App extends React.Component {
  constructor(props: {}) {
    super(props);
    this.state = { counter: 0 };
    this.onIncrement = this.onIncrement.bind(this); // Manual bind
  }

  onIncrement() {
    this.setState({ counter: this.state.counter + 1 });
  }

  render() {
    return (
      <button onClick={this.onIncrement}>Increment</button>
    );
  }
}
```

**Solusi 3: Arrow Function di Render (Not Recommended)**
```typescript
render() {
  return (
    // ✅ Works but creates new function every render
    <button onClick={() => this.onIncrement()}>Increment</button>
  );
}
```

### 3.7 setState: Merge Behavior

**Important Concept:**
```typescript
// Initial state
this.state = {
  counter: 0,
  name: 'Counter App'
};

// Update hanya 'counter'
this.setState({
  counter: this.state.counter + 1
});

// Result: State di-merge!
this.state = {
  counter: 1,    // Updated
  name: 'Counter App'  // Kept unchanged!
};
```

**Penjelasan:**
- `setState` melakukan **shallow merge**
- Property yang di-update akan diganti
- Property yang tidak disebut akan tetap ada

---

## 4. Bedah Kode Lengkap

### 4.1 Kode Lengkap Counter Component

```typescript
// src/index.tsx

import React from 'react';
import ReactDOM from 'react-dom';

class App extends React.Component {
  // 1. Initialize state
  state = {
    counter: 0
  };

  // 2. Event handler: Increment (arrow function)
  onIncrement = (): void => {
    this.setState({
      counter: this.state.counter + 1
    });
  };

  // 3. Event handler: Decrement (arrow function)
  onDecrement = (): void => {
    this.setState({
      counter: this.state.counter - 1
    });
  };

  // 4. Render method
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

// 5. Mount to DOM
ReactDOM.render(
  <App />,
  document.querySelector('#root')
);
```

### 4.2 Analisis Type Safety

**Meskipun tidak ada explicit types, TypeScript tetap bekerja:**

#### **State Type Inference**
```typescript
state = {
  counter: 0  // TypeScript infer: counter is number
};

// TypeScript tahu:
this.state.counter // : number
this.state.counter + 1 // : number
```

#### **setState Type Checking**
```typescript
this.setState({
  counter: this.state.counter + 1
  //         ↑ TypeScript cek bahwa ini adalah number
});

// ❌ Error jika tipe salah:
this.setState({
  counter: "hello"  // Error: Type 'string' is not assignable to type 'number'
});
```

#### **Event Handler Type**
```typescript
onIncrement = (): void => {
  // Return type void
};

// onClick expects:
// (event: MouseEvent<HTMLButtonElement>) => void
```

### 4.3 Dengan Explicit State Types (Opsional)

**Jika ingin eksplisit dengan state types:**

```typescript
// 1. Define state interface
interface AppState {
  counter: number;
}

class App extends React.Component<{}, AppState> {
  // 2. Type state explicitly
  state: AppState = {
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
```

**Generic Parameters:**
```typescript
React.Component<Props, State>
                      ↑     ↑
                   {}   AppState
                   (no props)
```

### 4.4 Multiple State Properties

**Contoh dengan multiple properties:**

```typescript
interface AppState {
  counter: number;
  message: string;
  isActive: boolean;
}

class App extends React.Component<{}, AppState> {
  state: AppState = {
    counter: 0,
    message: 'Hello',
    isActive: true
  };

  onIncrement = (): void => {
    this.setState({
      counter: this.state.counter + 1
      // message dan isActive tetap ada (merge behavior)
    });
  };

  toggleActive = (): void => {
    this.setState({
      isActive: !this.state.isActive
      // counter dan message tetap ada
    });
  };

  render() {
    return (
      <div>
        <button onClick={this.onIncrement}>Increment</button>
        <button onClick={this.toggleActive}>
          {this.state.isActive ? 'Deactivate' : 'Activate'}
        </button>
        <div>Counter: {this.state.counter}</div>
        <div>Message: {this.state.message}</div>
        <div>Status: {this.state.isActive ? 'Active' : 'Inactive'}</div>
      </div>
    );
  }
}
```

---

## 5. Complexitas Tersembunyi (Teaser untuk Next Video)

Instruktur menyebutkan ada **"hidden complexity"** dalam kode ini. Apa saja?

### 5.1 Potential Issues

**Issue 1: Type Annotations for Return Type**
```typescript
onIncrement = (): void => {
  // Instruktur menambahkan return annotation ": void"
  // Kenapa perlu? Akan dibahas di video berikutnya
};
```

**Issue 2: State Type Inference**
```typescript
state = {
  counter: 0
};
// TypeScript infer: { counter: number }
// Tapi bagaimana jika kita ingin explicit type?
```

**Issue 3: setState dan Async Nature**
```typescript
onIncrement = (): void => {
  // ⚠️ POTENTIAL BUG!
  this.setState({
    counter: this.state.counter + 1
  });
  // this.state.counter mungkin belum updated di sini!
};
```

**Issue 4: Event Handler Types**
```typescript
onClick={() => this.onIncrement()}
// Apakah ini ada type checking?
// Bagaimana dengan event object?
```

### 5.2 Teaser Solutions

**这些问题 akan dijawab di video berikutnya:**
- Bagaimana memberi tipe state secara eksplisit?
- Bagaimana handle setState yang aman?
- Bagaimana mengetik event handlers dengan proper event types?
- Apa kompleksitas tersembunyi yang dimaksud instruktur?

---

## 6. Best Practices

### ✅ DO's (Lakukan)

1. **Gunakan Arrow Functions untuk Handlers**
   ```typescript
   onIncrement = () => { }  // ✅ Auto-binds 'this'
   ```

2. **Gunakan setState untuk Update State**
   ```typescript
   this.setState({ counter: this.state.counter + 1 });  // ✅
   ```

3. **Akses State dengan this.state**
   ```typescript
   this.state.counter  // ✅ Correct
   ```

4. **Gunakan setState untuk Batch Updates**
   ```typescript
   this.setState({
     counter: this.state.counter + 1,
     message: 'Updated'
   });  // ✅ Multiple properties di-update sekaligus
   ```

### ❌ DON'Ts (Hindari)

1. **Jangan Mutate State Langsung**
   ```typescript
   // ❌ WRONG: Jangan mutate langsung!
   this.state.counter += 1;

   // ✅ CORRECT: Gunakan setState
   this.setState({ counter: this.state.counter + 1 });
   ```

2. **Jangan Lupa Arrow Function untuk Handlers**
   ```typescript
   // ❌ WRONG: 'this' akan undefined
   onIncrement() { }

   // ✅ CORRECT: Arrow function
   onIncrement = () => { }
   ```

3. **Jangan Expect setState Synchronous**
   ```typescript
   // ❌ WRONG: this.state.counter mungkin belum updated
   this.setState({ counter: this.state.counter + 1 });
   console.log(this.state.counter); // Might be old value!

   // ✅ CORRECT: Gunakan callback jika perlu nilai baru
   this.setState(
     (prevState) => ({ counter: prevState.counter + 1 }),
     () => console.log(this.state.counter) // Callback after update
   );
   ```

4. **Jangan Create New Functions di Render**
   ```typescript
   // ⚠️ NOT IDEAL: Creates new function every render
   <button onClick={() => this.onIncrement()}>Increment</button>

   // ✅ BETTER: Direct reference (sudah auto-bound)
   <button onClick={this.onIncrement}>Increment</button>
   ```

---

## 7. Troubleshooting

### Issue 1: "Cannot read property 'counter' of undefined"

**Problem:**
```typescript
onIncrement() {  // Regular function
  this.setState({ counter: this.state.counter + 1 });
  // Error: Cannot read property 'counter' of undefined
}
```

**Solution:**
```typescript
onIncrement = () => {  // Arrow function
  this.setState({ counter: this.state.counter + 1 });
};
```

### Issue 2: State Not Updating

**Problem:**
```typescript
onIncrement = () => {
  this.state.counter += 1;  // Direct mutation - doesn't trigger re-render!
};
```

**Solution:**
```typescript
onIncrement = () => {
  this.setState({ counter: this.state.counter + 1 });  // ✅
};
```

### Issue 3: TypeScript Error on setState

**Problem:**
```typescript
this.setState({
  counter: this.state.counter + "1"  // Error: Type 'string' not assignable
});
```

**Solution:**
```typescript
this.setState({
  counter: this.state.counter + 1  // ✅ Correct type
});
```

---

## 8. Advanced Patterns

### 8.1 setState dengan Callback Function

**Untuk updates yang bergantung pada previous state:**

```typescript
onIncrement = (): void => {
  // ✅ Safer: Gunakan function form
  this.setState((prevState) => ({
    counter: prevState.counter + 1
  }));
};

onDecrement = (): void => {
  this.setState((prevState) => ({
    counter: prevState.counter - 1
  }));
};
```

**Kenapa lebih aman?**
- Tidak bergantung pada `this.state` yang mungkin stale
- React menjamin `prevState` adalah nilai terakhir
- Mencegah race conditions

### 8.2 setState dengan Callback Setelah Update

**Untuk menjalankan kode setelah state di-update:**

```typescript
onIncrement = (): void => {
  this.setState(
    (prevState) => ({
      counter: prevState.counter + 1
    }),
    () => {
      // Callback ini dijalankan SETELAH state di-update dan re-render
      console.log('New counter:', this.state.counter);
    }
  );
};
```

### 8.3 Multiple State Updates

**Contoh complex state:**

```typescript
interface AppState {
  counter: number;
  history: number[];
  maxReached: boolean;
}

class App extends React.Component<{}, AppState> {
  state: AppState = {
    counter: 0,
    history: [],
    maxReached: false
  };

  onIncrement = (): void => {
    this.setState((prevState) => {
      const newCounter = prevState.counter + 1;
      return {
        counter: newCounter,
        history: [...prevState.history, newCounter],
        maxReached: newCounter >= 10
      };
    });
  };

  render() {
    return (
      <div>
        <button onClick={this.onIncrement}>Increment</button>
        <div>Counter: {this.state.counter}</div>
        {this.state.maxReached && <div>Max reached!</div>}
        <div>History: {this.state.history.join(', ')}</div>
      </div>
    );
  }
}
```

---

## 9. Summary Checklist

Setelah video ini, Anda harus bisa:

- [ ] ✅ Menginisialisasi state di class component
- [ ] ✅ Mengakses state dengan `this.state.propertyName`
- [ ] ✅ Menggunakan `setState` untuk update state
- [ ] ✅ Membuat event handlers dengan arrow functions
- [ ] ✅ Memahami kenapa arrow functions perlu untuk proper `this` binding
- [ ] ✅ Menghubungkan event handlers ke JSX elements
- [ ] ✅ Memahami merge behavior dari `setState`
- [ ] ✅ Menampilkan state values di JSX dengan `{}`

**Pattern yang harus diingat:**
```typescript
class App extends React.Component {
  state = {
    property: initialValue
  };

  handler = (): void => {
    this.setState({
      property: newValue
    });
  };

  render() {
    return (
      <div>
        <button onClick={this.handler}>Click</button>
        <div>{this.state.property}</div>
      </div>
    );
  }
}
```

**Next Steps:**
Di video berikutnya, instruktur akan menjelaskan **"hidden complexity"** dan bagaimana memberi tipe state secara eksplisit! 🎯
