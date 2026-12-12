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

## Isi topik di Latihan
Item latihan boleh diberi field `topik` supaya masuk ke kartu topiknya. Contoh:

    {"id":"twk-nas-1","kategori":"latihan","topik":"twk-nasionalisme","grup":"Soal","judul":"Latihan Nasionalisme 1","url":"https://contoh.id","dibuat":300}

Kode topik: twk-nasionalisme, twk-integritas, twk-bela-negara, twk-empat-konsensus, twk-bahasa-indonesia, twk-sistem-pemerintahan, tiu-verbal, tiu-numerik, tiu-figural, tkp-pelayanan-publik, tkp-jejaring-kerja, tkp-sosial-budaya, tkp-tik, tkp-profesionalisme, tkp-anti-radikalisme.

## Bagian di dalam topik (tab)

Topik TWK punya tab dan menerima field tambahan `tab` di `koleksi.json`. Kode per topik:

- `twk-nasionalisme`: konsep, sejarah, wujud, soal
- `twk-integritas`: konsep, korupsi, nilai, soal
- `twk-bela-negara`: dasar, bentuk, ancaman, soal
- `twk-empat-konsensus`: pancasila, uud, nkri, bhinneka
- `twk-sistem-pemerintahan`: sistem, trias, daerah, urusan, uud
- `twk-bahasa-indonesia`: kedudukan, paragraf, ejaan, kalimat, soal
- `tiu-verbal`: silogisme, induktif, analitis (soal silogisme yang sudah ada otomatis masuk tab Silogisme)
- `tiu-numerik`: berhitung, deret, perbandingan, cerita, tabel
- `tiu-figural`: serial, analogi, matriks
- `tkp-pelayanan-publik`: konsep, pola, cara, jebakan
- `tkp-jejaring-kerja`, `tkp-sosial-budaya`, `tkp-tik`, `tkp-profesionalisme`, `tkp-anti-radikalisme`: konsep, pola, cara, jebakan, pendalaman

Contoh: `{"kategori":"latihan","subtes":"TWK","topik":"twk-nasionalisme","tab":"sejarah","judul":"...","url":"https://..."}`.
Isi tanpa `tab` otomatis masuk ke tab pertama. Untuk menambah tab pada topik lain, ubah daftar `TTAB` di `index.html`.
