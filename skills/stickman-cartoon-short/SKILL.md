---
name: stickman-cartoon-short
description: Buat video pendek vertikal gaya kit cartoon-audio-short asli — karakter bean-head 2D (kartu canvas ber-outline tinta plum) di dunia 3D toon berwarna dengan outline tinta hitam, kamera 3D meluncur, DOF, narasi Indonesia, musik dan SFX di 50% level suara ter-ducking, subtitle 2-4 kata. Pakai untuk permintaan video stickman/bean-head, kartun pendek, cerita animasi lucu/edukasi ringan, atau adaptasi kit cartoon-short-kit. BUKAN 2D datar/HyperFrames — itu bukan gaya kit ini.
---

# Stickman/bean-head cartoon short: ide → naskah → narasi → MP4 (gaya kit asli)

Hasil: MP4 vertikal 720x1280, 24 fps, sekitar 45-60 detik, karakter bean-head
(kepala kacang besar, badan berpakaian, lengan/kaki stik) sebagai kartu canvas
di dunia 3D toon ber-outline tinta, narasi Indonesia natural, backsound/SFX
terdengar jelas ter-ducking di sekitar 50% level suara, subtitle kecil 2-4 kata
dengan kata kunci kuning, tanpa watermark.
Mesin render yang terbukti: three.js r160 di Chromium headless (SwiftShader),
pipeline kit `cartoon-short-kit` — contoh proyek jadi bisa dibangun mengikuti alur di bawah.

## Asal-usul kit dan bagian yang hilang (jujur, jangan diklaim lain)

Kit sumber: `SKILL.md` + `cartoon-short-kit.zip`. Gaya aslinya: **bean-head 2D di dunia 3D toon**
(three.js, MeshToonMaterial 2-step, tekstur lukis canvas `paint.js`, ink pass
normal+depth, DOF, grade) — lihat `example/soldier/stills.jpg`. Bukan stickman
murni dan bukan 2D datar; versi 2D datar bukan hasil kit ini.
Audit zip: engine/main|paint|roman|motion.js, contoh soldier, tools
setup/finish/render/sheet/timing ADA; tidak ada kredensial; jaringan hanya
unduhan setup.sh + localhost render.mjs. **Hilang: `vendor/toon.ts`** (library
Pen/wajah yang dipakai roman.js), **three.js**, dan **`mix.py`** yang dirujuk
SKILL.md kit. `setup.sh` kit mengunduh three.js dari npm lalu clone toon.ts
dari GitHub ke folder kit — jangan jalankan apa adanya; lengkapi di folder
proyek seperti di bawah (terbukti jalan):

1. Ekstrak zip ke folder proyek terisolasi, salin engine paint/motion/roman +
   tools render/sheet ke proyek.
2. three.js resmi: `npm pack three@0.160.0` di `web/lib/`, ambil
   `package/build/three.module.js`.
3. `web/toonbase.js` ditulis sendiri mengikuti API yang dipanggil roman.js +
   main.js: `Pen` (poly/inkRing/gradFill/shadedFill/clip/stroke/band/ell/dot,
   `p.rot`, `p.ol`), `FACE`, `INK/SKIN/SH_SKIN/SH_CLOTH`, `headBlob`, `blobPts`,
   `ellPts`, `mul/mix`, `lidOf`, `thickAngle`, `rad`, `curve`, `rrect`,
   `rotAbout`, `faceFront`, `hatOn`, `fxCloud/fxPuff/fxCreak/fxSplash`
   (+ fxRain/fxGlow bila perlu). Lalu `cat web/toonbase.js web/roman.js > web/toon.js`.
   Simpan hasil tulisan sendiri itu sebagai aset proyek untuk dipakai ulang.
4. `mix.py` ditulis sendiri: stem musik+SFX sintesis, ducking lembut,
   musik dikunci -6,0 dB gated-RMS terhadap suara, puncak SFX ≤0,7× puncak suara.
