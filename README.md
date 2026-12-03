# HERTOD BOT (Ultra-Lightweight Edition)

Bot musik Discord berbasis **Node.js (ES6+)** dengan arsitektur **Zero-Bloat & Offloaded Processing** menggunakan **Kazagumo + Shoukaku** dan **External Lavalink v4 Nodes**. Dirancang khusus agar ringan dan stabil di shared hosting / Pterodactyl (RAM 512 MB, Disk 1 GB, CPU 35%).

## Fitur Utama

- **Pemutaran & Antrean:** `play (p)`, `pause`, `resume`, `skip (s)`, `stop`, `previous (prev)`, `seek`, `volume (vol)`, `queue (q)` dengan tombol pagination, `shuffle`, `loop` (`none` / `track` / `queue`), `remove (rm)`, `clear`, `nowplaying (np)` dengan tombol kontrol interaktif.
- **Filter Audio Real-Time (Diproses Lavalink Eksternal):** `filter (fx)` serta perintah langsung `bassboost`, `nightcore`, `vaporwave`, `8d`, `karaoke`, `tremolo`, `reset`.
- **Pengaturan Server & Status:** `247` (mode 24/7), `autoplay`, `djrole (dj)`, `nodes (status/ping)`, `help (h)`.
- **Dual Command Support:** Mendukung **Slash Command (`/`)** dan **Prefix Command** (default `h!`).
- **Multi-Instance Ready:** Jalankan beberapa token bot sekaligus dalam 1 proses Node.js lewat `DISCORD_TOKENS`.
- **Optimasi Memori:** Pembatasan cache `discord.js`, `sweepers` berkala, error guard global, cache database maksimal 500 guild, dan flag V8 `--max-old-space-size=380 --optimize-for-size`.

## Struktur Proyek

```text
hertod-bot-github/
├── .github/
│   └── workflows/
│       └── syntax-check.yml   # CI check sintaks & validasi command
├── src/
│   ├── commands/
│   │   ├── filters.js         # Preset filter audio (Lavalink)
│   │   ├── index.js           # Loader command & builder Slash Command
│   │   ├── music.js           # Perintah musik & antrean
│   │   └── settings.js        # 24/7, autoplay, DJ role, status node, help
│   ├── events/
│   │   ├── discordEvents.js   # Ready, message, interaction, voice state
│   │   └── kazagumoEvents.js  # Lavalink node & player events
│   ├── utils/
│   │   ├── database.js        # MongoDB Atlas atau fallback JSON lokal
│   │   ├── helpers.js         # Embed, Now Playing, Queue, DJ check
│   │   └── nodeChecker.js     # Ringkasan node Lavalink & penggunaan RAM
│   ├── config.js              # Konfigurasi env & default public nodes
│   └── index.js               # Entry point & cache limits
├── .env.example               # Template environment variables
├── .gitattributes
├── .gitignore
├── LICENSE
├── package.json
├── package-lock.json
├── plan.md
└── README.md
```

## Persiapan & Menjalankan Bot

1. **Salin template environment:**
   ```bash
   cp .env.example .env
   ```
2. **Isi file `.env`:**
   - `DISCORD_TOKEN`: Token bot Discord Anda (untuk multi-instance, gunakan `DISCORD_TOKENS=TOKEN_1,TOKEN_2`).
   - `PREFIX`: Prefix command (default `h!`).
   - `MONGODB_URI`: *(Opsional)* URI MongoDB Atlas. Jika kosong, bot otomatis memakai penyimpanan JSON lokal ringan (`data/settings.json`).
   - `LAVALINK_NODES`: *(Opsional)* JSON array node Lavalink v4 kustom. Jika kosong, menggunakan 3 node publik bawaan di `src/config.js`.
   - `DEFAULT_VOLUME`: Volume awal `1`–`150` (default `80`).
3. **Install dependensi produksi saja:**
   ```bash
   npm ci --omit=dev
   ```
4. **Jalankan bot:**
   ```bash
   node --max-old-space-size=380 --optimize-for-size src/index.js
   ```

> **Tip Pterodactyl (RAM 500–512 MB):** Isi Startup Command panel dengan `node --max-old-space-size=380 --optimize-for-size src/index.js` secara langsung (tanpa `npm start`) agar tidak ada overhead RAM dari proses wrapper `npm`.
