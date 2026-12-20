# Requirements — Super Clone

## Produk
Aplikasi mobile berbahasa Indonesia bernama “Super Clone - App Cloner & Dual Account” dengan identitas visual original, bukan menyalin logo/aset Super Clone.

## Fitur wajib
- Beranda dengan branding, CTA Tambah Clone, grid clone, badge Clone, buka/ganti nama/hapus.
- Pemilih aplikasi dengan pencarian, filter Semua/Sosial Media/Chat/Game/Lainnya, status sudah di-clone, dan alur Clone Sekarang.
- Satu aplikasi dapat memiliki lebih dari satu metadata clone.
- Pengaturan tema, PIN 4 digit, bahasa Indonesia/English, versi, dan hapus semua clone.
- Persistence lokal untuk clone, tema, bahasa, dan PIN.
- README menjelaskan build, permission, dan batasan teknis.

## Reconcile platform
Aplikasi biasa tidak dapat meng-clone dan mengisolasi data aplikasi pihak ketiga secara penuh. Produk harus menyatakan hal ini secara visible; tidak boleh mengklaim WhatsApp/Instagram benar-benar berjalan dalam container terisolasi bila belum ada virtualization engine native. Implementasi saat ini adalah functional catalog/launcher workflow.

## Acceptance
- Tidak ada tombol utama kosong.
- Menambah clone memperbarui grid dan tersimpan setelah reload.
- Rename dan delete bekerja dengan konfirmasi.
- Filter dan pencarian bekerja pada daftar aplikasi.
- Pengaturan tema, bahasa, PIN, dan hapus semua clone dapat digunakan.
