# Carswap Native Compatibility — build pipeline (baseline)

Repo ini menyiapkan build Windows x64 otomatis untuk source upstream Carswap 2.1 yang kamu berikan.

## Penting

Workflow ini **hanya membangun source Carswap 2.1 asli**. Ini belum merupakan perbaikan kompatibilitas Tequila Native dan tidak boleh dianggap sebagai DLL Native-fixed. Tujuannya memvalidasi pipeline build terlebih dahulu sebelum mengubah perilaku hook asynchronous secara benar.

## Cara pakai

1. Upload seluruh isi folder ini ke repository `k1mberlye/carswap-native-compat` pada branch `main` (pertahankan folder `.github/workflows`).
2. Buka tab **Actions**.
3. Pilih workflow **Build Carswap (Windows x64)**.
4. Klik **Run workflow**.
5. Jika build sukses, buka hasil run dan unduh artifact `carswap-windows-x64`.

## Hasil

Artifact berisi `carswap.dll` hasil kompilasi MSVC x64 dan README upstream. Jangan mengganti DLL yang dipakai game dengan baseline ini sebagai “fix”; binary tersebut masih source upstream tanpa perubahan Native.

## Source

Source loader dan komponen installer/core disalin dari source archive Carswap 2.1 yang diberikan pengguna. Hak cipta dan lisensi mengikuti upstream; lihat `LICENSE` dan header masing-masing komponen.
