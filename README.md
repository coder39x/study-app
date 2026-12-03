<!DOCTYPE html>
<html lang="en" data-theme="white">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>AMSA — Settings and Activity</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    /* =========================================================================
       THEME SYSTEM (CSS Custom Properties for White, Black, Blue, Green, Yellow)
       ========================================================================= */
    :root {
      --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      --transition-speed: 0.25s;
    }

    /* 1. WHITE THEME (Crisp Meta Light Mode) */
    [data-theme="white"] {
      --bg-outer: #e5e7eb;
      --bg-app: #ffffff;
      --bg-card: #f5f6f8;
      --bg-card-hover: #ebedf0;
      --bg-input: #eff1f3;
      --bg-header: rgba(255, 255, 255, 0.92);
      --text-primary: #0f1419;
      --text-secondary: #536471;
      --text-muted: #71767b;
      --border-color: #e6e8ec;
      --divider-thick: #f1f3f5;
      --accent: #0064e0;
      --accent-soft: rgba(0, 100, 224, 0.1);
      --accent-text: #ffffff;
      --toggle-off: #cbd5e1;
      --toggle-on: #0064e0;
      --danger: #e11d48;
      --phone-bezel: #18181b;
      --shadow-card: 0 2px 10px rgba(0, 0, 0, 0.04);
    }

    /* 2. BLACK THEME (True AMOLED Dark Mode) */
    [data-theme="black"] {
      --bg-outer: #09090b;
      --bg-app: #000000;
      --bg-card: #121212;
      --bg-card-hover: #1c1c1e;
      --bg-input: #1c1c1e;
      --bg-header: rgba(0, 0, 0, 0.92);
      --text-primary: #f8fafc;
      --text-secondary: #94a3b8;
      --text-muted: #64748b;
      --border-color: #1f2023;
      --divider-thick: #0d0d0f;
      --accent: #3b82f6;
      --accent-soft: rgba(59, 130, 246, 0.16);
      --accent-text: #ffffff;
      --toggle-off: #334155;
      --toggle-on: #3b82f6;
      --danger: #fb7185;
      --phone-bezel: #27272a;
      --shadow-card: 0 4px 14px rgba(0, 0, 0, 0.45);
    }

    /* 3. BLUE THEME (Ocean / Meta Royal Blue Mode) */
    [data-theme="blue"] {
      --bg-outer: #dbeafe;
      --bg-app: #f0f7ff;
      --bg-card: #ffffff;
      --bg-card-hover: #e0f0ff;
      --bg-input: #e1effe;
      --bg-header: rgba(240, 247, 255, 0.92);
      --text-primary: #0c2340;
      --text-secondary: #3b5984;
      --text-muted: #5d7ba6;
      --border-color: #cfe3fa;
      --divider-thick: #e3f0ff;
      --accent: #0055d4;
      --accent-soft: rgba(0, 85, 212, 0.12);
      --accent-text: #ffffff;
      --toggle-off: #b8d4f8;
      --toggle-on: #0055d4;
      --danger: #dc2626;
      --phone-bezel: #0f294a;
      --shadow-card: 0 3px 12px rgba(0, 85, 212, 0.07);
    }

    /* 4. GREEN THEME (Emerald / Forest Mint Mode) */
    [data-theme="green"] {
      --bg-outer: #d1fae5;
      --bg-app: #f2fbf7;
      --bg-card: #ffffff;
      --bg-card-hover: #e2f7ed;
      --bg-input: #e3f5ec;
      --bg-header: rgba(242, 251, 247, 0.92);
      --text-primary: #062c1e;
      --text-secondary: #2d5a47;
      --text-muted: #4f7d69;
      --border-color: #c6ebd9;
      --divider-thick: #e4f5ed;
      --accent: #059669;
      --accent-soft: rgba(5, 150, 105, 0.12);
      --accent-text: #ffffff;
      --toggle-off: #a7dfc5;
      --toggle-on: #059669;
      --danger: #dc2626;
      --phone-bezel: #063724;
      --shadow-card: 0 3px 12px rgba(5, 150, 105, 0.07);
    }

    /* 5. YELLOW THEME (Solar Amber / High-Contrast Warm Gold Mode) */
    [data-theme="yellow"] {
      --bg-outer: #fef08a;
      --bg-app: #fffbeb;
      --bg-card: #ffffff;
      --bg-card-hover: #fef3c7;
      --bg-input: #fef3c7;
      --bg-header: rgba(255, 251, 235, 0.94);
      --text-primary: #271a04;
      --text-secondary: #684912;
      --text-muted: #8a6624;
      --border-color: #fde68a;
      --divider-thick: #fef3c7;
      --accent: #d97706;
      --accent-soft: rgba(217, 119, 6, 0.14);
      --accent-text: #ffffff;
      --toggle-off: #fcd34d;
      --toggle-on: #d97706;
      --danger: #dc2626;
      --phone-bezel: #3b2606;
      --shadow-card: 0 3px 12px rgba(217, 119, 6, 0.08);
    }

    /* =========================================================================
       GLOBAL & PHONE FRAME STYLES
       ========================================================================= */
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      transition: background-color var(--transition-speed) ease,
                  color var(--transition-speed) ease,
                  border-color var(--transition-speed) ease;
    }

    body {
      margin: 0;
      font-family: var(--font-sans);
      background-color: var(--bg-outer);
      color: var(--text-primary);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow-x: hidden;
    }

    /* Responsive Mobile Frame: Full viewport on mobile, realistic device frame on desktop */
    .device-shell {
      width: 100%;
      height: 100vh;
      height: 100dvh;
      background-color: var(--bg-app);
      position: relative;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    @media (min-width: 520px) {
      body {
        padding: 20px;
      }
      .device-shell {
        width: 412px;
        height: 856px;
        max-height: 92vh;
        border-radius: 44px;
        border: 10px solid var(--phone-bezel);
        box-shadow: 0 28px 70px rgba(0, 0, 0, 0.28), 0 0 0 1px rgba(255,255,255,0.12);
      }
    }

    /* Custom subtle scrollbar */
    .scroll-area {
      flex: 1;
      overflow-y: auto;
      overflow-x: hidden;
      scroll-behavior: smooth;
    }
    .scroll-area::-webkit-scrollbar {
      width: 4px;
    }
    .scroll-area::-webkit-scrollbar-track {
      background: transparent;
    }
    .scroll-area::-webkit-scrollbar-thumb {
      background: var(--border-color);
      border-radius: 9999px;
    }

    /* Surface & Typography Helpers */
    .app-header {
      background-color: var(--bg-header);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border-color);
    }

    .meta-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-color);
      box-shadow: var(--shadow-card);
    }

    .search-box {
      background-color: var(--bg-input);
      color: var(--text-primary);
    }
    .search-box::placeholder {
      color: var(--text-muted);
    }

    .settings-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 13px 16px;
      cursor: pointer;
      user-select: none;
      border-radius: 12px;
      margin: 0 6px;
    }
    .settings-row:hover {
      background-color: var(--bg-card-hover);
    }
    .settings-row:active {
      transform: scale(0.992);
    }

    .section-divider {
      height: 6px;
      background-color: var(--divider-thick);
      border-top: 1px solid var(--border-color);
      border-bottom: 1px solid var(--border-color);
      margin: 8px 0;
    }

    .section-label {
      font-size: 13px;
      font-weight: 700;
      color: var(--text-secondary);
      padding: 14px 22px 6px 22px;
      letter-spacing: -0.01em;
    }

    /* iOS / Meta Smooth Toggle Switch */
    .meta-switch {
      position: relative;
      width: 46px;
      height: 26px;
      border-radius: 9999px;
      background-color: var(--toggle-off);
      transition: background-color 0.22s cubic-bezier(0.4, 0, 0.2, 1);
      flex-shrink: 0;
      cursor: pointer;
    }
    .meta-switch.active {
      background-color: var(--toggle-on);
    }
    .meta-switch-knob {
      position: absolute;
      top: 3px;
      left: 3px;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background-color: #ffffff;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.28);
      transition: transform 0.22s cubic-bezier(0.34, 1.56, 0.64, 1);
    }
    .meta-switch.active .meta-switch-knob {
      transform: translateX(20px);
    }

    /* Sub-page slide drawer */
    .subpage-view {
      position: absolute;
      inset: 0;
      background-color: var(--bg-app);
      z-index: 30;
      display: flex;
      flex-direction: column;
      transform: translateX(100%);
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
      pointer-events: none;
    }
    .subpage-view.open {
      transform: translateX(0);
      pointer-events: auto;
    }

    /* Toast notification */
    .toast-banner {
      position: absolute;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(90px);
      background-color: var(--text-primary);
      color: var(--bg-app);
      padding: 10px 18px;
      border-radius: 9999px;
      font-size: 13px;
      font-weight: 600;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.25);
      z-index: 50;
      opacity: 0;
      pointer-events: none;
      white-space: nowrap;
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.22s ease;
    }
    .toast-banner.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    /* Theme swatch ring */
    .theme-pill-btn {
      border: 2px solid transparent;
      transition: transform 0.18s ease, border-color 0.2s ease;
    }
    .theme-pill-btn.selected {
      border-color: var(--accent);
      transform: scale(1.04);
    }
  </style>
