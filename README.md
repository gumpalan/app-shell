# app-shell (Gumpalan)

Host container aplikasi Flutter yang mengintegrasikan paket fondasi (`core_api`, `core_ui`) dengan modul-modul fitur mandiri (`app-mod-*`).

Aplikasi shell bertanggung jawab atas autentikasi perangkat pada tingkat OS, persistensi sesi kredensial, kunci aplikasi (PIN & biometrik), penanganan status otorisasi, serta perakitan rute dan menu dinamis antar-modul.

---

## Arsitektur Paket & Modul (Mana yang Perlu Di-build?)

Dalam ekosistem klien Gumpalan, terdapat dua jenis repositori Flutter/Dart:

| Repositori | Jenis | Perlu Di-build? | Sumber Dependensi |
| --- | --- | --- | --- |
| `app-core-api` | Dart/Flutter Package | **Tidak** | Ditarik otomatis dari GitHub |
| `app-core-ui` | Dart/Flutter Package | **Tidak** | Ditarik otomatis dari GitHub |
| `app-mod-iot` | Dart/Flutter Package | **Tidak** | Ditarik otomatis dari GitHub |
| `app-shell` | Flutter Application | **Ya** | Repo utama yang Anda clone & build |

> [!NOTE]
> Pengguna **tidak perlu** meng-clone atau mem-build `app-core-api`, `app-core-ui`, maupun `app-mod-*` secara terpisah. Semua paket tersebut sudah diarahkan langsung ke repositori GitHub di `pubspec.yaml` dan akan diunduh otomatis saat menjalankan `flutter pub get`.

---

## Prasyarat Build Mandiri

- **Flutter SDK** `3.24+` (dengan Dart SDK `^3.13.7` sesuai `pubspec.yaml`)
- **Android SDK** (Android Studio / Command-line Tools) dan **JDK 17** (sudah termasuk `keytool` untuk membuat signing key)
- **Git** (dengan akses internet untuk mengunduh paket dari GitHub saat `flutter pub get`)

---

## Panduan Instalasi & Build Sendiri

### 1. Clone Repositori `app-shell`

Anda cukup meng-clone satu repositori ini saja:

```bash
git clone https://github.com/gumpalan/app-shell.git
cd app-shell
```

### 2. Konfigurasi Alamat Server & Modul (`.env`)

Salin template `.env.example` menjadi `.env`, lalu sesuaikan alamat server dan modul yang ingin diaktifkan:

```bash
cp .env.example .env
```

Isi berkas `.env`:

```env
# Alamat server/gateway Gumpalan (tanpa trailing slash)
# Contoh produksi (Cloudflare Tunnel / domain): https://gumpalan.domainanda.com
# Contoh jaringan lokal LAN: http://192.168.1.12:8080
API_URL=https://gumpalan.domainanda.com

# Daftar modul aktif, pisahkan dengan koma.
# Kosongkan untuk mengaktifkan semua modul yang terdaftar di app-shell.
MODULES=iot
```

> [!IMPORTANT]
> Berkas `.env` dibundel ke dalam aplikasi saat proses build. Setiap kali mengubah `API_URL` atau `MODULES`, Anda perlu membangun ulang aplikasi (`flutter build`). Untuk pengujian lokal dengan HP via USB, Anda dapat memakai `http://127.0.0.1:8080` yang dikombinasikan dengan `adb reverse tcp:8080 tcp:8080`, atau memakai IP WiFi/LAN host (hindari IP VPN/WARP `172.16.0.x`).

### 3. Buat Signing Key Sendiri (Keystore Android)

Untuk memasang APK versi release di perangkat Android dengan tanda tangan digital milik Anda sendiri, buat berkas keystore (`.jks`) menggunakan `keytool`:

```bash
keytool -genkey -v \
  -keystore android/upload-keystore.jks \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -alias upload
```

Ikuti pertanyaan interaktif yang muncul (kata sandi keystore, nama, organisasi, dll.). Catat kata sandi dan alias yang Anda gunakan.

