# Lingkar.AI Skills

Skill Claude untuk UMKM Indonesia. Branding, marketing, dan automation yang praktis, murah, dan Indonesia-first. Dibikin buat pemilik UMKM yang mau adopt AI tanpa hire tim besar.

## Plugin yang tersedia

### `lingkar-brand`
Branding ringkas untuk UMKM. Skill di dalamnya:

- **brand-discovery-umkm** — Riset brand awal versi ringkas. Cari tau jualan buat siapa, pelanggan butuh apa, lawan siapa, dan toko bisa beda di mana. Pakai data yang UMKM udah punya (review marketplace, chat, komen live, kompetitor), tanpa wawancara formal atau tools mahal. Output 1 halaman, target 1-2 jam.

## Cara install

### Claude Code (CLI)

```
/plugin marketplace add lingkar-ai/lingkar-skills
/plugin install lingkar-brand@lingkar-skills
```

### Claude Cowork (Claude Desktop app)

1. Buka tab **Cowork** → **Customize** (sidebar)
2. Tab **Plugins** → bagian **Personal plugins** → klik **"+"** → **Add marketplace**
3. Masukin `lingkar-ai/lingkar-skills`, lalu Sync
4. Install plugin `lingkar-brand`

## Struktur repo

```
lingkar-skills/
├── .claude-plugin/
│   └── marketplace.json
└── plugins/
    └── lingkar-brand/
        ├── .claude-plugin/
        │   └── plugin.json
        └── skills/
            └── brand-discovery-umkm/
                ├── SKILL.md
                └── references/
```

## Lisensi

MIT. Bebas dipakai dan dimodifikasi.

Dibuat oleh [Lingkar.AI](https://lingkar.ai) — solusi bisnis berbasis AI untuk UMKM Indonesia.
