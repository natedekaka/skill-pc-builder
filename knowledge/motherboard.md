# Motherboard

## Peran
Motherboard menentukan kompatibilitas utama: socket CPU, chipset, RAM, slot ekspansi,
storage, konektivitas, dan kualitas power delivery (VRM).

## Konsep kunci
- **Socket & chipset**: harus cocok dengan CPU. Chipset menentukan fitur (OC, PCIe lane,
  port USB/SATA, jumlah M.2). Selalu cek CPU support list resmi vendor board.
- **BIOS/UEFI**: CPU baru mungkin butuh BIOS versi minimum. Beberapa board punya
  fitur BIOS Flashback/USB BIOS Flash — berguna untuk update tanpa CPU lama.
- **Form factor**:
  - ATX: slot ekspansi penuh, umum.
  - Micro-ATX (mATX): lebih ringkas, slot lebih sedikit.
  - Mini-ITX: sangat ringkas, 1 slot PCIe, 2 slot RAM, airflow/compat lebih ketat.
- **VRM & power delivery**: kualitas fase VRM, heatsink, dan rating arus memengaruhi
  stabilitas CPU high-power. Jangan pasang CPU flagship di board VRM minim.
- **RAM**: tipe (DDR4 *atau* DDR5, umumnya tidak keduanya), jumlah slot (2/4),
  kapasitas maks, kecepatan JEDEC/OC, profil XMP/EXPO, dukungan QVL.
- **Slot PCIe**: x16 untuk GPU (cek gen & lane electrical), x1/x4 untuk add-in.
  Perhatikan lane sharing dengan M.2.
- **Storage**: jumlah slot M.2 (SATA/NVMe, PCIe gen, ukuran 2280/22110) dan port SATA.
  M.2 tertentu bisa menonaktifkan port SATA — cek manual.
- **Konektivitas**: USB belakang/depan (2.0/3.x/USB-C), LAN (1G/2.5G), Wi-Fi/Bluetooth,
  audio codec, header front panel.
- **Fitur lain**: Debug LED/Q-LED, POST code, TPM, BIOS flashback, PCIe latch.

## Cara memilih
1. Mulai dari CPU -> socket/chipset.
2. Pilih form factor sesuai casing.
3. Pastikan dukungan BIOS untuk CPU.
4. Cek VRM sesuai kebutuhan CPU.
5. Cek kebutuhan RAM (DDR4/DDR5, kapasitas).
6. Cek jumlah M.2/SATA & USB yang dibutuhkan.
7. Cek fitur (Wi-Fi, BIOS flashback) sesuai kebutuhan.

## Pitfall
- DDR4 board tidak kompatibel dengan RAM DDR5 (dan sebaliknya).
- Board murah + CPU high-TDP = throttling.
- Asumsi semua M.2 mendukung NVMe (ada M.2 SATA-only).
- Lupa cek CPU support list/BIOS version.
- Kehabisan header USB/front panel.

## Data yang wajib diverifikasi
- CPU support list & BIOS minimum.
- Tipe/kapasitas/kecepatan RAM didukung.
- Layout slot PCIe & lane sharing.
- Spesifikasi M.2 (NVMe/SATA, gen, lane source CPU/chipset).
- Konektor daya (24-pin, 8-pin EPS 1x/2x).