Selanjutnya, salin template konfigurasi signing di folder `android/`:

```bash
cp android/key.properties.example android/key.properties
```

Edit `android/key.properties` dan sesuaikan dengan data keystore Anda:

```properties
storePassword=kata_sandi_keystore_anda
keyPassword=kata_sandi_key_anda
keyAlias=upload
storeFile=../upload-keystore.jks
```

> [!WARNING]
> **Jangan pernah** membagikan atau meng-commit berkas `android/key.properties`, `*.jks`, atau `*.keystore` ke repositori publik. Berkas-berkas ini sudah otomatis diabaikan di `android/.gitignore`.
>
> Jika Anda belum membuat `android/key.properties`, proses build release tetap dapat berjalan dengan fallback ke *debug key* (hanya disarankan untuk pengujian internal, bukan penggunaan harian/distribusi).

### 4. Unduh Dependensi & Build Aplikasi

Jalankan perintah berikut di dalam folder `app-shell`:

```bash
# 1. Unduh seluruh dependensi Dart/Flutter & paket GitHub
flutter pub get

# 2. (Opsional) Pastikan tidak ada error analisis atau test
flutter analyze
flutter test

# 3. Build APK Release (universal, cocok untuk semua arsitektur)
flutter build apk --release
```

Opsi build lainnya:
- **APK terpisah per arsitektur (ukuran file lebih kecil):**
  ```bash
  flutter build apk --release --split-per-abi
  ```
- **Android App Bundle (`.aab`, untuk distribusi Play Store):**
  ```bash
  flutter build appbundle --release
  ```

Hasil build tersedia di:
- APK universal: `build/app/outputs/flutter-apk/app-release.apk`
- APK split ABI: `build/app/outputs/flutter-apk/app-arm64-v8a-release.apk` (umum untuk HP modern), `app-armeabi-v7a-release.apk`, `app-x86_64-release.apk`
- App Bundle: `build/app/outputs/bundle/release/app-release.aab`

### 5. Pasang & Daftarkan Perangkat ke Server

1. Pasang berkas `.apk` ke perangkat Android Anda.
2. Buka aplikasi dan tekan tombol pendaftaran perangkat.
3. Setujui perangkat dari terminal server Anda melalui CLI `svc-auth`:
   ```bash
   auth device approve <DEVICE_ID>
   ```
4. Aplikasi akan otomatis masuk ke dashboard setelah disetujui.

---

## Bongkar-Pasang Modul di Sisi Klien

Arsitektur `app-shell` mendukung dua tingkat pemilihan modul:

1. **Aktif/Nonaktif Cepat (Konfigurasi `.env` & Server):**
   - Atur `MODULES=iot,...` di `.env` sebelum build.
   - Di sisi server, `svc-auth` juga mengirimkan daftar modul yang diizinkan untuk perangkat/role melalui `/auth/v1/modules`.
   - Saat ini **Auth** (bawaan shell + `core_api`) dan **IoT** (`app-mod-iot`) adalah modul wajib.

2. **Menambah atau Melepas Paket Modul Permanen (Saat Compile):**
   - **Menambah modul baru (`app-mod-<nama>`):**
     1. Tambahkan dependensi GitHub di `app-shell/pubspec.yaml` (arahkan `ref:` ke branch `main` atau tag rilis tertentu, misal `v1.0.0`):
        ```yaml
        mod_<nama>:
          git:
            url: https://github.com/gumpalan/app-mod-<nama>.git
            ref: v1.0.0
        ```
     2. Daftarkan instance modul tersebut di `lib/modules_registry.dart` pada list `_allModules`.
     3. Jalankan `flutter pub get` lalu build ulang.
   - **Melepas modul opsional:**
     1. Hapus entri modul dari `lib/modules_registry.dart`.
     2. Hapus dependensi modul tersebut dari `app-shell/pubspec.yaml`.
     3. Jalankan `flutter pub get` lalu build ulang.

