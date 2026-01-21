# Setup Dependencies dan Project Structure

## 1. Inti Pembahasan (TL;DR)

Video ini memulai pembangunan aplikasi Todo Fetcher dengan menginstall dependencies yang diperlukan: **redux**, **react-redux**, **axios**, dan **redux-thunk**. Kemudian membuat struktur project dengan folder `components` dan `reducers`, setup Redux store dengan `createStore`, `applyMiddleware`, dan `Provider` dari react-redux. **PENTING:** `react-redux` tidak menyertakan type definitions secara default, jadi harus install `@types/react-redux` secara terpisah.

---

## 2. Visualisasi Konsep

### Dependencies Installation

```
┌─────────────────────────────────────────────────────────────┐
│           DEPENDENCIES YANG DIPERLUKAN                      │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  npm install redux react-redux axios redux-thunk           │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  TYPE DEFINITIONS (Separate Installation)                  │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  npm install @types/react-redux                            │
└─────────────────────────────────────────────────────────────┘

APA ITU SEMUA DEPENDENCIES INI?
┌─────────────────────────────────────────────────────────────┐
│ redux          → State management library core              │
│ react-redux    → React bindings untuk Redux                 │
│ axios          → HTTP client untuk API requests             │
│ redux-thunk    → Middleware untuk async actions             │
│ @types/react-redux → Type definitions untuk react-redux     │
└─────────────────────────────────────────────────────────────┘
```

### Project Structure Setup

```
BEFORE:
┌───────────────────────────────────────────────────────────┐
│ src/                                                      │
│ └── index.tsx  (semua code di satu file)                 │
└───────────────────────────────────────────────────────────┘

AFTER:
┌───────────────────────────────────────────────────────────┐
│ src/                                                      │
│ ├── components/                                           │
│ │   └── App.tsx          ← React component               │
│ ├── reducers/                                            │
│ │   └── index.ts         ← Root reducer                  │
│ └── index.tsx          ← Entry point + Redux setup       │
└───────────────────────────────────────────────────────────┘
```

### Redux Setup Flow

```
┌─────────────────────────────────────────────────────────────┐
│  1. INSTALL DEPENDENCIES                                    │
│                                                             │
│  npm install redux react-redux axios redux-thunk           │
│  npm install @types/react-redux                            │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  2. CREATE REDUCER                                          │
│                                                             │
│  reducers/index.ts:                                         │
│    export const reducers = combineReducers({                │
│      counter: (state = 1) => state  // Dummy reducer       │
│    });                                                      │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  3. CREATE STORE                                            │
│                                                             │
│  index.tsx:                                                 │
│    const store = createStore(                               │
│      reducers,                                              │
│      applyMiddleware(thunk)                                 │
│    );                                                       │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  4. WRAP APP WITH PROVIDER                                 │
│                                                             │
│  ReactDOM.render(                                           │
│    <Provider store={store}>                                │
│      <App />                                               │
│    </Provider>,                                            │
│    root                                                     │
│  );                                                         │
└─────────────────────────────────────────────────────────────┘
```

### Type Definitions Issue Visualization

```
┌─────────────────────────────────────────────────────────────┐
│         TYPE DEFINITIONS: INCLUDED VS SEPARATE              │
└─────────────────────────────────────────────────────────────┘

LIBRARIES DENGAN TYPE DEFINITIONS (Built-in):
┌─────────────────────────────────────────────────────────────┐
│ ✅ redux          → Type definitions included               │
│ ✅ redux-thunk    → Type definitions included               │
│ ✅ axios          → Type definitions included               │
└─────────────────────────────────────────────────────────────┘

LIBRARIES TANPA TYPE DEFINITIONS (Separate install):
┌─────────────────────────────────────────────────────────────┐
│ ❌ react-redux    → Type definitions NOT included          │
│                     Must install: @types/react-redux        │
└─────────────────────────────────────────────────────────────┘

CARA CEK TYPE DEFINITIONS:
┌─────────────────────────────────────────────────────────────┐
│ 1. Command+Click pada import                               │
│ 2. Jika muncul .d.ts file → Types included                │
│ 3. Jika error → Types not included                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Install Core Dependencies

**Command:**
```bash
npm install redux react-redux axios redux-thunk
```

**Penjelasan Setiap Package:**

| Package | Fungsi |
|---------|--------|
| **redux** | Core state management library |
| **react-redux** | React bindings untuk Redux (Provider, connect, hooks) |
| **axios** | HTTP client untuk membuat API requests |
| **redux-thunk** | Middleware untuk async action creators |

**Apa itu Redux Thunk?**
- Middleware untuk Redux
- Memungkinkan action creators mengembalikan **function** bukan object
- Digunakan untuk async operations (API calls, delays, etc.)
- Esensial untuk aplikasi yang perlu fetch data

**Contoh Thunk:**
```typescript
// Regular action (sync)
const fetchTodosRequest = () => ({
  type: 'FETCH_TODOS_REQUEST'
});

