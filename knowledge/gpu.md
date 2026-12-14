# GPU / VGA

## Peran
GPU menangani rendering grafis, game, akselerasi compute (AI/render/encode). Untuk
game dan beban grafis/AI, GPU sering komponen paling berpengaruh.

## Konsep kunci
- **Vendor**: NVIDIA GeForce, AMD Radeon, Intel Arc. Pilih berdasarkan kebutuhan,
  driver, fitur, harga, dan ketersediaan.
- **VRAM**: kapasitas memori GPU. Penting untuk resolusi tinggi, tekstur berat,
  3D, dan model AI. Kekurangan VRAM menyebabkan stutter/penurunan kualitas.
- **Arsitektur & fitur**: RT core/ray tracing, upscaling (DLSS/FSR/XeSS), encoder
  (NVENC/AMF/Quick Sync), compute (CUDA/ROCm/OpenCL/DirectML).
- **Performa**: lihat benchmark game/aplikasi target pada resolusi/setting relevan.
  Jangan bandingkan hanya dari nama seri.
- **Daya**: TGP/TBW/board power nyata. Cek rekomendasi PSU vendor GPU dan review
  transient spike (terutama GPU kelas atas).
- **Konektor daya**: 6-pin, 8-pin, 12V-2x6 (ATX 3.x). Jangan pakai adaptor sembrono;
  pastikan konektor duduk penuh.
- **Dimensi fisik**: panjang, tinggi (slot thickness), lebar. Cek clearance casing.
- **Output display**: HDMI/DP versi; sesuaikan dengan monitor.
- **PCIe interface**: GPU modern pakai PCIe x16. Bandwidth PCIe gen biasanya bukan
  bottleneck utama, tapi cek untuk kasus khusus (mis. x8 lane).

## Pemetaan kebutuhan umum
- Office/pendidikan: iGPU cukup.
- Programming umum: iGPU cukup; GPU diskrit bila butuh CUDA/AI/game.
- Gaming 1080p entry: GPU kelas entry.
- Gaming 1080p/1440p mid: GPU mid-range.
- Gaming 1440p/4K high: GPU high-end + PSU/case mumpuni.
- Editing: GPU dengan encoder/akselerasi yang didukung software (mis. NVENC populer).
- 3D/CAD: sesuaikan engine; VRAM penting.
- AI/ML: VRAM & ekosistem (CUDA/ROCm) sangat penting; cek dukungan framework.

## Pitfall
- GPU terlalu kuat dipasangkan CPU lemah untuk target 1080p high-FPS (bottleneck).
- Lupa cek panjang GPU vs casing.
- Lupa cek konektor daya PSU.
- Mengira VRAM besar selalu = cepat.
- Mengabaikan kebutuhan VRAM untuk AI.

## Data yang wajib diverifikasi
- Board power/TGP & rekomendasi PSU vendor.
- Konektor daya (jumlah 8-pin / 12V-2x6).
- Dimensi (L x H x T slot).
- VRAM & tipe.
- Dukungan fitur/software yang dibutuhkan pengguna.
