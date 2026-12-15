---
name: roblox-animated-shorts
description: Buat video pendek vertikal animasi gaya blocky Roblox (cerita satu aturan aneh, narasi orang pertama anak, kota kotak siang-malam) dengan mesin asli kit (Three.js + Remotion). Pakai saat user minta video/story gaya Roblox, animasi kotak, atau cerita "di kota ini..." untuk Shorts/Reels/TikTok.
---

# Roblox Animated Shorts

Asal: kit `animated-shorts-kit` Version 6 (references R1–R7, library 10 karakter × 12 ekspresi, contoh 02_roblox_midnight / 03_roblox_10s / 04_roblox_day_house). **Mesin asli kit terbukti jalan**: Three.js + Remotion/React Three Fiber, karakter balok 3D asli kit (`engine/chars/roblox.tsx`), kamera takes kit, cahaya tod kit. **Kartun 2D/HyperFrames BUKAN standar gaya ini — hasilnya tidak mirip Roblox.** Jangan sajikan substitusi 2D sebagai hasil kit.

Struktur proyek contoh: kit diekstrak di `animated-shorts-kit/code/`, video contoh di `src/videos/<nama>/`. Terapkan patch CPU di salinan proyek (lihat Jebakan).

## Kapan dipakai

- Video vertikal 720×1280 (atau 1080×1920), 24 fps, minimal ~60 detik untuk cerita utuh (kit: hit 1:45–2:40; di bawah 60 detik tidak ada ruang untuk dunia + hero + twist).
- Cerita orisinal. Referensi channel lain hanya struktur/rumus — **jangan meniru konten, karakter, atau naskah kreator lain**.

## Rumus cerita: satu aturan aneh (R1)

Narasi orang pertama anak ±11–13 tahun ("Aku? …", "adikku …"). Tempo bicara 3,4–4,0 kata/detik saat ngomong, tapi sisakan beat musik saja untuk tontonan (reveal, kejar-kejaran); jangan ngomong dinding-ke-dinding. Kerangka:

1. **Hook aturan 3–5 detik**: "Di kota ini / di dunia ini, [aturan aneh]." Kata pertama di frame 0, aturan selesai disebut ≤5 detik, muat satu kalimat (tes: ≤12 kata). Objek aturannya tampil besar di 2 detik pertama (papan, tiket, angka menyala, truk bermata) — teks hidup di dalam dunia.
2. **Harga melanggar** sebelum detik 10 ("…dan tidak pernah kembali").
3. **Contoh dunia**: 3–5 contoh cepat dan lucu/seram dari aturan itu bekerja.
4. "Hanya ada satu aturan: JANGAN …" (±15–25 detik).
5. **Hero terlemah** (±20–35 detik): "Aku? …" — hasil paling jelek/aneh dari aturan itu (kekuatan siput, tiket kosong, angka terbesar).
6. **Kalimat tanaman** dari ibu/kakek/ayah ("Ibu selalu bilang, …") — ini kunci jawaban nanti.
7. "Lalu suatu hari…" kejadian pemicu.
8. **Krisis**: kekuatan/rencana semua orang lain gagal.
9. **Twist menang karena kelemahan**: kelemahan hero atau kalimat tanaman adalah jawabannya — atau monsternya bukan yang dikira. Tunjukkan twist dalam satu gambar, jangan dijelaskan tiga kalimat.
10. **Kalimat penutup callback** ke aturan, pendek dan menohok.

Pembeda hit vs flop (terukur di kit): aturan satu kalimat + harga jelas ≤10 detik; takut/ingin seukuran anak (monster, jadi yang terlemah di sekolah — bukan duka orang dewasa); hero lemah menang *karena* kelemahannya; twist ditunjukkan, bukan diceritakan. Tes kejut sebelum bangun apa pun: baca ceritanya — kalau rahangmu tidak jatuh di akhir, ganti premis. Tawarkan 3–5 premis (aturan + harga + hero lemah + twist, satu baris tiap premis), user pilih, baru tulis naskah penuh dan tunggu OK.

Setiap momen penting = satu gambar: satu shot per kalimat, kata kunci (aturan, harga, twist) dapat close-up/push-in. Kata bunyi dinarasikan sebagai beat ("Tok, tok, tok." "KRAK.").

## Standar visual blocky (R2–R5)

