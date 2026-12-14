# PSU (Power Supply Unit)

## Peran
PSU mengubah daya AC ke DC untuk komponen. Kualitas PSU memengaruhi stabilitas, umur
komponen, dan keamanan.

## Konsep kunci
- **Wattage**: kapasitas daya. Harus cukup untuk beban puncak + headroom.
- **Kualitas > watt semata**: PSU murah rating tinggi bisa berbahaya/tidak stabil.
- **80 PLUS / Cybenetics**: sertifikasi efisiensi (Bronze/Silver/Gold/Platinum/Titanium).
  Efisiensi bukan jaminan kualitas, tapi indikator awal; cek review teardwon.
- **Rail 12V**: komponen utama (CPU/GPU) memakai 12V. Pastikan kapasitas 12V memadai.
- **Proteksi**: OVP, UVP, OCP, OPP, SCP, OTP. Wajib ada pada PSU layak.
- **Form factor**: ATX (umum), SFX/SFX-L (casing kecil). Cek dukungan casing.
- **Modularity**: non-modular, semi, full modular (manajemen kabel).
- **ATX standard**: ATX 2.x vs ATX 3.0/3.1. ATX 3.x dirancang menangani transient spike GPU
  modern lebih baik dan dapat menyertakan kabel 12V-2x6.
- **Konektor**:
  - 24-pin motherboard.
  - EPS/CPU 4+4 pin (8-pin), kadang 2x8-pin untuk board high-end.
  - PCIe 6+2 pin (8-pin) untuk GPU.
  - 12V-2x6 (pengganti 12VHPWR) untuk GPU modern tertentu. Pastikan konektor asli/berkualitas dan terpasang penuh.
  - SATA power, Molex.

## Cara menghitung kebutuhan daya (praktis)

1. Ambil estimasi **daya puncak** CPU (bukan base TDP) dari review/spek (PL2/PPT).
2. Ambil estimasi **daya puncak** GPU (board power/TGP) dan pertimbangkan **transient spike**
   (bisa jauh di atas rata-rata sesaat, terutama GPU high-end).
3. Tambahkan komponen lain: motherboard 30–80W, RAM 3–10W per modul, SSD 2–10W,
   HDD 5–15W, fan/pump 2–10W per unit, peripheral internal.
4. Tambahkan **headroom** 30–50% (agar PSU bekerja di zona efisien & aman untuk spike/aging).

Rumus kasar:
`Rekomendasi PSU = (CPU peak + GPU peak + komponen lain) x 1.3 s/d 1.5`

Kemudian bulatkan ke ukuran PSU yang tersedia dan pastikan tier/kualitas bagus.

## Contoh pedoman kasar (tetap verifikasi)
- iGPU/office: 400–550W berkualitas.
- GPU entry-mid (kelas ~150-200W): 550–650W.
- GPU mid-high (kelas ~250-300W): 750–850W.
- GPU high-end (kelas 350W+ / spike besar): 850–1000W+ sesuai rekomendasi vendor.

**Jangan jadikan tabel ini pengganti perhitungan & cek vendor GPU.**

## Pitfall
- PSU murah watt besar ("PSU bomba").
- Kabel modular campur antar merek/model (pinout bisa berbeda, berbahaya).
- Konektor 12V-2x6 tidak terpasang penuh (risiko panas).
- Daisy-chain PCIe pada GPU yang butuh banyak daya (lebih aman kabel terpisah bila tersedia).
- PSU kurang headroom untuk transient spike.
- Mengabaikan konektor CPU EPS yang dibutuhkan board.

## Data yang wajib diverifikasi
- Rekomendasi PSU dari vendor GPU.
- Konektor yang tersedia vs dibutuhkan (EPS, PCIe, 12V-2x6).
- Sertifikasi/proteksi & reputasi model (review independen).
- Ukuran PSU vs casing.
