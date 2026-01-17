# Desain Arsitektur Framework: Model vs View Classes

## 1. Inti Pembahasan (TL;DR)

Kita akan merancang arsitektur framework dengan dua tipe class utama: **Model Classes** (handle data seperti User) dan **View Classes** (handle HTML dan events user). Untuk tahap awal, kita fokus membangun **User class** sebagai "mega class" dengan 3 fungsi utama: (1) Store & retrieve data, (2) Notify aplikasi saat data berubah, (3) Persist & retrieve data ke/dari server. Pendekatan yang digunakan adalah **extraction approach** - bangun sesuatu yang spesifik dulu, lalu extract reusable library darinya.

## 2. Visualisasi Konsep (Framework Architecture)

### Arsitektur Framework: Model vs View

```
┌─────────────────────────────────────────────────────────────────┐
│                    OUR WEB FRAMEWORK                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────┐              ┌──────────────────┐         │
│  │   MODEL CLASSES  │              │   VIEW CLASSES   │         │
│  ├──────────────────┤              ├──────────────────┤         │
│  │                  │              │                  │         │
│  │  - User          │◄────────────►│  - UserView      │         │
│  │  - BlogPost      │   Data Flow  │  - PostView      │         │
│  │  - Comment       │              │  - FormView      │         │
│  │  - Image         │              │  - ListView      │         │
│  │                  │              │                  │         │
│  │  Handle Data:    │              │  Handle:         │         │
│  │  • Store         │              │  • Render HTML   │         │
│  │  • Retrieve      │              │  • Show to User  │         │
│  │  • Update        │              │  • User Events   │         │
│  │  • Persist       │              │  (Click, Type)   │         │
│  │                  │              │                  │         │
│  └──────────────────┘              └──────────────────┘         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Mockup Aplikasi Target

```
┌─────────────────────────────────────────────────┐
│              USER PROFILE                       │
├─────────────────────────────────────────────────┤
│                                                 │
│  Name: John Doe                                 │
│  Age: 25                                        │
│                                                 │
│  ┌──────────────────┐  ┌──────────────────┐   │
│  │ Change Name:     │  │ [Update Name]    │   │
│  └──────────────────┘  └──────────────────┘   │
│                                                 │
│  ┌──────────────────┐                          │
│  │ [Set Random Age] │                          │
│  └──────────────────┘                          │
│                                                 │
│  ┌──────────────────┐                          │
│  │      [Save]      │                          │
│  └──────────────────┘                          │
│                                                 │
└─────────────────────────────────────────────────┘
```

### Tiga Fungsi Utama User Class

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER CLASS - MEGA CLASS                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. DATA MANAGEMENT                                      │   │
│  │     • Store data (name, age)                             │   │
│  │     • Retrieve data (get name, get age)                  │   │
│  │     • Update data (set name, set age)                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                         ▲                                        │
│                         │                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  2. CHANGE NOTIFICATION                                  │   │
│  │     • Notify app when data changes                       │   │
│  │     • Trigger UI update                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                         ▲                                        │
│                         │                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  3. DATA PERSISTENCE                                     │   │
│  │     • Save data to server                                │   │
│  │     • Retrieve data from server                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Refactoring Roadmap: Extraction Approach

```
┌─────────────────────────────────────────────────────────────────┐
│                    REFACTORING JOURNEY                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  STEP 1: MEGA CLASS (Current)                                   │
│  ┌──────────────────────────────────────┐                       │
│  │   class User                          │                       │
│  │   ├── Data Management                 │                       │
│  │   ├── Change Notification             │                       │
│  │   └── Data Persistence                │                       │
│  └──────────────────────────────────────┘                       │
│         │                                                         │
│         ▼                                                         │
│  STEP 2: COMPOSITION                                             │
│  ┌──────────────────────────────────────┐                       │
│  │   class User                          │                       │
│  │   ├── DataManager           ◄───┐    │                       │
│  │   ├── ChangeNotifier        ◄───┼────┤                       │
│  │   └── DataPersistence        ◄───┘    │                       │
│  │                                      │                       │
│  │   Separate classes for each concern  │                       │
│  └──────────────────────────────────────┘                       │
│         │                                                         │
│         ▼                                                         │
│  STEP 3: GENERIC REUSABLE CLASS                                  │
│  ┌──────────────────────────────────────┐                       │
│  │   class Model<T>  (Generic)          │                       │
│  │   ├── Can represent ANY data         │                       │
│  │   ├── User, BlogPost, Comment, etc.  │                       │
│  │   └── Fully reusable                 │                       │
│  └──────────────────────────────────────┘                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Penjelasan Detail (Step-by-Step)

