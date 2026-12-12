# Keamanan data rahasia lokal MuseDex

Dokumen ini mencatat keadaan sekarang, yang sudah diperkuat, batasannya, dan
rancangan enkripsi at-rest yang masih memerlukan keputusan sebelum
diimplementasikan.

## Apa yang disimpan di `accounts.json`

Seluruh keadaan aplikasi disimpan sebagai satu file JSON di folder data
aplikasi. Di dalamnya ada nilai yang benar-benar rahasia:

- Kata sandi WebDAV/cloud sync, token otorisasi sync, dan **frasa sandi
  sinkronisasi** itu sendiri (`settings.webdav.*`).
- Token bot WeChat dan client secret QQ (`settings.imChannels[]`).
- API key agen eksternal (`externalAgents[].apiKey`), beserta perintah CLI
  yang dijalankan untuk agen tersebut.
- Token browser bridge dan token MCP lokal, bearer token server MCP
  (`settings.browserBridge.token`, `settings.localMcp.token`,
  `settings.mcpServers[].bearerToken`).
- URL proxy yang dapat memuat kredensial (`accounts[].proxyUrl`,
  `proxyPools[].proxies`, `proxyPools[].subscriptionUrl`).

Cookie dan sesi login akun AI tidak berada di file ini; keduanya hidup di
profil WebView per akun di bawah folder data yang sama.

Paket sinkronisasi antarperangkat (`sync_bundle.rs`) sudah terenkripsi
dengan AES-256-GCM dan kunci turunan PBKDF2-HMAC-SHA256 (120.000 iterasi)
dari frasa sandi pengguna. Masalahnya: frasa sandi itu sendiri disimpan
plaintext di `accounts.json`, jadi enkripsi sinkronisasi hanya sekuat
perlindungan file lokal ini.

## Yang sudah diperkuat

- Di Unix (Linux/macOS, dan Android/iOS yang berbasis Unix), folder data
  aplikasi dibuat/dipertahankan dengan izin `0700` dan `accounts.json`
  dengan izin `0600` — hanya pemilik yang bisa membaca. File sementara
  saat penyimpanan atomik juga dibuat `0600` sejak awal, jadi rahasia tidak
  pernah sesaat terbuka untuk pengguna lain di mesin yang sama.
- File lama dari versi sebelumnya diperbaiki izinnya secara otomatis saat
  dimuat, bukan hanya file baru.
- Tidak ditemukan log yang mencetak isi store atau nilai rahasia. Log trace
  protokol yang ada bersifat opt-in lewat variabel lingkungan dan hanya
  mencetak panjang token, bukan nilainya.

## Batasan yang masih ada (jujur)

- File tetap **plaintext**. Izin file melindungi dari pengguna lain di
  mesin yang sama dan dari salinan file yang bocor tanpa konteks, tetapi
  **tidak** melindungi dari malware atau proses lain yang berjalan sebagai
  pengguna yang sama, dan tidak melindungi bila disk dicuri tanpa enkripsi
  disk (FileVault/BitLocker/LUKS tetap disarankan).
- Di Windows belum ada ACL khusus yang dipasang aplikasi. Folder data
  per-pengguna (`%APPDATA%`) secara bawaan sudah hanya bisa diakses
  pengguna tersebut, jadi risikonya kecil, tetapi memasang ACL eksplisit
  pada file adalah pekerjaan lanjutan yang perlu diuji di Windows asli.
- Profil WebView per akun (cookie login) ikut terlindungi izin folder
  `0700` di Unix, tetapi isinya sendiri tidak dienkripsi oleh MuseDex.

## Rancangan enkripsi at-rest (belum diimplementasikan)

Mengenkripsi file dengan kunci yang disimpan plaintext di sebelahnya hanya
obfuscation dan tidak akan diklaim sebagai keamanan. Enkripsi yang
bermakna membutuhkan kunci yang dilindungi sistem operasi:

1. **Kunci data acak 256-bit** dibuat sekali, dipakai mengenkripsi seluruh
   `accounts.json` dengan AES-256-GCM (crate `aes-gcm` sudah dipakai untuk
   sinkronisasi; format amplop berversi meniru `sync_bundle.rs`).
2. **Kunci disimpan di keychain OS**: Keychain macOS, Credential Manager
   Windows, Secret Service (D-Bus) di Linux — misalnya lewat crate
   `keyring` — serta Android Keystore dan iOS Keychain lewat plugin native
   yang sudah ada.
3. **Migrasi**: saat pertama jalan, file plaintext lama dibaca, dienkripsi,
   ditulis atomik, lalu file plaintext ditimpa. Format lama tetap bisa
   dibaca untuk pemulihan.
4. **Kegagalan keychain**: Linux tanpa Secret Service adalah kasus nyata.
   Pilihan fallback harus diputuskan (lihat di bawah); diam-diam kembali
   ke plaintext tanpa memberi tahu pengguna bukan pilihan.
5. **Kunci hilang = data hilang.** Bila keychain terhapus, store tidak
   bisa dibuka. Perlu jalur pemulihan, misalnya ekspor kunci pemulihan
   yang ditunjukkan sekali ke pengguna, atau frasa sandi pengguna sebagai
   pembungkus kunci kedua.
6. **Sinkronisasi/impor/ekspor** tidak berubah: yang disinkronkan tetap
   paket terenkripsi frasa sandi seperti sekarang; enkripsi lokal hanya
   lapisan tambahan di disk.

### Keputusan yang perlu diambil Brian

- Enkripsi at-rest aktif **secara bawaan** atau opt-in di Pengaturan?
  Bawaan lebih aman, tetapi risiko kunci hilang menimpa semua pengguna.
- Fallback di Linux tanpa Secret Service: minta frasa sandi setiap buka
  aplikasi, simpan kunci dalam file `0600` (jujur dilabeli lebih lemah),
  atau tetap plaintext dengan peringatan jelas?
- Pemulihan: tampilkan kunci pemulihan sekali saat aktivasi, atau andalkan
  sinkronisasi terenkripsi sebagai cadangan?
- Apakah Windows ACL eksplisit dikerjakan bersamaan, mengingat perlu
  pengujian di Windows asli?

Sampai keputusan itu diambil dan implementasinya bisa diuji di tiap
platform (termasuk Android/iOS native), izin file ketat di atas adalah
perlindungan yang berlaku untuk rilis pertama.
