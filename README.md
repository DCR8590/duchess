[duchess_multiplayer_memory_card_game.html](https://github.com/user-attachments/files/36185048/duchess_multiplayer_memory_card_game.html)
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Duchess - Multiplayer Memory Card Game</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800;900&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    html, body {
      font-family: 'Inter', sans-serif;
      background-color: #060b19 !important;
      background:
        radial-gradient(circle at 50% -8%, rgba(245, 158, 11, 0.2), transparent 46%),
        radial-gradient(circle at 18% 18%, rgba(16, 185, 129, 0.12), transparent 40%),
        radial-gradient(circle at 82% 22%, rgba(59, 130, 246, 0.12), transparent 42%),
        radial-gradient(circle at 50% 35%, #162447 0%, #091024 62%, #040711 100%) !important;
      color: #f8fafc !important;
      min-height: 100vh;
      overflow-x: hidden;
    }
    .font-display {
      font-family: 'Cinzel', serif;
    }
    .royal-panel {
      background:
        linear-gradient(165deg, rgba(15, 23, 42, 0.92) 0%, rgba(7, 12, 26, 0.96) 100%);
      border: 1px solid rgba(251, 191, 36, 0.24);
      box-shadow:
        0 18px 40px rgba(0, 0, 0, 0.55),
        inset 0 1px 0 rgba(255, 255, 255, 0.08);
    }
    .table-rail {
      background:
        linear-gradient(145deg, #5c2406 0%, #2f1305 46%, #170802 100%);
      border: 2px solid rgba(251, 191, 36, 0.52);
      box-shadow:
        0 0 0 1px rgba(120, 53, 15, 0.65),
        inset 0 2px 1px rgba(254, 243, 199, 0.28),
        inset 0 -6px 16px rgba(0, 0, 0, 0.78),
        0 28px 64px rgba(0, 0, 0, 0.78);
    }
    .felt-surface {
      background:
        radial-gradient(circle at 50% 38%, rgba(52, 211, 153, 0.28), transparent 56%),
        radial-gradient(circle at 50% 50%, rgba(6, 95, 70, 0.72) 0%, rgba(4, 47, 46, 0.96) 100%);
      box-shadow:
        inset 0 0 0 2px rgba(251, 191, 36, 0.36),
        inset 0 0 0 8px rgba(6, 78, 59, 0.68),
        inset 0 16px 38px rgba(0, 0, 0, 0.6);
    }
    .playing-card {
      background:
        linear-gradient(155deg, #ffffff 0%, #f8fafc 68%, #e2e8f0 100%);
      color: #0f172a;
      border: 1px solid #cbd5e1;
      box-shadow:
        0 12px 22px rgba(0, 0, 0, 0.48),
        0 2px 0 rgba(255, 255, 255, 0.95) inset;
      user-select: none;
    }
    .playing-card.red {
      color: #dc2626;
    }
    .card-back {
      background:
        radial-gradient(circle at center, rgba(251, 191, 36, 0.42) 0%, rgba(251, 191, 36, 0.1) 36%, transparent 68%),
        repeating-linear-gradient(45deg, rgba(251, 191, 36, 0.16) 0px, rgba(251, 191, 36, 0.16) 2px, transparent 2px, transparent 8px),
        repeating-linear-gradient(-45deg, rgba(251, 191, 36, 0.16) 0px, rgba(251, 191, 36, 0.16) 2px, transparent 2px, transparent 8px),
        linear-gradient(155deg, #1d4ed8 0%, #1e3a8a 52%, #0f172a 100%);
      border: 2px solid #f8fafc;
      box-shadow:
        0 12px 22px rgba(0, 0, 0, 0.52),
        inset 0 0 0 2px rgba(251, 191, 36, 0.5);
    }
    .pip-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(5, 1fr);
      align-items: center;
      justify-items: center;
      width: 100%;
      height: 100%;
      line-height: 1;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">
  <!-- Top Header Bar -->
  <header class="w-full border-b border-amber-300/15 bg-slate-950/75 backdrop-blur-md px-3 sm:px-6 py-3 shadow-lg">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-amber-400/25 to-amber-600/10 border border-amber-300/40 flex items-center justify-center text-amber-300 font-display font-bold text-xl shadow-inner">
          ♛
        </div>
        <div>
          <div class="flex items-center gap-2.5 flex-wrap">
            <h1 class="font-display text-xl sm:text-2xl font-extrabold tracking-wide text-amber-100">DUCHESS</h1>
            <span id="roomCodeBadge" class="text-xs font-mono px-2.5 py-0.5 rounded-full bg-white/10 text-slate-200 border border-white/15">TABLE #DUCH1</span>
            <span id="roundStatusBadge" class="text-xs px-2.5 py-0.5 rounded-full bg-amber-500/20 text-amber-200 border border-amber-300/35 font-semibold">Round 1</span>
          </div>
          <p class="text-xs text-slate-300">Keep low cards (K = 0, A = 1, 2–10 = face, J/Q = 10). Call <strong class="text-amber-300">Duchess</strong> for one final round—or empty your hand!</p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <a id="btnMainPageLink" href="#main-menu" class="px-3.5 py-2 rounded-xl bg-white/10 hover:bg-white/15 border border-white/15 text-amber-100 text-xs font-semibold transition inline-flex items-center">
          Main Page
        </a>
        <button id="btnCopyRoomCode" type="button" class="px-3.5 py-2 rounded-xl bg-amber-500/20 hover:bg-amber-500/30 border border-amber-300/40 text-amber-200 text-xs font-semibold transition">
          Copy Code
        </button>
        <button id="btnCopyInviteLink" type="button" class="hidden px-3.5 py-2 rounded-xl bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-300/40 text-emerald-100 text-xs font-semibold transition">
          Copy Invite Link
        </button>
        <button id="btnHostWebsite" type="button" class="px-3.5 py-2 rounded-xl bg-sky-500/20 hover:bg-sky-500/30 border border-sky-300/40 text-sky-100 text-xs font-semibold transition">
          Publish Site
        </button>
        <button id="btnRules" class="px-3.5 py-2 rounded-xl bg-white/10 hover:bg-white/15 border border-white/15 text-xs font-semibold transition">
          Rules
        </button>
        <button id="btnToggleAdmin" class="px-3.5 py-2 rounded-xl bg-amber-500/20 hover:bg-amber-500/30 border border-amber-300/40 text-amber-200 text-xs font-semibold transition">
          Host Admin
        </button>
        <button id="btnNewMatch" class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-emerald-500/30 to-teal-500/25 hover:from-emerald-500/40 hover:to-teal-500/35 border border-emerald-300/45 text-emerald-100 text-xs font-semibold shadow transition">
          Room Menu
        </button>
      </div>
    </div>
  </header>

  <!-- Main Table & Side Panel -->
  <main class="flex-1 w-full max-w-7xl mx-auto px-3 sm:px-6 py-4 grid grid-cols-1 lg:grid-cols-12 gap-4 items-start">
    <!-- Overhead Bird's-Eye Card Table Arena -->
    <section class="lg:col-span-8 table-rail rounded-3xl p-3 sm:p-4">
      <div class="felt-surface rounded-2xl p-3.5 sm:p-6 flex flex-col justify-between gap-5 min-h-[550px]">
        <!-- Opponents Row -->
        <div>
          <div class="flex items-center justify-between gap-2 mb-2.5 flex-wrap">
            <div class="flex items-center gap-2">
              <span class="text-[11px] uppercase tracking-wider font-semibold text-amber-200/85">Seated Around the Table</span>
              <span id="tableRoomCodePill" class="text-[11px] font-mono font-bold px-2.5 py-0.5 rounded-full bg-slate-950/80 text-amber-200 border border-amber-300/40">Code: DUCH1</span>
            </div>
            <span id="turnBannerText" class="text-xs font-semibold px-3.5 py-1 rounded-full bg-slate-950/75 text-amber-200 border border-amber-300/35 shadow">Waiting...</span>
          </div>
          <div id="opponentsContainer" class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-3 gap-2.5"></div>
        </div>

        <!-- Center Piles & Action Prompt -->
        <div class="flex flex-col md:flex-row items-center justify-center gap-6 sm:gap-10 py-3.5 px-3 rounded-2xl bg-slate-950/20 border-y border-amber-200/20">
          <!-- Draw Pile -->
          <div class="flex flex-col items-center gap-1.5">
            <button id="drawPileBtn" type="button" class="relative w-20 h-28 sm:w-24 sm:h-32 rounded-xl card-back transition transform hover:-translate-y-1.5 focus:outline-none focus:ring-2 focus:ring-amber-300">
              <span class="sr-only">Draw Card</span>
            </button>
            <span id="drawPileCount" class="text-xs font-semibold text-emerald-100/95">Deck: 0</span>
          </div>

          <!-- Active Action Status & Drawn Card Slot -->
          <div class="flex flex-col items-center gap-2 text-center max-w-xs">
            <div id="drawnCardDisplay" class="min-h-[128px] flex items-center justify-center"></div>
            <p id="actionPromptText" class="text-xs text-amber-100/95 font-medium leading-relaxed"></p>
            <div class="flex flex-wrap items-center justify-center gap-2 pt-1">
              <button id="btnDiscardDrawn" type="button" class="hidden px-3.5 py-1.5 rounded-xl bg-rose-500/90 hover:bg-rose-500 text-white text-xs font-semibold shadow transition">
                Discard Drawn Card
              </button>
              <button id="btnEndTurn" type="button" class="hidden px-3.5 py-1.5 rounded-xl bg-sky-500/90 hover:bg-sky-400 text-white text-xs font-bold shadow transition">
                End Turn
              </button>
              <button id="btnCallDuchess" type="button" class="px-4 py-1.5 rounded-xl bg-gradient-to-b from-amber-300 to-amber-500 hover:from-amber-200 hover:to-amber-400 text-slate-950 text-xs font-extrabold shadow-lg transition">
                Call Duchess!
              </button>
              <button id="btnCancelSpecial" type="button" class="hidden px-3.5 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-white text-xs font-semibold transition">
                Skip / Done
              </button>
            </div>
          </div>

          <!-- Discard Pile -->
          <div class="flex flex-col items-center gap-1.5">
            <div id="discardPileVisual" class="relative w-20 h-28 sm:w-24 sm:h-32 rounded-xl border border-dashed border-amber-200/40 bg-black/25 flex items-center justify-center"></div>
            <span id="discardPileCount" class="text-xs font-semibold text-emerald-100/95">Discard: 0</span>
          </div>
        </div>

        <!-- Local Player Hand & Memory Radar -->
        <div class="space-y-2.5">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <span class="text-xs font-bold uppercase tracking-wider text-amber-200">Your Hand</span>
              <span id="myCardCountBadge" class="text-[11px] px-2.5 py-0.5 rounded-full bg-slate-950/70 text-emerald-200 border border-white/10">0 cards</span>
            </div>
            <div id="slotRadarBar" class="flex items-center gap-1.5 text-[11px]"></div>
          </div>

          <div id="playerHandContainer" class="flex flex-wrap items-center justify-center gap-3 min-h-[144px] p-3.5 rounded-2xl bg-slate-950/45 border border-amber-200/15 shadow-inner"></div>
          <p class="text-[11px] text-emerald-100/75 text-center">
            Tip: Use the left/right arrows under a card to reorder your hand anytime. Click a matching card in your hand when a card is on the discard pile to match!
          </p>
        </div>
      </div>
    </section>

    <!-- Right Sidebar: Host Admin + Live Log -->
    <aside class="lg:col-span-4 space-y-4">
      <!-- Host Admin Control Panel -->
      <div id="adminPanel" class="hidden royal-panel rounded-2xl p-4 space-y-3">
        <div class="flex items-center justify-between">
          <h2 class="font-display text-sm font-bold text-amber-200 tracking-wide">HOST ADMIN CONTROLS</h2>
          <span class="text-[10px] uppercase px-2 py-0.5 rounded-full bg-amber-400/15 text-amber-200 border border-amber-300/30">Host</span>
        </div>

        <div class="grid grid-cols-2 gap-2 text-xs">
          <div>
            <label for="adminTargetPlayer" class="block text-[11px] text-slate-300 mb-1">Target Player</label>
            <select id="adminTargetPlayer" class="w-full rounded-lg bg-slate-900 border border-white/15 px-2 py-1.5 text-white"></select>
          </div>
          <div>
            <label for="adminCardSelect" class="block text-[11px] text-slate-300 mb-1">Choose Card</label>
            <select id="adminCardSelect" class="w-full rounded-lg bg-slate-900 border border-white/15 px-2 py-1.5 text-white"></select>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-2 text-xs">
          <button id="adminAddCardBtn" type="button" class="py-1.5 px-2.5 rounded-lg bg-emerald-500/25 hover:bg-emerald-500/35 border border-emerald-300/35 text-emerald-100 font-semibold">
            + Add to Hand
          </button>
          <button id="adminRemoveCardBtn" type="button" class="py-1.5 px-2.5 rounded-lg bg-rose-500/25 hover:bg-rose-500/35 border border-rose-300/35 text-rose-100 font-semibold">
            - Remove Top/Last
          </button>
          <button id="adminSetStarterBtn" type="button" class="py-1.5 px-2.5 rounded-lg bg-sky-500/25 hover:bg-sky-500/35 border border-sky-300/35 text-sky-100 font-semibold">
            Give Turn Now
          </button>
          <button id="adminPushDiscardBtn" type="button" class="py-1.5 px-2.5 rounded-lg bg-amber-500/25 hover:bg-amber-500/35 border border-amber-300/35 text-amber-100 font-semibold">
            Set Discard Card
          </button>
          <button id="adminGrantQueenBtn" type="button" class="py-1.5 px-2.5 rounded-lg bg-purple-500/25 hover:bg-purple-500/35 border border-purple-300/35 text-purple-100 font-semibold">
            +1 Queen Peek
          </button>
          <button id="adminGrantJackBtn" type="button" class="py-1.5 px-2.5 rounded-lg bg-indigo-500/25 hover:bg-indigo-500/35 border border-indigo-300/35 text-indigo-100 font-semibold">
            +1 Jack Swap
          </button>
          <button id="adminPeekCardBtn" type="button" class="col-span-2 py-1.5 px-2.5 rounded-lg bg-cyan-500/25 hover:bg-cyan-500/35 border border-cyan-300/35 text-cyan-100 font-semibold">
            👁 Admin Peek Card
          </button>
        </div>

        <div id="adminPeekPreview" class="hidden rounded-xl bg-slate-950/80 border border-cyan-300/30 p-2.5 flex items-center justify-between gap-2 text-xs">
          <div id="adminPeekCardVisual"></div>
          <div class="flex-1 min-w-0">
            <div id="adminPeekTitle" class="font-bold text-cyan-200 truncate"></div>
            <div id="adminPeekSubtext" class="text-[11px] text-slate-300"></div>
          </div>
          <button id="adminHidePeekBtn" type="button" class="px-2 py-1 rounded bg-white/10 hover:bg-white/20 text-[11px] text-white">
            Hide
          </button>
        </div>

        <div class="flex items-center justify-between gap-2 pt-1 text-xs">
          <button id="adminUnlockMatchBtn" type="button" class="flex-1 py-1.5 px-2.5 rounded-lg bg-white/10 hover:bg-white/15 border border-white/15 text-amber-200 font-semibold">
            Toggle Match Lock
          </button>
          <button id="adminResetDrawBtn" type="button" class="flex-1 py-1.5 px-2.5 rounded-lg bg-white/10 hover:bg-white/15 border border-white/15 text-emerald-200 font-semibold">
            Reset Draw Step
          </button>
        </div>
      </div>

      <!-- Table Activity Log -->
      <div class="royal-panel rounded-2xl p-4 space-y-2.5">
        <div class="flex items-center justify-between">
          <h2 class="font-display text-sm font-bold text-amber-200 tracking-wide">TABLE LOG</h2>
          <span class="text-[11px] text-slate-400">Live feed</span>
        </div>
        <div id="tableLogContainer" class="space-y-1.5 max-h-[380px] overflow-y-auto pr-1 text-xs text-slate-200"></div>
      </div>
    </aside>
  </main>

  <!-- Main Menu Modal -->
  <div id="mainMenuModal" class="hidden fixed inset-0 z-50 bg-slate-950/90 backdrop-blur-md flex items-center justify-center p-4">
    <div class="w-full max-w-md rounded-2xl royal-panel border-amber-300/40 p-6 space-y-5 shadow-2xl">
      <!-- Step 1: Main Title Screen (Local vs Online) -->
      <div id="titleModeStep" class="space-y-5">
        <div class="text-center space-y-1.5">
          <div class="mx-auto w-12 h-12 rounded-2xl bg-amber-400/15 border border-amber-300/40 flex items-center justify-center text-amber-300 font-display text-2xl font-bold">
            ♛
          </div>
          <span class="block text-[11px] uppercase tracking-[0.22em] text-amber-300 font-semibold">Royal Memory Card Salon</span>
          <h2 class="font-display text-3xl font-extrabold text-amber-100 tracking-wide">DUCHESS</h2>
          <p class="text-xs text-slate-300">Choose how you want to play before sitting at the table.</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <button id="btnSelectLocalMode" type="button" class="group rounded-2xl p-4 text-left border border-amber-300/45 bg-gradient-to-br from-amber-400/20 to-amber-600/10 hover:from-amber-400/30 hover:to-amber-500/20 transition shadow-lg">
            <div class="text-sm font-extrabold text-amber-100 group-hover:text-white">Local Table</div>
            <div class="text-[11px] text-slate-300 mt-1 leading-relaxed">Play on this device with AI bots and a custom room code.</div>
          </button>

          <button id="btnSelectOnlineMode" type="button" class="group rounded-2xl p-4 text-left border border-emerald-300/45 bg-gradient-to-br from-emerald-500/20 to-teal-600/10 hover:from-emerald-500/30 hover:to-teal-500/20 transition shadow-lg">
            <div class="text-sm font-extrabold text-emerald-100 group-hover:text-white">Online Lobby</div>
            <div class="text-[11px] text-slate-300 mt-1 leading-relaxed">Share a room code or invite link to play with friends—no bots required.</div>
          </button>
        </div>
      </div>

      <!-- Step 2: Room Code & Bots Configuration -->
      <div id="roomSetupStep" class="hidden space-y-5">
        <div class="flex items-start justify-between gap-2">
          <div>
            <span id="setupModeLabel" class="text-[10px] uppercase tracking-widest text-amber-300 font-bold">Local Table Setup</span>
            <h2 class="font-display text-2xl font-extrabold text-amber-100">ROOM &amp; BOTS</h2>
            <p id="setupModeDescription" class="text-xs text-slate-300">Pick your room code and choose how many bot opponents to seat.</p>
          </div>
          <button id="btnBackToTitleMode" type="button" class="px-2.5 py-1 rounded-lg bg-white/10 hover:bg-white/20 text-[11px] font-semibold text-slate-200 transition">
            ← Mode
          </button>
        </div>

        <div id="onlineNicknameRow" class="hidden space-y-1.5 text-xs">
          <label for="menuNicknameInput" class="block font-semibold text-emerald-200 uppercase tracking-wider text-[11px]">Your Player Name</label>
          <input id="menuNicknameInput" type="text" maxlength="16" value="You" placeholder="Enter your name" class="w-full rounded-xl bg-slate-950 border border-emerald-300/25 px-3 py-2 text-sm text-white focus:outline-none focus:border-emerald-400" />
        </div>

        <div class="space-y-1.5 text-xs">
          <label for="menuRoomInput" class="block font-semibold text-amber-200 uppercase tracking-wider text-[11px]">Room Code</label>
          <div class="flex gap-2">
            <input id="menuRoomInput" type="text" maxlength="10" value="DUCH1" class="flex-1 rounded-xl bg-slate-950 border border-white/15 px-3 py-2.5 font-mono uppercase text-sm text-white focus:outline-none focus:border-amber-400" />
            <button id="btnRandomRoomCode" type="button" class="px-3 py-2 rounded-xl bg-white/10 hover:bg-white/20 border border-white/15 text-amber-200 font-semibold transition">
              Random
            </button>
          </div>
        </div>

        <div class="space-y-1.5 text-xs">
          <span class="block font-semibold text-amber-200 uppercase tracking-wider text-[11px]">Bot Opponents</span>
          <div id="botSelectorGrid" class="grid grid-cols-4 gap-2">
            <button type="button" data-bots="1" class="menu-bot-btn py-2.5 rounded-xl border border-white/15 bg-white/5 hover:bg-white/10 text-slate-200 font-bold transition">1</button>
            <button type="button" data-bots="2" class="menu-bot-btn py-2.5 rounded-xl border border-amber-400 bg-amber-400/20 text-amber-200 font-bold transition">2</button>
            <button type="button" data-bots="3" class="menu-bot-btn py-2.5 rounded-xl border border-white/15 bg-white/5 hover:bg-white/10 text-slate-200 font-bold transition">3</button>
            <button type="button" data-bots="4" class="menu-bot-btn py-2.5 rounded-xl border border-white/15 bg-white/5 hover:bg-white/10 text-slate-200 font-bold transition">4</button>
          </div>
          <div id="onlineNoBotsNote" class="hidden rounded-xl bg-emerald-500/10 border border-emerald-300/30 px-3 py-2 text-[11px] text-emerald-100 flex items-center justify-between gap-2">
            <span>Online Lobby starts with <strong>0 bots</strong> so friends can take seats.</span>
            <button id="btnToggleOnlineBots" type="button" class="px-2 py-1 rounded-lg bg-white/10 hover:bg-white/20 text-[10px] font-bold text-white shrink-0">
              + Add Bot
            </button>
          </div>
        </div>

        <button id="btnStartFromMenu" type="button" class="w-full py-3 rounded-xl bg-gradient-to-b from-amber-300 to-amber-500 hover:from-amber-200 hover:to-amber-400 text-slate-950 font-extrabold text-sm shadow-lg transition">
          Enter Table
        </button>
      </div>
    </div>
  </div>

  <!-- Toast / Status Notification -->
  <div id="toastBox" class="hidden fixed bottom-5 right-5 z-50 max-w-xs rounded-xl bg-slate-950/95 border border-amber-300/40 px-4 py-2.5 text-xs text-amber-100 shadow-2xl"></div>

  <!-- Publish / Host Website Modal -->
  <div id="publishSiteModal" class="hidden fixed inset-0 z-50 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-lg rounded-2xl royal-panel border-sky-300/40 p-6 space-y-4 shadow-2xl text-xs text-slate-200">
      <div class="flex items-center justify-between">
        <h2 class="font-display text-xl font-extrabold text-sky-200">MAKE IT A REAL WEBSITE</h2>
        <button id="btnClosePublishSite" type="button" class="px-3 py-1 rounded-lg bg-white/10 hover:bg-white/20 text-white font-semibold">Close</button>
      </div>
      <p class="leading-relaxed text-slate-300">
        Right now this game runs inside a Gemini preview frame. Download <strong class="text-white">index.html</strong> and drop it onto a free static host so you and your friends can open a real <code class="text-sky-200">https://</code> website link on any phone or browser:
      </p>
      <div class="space-y-2 rounded-xl bg-slate-950/75 border border-white/10 p-3.5 leading-relaxed">
        <div><strong class="text-amber-200">1. Netlify Drop (Fastest, 1 minute):</strong> Download <code class="text-sky-200">index.html</code> below, go to <strong class="text-white">app.netlify.com/drop</strong>, and drag the file onto the page to get a shareable <code class="text-emerald-200">.netlify.app</code> link.</div>
        <div><strong class="text-amber-200">2. GitHub Pages (Free permanent URL):</strong> Create a public repository, upload the file as <code class="text-sky-200">index.html</code>, and enable Pages under <em>Settings → Pages</em>.</div>
        <div><strong class="text-amber-200">3. Vercel / Cloudflare Pages:</strong> Deploy a folder containing <code class="text-sky-200">index.html</code> for instant global hosting.</div>
      </div>
      <div class="flex flex-wrap gap-2.5 pt-1">
        <button id="btnDownloadStandaloneHtml" type="button" class="flex-1 py-2.5 px-4 rounded-xl bg-gradient-to-b from-sky-300 to-sky-500 hover:from-sky-200 hover:to-sky-400 text-slate-950 font-extrabold transition">
          Download index.html
        </button>
        <button id="btnCopySiteChecklist" type="button" class="py-2.5 px-4 rounded-xl bg-white/10 hover:bg-white/20 border border-white/15 text-white font-bold transition">
          Copy Hosting Steps
        </button>
      </div>
    </div>
  </div>

  <!-- Rules Modal -->
  <div id="rulesModal" class="hidden fixed inset-0 z-50 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-lg rounded-2xl royal-panel border-amber-300/40 p-6 space-y-4 shadow-2xl text-xs text-slate-200">
      <div class="flex items-center justify-between">
        <h2 class="font-display text-xl font-extrabold text-amber-200">HOW TO PLAY DUCHESS</h2>
        <button id="btnCloseRules" type="button" class="px-3 py-1 rounded-lg bg-white/10 hover:bg-white/20 text-white font-semibold">Close</button>
      </div>
      <div class="space-y-2 leading-relaxed">
        <p><strong class="text-amber-200">Goal:</strong> Finish with the lowest point total when someone empties their hand or calls <strong>Duchess</strong> (giving everyone else one final turn).</p>
        <p><strong class="text-amber-200">Card Values:</strong> Kings = <strong>0</strong> pts, Aces = <strong>1</strong> pt, 2–10 = face value, Jacks &amp; Queens = <strong>10</strong> pts.</p>
        <p><strong class="text-amber-200">Special Cards (from Deck):</strong></p>
        <ul class="list-disc pl-5 space-y-1 text-slate-300">
          <li><strong>Queen (Q):</strong> Discard from the deck to peek at one of your face-down cards.</li>
          <li><strong>Jack (J):</strong> Discard from the deck to swap one of your cards with an opponent's card.</li>
        </ul>
        <p><strong class="text-amber-200">Matching:</strong> Click a card in your hand that matches the rank on top of the discard pile to shed it early.</p>
      </div>
    </div>
  </div>

  <!-- Jack Swap Reveal Modal -->
  <div id="jackRevealModal" class="hidden fixed inset-0 z-50 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-sm rounded-2xl royal-panel border-indigo-300/40 p-6 space-y-4 text-center shadow-2xl">
      <h2 class="font-display text-lg font-extrabold text-indigo-200">JACK SWAP COMPLETE</h2>
      <p id="jackRevealSubtext" class="text-xs text-slate-300"></p>
      <div id="jackReceivedCardBox" class="flex justify-center py-1"></div>
      <button id="btnCloseJackReveal" type="button" class="w-full py-2.5 rounded-xl bg-indigo-500 hover:bg-indigo-400 text-white text-xs font-bold transition">
        Continue
      </button>
    </div>
  </div>

  <!-- Game Over Standings Modal -->
  <div id="gameOverModal" class="hidden fixed inset-0 z-50 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-md rounded-2xl royal-panel border-amber-300/40 p-6 space-y-4 shadow-2xl">
      <div class="text-center space-y-1">
        <h2 class="font-display text-2xl font-extrabold text-amber-200">ROUND COMPLETE</h2>
        <p class="text-xs text-slate-300">Lowest score takes the crown.</p>
      </div>
      <div id="gameOverStandings" class="space-y-2 max-h-72 overflow-y-auto"></div>
      <div class="grid grid-cols-2 gap-2.5 pt-2">
        <button id="btnPlayAgainModal" type="button" class="py-2.5 rounded-xl bg-gradient-to-b from-amber-300 to-amber-500 hover:from-amber-200 hover:to-amber-400 text-slate-950 text-xs font-extrabold transition">
          Play Again
        </button>
        <button id="btnOpenMenuFromEnd" type="button" class="py-2.5 rounded-xl bg-white/10 hover:bg-white/20 border border-white/15 text-white text-xs font-bold transition">
          Room Menu
        </button>
      </div>
    </div>
  </div>

  <script>
    const SUITS = ['♠', '♥', '♦', '♣'];
    const RANKS = ['A', '2', '3', '4', '5', '6', '7', '8', '9', '10', 'J', 'Q', 'K'];
    const BOT_NAMES = ['Lady Evelyn', 'Lord Vance', 'Baroness Clara', 'Duke Sterling'];
    let selectedMenuBots = 2;
    let selectedPlayMode = 'local';
    let localPlayerDisplayName = 'You';
    let activeRoomCode = 'DUCH1';
    let toastTimer = null;

    const state = {
      deck: [],
      discardPile: [],
      players: [],
      currentTurnIndex: 0,
      turnNumber: 1,
      roundNumber: 1,
      turnDrawCount: 0,
      drawnCard: null,
      drawnFromDeck: false,
      phase: 'DRAW',
      matchRankLocked: false,
      activeMatchRank: null,
      canEndTurnNow: false,
      pendingQueenPeeks: 0,
      pendingJackSwaps: 0,
      jackSelection: { mySlot: null, targetPlayerId: null, targetSlot: null },
      duchessCallerId: null,
      duchessRemainingTurns: null,
      recentMovedSlots: [],
      peekHideTimers: {},
      logs: [],
      botTimer: null
    };

    function buildDeck() {
      const cards = [];
      for (const suit of SUITS) {
        for (const rank of RANKS) {
          cards.push({ id: `${rank}-${suit}-${Math.random().toString(36).slice(2, 7)}`, suit, rank });
        }
      }
      return cards;
    }

    function shuffleArray(items) {
      const arr = items.slice();
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    function generateRoomCode() {
      const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
      let out = '';
      for (let i = 0; i < 5; i++) {
        out += chars[Math.floor(Math.random() * chars.length)];
      }
      return out;
    }

    function createPlayer(id, name, isBot) {
      return { id, name, isBot, hand: [], knownSlots: {} };
    }

    function getLocalPlayer() {
      if (!state.players.length) return null;
      return state.players.find(p => !p.isBot) || state.players[0];
    }

    function getCurrentPlayer() {
      return state.players[state.currentTurnIndex] || null;
    }

    function cardPoints(card) {
      if (!card) return 0;
      if (card.rank === 'K') return 0;
      if (card.rank === 'A') return 1;
      if (['J', 'Q', '10'].includes(card.rank)) return 10;
      return Number(card.rank) || 0;
    }

    function addLog(message) {
      state.logs.unshift({ time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }), message });
      if (state.logs.length > 50) state.logs.length = 50;
    }

    function scheduleHideKnownSlot(player, slotIndex, delayMs = 2000) {
      if (!player || player.isBot || slotIndex < 0) return;
      const timerKey = `${player.id}-${slotIndex}`;
      if (state.peekHideTimers[timerKey]) {
        clearTimeout(state.peekHideTimers[timerKey]);
      }
      state.peekHideTimers[timerKey] = setTimeout(() => {
        delete state.peekHideTimers[timerKey];
        if (player.knownSlots && player.knownSlots[slotIndex]) {
          delete player.knownSlots[slotIndex];
          renderAll();
        }
      }, delayMs);
    }

    function clearAllPeekTimers() {
      Object.keys(state.peekHideTimers).forEach(key => {
        clearTimeout(state.peekHideTimers[key]);
      });
      state.peekHideTimers = {};
    }

    function showToast(message) {
      const box = document.getElementById('toastBox');
      if (!box) return;
      box.textContent = message;
      box.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2800);
    }

    function drawFromDeckEnsureCards() {
      if (!state.deck.length) {
        if (state.discardPile.length > 1) {
          const top = state.discardPile.pop();
          state.deck = shuffleArray(state.discardPile);
          state.discardPile = top ? [top] : [];
          addLog('Reshuffled the discard pile into a fresh deck.');
        } else {
          state.deck = shuffleArray(buildDeck());
        }
      }
      return state.deck.pop() || null;
    }

    function renderPipLayout(rank, suit) {
      const num = Number(rank);
      const pipMaps = {
        2: [1, 13],
        3: [1, 7, 13],
        4: [0, 2, 12, 14],
        5: [0, 2, 7, 12, 14],
        6: [0, 2, 6, 8, 12, 14],
        7: [0, 2, 4, 6, 8, 12, 14],
        8: [0, 2, 4, 6, 8, 10, 12, 14],
        9: [0, 2, 3, 5, 7, 9, 11, 12, 14],
        10: [0, 1, 2, 4, 6, 8, 10, 12, 13, 14]
      };
      const indices = pipMaps[num] || [7];
      return `<div class="pip-grid">${Array.from({ length: 15 }, (_, idx) => {
        if (!indices.includes(idx)) return '<span></span>';
        const invert = idx >= 8 ? 'display:inline-block;transform:rotate(180deg);' : '';
        return `<span style="${invert}">${suit}</span>`;
      }).join('')}</div>`;
    }

    function createCardHTML(card, sizeClass = 'w-20 h-28 sm:w-24 sm:h-32') {
      if (!card) return '';
      const isRed = card.suit === '♥' || card.suit === '♦';
      const isCourt = ['J', 'Q', 'K'].includes(card.rank);
      const isAce = card.rank === 'A';

      let centerContent = '';
      if (isAce) {
        centerContent = `<div class="text-3xl sm:text-4xl leading-none">${card.suit}</div>`;
      } else if (isCourt) {
        centerContent = `
          <div class="w-11 h-14 sm:w-14 sm:h-18 rounded-lg border border-current/35 bg-amber-50/70 flex flex-col items-center justify-center">
            <span class="font-display text-lg sm:text-xl font-black leading-none">${card.rank}</span>
            <span class="text-sm sm:text-base leading-none mt-0.5">${card.suit}</span>
          </div>`;
      } else {
        centerContent = renderPipLayout(card.rank, card.suit);
      }

      return `
        <div class="playing-card ${isRed ? 'red' : ''} ${sizeClass} rounded-xl p-1.5 flex flex-col justify-between relative">
          <div class="flex flex-col items-center leading-none w-4">
            <span class="text-[11px] sm:text-xs font-extrabold">${card.rank}</span>
            <span class="text-[10px] sm:text-xs">${card.suit}</span>
          </div>
          <div class="flex-1 flex items-center justify-center px-1">${centerContent}</div>
          <div class="flex flex-col items-center leading-none w-4 self-end rotate-180">
            <span class="text-[11px] sm:text-xs font-extrabold">${card.rank}</span>
            <span class="text-[10px] sm:text-xs">${card.suit}</span>
          </div>
        </div>
      `;
    }

    function createCardBackHTML(sizeClass = 'w-14 h-20') {
      return `<div class="card-back ${sizeClass} rounded-lg"></div>`;
    }

    function initGame(numBots = 2) {
      if (state.botTimer) {
        clearTimeout(state.botTimer);
        state.botTimer = null;
      }
      clearAllPeekTimers();

      const clampedBots = Math.max(0, Math.min(4, Number(numBots) ?? 2));
      state.deck = shuffleArray(buildDeck());
      state.discardPile = [];
      state.players = [];

      const humanLabel = selectedPlayMode === 'online'
        ? ((localPlayerDisplayName || 'You').trim() || 'You')
        : 'You';
      const localPlayer = createPlayer('p-human', humanLabel, false);
      state.players.push(localPlayer);

      for (let i = 0; i < clampedBots; i++) {
        const botName = BOT_NAMES[i % BOT_NAMES.length];
        state.players.push(createPlayer(`bot-${i + 1}`, botName, true));
      }

      for (const player of state.players) {
        player.hand = [];
        player.knownSlots = {};
        for (let c = 0; c < 4; c++) {
          const card = state.deck.pop();
          if (card) player.hand.push(card);
        }
      }

      localPlayer.knownSlots = { 0: true, 1: true };

      const firstDiscard = state.deck.pop();
      if (firstDiscard) {
        state.discardPile.push(firstDiscard);
      }

      state.currentTurnIndex = 0;
      state.turnNumber = 1;
      state.roundNumber = 1;
      state.turnDrawCount = 0;
      state.drawnCard = null;
      state.drawnFromDeck = false;
      state.phase = 'DRAW';
      state.matchRankLocked = false;
      state.activeMatchRank = null;
      state.canEndTurnNow = false;
      state.pendingQueenPeeks = 0;
      state.pendingJackSwaps = 0;
      state.jackSelection = { mySlot: null, targetPlayerId: null, targetSlot: null };
      state.duchessCallerId = null;
      state.duchessRemainingTurns = null;
      state.recentMovedSlots = [];
      state.logs = [];

      addLog('A new table of Duchess begins! Your bottom-left two cards were briefly revealed to you.');
      populateAdminSelects();
      renderAll();
      scheduleHideKnownSlot(localPlayer, 0, 2400);
      scheduleHideKnownSlot(localPlayer, 1, 2400);
      scheduleBotIfNeeded();
    }

    function applyRoomCode(rawCode) {
      const cleaned = (rawCode || 'DUCH1').toUpperCase().replace(/[^A-Z0-9]/g, '').slice(0, 10) || 'DUCH1';
      activeRoomCode = cleaned;
      const prefix = selectedPlayMode === 'online' ? 'ONLINE' : 'TABLE';
      document.getElementById('roomCodeBadge').textContent = `${prefix} #${cleaned}`;
      const tablePill = document.getElementById('tableRoomCodePill');
      if (tablePill) tablePill.textContent = `Code: ${cleaned}`;
      document.getElementById('menuRoomInput').value = cleaned;
    }

    function copyTextWithFallback(text, onSuccessLabel) {
      let copied = false;
      const helper = document.createElement('textarea');
      helper.value = text;
      helper.setAttribute('readonly', '');
      helper.style.position = 'fixed';
      helper.style.opacity = '0';
      document.body.appendChild(helper);
      helper.focus();
      helper.select();
      try {
        copied = document.execCommand('copy');
      } catch (_) {
        copied = false;
      }
      document.body.removeChild(helper);

      if (copied) {
        showToast(onSuccessLabel);
      } else {
        window.prompt('Copy this manually:', text);
      }
    }

    function executeJackSwap(actor, mySlot, targetPlayer, targetSlot) {
      if (!actor || !targetPlayer) return;
      const myCard = actor.hand[mySlot];
      const theirCard = targetPlayer.hand[targetSlot];
      if (!myCard || !theirCard) return;

      actor.hand[mySlot] = theirCard;
      targetPlayer.hand[targetSlot] = myCard;

      state.recentMovedSlots = [
        { playerId: actor.id, slotIndex: mySlot },
        { playerId: targetPlayer.id, slotIndex: targetSlot }
      ];

      if (!actor.isBot) {
        actor.knownSlots[mySlot] = true;
        scheduleHideKnownSlot(actor, mySlot, 2400);
        openJackSwapRevealModal(theirCard, `Received from ${targetPlayer.name}'s slot #${targetSlot + 1}`);
      }
      if (!targetPlayer.isBot) {
        targetPlayer.knownSlots[targetSlot] = true;
        scheduleHideKnownSlot(targetPlayer, targetSlot, 2400);
      }
      if (!targetPlayer.isBot) {
        targetPlayer.knownSlots[targetSlot] = true;
      }

      addLog(`${actor.name} swapped a card with ${targetPlayer.name}.`);
      state.pendingJackSwaps = Math.max(0, state.pendingJackSwaps - 1);
      state.jackSelection = { mySlot: null, targetPlayerId: null, targetSlot: null };

      if (state.pendingJackSwaps > 0) {
        renderAll();
      } else {
        advanceTurn();
      }
    }

    function openJackSwapRevealModal(card, subtext) {
      document.getElementById('jackRevealSubtext').textContent = subtext;
      document.getElementById('jackReceivedCardBox').innerHTML = createCardHTML(card, 'w-24 h-36');
      document.getElementById('jackRevealModal').classList.remove('hidden');
    }

    function performBotJackSwap(bot) {
      const opponents = state.players.filter(p => p.id !== bot.id && p.hand.length > 0);
      if (!opponents.length || !bot.hand.length) {
        advanceTurn();
        return;
      }
      const target = opponents[Math.floor(Math.random() * opponents.length)];
      const mySlot = Math.floor(Math.random() * bot.hand.length);
      const targetSlot = Math.floor(Math.random() * target.hand.length);
      executeJackSwap(bot, mySlot, target, targetSlot);
    }

    function callDuchess() {
      const player = getCurrentPlayer();
      if (!player || player.isBot) return;
      if (state.duchessCallerId) {
        showToast('Duchess has already been called this round!');
        return;
      }
      state.duchessCallerId = player.id;
      state.duchessRemainingTurns = Math.max(1, state.players.length - 1);
      addLog(`${player.name} called DUCHESS! ${state.duchessRemainingTurns} turn(s) remaining.`);
      advanceTurn();
    }

    function checkImmediateEmptyHandWin() {
      const emptyPlayer = state.players.find(p => p.hand.length === 0);
      if (emptyPlayer) {
        addLog(`${emptyPlayer.name} emptied their hand and ended the round!`);
        finishGame();
      }
    }

    function finishGame() {
      if (state.botTimer) {
        clearTimeout(state.botTimer);
        state.botTimer = null;
      }
      state.phase = 'GAME_OVER';

      const standings = state.players
        .map(p => ({
          player: p,
          score: p.hand.reduce((sum, c) => sum + cardPoints(c), 0)
        }))
        .sort((a, b) => a.score - b.score);

      const container = document.getElementById('gameOverStandings');
      container.innerHTML = standings.map((entry, idx) => `
        <div class="flex items-center justify-between p-3 rounded-xl ${idx === 0 ? 'bg-amber-400/15 border border-amber-300/40' : 'bg-white/5 border border-white/10'}">
          <div>
            <span class="font-bold text-amber-200">#${idx + 1} ${entry.player.name}</span>
            ${state.duchessCallerId === entry.player.id ? '<span class="ml-1.5 text-[10px] px-1.5 py-0.5 rounded bg-amber-500/25 text-amber-200">Called Duchess</span>' : ''}
            <div class="flex flex-wrap gap-1 mt-1.5">
              ${entry.player.hand.map(c => `<span class="text-[11px] px-1.5 py-0.5 rounded bg-slate-950/70 text-slate-200">${c.rank}${c.suit}</span>`).join('')}
            </div>
          </div>
          <div class="text-right">
            <span class="text-base font-extrabold text-white">${entry.score}</span>
            <span class="block text-[10px] text-slate-400">pts</span>
          </div>
        </div>
      `).join('');

      document.getElementById('gameOverModal').classList.remove('hidden');
      renderAll();
    }

    function advanceTurn() {
      if (state.phase === 'GAME_OVER') return;
      checkImmediateEmptyHandWin();
      if (state.phase === 'GAME_OVER') return;

      if (state.duchessRemainingTurns !== null) {
        state.duchessRemainingTurns -= 1;
        if (state.duchessRemainingTurns <= 0) {
          finishGame();
          return;
        }
      }

      state.currentTurnIndex = (state.currentTurnIndex + 1) % state.players.length;
      state.turnNumber += 1;
      if (state.currentTurnIndex === 0) {
        state.roundNumber += 1;
      }
      state.turnDrawCount = 0;
      state.drawnCard = null;
      state.drawnFromDeck = false;
      state.matchRankLocked = false;
      state.activeMatchRank = null;
      state.canEndTurnNow = false;
      state.pendingQueenPeeks = 0;
      state.pendingJackSwaps = 0;
      state.jackSelection = { mySlot: null, targetPlayerId: null, targetSlot: null };
      state.phase = 'DRAW';
      state.players.forEach(p => {
        if (!p.isBot) p.knownSlots = {};
      });

      renderAll();
      scheduleBotIfNeeded();
    }

    function scheduleBotIfNeeded() {
      if (state.botTimer) {
        clearTimeout(state.botTimer);
        state.botTimer = null;
      }
      const current = getCurrentPlayer();
      if (!current || !current.isBot || state.phase === 'GAME_OVER') return;

      state.botTimer = setTimeout(() => {
        runBotTurn(current);
      }, 950);
    }

    function runBotTurn(bot) {
      if (state.phase === 'GAME_OVER') return;

      if (!state.duchessCallerId && state.roundNumber >= 2) {
        const knownPts = Object.keys(bot.knownSlots).reduce((acc, k) => acc + cardPoints(bot.hand[Number(k)] || {}), 0);
        if (knownPts <= 5 && Math.random() < 0.25) {
          state.duchessCallerId = bot.id;
          state.duchessRemainingTurns = Math.max(1, state.players.length - 1);
          addLog(`${bot.name} called DUCHESS! Final round of turns.`);
          advanceTurn();
          return;
        }
      }

      const topDiscard = state.discardPile[state.discardPile.length - 1];
      let drawn = null;
      let fromDeck = true;

      if (topDiscard && cardPoints(topDiscard) <= 2 && Math.random() < 0.65) {
        drawn = state.discardPile.pop();
        fromDeck = false;
        addLog(`${bot.name} took ${drawn.rank}${drawn.suit} from the discard pile.`);
      } else {
        drawn = drawFromDeckEnsureCards();
        fromDeck = true;
        addLog(`${bot.name} drew a card from the deck.`);
      }

      const drawnPts = cardPoints(drawn);
      let worstSlot = -1;
      let worstPts = -1;
      bot.hand.forEach((c, idx) => {
        const pts = bot.knownSlots[idx] ? cardPoints(c) : 7;
        if (pts > worstPts) {
          worstPts = pts;
          worstSlot = idx;
        }
      });

      if (worstSlot !== -1 && drawnPts < worstPts) {
        const replaced = bot.hand[worstSlot];
        bot.hand[worstSlot] = drawn;
        bot.knownSlots[worstSlot] = true;
        state.discardPile.push(replaced);
        state.recentMovedSlots = [{ playerId: bot.id, slotIndex: worstSlot }];
        addLog(`${bot.name} swapped a card into slot #${worstSlot + 1} and discarded ${replaced.rank}${replaced.suit}.`);
        checkImmediateEmptyHandWin();
        if (state.phase === 'GAME_OVER') return;
        handleDiscardedCardAbilities(replaced, bot, fromDeck);
      } else {
        state.discardPile.push(drawn);
        addLog(`${bot.name} discarded ${drawn.rank}${drawn.suit}.`);
        handleDiscardedCardAbilities(drawn, bot, fromDeck);
      }
    }

    function openMenuToTitle(showTitleStep = true) {
      const modal = document.getElementById('mainMenuModal');
      const titleStep = document.getElementById('titleModeStep');
      const setupStep = document.getElementById('roomSetupStep');
      if (modal) modal.classList.remove('hidden');
      if (titleStep && setupStep) {
        titleStep.classList.toggle('hidden', !showTitleStep);
        setupStep.classList.toggle('hidden', Boolean(showTitleStep));
      }
    }

    function selectPlayMode(mode) {
      selectedPlayMode = mode === 'online' ? 'online' : 'local';
      const titleStep = document.getElementById('titleModeStep');
      const setupStep = document.getElementById('roomSetupStep');
      const nickRow = document.getElementById('onlineNicknameRow');
      const labelEl = document.getElementById('setupModeLabel');
      const descEl = document.getElementById('setupModeDescription');
      const botGrid = document.getElementById('botSelectorGrid');
      const onlineNote = document.getElementById('onlineNoBotsNote');

      if (titleStep) titleStep.classList.add('hidden');
      if (setupStep) setupStep.classList.remove('hidden');

      const isOnline = selectedPlayMode === 'online';
      if (nickRow) nickRow.classList.toggle('hidden', !isOnline);
      if (labelEl) labelEl.textContent = isOnline ? 'Online Lobby Setup' : 'Local Table Setup';
      if (descEl) {
        descEl.textContent = isOnline
          ? 'Share your room code with friends to join together.'
          : 'Pick your room code and choose how many bot opponents to seat.';
      }
      if (botGrid) botGrid.classList.toggle('hidden', isOnline);
      if (onlineNote) onlineNote.classList.toggle('hidden', !isOnline);

      if (isOnline) {
        selectedMenuBots = 0;
      } else if (selectedMenuBots === 0) {
        selectedMenuBots = 2;
      }
      applyRoomCode(activeRoomCode);
    }

    function handleDiscardedCardAbilities(card, actor, fromDeck) {
      if (!card || !actor) {
        advanceTurn();
        return;
      }
      if (fromDeck && card.rank === 'Q') {
        if (actor.isBot) {
          const hiddenIdx = actor.hand.findIndex((_, idx) => !actor.knownSlots[idx]);
          if (hiddenIdx !== -1) actor.knownSlots[hiddenIdx] = true;
          addLog(`${actor.name} used a Queen to peek at a card.`);
          advanceTurn();
          return;
        }
        state.pendingQueenPeeks += 1;
        state.phase = 'QUEEN_PEEK';
        addLog(`${actor.name} discarded a Queen from the deck — click one of your cards to peek!`);
        renderAll();
        return;
      }

      if (fromDeck && card.rank === 'J') {
        if (actor.isBot) {
          performBotJackSwap(actor);
          return;
        }
        state.pendingJackSwaps += 1;
        state.jackSelection = { mySlot: null, targetPlayerId: null, targetSlot: null };
        state.phase = 'JACK_SWAP';
        addLog(`${actor.name} discarded a Jack from the deck — pick one of your cards, then an opponent's card.`);
        renderAll();
        return;
      }

      advanceTurn();
    }

    function drawFromDeckForCurrentPlayer() {
      const current = getCurrentPlayer();
      if (!current || current.isBot || state.phase !== 'DRAW' || state.turnDrawCount >= 1) return;
      const drawn = drawFromDeckEnsureCards();
      if (!drawn) return;

      state.turnDrawCount += 1;
      state.drawnCard = drawn;
      state.drawnFromDeck = true;
      state.phase = 'DRAWN_DECISION';
      state.canEndTurnNow = false;
      addLog(`${current.name} drew a card from the deck.`);
      renderAll();
    }

    function takeTopDiscardForCurrentPlayer() {
      const current = getCurrentPlayer();
      if (!current || current.isBot || state.phase !== 'DRAW' || state.turnDrawCount >= 1) return;
      if (!state.discardPile.length) {
        showToast('The discard pile is empty.');
        return;
      }
      const taken = state.discardPile.pop();
      state.turnDrawCount += 1;
      state.drawnCard = taken;
      state.drawnFromDeck = false;
      state.phase = 'DRAWN_DECISION';
      state.canEndTurnNow = false;
      addLog(`${current.name} took ${taken.rank}${taken.suit} from the discard pile.`);
      renderAll();
    }

    function swapDrawnCardWithHandSlot(slotIndex) {
      const current = getCurrentPlayer();
      if (!current || current.isBot || state.phase !== 'DRAWN_DECISION' || !state.drawnCard) return;
      if (slotIndex < 0 || slotIndex >= current.hand.length) return;

      const replaced = current.hand[slotIndex];
      const incoming = state.drawnCard;
      current.hand[slotIndex] = incoming;
      current.knownSlots[slotIndex] = true;
      state.discardPile.push(replaced);
      state.recentMovedSlots = [{ playerId: current.id, slotIndex }];
      state.drawnCard = null;
      state.canEndTurnNow = true;
      state.phase = 'DRAW';

      addLog(`${current.name} swapped into slot #${slotIndex + 1} and discarded ${replaced.rank}${replaced.suit}.`);
      scheduleHideKnownSlot(current, slotIndex, 2200);
      renderAll();
      checkImmediateEmptyHandWin();
      if (state.phase === 'GAME_OVER') return;

      if (state.drawnFromDeck && ['Q', 'J'].includes(replaced.rank)) {
        handleDiscardedCardAbilities(replaced, current, true);
      }
    }

    function discardDrawnCardImmediately() {
      const current = getCurrentPlayer();
      if (!current || current.isBot || state.phase !== 'DRAWN_DECISION' || !state.drawnCard) return;
      const discarded = state.drawnCard;
      const fromDeck = state.drawnFromDeck;
      state.drawnCard = null;
      state.discardPile.push(discarded);
      state.canEndTurnNow = true;
      state.phase = 'DRAW';
      addLog(`${current.name} discarded ${discarded.rank}${discarded.suit}.`);
      renderAll();

      if (fromDeck && ['Q', 'J'].includes(discarded.rank)) {
        handleDiscardedCardAbilities(discarded, current, true);
      }
    }

    function handleQueenPeekSlot(slotIndex) {
      const current = getCurrentPlayer();
      if (!current || current.isBot || state.phase !== 'QUEEN_PEEK') return;
      if (slotIndex < 0 || slotIndex >= current.hand.length) return;

      const card = current.hand[slotIndex];
      current.knownSlots[slotIndex] = true;
      state.pendingQueenPeeks = Math.max(0, state.pendingQueenPeeks - 1);
      addLog(`${current.name} peeked at slot #${slotIndex + 1} (${card.rank}${card.suit}).`);
      showToast(`Slot #${slotIndex + 1}: ${card.rank}${card.suit}`);
      scheduleHideKnownSlot(current, slotIndex, 2400);

      if (state.pendingQueenPeeks > 0) {
        renderAll();
      } else {
        state.canEndTurnNow = true;
        state.phase = 'DRAW';
        renderAll();
      }
    }

    function tryMatchHandCardToDiscard(slotIndex) {
      const me = getLocalPlayer();
      if (!me || slotIndex < 0 || slotIndex >= me.hand.length) return;
      if (state.matchRankLocked) {
        showToast('Discard matching is currently locked.');
        return;
      }
      const topDiscard = state.discardPile[state.discardPile.length - 1];
      const targetRank = state.activeMatchRank || (topDiscard ? topDiscard.rank : null);
      if (!targetRank) return;

      const card = me.hand[slotIndex];
      if (card.rank !== targetRank) {
        showToast(`${card.rank}${card.suit} does not match ${targetRank}.`);
        return;
      }

      me.hand.splice(slotIndex, 1);
      const nextKnown = {};
      Object.keys(me.knownSlots).forEach(k => {
        const idx = Number(k);
        if (idx < slotIndex) nextKnown[idx] = true;
        else if (idx > slotIndex) nextKnown[idx - 1] = true;
      });
      me.knownSlots = nextKnown;
      state.discardPile.push(card);
      state.activeMatchRank = card.rank;

      const current = getCurrentPlayer();
      if (current && current.id === me.id) {
        state.canEndTurnNow = true;
      }

      addLog(`${me.name} matched ${card.rank}${card.suit} onto the discard pile!`);
      renderAll();
      checkImmediateEmptyHandWin();
    }

    function moveHandCard(slotIndex, delta) {
      const me = getLocalPlayer();
      if (!me) return;
      const targetIndex = slotIndex + delta;
      if (slotIndex < 0 || slotIndex >= me.hand.length || targetIndex < 0 || targetIndex >= me.hand.length) return;

      const [movedCard] = me.hand.splice(slotIndex, 1);
      me.hand.splice(targetIndex, 0, movedCard);

      const kA = Boolean(me.knownSlots[slotIndex]);
      const kB = Boolean(me.knownSlots[targetIndex]);
      delete me.knownSlots[slotIndex];
      delete me.knownSlots[targetIndex];
      if (kA) me.knownSlots[targetIndex] = true;
      if (kB) me.knownSlots[slotIndex] = true;

      renderAll();
    }

    function endCurrentPlayerTurn() {
      const current = getCurrentPlayer();
      if (!current || current.isBot) return;
      if (!state.canEndTurnNow && state.turnDrawCount < 1) {
        showToast('Draw a card or make a discard match before ending your turn.');
        return;
      }
      addLog(`${current.name} ended their turn.`);
      advanceTurn();
    }

    function populateAdminSelects() {
      const playerSel = document.getElementById('adminTargetPlayer');
      const cardSel = document.getElementById('adminCardSelect');
      if (!playerSel || !cardSel) return;

      const prevPlayer = playerSel.value;
      playerSel.innerHTML = state.players
        .map(p => `<option value="${p.id}">${p.name} (${p.hand.length})</option>`)
        .join('');
      if (prevPlayer && state.players.some(p => p.id === prevPlayer)) {
        playerSel.value = prevPlayer;
      }

      if (!cardSel.options.length) {
        const sampleCards = [];
        for (const rank of RANKS) {
          sampleCards.push(`<option value="${rank}|♠">${rank}♠</option>`);
        }
        cardSel.innerHTML = sampleCards.join('');
      }
    }

    function renderAll() {
      populateAdminSelects();

      const current = getCurrentPlayer();
      const me = getLocalPlayer();
      const isMyTurn = Boolean(current && me && current.id === me.id && !current.isBot);

      document.getElementById('roundStatusBadge').textContent = state.duchessCallerId
        ? `Duchess Final (${Math.max(0, state.duchessRemainingTurns || 0)} left)`
        : `Round ${state.roundNumber} · Turn ${state.turnNumber}`;

      document.getElementById('turnBannerText').textContent = current
        ? (isMyTurn ? 'Your Turn!' : `${current.name}'s Turn`)
        : 'Setting up...';

      document.getElementById('drawPileCount').textContent = `Deck: ${state.deck.length}`;
      document.getElementById('discardPileCount').textContent = `Discard: ${state.discardPile.length}`;

      const topDiscard = state.discardPile[state.discardPile.length - 1];
      document.getElementById('discardPileVisual').innerHTML = topDiscard
        ? createCardHTML(topDiscard, 'w-20 h-28 sm:w-24 sm:h-32')
        : `<span class="text-[11px] text-amber-200/50 font-medium">Empty</span>`;

      const drawnDisplay = document.getElementById('drawnCardDisplay');
      const btnDiscardDrawn = document.getElementById('btnDiscardDrawn');
      const btnEndTurn = document.getElementById('btnEndTurn');
      const btnCancelSpecial = document.getElementById('btnCancelSpecial');
      const btnCallDuchess = document.getElementById('btnCallDuchess');
      const promptEl = document.getElementById('actionPromptText');

      btnDiscardDrawn.classList.add('hidden');
      btnEndTurn.classList.add('hidden');
      btnCancelSpecial.classList.add('hidden');

      if (state.phase === 'DRAWN_DECISION' && isMyTurn && state.drawnCard) {
        drawnDisplay.innerHTML = createCardHTML(state.drawnCard, 'w-20 h-28 sm:w-24 sm:h-32');
        btnDiscardDrawn.classList.remove('hidden');
        promptEl.textContent = 'Click one of your hand cards to swap it, or discard this drawn card.';
      } else if (state.phase === 'QUEEN_PEEK' && isMyTurn) {
        drawnDisplay.innerHTML = `<span class="text-xs font-bold text-purple-200 px-3 py-1.5 rounded-full bg-purple-500/25 border border-purple-300/40">Queen Peek (${state.pendingQueenPeeks} left)</span>`;
        btnCancelSpecial.classList.remove('hidden');
        promptEl.textContent = 'Click one of your face-down cards to peek at it.';
      } else if (state.phase === 'JACK_SWAP' && isMyTurn) {
        drawnDisplay.innerHTML = `<span class="text-xs font-bold text-indigo-200 px-3 py-1.5 rounded-full bg-indigo-500/25 border border-indigo-300/40">Jack Swap (${state.pendingJackSwaps} left)</span>`;
        btnCancelSpecial.classList.remove('hidden');
        if (state.jackSelection.mySlot === null) {
          promptEl.textContent = 'Step 1: Click one of your hand cards to trade away.';
        } else {
          promptEl.textContent = `Step 2: Click an opponent's card to swap with your slot #${state.jackSelection.mySlot + 1}.`;
        }
      } else {
        drawnDisplay.innerHTML = '';
        if (isMyTurn && state.phase === 'DRAW' && state.turnDrawCount < 1) {
          promptEl.textContent = state.canEndTurnNow
            ? 'Match more matching cards or click End Turn.'
            : 'Draw 1 card from the deck or take the top discard.';
        } else if (current) {
          promptEl.textContent = `${current.name} is taking their turn...`;
        } else {
          promptEl.textContent = '';
        }
      }

      if (isMyTurn && state.canEndTurnNow && state.phase !== 'QUEEN_PEEK' && state.phase !== 'JACK_SWAP') {
        btnEndTurn.classList.remove('hidden');
      }

      const drawBtn = document.getElementById('drawPileBtn');
      drawBtn.disabled = !(isMyTurn && state.phase === 'DRAW' && state.turnDrawCount < 1);
      drawBtn.classList.toggle('opacity-45', drawBtn.disabled);

      btnCallDuchess.disabled = !(isMyTurn && state.phase === 'DRAW' && !state.duchessCallerId);
      btnCallDuchess.classList.toggle('opacity-45', btnCallDuchess.disabled);

      const oppContainer = document.getElementById('opponentsContainer');
      const opponents = state.players.filter(p => !me || p.id !== me.id);
      oppContainer.innerHTML = opponents.map(opp => {
        const isOppTurn = current && current.id === opp.id;
        const canPickOppCard = isMyTurn && state.phase === 'JACK_SWAP' && state.jackSelection.mySlot !== null;
        return `
          <div class="rounded-2xl ${isOppTurn ? 'bg-amber-400/15 border-amber-300/60 shadow-md' : 'bg-slate-950/60 border-white/10'} border p-2.5 space-y-2 transition">
            <div class="flex items-center justify-between gap-1">
              <span class="text-xs font-bold text-white truncate">${opp.name}</span>
              <span class="text-[10px] px-2 py-0.5 rounded-full bg-white/10 text-slate-300">Bot · ${opp.hand.length}</span>
            </div>
            <div class="flex flex-wrap items-center gap-1.5">
              ${opp.hand.map((_, idx) => `
                <button type="button" data-opp-id="${opp.id}" data-opp-slot="${idx}" class="opp-card-btn relative rounded-lg transition ${canPickOppCard ? 'ring-2 ring-indigo-300 hover:-translate-y-0.5 cursor-pointer' : 'cursor-default'}">
                  ${createCardBackHTML('w-10 h-14')}
                  <span class="sr-only">${opp.name} card ${idx + 1}</span>
                </button>
              `).join('')}
            </div>
          </div>
        `;
      }).join('');

      const handContainer = document.getElementById('playerHandContainer');
      const radarBar = document.getElementById('slotRadarBar');
      if (!me) {
        handContainer.innerHTML = '';
        radarBar.innerHTML = '';
        return;
      }

      document.getElementById('myCardCountBadge').textContent = `${me.hand.length} card${me.hand.length === 1 ? '' : 's'}`;

      radarBar.innerHTML = me.hand.map((_, idx) => {
        const known = Boolean(me.knownSlots[idx]);
        const moved = state.recentMovedSlots.some(m => m.playerId === me.id && m.slotIndex === idx);
        return `
          <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full ${known ? 'bg-emerald-500/20 text-emerald-200 border border-emerald-400/35' : 'bg-white/5 text-slate-400 border border-white/10'}">
            #${idx + 1}${known ? ' 👁' : ''}${moved ? ' ★' : ''}
          </span>
        `;
      }).join('');

      handContainer.innerHTML = me.hand.map((card, idx) => {
        const isKnown = Boolean(me.knownSlots[idx]);
        const isSelectedForJack = isMyTurn && state.phase === 'JACK_SWAP' && state.jackSelection.mySlot === idx;
        const matchRankTarget = state.activeMatchRank || (topDiscard ? topDiscard.rank : null);
        const canMatch = Boolean(matchRankTarget && !state.matchRankLocked && card.rank === matchRankTarget && state.phase !== 'DRAWN_DECISION');

        return `
          <div class="flex flex-col items-center gap-1">
            <button type="button" data-my-slot="${idx}" class="my-hand-card-btn relative rounded-xl transition transform hover:-translate-y-1.5 focus:outline-none ${isSelectedForJack ? 'ring-4 ring-indigo-300 -translate-y-1.5' : canMatch ? 'ring-2 ring-amber-300' : ''}">
              ${isKnown ? createCardHTML(card, 'w-20 h-28 sm:w-24 sm:h-32') : createCardBackHTML('w-20 h-28 sm:w-24 sm:h-32')}
              <span class="absolute -top-2 -left-2 w-5 h-5 rounded-full bg-slate-950 border border-amber-300/50 text-[10px] font-bold text-amber-200 flex items-center justify-center">${idx + 1}</span>
            </button>
            <div class="flex items-center gap-1">
              <button type="button" data-move-slot="${idx}" data-delta="-1" class="move-card-btn px-1.5 py-0.5 rounded bg-white/10 hover:bg-white/20 text-[10px] text-slate-200" title="Move left">◀</button>
              <button type="button" data-move-slot="${idx}" data-delta="1" class="move-card-btn px-1.5 py-0.5 rounded bg-white/10 hover:bg-white/20 text-[10px] text-slate-200" title="Move right">▶</button>
            </div>
          </div>
        `;
      }).join('');

      const logContainer = document.getElementById('tableLogContainer');
      logContainer.innerHTML = state.logs.map(entry => `
        <div class="rounded-lg bg-white/5 px-2.5 py-1.5 border border-white/5">
          <span class="text-[10px] text-slate-400 mr-1.5">${entry.time}</span>
          <span>${entry.message}</span>
        </div>
      `).join('');
    }

    function attachEvents() {
      document.getElementById('drawPileBtn').addEventListener('click', drawFromDeckForCurrentPlayer);
      document.getElementById('discardPileVisual').addEventListener('click', takeTopDiscardForCurrentPlayer);
      document.getElementById('btnDiscardDrawn').addEventListener('click', discardDrawnCardImmediately);
      document.getElementById('btnEndTurn').addEventListener('click', endCurrentPlayerTurn);
      document.getElementById('btnCallDuchess').addEventListener('click', callDuchess);

      document.getElementById('btnSelectLocalMode').addEventListener('click', () => {
        selectPlayMode('local');
      });

      document.getElementById('btnSelectOnlineMode').addEventListener('click', () => {
        selectPlayMode('online');
      });

      document.getElementById('btnBackToTitleMode').addEventListener('click', () => {
        openMenuToTitle(true);
      });

      document.getElementById('btnRandomRoomCode').addEventListener('click', () => {
        applyRoomCode(generateRoomCode());
      });

      document.getElementById('menuRoomInput').addEventListener('input', (e) => {
        const cleaned = (e.target.value || '').toUpperCase().replace(/[^A-Z0-9]/g, '').slice(0, 10);
        e.target.value = cleaned;
        activeRoomCode = cleaned || 'DUCH1';
      });

      document.querySelectorAll('.menu-bot-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          selectedMenuBots = Number(btn.dataset.bots) || 2;
          document.querySelectorAll('.menu-bot-btn').forEach(b => {
            const active = Number(b.dataset.bots) === selectedMenuBots;
            b.classList.toggle('border-amber-400', active);
            b.classList.toggle('bg-amber-400/20', active);
            b.classList.toggle('text-amber-200', active);
            b.classList.toggle('border-white/15', !active);
            b.classList.toggle('bg-white/5', !active);
            b.classList.toggle('text-slate-200', !active);
          });
        });
      });

      document.getElementById('btnStartFromMenu').addEventListener('click', () => {
        const nick = document.getElementById('menuNicknameInput').value.trim() || 'You';
        localPlayerDisplayName = nick;
        applyRoomCode(document.getElementById('menuRoomInput').value);
        document.getElementById('mainMenuModal').classList.add('hidden');
        initGame(selectedMenuBots);
        showToast(`Entered ${selectedPlayMode === 'online' ? 'Online' : 'Local'} room #${activeRoomCode}.`);
      });

      document.getElementById('btnNewMatch').addEventListener('click', () => {
        openMenuToTitle(true);
      });

      const mainPageLink = document.getElementById('btnMainPageLink');
      if (mainPageLink) {
        const hasRealHttpOrigin = window.location.protocol === 'http:' || window.location.protocol === 'https:';
        const cleanMainUrl = hasRealHttpOrigin
          ? `${window.location.origin}${window.location.pathname}`
          : '#main-menu';
        mainPageLink.href = cleanMainUrl;
        mainPageLink.addEventListener('click', (e) => {
          e.preventDefault();
          openMenuToTitle(true);
        });
      }

      const copyCodeBtn = document.getElementById('btnCopyRoomCode');
      if (copyCodeBtn) {
        copyCodeBtn.addEventListener('click', () => {
          copyTextWithFallback(activeRoomCode, `Copied room code: ${activeRoomCode}`);
        });
      }

      document.getElementById('playerHandContainer').addEventListener('click', (e) => {
        const moveBtn = e.target.closest('.move-card-btn');
        if (moveBtn) {
          const slotIdx = Number(moveBtn.dataset.moveSlot);
          const delta = Number(moveBtn.dataset.delta);
          moveHandCard(slotIdx, delta);
          return;
        }

        const cardBtn = e.target.closest('.my-hand-card-btn');
        if (!cardBtn) return;
        const slotIndex = Number(cardBtn.dataset.mySlot);
        const current = getCurrentPlayer();
        const me = getLocalPlayer();
        const isMyTurn = Boolean(current && me && current.id === me.id && !current.isBot);

        if (isMyTurn && state.phase === 'DRAWN_DECISION' && state.drawnCard) {
          swapDrawnCardWithHandSlot(slotIndex);
          return;
        }
        if (isMyTurn && state.phase === 'QUEEN_PEEK' && state.pendingQueenPeeks > 0) {
          handleQueenPeekSlot(slotIndex);
          return;
        }
        if (isMyTurn && state.phase === 'JACK_SWAP' && state.pendingJackSwaps > 0) {
          state.jackSelection.mySlot = slotIndex;
          renderAll();
          return;
        }

        tryMatchHandCardToDiscard(slotIndex);
      });

      document.getElementById('opponentsContainer').addEventListener('click', (e) => {
        const oppBtn = e.target.closest('.opp-card-btn');
        if (!oppBtn) return;
        const current = getCurrentPlayer();
        const me = getLocalPlayer();
        const isMyTurn = Boolean(current && me && current.id === me.id && !current.isBot);
        if (!isMyTurn || state.phase !== 'JACK_SWAP' || state.pendingJackSwaps <= 0) return;
        if (state.jackSelection.mySlot === null) {
          showToast('Pick one of your hand cards first.');
          return;
        }
        const targetPlayer = state.players.find(p => p.id === oppBtn.dataset.oppId);
        const targetSlot = Number(oppBtn.dataset.oppSlot);
        if (targetPlayer) {
          executeJackSwap(me, state.jackSelection.mySlot, targetPlayer, targetSlot);
        }
      });

      document.getElementById('btnCancelSpecial').addEventListener('click', () => {
        state.pendingQueenPeeks = 0;
        state.pendingJackSwaps = 0;
        state.jackSelection = { mySlot: null, targetPlayerId: null, targetSlot: null };
        advanceTurn();
      });

      document.getElementById('btnToggleAdmin').addEventListener('click', () => {
        document.getElementById('adminPanel').classList.toggle('hidden');
      });

      document.getElementById('adminAddCardBtn').addEventListener('click', () => {
        const pid = document.getElementById('adminTargetPlayer').value;
        const [rank, suit] = document.getElementById('adminCardSelect').value.split('|');
        const target = state.players.find(p => p.id === pid);
        if (!target) return;
        target.hand.push({ id: `${rank}-${suit}-${Math.random().toString(36).slice(2, 7)}`, rank, suit });
        if (!target.isBot) target.knownSlots[target.hand.length - 1] = true;
        addLog(`Host added ${rank}${suit} to ${target.name}'s hand.`);
        renderAll();
      });

      document.getElementById('adminRemoveCardBtn').addEventListener('click', () => {
        const pid = document.getElementById('adminTargetPlayer').value;
        const target = state.players.find(p => p.id === pid);
        if (!target || !target.hand.length) return;
        const removed = target.hand.pop();
        delete target.knownSlots[target.hand.length];
        addLog(`Host removed ${removed.rank}${removed.suit} from ${target.name}'s hand.`);
        renderAll();
        checkImmediateEmptyHandWin();
      });

      document.getElementById('adminSetStarterBtn').addEventListener('click', () => {
        const pid = document.getElementById('adminTargetPlayer').value;
        const idx = state.players.findIndex(p => p.id === pid);
        if (idx === -1) return;
        state.currentTurnIndex = idx;
        state.turnDrawCount = 0;
        state.drawnCard = null;
        state.phase = 'DRAW';
        addLog(`Host gave the active turn to ${state.players[idx].name}.`);
        renderAll();
        scheduleBotIfNeeded();
      });

      document.getElementById('adminPushDiscardBtn').addEventListener('click', () => {
        const [rank, suit] = document.getElementById('adminCardSelect').value.split('|');
        state.discardPile.push({ id: `${rank}-${suit}-${Math.random().toString(36).slice(2, 7)}`, rank, suit });
        state.matchRankLocked = false;
        addLog(`Host placed ${rank}${suit} onto the discard pile.`);
        renderAll();
      });

      document.getElementById('adminGrantQueenBtn').addEventListener('click', () => {
        state.pendingQueenPeeks += 1;
        state.phase = 'QUEEN_PEEK';
        addLog('Host granted +1 Queen peek.');
        renderAll();
      });

      document.getElementById('adminGrantJackBtn').addEventListener('click', () => {
        state.pendingJackSwaps += 1;
        state.jackSelection = { mySlot: null, targetPlayerId: null, targetSlot: null };
        state.phase = 'JACK_SWAP';
        addLog('Host granted +1 Jack swap.');
        renderAll();
      });

      document.getElementById('adminPeekCardBtn').addEventListener('click', () => {
        const pid = document.getElementById('adminTargetPlayer').value;
        const target = state.players.find(p => p.id === pid);
        if (!target || !target.hand.length) {
          showToast('Target player has no cards to peek at.');
          return;
        }
        const peekIdx = target.hand.findIndex((_, idx) => !target.knownSlots[idx]);
        const slotIndex = peekIdx !== -1 ? peekIdx : 0;
        const card = target.hand[slotIndex];
        target.knownSlots[slotIndex] = true;
        scheduleHideKnownSlot(target, slotIndex, 3500);

        const previewBox = document.getElementById('adminPeekPreview');
        document.getElementById('adminPeekCardVisual').innerHTML = createCardHTML(card, 'w-14 h-20');
        document.getElementById('adminPeekTitle').textContent = `${target.name} · Slot #${slotIndex + 1}`;
        document.getElementById('adminPeekSubtext').textContent = `Card: ${card.rank}${card.suit} (${cardPoints(card)} pts)`;
        previewBox.classList.remove('hidden');

        addLog(`Host peeked at ${target.name}'s slot #${slotIndex + 1} (${card.rank}${card.suit}).`);
        renderAll();
      });

      document.getElementById('adminHidePeekBtn').addEventListener('click', () => {
        document.getElementById('adminPeekPreview').classList.add('hidden');
      });

      document.getElementById('adminUnlockMatchBtn').addEventListener('click', () => {
        state.matchRankLocked = !state.matchRankLocked;
        addLog(`Host ${state.matchRankLocked ? 'locked' : 'unlocked'} discard matching.`);
        renderAll();
      });

      document.getElementById('adminResetDrawBtn').addEventListener('click', () => {
        state.turnDrawCount = 0;
        state.drawnCard = null;
        state.phase = 'DRAW';
        addLog('Host reset the current draw step.');
        renderAll();
      });

      const btnRules = document.getElementById('btnRules');
      const btnCloseRules = document.getElementById('btnCloseRules');
      const rulesModal = document.getElementById('rulesModal');
      if (btnRules && rulesModal) btnRules.addEventListener('click', () => rulesModal.classList.remove('hidden'));
      if (btnCloseRules && rulesModal) btnCloseRules.addEventListener('click', () => rulesModal.classList.add('hidden'));

      const btnCloseJackReveal = document.getElementById('btnCloseJackReveal');
      const jackRevealModal = document.getElementById('jackRevealModal');
      if (btnCloseJackReveal && jackRevealModal) {
        btnCloseJackReveal.addEventListener('click', () => jackRevealModal.classList.add('hidden'));
      }

      const btnPlayAgainModal = document.getElementById('btnPlayAgainModal');
      const gameOverModal = document.getElementById('gameOverModal');
      if (btnPlayAgainModal) {
        btnPlayAgainModal.addEventListener('click', () => {
          if (gameOverModal) gameOverModal.classList.add('hidden');
          initGame(selectedMenuBots);
        });
      }

      const btnOpenMenuFromEnd = document.getElementById('btnOpenMenuFromEnd');
      if (btnOpenMenuFromEnd) {
        btnOpenMenuFromEnd.addEventListener('click', () => {
          if (gameOverModal) gameOverModal.classList.add('hidden');
          openMenuToTitle(true);
        });
      }

      const btnHostWebsite = document.getElementById('btnHostWebsite');
      const publishSiteModal = document.getElementById('publishSiteModal');
      const btnClosePublishSite = document.getElementById('btnClosePublishSite');
      const btnDownloadStandaloneHtml = document.getElementById('btnDownloadStandaloneHtml');
      const btnCopySiteChecklist = document.getElementById('btnCopySiteChecklist');

      if (btnHostWebsite && publishSiteModal) {
        btnHostWebsite.addEventListener('click', () => publishSiteModal.classList.remove('hidden'));
      }
      if (btnClosePublishSite && publishSiteModal) {
        btnClosePublishSite.addEventListener('click', () => publishSiteModal.classList.add('hidden'));
      }
      if (btnDownloadStandaloneHtml) {
        btnDownloadStandaloneHtml.addEventListener('click', () => {
          try {
            const fullSource = `<!DOCTYPE html>\n<html lang="en">\n${document.documentElement.innerHTML}\n</html>`;
            const blob = new Blob([fullSource], { type: 'text/html;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const anchor = document.createElement('a');
            anchor.href = url;
            anchor.download = 'index.html';
            document.body.appendChild(anchor);
            anchor.click();
            document.body.removeChild(anchor);
            setTimeout(() => URL.revokeObjectURL(url), 1500);
            showToast('Downloaded index.html ready to upload!');
          } catch (_) {
            showToast('Use Copy Hosting Steps or copy the editor code into index.html.');
          }
        });
      }
      if (btnCopySiteChecklist) {
        btnCopySiteChecklist.addEventListener('click', () => {
          copyTextWithFallback(
            'Save Duchess as index.html and upload it to Netlify Drop (app.netlify.com/drop), GitHub Pages, or Vercel to get a real https:// website link to share with friends.',
            'Copied hosting steps!'
          );
        });
      }
    }

    window.addEventListener('DOMContentLoaded', () => {
      attachEvents();
      applyRoomCode('DUCH1');
      initGame(2);
      openMenuToTitle(true);
    });
  </script>

  <script type="module">
    import { initializeApp } from 'https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js';
    import { getAuth, signInAnonymously, signInWithCustomToken } from 'https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js';
    import { getFirestore, doc, setDoc, getDoc, onSnapshot } from 'https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js';

    const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
    const rawConfig = typeof __firebase_config !== 'undefined' ? __firebase_config : '';
    let db = null;
    let auth = null;
    let currentUser = null;
    let roomUnsubscribe = null;
    let isApplyingRemoteRoom = false;

    function getRoomDocRef(roomCode) {
      if (!db) return null;
      return doc(db, 'artifacts', appId, 'public', 'data', 'duchess_rooms', roomCode);
    }

    async function ensureOnlineAuth() {
      if (!rawConfig || db) return Boolean(db);
      try {
        const parsedConfig = typeof rawConfig === 'string' ? JSON.parse(rawConfig) : rawConfig;
        if (!parsedConfig || !parsedConfig.apiKey) return false;
        const app = initializeApp(parsedConfig);
        auth = getAuth(app);
        db = getFirestore(app);
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
        currentUser = auth.currentUser;
        return Boolean(currentUser);
      } catch (err) {
        console.error('Online lobby init failed:', err);
        return false;
      }
    }

    function serializeRoomSnapshot() {
      return {
        roomCode: activeRoomCode,
        updatedAt: Date.now(),
        hostUid: currentUser ? currentUser.uid : 'local-host',
        deck: state.deck,
        discardPile: state.discardPile,
        currentTurnIndex: state.currentTurnIndex,
        turnNumber: state.turnNumber,
        roundNumber: state.roundNumber,
        phase: state.phase,
        duchessCallerId: state.duchessCallerId,
        duchessRemainingTurns: state.duchessRemainingTurns,
        logs: state.logs.slice(0, 30),
        players: state.players.map(p => ({
          id: p.id,
          uid: p.uid || (p.isBot ? null : (currentUser ? currentUser.uid : p.id)),
          name: p.name,
          isBot: Boolean(p.isBot),
          hand: p.hand
        }))
      };
    }

    function applyRemoteRoomSnapshot(data) {
      if (!data || !Array.isArray(data.players) || !data.players.length) return;
      isApplyingRemoteRoom = true;
      try {
        const localPlayer = getLocalPlayer();
        const savedKnown = localPlayer ? { ...localPlayer.knownSlots } : {};
        state.deck = Array.isArray(data.deck) ? data.deck : [];
        state.discardPile = Array.isArray(data.discardPile) ? data.discardPile : [];
        state.players = data.players.map(rp => {
          const isMe = currentUser && rp.uid && rp.uid === currentUser.uid && !rp.isBot;
          return {
            id: rp.id,
            uid: rp.uid || null,
            name: rp.name,
            isBot: Boolean(rp.isBot),
            hand: Array.isArray(rp.hand) ? rp.hand : [],
            knownSlots: isMe ? savedKnown : {}
          };
        });
        state.currentTurnIndex = Math.min(Number(data.currentTurnIndex) || 0, Math.max(0, state.players.length - 1));
        state.turnNumber = Number(data.turnNumber) || 1;
        state.roundNumber = Number(data.roundNumber) || 1;
        state.phase = data.phase || 'DRAW';
        state.duchessCallerId = data.duchessCallerId || null;
        state.duchessRemainingTurns = data.duchessRemainingTurns ?? null;
        if (Array.isArray(data.logs) && data.logs.length) {
          state.logs = data.logs;
        }
        renderAll();
        scheduleBotIfNeeded();
      } finally {
        isApplyingRemoteRoom = false;
      }
    }

    async function syncRoomStateToCloud() {
      if (selectedPlayMode !== 'online' || isApplyingRemoteRoom) return;
      const ready = await ensureOnlineAuth();
      if (!ready || !currentUser) return;
      const ref = getRoomDocRef(activeRoomCode);
      if (!ref) return;
      try {
        await setDoc(ref, serializeRoomSnapshot(), { merge: true });
      } catch (err) {
        console.error('Failed to sync room state:', err);
      }
    }

    async function joinOrCreateOnlineRoom(roomCode, nickname, botCount) {
      applyRoomCode(roomCode);
      localPlayerDisplayName = (nickname || 'You').trim() || 'You';
      const copyBtn = document.getElementById('btnCopyInviteLink');
      if (copyBtn) copyBtn.classList.remove('hidden');

      const ready = await ensureOnlineAuth();
      if (!ready || !currentUser) {
        initGame(botCount);
        showToast(`Room #${activeRoomCode} opened (${botCount} bots). Share code ${activeRoomCode} with friends.`);
        return;
      }

      const ref = getRoomDocRef(activeRoomCode);
      const snap = await getDoc(ref);

      if (snap.exists()) {
        const existing = snap.data();
        const alreadyIn = (existing.players || []).some(p => p.uid === currentUser.uid);
        if (!alreadyIn) {
          const updatedPlayers = (existing.players || []).map(p => ({ ...p }));
          const botSlotIdx = updatedPlayers.findIndex(p => p.isBot);
          if (botSlotIdx !== -1) {
            updatedPlayers[botSlotIdx] = {
              id: `player-${currentUser.uid.slice(0, 6)}`,
              uid: currentUser.uid,
              name: localPlayerDisplayName,
              isBot: false,
              hand: updatedPlayers[botSlotIdx].hand || []
            };
          } else {
            const deckCopy = Array.isArray(existing.deck) ? existing.deck.slice() : [];
            const dealtHand = [];
            for (let i = 0; i < 4; i++) {
              if (deckCopy.length) dealtHand.push(deckCopy.pop());
            }
            updatedPlayers.push({
              id: `player-${currentUser.uid.slice(0, 6)}`,
              uid: currentUser.uid,
              name: localPlayerDisplayName,
              isBot: false,
              hand: dealtHand
            });
            existing.deck = deckCopy;
          }
          existing.players = updatedPlayers;
          existing.updatedAt = Date.now();
          await setDoc(ref, existing);
        }
        applyRemoteRoomSnapshot(existing);
        showToast(`Joined online room #${activeRoomCode}!`);
      } else {
        initGame(botCount);
        const me = getLocalPlayer();
        if (me) me.uid = currentUser.uid;
        await setDoc(ref, serializeRoomSnapshot());
        showToast(`Created online room #${activeRoomCode} with ${botCount} bots.`);
      }

      if (roomUnsubscribe) roomUnsubscribe();
      roomUnsubscribe = onSnapshot(ref, (docSnap) => {
        if (!docSnap.exists()) return;
        const remoteData = docSnap.data();
        if (remoteData.updatedAt && !isApplyingRemoteRoom) {
          applyRemoteRoomSnapshot(remoteData);
        }
      }, (err) => {
        console.error('Room listener error:', err);
      });
    }

    const origSelectPlayMode = window.selectPlayMode || selectPlayMode;
    window.selectPlayMode = function(mode) {
      origSelectPlayMode(mode);
      const isOnline = mode === 'online';
      const botGrid = document.getElementById('botSelectorGrid');
      const onlineNote = document.getElementById('onlineNoBotsNote');
      const copyBtn = document.getElementById('btnCopyInviteLink');
      if (botGrid) botGrid.classList.toggle('hidden', isOnline);
      if (onlineNote) onlineNote.classList.toggle('hidden', !isOnline);
      if (copyBtn && !isOnline) copyBtn.classList.add('hidden');
      if (isOnline) {
        selectedMenuBots = 0;
        const toggleBotBtn = document.getElementById('btnToggleOnlineBots');
        if (toggleBotBtn) toggleBotBtn.textContent = '+ Add Bot';
      } else if (selectedMenuBots === 0) {
        selectedMenuBots = 2;
      }
    };

    const origAdvanceTurn = window.advanceTurn || advanceTurn;
    window.advanceTurn = function() {
      origAdvanceTurn();
      syncRoomStateToCloud();
    };

    document.addEventListener('DOMContentLoaded', () => {
      const toggleBotBtn = document.getElementById('btnToggleOnlineBots');
      if (toggleBotBtn) {
        toggleBotBtn.addEventListener('click', () => {
          selectedMenuBots = selectedMenuBots === 0 ? 1 : 0;
          toggleBotBtn.textContent = selectedMenuBots === 0 ? '+ Add Bot' : '0 Bots (Friends Only)';
          showToast(selectedMenuBots === 0 ? 'Online Lobby set to 0 bots.' : 'Added 1 bot seat for testing.');
        });
      }

      const startBtn = document.getElementById('btnStartFromMenu');
      if (startBtn) {
        startBtn.addEventListener('click', (e) => {
          if (selectedPlayMode === 'online') {
            e.stopImmediatePropagation();
            const nick = document.getElementById('menuNicknameInput').value.trim() || 'You';
            const roomVal = document.getElementById('menuRoomInput').value;
            document.getElementById('mainMenuModal').classList.add('hidden');
            joinOrCreateOnlineRoom(roomVal, nick, selectedMenuBots);
          }
        }, true);
      }

      const copyInviteBtn = document.getElementById('btnCopyInviteLink');
      if (copyInviteBtn) {
        copyInviteBtn.addEventListener('click', () => {
          const isShareableHttp = window.location.protocol === 'http:' || window.location.protocol === 'https:';
          if (!isShareableHttp) {
            copyTextWithFallback(
              `Join my Duchess room with code ${activeRoomCode}`,
              `Copied room code ${activeRoomCode} to share on WhatsApp!`
            );
            return;
          }
          const shareUrl = `${window.location.origin}${window.location.pathname}?room=${encodeURIComponent(activeRoomCode)}#room=${encodeURIComponent(activeRoomCode)}`;
          copyTextWithFallback(shareUrl, `Copied WhatsApp invite link for room #${activeRoomCode}!`);
        });
      }

      const params = new URLSearchParams(window.location.search);
      const hashMatch = (window.location.hash || '').match(/room=([A-Za-z0-9]+)/i);
      const roomParam = params.get('room') || (hashMatch ? hashMatch[1] : null);
      if (roomParam) {
        applyRoomCode(roomParam);
        selectedPlayMode = 'online';
        selectedMenuBots = 0;
        document.getElementById('mainMenuModal').classList.add('hidden');
        joinOrCreateOnlineRoom(roomParam, 'Friend', 0);
      }
    });
  </script>
</body>
</html>
