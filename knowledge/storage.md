# Storage

## Peran
Storage menyimpan OS, aplikasi, dan data. Mempengaruhi kecepatan boot/load, respons
sistem, dan ruang kerja.

## Jenis
- **HDD**: kapasitas besar murah, lambat, mekanis. Cocok arsip/mass storage.
- **SATA SSD (2.5")**: jauh lebih cepat dari HDD, batas ~550 MB/s, pakai kabel SATA+power.
- **NVMe SSD (M.2/PCIe)**: cepat, pakai slot M.2. Perhatikan generasi PCIe & lane.
- **M.2 SATA**: bentuk M.2 tapi protokol SATA (kecepatan kelas SATA). Tidak semua slot mendukung.

## Konsep kunci
- **Form factor**: M.2 2280 paling umum (22mm lebar, 80mm panjang). Cek dukungan ukuran.
- **Interface/protokol**: SATA vs NVMe (PCIe). Cek slot motherboard.
- **PCIe generation**: Gen3/Gen4/Gen5. Backward compatible, tapi kecepatan mengikuti
  yang terendah; Gen5 butuh dukungan board & panas lebih tinggi.
- **Kapasitas**: sisakan ruang kosong (SSD perlu free space untuk performa/endurance).
- **Endurance (TBW)**: total byte yang bisa ditulis. Penting untuk workload tulis berat.
- **DRAM cache/HMB**: SSD NVMe dengan DRAM umumnya lebih konsisten; HMB bisa cukup untuk umum.
- **Heatsink**: NVMe Gen4/Gen5 bisa panas/throttle; heatsink mobo atau bawaan berguna.

## Pemetaan kebutuhan
- Office/pendidikan: 500GB–1TB NVMe/SATA SSD.
- Programming: 1TB NVMe; tambah storage untuk VM/container.
- Gaming: 1TB minimum, 2TB nyaman (game modern besar).
- Editing/3D: NVMe cepat untuk project/scratch + HDD/SSD besar untuk arsip.
- Home lab: SSD untuk OS/VM; HDD untuk data bila perlu, perhatikan reliabilitas.

## Pitfall
- Membeli M.2 NVMe tapi slot hanya M.2 SATA.
- Slot M.2 berbagi lane dengan SATA (port SATA mati saat M.2 terpakai) — cek manual.
- Mengisi semua storage tanpa cek jumlah port M.2/SATA.
- Memakai SSD kecil penuh sampai performa turun.
- Menganggap Gen5 selalu perlu (untuk umum Gen3/4 sudah sangat cukup).

## Data yang wajib diverifikasi
- Slot M.2 mendukung NVMe/SATA & PCIe gen berapa.
- Ukuran M.2 yang didukung (2280, dll.).
- Lane sharing M.2 <-> SATA/PCIe.
- Kebutuhan kapasitas & endurance (TBW) sesuai workload.
