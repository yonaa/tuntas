# Tuntas

Satu perkara dari kabar pertama sampai keputusan. Tuntas menyambungkan tiga demo tanpa mengubahnya: Cakrawala (kabar), Usut (periksa), dan Selisik (putuskan). Semua data fiktif.

- `./build.sh` menggabungkan `src/` menjadi `demo/index.html`. Folder `cakrawala`, `usut`, dan `selisik` harus berada di sebelah folder ini.
- Harus dibuka lewat server web, karena ketiga aplikasi dimuat di dalam halaman.
- `PLAYWRIGHT=<folder berisi playwright> node check.mjs` menjalankan pemeriksaannya di Chrome.
- Hak akses hanya dijaga di browser, jadi belum aman untuk data asli.
