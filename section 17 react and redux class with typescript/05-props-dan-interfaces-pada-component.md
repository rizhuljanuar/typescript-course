# Props dan Interfaces pada React Component

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan cara menangani **props** di React component dengan TypeScript. Konsep kuncinya adalah membuat **interface** yang mendefinisikan struktur props yang diharapkan, lalu menggunakan interface tersebut sebagai **generic parameter** untuk `React.Component<Props>`. Props bisa dibuat **required** (wajib) atau **optional** (boleh ada/boleh tidak) dengan menambahkan tanda tanya `?` di nama properti. Pattern ini akan digunakan berulang untuk setiap class-based React component.

---

## 2. Visualisasi Konsep

### Flow Props dengan TypeScript

```
┌─────────────────────────────────────────────────────────────┐
│           1. DEFINISI INTERFACE PROPS                       │
│                                                              │
│   interface AppProps {                                       │
│     color: string;       # Required prop                    │
│     name?: string;       # Optional prop (dengan ?)         │
│   }                                                        │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│           2. BUAT COMPONENT DENGAN GENERIC                   │
│                                                              │
│   class App extends React.Component<AppProps> {             │
│     render() {                                               │
│       return <div style={{ color: this.props.color }} />;   │
│     }                                                       │
│   }                                                        │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│           3. RENDER COMPONENT DENGAN PROPS                   │
│                                                              │
│   // ✅ Valid - semua required props ada                    │
│   ReactDOM.render(<App color="red" />, root);               │
│                                                              │
│   // ✅ Valid - optional props tidak wajib                 │
│   ReactDOM.render(<App />, root);                           │
│                                                              │
│   // ❌ Invalid - required props kurang                    │
│   ReactDOM.render(<App />, root); # Error jika color wajib  │
└─────────────────────────────────────────────────────────────┘
```

### Required vs Optional Props

| Jenis Prop | Syntax | Contoh | Wajib Di-pass? |
|------------|--------|--------|----------------|
| **Required** | `propName: type` | `color: string` | ✅ Ya, wajib |
| **Optional** | `propName?: type` | `color?: string` | ❌ Tidak, boleh kosong |

### Diagram Generic React.Component

```
React.Component<Props, State>
                     ↓
    ┌────────────────────────────────┐
    │  React.Component              │
    │                                │
    │  Generic 1: Props              │
    │  - Struktur props component    │
    │  - Tipe data yang diterima     │
    │                                │
    │  Generic 2: State              │
    │  - Struktur state component    │
    │  - Tipe data state internal    │
    │                                │
    └────────────────────────────────┘

Contoh:
class App extends React.Component<AppProps, AppState>
                                   ↑         ↑
                              Props     State (opsional)
```

### Error Flow: Tanpa vs Dengan Interface

```
TANPA INTERFACE (ERROR):
┌─────────────────────────────────────┐
│ class App extends React.Component { │
│   render() {                        │
│     return <div>{this.props.color}</div>; │
│   }                                │
│ }                                  │
└─────────────────────────────────────┘
           ↓
    ❌ Error: Property 'color' does not
       exist on type 'Readonly<{}> &
       { children?: ReactNode }'

DENGAN INTERFACE (SUKSES):
┌─────────────────────────────────────┐
│ interface AppProps {                │
│   color: string;                    │
│ }                                  │
│                                    │
│ class App extends React.Component<AppProps> { │
│   render() {                        │
│     return <div>{this.props.color}</div>; │
│   }                                │
│ }                                  │
└─────────────────────────────────────┘
           ↓
    ✅ Works! TypeScript tahu props
       memiliki property 'color'
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Masalah Awal: Menggunakan Props Tanpa Interface

**Kode Awal (Error):**
```typescript
class App extends React.Component {
  render() {
    return <div>{this.props.color}</div>;
  }
}

