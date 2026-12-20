# Super Clone — App Cloner & Dual Account

Prototipe mobile Expo/React Native dengan UI berbahasa Indonesia untuk mengelola katalog clone dan alur dual-account. Identitas visual dibuat original dengan aksen aurora biru–ungu.

## Menjalankan

```bash
pnpm install
pnpm dev:metro
```

Preview web tersedia melalui Expo Metro. Untuk Android dengan perangkat/emulator yang sudah terhubung:

```bash
pnpm android
```

Pemeriksaan kode:

```bash
pnpm check
```

## Fitur yang tersedia

- Beranda dengan grid metadata clone, rename, delete, dan buka workflow.
- Pemilih aplikasi dengan pencarian serta filter kategori.
- Multiple clone per aplikasi (mis. WhatsApp Clone 1 dan Clone 2).
- Persistence lokal memakai AsyncStorage.
- Mode terang/gelap, bahasa Indonesia/English, PIN 4 digit, dan hapus semua clone.
- Progress saat membuat metadata clone dan status “Siap dibuka”.

## Permission

Konfigurasi Android hanya memakai `POST_NOTIFICATIONS` dari starter untuk kebutuhan notifikasi. `QUERY_ALL_PACKAGES` belum digunakan karena Expo managed tidak dapat membaca PackageManager secara native. Jangan menambahkan permission luas tanpa kebutuhan dan justifikasi.

## Batasan cloning Android

Aplikasi Android biasa tidak dapat menyalin APK aplikasi lain, mengganti sandbox/data directory-nya, atau menjalankan dua proses aplikasi pihak ketiga dengan data terisolasi hanya menggunakan PackageManager. Cloning penuh memerlukan virtual container/virtualization engine native, integrasi sistem, dan kompatibilitas per aplikasi. Prototipe ini **tidak memalsukan** kemampuan tersebut: ia menyimpan metadata clone, mengelola nama dan status, serta menyiapkan launcher workflow. Tombol Buka memberi penjelasan batasan saat dijalankan.

Untuk implementasi production-grade native, lanjutkan dengan proyek Kotlin terpisah yang memiliki virtualization layer dan uji legal/kompatibilitas per target aplikasi. Notifikasi terpisah dan shortcut home screen juga membutuhkan modul native Android tambahan.
