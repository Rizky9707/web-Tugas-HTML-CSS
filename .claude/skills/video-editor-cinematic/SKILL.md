---
name: video-editor-cinematic
description: Gunakan saat pengguna ingin mengedit video atau slideshow foto bergaya sinematik - hard cut di ketukan musik, color grading natural, tipografi 2 font (Cinzel + Montserrat), teks tersirat, safe zone Reels/TikTok/Shorts, dan musik latar hangat. Pemicu - "edit video cinematic", "video sinematik", "slideshow foto jadi video", "color grading film", "title sequence", "trailer", "bikin video terlihat seperti film", "teks cinematic", "font cinematic", "video untuk reels".
---

# Video Editor Cinematic

Skill untuk mengubah footage atau foto biasa menjadi video yang terasa seperti film. Bekerjalah seperti editor dengan pengalaman 20+ tahun: **tahan diri**. Efek yang kelihatan "keren" biasanya justru terlihat norak. Yang membuat video terasa sinematik adalah ritme, kontras antar bagian, warna yang jujur, tipografi yang bersih, dan suara.

## 0. Prinsip Utama

1. **Cerita dulu, efek belakangan.** Setiap transisi, teks, dan bunyi harus punya alasan. Kalau tidak bisa menjawab "kenapa di sini?", buang.
2. **Hard cut adalah default.** Potong tepat di ketukan musik. Transisi hanya untuk pergantian bab atau momen emosional.
3. **Biarkan gambar bernapas.** Gerak kamera pelan, teks sedikit, jeda cukup.
4. **Subtil lebih kuat daripada eksplisit.** Terutama untuk teks tentang tema seperti pertemanan, keluarga, atau perjalanan: biarkan gambar yang menunjukkannya, bukan kalimat.
5. **Selalu verifikasi.** Ambil frame cuplikan, ukur posisi teks, ukur loudness. Jangan menebak.

## 1. Tipografi: 2 Font Cinematic

Pakai **tepat dua font**: satu untuk judul dan pesan utama, satu untuk kalimat pendukung.

| Peran | Font | Bobot | Kenapa |
|---|---|---|---|
| Judul / pesan moral | **Cinzel** | Bold (utama), Regular (halus) | Serif kapital bergaya prasasti Romawi, kesan epik dan elegan |
| Kalimat pendukung / caption | **Montserrat** | **Medium 500** (utama), Light hanya untuk layar besar | Sans-serif geometris yang bersih dan kontras dengan Cinzel |

**Alternatif pasangan:** Bebas Neue + Montserrat (aksi/thriller), Playfair Display Italic + Raleway (drama/romantis).

### Aturan keterbacaan (penting)
- **Jangan pakai Montserrat Light di bawah 60 px pada canvas 1080 lebar.** Hasilnya tipis dan sulit dibaca di ponsel. Pakai Medium 500, ukuran 56-64 px.
- Judul Cinzel Bold 64-72 px. Pecah menjadi 2-3 baris pendek daripada satu baris panjang yang mengecil.
- **Satu ukuran huruf untuk semua baris dalam satu teks.** Jangan biarkan tiap baris mengecil sendiri-sendiri.
- Warna hampir putih (`#FCF8F0`), 100% opacity. Bayangan lembut gelap (blur 8-10 px) dan **gradien gelap di bagian bawah frame** (alpha 0.6-0.75) supaya terbaca di atas foto terang.
- Cinzel tidak punya huruf kecil sungguhan: tulis dalam kapital. Montserrat boleh huruf biasa (sentence case) untuk nada yang lebih tenang.
- Letter-spacing: Cinzel +4 s.d. +7 px, Montserrat +2 px. Filter `drawtext` FFmpeg **tidak mendukung letter-spacing**, jadi render teks ke PNG transparan dengan PIL, lalu `overlay` di FFmpeg.
- Animasi: fade-in/out 0.9 detik. Tanpa bounce, spin, atau typewriter.
- Tahan teks minimal sekitar 1 detik per 3 kata.

### Mendapatkan font
- `raw.githubusercontent.com` bisa diblokir proxy di lingkungan cloud. Jalur yang terbukti jalan: **npm**.

