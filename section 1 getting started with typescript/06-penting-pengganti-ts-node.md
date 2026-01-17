# PENTING: Pengganti ts-node dengan npx tsx

## 1. Inti Pembahasan (TL;DR)
Di seluruh kursus ini, **kita TIDAK akan menggunakan `ts-node`**. Sebagai gantinya, kita harus menggunakan **`npx tsx`** untuk menjalankan kode TypeScript. Perubahan ini berlaku untuk SEMUA video di kursus ini.

---

## 2. Visualisasi Konsep (Perbandingan Perintah)

### Perubahan Perintah
```
┌─────────────────────────────────────────────────────────────┐
│  ❌ PERINTAH LAMA (TIDAK DIGUNAKAN LAGI)                    │
├─────────────────────────────────────────────────────────────┤
│  ts-node index.ts                                           │
└─────────────────────────────────────────────────────────────┘

                          ↓

┌─────────────────────────────────────────────────────────────┐
│  ✅ PERINTAH BARU (WAJIB DIGUNAKAN)                         │
├─────────────────────────────────────────────────────────────┤
│  npx tsx index.ts                                           │
└─────────────────────────────────────────────────────────────┘
```

### Perbandingan: ts-node vs npx tsx
| Aspek | ts-node (❌) | npx tsx (✅) |
|-------|-------------|--------------|
| **Perintah** | `ts-node index.ts` | `npx tsx index.ts` |
| **Status** | TIDAK digunakan di kursus ini | WAJIB digunakan |
| **Kegunaan** | Menjalankan file TypeScript | Menjalankan file TypeScript |
| **Perbedaan** | Tool yang berbeda | Tool yang lebih modern |

---

## 3. Penjelasan Detail

### A. Apa yang Berubah?
- **Di video:** Instruktur mungkin menunjukkan `ts-node index.ts`
- **Di kenyataannya:** Kita HARUS menggunakan `npx tsx index.ts`

### B. Mengapa Perubahan Ini?
- Kursus ini menggunakan **`tsx`** sebagai pengganti `ts-node`.
- `tsx` adalah alternatif yang lebih modern dan cepat.
- `npx` adalah package runner yang otomatis menggunakan tool yang tersedia.

### C. Kapan Harus Menggunakan npx tsx?
**SETIAP KALI** Anda diminta menjalankan perintah `ts-node` di video, ganti dengan `npx tsx`.

---

## 4. Bedah Perintah

### Perintah yang Salah (JANGAN DIGUNAKAN)
```bash
ts-node index.ts
```
- ❌ Ini TIDAK akan berjalan di kursus ini.

### Perintah yang Benar (WAJIB DIGUNAKAN)
```bash
npx tsx index.ts
```
- ✅ Ini perintah yang HARUS digunakan.

### Contoh Penggunaan
```bash
# Jalankan file TypeScript
npx tsx index.ts

# Jalankan file lain
npx tsx app.ts

# Jalankan dengan argumen
npx tsx server.ts --port 3000
```

---

## 5. Ringkasan

### ATURAN PENTING 🚨
1. **JANGAN gunakan** `ts-node`
2. **HARUS gunakan** `npx tsx`
3. Berlaku untuk **SEMUA video** di kursus ini
4. Akan ada **reminder lagi** di video berikutnya

### Cheat Sheet
```bash
# ❌ SALAH
ts-node index.ts

# ✅ BENAR
npx tsx index.ts
```

**Ingat:** Setiap kali Anda melihat `ts-node` di video, otomatis ganti dengan `npx tsx`! 🎯