ReactDOM.render(
  <App color="red" />,
  document.querySelector('#root')
);
```

**Error yang Muncul:**
```
❌ Error: Property 'color' does not exist on type 'Readonly<{}> & { children?: ReactNode }'
```

**Penyebab:**
- TypeScript tidak tahu bahwa component `App` menerima prop bernama `color`
- Secara default, `React.Component` tanpa generic memiliki props type `{}` (empty object)
- Kita perlu memberitahu TypeScript struktur props yang diharapkan

### 3.2 Solusi: Membuat Interface Props

**Langkah 1: Buat Interface**
```typescript
interface AppProps {
  color: string;
}
```

**Penjelasan:**
- `AppProps` = nama interface (biasanya: `ComponentNameProps`)
- `color` = nama prop
- `: string` = tipe data dari prop `color`
- Karena tidak ada `?`, ini adalah **required prop**

**Langkah 2: Gunakan Interface di Component**
```typescript
class App extends React.Component<AppProps> {
  render() {
    return <div style={{ color: this.props.color }}>
      Hi there
    </div>;
  }
}
```

**Penjelasan:**
- `React.Component<AppProps>` = component ini menerima props sesuai interface `AppProps`
- `this.props.color` = sekarang TypeScript tahu ini exists dan bertipe `string`

### 3.3 Memahami `React.Component` sebagai Generic

**Syntax Generic:**
```typescript
React.Component<Props, State>
                 ↑     ↑
              Required  Optional
```

**Penjelasan Generic:**
- Generic pertama: **Props** (wajib)
- Generic kedua: **State** (opsional, belum dibahas di video ini)

**Contoh:**
```typescript
// Hanya props
class App extends React.Component<AppProps> { }

// Props dan State
class App extends React.Component<AppProps, AppState> { }
```

**Di Balik Layar:**
```typescript
// Definisi React.Component (simplified)
class Component<Props, State> {
  props: Readonly<Props>;
  state: Readonly<State>;
  // ... methods
}
```

### 3.4 Required vs Optional Props

**Required Props:**
```typescript
interface AppProps {
  color: string;  // Required - HARUS di-pass
}
```

**Penggunaan:**
```typescript
// ✅ Valid - color di-pass
ReactDOM.render(<App color="red" />, root);

// ❌ Invalid - color tidak di-pass
ReactDOM.render(<App />, root); // Error!
```

**Optional Props:**
```typescript
interface AppProps {
  color?: string;  // Optional - dengan tanda ?
}
```

**Penggunaan:**
```typescript
// ✅ Valid - color di-pass
ReactDOM.render(<App color="red" />, root);

// ✅ Valid - color tidak di-pass
ReactDOM.render(<App />, root);
```

### 3.5 Mengakses Optional Props dengan Aman

**Problem dengan Optional Props:**
```typescript
interface AppProps {
  color?: string;  // Optional
}

class App extends React.Component<AppProps> {
  render() {
    // ❌ Error: this.props.color bisa undefined!
    return <div style={{ color: this.props.color }}>
      Hi there
    </div>;
  }
}
```

**Solusi 1: Default Value**
```typescript
class App extends React.Component<AppProps> {
  render() {
    const color = this.props.color || 'black';
    return <div style={{ color }}>
      Hi there
    </div>;
  }
}
```

**Solusi 2: Nullish Coalescing**
```typescript
class App extends React.Component<AppProps> {
  render() {
    return <div style={{ color: this.props.color ?? 'black' }}>
      Hi there
    </div>;
  }
}
```

**Solusi 3: Conditional Rendering**
```typescript
class App extends React.Component<AppProps> {
  render() {
    return (
      <div style={this.props.color ? { color: this.props.color } : {}}>
        Hi there
      </div>
    );
  }
}
```

### 3.6 Pattern yang Akan Diulang

**Instruktur menekankan pattern ini:**

```typescript
// 1. Define interface
interface ComponentNameProps {
  prop1: type1;
  prop2?: type2;  // optional
}

// 2. Define component dengan generic
class ComponentName extends React.Component<ComponentNameProps> {
  render() {
    return (
      <div>
        {this.props.prop1}
      </div>
    );
  }
}
```

**Ini adalah pattern dasar untuk SEMUA class-based React component dengan TypeScript!**

---

## 4. Bedah Kode Lengkap

### 4.1 Contoh 1: Required Prop

```typescript
// interface untuk props
interface AppProps {
  color: string;  // Required - wajib di-pass
}

