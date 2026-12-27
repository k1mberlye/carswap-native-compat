# Carswap Native Compatibility – patch v3 (experimental)

File pengganti: `src/loader/carswap.c`.

Patch ini mempertahankan penanganan `STATUS_PENDING` dari v2, tetapi menambahkan pemeriksaan ukuran file archive sebelum menunggu event. Tujuannya agar hook tidak menunggu asynchronous read dari file lain yang kebetulan memiliki offset dalam rentang patch.

## Cara pakai
1. Di repository `k1mberlye/carswap-native-compat`, buka `src/loader/carswap.c`.
2. Replace seluruh isi file dengan file `src/loader/carswap.c` dari paket ini.
3. Commit ke `main`. GitHub Actions akan build ulang.
4. Periksa log `carswap.log` setelah pengujian.

## Catatan
Ini masih patch eksperimental. Build sukses hanya membuktikan kompilasi; belum membuktikan kompatibilitas runtime. Backup DLL asli dan jangan gunakan pada sesi online.
