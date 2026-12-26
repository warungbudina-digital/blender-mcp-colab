# Blender MCP di Google Colab

Menjalankan **Blender headless** + **MCP server resmi Blender Foundation**
([blender.org/lab/mcp-server](https://www.blender.org/lab/mcp-server/), sumber:
[projects.blender.org/lab/blender_mcp](https://projects.blender.org/lab/blender_mcp))
di Google Colab (gratis, GPU opsional), lalu mengeksposnya lewat tunnel
WireGuard sebagai endpoint **MCP Streamable HTTP** yang bisa dipakai subagent/AI
mana pun di jaringan privat Anda.

## Jalankan

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://githubtocolab.com/warungbudina-digital/blender-mcp-colab/blob/main/blender_mcp_colab.ipynb)

Atau buka langsung: `https://githubtocolab.com/warungbudina-digital/blender-mcp-colab/blob/main/blender_mcp_colab.ipynb`

## Sebelum menjalankan

Notebook ini **tidak berisi detail jaringan apa pun** (bukan WG key/IP/endpoint
siapa pun) — semua dibaca dari **Colab Secrets** milik Anda sendiri saat
runtime, supaya repo ini aman tetap publik. Karena Colab Secrets tier gratis
membatasi jumlah slot (sering cuma 2), ke-4 nilai digabung jadi **satu
secret**, isi JSON satu baris:

| Secret | Isi |
|---|---|
| `WG_CONFIG` | `{"private_key": "...", "client_ip": "...", "server_pubkey": "...", "server_endpoint": "ip:port"}` |

Peer WireGuard itu sendiri harus didaftarkan dulu di sisi server/hub Anda
(di luar repo ini) sebelum `WG_CONFIG` bisa diisi — skrip setup di sisi
server mencetak JSON ini siap salin-tempel.

## Arsitektur

```
Subagent Anda  --MCP/HTTP-->  blmcp (Colab, port 8000)  --TCP localhost-->  Blender add-on (Colab, --background, port 9876)
                                    ^
                                    | tunnel WireGuard (wireproxy, userspace — Colab tak punya TUN/CAP_NET_ADMIN)
                                    |
                              Server/hub Anda
```

- Blender jalan **headless** (`--background`), tanpa GUI/Docker — cukup biner
  Blender resmi + add-on MCP, tanpa image Docker apa pun (Colab tak punya
  Docker daemon).
- `blmcp` (paket `blender-mcp` resmi) dijalankan dengan `--transport http`,
  bukan `stdio` — sehingga satu proses ini bisa dipanggil banyak subagent
  sekaligus lewat jaringan, bukan harus di-spawn per-mesin klien.
- Versi Blender (**5.3.1**) dan commit `blender_mcp` (**`dbbf836`**) di-pin
  persis, sudah diverifikasi lulus 38/41 test integrasi resmi proyek
  `blender_mcp` secara headless (3 sisanya gagal karena `weston`/Wayland
  hilang — itu hanya relevan untuk mode *foreground*, bukan mode
  `--background` yang dipakai di sini).

## ⚠️ Keamanan

Dari dokumentasi resmi blender.org: *"The MCP server will execute LLM
generated code in Blender without any guards in place to protect your data
from removal or being sent to a remote location."* Endpoint HTTP ini **hanya**
boleh diekspos lewat tunnel ke jaringan privat tepercaya — jangan pernah
dipetakan ke internet publik tanpa lapisan otentikasi tambahan.

## ⚠️ Google Colab — bukan backend permanen

Pola "server API 24/7 ditunnel keluar" ada di area abu-abu ToS Colab tier
gratis. Pakai notebook ini sesi-demi-sesi (on-demand): jalankan saat
dibutuhkan, lalu **Runtime → "Putuskan koneksi dan hapus runtime"** setelah
selesai — jangan dibiarkan jalan permanen.

## Lisensi

Konten repo ini (notebook, README) — MIT. `blender_mcp` (Blender Foundation,
di-clone saat runtime oleh notebook, tidak divendor di sini) — GPL-3.0-or-later.
