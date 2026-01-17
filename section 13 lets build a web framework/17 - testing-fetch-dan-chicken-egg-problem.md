# Testing Fetch Method dan Chicken-and-Egg Problem

## 1. Inti Pembahasan (TL;DR)

Kita melakukan **testing fetch method** yang sudah diimplementasikan. Test membuat user instance dengan ID hardcoded (1), lalu memanggil `user.fetch()` untuk mengambil data dari server. **Chicken-and-egg problem**: Kita butuh ID untuk fetch data, tapi dari mana ID itu berasal? Untuk sekarang kita **hardcode ID** sebagai testing mechanism. Karena `fetch()` tidak return apapun (void), kita gunakan **setTimeout hack** (4 seconds delay) untuk memastikan network request selesai sebelum kita log user data ke console. Verifikasi: user yang awalnya hanya punya ID, setelah fetch memiliki name dan age dari server.

## 2. Visualisasi Konsep (Testing Fetch)

### Test Setup Flow

```
┌─────────────────────────────────────────────────────────────────┐
│              FETCH METHOD TESTING FLOW                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  STEP 1: Create User dengan ID Hardcoded                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const user = new User({ id: 1 });                      │   │
│  │                                                         │   │
│  │  user.data = {                                          │   │
│  │    id: 1    ← Hardcoded!                               │   │
│  │    // name dan age belum ada                           │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 2: Call Fetch Method                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.fetch();                                          │   │
│  │                                                         │   │
│  │  Internal:                                              │   │
│  │  axios.get('http://localhost:3000/users/1')             │   │
│  │    .then(response => {                                  │   │
│  │      this.set(response.data);  ← Update user.data      │   │
│  │    })                                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 3: Network Request ke Server                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Browser Network Tab:                                   │   │
│  │  GET http://localhost:3000/users/1                       │   │
│  │  Status: 200 OK                                         │   │
│  │  Response: { id: 1, name: "my name", age: 20 }          │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 4: User Data Updated (Async!)                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.data = {                                          │   │
│  │    id: 1,                                               │   │
│  │    name: "my name",   ← Diambil dari server!           │   │
│  │    age: 20            ← Diambil dari server!           │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  ⚠️ PROBLEM: Update ini ASYNC!                          │   │
│  │  Console.log langsung setelah fetch() akan kecepatan    │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 5: Verification dengan setTimeout Hack                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  setTimeout(() => {                                     │   │
│  │    console.log(user);                                   │   │
│  │  }, 4000);  ← Tunggu 4 detik                            │   │
│  │                                                         │   │
│  │  Output di console:                                     │   │
│  │  User { data: { id: 1, name: "my name", age: 20 } }    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Chicken-and-Egg Problem Visualization

```
┌─────────────────────────────────────────────────────────────────┐
│            CHICKEN-AND-EGG PROBLEM                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  THE DILEMMA:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ❓ Question: Bagaimana user mendapatkan ID?            │   │
│  │                                                         │   │
│  │  1. Untuk fetch user, butuh ID                          │   │
│  │     fetch() butuh this.get('id')                        │   │
│  │                                                         │   │
│  │  2. Untuk dapat ID, user harus di-save dulu             │   │
│  │     save() → server generate ID                         │   │
│  │                                                         │   │
│  │  3. Tapi untuk save, user harus sudah ada data         │   │
│  │     new User({ name: 'Budi', age: 25 })                 │   │
│  │                                                         │   │
│  │  4. Lalu bagaimana fetch user yang sudah disave?       │   │
│  │     User harus punya ID dulu...                         │   │
│  │     Tapi ID dari mana? 🤔                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  TEMPORARY SOLUTION (Current Testing):                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const user = new User({ id: 1 });  ← HARDCODED ID!     │   │
│  │  user.fetch();                                          │   │
│  │                                                         │   │
│  │  Asumsi: User dengan id=1 sudah ada di server          │   │
│  │  (dibuat manual via axios.post sebelumnya)             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  REAL SOLUTION (Coming Soon):                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Static fetch method:                                   │   │
│  │  User.fetch(id)  ← Pass ID sebagai argument!           │   │
│  │                                                         │   │
│  │  Atau:                                                  │   │
│  │  1. Buat user baru: new User({ name: 'Budi' })         │   │
│  │  2. Save user: user.save()  → Server generate ID       │   │
│  │  3. Fetch user: user.fetch()  → Update data            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow dari Constructor ke Fetch

