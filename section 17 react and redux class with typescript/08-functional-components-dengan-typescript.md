# Functional Components dengan TypeScript

## 1. Inti Pembahasan (TL;DR)

Video ini mendemonstrasikan cara membuat **functional component** di React dengan TypeScript. Functional component sangat mirip dengan JavaScript, hanya perlu menambahkan **type annotation untuk props** dan **return type annotation** (`JSX.Element`). Pattern dasarnya: define interface untuk props, annotate parameter props dengan interface tersebut, dan tambahkan return type `JSX.Element`. Instruktur menekankan pentingnya **explicit return type** daripada mengandalkan type inference, meskipun TypeScript bisa menginfer otomatis.

---

## 2. Visualisasi Konsep

### Functional Component Structure

```
┌─────────────────────────────────────────────────────────────┐
│            FUNCTIONAL COMPONENT PATTERN                     │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  1. DEFINE INTERFACE UNTUK PROPS                           │
│                                                              │
│     interface AppProps {                                     │
│       color: string;                                         │
│     }                                                       │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  2. DEFINE FUNCTION DENGAN TYPE ANNOTATIONS                 │
│                                                              │
│     const App = (props: AppProps): JSX.Element => {         │
│       return <div style={{ color: props.color }} />;        │
│     };                                                      │
│                ↑            ↑                               │
│            Props Type   Return Type                         │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  3. RENDER COMPONENT                                        │
│                                                              │
│     ReactDOM.render(                                         │
│       <App color="red" />,  // Props sesuai interface       │
│       document.querySelector('#root')                       │
│     );                                                      │
└─────────────────────────────────────────────────────────────┘
```

### Perbandingan: Class vs Functional Component

```
CLASS COMPONENT:
┌──────────────────────────────────────────────────────────┐
│ interface AppProps {                                      │
│   color: string;                                          │
│ }                                                        │
│                                                          │
│ class App extends React.Component<AppProps> {            │
│   render() {                                              │
│     return <div style={{ color: this.props.color }} />;  │
│   }                                                      │
│ }                                                        │
└──────────────────────────────────────────────────────────┘

FUNCTIONAL COMPONENT:
┌──────────────────────────────────────────────────────────┐
│ interface AppProps {                                      │
│   color: string;                                          │
│ }                                                        │
│                                                          │
│ const App = (props: AppProps): JSX.Element => {          │
│   return <div style={{ color: props.color }} />;         │
│ };                                                       │
└──────────────────────────────────────────────────────────┘
```

### Type Annotation Flow

```
WITHOUT TYPE ANNOTATIONS (Type Inference):
┌──────────────────────────────────────────────────────────┐
│ const App = (props) => {                                 │
│   return <div>Hello</div>;                               │
│ };                                                       │
│                                                          │
│ TypeScript infer:                                        │
│  - props: any  ❌ (not type-safe)                       │
│  - return: JSX.Element  ✅ (inferred correctly)          │
└──────────────────────────────────────────────────────────┘

WITH TYPE ANNOTATIONS (Explicit - Recommended):
┌──────────────────────────────────────────────────────────┐
│ const App = (props: AppProps): JSX.Element => {         │
│   return <div>Hello</div>;                               │
│ };                                                       │
│                                                          │
│ TypeScript knows:                                        │
│  - props: AppProps  ✅ (type-safe)                      │
│  - return: JSX.Element  ✅ (explicit)                   │
└──────────────────────────────────────────────────────────┘
```

### JSX.Element Return Type

