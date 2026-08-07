# Sentinel APEX: Radar Sinyal Otomatis untuk Pasar Futures Crypto
Nama Proyek Asli: APEX Trading Bot ("Sentinel")

## Apa Ini?

Ini adalah bot/dashboard untuk memantau pasar futures crypto (Binance USDT-M Futures) secara otomatis. Bot ini terus-menerus mengambil data harga dan indikator teknikal dari banyak koin, menghitung skor sinyal LONG/SHORT untuk tiap koin di beberapa timeframe (1m, 5m, 15m, 30m, 1h), lalu menampilkannya di sebuah dashboard web (proteksi password) dan mengirim notifikasi ke Telegram.

Selain jadi "radar sinyal", bot ini juga punya simulasi akun trading virtual (paper trading) — kalau skor sinyal cukup kuat (grade A+ atau B), bot otomatis "membuka posisi" virtual dengan take-profit/stop-loss berbasis ATR, lalu melacak untung-rugi-nya. Semua ini berjalan dalam satu file Python (`main.py`) yang menjalankan Flask (web server) + engine analisis + bot Telegram sekaligus, didesain untuk dideploy ke platform seperti Railway.

**PENTING — Status folder ini:** Folder "OLD SENTINEL" ini kemungkinan besar adalah **arsip/versi lama** yang sudah tidak dipakai aktif. Ada dua subfolder berbeda tanggal modifikasi (`sentinel new 2404` dan `latest`), tidak ada file README asli di manapun dalam folder ini, dan riwayat git hanya berisi satu "Initial commit" tunggal — tidak ada histori pengembangan lanjutan yang tercatat di git. Kalau proyek ini masih aktif dipakai, sebaiknya dicek ulang apakah versi ini sudah usang dibanding proyek bot lain milik user.

### Dua Versi di Dalam Folder Ini

| Folder | File utama | Ciri khas | Kesimpulan |
|---|---|---|---|
| `sentinel new 2404` | `main.py` (lengkap dengan `DATA.env`, `requirements.txt`, `Procfile.txt`) | Watchlist statis 15 koin populer (BTC, ETH, BNB, dll), scanner sekuensial, startup blocking (fetch OHLCV dulu baru Flask jalan) | Versi lebih awal/dasar, tapi paling lengkap untuk deploy (semua file pendukung ada) |
| `latest` | `main - Copy.py` (+ `index - Copy.html`), **tanpa** `DATA.env`/`requirements.txt`/`Procfile` | Watchlist dinamis (ambil SEMUA pair USDT futures dari Binance yang volumenya di atas 5 juta USDT), scan paralel pakai `ThreadPoolExecutor`, startup non-blocking (Flask langsung bind port duluan, cocok untuk health check Railway), ranking Top-N sinyal terkuat, endpoint `/api/status` untuk progress loading | Versi lebih baru dan lebih canggih secara kode (timestamp modifikasi 9 menit lebih baru), tapi **file pendukung deployment-nya hilang** — kalau mau dijalankan/dideploy, `DATA.env`, `requirements.txt`, dan `Procfile.txt` dari folder `sentinel new 2404` perlu disalin ke sini dulu |

Nama folder `latest` sesuai isinya: memang tampak sebagai iterasi paling baru dari kode analisisnya. Tapi karena kurang lengkap (tidak bisa langsung jalan tanpa file config), untuk keperluan referensi/arsip, folder `sentinel new 2404` adalah versi yang paling "siap pakai".

## Fitur Utama

