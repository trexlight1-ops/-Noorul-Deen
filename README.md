<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Noorul Deen - Islamic Companion Platform</title>

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            islamic: {
              gold: '#D4AF37',
              goldLight: '#F3E5AB',
              goldHover: '#B89628',
              emerald: '#059669',
              emeraldDark: '#022C22',
              midnight: '#0B132B',
              slateBg: '#090E1A'
            }
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            arabic: ['Amiri', 'serif'],
            urdu: ['Noto Nastaliq Urdu', 'Amiri', 'serif']
          }
        }
      }
    }
  </script>

  <!-- Google Fonts & FontAwesome Icons -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Inter:wght@300;400;500;600;700;800&family=Noto+Nastaliq+Urdu:wght@400;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

  <style>
    :root {
      --bg-gradient: linear-gradient(to bottom, rgba(8, 13, 26, 0.88), rgba(8, 13, 26, 0.98)),
                      url('https://images.unsplash.com/photo-1542810634-71277d95dcbb?auto=format&fit=crop&w=2000&q=80');
      --card-bg: rgba(15, 23, 42, 0.82);
      --card-border: rgba(212, 175, 55, 0.25);
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
      --app-font-scale: 100%;
    }

    html {
      font-size: var(--app-font-scale);
      scroll-behavior: smooth;
    }

    /* Light Mode Overrides */
    html.light {
      --bg-gradient: linear-gradient(to bottom, rgba(248, 250, 252, 0.92), rgba(241, 245, 249, 0.98)),
                      url('https://images.unsplash.com/photo-1542810634-71277d95dcbb?auto=format&fit=crop&w=2000&q=80');
      --card-bg: rgba(255, 255, 255, 0.90);
      --card-border: rgba(180, 130, 20, 0.35);
      --text-main: #0f172a;
      --text-muted: #475569;
    }

    body {
      font-family: 'Inter', sans-serif;
      background: var(--bg-gradient);
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    .arabic-font { font-family: 'Amiri', serif; }
    .urdu-font { font-family: 'Noto Nastaliq Urdu', 'Amiri', serif; line-height: 2.2; }

    .glass-card {
      background: var(--card-bg);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid var(--card-border);
      box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.25);
    }

    .glass-card-gold {
      background: linear-gradient(135deg, rgba(212, 175, 55, 0.18), rgba(15, 23, 42, 0.92));
      backdrop-filter: blur(16px);
      border: 1px solid rgba(212, 175, 55, 0.45);
    }

    .gold-glow { box-shadow: 0 0 25px rgba(212, 175, 55, 0.35); }
    .emerald-glow { box-shadow: 0 0 30px rgba(16, 185, 129, 0.45); }

    /* Custom Scrollbar */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: rgba(15, 23, 42, 0.6); }
    ::-webkit-scrollbar-thumb { background: #d4af37; border-radius: 9999px; }

    @keyframes floatLantern {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-8px) rotate(2deg); }
    }
    .animate-lantern { animation: floatLantern 4s ease-in-out infinite; }

    /* Classic Compass Ring Styling */
    .classic-compass-dial {
      background: radial-gradient(circle, #0f172a 0%, #020617 100%);
      border: 6px solid #334155;
      box-shadow: inset 0 0 20px rgba(0,0,0,0.8), 0 10px 25px rgba(0,0,0,0.5);
    }

    /* Ripple Effect for Tasbih Button */
    .ripple-btn {
      position: relative;
      overflow: hidden;
    }
    .ripple-btn::after {
      content: "";
      position: absolute;
      width: 100%;
      height: 100%;
      top: 0;
      left: 0;
      pointer-events: none;
      background-image: radial-gradient(circle, rgba(212, 175, 55, 0.4) 10%, transparent 10.01%);
      background-repeat: no-repeat;
      background-position: 50%;
      transform: scale(10, 10);
      opacity: 0;
      transition: transform .3s, opacity 0.8s;
    }
    .ripple-btn:active::after {
      transform: scale(0, 0);
      opacity: .3;
      transition: 0s;
    }
  </style>
</head>

<body class="pb-36 md:pb-28 transition-colors duration-300">

  <!-- WELCOME SCREEN / ONBOARDING MODAL -->
  <div id="welcome-modal" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/90 backdrop-blur-md">
    <div class="glass-card-gold max-w-lg w-full rounded-3xl p-8 border-2 border-amber-500/50 text-center space-y-6 relative overflow-hidden shadow-2xl">
      <i class="fa-solid fa-kaaba text-slate-800/30 text-9xl absolute -right-10 -bottom-10 pointer-events-none"></i>

      <div class="space-y-3 relative z-10">
        <div class="w-20 h-20 mx-auto rounded-full bg-gradient-to-tr from-amber-500 to-emerald-600 flex items-center justify-center text-slate-950 text-4xl font-bold shadow-xl shadow-amber-500/30">
          <i class="fa-solid fa-mosque"></i>
        </div>

        <h1 class="text-3xl font-extrabold text-amber-300 tracking-wider uppercase">
          Noorul Deen
        </h1>
        <p class="arabic-font text-xl text-emerald-400 font-bold">نُورُ الدِّينِ</p>

        <div class="space-y-1">
          <p class="text-xl font-bold text-white">Welcome • خوش آمدید</p>
        </div>

        <p class="text-xs text-slate-300 max-w-sm mx-auto leading-relaxed">
          Your modern Islamic guidance platform. Featuring live prayer countdowns, accurate location breakdown, clear digital Qibla compass, Tasbih counter, and Al-Quran recitations.
        </p>
      </div>

      <div class="py-2.5 border-y border-amber-500/30 relative z-10 bg-slate-900/40 rounded-xl">
        <p class="text-xs text-amber-200 font-semibold flex items-center justify-center gap-1.5">
          <i class="fa-solid fa-crown text-amber-400"></i> Founder: <span class="text-amber-100 font-extrabold tracking-wide">MD Mahsood Alam Laskar</span>
        </p>
      </div>

      <button onclick="dismissWelcomeModal()" class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-amber-500 to-amber-600 hover:from-amber-600 hover:to-amber-700 text-slate-950 font-extrabold text-base transition shadow-lg shadow-amber-500/25 relative z-10">
        Enter Noorul Deen • داخل ہوں <i class="fa-solid fa-arrow-right ml-2"></i>
      </button>
    </div>
  </div>


  <!-- TOP HEADER APP BAR -->
  <header class="sticky top-0 z-40 glass-card border-b border-amber-500/20 px-4 lg:px-8 py-3">
    <div class="max-w-7xl mx-auto flex items-center justify-between gap-4">
      
      <!-- Brand Logo & Founder Badge -->
      <div class="flex items-center gap-3">
        <button onclick="switchTab('home')" class="w-10 h-10 rounded-xl bg-gradient-to-tr from-amber-500 to-emerald-600 flex items-center justify-center text-slate-950 font-bold text-xl shadow-md shrink-0">
          <i class="fa-solid fa-kaaba"></i>
        </button>
        <div>
          <div class="flex items-center gap-2">
            <h1 class="text-lg font-extrabold text-amber-400 tracking-wide uppercase">
              Noorul Deen
            </h1>
            <span class="text-[10px] font-semibold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 border border-amber-500/30 hidden sm:inline-block">v4.2 Live Suite</span>
          </div>
          <p class="text-[11px] text-amber-200/90 font-semibold flex items-center gap-1">
            <i class="fa-solid fa-crown text-amber-400 text-[10px]"></i> Founder: <span class="text-amber-300 font-extrabold">MD Mahsood Alam Laskar</span>
          </p>
        </div>
      </div>

      <!-- Live Clock & Dynamic Detailed City Selector -->
      <div class="hidden md:flex items-center gap-3 bg-slate-900/80 px-3.5 py-1.5 rounded-xl border border-slate-700/60 text-xs">
        <i class="fa-solid fa-location-dot text-amber-400"></i>
        <select id="header-city-select" onchange="updateSelectedCity(this.value)" class="bg-transparent text-xs font-semibold text-amber-200 outline-none cursor-pointer pr-1">
          <option value="Silchar" class="bg-slate-900 text-slate-100">Silchar, Cachar, Assam, India</option>
          <option value="Delhi" class="bg-slate-900 text-slate-100">New Delhi, Central Delhi, Delhi, India</option>
          <option value="Mumbai" class="bg-slate-900 text-slate-100">Mumbai, Mumbai City, Maharashtra, India</option>
          <option value="Kolkata" class="bg-slate-900 text-slate-100">Kolkata, Kolkata District, West Bengal, India</option>
          <option value="Makkah" class="bg-slate-900 text-slate-100">Makkah, Makkah Province, Saudi Arabia</option>
          <option value="Madinah" class="bg-slate-900 text-slate-100">Madinah, Al Madinah Province, Saudi Arabia</option>
          <option value="London" class="bg-slate-900 text-slate-100">London, Greater London, England, UK</option>
          <option value="NewYork" class="bg-slate-900 text-slate-100">New York City, New York State, USA</option>
        </select>
        
        <div class="h-3.5 w-[1px] bg-slate-700"></div>
        
        <i class="fa-regular fa-clock text-emerald-400"></i>
        <span id="live-clock-display" class="font-mono text-xs font-bold text-emerald-300">00:00:00 AM</span>
      </div>

      <!-- Actions Bar -->
      <div class="flex items-center gap-2">
        <button onclick="switchTab('audio')" class="px-3 py-1.5 rounded-xl bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-500 hover:to-teal-500 text-white text-xs font-bold shadow-md transition flex items-center gap-1.5">
          <i class="fa-solid fa-headphones"></i> <span class="hidden md:inline">Audio Studio</span>
        </button>

        <button onclick="toggleDarkMode()" id="theme-toggle-btn" class="p-2 rounded-xl bg-slate-800/80 hover:bg-slate-700 text-amber-400 border border-slate-700 text-xs transition" title="Toggle Theme">
          <i class="fa-solid fa-moon" id="theme-icon"></i>
        </button>
      </div>

    </div>
  </header>


  <!-- MAIN CONTENT CONTAINER -->
  <main class="max-w-7xl mx-auto px-4 py-6 flex-1 w-full space-y-6">

    <!-- TAB 1: HOME DASHBOARD VIEW -->
    <div id="tab-view-home" class="tab-view space-y-6">
      
      <!-- Banner Hero Card with Dynamic Next Prayer & Live Countdown -->
      <div class="glass-card-gold rounded-3xl p-6 lg:p-8 relative overflow-hidden flex flex-col md:flex-row items-center justify-between gap-6 shadow-xl">
        <div class="space-y-3 z-10 max-w-xl">
          <div class="flex flex-wrap items-center gap-2">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-500/20 text-emerald-300 text-xs font-semibold border border-emerald-500/40">
              <i class="fa-solid fa-calendar-check text-emerald-400"></i> Hijri Date: <span id="dash-hijri-date" class="text-amber-200 font-bold">1448 AH</span>
            </span>
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-500/20 text-amber-300 text-xs font-extrabold border border-amber-500/40">
              <i class="fa-solid fa-crown text-amber-400"></i> Founder: MD Mahsood Alam Laskar
            </span>
          </div>

          <!-- Dynamic Next Prayer Name -->
          <h2 class="text-2xl lg:text-3xl font-extrabold text-white leading-tight">
            Next Prayer: <span id="dash-next-prayer-name" class="text-amber-300 underline decoration-amber-500/50">Calculating...</span>
          </h2>
          
          <!-- Live Countdown Timer -->
          <div class="flex items-center gap-3">
            <span class="text-xs text-slate-300 font-medium">Time Remaining:</span>
            <span id="dash-prayer-countdown" class="font-mono text-2xl font-black text-emerald-400 bg-slate-950/80 px-4 py-1.5 rounded-xl border border-emerald-500/40 shadow-inner">00:00:00</span>
          </div>

          <!-- Location Detail Line -->
          <p class="text-xs text-amber-200/90 font-semibold flex items-center gap-1.5 pt-1">
            <i class="fa-solid fa-location-dot text-amber-400"></i> Location: <span id="dash-location-full-text" class="text-white font-bold">Silchar, Cachar District, Assam, India</span>
          </p>

          <div class="flex flex-wrap items-center gap-3 pt-2">
            <button onclick="switchTab('qibla')" class="px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-xs transition shadow-md shadow-amber-500/20 flex items-center gap-2">
              <i class="fa-solid fa-compass"></i> Qibla Finder
            </button>
            <button onclick="switchTab('tasbeeh')" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs transition shadow-md shadow-emerald-600/20 flex items-center gap-2">
              <i class="fa-solid fa-fingerprint"></i> Digital Tasbih
            </button>
            <button onclick="playAdhanAudio()" class="px-4 py-2.5 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-amber-300 border border-amber-500/30 font-semibold text-xs transition flex items-center gap-2">
              <i class="fa-solid fa-volume-high"></i> Listen Adhan
            </button>
          </div>
        </div>

        <!-- Quick Info Graphic Badge -->
        <div class="relative z-10 flex items-center gap-4">
          <div onclick="switchTab('qibla')" class="cursor-pointer text-center p-4 glass-card rounded-2xl border border-amber-500/30 w-36 shadow-lg hover:border-amber-400 transition">
            <i class="fa-solid fa-compass text-3xl text-amber-400 mb-2"></i>
            <p class="text-[10px] text-slate-400 uppercase font-bold">Qibla Direction</p>
            <p id="dash-qibla-degree" class="text-base font-bold text-emerald-300">277.8° W</p>
          </div>
          <div class="text-center p-4 glass-card rounded-2xl border border-emerald-500/30 w-36 shadow-lg">
            <i class="fa-solid fa-kaaba text-3xl text-emerald-400 mb-2"></i>
            <p class="text-[10px] text-slate-400 uppercase font-bold">City / District</p>
            <p id="dash-city-short-name" class="text-sm font-bold text-amber-300">Silchar, Cachar</p>
          </div>
        </div>

        <i class="fa-solid fa-mosque text-slate-800/30 text-9xl absolute -right-6 -bottom-6 pointer-events-none animate-lantern"></i>
      </div>

      <!-- Prayer Times Quick Grid -->
      <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3" id="home-prayer-grid">
        <!-- Rendered dynamically -->
      </div>

      <!-- Quick Shortcuts Section -->
      <div class="grid grid-cols-2 sm:grid-cols-5 gap-3">
        <button onclick="switchTab('quran')" class="glass-card p-3.5 rounded-2xl border border-amber-500/20 hover:border-amber-400 hover:glass-card-gold transition flex items-center gap-3 text-left group shadow-sm">
          <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 group-hover:bg-amber-500 group-hover:text-slate-950 flex items-center justify-center text-lg font-bold transition shrink-0">
            <i class="fa-solid fa-book-quran"></i>
          </div>
          <div>
            <h3 class="font-bold text-xs text-slate-100 group-hover:text-amber-300">Al-Quran</h3>
            <p class="text-[10px] text-slate-400">114 Surahs</p>
          </div>
        </button>

        <button onclick="switchTab('qibla')" class="glass-card p-3.5 rounded-2xl border border-amber-500/30 hover:border-amber-400 hover:glass-card-gold transition flex items-center gap-3 text-left group shadow-sm">
          <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 group-hover:bg-amber-500 group-hover:text-slate-950 flex items-center justify-center text-lg font-bold transition shrink-0">
            <i class="fa-solid fa-compass"></i>
          </div>
          <div>
            <h3 class="font-bold text-xs text-slate-100 group-hover:text-amber-300">Digital Qibla</h3>
            <p class="text-[10px] text-emerald-400 font-semibold">Standard Compass</p>
          </div>
        </button>

        <button onclick="switchTab('tasbeeh')" class="glass-card p-3.5 rounded-2xl border border-emerald-500/30 hover:border-emerald-400 hover:glass-card-gold transition flex items-center gap-3 text-left group shadow-sm">
          <div class="w-10 h-10 rounded-xl bg-emerald-500/20 text-emerald-400 group-hover:bg-emerald-500 group-hover:text-slate-950 flex items-center justify-center text-lg font-bold transition shrink-0">
            <i class="fa-solid fa-fingerprint"></i>
          </div>
          <div>
            <h3 class="font-bold text-xs text-slate-100 group-hover:text-amber-300">Digital Tasbih</h3>
            <p class="text-[10px] text-amber-400 font-semibold">Dhikr Counter</p>
          </div>
        </button>

        <button onclick="switchTab('dua')" class="glass-card p-3.5 rounded-2xl border border-amber-500/20 hover:border-amber-400 hover:glass-card-gold transition flex items-center gap-3 text-left group shadow-sm">
          <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 group-hover:bg-amber-500 group-hover:text-slate-950 flex items-center justify-center text-lg font-bold transition shrink-0">
            <i class="fa-solid fa-hands-holding-child"></i>
          </div>
          <div>
            <h3 class="font-bold text-xs text-slate-100 group-hover:text-amber-300">Duas & Azkar</h3>
            <p class="text-[10px] text-slate-400">Fortress of Muslim</p>
          </div>
        </button>

        <button onclick="switchTab('audio')" class="glass-card p-3.5 rounded-2xl border border-amber-500/20 hover:border-amber-400 hover:glass-card-gold transition flex items-center gap-3 text-left group shadow-sm">
          <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 group-hover:bg-amber-500 group-hover:text-slate-950 flex items-center justify-center text-lg font-bold transition shrink-0">
            <i class="fa-solid fa-headphones"></i>
          </div>
          <div>
            <h3 class="font-bold text-xs text-slate-100 group-hover:text-amber-300">Audio Studio</h3>
            <p class="text-[10px] text-slate-400">Clear Recitation</p>
          </div>
        </button>
      </div>

      <!-- Daily Ayah / Hadith -->
      <div class="grid md:grid-cols-2 gap-6">
        <div class="glass-card p-6 rounded-3xl border border-amber-500/30 space-y-4 flex flex-col justify-between">
          <div class="space-y-3">
            <div class="flex items-center justify-between border-b border-slate-800/80 pb-2">
              <span class="text-xs font-bold text-amber-400 uppercase tracking-wider"><i class="fa-solid fa-book-open mr-1.5"></i> Ayah of the Day</span>
              <span class="text-xs text-slate-400">Surah Al-Baqarah (2:255)</span>
            </div>
            <p class="arabic-font text-2xl text-right text-amber-200 leading-loose">
              اللَّهُ لَا إِلَٰهَ إِلَّا هُوَ الْحَيُّ الْقَيُّومُ
            </p>
            <p class="urdu-font text-base text-right text-amber-300/90 font-medium">
              اللہ! اس کے سوا کوئی معبود نہیں، وہ زندہ ہے، سب کا سنبھالنے والا ہے۔
            </p>
            <p class="text-xs text-slate-300 italic">
              "Allah! There is no deity except Him, the Ever-Living, the Sustainer of all existence."
            </p>
          </div>
          <div class="flex items-center gap-2 pt-2">
            <button onclick="playGlobalTrack({ title: 'Ayatul Kursi', reciter: 'Mahmoud Khalil Al-Husary', url: 'https://cdn.islamic.network/quran/audio/128/ar.husary/262.mp3' })" class="flex-1 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-amber-300 font-semibold text-xs border border-amber-500/20 transition flex items-center justify-center gap-2">
              <i class="fa-solid fa-circle-play"></i> Recitation
            </button>
            <button onclick="speakTextSequential('اللَّهُ لَا إِلَٰهَ إِلَّا هُوَ الْحَيُّ الْقَيُّومُ', 'اللہ! اس کے سوا کوئی معبود نہیں، وہ زندہ ہے، سب کا سنبھالنے والا ہے۔', 'Allah! There is no deity except Him, the Ever-Living, the Sustainer of all existence.')" class="px-3 py-2 rounded-xl bg-emerald-600/80 hover:bg-emerald-600 text-white font-semibold text-xs transition border border-emerald-400/40" title="Listen Voice Translation">
              <i class="fa-solid fa-language"></i> Voice
            </button>
          </div>
        </div>

        <div class="glass-card p-6 rounded-3xl border border-emerald-500/30 space-y-4 flex flex-col justify-between">
          <div class="space-y-3">
            <div class="flex items-center justify-between border-b border-slate-800/80 pb-2">
              <span class="text-xs font-bold text-emerald-400 uppercase tracking-wider"><i class="fa-solid fa-quote-left mr-1.5"></i> Daily Hadith</span>
              <span class="text-xs text-slate-400">Sahih al-Bukhari</span>
            </div>
            <p class="urdu-font text-lg text-right text-emerald-300 font-medium">
              تم میں سے بہترین شخص وہ ہے جو قرآن سیکھے اور دوسروں کو سکھائے۔
            </p>
            <p class="text-xs text-slate-200 leading-relaxed italic">
              "The best among you are those who learn the Qur'an and teach it to others."
            </p>
          </div>
          <button onclick="switchTab('quran')" class="w-full py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-emerald-300 font-semibold text-xs border border-emerald-500/20 transition flex items-center justify-center gap-2">
            <i class="fa-solid fa-book-quran"></i> Open Quran Reader
          </button>
        </div>
      </div>

    </div>

    <!-- TAB 2: AL-QURAN MODULE VIEW -->
    <div id="tab-view-quran" class="tab-view hidden space-y-6">
      <div class="glass-card p-4 rounded-2xl flex flex-col md:flex-row items-center justify-between gap-4">
        <div class="relative w-full md:w-96">
          <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-3.5 text-slate-400 text-xs"></i>
          <input type="text" id="quran-search-input" oninput="filterSurahList()" placeholder="Search Surah by name, number or Urdu..." 
                 class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-slate-900/90 border border-slate-700/80 text-slate-100 placeholder-slate-500 text-xs focus:outline-none focus:border-amber-400">
        </div>

        <div class="flex items-center gap-2 w-full md:w-auto">
          <button onclick="setQuranFilter('all')" id="qfilter-all" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-amber-500 text-slate-950">All (114)</button>
          <button onclick="setQuranFilter('Makki')" id="qfilter-makki" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 text-slate-300 hover:bg-slate-700">Makki</button>
          <button onclick="setQuranFilter('Madani')" id="qfilter-madani" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 text-slate-300 hover:bg-slate-700">Madani</button>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4" id="surah-grid-container">
        <!-- Rendered dynamically -->
      </div>
    </div>


    <!-- TAB 3: NORMAL CLASSIC DIGITAL QIBLA COMPASS VIEW -->
    <div id="tab-view-qibla" class="tab-view hidden space-y-6">
      
      <!-- Qibla Header Banner -->
      <div class="glass-card-gold rounded-3xl p-6 lg:p-8 border border-amber-500/40 relative overflow-hidden shadow-2xl">
        <div class="max-w-2xl space-y-3 relative z-10">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/20 text-amber-300 text-xs font-bold border border-amber-500/40">
            <i class="fa-solid fa-compass text-amber-400"></i> Standard Qibla Compass
          </div>
          <h2 class="text-2xl lg:text-3xl font-extrabold text-amber-300">
            Accurate Direction to Kaaba (Makkah)
          </h2>
          <p class="text-xs text-slate-200 leading-relaxed">
            Clean, high-precision compass dial calibrated using geographical coordinates towards Makkah al-Mukarramah (21.4225° N, 39.8262° E).
          </p>
        </div>
      </div>

      <div class="grid lg:grid-cols-3 gap-6">
        
        <!-- Classic Normal Compass Dial Container -->
        <div class="glass-card rounded-3xl p-6 border border-amber-500/30 flex flex-col items-center justify-between text-center lg:col-span-2 shadow-2xl relative overflow-hidden">
          
          <!-- Live Status Indicator -->
          <div class="w-full flex items-center justify-between border-b border-slate-800 pb-3">
            <div class="flex items-center gap-2">
              <span id="compass-status-dot" class="w-3 h-3 rounded-full bg-emerald-500 animate-pulse"></span>
              <span id="compass-status-text" class="text-xs font-bold text-emerald-300">Location Synchronized</span>
            </div>
            
            <button onclick="calibrateCompass()" class="px-3 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-amber-300 text-xs font-semibold border border-amber-500/30 transition">
              <i class="fa-solid fa-rotate mr-1"></i> Reset Facing
            </button>
          </div>

          <!-- Classic Circular Compass Frame -->
          <div class="relative w-64 h-64 sm:w-72 sm:h-72 my-8 flex items-center justify-center">
            
            <!-- Outer Fixed Dial Bezel -->
            <div class="classic-compass-dial absolute inset-0 rounded-full flex items-center justify-center">
              
              <!-- Static Cardinal Labels -->
              <span class="absolute top-3 text-xs font-black text-rose-500 tracking-wider">N</span>
              <span class="absolute right-4 text-xs font-bold text-slate-300">E</span>
              <span class="absolute bottom-3 text-xs font-bold text-slate-300">S</span>
              <span class="absolute left-4 text-xs font-bold text-slate-300">W</span>

              <!-- Minor Ticks Circle -->
              <div class="absolute inset-3 rounded-full border border-slate-700/60 opacity-50"></div>
            </div>

            <!-- Rotating Compass Rose Dial -->
            <div id="compass-dial-bezel" class="relative w-full h-full transition-transform duration-300 ease-out flex items-center justify-center" style="transform: rotate(0deg);">
              
              <!-- Standard North/South Needle Pin -->
              <div class="w-2.5 h-48 relative flex flex-col items-center justify-between">
                <!-- North Tip (Red) -->
                <div class="w-0 h-0 border-l-8 border-r-8 border-b-[90px] border-l-transparent border-r-transparent border-b-rose-500 drop-shadow-md"></div>
                <!-- South Tip (White/Silver) -->
                <div class="w-0 h-0 border-l-8 border-r-8 border-t-[90px] border-l-transparent border-r-transparent border-t-slate-300 drop-shadow-md"></div>
              </div>

              <!-- Kaaba Direction Indicator Pin on Ring -->
              <div id="compass-kaaba-pin" class="absolute inset-0 flex flex-col items-center pointer-events-none transition-transform duration-300" style="transform: rotate(277.8deg);">
                <div class="mt-1 px-2 py-0.5 rounded bg-emerald-500 text-slate-950 font-extrabold text-[10px] shadow-lg flex items-center gap-1 border border-emerald-300">
                  <i class="fa-solid fa-kaaba text-slate-950"></i> QIBLA
                </div>
              </div>

            </div>

            <!-- Central Hub with Heading Degree -->
            <div id="compass-center-hub" class="w-20 h-20 rounded-full bg-slate-950 border-2 border-amber-400 z-20 flex flex-col items-center justify-center shadow-2xl">
              <span id="compass-main-heading" class="text-base font-extrabold text-amber-300 font-mono">277.8°</span>
              <span id="compass-alignment-label" class="text-[8px] font-bold uppercase text-emerald-400 tracking-tight">WEST</span>
            </div>

          </div>

          <!-- Alignment Information Banner -->
          <div id="qibla-alignment-banner" class="w-full p-3.5 rounded-2xl bg-slate-900/90 border border-amber-500/30 text-xs font-bold text-amber-200 flex flex-col sm:flex-row items-center justify-between gap-2">
            <span class="flex items-center gap-2">
              <i class="fa-solid fa-kaaba text-amber-400 text-lg"></i>
              <span>Qibla Angle: <span id="qibla-target-angle" class="text-emerald-300 font-extrabold">277.8° West of North</span></span>
            </span>
            <span id="qibla-distance-km" class="text-slate-400 text-[11px] bg-slate-950 px-2.5 py-1 rounded-lg border border-slate-800">
              ~4,580 km to Makkah
            </span>
          </div>

        </div>

        <!-- Location & Calibration Controls Panel -->
        <div class="glass-card rounded-3xl p-6 border border-amber-500/30 space-y-5 flex flex-col justify-between shadow-xl">
          <div class="space-y-4">
            <h3 class="text-base font-bold text-amber-300 flex items-center gap-2 border-b border-slate-800 pb-3">
              <i class="fa-solid fa-location-crosshairs text-amber-400"></i> Location Breakdown
            </h3>

            <!-- Auto GPS Button -->
            <button onclick="requestGPSLocation()" class="w-full py-3 rounded-2xl bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-500 hover:to-teal-500 text-white font-extrabold text-xs transition flex items-center justify-center gap-2 shadow-lg shadow-emerald-600/20">
              <i class="fa-solid fa-satellite-dish text-sm"></i> Auto Detect GPS Coordinates
            </button>

            <!-- Detailed Geographical Info -->
            <div class="space-y-2.5 bg-slate-900/80 p-4 rounded-2xl border border-slate-800/80 text-xs">
              <div class="flex items-center justify-between border-b border-slate-800/60 pb-1.5">
                <span class="text-slate-400">City / Town:</span>
                <span id="qibla-loc-city" class="text-amber-300 font-bold">Silchar</span>
              </div>
              <div class="flex items-center justify-between border-b border-slate-800/60 pb-1.5">
                <span class="text-slate-400">District:</span>
                <span id="qibla-loc-district" class="text-amber-200 font-semibold">Cachar</span>
              </div>
              <div class="flex items-center justify-between border-b border-slate-800/60 pb-1.5">
                <span class="text-slate-400">State / Region:</span>
                <span id="qibla-loc-state" class="text-slate-200 font-semibold">Assam</span>
              </div>
              <div class="flex items-center justify-between border-b border-slate-800/60 pb-1.5">
                <span class="text-slate-400">Country:</span>
                <span id="qibla-loc-country" class="text-slate-200 font-semibold">India</span>
              </div>
              <div class="flex items-center justify-between pt-0.5">
                <span class="text-slate-400">Coordinates:</span>
                <span id="qibla-loc-coords" class="text-emerald-400 font-mono font-bold">24.83° N, 92.78° E</span>
              </div>
            </div>

            <!-- Manual City Selector -->
            <div class="space-y-1.5">
              <label class="text-[11px] text-slate-400 font-bold block">Select City & Region:</label>
              <select id="qibla-city-dropdown" onchange="updateSelectedCity(this.value)" class="w-full bg-slate-900 border border-amber-500/30 rounded-xl p-2.5 text-xs text-amber-200 font-semibold outline-none focus:border-amber-400">
                <option value="Silchar">Silchar, Cachar, Assam, India</option>
                <option value="Delhi">New Delhi, Central Delhi, Delhi, India</option>
                <option value="Mumbai">Mumbai, Mumbai City, Maharashtra, India</option>
                <option value="Kolkata">Kolkata, Kolkata District, West Bengal, India</option>
                <option value="Makkah">Makkah, Makkah Province, Saudi Arabia</option>
                <option value="Madinah">Madinah, Al Madinah Province, Saudi Arabia</option>
                <option value="London">London, Greater London, England, UK</option>
                <option value="NewYork">New York City, New York State, USA</option>
              </select>
            </div>
          </div>

          <!-- Manual Compass Bearing Slider for Desktop testing -->
          <div class="p-3 bg-slate-900/80 rounded-2xl border border-slate-800 space-y-2">
            <div class="flex items-center justify-between text-[11px]">
              <span class="text-slate-400 font-semibold">Rotate Device Bearing</span>
              <span id="slider-bearing-val" class="text-amber-300 font-bold">0°</span>
            </div>
            <input type="range" min="0" max="360" value="0" id="compass-manual-slider" oninput="manualRotateCompass(this.value)" class="w-full accent-amber-500 cursor-pointer">
            <p class="text-[10px] text-slate-400 italic">Drag slider on desktop to simulate compass rotation.</p>
          </div>

        </div>

      </div>

    </div>


    <!-- TAB 4: ADVANCED DIGITAL TASBIH COUNTER VIEW -->
    <div id="tab-view-tasbeeh" class="tab-view hidden space-y-6">
      <div class="glass-card-gold rounded-3xl p-6 lg:p-8 border border-amber-500/40 relative overflow-hidden shadow-2xl">
        <div class="max-w-2xl space-y-2 relative z-10">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/20 text-emerald-300 text-xs font-bold border border-emerald-500/40">
            <i class="fa-solid fa-fingerprint text-emerald-400"></i> Modern Digital Tasbih & Dhikr Suite
          </div>
          <h2 class="text-2xl lg:text-3xl font-extrabold text-amber-300">
            Digital Tasbih Counter
          </h2>
          <p class="text-xs text-slate-200 leading-relaxed">
            Perform daily remembrance of Allah with instant touch response, target progress tracking, soft audio feedback, and Dhikr presets.
          </p>
        </div>
      </div>

      <div class="grid lg:grid-cols-3 gap-6">
        <div class="glass-card-gold max-w-xl mx-auto w-full rounded-3xl p-6 sm:p-8 border-2 border-amber-500/40 text-center space-y-6 shadow-2xl lg:col-span-2 relative overflow-hidden flex flex-col items-center justify-between">
          
          <div class="w-full space-y-2">
            <div class="flex items-center justify-between border-b border-amber-500/20 pb-3">
              <span class="text-[11px] uppercase tracking-widest text-amber-400 font-extrabold flex items-center gap-1.5">
                <i class="fa-solid fa-circle-dot text-emerald-400"></i> Selected Dhikr
              </span>
              <span id="tasbeeh-lap-badge" class="px-2.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 font-bold text-xs border border-emerald-500/30">
                Round 1 Active
              </span>
            </div>

            <select id="tasbeeh-preset-select" onchange="onTasbeehPresetChange(this.value)" class="w-full bg-slate-950/90 border border-amber-500/40 rounded-2xl p-3 text-amber-200 text-sm font-bold outline-none text-center shadow-inner focus:border-amber-400">
              <option value="SubhanAllah">SubhanAllah (سُبْحَانَ اللَّهِ) - 33x</option>
              <option value="Alhamdulillah">Alhamdulillah (الْحَمْدُ لِلَّهِ) - 33x</option>
              <option value="AllahuAkbar">Allahu Akbar (اللَّهُ أَكْبَرُ) - 34x</option>
              <option value="Astaghfirullah">Astaghfirullah (أَسْتَغْفِرُ اللَّهَ) - 100x</option>
              <option value="LaIlahaIllallah">La Ilaha Illallah (لَا إِلَٰهَ إِلَّا اللَّهُ) - 100x</option>
              <option value="Salawat">Salawat on Prophet (صَلَّى اللَّهُ عَلَيْهِ وَسَلَّمَ) - 100x</option>
              <option value="Custom">Custom Target Count</option>
            </select>

            <div class="p-3 bg-slate-950/60 rounded-2xl border border-amber-500/20 space-y-1">
              <p id="tasbeeh-arabic-text" class="arabic-font text-2xl text-amber-300 font-bold">سُبْحَانَ اللَّهِ</p>
              <p id="tasbeeh-translation-text" class="text-xs text-slate-300 italic">"Glory be to Allah"</p>
            </div>
          </div>

          <div class="relative w-64 h-64 sm:w-72 sm:h-72 my-4 flex items-center justify-center">
            <svg class="w-full h-full transform -rotate-90">
              <circle cx="144" cy="144" r="115" stroke="currentColor" stroke-width="14" class="text-slate-900/90" fill="transparent" />
              <circle id="tasbeeh-svg-ring" cx="144" cy="144" r="115" stroke="currentColor" stroke-width="14" 
                      class="text-amber-400 transition-all duration-200 ease-out" 
                      fill="transparent" 
                      stroke-dasharray="722" 
                      stroke-dashoffset="722" 
                      stroke-linecap="round" />
            </svg>

            <button onclick="incrementTasbeeh()" class="ripple-btn absolute inset-5 rounded-full bg-gradient-to-tr from-slate-950 via-slate-900 to-slate-950 text-amber-400 flex flex-col items-center justify-center shadow-2xl transition active:scale-95 border-2 border-amber-500/40 hover:border-amber-400 group">
              <span id="tasbeeh-big-num" class="text-6xl sm:text-7xl font-black font-mono text-amber-300 group-hover:scale-110 transition tracking-tight">0</span>
              <span id="tasbeeh-goal-label" class="text-xs text-emerald-400 font-extrabold mt-1">Goal: 33</span>
              <span class="text-[10px] text-amber-500/90 mt-2 font-bold uppercase tracking-wider flex items-center gap-1">
                <i class="fa-solid fa-hand-pointer text-amber-400 animate-bounce"></i> Tap to Count
              </span>
            </button>
          </div>

          <div class="w-full flex items-center justify-between gap-3 pt-2">
            <button onclick="resetTasbeehCounter()" class="flex-1 py-3 rounded-2xl bg-slate-900 hover:bg-slate-800 text-rose-400 font-bold text-xs border border-rose-500/30 transition flex items-center justify-center gap-2 shadow-md">
              <i class="fa-solid fa-rotate-left"></i> Reset Counter
            </button>

            <button onclick="speakCurrentDhikr()" class="px-4 py-3 rounded-2xl bg-amber-500 hover:bg-amber-600 text-slate-950 font-extrabold text-xs transition flex items-center justify-center gap-2 shadow-md">
              <i class="fa-solid fa-volume-high"></i> Voice
            </button>
          </div>

        </div>

        <div class="glass-card rounded-3xl p-6 border border-amber-500/30 space-y-5 flex flex-col justify-between shadow-xl">
          <div class="space-y-4">
            <h3 class="text-base font-bold text-amber-300 flex items-center gap-2 border-b border-slate-800 pb-3">
              <i class="fa-solid fa-chart-line text-amber-400"></i> Dhikr Statistics
            </h3>

            <div class="grid grid-cols-2 gap-3">
              <div class="p-3.5 rounded-2xl bg-slate-900/80 border border-slate-800 text-center">
                <p class="text-[10px] uppercase font-bold text-slate-400">Total Today</p>
                <p id="tasbeeh-stat-today" class="text-2xl font-black text-amber-300 font-mono mt-1">0</p>
              </div>

              <div class="p-3.5 rounded-2xl bg-slate-900/80 border border-slate-800 text-center">
                <p class="text-[10px] uppercase font-bold text-slate-400">Lifetime Total</p>
                <p id="tasbeeh-stat-lifetime" class="text-2xl font-black text-emerald-400 font-mono mt-1">0</p>
              </div>
            </div>

            <div id="custom-target-box" class="p-4 rounded-2xl bg-slate-900/80 border border-amber-500/30 space-y-2 hidden">
              <label class="text-xs font-bold text-amber-300 block">Set Custom Target Count:</label>
              <div class="flex items-center gap-2">
                <input type="number" id="custom-target-input" value="100" min="1" max="10000" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-1.5 text-xs font-bold text-slate-100 outline-none focus:border-amber-400">
                <button onclick="applyCustomTarget()" class="px-3 py-1.5 rounded-xl bg-amber-500 text-slate-950 font-bold text-xs">Apply</button>
              </div>
            </div>

            <div class="p-4 rounded-2xl bg-slate-900/80 border border-slate-800 space-y-3">
              <p class="text-xs font-bold text-slate-200">Feedback Preferences</p>
              
              <label class="flex items-center justify-between text-xs cursor-pointer">
                <span class="text-slate-300"><i class="fa-solid fa-volume-low text-amber-400 mr-2"></i> Soft Bead Tap Sound</span>
                <input type="checkbox" id="tasbeeh-sound-chk" checked class="accent-amber-500 w-4 h-4 cursor-pointer">
              </label>

              <label class="flex items-center justify-between text-xs cursor-pointer">
                <span class="text-slate-300"><i class="fa-solid fa-mobile-screen-button text-emerald-400 mr-2"></i> Haptic Vibration</span>
                <input type="checkbox" id="tasbeeh-vibrate-chk" checked class="accent-amber-500 w-4 h-4 cursor-pointer">
              </label>
            </div>
          </div>

          <div class="p-3 bg-slate-900/60 rounded-2xl border border-slate-800/80 text-[11px] text-slate-400 leading-relaxed">
            <i class="fa-solid fa-lightbulb text-amber-400 mr-1"></i> Prophet Muhammad (ﷺ) said: <em>"Two words are light on the tongue, heavy on the scale, loved by the Most Merciful: SubhanAllahi wa bihamdihi, SubhanAllahil Azeem."</em>
          </div>
        </div>

      </div>

    </div>


    <!-- TAB 5: PRAYER SCHEDULE VIEW -->
    <div id="tab-view-prayer" class="tab-view hidden space-y-6">
      <div class="glass-card rounded-3xl p-6 border border-emerald-500/30 space-y-5 shadow-xl">
        <div class="flex items-center justify-between border-b border-slate-800 pb-3">
          <div>
            <h3 class="text-lg font-bold text-emerald-300 flex items-center gap-2">
              <i class="fa-solid fa-mosque text-emerald-400"></i> Daily Prayer Schedule
            </h3>
            <p id="schedule-date-header" class="text-xs text-slate-400">Synchronized for selected location</p>
          </div>

          <label class="flex items-center gap-2 cursor-pointer bg-slate-900 px-3 py-1.5 rounded-xl border border-slate-800 text-xs">
            <input type="checkbox" id="prayer-notif-toggle" checked class="accent-amber-500 w-4 h-4">
            <span class="text-amber-300 font-medium"><i class="fa-solid fa-bell"></i> Alerts</span>
          </label>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left text-xs">
            <thead class="uppercase text-slate-400 border-b border-slate-800/80">
              <tr>
                <th class="py-3 px-3">Prayer</th>
                <th class="py-3 px-3">Adhan Time</th>
                <th class="py-3 px-3">Iqamah</th>
                <th class="py-3 px-3 text-right">Status</th>
              </tr>
            </thead>
            <tbody id="prayer-schedule-rows" class="divide-y divide-slate-800/60">
              <!-- Dynamic Rows -->
            </tbody>
          </table>
        </div>

        <div class="bg-slate-900/90 rounded-2xl p-4 border border-slate-800/90 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center text-lg">
              <i class="fa-solid fa-volume-high"></i>
            </div>
            <div>
              <p class="text-xs font-bold text-slate-200">Makkah Adhan Recitation</p>
              <p class="text-[10px] text-slate-400">Full audio call to prayer</p>
            </div>
          </div>
          <button onclick="playAdhanAudio()" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs transition shadow-md">
            <i class="fa-solid fa-play mr-1"></i> Play Adhan
          </button>
        </div>
      </div>
    </div>

    <!-- TAB 6: DUAS & AZKAR VIEW -->
    <div id="tab-view-dua" class="tab-view hidden space-y-6">
      <div class="flex flex-col md:flex-row items-center justify-between gap-4 border-b border-slate-800 pb-4">
        <div>
          <h3 class="text-2xl font-extrabold text-amber-300 flex items-center gap-2">
            <i class="fa-solid fa-hands-holding-child text-amber-400"></i> Fortress of the Muslim (Duas)
          </h3>
          <p class="text-xs text-slate-400">Authentic daily supplications with audio and translations</p>
        </div>

        <input type="text" id="dua-search-input" oninput="filterDuas()" placeholder="Search Duas (e.g. Travel, Morning, Protection)..." 
               class="w-full md:w-80 px-4 py-2.5 rounded-xl bg-slate-900 border border-slate-700 text-xs text-slate-100 placeholder-slate-500 focus:outline-none focus:border-amber-400">
      </div>

      <div class="grid md:grid-cols-2 gap-4" id="duas-grid-container">
        <!-- Dynamic Cards -->
      </div>
    </div>

    <!-- TAB 7: AUDIO STUDIO VIEW -->
    <div id="tab-view-audio" class="tab-view hidden space-y-6">
      <div class="glass-card-gold rounded-3xl p-6 lg:p-8 border border-amber-500/40 relative overflow-hidden shadow-2xl">
        <div class="max-w-2xl space-y-3 relative z-10">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/20 text-emerald-300 text-xs font-bold border border-emerald-500/40">
            <i class="fa-solid fa-headphones text-emerald-400"></i> Audio Studio
          </div>
          <h2 class="text-2xl lg:text-3xl font-extrabold text-amber-300">
            Islamic Audio Learning Suite
          </h2>
          <p class="text-xs text-slate-200 leading-relaxed">
            Adjust reciters, audio speeds (`0.75x`, `1.0x`, `1.25x`), and listen to word-by-word pronunciation trainer.
          </p>
        </div>
      </div>

      <div class="grid md:grid-cols-2 gap-6">
        <div class="glass-card p-5 rounded-3xl border border-amber-500/30 space-y-4">
          <h3 class="font-bold text-sm text-amber-300 border-b border-slate-800 pb-2">Select Reciter</h3>
          <select id="studio-reciter-select" onchange="changeGlobalReciter(this.value)" class="w-full bg-slate-900 text-amber-200 border border-slate-700 rounded-xl p-2.5 text-xs font-semibold outline-none focus:border-amber-400">
            <option value="ar.husary">Mahmoud Khalil Al-Husary (Slow Tajweed)</option>
            <option value="ar.alafasy" selected>Mishary Rashid Alafasy (Clear & Smooth)</option>
            <option value="ar.minshawi">Siddiq Al-Minshawi (Classic Tajweed)</option>
            <option value="ar.abdulbasitmurattal">Abdul Basit Abdul Samad (Murattal)</option>
          </select>
        </div>

        <div class="glass-card p-5 rounded-3xl border border-emerald-500/30 space-y-4">
          <h3 class="font-bold text-sm text-emerald-300 border-b border-slate-800 pb-2">Playback Speed</h3>
          <div class="flex items-center gap-2">
            <button onclick="setGlobalSpeed(0.75)" class="px-4 py-2 rounded-xl bg-slate-800 text-amber-300 hover:bg-amber-500 hover:text-slate-950 font-bold text-xs">0.75x (Slow Learning)</button>
            <button onclick="setGlobalSpeed(1.0)" class="px-4 py-2 rounded-xl bg-amber-500 text-slate-950 font-bold text-xs">1.0x (Normal)</button>
            <button onclick="setGlobalSpeed(1.25)" class="px-4 py-2 rounded-xl bg-slate-800 text-amber-300 hover:bg-amber-500 hover:text-slate-950 font-bold text-xs">1.25x (Fast)</button>
          </div>
        </div>
      </div>
    </div>

  </main>

  <!-- FLOATING AUDIO PLAYER BAR -->
  <div id="sticky-audio-player" class="fixed bottom-16 md:bottom-4 left-4 right-4 max-w-4xl mx-auto z-40 glass-card-gold rounded-2xl p-3 border border-amber-500/40 hidden shadow-2xl transition-all">
    <div class="flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 overflow-hidden">
        <div class="w-10 h-10 rounded-xl bg-amber-500/30 text-amber-300 flex items-center justify-center text-lg shrink-0">
          <i class="fa-solid fa-volume-high animate-pulse"></i>
        </div>
        <div class="truncate">
          <p id="player-track-title" class="text-xs font-bold text-slate-100 truncate">Audio Playing...</p>
          <p id="player-track-sub" class="text-[10px] text-amber-300/80 truncate">Reciter</p>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <button onclick="toggleGlobalAudioPlay()" id="player-play-btn" class="w-9 h-9 rounded-xl bg-amber-500 text-slate-950 font-bold flex items-center justify-center text-sm hover:bg-amber-400">
          <i class="fa-solid fa-pause" id="player-play-icon"></i>
        </button>
        <button onclick="closeGlobalAudioPlayer()" class="w-8 h-8 rounded-xl bg-slate-800 text-slate-400 hover:text-white flex items-center justify-center text-xs">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
    </div>
  </div>

  <!-- BOTTOM NAVIGATION BAR -->
  <nav class="fixed bottom-0 left-0 right-0 z-50 glass-card border-t border-amber-500/20 px-2 py-2">
    <div class="max-w-md mx-auto flex items-center justify-around text-center">
      <button onclick="switchTab('home')" id="navbtn-home" class="flex flex-col items-center gap-1 text-amber-400 text-xs font-bold p-1">
        <i class="fa-solid fa-house text-lg"></i>
        <span>Home</span>
      </button>

      <button onclick="switchTab('quran')" id="navbtn-quran" class="flex flex-col items-center gap-1 text-slate-400 hover:text-amber-300 text-xs font-medium p-1">
        <i class="fa-solid fa-book-quran text-lg"></i>
        <span>Quran</span>
      </button>

      <button onclick="switchTab('qibla')" id="navbtn-qibla" class="flex flex-col items-center gap-1 text-slate-400 hover:text-amber-300 text-xs font-medium p-1">
        <i class="fa-solid fa-compass text-lg"></i>
        <span>Qibla</span>
      </button>

      <button onclick="switchTab('tasbeeh')" id="navbtn-tasbeeh" class="flex flex-col items-center gap-1 text-slate-400 hover:text-amber-300 text-xs font-medium p-1">
        <i class="fa-solid fa-fingerprint text-lg"></i>
        <span>Tasbih</span>
      </button>

      <button onclick="switchTab('dua')" id="navbtn-dua" class="flex flex-col items-center gap-1 text-slate-400 hover:text-amber-300 text-xs font-medium p-1">
        <i class="fa-solid fa-hands-holding-child text-lg"></i>
        <span>Duas</span>
      </button>
    </div>
  </nav>

  <script>
    const AppState = {
      websiteName: "Noorul Deen",
      founderName: "MD Mahsood Alam Laskar",
      activeTab: "home",
      selectedCity: "Silchar",
      currentReciter: "ar.alafasy",
      audioSpeed: 1.0,
      
      // Qibla Compass State
      compassHeading: 0,
      targetQiblaAngle: 277.8, // Silchar default
      userCoords: { lat: 24.8333, lng: 92.7789 },
      
      // Digital Tasbih State
      tasbeehCount: 0,
      tasbeehTarget: 33,
      tasbeehRound: 1,
      tasbeehToday: 0,
      tasbeehLifetime: 0,
      selectedDhikr: "SubhanAllah",
      
      // Player handle
      activeAudio: null,
      isPlaying: false
    };

    const CityCoordsDB = {
      Silchar: { 
        lat: 24.8333, lng: 92.7789, 
        city: "Silchar", district: "Cachar", state: "Assam", country: "India",
        fullName: "Silchar, Cachar District, Assam, India",
        prayers: { Fajr: "04:15", Sunrise: "05:35", Dhuhr: "11:55", Asr: "15:20", Maghrib: "18:12", Isha: "19:30" },
        iqamah: { Fajr: "04:40", Dhuhr: "12:30", Asr: "15:45", Maghrib: "18:16", Isha: "20:00" }
      },
      Delhi: { 
        lat: 28.6139, lng: 77.2090, 
        city: "New Delhi", district: "Central Delhi", state: "Delhi", country: "India",
        fullName: "New Delhi, Central Delhi, Delhi, India",
        prayers: { Fajr: "04:40", Sunrise: "06:00", Dhuhr: "12:25", Asr: "15:55", Maghrib: "18:50", Isha: "20:10" },
        iqamah: { Fajr: "05:00", Dhuhr: "13:00", Asr: "16:15", Maghrib: "18:54", Isha: "20:30" }
      },
      Mumbai: { 
        lat: 19.0760, lng: 72.8777, 
        city: "Mumbai", district: "Mumbai City", state: "Maharashtra", country: "India",
        fullName: "Mumbai, Mumbai City, Maharashtra, India",
        prayers: { Fajr: "05:10", Sunrise: "06:25", Dhuhr: "12:40", Asr: "16:00", Maghrib: "18:55", Isha: "20:12" },
        iqamah: { Fajr: "05:30", Dhuhr: "13:15", Asr: "16:20", Maghrib: "18:59", Isha: "20:30" }
      },
      Kolkata: { 
        lat: 22.5726, lng: 88.3639, 
        city: "Kolkata", district: "Kolkata District", state: "West Bengal", country: "India",
        fullName: "Kolkata, Kolkata District, West Bengal, India",
        prayers: { Fajr: "04:10", Sunrise: "05:30", Dhuhr: "11:48", Asr: "15:10", Maghrib: "18:05", Isha: "19:22" },
        iqamah: { Fajr: "04:30", Dhuhr: "12:15", Asr: "15:30", Maghrib: "18:09", Isha: "19:45" }
      },
      Makkah: { 
        lat: 21.4225, lng: 39.8262, 
        city: "Makkah", district: "Makkah Al-Mukarramah", state: "Makkah Province", country: "Saudi Arabia",
        fullName: "Makkah, Makkah Province, Saudi Arabia",
        prayers: { Fajr: "04:45", Sunrise: "06:05", Dhuhr: "12:22", Asr: "15:45", Maghrib: "18:40", Isha: "20:10" },
        iqamah: { Fajr: "05:05", Dhuhr: "12:40", Asr: "16:00", Maghrib: "18:45", Isha: "20:30" }
      },
      Madinah: { 
        lat: 24.4672, lng: 39.6112, 
        city: "Madinah", district: "Madinah Al-Munawwarah", state: "Al Madinah Province", country: "Saudi Arabia",
        fullName: "Madinah, Al Madinah Province, Saudi Arabia",
        prayers: { Fajr: "04:42", Sunrise: "06:04", Dhuhr: "12:23", Asr: "15:48", Maghrib: "18:42", Isha: "20:12" },
        iqamah: { Fajr: "05:02", Dhuhr: "12:40", Asr: "16:05", Maghrib: "18:47", Isha: "20:30" }
      },
      London: { 
        lat: 51.5074, lng: -0.1278, 
        city: "London", district: "Greater London", state: "England", country: "UK",
        fullName: "London, Greater London, England, UK",
        prayers: { Fajr: "03:50", Sunrise: "05:50", Dhuhr: "13:05", Asr: "17:10", Maghrib: "20:18", Isha: "22:10" },
        iqamah: { Fajr: "04:15", Dhuhr: "13:30", Asr: "17:30", Maghrib: "20:22", Isha: "22:30" }
      },
      NewYork: { 
        lat: 40.7128, lng: -74.0060, 
        city: "New York City", district: "Manhattan", state: "New York", country: "USA",
        fullName: "New York City, New York State, USA",
        prayers: { Fajr: "04:30", Sunrise: "06:10", Dhuhr: "13:00", Asr: "16:50", Maghrib: "19:50", Isha: "21:20" },
        iqamah: { Fajr: "04:55", Dhuhr: "13:20", Asr: "17:10", Maghrib: "19:54", Isha: "21:40" }
      }
    };

    const DhikrPresetsDB = {
      SubhanAllah: { arabic: "سُبْحَانَ اللَّهِ", english: "Glory be to Allah", target: 33 },
      Alhamdulillah: { arabic: "الْحَمْدُ لِلَّهِ", english: "All praise is due to Allah", target: 33 },
      AllahuAkbar: { arabic: "اللَّهُ أَكْبَرُ", english: "Allah is the Greatest", target: 34 },
      Astaghfirullah: { arabic: "أَسْتَغْفِرُ اللَّهَ", english: "I seek forgiveness from Allah", target: 100 },
      LaIlahaIllallah: { arabic: "لَا إِلَٰهَ إِلَّا اللَّهُ", english: "There is no deity except Allah", target: 100 },
      Salawat: { arabic: "صَلَّى اللَّهُ عَلَيْهِ وَسَلَّمَ", english: "Peace & blessings be upon Prophet Muhammad", target: 100 },
      Custom: { arabic: "ذِكْرٌ خَاصٌّ", english: "Custom Dhikr Target", target: 100 }
    };

    const SurahList = [
      { id: 1, name: "Al-Fatihah", arabic: "الفاتحة", type: "Makki", verses: 7, urdu: "الفاتحہ" },
      { id: 2, name: "Al-Baqarah", arabic: "البقرة", type: "Madani", verses: 286, urdu: "البقرہ" },
      { id: 3, name: "Ali 'Imran", arabic: "آل عمران", type: "Madani", verses: 200, urdu: "آل عمران" },
      { id: 36, name: "Ya-Sin", arabic: "يس", type: "Makki", verses: 83, urdu: "یس" },
      { id: 55, name: "Ar-Rahman", arabic: "الرحمن", type: "Madani", verses: 78, urdu: "الرحمٰن" },
      { id: 67, name: "Al-Mulk", arabic: "الملك", type: "Makki", verses: 30, urdu: "الملک" },
      { id: 112, name: "Al-Ikhlas", arabic: "الإخلاص", type: "Makki", verses: 4, urdu: "الإخلاص" },
      { id: 113, name: "Al-Falaq", arabic: "الفلق", type: "Makki", verses: 5, urdu: "الفلق" },
      { id: 114, name: "An-Nas", arabic: "الناس", type: "Makki", verses: 6, urdu: "الناس" }
    ];

    const DuasDB = [
      {
        id: 1,
        title: "Dua Before Sleeping",
        arabic: "بِاسْمِكَ اللَّهُمَّ أَمُوتُ وَأَحْيَا",
        english: "In Your name O Allah, I live and die.",
        urdu: "اے اللہ! میں تیرے نام کے ساتھ مرتا ہوں اور جیتا ہوں۔"
      },
      {
        id: 2,
        title: "Dua Upon Waking Up",
        arabic: "الْحَمْدُ لِلَّهِ الَّذِي أَحْيَانَا بَعْدَ مَا أَمَاتَنَا وَإِلَيْهِ النُّشُورُ",
        english: "All praise is for Allah who gave us life after causing us to die, and unto Him is the resurrection.",
        urdu: "تمام تعریفیں اللہ کے لیے ہیں جس نے ہمیں مارنے کے بعد زندہ کیا اور اسی کی طرف لوٹنا ہے۔"
      },
      {
        id: 3,
        title: "Dua for Travelling",
        arabic: "سُبْحَانَ الَّذِي سَخَّرَ لَنَا هَٰذَا وَمَا كُنَّا لَهُ مُقْرِنِينَ وَإِنَّا إِلَىٰ رَبِّنَا لَمُنْقَلِبُونَ",
        english: "Glory be to Him Who has subjected this to us, and we could never have accomplished it by ourselves.",
        urdu: "پاک ہے وہ ذات جس نے اس کو ہمارے بس میں کر دیا، اور ہم اس پر قابو پانے والے نہ تھے۔"
      }
    ];

    function calculateQiblaAngle(lat, lng) {
      const kaabaLat = 21.4225 * (Math.PI / 180);
      const kaabaLng = 39.8262 * (Math.PI / 180);
      const userLat = lat * (Math.PI / 180);
      const userLng = lng * (Math.PI / 180);

      const dLng = kaabaLng - userLng;
      const y = Math.sin(dLng);
      const x = Math.cos(userLat) * Math.tan(kaabaLat) - Math.sin(userLat) * Math.cos(dLng);

      let qiblaRad = Math.atan2(y, x);
      let qiblaDeg = (qiblaRad * 180 / Math.PI + 360) % 360;
      return parseFloat(qiblaDeg.toFixed(1));
    }

    function calculateDistanceToMakkah(lat, lng) {
      const R = 6371;
      const dLat = (21.4225 - lat) * (Math.PI / 180);
      const dLng = (39.8262 - lng) * (Math.PI / 180);
      const a = Math.sin(dLat / 2) * Math.sin(dLat / 2) +
                Math.cos(lat * (Math.PI / 180)) * Math.cos(21.4225 * (Math.PI / 180)) *
                Math.sin(dLng / 2) * Math.sin(dLng / 2);
      const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
      return Math.round(R * c);
    }

    function updateSelectedCity(cityName) {
      if (CityCoordsDB[cityName]) {
        const city = CityCoordsDB[cityName];
        AppState.selectedCity = cityName;
        AppState.userCoords = { lat: city.lat, lng: city.lng };
        AppState.targetQiblaAngle = calculateQiblaAngle(city.lat, city.lng);

        // Header and Dropdowns
        document.getElementById('header-city-select').value = cityName;
        document.getElementById('qibla-city-dropdown').value = cityName;

        // Detailed Location UI updates
        document.getElementById('dash-location-full-text').innerText = city.fullName;
        document.getElementById('dash-city-short-name').innerText = `${city.city}, ${city.district}`;
        document.getElementById('dash-qibla-degree').innerText = `${AppState.targetQiblaAngle}° W`;
        document.getElementById('qibla-target-angle').innerText = `${AppState.targetQiblaAngle}° West of North`;

        document.getElementById('qibla-loc-city').innerText = city.city;
        document.getElementById('qibla-loc-district').innerText = city.district;
        document.getElementById('qibla-loc-state').innerText = city.state;
        document.getElementById('qibla-loc-country').innerText = city.country;
        document.getElementById('qibla-loc-coords').innerText = `${city.lat}° N, ${city.lng}° E`;

        const dist = calculateDistanceToMakkah(city.lat, city.lng);
        document.getElementById('qibla-distance-km').innerText = `~${dist.toLocaleString()} km to Makkah`;

        renderPrayerSchedule();
        updateCompassDisplay();
        calculateNextPrayerAndCountdown();
      }
    }

    function requestGPSLocation() {
      if (navigator.geolocation) {
        document.getElementById('compass-status-text').innerText = "Requesting GPS signal...";
        navigator.geolocation.getCurrentPosition(
          (position) => {
            const lat = position.coords.latitude;
            const lng = position.coords.longitude;
            AppState.userCoords = { lat, lng };
            AppState.targetQiblaAngle = calculateQiblaAngle(lat, lng);

            document.getElementById('dash-location-full-text').innerText = `GPS Position (${lat.toFixed(2)}° N, ${lng.toFixed(2)}° E)`;
            document.getElementById('dash-city-short-name').innerText = "GPS Location";
            document.getElementById('qibla-loc-city').innerText = "GPS Position";
            document.getElementById('qibla-loc-district').innerText = "-";
            document.getElementById('qibla-loc-state').innerText = "-";
            document.getElementById('qibla-loc-country').innerText = "Auto Detected";
            document.getElementById('qibla-loc-coords').innerText = `${lat.toFixed(2)}° N, ${lng.toFixed(2)}° E`;
            document.getElementById('dash-qibla-degree').innerText = `${AppState.targetQiblaAngle}° W`;
            document.getElementById('qibla-target-angle').innerText = `${AppState.targetQiblaAngle}° West of North`;
            document.getElementById('compass-status-text').innerText = "GPS Calibrated Accurately";

            const dist = calculateDistanceToMakkah(lat, lng);
            document.getElementById('qibla-distance-km').innerText = `~${dist.toLocaleString()} km to Makkah`;

            updateCompassDisplay();
          },
          (error) => {
            document.getElementById('compass-status-text').innerText = "GPS Permission Denied. Using Default.";
          }
        );
      }
    }

    function calculateNextPrayerAndCountdown() {
      const activeData = CityCoordsDB[AppState.selectedCity] || CityCoordsDB['Silchar'];
      const prayers = activeData.prayers;
      const now = new Date();

      // Convert times into Date objects for today
      const prayerList = [
        { name: "Fajr", timeStr: prayers.Fajr },
        { name: "Dhuhr", timeStr: prayers.Dhuhr },
        { name: "Asr", timeStr: prayers.Asr },
        { name: "Maghrib", timeStr: prayers.Maghrib },
        { name: "Isha", timeStr: prayers.Isha }
      ];

      let nextPrayer = null;
      let targetTime = null;

      for (let p of prayerList) {
        const [hours, minutes] = p.timeStr.split(':').map(Number);
        const pDate = new Date(now.getFullYear(), now.getMonth(), now.getDate(), hours, minutes, 0);

        if (pDate > now) {
          nextPrayer = p.name;
          targetTime = pDate;
          break;
        }
      }

      // If all prayers today have passed, next prayer is tomorrow's Fajr
      if (!nextPrayer) {
        nextPrayer = "Fajr";
        const [hours, minutes] = prayers.Fajr.split(':').map(Number);
        targetTime = new Date(now.getFullYear(), now.getMonth(), now.getDate() + 1, hours, minutes, 0);
      }

      // Update next prayer title name
      document.getElementById('dash-next-prayer-name').innerText = nextPrayer;

      // Calculate Time Difference in seconds
      const diffMs = targetTime - now;
      const diffSec = Math.max(0, Math.floor(diffMs / 1000));

      const hrs = String(Math.floor(diffSec / 3600)).padStart(2, '0');
      const mins = String(Math.floor((diffSec % 3600) / 60)).padStart(2, '0');
      const secs = String(diffSec % 60).padStart(2, '0');

      document.getElementById('dash-prayer-countdown').innerText = `${hrs}:${mins}:${secs}`;
    }

    function updateCompassDisplay() {
      const bezel = document.getElementById('compass-dial-bezel');
      const pin = document.getElementById('compass-kaaba-pin');
      const hub = document.getElementById('compass-center-hub');

      if (bezel) {
        bezel.style.transform = `rotate(${-AppState.compassHeading}deg)`;
      }

      if (pin) {
        pin.style.transform = `rotate(${AppState.targetQiblaAngle}deg)`;
      }

      const mainHeadingEl = document.getElementById('compass-main-heading');
      if (mainHeadingEl) {
        mainHeadingEl.innerText = `${AppState.compassHeading.toFixed(1)}°`;
      }

      // Check alignment (within 5 degrees tolerance)
      const diff = Math.abs((AppState.compassHeading - AppState.targetQiblaAngle + 360) % 360);
      const isAligned = diff <= 5 || diff >= 355;

      if (isAligned && hub) {
        hub.classList.add('emerald-glow', 'border-emerald-400');
        document.getElementById('compass-alignment-label').innerText = "ALIGNED KAABA";
        document.getElementById('compass-alignment-label').className = "text-[8px] font-extrabold uppercase text-emerald-300 tracking-tight";
      } else if (hub) {
        hub.classList.remove('emerald-glow', 'border-emerald-400');
        document.getElementById('compass-alignment-label').innerText = "FACING DIRECTION";
        document.getElementById('compass-alignment-label').className = "text-[8px] font-bold uppercase text-slate-400 tracking-tight";
      }
    }

    function manualRotateCompass(val) {
      AppState.compassHeading = parseFloat(val);
      document.getElementById('slider-bearing-val').innerText = `${val}°`;
      updateCompassDisplay();
    }

    function calibrateCompass() {
      AppState.compassHeading = 0;
      document.getElementById('compass-manual-slider').value = 0;
      document.getElementById('slider-bearing-val').innerText = `0°`;
      updateCompassDisplay();
    }

    // Device Gyroscope listener for mobile device orientation
    if (window.DeviceOrientationEvent) {
      window.addEventListener('deviceorientation', function(event) {
        if (event.webkitCompassHeading) {
          AppState.compassHeading = event.webkitCompassHeading;
        } else if (event.alpha) {
          AppState.compassHeading = 360 - event.alpha;
        }
        updateCompassDisplay();
      }, true);
    }

    function playBeadClickSound() {
      const chk = document.getElementById('tasbeeh-sound-chk');
      if (chk && !chk.checked) return;

      try {
        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();

        osc.type = 'triangle';
        osc.frequency.setValueAtTime(420, audioCtx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(120, audioCtx.currentTime + 0.08);

        gain.gain.setValueAtTime(0.2, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.08);

        osc.connect(gain);
        gain.connect(audioCtx.destination);

        osc.start();
        osc.stop(audioCtx.currentTime + 0.08);
      } catch (e) {}
    }

    function incrementTasbeeh() {
      AppState.tasbeehCount++;
      AppState.tasbeehToday++;
      AppState.tasbeehLifetime++;

      const vibChk = document.getElementById('tasbeeh-vibrate-chk');
      if (vibChk && vibChk.checked && navigator.vibrate) {
        navigator.vibrate(40);
      }

      playBeadClickSound();

      if (AppState.tasbeehCount >= AppState.tasbeehTarget) {
        AppState.tasbeehRound++;
        document.getElementById('tasbeeh-lap-badge').innerText = `Round ${AppState.tasbeehRound} Completed!`;
        AppState.tasbeehCount = 0;
      }

      updateTasbeehUI();
    }

    function updateTasbeehUI() {
      document.getElementById('tasbeeh-big-num').innerText = AppState.tasbeehCount;
      document.getElementById('tasbeeh-goal-label').innerText = `Goal: ${AppState.tasbeehTarget}`;
      document.getElementById('tasbeeh-stat-today').innerText = AppState.tasbeehToday;
      document.getElementById('tasbeeh-stat-lifetime').innerText = AppState.tasbeehLifetime;

      const ring = document.getElementById('tasbeeh-svg-ring');
      if (ring) {
        const circumference = 722;
        const progress = AppState.tasbeehCount / AppState.tasbeehTarget;
        const offset = circumference - (progress * circumference);
        ring.style.strokeDashoffset = Math.max(0, offset);
      }

      localStorage.setItem('nooruldeen_tasbeeh_today', AppState.tasbeehToday);
      localStorage.setItem('nooruldeen_tasbeeh_life', AppState.tasbeehLifetime);
    }

    function resetTasbeehCounter() {
      AppState.tasbeehCount = 0;
      AppState.tasbeehRound = 1;
      document.getElementById('tasbeeh-lap-badge').innerText = "Round 1 Active";
      updateTasbeehUI();
    }

    function onTasbeehPresetChange(val) {
      AppState.selectedDhikr = val;
      const customBox = document.getElementById('custom-target-box');

      if (val === 'Custom') {
        customBox.classList.remove('hidden');
      } else {
        customBox.classList.add('hidden');
        const preset = DhikrPresetsDB[val];
        if (preset) {
          AppState.tasbeehTarget = preset.target;
          document.getElementById('tasbeeh-arabic-text').innerText = preset.arabic;
          document.getElementById('tasbeeh-translation-text').innerText = `"${preset.english}"`;
        }
      }

      resetTasbeehCounter();
    }

    function applyCustomTarget() {
      const input = document.getElementById('custom-target-input');
      const val = parseInt(input.value) || 100;
      AppState.tasbeehTarget = val;
      document.getElementById('tasbeeh-arabic-text').innerText = "ذِكْرٌ خَاصٌّ";
      document.getElementById('tasbeeh-translation-text').innerText = `"Custom Target (${val}x)"`;
      resetTasbeehCounter();
    }

    function speakCurrentDhikr() {
      const preset = DhikrPresetsDB[AppState.selectedDhikr];
      if (preset && window.speechSynthesis) {
        const speech = new SpeechSynthesisUtterance(preset.arabic);
        speech.lang = 'ar-SA';
        window.speechSynthesis.speak(speech);
      }
    }

    function switchTab(tabName) {
      AppState.activeTab = tabName;
      document.querySelectorAll('.tab-view').forEach(el => el.classList.add('hidden'));
      
      const target = document.getElementById(`tab-view-${tabName}`);
      if (target) {
        target.classList.remove('hidden');
      }

      ['home', 'quran', 'qibla', 'tasbeeh', 'dua'].forEach(t => {
        const btn = document.getElementById(`navbtn-${t}`);
        if (btn) {
          btn.className = (t === tabName)
            ? "flex flex-col items-center gap-1 text-amber-400 text-xs font-bold p-1"
            : "flex flex-col items-center gap-1 text-slate-400 hover:text-amber-300 text-xs font-medium p-1";
        }
      });

      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function dismissWelcomeModal() {
      document.getElementById('welcome-modal').classList.add('hidden');
      localStorage.setItem('nooruldeen_onboarded', 'true');
    }

    function toggleDarkMode() {
      const html = document.documentElement;
      const icon = document.getElementById('theme-icon');
      if (html.classList.contains('dark')) {
        html.classList.remove('dark');
        html.classList.add('light');
        icon.className = "fa-solid fa-sun";
      } else {
        html.classList.remove('light');
        html.classList.add('dark');
        icon.className = "fa-solid fa-moon";
      }
    }

    function renderSurahGrid() {
      const container = document.getElementById('surah-grid-container');
      if (!container) return;

      container.innerHTML = SurahList.map(surah => `
        <div onclick="openSurahReader(${surah.id}, '${surah.name}')" class="glass-card p-4 rounded-2xl border border-slate-800 hover:border-amber-400/60 transition cursor-pointer flex items-center justify-between group shadow-sm">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-slate-900 border border-amber-500/30 text-amber-300 font-bold text-xs flex items-center justify-center shrink-0 group-hover:bg-amber-500 group-hover:text-slate-950 transition">
              ${surah.id}
            </div>
            <div>
              <h4 class="font-bold text-xs text-slate-100 group-hover:text-amber-300">${surah.name}</h4>
              <p class="text-[10px] text-slate-400">${surah.type} • ${surah.verses} Ayahs</p>
            </div>
          </div>
          <span class="arabic-font text-xl text-amber-200">${surah.arabic}</span>
        </div>
      `).join('');
    }

    function filterSurahList() {
      const query = document.getElementById('quran-search-input').value.toLowerCase();
      const filtered = SurahList.filter(s => s.name.toLowerCase().includes(query) || s.id.toString() === query || s.urdu.includes(query));
      const container = document.getElementById('surah-grid-container');
      
      container.innerHTML = filtered.map(surah => `
        <div onclick="openSurahReader(${surah.id}, '${surah.name}')" class="glass-card p-4 rounded-2xl border border-slate-800 hover:border-amber-400/60 transition cursor-pointer flex items-center justify-between group shadow-sm">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-slate-900 border border-amber-500/30 text-amber-300 font-bold text-xs flex items-center justify-center shrink-0">
              ${surah.id}
            </div>
            <div>
              <h4 class="font-bold text-xs text-slate-100 group-hover:text-amber-300">${surah.name}</h4>
              <p class="text-[10px] text-slate-400">${surah.type} • ${surah.verses} Ayahs</p>
            </div>
          </div>
          <span class="arabic-font text-xl text-amber-200">${surah.arabic}</span>
        </div>
      `).join('');
    }

    function setQuranFilter(filter) {
      document.querySelectorAll('#tab-view-quran button').forEach(b => {
        if (b.id && b.id.startsWith('qfilter-')) {
          b.className = "px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 text-slate-300 hover:bg-slate-700";
        }
      });
      const targetBtn = document.getElementById(`qfilter-${filter.toLowerCase()}`);
      if (targetBtn) targetBtn.className = "px-3 py-1.5 rounded-lg text-xs font-semibold bg-amber-500 text-slate-950";

      if (filter === 'all') {
        renderSurahGrid();
      } else {
        const filtered = SurahList.filter(s => s.type === filter);
        const container = document.getElementById('surah-grid-container');
        container.innerHTML = filtered.map(surah => `
          <div onclick="openSurahReader(${surah.id}, '${surah.name}')" class="glass-card p-4 rounded-2xl border border-slate-800 hover:border-amber-400/60 transition cursor-pointer flex items-center justify-between group shadow-sm">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-slate-900 border border-amber-500/30 text-amber-300 font-bold text-xs flex items-center justify-center shrink-0">
                ${surah.id}
              </div>
              <div>
                <h4 class="font-bold text-xs text-slate-100 group-hover:text-amber-300">${surah.name}</h4>
                <p class="text-[10px] text-slate-400">${surah.type} • ${surah.verses} Ayahs</p>
              </div>
            </div>
            <span class="arabic-font text-xl text-amber-200">${surah.arabic}</span>
          </div>
        `).join('');
      }
    }

    function renderDuasGrid() {
      const container = document.getElementById('duas-grid-container');
      if (!container) return;

      container.innerHTML = DuasDB.map(dua => `
        <div class="glass-card p-5 rounded-3xl border border-amber-500/20 space-y-3">
          <h4 class="font-bold text-xs text-amber-300 border-b border-slate-800 pb-2">${dua.title}</h4>
          <p class="arabic-font text-2xl text-right text-amber-200 leading-loose">${dua.arabic}</p>
          <p class="urdu-font text-sm text-right text-emerald-300 font-medium">${dua.urdu}</p>
          <p class="text-xs text-slate-300 italic">"${dua.english}"</p>
          <button onclick="speakTextSequential('${dua.arabic}', '${dua.urdu}', '${dua.english}')" class="w-full py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-amber-300 font-semibold text-xs transition border border-amber-500/20 flex items-center justify-center gap-2">
            <i class="fa-solid fa-volume-high"></i> Listen Dua Voice
          </button>
        </div>
      `).join('');
    }

    function renderPrayerSchedule() {
      const cityData = CityCoordsDB[AppState.selectedCity] || CityCoordsDB['Silchar'];
      const p = cityData.prayers;
      const iq = cityData.iqamah;

      function convertTo12H(time24) {
        if (time24 === '-') return '-';
        const [h, m] = time24.split(':').map(Number);
        const period = h >= 12 ? 'PM' : 'AM';
        const h12 = h % 12 || 12;
        return `${String(h12).padStart(2, '0')}:${String(m).padStart(2, '0')} ${period}`;
      }

      const rows = [
        { name: "Fajr", adhan: convertTo12H(p.Fajr), iqamah: convertTo12H(iq.Fajr) },
        { name: "Sunrise", adhan: convertTo12H(p.Sunrise), iqamah: "-" },
        { name: "Dhuhr", adhan: convertTo12H(p.Dhuhr), iqamah: convertTo12H(iq.Dhuhr) },
        { name: "Asr", adhan: convertTo12H(p.Asr), iqamah: convertTo12H(iq.Asr) },
        { name: "Maghrib", adhan: convertTo12H(p.Maghrib), iqamah: convertTo12H(iq.Maghrib) },
        { name: "Isha", adhan: convertTo12H(p.Isha), iqamah: convertTo12H(iq.Isha) }
      ];

      const tbody = document.getElementById('prayer-schedule-rows');
      if (tbody) {
        tbody.innerHTML = rows.map(r => `
          <tr class="hover:bg-slate-800/40 transition">
            <td class="py-3 px-3 font-bold text-amber-300">${r.name}</td>
            <td class="py-3 px-3 text-slate-200 font-mono">${r.adhan}</td>
            <td class="py-3 px-3 text-slate-400 font-mono">${r.iqamah}</td>
            <td class="py-3 px-3 text-right">
              <span class="px-2 py-0.5 rounded text-[10px] font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-500/40">
                Scheduled
              </span>
            </td>
          </tr>
        `).join('');
      }

      const grid = document.getElementById('home-prayer-grid');
      if (grid) {
        grid.innerHTML = rows.filter(r => r.name !== 'Sunrise').map(r => `
          <div class="glass-card p-3 rounded-2xl border border-slate-800 text-center space-y-1">
            <p class="text-[10px] text-slate-400 font-bold uppercase">${r.name}</p>
            <p class="text-sm font-extrabold text-amber-300 font-mono">${r.adhan}</p>
          </div>
        `).join('');
      }
    }

    function playGlobalTrack(track) {
      const player = document.getElementById('sticky-audio-player');
      document.getElementById('player-track-title').innerText = track.title;
      document.getElementById('player-track-sub').innerText = track.reciter || 'Noorul Deen Reciter';
      player.classList.remove('hidden');

      if (AppState.activeAudio) {
        AppState.activeAudio.pause();
      }

      AppState.activeAudio = new Audio(track.url);
      AppState.activeAudio.playbackRate = AppState.audioSpeed;
      AppState.activeAudio.play();
      AppState.isPlaying = true;
      document.getElementById('player-play-icon').className = "fa-solid fa-pause";
    }

    function toggleGlobalAudioPlay() {
      if (!AppState.activeAudio) return;
      const icon = document.getElementById('player-play-icon');
      if (AppState.isPlaying) {
        AppState.activeAudio.pause();
        AppState.isPlaying = false;
        icon.className = "fa-solid fa-play";
      } else {
        AppState.activeAudio.play();
        AppState.isPlaying = true;
        icon.className = "fa-solid fa-pause";
      }
    }

    function closeGlobalAudioPlayer() {
      if (AppState.activeAudio) {
        AppState.activeAudio.pause();
      }
      document.getElementById('sticky-audio-player').classList.add('hidden');
    }

    function playAdhanAudio() {
      playGlobalTrack({
        title: "Adhan Makkah Al-Mukarramah",
        reciter: "Makkah Muazzin",
        url: "https://cdn.islamic.network/quran/audio/128/ar.alafasy/1.mp3"
      });
    }

    function speakTextSequential(arabic, urdu, english) {
      if ('speechSynthesis' in window) {
        window.speechSynthesis.cancel();

        const msgArabic = new SpeechSynthesisUtterance(arabic);
        msgArabic.lang = 'ar-SA';
        
        const msgUrdu = new SpeechSynthesisUtterance(urdu);
        msgUrdu.lang = 'ur-PK';

        const msgEng = new SpeechSynthesisUtterance(english);
        msgEng.lang = 'en-US';

        msgArabic.onend = () => window.speechSynthesis.speak(msgUrdu);
        msgUrdu.onend = () => window.speechSynthesis.speak(msgEng);

        window.speechSynthesis.speak(msgArabic);
      }
    }

    function setGlobalSpeed(speed) {
      AppState.audioSpeed = speed;
      if (AppState.activeAudio) {
        AppState.activeAudio.playbackRate = speed;
      }
    }

    function changeGlobalReciter(val) {
      AppState.currentReciter = val;
    }

    setInterval(() => {
      const now = new Date();
      const clockEl = document.getElementById('live-clock-display');
      if (clockEl) {
        clockEl.innerText = now.toLocaleTimeString();
      }
      calculateNextPrayerAndCountdown();
    }, 1000);

    window.onload = function() {
      if (localStorage.getItem('nooruldeen_onboarded') === 'true') {
        document.getElementById('welcome-modal').classList.add('hidden');
      }

      const savedToday = localStorage.getItem('nooruldeen_tasbeeh_today');
      const savedLife = localStorage.getItem('nooruldeen_tasbeeh_life');
      if (savedToday) AppState.tasbeehToday = parseInt(savedToday);
      if (savedLife) AppState.tasbeehLifetime = parseInt(savedLife);

      updateSelectedCity('Silchar');
      renderSurahGrid();
      renderDuasGrid();
      updateTasbeehUI();
      calculateNextPrayerAndCountdown();
    };
  </script>
</body>
</html>
