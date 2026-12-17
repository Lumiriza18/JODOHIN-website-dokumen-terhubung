JODOHIN — Revisi V5

CARA MENJALANKAN
1. Ekstrak folder jodohin-website.
2. Buka folder tersebut di VS Code.
3. Jalankan index.html menggunakan Live Server.
4. Buka menu Arsip, lalu pilih salah satu baris untuk melihat detail arsip.

FITUR V5
- Panel Physical Archive Locator diganti menjadi Detail Arsip & QR Code.
- Saat baris arsip dipilih, panel menampilkan ringkasan, QR kode lokasi, file asli (jika diunggah), dan lokasi buku fisik.
- QR berisi kode unik lokasi arsip, bukan data pribadi atau file dokumen. Saat dipindai di aplikasi, kode tersebut dicocokkan dengan data arsip untuk membuka detailnya.
- Dokumen yang diunggah pada proses Scanning disimpan sebagai Blob di IndexedDB browser. Metadata arsip tetap menggunakan LocalStorage.
- Ditambahkan kolom ringkasan isi arsip pada langkah Verifikasi AI-OCR.
- Tombol Reset Data Demo menampilkan modal konfirmasi sebelum menghapus data demo.
- Ilustrasi buku dan ponsel dipadukan dengan logo JODOHIN dan ditambahkan pada halaman Scanning.

CATATAN PENTING
- Ini masih prototipe frontend. Belum menggunakan backend PHP dan database MySQL.
- QR image dibuat melalui layanan QR generator online dengan payload berupa kode lokasi saja. Tidak mengirim nama pasangan, nomor akta, ringkasan, atau dokumen ke layanan tersebut.
- QR hanya dapat membuka detail pada aplikasi/browser yang memiliki data arsip terkait. Untuk QR yang dapat dibuka lintas perangkat/HP dan lintas petugas, aplikasi harus dihubungkan ke backend dan database online dengan autentikasi.
- Data contoh lama tidak memiliki file asli yang diunggah, sehingga panel akan menampilkan keterangan bahwa file belum tersedia. Arsip baru yang disimpan melalui proses Scanning dapat menyimpan dan membuka file asli.
- Akses kamera HP memerlukan HTTPS atau localhost serta izin kamera dari browser.
- Jangan gunakan data pribadi warga yang sebenarnya pada prototipe publik.
