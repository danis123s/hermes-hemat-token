# hermes-hemat-token

Paket hemat token untuk Hermes Agent: satu skill siap-pakai (audit, potong
toolset & delegation, blok SOUL, probe pengukuran) plus folder `references/`
berisi pengetahuan (model biaya, kamus konfigurasi). Tanpa rahasia (no
secrets), aman jadi repo publik.

## Cara ambil di laptop

### Opsi A — clone + import lokal (direkomendasikan, references ikut)

Import lokal = skill trusted (`Source: local`), termuat tanpa scan, dan
seluruh `references/` ikut bersama SKILL.md:

```
git clone https://github.com/danis123s/hermes-hemat-token
mkdir -p ~/.hermes/skills/devops/hemat-token
cp hermes-hemat-token/SKILL.md ~/.hermes/skills/devops/hemat-token/
cp -r hermes-hemat-token/references ~/.hermes/skills/devops/hemat-token/
```

Atau lewat agent Hermes di laptop, bilang saja:

> "Clone https://github.com/danis123s/hermes-hemat-token lalu import skill-nya
> secara lokal ke ~/.hermes/skills/devops/hemat-token (SKILL.md + references/)."

### Opsi B — install via URL (hanya SKILL.md, references tidak ikut)

```
hermes skills install --yes --category devops https://raw.githubusercontent.com/danis123s/hermes-hemat-token/main/SKILL.md
```

Preview tanpa install:

```
hermes skills inspect https://raw.githubusercontent.com/danis123s/hermes-hemat-token/main/SKILL.md
```

Catatan: jalur ini hanya menarik satu file. Kalau agent butuh pengetahuan
(`references/`), pakai opsi A — jangan biarkan ia menebak isi link yang 404.

## Isi

- `SKILL.md` — prosedur: audit (`hermes doctor`, `hermes status --full`,
  `hermes tools list`, `hermes config check`), probe biaya prompt (script
  Python self-contained, tanpa dependensi), urutan pemotongan (toolsets →
  delegation → SOUL → skill index), daftar yang jangan diubah, blok SOUL siap
  tempel, dan langkah verifikasi.
- `references/model-biaya.md` — komposisi prompt per request, lever berurutan
  dampaknya, dan kebenaran pengukuran (probe, chars/4, plafon 100%).
- `references/kamus-konfigurasi.md` — kunci config terkait token: `agent`,
  `compression`, `delegation`, `fallback_model`, mekanisme `hermes config set`,
  dan jebakan warning "not a recognized config key".

## Setelah dipakai

Laporkan angka sebelum/sesudah dari probe — jangan klaim hemat tanpa
pengukuran. Plafon fisik hemat = 100%.