# Kias Idiom — Proyek Android APK (Offline)

Proyek **Capacitor Android** siap-build untuk aplikasi **Kias** (4.000 Idiom Bahasa Indonesia, 4 Gaya Kalimat, Studio Tulis Cerdas dengan Prediksi Kata Selanjutnya, dan Mode Lirik Lagu). Seluruh data dan Tailwind CSS sudah dibundel secara lokal di folder `www/` sehingga aplikasi berjalan **100% offline** di HP Android.

## Struktur Proyek
- `www/index.html` — Aplikasi web Kias (4.000 idiom + tema terang/gelap otomatis mengikuti sistem Android)
- `www/tailwindcss.min.js` — Tailwind CSS lokal (offline)
- `www/manifest.json` & `www/icon.svg` — Manifest & ikon aplikasi
- `android/` — Proyek native Android (siap dibuka di Android Studio / dibangun dengan Gradle)
- `.github/workflows/build-apk.yml` — Workflow otomatis untuk build `.apk` di GitHub Actions tanpa perlu Android Studio

---

## Cara Build File `.APK`

### Opsi 1: Menggunakan Android Studio (Paling Mudah di Komputer)
1. Buka **Android Studio**.
2. Pilih **Open**, lalu arahkan ke folder `android/` di dalam proyek ini.
3. Tunggu Gradle sinkronisasi selesai.
4. Klik menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. File `.apk` akan tersedia di:
   `android/app/build/outputs/apk/debug/app-debug.apk`
6. Salin file `.apk` tersebut ke HP Android Anda lalu ketuk untuk menginstal.

### Opsi 2: Menggunakan Terminal / Baris Perintah (Membutuhkan Android SDK & Java 17)
```bash
npm install
npm run apk:debug
```
Hasil `.apk` berada di `android/app/build/outputs/apk/debug/app-debug.apk`.

### Opsi 3: Build `.APK` Otomatis di Cloud (Tanpa Instal Android Studio)
1. Unggah folder proyek ini ke repositori GitHub Anda.
2. Buka tab **Actions** → pilih workflow **Build Android APK (Kias Idiom)** → klik **Run workflow**.
3. Setelah selesai (~2–3 menit), unduh file `kias-idiom-android-apk` (berisi `app-debug.apk`) dari bagian **Artifacts**.
