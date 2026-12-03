🎵 Project Plan: HERTOD BOT (Ultra-Lightweight Edition)
HERTOD BOT adalah bot musik Discord berperforma tinggi yang terinspirasi oleh Jockie Music, namun dirancang khusus dengan arsitektur Zero-Bloat & Offloaded Processing agar dapat berjalan lancar dan stabil pada shared hosting / Pterodactyl dengan spesifikasi terbatas (RAM 512 MB, Disk 1 GB, CPU 35%).

1. 🎯 Strategi Optimasi Resource (Kunci Utama)
Dengan batas RAM 512 MB dan Disk 1 GB, bot TIDAK BOLEH menjalankan Lavalink server sendiri atau menyimpan cache audio/database secara lokal. Solusinya:

Public / External Lavalink Nodes: Menggunakan server Lavalink publik yang gratis dan stabil (atau free tier dari penyedia Lavalink). Semua pemrosesan audio, streaming, dan filter (Bassboost, Nightcore, 8D) diproses di server Lavalink eksternal, sehingga CPU bot Anda hampir 0% terpakai saat memutar musik!
Cloud Database (Gratis): Menggunakan MongoDB Atlas (Free Tier 512MB) atau Turso (SQLite Cloud) sehingga penggunaan Disk di hosting Anda 0 MB untuk database.
Pure JavaScript (Tanpa Build Step): Menggunakan JavaScript (ESM/CommonJS) murni tanpa TypeScript compiler di server untuk menghemat ratusan MB ruang disk dari devDependencies.
Strict Garbage Collection & Cache Sweeping: Membatasi cache discord.js agar penggunaan RAM bot tetap berada di kisaran 60 MB – 120 MB saja.
2. 🛠️ Tech Stack (Hemat RAM & Disk)
Runtime: Node.js v20+ (dengan flag --max-old-space-size=350 agar tidak terkena Out-Of-Memory / OOM Kill).
Bahasa: JavaScript (ES6+) — Ringan, tanpa proses compile yang memakan disk/RAM.
Discord Library: discord.js (v14) dengan konfigurasi makeCache minimal.
Lavalink Client: Kazagumo + Shoukaku (Klien sangat ringan ~5MB, mendukung multi-node failover jika satu node publik mati).
Audio Engine: External Lavalink v4 Nodes (Mendukung YouTube, Spotify, SoundCloud, Apple Music via LavaSrc dari node publik).
Database: MongoDB Atlas (Cloud) menggunakan mongoose (atau JSON lokal super ringan jika hanya untuk beberapa server).
3. ✨ Fitur Utama (Tetap Lengkap Ala Jockie Music)
Karena pemrosesan dilakukan oleh Lavalink eksternal, hampir seluruh fitur Jockie Music tetap bisa dihadirkan tanpa membebani RAM 512 MB Anda:

A. Pemutaran & Antrean
play (p): Putar lagu/playlist dari YouTube, Spotify, SoundCloud, Apple Music, dan Direct URL.
pause / resume / skip (s) / stop / previous / seek / volume.
queue (q): Daftar antrean dengan tombol Next/Prev Page.
shuffle / loop (Track & Queue) / remove / clear.
B. Filter Audio Real-Time (Diproses di Node Eksternal)
bassboost, nightcore, vaporwave, 8d, karaoke, tremolo, reset.
C. Fitur Spesial Jockie Music
24/7 Mode (247): Bot stay di voice channel 24 jam.
Autoplay: Otomatis memutar lagu rekomendasi saat antrean habis.
DJ Role System: Membatasi kontrol musik hanya untuk pemegang role DJ.
Interactive Now Playing: Embed modern dengan tombol kontrol langsung (Pause, Skip, Stop, Loop, Shuffle).
Multi-Instance Ready: Anda bisa membuat 2-3 akun bot Discord dan menjalankannya bersamaan dalam 1 proses Node.js yang sama (hemat RAM hingga 70% dibanding menjalankan 3 proses terpisah!).
4. 📁 Struktur Direktori Proyek (Minimalis < 50 MB Total)
hertod-bot/
├── src/
│   ├── commands/          # Perintah bot (music, filters, settings)
│   ├── events/            # Discord & Kazagumo/Shoukaku events
│   ├── utils/             # Embed builder, format waktu, node checker
│   └── index.js           # Entry point dengan optimasi memory cache
├── .env                   # Token bot, URI MongoDB, list Lavalink Nodes
├── package.json           # Hanya dependencies inti (total node_modules ~40-60MB)
└── README.md
5. 🔧 Konfigurasi Wajib Agar Tidak Crash di Hosting Anda
A. Pembatasan Cache discord.js (Menghemat ~150MB RAM)
Di src/index.js, matikan penyimpanan cache yang tidak dibutuhkan bot musik (seperti daftar member, presence, reaksi, dll):

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildVoiceStates,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent
  ],
  makeCache: Options.cacheWithLimits({
    MessageManager: 10,      // Hanya simpan 10 pesan terakhir per channel
    GuildMemberManager: 5,   // Hanya simpan data member minimal
    UserManager: 5,
    PresenceManager: 0,      // Matikan cache status online/offline
    ReactionManager: 0,      // Matikan cache emoji reaction
  }),
});
B. Startup Command di Panel Pterodactyl
Gunakan flag pembatas memori V8 Node.js agar sistem hosting tidak mematikan bot secara paksa (OOM Killed):

node --max-old-space-size=380 --optimize-for-size src/index.js
C. Multi-Node Fallback (Anti-Mati)
Karena menggunakan Lavalink publik gratis, masukkan 3 hingga 5 node Lavalink publik sekaligus di konfigurasi Shoukaku. Jika satu node sedang penuh atau down, bot otomatis berpindah ke node cadangan tanpa lag.

6. 🗺️ Roadmap Pengembangan (Efisien)
Fase 1: Setup & Koneksi Lavalink Publik (Hari 1-2)
[ ] Daftar akun gratis MongoDB Atlas (untuk database pengaturan server & playlist).
[ ] Mengumpulkan daftar Public Lavalink v4 Nodes yang aktif dan mendukung Spotify/YouTube.
[ ] Inisialisasi proyek Node.js (npm init -y) dengan paket minimal: discord.js, kazagumo, shoukaku, mongoose, dotenv.
Fase 2: Core Music & Kontrol Interaktif (Hari 3-5)
[ ] Membuat sistem Slash Command (/play, /skip, dll) & Prefix Command (h!play).
[ ] Membuat tampilan pesan Now Playing lengkap dengan tombol interaktif (Buttons).
[ ] Menguji konsumsi RAM & Disk di panel Pterodactyl (Target: RAM < 130 MB, Disk < 80 MB).
Fase 3: Filter Audio & Fitur Jockie (Hari 6-7)
[ ] Menambahkan perintah filter audio (bassboost, nightcore, 8d, reset).
[ ] Mengimplementasikan fitur 24/7, Autoplay, dan DJ Role.
[ ] Mengaktifkan Auto-Reconnect jika koneksi voice atau node terputus.
7. 📊 Estimasi Penggunaan Resource Akhir
Komponen	Batas Hosting Anda	Estimasi Penggunaan HERTOD BOT	Status
RAM	512 MB	~90 MB – 140 MB	🟢 Sangat Aman
Disk	1024 MB (1 GB)	~75 MB – 110 MB	🟢 Sangat Aman
CPU	35%	~2% – 8%	🟢 Sangat Ringan