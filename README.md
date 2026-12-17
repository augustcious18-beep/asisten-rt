# Asisten RT

Template papan informasi RT dan panel pengurus, dibuat untuk dipakai ulang oleh RT lain.

Dua permukaan, satu data:

1. **Papan warga** (`papan-warga/index.html`) — dibuka warga tanpa login.
   Isinya hanya informasi publik: pengumuman, rekap kas, cek status iuran
   per blok/nomor rumah/periode (tanpa nama), jadwal ronda, kontak darurat,
   dan formulir pengajuan surat / laporan yang membuka pesan WhatsApp ke Pak RT.
2. **Panel pengurus** (`panel-pengurus/index.html`) — untuk Ketua RT dan pengurus.
   Mengelola pengumuman, kas, checklist iuran, jadwal ronda, dan daftar warga.

## Prinsip privasi

- Papan warga tidak pernah menampilkan nama warga, NIK, nomor KK,
  nomor telepon, nominal iuran per rumah, atau catatan pribadi.
- Cek iuran hanya menjawab LUNAS / BELUM LUNAS / belum ada catatan,
  berdasarkan blok, nomor rumah, dan periode yang dipilih warga sendiri.
- Data warga tinggal di tempat data milik RT masing-masing.
  Repo ini hanya berisi kode dan contoh kosong, tidak ada data asli.

## Cara pakai

1. Salin folder ini ke tempat hosting pilihanmu (halaman statis cukup
   untuk papan warga).
2. Isi `contoh-data/data-publik.example.json` dengan pengumuman, kas,
   jadwal ronda, dan kontak darurat RT-mu, lalu simpan sebagai
   `data-publik.json` di samping papan warga.
3. Ganti placeholder nomor WhatsApp Pak RT di papan warga
   (`NOMOR_WA_PAK_RT`) dengan nomor tujuan formulir surat/lapor.
4. Panel pengurus adalah template tampilan. Sambungkan ke backend
   pilihanmu sendiri (database + login pengurus) sebelum dipakai
   menyimpan data warga. Jangan pernah menaruh data warga di repo publik.

## Struktur

```
papan-warga/index.html      Papan informasi publik untuk warga
panel-pengurus/index.html   Template panel Ketua RT / pengurus
contoh-data/                Contoh data publik kosong (placeholder)
docs/privasi.md             Aturan data yang boleh dan tidak boleh tampil
```

## Project kecil lainnya

Aku lagi rutin bikin project kecil dan share di sini, kalau mau follow
sangat dipersilakan: [@augustcious](https://www.threads.com/@augustcious)

## Lisensi

MIT. Silakan pakai, ubah, dan sebarkan, cantumkan lisensinya.