---

## Pengembangan Lokal Multi-Repo (Untuk Developer)

Secara bawaan, `pubspec.yaml` mengarahkan `core_api`, `core_ui`, dan `mod_iot` ke tag rilis GitHub (`ref: v1.0.0`) agar stabil bagi pengguna yang hanya ingin build mandiri.

Jika Anda sedang mengembangkan paket-paket tersebut secara lokal tanpa harus push ke GitHub setiap kali mengubah kode, gunakan mekanisme `pubspec_overrides.yaml` (sudah masuk `.gitignore`, tidak akan ter-commit):

### 1. Clone Semua Repo Secara Sejajar

```bash
mkdir Gumpalan && cd Gumpalan
git clone https://github.com/gumpalan/app-core-api.git
git clone https://github.com/gumpalan/app-core-ui.git
git clone https://github.com/gumpalan/app-mod-iot.git
git clone https://github.com/gumpalan/app-shell.git
```

### 2. Aktifkan Override Lokal

Di dalam `app-shell/` (dan opsional di `app-mod-iot/` bila ingin menjalankan `flutter test` langsung di sana):

```bash
cd app-shell
cp pubspec_overrides.yaml.example pubspec_overrides.yaml
flutter pub get
```

Isi `pubspec_overrides.yaml` otomatis mengarahkan seluruh paket (termasuk dependensi transitif) ke folder lokal `../app-core-api`, `../app-core-ui`, dan `../app-mod-iot`. Perubahan kode di paket mana pun langsung aktif saat `flutter run` atau `flutter test`.

> [!TIP]
> Untuk kembali menguji resolusi dari GitHub persis seperti pengguna akhir, hapus sementara atau rename `pubspec_overrides.yaml` lalu jalankan `flutter pub get`.

### 3. Alur Rilis & Pembuatan Tag Versi

Karena `app-mod-iot` dan `app-shell` sama-sama merujuk ke `core_api` dan `core_ui`, pastikan tag versi (`ref:`) keduanya selalu sama agar tidak terjadi konflik resolusi Git di `flutter pub get`.

Urutan rilis saat menaikkan versi (misal ke `v1.0.0` atau `v1.1.0`):
1. Push & buat tag di `app-core-api` dan `app-core-ui`:
   ```bash
   git tag v1.0.0 && git push origin main --tags
   ```
2. Pastikan `ref:` di `app-mod-iot/pubspec.yaml` mengarah ke tag tersebut, lalu push & buat tag di `app-mod-iot`:
   ```bash
   git tag v1.0.0 && git push origin main --tags
   ```
3. Pastikan `ref:` di `app-shell/pubspec.yaml` mengarah ke tag yang sama, lalu push perubahan `app-shell`.

---

## Struktur Direktori

```text
app-shell/
├── .env.example                    # Template konfigurasi variabel lingkungan
├── android/
│   ├── key.properties.example      # Template konfigurasi signing Android
│   └── app/build.gradle.kts        # Konfigurasi build & signing release
├── lib/
│   ├── app.dart                    # MaterialApp.router, tema, lock observer & splash guard
│   ├── main.dart                   # Entry point eksekusi & loader .env
│   ├── modules_registry.dart       # Registri modul fitur & filter aktif
│   ├── router.dart                 # Konfigurasi GoRouter komposit & HomeScreen 3-tab
│   ├── screens/
│   │   ├── auth_status_screen.dart # Pemantauan status & instruksi approve CLI
│   │   ├── landing_screen.dart     # Onboarding pendaftaran perangkat otomatis
│   │   └── settings_screen.dart    # Pengaturan shell, PIN/biometrik & modul default
│   └── services/
│       ├── app_lock_service.dart   # Manajemen PIN & biometrik lokal
│       ├── auth_service.dart       # Orkestrasi auth, token storage & fingerprinting
│       └── shell_settings_service.dart # Persistensi modul dashboard default
└── test/
    ├── register_flow_test.dart     # Unit & widget test alur pendaftaran, approve & revoke
    └── widget_test.dart            # Smoke test startup aplikasi
```

