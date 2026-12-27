# Carswap 2.1 – eksperimen kompatibilitas Tequila Native 0.7.2

## Apa yang diubah

Versi ini mempertahankan hook `NtReadFile` milik Carswap dan menambahkan jalur untuk pembacaan asynchronous:

1. Saat `NtReadFile` mengembalikan `STATUS_PENDING`, request yang relevan disimpan berdasarkan alamat `IO_STATUS_BLOCK`.
2. IAT `GetOverlappedResult` di `tequila_native.dll` di-hook.
3. Setelah `GetOverlappedResult` menyatakan operasi selesai, jumlah byte aktual dipakai untuk menerapkan patch Carswap ke buffer.

Ini menargetkan pola yang terlihat di Tequila 0.7.2 `native/crates/tequila-pc/src/system/files.rs` (ReadFile dengan OVERLAPPED lalu GetOverlappedResult).

## Status dan batasan

**SOURCE PATCH EKSPERIMENTAL — BELUM DIKOMPILASI ATAU DIUJI DI GAME.** Ini bukan DLL siap pasang. Jangan mengganti DLL yang berfungsi dengan hasil build yang belum diuji. Simpan backup `carswap.dll` asli.

Implementasi ini mengasumsikan layout awal `OVERLAPPED` kompatibel dengan `IO_STATUS_BLOCK` pada Windows (status dan information), dan bahwa `GetOverlappedResult` dipanggil melalui IAT `tequila_native.dll`. Itu sesuai pola Windows yang digunakan source Tequila, tetapi tetap harus divalidasi pada build target.

## Build

1. Buka **x64 Native Tools Command Prompt for VS 2022**.
2. Jalankan `src\loader\build.cmd` dari folder tersebut.
3. Hasil `carswap.dll` akan dibuat di `src\loader`.
4. Jangan pasang sebelum diuji dengan salinan game/mod dan backup DLL original.

## Log yang diharapkan

Pada startup, versi ini akan menambahkan:

`overlapped completion: yes`

Saat request asynchronous selesai, log seharusnya menunjukkan `part N given` jika archive lolos pemeriksaan versi/original bytes. Jika `overlapped completion: NO`, hook completion tidak terpasang dan patch asynchronous tidak akan diterapkan.

## File sumber

`src/loader/carswap.c` adalah source Carswap 2.1 dengan perubahan eksperimen. File patch tidak mengubah `.carpatch` maupun archive game.