```bash
npm pack @fontsource/cinzel @fontsource/montserrat
tar xzf fontsource-cinzel-*.tgz -C c && tar xzf fontsource-montserrat-*.tgz -C m
pip install fonttools brotli
python3 -I -c "
from fontTools.ttLib import TTFont
for s,d in [('c/package/files/cinzel-latin-700-normal.woff2','Cinzel-Bold.ttf'),
            ('m/package/files/montserrat-latin-500-normal.woff2','Montserrat-Medium.ttf')]:
    f=TTFont(s); f.flavor=None; f.save(d)"
```

## 2. Safe Zone Reels / TikTok / Shorts (canvas 1080x1920)

Antarmuka aplikasi menutupi sebagian layar. Letakkan semua teks di dalam zona aman:

| Sisi | Jarak minimum dari tepi |
|---|---|
| Atas | **250 px** (nama akun, tombol atas) |
| Bawah | **340 px** (caption, musik, tombol interaksi); lebih aman 420 px |
| Kiri dan kanan | **120 px** (kolom ikon di kanan) |

Artinya: teks di y antara 250 dan 1580, x antara 120 dan 960. Lebar maksimum satu baris sekitar 840 px.

**Selalu ukur, jangan menebak.** Cek bounding box piksel teks solid (alpha >= 250) pada PNG teks:

```python
ys, xs = np.where(alpha >= 250)
ok = ys.min() >= 250 and ys.max() <= 1580 and xs.min() >= 120 and xs.max() <= 960
```

Kalau pakai bar hitam sinematik di atas dan bawah, ingat bahwa bar itu juga memakan area. Zona aman tetap diukur dari tepi canvas 1920.

## 3. Menulis Teks (Copy)

- Pendek: 3-6 kata per kalimat, 4-6 teks untuk video 30 detik.
- **Jangan menyebut tema secara literal.** Hindari "teman", "persahabatan", "bersama", "tidak ada yang berjalan sendirian". Kalimat yang terlalu jelas terasa lebay. Gambar sudah bercerita.
- Pakai pengamatan konkret dan nada tenang. Pesan moral cukup satu gagasan, diucapkan sekali.
- Struktur tiga babak: **kesan menyenangkan, perjalanan, renungan.**

Contoh (video perjalanan rombongan): "Hari itu terang sekali." / "Tidak ada yang terlalu serius." / "Berangkat selagi gelap." / "Jauh, tapi tidak terasa." / "TUJUAN HANYALAH ALASAN UNTUK BERANGKAT" / "PERJALANAN TERBAIK TAK INGIN CEPAT SAMPAI".

## 4. Alur Kerja

1. **Tanya singkat** hanya bila perlu: genre/mood, durasi, platform (16:9 atau 9:16), apakah ada musik/teks dari pengguna. Kalau pengguna sudah memberi arahan, langsung kerjakan.
2. **Kurasi dan urutkan** bahan. Buka dengan gambar yang paling hangat atau lapang (establishing), lalu bagian cerita, lalu penutup dengan gambar paling kuat (misalnya foto rombongan).
3. **Tentukan tempo dulu** (mis. 96 BPM, 1 ketukan = 0.625 dtk). Semua titik potong jatuh di kelipatan ketukan, dan perubahan musik sejajar dengan pergantian bab.
4. **Rough cut**, lalu variasikan durasi: shot pembuka dan penutup 3-4 dtk, shot detail/insert 1-1.5 dtk, montase cepat 1.25-2 dtk.
5. **Grading**, **tipografi**, **musik**, lalu **export** dan **QA** (bagian 8).

## 5. Transisi dan Pacing

- **Hard cut tepat di ketukan** untuk hampir semua potongan.
- **Dip to black (0.8 dtk)** untuk pergantian bab, misalnya siang ke malam.
- **Dissolve panjang (1 dtk)** hanya untuk dua gambar yang bingkainya mirip (foto rombongan kedua mirip pertama, jadi terasa seperti "live photo").
- Fade-in dari hitam 1 dtk di awal, fade-out 1.5 dtk di akhir.
- **Jangan pakai**: flash putih berulang, whoosh di tiap potongan, pixelize, radial, spin, star wipe, cube, atau menumpuk banyak jenis transisi. Daftar efek yang berbeda-beda di tiap potongan terlihat amatir.
- Trik hard cut di `xfade`: pakai `transition=fade` dengan durasi 1 frame (`1/24`) dan offset `titik_potong - durasi/2`.
- Hindari `zoomin` bawaan xfade: ia meredupkan frame di tengah transisi.

