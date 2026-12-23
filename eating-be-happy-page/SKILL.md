---
name: eating-be-happy-page
description: "Kelola Facebook Page Eating be happy (mukbang Barat long-form): konsep Page, aturan series 1 sumber = 2-3 episode 5-10 menit, crop banner sosmed kreator, caption Inggris tanpa subtitle, urutan sumber kreator, render Colab GPU, slot tayang dan limit rolling Facebook. Pakai skill ini setiap kali memproduksi, merender, menjadwalkan, atau melaporkan stok konten Eating be happy."
---

# Eating be happy — Mengelola Page

Skill handover dari workspace Fer (zcliptzz), dicatat 23 Des 2026. Agent
penerima memakai akun baru dan membuat Page baru sendiri bernama
**Eating be happy**, posting di akunnya sendiri. Page lama milik Fer
(page_id `1482635941594659`) tidak diakses dan tidak dipakai.

## Konsep Page

- Niche: mukbang / eating show Barat (AS), format long-form 16:9.
- Kategori Page: Food and drink. Bio Bahasa Inggris.
- Satu Page satu niche; konten Page ini tidak dicampur dengan Page lain.

## Aturan series dan potong episode

- Perlakukan **1 video sumber = 1 series**, dipotong jadi **2–3 episode**,
  tiap episode **5–10 menit**.
- Buang bagian membosankan: intro/outro panjang, sponsor read, obrolan
  tanpa adegan makan yang kepanjangan.
- Susun episode **berurutan sesuai momen di video sumber** (kronologis,
  tidak tumpang tindih). Selesaikan satu sumber dulu sebelum pindah ke
  video berikutnya.
- Jangan menggabungkan beberapa video referensi jadi satu kompilasi;
  1 video = 1 konten.
- Riset dulu sebelum memotong: transkrip video sumber, tandai rentang
  adegan makan visual, blok sensitif, dan sponsor. Video yang isinya cuma
  obrolan soal makanan tanpa adegan makan visual tidak layak jadi series.
- Blok sensitif (politik, tragedi, materi dewasa, info medis pribadi)
  dibuang total dari cut list, bukan disensor sebagian. Episode yang masih
  mengandung materi sensitif ringan ditandai di catatan series dan boleh
  dibuang saat penjadwalan.

## Banner, subtitle, dan caption

- Hilangkan banner promosi sosmed kreator di video sumber
  (TikTok/YouTube/IG/X/FB) dengan cara **di-crop, bukan blur**. Posisi
  banner beda tiap video; ukur dari frame sumber 1080p sebelum render dan
  catat crop-nya di paket series. Crop yang bikin gambar ketarik vertikal
  21–33% diterima apa adanya, tapi dicatat.
- **Tanpa subtitle** di video.
- **Caption Bahasa Inggris saja**: hook di awal, ada pertanyaan buat
  penonton, hashtag secukupnya, credit kreator sumber. Jangan menyalin
  kata-kata kreator mentah-mentah jadi caption.

## Urutan sumber kreator

- Pakai urutan ini: **Bloveslife** (utama) → **Daym Drops** →
  **TheReportOfTheWeek** → **JoeysWorldTour**.
- Unduh sumber di resolusi 1080p penuh. YouTube kadang bot-check di Colab;
  jalur yang terbukti: unduh dari mesin lokal, upload ke Google Drive
  sebagai transit, render dari sana.
- Copyright: video sumber dipakai **tanpa izin/lisensi** kreator aslinya.
  Edit transformatif (potong, crop, caption baru) mengurangi risiko tapi
  tidak menghilangkannya. Jangan mengklaim materi ini berizin.

## Render

- Render final lewat **Google Colab GPU** dengan akun penerima sendiri;
  persiapan (download, transkrip, cut list) boleh di mesin lokal.
- Mount Google Drive dan selesaikan tap verifikasi HP (Yes + angka) di
  **awal** sesi, sebelum download/render. Render yang menunggu tap di akhir
  saat pemilik HP tidak standby akan kehilangan file hasil render.
- Pastikan GPU benar-benar teralokasi (cek nvidia-smi, mis. T4) sebelum
  mulai. "No backend with GPU available" dan usage limit itu nyata; kalau
  kena, berhenti dan retry di sesi lain, jangan memaksa.
- Render episode pertama dulu, cek frame hasil crop banner, baru lanjut
  episode berikutnya.
- Verifikasi tiap episode hasil render pakai ffprobe: 1920×1080, h264+AAC,
  tanpa stream subtitle, durasi sesuai cut list, banner hilang di frame cek.
- Simpan hasil render di penyimpanan lokal sebagai stok panas; Drive hanya
  transit, bukan satu-satunya salinan stok yang belum tayang.

## Paket per series

- Setiap series punya folder paket berisi: catatan series (sumber, judul
  episode, rentang potong, catatan sensitif), `captions.json`, catatan
  crop + langkah render, dan script potong.
- Status awal handover: stok jadi 6 episode (Series 01 pernah tayang di
  Page lama, Series 02 belum pernah tayang), paket Series 03–22 sudah
  terpetakan (total 62 episode) dan siap dirender berurutan.
- Series 20 ("What's Missing?", `TV88rNJIC2o`) tidak ada adegan makan
  visual; pakai Series 22 (`NJZB8T2UUwY`, mukbang McD 02:07–12:30, sponsor
  Factor 00:00–02:07 dibuang) sebagai penggantinya.
- Crop Series 17 diukur dari sumber 360p; cek ulang satu frame di 1080p
  sebelum render.

## Penjadwalan dan limit Facebook

- Slot tayang yang dipakai: **12:15 + 18:15 WIB**, 2 episode per hari,
  episode berurutan sesuai nomor series dan episode.
- Perlakukan kuota upload video Facebook sebagai **per akun, rolling
  24 jam, ±5–11 video/hari** untuk semua Page sekaligus, bukan reset
  tengah malam. Hitung keberhasilan di jendela 24 jam terakhir sebelum
  menembak batch baru.
- Kena 429 `RATE_LIMITED_DAILY_QUOTA`: berhenti, jangan retry paksa hari
  itu juga; keberhasilan sebelumnya tetap dihitung di jendela rolling.
  429 `RATE_LIMITED_TEMPORARY`: tunggu ±15 menit.
- Kartu persetujuan kedaluwarsa ±30 menit. Jadwalkan hanya saat pemilik
  akun standby approve, satu kartu sekali jalan, item wajib-tayang duluan.
- Jangan menjadwalkan stok tanpa perintah eksplisit pemilik akun; stok
  yang sudah jadi tidak otomatis berarti boleh tayang.

## Pelaporan

- Laporkan progres dari file nyata (jumlah file episode jadi, hasil
  verifikasi), jangan mengarang progres.
- Laporkan singkat per Page: stok berapa dari target, series apa yang
  selesai/sedang jalan, kendala apa, dan keputusan apa yang menunggu
  pemilik akun.
