# Tuntas

Satu perkara dari kabar pertama sampai keputusan. Tuntas menyambungkan tiga demo tanpa mengubahnya: Cakrawala (kabar), Usut (periksa), dan Selisik (putuskan). Semua data fiktif.

- `./build.sh` menggabungkan `src/` menjadi `demo/index.html`. Folder `cakrawala`, `usut`, dan `selisik` harus berada di sebelah folder ini.
- Harus dibuka lewat server web, karena ketiga aplikasi dimuat di dalam halaman.
- `PLAYWRIGHT=<folder berisi playwright> node check.mjs` menjalankan pemeriksaannya di Chrome.
- Dua bahasa: tombol EN / ID di atas, tersimpan di `tb-lang`. Aplikasi ditulis dalam bahasa Indonesia; `src/en.js` menerjemahkan saat teks tampil, dan `check.mjs` gagal kalau ada teks yang belum diterjemahkan. Isi Cakrawala, Usut, dan Selisik sendiri masih berbahasa Indonesia.
- Hak akses hanya dijaga di browser, jadi belum aman untuk data asli.
