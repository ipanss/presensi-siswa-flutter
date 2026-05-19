# 📱 Aplikasi Presensi Siswa Online

Aplikasi presensi siswa berbasis Flutter yang terhubung dengan Firebase Cloud Firestore untuk penyimpanan data secara realtime.

## ✨ Fitur
- 🔐 Login Siswa & Admin
- ⏰ Jam Realtime
- ✅ Absen Masuk & Pulang
- 📊 Dashboard Admin (Statistik, Tambah Siswa, Hapus, Reset)
- ☁️ Data tersimpan di Firebase Firestore

## 🛠️ Teknologi
- Flutter (Dart)
- Firebase Core & Cloud Firestore

## 📸 Screenshot Aplikasi

### Halaman Login
![Login](screenshots/login.png)

### Dashboard Siswa
![Siswa](screenshots/siswa.png)

### Dashboard Admin
![Admin](screenshots/admin.png)

### Data di Firebase
![Firebase](screenshots/firebase.png)

## 🚀 Cara Menjalankan
1. Clone repository ini
2. Buka file `main.dart`
3. Buat project Firebase dan aktifkan **Cloud Firestore**
4. Ganti konfigurasi Firebase di `main.dart` bagian `FirebaseOptions` dengan milikmu:
   ```dart
   options: const FirebaseOptions(
     apiKey: "API_KEY_KAMU",           
     authDomain: "AUTH_DOMAIN_KAMU",   
     projectId: "PROJECT_ID_KAMU",     
     storageBucket: "STORAGE_BUCKET_KAMU",    
     messagingSenderId: "SENDER_ID_KAMU",     
     appId: "APP_ID_KAMU",             
   ),
   ```
5. Jalankan `flutter pub get` dan Run aplikasi.