5. Chromium: Chromium sistem menolak launch sembarangan ("Hatch WebGL domain
   policy"); unduh Playwright Chromium ke folder proyek:
   `PLAYWRIGHT_BROWSERS_PATH=$PWD/.pw-browsers node node_modules/playwright-core/cli.js install chromium`
   (playwright-core dari cache npx; render.mjs diimpor dari 'playwright-core').

## Aturan dasar

- Cerita, karakter, shot selalu orisinal. Jangan meniru video kreator lain
  shot demi shot; tanpa orang nyata bernama, tanpa maskot/logo merek.
- Narasi tidak diedit/di-retime setelah digenerate; gambar mengikuti narasi.
  Reaksi visual mendarat 0-3 frame sebelum katanya.
- Audio: musik 50% level suara (-6 dB gated RMS) + ducking lembut di bawah
  suara (standar user: backsound terdengar, tidak menenggelamkan), SFX ≤ itu
  dengan puncak ≤0,7× puncak suara; satu loudnorm akhir ≈-14 LUFS, TP ≈-1,5.
  Ukur dan laporkan angkanya, jangan kira-kira.
- Subtitle selalu 2-4 kata per potong, kecil di bawah, kata kunci kuning
  (#ffd83d), putih ber-outline hitam (ASS, dibakar setelah upscale agar tajam).
  Teks diegetik harus terbaca benar, tidak terbalik cermin.
- Periksa contact sheet stills sebelum render penuh; jangan janji jam selesai pasti.

## Rumus cerita: hook paradoks → eskalasi → pivot → twist

1. Hook paradoks kalimat pertama, tanpa setup.
2. Setting 1-2 kalimat: siapa, di mana, detail konkret.
3. Eskalasi 2-4 beat makin besar, pihak lain meragukan/mengejek, satu
   hiperbola; tiap beat aksi fisik yang bisa digambar di dunia 3D
   (naik tangga spiral, kapal oleng, lampu padam).
4. Pivot "Tapi ternyata..." membuka mekanisme sebenarnya.
5. Twist pendek ironis, kata terakhir video; boleh sting + push-in.
Naskah Indonesia ±125-135 kata untuk ±55 detik: ukur dari TTS nyata
(TTS bahasa Indonesia kecepatan sekitar 128
≈2,35 kata/dtk; satu file per baris, jeda 0,35 dtk antar baris, scene mengikuti
durasi file). Kalimat 8-15 kata, bahasa lisan. Bila belum ada ide, tawarkan ide bernomor dan tunggu pilihan. Klaim faktual diverifikasi; legenda
dibingkai sebagai legenda. Setting dipilih yang menonjolkan dunia 3D:
jembatan/sungai, menara/tangga spiral, desa, kapal, bukit — kedalaman nyata.

## Standar visual (gaya kit, bukan 2D datar)

- Karakter: kartu canvas 600x1000 (sol y=975, kartu 2,25 m), kepala bean besar
  ber-outline plum, wajah ekspresif (mata lebar/lid/arc, alis, mulut
  senyum/grin/O/datar/seringai/gelombang), badan berpakaian warna datar
  bergradasi, lengan/kaki stik dua ruas. Outfit di `OUTFITS` roman.js atau
  objek kustom {tunic, skin, cap/hair, apron/dress/toga...}; pose lengan
  hang/point/up/wave/hip/belly/temple/lift/reach/cheek/cross/thumb.
  Billboard yaw saja, blob bayangan kontak, tidak di-ink pass dunia.
  Kunci kartu dari nilai ter-kuantisasi `q()` agar canvas hanya digambar ulang
  saat pose berubah terlihat.
- Dunia 3D toon: primitif three.js + tekstur lukis paint.js (papan, batu,
  plester, atap, rumput, tanah), MeshToonMaterial gradien 2-step, `tbox`
  untuk kepadatan texel konstan, fog = warna horizon, langit shader + awan
  billboard lukis, bukit/gunung/pohon latar, bayangan matahari per preset
  cahaya (day/golden/dusk/night/dawn: az/el, sky, fog, air, saturasi).
- Ink pass: normal+depth → outline hitam sisi dekat lompatan kedalaman +
  crease normal; kartu karakter dikecualikan. DOF 16-48 tap, fokus mata di
  close-up, wide tajam. Grade saturasi/vignette/flash putih lompat waktu.
- Frame vertikal sempit: panggung karakter dalam kedalaman; half-width
  horizontal = d·tan(hfov/2) kecil — jangan pagar/tiang memotong wajah,
  prop depan jangan <2 m, hero jangan tertutup tiang/bangunan.
- Tidak ada area hitam kosong; malam pun biru hidup + bintang/bulan/lampu.

## Gerakan dan kamera

- Kamera `camFromKeys` (motion.js): smootherstep glide 18-45 frame, easeOut
  reveal, path Catmull-Rom, hold tetap creep push-in, roll 3-5° drama,
  kick 7 frame benturan. Utamakan gerakan kontinu: pull-back close-up→wide,
  orbit mengikuti hero (mis. naik tangga spiral: kamera di arah sudut hero
  dari pusat menara, jarak ±10 m), crane, push-in objek. Hard cut hanya
  lompat tempat/waktu + flash.
- Karakter tidak pernah beku: `idle()` bob/sway, `blinkAt`, anggukan kata
  bertekanan; aksi antisipasi → overshoot `back` → settle `spring`; jalan
  fase langkah + bob 3-7%, kaki menempel; tertawa tilt+bob; gemetar kecil.
- Sesuatu selalu bergerak: air shader, awan, daun/kelopak, hujan, beam lampu
  berputar, kapal oleng, banner berkibar.
- Shot bervariasi: hook MCU → wide reveal → tracking/orbit → two-shot warga →
  insert objek kunci → reaksi close-up → wide payoff. Frame 0 gambar hook.

## Alur produksi yang terbukti

1. Folder proyek `<slug>-project/`; lengkapi three.js/toonbase/mix.py seperti di atas.
2. `lines.txt` 6 baris → TTS per baris → ukur durasi ffprobe → batas shot
   frame = start baris × 24.
3. `web/story.js`: SHOTS, LIGHTS/lightFor, camAt, dofAt, worldAt (keadaan
   dunia 0..1: lampu, beam, hujan, kapal), actorsAt(f,T), fxAt(f,T) — semua
   fungsi murni frame. `web/main.js`: engine kit, ganti bagian world saja;
   pertahankan material/ink/kartu/post/applyLight/drawActors/swapForNd.
4. Stills dulu: `PLAYWRIGHT_BROWSERS_PATH=$PWD/.pw-browsers node render.mjs
   stills/a "<frame tiap shot>"` lalu `python3 sheet.py stills/a stills/sheet_a.jpg`;
   periksa visual, perbaiki kamera/cahaya, baru render penuh.
5. Render penuh paralel 4 chunk (SwiftShader CPU lambat):
   `for c in "0-343" "344-687" "688-1031" "1032-1375"; do
   PLAYWRIGHT_BROWSERS_PATH=$PWD/.pw-browsers RESUME=1 nohup node render.mjs
   frames "$c" > work/render_$c.log 2>&1 & done`
   Terukur: 1.376 frame 540x960 dalam 46,7 menit wall (4 proses; 5,1-7,8
   dtk/frame per proses). Render internal 540x960 lalu upscale lanczos ke
   720x1280 — kompromi kecepatan; laporkan apa adanya.
6. `python3 mix.py` (musik -6,0 dB, SFX terukur) → loudnorm -14 LUFS →
   `python3 make_subs.py` → ffmpeg frame 24fps + scale + subtitles ASS +
   mix.wav, H.264 CRF 18 + AAC 192k, faststart.
7. QA: ffprobe (720x1280, 24fps, durasi, audio), freezedetect/blackdetect,
   ebur128 ≈-14 LUFS, contact sheet frame final tiap scene diperiksa visual:
   gaya 3D toon terbaca, tidak ada hitam, gerakan sinkron, subtitle terbaca.

## Jebakan (terbukti)

- Jangan sajikan 2D datar/HyperFrames sebagai hasil kit. HyperFrames hanya bila gaya lain memang diminta.
- `setup.sh` kit menulis vendor ke folder kit + clone GitHub; lengkapi manual
  di folder proyek. Chromium sistem tidak bisa di-launch Playwright.
- Cahaya preset kit (hemi 1,15 + sun 2,5) meledakkan warna di render target
  byte: turunkan hemi ≈0,6, sunI ≈1,1 (malam 0,55/0,85) atau pakai HalfFloat.
  PointLight three r160 fisik: intensitas lampu mercusuar 55, bukan 900.
- Kamera tracking offset tetap kehilangan hero saat ia mengelilingi bangunan;
  orbit kamera mengikuti sudut hero. Kapal/prop di balik dek jembatan tidak
  terlihat — panggung di sisi foreground sungai. Layar kapal lebih tinggi
  dari dek tidak masuk akal lewat bawah jembatan; pakai kapal motor.
- `#include <fog_vertex>` di baris sendiri; pass akhir `linearToOutputTexel`;
  swap material normal+depth per mesh (kartu mask alpha, langit/blob/awan/
  beam/hujan ndSkip); ink hanya sisi dekat, pudar 140-520 m.
- Render target byte + tanpa MSAA + DOF 16 tap + mesh kecil tidak castShadow
  mempercepat SwiftShader; toDataURL memaksa sinkronisasi — itulah biaya
  per frame, bukan JS renderFrame.
- Subtitle satu kalimat penuh ditolak; backsound terlalu sunyi ditolak —
  ukur -6 dB. Jangan install global.
