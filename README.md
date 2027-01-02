# Cara saya memimpin sebuah build

Saya Adam Mudianto, developer lead dari Indonesia, membuat software sejak 2015. Di sini Anda bisa membaca bagaimana saya memutuskan apa yang dibuat, apa yang dipotong, dan apa yang sempat salah, dari project yang bisa Anda coba sendiri.

**[Baca halamannya](https://mudiadamz.github.io/leading-builds/)** · [Buka gaming.men](https://gaming.men) · [Undang saya bicara](https://mudiadamz.github.io/speaking/)

## Yang sedang saya pimpin: gaming.men

Daftar game buatan orang Indonesia yang langsung dimainkan di browser. Gratis, dan nama pembuatnya tertulis di tiap game. Per 2 Januari 2027 isinya lebih dari 350 game dari lebih dari 300 pembuat.

<a href="https://gaming.men"><img src="gaming-men-use.gif" width="300" alt="gaming.men di HP: menggulir daftar game, lalu membuka halaman satu game dengan tombol Main sekarang"></a>

- **Syarat masuk:** game dicoba dulu. Judi, konten dewasa, tiruan game orang lain, dan game yang meminta nomor HP atau data bank tidak diterima.
- **Yang dipotong:** tombol Main di kartu daftar, supaya cerita singkat dan nama pembuatnya terbaca sebelum orang bermain.
- **Yang salah:** angka klik Main sempat ikut menghitung robot perayap, jadi terlalu tinggi. Hitungannya diperketat sejak 2 Januari 2027.

Anda membuat game? [Kirim ke sini](https://gaming.men/kirim-game).

## Tiga build lain, termasuk yang salah

![Tiga build: game di HP, chat jadi nota, dan izin AI agent](og.png)

- **[Piring Kondangan](https://piring.admuiux.com)**, game untuk browser HP
  - Keputusan: rilis dimajukan dari 12 Januari ke 31 Desember, dan isinya dipotong.
  - Kesalahan: versi lengkap pertama lulus 33 test, padahal layar skornya bisa tertutup sebelum dibaca.
- **[Chat Jadi Nota](https://nota.admuiux.com)**, chat pesanan jadi nota
  - Keputusan: kalau harganya bisa berarti dua hal, aplikasinya bertanya dulu.
  - Kesalahan: "beras 5kg 70rb" sempat dihitung Rp 350.000, dan test-nya tetap lulus.
- **[agent-gate](https://boleh-nggak.admuiux.com)**, pembatas izin AI agent
  - Keputusan: kalau catatannya gagal ditulis, tindakannya ditolak.
  - Kesalahan: contoh aturan saya sempat meloloskan push ke `refs/heads/main`.

Ceritanya lengkap ada di [halamannya](https://mudiadamz.github.io/leading-builds/).

## Kontak

Sedang mencari orang untuk memimpin sebuah build atau pembicara? Tulis ke admin@admuiux.com, atau sapa saya di [Threads @adm.uiux](https://www.threads.com/@adm.uiux).

---

Halaman ini satu berkas HTML tanpa proses build: `index.html`.
