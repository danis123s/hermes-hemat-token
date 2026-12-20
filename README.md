# hermes-hemat-token

Paket hemat token untuk Hermes Agent. Satu skill siap-pakai: audit, potong
toolset & delegation, blok SOUL, probe pengukuran, dan daftar jebakan.
Tanpa rahasia (no secrets), aman jadi repo publik.

## Cara ambil di laptop

### Opsi A — install sebagai skill (direkomendasikan)

Di laptop, jalankan (Hermes atau kamu manual):

```
hermes skills install https://raw.githubusercontent.com/danis123s/hermes-hemat-token/main/SKILL.md
```

Atau lewat agent-nya, cukup bilang: "install skill dari
https://raw.githubusercontent.com/danis123s/hermes-hemat-token/main/SKILL.md".

Preview dulu tanpa install (opsional):

```
hermes skills inspect https://raw.githubusercontent.com/danis123s/hermes-hemat-token/main/SKILL.md
```

### Opsi B — identifier owner/repo

```
hermes skills install danis123s/hermes-hemat-token
```

(Jika format ini menolak SKILL.md di root repo, pakai opsi A.)

### Opsi C — manual

```
git clone https://github.com/danis123s/hermes-hemat-token
mkdir -p ~/.hermes/skills/devops/hemat-token
cp hermes-hemat-token/SKILL.md ~/.hermes/skills/devops/hemat-token/SKILL.md
```

## Isi

- `SKILL.md` — prosedur lengkap: audit (`hermes doctor`, `hermes tools list`),
  probe biaya prompt (script Python self-contained), urutan pemotongan
  (toolsets → delegation → SOUL → skill index), daftar yang jangan diubah,
  blok SOUL siap tempel, dan langkah verifikasi.

## Setelah dipakai

Laporkan angka sebelum/sesudah dari probe — jangan klaim hemat tanpa
pengukuran. Plafon fisik hemat = 100%.