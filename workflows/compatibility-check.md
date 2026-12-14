# Workflow: Compatibility Check

Gunakan sebelum memberikan konfigurasi final, saat user tanya "apakah cocok", atau saat upgrade.

## Input minimum
- Daftar komponen (model spesifik lebih baik dari seri umum).
- Penggunaan ulang komponen lama (jika ada).
- Kendala case/ukuran.

## Langkah

1. **Normalisasi nama model**
   - Pastikan model tepat (mis. RTX 4070 SUPER vs 4070, B650 vs B650M, DDR4 vs DDR5).
   - Jika model ambigu, minta klarifikasi atau tandai UNVERIFIED.

2. **Ambil spesifikasi resmi**
   - CPU: socket, memori, PCIe, TDP/PPT.
   - Motherboard: CPU support list, BIOS, RAM support/QVL, slot M.2/SATA, form factor.
   - GPU: dimensi, power, konektor.
   - Case: clearance GPU/cooler, radiator, form factor.
   - PSU: watt, konektor, tier/proteksi.
   - Cooler: socket, tinggi/radiator size, TDP rating.

3. **Jalankan checklist** dari `knowledge/compatibility.md`.

4. **Klasifikasikan tiap item**
   - COMPATIBLE / WARNING / INCOMPATIBLE / UNVERIFIED.
   - Sertakan bukti (spesifikasi/halaman support) dan tanggal akses bila dari web.

5. **Hitung daya**
   - Gunakan `knowledge/psu.md`. Tandai WARNING jika headroom tipis untuk transient spike.

6. **Ringkas keputusan**
   - Jika ada INCOMPATIBLE: berikan pengganti spesifik.
   - Jika ada UNVERIFIED kritis: beri langkah verifikasi (cek manual, CPU support list, label box BIOS).
   - Jika semua kritis COMPATIBLE: nyatakan siap rakit dengan catatan.

## Output
Gunakan `templates/compatibility-report.md`.

## Red flags (jangan lolos)
- "DDR5" dipasangkan ke board DDR4.
- CPU baru di board lama tanpa konfirmasi BIOS.
- GPU lebih panjang dari clearance case.
- PSU tidak punya konektor CPU/GPU yang dibutuhkan.
- 12V-2x6 dipaksakan dengan adaptor/kabel tidak tepat.
- Cooler tidak support socket.
