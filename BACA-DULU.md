# Lolos Ring oleh emoziq: cara membuat file untuk Play Store

## 1. Buka proyek
1. Pasang Android Studio versi terbaru dari developer.android.com/studio.
2. Ekstrak ZIP ini, lalu di Android Studio pilih **Open** dan pilih folder `LolosRing-Android`.
3. Tunggu "Gradle sync" selesai. Pertama kali butuh internet. Kalau diminta memasang SDK 36, setujui.
4. Kalau ditawari memperbarui Android Gradle Plugin, lewati dulu.

## 2. Coba di HP
1. Di HP, buka Setelan > Tentang ponsel, ketuk Nomor build 7 kali, lalu nyalakan **USB debugging** di Opsi pengembang.
2. Sambungkan HP dengan kabel USB, izinkan, lalu tekan tombol **Run** (segitiga hijau).

## 3. Buat file .aab
1. Menu **Build > Generate Signed App Bundle or APK > Android App Bundle**.
2. Pilih **Create new** untuk membuat keystore. Isi kata sandinya sendiri.
3. **Simpan cadangan file keystore dan kata sandinya.** Keduanya dipakai untuk setiap pembaruan. Jangan dibagikan ke siapa pun.
4. Pilih **release**. Hasilnya `app-release.aab`, biasanya di `app/release/`.

## 4. Unggah
Di Play Console buat aplikasi baru (jenis: Game), isi halaman toko dari folder `Bahan-Toko`, lalu unggah .aab ke jalur pengujian.

## Sebelum mengunggah
- ID aplikasi `com.emoziq.lolosring` permanen setelah unggahan pertama. Mau ganti? Ubah `applicationId` di `app/build.gradle` sekarang.
- Setiap versi baru: naikkan `versionCode` di file yang sama.
- Isi game ada di `app/src/main/assets/index.html`.
