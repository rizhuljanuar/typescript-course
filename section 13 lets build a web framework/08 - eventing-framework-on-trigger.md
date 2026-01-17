# Eventing Framework: On dan Trigger Methods

## 1. Inti Pembahasan (TL;DR)

Kita masuk ke **Function 2: Change Notification**. Untuk membuat aplikasi bisa bereaksi saat data user berubah, kita akan membangun **mini eventing framework** dengan dua methods: `on(eventName, callback)` untuk mendaftarkan event listener, dan `trigger(eventName)` untuk menjalankan semua callback yang terdaftar saat event terjadi. Konsepnya mirip dengan DOM event listeners (`addEventListener`), tapi karena kita membangun framework sendiri, kita harus mengimplementasikan mekanisme event-nya sendiri dari nol.

## 2. Visualisasi Konsep (Eventing System)

### DOM Events vs Custom Events

```
┌─────────────────────────────────────────────────────────────────┐
│              DOM EVENTS (Browser Built-in)                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  const button = document.querySelector('button');               │
│                                                                  │
│  button.addEventListener('click', () => {                       │
│    console.log('Button clicked!');                              │
│  });                                                            │
│                                                                  │
│  ┌───────────┐                                                   │
│  │  BROWSER  │  ┌──────────────────────────────────────────┐  │
│  │           │  │ 1. User clicks button                     │  │
│  │           │  │ 2. Browser detects 'click' event          │  │
│  │           │  │ 3. Browser invokes registered callbacks   │  │
│  │           │  │ 4. console.log('Button clicked!') runs    │  │
│  └───────────┘  └──────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│              CUSTOM EVENTS (Our Framework)                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  const user = new User({ name: 'John' });                       │
│                                                                  │
│  user.on('change', () => {                                      │
│    console.log('User data changed!');                           │
│  });                                                            │
│                                                                  │
│  ┌───────────────┐                                               │
│  │ OUR FRAMEWORK │  ┌────────────────────────────────────────┐│
│  │               │  │ 1. user.set({ name: 'Jane' })          ││
│  │               │  │ 2. Framework detects data change        ││
│  │               │  │ 3. Framework calls trigger('change')    ││
│  │               │  │ 4. All 'change' callbacks run           ││
│  │               │  │ 5. console.log('User data changed!')    ││
│  └───────────────┘  └────────────────────────────────────────┘│
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Eventing System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                  EVENTING SYSTEM DESIGN                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  STEP 1: Register Event Listeners                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.on('change', callback1);  ← Register listener #1   │   │
│  │  user.on('change', callback2);  ← Register listener #2   │   │
│  │  user.on('save', callback3);     ← Register listener #3   │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 2: Event Storage                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  events = {                                              │   │
│  │    'change': [callback1, callback2],  ← Array of funcs   │   │
│  │    'save': [callback3]                     ← Array        │   │
│  │  }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 3: Trigger Event                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.trigger('change');                                 │   │
│  │                                                          │   │
│  │  Framework executes:                                     │   │
│  │    callback1();  ← "User data changed!"                 │   │
│  │    callback2();  ← "Update UI!"                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### On vs Trigger Comparison

| Aspect | `on()` Method | `trigger()` Method |
|--------|--------------|-------------------|
| **Purpose** | Register event listener | Execute all registered listeners |
| **When Called** | Setup phase (before event) | When event occurs |
| **Parameters** | Event name + callback function | Event name (+ data) |
| **Return** | void (just registers) | void (just executes) |
| **Analogy** | Subscribing to newsletter | Sending newsletter to subscribers |
| **Example** | `user.on('change', callback)` | `user.trigger('change')` |

### Event Flow: Data Change → UI Update

```
┌─────────────────────────────────────────────────────────────────┐
│           COMPLETE EVENT FLOW EXAMPLE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. SETUP PHASE                                                 │
│     ┌──────────────────────────────────────────────────────┐   │
│     │ const user = new User({ name: 'John' });             │   │
│     │                                                       │   │
│     │ // Register event listener                           │   │
│     │ user.on('change', () => {                            │   │
│     │   console.log('Data changed!');                      │   │
│     │   updateUI();  // Hypothetical function              │   │
│     │ });                                                  │   │
│     └──────────────────────────────────────────────────────┘   │
│                                                                  │
│  2. USER ACTION                                                 │
│     ┌──────────────────────────────────────────────────────┐   │
│     │ // User changes data                                 │   │
│     │ user.set({ name: 'Jane' });                          │   │
│     └──────────────────────────────────────────────────────┘   │
│                                                                  │
│  3. FRAMEWORK DETECTS CHANGE                                     │
│     ┌──────────────────────────────────────────────────────┐   │
│     │ // Inside set() method                               │   │
│     │ Object.assign(this.data, update);                    │   │
│     │                                                       │   │
│     │ // Trigger event!                                    │   │
│     │ this.trigger('change');  ← Notify listeners         │   │
│     └──────────────────────────────────────────────────────┘   │
│                                                                  │
│  4. CALLBACKS EXECUTED                                           │
│     ┌──────────────────────────────────────────────────────┐   │
│     │ // All 'change' callbacks run:                       │   │
│     │ console.log('Data changed!');  ← Runs!              │   │
│     │ updateUI();                  ← Runs!                │   │
│     └──────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Tujuan Eventing Framework**

