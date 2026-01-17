# File CSV Data Pertandingan Sepak Bola

## 1. Inti Pembahasan (TL;DR)
File `football.csv` berisi data pertandingan sepak bola musim 2018-2019 yang akan menjadi sumber data utama untuk aplikasi analisis kita. File ini berformat CSV (Comma Separated Values) dengan 7 kolom: tanggal, tim tuan rumah, tim tamu, gol tuan rumah, gol tamu, pemenang (H/A/D), dan wasit. File ini harus ditaruh di root directory proyek `stats/`.

---

## 2. Visualisasi Konsep (Struktur Data CSV)

### Tampilan Data dalam Format CSV

```csv
Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Winner,Referee
2018-08-11,Arsenal,Man City,0,2,A,M Oliver
2018-08-11,Bournemouth,Cardiff,2,0,H,M Dean
2018-08-11,Fulham,Crystal Palace,0,2,A,M Dean
2018-08-11,Huddersfield,Chelsea,0,3,A,M Oliver
2018-08-11,Newcastle,Tottenham,1,2,A,M Dean
2018-08-11,Watford,Brighton,2,0,H,K Friend
2018-08-11,Wolves,Everton,2,2,D,C Pawson
2018-08-11,Leicester,Man United,1,2,A,M Dean
2018-08-11,Liverpool,West Ham,4,0,H,M Oliver
2018-08-11,Southampton,Burnley,0,0,D,J Moss
```

### Struktur Kolom Data

| Posisi | Nama Kolom | Tipe Data | Contoh Nilai | Keterangan |
|--------|------------|-----------|--------------|------------|
| 1 | **Date** | String | `2018-08-11` | Tanggal pertandingan (YYYY-MM-DD) |
| 2 | **HomeTeam** | String | `Arsenal` | Nama tim tuan rumah |
| 3 | **AwayTeam** | String | `Man City` | Nama tim tamu |
| 4 | **HomeGoals** | Number | `0` | Jumlah gol tim tuan rumah |
| 5 | **AwayGoals** | Number | `2` | Jumlah gol tim tamu |
| 6 | **Winner** | String | `A` | Kode pemenang (H/A/D) |
| 7 | **Referee** | String | `M Oliver` | Nama wasit pertandingan |

### Kode Winner (Pemenang Pertandingan)

```
┌─────────────────────────────────────────────────────────────────┐
│                    KODE WINNER                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   H (Home)    A (Away)    D (Draw)                             │
│   ┌─────┐     ┌─────┐     ┌─────┐                             │
│   │ 🏠  │     │ ✈️  │     │ 🤝  │                             │
│   │     │     │     │     │     │                             │
│   │ Tim │     │ Tim │     │     │                             │
│   │ Rumah│     │ Tamu │     │ Seri│                             │
│   │ Menang│   │ Menang│   │     │                             │
│   └─────┘     └─────┘     └─────┘                             │
│                                                                 │
│   Contoh:                                                       │
│   - HomeGoals: 2, AwayGoals: 1 → Winner = H (Home menang)      │
│   - HomeGoals: 1, AwayGoals: 3 → Winner = A (Away menang)      │
│   - HomeGoals: 2, AwayGoals: 2 → Winner = D (Draw/Seri)       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Representasi TypeScript Interface (Mental Model)

```typescript
// Ini adalah bentuk data yang akan kita hadapi
// BUKAN kode resmi, hanya visualisasi struktur

type MatchResult = 'H' | 'A' | 'D';

interface FootballMatch {
  date: string;        // "2018-08-11"
  homeTeam: string;    // "Arsenal"
  awayTeam: string;    // "Man City"
  homeGoals: number;   // 0
  awayGoals: number;   // 2
  winner: MatchResult; // "A" (Away menang)
  referee: string;     // "M Oliver"
}
```

---

## 3. Penjelasan Detail (Step-by-Step)

### 📊 **Apa Itu File CSV?**
**CSV** = **Comma Separated Values** (Nilai yang Dipisahkan dengan Koma)

**Ciri-ciri:**
- Format teks sederhana untuk menyimpan data tabular
- Setiap baris = satu record (dalam kasus ini, satu pertandingan)
- Kolom dipisahkan dengan koma (`,`)
- Baris pertama biasanya berisi nama kolom (header)

### 📁 **Lokasi File di Proyek**

File `football.csv` harus diletakkan di **root directory** proyek:

```
stats/                          ← Root project
├── 📄 football.csv            ← File CSV di sini! ✅
├── 📄 package.json
├── 📄 tsconfig.json
├── 📂 src/
│   └── 📄 index.ts
└── 📂 build/
    └── 📄 index.js
