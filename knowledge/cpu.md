# CPU (Processor)

## Peran
CPU adalah otak pemrosesan umum. Pemilihan CPU menentukan platform (socket/chipset),
performa single/multi-core, konsumsi daya, dan jalur upgrade.

## Konsep kunci
- **Vendor/platform**: Intel (Core Ultra/Core i) dan AMD (Ryzen). Jangan fanatik merek.
- **Socket**: harus cocok fisik/logis dengan motherboard.
  - Contoh (verifikasi selalu ke sumber resmi, bisa berubah per generasi):
    - Intel LGA1700 (Gen 12/13/14), LGA1851 (Core Ultra 200S/Arrow Lake desktop) — *cek dukungan resmi*.
    - AMD AM4 (Ryzen 1000–5000), AM5 (Ryzen 7000/8000G/9000) — AM5 punya jalur upgrade lebih panjang (per kebijakan AMD saat ini, tetap verifikasi).
- **Core/Thread**: core = unit fisik; thread = jalur kerja logis (SMT/Hyper-Threading).
  Gaming banyak game masih sensitif single-core + 6–8 core kuat; rendering/compile/VM butuh multi-core.
- **Clock**: base/boost (GHz). Boost tergantung daya/suhu/motherboard.
- **Cache**: L3 besar membantu game/latency tertentu (mis. AMD 3D V-Cache) — bukan satu-satunya penentu.
- **TDP/Power**: TDP bukan konsumsi nyata puncak. Lihat PPT/PL1/PL2 (Intel) atau PPT/TDC/EDC (AMD) dan review daya.
- **iGPU**: berguna untuk display tanpa GPU diskrit, quicksync/encode tertentu, troubleshooting. CPU dengan sufiks "F" (Intel) umumnya tanpa iGPU; banyak Ryzen non-G desktop tanpa iGPU (kecuali APU/G/seri tertentu) — verifikasi model.
- **NPU**: relevan untuk fitur AI on-device tertentu; cek dukungan software.
- **Memori yang didukung**: DDR4/DDR5, kecepatan resmi (JEDEC) vs OC (EXPO/XMP).
- **PCIe lanes**: versi/jumlah lane dari CPU memengaruhi GPU & NVMe.

## Cara memilih
1. Cocokkan dengan beban kerja (lihat SKILL.md peruntukan).
2. Tetapkan platform (socket) dengan pertimbangan upgrade path.
3. Pastikan motherboard + BIOS mendukung CPU.
4. Cek kebutuhan cooler (TDP/power draw nyata).
5. Bandingkan performa dari benchmark independen yang relevan (game/app yang sama).

## Contoh pemetaan kebutuhan (umum, bukan harga)
- Office/pendidikan: CPU entry 4–6 core modern atau APU.
- Programming: 6–8 core+; 8–16 core untuk build/VM berat.
- Gaming: prioritaskan performa gaming; 6 core minimum modern, 8 core sweet spot.
- Editing/3D: core banyak + performa single-core baik.
- AI lokal: CPU penting, tapi VRAM GPU sering jadi bottleneck utama.

## Pitfall
- Membeli CPU tanpa cek dukungan BIOS motherboard.
- Mengira TDP = konsumsi daya nyata.
- Memasang CPU kuat di motherboard VRM lemah (throttling).
- Mengharapkan iGPU pada model tanpa iGPU.
- Membandingkan generasi berbeda hanya dari GHz.

## Data yang wajib diverifikasi
- Socket & chipset kompatibel.
- Dukungan BIOS (versi minimum).
- Tipe memori yang didukung (DDR4/DDR5, bukan keduanya kecuali board spesifik).
- TDP/PPT & rekomendasi cooler.
- PCIe version/lanes.
