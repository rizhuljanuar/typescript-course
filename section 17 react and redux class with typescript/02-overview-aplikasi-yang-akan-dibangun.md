# Overview: Aplikasi yang Akan Dibangun

## 1. Inti Pembahasan (TL;DR)

Video ini menjelaskan aplikasi sederhana yang akan kita bangun untuk belajar integrasi TypeScript dengan React dan Redux. Aplikasinya adalah **Todo Fetcher** sederhana: ada tombol "Fetch" untuk mengambil data dari API, menampilkan daftar todos, dan bisa menghapus todo dengan klik. Tujuannya bukan membuat aplikasi kompleks, tapi cukup untuk memahami cara kerja TypeScript dengan React dan Redux.

**Catatan Penting:** Instruktur menyebutkan bahwa dokumentasi resmi Redux untuk TypeScript memiliki beberapa rekomendasi yang menurutnya tidak terlalu bagus, jadi kita akan menggunakan pendekatan yang sedikit berbeda (yang menurutnya lebih baik).

---

## 2. Visualisasi Konsep

### Mockup Aplikasi

**State Awal:**
```
┌─────────────────────────────────────┐
│                                     │
│         [FETCH TODOS]               │
│                                     │
│    Klik tombol untuk mengambil data │
│                                     │
└─────────────────────────────────────┘
```

**Saat Loading:**
```
┌─────────────────────────────────────┐
│                                     │
│         [FETCH TODOS]               │
│                                     │
│            Loading...               │
│      ⏳ Mengambil data dari API     │
│                                     │
└─────────────────────────────────────┘
```

**Setelah Data Diterima:**
```
┌─────────────────────────────────────┐
│                                     │
│         [FETCH TODOS]               │
│                                     │
│  Todo List:                         │
│  ┌───────────────────────────────┐  │
│  │ 1. Belajar TypeScript          │  │
│  │ 2. Praktek React + Redux       │  │
│  │ 3. Buat Project Portfolio      │  │
│  │ 4.pelajari Generics            │  │
│  └───────────────────────────────┘  │
│                                     │
│  (Klik todo untuk menghapus)        │
└─────────────────────────────────────┘
```

**Setelah Menghapus Todo:**
```
┌─────────────────────────────────────┐
│                                     │
│         [FETCH TODOS]               │
│                                     │
│  Todo List:                         │
│  ┌───────────────────────────────┐  │
│  │ 1. Belajar TypeScript          │  │
│  │ 3. Buat Project Portfolio      │  │
│  └───────────────────────────────┘  │
│                                     │
│  Todo #2 dan #4 telah dihapus       │
└─────────────────────────────────────┘
```

### Flow Diagram Aplikasi

```
┌──────────────────────────────────────────────────────────────────┐
│                        USER INTERACTION                          │
└──────────────────────────────────────────────────────────────────┘
                              ↓
                    Klik Tombol "FETCH"
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                         REDUX ACTION                             │
│  dispatch({ type: 'FETCH_TODOS_REQUEST' })                      │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                          REDUCER                                 │
│  State: { isLoading: true, data: [] }                          │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                       API CALL                                   │
│  fetch('https://jsonplaceholder.typicode.com/todos')            │
│  (Fake JSON API yang sudah sering digunakan di course ini)      │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                         REDUX ACTION                             │
│  dispatch({ type: 'FETCH_TODOS_SUCCESS', payload: todos })      │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                          REDUCER                                 │
│  State: { isLoading: false, data: [...todos] }                 │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                      RE-RENDER COMPONENT                         │
│  Menampilkan daftar todos                                        │
└──────────────────────────────────────────────────────────────────┘
                              ↓
                    Klik pada Todo Item
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                         REDUX ACTION                             │
│  dispatch({ type: 'DELETE_TODO', payload: todoId })             │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│                          REDUCER                                 │
│  Filter array data, hapus todo dengan ID tersebut               │
└──────────────────────────────────────────────────────────────────┘
```

### Struktur Data TypeScript yang Akan Digunakan

