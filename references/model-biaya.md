# Model biaya token Hermes

Pengetahuan dasar: dari mana biaya token per request datang dan urutan
lever yang paling berdampak. Semua angka default di bawah adalah default
Hermes — verifikasi dengan probe di mesin targets sebelum menyimpulkan.

## Komposisi tiap request

Setiap request ke model membawa: instruksi sistem + schema semua tool yang
enabled + memory + indeks skill (deskripsi saja) + riwayat percakapan.

- Schema tool adalah penyumbang terbesar — probe `prompt_cost.py` mencetak
  jumlah karakter per tool, terbanyak dulu. Prose/instruksi sistem bagian
  kecil.
- Deskripsi skill ikut termuat tiap turn; body skill hanya termuat saat
  dipilih relevan. Maka: pendekkan deskripsi yang kepanjangan, jangan
  bulk-edit body.
- SOUL.md termuat tiap request: pendek, tanpa guidance duplikat.

## Lever berurutan dampaknya

1. **Toolsets** — disable tool yang tidak dipakai = schema lebih kecil.
   `kanban` toolset terberat (± sepertiga byte schema tool); disable hanya
   di platform interaktif — worker yang di-spawn dispatcher butuh kanban
   untuk menutup tugasnya sendiri. Rollback: `hermes tools enable <nama>`.
2. **Delegation** — tiap child agent mengirim ulang context-nya sendiri yang
   terus membesar, di model utama dengan rate penuh. Worst case:
   `max_concurrent_children 10` × `max_iterations 250` per child.
3. **Skill index** — ukur total deskripsi; hanya pangkas yang kepanjangan.
4. **SOUL.md** — append/atasi aturan pendek; jangan rewrite dari nol.
5. **Compression** — menulis ulang history dan merusak prefix prompt-cache
   provider; pertahankan hysteresis `proactive_prune_min_reclaim_tokens`
   agar cache break bersifat episodik, bukan per-turn.

## Kebenaran pengukuran

- Probe membaca baris terakhir `state.db` tabel `system_prompts` — itu
  overhead per-request yang nyata, bukan estimasi dari docs.
- `chars/4` hanya estimasi kasar; valid untuk perbandingan sebelum/sesudah,
  bukan untuk tagihan.
- Jika belum ada baris: jalankan `hermes -z "say OK"` sekali.
- 100% adalah plafon fisik hemat. Estimasi tidak boleh disajikan sebagai
  pengukuran; target mustahil ("hemat 120%") harus said plainly.