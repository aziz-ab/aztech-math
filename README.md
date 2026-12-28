# Aztech Math

Aztech Math adalah game teka-teki silang matematika untuk anak SD. Pemain mengisi kotak angka kosong agar persamaan mendatar dan menurun yang saling berpotongan menjadi benar.

## Fitur

- 4 level: Mudah, Sedang, Sulit, dan Raksasa.
- 50 stage pada setiap level (total 200 stage).
- Papan setiap stage tetap dan berbeda antarstage, dengan kesulitan yang naik bertahap.
- Level Mudah dan Sedang memakai operasi tambah dan kurang.
- Level Sulit dan Raksasa mencampurkan tambah, kurang, kali, dan bagi.
- Pembagian selalu habis dengan hasil bilangan bulat dan tidak ada hasil negatif.
- Keypad angka besar yang nyaman disentuh di Android.
- Tombol Periksa, Bantuan, Ulangi Stage, pemilih stage, dan Stage Berikutnya.
- Bintang terbaik, progres, dan stage terakhir tersimpan di perangkat melalui `localStorage`.
- Nama pemain diminta dan disimpan hanya saat pertama kali game dibuka, lalu dipakai sebagai sapaan pada pembukaan berikutnya.
- Papan Raksasa dapat digeser dan diperbesar/diperkecil.
- Tampilan responsive untuk portrait dan landscape di HP maupun tablet; pada landscape papan dan keypad tampil berdampingan dalam satu layar.

## Menjalankan game

Game saat ini berupa satu file web mandiri. Buka `index.html` di browser, atau jalankan server lokal sederhana dari folder ini:

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Struktur

- `index.html` — seluruh tampilan, gaya, generator puzzle, dan logika permainan Aztech Math.

## Catatan pengembangan

Versi APK Android belum dibuat. Source code disimpan di repositori ini terlebih dahulu agar pengembangan berikutnya dapat dilanjutkan dari versi web yang sama.
