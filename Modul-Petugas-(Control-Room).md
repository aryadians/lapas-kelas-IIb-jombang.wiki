# 👮 Panduan Modul Petugas (Control Room)

Modul ini dikhususkan untuk Petugas Jaga yang bertugas memanggil antrian dan memantau situasi ruang kunjungan melalui Dashboard 3D.

---

## 1. Login & Akses Sistem
Untuk masuk ke Control Room, petugas wajib menggunakan akun yang telah terdaftar.

1.  Buka URL aplikasi: `/petugas/login`
2.  Masukkan **NIP (Nomor Induk Pegawai)** dan **Password**.
3.  Klik tombol **Masuk**.
4.  Jika berhasil, Anda akan langsung diarahkan ke halaman **Control Room 3D**.

> **Catatan:** Jangan berikan password Anda kepada orang lain demi keamanan data Lapas.

---

## 2. Dashboard Monitoring 3D
Halaman utama petugas menampilkan visualisasi ruang tunggu dalam bentuk kartu 3D.

* **Kartu Hijau:** Menandakan loket/petugas sedang *Idle* (Siap memanggil).
* **Kartu Merah:** Menandakan loket sedang melayani pengunjung.
* **Real-time Update:** Data di layar akan berubah otomatis tanpa perlu di-refresh jika ada pendaftaran baru dari depan.

---

## 3. Manajemen Antrian (Voice Announcer)
Sistem ini menggunakan teknologi *Text-to-Speech* (Robot Suara) untuk memanggil nomor antrian. Pastikan speaker komputer dalam keadaan **Menyala (ON)**.

### A. Memanggil Antrian Baru
1.  Lihat daftar antrian yang masuk di sisi kanan layar ("Antrian Menunggu").
2.  Klik tombol biru **"Panggil Berikutnya"**.
3.  Sistem akan otomatis membunyikan suara: *"Nomor Antrian A-001, Silakan menuju Loket 1"*.

### B. Memanggil Ulang (Recall)
Jika pengunjung tidak merespons atau tidak mendengar panggilan pertama:
1.  Klik tombol kuning ikon **Speaker / Panggil Ulang**.
2.  Sistem akan mengulangi suara panggilan yang sama.
3.  Lakukan maksimal 3 kali.

### C. Menandai Tidak Hadir (Skip)
Jika setelah dipanggil 3 kali pengunjung tidak muncul:
1.  Klik tombol merah **"Lewati / Tidak Hadir"**.
2.  Nomor antrian tersebut akan dilempar ke daftar "Terlewat".
3.  Sistem siap memanggil nomor urut berikutnya.

---

## ⚠️ Troubleshooting Suara
Jika suara robot tidak keluar saat tombol ditekan:
1.  Cek volume speaker komputer/laptop.
2.  Perhatikan *Address Bar* browser (di sebelah URL). Jika ada ikon "Speaker dicoret", klik dan pilih **"Allow Audio/Sound"**.
3.  Disarankan menggunakan browser **Google Chrome** atau **Microsoft Edge** versi terbaru.