```

⚠️ **PENTING:** Jangan taruh file CSV di dalam folder `src/` atau `build/`! Letakkan di level paling atas folder `stats/`.

### 🎯 **Data yang Terkandung dalam CSV**

File ini berisi data dari **musim 2018-2019** dengan informasi:
- Tanggal pertandingan
- Tim yang bertanding (Home & Away)
- Skor pertandingan (jumlah gol)
- Hasil pertandingan (siapa menang atau seri)
- Wasit yang memimpin pertandingan

### 🔍 **Contoh Pembacaan Data**

Mari kita baca beberapa baris contoh:

#### Baris 1: Arsenal vs Man City
```csv
2018-08-11,Arsenal,Man City,0,2,A,M Oliver
```
**Analisa:**
- Tanggal: 11 Agustus 2018
- Tuan rumah: Arsenal
- Tim tamu: Manchester City
- Skor: Arsenal 0 - 2 Man City
- Pemenang: **A** (Away/Man City menang)
- Wasit: M Oliver

#### Baris 2: Bournemouth vs Cardiff
```csv
2018-08-11,Bournemouth,Cardiff,2,0,H,M Dean
```
**Analisa:**
- Tanggal: 11 Agustus 2018
- Tuan rumah: Bournemouth
- Tim tamu: Cardiff
- Skor: Bournemouth 2 - 0 Cardiff
- Pemenang: **H** (Home/Bournemouth menang)
- Wasit: M Dean

#### Baris 3: Wolves vs Everton
```csv
2018-08-11,Wolves,Everton,2,2,D,C Pawson
```
**Analisa:**
- Tanggal: 11 Agustus 2018
- Tuan rumah: Wolves
- Tim tamu: Everton
- Skor: Wolves 2 - 2 Everton
- Pemenang: **D** (Draw/Seri)
- Wasit: C Pawson

### 📈 **Potensi Analisis yang Bisa Dilakukan**

Dengan data ini, kita bisa melakukan berbagai analisis:

| Jenis Analisis | Pertanyaan yang Bisa Dijawab |
|---------------|----------------------------|
| **Rata-rata Gol** | Berapa rata-rata total gol per pertandingan? |
| **Tim Tertajam** | Tim mana yang mencetak gol terbanyak? |
| **Pertahanan Terbaik** | Tim mana yang paling sedikit kebobolan? |
| **Tim Paling Sering Menang** | Tim mana dengan persentase kemenangan tertinggi? |
| **Tim Paling Sering Kalah** | Tim mana yang paling sering kalah? |
| **Pertandingan Seri** | Berapa persen pertandingan berakhir seri? |
| **Performa Home vs Away** | Apakah tim tuan rumah lebih sering menang? |
| **Analisis Wasit** | Wasit mana yang paling sering memimpin pertandingan? |

---

## 4. Bedah Kode & Error

### A. Struktur File CSV yang Benar

✅ **Format Benar:**
```csv
Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Winner,Referee
2018-08-11,Arsenal,Man City,0,2,A,M Oliver
```

❌ **Format Salah (Kurang Koma):**
```csv
Date HomeTeam AwayTeam HomeGoals AwayGoals Winner Referee
2018-08-11 Arsenal Man City 0 2 A M Oliver
```
**Masalah:** Tanpa koma, pembaca tidak bisa membedakan antar kolom.

❌ **Format Salah (Kurang Kolom):**
```csv
2018-08-11,Arsenal,Man City,0,2,A
```
**Masalah:** Kurang kolom `Referee`.

### B. Cara Membaca File Secara Manual (Preview)

Jika ingin melihat isi file CSV, bisa menggunakan:

**Linux/Mac/WSL:**
```bash
# Lihat 10 baris pertama
head -n 10 football.csv

# Lihat semua isi
cat football.csv
```

**Windows PowerShell:**
```powershell
# Lihat 10 baris pertama
Get-Content football.csv -Head 10
```

### C. Validasi Data CSV

Sebelum digunakan, pastikan:

| Pengecekan | Cara Cek |
|-----------|----------|
| **File ada di lokasi yang benar** | `ls football.csv` atau `dir football.csv` |
| **Format CSV valid** | Buka di text editor, pastikan ada koma antar kolom |
| **Header ada** | Baris pertama harus berisi nama kolom |
| **Tidak ada baris kosong** | Tidak ada baris yang kosong di tengah data |

### D. Potensi Error Saat Membaca File

#### Error 1: File Tidak Ditemukan
```typescript
// Akan menyebabkan error jika file tidak ada
const data = fs.readFileSync('football.csv', 'utf-8');
// Error: ENOENT: no such file or directory, open 'football.csv'
```

**Penyebab:** File tidak ada di lokasi yang diharapkan
**Solusi:** Pastikan file `football.csv` ada di root directory proyek

#### Error 2: Path Salah
```typescript
// Salah - mencari di src/football.csv
const data = fs.readFileSync('football.csv', 'utf-8');

// Padahal file ada di root, bukan di src/
```

**Solusi:** Gunakan path relatif yang benar tergantung di mana file dijalankan

#### Error 3: Format CSV Rusak
```csv
Date,HomeTeam,AwayTeam,HomeGoals,AwayGoals,Winner,Referee
2018-08-11,Arsenal,Man City,0,2,A,M Oliver
2018-08-11,Bournemouth,Cardiff,2,0,H,M Dean
BARIS KOSONG DI SINI                                ← Ini akan bermasalah
2018-08-11,Fulham,Crystal Palace,0,2,A,M Dean
```

**Solusi:** Hapus baris kosong sebelum memproses data

### E. Representasi Data dalam Array (Preview)

```typescript
// Ini gambaran bagaimana data akan di-parse
// BUKAN kode resmi, hanya visualisasi

const matches: FootballMatch[] = [
  {
    date: "2018-08-11",
    homeTeam: "Arsenal",
    awayTeam: "Man City",
    homeGoals: 0,
    awayGoals: 2,
    winner: "A",
    referee: "M Oliver"
  },
  {
    date: "2018-08-11",
    homeTeam: "Bournemouth",
    awayTeam: "Cardiff",
    homeGoals: 2,
    awayGoals: 0,
    winner: "H",
    referee: "M Dean"
  },
  // ... ratusan data pertandingan lainnya
];
```

---

## 5. Persiapan untuk Langkah Berikutnya

Setelah file `football.csv` ditempatkan di root directory proyek, langkah berikutnya adalah:

1. **Membaca file CSV** dari dalam aplikasi TypeScript
2. **Parsing data** dari format teks CSV menjadi objek JavaScript/TypeScript
3. **Validasi data** untuk memastikan format benar
4. **Menyimpan data** dalam struktur yang bisa dianalisis

**Status:** ✅ File CSV siap digunakan - langkah berikutnya adalah membaca dan memproses file ini dengan TypeScript!
