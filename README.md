# Meja Belajar CPNS

Situs statis (satu file `index.html` + data di `data/koleksi.json`).

## Pasang di GitHub Pages
1. Buat repo baru di GitHub, mis. `meja-belajar` (Public).
2. Upload isi folder ini (index.html, data/, README.md) ke repo.
3. Buka Settings, lalu Pages. Pada "Build and deployment" pilih Source: Deploy from a branch, branch `main`, folder `/ (root)`, lalu Save.
4. Tunggu 1–2 menit. Alamatnya: `https://NAMAMU.github.io/meja-belajar/`

## Menambah atau menghapus link
Edit `data/koleksi.json` di GitHub (ikon pensil), lalu Commit. Satu item contohnya:

    {"id":"contoh","kategori":"latihan","grup":"Try out gratis","judul":"Nama situs","url":"https://contoh.id","catatan":"opsional","dibuat":200}

- kategori: `info`, `materi`, atau `latihan`
- subtes (khusus materi): `TWK`, `TIU`, `TKP`, atau `Umum`
- dibuat: angka urutan tampil (kecil = lebih atas)
- id harus unik
