# Catsudoku Solver (Web) — Manual

Aplikasi browser pure client-side untuk menyelesaikan **Catsudoku** / Meowdoku / Cat Queens.

## Fitur

- Editor manual penuh (Cat Region / Flood Fill)
- Tandai **fixed cat** (kucing yang sudah ada di soal)
- Tandai **hidden box** (kotak abu-abu yang tidak boleh ditempati cat)
- Solver backtracking + bitmask (cepat sampai 12×12)
- Preset Level 1, 8, 11, 19, 24 sesuai screenshot

## Aturan (persis game)

1. Tepat satu kucing per **baris**
2. Tepat satu kucing per **kolom**
3. Tepat satu kucing per **region warna**
4. Dua kucing **tidak boleh bersentuhan** (termasuk diagonal / 8 arah)
5. **Hidden box** (abu-abu) tidak boleh ditempati cat

## Cara Pakai

1. Buka `index.html` di browser (Chrome / Edge / Firefox).
2. Pilih ukuran N, atau tekan tombol **Load Lx** untuk memuat papan dari screenshot.
3. Jika perlu koreksi:
   - Mode **Cat Region** / **Flood Fill** → cat warna
   - Mode **Tandai Hidden** → klik sel abu-abu
   - Mode **Tandai Cat** → klik kucing yang sudah ada di soal
4. Pastikan jumlah **Region = N**.
5. Tekan **Solve**.

## Palette warna (mengikuti game)

| ID | Warna        | Hex     |
|----|--------------|---------|
| 0  | Cyan         | #75bed1 |
| 1  | Pink         | #ed91a6 |
| 2  | Orange       | #f1a273 |
| 3  | Purple       | #b094de |
| 4  | Yellow       | #f6c978 |
| 5  | Lime         | #abce8a |
| 6  | Teal         | #6dc7bd |
| 7  | Olive        | #acb878 |
| 8  | Magenta      | #e66692 |

## Catatan

- Preset 8×8 dan 10×10 mengandung **fixed cat** sesuai screenshot.
- Preset 7×7 dan 9×9 mengandung **hidden box**.
- Kalau preset tidak pas 100% dengan level yang sedang dimainkan, koreksi manual region-nya lalu Solve lagi.

---
Project: Catsudoku
