# ZEVAN TEXT LAB

Ini adalah alat transformasi teks oleh Zevan Red Teaming: satu teks yang sama diganti-ganti bajunya, dari Base64 dan Morse sampai homoglyph dan teks tak terlihat. Tiap transformasi dijelasin mekanismenya dalam bahasa Indonesia, jadi alat ini sekalian ngajarin cara kerjanya.

**Live:** https://zevan-text-lab.vercel.app

Satu halaman statis, tanpa akun, tanpa kunci, tanpa server. Semua proses jalan lokal di browser, teks yang dimasukkan tidak dikirim ke mana-mana.

## Transformasi (v2.0, 30 Desember 2026)

26 transformasi:

- Base64
- Base32
- Base58
- Hex
- Biner
- ROT13
- ROT47
- Caesar (geseran bisa diatur)
- Vigenère (kunci bisa diatur)
- Atbash
- Morse
- Baconian
- A1Z26
- Rail Fence (jumlah rel bisa diatur)
- Bifid (periode bisa diatur)
- XOR (kunci bisa diatur)
- Leetspeak
- Homoglyph Kiril
- Zero-width
- Teks tak terlihat
- Steganografi emoji
- Fraktur
- Bubble
- Fullwidth
- URL encode
- HTML entities

Yang reversibel bisa dibalikin ke teks asli. Ada tombol salin dan tombol "jadikan teks masuk" buat merantai transformasi.

## Tokenizer

Tempel teks, lihat pecahan tokennya dan hitungannya. Jujur soal metodenya: ini perkiraan cara model AI membaca teks (potongan kata dan subkata), bukan tokenizer persis model tertentu, jadi jangan dipakai buat ngitung biaya API persis.

## Decoder Universal

Tempel teks misterius, alat menebak dia encoding atau sandi apa (Base64, hex, biner, ROT13, Caesar, Morse, URL encode, HTML entities, homoglyph, zero-width, teks tak terlihat, dan lainnya), lalu menampilkan hasil balikin tiap kandidat yang masuk akal, diurut dari yang paling meyakinkan, lengkap alasan tebakannya.

## Rantai Transformasi

Susun urutan transformasi bertingkat, misalnya teks jadi Base64, hasilnya di-ROT13, hasilnya lagi di-homoglyph. Hasil tiap tingkat ditampilkan, tingkat bisa ditambah dan dihapus, hasil akhir bisa disalin.

## Mutation Lab

Satu teks masuk, 26 varian keluar sekaligus. Tiap varian bisa disalin sendiri-sendiri.

## Changelog

- **v2.0 — 30 Desember 2026:** transformasi naik dari 17 jadi 26 (Base32, Base58, Vigenère, Baconian, A1Z26, Rail Fence, XOR, Bifid, ROT47, Caesar geserannya bisa diatur), ditambah Tokenizer, Decoder Universal, dan Rantai Transformasi bertingkat. Alasannya: alat ini dilengkapi jadi alat permukaan channel yang full, bukan cuma daftar ubahan.
- **v1.0 — 30 Desember 2026:** rilis pertama, 17 transformasi, Mutation Lab, penjelasan mekanisme, changelog di dalam alat.

## Cara alat ini diupdate

Alat ini hidup. Teknik transformasi teks baru yang beneran baru ditambahkan sebagai transformasi, dicatat tanggal dan alasannya di changelog di dalam alat dan di sini. Tujuannya belajar sandi, CTF, dan memahami cara pertahanan teks bekerja — bukan gudang payload.

## Source

`index.html` di repo ini adalah source lengkapnya. Buka langsung di browser, tidak perlu build.