```
JSX.Element Hierarchy:
┌──────────────────────────────────────────────────────────┐
│                  React.ReactNode                         │
│  (Semua yang bisa dirender oleh React)                   │
│    ├── JSX.Element         (Elemen JSX tunggal)          │
│    ├── string              (String)                      │
│    ├── number              (Number)                      │
│    ├── boolean             (True/False - tidak dirender) │
│    ├── null                (Null - tidak dirender)        │
│    ├── undefined           (Undefined - tidak dirender)  │
│    └── React.ReactElement  (React element)               │
└──────────────────────────────────────────────────────────┘

Functional Component Return Types:
┌──────────────────────────────────────────────────────────┐
│ // ✅ JSX.Element (most common)                          │
│ const App = (): JSX.Element => <div>Hello</div>;         │
│                                                          │
│ // ✅ React.ReactNode (more permissive)                  │
│ const App = (): React.ReactNode => (                     │
│   <div>Hello</div>                                       │
│ );                                                       │
│                                                          │
│ // ✅ string (valid)                                      │
│ const App = (): string => "Hello";                       │
│                                                          │
│ // ✅ null (valid)                                        │
│ const App = (): null => null;                            │
└──────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Define Interface untuk Props

**Langkah pertama:**
```typescript
interface AppProps {
  color: string;
}
```

**Penjelasan:**
- Sama persis dengan class component
- Interface mendefinisikan struktur props
- Bisa required atau optional props

### 3.2 Define Functional Component dengan Props Annotation

**Kode:**
```typescript
const App = (props: AppProps): JSX.Element => {
  return <div style={{ color: props.color }}>Hi there</div>;
};
```

**Penjelasan setiap bagian:**

1. **`const App =`**
   - Mendefinisikan arrow function
   - Disimpan dalam variable `App`

2. **`(props: AppProps)`**
   - Parameter bernama `props`
   - Type annotation: `AppProps`
   - Memastikan props sesuai interface

3. **`: JSX.Element`**
   - **Return type annotation** (penting!)
   - Menandakan function mengembalikan JSX element
   - Bisa juga menggunakan `React.ReactNode`

4. **`=> { ... }`**
   - Arrow function body
   - Mengembalikan JSX

### 3.3 Kenapa Return Type Annotation Penting?

**Instruktur menekankan:**
> "As much as possible, we'd like to not rely upon type inference"

**Alasannya:**

**1. Self-Documenting Code**
```typescript
// Dengan annotation - Jelas
const App = (props: AppProps): JSX.Element => {
  return <div>Hello</div>;
};

// Tanpa annotation - Apa return type-nya?
const App = (props: AppProps) => {
  return <div>Hello</div>;
};
```

**2. Catch Errors Early**
```typescript
// ❌ Error terdeteksi saat compile
const App = (props: AppProps): JSX.Element => {
  return "string";  // Error: Type 'string' is not assignable to type 'JSX.Element'
};

// ✅ Correct
const App = (props: AppProps): JSX.Element => {
  return <div>Hello</div>;
};
```

**3. Better Developer Experience**
- IntelliSense lebih akurat
- Error messages lebih jelas
- Autocomplete lebih baik

### 3.4 TypeScript akan Error jika Tidak Return

**Kode dengan error:**
```typescript
const App = (props: AppProps): JSX.Element => {
  // Tidak ada return statement
};

// Error: A function whose declared type is neither 'void' nor 'any' must return a value
```

**Solusi:**
```typescript
const App = (props: AppProps): JSX.Element => {
  return <div style={{ color: props.color }}>Hi there</div>;
};
```

**Ini berguna untuk mencegah lupa return!**

### 3.5 Render Functional Component

**Kode lengkap:**
```typescript
// Define interface
interface AppProps {
  color: string;
}

// Define functional component
const App = (props: AppProps): JSX.Element => {
  return <div style={{ color: props.color }}>Hi there</div>;
};

// Render component
ReactDOM.render(
  <App color="red" />,
  document.querySelector('#root')
);
```

---

## 4. Bedah Kode Lengkap

### 4.1 Functional Component dengan Required Props

```typescript
interface AppProps {
  color: string;
}

const App = (props: AppProps): JSX.Element => {
  return (
    <div style={{ color: props.color }}>
      Hi there
    </div>
  );
};

// ✅ Valid - semua required props ada
ReactDOM.render(<App color="red" />, root);

// ❌ Invalid - color missing
ReactDOM.render(<App />, root);
```

### 4.2 Functional Component dengan Optional Props

```typescript
interface AppProps {
  color?: string;
}

const App = (props: AppProps): JSX.Element => {
  const color = props.color ?? 'black';
  return (
    <div style={{ color }}>
      Hi there
    </div>
  );
};

// ✅ Valid - dengan color
ReactDOM.render(<App color="red" />, root);

// ✅ Valid - tanpa color
ReactDOM.render(<App />, root);
```

### 4.3 Functional Component dengan Multiple Props

```typescript
interface AppProps {
  color: string;
  text: string;
  size?: number;
}

const App = (props: AppProps): JSX.Element => {
  const { color, text, size } = props;
  const fontSize = size ? `${size}px` : '16px';

  return (
    <div style={{ color, fontSize }}>
      {text}
    </div>
  );
};

// ✅ Usage
ReactDOM.render(
  <App color="red" text="Hello" size={24} />,
  root
);
```

### 4.4 Functional Component dengan Destructuring

**Cara lebih clean:**
```typescript
interface AppProps {
  color: string;
  text: string;
}

