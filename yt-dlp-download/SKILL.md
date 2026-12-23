---
name: yt-dlp-download
description: "Download video sumber YouTube 1080p pakai yt-dlp untuk clipping Pages (TBQ, Mukbangin, Eating be happy, World is calm, 中国吃播): cookies, format selection, bot-check, verifikasi ffprobe, transit Drive gpu/sources. Pakai skill ini setiap kali mengunduh sumber video baru."
---

# yt-dlp — Download Sumber Video

## Setup di VM ini

- yt-dlp **tidak ada di PATH**. Yang dipakai: `~/workspace/clipsmith/.venv/bin/yt-dlp` (versi terverifikasi 2026.11.23). Alternatif: `~/workspace/ai-youtube-shorts-generator/venv/bin/yt-dlp`.
- Cookies YouTube: `~/.youtube-cookies.txt`, chmod 600. Perlakukan seperti password: jangan pernah di-commit, di-upload ke Drive `gpu/sources` (folder itu anyone-with-link), ditempel di chat, atau masuk skill/repo mana pun. Kalau cookies kedaluwarsa, minta Fer ekspor ulang dari browser-nya.
- Deno terpasang untuk n-challenge YouTube; kalau muncul error n-challenge / HTTP 429, upgrade yt-dlp dulu sebelum utak-atik yang lain.

## Download standar 1080p

Target: video 1080p (h264 atau AV1) + audio AAC, satu file `source.mp4` di folder kerja series:

```bash
cd <folder-series>/work
~/workspace/clipsmith/.venv/bin/yt-dlp \
  --cookies ~/.youtube-cookies.txt \
  -f "bestvideo[height<=1080]+bestaudio/best[height<=1080]" \
  --merge-output-format mp4 \
  -o source.mp4 "<URL>"
```

- `--no-check-certificate` dipakai di script-script lama karena egress proxy VM; tambahkan hanya kalau TLS error.
- Nama file sumber mengikuti pola series: `source.mp4` di `work/`, atau untuk transit Drive: `<page>-<slug>-<videoId>.mp4` (mis. `mukbangin-bella-bebek-unagi-o7TkhyturB0.mp4`).
- Subtitle otomatis (buat transkrip/cut list): `--write-auto-subs --sub-langs "id,en" --skip-download`.

## Bot-check dan format mentok

YouTube sering menolak ("Sign in to confirm you're not a bot") atau hanya memberi format 18 (360p) dari VM. Urutan fallback yang terbukti di operasi ini:

1. Pastikan cookies kepakai (`--cookies ~/.youtube-cookies.txt`) dan yt-dlp versi terbaru.
2. Coba player client lain: `--extractor-args youtube:player_client=android` atau `tv_embedded`. Catatan: client android/tv_embedded kadang hanya dapat format 18 (360p) — itu BUKAN 1080p, jangan diterima sebagai sumber final.
3. Kalau download putus di tengah ("bytes read, more expected") dan retry yt-dlp tidak maju: ambil URL langsung lalu resume pakai curl:
   ```bash
   U=$(yt-dlp --cookies ~/.youtube-cookies.txt -f 18 --get-url "<URL>" | head -1)
   curl -L -C - -o source.mp4 "$U"
   ```
   File `.part` dari yt-dlp bisa jadi basis resume. Ulangi sampai ukuran file = total yang dilaporkan yt-dlp.
4. Jalur 1080p yang paling terbukti: download di Colab (IP Google, jarang kena bot-check), simpan ke Drive `zcliptzz/gpu/sources/`, lalu render dari sana. VM download cocok untuk riset/transkrip; sumber final 1080p lewat Colab/Drive.

## Verifikasi wajib sebelum render

Jangan percaya exit code saja. Selalu:

```bash
ffprobe -v error -show_entries stream=codec_name,width,height -show_entries format=duration,size -of default=noprint_wrappers=1 source.mp4
```

- Resolusi harus 1920x1080 (atau sesuai sumber), durasi cocok dengan durasi video YouTube, ukuran file = total yang dilaporkan yt-dlp.
- Uji ekstrak frame di detik akhir untuk memastikan file tidak terpotong.
- Sumber AV1/VP9 panjang: render per-segmen `-ss/-to` + concat demuxer, jangan trim/concat filter (RAM meledak).

## Transit dan arsip

- Sumber final di-upload ke Drive `zcliptzz/gpu/sources/` (folder id `1kHA3oi0MQWfPQx9cylE_yCq8UwFVyXFX`) untuk render Colab; output render ke `zcliptzz/gpu/output/`.
- Drive cuma transit (15 GB, sempit); stok panas di VM, arsip dingin per konten jadi ke Telegram.
- Jangan download ulang sumber yang sudah ada — cek folder series + Drive dulu. Satu video sumber = satu series; jangan gabung beberapa video jadi kompilasi.

## Aturan keras

- Cookies tidak pernah keluar dari `~/.youtube-cookies.txt`: tidak ke GitHub, Drive, chat, atau skill.
- Video yang diblokir klaim copyright (mis. WMG) tidak diunduh ulang lewat jalur lain; catat dan lewati.
- Download hanya untuk produksi klip Pages sendiri; kredit kreator tetap di caption.