// Thunk action (async)
const fetchTodos = () => {
  // Mengembalikan function, bukan object!
  return (dispatch) => {
    dispatch(fetchTodosRequest());

    axios.get('/api/todos')
      .then(response => {
        dispatch(fetchTodosSuccess(response.data));
      });
  };
};
```

### 3.2 Install Type Definitions untuk react-redux

**Masalah:**
Setelah install `react-redux`, akan muncul error:
```
Could not find a declaration file for module 'react-redux'
```

**Solusi:**
```bash
npm install @types/react-redux
```

**Penjelasan:**
- Beberapa libraries menyertakan type definitions secara built-in
- Beberapa libraries tidak, dan harus install terpisah dengan `@types/`
- `react-redux` adalah salah satu yang butuh separate installation

**Libraries yang sudah include types:**
- ✅ `redux` (type definitions included)
- ✅ `redux-thunk` (type definitions included)
- ✅ `axios` (type definitions included)

**Libraries yang butuh separate types:**
- ❌ `react-redux` → install `@types/react-redux`

### 3.3 Membuat Folder Structure

**Langkah 1: Buat folder components**
```bash
mkdir src/components
```

**Langkah 2: Buat folder reducers**
```bash
mkdir src/reducers
```

**Hasil structure:**
```
src/
├── components/
│   └── App.tsx
├── reducers/
│   └── index.ts
└── index.tsx
```

### 3.4 Membuat Dummy Component

**File: `src/components/App.tsx`**
```typescript
import React from 'react';

export class App extends React.Component {
  render() {
    return <div>Hi there</div>;
  }
}
```

**Penjelasan:**
- Dummy component untuk memulai
- Akan di-update nanti dengan actual functionality
- Untuk sekarang hanya menampilkan "Hi there"

### 3.5 Membuat Dummy Reducer

**File: `src/reducers/index.ts`**
```typescript
import { combineReducers } from 'redux';

export const reducers = combineReducers({
  counter: (state = 1) => state  // Dummy reducer
});
```

**Penjelasan:**
- `combineReducers` menggabungkan multiple reducers
- Redux butuh **setidaknya satu reducer** atau akan error
- `counter` reducer hanya mengembalikan state = 1 (dummy)
- Akan diganti dengan real reducers nanti

**Kenapa Dummy Reducer?**
- Redux tidak bisa bekerja tanpa reducer
- Ini temporary setup untuk memulai
- Akan diganti dengan actual reducers untuk todos

### 3.6 Setup Redux Store di index.tsx

**Complete Setup:**
```typescript
// src/index.tsx

import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import { createStore, applyMiddleware } from 'redux';
import thunk from 'redux-thunk';
import { reducers } from './reducers';
import { App } from './components';

// 1. Create store dengan reducers dan middleware
const store = createStore(
  reducers,
  applyMiddleware(thunk)
);

// 2. Render app dengan Provider
ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

**Penjelasan Setiap Bagian:**

**1. Imports**
```typescript
import { Provider } from 'react-redux';
import { createStore, applyMiddleware } from 'redux';
import thunk from 'redux-thunk';
import { reducers } from './reducers';
import { App } from './components/App';
```

**2. Store Creation**
```typescript
const store = createStore(
  reducers,              // Root reducer dari combineReducers
  applyMiddleware(thunk) // Middleware untuk async actions
);
```

**3. Provider**
```typescript
<Provider store={store}>
  <App />
</Provider>
```
- `Provider` membuat Redux store available ke semua components
- Hanya components di dalam Provider yang bisa access Redux

### 3.7 Verifikasi Setup

**Expected Result:**
```
Hi there
```

**Jika muncul "Hi there" di browser:**
- ✅ Dependencies installed correctly
- ✅ Redux store setup correctly
- ✅ Provider wrapping App component
- ✅ Component rendering successfully

---

## 4. Bedah Kode Lengkap

### 4.1 Complete File: src/index.tsx

```typescript
import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import { createStore, applyMiddleware } from 'redux';
import thunk from 'redux-thunk';
import { reducers } from './reducers';
import { App } from './components/App';

// Create Redux store
const store = createStore(
  reducers,
  applyMiddleware(thunk)
);

// Render dengan Provider
ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

### 4.2 Complete File: src/reducers/index.ts

```typescript
import { combineReducers } from 'redux';

