<img width="1366" height="645" alt="Papan Investigasi" src="https://github.com/user-attachments/assets/4244ee06-5eaa-4ac0-98a5-cb6d7ecc83ae" />

# NOIR-CASE OS — Papan Investigasi Unit Khusus

Aplikasi papan investigasi (*detective investigation board*) interaktif berbasis web bertema *noir* dan forensik yang dibuat oleh **studiobuya**. Seluruh tampilan, logika aplikasi, ilustrasi vektor prosedural, dan manajemen basis data lokal dikemas dalam satu file HTML mandiri (`papaninvestigasi.html`) tanpa membutuhkan server backend.

## Fitur Utama

### Kanvas Papan Investigasi & Mode Pencahayaan

* **Kanvas Luas (4000 × 3000 px):** Mendukung navigasi geser (*pan*), pembesaran (*zoom* 35%–175%), serta **Radar Sektor (Minimap)** di pojok kanan bawah untuk berpindah area papan dengan cepat.

* **Dua Tema Permukaan Meja:** Beralih antara tampilan **Meja Gabus (*Tactile Corkboard*)** dengan sorotan lampu meja hangat dan **Kamar Gelap (*Darkroom Light Table*)** dengan kisi merah.

* **Mode Sorot (*Spotlight / Loupe*):** Mengisolasi satu kartu terpilih beserta seluruh benang kaitan yang terhubung dengannya sambil meredupkan elemen lain di papan.

### Artefak & Barang Bukti Forensik

* **Foto Polaroid Subjek:** Mencatat tersangka, saksi kunci, korban, informan, atau subjek tereliminasi (dengan coretan silang merah otomatis). Dilengkapi generator potret vektor *noir* serta unggah foto dari perangkat.

* **Tag Barang Bukti:** Kartu ekshibit forensik dengan nomor kode (`EXH-xx`), ilustrasi bukti, serta verifikasi integritas lampiran foto menggunakan **checksum SHA-256** (Web Crypto API).

* **Catatan Tempel (*Post-it*):** Catatan cepat dalam pilihan warna kuning, merah muda, dan hijau *mint*.

* **Dokumen & Laporan Rahasia:** Lembar laporan dengan fitur **sensor tinta hitam (`█████`)** untuk menyembunyikan informasi rahasia.

* **Peta Sektor TKP:** Integrasi peta gelap interaktif berbasis **Leaflet.js** dengan penanda silang lokasi (`✕`) dan lingkaran radius pencarian.

### Jejaring Benang Kaitan (*Yarn Connections*)

* Menghubungkan dua kartu mana pun dengan mengklik **Pin Merah** secara berurutan.

* Simulasi garis lengkung melandai (*catenary SVG*) dengan bayangan realistis.

* Mendukung 4 kode warna benang (**Merah**, **Kuning**, **Biru**, **Hijau**), label catatan pada selotip kertas (*masking tape*), serta penandaan urutan waktu kejadian antar kartu.

### Analisis, Linimasa & Graf Hubungan

* **Linimasa Kejadian (*Timeline*):** Mengurutkan seluruh kartu secara kronologis dan mendeteksi otomatis jika terjadi konflik urutan waktu pada benang kaitan.

* **Graf Hubungan (*Relationship Graph*):** Visualisasi jejaring simpul melingkar untuk memetakan keterkaitan antar subjek dan barang bukti.

* **Laci Arsip & Filter Lanjutan:** Pencarian cepat berdasarkan nama, kode, sumber informasi, tingkat keyakinan (*rendah*, *sedang*, *tinggi*), status verifikasi, dan rentang tanggal kejadian.

### Manajemen Multi-Kasus & Penyimpanan Lokal

* **IndexedDB & Auto-Save:** Menyimpan banyak berkas kasus secara lokal di browser beserta riwayat **Undo / Redo** (`Ctrl+Z` / `Ctrl+Y`), fitur arsip kasus, duplikasi kasus, dan **Jejak Perubahan (*Audit Trail*)**.

* **Ekspor & Laporan:**

  * Unduh dan muat ulang berkas kasus dalam format `.JSON`.

  * Tangkap gambar papan investigasi menjadi file `.PNG` menggunakan `html2canvas`.

  * Cetak atau simpan laporan kasus lengkap beserta log audit ke format `.PDF`.

* **Kasus Bawaan Siap Pakai:** Dilengkapi skenario bawaan *"KASUS #94-882-B // PEMBUNUHAN DERMAGA TENGAH MALAM"* untuk langsung mengeksplorasi fitur papan.

## Teknologi

* **HTML5, CSS3 & Tailwind CSS (CDN):** Tata letak responsif dengan tekstur permukaan papan dan gaya tipografi forensik.

* **Vanilla JavaScript:** Pengelolaan state kanvas, *drag-and-drop* (mouse & layar sentuh), graf SVG, dan kalkulasi hash SHA-256.

* **IndexedDB API:** Penyimpanan lokal multi-kasus berkapasitas besar di sisi klien.

* **Leaflet.js:** Peta taktis interaktif dengan *tile layer* CartoDB Dark Matter.

* **html2canvas:** Pengambilan tangkapan layar (*snapshot*) kanvas papan investigasi ke format PNG.

## Cara Menjalankan

Aplikasi ini tidak memerlukan proses instalasi atau *build*.

1. Unduh atau *clone* repositori ini:

   ```bash
   git clone https://github.com/username-anda/nama-repositori-anda.git
   ```

2. Buka file `papaninvestigasi.html` langsung menggunakan browser modern (Chrome, Edge, Firefox, atau Safari).

3. *(Opsional)* Gunakan ekstensi seperti **Live Server** di VS Code jika ingin menjalankannya melalui server lokal.

*Catatan: Koneksi internet diperlukan saat membuka aplikasi agar Tailwind CSS, Leaflet.js, tile peta, dan html2canvas dapat dimuat dari CDN.*

## Struktur File

```text
├── papaninvestigasi.html    # Kode utama aplikasi (HTML, CSS, dan JavaScript)
├── LICENSE                  # Teks lisensi MIT
└── README.md                # Dokumentasi repositori
```

## Lisensi

Proyek ini dilisensikan di bawah **MIT License** — lihat file [LICENSE](./LICENSE) untuk detail selengkapnya.

Copyright (c) 2026 **studiobuya**.
