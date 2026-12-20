# Arsitektur Super Clone

## Stack
- Expo Router + React Native + TypeScript (starter Mobile Dev yang disediakan platform)
- AsyncStorage untuk metadata clone dan preferensi lokal
- MVVM ringan: state/persistence dipisah sebagai model lokal di layar utama karena prototipe tidak memerlukan server
- Material-inspired UI dengan komponen React Native dan ikon Ionicons

## Design
- **Gaya terpilih:** Aurora Utility — utilitas mobile yang terasa aman, cepat, dan premium.
- **Design Movement:** neo-minimal utility dengan aksen aurora biru–ungu.
- **Core Principles:** ringkas, dapat dipindai, jujur terhadap status, dan memberi kontrol destruktif secara eksplisit.
- **Color Philosophy:** biru memberi rasa tepercaya; ungu menandai ruang clone yang berbeda; permukaan terang/gelap menjaga keterbacaan.
- **Layout Paradigm:** header informatif, hero action yang dominan, lalu daftar berbasis kartu dan bottom navigation.
- **Signature Elements:** avatar ikon aplikasi berbentuk squircle, badge Clone ungu, dan panel hero dua warna.
- **Interaction Philosophy:** aksi utama selalu terlihat; pencarian/filter memperkecil beban kognitif; hapus meminta konfirmasi.
- **Animation:** perubahan status clone memakai indikator progres singkat dan transisi opacity/layout bawaan.
- **Typography System:** hierarki tegas; judul 30px, section 18px, body 14–16px, label 11–12px.
- **Brand Essence:** ruang kerja dual-account yang transparan untuk pengguna Android; tenang, praktis, jujur.
- **Brand Voice:** “Kelola akun keduamu tanpa membuat daftar aplikasi berantakan.” dan “Clone tercatat sebagai launcher workflow—bukan virtualisasi palsu.”
- **Wordmark & Logo:** mark dua kotak bertumpuk dengan titik pusat sebagai simbol dua ruang.
- **Signature Brand Color:** #6C5CE7.

## Batasan platform
Expo Mobile Dev tidak dapat menggantikan APK Android pihak ketiga atau membuat isolated storage untuk aplikasi lain. Karena itu prototipe mengimplementasikan katalog metadata clone, pemilih aplikasi contoh, penamaan, persistence, dan launcher intent placeholder dengan status yang jujur. Implementasi virtual container penuh memerlukan proyek Android native khusus, virtualization engine, atau hak sistem yang tidak tersedia untuk aplikasi biasa dan berisiko melanggar kebijakan Android/Play Store.