// Dummy reducer untuk memulai
// Akan diganti dengan real reducers nanti
export const reducers = combineReducers({
  counter: (state = 1) => state
});
```

### 4.3 Complete File: src/components/App.tsx

```typescript
import React from 'react';

export class App extends React.Component {
  render() {
    return <div>Hi there</div>;
  }
}
```

### 4.4 Package.json Dependencies (After Install)

```json
{
  "dependencies": {
    "redux": "^4.2.0",
    "react-redux": "^8.0.0",
    "axios": "^1.0.0",
    "redux-thunk": "^2.4.0",
    "@types/react-redux": "^7.1.0"
  }
}
```

---

## 5. Redux Thunk Deep Dive

### 5.1 Regular Action vs Thunk Action

**Regular Action (Sync):**
```typescript
// Action creator mengembalikan object
const increment = () => {
  return {
    type: 'INCREMENT'
  };
};

// Usage
dispatch(increment());
```

**Thunk Action (Async):**
```typescript
// Action creator mengembalikan function
const fetchTodos = () => {
  return (dispatch, getState) => {
    dispatch({ type: 'FETCH_TODOS_REQUEST' });

    axios.get('/api/todos')
      .then(response => {
        dispatch({
          type: 'FETCH_TODOS_SUCCESS',
          payload: response.data
        });
      });
  };
};

// Usage
dispatch(fetchTodos());
```

### 5.2 Thunk Middleware Signature

**Function yang dikembalikan thunk:**
```typescript
(dispatch, getState) => {
  // dispatch: function untuk dispatch actions
  // getState: function untuk get current state
}
```

**Contoh lengkap:**
```typescript
const fetchTodos = () => {
  return (dispatch, getState) => {
    // 1. Dispatch loading action
    dispatch({ type: 'FETCH_TODOS_REQUEST' });

    // 2. Get current state (optional)
    const currentState = getState();

    // 3. Async operation
    axios.get('/api/todos')
      .then(response => {
        // 4. Dispatch success action
        dispatch({
          type: 'FETCH_TODOS_SUCCESS',
          payload: response.data
        });
      })
      .catch(error => {
        // 5. Dispatch error action
        dispatch({
          type: 'FETCH_TODOS_ERROR',
          payload: error.message
        });
      });
  };
};
```

---

## 6. Error Handling dan Troubleshooting

### Error 1: Could not find declaration file for 'react-redux'

**Problem:**
```
TS7016: Could not find a declaration file for module 'react-redux'
```

**Solution:**
```bash
npm install @types/react-redux
```

**Cek jika sudah solved:**
- Command+Click pada `import { Provider } from 'react-redux'`
- Seharusnya membuka file definisi types

### Error 2: Could not find declaration file for 'redux-thunk'

**Problem:**
```
TS7016: Could not find a declaration file for module 'redux-thunk'
```

**Solution:**
Seharusnya tidak perlu install types - `redux-thunk` sudah include types.

Jika tetap error, coba:
```bash
npm install --save-dev @types/redux-thunk
```

### Error 3: "Expected at least one reducer"

**Problem:**
```
Error: Expected at least one reducer
```

**Solution:**
```typescript
// ❌ Wrong: combineReducers dengan object kosong
export const reducers = combineReducers({});

// ✅ Correct: Minimal satu reducer
export const reducers = combineReducers({
  dummy: (state = {}) => state
});
```

### Error 4: Store not provided

**Problem:**
Component tidak bisa access Redux store

**Solution:**
```typescript
// ❌ Wrong: Tanpa Provider
ReactDOM.render(<App />, root);