```typescript
// Interface untuk satu Todo item
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// Interface untuk State di Redux Store
interface AppState {
  todos: {
    data: Todo[];
    isLoading: boolean;
    error: string | null;
  };
}

// Action Types yang akan digunakan
type FetchTodosRequestAction = {
  type: 'FETCH_TODOS_REQUEST';
};

type FetchTodosSuccessAction = {
  type: 'FETCH_TODOS_SUCCESS';
  payload: Todo[];
};

type DeleteTodoAction = {
  type: 'DELETE_TODO';
  payload: number; // todo ID
};

// Union Type untuk semua actions
type TodoActions =
  | FetchTodosRequestAction
  | FetchTodosSuccessAction
  | DeleteTodoAction;
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 3.1 Catatan tentang Dokumentasi Redux

Instruktur memberikan **disclaimer penting**:

- Redux documentation memiliki panduan resmi untuk menggunakan Redux dengan TypeScript
- Menurut instruktur, **beberapa rekomendasi di sana tidak terlalu bagus** (not super great)
- Kita akan melakukan banyak hal yang **mirip** dengan panduan tersebut, tapi ada beberapa hal yang akan kita lakukan **secara berbeda** (menurutnya cara yang lebih baik)
- Instruktur tidak ingin menunjuk hal-hal spesifik karena dokumentasi kemungkinan besar akan berubah seiring waktu
- **Saran:** Anda dipersilakan untuk membandingkan dan membedakan (compare and contrast) pendekatan yang berbeda

### 3.2 Tujuan Aplikasi

**Kenapa aplikasi ini SANGAT SEDERHANA?**

- Ingat: Fokus kursus ini adalah **TypeScript**, bukan React dan Redux
- Kita akan menggunakan React dan Redux **hanya cukup** untuk memahami cara bekerja dengan TypeScript
- Aplikasi tidak perlu kompleks - yang penting bisa melihat integrasinya

**Kenapa aplikasi ini COCOK untuk pembelajaran?**

Meskipun sederhana, aplikasi ini **definitely going to fit the bill** (pasti memenuhi kebutuhan) untuk:
- Memahami flow Redux dengan TypeScript
- Melihat bagaimana types mengalir melalui application
- Mempraktekkan type safety di actions, reducers, dan components
- Menghadapi tantangan-tantangan yang sudah dibahas di video sebelumnya

### 3.3 Spesifikasi Fitur Aplikasi

Berikut adalah fitur-fitur yang akan kita bangun:

#### **Fitur 1: Fetch Todos**
- **Trigger:** User klik tombol "Fetch"
- **Action:** membuat request ke API untuk mengambil list todos
- **API Endpoint:** Fake JSON API (sama seperti yang sudah digunakan berkali-kali di course ini)
  ```
  https://jsonplaceholder.typicode.com/todos
  ```
- **Response:** Array of todo objects

#### **Fitur 2: Loading State**
- **Timing:** Selama API request berlangsung
- **Display:** Teks "loading" muncul di layar
- **Purpose:** Memberi feedback ke user bahwa sedang mengambil data

#### **Fitur 3: Display Todos**
- **Timing:** Setelah data berhasil diambil
- **Display:** List todos ditampilkan di screen
- **Data structure:** Setiap todo memiliki id, title, dan completed status

#### **Fitur 4: Delete Todo**
- **Trigger:** User klik pada salah satu todo item
- **Action:** Menghapus todo tersebut dari list
- **Example:** Klik pada "todo 3" → todo 3 dihapus dari list

---

## 4. Bedah Kode & Antisipasi Struktur Project

### Project Structure yang Akan Dibuat

```
section-17-app/
├── public/
├── src/
│   ├── components/
│   │   ├── App.tsx              # Main component
│   │   ├── TodoList.tsx         # Display list of todos
│   │   └── TodoItem.tsx         # Individual todo item
│   ├── redux/
│   │   ├── actionTypes.ts       # Action type constants
│   │   ├── actions.ts           # Action creators
│   │   ├── reducers.ts          # Root reducer
│   │   └── store.ts             # Redux store configuration
│   ├── types/
│   │   └── index.ts             # TypeScript interfaces
│   ├── index.tsx                # Entry point
│   └── react-app-env.d.ts       # React type definitions
├── package.json
├── tsconfig.json
└── README.md
```

### Preview: TypeScript Implementation

#### **Type Definitions (types/index.ts)**
```typescript
export interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

export interface TodosState {
  data: Todo[];
  isLoading: boolean;
  error: string | null;
}
```

#### **Action Types (redux/actionTypes.ts)**
```typescript
export const FETCH_TODOS_REQUEST = 'FETCH_TODOS_REQUEST';
export const FETCH_TODOS_SUCCESS = 'FETCH_TODOS_SUCCESS';
export const DELETE_TODO = 'DELETE_TODO';
```

#### **Action Creators dengan Type Safety (redux/actions.ts)**
```typescript
import { FETCH_TODOS_REQUEST, FETCH_TODOS_SUCCESS, DELETE_TODO } from './actionTypes';
import { Todo } from '../types';

