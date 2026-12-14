# Workflow: Troubleshooting Hardware

Gunakan pendekatan bertahap: **amati gejala -> isolasi -> uji minimal -> simpulkan**.
Jangan langsung menyalahkan komponen rusak.

## Prinsip diagnosis
- Ubah satu variabel dalam satu waktu.
- Mulai dari penyebab paling umum/sederhana.
- Catat perubahan perilaku setelah tiap langkah.
- Jika ada tanda bahaya listrik (bau terbakar, percikan, PSU bunyi keras): hentikan, cabut listrik.

## Langkah umum (minimal POST)
1. Cek sumber listrik, kabel power, saklar PSU.
2. Cek monitor, kabel display, input source (colok ke GPU jika pakai GPU diskrit).
3. Baca indikator motherboard (debug LED/Q-LED/beep code) — rujuk manual.
4. Minimal boot: CPU, 1 stik RAM, CPU cooler, PSU, motherboard (tanpa GPU jika ada iGPU; tanpa storage).
5. Clear CMOS jika perlu (sesuai manual).
6. Uji komponen satu per satu (RAM slot/stik berbeda, GPU lain/ iGPU, PSU lain bila tersedia).

## Peta gejala

### PC tidak menyala sama sekali
- Cek stopkontak/kabel/saklar PSU.
- Cek tombol power front panel terpasang benar (Power SW).
- Tes PSU (paperclip test hanya oleh yang paham; tetap hati-hati) atau ganti PSU.
- Lepas short/stand-off salah.

### Menyala tapi tidak POST / no display
- Cek debug LED (CPU/DRAM/VGA/BOOT).
- Reseat RAM (1 stik, slot rekomendasi).
- Cek kabel power CPU 8-pin & 24-pin.
- Cek GPU terpasang penuh & kabel PCIe.
- Cek monitor ke port GPU yang benar.
- Clear CMOS.

### DRAM LED
- RAM tidak terdeteksi/inkompatibel/tidak duduk.
- Coba 1 stik, ganti slot, bersihkan kontak (hati-hati).
- Cek dukungan RAM/BIOS.

### CPU LED
- CPU tidak terpasang benar, pin bengkok (socket), atau BIOS belum dukung CPU.
- Cek kompatibilitas & update BIOS (flashback jika ada).

### VGA LED
- GPU tidak terdeteksi.
- Cek dudukan PCIe, kabel daya GPU, coba slot/output lain, tes iGPU.

### BOOT LED
- Sistem tidak menemukan boot device.
- Cek SSD/HDD terdeteksi di BIOS, boot order, kabel SATA, mode NVMe.

### Restart/random shutdown
- Overheat (cek suhu).
- PSU bermasalah/kurang daya.
- RAM tidak stabil (XMP/EXPO gagal).
- Short pada casing.

### Overheating
- Cek pemasangan cooler, thermal paste, plastik pelindung.
- Cek fan berputar & arah airflow.
- Cek debu/filter.
- Cek beban & suhu ambient.

### BSOD / tidak stabil
- Catat kode error.
- Uji RAM (Memory Diagnostic/MemTest), storage health, suhu, driver.
- Matikan OC/XMP sementara untuk isolasi.

### Storage tidak terdeteksi
- Cek kabel SATA/power atau dudukan M.2.
- Cek BIOS.
- Cek lane sharing M.2/SATA.
- Cek Disk Management (Windows) untuk drive baru belum diinisialisasi.

### Performa tidak sesuai
- Cek power plan, driver GPU, suhu throttling.
- Cek RAM berjalan single-channel atau belum XMP/EXPO.
- Cek monitor terpasang ke GPU (bukan motherboard).
- Cek background load/storage penuh.

## Output
Gunakan `templates/troubleshooting-report.md`. Selalu beri langkah aman berikutnya
dan kapan harus ke teknisi servis.
