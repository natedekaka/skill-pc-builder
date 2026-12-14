# Workflow: PC Upgrade

Gunakan saat pengguna ingin menaikkan performa PC yang sudah ada.

## Tahap 1 — Inventaris PC lama
Kumpulkan:
- CPU, motherboard (model & BIOS), RAM (tipe/kapasitas/speed), GPU, PSU (model/watt),
  storage, case, cooler, OS.
- Keluhan utama (lambat, FPS rendah, kurang storage, overheat).

## Tahap 2 — Identifikasi bottleneck
- Gaming FPS rendah: cek GPU/CPU/RAM/resolusi.
- Aplikasi lambat: cek CPU/RAM/storage.
- Multitasking berat: cek RAM.
- Load lama: cek HDD -> SSD.
- Overheat/throttle: cek cooler/airflow/paste.

## Tahap 3 — Prioritas upgrade
Urutkan berdasarkan dampak terbesar per biaya:
1. HDD -> SSD (dampak respons besar).
2. RAM kurang -> tambah/naik kapasitas.
3. GPU (gaming/render) jika CPU masih memadai.
4. CPU (+ mungkin motherboard/RAM) jika bottleneck CPU.
5. PSU jika tidak layak untuk GPU baru.
6. Cooling/case jika thermal buruk.

## Tahap 4 — Cek kompatibilitas
Gunakan `workflows/compatibility-check.md` untuk komponen baru terhadap sistem lama.
Perhatikan khusus:
- BIOS motherboard untuk CPU baru.
- PSU watt & konektor untuk GPU baru.
- Clearance GPU/cooler di case lama.
- Tipe RAM (DDR4 vs DDR5 tidak bisa campur).
- Bottleneck setelah upgrade.

## Tahap 5 — Bandingkan opsi
- Upgrade parsial vs rakit baru.
- Hitung biaya total upgrade (termasuk bagian yang ikut harus diganti).
- Jika upgrade butuh ganti platform (CPU+mobo+RAM) + GPU + PSU, pertimbangkan build baru.

## Tahap 6 — Rekomendasi
Berikan:
- Komponen yang dipertahankan.
- Komponen yang diganti (dengan alasan).
- Hasil kompatibilitas.
- Estimasi biaya.
- Urutan upgrade bertahap bila anggaran terbatas.
