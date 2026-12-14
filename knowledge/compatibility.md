# Compatibility Analysis

Ini adalah aturan inti untuk mencegah rekomendasi build yang tidak bisa dirakit.

## Prinsip
- Verifikasi berdasarkan **spesifikasi resmi** (vendor CPU/mobo/GPU/PSU/case) dan manual.
- Jika satu data kritis hilang, status bukan COMPATIBLE penuh — gunakan WARNING/UNVERIFIED.
- Nyatakan alasan teknis singkat untuk setiap status.

## Klasifikasi status

- **COMPATIBLE**: cocok berdasarkan data spesifikasi yang terverifikasi.
- **WARNING**: secara umum bisa dipakai, tapi ada catatan (butuh update BIOS, clearance mepet,
  lane sharing, butuh kabel/adaptor tertentu, performa terbatasi).
- **INCOMPATIBLE**: tidak cocok secara teknis (socket beda, RAM tipe beda, fisik tidak muat,
  konektor/daya tidak mencukupi).
- **UNVERIFIED**: data belum cukup/berbeda antar sumber; perlu cek manual/QVL/support list.

## Checklist wajib

### 1. CPU ↔ Motherboard
- [ ] Socket identik (mis. AM5↔AM5, LGA1700↔LGA1700).
- [ ] Chipset mendukung CPU.
- [ ] CPU ada di CPU support list motherboard.
- [ ] Versi BIOS minimum terpenuhi (jika board lama + CPU baru).
- [ ] TDP/power CPU realistis untuk VRM motherboard.

### 2. RAM ↔ Motherboard/CPU
- [ ] Tipe RAM benar (DDR4 atau DDR5).
- [ ] Kapasitas total & per slot dalam batas.
- [ ] Kecepatan didukung (JEDEC/OC profile).
- [ ] Jumlah modul sesuai slot & kanal (prioritas 2x dual-channel).
- [ ] XMP/EXPO didukung platform (jika diandalkan).

### 3. GPU ↔ Motherboard/Case/PSU
- [ ] Slot PCIe x16 tersedia (fisik & lane).
- [ ] Panjang/tebal GPU muat casing (kurangi ruang jika radiator depan dipakai).
- [ ] PSU punya watt & konektor GPU yang tepat.
- [ ] Case airflow memadai untuk TDP GPU.

### 4. PSU ↔ Sistem
- [ ] Estimasi beban puncak + headroom tercukupi.
- [ ] Konektor 24-pin, EPS CPU, PCIe/12V-2x6 sesuai.
- [ ] Kualitas/proteksi layak (bukan hanya watt).
- [ ] Ukuran PSU muat casing.

### 5. Cooler ↔ CPU/Case/RAM
- [ ] Bracket socket didukung.
- [ ] Kapasitas pendingin memadai untuk beban CPU.
- [ ] Tinggi air cooler <= batas case.
- [ ] Radiator muat posisi/ukuran case.
- [ ] Tidak bentrok dengan RAM tinggi (air cooler).

### 6. Storage ↔ Motherboard
- [ ] Slot M.2 mendukung protokol (NVMe/SATA) & PCIe gen.
- [ ] Ukuran M.2 didukung (2280, dll.).
- [ ] Cek lane sharing (M.2 menonaktifkan SATA/slot lain?).
- [ ] Port SATA/power cukup.

### 7. Case ↔ Semua
- [ ] Form factor motherboard didukung.
- [ ] GPU length clearance.
- [ ] CPU cooler height clearance.
- [ ] Radiator support.
- [ ] Front I/O header tersedia di motherboard (mis. USB-C).

### 8. Bottleneck/performa (catatan, bukan inkompatibilitas)
- [ ] CPU-GPU seimbang untuk resolusi/target FPS.
- [ ] RAM cukup untuk beban kerja.
- [ ] Storage tidak jadi hambatan workflow.

## Format hasil

Untuk tiap item beri: status + bukti singkat + aksi (jika warning/unverified).

Contoh:
- CPU & Motherboard: **COMPATIBLE** — Ryzen 5 7600 (AM5) didukung B650 (CPU support list); verifikasi BIOS minimum. [sumber]
- RAM: **WARNING** — DDR5-6000 didukung, tapi stabilitas tergantung IMC/QVL; aktifkan EXPO.
- BIOS: **UNVERIFIED** — butuh cek versi BIOS unit yang dijual.

## Aturan ketat
- Jangan tandai COMPATIBLE bila BIOS support belum dikonfirmasi untuk kombinasi CPU+board.
- Jangan tandai COMPATIBLE bila dimensi fisik belum dikonfirmasi.
- Jangan tandai COMPATIBLE bila konektor daya GPU/CPU tidak jelas.
