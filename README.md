[Game Online.html](https://github.com/user-attachments/files/36773885/Game.Online.html)
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Game Edukasi Online: Menirukan Emoji Gerak Dasar</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- PeerJS CDN untuk Koneksi Online Multi-HP (WebRTC) -->
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <style>
    .mirror-video { transform: scaleX(-1); }
    body { touch-action: manipulation; user-select: none; }
    @keyframes popIn {
      0% { transform: scale(0.6); opacity: 0; }
      70% { transform: scale(1.08); opacity: 1; }
      100% { transform: scale(1); opacity: 1; }
    }
    .animate-pop { animation: popIn 0.35s ease-out forwards; }
  </style>
</head>
<body class="bg-slate-900 text-white min-h-screen flex flex-col font-sans overflow-x-hidden">

  <!-- HEADER -->
  <header class="bg-slate-800/95 backdrop-blur border-b border-slate-700 px-4 py-2.5 flex items-center justify-between sticky top-0 z-30">
    <div>
      <h1 class="text-sm sm:text-lg font-extrabold tracking-tight text-amber-400">
        🤸 Tebak & Tiru Emoji Online
      </h1>
      <p class="text-[11px] sm:text-xs text-slate-300">Pola Gerak Dasar Lokomotor & Non-Lokomotor</p>
    </div>
    <div class="flex items-center gap-2">
      <span id="roomBadge" class="hidden px-2.5 py-1 rounded-full text-xs font-bold bg-emerald-600 text-white"></span>
      <span id="badgeLevel" class="hidden px-2.5 py-1 rounded-full text-xs font-bold bg-indigo-600 text-white"></span>
      <button id="btnReset" onclick="location.reload()" class="hidden px-3 py-1 rounded-lg text-xs font-semibold bg-slate-700 hover:bg-slate-600 transition">
        Keluar
      </button>
    </div>
  </header>

  <!-- BANNER STATUS HTTPS & IZIN KAMERA -->
  <div id="securityBanner" class="hidden px-4 py-2 text-xs flex flex-wrap items-center justify-between gap-2 border-b">
    <span id="securityText" class="font-semibold"></span>
    <button id="btnRequestPerm" onclick="checkAndRequestCameraPermission()" class="hidden px-3 py-1 rounded-lg bg-white/15 hover:bg-white/25 font-bold transition">
      Aktifkan Izin Kamera
    </button>
  </div>

  <!-- LAYAR 1: MENU UTAMA & PILIH MODE -->
  <main id="screenMenu" class="flex-1 flex flex-col items-center justify-center p-4 text-center">
    <div class="max-w-lg w-full bg-slate-800 border border-slate-700 rounded-2xl p-5 sm:p-6 shadow-2xl">
      <div class="text-5xl mb-2">🏃‍♂️🌐🧘‍♀️</div>
      <h2 class="text-2xl font-extrabold mb-1">Adu Gerak Online (Multi-HP)</h2>
      <p class="text-xs sm:text-sm text-slate-300 mb-4">
        Tirukan 20 soal emoji <b>Lokomotor</b> & <b>Non-Lokomotor</b> di depan <b>Kamera PID</b> atau <b>Kamera HP</b>.
        Pemenang <span class="text-emerald-400 font-bold">+10 poin</span>, yang kalah <span class="text-rose-400 font-bold">-5 poin</span>.
      </p>

      <!-- Kartu Status Kesiapan Kamera & HTTPS -->
      <div class="grid grid-cols-2 gap-2 mb-5 text-left text-[11px]">
        <div class="bg-slate-900/80 border border-slate-700 rounded-xl p-2.5">
          <div class="text-slate-400 font-bold uppercase text-[10px]">Protokol Koneksi</div>
          <div id="statusHttps" class="font-bold mt-0.5 text-amber-300">Mengecek...</div>
        </div>
        <div class="bg-slate-900/80 border border-slate-700 rounded-xl p-2.5 flex items-center justify-between gap-1">
          <div>
            <div class="text-slate-400 font-bold uppercase text-[10px]">Izin Kamera</div>
            <div id="statusCamPerm" class="font-bold mt-0.5 text-amber-300">Mengecek...</div>
          </div>
          <button onclick="checkAndRequestCameraPermission()" class="px-2 py-1 rounded bg-sky-600 hover:bg-sky-500 text-[10px] font-bold">Tes</button>
        </div>
      </div>

      <!-- Tab Mode: Lokal (1 HP) vs Online (Multi-HP) -->
      <div class="grid grid-cols-2 gap-2 p-1 bg-slate-900 rounded-xl mb-5">
        <button id="tabOnline" onclick="switchModeTab('online')" class="py-2 rounded-lg text-xs sm:text-sm font-bold bg-amber-500 text-slate-900 transition">
          🌐 Online (2+ HP)
        </button>
        <button id="tabLocal" onclick="switchModeTab('local')" class="py-2 rounded-lg text-xs sm:text-sm font-bold text-slate-300 hover:text-white transition">
          📱 1 HP / PID Split-Screen
        </button>
      </div>

      <!-- Panel Pilihan Level -->
      <div class="text-left mb-1.5 text-[11px] font-bold uppercase tracking-wider text-slate-400">Pilih Level (Untuk Host / Lokal):</div>
      <div class="grid grid-cols-3 gap-2 mb-5">
        <button onclick="selectLevel('easy')" data-level="easy"
          class="level-btn p-2.5 rounded-xl border-2 border-emerald-500 bg-emerald-500/20 text-emerald-300 text-xs font-bold transition">
          🟢 EASY<br><span class="text-[10px] font-normal text-slate-300">10 Detik</span>
        </button>
        <button onclick="selectLevel('medium')" data-level="medium"
          class="level-btn p-2.5 rounded-xl border-2 border-slate-600 bg-slate-700/50 text-amber-300 text-xs font-bold transition">
          🟡 MEDIUM<br><span class="text-[10px] font-normal text-slate-300">7 Detik</span>
        </button>
        <button onclick="selectLevel('hard')" data-level="hard"
          class="level-btn p-2.5 rounded-xl border-2 border-slate-600 bg-slate-700/50 text-rose-300 text-xs font-bold transition">
          🔴 HARD<br><span class="text-[10px] font-normal text-slate-300">4 Detik</span>
        </button>
      </div>

      <!-- FORM ONLINE -->
      <div id="panelOnline" class="space-y-3 text-left">
        <div>
          <label class="block text-xs text-slate-300 font-semibold mb-1">Nama Kamu / Tim</label>
          <input id="onlineName" type="text" placeholder="Contoh: Budi / Kelas 5A" maxlength="16"
            class="w-full px-3 py-2.5 rounded-xl bg-slate-900 border border-slate-600 text-sm focus:outline-none focus:border-amber-400" />
        </div>

        <button onclick="createOnlineRoom()"
          class="w-full py-3 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-slate-900 font-extrabold text-sm sm:text-base shadow-lg active:scale-95 transition">
          👑 Buat Room Baru (Host / Guru)
        </button>

        <div class="relative flex py-1 items-center">
          <div class="flex-grow border-t border-slate-700"></div>
          <span class="flex-shrink mx-3 text-[11px] text-slate-400">ATAU GABUNG KE ROOM</span>
          <div class="flex-grow border-t border-slate-700"></div>
        </div>

        <div class="flex gap-2">
          <input id="joinCodeInput" type="text" placeholder="Masukkan Kode Room"
            class="flex-1 px-3 py-2.5 rounded-xl bg-slate-900 border border-slate-600 text-sm uppercase tracking-wider focus:outline-none focus:border-sky-400" />
          <button onclick="joinOnlineRoom()"
            class="px-5 py-2.5 rounded-xl bg-sky-600 hover:bg-sky-500 font-bold text-sm active:scale-95 transition">
            Gabung
          </button>
        </div>
        <p id="onlineStatus" class="text-[11px] text-center text-amber-300 min-h-[16px]"></p>
      </div>

      <!-- FORM LOKAL (1 HP / KAMERA PID) -->
      <div id="panelLocal" class="hidden space-y-4">
        <div class="grid grid-cols-2 gap-3 text-left">
          <div>
            <label class="block text-xs text-sky-300 font-semibold mb-1">Pemain 1</label>
            <input id="inputP1" type="text" value="Pemain 1" maxlength="14"
              class="w-full px-3 py-2 rounded-lg bg-slate-900 border border-slate-600 text-sm" />
          </div>
          <div>
            <label class="block text-xs text-pink-300 font-semibold mb-1">Pemain 2</label>
            <input id="inputP2" type="text" value="Pemain 2" maxlength="14"
              class="w-full px-3 py-2 rounded-lg bg-slate-900 border border-slate-600 text-sm" />
          </div>
        </div>
        <button onclick="startLocalGame()"
          class="w-full py-3.5 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-500 hover:from-emerald-400 hover:to-teal-400 text-slate-900 font-extrabold text-base shadow-lg active:scale-95 transition">
          Mulai Main Lokal 🎮
        </button>
      </div>
    </div>
  </main>

  <!-- LAYAR 1.5: LOBBY ONLINE -->
  <section id="screenLobby" class="hidden flex-1 flex flex-col items-center justify-center p-4 text-center">
    <div class="max-w-md w-full bg-slate-800 border border-slate-700 rounded-2xl p-6 shadow-2xl">
      <div class="text-xs uppercase tracking-wider text-slate-400 font-bold mb-1">Kode Room Online</div>
      <div class="flex items-center justify-center gap-2 mb-4">
        <span id="lobbyRoomCode" class="text-3xl font-black tracking-widest text-amber-400 bg-slate-900 px-4 py-2 rounded-xl border border-amber-500/40">----</span>
        <button onclick="copyRoomCode()" class="p-3 bg-slate-700 hover:bg-slate-600 rounded-xl text-xs font-bold">Salin</button>
      </div>
      <p class="text-xs text-slate-300 mb-4">Bagikan kode ini ke HP teman-temanmu agar bisa ikut bermain!</p>

      <div class="text-left bg-slate-900/70 rounded-xl p-3 mb-5 border border-slate-700">
        <div class="text-xs font-bold text-slate-400 mb-2">Pemain Terhubung (<span id="lobbyCount">1</span>):</div>
        <ul id="lobbyPlayerList" class="space-y-1.5 text-sm font-semibold"></ul>
      </div>

      <button id="btnHostStart" onclick="hostStartOnlineGame()" class="hidden w-full py-3.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-900 font-extrabold text-base shadow-lg active:scale-95 transition">
        Mulai Permainan Sekarang 🚀
      </button>
      <p id="lobbyWaitText" class="text-xs text-sky-300 font-semibold">Menunggu Host memulai permainan...</p>
    </div>
  </section>

  <!-- LAYAR 2: ARENA GAME -->
  <section id="screenGame" class="hidden flex-1 flex flex-col justify-between p-2 sm:p-4 max-w-5xl w-full mx-auto gap-2 sm:gap-3">

    <!-- Panel Soal & Timer -->
    <div class="bg-slate-800 border border-slate-700 rounded-2xl p-3 flex flex-col sm:flex-row items-center justify-between gap-2 shadow-lg">
      <div class="flex items-center gap-2 w-full sm:w-auto justify-between sm:justify-start">
        <span class="text-xs font-bold bg-slate-700 px-2.5 py-1 rounded-lg">
          Soal <span id="qNumber">1</span>/20
        </span>
        <span id="qCategory" class="text-xs font-bold px-2.5 py-1 rounded-lg bg-sky-500/20 text-sky-300 border border-sky-500/40">
          Lokomotor
        </span>
      </div>

      <div class="flex items-center gap-3 animate-pop" id="emojiBox">
        <div id="qEmoji" class="text-5xl sm:text-6xl leading-none">🏃</div>
        <div class="text-left">
          <div id="qTitle" class="text-sm sm:text-base font-extrabold text-white">Berlari</div>
          <div id="qHint" class="text-[11px] sm:text-xs text-slate-300">Angkat kaki bergantian seolah berlari</div>
        </div>
      </div>

      <div class="flex items-center gap-2 w-full sm:w-auto justify-center">
        <div class="text-center bg-slate-900 border border-slate-700 px-4 py-1.5 rounded-xl min-w-[78px]">
          <div class="text-[10px] text-slate-400 uppercase font-bold">Waktu</div>
          <div id="timerDisplay" class="text-2xl font-black text-amber-400 tabular-nums">10</div>
        </div>
      </div>
    </div>

    <!-- Bar Pemilih Kamera (HP Depan / Belakang / Kamera PID) -->
    <div class="bg-slate-800/80 border border-slate-700 rounded-xl px-3 py-2 flex flex-wrap items-center justify-between gap-2 text-xs">
      <div class="flex items-center gap-2 flex-1 min-w-[200px]">
        <span class="font-bold text-slate-300 whitespace-nowrap">📷 Sumber Kamera:</span>
        <select id="cameraSelect" onchange="selectCameraDevice(this.value)"
          class="flex-1 bg-slate-900 border border-slate-600 rounded-lg px-2 py-1 text-xs text-white focus:outline-none focus:border-amber-400">
          <option value="user">Kamera HP Depan (Default)</option>
          <option value="environment">Kamera HP Belakang</option>
        </select>
      </div>
      <div class="flex items-center gap-1.5">
        <button onclick="switchCamera()" class="px-2.5 py-1 rounded-lg bg-slate-700 hover:bg-slate-600 font-semibold transition">
          🔄 Balik
        </button>
        <button id="btnMirror" onclick="toggleMirror()" class="px-2.5 py-1 rounded-lg bg-indigo-600/80 hover:bg-indigo-500 font-semibold transition">
          🪞 Cermin: ON
        </button>
      </div>
    </div>

    <!-- Area Kamera -->
    <div id="cameraGrid" class="relative flex-1 grid grid-cols-1 sm:grid-cols-2 gap-1.5 min-h-[260px] sm:min-h-[360px] rounded-2xl overflow-hidden bg-black border-2 border-slate-700 shadow-2xl">
      <video id="cameraFeed" autoplay playsinline muted class="mirror-video w-full h-full object-cover absolute inset-0"></video>

      <!-- Pesan Peringatan Kamera -->
      <div id="camWarning" class="hidden absolute inset-0 flex flex-col items-center justify-center bg-slate-900/95 z-20 p-4 text-center">
        <div class="text-3xl mb-2">⚠️</div>
        <p id="camWarningTitle" class="text-sm text-rose-400 font-bold mb-1">Kamera tidak dapat diakses!</p>
        <p id="camWarningDesc" class="text-xs text-slate-300 mb-3 max-w-sm">
          Pastikan situs dibuka melalui <b>HTTPS</b> dan izin kamera di browser HP sudah diizinkan (ikon gembok di bilah alamat).
        </p>
        <button onclick="initCamera()" class="px-4 py-2 bg-sky-500 hover:bg-sky-400 text-slate-900 rounded-lg text-xs font-extrabold">
          Coba Aktifkan Ulang
        </button>
      </div>

      <!-- Overlay Mode Lokal (2 Pemain) -->
      <div id="localOverlay" class="hidden absolute inset-0 grid grid-cols-2 z-10 pointer-events-none">
        <div class="border-r-2 border-dashed border-amber-400/80 flex flex-col justify-between p-2.5 bg-gradient-to-t from-sky-950/70 via-transparent to-sky-950/40">
          <div class="flex items-center justify-between">
            <span id="nameP1" class="px-2 py-0.5 rounded bg-sky-600/90 text-xs font-bold">Pemain 1</span>
            <span id="scoreP1" class="px-2.5 py-0.5 rounded-full bg-slate-900/90 border border-sky-400 text-sky-300 font-black text-sm">0</span>
          </div>
          <div class="text-center">
            <span class="inline-block px-2 py-0.5 rounded bg-black/60 text-[10px] sm:text-xs font-semibold text-sky-200">
              Gerak: <b id="pctP1">0%</b>
            </span>
          </div>
        </div>
        <div class="flex flex-col justify-between p-2.5 bg-gradient-to-t from-pink-950/70 via-transparent to-pink-950/40">
          <div class="flex items-center justify-between">
            <span id="nameP2" class="px-2 py-0.5 rounded bg-pink-600/90 text-xs font-bold">Pemain 2</span>
            <span id="scoreP2" class="px-2.5 py-0.5 rounded-full bg-slate-900/90 border border-pink-400 text-pink-300 font-black text-sm">0</span>
          </div>
          <div class="text-center">
            <span class="inline-block px-2 py-0.5 rounded bg-black/60 text-[10px] sm:text-xs font-semibold text-pink-200">
              Gerak: <b id="pctP2">0%</b>
            </span>
          </div>
        </div>
      </div>

      <!-- Overlay Mode Online (Multi-HP) -->
      <div id="onlineOverlay" class="hidden absolute inset-0 z-10 flex flex-col justify-between p-3 bg-gradient-to-t from-slate-950/80 via-transparent to-slate-950/50 pointer-events-none">
        <div class="flex items-center justify-between">
          <span id="myOnlineBadge" class="px-2.5 py-1 rounded-lg bg-amber-500/90 text-slate-900 text-xs font-extrabold">Kamu: 0 Poin</span>
          <span class="px-2.5 py-1 rounded-lg bg-black/70 text-emerald-300 text-xs font-bold">Aktivitas Gerak: <b id="myMotionPct">0%</b></span>
        </div>
        <div class="bg-slate-900/80 backdrop-blur border border-slate-700 rounded-xl p-2 max-h-28 overflow-y-auto pointer-events-auto">
          <div class="text-[10px] font-bold text-slate-400 uppercase mb-1">Klasemen Pemain Online</div>
          <div id="liveScoreboard" class="flex flex-wrap gap-1.5 text-xs"></div>
        </div>
      </div>

      <!-- Overlay Hasil Ronde -->
      <div id="roundOverlay" class="hidden absolute inset-0 z-20 flex flex-col items-center justify-center bg-slate-900/85 backdrop-blur-sm p-4 text-center">
        <div id="roundWinnerText" class="text-xl sm:text-3xl font-black text-amber-400 mb-1"></div>
        <div id="roundDetailText" class="text-xs sm:text-sm text-slate-200 mb-4"></div>
        <button id="btnNextQuestion" onclick="triggerNextQuestion()" class="px-6 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-900 font-extrabold text-sm sm:text-base shadow-lg">
          Soal Berikutnya ➡️
        </button>
        <p id="waitNextText" class="hidden text-xs text-slate-300">Menunggu Host lanjut ke soal berikutnya...</p>
      </div>
    </div>

    <canvas id="motionCanvas" width="160" height="90" class="hidden"></canvas>

    <!-- Kontrol Penilaian Lokal -->
    <div id="localControls" class="hidden bg-slate-800 border border-slate-700 rounded-2xl p-2.5 flex flex-col gap-2">
      <div class="grid grid-cols-3 gap-2">
        <button onclick="judgeLocalRound(1)" class="py-2.5 px-2 rounded-xl bg-sky-600 hover:bg-sky-500 font-bold text-xs sm:text-sm">
          🏆 P1 Menang<br><span class="text-[10px] font-normal">(+10 / -5)</span>
        </button>
        <button onclick="autoJudgeLocal()" class="py-2.5 px-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-900 font-extrabold text-xs sm:text-sm">
          ⚡ Nilai Otomatis
        </button>
        <button onclick="judgeLocalRound(2)" class="py-2.5 px-2 rounded-xl bg-pink-600 hover:bg-pink-500 font-bold text-xs sm:text-sm">
          🏆 P2 Menang<br><span class="text-[10px] font-normal">(+10 / -5)</span>
        </button>
      </div>
    </div>

    <!-- Kontrol Host Online -->
    <div id="hostOnlineControls" class="hidden bg-slate-800 border border-slate-700 rounded-2xl p-2.5 flex flex-col gap-2">
      <div class="text-[11px] text-center text-slate-300">Panel Host: Pilih pemenang ronde atau biarkan waktu habis untuk penilaian otomatis dari sensor gerak kamera.</div>
      <div id="hostJudgeButtons" class="flex flex-wrap justify-center gap-2"></div>
    </div>
  </section>

  <!-- LAYAR 3: HASIL AKHIR -->
  <section id="screenResult" class="hidden flex-1 flex flex-col items-center justify-center p-5 text-center">
    <div class="max-w-md w-full bg-slate-800 border border-slate-700 rounded-2xl p-6 shadow-2xl">
      <div class="text-6xl mb-2">🏆</div>
      <h2 class="text-2xl font-extrabold text-amber-400 mb-1">Permainan Selesai!</h2>
      <p id="finalWinnerLabel" class="text-base font-bold text-white mb-4"></p>

      <div id="finalLeaderboard" class="space-y-2 mb-6 text-left"></div>

      <button onclick="location.reload()" class="w-full py-3 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-900 font-extrabold transition">
        Kembali ke Menu Utama 🔄
      </button>
    </div>
  </section>

  <script>
    // ====== 20 SOAL EMOJI: LOKOMOTOR & NON-LOKOMOTOR ======
    const QUESTIONS = [
      // Lokomotor (10)
      { emoji: "🚶", title: "Berjalan Santai", hint: "Ayunkan tangan & kaki bergantian di tempat/maju", cat: "Lokomotor" },
      { emoji: "🏃", title: "Berlari Cepat", hint: "Tekuk siku & angkat lutut dengan cepat", cat: "Lokomotor" },
      { emoji: "🦘", title: "Melompat Kanguru", hint: "Tolak dua kaki bersamaan ke atas/depan", cat: "Lokomotor" },
      { emoji: "🐸", title: "Lompat Katak", hint: "Jongkok lalu melompat tinggi ke atas", cat: "Lokomotor" },
      { emoji: "🤸", title: "Melangkah Samping", hint: "Geser badan ke kanan & kiri dengan lincah", cat: "Lokomotor" },
      { emoji: "🧗", title: "Gerak Memanjat", hint: "Angkat tangan dan lutut seolah memanjat tangga", cat: "Lokomotor" },
      { emoji: "🏊", title: "Gerak Berenang", hint: "Ayunkan kedua lengan bergantian seperti gaya bebas", cat: "Lokomotor" },
      { emoji: "🚴", title: "Berlari Kecil (Jogging)", hint: "Lari santai dengan langkah kecil dan cepat", cat: "Lokomotor" },
      { emoji: "🩰", title: "Melangkah Jinjit", hint: "Berjalan pelan menggunakan ujung jari kaki", cat: "Lokomotor" },
      { emoji: "🐎", title: "Berderap (Gallop)", hint: "Satu kaki di depan memimpin langkah berirama", cat: "Lokomotor" },
      // Non-Lokomotor (10)
      { emoji: "🧘", title: "Duduk Bersila / Tenang", hint: "Tegakkan punggung & tangan di depan dada", cat: "Non-Lokomotor" },
      { emoji: "🙆", title: "Merentangkan Lengan", hint: "Angkat kedua tangan membentuk huruf O di atas kepala", cat: "Non-Lokomotor" },
      { emoji: "🙅", title: "Menyilang Tangan", hint: "Silangkan kedua lengan tepat di depan dada", cat: "Non-Lokomotor" },
      { emoji: "🙋", title: "Meliukkan Tubuh", hint: "Angkat satu tangan tinggi & miringkan badan", cat: "Non-Lokomotor" },
      { emoji: "🙇", title: "Membungkukkan Badan", hint: "Tekuk pinggang ke depan dengan kaki lurus", cat: "Non-Lokomotor" },
      { emoji: "🏋️", title: "Menekuk Lutut (Squat)", hint: "Turunkan pinggul seperti duduk di kursi", cat: "Non-Lokomotor" },
      { emoji: "💪", title: "Menekuk Siku (Kuat)", hint: "Angkat kedua lengan & kepalkan tangan", cat: "Non-Lokomotor" },
      { emoji: "🧍", title: "Berdiri Sikap Sempurna", hint: "Berdiri tegak, kaki rapat, pandangan ke depan", cat: "Non-Lokomotor" },
      { emoji: "🤝", title: "Mengayun Kedua Lengan", hint: "Ayunkan tangan ke depan & belakang berirama", cat: "Non-Lokomotor" },
      { emoji: "🦩", title: "Keseimbangan 1 Kaki", hint: "Berdiri seimbang bertumpu pada satu kaki saja", cat: "Non-Lokomotor" }
    ];

    // ====== STATE UMUM ======
    let mode = "online";
    let isHost = false;
    let selectedLevel = "easy";
    const levelTime = { easy: 10, medium: 7, hard: 4 };
    let currentQuestions = [];
    let currentIndex = 0;
    let timer = null;
    let timeLeft = 10;
    let roundActive = false;

    // Lokal
    let scoreP1 = 0, scoreP2 = 0, nameP1 = "Pemain 1", nameP2 = "Pemain 2";
    let motionP1 = 0, motionP2 = 0;

    // Online (PeerJS)
    let peer = null;
    let hostConn = null;
    let clientConns = {};
    let players = {};
    let myId = "";
    let myName = "";
    let myMotion = 0;

    // Kamera (Mendukung HP Depan, Belakang & Kamera PID / USB)
    let stream = null;
    let facingMode = "user";
    let selectedDeviceId = null;
    let isMirrored = true;
    let prevFrame = null;
    let motionInterval = null;

    // ====== PENGECEKAN OTOMATIS HTTPS & IZIN KAMERA ======
    window.addEventListener("DOMContentLoaded", () => {
      checkSecurityAndPermissionStatus();
    });

    async function checkSecurityAndPermissionStatus() {
      const httpsEl = document.getElementById("statusHttps");
      const permEl = document.getElementById("statusCamPerm");
      const banner = document.getElementById("securityBanner");
      const secText = document.getElementById("securityText");
      const btnPerm = document.getElementById("btnRequestPerm");

      // 1. Cek Secure Context (HTTPS atau localhost)
      if (window.isSecureContext) {
        httpsEl.textContent = "HTTPS / Aman ✅";
        httpsEl.className = "font-bold mt-0.5 text-emerald-400";
      } else {
        httpsEl.textContent = "Bukan HTTPS ⚠️";
        httpsEl.className = "font-bold mt-0.5 text-rose-400";
        banner.className = "px-4 py-2 text-xs flex flex-wrap items-center justify-between gap-2 border-b bg-rose-950/80 border-rose-700 text-rose-200";
        secText.textContent = "⚠️ Halaman ini tidak dibuka lewat HTTPS. Kamera HP biasanya diblokir pada koneksi HTTP biasa—unggah file ke GitHub Pages, Netlify, atau Vercel agar otomatis HTTPS.";
        banner.classList.remove("hidden");
      }

      // 2. Cek Status Izin Kamera (Permissions API)
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        permEl.textContent = "Tidak didukung ❌";
        permEl.className = "font-bold mt-0.5 text-rose-400";
        return;
      }

      if (navigator.permissions && navigator.permissions.query) {
        try {
          const result = await navigator.permissions.query({ name: "camera" });
          updateCamPermUI(result.state);
          result.onchange = () => updateCamPermUI(result.state);
        } catch (e) {
          permEl.textContent = "Siap diminta";
          permEl.className = "font-bold mt-0.5 text-sky-300";
        }
      } else {
        permEl.textContent = "Siap diminta";
        permEl.className = "font-bold mt-0.5 text-sky-300";
      }
    }

    function updateCamPermUI(state) {
      const permEl = document.getElementById("statusCamPerm");
      const banner = document.getElementById("securityBanner");
      const secText = document.getElementById("securityText");
      const btnPerm = document.getElementById("btnRequestPerm");

      if (state === "granted") {
        permEl.textContent = "Aktif ✅";
        permEl.className = "font-bold mt-0.5 text-emerald-400";
        if (window.isSecureContext) banner.classList.add("hidden");
      } else if (state === "denied") {
        permEl.textContent = "Diblokir ❌";
        permEl.className = "font-bold mt-0.5 text-rose-400";
        banner.className = "px-4 py-2 text-xs flex flex-wrap items-center justify-between gap-2 border-b bg-rose-950/80 border-rose-700 text-rose-200";
        secText.textContent = "❌ Izin kamera diblokir. Ketuk ikon gembok/setelan situs di bilah alamat browser lalu ubah izin Kamera menjadi 'Izinkan'.";
        btnPerm.classList.add("hidden");
        banner.classList.remove("hidden");
      } else {
        permEl.textContent = "Belum diizinkan";
        permEl.className = "font-bold mt-0.5 text-amber-300";
        if (window.isSecureContext) {
          banner.className = "px-4 py-2 text-xs flex flex-wrap items-center justify-between gap-2 border-b bg-amber-950/70 border-amber-700 text-amber-200";
          secText.textContent = "📷 Izin kamera belum aktif. Tekan tombol di samping untuk mengizinkan akses kamera sebelum bermain.";
          btnPerm.classList.remove("hidden");
          banner.classList.remove("hidden");
        }
      }
    }

    async function checkAndRequestCameraPermission() {
      const permEl = document.getElementById("statusCamPerm");
      try {
        const tempStream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "user" }, audio: false });
        tempStream.getTracks().forEach(t => t.stop());
        updateCamPermUI("granted");
        await populateCameraList();
      } catch (err) {
        if (err.name === "NotAllowedError" || err.name === "PermissionDeniedError") {
          updateCamPermUI("denied");
        } else {
          permEl.textContent = "Error: " + (err.name || "Kamera");
          permEl.className = "font-bold mt-0.5 text-rose-400";
        }
      }
    }

    // ====== UI MENU ======
    function switchModeTab(newMode) {
      mode = newMode;
      const tOn = document.getElementById("tabOnline");
      const tLoc = document.getElementById("tabLocal");
      if (mode === "online") {
        tOn.className = "py-2 rounded-lg text-xs sm:text-sm font-bold bg-amber-500 text-slate-900 transition";
        tLoc.className = "py-2 rounded-lg text-xs sm:text-sm font-bold text-slate-300 hover:text-white transition";
        document.getElementById("panelOnline").classList.remove("hidden");
        document.getElementById("panelLocal").classList.add("hidden");
      } else {
        tLoc.className = "py-2 rounded-lg text-xs sm:text-sm font-bold bg-emerald-500 text-slate-900 transition";
        tOn.className = "py-2 rounded-lg text-xs sm:text-sm font-bold text-slate-300 hover:text-white transition";
        document.getElementById("panelLocal").classList.remove("hidden");
        document.getElementById("panelOnline").classList.add("hidden");
      }
    }

    function selectLevel(level) {
      selectedLevel = level;
      document.querySelectorAll(".level-btn").forEach(btn => {
        btn.classList.remove("border-emerald-500", "border-amber-500", "border-rose-500", "bg-emerald-500/20", "bg-amber-500/20", "bg-rose-500/20");
        btn.classList.add("border-slate-600", "bg-slate-700/50");
      });
      const activeBtn = document.querySelector(`[data-level="${level}"]`);
      if (level === "easy") activeBtn.classList.add("border-emerald-500", "bg-emerald-500/20");
      if (level === "medium") activeBtn.classList.add("border-amber-500", "bg-amber-500/20");
      if (level === "hard") activeBtn.classList.add("border-rose-500", "bg-rose-500/20");
    }

    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function generateRoomCode() {
      const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
      let code = "";
      for (let i = 0; i < 4; i++) code += chars[Math.floor(Math.random() * chars.length)];
      return code;
    }

    function copyRoomCode() {
      const code = document.getElementById("lobbyRoomCode").textContent;
      navigator.clipboard?.writeText(code);
      alert("Kode Room disalin: " + code);
    }

    // ====== LOGIKA ONLINE (HOST) ======
    function createOnlineRoom() {
      myName = document.getElementById("onlineName").value.trim() || "Host";
      const code = generateRoomCode();
      const peerId = "EMOJI-" + code;
      setOnlineStatus("Membuat room online...");

      isHost = true;
      peer = new Peer(peerId);

      peer.on("open", (id) => {
        myId = id;
        players[myId] = { id: myId, name: myName, score: 0, motion: 0 };

        document.getElementById("lobbyRoomCode").textContent = code;
        document.getElementById("roomBadge").textContent = "ROOM: " + code;
        document.getElementById("roomBadge").classList.remove("hidden");
        document.getElementById("btnReset").classList.remove("hidden");

        document.getElementById("screenMenu").classList.add("hidden");
        document.getElementById("screenLobby").classList.remove("hidden");
        document.getElementById("btnHostStart").classList.remove("hidden");
        document.getElementById("lobbyWaitText").classList.add("hidden");
        updateLobbyUI();
      });

      peer.on("connection", (conn) => {
        conn.on("data", (data) => handleHostData(conn, data));
        conn.on("close", () => {
          delete players[conn.peer];
          delete clientConns[conn.peer];
          broadcast({ type: "PLAYERS_UPDATE", players });
          updateLobbyUI();
          updateOnlineScoreboard();
        });
      });

      peer.on("error", (err) => setOnlineStatus("Gagal membuat room: " + err.type));
    }

    function handleHostData(conn, data) {
      if (data.type === "JOIN") {
        clientConns[conn.peer] = conn;
        players[conn.peer] = { id: conn.peer, name: data.name, score: 0, motion: 0 };
        updateLobbyUI();
        broadcast({ type: "PLAYERS_UPDATE", players });
      } else if (data.type === "MOTION") {
        if (players[conn.peer]) players[conn.peer].motion = data.motion;
      }
    }

    function broadcast(msg) {
      Object.values(clientConns).forEach(c => { if (c.open) c.send(msg); });
    }

    function hostStartOnlineGame() {
      currentQuestions = shuffleArray(QUESTIONS);
      currentIndex = 0;
      Object.values(players).forEach(p => { p.score = 0; p.motion = 0; });

      broadcast({ type: "START_GAME", level: selectedLevel, questions: currentQuestions, players });
      enterOnlineGameScreen();
      loadOnlineQuestion(0);
    }

    function hostJudgeOnline(winnerId) {
      if (!roundActive) return;
      roundActive = false;
      clearInterval(timer);

      Object.values(players).forEach(p => {
        if (p.id === winnerId) p.score += 10;
        else p.score -= 5;
      });

      const winnerName = players[winnerId]?.name || "Pemain";
      broadcast({ type: "ROUND_RESULT", winnerName, players });
      showOnlineRoundResult(winnerName);
    }

    function autoJudgeOnline() {
      if (!roundActive) return;
      const list = Object.values(players);
      if (list.length === 0) return;
      list.sort((a, b) => b.motion - a.motion);
      hostJudgeOnline(list[0].id);
    }

    // ====== LOGIKA ONLINE (PEMAIN) ======
    function joinOnlineRoom() {
      const rawCode = document.getElementById("joinCodeInput").value.trim().toUpperCase();
      if (!rawCode) return setOnlineStatus("Masukkan kode room terlebih dahulu!");
      myName = document.getElementById("onlineName").value.trim() || "Pemain";
      setOnlineStatus("Menghubungkan ke room " + rawCode + "...");

      isHost = false;
      peer = new Peer();

      peer.on("open", (id) => {
        myId = id;
        hostConn = peer.connect("EMOJI-" + rawCode);

        hostConn.on("open", () => {
          hostConn.send({ type: "JOIN", name: myName });
          document.getElementById("lobbyRoomCode").textContent = rawCode;
          document.getElementById("roomBadge").textContent = "ROOM: " + rawCode;
          document.getElementById("roomBadge").classList.remove("hidden");
          document.getElementById("btnReset").classList.remove("hidden");
          document.getElementById("screenMenu").classList.add("hidden");
          document.getElementById("screenLobby").classList.remove("hidden");
        });

        hostConn.on("data", (data) => handleClientData(data));
        hostConn.on("error", () => setOnlineStatus("Gagal terhubung ke room."));
      });

      peer.on("error", () => setOnlineStatus("Room tidak ditemukan atau jaringan bermasalah."));
    }

    function handleClientData(data) {
      if (data.type === "PLAYERS_UPDATE") {
        players = data.players;
        updateLobbyUI();
        updateOnlineScoreboard();
      } else if (data.type === "START_GAME") {
        selectedLevel = data.level;
        currentQuestions = data.questions;
        players = data.players;
        currentIndex = 0;
        enterOnlineGameScreen();
        loadOnlineQuestion(0);
      } else if (data.type === "NEXT_QUESTION") {
        loadOnlineQuestion(data.index);
      } else if (data.type === "ROUND_RESULT") {
        players = data.players;
        roundActive = false;
        clearInterval(timer);
        showOnlineRoundResult(data.winnerName);
      } else if (data.type === "FINISH_GAME") {
        players = data.players;
        showFinalOnlineResult();
      }
    }

    function setOnlineStatus(msg) {
      document.getElementById("onlineStatus").textContent = msg;
    }

    function updateLobbyUI() {
      const list = Object.values(players);
      document.getElementById("lobbyCount").textContent = list.length;
      const ul = document.getElementById("lobbyPlayerList");
      ul.innerHTML = "";
      list.forEach(p => {
        const li = document.createElement("li");
        li.className = "flex items-center justify-between bg-slate-800 px-3 py-1.5 rounded-lg";
        li.innerHTML = `<span>${p.name}${p.id === myId ? " (Kamu)" : ""}</span><span class="text-[10px] text-emerald-400">Online</span>`;
        ul.appendChild(li);
      });
    }

    async function enterOnlineGameScreen() {
      document.getElementById("badgeLevel").textContent = selectedLevel.toUpperCase();
      document.getElementById("badgeLevel").classList.remove("hidden");
      document.getElementById("screenLobby").classList.add("hidden");
      document.getElementById("screenGame").classList.remove("hidden");
      document.getElementById("onlineOverlay").classList.remove("hidden");
      document.getElementById("localOverlay").classList.add("hidden");
      document.getElementById("localControls").classList.add("hidden");

      if (isHost) {
        document.getElementById("hostOnlineControls").classList.remove("hidden");
        renderHostJudgeButtons();
      }
      updateOnlineScoreboard();
      await initCamera();
    }

    function renderHostJudgeButtons() {
      const box = document.getElementById("hostJudgeButtons");
      box.innerHTML = "";
      Object.values(players).forEach(p => {
        const btn = document.createElement("button");
        btn.className = "px-3 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-xs font-bold";
        btn.textContent = `🏆 ${p.name} Menang`;
        btn.onclick = () => hostJudgeOnline(p.id);
        box.appendChild(btn);
      });
      const autoBtn = document.createElement("button");
      autoBtn.className = "px-3 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-900 text-xs font-extrabold";
      autoBtn.textContent = "⚡ Nilai Otomatis";
      autoBtn.onclick = () => autoJudgeOnline();
      box.appendChild(autoBtn);
    }

    function updateOnlineScoreboard() {
      const board = document.getElementById("liveScoreboard");
      if (!board) return;
      board.innerHTML = "";
      const sorted = Object.values(players).sort((a, b) => b.score - a.score);
      sorted.forEach((p, idx) => {
        const tag = document.createElement("span");
        tag.className = "px-2 py-1 rounded-lg bg-slate-800 border border-slate-600 font-bold " + (p.id === myId ? "text-amber-400 border-amber-500" : "text-white");
        tag.textContent = `${idx + 1}. ${p.name}: ${p.score}`;
        board.appendChild(tag);
      });
      if (players[myId]) {
        document.getElementById("myOnlineBadge").textContent = `${players[myId].name}: ${players[myId].score} Poin`;
      }
    }

    function loadOnlineQuestion(index) {
      currentIndex = index;
      const q = currentQuestions[currentIndex];
      document.getElementById("qNumber").textContent = currentIndex + 1;
      document.getElementById("qEmoji").textContent = q.emoji;
      document.getElementById("qTitle").textContent = q.title;
      document.getElementById("qHint").textContent = q.hint;

      const catEl = document.getElementById("qCategory");
      catEl.textContent = q.cat;
      catEl.className = q.cat === "Lokomotor"
        ? "text-xs font-bold px-2.5 py-1 rounded-lg bg-sky-500/20 text-sky-300 border border-sky-500/40"
        : "text-xs font-bold px-2.5 py-1 rounded-lg bg-purple-500/20 text-purple-300 border border-purple-500/40";

      document.getElementById("roundOverlay").classList.add("hidden");
      myMotion = 0;
      if (isHost) Object.values(players).forEach(p => p.motion = 0);
      document.getElementById("myMotionPct").textContent = "0%";

      timeLeft = levelTime[selectedLevel];
      document.getElementById("timerDisplay").textContent = timeLeft;
      roundActive = true;

      clearInterval(timer);
      timer = setInterval(() => {
        timeLeft--;
        document.getElementById("timerDisplay").textContent = Math.max(0, timeLeft);
        if (timeLeft <= 0) {
          clearInterval(timer);
          if (isHost) autoJudgeOnline();
        }
      }, 1000);
    }

    function showOnlineRoundResult(winnerName) {
      updateOnlineScoreboard();
      document.getElementById("roundWinnerText").textContent = `🎉 ${winnerName} Menang!`;
      document.getElementById("roundDetailText").textContent = `${winnerName} (+10 poin) | Pemain lain (-5 poin)`;
      document.getElementById("roundOverlay").classList.remove("hidden");

      const btn = document.getElementById("btnNextQuestion");
      const waitTxt = document.getElementById("waitNextText");
      if (isHost) { btn.classList.remove("hidden"); waitTxt.classList.add("hidden"); }
      else { btn.classList.add("hidden"); waitTxt.classList.remove("hidden"); }
    }

    function triggerNextQuestion() {
      if (mode === "local") return nextLocalQuestion();
      if (!isHost) return;
      currentIndex++;
      if (currentIndex >= currentQuestions.length) {
        broadcast({ type: "FINISH_GAME", players });
        showFinalOnlineResult();
      } else {
        broadcast({ type: "NEXT_QUESTION", index: currentIndex });
        loadOnlineQuestion(currentIndex);
      }
    }

    function showFinalOnlineResult() {
      clearInterval(timer);
      clearInterval(motionInterval);
      stopCamera();

      document.getElementById("screenGame").classList.add("hidden");
      document.getElementById("screenResult").classList.remove("hidden");

      const sorted = Object.values(players).sort((a, b) => b.score - a.score);
      document.getElementById("finalWinnerLabel").textContent = `Juara 1: ${sorted[0]?.name || "-"} 🥇`;

      const lb = document.getElementById("finalLeaderboard");
      lb.innerHTML = "";
      sorted.forEach((p, i) => {
        const div = document.createElement("div");
        div.className = "flex items-center justify-between bg-slate-900 border border-slate-700 px-4 py-2.5 rounded-xl";
        div.innerHTML = `<span class="font-bold">#${i + 1} ${p.name}</span><span class="font-black text-amber-400">${p.score} Poin</span>`;
        lb.appendChild(div);
      });
    }

    // ====== LOGIKA LOKAL (1 HP / KAMERA PID) ======
    async function startLocalGame() {
      nameP1 = document.getElementById("inputP1").value.trim() || "Pemain 1";
      nameP2 = document.getElementById("inputP2").value.trim() || "Pemain 2";
      document.getElementById("nameP1").textContent = nameP1;
      document.getElementById("nameP2").textContent = nameP2;

      scoreP1 = 0; scoreP2 = 0; currentIndex = 0;
      currentQuestions = shuffleArray(QUESTIONS);

      document.getElementById("badgeLevel").textContent = selectedLevel.toUpperCase();
      document.getElementById("badgeLevel").classList.remove("hidden");
      document.getElementById("btnReset").classList.remove("hidden");

      document.getElementById("screenMenu").classList.add("hidden");
      document.getElementById("screenGame").classList.remove("hidden");
      document.getElementById("localOverlay").classList.remove("hidden");
      document.getElementById("localControls").classList.remove("hidden");
      document.getElementById("onlineOverlay").classList.add("hidden");
      document.getElementById("hostOnlineControls").classList.add("hidden");

      await initCamera();
      loadLocalQuestion();
    }

    function loadLocalQuestion() {
      const q = currentQuestions[currentIndex];
      document.getElementById("qNumber").textContent = currentIndex + 1;
      document.getElementById("qEmoji").textContent = q.emoji;
      document.getElementById("qTitle").textContent = q.title;
      document.getElementById("qHint").textContent = q.hint;

      const catEl = document.getElementById("qCategory");
      catEl.textContent = q.cat;
      catEl.className = q.cat === "Lokomotor"
        ? "text-xs font-bold px-2.5 py-1 rounded-lg bg-sky-500/20 text-sky-300 border border-sky-500/40"
        : "text-xs font-bold px-2.5 py-1 rounded-lg bg-purple-500/20 text-purple-300 border border-purple-500/40";

      document.getElementById("roundOverlay").classList.add("hidden");
      motionP1 = 0; motionP2 = 0;
      document.getElementById("pctP1").textContent = "0%";
      document.getElementById("pctP2").textContent = "0%";

      timeLeft = levelTime[selectedLevel];
      document.getElementById("timerDisplay").textContent = timeLeft;
      roundActive = true;

      clearInterval(timer);
      timer = setInterval(() => {
        timeLeft--;
        document.getElementById("timerDisplay").textContent = Math.max(0, timeLeft);
        if (timeLeft <= 0) {
          clearInterval(timer);
          autoJudgeLocal();
        }
      }, 1000);
    }

    function autoJudgeLocal() {
      if (!roundActive) return;
      judgeLocalRound(motionP1 >= motionP2 ? 1 : 2);
    }

    function judgeLocalRound(winner) {
      if (!roundActive) return;
      roundActive = false;
      clearInterval(timer);

      let wName, lName;
      if (winner === 1) { scoreP1 += 10; scoreP2 -= 5; wName = nameP1; lName = nameP2; }
      else { scoreP2 += 10; scoreP1 -= 5; wName = nameP2; lName = nameP1; }
      document.getElementById("scoreP1").textContent = scoreP1;
      document.getElementById("scoreP2").textContent = scoreP2;

      document.getElementById("roundWinnerText").textContent = `🎉 ${wName} Menang!`;
      document.getElementById("roundDetailText").textContent = `${wName} (+10 poin) | ${lName} (-5 poin)`;
      document.getElementById("btnNextQuestion").classList.remove("hidden");
      document.getElementById("waitNextText").classList.add("hidden");
      document.getElementById("roundOverlay").classList.remove("hidden");
    }

    function nextLocalQuestion() {
      currentIndex++;
      if (currentIndex >= currentQuestions.length) {
        clearInterval(timer);
        stopCamera();
        document.getElementById("screenGame").classList.add("hidden");
        document.getElementById("screenResult").classList.remove("hidden");

        const lb = document.getElementById("finalLeaderboard");
        lb.innerHTML = `
          <div class="flex justify-between bg-slate-900 border border-sky-500/50 px-4 py-3 rounded-xl">
            <span class="font-bold text-sky-400">${nameP1}</span><span class="font-black text-white">${scoreP1} Poin</span>
          </div>
          <div class="flex justify-between bg-slate-900 border border-pink-500/50 px-4 py-3 rounded-xl">
            <span class="font-bold text-pink-400">${nameP2}</span><span class="font-black text-white">${scoreP2} Poin</span>
          </div>`;
        document.getElementById("finalWinnerLabel").textContent =
          scoreP1 > scoreP2 ? `Pemenang: ${nameP1}! 🥇` :
          scoreP2 > scoreP1 ? `Pemenang: ${nameP2}! 🥇` : "Hasil Seri! 🤝";
      } else {
        loadLocalQuestion();
      }
    }

    // ====== KAMERA HP DEPAN, BELAKANG & KAMERA PID ======
    async function populateCameraList() {
      if (!navigator.mediaDevices?.enumerateDevices) return;
      try {
        const devices = await navigator.mediaDevices.enumerateDevices();
        const videoDevices = devices.filter(d => d.kind === "videoinput");
        const select = document.getElementById("cameraSelect");
        const currentVal = select.value;

        select.innerHTML = `
          <option value="user">Kamera HP Depan</option>
          <option value="environment">Kamera HP Belakang</option>
        `;
        videoDevices.forEach((dev, i) => {
          const opt = document.createElement("option");
          opt.value = dev.deviceId;
          opt.textContent = dev.label || `Kamera PID / Eksternal ${i + 1}`;
          select.appendChild(opt);
        });
        if ([...select.options].some(o => o.value === currentVal)) {
          select.value = currentVal;
        }
      } catch (e) {}
    }

    async function initCamera() {
      stopCamera();
      const video = document.getElementById("cameraFeed");
      const warn = document.getElementById("camWarning");
      const warnTitle = document.getElementById("camWarningTitle");
      const warnDesc = document.getElementById("camWarningDesc");

      if (!window.isSecureContext) {
        warnTitle.textContent = "Koneksi Belum HTTPS!";
        warnDesc.innerHTML = "Browser HP memblokir kamera di luar HTTPS. Unggah file <b>index.html</b> ini ke <b>GitHub Pages / Netlify / Vercel</b> agar berjalan via HTTPS.";
        warn.classList.remove("hidden");
        return;
      }

      const videoConstraints = selectedDeviceId
        ? { deviceId: { exact: selectedDeviceId }, width: { ideal: 640 }, height: { ideal: 360 } }
        : { facingMode: facingMode, width: { ideal: 640 }, height: { ideal: 360 } };

      try {
        stream = await navigator.mediaDevices.getUserMedia({ video: videoConstraints, audio: false });
        video.srcObject = stream;
        applyMirror();
        warn.classList.add("hidden");
        updateCamPermUI("granted");
        await populateCameraList();
        startMotionTracking();
      } catch (e) {
        if (e.name === "NotAllowedError" || e.name === "PermissionDeniedError") {
          warnTitle.textContent = "Izin Kamera Ditolak!";
          warnDesc.textContent = "Ketuk ikon gembok / setelan di bilah alamat browser HP lalu ubah izin Kamera menjadi Izinkan.";
          updateCamPermUI("denied");
        } else {
          warnTitle.textContent = "Kamera Tidak Ditemukan";
          warnDesc.textContent = "Pastikan Kamera HP atau Kamera PID sudah terhubung dan tidak sedang dipakai aplikasi lain.";
        }
        warn.classList.remove("hidden");
      }
    }

    function selectCameraDevice(val) {
      if (val === "user" || val === "environment") {
        selectedDeviceId = null;
        facingMode = val;
        isMirrored = (val === "user");
      } else {
        selectedDeviceId = val;
        isMirrored = false;
      }
      initCamera();
    }

    function toggleMirror() {
      isMirrored = !isMirrored;
      applyMirror();
    }

    function applyMirror() {
      const video = document.getElementById("cameraFeed");
      const btn = document.getElementById("btnMirror");
      if (isMirrored) {
        video.classList.add("mirror-video");
        btn.textContent = "🪞 Cermin: ON";
      } else {
        video.classList.remove("mirror-video");
        btn.textContent = "🪞 Cermin: OFF";
      }
    }

    function stopCamera() {
      if (stream) {
        stream.getTracks().forEach(t => t.stop());
        stream = null;
      }
      clearInterval(motionInterval);
    }

    async function switchCamera() {
      selectedDeviceId = null;
      facingMode = facingMode === "user" ? "environment" : "user";
      isMirrored = (facingMode === "user");
      document.getElementById("cameraSelect").value = facingMode;
      await initCamera();
    }

    function startMotionTracking() {
      clearInterval(motionInterval);
      const video = document.getElementById("cameraFeed");
      const canvas = document.getElementById("motionCanvas");
      const ctx = canvas.getContext("2d", { willReadFrequently: true });
      prevFrame = null;

      motionInterval = setInterval(() => {
        if (!roundActive || video.readyState < 2) return;
        ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
        const frame = ctx.getImageData(0, 0, canvas.width, canvas.height).data;

        if (prevFrame) {
          let diffLeft = 0, diffRight = 0;
          const halfW = canvas.width / 2;

          for (let y = 0; y < canvas.height; y += 2) {
            for (let x = 0; x < canvas.width; x += 2) {
              const i = (y * canvas.width + x) * 4;
              const diff = Math.abs(frame[i] - prevFrame[i]) +
                           Math.abs(frame[i + 1] - prevFrame[i + 1]) +
                           Math.abs(frame[i + 2] - prevFrame[i + 2]);
              if (diff > 45) {
                if (isMirrored) {
                  if (x >= halfW) diffLeft++; else diffRight++;
                } else {
                  if (x < halfW) diffLeft++; else diffRight++;
                }
              }
            }
          }

          if (mode === "local") {
            motionP1 += diffLeft;
            motionP2 += diffRight;
            const maxVal = Math.max(motionP1, motionP2, 100);
            document.getElementById("pctP1").textContent = Math.min(99, Math.round((motionP1 / maxVal) * 95)) + "%";
            document.getElementById("pctP2").textContent = Math.min(99, Math.round((motionP2 / maxVal) * 95)) + "%";
          } else {
            myMotion += (diffLeft + diffRight);
            const pct = Math.min(99, Math.round((myMotion / 800) * 100));
            document.getElementById("myMotionPct").textContent = pct + "%";
            if (isHost && players[myId]) {
              players[myId].motion = myMotion;
            } else if (hostConn && hostConn.open) {
              hostConn.send({ type: "MOTION", motion: myMotion });
            }
          }
        }
        prevFrame = new Uint8ClampedArray(frame);
      }, 250);
    }
  </script>
</body>
</html>
