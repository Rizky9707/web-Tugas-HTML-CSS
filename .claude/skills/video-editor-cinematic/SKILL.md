---
name: video-editor-cinematic
description: Gunakan saat pengguna ingin mengedit video bergaya sinematik - color grading teal & orange, letterbox 2.35:1, transisi halus, title/teks sinematik, dan pacing film. Pemicu - "edit video cinematic", "video sinematik", "color grading film", "title sequence", "trailer", "bikin video terlihat seperti film", "teks cinematic", "font cinematic".
---

# Video Editor Cinematic

Skill untuk mengubah footage biasa menjadi video bergaya film: grading warna, rasio layar lebar, ritme potongan, sound design, dan tipografi sinematik.

## 1. Tipografi: 2 Font Cinematic

Selalu pakai **tepat dua font**: satu untuk judul (display), satu untuk teks pendukung.

| Peran | Font | Kenapa |
|---|---|---|
| **Judul / Title** | **Cinzel** (Regular/Bold) | Serif kapital bergaya prasasti Romawi, kesan epik, megah, ala poster film sejarah/fantasi |
| **Subjudul / Kredit / Caption** | **Montserrat** (Light 300 / Medium 500) | Sans-serif geometris bersih, kontras dengan Cinzel, terbaca di layar kecil |

Download gratis di Google Fonts: <https://fonts.google.com/specimen/Cinzel> dan <https://fonts.google.com/specimen/Montserrat>.

**Alternatif pasangan** (sesuaikan genre):
- Aksi / thriller: **Bebas Neue** + **Montserrat Light**
- Drama / romantis: **Playfair Display Italic** + **Raleway Light**

### Aturan teks
- Judul: SEMUA KAPITAL, letter-spacing lebar (+150 s.d. +400), ukuran besar, warna putih hangat `#F2E9DC` atau emas `#C9A227`.
- Subjudul: kapital kecil, letter-spacing +200, opacity 80%, ukuran sekitar 35-40% judul.
- Jangan lebih dari 2 font, 2 ukuran, 2 warna per layar.
- Beri bayangan lembut (blur 20-40, opacity 40-60%) atau glow tipis, bukan outline tebal.
- Posisi: tengah (title card) atau sepertiga bawah di dalam area letterbox (lower third).
- Animasi: fade-in 1-1.5 dtk + zoom sangat pelan (100% -> 104%), tracking melebar perlahan. Hindari bounce/spin.
- Tahan teks minimal 1 dtk per 3 kata agar terbaca.

## 2. Alur Kerja

1. **Tanya singkat**: genre/mood, durasi, platform (YouTube 16:9, Reels 9:16), musik, dan teks yang ingin ditampilkan.
2. **Susun timeline**: Hook (0-5 dtk) -> Build -> Klimaks -> Resolusi + title card.
3. **Rough cut**: buang bagian goyang/mati, potong di gerakan (match cut), durasi shot 2-5 dtk; bagian emosional boleh 6-8 dtk.
4. **Color grading** (lihat bagian 3).
5. **Letterbox & framing**: canvas 2.35:1 (atau 2.39:1) dengan bar hitam; pada 1920x1080 tinggi video efektif ~818 px.
6. **Tipografi**: terapkan font Cinzel + Montserrat (bagian 1).
7. **Audio**: musik skor orkestra/ambient, sound design (whoosh, riser, impact), ducking musik saat dialog.
8. **Export** (bagian 5).

## 3. Color Grading

- **Look dasar teal & orange**: shadow condong teal (`#1F4E5F`), highlight/kulit condong orange hangat (`#E8A15C`).
- Kontras S-curve lembut; hitam sedikit diangkat (lifted blacks) untuk kesan film.
- Saturasi 85-95% (turunkan sedikit), vibrance naik agar kulit tetap natural.
- Tambah **film grain** 8-15% dan **vignette** halus (-15 s.d. -25).
- Opsional: halation/glow pada highlight, chromatic aberration sangat tipis (< 3%).
- Pakai LUT cinematic (mis. "Kodak 2383" atau "Fuji 3513") di 60-80% intensitas, lalu koreksi manual.
- Konsistensi: grade satu shot, lalu salin ke shot lain dan tweak exposure/white balance.

| Genre | Arah warna |
|---|---|
| Epik / aksi | Teal-orange, kontras tinggi |
| Drama | Desaturasi, warna hangat, grain lebih |
| Horor / thriller | Hijau-biru dingin, shadow pekat |
| Romantis / nostalgia | Hangat, highlight lembut, glow |

## 4. Transisi & Pacing

- Dominan **hard cut** dan **dissolve** 12-24 frame; hindari transisi flashy (star wipe, cube).
- **J-cut / L-cut**: audio shot berikutnya mulai sebelum gambar berganti.
- **Speed ramp** pada momen aksi; slow motion 50% (60 fps -> 24/30 fps) untuk emosi.
- **Dip to black** antar bab; fade-in dari hitam di awal, fade-out di akhir.
- Potong di beat musik; sisakan "napas" (momen tenang) sebelum klimaks.
- Frame rate target: **24 fps** (180 derajat shutter).

## 5. Pengaturan Export

| Platform | Resolusi | Codec | Bitrate |
|---|---|---|---|
| YouTube | 3840x2160 / 1920x1080 | H.264 / H.265 | 35-45 Mbps (4K), 12-16 Mbps (1080p) |
| Instagram Reels / TikTok | 1080x1920 | H.264 | 10-15 Mbps |
| Arsip master | sesuai sumber | ProRes 422 HQ | - |

Audio AAC 320 kbps, 48 kHz.

### Contoh perintah FFmpeg (letterbox + grade dasar + teks)

```bash
ffmpeg -i input.mp4 \
  -vf "scale=1920:818:force_original_aspect_ratio=increase,crop=1920:818,\
pad=1920:1080:0:131:black,\
eq=contrast=1.12:saturation=0.9:gamma=0.97,\
colorbalance=rs=0.08:bs=0.1:rh=0.12:bh=-0.08,\
noise=alls=8:allf=t,vignette=PI/6,\
drawtext=fontfile=Cinzel-Bold.ttf:text='JUDUL FILM':fontsize=96:fontcolor=0xF2E9DC:x=(w-text_w)/2:y=(h-text_h)/2:alpha='if(lt(t,1),t,1)',\
drawtext=fontfile=Montserrat-Light.ttf:text='SEBUAH CERITA SINEMATIK':fontsize=34:fontcolor=0xF2E9DC@0.8:x=(w-text_w)/2:y=(h/2)+80" \
  -r 24 -c:v libx264 -crf 17 -preset slow -c:a aac -b:a 320k output.mp4
```

Letakkan `Cinzel-Bold.ttf` dan `Montserrat-Light.ttf` di folder kerja (atau beri path penuh).

## 6. Checklist Sebelum Selesai

- [ ] Hanya 2 font (Cinzel + Montserrat atau pasangan alternatif)
- [ ] Rasio 2.35:1 dengan bar hitam rapi
- [ ] Grading konsisten antar shot, kulit tidak oranye berlebihan
- [ ] Teks terbaca (durasi cukup, kontras cukup)
- [ ] Musik tidak menutupi dialog; ada sound design
- [ ] Fade in/out di awal dan akhir
- [ ] Export sesuai platform, 24 fps