const App = ({ color, text }: AppProps): JSX.Element => {
  return (
    <div style={{ color }}>
      {text}
    </div>
  );
};
```

**Penjelasan:**
- Destructuring langsung di parameter
- Lebih concise
- Lebih mudah dibaca

### 4.5 Functional Component dengan Children

```typescript
interface AppProps {
  color: string;
  children: React.ReactNode;
}

const App = ({ color, children }: AppProps): JSX.Element => {
  return (
    <div style={{ color }}>
      {children}
    </div>
  );
};

// ✅ Usage
ReactDOM.render(
  <App color="red">
    <span>Hello</span>
    <span>World</span>
  </App>,
  root
);
```

### 4.6 Functional Component yang Mengembalikan null

```typescript
interface AppProps {
  show: boolean;
}

const App = ({ show }: AppProps): JSX.Element | null => {
  if (!show) {
    return null;
  }

  return <div>Visible content</div>;
};
```

**Note:** Return type bisa `JSX.Element | null`

---

## 5. Perbandingan Lengkap: Class vs Functional

### 5.1 Syntax Comparison

**Class Component:**
```typescript
interface AppProps {
  color: string;
}

class App extends React.Component<AppProps> {
  render() {
    return (
      <div style={{ color: this.props.color }}>
        Hi there
      </div>
    );
  }
}
```

**Functional Component:**
```typescript
interface AppProps {
  color: string;
}

const App = ({ color }: AppProps): JSX.Element => {
  return (
    <div style={{ color }}>
      Hi there
    </div>
  );
};
```

### 5.2 Feature Comparison

| Feature | Class Component | Functional Component |
|---------|----------------|---------------------|
| **Syntax** | Lebih verbose | Lebih concise |
| **Props Access** | `this.props.prop` | `props.prop` |
| **State** | `this.state` | Hooks (`useState`) |
| **Lifecycle Methods** | `componentDidMount`, etc | Hooks (`useEffect`) |
| **This Binding** | Perlu arrow functions | Tidak ada `this` |
| **Type Annotations** | Generic `React.Component<Props>` | Parameter dan return type |
| **Boilerplate** | More | Less |

### 5.3 When to Use Which

**Gunakan Class Component jika:**
- Legacy codebase
- Need untuk `this` context
- Complex lifecycle logic (tapi hooks bisa handle ini juga)

**Gunakan Functional Component jika:**
- New codebase (recommended)
- Lebih simple dan concise
- Modern React dengan hooks
- Better TypeScript integration

---

## 6. Advanced Patterns

### 6.1 Generic Functional Component

```typescript
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => JSX.Element;
}

function List<T>({ items, renderItem }: ListProps<T>): JSX.Element {
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}

// ✅ Usage
<List
  items={['Apple', 'Banana', 'Cherry']}
  renderItem={(item) => <span>{item}</span>}
/>
```

### 6.2 Functional Component dengan Function Overloads

```typescript
interface AppProps {
  color: string;
}

interface AppPropsWithChildren extends AppProps {
  children: React.ReactNode;
}

// Function overloads
function App(props: AppPropsWithChildren): JSX.Element;
function App(props: AppProps): JSX.Element;

function App(props: AppProps): JSX.Element {
  return (
    <div style={{ color: props.color }}>
      {'children' in props ? props.children : 'Default'}
    </div>
  );
}
```

### 6.3 Higher-Order Component (HOC)

```typescript
interface WithLoadingProps {
  isLoading: boolean;
}

function withLoading<P extends object>(
  Component: React.ComponentType<P>
): React.ComponentType<P & WithLoadingProps> {
  return (props) => {
    const { isLoading, ...rest } = props as P & WithLoadingProps;

    if (isLoading) {
      return <div>Loading...</div>;
    }

    return <Component {...(rest as P)} />;
  };
}

// ✅ Usage
interface ButtonProps {
  onClick: () => void;
  text: string;
}

const Button = ({ onClick, text }: ButtonProps): JSX.Element => {
  return <button onClick={onClick}>{text}</button>;
};

const LoadingButton = withLoading(Button);

<LoadingButton isLoading={true} onClick={() => {}} text="Click" />
```

---

## 7. Error Handling dan Troubleshooting

### Error 1: Missing Return Type

**Problem:**
```typescript
const App = (props: AppProps) => {
  // No return
};

