```html
<!DOCTYPE html>
<html lang="bn" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tournament Ulipur Season 1 | Free Fire Squad Tournament</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Archivo:wght@500;700;800;900&family=Hind+Siliguri:wght@400;500;600;700&display=swap');

    :root {
      --bg-main: #12100e;
      --surface-1: #1c1917;
      --surface-2: #262019;
      --text-main: #faf6f0;
      --text-dim: #b8ab9c;
      --border-color: #3a332a;
      --accent-orange: #ff6a00;
      --accent-text: #1a0e02;
      --gold-prize: #f5b921;
      --radius-base: 12px;

      --font-display: "Archivo", "Hind Siliguri", system-ui, sans-serif;
      --font-body: "Hind Siliguri", system-ui, sans-serif;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background-color: var(--bg-main);
      color: var(--text-main);
      font-family: var(--font-body);
      font-weight: 400;
      line-height: 1.6;
      overflow-x: hidden;
      margin: 0;
    }

    .font-display {
      font-family: var(--font-display);
      letter-spacing: -0.02em;
    }

    .font-body {
      font-family: var(--font-body);
    }

    .card-surface {
      background-color: var(--surface-1);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-base);
    }

    .card-surface-2 {
      background-color: var(--surface-2);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-base);
    }

    .btn-primary {
      background-color: var(--accent-orange);
      color: var(--accent-text);
      font-family: var(--font-body);
      font-weight: 700;
      border-radius: var(--radius-base);
      min-height: 48px;
      transition: transform 0.15s ease, filter 0.15s ease;
    }

    .btn-primary:hover {
      filter: brightness(1.08);
    }

    .btn-primary:active {
      transform: scale(0.985);
    }

    .btn-secondary {
      background-color: var(--surface-2);
      color: var(--text-main);
      border: 1px solid var(--border-color);
      font-family: var(--font-body);
      font-weight: 600;
      border-radius: var(--radius-base);
      min-height: 48px;
      transition: border-color 0.15s ease, background-color 0.15s ease;
    }

    .btn-secondary:hover {
      border-color: var(--accent-orange);
    }

    .input-field {
      background-color: var(--bg-main);
      color: var(--text-main);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-base);
      min-height: 48px;
      padding: 0.65rem 0.9rem;
      font-family: var(--font-body);
      font-size: 1rem;
      width: 100%;
      transition: border-color 0.15s ease;
    }

    .input-field::placeholder {
      color: #7c7165;
    }

    .input-field:focus {
      outline: none;
      border-color: var(--accent-orange);
    }

    .label-text {
      display: block;
      font-family: var(--font-body);
      font-weight: 600;
      font-size: 0.95rem;
      color: var(--text-main);
      margin-bottom: 0.35rem;
    }

    /* Subtle custom scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #12100e;
    }
    ::-webkit-scrollbar-thumb {
      background: #3a332a;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #ff6a00;
    }
  </style>
</head>
<body class="antialiased selection:bg-[#ff6a00] selection:text-[#1a0e02]">

  <!-- Top Sticky Navigation -->
  <header class="sticky top-0 z-40 border-b border-[#3a332a] bg-[#12100e]/95 backdrop-blur-md">
    <div class="max-w-5xl mx-auto px-4 py-3 flex items-center justify-between gap-2">
      <a href="#top" class="flex items-center gap-2.5 group">
        <div class="w-9 h-9 rounded-[10px] bg-[#1c1917] border border-[#3a332a] flex items-center justify-center shrink-0">
          <!-- Crisp Tactical Flame/Crosshair Emblem -->
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M12 2L14.8 7.5L21 8.5L16.5 13L17.6 19.2L12 16.2L6.4 19.2L7.5 13L3 8.5L9.2 7.5L12 2Z" stroke="#ff6a00" stroke-width="2" stroke-linejoin="round"/>
            <circle cx="12" cy="11.5" r="2.2" fill="#f5b921"/>
          </svg>
        </div>
        <div>
          <span class="font-display font-extrabold text-sm sm:text-base tracking-tight uppercase text-[#faf6f0] block leading-none">
            ULIPUR <span class="text-[#ff6a00]">S1</span>
          </span>
          <span class="text-[11px] text-[#b8ab9c] block leading-tight">Free Fire Squad</span>
        </div>
      </a>

      <nav class="hidden md:flex items-center gap-1 text-sm font-medium">
        <a href="#register" class="px-3 py-2 rounded-[10px] text-[#faf6f0] hover:bg-[#1c1917] transition">রেজিস্ট্রেশন</a>
        <a href="#status" class="px-3 py-2 rounded-[10px] text-[#faf6f0] hover:bg-[#1c1917] transition">স্ট্যাটাস চেক</a>
        <a href="#confirmed-teams" class="px-3 py-2 rounded-[10px] text-[#faf6f0] hover:bg-[#1c1917] transition">কনফার্মড টিম</a>
        <a href="#rules" class="px-3 py-2 rounded-[10px] text-[#faf6f0] hover:bg-[#1c1917] transition">নিয়মাবলি</a>
      </nav>

      <div class="flex items-center gap-2">
        <a href="#register" class="btn-primary px-3.5 py-2 text-xs sm:text-sm inline-flex items-center justify-center min-h-[40px]">
          রেজিস্ট্রেশন
        </a>
        <a href="#admin-section" class="btn-secondary px-3 py-2 text-xs sm:text-sm inline-flex items-center justify-center min-h-[40px] text-[#b8ab9c]" title="Organizer Admin Panel">
          Admin
        </a>
      </div>
    </div>

    <!-- Mobile Sub-navigation Bar -->
    <div class="md:hidden border-t border-[#3a332a]/70 bg-[#1c1917]/80 px-2 py-1.5 flex items-center justify-around text-xs font-semibold text-[#b8ab9c]">
      <a href="#register" class="py-1.5 px-2.5 rounded-[8px] hover:text-[#faf6f0]">রেজিস্ট্রেশন</a>
      <a href="#status" class="py-1.5 px-2.5 rounded-[8px] hover:text-[#faf6f0]">স্ট্যাটাস চেক</a>
      <a href="#confirmed-teams" class="py-1.5 px-2.5 rounded-[8px] hover:text-[#faf6f0]">কনফার্মড টিম</a>
      <a href="#rules" class="py-1.5 px-2.5 rounded-[8px] hover:text-[#faf6f0]">নিয়মাবলি</a>
    </div>
  </header>

  <!-- Toast / Inline Notification Banner -->
  <div id="toast-container" class="fixed bottom-4 left-4 right-4 sm:left-auto sm:right-6 sm:max-w-sm z-50 pointer-events-none flex flex-col gap-2"></div>

  <main id="top" class="max-w-5xl mx-auto px-4 pt-6 pb-16 space-y-12">

    <!-- 1. HERO SECTION -->
    <section class="card-surface p-5 sm:p-8 lg:p-10 relative overflow-hidden">
      <!-- Subtle geometric accent corner -->
      <div class="absolute top-0 right-0 w-40 h-40 pointer-events-none opacity-15" aria-hidden="true">
        <svg viewBox="0 0 160 160" fill="none" class="w-full h-full">
          <path d="M160 0H40L160 120V0Z" fill="#ff6a00"/>
          <path d="M160 0H95L160 65V0Z" fill="#f5b921"/>
        </svg>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-7 items-center">
        <!-- Left Content -->
        <div class="lg:col-span-8 space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-[12px] bg-[#262019] border border-[#3a332a]">
            <span class="w-2 h-2 rounded-full bg-[#ff6a00]"></span>
            <span class="font-display font-bold text-xs uppercase tracking-wider text-[#faf6f0]">
              Free Fire · Squad Tournament
            </span>
          </div>

          <h1 class="font-display font-black uppercase text-3xl sm:text-5xl lg:text-[3.35rem] leading-[1.03] text-[#faf6f0]">
            TOURNAMENT ULIPUR <span class="text-[#ff6a00]">SEASON 1</span>
          </h1>

          <p class="text-[#b8ab9c] text-base sm:text-lg max-w-2xl">
            উলিপুরের সেরা ফ্রি ফায়ার স্কোয়াডগুলোর জন্য উন্মুক্ত টুর্নামেন্ট। সম্পূর্ণ বিনামূল্যে আপনার ৪ জনের স্কোয়াড রেজিস্ট্রেশন করুন এবং জিতে নিন আকর্ষণীয় প্রাইজ পুল।
          </p>

          <div class="pt-1 flex flex-col sm:flex-row gap-3">
            <a href="#register" class="btn-primary px-6 py-3 text-base inline-flex items-center justify-center gap-2">
              <span>এখনই রেজিস্ট্রেশন করুন</span>
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
            </a>
            <a href="#status" class="btn-secondary px-5 py-3 text-base inline-flex items-center justify-center">
              রেজিস্ট্রেশন স্ট্যাটাস দেখুন
            </a>
          </div>
        </div>

        <!-- Right Crisp Tactical Squad Illustration -->
        <div class="lg:col-span-4 flex justify-center">
          <div class="w-full max-w-[270px] bg-[#262019] border border-[#3a332a] rounded-[12px] p-5 flex flex-col items-center text-center">
            <svg viewBox="0 0 220 180" class="w-full h-auto" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Free Fire Squad Tactical Emblem">
              <!-- Outer Tactical Hexagon Shield -->
              <path d="M110 12L178 44V104C178 140 148 162 110 170C72 162 42 140 42 104V44L110 12Z" fill="#12100e" stroke="#3a332a" stroke-width="2.5"/>
              <path d="M110 22L168 50V102C168 132 142 151 110 158C78 151 52 132 52 102V50L110 22Z" stroke="#ff6a00" stroke-width="1.5" stroke-dasharray="6 4"/>
              
              <!-- Crosshair Reticle -->
              <circle cx="110" cy="88" r="34" stroke="#ff6a00" stroke-width="2"/>
              <circle cx="110" cy="88" r="18" stroke="#f5b921" stroke-width="1.5"/>
              <line x1="110" y1="44" x2="110" y2="62" stroke="#ff6a00" stroke-width="2.5" stroke-linecap="round"/>
              <line x1="110" y1="114" x2="110" y2="132" stroke="#ff6a00" stroke-width="2.5" stroke-linecap="round"/>
              <line x1="66" y1="88" x2="84" y2="88" stroke="#ff6a00" stroke-width="2.5" stroke-linecap="round"/>
              <line x1="136" y1="88" x2="154" y2="88" stroke="#ff6a00" stroke-width="2.5" stroke-linecap="round"/>

              <!-- Center Flame / Trophy Core -->
              <path d="M110 70C114 77 120 82 120 89C120 95.5 115.5 100 110 100C104.5 100 100 95.5 100 89C100 85.5 101.8 82.5 104 80C104 83 106 84.5 107.5 84.5C106.5 79.5 108 74.5 110 70Z" fill="#f5b921"/>

              <!-- 4 Squad Player Nodes -->
              <rect x="20" y="64" width="24" height="24" rx="6" fill="#1c1917" stroke="#ff6a00" stroke-width="1.5"/>
              <text x="32" y="80" text-anchor="middle" fill="#faf6f0" font-family="Archivo, sans-serif" font-weight="800" font-size="10">P1</text>

              <rect x="176" y="64" width="24" height="24" rx="6" fill="#1c1917" stroke="#ff6a00" stroke-width="1.5"/>
              <text x="188" y="80" text-anchor="middle" fill="#faf6f0" font-family="Archivo, sans-serif" font-weight="800" font-size="10">P2</text>

              <rect x="26" y="106" width="24" height="24" rx="6" fill="#1c1917" stroke="#3a332a" stroke-width="1.5"/>
              <text x="38" y="122" text-anchor="middle" fill="#b8ab9c" font-family="Archivo, sans-serif" font-weight="800" font-size="10">P3</text>

              <rect x="170" y="106" width="24" height="24" rx="6" fill="#1c1917" stroke="#3a332a" stroke-width="1.5"/>
              <text x="182" y="122" text-anchor="middle" fill="#b8ab9c" font-family="Archivo, sans-serif" font-weight="800" font-size="10">P4</text>
            </svg>
            <div class="mt-2 pt-2 border-t border-[#3a332a] w-full flex items-center justify-between text-xs">
              <span class="text-[#b8ab9c]">ফরম্যাট</span>
              <span class="font-display font-bold uppercase text-[#f5b921]">CHAMPION RUSH</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Key Info Chips Grid -->
      <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 mt-7 pt-6 border-t border-[#3a332a]">
        <div class="card-surface-2 p-3.5">
          <span class="text-xs text-[#b8ab9c] block">মোড (Mode)</span>
          <span class="font-display font-extrabold text-base text-[#faf6f0] mt-0.5 block">SQUAD (৪ জন)</span>
        </div>

        <div class="card-surface-2 p-3.5">
          <span class="text-xs text-[#b8ab9c] block">ফরম্যাট (Format)</span>
          <span class="font-display font-extrabold text-base text-[#faf6f0] mt-0.5 block">CHAMPION RUSH</span>
        </div>

        <div class="card-surface-2 p-3.5">
          <span class="text-xs text-[#b8ab9c] block">এন্ট্রি ফি (Entry)</span>
          <span class="font-bold text-base text-[#4ade80] mt-0.5 block">সম্পূর্ণ ফ্রি (FREE)</span>
        </div>

        <div class="card-surface-2 p-3.5 border-[#f5b921]/50">
          <span class="text-xs text-[#b8ab9c] block">প্রাইজ পুল (Prize)</span>
          <span class="font-display font-black text-lg text-[#f5b921] mt-0.5 block">৳2,000</span>
        </div>

        <div class="card-surface-2 p-3.5">
          <span class="text-xs text-[#b8ab9c] block">তারিখ (Date)</span>
          <span class="font-display font-bold text-sm text-[#faf6f0] mt-0.5 block">Sat, 5 Dec 2026</span>
        </div>

        <div class="card-surface-2 p-3.5">
          <span class="text-xs text-[#b8ab9c] block">সময় (Time)</span>
          <span class="font-display font-extrabold text-base text-[#ff6a00] mt-0.5 block">8:00 PM (BST)</span>
        </div>
      </div>
    </section>

    <!-- 2. REGISTRATION FORM SECTION -->
    <section id="register" class="scroll-mt-24 space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-[#ff6a00] block">FREE ENTRY · 4-PLAYER SQUAD</span>
          <h2 class="font-display font-black uppercase text-2xl sm:text-3xl text-[#faf6f0]">
            TEAM REGISTRATION
          </h2>
        </div>
        <p class="text-sm text-[#b8ab9c]">
          সঠিক তথ্য দিয়ে ফর্মটি পূরণ করুন। এন্ট্রি সম্পূর্ণ ফ্রি।
        </p>
      </div>

      <!-- Entry Pass Result (Shown after successful registration) -->
      <div id="entry-pass-card" class="hidden card-surface p-5 sm:p-7 border-2 border-[#ff6a00]">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-4 border-b border-[#3a332a]">
          <div>
            <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-[8px] bg-[#f5b921]/15 text-[#f5b921] text-xs font-bold">
              ● স্ট্যাটাস: Pending (অপেক্ষমাণ)
            </span>
            <h3 class="font-display font-black uppercase text-xl sm:text-2xl text-[#faf6f0] mt-2">
              REGISTRATION SUBMITTED!
            </h3>
            <p class="text-sm text-[#b8ab9c]">আপনার দলের রেজিস্ট্রেশন সফলভাবে জমা হয়েছে। নিচের তথ্যগুলো সংরক্ষণ করুন।</p>
          </div>
          <div class="bg-[#262019] border border-[#3a332a] rounded-[12px] px-4 py-3 text-center shrink-0">
            <span class="text-xs text-[#b8ab9c] block">স্লট নম্বর (Slot)</span>
            <span id="pass-slot" class="font-display font-black text-3xl text-[#ff6a00]">#01</span>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 py-5">
          <div class="card-surface-2 p-4">
            <span class="text-xs text-[#b8ab9c] block">দলের নাম (Team Name)</span>
            <span id="pass-team-name" class="font-display font-extrabold text-lg text-[#faf6f0] mt-0.5 block break-words">—</span>
          </div>

          <div class="card-surface-2 p-4 sm:col-span-2 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <span class="text-xs text-[#b8ab9c] block">রেজিস্ট্রেশন কোড (Registration Code)</span>
              <span id="pass-reg-code" class="font-display font-black text-xl tracking-wider text-[#f5b921] mt-0.5 block">TUS1-0000</span>
            </div>
            <button type="button" id="copy-code-btn" class="btn-secondary px-4 py-2 text-sm inline-flex items-center justify-center gap-2 shrink-0">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
              <span>কোড কপি করুন</span>
            </button>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row gap-3 pt-2">
          <button type="button" id="register-another-btn" class="btn-secondary px-5 py-3 text-sm">
            আরেকটি দল রেজিস্ট্রেশন করুন
          </button>
          <a href="#status" class="btn-primary px-5 py-3 text-sm inline-flex items-center justify-center">
            স্ট্যাটাস চেক সেকশনে যান
          </a>
        </div>
      </div>

      <!-- Registration Form -->
      <form id="registration-form" class="card-surface p-5 sm:p-7 space-y-6" novalidate>
        <!-- Team & Captain Details -->
        <div>
          <h3 class="font-display font-extrabold uppercase text-base text-[#ff6a00] mb-4 flex items-center gap-2">
            <span>01. TEAM & CAPTAIN INFO</span>
            <span class="text-xs font-body font-normal text-[#b8ab9c] normal-case">(দলের ও ক্যাপ্টেনের তথ্য)</span>
          </h3>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <label for="teamName" class="label-text">দলের নাম (Team Name) <span class="text-[#ff6a00]">*</span></label>
              <input type="text" id="teamName" name="teamName" class="input-field" placeholder="Ulipur Warriors" required maxlength="40" />
            </div>

            <div>
              <label for="captainName" class="label-text">ক্যাপ্টেনের নাম (Captain Name) <span class="text-[#ff6a00]">*</span></label>
              <input type="text" id="captainName" name="captainName" class="input-field" placeholder="আপনার পূর্ণ নাম লিখুন" required maxlength="50" />
            </div>

            <div>
              <label for="captainWhatsapp" class="label-text">ক্যাপ্টেনের হোয়াটসঅ্যাপ নম্বর (WhatsApp Number) <span class="text-[#ff6a00]">*</span></label>
              <input type="tel" id="captainWhatsapp" name="captainWhatsapp" class="input-field" placeholder="01XXXXXXXXX" required maxlength="20" />
              <span class="text-xs text-[#b8ab9c] mt-1 block">ম্যাচের আগে এই নম্বরে Room ID ও Password পাঠানো হবে।</span>
            </div>

            <div>
              <label for="captainEmail" class="label-text">ক্যাপ্টেনের ইমেইল ঠিকানা (Email Address) <span class="text-[#ff6a00]">*</span></label>
              <input type="email" id="captainEmail" name="captainEmail" class="input-field" placeholder="captain@example.com" required maxlength="80" />
            </div>
          </div>
        </div>

        <!-- 4 Players Squad Roster -->
        <div class="pt-2 border-t border-[#3a332a]">
          <h3 class="font-display font-extrabold uppercase text-base text-[#ff6a00] mb-4 flex items-center gap-2">
            <span>02. SQUAD ROSTER (4 PLAYERS)</span>
            <span class="text-xs font-body font-normal text-[#b8ab9c] normal-case">(৪ জন খেলোয়াড়ের ইন-গেম নাম ও UID)</span>
          </h3>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <!-- Player 1 -->
            <div class="card-surface-2 p-4 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-extrabold text-sm uppercase text-[#faf6f0]">PLAYER 1 (CAPTAIN)</span>
                <span class="text-xs px-2 py-0.5 rounded bg-[#ff6a00]/20 text-[#ff6a00] font-semibold">ক্যাপ্টেন</span>
              </div>
              <div>
                <label for="p1Ign" class="label-text text-xs text-[#b8ab9c]">ইন-গেম নাম (In-
