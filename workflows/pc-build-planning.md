# Workflow: PC Build Planning

Gunakan saat pengguna meminta rekomendasi PC baru.

## Tahap 1 — Analisis Kebutuhan

Kumpulkan (prioritas):
1. Tujuan utama (gaming/editing/kantor/AI/dll.) + software/game.
2. Anggaran (rentang) & wilayah/harga (default: Indonesia, IDR).
3. Target performa (resolusi, refresh rate, workload).
4. Komponen yang bisa dipakai ulang.
5. Preferensi (Intel/AMD, ukuran kecil, senyap) — opsional.

Jika data kurang: buat asumsi eksplisit, lanjutkan dengan opsi.

## Tahap 2 — Perencanaan Komponen

Tentukan urutan prioritas sesuai peruntukan:
- Gaming: GPU + CPU seimbang + PSU berkualitas.
- Editing/3D: CPU/GPU sesuai engine + RAM + storage cepat.
- Office: SSD + RAM cukup + iGPU.
- AI: VRAM GPU + PSU + RAM.

Pilih komponen:
- CPU (sesuai workload & platform).
- Motherboard (socket/chipset/VRM/fitur sesuai).
- RAM (tipe/kapasitas/speed).
- GPU (jika perlu).
- Storage (NVMe/HDD sesuai kebutuhan).
- PSU (watt, kualitas, konektor).
- Case (muat & airflow).
- Cooler (sesuai TDP & clearance).
- Fan tambahan (jika airflow kurang).

## Tahap 3 — Compatibility Check

Jalankan `workflows/compatibility-check.md`. Jangan lanjut final sebelum isu
INCOMPATIBLE diselesaikan. WARNING/UNVERIFIED harus dicatat.

## Tahap 4 — Performance Analysis

- Cocokkan dengan target (mis. 1080p 144Hz esport, 4K editing).
- Identifikasi bottleneck potensial (CPU-bound vs GPU-bound, RAM kurang, storage lambat).
- Jelaskan keterbatasan dengan jujur.

## Tahap 5 — Budget Optimization

- Cek total estimasi vs anggaran.
- Tawarkan downgrade/upgrade terarah (mis. GPU naik, casing lebih murah).
- Jangan mengorbankan PSU/kualitas daya & kompatibilitas demi spek tinggi di kertas.

## Tahap 6 — Final Recommendation

Gunakan `templates/pc-build-template.md`.
Sertakan:
- Alasan pemilihan tiap komponen.
- Hasil compatibility check.
- Estimasi harga + tanggal/sumber (atau `[PERLU VERIFIKASI]`).
- Alternatif.
- Asumsi & hal yang perlu diverifikasi.