// Action interfaces
export interface FetchTodosRequestAction {
  type: typeof FETCH_TODOS_REQUEST;
}

export interface FetchTodosSuccessAction {
  type: typeof FETCH_TODOS_SUCCESS;
  payload: Todo[];
}

export interface DeleteTodoAction {
  type: typeof DELETE_TODO;
  payload: number; // todo ID
}

// Union type
export type TodoAction =
  | FetchTodosRequestAction
  | FetchTodosSuccessAction
  | DeleteTodoAction;

// Action creators
export const fetchTodosRequest = (): FetchTodosRequestAction => ({
  type: FETCH_TODOS_REQUEST
});

export const fetchTodosSuccess = (todos: Todo[]): FetchTodosSuccessAction => ({
  type: FETCH_TODOS_SUCCESS,
  payload: todos
});

export const deleteTodo = (id: number): DeleteTodoAction => ({
  type: DELETE_TODO,
  payload: id
});
```

#### **Reducer dengan Type Safety (redux/reducers.ts)**
```typescript
import { TodoAction, FETCH_TODOS_REQUEST, FETCH_TODOS_SUCCESS, DELETE_TODO } from './actions';
import { TodosState, Todo } from '../types';

const initialState: TodosState = {
  data: [],
  isLoading: false,
  error: null
};

export const todosReducer = (
  state: TodosState = initialState,
  action: TodoAction
): TodosState => {
  switch (action.type) {
    case FETCH_TODOS_REQUEST:
      return {
        ...state,
        isLoading: true
      };

    case FETCH_TODOS_SUCCESS:
      return {
        ...state,
        isLoading: false,
        data: action.payload, // TypeScript tahu ini adalah Todo[]
        error: null
      };

    case DELETE_TODO:
      return {
        ...state,
        data: state.data.filter((todo: Todo) => todo.id !== action.payload)
      };

    default:
      return state;
  }
};
```

#### **React Component dengan Typed Props (components/TodoList.tsx)**
```typescript
import React from 'react';
import { Todo } from '../types';

interface TodoListProps {
  todos: Todo[];
  onDelete: (id: number) => void;
}

export const TodoList: React.FC<TodoListProps> = ({ todos, onDelete }) => {
  return (
    <ul>
      {todos.map((todo: Todo) => (
        <li key={todo.id} onClick={() => onDelete(todo.id)}>
          {todo.title}
        </li>
      ))}
    </ul>
  );
};
```

---

## 5. Rangkuman Flow Redux + TypeScript untuk Aplikasi Ini

```
1. INITIAL STATE
   └─ Store: { data: [], isLoading: false, error: null }

2. USER CLICKS "FETCH" BUTTON
   └─ Component: dispatch(fetchTodosRequest())

3. REDUCER HANDLES FETCH_TODOS_REQUEST
   └─ Update state: { data: [], isLoading: true, error: null }
   └─ Component re-renders with "Loading..." text

4. API CALL (Async Action)
   └─ fetch('https://jsonplaceholder.typicode.com/todos')
   └─ Wait for response...

5. API RESPONSE SUCCESS
   └─ dispatch(fetchTodosSuccess(todos))

6. REDUCER HANDLES FETCH_TODOS_SUCCESS
   └─ Update state: { data: [...todos], isLoading: false, error: null }
   └─ Component re-renders with todo list

7. USER CLICKS ON TODO ITEM
   └─ Component: dispatch(deleteTodo(todo.id))

8. REDUCER HANDLES DELETE_TODO
   └─ Filter out todo with matching id
   └─ Update state: { data: [remaining todos], isLoading: false, error: null }
   └─ Component re-renders with updated list
```

---

## 6. Persiapan Langkah Selanjutnya

Video ini diakhiri dengan preparasi untuk:

1. **Generate aplikasi** menggunakan Create React App
2. **Setup TypeScript** configuration
3. **Install dependencies** (Redux, React-Redux)
4. **Start building** the application

**Tools yang akan digunakan:**
- Create React App (with TypeScript template)
- Redux (state management)
- React-Redux (React bindings for Redux)
- TypeScript (type safety)

**Next Steps:**
- Generate project dengan `create-react-app`
- Setup Redux store dengan TypeScript
- Implement actions dan reducers
- Create React components dengan typed props
- Connect everything together

Di video berikutnya, kita akan mulai coding! 💻