// component dengan interface sebagai generic
class App extends React.Component<AppProps> {
  render() {
    return (
      <div style={{ color: this.props.color }}>
        Hi there
      </div>
    );
  }
}

// Render - color WAJIB di-pass
ReactDOM.render(
  <App color="red" />,  // ✅ Valid
  document.querySelector('#root')
);
```

### 4.2 Contoh 2: Optional Prop

```typescript
// interface dengan optional prop
interface AppProps {
  color?: string;  // Optional - dengan ?
}

// component tetap sama
class App extends React.Component<AppProps> {
  render() {
    // Perlu handle undefined
    const color = this.props.color || 'black';
    return (
      <div style={{ color }}>
        Hi there
      </div>
    );
  }
}

// Render - color boleh tidak di-pass
ReactDOM.render(
  <App />,  // ✅ Valid - color tidak di-pass
  document.querySelector('#root')
);

// Atau dengan color
ReactDOM.render(
  <App color="blue" />,  // ✅ Valid - color di-pass
  document.querySelector('#root')
);
```

### 4.3 Contoh 3: Multiple Props

```typescript
// interface dengan multiple props
interface AppProps {
  color: string;      // Required
  text?: string;      // Optional
  size?: number;      // Optional
}

class App extends React.Component<AppProps> {
  render() {
    const { color, text, size } = this.props;
    const displayText = text ?? 'Hi there';
    const fontSize = size ? `${size}px` : '16px';

    return (
      <div style={{ color, fontSize }}>
        {displayText}
      </div>
    );
  }
}

// Required prop (color) wajib, optional props boleh tidak ada
ReactDOM.render(
  <App color="red" />,  // ✅ Valid
  document.querySelector('#root')
);

ReactDOM.render(
  <App color="blue" text="Hello" size={24} />,  // ✅ Valid
  document.querySelector('#root')
);

// ❌ Invalid - color required tapi tidak di-pass
ReactDOM.render(
  <App />,
  document.querySelector('#root')
);
```

### 4.4 Contoh 4: Props dengan Complex Types

```typescript
// interface dengan complex types
interface User {
  id: number;
  name: string;
  email: string;
}

interface AppProps {
  user: User;           // Required object
  isLoading?: boolean;  // Optional boolean
  onLogout?: () => void; // Optional function
}

class App extends React.Component<AppProps> {
  render() {
    const { user, isLoading, onLogout } = this.props;

    if (isLoading) {
      return <div>Loading...</div>;
    }

    return (
      <div>
        <h1>Welcome, {user.name}!</h1>
        <p>Email: {user.email}</p>
        {onLogout && <button onClick={onLogout}>Logout</button>}
      </div>
    );
  }
}

// Penggunaan
const user: User = {
  id: 1,
  name: 'John Doe',
  email: 'john@example.com'
};

ReactDOM.render(
  <App user={user} />,
  document.querySelector('#root')
);
```

---

## 5. Perbandingan: Required vs Optional

### 5.1 Required Props

```typescript
interface RequiredProps {
  name: string;
  age: number;
}

class Component extends React.Component<RequiredProps> {
  render() {
    return (
      <div>
        <p>Name: {this.props.name}</p>
        <p>Age: {this.props.age}</p>
      </div>
    );
  }
}

// ✅ Required props ada semua
<Component name="John" age={30} />

// ❌ Error: Property 'age' is missing
<Component name="John" />

// ❌ Error: Property 'name' is missing
<Component age={30} />

// ❌ Error: Semua props missing
<Component />
```

### 5.2 Optional Props

```typescript
interface OptionalProps {
  name?: string;
  age?: number;
}

class Component extends React.Component<OptionalProps> {
  render() {
    const { name, age } = this.props;
    return (
      <div>
        {name && <p>Name: {name}</p>}
        {age && <p>Age: {age}</p>}
      </div>
    );
  }
}

