# Turnip Adreno 660

Build khusus driver Vulkan **Mesa Turnip** untuk **Adreno 660 (Snapdragon 888)**, dikemas dalam format **AdrenoTools** (`libadrenotools`) supaya bisa diimpor langsung oleh aplikasi yang mendukung pemilih driver.

Dibuat untuk pemakaian pribadi dan dipakai bersama **Peanuts Native**, **BOTW Recomp**, dan **TOTK Recomp**. Repo ini hanya berisi driver grafis dan skrip build. Tidak ada game, aset, atau file milik pihak lain.

> **Status: eksperimental.** Tidak ada jaminan apa pun. Gunakan dengan risiko sendiri.

## Isi driver (build Mesa 26.3.1)

- Mesa **26.3.1** (dari tarball resmi, bukan branch, supaya hasil bisa direproduksi)
- Hanya driver Vulkan **freedreno** dengan backend **KGSL**, build `release`, LTO, `b_ndebug`
- Target Android API 26 (`minApi: 26`), arsitektur `aarch64`
- Patch:
  - `mesa-implement-android_stub.patch`: pustaka stub Android supaya driver bisa dimuat saat runtime
  - `mesa-android-include-all-vulkan-extension.patch`: membuka semua ekstensi Vulkan yang sudah diimplementasikan
- Opsional (lewat input workflow): algoritma autotune bawaan, flag CPU aman

## Memasang driver