Instruktur menjelaskan tujuan dari Function 2:

> "Make sure that whenever we change something about our user, we can notify other parts of our application"

**Problem yang Ingin Diselesaikan:**
- Saat data user berubah, bagian lain aplikasi perlu tahu
- Contoh: UI perlu di-update saat name berubah
- Kita butuh sistem notification yang terorganisir

### 📡 **Konsep Eventing di JavaScript**

Instruktur menjelaskan konsep eventing dengan contoh DOM:

```javascript
// DOM Event Example
document.body.addEventListener('click', () => {
  console.log('hi there');
});
```

**Breakdown:**
- `addEventListener` - Mendaftarkan event listener
- `'click'` - Nama event yang didengarkan
- `() => { console.log('hi there'); }` - Callback function
- Browser yang memanggil callback saat event terjadi

**Analogi:**
```
addEventListener = Subscribe to event
Click event       = Event yang terjadi
Callback          = Action yang dilakukan saat event terjadi
Browser           = Event manager yang menjalankan semuanya
```

### 🔧 **Custom Eventing Framework**

Instruktur memperkenalkan sistem custom kita:

**Method 1: `on()`**
```typescript
user.on('change', () => {
  console.log('Something changed!');
});
```

**Mirip dengan:**
```typescript
// DOM
element.addEventListener('click', callback);

// Custom Framework
user.on('change', callback);
```

**Perbedaan Nama:**
- `addEventListener` → `on`
- Lebih pendek dan clean
- Konsepnya sama

### ⚡ **Perbedaan Kunci: Browser vs Framework**

**DOM Events (Browser):**
```javascript
// Browser punya built-in event system
button.addEventListener('click', callback);

// Browser yang:
// 1. Mendetect click
// 2. Memanggil semua callbacks yang terdaftar
// 3. Kita tidak perlu implementasi sendiri
```

**Custom Events (Framework):**
```typescript
// Framework kita TIDAK punya built-in system
user.on('change', callback);

// Kita yang harus:
// 1. Mendetect data change
// 2. Memanggil semua callbacks yang terdaftar
// 3. Implementasi sendiri trigger mechanism
```

**Instruktur menekankan:**
> "You and I have to build in the actual ability to say, Oh, something just happened"

### 🔥 **Method 2: `trigger()`**

Instruktur memperkenalkan method kedua:

```typescript
user.trigger('change');
```

**Fungsi:**
- Menjalankan semua callback functions yang terdaftar
- Dipanggil saat event terjadi
- Kita yang memanggilnya secara manual

**Alur Lengkap:**
```typescript
// 1. Register listener
user.on('change', () => {
  console.log('Data changed!');
});

// 2. Saat data berubah, trigger event
user.set({ name: 'Jane' });  // Di dalam set(), kita panggil:
                              // this.trigger('change');

// 3. Output: "Data changed!"
```

### 🎨 **Usage Example Lengkap**

Instruktur memberi gambaran usage:

```typescript
// Setup
const user = new User({ name: 'John', age: 25 });

// Register multiple listeners untuk 'change' event
user.on('change', () => {
  console.log('Data changed!');
});

user.on('change', () => {
  updateUI();  // Hypothetical function
});

// Saat data berubah
user.set({ name: 'Jane' });
// Trigger('change') dipanggil
// Kedua callbacks di atas dijalankan
```

### 📊 **Event Storage (Mental Model)**

Instruktur menjelaskan storage mechanism (konsep):

```typescript
// Di dalam User class, kita akan butuh storage untuk events:
events = {
  'change': [callback1, callback2, callback3],
  'save': [callback4, callback5],
  'fetch': [callback6]
}

// Saat on() dipanggil:
on('change', newCallback) {
  events['change'].push(newCallback);
}

// Saat trigger() dipanggil:
trigger('change') {
  events['change'].forEach(callback => callback());
}
```

### 🎯 **Tujuan Akhir**

Instruktur merangkum goal:

> "The entire goal of On and Trigger is going to make sure that other parts of our application can react to some changes in our user data"

**Benefits:**
1. **Decoupling:** UI tidak perlu tahu kapan data berubah
2. **Reactive:** Otomatis bereaksi saat perubahan terjadi
3. **Flexible:** Bisa daftarkan multiple listeners
4. **Maintainable:** Centralized event handling

## 4. Bedah Konsep & Architecture

### Event System Requirements

```typescript
// User class akan memiliki:
class User {
  // Storage untuk events
  private events: { [key: string]: Callback[] } = {};

  // Register event listener
  on(eventName: string, callback: Callback): void {
    // Implementation di next video
  }

  // Trigger event
  trigger(eventName: string): void {
    // Implementation di next video
  }

  // Update data dan trigger event
  set(update: UserProps): void {
    Object.assign(this.data, update);
    this.trigger('change');  // ← Notify listeners!
  }
}
```

### Event Naming Convention

```typescript
// Event names yang akan kita gunakan:
user.on('change', callback);  // Saat data berubah
user.on('save', callback);    // Saat data disimpan ke server
user.on('fetch', callback);   // Saat data diambil dari server

// Event names adalah string - bebas mau pakai nama apa
// Tapi best practice: gunakan nama yang descriptive
```

### Callback Function Signature

```typescript
// Callback untuk event 'change'
type Callback = () => void;

// Atau bisa juga dengan data:
type Callback = (data?: any) => void;

// Usage:
user.on('change', (data) => {
  console.log('Changed:', data);
});

user.trigger('change', { changedProp: 'name' });
```

### Comparison: Push vs Pull Model

```
┌─────────────────────────────────────────────────────────────────┐
│              PUSH MODEL (Events) - Kita gunakan                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Data changed → Framework PUSHES notification → UI updates      │
│                                                                  │
│  ✅ Proactive                                                    │
│  ✅ Automatic                                                    │
│  ✅ Real-time                                                    │
│  ✅ Decoupled                                                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│              PULL MODEL (Polling) - Tidak kita gunakan          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  UI periodically CHECKS → Data changed? → UI updates            │
│                                                                  │
│  ❌ Reactive                                                    │
│  ❌ Manual checking                                             │
│  ❌ Delayed                                                     │
│  ❌ Coupled                                                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📋 Summary: Eventing Framework Introduction

1. **Tujuan:**
   - Notify aplikasi saat data user berubah
   - Enable reactive UI updates
   - Decouple data dari presentation

2. **Dua Methods Utama:**
   - `on(eventName, callback)` - Register listener
   - `trigger(eventName)` - Execute listeners

3. **Konsep:**
   - Mirip dengan DOM event listeners
   - Tapi kita implementasi sendiri
   - Kita yang memanggil `trigger()` saat event terjadi

4. **Usage Pattern:**
   ```typescript
   user.on('change', callback);  // Register
   user.set({ name: 'Jane' });    // Change data
   // trigger('change') dipanggil otomatis
   ```

---

## 🎯 Next Steps

Kita sudah pahami konsep eventing framework. Selanjutnya:
- Implement `on()` method
- Implement `trigger()` method
- Integrasikan dengan `set()` method
- Test dengan real code

**Next Up:** Implementasi Eventing Framework - Coding Time! ⚡