// ✅ Semua props di-pass
<Component name="John" age={30} />

// ✅ Hanya name
<Component name="John" />

// ✅ Hanya age
<Component age={30} />

// ✅ Tanpa props sama sekali
<Component />
```

### 5.3 Mixed Props (Required + Optional)

```typescript
interface MixedProps {
  id: number;      // Required
  name?: string;   // Optional
  active?: boolean; // Optional
}

class Component extends React.Component<MixedProps> {
  render() {
    return (
      <div>
        <p>ID: {this.props.id}</p>
        {this.props.name && <p>Name: {this.props.name}</p>}
        {this.props.active !== undefined && (
          <p>Active: {this.props.active.toString()}</p>
        )}
      </div>
    );
  }
}

// ✅ Required prop (id) ada, optional opsional
<Component id={1} />

// ✅ Required prop ada + beberapa optional
<Component id={2} name="John" />

// ❌ Error: Required prop (id) missing
<Component name="John" />

// ❌ Error: Required prop missing
<Component />
```

---

## 6. Error Messages dan Troubleshooting

### Error 1: Property does not exist on props

**Problem:**
```typescript
class App extends React.Component {
  render() {
    return <div>{this.props.color}</div>;
  }
}

// Error: Property 'color' does not exist on type 'Readonly<{}> & { children?: ReactNode }'
```

**Solution:**
```typescript
// Buat interface dan gunakan sebagai generic
interface AppProps {
  color: string;
}

class App extends React.Component<AppProps> {
  render() {
    return <div>{this.props.color}</div>;
  }
}
```

### Error 2: Required property is missing

**Problem:**
```typescript
interface AppProps {
  color: string;
}

class App extends React.Component<AppProps> { }

// Error: Property 'color' is missing in type '{}' but required in type 'AppProps'
ReactDOM.render(<App />, root);
```

**Solution:**
```typescript
// Pass required prop
ReactDOM.render(<App color="red" />, root);

// Atau jadikan optional
interface AppProps {
  color?: string;
}
```

### Error 3: Type mismatch

**Problem:**
```typescript
interface AppProps {
  count: number;
}

// Error: Type 'string' is not assignable to type 'number'
ReactDOM.render(<App count="5" />, root);
```

**Solution:**
```typescript
// Pass correct type
ReactDOM.render(<App count={5} />, root);

// Atau change interface type
interface AppProps {
  count: string;
}
```

### Error 4: Object is possibly undefined (optional props)

**Problem:**
```typescript
interface AppProps {
  color?: string;
}

class App extends React.Component<AppProps> {
  render() {
    // Error: 'this.props.color' is possibly 'undefined'
    return <div style={{ color: this.props.color }}></div>;
  }
}
```

**Solution:**
```typescript
// Option 1: Default value
class App extends React.Component<AppProps> {
  render() {
    const color = this.props.color || 'black';
    return <div style={{ color }}></div>;
  }
}

// Option 2: Nullish coalescing
class App extends React.Component<AppProps> {
  render() {
    return <div style={{ color: this.props.color ?? 'black' }}></div>;
  }
}