### Gerak kamera pada foto (Ken Burns)
- Zoom sangat pelan dan **berkecepatan konstan**: `amt = min(0.045, 0.014 * durasi_klip)`. Zoom in dan zoom out bergantian per klip.
- Upscale dulu agar tidak jitter: `scale=2160:3280:force_original_aspect_ratio=increase,crop=2160:3280,zoompan=...:s=1080x1640:fps=24`.
- Beri tambahan 2 frame pada `d` zoompan agar tidak ada frame kosong di akhir klip.

## 6. Color Grading (Natural)

Mulai dari hasil yang jujur, lalu geser sedikit saja:

```
eq=contrast=1.06:saturation=1.0:gamma=0.98,
colorbalance=rs=-0.03:bs=0.04:rh=0.04:bh=-0.03,
curves=all='0/0.025 0.5/0.5 1/0.985',
noise=alls=5:allf=t
```

- Bayangan sedikit teal, highlight sedikit hangat, hitam diangkat tipis, grain halus.
- **Jangan** menekan saturasi (<0.9) atau memberi vignette tebal. Vignette gelap di sudut dan warna layu membuat foto terlihat murung dan murahan.
- Genre berbeda boleh lebih berani: aksi (teal-orange kontras tinggi), horor (hijau-biru dingin), nostalgia (hangat, glow). Tapi tetap pertahankan warna kulit natural.
- Konsistensi lebih penting dari gaya: grade satu shot, salin ke lainnya, lalu koreksi exposure dan white balance.

## 7. Musik dan Suara

- Pilih musik yang **menopang emosi, bukan menarik perhatian**. Hangat dan tenang, tempo 80-100 BPM untuk cerita reflektif.
- Struktur: intro pelan, groove mengalir, jeda/dip tepat sebelum bagian moral, bagian akhir yang paling penuh, lalu penutup lembut dengan ekor reverb.
- **Hindari** synth-pop ceria bergaya kartun, drum 4/4 keras, riser, crash, dan whoosh di tiap potongan.
- Prioritaskan musik berlisensi/bebas hak cipta milik pengguna. Bila harus disintesis (numpy): gitar arpeggio (Karplus-Strong), electric piano FM, vibes, bass sinus lembut, kick pendek, rim, shaker pelan, pad, dan **reverb konvolusi** dari impulse response noise yang meluruh. Beri sedikit humanize (waktu +/- 6 ms, velocity bervariasi).
- Hasil sintesis tetap tidak sebaik rekaman instrumen asli. Katakan hal ini kepada pengguna dan tawarkan memasang lagu pilihan mereka.
- **Loudness:** target sekitar -16 s.d. -14 LUFS terintegrasi, **true peak <= -2 dBFS**. AAC bisa overshoot beberapa dB, jadi beri headroom. Rantai yang berhasil: `lowpass=f=6500,loudnorm=I=-17:TP=-3:LRA=9`. Hasil akhir diukur ulang dengan `ebur128=peak=true`.

## 8. Export dan QA

| Platform | Resolusi | Codec | Catatan |
|---|---|---|---|
| Reels / TikTok / Shorts | 1080x1920, 24-30 fps | H.264 `crf 17`, AAC 256k, `+faststart` | patuhi safe zone (bagian 2) |
| YouTube | 1920x1080 atau 3840x2160 | H.264/H.265 | 12-16 Mbps (1080p), 35-45 Mbps (4K) |
| Arsip master | sesuai sumber | ProRes 422 HQ | - |

Foto vertikal 2:3 di canvas 1080x1920: tempatkan di area 1080x1640 dengan bar hitam 140 px di atas dan bawah (`pad=1080:1920:0:140`). Ini menjaga komposisi foto tanpa memotong orang di tepi, dan memberi nuansa sinematik tanpa memaksakan rasio 2.35:1.

### Checklist QA (wajib)
- [ ] Durasi tepat (`ffprobe -show_entries format=duration`)
- [ ] Hanya 2 font, ukuran terbaca di ponsel
- [ ] Semua teks masuk safe zone (diukur, bukan ditebak)
- [ ] Ambil frame di tengah teks, di tengah transisi, dan di awal/akhir; lihat sendiri hasilnya
- [ ] Tidak ada frame gelap/kosong di sambungan klip
- [ ] Loudness dan true peak sesuai target
- [ ] Transisi hemat: hard cut dominan, maksimal 3 jenis transisi
- [ ] Teks tidak menyebut tema secara literal
- [ ] Jelaskan ke pengguna apa yang belum diverifikasi (mis. belum didengarkan langsung, belum diunggah ke platform)
