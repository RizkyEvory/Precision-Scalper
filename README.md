<p align="center">
  <img src="https://img.shields.io/badge/MetaTrader%205-Indicator-blue?style=for-the-badge&logo=meta&logoColor=white" alt="MT5">
  <img src="https://img.shields.io/badge/Version-4.01-success?style=for-the-badge" alt="Version 4.01">
  <img src="https://img.shields.io/badge/Ultra%20Precision-Scalping-orange?style=for-the-badge" alt="Precision Scalping">
</p>

<h1 align="center">M4DI~UciH4 Precision Scalper v4.0</h1>

<p align="center">
  <strong>Ultra-Precision Multi-Layer Confluence Scalping Indicator</strong><br>
  M5–M15 • EMA + RSI + MACD + Stoch + Volume + Structure + Timing Filter • Non-Transparent Dashboard
</p>

<p align="center">
  <a href="https://github.com/RizkyEvory">🌐 Repository</a> •
  <a href="#features">✨ Features</a> •
  <a href="#installation">📥 Installation</a> •
  <a href="#settings">⚙️ Settings</a> •
  <a href="#how-to-use">🎯 Cara Pakai</a>
</p>

<hr>

## ✨ Fitur Utama

- **Multi-layer confluence scoring** (Trend + Momentum + Volume + Structure + Time)
- Bobot confluence bisa diatur (total 100%)
- Sinyal **BUY/SELL** hanya muncul saat **confidence ≥ 75%** (default)
- Filter eksekusi ketat:
  - Volatility (ATR ratio)
  - Spread
  - Volume spike
  - Trading session (London/NY overlap optimal)
  - News avoidance (menit pertama tiap jam)
- **ATR-based dynamic SL/TP** (multiplier x10)
- **Signal expiry** otomatis (default 5 menit)
- **Non-transparent premium dashboard** dengan:
  - Live confluence matrix (bar visual)
  - Timing scanner (volatility/spread/volume score)
  - Active signal info + countdown expiry
  - Performance tracker (signals today, avg conf, avg RR)
- Arrow signal + garis entry/SL/TP otomatis di chart
- Alert popup/sound/push/email saat sinyal valid

## 📸 Preview (sangat direkomendasikan ditambahkan)

- Dashboard saat sinyal BUY confidence 88% (semua bar hijau)
- Confluence matrix menunjukkan Trend 92% + Momentum 85%
- Timing scanner "OPTIMAL" dengan volatility rendah & volume kuat
- Garis entry + SL + TP muncul tepat di candle trigger
- Situasi signal expired setelah 5 menit tanpa follow-through

## 📥 Instalasi

1. Download → `M4DI_UciH4_PrecisionScalper_v4.mq5`
2. Buka MT5 → **File → Open Data Folder**
3. Masuk folder → `MQL5/Indicators`
4. Paste file `.mq5`
5. Restart MT5 atau refresh Navigator (klik kanan → Refresh)
6. Drag ke chart **M5** atau **M15**

## ⚙️ Pengaturan Rekomendasi (Scalping Ultra Precision)

| Kelompok                  | Parameter                     | Nilai Umum          | Keterangan                                      |
|---------------------------|-------------------------------|----------------------|--------------------------------------------------|
| Confluence Weights        | Trend / Momentum / Volume     | 0.25 / 0.20 / 0.20  | Bobot utama (total harus = 1.0)                  |
|                           | Structure / Time              | 0.25 / 0.10         | Structure sangat penting di M5                   |
| Entry Precision           | Min Confidence                | 75–82%              | Lebih tinggi = lebih sedikit tapi akurat         |
|                           | Min Risk:Reward               | 1.5–1.8             | Minimal RR yang diterima                         |
|                           | Max Entry Distance            | 12–18 pips          | Jarak maksimal dari trigger                      |
| Execution Filters         | Max Volatility Factor         | 1.4–1.7             | Hindari pasar terlalu liar                       |
|                           | Max Spread Factor             | 1.6–2.0             | Filter broker spread tinggi                      |
|                           | Min Volume Factor             | 0.7–0.9             | Pastikan ada volume support                      |
| Indicator Periods         | EMA Fast / Slow               | 8 / 21              | Responsif untuk M5                               |
|                           | EMA Trend                     | 50                  | Filter tren utama                                |
|                           | ATR Multiplier SL / TP        | 1.5 / 2.5           | (×10) → SL 15×ATR, TP 25×ATR                     |
| Dashboard                 | Show Dashboard                | true                | Sangat membantu                                  |
|                           | Lock Dashboard                | true                | Agar tidak bergeser saat klik chart              |
| Alerts                    | Enable Alerts + Popup + Sound | true / true / true  | Penting untuk scalping cepat                     |

## 🎯 Cara Membaca & Trading

### 1. Aturan Emas Precision Scalper

- **Hanya entry saat confidence ≥ 75–80%**  
- **Timing harus OPTIMAL atau GOOD** (lihat Timing Score di dashboard)  
- **Semua confluence bar sebaiknya hijau (>70%)**  
- **Hindari entry jika**:
  - Volatility > 1.7×
  - Spread > 1.8×
  - Volume < 0.7×
  - Di luar jam session (default 08:00–22:00 WIB)
  - Signal sudah expired

### 2. Contoh Sinyal Ideal

| Arah | Confluence Breakdown                          | Timing Status | Confidence | RR   | Keterangan                              |
|------|-----------------------------------------------|---------------|------------|------|------------------------------------------|
| BUY  | Trend 92% + Momentum 85% + Volume 88% + Structure 90% | OPTIMAL       | 88%        | 1:2.1| Entry terbaik – semua hijau             |
| SELL | Momentum 82% + Structure 87% + Time 75%       | GOOD          | 79%        | 1:1.8| Masih layak jika RR ≥ 1.6                |

### 3. Dashboard – Apa yang Harus Diperhatikan

- **Confluence Matrix** → semakin banyak bar hijau & panjang → semakin kuat  
- **Timing Score** → OPTIMAL (hijau) > GOOD (kuning) > hindari POOR (merah)  
- **BUY / SELL Info** → muncul hanya saat signal aktif + countdown expiry  
- **Performance** → pantau signals today & avg confidence harian

### 4. Tips Trading Cepat

- Timeframe chart: **M5** (paling responsif) atau **M15** (lebih stabil)
- Pair terbaik: **EURUSD, GBPUSD, XAUUSD, NAS100** (likuid & volatil sedang)
- Jam terbaik WIB: **14:00–18:00** (overlap London–New York)
- Gunakan **higher TF (H1/H4)** hanya untuk bias arah besar
- Jangan force entry jika **confluence < 75%** atau **timing POOR**

## ⚠️ Peringatan Penting

- Indikator ini **bukan holy grail** — tetap butuh price action konfirmasi
- Scalping sangat bergantung pada eksekusi cepat & spread rendah
- Backtest minimal 6 bulan + forward test 2–3 bulan sebelum live
- Risiko per trade **maks 0.5–1%** (sangat disarankan)

## 📜 Lisensi

Distributed under **MIT License**  
Copyright © 2024 M4DI~UciH4 (RizkyEvory)

## 📬 Kontak & Dukungan

GitHub: https://github.com/RizkyEvory  
Buka **Issue** untuk bug report, saran, atau request fitur baru.

---

⭐ Jika indikator ini membantu scalping presisi Anda, jangan lupa **star** repository ini! ⭐

Semoga entry-entry Anda selalu tepat waktu & profit konsisten!  
M4DI~UciH4 Precision Scalper Team