- **Karakter kotak**: kepala kotak, badan kotak, lengan/kaki kotak warna cerah; kaki hampir setinggi badan, lengan menempel badan (jangan melayang). Rambut bervolume, baju bertekstur (rajut/denim), bukan warna flat polos. Cast kit: leo, kid (hero hoodie ungu), maya, sam, nina, dad, ollie (kakek), mom, mrsgreen, icecream (tanpa wajah). Ekspresi: neutral, smile, scared, angry, sad + laugh, grin, wow, worried, trance, sleep, blank.
- **Ekspresi berubah di kata penting** (khawatir, marah, mata terhipnotis). Mulut bergerak mengikuti keras suara narasi, tiap karakter hanya pada kata-katanya sendiri.
- **Jalan sinkron**: kaki menapak, tidak meluncur — langkah = jarak / panjang langkah; lutut menekuk hanya saat melangkah, pinggul tidak turun. Lari = stride lebih besar, ayunan lengan/kaki berlawanan.
- **Kota/rumah/toko**: jalan, rumah bata+siding atap pelana, jendela berbingkai putih, pagar, kotak pos, lampu jalan, toko (depan saja), interior kamar/dapur. Detail kecil bikin kota terasa hidup; jangan beberapa rumah identik. Siang: matahari putih, langit biru kuat mengisi bayangan jadi pucat lembut, saturasi sedikit di atas nyata. Malam: cahaya bulan sejuk, biru dalam, bintang, jendela menyala, lampu jalan.
- **Cahaya wajah**: key light 45° dari samping kamera, sedikit di atas wajah + back light supaya kepala lepas dari background. Jangan dari persis arah kamera (wajah flat/"berkabut"), jangan wajah hitam di malam. Cahaya wajah mengikuti subjek ke tiap shot.
- **Kamera selalu bergerak**: push-in pelan, pan/dolly/arc, atau travelling; hook = push-in merayap ke bahaya. Satu gaya kamera per video (potong keras per kalimat ATAU kamera berjalan terus), jangan campur semua. Level mata anak untuk hal seram (monster terlihat besar). Tiap shot punya alasan; kalau tidak bisa ditulis, potong shot-nya.

## Suara (R6)

- Trik suara kit: suara normal dengan **pitch ×1,36 dan speed ×1,25** (terukur ±200 Hz) — suara dasar apa saja bisa. **Jaga kejelasan bahasa Indonesia**: kalau pitch bikin kata susah ditangkap, turunkan (mis. pitch ×1,15–1,25) atau cukup speed TTS 115–120; kejelasan menang atas trik.
- Backsound pelan di bawah suara (10–15 dB lebih rendah), tidak pernah berhenti, di-ducking saat narasi; harus **terdengar jelas di HP**, bukan senyap. SFX ringan: pop di kata kunci, whoosh transisi, sting/boom di twist. Hindari bunyi menyebalkan (lonceng, tick, beep, kotak musik).
- Master ±**-14 LUFS**, true peak ≤ -1,2 dB.
- **Subtitle 2–4 kata**, bold putih outline hitam, tengah bawah, **kata kunci kuning**, sinkron per baris narasi (timing dari durasi audio baris itu; idealnya word timestamps Whisper).

## Alur produksi mesin asli kit (jalur terbukti)

1. Naskah per baris di `lines.txt` (±160 kata ≈ 59 detik). TTS per baris bahasa Indonesia kecepatan sekitar 118, ukur durasi ffprobe. `gen_audio.py` di proyek: atempo 1,26 + backsound sintesis ter-ducking + SFX pop/whoosh/sting + `loudnorm=I=-14:TP=-1.2` → `public/angka/audio-final.mp3` (mp3, bukan wav — wav 10 MB bikin Remotion ENOSPC di /tmp) + `schedule.json`.
2. `make_story.py` → `src/videos/<nama>/timeline.ts`: WORDS/CAPS dari durasi nyata baris (timing kata proporsional panjang kata), caption 2–4 kata, kata kunci dibungkus `*kata*` = kuning (patch Caption di `engine/render/Video.tsx`), SHOT_START/SHOT_REAL per baris, warp identitas.
3. `stage.ts`: `ROBLOX(f)` mengembalikan karakter kit per shot — `{who, p:[x,0,z], ry, walk: jarak/0.5, stepLen:0.5, expr, wave, talk, t}`. Cast: kid (hero hoodie ungu), leo, maya, sam, nina, dad, mom, ollie, mrsgreen, icecream. Ekspresi berubah di kata penting; `talk` = denyut 0,45+0,4·|sin(11t)| hanya untuk yang sedang bicara. Angka/prop menyala = sprite canvas di dahi (contoh `Num` di set.tsx 05_angka_dahi, skala 0,40, pop saat berubah).
4. `set.tsx`: **set jalan 3D ringan buatan sendiri** (rumah balok, toko, pohon, lampu, mobil, trotoar/jalan) + `<Roblox c={...}/>` asli kit. Set suburb asli kit (kota 400 m) terlalu berat untuk CPU ini (lihat Jebakan) — karakter/kamera/cahaya tetap asli kit, set-nya yang diringankan. Sampaikan jujur bedanya.
5. `takes.ts`: satu take per baris, `K(start, ['pos:x,y,z,radius'], 'MS'|'CU'|'FS', az, el, fov, {push})`; jalan = dua key `move:'dolly'`, sapuan grup = `move:'arc'`. Radius subjek grup 2,0–2,3 supaya tidak kepotong. `look.ts`: TOD per beat (`rbxsoft` siang, `golden` senja, `rbxnight` malam — jendela/lampu menyala di set).
6. Gates dulu: `VIDEO=<nama> npm run gates` harus PASS. Still cek framing 2–3 frame sebelum render penuh (tiang lampu di x=0 z=8 menghalangi kamera — geser ke x=±4,5).
7. Render (dari `animated-shorts-kit/code/`):
   `TMPDIR=$PWD/tmp VIDEO=<nama> npx remotion render src/index.ts Final out/raw.mp4 --scale=0.75 --codec=h264 --crf=18 --timeout=240000 --concurrency=3 --gl=swiftshader --props='{"exp":"nopost+simplelights+noshadow"}' --chromium-flags='{"use-angle":"swiftshader","enable-unsafe-swiftshader":true,"disable-gpu":false}' --browser-executable=<chrome-headless-shell lokal>`
   Komposisi `Final` 720×1280@24fps sudah ditambah di `src/Root.tsx` (patch Video.tsx fps-aware; clock staging tetap 30/dtk). `--scale=0.75` = render 540×960 lalu upscale lanczos+unsharp ke 720×1280 pakai ffmpeg — kompromi kecepatan CPU, sebutkan jujur.