- **Scanner multi-timeframe**: menganalisis tiap koin di 5 timeframe (1m/5m/15m/30m/1h) dengan bobot berbeda-beda, lalu menggabungkan jadi satu skor akhir (0–100) dan grade (A+/B/C).
- **Indikator teknikal lengkap**: RSI, EMA (9/21/50), MACD, Bollinger Bands, ATR, Volume Profile (POC), CVD (Cumulative Volume Delta), Stochastic, VWAP, volume spike, dan analisis order book (bid/ask imbalance).
- **Data real-time via WebSocket** ke Binance Futures (`fstream.binance.com`) untuk harga, kline, dan order book, dengan fallback REST API kalau WebSocket putus.
- **Funding rate, Open Interest, Long/Short ratio** — data tambahan futures yang ikut memengaruhi skor.
- **Dashboard web** (`index.html`) dengan proteksi Basic Auth (username `admin`, password dari `WEB_PASSWORD`).
- **Bot Telegram** dengan command:
  - `/info` — laporan status akun & posisi
  - `/cek <KOIN>` — cek detail sinyal koin tertentu, misal `/cek BTC`
  - `/close <ID_POSISI>` — tutup posisi virtual manual
  - `/top` (hanya versi `latest`) — 10 sinyal terkuat saat ini
  - `/symbols` (hanya versi `latest`) — jumlah koin yang sedang dipantau
- **Auto-notifikasi Telegram** tiap ada posisi baru dibuka/ditutup, plus laporan ringkas tiap 1 jam.
- **Simulasi akun trading virtual** (paper trading): saldo awal $200, leverage 20x, margin 10% per posisi, maksimal 5 posisi terbuka, TP1/TP2/TP3 dan SL otomatis berbasis ATR.
- **Watchlist dinamis (versi `latest` saja)**: otomatis mengambil semua pasangan USDT futures di Binance dengan volume 24 jam minimal 5 juta USDT, diperbarui tiap 6 jam — jadi tidak terbatas 15 koin saja.

## Teknologi yang Dipakai

- **Python 3** — bahasa utama
- **Flask** — web server untuk dashboard & API
- **ccxt** — koneksi ke exchange (Binance Futures) untuk data candlestick (OHLCV)
- **websocket-client** — koneksi real-time ke Binance WebSocket stream
- **pandas & numpy** — perhitungan indikator teknikal
- **requests** — panggilan REST API (funding rate, open interest, long/short ratio)
- **python-dotenv** — memuat konfigurasi rahasia dari file `DATA.env`
- **pyTelegramBotAPI (`telebot`)** — bot Telegram
- **HTML/CSS/JS** (`index.html`) — tampilan dashboard di browser
- Didesain untuk deploy ke **Railway** (ada `Procfile.txt` dengan `web: python main.py`)

## Cara Instalasi

Kondisi laptop: Python 3.11.6 sudah terpasang di `C:\Users\izayy\AppData\Local\Programs\Python\Python311` — cukup untuk menjalankan proyek ini, tidak perlu tool tambahan seperti conda/Java/Rust.

1. Buka PowerShell, masuk ke folder versi yang mau dijalankan (disarankan `sentinel new 2404` karena paling lengkap):
   ```powershell
   cd "D:\BOT\MONEY\OLD SENTINEL\sentinel new 2404"
   ```
2. (Opsional tapi disarankan) buat virtual environment supaya rapi:
   ```powershell
   py -3.11 -m venv venv
   .\venv\Scripts\Activate.ps1
   ```
3. Install semua dependency dari `requirements.txt`:
   ```powershell
   pip install -r requirements.txt
   ```
4. Pastikan file `DATA.env` sudah berisi konfigurasi yang benar (lihat bagian **Catatan Penting** di bawah — JANGAN commit atau sebar file ini).

Jika mau menjalankan versi `latest` (kode lebih baru tapi kurang lengkap), salin dulu `DATA.env`, `requirements.txt`, dan `Procfile.txt` dari folder `sentinel new 2404` ke folder `latest`, lalu ganti nama file jika perlu (`main - Copy.py` → `main.py`, `index - Copy.html` → `index.html`) supaya path di dalam kode (`HTML_FILE`, dsb) cocok.

## Cara Menjalankan

Jalankan secara lokal (dari dalam folder proyek, dengan virtual environment aktif):
```powershell
python main.py
```
- Bot akan mulai mengambil data OHLCV, membuka koneksi WebSocket ke Binance, dan menjalankan Flask di port yang ditentukan `PORT` (default 5000).
- Buka browser ke `http://localhost:5000`, login pakai username `admin` dan password sesuai `WEB_PASSWORD` di `DATA.env`.
- Bot Telegram akan otomatis aktif dan merespons command seperti `/info`, `/cek BTC`, dll, jika token & chat ID valid.

