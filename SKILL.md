---
name: hemat-token
description: "Use when Hermes token cost is high. Audit, trim, verify."
platforms: [linux, macos, windows, android]
metadata:
  hermes:
    tags: [hermes, tokens, hemat, config, optimization, cost]
---

# Hermes Hemat Token

Turunkan biaya token per request tanpa memotong kapabilitas.
Urutan wajib: ukur dulu → ubah satu hal → ukur lagi. Jangan terapkan preset buta.

Fakta kunci: penyumbang biaya terbesar adalah schema tool yang ikut terkirim
tiap request, bukan prose prompt. Jadi toolset adalah lever utama.

## 1. Audit (read-only, jangan ubah apa pun dulu)

```
hermes doctor
hermes status --full
hermes tools list
hermes config check
```

Laporkan temuan per bucket: misconfig / dependency hilang / kredensial belum
di-set. `hermes doctor` diakhiri daftar issue bernomor + `hermes doctor --fix`
untuk yang bisa diperbaiki otomatis.

## 2. Ukur biaya prompt sebelum memotong

Cek probe bawaan dulu:

```
python3 ~/.hermes/skills/devops/hermes-config-tuning/scripts/prompt_cost.py ~/.hermes
```

Jika path itu tidak ada, tulis probe di bawah ke file lalu jalankan
(`python3` standar saja, tanpa dependensi eksternal):

```bash
cat > "${TMPDIR:-/tmp}/prompt_cost.py" <<'EOF'
import json, os, sqlite3, sys
home = sys.argv[1] if len(sys.argv) > 1 else os.path.expanduser("~/.hermes")
db = os.path.join(home, "state.db")
if not os.path.exists(db):
    sys.exit(f"no state.db at {db}")
conn = sqlite3.connect(f"file:{db}?mode=ro", uri=True)
row = conn.execute("select prompt from system_prompts order by rowid desc limit 1").fetchone()
if not row or not row[0]:
    sys.exit("no system_prompts rows yet — run: hermes -z 'say OK'")
prompt = row[0]
try:
    obj, end = json.JSONDecoder().raw_decode(prompt)
except ValueError:
    print(f"plain prompt: chars={len(prompt)} approx_tokens={len(prompt) // 4}")
    sys.exit(0)
tools = obj.get("tools", []) if isinstance(obj, dict) else []
print(f"tools={len(tools)}  prompt_chars={end}  approx_tokens={end // 4}")
sized = sorted(((len(json.dumps(t)), t.get("function", {}).get("name", "?")) for t in tools), reverse=True)
total = sum(s for s, _ in sized)
for size, name in sized:
    print(f"{size:6d}  {name}")
print(f"{total:6d}  TOTAL tool-schema chars (~{total // 4} tokens)")
EOF
python3 "${TMPDIR:-/tmp}/prompt_cost.py" ~/.hermes
```

Jika belum ada baris di state.db, jalankan `hermes -z "say OK"` sekali dulu.
Catat angka sebelum/sesudah (chars, jumlah tool, perkiraan token) dan laporkan
sebagai hasil terukur.

## 3. Urutan pemotongan

1. **Toolsets** — lever terbesar. Matikan hanya tool yang user konfirmasi tidak
   dipakai; ukur delta-nya. `kanban` toolset terberat (± sepertiga byte schema
   tool) — kandidat utama di platform interaktif.

   ```
   hermes tools disable kanban video_gen image_gen tts stt x_search
   ```

   (sesuaikan daftar dengan yang benar-benar tidak dipakai). Rollback satu
   perintah: `hermes tools enable kanban ...`. Sebut ini saat mematikan sesuatu
   yang mungkin nanti dibutuhkan.
2. **Delegation** — pengali biaya: tiap child jalan di model utama rate penuh,
   default `max_iterations` 250 per child. Pin ke model murah + batasi:

   ```
   hermes config set delegation.model <model-murah-yang-sudah-ada-keynya>
   hermes config set delegation.max_iterations 50
   ```

   Audit: `hermes config get delegation`.
3. **SOUL.md** — tempel blok di bawah, hapus guidance yang duplikat, jangan
   tulis ulang file dari nol.
4. **Skill index** — deskripsi skill ter-load tiap turn; pendekkan hanya yang
   terlalu panjang, pertahankan trigger & scope-nya. Jangan bulk-edit body.

## 4. Yang JANGAN diubah (jebakan, bukan hemat)

- `agent.reasoning_effort` → pertahankan `medium`. Menurunkannya tidak selalu
  hemat dan bisa menurunkan kualitas.
- `compression.threshold` / `target_ratio` → default, kecuali ada tekanan
  konteks terukur.
- `agent.max_turns` → pertahankan kecuali memblokir tugas valid atau ada
  runaway terukur.

## 5. Blok SOUL (tempel ke ~/.hermes/SOUL.md)

```
Mode hemat token, aktif setiap sesi:
- Jawab terse; jawaban dulu, tanpa fluff atau narration tool.
- Batch panggilan tool independen dalam satu respons.
- Jangan baca/search file atau URL yang sama dua kali.
- Panggil tool hanya jika memperbaiki hasil; jangan deskripsikan rencana tanpa eksekusi.
- Potong output perintah besar tanpa melewatkan verifikasi.
- Delegate hanya untuk pekerjaan paralel yang sepadan; verifikasi artifact child.
```

## 6. Verifikasi

- Jalankan ulang probe; laporkan delta terukur (chars/tokens/jumlah tool).
- `hermes -z "say OK"` — request asli masih jalan.
- Toolset yang di-disable lalu di-enable ulang: buktikan dengan panggilan nyata.
- Perubahan config hanya berlaku untuk sesi baru.
- Jika user minta target mustahil (mis. "hemat 120%"), katakan terus terang
  bahwa 100% adalah plafon fisik — jangan bulatkan ke angka user.

## Referensi (pengetahuan)

Baca file terkait sebelum mengubah sesuatu di luar prosedur di atas:

- `references/model-biaya.md` — dari mana biaya token per request datang:
  komposisi prompt, lever berurutan dampaknya, dan kebenaran pengukuran.
- `references/kamus-konfigurasi.md` — kunci config terkait token: `agent`,
  `compression`, `delegation`, `fallback_model`, plus mekanisme
  `hermes config set` dan backup.

Kedua file berada sefolder dengan SKILL.md ini di repo
`github.com/danis123s/hermes-hemat-token`. Jika kamu meng-install hanya
SKILL.md via URL, ambil references lewat git clone (lihat README
repo) — jangan menebak isinya.

## Pitfalls

- `hermes config set agent.reasoning_effort` bisa warns "not a recognized
  config key — saved anyway"; key-nya tetap terbaca. Verifikasi isi file, bukan
  warning-nya.
- Compression menulis ulang history dan merusak prefix prompt-cache provider;
  pertahankan hysteresis prune agar cache break bersifat episodik.
- `--summary` adalah flag parent: `hermes tools --summary`, bukan
  `hermes tools list --summary`.