// Option 3: Non-null assertion (hanya jika yakin tidak null)
class App extends React.Component<AppProps> {
  render() {
    return <div style={{ color: this.props.color! }}></div>;
  }
}
```

---

## 7. Best Practices

### ✅ DO's (Lakukan)

1. **Selalu buat interface untuk props**
   ```typescript
   interface ComponentProps {
     prop: type;
   }
   ```

2. **Gunakan naming convention: `ComponentNameProps`**
   ```typescript
   interface AppProps { }
   interface ButtonProps { }
   interface UserCardProps { }
   ```

3. **Jadikan props optional jika memang tidak selalu dibutuhkan**
   ```typescript
   interface ButtonProps {
     onClick: () => void;      // Required
     disabled?: boolean;        // Optional
     variant?: 'primary' | 'secondary'; // Optional
   }
   ```

4. **Handle optional props dengan aman**
   ```typescript
   const value = this.props.optionalProp ?? defaultValue;
   ```

5. **Gunakan destructuring untuk clarity**
   ```typescript
   class App extends React.Component<AppProps> {
     render() {
       const { color, text } = this.props;
       return <div style={{ color }}>{text}</div>;
     }
   }
   ```

### ❌ DON'Ts (Hindari)

1. **Jangan lupa interface untuk props**
   ```typescript
   // ❌ No interface
   class App extends React.Component { }

   // ✅ With interface
   interface AppProps { }
   class App extends React.Component<AppProps> { }
   ```

2. **Jangan gunakan `any` untuk props**
   ```typescript
   // ❌ Too permissive
   class App extends React.Component<any> { }

   // ✅ Specific types
   interface AppProps { color: string; }
   class App extends React.Component<AppProps> { }
   ```

3. **Jangan ignore optional prop checks**
   ```typescript
   // ❌ Unsafe
   return <div>{this.props.optionalProp.toString()}</div>;

   // ✅ Safe
   return <div>{this.props.optionalProp?.toString()}</div>;
   ```

---

## 8. Advanced Patterns

### 8.1 Props dengan Union Types

```typescript
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
}

class Button extends React.Component<ButtonProps> {
  render() {
    return (
      <button className={`btn btn-${this.props.variant}`}>
        Click me
      </button>
    );
  }
}

// ✅ Valid values
<Button variant="primary" />
<Button variant="danger" size="lg" />

// ❌ Invalid values
<Button variant="invalid" /> // Error
<Button variant="primary" size="xl" /> // Error
```

### 8.2 Props dengan Array Types

```typescript
interface ListProps {
  items: string[];      // Required array
  selectedItem?: number; // Optional index
}

class List extends React.Component<ListProps> {
  render() {
    return (
      <ul>
        {this.props.items.map((item, index) => (
          <li
            key={index}
            style={{
              fontWeight: index === this.props.selectedItem
                ? 'bold'
                : 'normal'
            }}
          >
            {item}
          </li>
        ))}
      </ul>
    );
  }
}

// ✅ Usage
<List items={['Apple', 'Banana', 'Cherry']} selectedItem={1} />
```

### 8.3 Function Props

```typescript
interface CounterProps {
  initialCount: number;
  onIncrement?: (newCount: number) => void;
  onDecrement?: (newCount: number) => void;
}

class Counter extends React.Component<CounterProps> {
  render() {
    const { initialCount, onIncrement, onDecrement } = this.props;

    return (
      <div>
        <p>Count: {initialCount}</p>
        {onIncrement && (
          <button onClick={() => onIncrement(initialCount + 1)}>
            Increment
          </button>
        )}
        {onDecrement && (
          <button onClick={() => onDecrement(initialCount - 1)}>
            Decrement
          </button>
        )}
      </div>
    );
  }
}

// ✅ Usage
<Counter
  initialCount={0}
  onIncrement={(count) => console.log('New count:', count)}
  onDecrement={(count) => console.log('New count:', count)}
/>
```

---

## 9. Summary Checklist

Setelah video ini, Anda harus bisa:

- [ ] ✅ Membuat interface untuk props React component
- [ ] ✅ Menggunakan interface sebagai generic untuk `React.Component<Props>`
- [ ] ✅ Memahami perbedaan required vs optional props
- [ ] ✅ Menambahkan tanda tanya `?` untuk membuat props optional
- [ ] ✅ Mengakses props di dalam component dengan `this.props.propName`
- [ ] ✅ Menangani optional props dengan aman (default value, nullish coalescing)
- [ ] ✅ Memahami error messages terkait props
- [ ] ✅ Menggunakan pattern: interface → component dengan generic → render dengan props

**Pattern yang harus diingat:**
```typescript
interface ComponentNameProps {
  requiredProp: type;
  optionalProp?: type;
}

class ComponentName extends React.Component<ComponentNameProps> {
  render() {
    return <div>{this.props.requiredProp}</div>;
  }
}
```

**Next Steps:**
Di video berikutnya, kita akan melanjutkan dengan konsep React + TypeScript lainnya! 🚀