```
┌─────────────────────────────────────────────────────────────────┐
│            DATA FLOW: CONSTRUCTOR → FETCH                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  STEP 1: Constructor Receives Initial Data                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const user = new User({ id: 1 });                      │   │
│  │                 └─────┬─────┘                            │   │
│  │                       └─ Argument passed to constructor  │   │
│  │                                                         │   │
│  │  constructor(private data: UserProps) {                │   │
│  │    // data = { id: 1 }                                 │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  Result:                                                │   │
│  │  this.data = { id: 1 }                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 2: get() Method Accesses data                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  fetch() {                                              │   │
│  │    const id = this.get('id');                           │   │
│  │                 └───┬────┘                               │   │
│  │                     └─ Calls get method                 │   │
│  │                                                         │   │
│  │  get(propName: string): number | string {              │   │
│  │    return this.data[propName];  ← Access private data  │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  Result: id = 1                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 3: ID Used in Axios Request                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  axios.get(`http://localhost:3000/users/${id}`)         │   │
│  │                                                 ──┬──   │   │
│  │                                                   └─ ID = 1│   │
│  │                                                         │   │
│  │  Actual URL: "http://localhost:3000/users/1"           │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  STEP 4: Response Updates User Data                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  .then((response) => {                                  │   │
│  │    this.set(response.data);                            │   │
│  │  })                                                     │   │
│  │                                                         │   │
│  │  response.data = { id: 1, name: "my name", age: 20 }   │   │
│  │                                                         │   │
│  │  set(update) {                                          │   │
│  │    Object.assign(this.data, update);                   │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  Result:                                                │   │
│  │  this.data = {                                          │   │
│  │    id: 1,                                               │   │
│  │    name: "my name",                                     │   │
│  │    age: 20                                              │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### setTimeout Hack Explanation

```
┌─────────────────────────────────────────────────────────────────┐
│            SETTIMEOUT HACK FOR ASYNC TESTING                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PROBLEM: Async Operation                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.fetch();  ← Async operation!                      │   │
│  │  console.log(user);  ← Executed IMMEDIATELY!            │   │
│  │                                                         │   │
│  │  Timeline:                                             │   │
│  │  0ms    : fetch() called                               │   │
│  │  0ms    : console.log(user) executed ❌                 │   │
│  │  500ms  : Network request completes                    │   │
│  │  500ms  : this.set(response.data) called ✅             │   │
│  │                                                         │   │
│  │  Problem: console.log kecepatan 500ms!                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  SOLUTION: setTimeout Hack                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  user.fetch();                                          │   │
│  │  setTimeout(() => {                                     │   │
│  │    console.log(user);  ← Delayed execution!             │   │
│  │  }, 4000);  ← 4 seconds delay                           │   │
│  │                                                         │   │
│  │  Timeline:                                             │   │
│  │  0ms    : fetch() called                               │   │
│  │  500ms  : Network request completes                    │   │
│  │  500ms  : this.set(response.data) called               │   │
│  │  4000ms : setTimeout callback executes ✅               │   │
│  │  4000ms : console.log(user) shows updated data ✅       │   │
│  │                                                         │   │
│  │  Solution: Log setelah network request selesai!        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  INSTRUKTOR MENYEBUT:                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  "this is going to be a total hack"                     │   │
│  │  "but we could set up a set timeout"                    │   │
│  │                                                         │   │
│  │  Kenapa "hack"?                                         │   │
│  │  - Bukan production-ready solution                     │   │
│  │  - Fixed delay (4 seconds) arbitrary                    │   │
│  │  - Tidak menunggu actual completion                     │   │
│  │  - Hanya untuk testing/verification                    │   │
│  │  - Better solution: Promises/async-await (coming soon) │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🧪 **Langkah 1: Setup Test di index.ts**

Instruktur memulai dengan membuat test code:

```typescript
// src/index.ts
import { User } from './models/User';

// Create user dengan ID hardcoded
const user = new User({ id: 1 });

// Fetch data dari server
user.fetch();
```

**Instruktur menjelaskan:**
> "The last thing we have to do to actually test this out is make sure that we can eventually assign an instance of a user, an ID"
> "Because it's that ID that's going to actually tie a model or an instance of a user to some record on our back end server"

**Kenapa Hardcoded ID?**
- Untuk testing purposes
- Mengasumsikan user dengan ID=1 sudah ada di server
- Temporary solution untuk chicken-and-egg problem

### 🐔 **Langkah 2: Chicken-and-Egg Problem**

Instruktur mengidentifikasi problem fundamental:

**The Dilemma:**
```typescript
// Masalah 1: Fetch butuh ID
fetch() {
  const id = this.get('id');  // Butuh ID!
  axios.get(`/users/${id}`);
}

// Masalah 2: ID dari mana?
const user = new User({ id: 1 });  // Hardcoded?
// Atau dari server setelah save?

// Masalah 3: Tapi untuk save, butuh data dulu
const newUser = new User({ name: 'Budi', age: 25 });
newUser.save();  // Ini akan generate ID

// Masalah 4: Terus bagaimana fetch user yang sudah disave?
// User harus punya ID... tapi ID dari mana? 🤔
```

**Instruktur menjelaskan:**
> "You might notice this kind of introduces a chicken and the egg problem with our application"
> "We are saying, Oh yeah, you can't fetch information about a user until it has an ID"
> "But then simultaneously you kind of ask yourself, how are we going to know what ID to put in here?"

**Temporary Solution:**
> "For right now, I just want to make sure that we can hard code or just basically throw in an ID on a user"
> "And then have our user instance right here, use that ID to actually make a request and fetch some information"

**Real Solution (Preview):**
- Static `User.fetch(id)` method
- Atau: create → save → fetch flow

### 🔄 **Langkah 3: Data Flow dari Constructor**

Instruktur menjelaskan bagaimana ID "flows through" ke fetch:

**Constructor:**
```typescript
const user = new User({ id: 1 });

// Di dalam class:
constructor(private data: UserProps) {
  // this.data = { id: 1 }
}
```

**Fetch Accesses ID:**
```typescript
fetch() {
  const id = this.get('id');  // 1
  
  get(propName: string) {
    return this.data[propName];  // this.data['id'] = 1
  }
}
```

**Instruktur menjelaskan:**
> "We are only able to pass in an ID here now"
> "Because remember, inside of our constructor of user, we are taking in that entire first argument and assigning it to the data property"
> "So our data property is going to have that ID"
> "And then down inside that request that we just authored right here, when we made the request, we said, Oh yeah, look at the data property essentially through the get method and get that ID"

> "So the idea is now like kind of being passed through all the way here to fetch"

### ⚠️ **Langkah 4: Issue dengan Return Value**

Instruktur mengidentifikasi limitation saat ini:

```typescript
fetch(): void {
  axios.get(url)
    .then((response) => {
      this.set(response.data);
    });
  // ❌ Tidak return apapun!
}
```

**Problem:**
```typescript
user.fetch();
// Bagaimana kita tahu fetch selesai?
// Bagaimana kita dapat data yang di-fetch?
console.log(user);  // Kecepatan, data belum di-update!
```

**Instruktur menjelaskan:**
> "We don't really have any mechanism yet to kind of get a notice of whenever we successfully fetch data"
> "Remember, inside of Fetch, we are not returning anything. We're not returning this promise right here"
> "So we don't really have any good way of saying, hey, we've just fetch some data about a user and here it is"

> "We could, of course add in a console log to this thing, but as far as our index file goes, we don't really have anything or any mechanism to get some notice of when fetch has been successfully completed"

> "So obviously, that's kind of a shortcoming that we're going to have to deal with in a little bit"

**Temporary Workaround:**
- Lihat network request log
- Pastikan request ke `/users/1` dibuat
- Verify response OK

### 🕐 **Langkah 5: setTimeout Hack untuk Testing**

Instruktur menggunakan setTimeout sebagai workaround:

```typescript
const user = new User({ id: 1 });
user.fetch();

// Hack untuk testing
setTimeout(() => {
  console.log(user);
}, 4000);  // Tunggu 4 seconds
```

**Instruktur menyebut ini:**
> "This is going to be a total hack"
> "But we could set up a set timeout"

**Kenapa 4 seconds?**
- Arbitrary number yang cukup lama
- Memastikan network request selesai
- Memberi waktu untuk server response

**Timeline:**
```
0ms    : user.fetch() called
0ms    : axios.get() starts network request
~500ms : Server responds
~500ms : this.set(response.data) updates user
4000ms : setTimeout callback executes
4000ms : console.log(user) shows updated data ✅
```

### ✅ **Langkah 6: Verification di Browser**

Instruktur menjalankan test dan melihat hasil:

**Network Tab:**
```
GET http://localhost:3000/users/1
Status: 200 OK
Response: { id: 1, name: "my name", age: 20 }
```

**Console Output (setelah 4 detik):**
```javascript
User {
  data: {
    id: 1,
    name: "my name",  ← Diambil dari server!
    age: 20           ← Diambil dari server!
  }
}
```

**Instruktur menjelaskan significance:**
> "When we created our user model back over here, we didn't provide it a name or an age"
> "The name and the age was extracted or essentially obtained by the user model itself by just using that ID and calling fetch"

**Before Fetch:**
```typescript
user.data = { id: 1 }
// name dan age undefined
```

**After Fetch:**
```typescript
user.data = {
  id: 1,
  name: "my name",
  age: 20
}
// Data lengkap dari server!
```

### 📊 **Langkah 7: Network Request Verification**

Instruktur menunjukkan cara verify di browser:

**Steps:**
1. Buka Chrome DevTools
2. Pergi ke Network tab
3. Refresh page
4. Cari request `GET /users/1`
5. Verify status dan response

**Expected:**
- Method: GET
- URL: `http://localhost:3000/users/1`
- Status: 200 OK
- Response: User object dengan name dan age

## 4. Bedah Kode & Implementation

### Complete Test Code

```typescript
// src/index.ts
import { User } from './models/User';

// STEP 1: Create user dengan hardcoded ID
const user = new User({ id: 1 });
// user.data = { id: 1 }  ← Belum ada name/age

// STEP 2: Fetch data dari server
user.fetch();
// Ini akan:
// 1. Buat request ke GET /users/1
// 2. Dapat response: { id: 1, name: "my name", age: 20 }
// 3. Update this.data dengan response.data

// STEP 3: Verify dengan setTimeout hack
setTimeout(() => {
  console.log('User after fetch:', user);
  // Output: User { data: { id: 1, name: "my name", age: 20 } }
}, 4000);
```

### Chicken-and-Egg Problem Solutions

```typescript
// SOLUTION 1: Hardcoded ID (Current Testing)
const user = new User({ id: 1 });
user.fetch();

// SOLUTION 2: Static Fetch Method (Better, coming soon)
class User {
  static fetch(id: number): User {
    // Create user dengan ID
    const user = new User({ id });
    // Fetch data
    user.fetch();
    return user;
  }
}

const user = User.fetch(1);  ← Clean!

// SOLUTION 3: Create → Save → Fetch Flow
const user = new User({ name: 'Budi', age: 25 });
user.save();  // Create user, dapat ID
// user.data = { id: 1, name: 'Budi', age: 25 }
user.fetch();  // Refresh data dari server

// SOLUTION 4: Build with ID directly
const user = new User({ id: 1, name: 'Initial', age: 0 });
user.fetch();  // Update dengan data server
```

### setTimeout Hack Variations

```typescript
// VARIATION 1: Fixed timeout (instruktur's approach)
setTimeout(() => {
  console.log(user);
}, 4000);

// VARIATION 2: Shorter timeout (if network fast)
setTimeout(() => {
  console.log(user);
}, 1000);

// VARIATION 3: Chained operations
user.fetch();
setTimeout(() => {
  console.log('Name:', user.get('name'));
  console.log('Age:', user.get('age'));
}, 2000);

// VARIATION 4: Multiple verifications
setTimeout(() => {
  console.log('Verification 1:', user);
}, 2000);

setTimeout(() => {
  console.log('Verification 2:', user);
}, 4000);

// ⚠️ All these are HACKS!
// Better solution: async/await (coming in future videos)
```

### Testing Different Scenarios

```typescript
// TEST 1: Fetch existing user
const user1 = new User({ id: 1 });
user1.fetch();
setTimeout(() => console.log('User 1:', user1), 3000);

// TEST 2: Fetch non-existent user
const user2 = new User({ id: 999 });
user2.fetch();
setTimeout(() => console.log('User 999:', user2), 3000);
// Response: 404 Not Found (will need error handling)

// TEST 3: Multiple fetches
const user3 = new User({ id: 1 });
user3.fetch();
user3.fetch();  // Fetch lagi
setTimeout(() => console.log('Double fetch:', user3), 3000);

// TEST 4: Fetch then modify
const user4 = new User({ id: 1 });
user4.fetch();
setTimeout(() => {
  console.log('Before modify:', user4.get('name'));
  user4.set({ name: 'Modified' });
  console.log('After modify:', user4.get('name'));
}, 3000);
```

### Data State Changes

```typescript
// STATE 1: Initial Creation
const user = new User({ id: 1 });
console.log(user.data);  // { id: 1 }

// STATE 2: Fetch In Progress
user.fetch();
console.log(user.data);  // { id: 1 } (still old data!)

// STATE 3: Fetch Completed (async)
setTimeout(() => {
  console.log(user.data);
  // { id: 1, name: "my name", age: 20 }
}, 4000);
```

### Constructor Flow Deep Dive

```typescript
// WHEN WE DO THIS:
const user = new User({ id: 1 });

// HERE'S WHAT HAPPENS:

// 1. Object literal created
const arg = { id: 1 };

// 2. Passed to constructor
constructor(private data: UserProps) {
  // Parameter 'data' receives { id: 1 }
}

// 3. TypeScript's parameter properties
// 'private data' means:
//   - Create private property 'data'
//   - Initialize it with argument value
// Equivalent to:
class User {
  private data: UserProps;
  constructor(data: UserProps) {
    this.data = data;  // { id: 1 }
  }
}

// 4. Result: this.data = { id: 1 }

// 5. When fetch() is called:
fetch() {
  const id = this.get('id');  // Calls get method
}

get(propName: string) {
  return this.data[propName];  // this.data['id'] = 1
}

// 6. id = 1, used in axios.get()
```

### Network Request Timeline

```
┌─────────────────────────────────────────────────────────────────┐
│            DETAILED NETWORK REQUEST TIMELINE                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  T = 0ms: Code Execution                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  const user = new User({ id: 1 });                      │   │
│  │  user.fetch();                                          │   │
│  │                                                         │   │
│  │  fetch() internal:                                     │   │
│  │  const id = this.get('id');  → id = 1                 │   │
│  │  const url = `http://localhost:3000/users/${id}`;      │   │
│  │  axios.get(url);  ← Returns Promise                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  T = 0-100ms: Request Preparation                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - Browser membuat HTTP GET request                     │   │
│  │  - Headers: Content-Type, etc.                          │   │
│  │  - URL: http://localhost:3000/users/1                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  T = ~100ms: Network Transmission                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - Request dikirim ke localhost:3000                    │   │
│  │  - JSON Server menerima request                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  T = ~100-300ms: Server Processing                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - JSON Server parses request                           │   │
│  │  - Looks up user with id=1 in db.json                   │   │
│  │  - Finds: { id: 1, name: "my name", age: 20 }          │   │
│  │  - Serializes to JSON                                   │   │
│  │  - Prepares response (200 OK)                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  T = ~300-500ms: Response Transmission                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - Server sends response back                           │   │
│  │  - Browser receives response                            │   │
│  │  - Axios wraps response in AxiosResponse object         │   │
│  │  - .then() callback triggered                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  T = ~500ms: Data Update                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  .then((response) => {                                  │   │
│  │    this.set(response.data);                            │   │
│  │  })                                                     │   │
│  │                                                         │   │
│  │  response.data = { id: 1, name: "my name", age: 20 }   │   │
│  │  this.data updated via Object.assign()                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  T = 4000ms: setTimeout Callback                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  setTimeout(() => {                                     │   │
│  │    console.log(user);  ← NOW shows updated data!        │   │
│  │  }, 4000);  ← Callback executes                        │   │
│  │                                                         │   │
│  │  Output: User { data: { id: 1, name: "my name", ... }} │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📋 Summary: Testing Fetch Method

1. ✅ **Test Setup Dibuat:**
   - Create user dengan hardcoded ID
   - Call fetch() method
   - Verify dengan setTimeout

2. ✅ **Chicken-and-Egg Problem Diidentifikasi:**
   - Fetch butuh ID
   - Tapi ID dari mana?
   - Temporary solution: hardcoded ID
   - Real solution coming: static fetch / create-save-fetch flow

3. ✅ **Data Flow Dimengerti:**
   - Constructor stores ID in data property
   - get() method accesses data
   - fetch() uses ID to build URL
   - Response updates user data

4. ✅ **setTimeout Hack Digunakan:**
   - Temporary testing mechanism
   - Tunggu 4 seconds untuk async completion
   - Verify data ter-update
   - Bukan production solution

5. ✅ **Verification Berhasil:**
   - Network request ke /users/1
   - Response 200 OK
   - User data updated dari server
   - Name dan age populated

---

## 🎯 Next Steps

Fetch method sudah bekerja! Selanjutnya:
- Implement `save()` method
- Handle POST (create) vs PUT (update)
- Improve return type (Promise instead of void)
- Better async handling (async/await)

**Next Up:** Implementasi Save Method! 💾🔄
