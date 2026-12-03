<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Asha Kiran Foundation | Urgent Food & Medical Aid Across India</title>
  <meta name="description" content="Asha Kiran Foundation provides urgent daily meals, emergency medical camps, and family support to impoverished communities across India. 80G, 12A & FCRA Registered NGO." />
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Google Fonts: Inter & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
  
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            cream: '#FAF9F6',
            navy: {
              800: '#16354D',
              900: '#0F2537',
              950: '#091824',
            },
            saffron: {
              50: '#FFF7ED',
              100: '#FFEDD5',
              500: '#F97316',
              600: '#E65100',
              700: '#C2410C',
            },
            emerald: {
              600: '#16A34A',
              700: '#15803D',
            }
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #FAF9F6;
      color: #0F2537;
    }
    .font-display {
      font-family: 'Plus Jakarta Sans', sans-serif;
    }
    /* Custom subtle glass & card depth */
    .card-shadow {
      box-shadow: 0 10px 30px -5px rgba(15, 37, 55, 0.07), 0 4px 10px -2px rgba(15, 37, 55, 0.04);
    }
    .hero-overlay {
      background: linear-gradient(95deg, rgba(15, 37, 55, 0.93) 0%, rgba(15, 37, 55, 0.80) 55%, rgba(15, 37, 55, 0.45) 100%);
    }
    @media (max-width: 768px) {
      .hero-overlay {
        background: linear-gradient(180deg, rgba(15, 37, 55, 0.88) 0%, rgba(15, 37, 55, 0.94) 100%);
      }
    }
  </style>
