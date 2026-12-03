# Hasil Pengujian Class Laundry

Perintah yang dijalankan:

```bash
g++ -std=c++17 -Wall -Wextra -Wpedantic uji_layanan.cpp -o uji_layanan
./uji_layanan
```

Hasil eksekusi: **24 pemeriksaan lulus**, proses berakhir dengan `Semua pengujian class berhasil.`

| No. | Kasus | Hasil yang diverifikasi |
|---:|---|---|
| 1 | Reguler 4,2 kg anggota, tanpa antar | Berat 5 kg, diskon Rp1.750, total Rp33.250 |
| 2 | Express 6 kg anggota, dengan antar | Diskon Rp3.300, antar Rp8.000, total Rp70.700 |
| 3 | Anggota tepat pada 5 kg | Diskon 5% diterapkan |
| 4 | Nonanggota 9,1 kg | Dibulatkan menjadi 10 kg dan mendapat diskon 3% |
| 5 | Anggota di bawah ambang | Tidak mendapat diskon |
| 6 | Nonanggota di bawah ambang | Tidak mendapat diskon |
| 7 | Berat 0,5 kg | Berat tagihan minimum 2 kg |
| 8 | Berat bulat 5 kg | Tidak dibulatkan lagi |
| 9 | Berat maksimum 100 kg | Diterima |
| 10 | Pesanan dengan antar | Biaya antar Rp8.000; tidak masuk dasar diskon |
| 11 | Express nonanggota tepat 10 kg | Diskon 3% diterapkan |
| 12 | Berat diubah menjadi 5,2 kg | Berat/tagihan dan total dihitung ulang |
| 13 | Status diubah menjadi Selesai | Status valid tersimpan |
| 14 | Nama hanya spasi | Ditolak |
| 15 | Nomor pesanan kosong/spasi | Ditolak |
| 16 | Berat nol | Ditolak |
| 17 | Berat negatif | Ditolak |
| 18 | Berat lebih dari 100 kg | Ditolak |
| 19 | Berat tak hingga | Ditolak |
| 20 | Berat NaN | Ditolak |
| 21 | Status constructor tidak dikenal | Ditolak |
| 22 | Setter menerima berat nol | Ditolak |
| 23 | Setter menerima status tidak dikenal | Ditolak |
| 24 | Setelah setter invalid | Berat dan status object tetap konsisten |

Pengujian ini mencakup class, percabangan perhitungan, nilai ambang, validasi, serta setter. Pengujian integrasi dengan `LaundryManager` adalah tanggung jawab tahap berikutnya.