Untuk deploy ke Railway (sesuai `Procfile.txt`):
1. Push folder proyek (yang sudah lengkap: `main.py`, `index.html`, `requirements.txt`, `Procfile.txt`) ke repo git yang terhubung ke Railway.
2. Set environment variable di Railway (`TOKEN_HIGH`, `CHAT_ID`, `WEB_PASSWORD`) — jangan andalkan file `DATA.env` di server produksi, gunakan fitur environment variables platform.
3. Railway akan otomatis menjalankan `web: python main.py` sesuai `Procfile.txt`.


## Catatan Penting

- **Folder ini adalah arsip/versi lama ("OLD SENTINEL")**. Tidak ditemukan README asli, dan riwayat git hanya satu commit tunggal tanpa histori pengembangan — kemungkinan besar proyek ini sudah tidak dipakai aktif atau sudah digantikan proyek bot lain milik user. Cek dulu dengan user sebelum menganggap ini proyek yang masih berjalan di server manapun.
- **PERINGATAN KEAMANAN — ada kredensial rahasia yang tersimpan dalam bentuk teks polos**: file `sentinel new 2404/DATA.env` berisi token Bot Telegram, Chat ID, dan password web (`WEB_PASSWORD`) dalam bentuk tidak terenkripsi. **Isinya TIDAK ditampilkan di sini** — kalau bot ini sudah tidak dipakai, sebaiknya token Telegram tersebut segera di-*revoke*/regenerate lewat @BotFather, dan `DATA.env` jangan pernah di-commit ke repo publik (untungnya `.gitignore` di root folder ini sudah mengecualikan `DATA.env` dan file rahasia sejenis).
- Password dashboard web (`WEB_PASSWORD`) punya nilai default hardcoded di kode (`181268`) jika env var tidak diset — sebaiknya jangan mengandalkan default ini untuk produksi.
- Ini adalah **simulasi trading virtual (paper trading)**, bukan bot yang eksekusi order sungguhan ke akun exchange — tidak ada API key trading Binance yang dipakai untuk transaksi nyata (`ccxt.binance()` hanya dipakai untuk membaca data pasar publik).
- Folder `latest` tidak bisa langsung dijalankan apa adanya karena tidak punya `DATA.env`, `requirements.txt`, dan `Procfile.txt` sendiri — perlu disalin dulu dari folder `sentinel new 2404`.
- File `virtual_account.json` (state saldo & posisi virtual) akan dibuat otomatis saat bot pertama kali jalan, dan disimpan lokal di folder proyek — kalau deploy di platform dengan filesystem sementara (seperti Railway free tier), data ini bisa hilang saat restart/redeploy.

## Kebutuhan API LLM

- **Butuh API LLM?** Tidak — semua sinyal LONG/SHORT, grading, dan simulasi paper trading dihitung murni dari indikator teknikal (RSI, EMA, MACD, dll) dan data order book, tidak ada pemrosesan bahasa alami di dalamnya.
- **Bisa pakai API Claude (Anthropic)?** Tidak relevan untuk cara kerja inti — proyek ini tidak memproses bahasa alami / tidak butuh LLM sama sekali. Kalau mau nambah fitur ringkasan naratif ("kenapa posisi ini dibuka, apa risikonya") di notifikasi Telegram atau laporan jam-an, Claude Haiku 4.5 bisa dipasang sebagai fitur tambahan opsional di luar engine skor yang sudah ada.

## Instalasi & Eksekusi Offline

- **Bisa instalasi offline?** Tidak untuk install pertama — `pip install -r requirements.txt` wajib online karena narik package (ccxt, Flask, pandas, dll) dari PyPI. Kalau package-package itu sudah pernah didownload sekali di komputer yang sama, instalasi ulang bisa pakai cache pip lokal (offline).
- **Bisa dijalankan offline (setelah terinstall)?** Tidak — bot ini bergantung penuh pada koneksi WebSocket/REST live ke Binance Futures untuk data harga, order book, funding rate, dst, plus API Telegram untuk notifikasi/command. Tanpa internet, scanner tidak bisa mengambil data pasar sama sekali dan dashboard hanya menampilkan data kosong/mati.
