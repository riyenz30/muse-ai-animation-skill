# Muse AI Animation Skill

Skill animasi untuk membuat video pendek vertikal dengan Muse, untuk Muse AI. Isinya standar produksi yang sudah terbukti menghasilkan video jadi, bukan sekadar teori.

## Format yang didukung

- **Roblox 3D** — story blocky satu aturan aneh, karakter balok 3D asli kit, kota siang sampai malam, narasi orang pertama, twist menang karena kelemahan.
- **Stickman toon 3D** — karakter bean-head outline tinta di dunia 3D toon, untuk cerita lucu, horor pamali, dan explainer edukasi.
- **Horor pamali** — pamali lokal, setan kuntilanak/pocong dan sejenisnya, narasi berbisik, musik horror berlapis, environment malam hidup.
- **Explainer edukasi** — hook pertanyaan, proses visual, papan tanda istilah, fakta diriset, penutup pertanyaan komentar.

## Isi repo

```text
skills/
  roblox-animated-shorts/SKILL.md    Skill story Roblox 3D
  stickman-cartoon-short/SKILL.md    Skill stickman/bean-head toon 3D
  code-rendered-video-qa/SKILL.md    Gerbang QA lintas format
examples/
  01-explainer-stickman-mimpi-horor.txt
  02-roblox-satu-aturan-aneh.txt
  03-horor-pamali-stickman.txt
kits/
  roblox/byte-lab-robloxshorts-v3.zip   Kit render Roblox 3D
  stickman/cartoon-short-kit.zip        Kit render stickman toon 3D
  stickman/SKILL.md                     Skill bawaan kit stickman
LICENSE
```

## Cara pakai di Muse

1. Salin folder skill yang dibutuhkan ke folder custom skills Muse kamu, misalnya `skills/stickman-cartoon-short/` menjadi folder skill dengan nama yang sama.
2. Minta Muse membuat video dengan menyebut formatnya, contoh: "Buat video horor pamali style stickman, durasi 90 detik."
3. Muse membaca SKILL.md format itu, menyiapkan naskah, narasi, scene, lalu render.
4. Sebelum render penuh, wajib gerbang still frame di bawah.

Contoh prompt siap tempel ada di folder `examples/`.

## Kit dan cara install

**Kit render sudah termasuk di repo ini** di folder `kits/`, tinggal unduh dan install, tidak perlu cari ke tempat lain:

- Roblox 3D: `kits/roblox/byte-lab-robloxshorts-v3.zip` (three.js, render frame-by-frame di headless Chromium via Playwright, encode ffmpeg). Di dalam zip ada `SKILL.md` dan `kit/README.md` berisi setup lengkapnya.
- Stickman toon 3D: `kits/stickman/cartoon-short-kit.zip` (three.js toon) plus `kits/stickman/SKILL.md`, skill bawaan kit-nya.

Langkah install yang aman:

1. Unduh zip kit format yang dibutuhkan dari folder `kits/`, ekstrak ke folder proyek terpisah.
2. Audit kode sebelum menjalankan apa pun. Jangan jalankan script setup apa adanya tanpa membaca isinya.
3. Install dependensi hanya di folder proyek, jangan global. Roblox: `npm install`, `npx playwright install chromium`, `pip install pocketsphinx numpy`, ffmpeg di PATH (detail di `kit/README.md` dalam zip). Stickman: ikuti `kits/stickman/SKILL.md`.
4. Bila ada bagian kit yang hilang, lengkapi mengikuti petunjuk di SKILL.md format tersebut. Untuk stickman, bagian yang lazim hilang adalah library toon, three.js, dan script mixer audio.
5. Di CPU tanpa GPU, render headless butuh flag SwiftShader dan folder temp lokal. Detail dan jebakannya ada di SKILL.md masing-masing.

Penting: jangan mengganti mesin 3D kit dengan render 2D datar lalu menyebutnya hasil kit. Hasilnya jauh dari gaya aslinya.

## Gerbang still frame

Sebelum render penuh, render dulu 3 still frame:

1. Tokoh utama.
2. Setan, objek, atau proses utama.
3. Satu scene perwakilan, misalnya scene malam atau scene penjelasan.

Periksa still itu: gaya sesuai kit, karakter tidak rusak, background hidup, tidak ada area hitam kosong. Bila still jelek, perbaiki dulu. Render penuh 3D bisa puluhan menit, jadi kesalahan gaya harus ketahuan di still, bukan setelah video jadi.

Aturan ini juga berlaku saat mendelegasikan ke akun atau agent lain: jangan berasumsi akun lain sudah punya skill ini hanya karena prompt menyebut standarnya. Prompt harus dimulai dengan cek atau install skill, lalu gerbang still.

## Standar audio dan subtitle

- Narasi Bahasa Indonesia natural, jelas di speaker HP.
- Backsound terdengar jelas di bawah narasi, di-ducking saat narasi bicara. Untuk stickman, musik dikunci sekitar -6 dB dari suara.
- SFX presisi di momen yang membutuhkan: sting, langkah, pop kata kunci, whoosh transisi.
- Master sekitar -14 LUFS, true peak sekitar -1,2 dB.
- Subtitle 2-4 kata per potong, kecil di bawah, putih outline hitam, kata kunci kuning. Bukan satu kalimat penuh per frame.

## Standar visual ringkas

- Vertikal 720x1280, 24fps, tanpa watermark.
- Background berganti mengikuti cerita, padat dan hidup, berlapis parallax.
- Rig karakter benar: rambut satu grup dengan kepala, lengan pivot di bahu, tidak ada anggota badan melayang.
- Background overscan lebih lebar dari frame supaya pan kamera tidak menyisakan sisi hitam.
- Cek frame tiap scene dan momen ekstrem sebelum video dinyatakan selesai.

## Contoh prompt

Lihat folder `examples/`. Tiga contohnya: explainer stickman mimpi horor, story Roblox satu aturan aneh, dan horor pamali stickman. Semua contoh sudah memuat langkah install skill dan gerbang still.

## Lisensi

MIT. Lihat [LICENSE](LICENSE).

## Kredit

Dibuat untuk Muse AI. Cerita, karakter, dan naskah video tetap harus orisinal. Referensi channel lain hanya untuk struktur dan rumus, jangan meniru konten kreator lain.
