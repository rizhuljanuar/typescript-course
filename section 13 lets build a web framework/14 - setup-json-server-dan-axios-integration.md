# Setup JSON Server dan Axios: Backend Communication

## 1. Inti Pembahasan (TL;DR)

Kita menambahkan **backend server capability** untuk User class agar bisa **save** dan **fetch** data user. **JSON Server** adalah package yang akan kita gunakan - ini adalah fake REST API yang menyimpan data ke file JSON biasa (`db.json`). **Axios** adalah HTTP client untuk komunikasi antara User model dan JSON server. Setup yang dibutuhkan: (1) Install JSON Server, (2) Buat `db.json` dengan structure `{ "users": [] }`, (3) Install Axios, (4) Jalankan kedua services: JSON Server di terminal 1 dan Parcel di terminal 2.

## 2. Visualisasi Konsep (Client-Server Architecture)

### Arsitektur Backend Communication

```
┌─────────────────────────────────────────────────────────────────┐
│            CLIENT-SERVER ARCHITECTURE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────┐              ┌──────────────────┐        │
│  │   BROWSER        │              │   TERMINAL        │        │
│  │                  │              │                  │        │
│  │  ┌────────────┐  │              │  ┌────────────┐  │        │
│  │  │   Parcel   │  │              │  │JSON Server  │  │        │
│  │  │  (Port:    │  │              │  │  (Port:     │  │        │
│  │  │   1234)    │  │              │  │   3000)     │  │        │
│  │  └──────┬─────┘  │              │  └──────┬───────┘  │        │
│  │         │         │              │         │          │        │
│  │  ┌──────▼─────┐  │              │  ┌──────▼───────┐  │        │
│  │  │ User Class │  │              │  │   db.json    │  │        │
│  │  │   (Model)  │  │              │  │  (Database)  │  │        │
│  │  └──────┬─────┘  │              │  └──────────────┘  │        │
│  │         │         │              │                  │        │
│  │  ┌──────▼─────┐  │              │                  │        │
│  │  │   Axios    │  │              │                  │        │
│  │  │ (HTTP Req) │  │              │                  │        │
│  │  └──────┬─────┘  │              │                  │        │
│  └─────────┼────────┘              └──────────────────┘        │
│            │                                                        │
│            └──────────────────────────────────────────────┐       │
│                                                           │       │
│                                                           ▼       │
│                                                  ┌────────────────┐│
│                                                  │  HTTP Request  ││
│                                                  │  (Save/Fetch)  ││
│                                                  └────────────────┘│
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### JSON Server Working Mechanism

```
┌─────────────────────────────────────────────────────────────────┐
│             JSON SERVER: HOW IT WORKS                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CONCEPT: Fake REST API with JSON File Storage                  │
│                                                                  │
│  FILE SYSTEM:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  db.json  ← Acts as "database"                          │   │
│  │  {                                                      │   │
│  │    "users": [                                           │   │
│  │      { "id": 1, "name": "Budi", "age": 25 },           │   │
│  │      { "id": 2, "name": "Ani", "age": 30 }             │   │
│  │    ]                                                    │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  JSON SERVER:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Reads db.json on startup                            │   │
│  │  2. Creates REST API endpoints automatically:           │   │
│  │     GET    /users        → Get all users                │   │
│  │     GET    /users/1      → Get user with id=1           │   │
│  │     POST   /users        → Create new user              │   │
│  │     PUT    /users/1      → Update user id=1             │   │
│  │     DELETE /users/1      → Delete user id=1             │   │
│  │  3. Auto-updates db.json when data changes              │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  HTTP REQUESTS:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  axios.post('/users', userData)                         │   │
│  │    → JSON Server adds to db.json                        │   │
│  │                                                         │   │
│  │  axios.get('/users/1')                                  │   │
│  │    → JSON Server reads from db.json                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### db.json Structure dan Auto-Generated Routes

```
┌─────────────────────────────────────────────────────────────────┐
│         DB.JSON STRUCTURE → AUTO ROUTES                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  DB.JSON FILE:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {                                                      │   │
│  │    "users": []                    ← KEY NAME            │   │
│  │  }                                                      │   │
│  │                                                         │   │
│  │  ❗ IMPORTANT: Double quotes required!                  │   │
│  │  ✅ "users": []  ← Correct                             │   │
│  │  ❌ users: []    ← Wrong (no quotes)                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                        │
│         ▼                                                        │
│  JSON SERVER AUTO-GENERATES:                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  HTTP Method    Endpoint           Action               │   │
│  │  ────────────    ─────────          ──────               │   │
│  │  GET            /users             Get all users        │   │
│  │  GET            /users?name=Budi   Filter users         │   │
│  │  GET            /users/1           Get user id=1        │   │
│  │  POST           /users             Create new user      │   │
│  │  PUT            /users/1           Update user id=1     │   │
│  │  PATCH          /users/1           Partial update id=1  │   │
│  │  DELETE         /users/1           Delete user id=1     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  IF WE ADD MORE KEYS:                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {                                                      │   │
│  │    "users": [],       ← Generates /users endpoints      │   │
│  │    "posts": [],       ← Generates /posts endpoints      │   │
│  │    "comments": []     ← Generates /comments endpoints   │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Two Terminal Setup

```
┌─────────────────────────────────────────────────────────────────┐
│              TWO TERMINAL SETUP                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  TERMINAL 1: JSON Server                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  $ json-server --watch db.json                          │   │
│  │                                                         │   │
│  │  Resources                                              │   │
│  │  http://localhost:3000/users                            │   │
│  │                                                         │   │
│  │  Home                                                    │   │
│  │  http://localhost:3000                                  │   │
│  │                                                         │   │
│  │  Watching db.json...                                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  TERMINAL 2: Parcel Development Server                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  $ parcel index.html                                    │   │
│  │                                                         │   │
│  │  Server running at http://localhost:1234                │   │
│  │  Built in 234ms                                         │   │
│  │  √ Built in 123ms                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ALTERNATIVE: Using npm scripts                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Terminal 1: $ npm run start:db                         │   │
│  │  Terminal 2: $ npm run start:parcel                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow: Save dan Fetch

```
┌─────────────────────────────────────────────────────────────────┐
│              DATA FLOW: SAVE & FETCH                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SAVE DATA FLOW:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Browser: User instance                              │   │
│  │     user.save();  ← Method call                         │   │
│  │                                                         │   │
│  │  2. Axios: HTTP POST request                            │   │
│  │     axios.post('http://localhost:3000/users', {         │   │
│  │       name: 'Budi',                                     │   │
│  │       age: 25                                           │   │
│  │     })                                                  │   │
│  │                                                         │   │
│  │  3. JSON Server: Receives request                       │   │
│  │     - Adds data to db.json                              │   │
│  │     - Auto-generates id: { id: 1, name: 'Budi', age: 25}│   │
│  │     - Returns saved data                                │   │
│  │                                                         │   │
│  │  4. db.json updated:                                    │   │
│  │     {                                                   │   │
│  │       "users": [                                        │   │
│  │         { "id": 1, "name": "Budi", "age": 25 }          │   │
│  │       ]                                                 │   │
│  │     }                                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  FETCH DATA FLOW:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Browser: User.fetch(1)  ← Fetch user with id=1     │   │
│  │                                                         │   │
│  │  2. Axios: HTTP GET request                             │   │
│  │     axios.get('http://localhost:3000/users/1')          │   │
│  │                                                         │   │
│  │  3. JSON Server: Looks up id=1 in db.json               │   │
│  │     - Returns: { id: 1, name: 'Budi', age: 25 }        │   │
│  │                                                         │   │
│  │  4. User instance updated with data                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🎯 **Langkah 1: Konsep Sync System**

Instruktur memperkenalkan fitur terakhir untuk User class:

**Masalah yang Ingin Diselesaikan:**
```typescript
// Saat ini data user hanya di memory
const user = new User({ name: 'Budi', age: 25 });

// ❌ Problem: Data hilang saat refresh
// ❌ Tidak bisa persist ke database
// ❌ Tidak bisa share antar device
```

**Solution yang Akan Dibangun:**
```typescript
// ✅ Bisa save ke backend server
user.save();  // Save data ke server

// ✅ Bisa fetch dari backend server
User.fetch(1);  // Fetch user dengan id=1
```

**Instruktur menjelaskan:**
> "We're going to move on to the last piece of functionality around class user"
> "The ability to save information to some backend server about a user"
> "And then fetch it at some future point in time"

> "When we talk about saving information or fetching it, we're really talking about that data property"
> "Remember the data property of a user stored the name and age of a user"

### 🌐 **Langkah 2: Arsitektur Client-Server**

Instruktur menjelaskan arsitektur yang akan dibangun:

**Komponen yang Dibutuhkan:**
1. **Browser:** User instance (frontend)
2. **Axios:** HTTP client untuk communication
3. **JSON Server:** Backend server
4. **db.json:** File sebagai database

**Instruktur menjelaskan:**
> "Whenever we try to save some data, Axios is going to make a request to this outside server"

> "The package that we're going to use to set up this server is called JSON server"

> "It has the ability to receive information and store it into a plain JSON file"
> "And then eventually serve that information right back to us"

### 📦 **Langkah 3: Install JSON Server**

Instruktur menginstal JSON server:

**Catatan Penting:** Di video ini instruktur menginstall secara global, TAPI based pada update di video sebelumnya, sebaiknya install secara local!

**Instruktur's command (GLOBAL - not recommended):**
```bash
npm install -g json-server
```

**Updated command (LOCAL - recommended):**
```bash
npm install json-server@0
```

**Kenapa JSON Server?**
Instruktur menjelaskan:
> "A third party package that we can install via npm to stand up a server very quickly and very easily"

> "It's a really easy way to get a server stood up in a development environment"

**Apa yang Dilakukan JSON Server?**
- Menerima HTTP requests (GET, POST, PUT, DELETE)
- Menyimpan data ke file JSON
- Menampilkan data kembali
- Auto-generate REST API endpoints

### 📄 **Langkah 4: Membuat db.json**

Instruktur membuat file `db.json` di root project directory:

**Structure:**
```json
{
  "users": []
}
```

**Important Notes:**
1. **Location:** Root project directory (same level as index.html)
2. **Double quotes:** `"users"` bukan `users` - REQUIRED!
3. **Array value:** `[]` untuk menampung multiple users

**Instruktur menjelaskan:**
> "Create a JSON file that's going to serve as the database for our JSON server"

> "Whenever we run JSON server, we have to point it to an actual JSON file"
> "This file essentially acts as a database of sorts"

> "That file is going to be where JSON server attempts to save all of our information about various users"

> "Make sure you have double quotes around users"
> "If you don't have those double quotes, this is not going to work correctly"

### 🔑 **Langkah 5: Memahami Key Structure**

Instruktur menjelaskan bagaimana JSON Server membaca db.json:

**Input di db.json:**
```json
{
  "users": []
}
```

**JSON Server akan:**
1. Parse file JSON
2. Lihat key `"users"`
3. Auto-generate endpoints untuk resource "users"
4. Create routes: GET/POST/PUT/DELETE `/users`

**Instruktur menjelaskan:**
> "JSON server is going to look at this object right here"
> "And it's going to see that it has a key of users"

> "So that tells JSON server: Oh, okay, it has to serve up a resource called users"

> "JSON server is going to automatically create a handful of different routes"
> "That will allow it to serve us some JSON data about users"

### 🚀 **Langkah 6: Menjalankan JSON Server**

Instruktur membuka terminal kedua dan menjalankan JSON Server:

**Command:**
```bash
json-server --watch db.json
```

**Flag Explanation:**
- `--watch` atau `-w`: Watch file untuk changes, auto-restart saat db.json berubah

**Output yang Diharapkan:**
```
Resources
http://localhost:3000/users

Home
http://localhost:3000

Watching db.json...
```

**Instruktur menunjukkan output:**
> "Notice how it says users"
> "So JSON server has parsed that JSON file"
> "And it understands that it's supposed to serve and receive requests around some resource called users"

### 📡 **Langkah 7: Install Axios**

Instruktur menginstall Axios di terminal pertama:

```bash
npm install axios
```

**Kenapa Axios?**
- HTTP client yang powerful
- Support promises
- Easy syntax untuk requests
- Auto-transform JSON data
- Wide browser support

**Instruktur menjelaskan:**
> "We need Axios to communicate between our user model and that server"

### 🖥️ **Langkah 8: Menjalankan Parcel Kembali**

Instruktur menjalankan Parcel lagi di terminal pertama:

```bash
# Stop current parcel (Ctrl+C)
# Then start again:
parcel index.html
```

**Sekarang ada 2 terminal running:**
- Terminal 1: Parcel (port 1234)
- Terminal 2: JSON Server (port 3000)

### 📝 **Langkah 9: Membuat Scripts di package.json**

Instruktur membuat scripts untuk memudahkan:

**package.json sebelumnya:**
```json
{
  "name": "web-framework",
  "version": "1.0.0"
  // No scripts section
}
```

**package.json setelah ditambahkan scripts:**
```json
{
  "name": "web-framework",
  "version": "1.0.0",
  "scripts": {
    "start:db": "json-server --watch db.json",
    "start:parcel": "parcel index.html"
  }
}
```

**Instruktur menjelaskan:**
> "This step is entirely optional"
> "I just want to do this so that if you ever stop these running processes, you don't have to come back to this video to remember what to run"

> "If you ever forget them, just come back to the package JSON file"
> "And you can use these as the reminder of what command to run"

**Cara Menggunakan Scripts:**
```bash
# Terminal 1:
npm run start:db

# Terminal 2:
npm run start:parcel
```

### 🔁 **Langkah 10: Setup Complete - Next Steps**

Instruktur mengkonfirmasi setup selesai:

> "We've now got our JSON server up and running"

**Preview Next Video:**
> "We're going to discuss how we interact with this server"
> "Because it's going to very deeply impact how we actually design our user model to save and fetch information"

**Apa yang Akan Dipelajari:**
- Cara menggunakan Axios untuk HTTP requests
- Implement `save()` method di User class
- Implement static `fetch()` method di User class
- Integration antara model dan backend

## 4. Bedah Kode & Setup

### Complete db.json File

```json
{
  "users": []
}
```

**Important Notes:**
- Double quotes around key names
- Valid JSON syntax
- Array as initial value
- Location: root project directory

### Alternative db.json with Multiple Resources

```json
{
  "users": [],
  "posts": [],
  "comments": []
}
```

This would generate:
- `/users` endpoints
- `/posts` endpoints
- `/comments` endpoints

### package.json with Scripts

```json
{
  "name": "typescript-web-framework",
  "version": "1.0.0",
  "description": "Web framework with TypeScript",
  "scripts": {
    "start:db": "json-server --watch db.json",
    "start:parcel": "parcel index.html",
    "dev": "npm-run-all --parallel start:parcel start:db"
  },
  "dependencies": {
    "axios": "^1.6.0",
    "json-server": "^0.17.4"
  }
}
```

### Terminal Commands Reference

```bash
# ═══════════════════════════════════════════════════════════
# INSTALLATION
# ═══════════════════════════════════════════════════════════
# Install JSON Server (local, recommended)
npm install json-server@0

# Install Axios
npm install axios

# ═══════════════════════════════════════════════════════════
# RUNNING SERVICES
# ═══════════════════════════════════════════════════════════
# Terminal 1: JSON Server
npm run start:db
# OR
json-server --watch db.json

# Terminal 2: Parcel
npm run start:parcel
# OR
parcel index.html

# ═══════════════════════════════════════════════════════════
# STOPPING SERVICES
# ═══════════════════════════════════════════════════════════
# Press Ctrl+C in each terminal

# ═══════════════════════════════════════════════════════════
# TESTING ENDPOINTS (Browser/Postman/curl)
# ═══════════════════════════════════════════════════════════
# Get all users
GET http://localhost:3000/users

# Get specific user
GET http://localhost:3000/users/1

# Create new user
POST http://localhost:3000/users
Body: { "name": "Budi", "age": 25 }

# Update user
PUT http://localhost:3000/users/1
Body: { "name": "Budi Updated", "age": 26 }

# Delete user
DELETE http://localhost:3000/users/1
```

### Testing JSON Server

Setelah JSON server berjalan, buka browser:

**Home Page:**
```
http://localhost:3000
```

You'll see:
- Resources section with `/users` endpoint
- Links to documentation
- Testing interface

**Direct Endpoint:**
```
http://localhost:3000/users
```

Returns:
```json
[]
```

### Project Structure After Setup

```
project-folder/
├── node_modules/          ← Dependencies
│   ├── axios/
│   └── json-server/
├── src/
│   ├── index.ts
│   └── models/
│       └── User.ts
├── db.json                ← JSON Server database
├── index.html
├── package.json           ← Updated with scripts
└── package-lock.json
```

### Axios Basic Usage (Preview untuk next video)

```typescript
import axios from 'axios';

// GET request - fetch data
axios.get('http://localhost:3000/users/1')
  .then(response => {
    console.log(response.data);
    // { id: 1, name: 'Budi', age: 25 }
  });

// POST request - create data
axios.post('http://localhost:3000/users', {
  name: 'Budi',
  age: 25
})
  .then(response => {
    console.log(response.data);
    // { id: 1, name: 'Budi', age: 25 }
  });
```

### Common Setup Issues dan Solutions

**Issue 1: JSON Server not starting**
```bash
# Error: command not found
json-server: command not found

# Solution: Install dengan benar
npm install json-server@0

# Then gunakan npx
npx json-server --watch db.json
```

**Issue 2: Invalid JSON in db.json**
```bash
# Error: Syntax error in db.json

# Common mistakes:
# - Single quotes instead of double quotes
# - Trailing commas
# - Comments not allowed in JSON

# ❌ Wrong
{
  users: [],           // No double quotes
  "posts": [],         // Trailing comma
}

# ✅ Correct
{
  "users": [],
  "posts": []
}
```

**Issue 3: Port already in use**
```bash
# Error: Port 3000 already in use

# Solution 1: Kill process using port
# Linux/Mac:
lsof -ti:3000 | xargs kill

# Windows:
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Solution 2: Use different port
json-server --watch db.json --port 3001
```

**Issue 4: CORS errors**
```json
// Jika ada CORS errors, buat file json-server.json
{
  "port": 3000,
  "host": "localhost",
  "cors": true
}
```

---

## 📋 Summary: JSON Server dan Axios Setup

1. ✅ **JSON Server Installed:**
   - Local installation dengan `npm install json-server@0`
   - Acts as fake REST API
   - Stores data in db.json

2. ✅ **db.json Created:**
   - Structure: `{ "users": [] }`
   - Double quotes required
   - Serves as database

3. ✅ **Axios Installed:**
   - HTTP client untuk communication
   - Support promises
   - Auto JSON transformation

4. ✅ **Scripts Added:**
   - `start:db` untuk JSON Server
   - `start:parcel` untuk Parcel
   - Easy to remember commands

5. ✅ **Two Terminal Setup:**
   - Terminal 1: JSON Server (port 3000)
   - Terminal 2: Parcel (port 1234)

---

## 🎯 Next Steps

Setup selesai! Selanjutnya:
- Implement `save()` method di User class
- Implement static `fetch()` method
- Integrasikan Axios dengan User model
- Handle HTTP responses

**Next Up:** Implementasi Save dan Fetch Methods! 🌐💾