// TypeScript tidak error, tapi return type any
```

**Solution:**
```typescript
const App = (props: AppProps): JSX.Element => {
  return <div>Hello</div>;
};
```

### Error 2: Return Type Mismatch

**Problem:**
```typescript
const App = (props: AppProps): JSX.Element => {
  return null;  // Error: Type 'null' is not assignable to type 'JSX.Element'
};
```

**Solution 1:**
```typescript
const App = (props: AppProps): JSX.Element | null => {
  return null;  // ✅
};
```

**Solution 2:**
```typescript
const App = (props: AppProps): React.ReactNode => {
  return null;  // ✅
};
```

### Error 3: Props Type Mismatch

**Problem:**
```typescript
interface AppProps {
  color: string;
}

const App = ({ color, size }: AppProps): JSX.Element => {
  return <div style={{ color, fontSize: `${size}px` }} />;
};

// Error: Property 'size' does not exist on type 'AppProps'
```

**Solution:**
```typescript
interface AppProps {
  color: string;
  size?: number;  // Add to interface
}

const App = ({ color, size }: AppProps): JSX.Element => {
  return <div style={{ color, fontSize: `${size}px` }} />;
};
```

---

## 8. Best Practices

### ✅ DO's (Lakukan)

1. **Selalu gunakan type annotation untuk props**
   ```typescript
   const App = (props: AppProps): JSX.Element => { }
   ```

2. **Selalu gunakan explicit return type**
   ```typescript
   // ✅ Good
   const App = (): JSX.Element => <div>Hello</div>;

   // ⚠️ Works but not recommended
   const App = () => <div>Hello</div>;
   ```

3. **Gunakan destructuring untuk props**
   ```typescript
   // ✅ Better
   const App = ({ color, text }: AppProps): JSX.Element => { }

   // ⚠️ Okay
   const App = (props: AppProps): JSX.Element => {
     return <div style={{ color: props.color }}>{props.text}</div>;
   }
   ```

4. **Gunakan React.ReactNode untuk lebih fleksibel**
   ```typescript
   const App = (): React.ReactNode => (
     <div>
       <span>Hello</span>
       <span>World</span>
     </div>
   );
   ```

### ❌ DON'Ts (Hindari)

1. **Jangan lupa type annotation untuk props**
   ```typescript
   // ❌ Bad - props is 'any'
   const App = (props) => <div>Hello</div>;

   // ✅ Good - props is typed
   const App = (props: AppProps) => <div>Hello</div>;
   ```

2. **Jangan return undefined**
   ```typescript
   // ❌ Bad
   const App = (): JSX.Element => {
     return undefined;  // Error
   };

   // ✅ Good
   const App = (): JSX.Element | null => {
     return null;
   };
   ```

3. **Jangan ignore return type**
   ```typescript
   // ❌ Relying on inference
   const App = (props: AppProps) => {
     return <div>Hello</div>;
   };

   // ✅ Explicit return type
   const App = (props: AppProps): JSX.Element => {
     return <div>Hello</div>;
   };
   ```

---

## 9. Modern React: Functional Components dengan Hooks

### 9.1 Functional Component dengan useState

```typescript
interface AppProps {
  initialCount: number;
}

const App = ({ initialCount }: AppProps): JSX.Element => {
  const [count, setCount] = React.useState<number>(initialCount);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
};
```

### 9.2 Functional Component dengan useEffect

```typescript
interface AppProps {
  userId: number;
}

const App = ({ userId }: AppProps): JSX.Element => {
  const [data, setData] = React.useState<string | null>(null);

  React.useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setData(data.name));
  }, [userId]);

  return <div>{data || 'Loading...'}</div>;
};
```

---

## 10. Summary Checklist

Setelah video ini, Anda harus bisa:

- [ ] ✅ Mendefinisikan functional component dengan TypeScript
- [ ] ✅ Memberikan type annotation untuk props parameter
- [ ] ✅ Memberikan explicit return type annotation (`JSX.Element`)
- [ ] ✅ Memahami perbedaan class vs functional component
- [ ] ✅ Menggunakan destructuring untuk props
- [ ] ✅ Menangani optional props di functional components
- [ ] ✅ Memahami kenapa explicit return type lebih baik daripada inference

**Pattern utama yang harus diingat:**
```typescript
// 1. Define interface
interface ComponentProps {
  prop: type;
}

// 2. Define functional component dengan annotations
const Component = (props: ComponentProps): JSX.Element => {
  return <div>{props.prop}</div>;
};
```

**Note:**
Instruktur menyebutkan bahwa kita akan melihat lebih banyak functional components nanti saat membangun aplikasi. Video ini hanya pengantar singkat!

**Next Steps:**
Di section berikutnya, kita akan **mulai membangun aplikasi nyata** yang sudah didiskusikan (Todo Fetcher dengan Redux)! 🚀