// ✅ Correct: Dengan Provider
ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  root
);
```

---

## 7. Type Definitions Reference

### 7.1 Cara Mengecek Type Definitions

**Method 1: Command+Click (Mac) / Ctrl+Click (Windows)**
```typescript
import { Provider } from 'react-redux';
// Command+Click pada 'react-redux'
// → Jika membuka .d.ts file → Types included
// → Jika error → Types not included
```

**Method 2: Check node_modules/@types**
```bash
ls node_modules/@types
# Cek apakah ada folder untuk library tersebut
```

**Method 3: TypeScript Error**
```typescript
// Jika muncul error seperti ini:
// "Could not find declaration file for 'library-name'"
// → Berarti types tidak included, must install @types/library-name
```

### 7.2 Common Libraries dengan Type Definitions

| Library | Types Included? | Installation |
|---------|----------------|--------------|
| `react` | ✅ Yes | Built-in |
| `react-dom` | ✅ Yes | Built-in |
| `redux` | ✅ Yes | Built-in |
| `react-redux` | ❌ No | `npm install @types/react-redux` |
| `redux-thunk` | ✅ Yes | Built-in |
| `axios` | ✅ Yes | Built-in |
| `react-router-dom` | ❌ No | `npm install @types/react-router-dom` |

---

## 8. Best Practices

### ✅ DO's (Lakukan)

1. **Install semua dependencies sekaligus**
   ```bash
   npm install redux react-redux axios redux-thunk
   npm install @types/react-redux
   ```

2. **Gunakan combineReducers untuk scalability**
   ```typescript
   export const reducers = combineReducers({
     todos: todosReducer,
     user: userReducer,
     // Bisa tambah lebih banyak reducers
   });
   ```

3. **Wrap App dengan Provider**
   ```typescript
   <Provider store={store}>
     <App />
   </Provider>
   ```

4. **Setup middleware di createStore**
   ```typescript
   const store = createStore(
     reducers,
     applyMiddleware(thunk)
   );
   ```

### ❌ DON'Ts (Hindari)

1. **Jangan lupa install @types untuk libraries yang butuh**
   ```bash
   # ❌ Lupa install types
   npm install react-redux

   # ✅ Ingat install types
   npm install react-redux
   npm install @types/react-redux
   ```

2. **Jangan lupa minimal satu reducer**
   ```typescript
   // ❌ Error: combineReducers butuh minimal satu reducer
   export const reducers = combineReducers({});

   // ✅ Correct: Dummy reducer untuk memulai
   export const reducers = combineReducers({
     dummy: (state = {}) => state
   });
   ```

3. **Jangan render App tanpa Provider**
   ```typescript
   // ❌ Wrong
   ReactDOM.render(<App />, root);

   // ✅ Correct
   ReactDOM.render(
     <Provider store={store}><App /></Provider>,
     root
   );
   ```

---

## 9. Comparison: JavaScript vs TypeScript Redux Setup

### JavaScript Redux Setup

```javascript
// index.js
import { createStore, applyMiddleware } from 'redux';
import { Provider } from 'react-redux';
import thunk from 'redux-thunk';
import { reducers } from './reducers';
import { App } from './components';

const store = createStore(
  reducers,
  applyMiddleware(thunk)
);

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

### TypeScript Redux Setup

```typescript
// index.tsx
import { createStore, applyMiddleware } from 'redux';
import { Provider } from 'react-redux';  // Type definitions needed!
import thunk from 'redux-thunk';
import { reducers } from './reducers';
import { App } from './components';

const store = createStore(  // TypeScript tahu types dari reducers
  reducers,
  applyMiddleware(thunk)
);

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')!
);
```

**Perbedaan:**
- TypeScript perlu install `@types/react-redux`
- Memberikan type safety untuk store, reducers, actions
- Better IntelliSense dan error checking

---

## 10. Summary Checklist

Setelah video ini, Anda harus punya:

- [ ] ✅ Dependencies installed:
  - [ ] redux
  - [ ] react-redux
  - [ ] axios
  - [ ] redux-thunk
  - [ ] @types/react-redux
- [ ] ✅ Folder structure:
  - [ ] src/components/
  - [ ] src/reducers/
- [ ] ✅ Files created:
  - [ ] src/components/App.tsx
  - [ ] src/reducers/index.ts
- [ ] ✅ Redux setup:
  - [ ] Store created with reducers
  - [ ] Redux thunk middleware applied
  - [ ] Provider wrapping App component
- [ ] ✅ Browser shows "Hi there"
- [ ] ✅ No TypeScript errors
- [ ] ✅ No runtime errors

**Project Structure saat ini:**
```
rrts/
├── src/
│   ├── components/
│   │   └── App.tsx         ✅ Dummy component
│   ├── reducers/
│   │   └── index.ts        ✅ Dummy reducer
│   └── index.tsx           ✅ Redux setup + Provider
├── package.json            ✅ Dependencies installed
└── tsconfig.json
```

**Next Steps:**
Di video berikutnya, kita akan mulai membuat **actual reducers dan actions** dengan TypeScript untuk aplikasi Todo Fetcher! 🚀

---

## 11. Quick Reference Commands

**Install dependencies:**
```bash
npm install redux react-redux axios redux-thunk
npm install @types/react-redux
```

**Create folders:**
```bash
mkdir src/components
mkdir src/reducers
```

**Start development server:**
```bash
npm start
```

**Common file locations:**
- Components: `src/components/`
- Reducers: `src/reducers/`
- Entry point: `src/index.tsx`
- Type definitions: `node_modules/@types/`