</head>
<body>

  <!-- =========================================================================
       MOBILE DEVICE CONTAINER
       ========================================================================= -->
  <div class="device-shell" id="deviceShell">

    <!-- Mobile Status Bar (Decorative for realistic phone feel) -->
    <div class="px-6 pt-2.5 pb-1 flex items-center justify-between text-[12px] font-semibold select-none shrink-0" style="color: var(--text-primary);">
      <span id="liveClock">9:41</span>
      <!-- Dynamic Island Pill -->
      <div class="hidden sm:block w-24 h-5 rounded-full bg-black/90 border border-white/10"></div>
      <div class="flex items-center gap-1.5">
        <!-- Signal -->
        <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="currentColor"><path d="M2 20h2v-4H2v4zm4 0h2v-7H6v7zm4 0h2v-10h-2v10zm4 0h2V7h-2v13zm4 0h2V4h-2v16z"/></svg>
        <!-- Wifi -->
        <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M5 12.55a11 11 0 0 1 14.08 0"/><path d="M1.42 9a16 16 0 0 1 21.16 0"/><path d="M8.53 16.11a6 6 0 0 1 6.95 0"/><circle cx="12" cy="20" r="1" fill="currentColor"/></svg>
        <!-- Battery -->
        <div class="w-5 h-2.5 rounded-[3px] border border-current p-[1px] flex items-center">
          <div class="w-full h-full rounded-[1px] bg-current"></div>
        </div>
      </div>
    </div>

    <!-- =========================================================================
         STICKY TOP HEADER
         ========================================================================= -->
    <header class="app-header px-4 py-3 flex items-center justify-between sticky top-0 z-20 shrink-0">
      <div class="flex items-center gap-3">
        <button onclick="showToast('Returned to AMSA Profile')" class="p-2 -ml-2 rounded-full hover:opacity-75 active:scale-95" aria-label="Back to Profile">
          <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M15 18l-6-6 6-6"/>
          </svg>
        </button>
        <div>
          <h1 class="text-[18px] font-bold tracking-tight leading-tight">Settings and activity</h1>
          <p class="text-[11px] font-medium" style="color: var(--text-muted);">@alex.amsa • AMSA ID</p>
        </div>
      </div>

      <!-- Quick Theme Switcher Pill in Header -->
      <button onclick="openSubpage('appearance')" class="flex items-center gap-1.5 px-2.5 py-1.5 rounded-full text-xs font-semibold border" style="background-color: var(--accent-soft); color: var(--accent); border-color: var(--border-color);">
        <span id="headerThemeDot" class="w-2.5 h-2.5 rounded-full" style="background-color: var(--accent);"></span>
        <span id="headerThemeLabel">White</span>
      </button>
    </header>

    <!-- =========================================================================
         MAIN SCROLLABLE SETTINGS FEED
         ========================================================================= -->
    <main class="scroll-area pb-10" id="mainSettingsScroll">

      <!-- 1. META-STYLE SEARCH BAR -->
      <div class="px-4 pt-3 pb-2">
        <div class="relative flex items-center">
          <svg class="w-4 h-4 absolute left-3.5 pointer-events-none" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round">
            <circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/>
          </svg>
          <input
            type="text"
            id="settingsSearchInput"
            placeholder="Search settings"
            class="search-box w-full pl-10 pr-9 py-2.5 rounded-xl text-[14px] font-medium outline-none"
            oninput="filterSettings(this.value)"
          />
          <button id="clearSearchBtn" onclick="clearSearch()" class="hidden absolute right-3 p-1 rounded-full" style="color: var(--text-muted);">
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M18 6 6 18M6 6l12 12"/></svg>
          </button>
        </div>
      </div>

      <!-- Empty Search State -->
      <div id="emptySearchState" class="hidden py-14 px-6 text-center">
        <div class="w-12 h-12 rounded-full mx-auto mb-3 flex items-center justify-center" style="background-color: var(--bg-card);">
          <svg class="w-6 h-6" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>
        </div>
        <p class="font-semibold text-[15px]">No settings found</p>
        <p class="text-[13px] mt-1" style="color: var(--text-secondary);">Try searching for "privacy", "theme", "password", or "notifications".</p>
      </div>

      <!-- 2. AMSA ACCOUNTS CENTER CARD (Modeled after Meta Accounts Center) -->
      <section id="accountsCenterCard" class="px-4 pt-2 pb-1 settings-block" data-keywords="accounts center profile personal details password security ad preferences meta id">
        <div class="meta-card rounded-2xl p-4">
          <!-- Brand Header -->
          <div class="flex items-center justify-between mb-3">
            <div class="flex items-center gap-2">
              <!-- Infinity / AMSA Unified Logo -->
              <div class="w-6 h-6 rounded-lg flex items-center justify-center font-extrabold text-xs" style="background-color: var(--accent); color: var(--accent-text);">
                A
              </div>
              <span class="font-bold text-[15px] tracking-tight">AMSA Accounts Center</span>
            </div>
            <span class="text-[11px] font-semibold px-2 py-0.5 rounded-full" style="background-color: var(--accent-soft); color: var(--accent);">Unified ID</span>
          </div>

          <p class="text-[12.5px] leading-relaxed mb-3.5" style="color: var(--text-secondary);">
            Manage your connected experiences and account settings across AMSA Social, AMSA Pay, and AMSA Cloud.
          </p>

          <!-- Connected Profile Row -->
          <div onclick="openSubpage('accountsCenter')" class="flex items-center justify-between p-2.5 -mx-1 rounded-xl cursor-pointer mb-2" style="background-color: var(--bg-input);">
            <div class="flex items-center gap-3">
              <div class="relative">
                <img
                  src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=120&q=80"
                  onerror="this.src='https://placehold.co/96x96/0064e0/ffffff?text=AM'"
                  alt="Alex Mercer"
                  class="w-11 h-11 rounded-full object-cover border-2"
                  style="border-color: var(--accent);"
                />
                <span class="absolute -bottom-0.5 -right-0.5 w-4 h-4 rounded-full flex items-center justify-center text-[9px] font-bold border-2" style="background-color: var(--accent); color: #fff; border-color: var(--bg-card);">✓</span>
              </div>
              <div>
                <div class="font-bold text-[14px] leading-tight">Alex Mercer</div>
                <div class="text-[12px]" style="color: var(--text-secondary);">AMSA Social, AMSA Messenger • 2 profiles</div>
              </div>
            </div>
            <svg class="w-4 h-4 shrink-0" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>

          <!-- Quick Accounts Center Links -->
          <div class="space-y-1 mt-2">
            <div onclick="openSubpage('personalDetails')" class="flex items-center gap-3 py-2 px-1 rounded-lg cursor-pointer hover:opacity-80">
              <svg class="w-4 h-4 shrink-0" style="color: var(--text-secondary);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="4" width="18" height="16" rx="2"/><circle cx="9" cy="10" r="2"/><path d="M15 8h2"/><path d="M15 12h2"/><path d="M7 16h10"/></svg>
              <span class="text-[13.5px] font-medium">Personal details</span>
            </div>
            <div onclick="openSubpage('passwordSecurity')" class="flex items-center gap-3 py-2 px-1 rounded-lg cursor-pointer hover:opacity-80">
              <svg class="w-4 h-4 shrink-0" style="color: var(--text-secondary);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
              <span class="text-[13.5px] font-medium">Password and security</span>
            </div>
            <div onclick="openSubpage('adPreferences')" class="flex items-center gap-3 py-2 px-1 rounded-lg cursor-pointer hover:opacity-80">
              <svg class="w-4 h-4 shrink-0" style="color: var(--text-secondary);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 20V10"/><path d="M18 20V4"/><path d="M6 20v-4"/></svg>
              <span class="text-[13.5px] font-medium">Ad &amp; Data preferences</span>
            </div>
          </div>

          <button onclick="openSubpage('accountsCenter')" class="mt-3 pt-2.5 w-full text-left text-[13.5px] font-semibold border-t flex items-center justify-between" style="color: var(--accent); border-color: var(--border-color);">
            <span>See more in Accounts Center</span>
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </button>
        </div>
      </section>

      <!-- 3. APPEARANCE & THEMES (Interactive 5-Theme Selector Card) -->
      <div class="section-divider settings-divider"></div>
      <section class="settings-section" data-section="appearance">
        <div class="section-label flex items-center justify-between">
          <span>Appearance &amp; Themes</span>
          <span class="text-[11px] font-semibold" style="color: var(--accent);">5 Themes Available</span>
        </div>

        <div class="px-4 py-2 settings-block" data-keywords="theme appearance dark mode light mode white black blue green yellow color palette">
          <div class="meta-card rounded-2xl p-3.5">
            <div class="flex items-center justify-between mb-3">
              <div>
                <div class="text-[14px] font-semibold">AMSA Studio Palette</div>
                <div class="text-[12px]" style="color: var(--text-secondary);">Switch interface theme in real time</div>
              </div>
              <button onclick="openSubpage('appearance')" class="text-[12px] font-semibold" style="color: var(--accent);">Customize</button>
            </div>

            <!-- 5 Theme Swatch Pills -->
            <div class="grid grid-cols-5 gap-2" id="themeGridMain">
              <!-- White -->
              <button onclick="setTheme('white')" data-theme-btn="white" class="theme-pill-btn selected flex flex-col items-center gap-1.5 p-2 rounded-xl bg-white text-slate-900 shadow-sm">
                <span class="w-6 h-6 rounded-full border border-slate-300 bg-white flex items-center justify-center">
                  <span class="w-2.5 h-2.5 rounded-full bg-blue-600"></span>
                </span>
                <span class="text-[11px] font-bold">White</span>
              </button>

              <!-- Black -->
              <button onclick="setTheme('black')" data-theme-btn="black" class="theme-pill-btn flex flex-col items-center gap-1.5 p-2 rounded-xl bg-zinc-950 text-white shadow-sm">
                <span class="w-6 h-6 rounded-full border border-zinc-700 bg-black flex items-center justify-center">
                  <span class="w-2.5 h-2.5 rounded-full bg-blue-500"></span>
                </span>
                <span class="text-[11px] font-bold">Black</span>
              </button>

              <!-- Blue -->
              <button onclick="setTheme('blue')" data-theme-btn="blue" class="theme-pill-btn flex flex-col items-center gap-1.5 p-2 rounded-xl bg-blue-50 text-blue-950 shadow-sm">
                <span class="w-6 h-6 rounded-full border border-blue-300 bg-blue-600 flex items-center justify-center">
                  <span class="w-2 h-2 rounded-full bg-white"></span>
                </span>
                <span class="text-[11px] font-bold">Blue</span>
              </button>

              <!-- Green -->
              <button onclick="setTheme('green')" data-theme-btn="green" class="theme-pill-btn flex flex-col items-center gap-1.5 p-2 rounded-xl bg-emerald-50 text-emerald-950 shadow-sm">
                <span class="w-6 h-6 rounded-full border border-emerald-300 bg-emerald-600 flex items-center justify-center">
                  <span class="w-2 h-2 rounded-full bg-white"></span>
                </span>
                <span class="text-[11px] font-bold">Green</span>
              </button>

              <!-- Yellow -->
              <button onclick="setTheme('yellow')" data-theme-btn="yellow" class="theme-pill-btn flex flex-col items-center gap-1.5 p-2 rounded-xl bg-amber-50 text-amber-950 shadow-sm">
                <span class="w-6 h-6 rounded-full border border-amber-300 bg-amber-500 flex items-center justify-center">
                  <span class="w-2 h-2 rounded-full bg-white"></span>
                </span>
                <span class="text-[11px] font-bold">Yellow</span>
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. HOW YOU USE AMSA -->
      <div class="section-divider settings-divider"></div>
      <section class="settings-section" data-section="usage">
        <div class="section-label">How you use AMSA</div>

        <div onclick="openSubpage('saved')" class="settings-row settings-block" data-keywords="saved items bookmarks collections">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="m19 21-7-4-7 4V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v16z"/></svg>
            <span class="text-[14.5px] font-medium">Saved</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('archive')" class="settings-row settings-block" data-keywords="archive history stories posts">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/><path d="M12 7v5l4 2"/></svg>
            <span class="text-[14.5px] font-medium">Archive &amp; History</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('activity')" class="settings-row settings-block" data-keywords="your activity interactions likes comments watch history">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
            <span class="text-[14.5px] font-medium">Your activity</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('notifications')" class="settings-row settings-block" data-keywords="notifications push email sms alerts">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"/><path d="M10.3 21a1.94 1.94 0 0 0 3.4 0"/></svg>
            <span class="text-[14.5px] font-medium">Notifications</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-[12.5px]" style="color: var(--text-muted);">Push, Email</span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>

        <div onclick="openSubpage('timeManagement')" class="settings-row settings-block" data-keywords="time management screen time daily limit break reminder">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
            <span class="text-[14.5px] font-medium">Time management</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-[12.5px]" style="color: var(--text-muted);">42m avg</span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>
      </section>

      <!-- 5. WHO CAN SEE YOUR CONTENT -->
      <div class="section-divider settings-divider"></div>
      <section class="settings-section" data-section="privacy">
        <div class="section-label">Who can see your content</div>

        <!-- Account Privacy Direct Toggle -->
        <div class="settings-row settings-block" data-keywords="account privacy private public lock" onclick="toggleSwitch('privateAccountToggle', 'Private account')">
          <div class="flex items-center gap-3.5 pr-3">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
            <div>
              <div class="text-[14.5px] font-medium">Account privacy</div>
              <div class="text-[12px]" id="privacySubtext" style="color: var(--text-muted);">Public • Anyone can view posts</div>
            </div>
          </div>
          <div id="privateAccountToggle" class="meta-switch">
            <div class="meta-switch-knob"></div>
          </div>
        </div>

        <div onclick="openSubpage('closeFriends')" class="settings-row settings-block" data-keywords="close friends inner circle">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg>
            <span class="text-[14.5px] font-medium">Close Friends</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-[12.5px] font-semibold px-2 py-0.5 rounded-full" style="background-color: var(--accent-soft); color: var(--accent);">18</span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>

        <div onclick="openSubpage('blocked')" class="settings-row settings-block" data-keywords="blocked accounts block users">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><circle cx="12" cy="12" r="10"/><path d="m4.9 4.9 14.2 14.2"/></svg>
            <span class="text-[14.5px] font-medium">Blocked</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-[12.5px]" style="color: var(--text-muted);">4</span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>

        <div onclick="openSubpage('hideStoryLive')" class="settings-row settings-block" data-keywords="hide story and live viewers">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"/><line x1="1" y1="1" x2="23" y2="23"/></svg>
            <span class="text-[14.5px] font-medium">Hide story and live</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <!-- Activity Status Toggle -->
        <div class="settings-row settings-block" data-keywords="activity status online active now" onclick="toggleSwitch('activityStatusToggle', 'Show activity status')">
          <div class="flex items-center gap-3.5 pr-3">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="3" fill="currentColor"/></svg>
            <div>
              <div class="text-[14.5px] font-medium">Activity status</div>
              <div class="text-[12px]" style="color: var(--text-muted);">Show when you're active on AMSA</div>
            </div>
          </div>
          <div id="activityStatusToggle" class="meta-switch active">
            <div class="meta-switch-knob"></div>
          </div>
        </div>
      </section>

      <!-- 6. HOW OTHERS CAN INTERACT WITH YOU -->
      <div class="section-divider settings-divider"></div>
      <section class="settings-section" data-section="interactions">
        <div class="section-label">How others can interact with you</div>

        <div onclick="openSubpage('messagesReplies')" class="settings-row settings-block" data-keywords="messages and replies direct messages dm story replies">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>
            <span class="text-[14.5px] font-medium">Messages and story replies</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('tagsMentions')" class="settings-row settings-block" data-keywords="tags and mentions @mention photo tags">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><circle cx="12" cy="12" r="4"/><path d="M16 8v5a3 3 0 0 0 6 0v-1a10 10 0 1 0-3.92 7.94"/></svg>
            <span class="text-[14.5px] font-medium">Tags and mentions</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-[12.5px]" style="color: var(--text-muted);">Everyone</span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>

        <div onclick="openSubpage('comments')" class="settings-row settings-block" data-keywords="comments hidden words filter">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
            <span class="text-[14.5px] font-medium">Comments &amp; Hidden Words</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('sharingRemixes')" class="settings-row settings-block" data-keywords="sharing and remixes reposts">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><polyline points="17 1 21 5 17 9"/><path d="M3 11V9a4 4 0 0 1 4-4h14"/><polyline points="7 23 3 19 7 15"/><path d="M21 13v2a4 4 0 0 1-4 4H3"/></svg>
            <span class="text-[14.5px] font-medium">Sharing and remixes</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('restricted')" class="settings-row settings-block" data-keywords="restricted accounts">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M16 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="8.5" cy="7" r="4"/><line x1="18" y1="8" x2="23" y2="13"/><line x1="23" y1="8" x2="18" y2="13"/></svg>
            <span class="text-[14.5px] font-medium">Restricted accounts</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-[12.5px]" style="color: var(--text-muted);">1</span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>
      </section>

      <!-- 7. WHAT YOU SEE -->
      <div class="section-divider settings-divider"></div>
      <section class="settings-section" data-section="whatYouSee">
        <div class="section-label">What you see</div>

        <div onclick="openSubpage('favorites')" class="settings-row settings-block" data-keywords="favorites feed priority">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
            <span class="text-[14.5px] font-medium">Favorites</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-[12.5px]" style="color: var(--text-muted);">12</span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>

        <div onclick="openSubpage('muted')" class="settings-row settings-block" data-keywords="muted accounts silence posts stories">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M11 5L6 9H2v6h4l5 4V5z"/><line x1="23" y1="9" x2="17" y2="15"/><line x1="17" y1="9" x2="23" y2="15"/></svg>
            <span class="text-[14.5px] font-medium">Muted accounts</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-[12.5px]" style="color: var(--text-muted);">3</span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>

        <div onclick="openSubpage('contentPreferences')" class="settings-row settings-block" data-keywords="content preferences sensitive content feed algorithm">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><line x1="4" y1="21" x2="4" y2="14"/><line x1="4" y1="10" x2="4" y2="3"/><line x1="12" y1="21" x2="12" y2="12"/><line x1="12" y1="8" x2="12" y2="3"/><line x1="20" y1="21" x2="20" y2="16"/><line x1="20" y1="12" x2="20" y2="3"/><line x1="1" y1="14" x2="7" y2="14"/><line x1="9" y1="8" x2="15" y2="8"/><line x1="17" y1="16" x2="23" y2="16"/></svg>
            <span class="text-[14.5px] font-medium">Content preferences</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <!-- Hide Like and Share Counts Toggle -->
        <div class="settings-row settings-block" data-keywords="like and share counts hide likes" onclick="toggleSwitch('hideLikesToggle', 'Hide like & share counts')">
          <div class="flex items-center gap-3.5 pr-3">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>
            <div>
              <div class="text-[14.5px] font-medium">Like and share counts</div>
              <div class="text-[12px]" style="color: var(--text-muted);">Hide total counts on posts from others</div>
            </div>
          </div>
          <div id="hideLikesToggle" class="meta-switch">
            <div class="meta-switch-knob"></div>
          </div>
        </div>
      </section>

      <!-- 8. YOUR APP AND MEDIA -->
      <div class="section-divider settings-divider"></div>
      <section class="settings-section" data-section="appMedia">
        <div class="section-label">Your app and media</div>

        <div onclick="openSubpage('devicePermissions')" class="settings-row settings-block" data-keywords="device permissions camera microphone contacts location">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><rect x="5" y="2" width="14" height="20" rx="2" ry="2"/><line x1="12" y1="18" x2="12.01" y2="18"/></svg>
            <span class="text-[14.5px] font-medium">Device permissions</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('archivingDownloading')" class="settings-row settings-block" data-keywords="archiving and downloading save camera roll">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
            <span class="text-[14.5px] font-medium">Archiving and downloading</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('accessibility')" class="settings-row settings-block" data-keywords="accessibility captions translations text size">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><circle cx="12" cy="5" r="2"/><path d="m5 8 7 2 7-2"/><path d="M12 10v5"/><path d="m9 21 3-6 3 6"/></svg>
            <span class="text-[14.5px] font-medium">Accessibility &amp; Captions</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('language')" class="settings-row settings-block" data-keywords="language and region english translation">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>
            <span class="text-[14.5px] font-medium">Language &amp; Region</span>
          </div>
          <div class="flex items-center gap-2">
            <span id="selectedLangLabel" class="text-[12.5px]" style="color: var(--text-muted);">English</span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>

        <!-- Data Saver Toggle -->
        <div class="settings-row settings-block" data-keywords="data usage and media quality data saver hd upload" onclick="toggleSwitch('dataSaverToggle', 'Data Saver mode')">
          <div class="flex items-center gap-3.5 pr-3">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M5 12.55a11 11 0 0 1 14.08 0"/><path d="M8.53 16.11a6 6 0 0 1 6.95 0"/><circle cx="12" cy="20" r="1" fill="currentColor"/></svg>
            <div>
              <div class="text-[14.5px] font-medium">Data usage &amp; Data Saver</div>
              <div class="text-[12px]" style="color: var(--text-muted);">Reduce cellular data consumption</div>
            </div>
          </div>
          <div id="dataSaverToggle" class="meta-switch">
            <div class="meta-switch-knob"></div>
          </div>
        </div>
      </section>

      <!-- 9. FOR PROFESSIONALS & CREATORS -->
      <div class="section-divider settings-divider"></div>
      <section class="settings-section" data-section="professionals">
        <div class="section-label">For professionals &amp; creators</div>

        <div onclick="openSubpage('accountType')" class="settings-row settings-block" data-keywords="account type and tools creator business switch">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><rect x="2" y="7" width="20" height="14" rx="2" ry="2"/><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/></svg>
            <span class="text-[14.5px] font-medium">Account type and tools</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-[12.5px]" style="color: var(--text-muted);">Creator</span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>

        <div onclick="openSubpage('insights')" class="settings-row settings-block" data-keywords="insights and analytics reach engagement growth">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>
            <span class="text-[14.5px] font-medium">Insights &amp; Analytics</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('amsaPro')" class="settings-row settings-block" data-keywords="verified badge amsa pro subscription blue checkmark">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" style="color: var(--accent);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2l2.4 2.4 3.4-.4.4 3.4L20.6 9.8 19.2 13l1.4 3.2-2.4 2.4-.4 3.4-3.4-.4L12 24l-2.4-2.4-3.4.4-.4-3.4L3.4 16.2 4.8 13 3.4 9.8l2.4-2.4.4-3.4 3.4.4L12 2z"/><path d="m9 12 2 2 4-4"/></svg>
            <span class="text-[14.5px] font-medium">AMSA Verified &amp; Pro</span>
          </div>
          <span class="text-[11px] font-bold px-2 py-0.5 rounded-full" style="background-color: var(--accent-soft); color: var(--accent);">Active</span>
        </div>
      </section>

      <!-- 10. MORE INFO AND SUPPORT -->
      <div class="section-divider settings-divider"></div>
      <section class="settings-section" data-section="support">
        <div class="section-label">More info and support</div>

        <div onclick="openSubpage('helpCenter')" class="settings-row settings-block" data-keywords="help center support faq report a problem">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><circle cx="12" cy="12" r="10"/><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>
            <span class="text-[14.5px] font-medium">Help Center</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('privacyCenter')" class="settings-row settings-block" data-keywords="privacy center data policy encryption">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/><path d="m9 12 2 2 4-4"/></svg>
            <span class="text-[14.5px] font-medium">Privacy Center</span>
          </div>
          <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
        </div>

        <div onclick="openSubpage('accountStatus')" class="settings-row settings-block" data-keywords="account status guidelines standing">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
            <span class="text-[14.5px] font-medium">Account Status</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>

        <div onclick="openSubpage('aboutAmsa')" class="settings-row settings-block" data-keywords="about amsa version terms open source licenses">
          <div class="flex items-center gap-3.5">
            <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"><circle cx="12" cy="12" r="10"/><line x1="12" y1="16" x2="12" y2="12"/><line x1="12" y1="8" x2="12.01" y2="8"/></svg>
            <span class="text-[14.5px] font-medium">About AMSA</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-[12px]" style="color: var(--text-muted);">v4.12.0</span>
            <svg class="w-4 h-4" style="color: var(--text-muted);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m9 18 6-6-6-6"/></svg>
          </div>
        </div>
      </section>

      <!-- 11. LOGIN & ACCOUNT ACTIONS -->
      <div class="section-divider settings-divider"></div>
      <section class="settings-section pb-6" data-section="login">
        <div class="section-label">Login</div>

        <div onclick="openSubpage('addAccount')" class="settings-row settings-block" data-keywords="add account switch profile">
          <span class="text-[14.5px] font-semibold" style="color: var(--accent);">Add account</span>
        </div>

        <div onclick="openSubpage('logoutConfirm')" class="settings-row settings-block" data-keywords="log out sign out exit">
          <span class="text-[14.5px] font-semibold" style="color: var(--danger);">Log out</span>
        </div>

        <div onclick="showToast('Logged out of all AMSA profiles')" class="settings-row settings-block" data-keywords="log out all accounts">
          <span class="text-[14.5px] font-semibold" style="color: var(--danger);">Log out of all accounts</span>
        </div>

        <!-- Footer Branding -->
        <div class="mt-6 text-center px-6">
          <div class="inline-flex items-center gap-1.5 text-[12px] font-bold tracking-wide uppercase" style="color: var(--text-muted);">
            <span>AMSA</span>
            <span>•</span>
            <span>Accounts Center</span>
          </div>
          <p class="text-[11px] mt-1" style="color: var(--text-muted);">Unified privacy, security &amp; theme controls across all AMSA apps.</p>
        </div>
      </section>

    </main>

    <!-- =========================================================================
         DYNAMIC SUB-PAGE DRILL-DOWN DRAWER
         ========================================================================= -->
    <div id="subpageDrawer" class="subpage-view">
      <!-- Sub-page Sticky Header -->
      <div class="app-header px-4 py-3 flex items-center gap-3 shrink-0">
        <button onclick="closeSubpage()" class="p-2 -ml-2 rounded-full hover:opacity-75 active:scale-95" aria-label="Back">
          <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M15 18l-6-6 6-6"/>
          </svg>
        </button>
        <h2 id="subpageTitle" class="text-[17px] font-bold tracking-tight">Settings Detail</h2>
      </div>

      <!-- Sub-page Dynamic Body -->
      <div id="subpageBody" class="scroll-area p-4 space-y-4">
        <!-- Populated dynamically via JS -->
      </div>
    </div>

    <!-- Toast Feedback Pill -->
    <div id="toastBanner" class="toast-banner">Saved</div>

  </div>

  <!-- =========================================================================
       INTERACTIVE JAVASCRIPT LOGIC
       ========================================================================= -->
  <script>
    // Application State
    const appState = {
      theme: 'white',
      language: 'English (US)',
      toggles: {
        privateAccountToggle: false,
        activityStatusToggle: true,
        hideLikesToggle: false,
        dataSaverToggle: false,
        twoFactorToggle: true,
        loginAlertsToggle: true,
        pushNotifToggle: true,
        emailNotifToggle: false,
        smsNotifToggle: false,
        pauseAllToggle: false,
        autoCaptionsToggle: true,
        highContrastToggle: false
      }
    };

    const themeLabels = {
      white: 'White',
      black: 'Black',
      blue: 'Blue',
      green: 'Green',
      yellow: 'Yellow'
    };

    // Update live clock in status bar
    function updateClock() {
      const now = new Date();
      let hours = now.getHours();
      const mins = String(now.getMinutes()).padStart(2, '0');
      hours = hours % 12 || 12;
      document.getElementById('liveClock').textContent = `${hours}:${mins}`;
    }
    updateClock();
    setInterval(updateClock, 30000);

    // Toast notification helper
    let toastTimer;
    function showToast(message) {
      const toast = document.getElementById('toastBanner');
      toast.textContent = message;
      toast.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.remove('show');
      }, 2200);
    }

    // Switch Themes (White, Black, Blue, Green, Yellow)
    function setTheme(themeKey) {
      appState.theme = themeKey;
      document.documentElement.setAttribute('data-theme', themeKey);

      // Update header badge
      document.getElementById('headerThemeLabel').textContent = themeLabels[themeKey];

      // Highlight active swatch buttons across main view & subpage
      document.querySelectorAll('[data-theme-btn]').forEach(btn => {
        if (btn.getAttribute('data-theme-btn') === themeKey) {
          btn.classList.add('selected');
        } else {
          btn.classList.remove('selected');
        }
      });

      showToast(`${themeLabels[themeKey]} theme applied`);
    }

    // Toggle Switch Handler
    function toggleSwitch(toggleId, labelName) {
      appState.toggles[toggleId] = !appState.toggles[toggleId];
      const isOn = appState.toggles[toggleId];

      const el = document.getElementById(toggleId);
      if (el) {
        el.classList.toggle('active', isOn);
      }

      // Special UI updates for specific toggles
      if (toggleId === 'privateAccountToggle') {
        const sub = document.getElementById('privacySubtext');
        if (sub) {
          sub.textContent = isOn
            ? 'Private • Only approved followers can see posts'
            : 'Public • Anyone can view posts';
        }
      }

      showToast(`${labelName}: ${isOn ? 'On' : 'Off'}`);
    }

    // Live Search Filter
    function filterSettings(rawQuery) {
      const query = rawQuery.trim().toLowerCase();
      const clearBtn = document.getElementById('clearSearchBtn');
      clearBtn.classList.toggle('hidden', query.length === 0);

      const blocks = document.querySelectorAll('.settings-block');
      const sections = document.querySelectorAll('.settings-section');
      const dividers = document.querySelectorAll('.settings-divider');
      let totalMatches = 0;

      blocks.forEach(block => {
        const text = block.textContent.toLowerCase();
        const keywords = (block.getAttribute('data-keywords') || '').toLowerCase();
        const isMatch = !query || text.includes(query) || keywords.includes(query);
        block.style.display = isMatch ? '' : 'none';
        if (isMatch) totalMatches++;
      });

      sections.forEach(sec => {
        const visibleItems = Array.from(sec.querySelectorAll('.settings-block')).filter(el => el.style.display !== 'none');
        sec.style.display = visibleItems.length > 0 ? '' : 'none';
      });

      dividers.forEach(div => {
        div.style.display = query ? 'none' : '';
      });

      document.getElementById('emptySearchState').classList.toggle('hidden', totalMatches > 0);
    }

    function clearSearch() {
      const input = document.getElementById('settingsSearchInput');
      input.value = '';
      filterSettings('');
      input.focus();
    }

    // Sub-page Drawer System
    function openSubpage(pageKey) {
      const drawer = document.getElementById('subpageDrawer');
      const titleEl = document.getElementById('subpageTitle');
      const bodyEl = document.getElementById('subpageBody');

      const views = {
        accountsCenter: {
          title: 'AMSA Accounts Center',
          html: `
            <div class="meta-card rounded-2xl p-4 text-center">
              <div class="w-12 h-12 rounded-2xl mx-auto mb-2.5 flex items-center justify-center font-extrabold text-xl" style="background-color: var(--accent); color: var(--accent-text);">A</div>
              <h3 class="font-bold text-[17px]">Connected Experiences</h3>
              <p class="text-[13px] mt-1" style="color: var(--text-secondary);">Manage single sign-on, profile syncing, and payment credentials across AMSA services.</p>
            </div>
            <div class="meta-card rounded-2xl overflow-hidden divide-y" style="border-color: var(--border-color);">
              <div class="p-4 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=120&q=80" onerror="this.src='https://placehold.co/80x80/0064e0/ffffff?text=AM'" class="w-10 h-10 rounded-full object-cover" />
                  <div>
                    <div class="font-bold text-[14px]">Alex Mercer (@alex.amsa)</div>
                    <div class="text-[12px]" style="color: var(--text-muted);">AMSA Social • Primary</div>
                  </div>
                </div>
                <span class="text-[11px] font-bold px-2 py-0.5 rounded-full" style="background-color: var(--accent-soft); color: var(--accent);">Synced</span>
              </div>
              <div class="p-4 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-full flex items-center justify-center font-bold text-sm" style="background-color: var(--accent-soft); color: var(--accent);">AS</div>
                  <div>
                    <div class="font-bold text-[14px]">AMSA Studio Pro</div>
                    <div class="text-[12px]" style="color: var(--text-muted);">Creator Hub • Connected</div>
                  </div>
                </div>
                <span class="text-[11px] font-bold px-2 py-0.5 rounded-full" style="background-color: var(--accent-soft); color: var(--accent);">Active</span>
              </div>
            </div>
            <div class="meta-card rounded-2xl p-4 space-y-3">
              <div class="font-bold text-[14px]">Account Settings</div>
              <button onclick="openSubpage('personalDetails')" class="w-full flex items-center justify-between py-2 text-left text-[14px]">
                <span>Personal details</span>
                <span style="color: var(--text-muted);">›</span>
              </button>
              <button onclick="openSubpage('passwordSecurity')" class="w-full flex items-center justify-between py-2 text-left text-[14px]">
                <span>Password and security</span>
                <span style="color: var(--text-muted);">›</span>
              </button>
              <button onclick="openSubpage('adPreferences')" class="w-full flex items-center justify-between py-2 text-left text-[14px]">
                <span>Your information and permissions</span>
                <span style="color: var(--text-muted);">›</span>
              </button>
            </div>
          `
        },

        appearance: {
          title: 'Appearance & Themes',
          html: `
            <div class="meta-card rounded-2xl p-4">
              <h3 class="font-bold text-[15px]">Choose your AMSA Theme</h3>
              <p class="text-[12.5px] mt-1 mb-4" style="color: var(--text-secondary);">Personalize your entire interface with White, Black, Blue, Green, or Yellow themes.</p>
              <div class="space-y-2.5">
                ${[
                  { id: 'white', name: 'White (Classic Light)', desc: 'Crisp white surfaces with Meta blue highlights', bg: '#ffffff', text: '#0f1419', dot: '#0064e0' },
                  { id: 'black', name: 'Black (AMOLED Dark)', desc: 'True pitch-black background for OLED screens', bg: '#000000', text: '#ffffff', dot: '#3b82f6' },
                  { id: 'blue', name: 'Blue (Ocean Royal)', desc: 'Cool sapphire-tinted surfaces and deep blue accents', bg: '#e0f0ff', text: '#0c2340', dot: '#0055d4' },
                  { id: 'green', name: 'Green (Emerald Forest)', desc: 'Fresh botanical mint surfaces with emerald accents', bg: '#e2f7ed', text: '#062c1e', dot: '#059669' },
                  { id: 'yellow', name: 'Yellow (Solar Gold)', desc: 'Warm sunlit amber palette with high-contrast text', bg: '#fef3c7', text: '#271a04', dot: '#d97706' }
                ].map(t => `
                  <button onclick="setTheme('${t.id}')" data-theme-btn="${t.id}" class="theme-pill-btn ${appState.theme === t.id ? 'selected' : ''} w-full p-3.5 rounded-xl flex items-center justify-between text-left" style="background-color: ${t.bg}; color: ${t.text}; border-width: 2px;">
                    <div class="flex items-center gap-3">
                      <span class="w-7 h-7 rounded-full flex items-center justify-center shadow-sm" style="background-color: ${t.dot};">
                        <span class="w-2.5 h-2.5 rounded-full bg-white"></span>
                      </span>
                      <div>
                        <div class="font-bold text-[14px]">${t.name}</div>
                        <div class="text-[11.5px] opacity-80">${t.desc}</div>
                      </div>
                    </div>
                    <span class="text-xs font-bold">${appState.theme === t.id ? '✓ Active' : 'Select'}</span>
                  </button>
                `).join('')}
              </div>
            </div>
          `
        },

        personalDetails: {
          title: 'Personal details',
          html: `
            <p class="text-[13px] px-1" style="color: var(--text-secondary);">AMSA uses this information to verify your identity and keep our community safe.</p>
            <div class="meta-card rounded-2xl p-4 space-y-4">
              <div>
                <div class="text-[12px] font-semibold" style="color: var(--text-muted);">Contact info</div>
                <div class="text-[14px] font-medium mt-0.5">alex.mercer@amsa.app</div>
                <div class="text-[13px]" style="color: var(--text-secondary);">+234 800 555 0194</div>
              </div>
              <div class="border-t pt-3" style="border-color: var(--border-color);">
                <div class="text-[12px] font-semibold" style="color: var(--text-muted);">Birthday</div>
                <div class="text-[14px] font-medium mt-0.5">August 14, 1998</div>
              </div>
              <div class="border-t pt-3" style="border-color: var(--border-color);">
                <div class="text-[12px] font-semibold" style="color: var(--text-muted);">Identity confirmation</div>
                <div class="text-[14px] font-medium mt-0.5 text-emerald-600">Confirmed • Government ID verified</div>
              </div>
            </div>
          `
        },

        passwordSecurity: {
          title: 'Password and security',
          html: `
            <div class="meta-card rounded-2xl p-4 space-y-4">
              <div class="font-bold text-[14.5px]">Login &amp; recovery</div>
              <button onclick="showToast('Password reset link sent to email')" class="w-full flex items-center justify-between py-2 text-left">
                <div>
                  <div class="text-[14px] font-medium">Change password</div>
                  <div class="text-[12px]" style="color: var(--text-muted);">Last updated 3 months ago</div>
                </div>
                <span>›</span>
              </button>
              <div class="flex items-center justify-between py-2 border-t" style="border-color: var(--border-color);" onclick="toggleSwitch('twoFactorToggle', 'Two-factor authentication')">
                <div>
                  <div class="text-[14px] font-medium">Two-factor authentication</div>
                  <div class="text-[12px]" style="color: var(--text-muted);">Authenticator app &amp; SMS</div>
                </div>
                <div id="twoFactorToggle" class="meta-switch ${appState.toggles.twoFactorToggle ? 'active' : ''}">
                  <div class="meta-switch-knob"></div>
                </div>
              </div>
            </div>
            <div class="meta-card rounded-2xl p-4 space-y-3">
              <div class="font-bold text-[14.5px]">Security checks</div>
              <div class="flex items-center justify-between py-1">
                <div>
                  <div class="text-[14px] font-medium">Where you're logged in</div>
                  <div class="text-[12px]" style="color: var(--text-muted);">iPhone 16 Pro • Abuja, Nigeria (Active now)</div>
                </div>
                <span class="text-xs font-semibold text-emerald-500">Trusted</span>
              </div>
              <div class="flex items-center justify-between py-2 border-t" style="border-color: var(--border-color);" onclick="toggleSwitch('loginAlertsToggle', 'Login alerts')">
                <div>
                  <div class="text-[14px] font-medium">Login alerts</div>
                  <div class="text-[12px]" style="color: var(--text-muted);">Notify on unrecognized devices</div>
                </div>
                <div id="loginAlertsToggle" class="meta-switch ${appState.toggles.loginAlertsToggle ? 'active' : ''}">
                  <div class="meta-switch-knob"></div>
                </div>
              </div>
            </div>
          `
        },

        notifications: {
          title: 'Notifications',
          html: `
            <div class="meta-card rounded-2xl p-4 space-y-4">
              <div class="flex items-center justify-between" onclick="toggleSwitch('pauseAllToggle', 'Pause all notifications')">
                <div>
                  <div class="text-[14.5px] font-semibold">Pause all</div>
                  <div class="text-[12px]" style="color: var(--text-muted);">Temporarily mute push notifications</div>
                </div>
                <div id="pauseAllToggle" class="meta-switch ${appState.toggles.pauseAllToggle ? 'active' : ''}">
                  <div class="meta-switch-knob"></div>
                </div>
              </div>
            </div>
            <div class="meta-card rounded-2xl p-4 space-y-4">
              <div class="font-bold text-[14px]">Delivery Channels</div>
              <div class="flex items-center justify-between" onclick="toggleSwitch('pushNotifToggle', 'Push notifications')">
                <span class="text-[14px]">Push notifications</span>
                <div id="pushNotifToggle" class="meta-switch ${appState.toggles.pushNotifToggle ? 'active' : ''}"><div class="meta-switch-knob"></div></div>
              </div>
              <div class="flex items-center justify-between border-t pt-3" style="border-color: var(--border-color);" onclick="toggleSwitch('emailNotifToggle', 'Email notifications')">
                <span class="text-[14px]">Email notifications</span>
                <div id="emailNotifToggle" class="meta-switch ${appState.toggles.emailNotifToggle ? 'active' : ''}"><div class="meta-switch-knob"></div></div>
              </div>
              <div class="flex items-center justify-between border-t pt-3" style="border-color: var(--border-color);" onclick="toggleSwitch('smsNotifToggle', 'SMS alerts')">
                <span class="text-[14px]">SMS security &amp; account alerts</span>
                <div id="smsNotifToggle" class="meta-switch ${appState.toggles.smsNotifToggle ? 'active' : ''}"><div class="meta-switch-knob"></div></div>
              </div>
            </div>
          `
        },

        language: {
          title: 'Language & Region',
          html: `
            <div class="meta-card rounded-2xl p-2 divide-y" style="border-color: var(--border-color);">
              ${['English (US)', 'English (UK)', 'Français', 'Español', 'Deutsch', 'Yorùbá', 'Hausa', 'Igbo', 'العربية'].map(lang => `
                <button onclick="selectLanguage('${lang}')" class="w-full p-3.5 flex items-center justify-between text-left rounded-xl hover:opacity-80">
                  <span class="text-[14.5px] font-medium">${lang}</span>
                  <span class="font-bold" style="color: var(--accent);">${appState.language === lang ? '✓' : ''}</span>
                </button>
              `).join('')}
            </div>
          `
        },

        logoutConfirm: {
          title: 'Log out of AMSA',
          html: `
            <div class="meta-card rounded-2xl p-5 text-center space-y-3">
              <div class="w-12 h-12 rounded-full mx-auto flex items-center justify-center font-bold text-lg" style="background-color: var(--accent-soft); color: var(--danger);">!</div>
              <h3 class="font-bold text-[16px]">Log out of @alex.amsa?</h3>
              <p class="text-[13px]" style="color: var(--text-secondary);">You can remember your login info so you won't need to enter your password next time.</p>
              <div class="pt-2 space-y-2">
                <button onclick="closeSubpage(); showToast('Logged out of @alex.amsa')" class="w-full py-3 rounded-xl font-bold text-sm text-white" style="background-color: var(--danger);">Log out</button>
                <button onclick="closeSubpage()" class="w-full py-3 rounded-xl font-semibold text-sm" style="background-color: var(--bg-input);">Cancel</button>
              </div>
            </div>
          `
        }
      };

      // Fallback rich view for any other clicked setting row
      const fallbackTitles = {
        adPreferences: 'Ad & Data preferences',
        saved: 'Saved collections',
        archive: 'Archive & History',
        activity: 'Your activity',
        timeManagement: 'Time management',
        closeFriends: 'Close Friends',
        blocked: 'Blocked accounts',
        hideStoryLive: 'Hide story and live',
        messagesReplies: 'Messages and story replies',
        tagsMentions: 'Tags and mentions',
        comments: 'Comments & Hidden Words',
        sharingRemixes: 'Sharing and remixes',
        restricted: 'Restricted accounts',
        favorites: 'Favorites',
        muted: 'Muted accounts',
        contentPreferences: 'Content preferences',
        devicePermissions: 'Device permissions',
        archivingDownloading: 'Archiving and downloading',
        accessibility: 'Accessibility & Captions',
        accountType: 'Account type and tools',
        insights: 'Insights & Analytics',
        amsaPro: 'AMSA Verified & Pro',
        helpCenter: 'Help Center',
        privacyCenter: 'Privacy Center',
        accountStatus: 'Account Status',
        aboutAmsa: 'About AMSA',
        addAccount: 'Add AMSA Account'
      };

      if (views[pageKey]) {
        titleEl.textContent = views[pageKey].title;
        bodyEl.innerHTML = views[pageKey].html;
      } else {
        const cleanTitle = fallbackTitles[pageKey] || 'AMSA Settings';
        titleEl.textContent = cleanTitle;
        bodyEl.innerHTML = `
          <div class="meta-card rounded-2xl p-4 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-bold text-[15px]">${cleanTitle}</span>
              <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full" style="background-color: var(--accent-soft); color: var(--accent);">Configured</span>
            </div>
            <p class="text-[13px] leading-relaxed" style="color: var(--text-secondary);">
              Your <strong>${cleanTitle}</strong> preferences are synced across your AMSA Accounts Center profile (@alex.amsa).
            </p>
            <div class="pt-2 border-t flex items-center justify-between" style="border-color: var(--border-color);">
              <span class="text-[13.5px] font-medium">Auto-sync across devices</span>
              <div class="meta-switch active" onclick="this.classList.toggle('active'); showToast('Preference updated')"><div class="meta-switch-knob"></div></div>
            </div>
          </div>
          <button onclick="closeSubpage(); showToast('${cleanTitle} saved')" class="w-full py-3 rounded-xl font-bold text-sm" style="background-color: var(--accent); color: var(--accent-text);">
            Done
          </button>
        `;
      }

      drawer.classList.add('open');
    }

    function closeSubpage() {
      document.getElementById('subpageDrawer').classList.remove('open');
    }

    function selectLanguage(lang) {
      appState.language = lang;
      document.getElementById('selectedLangLabel').textContent = lang.split(' ')[0];
      openSubpage('language');
      showToast(`Language set to ${lang}`);
    }
  </script>
</body>
</html>
