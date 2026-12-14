# skill-pc-builder

Skill agent untuk membantu **merancang, memeriksa kompatibilitas, merakit, meng-upgrade, dan mendiagnosis komputer desktop (PC rakitan)**.

## Isi skill

- `SKILL.md` — instruksi utama agent (identitas, aturan, workflow).
- `knowledge/` — pengetahuan teknis komponen (CPU, motherboard, RAM, GPU, storage, PSU, cooling, casing, kompatibilitas).
- `workflows/` — prosedur kerja (planning, compatibility check, assembly, upgrade, troubleshooting).
- `references/` — daftar sumber resmi & benchmark.
- `templates/` — template output (build, kompatibilitas, troubleshooting).

## Prinsip

- Akurasi teknis > popularitas.
- Jangan mengarang spek/harga/benchmark/kompatibilitas.
- Kompatibilitas wajib dicek; status: COMPATIBLE / WARNING / INCOMPATIBLE / UNVERIFIED.
- Pisahkan fakta, estimasi, dan asumsi.

## Contoh pemakaian

- "Rakitkan PC gaming 1440p budget 20 juta di Indonesia, target game AAA."
- "Cek kompatibilitas: Ryzen 7 7800X3D + B650M + DDR5-6000 + RTX 4070 Super + 750W PSU."
- "PC saya sering restart saat main game, bantu diagnosa bertahap."
- "Upgrade PC lama saya (i5-7400, GTX 1060) untuk editing ringan budget 5 juta, apa yang prioritas?"

## Lokasi instalasi (platform ini)

Skill ini dibuat di: `/home/daniarsyah/Work/skill-pc-builder`.

Agar terbaca sebagai skill oleh agent di environment ini, letakkan/tautkan folder skill ke lokasi skill yang dipakai (contoh yang terlihat di sistem ini: `~/.agents/skills/<nama-skill>` berisi `SKILL.md`, atau symlink ke folder ini). Contoh:

```bash
ln -s /home/daniarsyah/Work/skill-pc-builder ~/.agents/skills/skill-pc-builder
```

Catatan: symlink di atas **belum dibuat otomatis** oleh skill ini (tidak ada verifikasi pendaftaran). Lakukan setelah Anda meninjau isinya.

## Validasi cepat

```bash
find skill-pc-builder -type f | sort
```

Pastikan semua file ada dan `SKILL.md` memiliki frontmatter `name` + `description`.
