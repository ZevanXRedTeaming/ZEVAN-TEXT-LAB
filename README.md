# ZEVAN TEXT LAB

Ini adalah alat transformasi teks oleh Zevan Red Teaming: satu teks yang sama diganti-ganti bajunya, dari Base64 dan Morse sampai homoglyph dan teks tak terlihat. Tiap transformasi dijelasin mekanismenya dalam bahasa Indonesia, jadi alat ini sekalian ngajarin cara kerjanya.

**Live:** https://zevan-text-lab.vercel.app

Satu halaman statis, tanpa akun, tanpa kunci, tanpa server. Semua proses jalan lokal di browser, teks yang dimasukkan tidak dikirim ke mana-mana.

## Transformasi (v1.0, 30 Desember 2026)

17 transformasi:

- Base64
- Hex
- Biner
- ROT13
- Caesar
- Atbash
- Morse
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

## Mutation Lab

Satu teks masuk, 17 varian keluar sekaligus. Tiap varian bisa disalin sendiri-sendiri.

## Changelog

- **v1.0 — 30 Desember 2026:** rilis pertama, 17 transformasi, Mutation Lab, penjelasan mekanisme, changelog di dalam alat.

## Cara alat ini diupdate

Alat ini hidup. Teknik transformasi teks baru yang beneran baru ditambahkan sebagai transformasi, dicatat tanggal dan alasannya di changelog di dalam alat dan di sini. Tujuannya belajar sandi, CTF, dan memahami cara pertahanan teks bekerja — bukan gudang payload.

## Source

`index.html` di repo ini adalah source lengkapnya. Buka langsung di browser, tidak perlu build.
