# COS 17 Lockscreen (overlay) — v1.0 Beta

Aplikasi Android (Kotlin, tanpa dependency tambahan) yang menampilkan lockscreen kustom
sebagai overlay `SYSTEM_ALERT_WINDOW` setiap layar menyala. UI-nya `app/src/main/assets/lockscreen_ui.html`
dimuat di WebView transparan oleh `LockscreenService`.

Package: `com.ocms.cos17.lockscreennext` · minSdk 26 · targetSdk/compileSdk 34 · AGP 8.5.2 · Kotlin 1.9.24 · Gradle 8.7

## Build menjadi APK
1. Android Studio (Koala atau lebih baru) → File > Open → pilih folder ini → tunggu Gradle Sync.
2. Build > Build Bundle(s) / APK(s) > Build APK(s).
3. APK debug: `app/build/outputs/apk/debug/app-debug.apk` (atau `./gradlew assembleDebug`).

## Pemakaian
1. Buka aplikasi → **Beri izin Overlay** → aktifkan "Tampilkan di atas aplikasi lain".
2. (Opsional) **Beri akses notifikasi** agar musik & notifikasi tampil di Smart Action Bar.
3. **Start Lockscreen Service**. Tombol **Pratinjau** menampilkan overlay seketika tanpa mematikan layar.
4. Di lockscreen: tekan lama jam = edit font/ukuran/warna; tahan ikon sidik jari = tutup overlay.

## Batasan yang perlu diketahui
- Ini lapisan overlay, bukan pengganti Keyguard sistem. "Buka kunci" = menutup overlay; PIN/pola/sidik jari sistem tidak disentuh.
- Sebagian perangkat menggambar Keyguard di atas overlay. Pada perangkat tersebut overlay terlihat setelah Keyguard sistem dibuka.
- Cuaca bersifat manual (ketuk widget untuk ganti kondisi); belum ada data cuaca langsung.
- Fingerprint hanya simulasi visual (tahan ±0,9 detik), bukan autentikasi biometrik.
- Isi notifikasi disembunyikan secara default (bisa dimatikan di panel edit).
