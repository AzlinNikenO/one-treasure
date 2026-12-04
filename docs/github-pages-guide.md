# ONE TREASURE

Game ulang tahun interaktif. Semua file statis, jalan di GitHub Pages.

## Alur
1. `one-treasure-character-select.html` : ambil foto wajah, pilih pendamping (opsional, bisa dilewati)
2. `one-treasure-game.html` : game utama (menu, peta, quest). Buka ini untuk mulai. `index.html` otomatis mengarah ke sini.
3. `one-treasure-minigames.html` : dibuka otomatis oleh quest bertipe mini game, lalu kembali ke game
4. `one-treasure-memories.html` : Ruang Kenangan, Wish Jar, Surat Masa Depan
5. `one-treasure-final.html` : ending (peti, 50 foto, video, buku, kucing). Terbuka setelah 15 fragmen.

Semua file harus berada di satu folder yang sama di GitHub agar saling terhubung.

## Cara mengedit isi
Buka file di GitHub (ikon pensil) atau di komputer. Cari blok `CONFIG` di bagian atas tiap file.
- Quest dan teks kenangan: `one-treasure-game.html` (`CONFIG.quests`)
- Foto, lagu, voice, surat reward: `one-treasure-memories.html` (`CONFIG.memories`)
- Soal kuis, urutan timeline, clue: `one-treasure-minigames.html`
- 50+ foto, video, musik ending, isi buku: `one-treasure-final.html`
Teks bertanda `[PLACEHOLDER]` atau `[...]` harus kamu ganti.

## Aset
Taruh di folder `assets/`. Nama file harus sama persis dengan yang tertulis di CONFIG (huruf kecil, tanpa spasi).
- Foto: WebP atau JPG, lebar sekitar 1200 px
- Video: MP4 (H.264), belasan MB
- Audio: MP3
GitHub membatasi satu file maksimal 100 MB.

## Memasang di GitHub Pages
1. Buat repository Public, upload semua isi folder ini (termasuk folder assets dan file .nojekyll)
2. Settings, Pages, Deploy from a branch, main, / (root), Save
3. Tunggu 1 sampai 3 menit. Buka https://USERNAME.github.io/NAMA-REPO/
4. Update: Add file, Upload files, timpa file lama, Commit changes

## Daftar pengecekan sebelum diberikan
- [ ] Semua teks `[PLACEHOLDER]` sudah diganti
- [ ] Kenangan 4 dan 5 sudah dicek (siapa melakukan apa)
- [ ] Bulan dan tahun jadian diisi
- [ ] Mainkan dari menu sampai ending di HP (Chrome atau Safari, bukan browser dalam WhatsApp)
- [ ] Kamera berjalan di halaman Pilih Kru
- [ ] Foto, video, lagu, dan voice terbuka (tidak ada "ganti aku")
- [ ] Tulis wish, tutup browser, buka lagi: wish masih ada
- [ ] Tombol Reset Progress bekerja
- [ ] Musik tidak terlalu keras
- [ ] Reset progres lalu hapus wish uji sebelum dikirim ke dia

## Masalah umum
- 404: nama file atau huruf besar-kecil tidak sama, atau Pages belum selesai dibuat
- Foto tidak muncul: cek nama file dan folder di CONFIG
- Audio tidak berbunyi: browser butuh satu ketukan dulu; cek format MP3
- Progres hilang: data browser terhapus atau memakai perangkat lain
- Kamera diblokir: buka lewat Chrome atau Safari, izinkan kamera

## Privasi
Repository Public bisa dibuka siapa saja yang tahu linknya. Jangan menyebarkan link, dan pakai nama repo yang sulit ditebak.