### 🏗️ **Arsitektur Framework: Dua Tipe Classes**

Instruktur memperkenalkan konsep dasar framework kita:

**1. Model Classes**
- Class yang bertanggung jawab atas **data**
- Merepresentasikan resources atau "things" dalam aplikasi
- Contoh: Blog Posts, Users, Images, Comments

**2. View Classes**
- Class yang bertanggung jawab atas **presentation**
- Menghasilkan HTML dan menampilkannya ke user
- Menangani events dari user (clicks, typing, enter key)

**Hubungan Model-View:**
- Model meng-handle data
- View meng-handle tampilan dan interaksi
- Mereka akan bekerja sama dalam aplikasi kita

### 🎯 **Target Aplikasi: User Profile**

Instruktur menunjukkan mockup aplikasi yang akan dibangun:

**Elemen UI:**
- Text yang menampilkan name dan age
- Input field untuk mengubah name
- Button "Update Name"
- Button "Set Random Age"
- Button "Save" (untuk persist ke server)

**PENTING:** Tujuan kita BUKAN membangun aplikasi ini saja!
- Ini hanya target untuk memberi arah pada framework
- Dengan framework yang kita bangun, kita bisa membuat aplikasi simple ATAU sangat complex
- Framework harus reusable, bukan hardcoded untuk satu use case

### 👤 **User Class: Model Class Pertama**

Dari mockup, instruktur mengidentifikasi kebutuhan akan **User Class**.

**Data yang direpresentasikan:**
- `name` property (string)
- `age` property (number)

### 📋 **Tiga Tanggung Jawab Utama User Class**

Instruktur menganalisis mockup dan menentukan 3 fungsi utama:

#### **Fungsi 1: Data Management (Store, Retrieve, Update)**

Dari mockup, jelas bahwa user punya attributes:
- Name dan Age yang ditampilkan
- Perlu di-retrieve (ditampilkan)
- Perlu di-update (melalui input field dan button)

**Kemampuan yang dibutuhkan:**
```typescript
// Store data
// Menyimpan reference ke string atau number

// Retrieve data
// Mendapatkan kembali data yang tersimpan

// Update data
// Mengubah data seiring waktu
```

#### **Fungsi 2: Change Notification**

Instruktur mengamati:
- Ada button untuk mengubah data (Update Name, Set Random Age)
- Saat data berubah, HTML di layar HARUS di-update
- Ada hubungan antara perubahan data dan perubahan tampilan

**Masalah:**
- Button adalah HTML elements (View concern)
- TAPI yang penting: saat data berubah, aplikasi perlu tahu

**Kemampuan yang dibutuhkan:**
```typescript
// Notify the rest of the app when data changes
// Supaya bisa dilakukan action lain (misal: update HTML)
```

#### **Fungsi 3: Data Persistence**

Instruktur mengingatkan demo sebelumnya:
- Ada button "Save"
- Saat di-click, request dibuat ke outside server
- Data user di-persist ke server
- Idealnya juga bisa di-retrieve kembali di masa depan

**Kemampuan yang dibutuhkan:**
```typescript
// Persist data to an outside server
// Save data ke server

// Retrieve it at some future point in time
// Load data dari server
```

### 🔄 **Extraction Approach: Strategi Pengembangan**

Instruktur menjelaskan pendekatan development:

**Phase 1: Build Specific (Mega Class)**
- Bangun `User` class dengan SEMUA functionality langsung di dalamnya
- Ini akan jadi "mega class" dengan banyak methods
- Fokus pada use case spesifik: User

**Phase 2: Refactor with Composition**
- Extract functionality ke separate classes
- Gunakan composition untuk memisahkan concerns
- Masih spesifik untuk User, tapi lebih terorganisir

**Phase 3: Extract Generic Reusable Library**
- Buat class yang bisa represent ANY type of data
- Tidak hanya User, tapi BlogPost, Image, Comment, dll
- Ini yang akan jadi reusable framework

**Kenapa Extraction Approach?**
- Mulai dari sesuatu yang concrete (User)
- Pahami needs dengan jelas
- Lalu extract patterns yang reusable
- Lebih mudah daripada langsung bangun generic abstraction

### 🎨 **User Mega Class: API Design**

Instruktur telah merancang API untuk User class dengan 3 areas of functionality.

Diagram yang akan dibahas di next section akan menunjukkan:
- Distinct methods untuk setiap fungsi
- Implementation plan untuk masing-masing
- Bagaimana semuanya bekerja sama

## 4. Bedah Konsep & API Preview

### User Class Structure (Preview)

```typescript
// Ini adalah preview struktur User class
// Implementation lengkap akan di video selanjutnya

class User {
  // FUNCTION 1: DATA MANAGEMENT
  // Store & retrieve data
  // Properties: name, age

  // FUNCTION 2: CHANGE NOTIFICATION
  // Notify app when data changes
  // Methods untuk register listeners, trigger updates

  // FUNCTION 3: DATA PERSISTENCE
  // Save to & load from server
  // Methods untuk sync dengan external server
}

// Usage example (preview):
const user = new User({ name: 'John', age: 25 });

// 1. Data management
user.name = 'Jane';           // Update
console.log(user.name);       // Retrieve

// 2. Change notification
user.on('change', () => {
  // Update UI when data changes
});

// 3. Data persistence
user.save();                  // Save to server
User.fetch(id);               // Retrieve from server
```

### Model vs View Separation

```typescript
// MODEL (User class)
// Concern: DATA
class User {
  name: string;
  age: number;

  // Only cares about data management
}

// VIEW (UserView class - akan dibuat nanti)
// Concern: PRESENTATION & EVENTS
class UserView {
  // Renders HTML
  // Handles clicks, typing, etc.
  // Updates when User model changes
}
```

### Development Strategy Visualization

```
START HERE ──►
   │
   ▼
┌─────────────────┐
│   Build User    │  Fokus: Implement 3 functions
│   Mega Class    │  dalam satu class besar
└─────────────────┘
   │
   ▼
┌─────────────────┐
│    Refactor     │  Fokus: Pisahkan dengan
│  Composition    │  composition
└─────────────────┘
   │
   ▼
┌─────────────────┐
│  Extract Generic│  Fokus: Bikin reusable
│     Class       │  untuk ANY data type
└─────────────────┘
   │
   ▼
🎉 REUSABLE FRAMEWORK READY!
```

---

## 📝 Summary: Key Takeaways

1. **Dua Tipe Classes:**
   - Model Classes = handle data
   - View Classes = handle UI + events

2. **User Class Requirements:**
   - Store, retrieve, update data
   - Notify app when data changes
   - Persist & retrieve from server

3. **Extraction Approach:**
   - Build specific first (User)
   - Refactor with composition
   - Extract generic reusable library

4. **Target Application:**
   - Hanya sebagai goal/arah
   - Framework harus bisa build ANYTHING
   - Simple ATAU complex applications

---

## 🎯 Next Steps

Kita sudah merancang arsitektur dan memahami requirements. Selanjutnya:
- Implement User Mega Class
- Tambahkan 3 fungsi utama secara bertahap
- Test functionality

**Next Up:** Implementasi User Class - Bagian 1: Data Management! ⚡
