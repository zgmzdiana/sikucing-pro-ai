# SiKucing Pro AI — Trading Analyzer (PWA & Android APK Ready)

Aplikasi analisa trading multi-pair (**GBPUSD**, **XAUUSD**, **EURUSD**, **USDJPY**, **NAS100**) dengan **TradingView Live Chart**, **Kalkulator Sinyal S3 London ORB**, **Guardrail Lot FundingPips**, serta **AI Chart Screenshot Analyzer** berbasis Gemini Vision.

## Struktur File
- `index.html` — Aplikasi utama (UI Dark & Gold, TradingView Widget, Kalkulator S3/Lot, AI Vision).
- `manifest.json` — Konfigurasi Progressive Web App (PWA) untuk instalasi Android & PWABuilder.
- `sw.js` — Service Worker untuk dukungan offline & validasi skor PWA.
- `icon-192.png` & `icon-512.png` — Ikon aplikasi resmi untuk Android Launcher.

## Cara Deploy ke GitHub Pages (Langsung dari HP / Laptop)
1. Buat repository baru di GitHub bernama `sikucing-pro-ai` (pilih **Public**).
2. Klik **Add file -> Upload files**, lalu unggah seluruh isi folder ini (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`) dan klik **Commit changes**.
3. Masuk ke menu **Settings -> Pages** di repository tersebut.
4. Pada bagian **Build and deployment -> Branch**, pilih `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu 1–2 menit hingga tautan `https://<username-github>.github.io/sikucing-pro-ai/` aktif.

## Cara Mengubah Menjadi File `.apk` Android
1. Buka situs **[PWABuilder.com](https://www.pwabuilder.com/)** di browser.
2. Tempel URL GitHub Pages kamu (`https://<username-github>.github.io/sikucing-pro-ai/`) lalu klik **Start**.
3. Klik **Package for Stores -> Android -> Generate Package** untuk mengunduh file `.apk` siap pasang di HP Android!
