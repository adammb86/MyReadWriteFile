# MyReadWriteFile

Demo membaca dan menulis file teks di penyimpanan internal Android (Java).

## Yang bisa dicoba

- Tekan **Save File** setelah mengisi judul dan isi untuk membuat file.
- Tekan **Open File** untuk memilih file dari daftar.
- Tekan **New File** untuk mengosongkan form.

## Isi proyek

- `MainActivity.java`: tombol dan daftar file
- `FileHelper.java`: fungsi baca dan tulis file

## Kebutuhan

- Android Studio 3.1 sampai Arctic Fox (2020.3.1), bisa diunduh dari [arsip Android Studio](https://developer.android.com/studio/archive)
- JDK 8
- Android SDK Platform 27
- Ponsel atau emulator Android 5.0 (API 21) ke atas

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/MyReadWriteFile.git
   ```

2. Buka foldernya di Android Studio, lalu pilih JDK 8 di **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
3. Tunggu sinkronisasi Gradle selesai, pilih emulator atau ponsel, lalu tekan **Run**.

Dari terminal, dengan JDK 8 dan perangkat yang sudah tersambung:

```bash
cd MyReadWriteFile
./gradlew installDebug
```

Di Windows, pakai `gradlew.bat installDebug`.

## Catatan

- Di `FileHelper.writeToFile`, file sudah dibuka tetapi isinya belum ditulis, jadi file yang tersimpan masih kosong. Tambahkan `outputStreamWriter.write(data);` dan `outputStreamWriter.close();` setelah baris yang membuka file.
- Proyek ini dibuat pada 2018 dengan Android Gradle Plugin 3.1.3. Android Studio yang lebih baru dari versi di atas meminta plugin itu diperbarui dulu, dan kodenya mungkin perlu disesuaikan.
