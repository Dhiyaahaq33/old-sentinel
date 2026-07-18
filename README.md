# old-sentinel — APEX Trading Bot

> **Status: versi lama / arsip.** Repo ini berisi snapshot lama dari "APEX Trading Bot", sebuah bot analisis & simulasi trading futures Binance. Dua folder di repo ini (`sentinel new 2404/` dan `latest/`) adalah dua revisi berbeda dari file single-file yang sama (`main.py`), bukan proyek terpisah. Gunakan sebagai referensi/arsip, bukan sebagai starting point aktif kecuali sudah direview ulang.

## Deskripsi

APEX Trading Bot adalah aplikasi Python single-file yang menggabungkan:

- Pengambilan data pasar (REST + WebSocket) dari **Binance Futures (USDT-M)**
- Mesin analisis teknikal multi-timeframe untuk menghasilkan sinyal LONG/SHORT
- Simulasi akun trading **virtual/paper trading** (tidak mengeksekusi order sungguhan ke exchange)
- Dashboard web (Flask + `index.html`) untuk memonitor market dan posisi
- Notifikasi & kontrol via bot Telegram

Ada dua revisi kode di repo ini:

| Folder | Watchlist | Catatan |
|---|---|---|
| `sentinel new 2404/main.py` | Watchlist tetap (15 koin: BTC, ETH, BNB, SOL, XRP, dst) | Versi lebih sederhana |
| `latest/main - Copy.py` | Watchlist dinamis (semua pair USDT perpetual di Binance, difilter volume minimum) | Startup non-blocking, top-N opportunity di dashboard |

## Fitur Utama

- **Multi-timeframe scanning**: 1m, 5m, 15m, 30m, 1h dengan bobot skor berbeda per timeframe
- **Indikator teknikal**: RSI, EMA (9/21/50), MACD, Bollinger Bands, ATR, Stochastic, VWAP, CVD (cumulative volume delta), Volume Profile (POC), volume spike, market pressure index
- **Order book & derivatives metrics**: bid/ask imbalance dari depth WebSocket, funding rate, open interest, long/short account ratio
- **Sistem skor & grading sinyal**: skor 0–100 per timeframe, agregasi skor tertimbang, grade A+/B/C, arah LONG/SHORT/NEUTRAL
- **Virtual trading account**: saldo awal simulasi, auto-open posisi saat sinyal grade A+/B muncul, TP1/TP2/TP3 & SL berbasis ATR, tracking PnL, win rate, equity — disimpan ke `virtual_account.json`
- **Dashboard web** (Flask, proteksi Basic Auth) dengan endpoint API: `/api/market`, `/api/prices`, `/api/account`, `/api/close/<id>`
- **Bot Telegram**: notifikasi posisi dibuka/ditutup, laporan tiap jam, command `/info`, `/cek <COIN>`, `/close <POSITION_ID>`
- Siap deploy ke **Railway** (ada `Procfile.txt`)

**Catatan penting**: bot ini **tidak** mengirim order nyata ke exchange — semua posisi adalah simulasi (paper trading) yang dihitung secara lokal dan disimpan di file JSON.

## Tech Stack

- Python 3
- [ccxt](https://github.com/ccxt/ccxt) — REST client Binance
- [websocket-client](https://pypi.org/project/websocket-client/) — real-time price/kline/orderbook stream
- pandas, numpy — perhitungan indikator
- Flask — web server & REST API dashboard
- pyTelegramBotAPI (`telebot`) — bot Telegram
- python-dotenv — load konfigurasi dari file `.env`

## Instalasi & Menjalankan

1. Clone repo dan masuk ke folder versi yang ingin dijalankan, misalnya:
   ```bash
   cd "sentinel new 2404"
   ```
2. Install dependency:
   ```bash
   pip install -r requirements.txt
   ```
3. Buat file `DATA.env` di folder yang sama berisi variabel environment (lihat bagian Konfigurasi di bawah).
4. Jalankan:
   ```bash
   python main.py
   ```
5. Dashboard bisa diakses di `http://localhost:5000/` (port bisa diubah lewat env var `PORT`), dengan login Basic Auth `admin` / password sesuai `WEB_PASSWORD`.

Untuk deploy ke Railway, `Procfile.txt` sudah menyediakan perintah start (`web: python main.py`) — ganti nama menjadi `Procfile` (tanpa ekstensi) sesuai kebutuhan platform.

## Konfigurasi Environment Variable

Buat file `DATA.env` (jangan pernah commit file ini — sudah ada di `.gitignore`) berisi:

```
TOKEN_HIGH=your_telegram_bot_token
CHAT_ID=your_telegram_chat_id
WEB_PASSWORD=your_dashboard_password
PORT=5000
```

- `TOKEN_HIGH` — token bot Telegram (opsional; jika kosong, fitur Telegram nonaktif)
- `CHAT_ID` — chat ID Telegram tujuan notifikasi
- `WEB_PASSWORD` — password login dashboard web (default fallback: `181268` jika tidak diisi — sebaiknya selalu diisi sendiri)
- `PORT` — port Flask (opsional, default `5000`)

## Struktur Repo

```
old-sentinel/
├── sentinel new 2404/
│   ├── main.py            # bot versi watchlist tetap
│   ├── index.html          # dashboard web
│   ├── requirements.txt
│   └── Procfile.txt
├── latest/
│   ├── main - Copy.py     # bot versi watchlist dinamis (semua pair USDT-M)
│   └── index - Copy.html
├── LICENSE                # MIT License
└── .gitignore
```

## Lisensi

MIT License — lihat file [LICENSE](LICENSE).
