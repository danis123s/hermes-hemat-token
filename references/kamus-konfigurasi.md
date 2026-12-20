# Kamus konfigurasi (kunci terkait token)

Semua edit config lewat `hermes config set/unset`. Tool `patch`/`write_file`
menolak `~/.hermes/config.yaml` dengan "Refusing to write to Hermes config
file" — itu by design, bukan bug izin. Backup dulu:

    cp ~/.hermes/config.yaml ~/.hermes/config.yaml.bak-$(date +%Y%m%d-%H%M%S)

Perubahan config hanya berlaku untuk sesi baru.

## agent:

- `max_turns` — pertahankan limit saat ini. Naikkan hanya kalau memblokir
  tugas valid; turunkan hanya untuk runaway terukur.
- `reasoning_effort` — pertahankan `medium`. `hermes config set
  agent.reasoning_effort` bisa warn "is not a recognized config key — saved
  anyway"; key-nya memang dibaca (ada di `agent:` pada
  `cli-config.yaml.example`). Verifikasi isi file, jangan berburu spelling
  lain.
- `turn_liveness.timeout_s` / `poll_s` — umur sesi/lease, bukan lever token.

## compression:

- `threshold` / `target_ratio` — pertahankan default kecuali ada tekanan
  konteks terukur.
- `proactive_prune_min_reclaim_tokens` — hysteresis; pertahankan agar
  prompt-cache provider tidak jebol per-turn.
- Prune deterministik atas tool output basi lebih aman daripada summarisasi
  lebih agresif tanpa cek kualitas tugas.

## delegation:

Audit: `hermes config get delegation`. Default yang penting:

- `max_concurrent_children 10`, `max_spawn_depth 1`, `max_iterations 250`
  per child, `model`/`provider` kosong → semua child jalan di model utama
  dengan rate penuh.
- Di plan metered, sebelum paralelisme nyata:

      hermes config set delegation.model <model-murah-payg-yang-sudah-ada-keynya>
      hermes config set delegation.max_iterations 50

- Pin model bersifat global per sesi: `delegate_task` backend default tidak
  punya parameter model per-tugas.
- Nested delegation opt-in: `max_spawn_depth` > 1 mengizinkan child
  grandchildren; `clarify`, `memory`, `send_message`, `cronjob_manage` tetap
  diblok di semua depth. `delegation.orchestrator_enabled: false` mematikan
  nesting global.
- Backend strategi (`delegation.backend: model_map` / `profile_routes`) tidak
  built-in — mereka dari plugin `advanced-delegation`. Cek
  `ls ~/.hermes/plugins` sebelum menjanjikan.
- Child tidak durable: mati di `/new`, `/stop`, penutupan sesi, atau restart
  proses. Kerja panjang → `cronjob_manage` atau
  `terminal(background=true, persist_on_release=true)`.
- Ringkasan child = self-report: verifikasi artifact-nya sebelum reported ke
  user sebagai ada.

## fallback_model:

- Arahkan ke provider termurah yang sudah punya key. Di plan metered inilah
  yang menjaga sesi hidup saat rolling quota window (5-jam/mingguan) return
  429 di tengah tugas.
- Verifikasi end-to-end: `hermes -z "say OK" -m <model-id> --provider <key>`;
  config parsing saja tidak membuktikan base_url maupun key_env.