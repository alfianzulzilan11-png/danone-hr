# Danone HR Android (WebView)

Project Android sederhana yang membuka portal resmi Danone Sunfish HR di dalam aplikasi.

## Catatan penting
- Aplikasi ini bukan aplikasi resmi Danone dan tidak mengubah sistem/akses Sunfish HR.
- Login dilakukan langsung pada halaman resmi; jangan kirim password kepada pembuat aplikasi.
- Aplikasi hanya mengizinkan navigasi halaman utama pada `danone.sunfishhr.com`. Tautan ke domain lain dibuka di browser.
- Fitur portal seperti unggah dokumen, unduh berkas, SSO, atau autentikasi khusus dapat memerlukan penyesuaian setelah diuji di perangkat.
- Gunakan hanya jika diizinkan oleh kebijakan IT/keamanan Danone.

## Membuat APK
1. Instal Android Studio versi stabil.
2. Pilih **Open** lalu pilih folder `DanoneHR_Android_Project`.
3. Tunggu Gradle Sync selesai (Android Studio akan mengunduh Android Gradle Plugin yang diperlukan).
4. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. APK debug biasanya ada di `app/build/outputs/apk/debug/app-debug.apk`.

Minimum Android: 6.0 (API 23). Target SDK: 35.