1. Buka [Releases](https://github.com/Studiml/Turnip-Adreno660-11TPro/releases), pilih varian untuk **Adreno 660**, lalu unduh ZIP driver di bagian **Assets**. Nama file bisa berbeda antarversi, misalnya `Turnip-Peanuts-A660-*.zip`. Hindari `Source code (zip)`. Build otomatis ditandai sebagai prarilis. Artefak di tab **Actions** bisa kedaluwarsa.
2. Impor file **zip apa adanya** (jangan diekstrak) lewat menu pemilih driver di aplikasi. Letak menunya berbeda-beda per aplikasi.
3. Pilih driver tersebut dan jalankan ulang aplikasinya.

Cek versi Android minimum di catatan rilis atau kolom `minApi` di `meta.json`. Misalnya, build Peanuts `2648b2059f1` memerlukan Android 12 (API 31) dan memakai `vulkan.ad0660.so`. Build lama bisa memakai `libvulkan_freedreno.so`. Biarkan nama berkas di dalam ZIP tetap seperti aslinya.

Kalau sudah pakai [Driver Driver](https://github.com/chosen-man/driver-driver/blob/main/docs/start/id.md), buka mode **Lanjutan → Kreator → Tambah**, masukkan `Studiml/Turnip-Adreno660-11TPro`, lalu pilih **Tambah sumber → Selesai**. Kalau daftar kosong, nonaktifkan **Filter → Sembunyikan prarilis GitHub**. Pengaturan ini berlaku untuk semua kreator. Aktifkan kembali setelah selesai jika hanya ingin melihat rilis stabil.

## Membangun sendiri

Buka **Actions → Turnip Lab A660 → Run workflow**, lalu pilih opsi:

| Input | Fungsi |
| --- | --- |
| `mesa_version` | Versi Mesa. Patch sudah terbukti cocok di 26.3.1 |
| `all_extensions` | Aktifkan semua ekstensi Vulkan |
| `autotune` | Algoritma autotune bawaan: `bandwidth`, `prefer_gmem`, `prefer_sysmem`, `profiled`, `profiled_imm` |
| `build_all_autotune` | Bangun 4 varian sekaligus (`bandwidth`, `prefer_gmem`, `prefer_sysmem`, `profiled`) |
| `cpu_flags` | Tambah `-march=armv8.2-a+dotprod+fp16` |
| `cpu_tune` | Tambah `-mtune=cortex-a78` (dampak sangat kecil) |

Nama varian mengikuti pola `a660-<autotune>[-cpu][-tune][-noext]`, misalnya `a660-prefer-gmem-cpu`. Nama itu juga muncul di `meta.json` dan nama file zip.

Setiap varian yang berhasil dibangun langsung muncul di **Releases** dengan tag `<mesa_version>-<varian>`. Menjalankan ulang varian yang sama memperbarui rilis dengan tag itu. Kalau ada varian yang ingin dijadikan driver andalan, ubah rilisnya dari pre-release menjadi rilis biasa lewat GitHub.

Log build mencetak isi cross file, daftar `NEEDED`/`SONAME` driver, dan simbol penting. Itu berguna kalau driver gagal dimuat.

## Pengaturan runtime (tanpa build ulang)

Bisa dipakai kalau aplikasi mendukung variabel lingkungan untuk driver. Ubah satu per satu dan bandingkan:

- `TU_AUTOTUNE_ALGO=bandwidth|profiled|profiled_imm|prefer_sysmem|prefer_gmem`
- `TU_AUTOTUNE_FLAGS=big_gmem`
- `TU_DEBUG=gmem`, `sysmem`, `forcebin`: memaksa mode render tertentu
- `TU_DEBUG=nobin`, `noubwc`: untuk mencari sumber glitch. Ini alat diagnosis, bukan peningkat performa

## Hasil uji

Ukur di adegan yang sama selama 3-5 menit, dengan suhu awal perangkat yang mirip. Ulangi dua kali untuk varian yang tampak berbeda.

- **Perangkat:** [isi model HP], Snapdragon 888 / Adreno 660
- **Sistem:** [isi versi Android / HyperOS]

| Varian | Aplikasi + versi | Game / adegan | Rata-rata FPS | 1% low | Suhu | Catatan |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

## Pemecahan masalah

**Driver tidak termuat atau aplikasi langsung menutup**
- Lihat log aplikasi dan cari `dlopen failed`, `cannot locate symbol`, atau `SIGILL`.
- Pastikan build tidak memakai flag CPU di atas Armv8.2.
- Cek bagian `NEEDED` di log build: pustaka privat Android sebaiknya tidak muncul.
- Coba varian tanpa `all_extensions` dan varian tanpa flag CPU.

**Glitch grafis**
- Coba `TU_DEBUG=noubwc` atau `TU_DEBUG=nobin` untuk mempersempit penyebab.
- Bandingkan dengan varian `bandwidth` (bawaan Mesa).

## Catatan teknis (pengamatan pada Mesa 26.3.1)

- `-ffast-math` dan `-march=armv8.4-a` tidak dipakai: risiko crash dan glitch, manfaat hampir nol karena beban berat ada di GPU.
- `storageBuffer8BitAccess` di Turnip bergantung pada info GPU, bukan nilai literal, dan `uniformAndStorageBuffer8BitAccess` memang bernilai `false` di kode. Keduanya tidak dipaksa.
- Variabel `sysmem_cost` sudah tidak ada: autotune ditulis ulang. Sebagai gantinya, algoritma bawaan dipilih lewat input `autotune`.
- Perbaikan KGSL untuk poll dengan timeout 0 tampaknya sudah ada di Mesa 26.3.1, jadi patch tambahan tidak diperlukan.
- Versi NDK tidak berhubungan dengan versi Android perangkat. Yang berpengaruh adalah level API target (di sini 26).

## Kredit dan lisensi

- [Mesa](https://gitlab.freedesktop.org/mesa/mesa) (lisensi MIT), sumber driver Turnip
- [nihui/mesa-turnip-android-driver](https://github.com/nihui/mesa-turnip-android-driver): patch stub Android dan patch ekstensi, serta resep build yang menjadi dasar repo ini
- [v3kt0r-87/Mesa-Turnip-Builder](https://github.com/v3kt0r-87/Mesa-Turnip-Builder): petunjuk build Mesa Turnip
- [lizhangqu/dlfcn_compat](https://github.com/lizhangqu/dlfcn_compat): pemuatan pustaka sistem Android lewat `dlopen`
- [libadrenotools](https://github.com/bylaws/libadrenotools): mekanisme pemuatan driver kustom

Repo ini tidak berafiliasi dengan Nintendo, Qualcomm, atau pengembang aplikasi yang disebut di atas. Tambahkan file `LICENSE` di repo ini untuk skrip dan workflow milik Anda sendiri.