8. Verifikasi wajib: ffprobe (720×1280, 24fps, durasi, audio), contact sheet frame tiap scene **dibaca gambarnya**, blackdetect, loudness ±-14 LUFS. Cek angka/prop terbaca, wajah tidak hitam di malam, subtitle tidak kepotong.

## Jebakan

- **Background overscan anti hitam**: layer background dibuat 200% lebar frame (1440px untuk frame 720, digeser -360px) supaya pan/zoom kamera tidak menyisakan sisi hitam. Tidak boleh ada area hitam kosong di frame mana pun.
- **Anggota badan menempel**: lengan pivot tepat di bahu, kaki di pinggul, rambut satu grup dengan kepala/wajah supaya ikut saat kepala menoleh/miring. Cek frame momen ekstrem (lengan terangkat penuh, lari, kepala menoleh) sebelum kirim.
- Template literal besar: `\n` di dalam string JS yang disisipkan bisa jadi newline asli dan mematahkan script — bangun string multi-baris dengan array join, dan verifikasi script tayang bisa di-parse + dieksekusi, bukan cuma HTTP 200.
- Cerita jangan diubah demi kit: kalau cerita butuh sekolah/hutan/rumah sakit, bangun set-nya dengan gaya sama; sampaikan jujur mana yang kerja baru.
- Jangan meniru konten kreator lain; rumus boleh, isi harus orisinal.

## Jebakan mesin kit di CPU tanpa GPU

- **WebGL headless**: tanpa flag, `THREE.WebGLRenderer: Error creating WebGL context`. Wajib `--gl=swiftshader` + `--chromium-flags='{"use-angle":"swiftshader","enable-unsafe-swiftshader":true,"disable-gpu":false}'` (JSON, bukan daftar koma) + `--browser-executable` chrome-headless-shell lokal (unduhan browser Remotion bisa gagal timeout). Install hanya lokal proyek (`npm install` di folder code, 280 paket/361 MB), tidak global.
- **Set suburb asli + post kit terlalu berat**: shadow map 4096 + EffectComposer (AO/bloom/ink/DOF) + kota 400 m = ±60–80 dtk/frame dan browser crash (memori) di 1,5 CPU — 59 detik tidak akan selesai. Patch di salinan proyek: shadow 1024, `exp=nopost` (matikan Post+FX), `exp=simplelights` (ambient+hemi+1 directional+rim), `exp=noshadow` + blob shadow elips di bawah karakter. Hasilnya ±1,4 dtk/frame agregat (1419 frame ≈ 34 menit saat CPU berbagi dengan render lain). Kualitas di bawah contoh kit GPU: tanpa DOF/bloom/grade, set lebih sederhana, render skala 0,75 di-upscale.
- **/tmp kecil (512 MB)**: bundle webpack Remotion ±50 MB per run + aset audio → ENOSPC. Selalu `TMPDIR=$PWD/tmp` dan audio mp3.
- Concurrency 4 = thrashing/crash; 2–3 aman. Frame pertama tiap tab lambat (compile shader) — jangan nilai kecepatan dari 5 frame pertama.
- Angka dahi skala 0,52 menutup mata; 0,40 di y=tinggi−0,07 terbaca tanpa menutup wajah. Tinggi karakter: kid 1,54 m, leo 1,22, mom 1,65, dad 1,83.