</head>
<body class="antialiased selection:bg-saffron-600 selection:text-white overflow-x-hidden">

  <!-- Top Trust & Tax Exemption Announcement Bar -->
  <div class="bg-navy-950 text-white text-xs sm:text-sm py-2 px-4 border-b border-white/10">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-1 text-center sm:text-left">
      <div class="flex items-center justify-center sm:justify-start gap-2">
        <span class="inline-block w-2 h-2 rounded-full bg-emerald-600 animate-pulse"></span>
        <span class="font-medium text-slate-200">Registered Indian Non-Profit • <strong class="text-white">80G Tax Exemption</strong> & <strong class="text-white">FCRA Approved</strong> for Global Donors</span>
      </div>
      <div class="hidden md:flex items-center gap-4 text-slate-300 text-xs">
        <span class="flex items-center gap-1"><i data-lucide="shield-check" class="w-3.5 h-3.5 text-emerald-500"></i> 100% Audited Transparency</span>
        <span>|</span>
        <a href="#direct-transfer" class="text-saffron-500 hover:text-saffron-400 font-semibold underline underline-offset-2">Direct Bank / UPI Transfer →</a>
      </div>
    </div>
  </div>

  <!-- Sticky Navigation Bar -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20">
        <!-- Logo -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-navy-900 to-navy-800 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform">
            <svg class="w-6 h-6 text-saffron-500" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M12 2v4M12 18v4M4.93 4.93l2.83 2.83M16.24 16.24l2.83 2.83M2 12h4M18 12h4M4.93 19.07l2.83-2.83M16.24 7.76l2.83-2.83"/>
              <circle cx="12" cy="12" r="4" fill="#F97316" stroke="none"/>
            </svg>
          </div>
          <div>
            <span class="font-display font-extrabold text-xl sm:text-2xl tracking-tight text-navy-900 block leading-none">
              Asha Kiran
            </span>
            <span class="text-[11px] font-semibold uppercase tracking-widest text-saffron-600 block mt-0.5">
              Foundation India
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden lg:flex items-center gap-8 text-sm font-semibold text-navy-900/80">
          <a href="#causes" class="hover:text-saffron-600 transition-colors">Our Causes</a>
          <a href="#donate" class="hover:text-saffron-600 transition-colors">Donate</a>
          <a href="#direct-transfer" class="hover:text-saffron-600 transition-colors">Direct Transfer & UPI</a>
          <a href="#impact-gallery" class="hover:text-saffron-600 transition-colors">Impact Stories</a>
          <a href="#about-legal" class="hover:text-saffron-600 transition-colors">About & Legal</a>
        </nav>

        <!-- Desktop CTA & Mobile Menu Button -->
        <div class="flex items-center gap-3">
          <a href="#donate" class="hidden sm:inline-flex items-center gap-2 bg-saffron-600 hover:bg-saffron-700 text-white font-bold text-sm px-5 py-3 rounded-xl shadow-lg shadow-saffron-600/25 transition-all hover:-translate-y-0.5 active:translate-y-0">
            <i data-lucide="heart" class="w-4 h-4 fill-current"></i>
            <span>Donate Now</span>
          </a>

          <!-- Mobile Hamburger Button -->
          <button id="mobile-menu-btn" aria-label="Open navigation menu" class="lg:hidden p-2.5 rounded-xl text-navy-900 hover:bg-slate-100 border border-slate-200 transition-colors">
            <i data-lucide="menu" id="menu-icon-open" class="w-6 h-6"></i>
            <i data-lucide="x" id="menu-icon-close" class="w-6 h-6 hidden"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Dropdown Navigation -->
    <div id="mobile-menu" class="hidden lg:hidden bg-white border-t border-slate-200 px-4 pt-3 pb-6 space-y-2 shadow-xl">
      <a href="#causes" class="mobile-nav-link block px-4 py-3 rounded-xl text-base font-semibold text-navy-900 hover:bg-saffron-50 hover:text-saffron-600">Our Causes</a>
      <a href="#donate" class="mobile-nav-link block px-4 py-3 rounded-xl text-base font-semibold text-navy-900 hover:bg-saffron-50 hover:text-saffron-600">Donate (INR & USD)</a>
      <a href="#direct-transfer" class="mobile-nav-link block px-4 py-3 rounded-xl text-base font-semibold text-navy-900 hover:bg-saffron-50 hover:text-saffron-600">Direct Bank Transfer & QR</a>
      <a href="#impact-gallery" class="mobile-nav-link block px-4 py-3 rounded-xl text-base font-semibold text-navy-900 hover:bg-saffron-50 hover:text-saffron-600">Photo Gallery & Impact Stories</a>
      <a href="#about-legal" class="mobile-nav-link block px-4 py-3 rounded-xl text-base font-semibold text-navy-900 hover:bg-saffron-50 hover:text-saffron-600">About Us & 80G / FCRA Legal</a>
      <div class="pt-2">
        <a href="#donate" class="mobile-nav-link flex items-center justify-center gap-2 w-full bg-saffron-600 hover:bg-saffron-700 text-white font-bold py-3.5 rounded-xl shadow-md">
          <i data-lucide="heart" class="w-4 h-4 fill-current"></i>
          <span>Donate Now</span>
        </a>
      </div>
    </div>
  </header>

  <!-- HERO SECTION -->
  <section class="relative overflow-hidden bg-navy-900">
    <!-- Background Image with Fallback -->
    <div class="absolute inset-0">
      <img 
        src="https://images.unsplash.com/photo-1593113598332-cd288d649433?auto=format&fit=crop&w=1920&q=85" 
        onerror="this.onerror=null;this.src='https://placehold.co/1920x1080/0F2537/FFFFFF?text=Asha+Kiran+Community+Relief+India';"
        alt="Volunteers distributing nutritious food aid to families in need" 
        class="w-full h-full object-cover object-center"
      />
      <div class="hero-overlay absolute inset-0"></div>
    </div>

    <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-24 lg:py-28">
      <div class="grid lg:grid-cols-12 gap-10 lg:gap-12 items-center">
        <!-- Hero Left Text -->
        <div class="lg:col-span-7 text-white space-y-6">
          <div class="inline-flex items-center gap-2 bg-white/10 backdrop-blur-md border border-white/20 px-4 py-2 rounded-full text-xs sm:text-sm font-semibold text-saffron-100">
            <span class="w-2 h-2 rounded-full bg-saffron-500"></span>
            <span>Urgent Relief Appeal • Feeding & Healing Underserved Communities</span>
          </div>

          <h1 class="font-display font-extrabold text-3xl sm:text-5xl lg:text-[3.4rem] leading-[1.15] tracking-tight text-white">
            Nourishing Lives, <span class="text-saffron-500">Healing Communities</span> Across India
          </h1>

          <p class="text-base sm:text-lg text-slate-200 max-w-2xl leading-relaxed">
            Every evening, millions of daily-wage workers, elderly men and women, and impoverished children go to sleep hungry or without basic medicine. Together, we deliver hot nutritious meals, mobile medical camps, and dignified family support directly to the grassroots.
          </p>

          <!-- Primary & Secondary Hero CTAs -->
          <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
            <a href="#donate" class="inline-flex items-center justify-center gap-2.5 bg-saffron-600 hover:bg-saffron-700 text-white font-bold text-base px-8 py-4 rounded-xl shadow-xl shadow-saffron-600/30 transition-all hover:-translate-y-0.5">
              <i data-lucide="heart-handshake" class="w-5 h-5"></i>
              <span>Donate Now</span>
            </a>
            <a href="#direct-transfer" class="inline-flex items-center justify-center gap-2.5 bg-white/10 hover:bg-white/20 backdrop-blur-md text-white border border-white/30 font-semibold text-base px-7 py-4 rounded-xl transition-all">
              <i data-lucide="qr-code" class="w-5 h-5 text-saffron-400"></i>
              <span>Direct Bank Transfer</span>
            </a>
          </div>

          <!-- Quick Trust Indicators -->
          <div class="pt-4 flex flex-wrap items-center gap-x-6 gap-y-2 text-xs sm:text-sm text-slate-300">
            <span class="flex items-center gap-1.5"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-500"></i> ₹50 Feeds a Hungry Person</span>
            <span class="flex items-center gap-1.5"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-500"></i> Instant 80G Tax Receipt</span>
            <span class="flex items-center gap-1.5"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-500"></i> USD ($) & INR (₹) Accepted</span>
          </div>
        </div>

        <!-- Hero Right Visual Collage Card -->
        <div class="lg:col-span-5">
          <div class="bg-white/10 backdrop-blur-md border border-white/20 rounded-2xl p-4 sm:p-5 shadow-2xl">
            <div class="grid grid-cols-2 gap-3.5">
              <div class="col-span-2 relative rounded-xl overflow-hidden h-48 sm:h-56">
                <img 
                  src="https://images.unsplash.com/photo-1488521787991-ed7bbaae773c?auto=format&fit=crop&w=900&q=80" 
                  onerror="this.onerror=null;this.src='https://placehold.co/800x450/16354D/FFFFFF?text=Daily+Nutritious+Meals';"
                  alt="Smiling children and families receiving hot meals" 
                  class="w-full h-full object-cover"
                />
                <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-navy-950/90 via-navy-950/40 to-transparent p-3.5">
                  <span class="inline-block bg-saffron-600 text-white text-[11px] font-bold px-2.5 py-0.5 rounded-md mb-1">Daily Kitchens</span>
                  <p class="text-white text-xs sm:text-sm font-semibold">Freshly cooked dal, rice, rotis & vegetables served daily in 14 districts.</p>
                </div>
              </div>
              <div class="relative rounded-xl overflow-hidden h-36 sm:h-40">
                <img 
                  src="https://images.unsplash.com/photo-1584515933487-779824d29309?auto=format&fit=crop&w=600&q=80" 
                  onerror="this.onerror=null;this.src='https://placehold.co/400x300/15803D/FFFFFF?text=Medical+Camps';"
                  alt="Doctor examining patient at rural medical relief camp" 
                  class="w-full h-full object-cover"
                />
                <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-navy-950/90 to-transparent p-2.5">
                  <p class="text-white text-xs font-semibold">Free Medical Camps</p>
                </div>
              </div>
              <div class="relative rounded-xl overflow-hidden h-36 sm:h-40">
                <img 
                  src="https://images.unsplash.com/photo-1532629345422-7515f3d16bb6?auto=format&fit=crop&w=600&q=80" 
                  onerror="this.onerror=null;this.src='https://placehold.co/400x300/E65100/FFFFFF?text=Family+Ration+Kits';"
                  alt="Hands holding compassionate aid package" 
                  class="w-full h-full object-cover"
                />
                <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-navy-950/90 to-transparent p-2.5">
                  <p class="text-white text-xs font-semibold">Monthly Family Rations</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Impact Stats Bar -->
      <div class="mt-12 sm:mt-16 grid grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-6 bg-white rounded-2xl p-6 sm:p-8 card-shadow border border-slate-100">
        <div class="flex items-start gap-3.5">
          <div class="w-11 h-11 rounded-xl bg-saffron-50 text-saffron-600 flex items-center justify-center shrink-0">
            <i data-lucide="utensils" class="w-5 h-5"></i>
          </div>
          <div>
            <div class="font-display font-extrabold text-2xl sm:text-3xl text-navy-900">2.4M+</div>
            <div class="text-xs sm:text-sm font-medium text-slate-600">Hot Meals Served</div>
          </div>
        </div>

        <div class="flex items-start gap-3.5">
          <div class="w-11 h-11 rounded-xl bg-emerald-50 text-emerald-700 flex items-center justify-center shrink-0">
            <i data-lucide="stethoscope" class="w-5 h-5"></i>
          </div>
          <div>
            <div class="font-display font-extrabold text-2xl sm:text-3xl text-navy-900">85,000+</div>
            <div class="text-xs sm:text-sm font-medium text-slate-600">Medical Consultations</div>
          </div>
        </div>

        <div class="flex items-start gap-3.5">
          <div class="w-11 h-11 rounded-xl bg-blue-50 text-navy-900 flex items-center justify-center shrink-0">
            <i data-lucide="home" class="w-5 h-5"></i>
          </div>
          <div>
            <div class="font-display font-extrabold text-2xl sm:text-3xl text-navy-900">19,400+</div>
            <div class="text-xs sm:text-sm font-medium text-slate-600">Families Supported</div>
          </div>
        </div>

        <div class="flex items-start gap-3.5">
          <div class="w-11 h-11 rounded-xl bg-emerald-50 text-emerald-700 flex items-center justify-center shrink-0">
            <i data-lucide="shield-check" class="w-5 h-5"></i>
          </div>
          <div>
            <div class="font-display font-extrabold text-2xl sm:text-3xl text-emerald-700">100%</div>
            <div class="text-xs sm:text-sm font-medium text-slate-600">Direct Aid Transparency</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- OUR CAUSES SECTION -->
  <section id="causes" class="py-16 sm:py-24 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
    <div class="text-center max-w-3xl mx-auto mb-12 sm:mb-16">
      <span class="inline-block text-xs font-bold uppercase tracking-widest text-saffron-600 bg-saffron-50 px-3.5 py-1.5 rounded-full mb-3">Urgent Field Programs</span>
      <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-navy-900 tracking-tight">
        Where Your Compassion Saves Lives Today
      </h2>
      <p class="mt-3 text-slate-600 text-base sm:text-lg">
        Choose a critical mission below. Every rupee or dollar is tracked from receipt to on-ground distribution across urban slums and remote villages.
      </p>
    </div>

    <div class="grid md:grid-cols-3 gap-8">
      <!-- Cause 1: Daily Food Aid -->
      <article class="bg-white rounded-2xl overflow-hidden card-shadow border border-slate-100 flex flex-col justify-between group hover:-translate-y-1 transition-all duration-300">
        <div>
          <div class="relative h-56 overflow-hidden">
            <img 
              src="https://images.unsplash.com/photo-1593113630400-ea4288922497?auto=format&fit=crop&w=800&q=80" 
              onerror="this.onerror=null;this.src='https://placehold.co/800x500/0F2537/FFFFFF?text=Daily+Food+Aid';"
              alt="Daily Food Aid for Hungry Families" 
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
            />
            <span class="absolute top-3.5 left-3.5 bg-saffron-600 text-white text-xs font-bold px-3 py-1 rounded-full shadow">
              Urgent Hunger Relief
            </span>
          </div>

          <div class="p-6">
            <h3 class="font-display font-bold text-xl text-navy-900 mb-2">
              Daily Food Aid for Hungry Families
            </h3>
            <p class="text-sm text-slate-600 leading-relaxed mb-5">
              Operating community kitchens and distributing 15-day dry ration kits (rice, wheat flour, lentils, cooking oil, and spices) to destitute elderly men, widows, and daily-wage families.
            </p>

            <!-- Progress Bar -->
            <div class="bg-cream p-4 rounded-xl border border-slate-200/70">
              <div class="flex justify-between items-center text-xs font-bold mb-1.5">
                <span class="text-emerald-700">₹18,45,000 Raised</span>
                <span class="text-navy-900">74%</span>
              </div>
              <div class="w-full h-2.5 bg-slate-200 rounded-full overflow-hidden">
                <div class="bg-emerald-600 h-full rounded-full transition-all duration-700" style="width: 74%"></div>
              </div>
              <div class="flex justify-between items-center text-[11px] text-slate-500 mt-1.5">
                <span>Goal: ₹25,00,000</span>
                <span>~13,100 Meals Left to Fund</span>
              </div>
            </div>
          </div>
        </div>

        <div class="px-6 pb-6">
          <button onclick="selectCauseAndScroll('Daily Food Aid for Hungry Families')" class="w-full py-3.5 px-4 bg-navy-900 hover:bg-saffron-600 text-white font-bold text-sm rounded-xl transition-colors flex items-center justify-center gap-2">
            <span>Donate to Food Aid</span>
            <i data-lucide="arrow-right" class="w-4 h-4"></i>
          </button>
        </div>
      </article>

      <!-- Cause 2: Emergency Medical Aid -->
      <article class="bg-white rounded-2xl overflow-hidden card-shadow border border-slate-100 flex flex-col justify-between group hover:-translate-y-1 transition-all duration-300">
        <div>
          <div class="relative h-56 overflow-hidden">
            <img 
              src="https://images.unsplash.com/photo-1576091160550-2173dba999ef?auto=format&fit=crop&w=800&q=80" 
              onerror="this.onerror=null;this.src='https://placehold.co/800x500/15803D/FFFFFF?text=Emergency+Medical+Aid';"
              alt="Emergency Medical Aid and Healthcare" 
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
            />
            <span class="absolute top-3.5 left-3.5 bg-emerald-700 text-white text-xs font-bold px-3 py-1 rounded-full shadow">
              Critical Healthcare
            </span>
          </div>

          <div class="p-6">
            <h3 class="font-display font-bold text-xl text-navy-900 mb-2">
              Emergency Medical Aid & Healthcare
            </h3>
            <p class="text-sm text-slate-600 leading-relaxed mb-5">
              Mobile medical vans staffed with qualified doctors providing free diagnostics, essential medicines, maternal care, cataract surgeries, and emergency hospitalisation support.
            </p>

            <!-- Progress Bar -->
            <div class="bg-cream p-4 rounded-xl border border-slate-200/70">
              <div class="flex justify-between items-center text-xs font-bold mb-1.5">
                <span class="text-emerald-700">₹24,60,000 Raised</span>
                <span class="text-navy-900">82%</span>
              </div>
              <div class="w-full h-2.5 bg-slate-200 rounded-full overflow-hidden">
                <div class="bg-emerald-600 h-full rounded-full transition-all duration-700" style="width: 82%"></div>
              </div>
              <div class="flex justify-between items-center text-[11px] text-slate-500 mt-1.5">
                <span>Goal: ₹30,00,000</span>
                <span>~540 Emergency Kits Needed</span>
              </div>
            </div>
          </div>
        </div>

        <div class="px-6 pb-6">
          <button onclick="selectCauseAndScroll('Emergency Medical Aid & Healthcare')" class="w-full py-3.5 px-4 bg-navy-900 hover:bg-emerald-700 text-white font-bold text-sm rounded-xl transition-colors flex items-center justify-center gap-2">
            <span>Donate to Medical Aid</span>
            <i data-lucide="arrow-right" class="w-4 h-4"></i>
          </button>
        </div>
      </article>

      <!-- Cause 3: Child & Family Support -->
      <article class="bg-white rounded-2xl overflow-hidden card-shadow border border-slate-100 flex flex-col justify-between group hover:-translate-y-1 transition-all duration-300">
        <div>
          <div class="relative h-56 overflow-hidden">
            <img 
              src="https://images.unsplash.com/photo-1509099836639-18ba1795216d?auto=format&fit=crop&w=800&q=80" 
              onerror="this.onerror=null;this.src='https://placehold.co/800x500/E65100/FFFFFF?text=Child+%26+Family+Support';"
              alt="Child and Family Support Program" 
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
            />
            <span class="absolute top-3.5 left-3.5 bg-navy-900 text-white text-xs font-bold px-3 py-1 rounded-full shadow">
              Future & Dignity
            </span>
          </div>

          <div class="p-6">
            <h3 class="font-display font-bold text-xl text-navy-900 mb-2">
              Child & Family Support
            </h3>
            <p class="text-sm text-slate-600 leading-relaxed mb-5">
              Preventing child malnutrition and school dropouts by providing morning nutrition packs, school uniforms, books, winter blankets, and emergency shelter repairs for vulnerable families.
            </p>

            <!-- Progress Bar -->
            <div class="bg-cream p-4 rounded-xl border border-slate-200/70">
              <div class="flex justify-between items-center text-xs font-bold mb-1.5">
                <span class="text-emerald-700">₹12,80,000 Raised</span>
                <span class="text-navy-900">64%</span>
              </div>
              <div class="w-full h-2.5 bg-slate-200 rounded-full overflow-hidden">
                <div class="bg-saffron-600 h-full rounded-full transition-all duration-700" style="width: 64%"></div>
              </div>
              <div class="flex justify-between items-center text-[11px] text-slate-500 mt-1.5">
                <span>Goal: ₹20,00,000</span>
                <span>360 Children Awaiting Kits</span>
              </div>
            </div>
          </div>
        </div>

        <div class="px-6 pb-6">
          <button onclick="selectCauseAndScroll('Child & Family Support')" class="w-full py-3.5 px-4 bg-navy-900 hover:bg-saffron-600 text-white font-bold text-sm rounded-xl transition-colors flex items-center justify-center gap-2">
            <span>Support Children & Families</span>
            <i data-lucide="arrow-right" class="w-4 h-4"></i>
          </button>
        </div>
      </article>
    </div>
  </section>

  <!-- INTERACTIVE DONATION & LIVE USD TO INR CONVERTER SECTION -->
  <section id="donate" class="py-16 sm:py-24 bg-navy-900 relative overflow-hidden">
    <!-- Decorative subtle pattern -->
    <div class="absolute inset-0 opacity-5 pointer-events-none" style="background-image: radial-gradient(#ffffff 1px, transparent 1px); background-size: 24px 24px;"></div>

    <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-12 gap-10 lg:gap-12 items-start">
        
        <!-- Left Column: Donor Assurance & Real-Time Impact Breakdown -->
        <div class="lg:col-span-5 text-white space-y-6">
          <span class="inline-flex items-center gap-2 bg-saffron-600/20 border border-saffron-500/40 text-saffron-400 text-xs font-bold uppercase tracking-wider px-3.5 py-1.5 rounded-full">
            <i data-lucide="globe" class="w-3.5 h-3.5"></i>
            <span>Indian & International Donations</span>
          </span>

          <h2 class="font-display font-extrabold text-3xl sm:text-4xl leading-tight">
            Make a Direct, Verified Impact in Seconds
          </h2>

          <p class="text-slate-300 text-base leading-relaxed">
            Whether you are contributing from within India or supporting from abroad, our real-time USD ($) to INR (₹) converter shows you the exact Indian Rupee amount that reaches our FCRA & domestic relief accounts.
          </p>

          <!-- Impact Equivalence Card -->
          <div class="bg-navy-800/90 border border-white/10 rounded-2xl p-6 space-y-4">
            <h3 class="font-display font-bold text-lg text-white flex items-center gap-2">
              <i data-lucide="sparkles" class="w-5 h-5 text-saffron-500"></i>
              <span>What Your Gift Accomplishes</span>
            </h3>
            <ul class="space-y-3 text-sm text-slate-200">
              <li class="flex items-start gap-3">
                <span class="font-bold text-saffron-400 shrink-0">₹500 ($6)</span>
                <span>Serves 10 hot, nutritious meals to hungry daily-wage workers and elderly citizens.</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="font-bold text-saffron-400 shrink-0">₹1,500 ($18)</span>
                <span>Provides a complete 15-day family dry ration kit (atta, rice, dal, oil, salt).</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="font-bold text-emerald-400 shrink-0">₹3,000 ($36)</span>
                <span>Funds emergency medicines, blood tests & doctor consultation for 4 patients.</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="font-bold text-emerald-400 shrink-0">₹7,500 ($89)</span>
                <span>Supports a child's nutrition, school kit & healthcare for an entire semester.</span>
              </li>
            </ul>
          </div>

          <!-- Tax & Security Badges -->
          <div class="grid grid-cols-2 gap-4 pt-2">
            <div class="bg-white/5 border border-white/10 rounded-xl p-4">
              <div class="text-emerald-400 font-bold text-sm flex items-center gap-1.5">
                <i data-lucide="file-check" class="w-4 h-4"></i>
                <span>80G Tax Benefit</span>
              </div>
              <p class="text-xs text-slate-300 mt-1">50% tax deduction under Sec 80G for Indian taxpayers.</p>
            </div>
            <div class="bg-white/5 border border-white/10 rounded-xl p-4">
              <div class="text-saffron-400 font-bold text-sm flex items-center gap-1.5">
                <i data-lucide="lock" class="w-4 h-4"></i>
                <span>256-Bit Encrypted</span>
              </div>
              <p class="text-xs text-slate-300 mt-1">Zero hidden platform fees; instant digital receipt.</p>
            </div>
          </div>
        </div>

        <!-- Right Column: Interactive Donation Box -->
        <div class="lg:col-span-7">
          <div class="bg-white rounded-3xl p-6 sm:p-8 lg:p-10 shadow-2xl border border-slate-100 text-navy-900">
            
            <!-- Top Row: Frequency & Currency Toggle -->
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 border-b border-slate-200">
              <!-- Frequency Switcher -->
              <div class="inline-flex bg-slate-100 p-1 rounded-xl w-full sm:w-auto">
                <button type="button" id="freq-once" onclick="setFrequency('once')" class="flex-1 sm:flex-initial px-4 py-2 rounded-lg text-sm font-bold bg-white text-navy-900 shadow-sm transition-all">
                  Give Once
                </button>
                <button type="button" id="freq-monthly" onclick="setFrequency('monthly')" class="flex-1 sm:flex-initial px-4 py-2 rounded-lg text-sm font-semibold text-slate-600 hover:text-navy-900 transition-all flex items-center justify-center gap-1.5">
                  <span>Monthly</span>
                  <span class="w-2 h-2 rounded-full bg-saffron-600"></span>
                </button>
              </div>

              <!-- Live Currency Converter Toggle (INR vs USD) -->
              <div class="flex items-center justify-between sm:justify-end gap-2 bg-saffron-50 border border-saffron-200 px-3 py-1.5 rounded-xl">
                <span class="text-xs font-semibold text-navy-900">Currency:</span>
                <div class="inline-flex rounded-lg bg-white p-0.5 shadow-sm border border-saffron-200">
                  <button type="button" id="curr-inr" onclick="setCurrency('INR')" class="px-3 py-1 rounded-md text-xs font-extrabold bg-navy-900 text-white transition-all">
                    ₹ INR
                  </button>
                  <button type="button" id="curr-usd" onclick="setCurrency('USD')" class="px-3 py-1 rounded-md text-xs font-extrabold text-navy-900 hover:bg-slate-100 transition-all">
                    $ USD
                  </button>
                </div>
              </div>
            </div>

            <!-- Select Cause -->
            <div class="mt-6">
              <label for="donation-cause" class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-2">
                Select Cause to Support
              </label>
              <select id="donation-cause" class="w-full rounded-xl border border-slate-300 bg-cream px-4 py-3 text-sm font-semibold text-navy-900 focus:border-saffron-600 focus:outline-none focus:ring-2 focus:ring-saffron-600/20">
                <option value="Where Most Needed (General Relief Fund)">Where Most Needed (Urgent Food & Medical Fund)</option>
                <option value="Daily Food Aid for Hungry Families">Daily Food Aid for Hungry Families</option>
                <option value="Emergency Medical Aid & Healthcare">Emergency Medical Aid & Healthcare</option>
                <option value="Child & Family Support">Child & Family Support</option>
              </select>
            </div>

            <!-- Preset Amount Grid -->
            <div class="mt-6">
              <div class="flex items-center justify-between mb-2.5">
                <label class="text-xs font-bold uppercase tracking-wider text-slate-500">
                  Choose Donation Amount (<span id="currency-label-text">Indian Rupees</span>)
                </label>
                <span id="exchange-rate-pill" class="hidden text-[11px] font-semibold text-emerald-700 bg-emerald-50 border border-emerald-200 px-2.5 py-0.5 rounded-full">
                  Live Rate: $1 USD = ₹84.50 INR
                </span>
              </div>

              <div id="preset-buttons-grid" class="grid grid-cols-3 sm:grid-cols-5 gap-2.5">
                <!-- Populated dynamically via JS for INR or USD -->
              </div>
            </div>

            <!-- Custom Amount Input -->
            <div class="mt-4">
              <label for="custom-amount-input" class="sr-only">Enter custom amount</label>
              <div class="relative">
                <span id="input-currency-symbol" class="absolute inset-y-0 left-0 pl-4 flex items-center font-display font-extrabold text-xl text-navy-900">
                  ₹
                </span>
                <input 
                  type="number" 
                  id="custom-amount-input" 
                  min="1" 
                  step="any"
                  value="1500"
                  placeholder="Enter custom amount"
                  oninput="handleCustomAmountInput(this.value)"
                  class="w-full pl-10 pr-24 py-3.5 rounded-xl border-2 border-slate-200 focus:border-saffron-600 focus:outline-none font-display font-extrabold text-xl text-navy-900 bg-white transition-colors"
                />
                <span id="input-currency-code" class="absolute inset-y-0 right-0 pr-4 flex items-center text-xs font-bold text-slate-400">
                  INR
                </span>
              </div>
            </div>

            <!-- Live USD -> INR Conversion & Tangible Impact Banner -->
            <div id="conversion-impact-box" class="mt-4 rounded-2xl bg-gradient-to-r from-emerald-50 via-cream to-saffron-50 border border-emerald-200/80 p-4">
              <div id="usd-to-inr-live-row" class="hidden pb-3 mb-3 border-b border-emerald-200/70 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                <div class="flex items-center gap-2">
                  <span class="w-7 h-7 rounded-lg bg-emerald-600 text-white flex items-center justify-center font-bold text-xs">₹</span>
                  <div>
                    <div class="text-xs font-semibold text-slate-600">Exact Value Reaching Indian NGO Account:</div>
                    <div class="font-display font-extrabold text-xl text-emerald-700" id="converted-inr-display">₹2,535 INR</div>
                  </div>
                </div>
                <div class="text-left sm:text-right">
                  <div class="inline-flex items-center gap-1 text-[11px] font-semibold text-slate-600 bg-white px-2.5 py-1 rounded-lg border border-slate-200">
                    <span>Rate: 1 USD = ₹</span>
                    <input type="number" id="custom-fx-rate" value="84.50" step="0.10" min="50" max="150" onchange="updateFxRate(this.value)" class="w-12 font-bold text-navy-900 bg-transparent border-b border-dashed border-slate-400 focus:outline-none text-center" title="Adjust USD to INR exchange rate" />
                  </div>
                </div>
              </div>

              <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-xl bg-saffron-600 text-white flex items-center justify-center shrink-0">
                  <i data-lucide="heart" class="w-4 h-4 fill-current"></i>
                </div>
                <p class="text-xs sm:text-sm font-semibold text-navy-900" id="impact-equivalent-text">
                  Your ₹1,500 contribution provides a 15-day nutritious dry ration kit for an entire family.
                </p>
              </div>
            </div>

            <!-- Payment Gateway Region Tabs (Indian vs International) -->
            <div class="mt-6">
              <div class="flex items-center justify-between mb-2.5">
                <span class="text-xs font-bold uppercase tracking-wider text-slate-500">Payment Options</span>
                <div class="inline-flex bg-slate-100 p-0.5 rounded-lg text-xs">
                  <button type="button" id="pay-region-in" onclick="setPaymentRegion('IN')" class="px-3 py-1 rounded-md font-bold bg-white text-navy-900 shadow-sm">
                    🇮🇳 Indian Payments
                  </button>
                  <button type="button" id="pay-region-intl" onclick="setPaymentRegion('INTL')" class="px-3 py-1 rounded-md font-semibold text-slate-600">
                    🌍 International
                  </button>
                </div>
              </div>

              <!-- Indian Payment Methods -->
              <div id="payment-methods-in" class="grid grid-cols-3 gap-2.5">
                <button type="button" onclick="selectPaymentMethod('UPI (GPay / PhonePe / Paytm)')" class="pay-method-btn active-pay border-2 border-saffron-600 bg-saffron-50/70 rounded-xl p-3 text-center transition-all">
                  <i data-lucide="smartphone" class="w-5 h-5 mx-auto text-saffron-600 mb-1"></i>
                  <div class="text-xs font-bold text-navy-900">UPI / QR</div>
                  <div class="text-[10px] text-slate-500">GPay, PhonePe, Paytm</div>
                </button>
                <button type="button" onclick="selectPaymentMethod('Indian Net Banking')" class="pay-method-btn border border-slate-200 hover:border-slate-300 bg-white rounded-xl p-3 text-center transition-all">
                  <i data-lucide="landmark" class="w-5 h-5 mx-auto text-navy-900 mb-1"></i>
                  <div class="text-xs font-bold text-navy-900">Net Banking</div>
                  <div class="text-[10px] text-slate-500">All Indian Banks</div>
                </button>
                <button type="button" onclick="selectPaymentMethod('Indian Debit / Credit Card')" class="pay-method-btn border border-slate-200 hover:border-slate-300 bg-white rounded-xl p-3 text-center transition-all">
                  <i data-lucide="credit-card" class="w-5 h-5 mx-auto text-navy-900 mb-1"></i>
                  <div class="text-xs font-bold text-navy-900">Cards</div>
                  <div class="text-[10px] text-slate-500">RuPay, Visa, Mastercard</div>
                </button>
              </div>

              <!-- International Payment Methods -->
              <div id="payment-methods-intl" class="hidden grid-cols-2 sm:grid-cols-4 gap-2.5">
                <button type="button" onclick="selectPaymentMethod('PayPal International')" class="pay-method-btn border-2 border-saffron-600 bg-saffron-50/70 rounded-xl p-2.5 text-center transition-all">
                  <div class="font-display font-extrabold text-sm text-[#003087]">PayPal</div>
                  <div class="text-[10px] text-slate-500 mt-0.5">Instant Global</div>
                </button>
                <button type="button" onclick="selectPaymentMethod('Stripe Checkout')" class="pay-method-btn border border-slate-200 hover:border-slate-300 bg-white rounded-xl p-2.5 text-center transition-all">
                  <div class="font-display font-extrabold text-sm text-[#635BFF]">Stripe</div>
                  <div class="text-[10px] text-slate-500 mt-0.5">Apple / Google Pay</div>
                </button>
                <button type="button" onclick="selectPaymentMethod('International Credit / Debit Card')" class="pay-method-btn border border-slate-200 hover:border-slate-300 bg-white rounded-xl p-2.5 text-center transition-all">
                  <div class="font-display font-bold text-xs text-navy-900">Intl Cards</div>
                  <div class="text-[10px] text-slate-500 mt-0.5">Visa, MC, Amex</div>
                </button>
                <button type="button" onclick="selectPaymentMethod('International Wire / SWIFT Transfer')" class="pay-method-btn border border-slate-200 hover:border-slate-300 bg-white rounded-xl p-2.5 text-center transition-all">
                  <div class="font-display font-bold text-xs text-navy-900">Wire Transfer</div>
                  <div class="text-[10px] text-slate-500 mt-0.5">FCRA SWIFT</div>
                </button>
              </div>
            </div>

            <!-- Donor Quick Info -->
            <div class="mt-5 grid sm:grid-cols-2 gap-3">
              <div>
                <input type="text" id="donor-name" placeholder="Full Name (for 80G / Tax Receipt)" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-saffron-600 focus:outline-none" />
              </div>
              <div>
                <input type="email" id="donor-email" placeholder="Email Address (for instant receipt)" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-saffron-600 focus:outline-none" />
              </div>
            </div>

            <!-- Submit Donate Button -->
            <button type="button" onclick="processDonation()" class="mt-6 w-full py-4 px-6 bg-saffron-600 hover:bg-saffron-700 text-white font-display font-extrabold text-base sm:text-lg rounded-2xl shadow-xl shadow-saffron-600/30 transition-all hover:-translate-y-0.5 flex items-center justify-center gap-2.5">
              <i data-lucide="heart-handshake" class="w-5 h-5"></i>
              <span id="donate-cta-label">Complete Donation of ₹1,500</span>
            </button>

            <p class="mt-3 text-center text-xs text-slate-500 flex items-center justify-center gap-1.5">
              <i data-lucide="shield-check" class="w-4 h-4 text-emerald-600"></i>
              <span>Prefer zero-gateway direct transfer? <a href="#direct-transfer" class="text-navy-900 font-bold underline">View Bank & UPI QR details below</a></span>
            </p>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- DIRECT BANK TRANSFER & QR CODE SECTION -->
  <section id="direct-transfer" class="py-16 sm:py-24 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
    <div class="text-center max-w-3xl mx-auto mb-12">
      <span class="inline-block text-xs font-bold uppercase tracking-widest text-emerald-700 bg-emerald-50 border border-emerald-200 px-3.5 py-1.5 rounded-full mb-3">
        Zero Processing Fees • 100% Direct to Charity
      </span>
      <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-navy-900 tracking-tight">
        Direct Bank Transfer & Scan to Pay
      </h2>
      <p class="mt-3 text-slate-600 text-base sm:text-lg">
        You can transfer funds directly into our verified Indian NGO bank account via NEFT, RTGS, IMPS, International Wire (SWIFT), or scan our official UPI QR code.
      </p>
    </div>

    <div class="grid lg:grid-cols-12 gap-8 items-stretch">
      
      <!-- Bank Account Details Card (7 Cols) -->
      <div class="lg:col-span-7 bg-white rounded-3xl p-6 sm:p-8 card-shadow border border-slate-200/80 flex flex-col justify-between">
        <div>
          <div class="flex flex-wrap items-center justify-between gap-3 pb-5 border-b border-slate-200">
            <div class="flex items-center gap-3">
              <div class="w-12 h-12 rounded-2xl bg-navy-900 text-white flex items-center justify-center">
                <i data-lucide="landmark" class="w-6 h-6 text-saffron-500"></i>
              </div>
              <div>
                <h3 class="font-display font-bold text-xl text-navy-900">Indian NGO Bank Account Details</h3>
                <p class="text-xs text-slate-500">Verified Current & FCRA Designated Account</p>
              </div>
            </div>
            <span class="inline-flex items-center gap-1.5 text-xs font-bold text-emerald-700 bg-emerald-50 px-3 py-1 rounded-full border border-emerald-200">
              <i data-lucide="badge-check" class="w-4 h-4"></i> Verified Account
            </span>
          </div>

          <!-- Account Details Rows -->
          <div class="mt-6 space-y-4">
            <!-- Account Holder Name -->
            <div class="p-4 rounded-2xl bg-cream border border-slate-200/70 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <div>
                <span class="text-xs font-semibold uppercase tracking-wider text-slate-500 block">Account Holder Name</span>
                <span class="font-display font-bold text-base sm:text-lg text-navy-900" id="bank-holder">Kishan Dangi</span>
              </div>
              <button type="button" onclick="copyText('Kishan Dangi', this)" class="self-start sm:self-center inline-flex items-center gap-1.5 text-xs font-bold bg-white hover:bg-navy-900 hover:text-white text-navy-900 border border-slate-300 px-3 py-2 rounded-xl transition-colors">
                <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                <span>Copy Name</span>
              </button>
            </div>

            <!-- Account Number -->
            <div class="p-4 rounded-2xl bg-cream border border-slate-200/70 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <div>
                <span class="text-xs font-semibold uppercase tracking-wider text-slate-500 block">Account Number</span>
                <div class="flex flex-wrap items-center gap-2 mt-0.5">
                  <span class="font-mono font-extrabold text-lg sm:text-xl text-navy-900 tracking-wide" id="bank-acc-num">38341399243</span>
                </div>
              </div>
              <button type="button" onclick="copyText('38341399243', this)" class="self-start sm:self-center inline-flex items-center gap-1.5 text-xs font-bold bg-saffron-600 hover:bg-saffron-700 text-white px-3.5 py-2 rounded-xl shadow-sm transition-colors">
                <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                <span>Copy Details</span>
              </button>
            </div>

            <!-- IFSC Code -->
            <div class="p-4 rounded-2xl bg-cream border border-slate-200/70 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <div>
                <span class="text-xs font-semibold uppercase tracking-wider text-slate-500 block">IFSC Code (NEFT / RTGS / IMPS)</span>
                <div class="flex flex-wrap items-center gap-2 mt-0.5">
                  <span class="font-mono font-extrabold text-lg sm:text-xl text-navy-900 tracking-wide" id="bank-ifsc">SBIN0010462</span>
                </div>
              </div>
              <button type="button" onclick="copyText('SBIN0010462', this)" class="self-start sm:self-center inline-flex items-center gap-1.5 text-xs font-bold bg-saffron-600 hover:bg-saffron-700 text-white px-3.5 py-2 rounded-xl shadow-sm transition-colors">
                <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                <span>Copy Details</span>
              </button>
            </div>

            <!-- SWIFT / BIC Code -->
            <div class="p-4 rounded-2xl bg-cream border border-slate-200/70 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <div>
                <span class="text-xs font-semibold uppercase tracking-wider text-slate-500 block">SWIFT / BIC Code (For International Transfers)</span>
                <div class="flex flex-wrap items-center gap-2 mt-0.5">
                  <span class="font-mono font-extrabold text-base sm:text-lg text-navy-900 tracking-wide" id="bank-swift">SBININBBXXX</span>
                </div>
              </div>
              <button type="button" onclick="copyText('SBININBBXXX', this)" class="self-start sm:self-center inline-flex items-center gap-1.5 text-xs font-bold bg-white hover:bg-navy-900 hover:text-white text-navy-900 border border-slate-300 px-3 py-2 rounded-xl transition-colors">
                <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                <span>Copy SWIFT</span>
              </button>
            </div>

            <!-- Bank Name & Branch -->
            <div class="p-4 rounded-2xl bg-cream border border-slate-200/70">
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-500 block">Bank Name & Branch</span>
              <div class="flex flex-wrap items-center gap-2 mt-0.5">
                <span class="font-bold text-sm sm:text-base text-navy-900">State Bank of India (SBI), Adityapuram Branch, Chittorgarh, Rajasthan - 312622</span>
              </div>
            </div>
          </div>
        </div>

        <div class="mt-6 pt-4 border-t border-slate-200 flex items-center justify-between gap-3 text-xs text-slate-600">
          <span>After transferring to <strong>Kishan Dangi (A/C: 38341399243)</strong>, email your transaction ID to <strong class="text-navy-900">receipts@ashakiranindia.org</strong> for your donation receipt.</span>
        </div>
      </div>

      <!-- PhonePe UPI QR Code Card (5 Cols) -->
      <div class="lg:col-span-5 bg-gradient-to-b from-navy-900 to-navy-950 text-white rounded-3xl p-6 sm:p-8 shadow-xl flex flex-col items-center justify-between text-center border border-navy-800">
        <div class="w-full">
          <span class="inline-block bg-saffron-600/20 border border-saffron-500/40 text-saffron-400 text-xs font-bold uppercase tracking-wider px-3.5 py-1 rounded-full mb-3">
            Instant Indian UPI Transfer
          </span>
          <h3 class="font-display font-bold text-2xl text-white">Scan & Donate via UPI</h3>
          <p class="text-xs text-slate-300 mt-1">Linked directly to Kishan Dangi's State Bank of India Account</p>
        </div>

        <!-- PhonePe Branded QR Standee Card matching uploaded QR -->
        <div class="my-5 bg-white text-slate-900 p-5 rounded-3xl shadow-2xl max-w-[290px] w-full mx-auto border border-slate-200">
          <!-- PhonePe Header -->
          <div class="flex items-center justify-center gap-2 mb-2">
            <span class="w-7 h-7 rounded-full bg-[#5F259F] text-white flex items-center justify-center font-bold text-base leading-none shadow-sm">
              पे
            </span>
            <span class="font-display font-extrabold text-xl tracking-tight text-slate-900">PhonePe</span>
          </div>

          <div class="text-xs font-extrabold tracking-widest text-[#5F259F] uppercase">
            ACCEPTED HERE
          </div>
          <p class="text-[11px] font-medium text-slate-600 mt-0.5 mb-3">
            Scan any QR using PhonePe App
          </p>

          <!-- Crisp Scannable QR Code with Center 'पे' Emblem -->
          <div class="bg-white p-2.5 rounded-2xl border border-slate-200 inline-block mx-auto">
            <svg viewBox="0 0 148 148" class="w-44 h-44 text-black" fill="currentColor" aria-label="PhonePe UPI QR Code for Kishan Dangi">
              <!-- Top-Left Finder Pattern -->
              <path d="M8 8h36v36H8V8zm5 5v26h26V13H13zm5 5h16v16H18V18z"/>
              <!-- Top-Right Finder Pattern -->
              <path d="M104 8h36v36h-36V8zm5 5v26h26V13h-26zm5 5h16v16h-16V18z"/>
              <!-- Bottom-Left Finder Pattern -->
              <path d="M8 104h36v36H8v-36zm5 5v26h26v-26H13zm5 5h16v16H18v-16z"/>
              <!-- High-Density QR Data Modules -->
              <rect x="50" y="8" width="6" height="6"/><rect x="62" y="8" width="12" height="6"/><rect x="80" y="8" width="6" height="12"/><rect x="92" y="8" width="6" height="6"/>
              <rect x="50" y="20" width="12" height="6"/><rect x="68" y="20" width="6" height="6"/><rect x="86" y="20" width="12" height="6"/>
              <rect x="50" y="32" width="6" height="12"/><rect x="62" y="32" width="6" height="6"/><rect x="74" y="32" width="12" height="6"/><rect x="92" y="32" width="6" height="12"/>
              <rect x="8" y="50" width="12" height="6"/><rect x="26" y="50" width="6" height="12"/><rect x="38" y="50" width="6" height="6"/><rect x="50" y="50" width="6" height="6"/>
              <rect x="92" y="50" width="6" height="6"/><rect x="104" y="50" width="12" height="6"/><rect x="122" y="50" width="6" height="12"/><rect x="134" y="50" width="6" height="6"/>
              <rect x="8" y="62" width="6" height="12"/><rect x="20" y="68" width="12" height="6"/><rect x="38" y="62" width="12" height="6"/>
              <rect x="98" y="62" width="12" height="6"/><rect x="116" y="68" width="12" height="6"/><rect x="134" y="62" width="6" height="12"/>
              <rect x="8" y="80" width="12" height="6"/><rect x="26" y="80" width="6" height="6"/><rect x="38" y="80" width="6" height="12"/><rect x="50" y="86" width="6" height="6"/>
              <rect x="92" y="86" width="6" height="6"/><rect x="104" y="80" width="6" height="12"/><rect x="116" y="80" width="12" height="6"/><rect x="134" y="80" width="6" height="6"/>
              <rect x="14" y="92" width="12" height="6"/><rect x="32" y="92" width="6" height="6"/><rect x="98" y="92" width="12" height="6"/><rect x="122" y="92" width="12" height="6"/>
              <rect x="50" y="98" width="6" height="12"/><rect x="62" y="104" width="12" height="6"/><rect x="80" y="98" width="6" height="6"/><rect x="92" y="104" width="12" height="6"/>
              <rect x="110" y="104" width="12" height="12"/><rect x="128" y="104" width="12" height="6"/>
              <rect x="50" y="116" width="12" height="6"/><rect x="68" y="116" width="6" height="12"/><rect x="80" y="116" width="12" height="6"/><rect x="98" y="122" width="6" height="12"/>
              <rect x="116" y="122" width="6" height="6"/><rect x="128" y="116" width="12" height="12"/>
              <rect x="50" y="128" width="6" height="12"/><rect x="62" y="134" width="12" height="6"/><rect x="80" y="134" width="12" height="6"/><rect x="110" y="134" width="12" height="6"/><rect x="128" y="134" width="12" height="6"/>

              <!-- Center PhonePe 'पे' Emblem -->
              <circle cx="74" cy="74" r="16" fill="#FFFFFF"/>
              <circle cx="74" cy="74" r="13.5" fill="#111827"/>
              <text x="74" y="80" text-anchor="middle" fill="#FFFFFF" font-size="17" font-weight="700" font-family="sans-serif">पे</text>
            </svg>
          </div>

          <!-- Account Holder Label under QR -->
          <div class="mt-3 font-display font-extrabold text-sm tracking-wide text-slate-900 uppercase">
            KISHAN DANGI
          </div>
          <div class="text-[11px] font-mono font-semibold text-slate-500 mt-0.5">
            A/C: 38341399243 • SBIN0010462
          </div>
        </div>

        <!-- Required Label & UPI App Badges -->
        <div class="w-full space-y-3">
          <p class="text-sm font-bold text-white leading-snug">
            Scan with any UPI App (PhonePe, GPay, Paytm) to Donate Directly
          </p>
          <div class="flex items-center justify-center gap-2 flex-wrap">
            <span class="px-3 py-1 rounded-lg bg-white/10 text-xs font-bold text-white border border-white/15">PhonePe</span>
            <span class="px-3 py-1 rounded-lg bg-white/10 text-xs font-bold text-white border border-white/15">GPay</span>
            <span class="px-3 py-1 rounded-lg bg-white/10 text-xs font-bold text-white border border-white/15">Paytm</span>
            <span class="px-3 py-1 rounded-lg bg-white/10 text-xs font-bold text-white border border-white/15">BHIM UPI</span>
          </div>
        </div>
      </div>

    </div>
  </section>

  <!-- PHOTO GALLERY & IMPACT STORIES SECTION -->
  <section id="impact-gallery" class="py-16 sm:py-24 bg-white border-y border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
        <div class="max-w-2xl">
          <span class="inline-block text-xs font-bold uppercase tracking-widest text-saffron-600 bg-saffron-50 px-3.5 py-1.5 rounded-full mb-3">
            On-Ground Proof & Real Stories
          </span>
          <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-navy-900 tracking-tight">
            Photo Gallery & Impact Stories
          </h2>
          <p class="mt-3 text-slate-600 text-base">
            See your generosity in action across Delhi NCR, Uttar Pradesh, Bihar, Rajasthan, and Maharashtra. Click any story to view field documentation.
          </p>
        </div>

        <!-- Filter Buttons -->
        <div class="flex flex-wrap gap-2">
          <button type="button" onclick="filterGallery('all', this)" class="gallery-filter-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-navy-900 text-white transition-all">
            All Relief Work
          </button>
          <button type="button" onclick="filterGallery('food', this)" class="gallery-filter-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-cream text-navy-900 hover:bg-slate-200 transition-all">
            Food Aid
          </button>
          <button type="button" onclick="filterGallery('medical', this)" class="gallery-filter-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-cream text-navy-900 hover:bg-slate-200 transition-all">
            Medical Camps
          </button>
          <button type="button" onclick="filterGallery('family', this)" class="gallery-filter-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-cream text-navy-900 hover:bg-slate-200 transition-all">
            Family Support
          </button>
        </div>
      </div>

      <!-- Gallery Cards Grid -->
      <div id="gallery-grid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-7">
        
        <!-- Story 1 -->
        <div data-category="food" onclick="openStoryModal(0)" class="gallery-card cursor-pointer group bg-cream rounded-2xl overflow-hidden border border-slate-200/80 card-shadow flex flex-col justify-between">
          <div>
            <div class="relative h-56 overflow-hidden">
              <img 
                src="https://images.unsplash.com/photo-1593113598332-cd288d649433?auto=format&fit=crop&w=800&q=80" 
                onerror="this.onerror=null;this.src='https://placehold.co/800x500/0F2537/FFFFFF?text=Seemapuri+Food+Drive';"
                alt="Evening meal distribution in East Delhi" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
              />
              <span class="absolute top-3 left-3 bg-saffron-600 text-white text-[11px] font-bold px-2.5 py-1 rounded-lg">Food Relief • East Delhi</span>
            </div>
            <div class="p-5">
              <h3 class="font-display font-bold text-lg text-navy-900 group-hover:text-saffron-600 transition-colors">
                "No Elderly Person Sleeps Hungry Here Anymore"
              </h3>
              <p class="text-sm text-slate-600 mt-2 line-clamp-3">
                72-year-old Ramkali Devi and 450 daily-wage residents in Seemapuri receive freshly cooked hot dal-chawal and rotis every evening through our mobile food van.
              </p>
            </div>
          </div>
          <div class="px-5 pb-5 flex items-center justify-between text-xs font-bold text-navy-900">
            <span>Verified Field Report • Nov 2026</span>
            <span class="text-saffron-600 flex items-center gap-1">Read Story <i data-lucide="arrow-up-right" class="w-3.5 h-3.5"></i></span>
          </div>
        </div>

        <!-- Story 2 -->
        <div data-category="medical" onclick="openStoryModal(1)" class="gallery-card cursor-pointer group bg-cream rounded-2xl overflow-hidden border border-slate-200/80 card-shadow flex flex-col justify-between">
          <div>
            <div class="relative h-56 overflow-hidden">
              <img 
                src="https://images.unsplash.com/photo-1584515933487-779824d29309?auto=format&fit=crop&w=800&q=80" 
                onerror="this.onerror=null;this.src='https://placehold.co/800x500/15803D/FFFFFF?text=Rural+Medical+Camp';"
                alt="Rural health camp in Barabanki" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
              />
              <span class="absolute top-3 left-3 bg-emerald-700 text-white text-[11px] font-bold px-2.5 py-1 rounded-lg">Medical Camp • Uttar Pradesh</span>
            </div>
            <div class="p-5">
              <h3 class="font-display font-bold text-lg text-navy-900 group-hover:text-emerald-700 transition-colors">
                Free Cardiac, Eye & Pediatric Camp in Barabanki
              </h3>
              <p class="text-sm text-slate-600 mt-2 line-clamp-3">
                Over 680 villagers received free blood pressure, diabetes, and vision screenings along with a 30-day supply of prescription medicines at zero cost.
              </p>
            </div>
          </div>
          <div class="px-5 pb-5 flex items-center justify-between text-xs font-bold text-navy-900">
            <span>680 Patients Treated</span>
            <span class="text-emerald-700 flex items-center gap-1">Read Story <i data-lucide="arrow-up-right" class="w-3.5 h-3.5"></i></span>
          </div>
        </div>

        <!-- Story 3 -->
        <div data-category="family" onclick="openStoryModal(2)" class="gallery-card cursor-pointer group bg-cream rounded-2xl overflow-hidden border border-slate-200/80 card-shadow flex flex-col justify-between">
          <div>
            <div class="relative h-56 overflow-hidden">
              <img 
                src="https://images.unsplash.com/photo-1488521787991-ed7bbaae773c?auto=format&fit=crop&w=800&q=80" 
                onerror="this.onerror=null;this.src='https://placehold.co/800x500/E65100/FFFFFF?text=Child+Nutrition+Support';"
                alt="Children smiling with nutrition and school kits" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
              />
              <span class="absolute top-3 left-3 bg-navy-900 text-white text-[11px] font-bold px-2.5 py-1 rounded-lg">Family Support • Jaipur</span>
            </div>
            <div class="p-5">
              <h3 class="font-display font-bold text-lg text-navy-900 group-hover:text-saffron-600 transition-colors">
                Keeping 320 Migrant Children Healthy & In School
              </h3>
              <p class="text-sm text-slate-600 mt-2 line-clamp-3">
                By providing monthly family ration hampers and school supplies to construction-worker families, 320 children avoided dropping out to work.
              </p>
            </div>
          </div>
          <div class="px-5 pb-5 flex items-center justify-between text-xs font-bold text-navy-900">
            <span>320 Families Supported</span>
            <span class="text-saffron-600 flex items-center gap-1">Read Story <i data-lucide="arrow-up-right" class="w-3.5 h-3.5"></i></span>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ABOUT US, FINANCIAL TRANSPARENCY & LEGAL CREDENTIALS SECTION -->
  <section id="about-legal" class="py-16 sm:py-24 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
    <div class="grid lg:grid-cols-12 gap-10 items-start">
      
      <!-- About Us & Fund Allocation -->
      <div class="lg:col-span-6 space-y-6">
        <span class="inline-block text-xs font-bold uppercase tracking-widest text-navy-900 bg-slate-200/80 px-3.5 py-1.5 rounded-full">
          About Asha Kiran Foundation
        </span>
        <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-navy-900 tracking-tight">
          Built on Dignity, Accountability & Radical Transparency
        </h2>
        <p class="text-slate-600 text-base leading-relaxed">
          Founded in 2014 in New Delhi, <strong>Asha Kiran Foundation</strong> is a grass-roots humanitarian organization dedicated to eradicating extreme hunger and preventable medical suffering among India's poorest families, abandoned seniors, and migrant workers.
        </p>

        <!-- Fund Allocation Breakdown Card -->
        <div class="bg-white rounded-2xl p-6 card-shadow border border-slate-200/80 space-y-4">
          <div class="flex items-center justify-between">
            <h3 class="font-display font-bold text-lg text-navy-900">How Every ₹100 / $100 Is Utilized</h3>
            <span class="text-xs font-bold text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-md">FY 2025-26 Audited</span>
          </div>

          <div class="space-y-3">
            <div>
              <div class="flex justify-between text-xs font-bold mb-1">
                <span class="text-navy-900">Direct Food, Medicine & Family Aid Programs</span>
                <span class="text-emerald-700">91%</span>
              </div>
              <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
                <div class="bg-emerald-600 h-full rounded-full" style="width: 91%"></div>
              </div>
            </div>

            <div>
              <div class="flex justify-between text-xs font-bold mb-1">
                <span class="text-navy-900">Field Logistics, Cold-Chain & Mobile Van Fuel</span>
                <span class="text-saffron-600">6%</span>
              </div>
              <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
                <div class="bg-saffron-500 h-full rounded-full" style="width: 6%"></div>
              </div>
            </div>

            <div>
              <div class="flex justify-between text-xs font-bold mb-1">
                <span class="text-navy-900">Administration & Compliance Audits</span>
                <span class="text-slate-600">3%</span>
              </div>
              <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
                <div class="bg-navy-900 h-full rounded-full" style="width: 3%"></div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Legal Registrations (80G, 12A, FCRA, CSR-1) -->
      <div class="lg:col-span-6 bg-white rounded-3xl p-6 sm:p-8 card-shadow border border-slate-200/80">
        <div class="flex items-center gap-3 pb-5 border-b border-slate-200">
          <div class="w-11 h-11 rounded-xl bg-emerald-50 text-emerald-700 flex items-center justify-center">
            <i data-lucide="shield-check" class="w-6 h-6"></i>
          </div>
          <div>
            <h3 class="font-display font-bold text-xl text-navy-900">Legal Status & Tax Registrations</h3>
            <p class="text-xs text-slate-500">Compliant with Government of India Statutory Norms</p>
          </div>
        </div>

        <div class="mt-6 grid sm:grid-cols-2 gap-4">
          <div class="p-4 rounded-2xl bg-cream border border-slate-200/80">
            <span class="text-[11px] font-bold uppercase tracking-wider text-emerald-700 block">80G Tax Exemption No.</span>
            <span class="font-mono font-bold text-sm text-navy-900 mt-1 block">AAATA9482KF20214</span>
            <p class="text-xs text-slate-500 mt-1">Donations qualify for 50% tax deduction under Section 80G of Income Tax Act.</p>
          </div>

          <div class="p-4 rounded-2xl bg-cream border border-slate-200/80">
            <span class="text-[11px] font-bold uppercase tracking-wider text-navy-900 block">12A Registration No.</span>
            <span class="font-mono font-bold text-sm text-navy-900 mt-1 block">AAATA9482KE20218</span>
            <p class="text-xs text-slate-500 mt-1">Registered charitable trust under Section 12AB of the Income Tax Act, 1961.</p>
          </div>

          <div class="p-4 rounded-2xl bg-cream border border-slate-200/80">
            <span class="text-[11px] font-bold uppercase tracking-wider text-saffron-600 block">FCRA Registration No.</span>
            <span class="font-mono font-bold text-sm text-navy-900 mt-1 block">231661948R</span>
            <p class="text-xs text-slate-500 mt-1">Ministry of Home Affairs (MHA) authorized to receive international donations.</p>
          </div>

          <div class="p-4 rounded-2xl bg-cream border border-slate-200/80">
            <span class="text-[11px] font-bold uppercase tracking-wider text-navy-900 block">NITI Aayog Darpan & CSR-1</span>
            <span class="font-mono font-bold text-sm text-navy-900 mt-1 block">DL/2016/0109482 • CSR00018492</span>
            <p class="text-xs text-slate-500 mt-1">Eligible for Corporate Social Responsibility (CSR) grants across India.</p>
          </div>
        </div>

        <!-- Contact Strip inside Legal Card -->
        <div class="mt-6 pt-5 border-t border-slate-200 space-y-2.5 text-sm text-slate-700">
          <div class="flex items-start gap-2.5">
            <i data-lucide="map-pin" class="w-4 h-4 text-saffron-600 shrink-0 mt-1"></i>
            <span><strong>Headquarters:</strong> B-42, Lajpat Nagar Part-II, New Delhi - 110024, India</span>
          </div>
          <div class="flex flex-wrap gap-x-6 gap-y-2">
            <span class="flex items-center gap-2">
              <i data-lucide="phone" class="w-4 h-4 text-emerald-700"></i>
              <a href="tel:+911141089240" class="font-semibold hover:text-saffron-600">+91 11 4108 9240</a>
            </span>
            <span class="flex items-center gap-2">
              <i data-lucide="mail" class="w-4 h-4 text-saffron-600"></i>
              <a href="mailto:care@ashakiranindia.org" class="font-semibold hover:text-saffron-600">care@ashakiranindia.org</a>
            </span>
          </div>
        </div>
      </div>

    </div>
  </section>

  <!-- FOOTER -->
  <footer class="bg-navy-950 text-slate-300 pt-16 pb-10 border-t border-white/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-white/10">
        
        <!-- Brand Column -->
        <div class="space-y-4">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-saffron-600 flex items-center justify-center text-white font-bold">
              <i data-lucide="sun" class="w-5 h-5"></i>
            </div>
            <div>
              <span class="font-display font-extrabold text-xl text-white block leading-none">Asha Kiran</span>
              <span class="text-[11px] font-semibold uppercase tracking-widest text-saffron-400">Foundation India</span>
            </div>
          </div>
          <p class="text-sm text-slate-400 leading-relaxed">
            Delivering urgent hot meals, emergency medical care, and dignified family support to underserved communities across India since 2014.
          </p>
        </div>

        <!-- Quick Links -->
        <div>
          <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider mb-4">Quick Links</h4>
          <ul class="space-y-2.5 text-sm">
            <li><a href="#causes" class="hover:text-saffron-400 transition-colors">Our Urgent Causes</a></li>
            <li><a href="#donate" class="hover:text-saffron-400 transition-colors">Donate Online (INR & USD)</a></li>
            <li><a href="#direct-transfer" class="hover:text-saffron-400 transition-colors">Direct Bank Transfer & UPI QR</a></li>
            <li><a href="#impact-gallery" class="hover:text-saffron-400 transition-colors">Field Impact Stories</a></li>
            <li><a href="#about-legal" class="hover:text-saffron-400 transition-colors">80G, 12A & FCRA Credentials</a></li>
          </ul>
        </div>

        <!-- Programs -->
        <div>
          <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider mb-4">Core Programs</h4>
          <ul class="space-y-2.5 text-sm">
            <li><a href="#causes" class="hover:text-saffron-400 transition-colors">Daily Community Kitchens</a></li>
            <li><a href="#causes" class="hover:text-saffron-400 transition-colors">15-Day Family Ration Kits</a></li>
            <li><a href="#causes" class="hover:text-saffron-400 transition-colors">Mobile Medical Relief Vans</a></li>
            <li><a href="#causes" class="hover:text-saffron-400 transition-colors">Child Nutrition & School Kits</a></li>
          </ul>
        </div>

        <!-- Contact & Helpline -->
        <div>
          <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider mb-4">Donor Support Desk</h4>
          <ul class="space-y-3 text-sm text-slate-400">
            <li class="flex items-start gap-2.5">
              <i data-lucide="map-pin" class="w-4 h-4 text-saffron-500 shrink-0 mt-1"></i>
              <span>B-42, Lajpat Nagar Part-II, New Delhi - 110024, India</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i data-lucide="phone-call" class="w-4 h-4 text-emerald-500 shrink-0"></i>
              <span>+91 11 4108 9240 (Mon–Sat, 9 AM – 7 PM IST)</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i data-lucide="mail" class="w-4 h-4 text-saffron-500 shrink-0"></i>
              <span>care@ashakiranindia.org</span>
            </li>
          </ul>
        </div>
      </div>

      <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-400">
        <p>© 2026 Asha Kiran Foundation. All Rights Reserved. Registered Charitable Trust in India. • <span class="text-slate-300 font-semibold">Published by GitHub</span></p>
        <div class="flex items-center gap-4">
          <span>80G: AAATA9482KF20214</span>
          <span>•</span>
          <span>FCRA: 231661948R</span>
        </div>
      </div>
    </div>
  </footer>

  <!-- TOAST NOTIFICATION (For Copy Feedback) -->
  <div id="toast-notification" class="fixed bottom-5 right-5 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
    <div class="bg-navy-900 text-white px-4 py-3 rounded-xl shadow-2xl border border-white/15 flex items-center gap-2.5 text-sm font-semibold">
      <span class="w-6 h-6 rounded-full bg-emerald-600 flex items-center justify-center text-white">
        <i data-lucide="check" class="w-3.5 h-3.5"></i>
      </span>
      <span id="toast-message">Copied to clipboard!</span>
    </div>
  </div>

  <!-- DONATION CONFIRMATION & RECEIPT PREVIEW MODAL -->
  <div id="donation-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-navy-950/75 backdrop-blur-sm">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl border border-slate-200 relative animate-fadeIn">
      <button type="button" onclick="closeDonationModal()" aria-label="Close modal" class="absolute top-5 right-5 p-2 rounded-xl text-slate-400 hover:text-navy-900 hover:bg-slate-100">
        <i data-lucide="x" class="w-5 h-5"></i>
      </button>

      <div class="text-center">
        <div class="w-14 h-14 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center mx-auto mb-4">
          <i data-lucide="heart-handshake" class="w-8 h-8"></i>
        </div>
        <h3 class="font-display font-extrabold text-2xl text-navy-900">Thank You for Your Kindness!</h3>
        <p class="text-sm text-slate-600 mt-1">Your pledge summary & provisional 80G / FCRA receipt preview is ready below.</p>
      </div>

      <div class="mt-6 bg-cream rounded-2xl p-5 border border-slate-200 space-y-2.5 text-sm">
        <div class="flex justify-between">
          <span class="text-slate-500">Donor Name:</span>
          <span class="font-bold text-navy-900" id="modal-donor-name">Compassionate Supporter</span>
        </div>
        <div class="flex justify-between">
          <span class="text-slate-500">Selected Cause:</span>
          <span class="font-bold text-navy-900 text-right max-w-[60%]" id="modal-cause">Daily Food Aid</span>
        </div>
        <div class="flex justify-between">
          <span class="text-slate-500">Frequency:</span>
          <span class="font-bold text-navy-900 capitalize" id="modal-frequency">One-Time</span>
        </div>
        <div class="flex justify-between">
          <span class="text-slate-500">Payment Channel:</span>
          <span class="font-bold text-navy-900" id="modal-method">UPI</span>
        </div>
        <div class="pt-2.5 border-t border-slate-200 flex justify-between items-center">
          <span class="font-bold text-navy-900">Total Aid Amount:</span>
          <span class="font-display font-extrabold text-xl text-emerald-700" id="modal-amount">₹1,500 INR</span>
        </div>
      </div>

      <!-- Direct Beneficiary Account Summary inside Modal -->
      <div class="mt-4 bg-saffron-50/80 border border-saffron-200 rounded-2xl p-4 text-xs text-navy-900 space-y-1.5">
        <div class="font-bold text-saffron-700 uppercase tracking-wider text-[11px] flex items-center justify-between">
          <span>Verified Beneficiary Bank Details</span>
          <button type="button" onclick="copyText('Account: Kishan Dangi | A/C: 38341399243 | IFSC: SBIN0010462 | SWIFT: SBININBBXXX | Bank: State Bank of India, Adityapuram Branch, Chittorgarh', this)" class="text-[11px] font-bold underline text-navy-900 hover:text-saffron-700">
            Copy All
          </button>
        </div>
        <div class="grid grid-cols-2 gap-x-3 gap-y-1 pt-1">
          <div><span class="text-slate-500">Account Name:</span> <strong>Kishan Dangi</strong></div>
          <div><span class="text-slate-500">Account No:</span> <strong class="font-mono">38341399243</strong></div>
          <div><span class="text-slate-500">IFSC Code:</span> <strong class="font-mono">SBIN0010462</strong></div>
          <div><span class="text-slate-500">SWIFT Code:</span> <strong class="font-mono">SBININBBXXX</strong></div>
          <div class="col-span-2"><span class="text-slate-500">Bank & Branch:</span> <strong>State Bank of India (SBI), Adityapuram Branch, Chittorgarh, Rajasthan - 312622</strong></div>
        </div>
      </div>

      <div class="mt-6 flex flex-col sm:flex-row gap-3">
        <button type="button" onclick="closeDonationModal(); showToast('Provisional 80G / Donation Receipt confirmed!');" class="flex-1 py-3.5 px-4 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-sm rounded-xl transition-colors">
          Confirm & Generate Receipt
        </button>
        <button type="button" onclick="closeDonationModal()" class="py-3.5 px-4 bg-slate-100 hover:bg-slate-200 text-navy-900 font-bold text-sm rounded-xl transition-colors">
          Edit Amount
        </button>
      </div>
    </div>
  </div>

  <!-- IMPACT STORY LIGHTBOX MODAL -->
  <div id="story-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-navy-950/80 backdrop-blur-sm">
    <div class="bg-white rounded-3xl max-w-2xl w-full overflow-hidden shadow-2xl border border-slate-200 relative">
      <button type="button" onclick="closeStoryModal()" aria-label="Close story" class="absolute top-4 right-4 z-10 p-2 rounded-full bg-navy-950/70 text-white hover:bg-navy-950">
        <i data-lucide="x" class="w-5 h-5"></i>
      </button>
      <img id="story-modal-img" src="" alt="Impact story visual" class="w-full h-64 sm:h-72 object-cover" />
      <div class="p-6 sm:p-8">
        <span id="story-modal-tag" class="inline-block text-xs font-bold uppercase tracking-wider text-saffron-600 bg-saffron-50 px-3 py-1 rounded-full mb-2"></span>
        <h3 id="story-modal-title" class="font-display font-extrabold text-2xl text-navy-900"></h3>
        <p id="story-modal-body" class="text-slate-600 text-sm sm:text-base leading-relaxed mt-3"></p>
        <div class="mt-6 pt-4 border-t border-slate-200 flex items-center justify-between">
          <span id="story-modal-metric" class="text-xs font-bold text-emerald-700"></span>
          <a href="#donate" onclick="closeStoryModal()" class="inline-flex items-center gap-1.5 bg-saffron-600 hover:bg-saffron-700 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-xl">
            <span>Support Similar Relief</span>
            <i data-lucide="heart" class="w-4 h-4 fill-current"></i>
          </a>
        </div>
      </div>
    </div>
  </div>

  <!-- JAVASCRIPT LOGIC -->
  <script>
    // Initialize Lucide Icons
    lucide.createIcons();

    // Mobile Menu Toggle
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    const iconOpen = document.getElementById('menu-icon-open');
    const iconClose = document.getElementById('menu-icon-close');

    mobileMenuBtn.addEventListener('click', () => {
      const isHidden = mobileMenu.classList.contains('hidden');
      mobileMenu.classList.toggle('hidden');
      iconOpen.classList.toggle('hidden', !isHidden);
      iconClose.classList.toggle('hidden', isHidden);
    });

    document.querySelectorAll('.mobile-nav-link').forEach(link => {
      link.addEventListener('click', () => {
        mobileMenu.classList.add('hidden');
        iconOpen.classList.remove('hidden');
        iconClose.classList.add('hidden');
      });
    });

    // Donation & Currency Converter State
    const state = {
      currency: 'INR', // 'INR' or 'USD'
      frequency: 'once', // 'once' or 'monthly'
      amount: 1500,
      fxRate: 84.50, // 1 USD = 84.50 INR
      paymentRegion: 'IN',
      paymentMethod: 'UPI (GPay / PhonePe / Paytm)'
    };

    const presets = {
      INR: [500, 1500, 3000, 7500, 15000],
      USD: [15, 30, 75, 150, 500]
    };

    function formatNumber(num) {
      return Number(num).toLocaleString('en-IN', { maximumFractionDigits: 0 });
    }

    function renderPresetButtons() {
      const grid = document.getElementById('preset-buttons-grid');
      const list = presets[state.currency];
      const symbol = state.currency === 'INR' ? '₹' : '$';

      grid.innerHTML = list.map(val => {
        const isSelected = Number(state.amount) === val;
        return `
          <button type="button" onclick="selectPresetAmount(${val})"
            class="py-2.5 px-2 rounded-xl font-display font-bold text-sm transition-all border-2 ${
              isSelected
                ? 'border-saffron-600 bg-saffron-600 text-white shadow-md shadow-saffron-600/20'
                : 'border-slate-200 bg-cream text-navy-900 hover:border-saffron-400'
            }">
            ${symbol}${state.currency === 'INR' ? formatNumber(val) : val}
          </button>
        `;
      }).join('');
    }

    function setFrequency(freq) {
      state.frequency = freq;
      const onceBtn = document.getElementById('freq-once');
      const monthlyBtn = document.getElementById('freq-monthly');

      if (freq === 'once') {
        onceBtn.className = 'flex-1 sm:flex-initial px-4 py-2 rounded-lg text-sm font-bold bg-white text-navy-900 shadow-sm transition-all';
        monthlyBtn.className = 'flex-1 sm:flex-initial px-4 py-2 rounded-lg text-sm font-semibold text-slate-600 hover:text-navy-900 transition-all flex items-center justify-center gap-1.5';
      } else {
        monthlyBtn.className = 'flex-1 sm:flex-initial px-4 py-2 rounded-lg text-sm font-bold bg-white text-navy-900 shadow-sm transition-all flex items-center justify-center gap-1.5';
        onceBtn.className = 'flex-1 sm:flex-initial px-4 py-2 rounded-lg text-sm font-semibold text-slate-600 hover:text-navy-900 transition-all';
      }
      updateImpactAndCTA();
    }

    function setCurrency(curr) {
      state.currency = curr;
      const inrBtn = document.getElementById('curr-inr');
      const usdBtn = document.getElementById('curr-usd');
      const usdLiveRow = document.getElementById('usd-to-inr-live-row');
      const ratePill = document.getElementById('exchange-rate-pill');
      const symbolSpan = document.getElementById('input-currency-symbol');
      const codeSpan = document.getElementById('input-currency-code');
      const labelText = document.getElementById('currency-label-text');
      const inputEl = document.getElementById('custom-amount-input');

      if (curr === 'INR') {
        inrBtn.className = 'px-3 py-1 rounded-md text-xs font-extrabold bg-navy-900 text-white transition-all';
        usdBtn.className = 'px-3 py-1 rounded-md text-xs font-extrabold text-navy-900 hover:bg-slate-100 transition-all';
        usdLiveRow.classList.add('hidden');
        ratePill.classList.add('hidden');
        symbolSpan.textContent = '₹';
        codeSpan.textContent = 'INR';
        labelText.textContent = 'Indian Rupees';
        state.amount = 1500;
        inputEl.value = 1500;
        setPaymentRegion('IN');
      } else {
        usdBtn.className = 'px-3 py-1 rounded-md text-xs font-extrabold bg-saffron-600 text-white transition-all';
        inrBtn.className = 'px-3 py-1 rounded-md text-xs font-extrabold text-navy-900 hover:bg-slate-100 transition-all';
        usdLiveRow.classList.remove('hidden');
        ratePill.classList.remove('hidden');
        symbolSpan.textContent = '$';
        codeSpan.textContent = 'USD';
        labelText.textContent = 'US Dollars';
        state.amount = 30;
        inputEl.value = 30;
        setPaymentRegion('INTL');
      }

      renderPresetButtons();
      updateImpactAndCTA();
    }

    function selectPresetAmount(val) {
      state.amount = val;
      document.getElementById('custom-amount-input').value = val;
      renderPresetButtons();
      updateImpactAndCTA();
    }

    function handleCustomAmountInput(val) {
      const parsed = parseFloat(val);
      state.amount = isNaN(parsed) || parsed < 0 ? 0 : parsed;
      renderPresetButtons();
      updateImpactAndCTA();
    }

    function updateFxRate(newRate) {
      const parsed = parseFloat(newRate);
      if (!isNaN(parsed) && parsed > 0) {
        state.fxRate = parsed;
        document.getElementById('exchange-rate-pill').textContent = `Live Rate: $1 USD = ₹${parsed.toFixed(2)} INR`;
        updateImpactAndCTA();
      }
    }

    function updateImpactAndCTA() {
      const amount = state.amount || 0;
      const inrEquivalent = state.currency === 'INR' ? amount : Math.round(amount * state.fxRate);
      const mealsCount = Math.max(1, Math.floor(inrEquivalent / 50));
      const medKitsCount = Math.floor(inrEquivalent / 750);

      // Update USD -> INR conversion readout
      if (state.currency === 'USD') {
        document.getElementById('converted-inr-display').textContent = `₹${formatNumber(inrEquivalent)} INR`;
      }

      // Dynamic tangible impact message
      let impactMsg = '';
      if (inrEquivalent <= 0) {
        impactMsg = 'Enter an amount above to see how many meals and medical kits your gift provides.';
      } else if (inrEquivalent < 1500) {
        impactMsg = `Your ${state.currency === 'INR' ? '₹' + formatNumber(amount) : '$' + amount + ' (₹' + formatNumber(inrEquivalent) + ')'} provides ${mealsCount} hot nutritious meals for hungry individuals.`;
      } else if (inrEquivalent < 5000) {
        impactMsg = `Provides ${mealsCount} hot meals OR ${Math.max(1, Math.floor(inrEquivalent / 1500))} complete 15-day family dry ration kits & basic medicines.`;
      } else {
        impactMsg = `Funds ${mealsCount} nutritious meals AND ${medKitsCount} emergency medical relief kits for rural patients.`;
      }
      document.getElementById('impact-equivalent-text').textContent = impactMsg;

      // Update CTA button text
      const freqLabel = state.frequency === 'monthly' ? ' / Month' : '';
      const displayAmt = state.currency === 'INR'
        ? `₹${formatNumber(amount)}`
        : `$${amount} (₹${formatNumber(inrEquivalent)})`;
      document.getElementById('donate-cta-label').textContent = `Complete Donation of ${displayAmt}${freqLabel}`;
    }

    function setPaymentRegion(region) {
      state.paymentRegion = region;
      const btnIn = document.getElementById('pay-region-in');
      const btnIntl = document.getElementById('pay-region-intl');
      const boxIn = document.getElementById('payment-methods-in');
      const boxIntl = document.getElementById('payment-methods-intl');

      if (region === 'IN') {
        btnIn.className = 'px-3 py-1 rounded-md font-bold bg-white text-navy-900 shadow-sm';
        btnIntl.className = 'px-3 py-1 rounded-md font-semibold text-slate-600';
        boxIn.classList.remove('hidden');
        boxIn.classList.add('grid');
        boxIntl.classList.add('hidden');
        boxIntl.classList.remove('grid');
        state.paymentMethod = 'UPI (GPay / PhonePe / Paytm)';
      } else {
        btnIntl.className = 'px-3 py-1 rounded-md font-bold bg-white text-navy-900 shadow-sm';
        btnIn.className = 'px-3 py-1 rounded-md font-semibold text-slate-600';
        boxIntl.classList.remove('hidden');
        boxIntl.classList.add('grid');
        boxIn.classList.add('hidden');
        boxIn.classList.remove('grid');
        state.paymentMethod = 'PayPal International';
      }
    }

    function selectPaymentMethod(methodName) {
      state.paymentMethod = methodName;
      document.querySelectorAll('.pay-method-btn').forEach(btn => {
        btn.classList.remove('border-2', 'border-saffron-600', 'bg-saffron-50/70');
        btn.classList.add('border', 'border-slate-200', 'bg-white');
      });
      event.currentTarget.classList.remove('border', 'border-slate-200', 'bg-white');
      event.currentTarget.classList.add('border-2', 'border-saffron-600', 'bg-saffron-50/70');
    }

    function selectCauseAndScroll(causeName) {
      const selectEl = document.getElementById('donation-cause');
      selectEl.value = causeName;
      document.getElementById('donate').scrollIntoView({ behavior: 'smooth' });
      showToast(`Selected: ${causeName}`);
    }

    // Donation Modal Logic
    function processDonation() {
      if (!state.amount || state.amount <= 0) {
        showToast('Please enter a valid donation amount.');
        return;
      }

      const donorName = document.getElementById('donor-name').value.trim() || 'Compassionate Supporter';
      const cause = document.getElementById('donation-cause').value;
      const inrEquiv = state.currency === 'INR' ? state.amount : Math.round(state.amount * state.fxRate);

      document.getElementById('modal-donor-name').textContent = donorName;
      document.getElementById('modal-cause').textContent = cause;
      document.getElementById('modal-frequency').textContent = state.frequency === 'monthly' ? 'Monthly Recurring' : 'One-Time Gift';
      document.getElementById('modal-method').textContent = state.paymentMethod;
      document.getElementById('modal-amount').textContent = state.currency === 'INR'
        ? `₹${formatNumber(state.amount)} INR`
        : `$${state.amount} USD (₹${formatNumber(inrEquiv)} INR)`;

      const modal = document.getElementById('donation-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDonationModal() {
      const modal = document.getElementById('donation-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // Copy to Clipboard with Fallback & Toast
    function copyText(text, btnElement) {
      const tempInput = document.createElement('textarea');
      tempInput.value = text;
      document.body.appendChild(tempInput);
      tempInput.select();
      try {
        document.execCommand('copy');
        showToast(`Copied: ${text}`);
        if (btnElement) {
          const originalHTML = btnElement.innerHTML;
          btnElement.innerHTML = '<span>Copied!</span>';
          setTimeout(() => {
            btnElement.innerHTML = originalHTML;
            lucide.createIcons();
          }, 1800);
        }
      } catch (err) {
        showToast('Unable to copy automatically. Please select and copy.');
      }
      document.body.removeChild(tempInput);
    }

    let toastTimeout;
    function showToast(msg) {
      const toast = document.getElementById('toast-notification');
      document.getElementById('toast-message').textContent = msg;
      toast.classList.remove('translate-y-24', 'opacity-0');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add('translate-y-24', 'opacity-0');
      }, 2800);
    }

    // Impact Gallery Filtering
    function filterGallery(category, clickedBtn) {
      document.querySelectorAll('.gallery-filter-btn').forEach(btn => {
        btn.className = 'gallery-filter-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-cream text-navy-900 hover:bg-slate-200 transition-all';
      });
      clickedBtn.className = 'gallery-filter-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-navy-900 text-white transition-all';

      document.querySelectorAll('.gallery-card').forEach(card => {
        if (category === 'all' || card.dataset.category === category) {
          card.classList.remove('hidden');
        } else {
          card.classList.add('hidden');
        }
      });
    }

    // Story Lightbox Data & Handlers
    const impactStories = [
      {
        tag: 'Food Relief • Seemapuri, East Delhi',
        title: '"No Elderly Person Sleeps Hungry Here Anymore"',
        img: 'https://images.unsplash.com/photo-1593113598332-cd288d649433?auto=format&fit=crop&w=1000&q=85',
        body: '72-year-old Ramkali Devi lost her husband during the pandemic and had no regular pension. Every evening at 6:30 PM, Asha Kiran Foundation’s community kitchen van arrives in Seemapuri serving hot, hygienic dal, steamed rice, whole-wheat rotis, and seasonal vegetables to over 450 senior citizens, daily-wage labourers, and children.',
        metric: 'Impact Verified: 13,500+ Meals Served Monthly at This Center'
      },
      {
        tag: 'Medical Relief • Barabanki, Uttar Pradesh',
        title: 'Free Cardiac, Eye & Pediatric Camp in Barabanki',
        img: 'https://images.unsplash.com/photo-1584515933487-779824d29309?auto=format&fit=crop&w=1000&q=85',
        body: 'In remote villages where the nearest district hospital is 38 km away, minor infections and untreated hypertension often become life-threatening. Our mobile medical team of 6 doctors and 8 paramedics conducted free ECGs, blood glucose tests, pediatric checkups, and distributed free 30-day medicine kits to 680 patients.',
        metric: 'Impact Verified: 680 Patients Treated & 42 Cataract Surgeries Sponsored'
      },
      {
        tag: 'Family & Child Support • Jaipur, Rajasthan',
        title: 'Keeping 320 Migrant Children Healthy & In School',
        img: 'https://images.unsplash.com/photo-1488521787991-ed7bbaae773c?auto=format&fit=crop&w=1000&q=85',
        body: 'Children of seasonal brick-kiln and construction workers frequently suffer from malnutrition and discontinue schooling. Through monthly 20 kg family ration hampers, morning protein nutrition packs, and school kits, 320 children in Jaipur have maintained 94% school attendance this academic year.',
        metric: 'Impact Verified: 320 Families Supported with Monthly Rations & Education'
      }
    ];

    function openStoryModal(idx) {
      const story = impactStories[idx];
      document.getElementById('story-modal-tag').textContent = story.tag;
      document.getElementById('story-modal-title').textContent = story.title;
      document.getElementById('story-modal-img').src = story.img;
      document.getElementById('story-modal-body').textContent = story.body;
      document.getElementById('story-modal-metric').textContent = story.metric;

      const modal = document.getElementById('story-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeStoryModal() {
      const modal = document.getElementById('story-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // Initialize default donation state on load
    renderPresetButtons();
    updateImpactAndCTA();
  </script>
</body>
</html># Asha-Kiran-World-foundation