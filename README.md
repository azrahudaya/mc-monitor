# mc-monitor

Dashboard status sederhana untuk:

- server Minecraft `jiwalaknat.azrahudaya.me`
- API backend (Heroku)
- website `fundraise.id`

Data diambil dari endpoint publik `GET /api/v1/monitor/public` pada API FundRaise.
Halaman ini statis dan diperbarui otomatis tiap 60 detik.

## Konfigurasi

Salin `config.example.js` menjadi `config.js`, lalu isi `window.MC_API_KEY` dengan key API yang baru. `config.js` tidak di-commit.