---

## Alur Autentikasi dan State Machine Navigasi

Aplikasi shell mengelola alur startup dan proteksi akses secara otomatis:

```text
             ┌────────────────┐
             │ Cold Start App │
             └───────┬────────┘
                     │ (Periksa device_id lokal & verifikasi ke svc-auth)
                     ▼
             ┌───────────────┐
       ┌─────┤ _resolveRoute ├─────┐
       │     └───────┬───────┘     │
 (Belum ada)         │ (Pending/   │ (Approved)
       ▼             │  Revoked)   ▼
┌──────────────┐     │      ┌────────────┐
│   Landing    │     ▼      │    Home    │
│  Screen (/)  │  ┌───────┐ │Screen(/home│
└──────┬───────┘  │ Status│ └─────┬──────┘
       │          │ Screen│       │
       │(Daftar)  │(/auth/│       │ (Auto-guard tiap 10 dtk:
       └─────────>│status)│<──────┘  Deteksi revoke dari admin)
                  └───┬───┘
                      │
                      │ (Approved via polling)
                      └───────────> (/home)
```

1. **`/` (LandingScreen)**: Ditampilkan saat perangkat belum pernah terdaftar. Tombol pendaftaran mengekstrak identitas hardware secara otomatis dan mengirimkannya ke `svc-auth`.
2. **`/auth/status` (AuthStatusScreen)**: Menampilkan status persetujuan perangkat (`Menunggu` / `Dicabut`), Device ID, dan perintah CLI admin (`auth device approve <DEVICE_ID>`). Melakukan polling berkala setiap 10 detik.
3. **`/home` (HomeScreen)**: Layar utama 3 tab (**Dashboard**, **Menu**, **Pengaturan**) yang merangkai modul fitur aktif. Dilengkapi **Auto-Guard** untuk memverifikasi status perangkat di latar belakang; jika akses dicabut oleh admin, token sesi dihapus dan pengguna dialihkan seketika ke halaman status.

---

## Hardware Fingerprint Deterministik

Untuk mencegah pendaftaran perangkat ganda pada basis data, `AuthService` membentuk identitas perangkat unik berbasis atribut platform perangkat keras:

- **Android:** Kombinasi build ID, hardware model, dan device fingerprint (`Settings.Secure.ANDROID_ID` / atribut perangkat).
- **iOS:** Vendor identifier (`identifierForVendor`) dan versi sistem operasi.
- **Linux:** Nilai unik `machine-id` sistem (`/etc/machine-id`).
- **macOS:** Nilai `systemGUID` dan nama mesin.
- **Windows:** Hardware device ID sistem operasi.

---

## Menjalankan di Mode Pengembangan & Pengujian

```bash
# Menjalankan aplikasi pada emulator/perangkat terhubung
flutter run

# Analisis kode statis
flutter analyze

# Eksekusi seluruh pengujian unit dan widget
flutter test
```

---

## Lisensi dan Dependensi

- `flutter_dotenv` (MIT) - Loader variabel lingkungan `.env`.
- `device_info_plus` (BSD-3-Clause) - Ekstraksi informasi perangkat keras dan platform.
- `go_router` (BSD-3-Clause) - Router deklaratif dan komposit.
- `shared_preferences` (BSD-3-Clause) - Persistensi penyimpanan lokal.
- `local_auth` (BSD-3-Clause) - Autentikasi biometrik perangkat.
- `flutter_svg` (MIT) - Rendering aset ikon vektor SVG.
- `core_api` (Internal) - Klien HTTP dan kontrak antarmuka autentikasi.
- `core_ui` (Internal) - Desain sistem tema dan kontrak modul.
- `mod_iot` (Internal) - Modul fitur antarmuka IoT.
