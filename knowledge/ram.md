# RAM (Memory)

## Peran
RAM menyimpan data kerja aktif. Kurang RAM menyebabkan stutter/slowdown; RAM salah tipe
tidak akan muat/boot.

## Konsep kunci
- **Tipe/generasi**: DDR4 dan DDR5 (tidak saling kompatibel secara fisik).
- **Kapasitas**: total GB. Umum: 16GB minimum layak modern, 32GB sweet spot
  gaming/productivity, 64GB+ untuk editing berat/VM/3D/AI dataset tertentu.
- **Channel**: dual-channel (2 stik) meningkatkan bandwidth; hindari 1 stik bila bisa.
- **Kecepatan (MT/s)**: mis. DDR5-5600, DDR4-3200. Kecepatan efektif dibatasi CPU & motherboard.
- **Timing/latency**: CL (CAS Latency) dll. Latency nyata = (CL / frekuensi) * 2000 ns.
  Bandingkan dalam generasi yang sama.
- **Profil OC**: XMP (Intel) / EXPO (AMD). Profil OC bukan garansi; butuh dukungan CPU+mobo.
- **JEDEC vs rated speed**: RAM bisa default ke JEDEC (mis. 4800) sampai XMP/EXPO diaktifkan.
- **QVL (Qualified Vendor List)**: daftar modul yang diuji motherboard; penting untuk stabilitas tinggi.
- **Rank & IC**: memengaruhi kompatibilitas/OC; detail untuk kasus advanced.
- **Form factor**: DIMM (desktop), SO-DIMM (laptop/mini PC) — jangan tertukar.

## Rekomendasi umum per peruntukan
- Office/pendidikan: 16GB (2x8) DDR4/DDR5.
- Programming: 16–32GB; 32GB bila Docker/VM/IDE berat.
- Gaming: 16GB minimum, 32GB nyaman (terutama game modern/sim).
- Editing/3D: 32–64GB+ sesuai proyek.
- AI/ML lokal: 32GB minimum, sering 64GB+ (tergantung model/data).

## Cara memilih
1. Pastikan tipe sesuai motherboard (DDR4 atau DDR5).
2. Pilih kapasitas sesuai beban kerja.
3. Pilih 2 modul untuk dual-channel (kit 2x, bukan campur acak bila bisa).
4. Pilih kecepatan yang didukung platform dengan nilai wajar.
5. Cek QVL untuk build sensitif/kecepatan tinggi.

## Pitfall
- Mencampur kit RAM berbeda (bisa jalan tapi risiko stabilitas).
- Mengira RAM otomatis jalan di speed tertinggi (perlu aktifkan XMP/EXPO).
- Mengisi 4 slot dengan modul high-speed bisa lebih sulit stabil.
- Beli DDR5 tapi motherboard DDR4 (tidak muat).
- Mengandalkan kapasitas besar tapi single-channel.

## Data yang wajib diverifikasi
- Tipe RAM motherboard (DDR4/DDR5).
- Kapasitas maksimum per slot & total.
- Kecepatan yang didukung (OC profile).
- Jumlah slot tersedia.
