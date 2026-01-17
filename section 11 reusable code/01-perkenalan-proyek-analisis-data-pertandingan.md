# Perkenalan Proyek: Analisis Data Pertandingan Sepak Bola

## 1. Inti Pembahasan (TL;DR)
Kita akan membangun aplikasi Node.js yang menganalisis data pertandingan sepak bola musim 2018-2019. Proyek ini akan mengambil data dari spreadsheet CSV, memprosesnya, melakukan analisis statistik, dan menghasilkan laporan. Tujuannya adalah belajar membuat kode yang bisa dipakai ulang (reusable) dalam konteks nyata.

---

## 2. Visualisasi Konsep (Alur Kerja Proyek)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ALUR KERJA PROYEK                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐              │
│  │              │     │              │     │              │              │
│  │   SPREADSHEET│────▶│ NODE.JS APP  │────▶│  ANALISIS    │              │
│  │   (CSV)      │     │              │     │  STATISTIK   │              │
│  │              │     │              │     │              │              │
│  └──────────────┘     └──────────────┘     └──────────────┘              │
│                                                     │                      │
│                                                     ▼                      │
│                                           ┌──────────────┐               │
│                                           │              │               │
│                                           │   LAPORAN    │               │
│   Data Mentah                           │   (OUTPUT)   │               │
│   ┌─────────────────────────┐           │              │               │
│   │ Date │ Home │ Away │ ...│           └──────────────┘               │
│   ├─────────────────────────┤                                            │
│   │ 2018 │ ManU │ Chelsea   │           Output yang mungkin:             │
│   ├─────────────────────────┤           - Terminal/Console               │
│   │ 2018 │ Arsenal │ Liverpool│        - HTML File                      │
│   └─────────────────────────┘           - Format lainnya                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Struktur Data Spreadsheet (CSV)

| Kolom | Deskripsi | Contoh Nilai |
|-------|-----------|--------------|
| **Date** | Tanggal pertandingan | 2018-08-11 |
| **Home Team** | Tim tuan rumah | Manchester United |
| **Away Team** | Tim tamu | Chelsea |
| **Home Goals** | Gol tim tuan rumah | 2 |
| **Away Goals** | Gol tim tamu | 1 |
| **Winner** | Pemenang pertandingan | **H**, **A**, atau **D** |
| **Referee** | Wasit pertandingan | M. Oliver |

### Kode Winner (Pemenang)

| Kode | Arti | Penjelasan |
|------|------|-----------|
| **H** | Home | Tim tuan rumah menang |
| **A** | Away | Tim tamu menang |
| **D** | Draw | Seri/tie |

---

## 3. Penjelasan Detail (Step-by-Step)

### 📊 **Sumber Data: Spreadsheet Pertandingan**
- Instructor menampilkan spreadsheet berisi data pertandingan sepak bola musim **2018-2019**
- Setiap baris = satu pertandingan
- Format data: **CSV** (Comma Separated Values)
- Catatan: "Football" di sini artinya sepak bola (soccer), bukan American football

### 🎯 **Kolom-Kolom Penting:**
1. **Date** - Tanggal pertandingan
2. **Home Team** - Tim yang bermain di kandang sendiri
3. **Away Team** - Tim yang bertandang
4. **Home Goals** - Jumlah gol tim tuan rumah
5. **Away Goals** - Jumlah gol tim tamu
6. **Winner** - Hasil pertandingan (H/A/D)
7. **Referee** - Nama wasit

### 🔧 **Rencana Pengembangan Aplikasi:**

#### Langkah 1 - **Load Data**
- Mengambil semua data dari spreadsheet CSV
- Memasukkannya ke dalam aplikasi Node.js

#### Langkah 2 - **Parse Data**
- Mengubah format spreadsheet menjadi struktur data yang bisa dipakai
- Konversi dari teks CSV menjadi objek/array yang bisa diolah

#### Langkah 3 - **Analyze** (Analisis Statistik)
Instructor memberi contoh analisis yang MUNGKIN dilakukan:
- **Rata-rata gol per pertandingan**
- **Tim yang paling sering menang**
- **Tim yang paling sering kalah**
- Analisis menarik lainnya

#### Langkah 4 - **Generate Report**
Output laporan bisa berupa:
- **Output di terminal/console** (cetak teks)
- **File HTML** (laporan web)
- Format lainnya

### 💡 **Catatan Penting:**
- Instructor menekankan bahwa langkah "Analyze" dan "Report" masih **vague** (umum)
- Detail analisis dan format laporan akan ditentukan kemudian
- Fokus utama: belajar membuat kode reusable untuk memproses data

---

## 4. Bedah Kode & Error

> **Catatan:** Video ini adalah video perkenalan proyek, jadi belum ada kode TypeScript yang ditulis. Instructor hanya menjelaskan konsep dan rencana proyek.

### Struktur Data yang Akan Dihadapi (Contoh CSV)

```csv
Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Winner,Referee
2018-08-11,Manchester United,Chelsea,2,1,H,M. Oliver
2018-08-11,Arsenal,Liverpool,1,1,D,A. Taylor
2018-08-12,Tottenham,Newcastle,2,1,A,C. Pawson
```

### Representasi Data (Mental Model - Belum Kode Resmi)

```typescript
// Ini hanya konsep bagaimana data mungkin direpresentasikan
// BUKAN kode resmi dari video ini

type MatchResult = 'H' | 'A' | 'D'; // Home win, Away win, Draw

interface FootballMatch {
  date: string;           // "2018-08-11"
  homeTeam: string;       // "Manchester United"
  awayTeam: string;       // "Chelsea"
  homeGoals: number;      // 2
  awayGoals: number;      // 1
  winner: MatchResult;    // "H" | "A" | "D"
  referee: string;        // "M. Oliver"
}
```

### Alur Kerja yang Akan Dibangun

```typescript
// PSEUDOCODE - BUKAN kode resmi dari video
// Hanya untuk visualisasi konsep

// 1. LOAD DATA
const csvData = loadCSV('football-matches.csv');

// 2. PARSE DATA
const matches = parseMatches(csvData);
// Hasil: Array<FootballMatch>

// 3. ANALYZE
const stats = calculateStatistics(matches);
// Contoh: { avgGoals: 2.5, mostWinningTeam: "Man City" }

// 4. REPORT
generateReport(stats);
// Output: Cetak ke terminal atau buat file HTML
```

---

## 5. Persiapan Selanjutnya

Video ini berakhir dengan instructor mengatakan bahwa kita akan melakukan **environment setup** di video berikutnya. Jadi di langkah berikutnya kita akan:
- Menyiapkan folder proyek
- Inisialisasi Node.js project
- Menyiapkan TypeScript configuration
- Membangun struktur file untuk proyek analisis data ini

**Status:** ✅ Gambaran proyek sudah jelas - kita akan membangun aplikasi analisis data sepak bola dengan TypeScript!
