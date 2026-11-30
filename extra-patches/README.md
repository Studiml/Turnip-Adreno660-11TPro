# extra-patches

Taruh file `.patch` di folder ini (format unified diff untuk `patch -p1` terhadap sumber Mesa).

Dipakai lewat workflow **Turnip Lab A660**: isi `extra_patches` dengan nama file (pisahkan dengan koma), lalu pilih `extra_mode`.

Catatan:
- Hanya file berekstensi `.patch` yang dibaca. File ini (README) diabaikan.
- Nama file hanya boleh berisi huruf, angka, titik, garis bawah, dan strip.
- Baca isi patch sebelum memakainya, karena kodenya masuk ke driver Anda.
- Patch yang tidak cocok dengan versi Mesa membuat varian itu gagal. Itu disengaja.
