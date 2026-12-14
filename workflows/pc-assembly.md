# Workflow: PC Assembly Guide

Gunakan saat pengguna minta panduan merakit PC. Sesuaikan dengan form factor dan komponen.

## Keselamatan (wajib disampaikan)
- Matikan dan **cabut kabel listrik** PSU sebelum menyentuh komponen.
- Kerja di meja bersih, non-konduktif; hindari karpet statis.
- Kurangi ESD: sentuh bagian logam casing yang ter-ground (PSU terpasang tapi OFF & colok dicabut) atau pakai wrist strap.
- Jangan memaksa konektor. Jika tidak masuk, cek orientasi.
- Pegang komponen di tepi PCB; hindari menyentuh pin/kontak.
- Hati-hati sisi tajam casing.

## Langkah perakitan

### 1. Persiapan alat & area
- Obeng Phillips #2, kabel ties, senter, wadah sekrup.
- Manual motherboard & case.
- Siapkan semua komponen dan cek kelengkapan.

### 2. Pemeriksaan komponen
- Cek fisik: tidak ada pin bengkok, retak, atau konektor rusak.
- Pastikan kotak/aksesori (I/O shield, sekrup, bracket) ada.

### 3. Persiapan motherboard (di luar casing lebih mudah)
- Pasang I/O shield jika bukan pre-attached.
- Buka lever socket CPU.

### 4. Pasang CPU
- Cocokkan tanda segitiga/indikator.
- Letakkan CPU tanpa menekan; jangan menyentuh pin/pad.
- Kunci lever. (Jangan paksa.)

### 5. Pasang RAM
- Buka klip slot.
- Cocokkan notch (DDR4/DDR5 berbeda).
- Tekan rata sampai klip mengunci.
- Gunakan slot yang direkomendasikan manual (umum: A2-B2 untuk 2 stik).

### 6. Pasang SSD M.2
- Masukkan M.2 miring ke slot, kencangkan sekrup/standoff.
- Pasang heatsink M.2 jika ada.

### 7. Pasang CPU cooler
- Jika perlu, pasang backplate/bracket sesuai socket.
- Oles thermal paste sebutir kecil/garis tipis (jika belum pre-applied) — jangan berlebihan.
- Pasang cooler, kencangkan pola X bertahap dan merata.
- Sambungkan kabel fan/pump ke header yang benar (CPU_FAN / AIO_PUMP sesuai manual).

### 8. Pasang motherboard ke casing
- Pasang standoff sesuai form factor.
- Letakkan motherboard, kencangkan sekrup secukupnya (jangan over-tighten).

### 9. Pasang PSU
- Posisikan fan sesuai desain case (umumnya ke bawah jika ada ventilasi).
- Kencangkan sekrup PSU.

### 10. Pasang GPU
- Buka slot bracket belakang.
- Pasang ke slot PCIe x16 teratas (umumnya).
- Kencangkan bracket, pasang kabel daya GPU.

### 11. Kabel daya
- 24-pin ATX ke motherboard.
- EPS 8-pin (4+4) CPU ke dekat socket (atas motherboard).
- PCIe 8-pin / 12V-2x6 ke GPU.
- SATA power ke SSD/HDD/fan hub bila perlu.
- Untuk 12V-2x6: pastikan lurus, duduk penuh, klik; hindari tekukan tajam dekat konektor.

### 12. Kabel front panel & data
- Power SW, Reset SW, HDD LED, Power LED (ikuti diagram manual).
- USB 2.0/3.x, USB-C, HD Audio.
- Kabel SATA data jika pakai SATA drive.
- Hubungkan case fan ke header/fan hub.

### 13. Pemeriksaan ulang
- Semua kabel daya terkunci.
- Fan tidak terhalang kabel.
- RAM/cooler terpasang mantap.
- Tidak ada sekrup longgar di motherboard.

### 14. First boot
- Sambung monitor ke output yang benar (GPU diskrit jika ada).
- Nyalakan PSU, tekan power.
- Masuk BIOS/UEFI.

### 15. Pengaturan BIOS
- Cek CPU/RAM/storage terdeteksi.
- Aktifkan XMP/EXPO jika diinginkan dan didukung.
- Set boot order ke installer OS.
- Cek suhu idle.

### 16. Instal OS & driver
- Install OS.
- Install chipset, GPU, LAN/Wi-Fi, audio driver dari sumber resmi.

### 17. Pengujian
- Cek suhu idle/load (monitoring).
- Stress test ringan (sesuai kenyamanan user) dan perhatikan suhu/noise.
- Cek storage terdeteksi penuh kapasitasnya.

## Jika gagal boot
Rujuk ke `workflows/troubleshooting.md`.
