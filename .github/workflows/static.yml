<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Atelier & Co. — Modern Business Storefront</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Plus Jakarta Sans & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />
  <!-- Font Awesome for crisp UI icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: 'var(--brand-primary)',
              hover: 'var(--brand-hover)',
              soft: 'var(--brand-soft)',
              accent: 'var(--brand-accent)',
              surface: 'var(--brand-surface)',
            }
          }
        }
      }
    }
  </script>

  <style>
    :root {
      /* Default Theme: Slate & Cobalt */
      --brand-primary: #1d4ed8;
      --brand-hover: #1e40af;
      --brand-soft: #eff6ff;
      --brand-accent: #0ea5e9;
      --brand-surface: #f8fafc;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--brand-surface);
      color: #0f172a;
      overflow-x: hidden;
    }

    h1, h2, h3, h4, .font-display {
      font-family: 'Plus Jakarta Sans', sans-serif;
    }

    /* Subtle custom scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }

    /* Animations */
    @keyframes pop {
      0% { transform: scale(1); }
      50% { transform: scale(1.25); }
      100% { transform: scale(1); }
    }
    .animate-pop {
      animation: pop 0.28s ease-out;
    }

    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(12px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .animate-card {
      animation: fadeSlideUp 0.35s ease-out forwards;
    }
  </style>
</head>
<body class="antialiased selection:bg-blue-600 selection:text-white pb-20 md:pb-0">

  <!-- Toast Notification Banner -->
  <div id="toast-container" class="fixed top-20 right-4 z-50 flex flex-col gap-2 pointer-events-none max-w-sm w-full px-4 sm:px-0"></div>

  <!-- Top Announcement Bar -->
  <div class="bg-slate-900 text-white text-xs sm:text-sm py-2.5 px-4 text-center font-medium tracking-wide">
    <span class="inline-flex items-center gap-2">
      <span class="px-2 py-0.5 rounded-full bg-white/15 text-amber-300 text-[11px] font-semibold uppercase tracking-wider">New</span>
      <span>Use code <strong class="underline decoration-amber-400 underline-offset-2 font-semibold">WELCOME10</strong> at checkout for 10% off your first order or booking.</span>
    </span>
  </div>

  <!-- Sticky Glassmorphic Header -->
  <header class="sticky top-0 z-40 bg-white/85 backdrop-blur-md border-b border-slate-200/80 transition-all">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 sm:h-20 gap-4">
        
        <!-- Brand Logo & Name -->
        <a href="#" class="flex items-center gap-3 group shrink-0">
          <div class="w-10 h-10 rounded-xl bg-brand-primary text-white flex items-center justify-center shadow-sm group-hover:scale-105 transition-transform">
            <i class="fa-solid fa-layer-group text-lg"></i>
          </div>
          <div>
            <span id="header-brand-name" class="font-display font-extrabold text-lg sm:text-xl tracking-tight text-slate-900 block leading-none">Atelier & Co.</span>
            <span id="header-brand-sub" class="text-[11px] text-slate-500 font-medium tracking-wide hidden sm:block mt-0.5">Products & Advisory</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden lg:flex items-center gap-7 text-sm font-medium text-slate-600">
          <a href="#catalog" class="hover:text-brand-primary transition-colors">Catalog</a>
          <a href="#how-it-works" class="hover:text-brand-primary transition-colors">How It Works</a>
          <a href="#reviews" class="hover:text-brand-primary transition-colors">Reviews</a>
          <a href="#faq" class="hover:text-brand-primary transition-colors">FAQ</a>
        </nav>

        <!-- Search & Actions -->
        <div class="flex items-center gap-2 sm:gap-3 flex-1 lg:flex-initial justify-end max-w-md">
          <!-- Compact Search Input -->
          <div class="relative hidden sm:block w-full max-w-[220px] xl:max-w-[260px]">
            <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
            <input 
              type="text" 
              id="header-search-input"
              placeholder="Search offerings..." 
              class="w-full pl-9 pr-4 py-2 bg-slate-100/90 hover:bg-slate-100 focus:bg-white border border-transparent focus:border-brand-primary rounded-full text-sm text-slate-800 placeholder-slate-400 outline-none transition-all"
            />
          </div>

          <!-- Brand Customizer Trigger Button -->
          <button 
            onclick="toggleCustomizerDrawer(true)"
            class="inline-flex items-center gap-2 px-3.5 py-2 rounded-full border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs sm:text-sm font-semibold shadow-xs transition-all cursor-pointer shrink-0"
            title="Customize Branding & Store Mode"
          >
            <i class="fa-solid fa-sliders text-brand-primary"></i>
            <span class="hidden md:inline">Customize Store</span>
          </button>

          <!-- Cart Trigger Button -->
          <button 
            onclick="toggleCartDrawer(true)"
            class="relative inline-flex items-center gap-2 px-4 py-2.5 rounded-full bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold shadow-sm transition-all cursor-pointer shrink-0"
            aria-label="Open shopping cart"
          >
            <i class="fa-solid fa-bag-shopping"></i>
            <span class="hidden sm:inline">Cart</span>
            <span id="header-cart-badge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 rounded-full bg-brand-primary text-white text-xs font-bold">0</span>
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="relative overflow-hidden border-b border-slate-200/70 bg-white">
    <!-- Subtle decorative background grid -->
    <div class="absolute inset-0 bg-[radial-gradient(#cbd5e1_1px,transparent_1px)] [background-size:24px_24px] opacity-40 pointer-events-none"></div>
    <div class="absolute -top-24 -right-24 w-96 h-96 rounded-full bg-brand-soft blur-3xl opacity-80 pointer-events-none"></div>

    <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20 lg:py-24">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
        
        <!-- Left Value Proposition -->
        <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-brand-soft border border-slate-200/80 text-brand-primary text-xs font-semibold tracking-wide uppercase">
            <span class="w-2 h-2 rounded-full bg-brand-primary animate-pulse"></span>
            <span id="hero-badge-text">Curated Goods & Expert Services</span>
          </div>

          <h1 id="hero-headline" class="font-display text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 leading-[1.12]">
            Thoughtfully crafted essentials &amp; strategy for modern teams.
          </h1>

          <p id="hero-tagline" class="text-base sm:text-lg text-slate-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
            Explore our signature collection of physical tools, digital frameworks, and 1-on-1 advisory sessions—built to elevate your everyday workflow with transparent pricing and instant booking.
          </p>

          <!-- Primary & Secondary CTAs -->
          <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-3.5 pt-2">
            <a href="#catalog" class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl bg-brand-primary hover:bg-brand-hover text-white font-semibold text-sm sm:text-base shadow-md shadow-slate-900/10 transition-all">
              <span>Explore Catalog</span>
              <i class="fa-solid fa-arrow-right text-xs"></i>
            </a>
            <button onclick="openConsultationQuickView()" class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl bg-white hover:bg-slate-50 text-slate-800 border border-slate-300 font-semibold text-sm sm:text-base transition-all cursor-pointer">
              <i class="fa-regular fa-calendar-check text-brand-primary"></i>
              <span>Book a Consultation</span>
            </button>
          </div>

          <!-- Trust Signals Strip -->
          <div class="pt-6 border-t border-slate-100 grid grid-cols-3 gap-4 max-w-xl mx-auto lg:mx-0 text-left">
            <div class="flex items-start gap-2.5">
              <div class="w-8 h-8 rounded-lg bg-brand-soft text-brand-primary flex items-center justify-center shrink-0 mt-0.5">
                <i class="fa-solid fa-shield-halved text-sm"></i>
              </div>
              <div>
                <p class="text-xs sm:text-sm font-bold text-slate-900">Secure Checkout</p>
                <p class="text-[11px] sm:text-xs text-slate-500">256-bit SSL encrypted</p>
              </div>
            </div>
            <div class="flex items-start gap-2.5">
              <div class="w-8 h-8 rounded-lg bg-brand-soft text-brand-primary flex items-center justify-center shrink-0 mt-0.5">
                <i class="fa-solid fa-bolt text-sm"></i>
              </div>
              <div>
                <p class="text-xs sm:text-sm font-bold text-slate-900">Fast Fulfillment</p>
                <p class="text-[11px] sm:text-xs text-slate-500">Instant digital &amp; booking</p>
              </div>
            </div>
            <div class="flex items-start gap-2.5">
              <div class="w-8 h-8 rounded-lg bg-brand-soft text-brand-primary flex items-center justify-center shrink-0 mt-0.5">
                <i class="fa-solid fa-award text-sm"></i>
              </div>
              <div>
                <p class="text-xs sm:text-sm font-bold text-slate-900">Verified Quality</p>
                <p class="text-[11px] sm:text-xs text-slate-500">4.9/5 customer rating</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Right Visual Showcase Card (Crisp Vector Studio Display) -->
        <div class="lg:col-span-5">
          <div class="relative bg-slate-900 rounded-3xl p-6 sm:p-8 text-white shadow-2xl border border-slate-800">
            <!-- Top Browser/App Dots -->
            <div class="flex items-center justify-between pb-6 border-b border-slate-800">
              <div class="flex items-center gap-2">
                <span class="w-3 h-3 rounded-full bg-rose-500/80"></span>
                <span class="w-3 h-3 rounded-full bg-amber-400/80"></span>
                <span class="w-3 h-3 rounded-full bg-emerald-500/80"></span>
              </div>
              <span class="text-xs font-medium text-slate-400 bg-slate-800 px-3 py-1 rounded-full">Featured Showcase</span>
            </div>

            <!-- Vector Artwork Illustration -->
            <div class="my-6 rounded-2xl bg-gradient-to-br from-slate-800 to-slate-950 p-6 border border-slate-700/60 relative overflow-hidden">
              <svg viewBox="0 0 360 190" class="w-full h-auto" fill="none" xmlns="http://www.w3.org/2000/svg">
                <rect x="12" y="14" width="155" height="162" rx="16" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
                <circle cx="89" cy="74" r="34" fill="var(--brand-primary)" fill-opacity="0.25"/>
                <rect x="65" y="50" width="48" height="48" rx="12" fill="var(--brand-primary)"/>
                <path d="M81 74L87 80L99 68" stroke="white" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
                <rect x="34" y="122" width="110" height="10" rx="5" fill="#cbd5e1"/>
                <rect x="52" y="140" width="74" height="8" rx="4" fill="#64748b"/>

                <rect x="184" y="14" width="164" height="74" rx="14" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
                <circle cx="216" cy="51" r="16" fill="#10b981" fill-opacity="0.2"/>
                <path d="M210 51H222M216 45V57" stroke="#34d399" stroke-width="2.5" stroke-linecap="round"/>
                <rect x="244" y="38" width="82" height="9" rx="4.5" fill="#f8fafc"/>
                <rect x="244" y="55" width="54" height="7" rx="3.5" fill="#94a3b8"/>

                <rect x="184" y="102" width="164" height="74" rx="14" fill="#1e293b" stroke="#334155" stroke-width="1.5"/>
                <circle cx="216" cy="139" r="16" fill="#f59e0b" fill-opacity="0.2"/>
                <path d="M216 131L218.5 136.5L224 137.2L220 141.2L221 147L216 144.2L211 147L212 141.2L208 137.2L213.5 136.5L216 131Z" fill="#fbbf24"/>
                <rect x="244" y="126" width="76" height="9" rx="4.5" fill="#f8fafc"/>
                <rect x="244" y="143" width="62" height="7" rx="3.5" fill="#94a3b8"/>
              </svg>
            </div>

            <!-- Quick Preview Metrics -->
            <div class="flex items-center justify-between gap-4 pt-2">
              <div>
                <p class="text-xs text-slate-400">Ready to personalize?</p>
                <p class="text-sm font-semibold text-white">Test your own brand &amp; colors live</p>
              </div>
              <button onclick="toggleCustomizerDrawer(true)" class="px-4 py-2 rounded-xl bg-brand-primary hover:bg-brand-hover text-white text-xs font-semibold transition-colors cursor-pointer shrink-0">
                Open Customizer
              </button>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- Main Interactive Catalog Section -->
  <section id="catalog" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20">
    
    <!-- Section Header & Mobile Search -->
    <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-8">
      <div>
        <span class="text-xs font-bold uppercase tracking-wider text-brand-primary">Storefront Catalog</span>
        <h2 class="font-display text-2xl sm:text-3xl lg:text-4xl font-extrabold text-slate-900 mt-1">
          Explore Products &amp; Services
        </h2>
        <p id="catalog-mode-subtitle" class="text-sm sm:text-base text-slate-600 mt-1.5">
          Showing our complete hybrid catalog of physical goods, digital toolkits, and advisory services.
        </p>
      </div>

      <!-- Mobile/Tablet Search Bar -->
      <div class="relative w-full md:w-72">
        <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
        <input 
          type="text" 
          id="catalog-search-input"
          placeholder="Filter by keyword..." 
          class="w-full pl-10 pr-9 py-2.5 bg-white border border-slate-200 focus:border-brand-primary rounded-xl text-sm text-slate-800 placeholder-slate-400 shadow-2xs outline-none transition-all"
        />
        <button id="clear-search-btn" onclick="clearSearch()" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 text-xs cursor-pointer">
          <i class="fa-solid fa-circle-xmark"></i>
        </button>
      </div>
    </div>

    <!-- Filter Pills & Sort Controls Bar -->
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 mb-8 border-b border-slate-200/80">
      <!-- Category Pills -->
      <div id="category-filters" class="flex items-center gap-2 overflow-x-auto pb-1 sm:pb-0 no-scrollbar">
        <button data-category="all" class="filter-pill active px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all cursor-pointer shrink-0 bg-slate-900 text-white">
          All Offerings
        </button>
        <button data-category="product" class="filter-pill px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all cursor-pointer shrink-0 bg-white text-slate-600 border border-slate-200 hover:border-slate-300">
          Products
        </button>
        <button data-category="service" class="filter-pill px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all cursor-pointer shrink-0 bg-white text-slate-600 border border-slate-200 hover:border-slate-300">
          Services
        </button>
        <button data-category="bundle" class="filter-pill px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all cursor-pointer shrink-0 bg-white text-slate-600 border border-slate-200 hover:border-slate-300">
          Bundles
        </button>
        <button data-category="bestseller" class="filter-pill px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all cursor-pointer shrink-0 bg-white text-slate-600 border border-slate-200 hover:border-slate-300">
          <i class="fa-solid fa-fire text-amber-500 mr-1"></i> Best Sellers
        </button>
      </div>

      <!-- Results Count & Sort Dropdown -->
      <div class="flex items-center justify-between sm:justify-end gap-3 shrink-0">
        <span id="catalog-count" class="text-xs font-medium text-slate-500">Showing 8 items</span>
        <select id="sort-select" class="px-3.5 py-2 bg-white border border-slate-200 rounded-xl text-xs sm:text-sm font-medium text-slate-700 outline-none focus:border-brand-primary cursor-pointer">
          <option value="featured">Sort: Featured</option>
          <option value="price-asc">Price: Low to High</option>
          <option value="price-desc">Price: High to Low</option>
          <option value="rating">Top Rated</option>
        </select>
      </div>
    </div>

    <!-- Responsive Product/Service Grid -->
    <div id="catalog-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
      <!-- Cards dynamically injected via JavaScript -->
    </div>

    <!-- Empty Search State -->
    <div id="catalog-empty-state" class="hidden text-center py-16 px-4 bg-white rounded-3xl border border-slate-200/80">
      <div class="w-14 h-14 rounded-2xl bg-slate-100 text-slate-400 flex items-center justify-center mx-auto mb-4 text-xl">
        <i class="fa-solid fa-magnifying-glass"></i>
      </div>
      <h3 class="font-display text-lg font-bold text-slate-900">No matching products or services</h3>
      <p class="text-sm text-slate-500 max-w-md mx-auto mt-1">Try adjusting your search keywords or clearing active category filters.</p>
      <button onclick="resetAllFilters()" class="mt-5 px-5 py-2.5 rounded-xl bg-brand-primary hover:bg-brand-hover text-white text-sm font-semibold transition-colors cursor-pointer">
        Reset Filters
      </button>
    </div>
  </section>

  <!-- How It Works Section -->
  <section id="how-it-works" class="bg-white border-y border-slate-200/80 py-14 sm:py-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-2xl mx-auto mb-12">
        <span class="text-xs font-bold uppercase tracking-wider text-brand-primary">Simple &amp; Transparent</span>
        <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">How Ordering &amp; Booking Works</h2>
        <p class="text-sm sm:text-base text-slate-600 mt-2">Whether you are purchasing physical goods, digital downloads, or scheduling a session, our workflow is seamless.</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <!-- Step 1 -->
        <div class="p-6 sm:p-8 rounded-2xl bg-slate-50 border border-slate-200/60 relative">
          <span class="inline-flex items-center justify-center w-10 h-10 rounded-xl bg-brand-primary text-white font-display font-bold text-base mb-5">1</span>
          <h3 class="font-display text-lg font-bold text-slate-900">Select Products or Tiers</h3>
          <p class="text-sm text-slate-600 mt-2 leading-relaxed">Browse our catalog, inspect deliverables in Quick View, and customize package tiers, sizes, or quantities to match your goals.</p>
        </div>
        <!-- Step 2 -->
        <div class="p-6 sm:p-8 rounded-2xl bg-slate-50 border border-slate-200/60 relative">
          <span class="inline-flex items-center justify-center w-10 h-10 rounded-xl bg-brand-primary text-white font-display font-bold text-base mb-5">2</span>
          <h3 class="font-display text-lg font-bold text-slate-900">Streamlined Checkout</h3>
          <p class="text-sm text-slate-600 mt-2 leading-relaxed">Review your cart, apply promo codes like <code class="text-xs bg-white px-1.5 py-0.5 rounded border border-slate-200 font-semibold">WELCOME10</code>, and complete shipping or scheduling details in seconds.</p>
        </div>
        <!-- Step 3 -->
        <div class="p-6 sm:p-8 rounded-2xl bg-slate-50 border border-slate-200/60 relative">
          <span class="inline-flex items-center justify-center w-10 h-10 rounded-xl bg-brand-primary text-white font-display font-bold text-base mb-5">3</span>
          <h3 class="font-display text-lg font-bold text-slate-900">Instant Confirmation &amp; Delivery</h3>
          <p class="text-sm text-slate-600 mt-2 leading-relaxed">Receive an immediate order receipt with tracking numbers, instant digital download links, or calendar invites for booked services.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Customer Testimonials Section -->
  <section id="reviews" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20">
    <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-10">
      <div>
        <span class="text-xs font-bold uppercase tracking-wider text-brand-primary">Social Proof</span>
        <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">Trusted by Clients &amp; Customers</h2>
      </div>
      <div class="inline-flex items-center gap-2 bg-white px-4 py-2 rounded-full border border-slate-200 text-xs sm:text-sm font-semibold text-slate-700">
        <span class="text-amber-400"><i class="fa-solid fa-star"></i> 4.95</span>
        <span class="text-slate-300">|</span>
        <span>Based on 340+ verified orders</span>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
      <!-- Testimonial 1 -->
      <div class="bg-white p-6 sm:p-7 rounded-2xl border border-slate-200/80 shadow-2xs flex flex-col justify-between">
        <div>
          <div class="flex items-center gap-1 text-amber-400 text-xs mb-4">
            <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
          </div>
          <p class="text-sm text-slate-700 leading-relaxed">
            "The Strategy Audit &amp; Roadmap session paid for itself within a week. Booking was effortless and the follow-up deliverables were crystal clear."
          </p>
        </div>
        <div class="flex items-center gap-3 mt-6 pt-4 border-t border-slate-100">
          <div class="w-10 h-10 rounded-full bg-brand-soft text-brand-primary font-display font-bold text-sm flex items-center justify-center">ER</div>
          <div>
            <p class="text-sm font-bold text-slate-900">Elena Rostova</p>
            <p class="text-xs text-slate-500">Founder, Northstar Studio</p>
          </div>
        </div>
      </div>

      <!-- Testimonial 2 -->
      <div class="bg-white p-6 sm:p-7 rounded-2xl border border-slate-200/80 shadow-2xs flex flex-col justify-between">
        <div>
          <div class="flex items-center gap-1 text-amber-400 text-xs mb-4">
            <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
          </div>
          <p class="text-sm text-slate-700 leading-relaxed">
            "Ordered the Modular Desk Organizer along with the Digital Operations Playbook. Fast shipping, zero friction checkout, and exceptional build quality."
          </p>
        </div>
        <div class="flex items-center gap-3 mt-6 pt-4 border-t border-slate-100">
          <div class="w-10 h-10 rounded-full bg-emerald-50 text-emerald-700 font-display font-bold text-sm flex items-center justify-center">MC</div>
          <div>
            <p class="text-sm font-bold text-slate-900">Marcus Vance</p>
            <p class="text-xs text-slate-500">Operations Lead, Kinetix</p>
          </div>
        </div>
      </div>

      <!-- Testimonial 3 -->
      <div class="bg-white p-6 sm:p-7 rounded-2xl border border-slate-200/80 shadow-2xs flex flex-col justify-between">
        <div>
          <div class="flex items-center gap-1 text-amber-400 text-xs mb-4">
            <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
          </div>
          <p class="text-sm text-slate-700 leading-relaxed">
            "The Complete Launch Bundle saved our team dozens of hours. Having both physical templates and live consulting in one storefront is a game changer."
          </p>
        </div>
        <div class="flex items-center gap-3 mt-6 pt-4 border-t border-slate-100">
          <div class="w-10 h-10 rounded-full bg-amber-50 text-amber-700 font-display font-bold text-sm flex items-center justify-center">SP</div>
          <div>
            <p class="text-sm font-bold text-slate-900">Sophia Patel</p>
            <p class="text-xs text-slate-500">Creative Director</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- FAQ Accordion Section -->
  <section id="faq" class="bg-white border-t border-slate-200/80 py-14 sm:py-20">
    <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-10">
        <span class="text-xs font-bold uppercase tracking-wider text-brand-primary">Got Questions?</span>
        <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">Frequently Asked Questions</h2>
      </div>

      <div id="faq-list" class="space-y-3">
        <!-- FAQ Items rendered via JS for clean accordion toggle -->
      </div>
    </div>
  </section>

  <!-- Multi-Column Footer -->
  <footer class="bg-slate-950 text-slate-300 pt-14 pb-24 md:pb-14">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-10 pb-12 border-b border-slate-800">
        
        <!-- Brand Column -->
        <div class="lg:col-span-4 space-y-4">
          <div class="flex items-center gap-3">
            <div class="w-9 h-9 rounded-xl bg-brand-primary text-white flex items-center justify-center">
              <i class="fa-solid fa-layer-group"></i>
            </div>
            <span id="footer-brand-name" class="font-display font-extrabold text-xl text-white">Atelier &amp; Co.</span>
          </div>
          <p id="footer-brand-desc" class="text-sm text-slate-400 leading-relaxed">
            Modern e-commerce storefront crafted for high-converting product sales, digital downloads, and professional client bookings.
          </p>
          <div class="flex items-center gap-3 pt-1">
            <a href="#catalog" aria-label="Instagram" class="w-9 h-9 rounded-lg bg-slate-900 hover:bg-slate-800 flex items-center justify-center text-slate-400 hover:text-white transition-colors"><i class="fa-brands fa-instagram"></i></a>
            <a href="#catalog" aria-label="LinkedIn" class="w-9 h-9 rounded-lg bg-slate-900 hover:bg-slate-800 flex items-center justify-center text-slate-400 hover:text-white transition-colors"><i class="fa-brands fa-linkedin-in"></i></a>
            <a href="#catalog" aria-label="X Twitter" class="w-9 h-9 rounded-lg bg-slate-900 hover:bg-slate-800 flex items-center justify-center text-slate-400 hover:text-white transition-colors"><i class="fa-brands fa-x-twitter"></i></a>
          </div>
        </div>

        <!-- Links Column 1 -->
        <div class="lg:col-span-2 space-y-3">
          <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider">Storefront</h4>
          <ul class="space-y-2.5 text-sm text-slate-400">
            <li><a href="#catalog" onclick="filterByCategory('all')" class="hover:text-white transition-colors">All Offerings</a></li>
            <li><a href="#catalog" onclick="filterByCategory('product')" class="hover:text-white transition-colors">Physical &amp; Digital</a></li>
            <li><a href="#catalog" onclick="filterByCategory('service')" class="hover:text-white transition-colors">Client Services</a></li>
            <li><a href="#catalog" onclick="filterByCategory('bundle')" class="hover:text-white transition-colors">Value Bundles</a></li>
          </ul>
        </div>

        <!-- Links Column 2 -->
        <div class="lg:col-span-2 space-y-3">
          <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider">Support</h4>
          <ul class="space-y-2.5 text-sm text-slate-400">
            <li><a href="#how-it-works" class="hover:text-white transition-colors">How It Works</a></li>
            <li><a href="#faq" class="hover:text-white transition-colors">Shipping &amp; Booking</a></li>
            <li><a href="#faq" class="hover:text-white transition-colors">Returns &amp; Refunds</a></li>
            <li><button onclick="toggleCustomizerDrawer(true)" class="hover:text-white transition-colors cursor-pointer text-left">Brand Customizer</button></li>
          </ul>
        </div>

        <!-- Newsletter Column -->
        <div class="lg:col-span-4 space-y-3">
          <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider">Stay Updated</h4>
          <p class="text-sm text-slate-400">Get notified about new product drops, seasonal service slots, and exclusive subscriber offers.</p>
          <form onsubmit="handleNewsletterSubmit(event)" class="flex gap-2 pt-1">
            <input 
              type="email" 
              required
              placeholder="you@company.com" 
              class="w-full px-4 py-2.5 rounded-xl bg-slate-900 border border-slate-800 focus:border-brand-primary text-sm text-white placeholder-slate-500 outline-none"
            />
            <button type="submit" class="px-5 py-2.5 rounded-xl bg-brand-primary hover:bg-brand-hover text-white font-semibold text-sm transition-colors cursor-pointer shrink-0">
              Join
            </button>
          </form>
        </div>

      </div>

      <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
        <p>&copy; 2026 <span id="copyright-brand-name">Atelier &amp; Co.</span> All rights reserved.</p>
        <div class="flex items-center gap-6">
          <span>Privacy Policy</span>
          <span>Terms of Service</span>
          <span>hello@yourbusiness.com</span>
        </div>
      </div>
    </div>
  </footer>

  <!-- Mobile Sticky Bottom Quick-Bar -->
  <div class="fixed bottom-0 inset-x-0 z-30 md:hidden bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-2.5 flex items-center justify-between gap-3 shadow-lg">
    <button onclick="toggleCustomizerDrawer(true)" class="flex-1 py-2.5 px-3 rounded-xl border border-slate-200 bg-slate-50 text-slate-800 text-xs font-semibold flex items-center justify-center gap-2 cursor-pointer">
      <i class="fa-solid fa-sliders text-brand-primary"></i>
      <span>Customize Brand</span>
    </button>
    <button onclick="toggleCartDrawer(true)" class="flex-1 py-2.5 px-3 rounded-xl bg-slate-900 text-white text-xs font-semibold flex items-center justify-center gap-2 cursor-pointer">
      <i class="fa-solid fa-bag-shopping"></i>
      <span>View Cart (<span id="mobile-cart-badge">0</span>)</span>
    </button>
  </div>

  <!-- =====================================================================
       1. LIVE BRAND CUSTOMIZER DRAWER (Slide-Over)
  ====================================================================== -->
  <div id="customizer-overlay" onclick="toggleCustomizerDrawer(false)" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden transition-opacity"></div>
  <aside id="customizer-drawer" class="fixed top-0 right-0 h-full w-full max-w-md bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="p-6 border-b border-slate-200 flex items-center justify-between">
      <div>
        <span class="text-[11px] font-bold uppercase tracking-wider text-brand-primary">Live Preview Studio</span>
        <h3 class="font-display text-lg font-extrabold text-slate-900">Customize Storefront</h3>
      </div>
      <button onclick="toggleCustomizerDrawer(false)" class="w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center cursor-pointer">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div class="p-6 overflow-y-auto flex-1 space-y-6">
      <!-- Business Name -->
      <div>
        <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">Business / Brand Name</label>
        <input 
          type="text" 
          id="custom-brand-input" 
          value="Atelier & Co."
          oninput="updateBrandSettings()"
          class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:border-brand-primary text-sm font-medium outline-none"
        />
      </div>

      <!-- Hero Headline -->
      <div>
        <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">Hero Headline</label>
        <textarea 
          id="custom-headline-input" 
          rows="2"
          oninput="updateBrandSettings()"
          class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:border-brand-primary text-sm font-medium outline-none"
        >Thoughtfully crafted essentials &amp; strategy for modern teams.</textarea>
      </div>

      <!-- Tagline -->
      <div>
        <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">Storefront Tagline</label>
        <textarea 
          id="custom-tagline-input" 
          rows="3"
          oninput="updateBrandSettings()"
          class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:border-brand-primary text-sm text-slate-600 outline-none"
        >Explore our signature collection of physical tools, digital frameworks, and 1-on-1 advisory sessions—built to elevate your everyday workflow with transparent pricing and instant booking.</textarea>
      </div>

      <!-- Color Theme Selector -->
      <div>
        <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2.5">Brand Color Palette</label>
        <div class="grid grid-cols-2 gap-2.5">
          <button type="button" onclick="applyTheme('cobalt')" class="theme-btn flex items-center gap-2.5 p-3 rounded-xl border-2 border-blue-600 bg-blue-50/50 text-left cursor-pointer" data-theme="cobalt">
            <span class="w-5 h-5 rounded-full bg-blue-700 shrink-0"></span>
            <span class="text-xs font-bold text-slate-800">Slate &amp; Cobalt</span>
          </button>
          <button type="button" onclick="applyTheme('forest')" class="theme-btn flex items-center gap-2.5 p-3 rounded-xl border border-slate-200 hover:border-slate-300 text-left cursor-pointer" data-theme="forest">
            <span class="w-5 h-5 rounded-full bg-emerald-700 shrink-0"></span>
            <span class="text-xs font-bold text-slate-800">Forest &amp; Sand</span>
          </button>
          <button type="button" onclick="applyTheme('obsidian')" class="theme-btn flex items-center gap-2.5 p-3 rounded-xl border border-slate-200 hover:border-slate-300 text-left cursor-pointer" data-theme="obsidian">
            <span class="w-5 h-5 rounded-full bg-amber-600 shrink-0"></span>
            <span class="text-xs font-bold text-slate-800">Obsidian &amp; Amber</span>
          </button>
          <button type="button" onclick="applyTheme('terracotta')" class="theme-btn flex items-center gap-2.5 p-3 rounded-xl border border-slate-200 hover:border-slate-300 text-left cursor-pointer" data-theme="terracotta">
            <span class="w-5 h-5 rounded-full bg-rose-700 shrink-0"></span>
            <span class="text-xs font-bold text-slate-800">Terracotta &amp; Cream</span>
          </button>
        </div>
      </div>

      <!-- Offering Mode Selector -->
      <div>
        <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2.5">Business Offering Mode</label>
        <div class="grid grid-cols-3 gap-2">
          <button type="button" onclick="setOfferingMode('hybrid')" class="mode-btn py-2.5 px-3 rounded-xl border-2 border-slate-900 bg-slate-900 text-white text-xs font-bold cursor-pointer" data-mode="hybrid">
            Hybrid (Both)
          </button>
          <button type="button" onclick="setOfferingMode('products')" class="mode-btn py-2.5 px-3 rounded-xl border border-slate-200 bg-white text-slate-700 text-xs font-bold cursor-pointer" data-mode="products">
            Products Only
          </button>
          <button type="button" onclick="setOfferingMode('services')" class="mode-btn py-2.5 px-3 rounded-xl border border-slate-200 bg-white text-slate-700 text-xs font-bold cursor-pointer" data-mode="services">
            Services Only
          </button>
        </div>
        <p class="text-[11px] text-slate-500 mt-2">Automatically adapts catalog visibility and badges to match your business model.</p>
      </div>
    </div>

    <div class="p-5 border-t border-slate-200 bg-slate-50 flex items-center justify-between gap-3">
      <button onclick="resetCustomizer()" class="px-4 py-2.5 rounded-xl border border-slate-300 bg-white hover:bg-slate-100 text-xs font-semibold text-slate-700 cursor-pointer">
        Reset Default
      </button>
      <button onclick="toggleCustomizerDrawer(false)" class="flex-1 py-2.5 px-5 rounded-xl bg-brand-primary hover:bg-brand-hover text-white text-xs sm:text-sm font-semibold cursor-pointer">
        Done &amp; Preview Store
      </button>
    </div>
  </aside>

  <!-- =====================================================================
       2. QUICK VIEW PRODUCT / SERVICE MODAL
  ====================================================================== -->
  <div id="quickview-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-xs">
    <div class="bg-white rounded-3xl max-w-2xl w-full overflow-hidden shadow-2xl border border-slate-200 animate-card max-h-[90vh] flex flex-col">
      <!-- Modal Header -->
      <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between">
        <span id="qv-category-badge" class="px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider bg-brand-soft text-brand-primary">Product</span>
        <button onclick="closeQuickView()" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center cursor-pointer">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <!-- Modal Body -->
      <div class="p-6 sm:p-8 overflow-y-auto grid grid-cols-1 md:grid-cols-12 gap-6 items-start">
        <!-- Left Artwork -->
        <div id="qv-artwork" class="md:col-span-5 rounded-2xl p-6 flex items-center justify-center bg-slate-100 aspect-square">
          <!-- Vector SVG injected here -->
        </div>

        <!-- Right Details -->
        <div class="md:col-span-7 space-y-4">
          <div class="flex items-center gap-2 text-xs font-semibold text-amber-500">
            <i class="fa-solid fa-star"></i>
            <span id="qv-rating" class="text-slate-800">4.9</span>
            <span id="qv-reviews" class="text-slate-400">(128 reviews)</span>
          </div>

          <h3 id="qv-title" class="font-display text-2xl font-extrabold text-slate-900 leading-tight">Item Title</h3>
          <p id="qv-price" class="font-display text-2xl font-bold text-brand-primary">$0.00</p>
          <p id="qv-description" class="text-sm text-slate-600 leading-relaxed">Full item description goes here.</p>

          <!-- Key Deliverables / Specs -->
          <div class="pt-2">
            <p class="text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">What's Included</p>
            <ul id="qv-features" class="space-y-1.5 text-xs sm:text-sm text-slate-600">
              <!-- Bullet list injected via JS -->
            </ul>
          </div>

          <!-- Selectable Tier / Option -->
          <div class="pt-2">
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">Select Option / Package</label>
            <div id="qv-options" class="flex flex-wrap gap-2">
              <!-- Option pills injected via JS -->
            </div>
          </div>

          <!-- Quantity & Add to Cart -->
          <div class="pt-4 flex items-center gap-3">
            <div class="flex items-center border border-slate-200 rounded-xl bg-slate-50">
              <button type="button" onclick="adjustQuickViewQty(-1)" class="w-10 h-11 text-slate-600 hover:text-slate-900 font-bold cursor-pointer">-</button>
              <span id="qv-qty" class="w-8 text-center text-sm font-bold text-slate-900">1</span>
              <button type="button" onclick="adjustQuickViewQty(1)" class="w-10 h-11 text-slate-600 hover:text-slate-900 font-bold cursor-pointer">+</button>
            </div>
            <button id="qv-add-btn" class="flex-1 py-3 px-5 rounded-xl bg-brand-primary hover:bg-brand-hover text-white font-semibold text-sm shadow-sm transition-all cursor-pointer flex items-center justify-center gap-2">
              <i class="fa-solid fa-bag-shopping"></i>
              <span>Add to Cart</span>
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       3. SLIDE-OVER SHOPPING CART DRAWER
  ====================================================================== -->
  <div id="cart-overlay" onclick="toggleCartDrawer(false)" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden transition-opacity"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-full max-w-md bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <!-- Cart Header -->
    <div class="p-6 border-b border-slate-200 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <i class="fa-solid fa-bag-shopping text-brand-primary text-lg"></i>
        <h3 class="font-display text-lg font-extrabold text-slate-900">Your Cart</h3>
        <span id="drawer-cart-count" class="px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-700 text-xs font-bold">0</span>
      </div>
      <button onclick="toggleCartDrawer(false)" class="w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center cursor-pointer">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <!-- Cart Items Scrollable Area -->
    <div id="cart-items-container" class="flex-1 overflow-y-auto p-6 space-y-4">
      <!-- Cart items injected via JS -->
    </div>

    <!-- Empty Cart State -->
    <div id="cart-empty-state" class="flex-1 flex flex-col items-center justify-center p-8 text-center">
      <div class="w-16 h-16 rounded-2xl bg-slate-100 text-slate-400 flex items-center justify-center text-2xl mb-4">
        <i class="fa-solid fa-cart-shopping"></i>
      </div>
      <h4 class="font-display text-lg font-bold text-slate-900">Your cart is empty</h4>
      <p class="text-sm text-slate-500 mt-1 max-w-xs">Explore our products, digital toolkits, and advisory services to get started.</p>
      <button onclick="toggleCartDrawer(false)" class="mt-6 px-6 py-2.5 rounded-xl bg-brand-primary hover:bg-brand-hover text-white text-sm font-semibold cursor-pointer">
        Browse Catalog
      </button>
    </div>

    <!-- Cart Summary & Promo Footer -->
    <div id="cart-footer" class="p-6 border-t border-slate-200 bg-slate-50 space-y-4 hidden">
      <!-- Promo Code Input -->
      <div>
        <div class="flex gap-2">
          <input 
            type="text" 
            id="promo-code-input" 
            placeholder="Promo code (try WELCOME10)" 
            class="flex-1 px-3.5 py-2 bg-white border border-slate-200 rounded-xl text-xs sm:text-sm uppercase font-medium outline-none focus:border-brand-primary"
          />
          <button onclick="applyPromoCode()" class="px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold cursor-pointer">
            Apply
          </button>
        </div>
        <p id="promo-feedback" class="text-xs mt-1.5 hidden"></p>
      </div>

      <!-- Cost Breakdown -->
      <div class="space-y-1.5 text-sm border-t border-slate-200/80 pt-3">
        <div class="flex justify-between text-slate-600">
          <span>Subtotal</span>
          <span id="cart-subtotal" class="font-semibold text-slate-900">$0.00</span>
        </div>
        <div id="cart-discount-row" class="flex justify-between text-emerald-600 hidden">
          <span>Discount (10% OFF)</span>
          <span id="cart-discount">-$0.00</span>
        </div>
        <div class="flex justify-between text-slate-600">
          <span>Shipping &amp; Processing</span>
          <span id="cart-shipping" class="font-medium text-slate-800">Free</span>
        </div>
        <div class="flex justify-between text-slate-600">
          <span>Estimated Tax (8%)</span>
          <span id="cart-tax">$0.00</span>
        </div>
        <div class="flex justify-between text-base font-display font-extrabold text-slate-900 pt-2 border-t border-slate-200">
          <span>Total</span>
          <span id="cart-total">$0.00</span>
        </div>
      </div>

      <button onclick="openCheckoutModal()" class="w-full py-3.5 px-6 rounded-xl bg-brand-primary hover:bg-brand-hover text-white font-semibold text-sm sm:text-base shadow-md transition-all cursor-pointer flex items-center justify-center gap-2">
        <span>Proceed to Checkout</span>
        <i class="fa-solid fa-lock text-xs"></i>
      </button>
    </div>
  </aside>

  <!-- =====================================================================
       4. FRICTIONLESS CHECKOUT & RECEIPT MODAL
  ====================================================================== -->
  <div id="checkout-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/65 backdrop-blur-xs">
    <div class="bg-white rounded-3xl max-w-3xl w-full overflow-hidden shadow-2xl border border-slate-200 max-h-[92vh] flex flex-col">
      
      <!-- Modal Top Bar -->
      <div class="px-6 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50">
        <div class="flex items-center gap-2">
          <i class="fa-solid fa-shield-check text-emerald-600"></i>
          <h3 id="checkout-modal-title" class="font-display font-extrabold text-slate-900 text-base sm:text-lg">Express Checkout</h3>
        </div>
        <button onclick="closeCheckoutModal()" class="w-8 h-8 rounded-full bg-white border border-slate-200 hover:bg-slate-100 text-slate-600 flex items-center justify-center cursor-pointer">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <!-- Checkout Form View -->
      <form id="checkout-form" onsubmit="submitOrder(event)" class="p-6 sm:p-8 overflow-y-auto grid grid-cols-1 md:grid-cols-12 gap-8">
        <!-- Left Customer & Payment Fields -->
        <div class="md:col-span-7 space-y-5">
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-brand-primary mb-3">1. Contact Information</h4>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Full Name *</label>
                <input type="text" id="chk-name" required placeholder="Alex Morgan" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:border-brand-primary text-sm outline-none" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Email Address *</label>
                <input type="email" id="chk-email" required placeholder="alex@company.com" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:border-brand-primary text-sm outline-none" />
              </div>
            </div>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-brand-primary mb-3">2. Delivery / Scheduling Details</h4>
            <div class="space-y-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Shipping Address or Company Name *</label>
                <input type="text" id="chk-address" required placeholder="742 Evergreen Terrace, Suite 200" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:border-brand-primary text-sm outline-none" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Preferred Kickoff Date / Delivery Note (Optional)</label>
                <input type="text" id="chk-notes" placeholder="e.g., Next Tuesday morning or leave at front desk" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:border-brand-primary text-sm outline-none" />
              </div>
            </div>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-brand-primary mb-3">3. Payment Method</h4>
            <div class="p-4 rounded-2xl border border-slate-200 bg-slate-50/70 space-y-3">
              <div class="flex items-center justify-between">
                <span class="text-xs font-bold text-slate-800 flex items-center gap-2">
                  <i class="fa-regular fa-credit-card text-brand-primary"></i> Credit / Debit Card
                </span>
                <div class="flex gap-1.5 text-slate-400 text-base">
                  <i class="fa-brands fa-cc-visa"></i>
                  <i class="fa-brands fa-cc-mastercard"></i>
                  <i class="fa-brands fa-cc-amex"></i>
                </div>
              </div>
              <input type="text" required value="4532 •••• •••• 8842" class="w-full px-3.5 py-2 bg-white rounded-xl border border-slate-200 text-sm font-mono text-slate-700 outline-none" />
              <div class="grid grid-cols-2 gap-3">
                <input type="text" required value="09 / 29" class="w-full px-3.5 py-2 bg-white rounded-xl border border-slate-200 text-sm font-mono text-slate-700 outline-none" />
                <input type="text" required value="842" class="w-full px-3.5 py-2 bg-white rounded-xl border border-slate-200 text-sm font-mono text-slate-700 outline-none" />
              </div>
            </div>
          </div>
        </div>

        <!-- Right Order Summary -->
        <div class="md:col-span-5 bg-slate-50 p-5 rounded-2xl border border-slate-200/80 flex flex-col justify-between space-y-5">
          <div>
            <h4 class="font-display font-bold text-slate-900 text-sm mb-3">Order Summary</h4>
            <div id="checkout-summary-items" class="space-y-2.5 max-h-48 overflow-y-auto pr-1 text-xs">
              <!-- Summary items injected via JS -->
            </div>
          </div>

          <div class="space-y-2 border-t border-slate-200 pt-3 text-xs sm:text-sm">
            <div class="flex justify-between text-slate-600">
              <span>Subtotal</span>
              <span id="chk-subtotal" class="font-semibold">$0.00</span>
            </div>
            <div id="chk-discount-row" class="flex justify-between text-emerald-600 hidden">
              <span>Promo Discount</span>
              <span id="chk-discount">-$0.00</span>
            </div>
            <div class="flex justify-between text-slate-600">
              <span>Tax (8%)</span>
              <span id="chk-tax">$0.00</span>
            </div>
            <div class="flex justify-between text-base font-display font-extrabold text-slate-900 pt-2 border-t border-slate-200">
              <span>Amount Due</span>
              <span id="chk-total">$0.00</span>
            </div>

            <button type="submit" class="w-full mt-4 py-3.5 px-5 rounded-xl bg-brand-primary hover:bg-brand-hover text-white font-semibold text-sm shadow-md transition-all cursor-pointer">
              Complete Purchase
            </button>
            <p class="text-[11px] text-center text-slate-400 pt-1">
              <i class="fa-solid fa-lock mr-1"></i> Instant digital receipt &amp; confirmation
            </p>
          </div>
        </div>
      </form>

      <!-- Order Confirmation Receipt View (Hidden until submitted) -->
      <div id="checkout-receipt" class="hidden p-8 sm:p-10 text-center overflow-y-auto space-y-6">
        <div class="w-16 h-16 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-3xl mx-auto">
          <i class="fa-solid fa-check"></i>
        </div>
        <div>
          <span class="px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 text-xs font-bold uppercase tracking-wider">Order Confirmed</span>
          <h3 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900 mt-2">Thank you for your order!</h3>
          <p class="text-sm text-slate-600 mt-1">We've sent a confirmation receipt and fulfillment details to <strong id="receipt-email" class="text-slate-900">customer@example.com</strong>.</p>
        </div>

        <div class="max-w-md mx-auto bg-slate-50 rounded-2xl p-5 border border-slate-200 text-left space-y-2.5 text-xs sm:text-sm">
          <div class="flex justify-between">
            <span class="text-slate-500">Order Reference</span>
            <span id="receipt-order-id" class="font-mono font-bold text-slate-900">#ORD-84920</span>
          </div>
          <div class="flex justify-between">
            <span class="text-slate-500">Customer</span>
            <span id="receipt-name" class="font-semibold text-slate-900">Alex Morgan</span>
          </div>
          <div class="flex justify-between">
            <span class="text-slate-500">Total Paid</span>
            <span id="receipt-total" class="font-bold text-brand-primary">$0.00</span>
          </div>
        </div>

        <div class="pt-2">
          <button onclick="closeCheckoutModal()" class="px-8 py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold cursor-pointer">
            Continue Shopping
          </button>
        </div>
      </div>

    </div>
  </div>

  <!-- =====================================================================
       JAVASCRIPT APPLICATION LOGIC
  ====================================================================== -->
  <script>
    // ---------------------------------------------------------------------
    // 1. CATALOG DATA (Products, Services, Bundles)
    // ---------------------------------------------------------------------
    const CATALOG_ITEMS = [
      {
        id: 'srv-strategy-audit',
        title: '1-on-1 Strategy & Growth Audit',
        type: 'service',
        categoryLabel: 'Advisory Service',
        bestseller: true,
        price: 195,
        rating: 5.0,
        reviews: 84,
        shortDesc: '90-minute live deep-dive session with a custom 30-day execution roadmap.',
        fullDesc: 'A comprehensive 1-on-1 working session tailored to your business bottlenecks. We audit your current positioning, conversion funnel, and operational workflows, delivering a prioritized action plan within 24 hours.',
        features: [
          '90-minute live video strategy session',
          'Recorded call + annotated executive summary',
          'Custom 30-day implementation checklist',
          '7 days of async follow-up Q&A support'
        ],
        options: ['Single Session ($195)', '2-Session Sprint (+$150)'],
        optionPriceOffsets: [0, 150],
        accentBg: 'bg-blue-50',
        svg: `<svg viewBox="0 0 120 120" class="w-24 h-24" fill="none"><rect x="18" y="24" width="84" height="60" rx="12" fill="var(--brand-primary)" fill-opacity="0.14" stroke="var(--brand-primary)" stroke-width="3"/><circle cx="46" cy="52" r="10" fill="var(--brand-primary)"/><path d="M64 46H88M64 58H80" stroke="var(--brand-primary)" stroke-width="3" stroke-linecap="round"/><path d="M40 96H80" stroke="var(--brand-primary)" stroke-width="3" stroke-linecap="round"/></svg>`
      },
      {
        id: 'prd-desk-organizer',
        title: 'Architectural Desk Organizer Set',
        type: 'product',
        categoryLabel: 'Physical Product',
        bestseller: true,
        price: 88,
        rating: 4.9,
        reviews: 142,
        shortDesc: 'Precision-milled anodized aluminum modular tray system for focused workspaces.',
        fullDesc: 'Crafted from solid aerospace-grade aluminum with a bead-blasted matte finish and cork base padding. Keeps daily notebooks, pens, and tech accessories effortlessly arranged.',
        features: [
          'Solid CNC-machined anodized aluminum',
          'Non-slip natural Portuguese cork underside',
          'Includes 3 interlocking modular trays',
          'Ships worldwide in plastic-free packaging'
        ],
        options: ['Matte Slate', 'Warm Silver', 'Obsidian Black'],
        optionPriceOffsets: [0, 0, 0],
        accentBg: 'bg-slate-100',
        svg: `<svg viewBox="0 0 120 120" class="w-24 h-24" fill="none"><rect x="20" y="34" width="80" height="52" rx="10" fill="#334155"/><rect x="28" y="42" width="38" height="36" rx="6" fill="#64748b"/><rect x="72" y="42" width="20" height="16" rx="4" fill="var(--brand-primary)"/><rect x="72" y="62" width="20" height="16" rx="4" fill="#94a3b8"/></svg>`
      },
      {
        id: 'prd-ops-playbook',
        title: 'Modern Operations & SOP Playbook',
        type: 'product',
        categoryLabel: 'Digital Toolkit',
        bestseller: true,
        price: 64,
        rating: 4.9,
        reviews: 215,
        shortDesc: '45+ plug-and-play Notion & spreadsheet templates to systematize client delivery.',
        fullDesc: 'Eliminate repetitive manual work with our battle-tested operating system. Includes client onboarding portals, financial trackers, project timelines, and hiring scorecards.',
        features: [
          'Instant digital download (Notion + Excel/Sheets)',
          '45+ customizable SOP & workflow templates',
          'Step-by-step video walkthrough library',
          'Lifetime free updates included'
        ],
        options: ['Solo Creator License', 'Team License (Up to 15 seats)'],
        optionPriceOffsets: [0, 45],
        accentBg: 'bg-sky-50',
        svg: `<svg viewBox="0 0 120 120" class="w-24 h-24" fill="none"><rect x="28" y="18" width="64" height="84" rx="10" fill="white" stroke="var(--brand-primary)" stroke-width="3"/><rect x="40" y="34" width="40" height="8" rx="4" fill="var(--brand-primary)"/><rect x="40" y="50" width="32" height="6" rx="3" fill="#94a3b8"/><rect x="40" y="62" width="36" height="6" rx="3" fill="#94a3b8"/><circle cx="76" cy="82" r="10" fill="#10b981"/><path d="M72 82L75 85L81 79" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg>`
      },
      {
        id: 'bnd-launch-accelerator',
        title: 'Complete Brand & Launch Bundle',
        type: 'bundle',
        categoryLabel: 'Value Bundle',
        bestseller: true,
        price: 340,
        rating: 5.0,
        reviews: 59,
        shortDesc: 'Combines our 1-on-1 Strategy Audit, Operations Playbook, and Brand Identity Kit.',
        fullDesc: 'Our highest-value all-in-one package designed for founders and growing businesses launching a new product line or service tier. Save 20% compared to purchasing individually.',
        features: [
          '90-Minute 1-on-1 Strategy & Growth Audit',
          'Modern Operations & SOP Playbook (Team License)',
          'Custom Brand Guidelines & Pitch Deck Templates',
          'Priority Slack/Email support for 14 days'
        ],
        options: ['Standard Bundle', 'VIP Bundle (+2 Extra Advisory Calls)'],
        optionPriceOffsets: [0, 220],
        accentBg: 'bg-amber-50',
        svg: `<svg viewBox="0 0 120 120" class="w-24 h-24" fill="none"><rect x="22" y="38" width="76" height="58" rx="12" fill="var(--brand-primary)"/><path d="M22 54H98" stroke="white" stroke-width="3"/><path d="M60 38V96" stroke="white" stroke-width="3"/><path d="M60 38C60 38 44 22 36 30C28 38 60 38 60 38Z" stroke="var(--brand-primary)" stroke-width="3" fill="white"/><path d="M60 38C60 38 76 22 84 30C92 38 60 38 60 38Z" stroke="var(--brand-primary)" stroke-width="3" fill="white"/></svg>`
      },
      {
        id: 'srv-brand-refresh',
        title: 'Visual Identity & Storefront Refresh',
        type: 'service',
        categoryLabel: 'Design Service',
        bestseller: false,
        price: 480,
        rating: 4.9,
        reviews: 41,
        shortDesc: '2-week design sprint to modernize your typography, palette, and digital presence.',
        fullDesc: 'A focused creative sprint where our senior designers craft a cohesive visual identity system, social media kit, and high-converting landing page wireframes.',
        features: [
          'Primary & secondary logo suite (SVG, PNG, EPS)',
          'Curated color palette & typography hierarchy',
          '12 reusable social & marketing templates',
          '2 rounds of collaborative revisions'
        ],
        options: ['Core Identity Sprint', 'Identity + Packaging Add-on'],
        optionPriceOffsets: [0, 190],
        accentBg: 'bg-indigo-50',
        svg: `<svg viewBox="0 0 120 120" class="w-24 h-24" fill="none"><circle cx="52" cy="54" r="26" fill="var(--brand-primary)" fill-opacity="0.2" stroke="var(--brand-primary)" stroke-width="3"/><circle cx="72" cy="68" r="22" fill="#0ea5e9" fill-opacity="0.25" stroke="#0ea5e9" stroke-width="3"/></svg>`
      },
      {
        id: 'prd-focus-journal',
        title: 'Quarterly Deep-Work Linen Journal',
        type: 'product',
        categoryLabel: 'Physical Product',
        bestseller: false,
        price: 36,
        rating: 4.8,
        reviews: 193,
        shortDesc: 'Lay-flat Smyth-sewn hardcover planner with 120gsm fountain-pen friendly paper.',
        fullDesc: 'Designed to bridge analog clarity with digital execution. Features weekly sprint planning spreads, daily time-blocking grids, and monthly reflection prompts.',
        features: [
          '240 pages of 120gsm archival ivory paper',
          'Woven natural linen hardcover with ribbon marker',
          'Undated 90-day structure—start anytime',
          'Includes pocket folder for loose notes'
        ],
        options: ['Single Volume', '3-Pack Annual Set (Save $18)'],
        optionPriceOffsets: [0, 54],
        accentBg: 'bg-emerald-50',
        svg: `<svg viewBox="0 0 120 120" class="w-24 h-24" fill="none"><rect x="30" y="20" width="60" height="80" rx="8" fill="#1e293b"/><rect x="38" y="20" width="6" height="80" fill="var(--brand-primary)"/><rect x="52" y="38" width="26" height="14" rx="3" fill="white"/></svg>`
      },
      {
        id: 'srv-retainer-advisory',
        title: 'Monthly Fractional Advisory Retainer',
        type: 'service',
        categoryLabel: 'Ongoing Retainer',
        bestseller: false,
        price: 750,
        rating: 5.0,
        reviews: 27,
        shortDesc: 'Dedicated weekly executive check-ins, KPI reviews, and on-demand Slack access.',
        fullDesc: 'Keep an experienced strategic partner in your corner every month. Ideal for leadership teams navigating product launches, pricing updates, or operational scaling.',
        features: [
          'Four 60-minute weekly advisory calls per month',
          'Direct priority Slack channel response (<4 hrs)',
          'Monthly KPI & conversion funnel audit',
          'Pause or cancel anytime with zero lock-in'
        ],
        options: ['1-Month Retainer', '3-Month Commitment (Save $150)'],
        optionPriceOffsets: [0, 1350],
        accentBg: 'bg-purple-50',
        svg: `<svg viewBox="0 0 120 120" class="w-24 h-24" fill="none"><circle cx="60" cy="60" r="36" stroke="var(--brand-primary)" stroke-width="3" stroke-dasharray="6 6"/><circle cx="60" cy="60" r="22" fill="var(--brand-primary)"/><path d="M54 60L58 64L67 55" stroke="white" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/></svg>`
      },
      {
        id: 'bnd-workspace-pro',
        title: 'Executive Workspace & Focus Bundle',
        type: 'bundle',
        categoryLabel: 'Value Bundle',
        bestseller: false,
        price: 112,
        rating: 4.9,
        reviews: 68,
        shortDesc: 'Pairs our Architectural Desk Organizer Set with the Quarterly Linen Journal.',
        fullDesc: 'Upgrade your physical desk setup in one click. Combines our best-selling aluminum tray organizer with our 90-day deep-work planner at a 15% bundle savings.',
        features: [
          'Architectural Desk Organizer Set (3 trays)',
          'Quarterly Deep-Work Linen Journal',
          'Complimentary brass rollerball pen included',
          'Free insured express shipping'
        ],
        options: ['Slate + Sand Linen', 'Obsidian + Charcoal Linen'],
        optionPriceOffsets: [0, 0],
        accentBg: 'bg-teal-50',
        svg: `<svg viewBox="0 0 120 120" class="w-24 h-24" fill="none"><rect x="18" y="46" width="54" height="44" rx="8" fill="#334155"/><rect x="56" y="28" width="44" height="60" rx="7" fill="var(--brand-primary)" stroke="white" stroke-width="2.5"/><rect x="66" y="42" width="24" height="8" rx="3" fill="white"/></svg>`
      }
    ];

    const FAQ_ITEMS = [
      {
        q: 'How do I customize this storefront with my own business details?',
        a: 'Click the "Customize Store" button in the top navigation bar (or bottom mobile bar) to open the Live Preview Studio. You can change your Business Name, Hero Headline, Tagline, Brand Color Palette, and switch between Products Only, Services Only, or Hybrid mode in real time.'
      },
      {
        q: 'How are digital products and service bookings fulfilled?',
        a: 'Digital toolkits and templates are delivered immediately upon checkout via direct download links in your receipt. For booked advisory and design services, you receive an instant calendar scheduling link and onboarding questionnaire right after purchase.'
      },
      {
        q: 'What are your shipping times and return policies for physical goods?',
        a: 'Physical products ship within 1–2 business days with tracking included. Standard shipping is complimentary on orders over $75, and we offer a hassle-free 30-day return or exchange guarantee on all unused physical items.'
      },
      {
        q: 'Can I apply a promo code to both products and services?',
        a: 'Yes! Enter promo code WELCOME10 inside the slide-over shopping cart drawer to receive an instant 10% discount across your entire order, including bundles and advisory sessions.'
      }
    ];

    const THEMES = {
      cobalt: {
        primary: '#1d4ed8',
        hover: '#1e40af',
        soft: '#eff6ff',
        accent: '#0ea5e9',
        surface: '#f8fafc'
      },
      forest: {
        primary: '#047857',
        hover: '#065f46',
        soft: '#ecfdf5',
        accent: '#10b981',
        surface: '#fafaf9'
      },
      obsidian: {
        primary: '#b45309',
        hover: '#92400e',
        soft: '#fffbeb',
        accent: '#f59e0b',
        surface: '#f8fafc'
      },
      terracotta: {
        primary: '#be123c',
        hover: '#9f1239',
        soft: '#fff1f2',
        accent: '#f43f5e',
        surface: '#fdfbf7'
      }
    };

    // ---------------------------------------------------------------------
    // 2. APPLICATION STATE (With localStorage persistence)
    // ---------------------------------------------------------------------
    let state = {
      cart: [],
      promoApplied: false,
      activeCategory: 'all',
      searchQuery: '',
      sortBy: 'featured',
      offeringMode: 'hybrid', // 'hybrid' | 'products' | 'services'
      theme: 'cobalt',
      brandName: 'Atelier & Co.',
      headline: 'Thoughtfully crafted essentials & strategy for modern teams.',
      tagline: 'Explore our signature collection of physical tools, digital frameworks, and 1-on-1 advisory sessions—built to elevate your everyday workflow with transparent pricing and instant booking.'
    };

    let currentQuickViewItem = null;
    let currentQuickViewOptionIdx = 0;
    let currentQuickViewQty = 1;

    // Load saved cart from localStorage if available
    function loadState() {
      try {
        const savedCart = localStorage.getItem('storefront_cart_v1');
        const savedPromo = localStorage.getItem('storefront_promo_v1');
        if (savedCart) state.cart = JSON.parse(savedCart);
        if (savedPromo === 'true') state.promoApplied = true;
      } catch (err) {
        console.warn('Could not read from localStorage:', err);
      }
    }

    function saveCartState() {
      try {
        localStorage.setItem('storefront_cart_v1', JSON.stringify(state.cart));
        localStorage.setItem('storefront_promo_v1', String(state.promoApplied));
      } catch (err) {
        console.warn('Could not save to localStorage:', err);
      }
    }

    // ---------------------------------------------------------------------
    // 3. CATALOG RENDERING, FILTERING & SORTING
    // ---------------------------------------------------------------------
    function getFilteredCatalog() {
      return CATALOG_ITEMS.filter(item => {
        // Offering Mode Filter (from Customizer)
        if (state.offeringMode === 'products' && item.type === 'service') return false;
        if (state.offeringMode === 'services' && item.type === 'product') return false;

        // Category Pill Filter
        if (state.activeCategory === 'product' && item.type !== 'product') return false;
        if (state.activeCategory === 'service' && item.type !== 'service') return false;
        if (state.activeCategory === 'bundle' && item.type !== 'bundle') return false;
        if (state.activeCategory === 'bestseller' && !item.bestseller) return false;

        // Keyword Search Filter
        if (state.searchQuery.trim() !== '') {
          const q = state.searchQuery.toLowerCase();
          const matchTitle = item.title.toLowerCase().includes(q);
          const matchDesc = item.shortDesc.toLowerCase().includes(q);
          const matchCat = item.categoryLabel.toLowerCase().includes(q);
          if (!matchTitle && !matchDesc && !matchCat) return false;
        }

        return true;
      }).sort((a, b) => {
        if (state.sortBy === 'price-asc') return a.price - b.price;
        if (state.sortBy === 'price-desc') return b.price - a.price;
        if (state.sortBy === 'rating') return b.rating - a.rating;
        return 0; // 'featured' preserves curated order
      });
    }

    function renderCatalog() {
      const grid = document.getElementById('catalog-grid');
      const emptyState = document.getElementById('catalog-empty-state');
      const countLabel = document.getElementById('catalog-count');
      const items = getFilteredCatalog();

      countLabel.textContent = `Showing ${items.length} ${items.length === 1 ? 'offering' : 'offerings'}`;

      if (items.length === 0) {
        grid.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');
      grid.innerHTML = items.map(item => `
        <article class="group bg-white rounded-2xl border border-slate-200/80 hover:border-slate-300 shadow-2xs hover:shadow-xl transition-all duration-300 flex flex-col justify-between overflow-hidden animate-card">
          <div>
            <!-- Card Visual Header -->
            <div onclick="openQuickView('${item.id}')" class="relative ${item.accentBg} p-6 flex items-center justify-center aspect-[4/3] cursor-pointer overflow-hidden">
              <div class="transform group-hover:scale-105 transition-transform duration-300">
                ${item.svg}
              </div>

              <!-- Top Badges -->
              <div class="absolute top-3.5 left-3.5 flex flex-wrap gap-1.5">
                <span class="px-2.5 py-1 rounded-full bg-white/95 backdrop-blur-xs text-[11px] font-bold text-slate-700 shadow-2xs">
                  ${item.categoryLabel}
                </span>
                ${item.bestseller ? `<span class="px-2.5 py-1 rounded-full bg-amber-400 text-slate-950 text-[11px] font-bold shadow-2xs">Best Seller</span>` : ''}
              </div>

              <!-- Hover Quick View Button -->
              <button 
                type="button"
                onclick="event.stopPropagation(); openQuickView('${item.id}')"
                class="absolute bottom-3 right-3 px-3 py-1.5 rounded-xl bg-white/95 hover:bg-white text-slate-800 text-xs font-semibold shadow-sm opacity-95 sm:opacity-0 sm:group-hover:opacity-100 transition-opacity flex items-center gap-1.5 cursor-pointer"
              >
                <i class="fa-regular fa-eye text-brand-primary"></i>
                <span>Quick View</span>
              </button>
            </div>

            <!-- Card Content -->
            <div class="p-5">
              <div class="flex items-center justify-between gap-2 text-xs mb-1.5">
                <span class="inline-flex items-center gap-1 font-semibold text-amber-500">
                  <i class="fa-solid fa-star"></i>
                  <span class="text-slate-800">${item.rating.toFixed(1)}</span>
                  <span class="text-slate-400 font-normal">(${item.reviews})</span>
                </span>
                <span class="text-[11px] font-medium text-slate-400">${item.options.length} options</span>
              </div>

              <h3 onclick="openQuickView('${item.id}')" class="font-display font-bold text-base sm:text-lg text-slate-900 group-hover:text-brand-primary transition-colors cursor-pointer line-clamp-1">
                ${item.title}
              </h3>

              <p class="text-xs sm:text-sm text-slate-600 mt-1.5 line-clamp-2 leading-relaxed">
                ${item.shortDesc}
              </p>
            </div>
          </div>

          <!-- Card Footer: Price & Add to Cart -->
          <div class="px-5 pb-5 pt-2 flex items-center justify-between gap-3 border-t border-slate-100 mt-2">
            <div>
              <span class="text-[11px] text-slate-400 block">${item.type === 'service' ? 'Starting at' : 'Price'}</span>
              <span class="font-display font-extrabold text-lg text-slate-900">$${item.price.toFixed(2)}</span>
            </div>

            <button 
              type="button"
              onclick="quickAddToCart('${item.id}', this)"
              class="px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-brand-primary text-white text-xs sm:text-sm font-semibold transition-colors cursor-pointer inline-flex items-center gap-2 shrink-0"
            >
              <i class="fa-solid fa-plus text-xs"></i>
              <span>Add</span>
            </button>
          </div>
        </article>
      `).join('');
    }

    // Category pill click handlers
    document.querySelectorAll('.filter-pill').forEach(btn => {
      btn.addEventListener('click', () => {
        filterByCategory(btn.dataset.category);
      });
    });

    function filterByCategory(category) {
      state.activeCategory = category;
      document.querySelectorAll('.filter-pill').forEach(pill => {
        if (pill.dataset.category === category) {
          pill.className = 'filter-pill active px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all cursor-pointer shrink-0 bg-slate-900 text-white';
        } else {
          pill.className = 'filter-pill px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all cursor-pointer shrink-0 bg-white text-slate-600 border border-slate-200 hover:border-slate-300';
        }
      });
      renderCatalog();
    }

    // Synced Header & Catalog Search Inputs
    const headerSearchInput = document.getElementById('header-search-input');
    const catalogSearchInput = document.getElementById('catalog-search-input');
    const clearSearchBtn = document.getElementById('clear-search-btn');

    function handleSearchInput(val) {
      state.searchQuery = val;
      headerSearchInput.value = val;
      catalogSearchInput.value = val;
      if (val.trim().length > 0) {
        clearSearchBtn.classList.remove('hidden');
      } else {
        clearSearchBtn.classList.add('hidden');
      }
      renderCatalog();
    }

    headerSearchInput.addEventListener('input', e => {
      handleSearchInput(e.target.value);
    });

    catalogSearchInput.addEventListener('input', e => {
      handleSearchInput(e.target.value);
    });

    function clearSearch() {
      handleSearchInput('');
    }

    function resetAllFilters() {
      state.searchQuery = '';
      headerSearchInput.value = '';
      catalogSearchInput.value = '';
      clearSearchBtn.classList.add('hidden');
      filterByCategory('all');
    }

    document.getElementById('sort-select').addEventListener('change', e => {
      state.sortBy = e.target.value;
      renderCatalog();
    });

    // ---------------------------------------------------------------------
    // 4. QUICK VIEW MODAL LOGIC
    // ---------------------------------------------------------------------
    function openQuickView(itemId) {
      const item = CATALOG_ITEMS.find(i => i.id === itemId);
      if (!item) return;

      currentQuickViewItem = item;
      currentQuickViewOptionIdx = 0;
      currentQuickViewQty = 1;

      document.getElementById('qv-category-badge').textContent = item.categoryLabel;
      document.getElementById('qv-artwork').innerHTML = item.svg;
      document.getElementById('qv-rating').textContent = item.rating.toFixed(1);
      document.getElementById('qv-reviews').textContent = `(${item.reviews} verified reviews)`;
      document.getElementById('qv-title').textContent = item.title;
      document.getElementById('qv-description').textContent = item.fullDesc;
      document.getElementById('qv-qty').textContent = '1';

      document.getElementById('qv-features').innerHTML = item.features.map(feat => `
        <li class="flex items-start gap-2">
          <i class="fa-solid fa-circle-check text-emerald-500 mt-0.5 text-xs"></i>
          <span>${feat}</span>
        </li>
      `).join('');

      renderQuickViewOptions();
      updateQuickViewPrice();

      const addBtn = document.getElementById('qv-add-btn');
      addBtn.onclick = () => {
        const unitPrice = currentQuickViewItem.price + currentQuickViewItem.optionPriceOffsets[currentQuickViewOptionIdx];
        const selectedOption = currentQuickViewItem.options[currentQuickViewOptionIdx];
        addItemToCart(currentQuickViewItem, selectedOption, unitPrice, currentQuickViewQty);
        closeQuickView();
        toggleCartDrawer(true);
      };

      const modal = document.getElementById('quickview-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openConsultationQuickView() {
      openQuickView('srv-strategy-audit');
    }

    function renderQuickViewOptions() {
      const container = document.getElementById('qv-options');
      container.innerHTML = currentQuickViewItem.options.map((opt, idx) => {
        const isSelected = idx === currentQuickViewOptionIdx;
        return `
          <button 
            type="button" 
            onclick="selectQuickViewOption(${idx})"
            class="px-3.5 py-2 rounded-xl text-xs font-semibold transition-all cursor-pointer ${
              isSelected 
                ? 'bg-slate-900 text-white border-2 border-slate-900' 
                : 'bg-white text-slate-700 border border-slate-200 hover:border-slate-400'
            }"
          >
            ${opt}
          </button>
        `;
      }).join('');
    }

    function selectQuickViewOption(idx) {
      currentQuickViewOptionIdx = idx;
      renderQuickViewOptions();
      updateQuickViewPrice();
    }

    function updateQuickViewPrice() {
      const unitPrice = currentQuickViewItem.price + currentQuickViewItem.optionPriceOffsets[currentQuickViewOptionIdx];
      document.getElementById('qv-price').textContent = `$${(unitPrice * currentQuickViewQty).toFixed(2)}`;
    }

    function adjustQuickViewQty(delta) {
      currentQuickViewQty = Math.max(1, Math.min(20, currentQuickViewQty + delta));
      document.getElementById('qv-qty').textContent = String(currentQuickViewQty);
      updateQuickViewPrice();
    }

    function closeQuickView() {
      const modal = document.getElementById('quickview-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // ---------------------------------------------------------------------
    // 5. SHOPPING CART STATE & DRAWER UI
    // ---------------------------------------------------------------------
    function quickAddToCart(itemId, btnEl) {
      const item = CATALOG_ITEMS.find(i => i.id === itemId);
      if (!item) return;

      addItemToCart(item, item.options[0], item.price, 1);

      // Instant visual button confirmation
      const originalHTML = btnEl.innerHTML;
      btnEl.innerHTML = `<i class="fa-solid fa-check text-xs"></i><span>Added</span>`;
      btnEl.classList.remove('bg-slate-900');
      btnEl.classList.add('bg-emerald-600');
      setTimeout(() => {
        btnEl.innerHTML = originalHTML;
        btnEl.classList.add('bg-slate-900');
        btnEl.classList.remove('bg-emerald-600');
      }, 950);
    }

    function addItemToCart(item, optionLabel, unitPrice, qty) {
      const cartKey = `${item.id}::${optionLabel}`;
      const existing = state.cart.find(entry => entry.key === cartKey);

      if (existing) {
        existing.qty += qty;
      } else {
        state.cart.push({
          key: cartKey,
          id: item.id,
          title: item.title,
          type: item.type,
          option: optionLabel,
          price: unitPrice,
          qty: qty
        });
      }

      saveCartState();
      updateCartUI();
      animateCartBadge();
      showToast(`Added "${item.title}" to your cart.`);
    }

    function updateCartItemQty(cartKey, delta) {
      const idx = state.cart.findIndex(entry => entry.key === cartKey);
      if (idx === -1) return;

      state.cart[idx].qty += delta;
      if (state.cart[idx].qty <= 0) {
        state.cart.splice(idx, 1);
      }

      saveCartState();
      updateCartUI();
    }

    function removeCartItem(cartKey) {
      state.cart = state.cart.filter(entry => entry.key !== cartKey);
      saveCartState();
      updateCartUI();
    }

    function applyPromoCode() {
      const input = document.getElementById('promo-code-input');
      const feedback = document.getElementById('promo-feedback');
      const code = input.value.trim().toUpperCase();

      feedback.classList.remove('hidden');
      if (code === 'WELCOME10') {
        state.promoApplied = true;
        saveCartState();
        feedback.textContent = 'Promo code WELCOME10 applied (10% off)!';
        feedback.className = 'text-xs mt-1.5 text-emerald-600 font-semibold';
        updateCartUI();
      } else {
        feedback.textContent = 'Invalid code. Try WELCOME10 for 10% off.';
        feedback.className = 'text-xs mt-1.5 text-rose-600 font-medium';
      }
    }

    function calculateTotals() {
      const subtotal = state.cart.reduce((sum, item) => sum + item.price * item.qty, 0);
      const discount = state.promoApplied ? subtotal * 0.10 : 0;
      const discountedSubtotal = subtotal - discount;
      const hasPhysical = state.cart.some(item => item.type === 'product' || item.type === 'bundle');
      const shipping = (hasPhysical && discountedSubtotal > 0 && discountedSubtotal < 75) ? 9.00 : 0;
      const tax = discountedSubtotal * 0.08;
      const total = discountedSubtotal + shipping + tax;

      return { subtotal, discount, shipping, tax, total };
    }

    function updateCartUI() {
      const totalItems = state.cart.reduce((sum, item) => sum + item.qty, 0);
      document.getElementById('header-cart-badge').textContent = String(totalItems);
      document.getElementById('mobile-cart-badge').textContent = String(totalItems);
      document.getElementById('drawer-cart-count').textContent = String(totalItems);

      const itemsContainer = document.getElementById('cart-items-container');
      const emptyState = document.getElementById('cart-empty-state');
      const footer = document.getElementById('cart-footer');

      if (state.cart.length === 0) {
        itemsContainer.classList.add('hidden');
        footer.classList.add('hidden');
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');
      itemsContainer.classList.remove('hidden');
      footer.classList.remove('hidden');

      itemsContainer.innerHTML = state.cart.map(item => `
        <div class="flex items-start justify-between gap-3 p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70">
          <div class="flex-1 min-w-0">
            <span class="text-[10px] font-bold uppercase tracking-wider text-brand-primary">${item.type}</span>
            <h4 class="font-display font-bold text-sm text-slate-900 truncate">${item.title}</h4>
            <p class="text-xs text-slate-500 mt-0.5">${item.option}</p>
            <p class="text-sm font-bold text-slate-900 mt-1.5">$${(item.price * item.qty).toFixed(2)}</p>
          </div>

          <div class="flex flex-col items-end justify-between gap-2">
            <button onclick="removeCartItem('${item.key.replace(/'/g, "\\'")}')" class="text-slate-400 hover:text-rose-600 text-xs cursor-pointer" title="Remove item">
              <i class="fa-solid fa-trash-can"></i>
            </button>
            <div class="flex items-center bg-white border border-slate-200 rounded-lg">
              <button onclick="updateCartItemQty('${item.key.replace(/'/g, "\\'")}', -1)" class="w-7 h-7 text-xs font-bold text-slate-600 hover:text-slate-900 cursor-pointer">-</button>
              <span class="w-6 text-center text-xs font-bold text-slate-900">${item.qty}</span>
              <button onclick="updateCartItemQty('${item.key.replace(/'/g, "\\'")}', 1)" class="w-7 h-7 text-xs font-bold text-slate-600 hover:text-slate-900 cursor-pointer">+</button>
            </div>
          </div>
        </div>
      `).join('');

      const { subtotal, discount, shipping, tax, total } = calculateTotals();
      document.getElementById('cart-subtotal').textContent = `$${subtotal.toFixed(2)}`;
      
      const discountRow = document.getElementById('cart-discount-row');
      if (state.promoApplied && discount > 0) {
        discountRow.classList.remove('hidden');
        document.getElementById('cart-discount').textContent = `-$${discount.toFixed(2)}`;
        document.getElementById('promo-code-input').value = 'WELCOME10';
      } else {
        discountRow.classList.add('hidden');
      }

      document.getElementById('cart-shipping').textContent = shipping === 0 ? 'Free' : `$${shipping.toFixed(2)}`;
      document.getElementById('cart-tax').textContent = `$${tax.toFixed(2)}`;
      document.getElementById('cart-total').textContent = `$${total.toFixed(2)}`;
    }

    function animateCartBadge() {
      const badge = document.getElementById('header-cart-badge');
      badge.classList.remove('animate-pop');
      void badge.offsetWidth;
      badge.classList.add('animate-pop');
    }

    function toggleCartDrawer(open) {
      const overlay = document.getElementById('cart-overlay');
      const drawer = document.getElementById('cart-drawer');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    // ---------------------------------------------------------------------
    // 6. CHECKOUT & ORDER RECEIPT FLOW
    // ---------------------------------------------------------------------
    function openCheckoutModal() {
      toggleCartDrawer(false);

      const form = document.getElementById('checkout-form');
      const receipt = document.getElementById('checkout-receipt');
      form.classList.remove('hidden');
      receipt.classList.add('hidden');
      document.getElementById('checkout-modal-title').textContent = 'Express Checkout';

      // Populate Order Summary
      const summaryContainer = document.getElementById('checkout-summary-items');
      summaryContainer.innerHTML = state.cart.map(item => `
        <div class="flex justify-between items-start gap-2">
          <div>
            <p class="font-semibold text-slate-800">${item.qty}x ${item.title}</p>
            <p class="text-[11px] text-slate-500">${item.option}</p>
          </div>
          <span class="font-semibold text-slate-900">$${(item.price * item.qty).toFixed(2)}</span>
        </div>
      `).join('');

      const { subtotal, discount, tax, total } = calculateTotals();
      document.getElementById('chk-subtotal').textContent = `$${subtotal.toFixed(2)}`;
      const chkDiscountRow = document.getElementById('chk-discount-row');
      if (state.promoApplied && discount > 0) {
        chkDiscountRow.classList.remove('hidden');
        document.getElementById('chk-discount').textContent = `-$${discount.toFixed(2)}`;
      } else {
        chkDiscountRow.classList.add('hidden');
      }
      document.getElementById('chk-tax').textContent = `$${tax.toFixed(2)}`;
      document.getElementById('chk-total').textContent = `$${total.toFixed(2)}`;

      const modal = document.getElementById('checkout-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function submitOrder(event) {
      event.preventDefault();
      const name = document.getElementById('chk-name').value.trim() || 'Valued Customer';
      const email = document.getElementById('chk-email').value.trim() || 'customer@example.com';
      const { total } = calculateTotals();
      const orderNum = '#ORD-' + Math.floor(10000 + Math.random() * 90000);

      document.getElementById('receipt-name').textContent = name;
      document.getElementById('receipt-email').textContent = email;
      document.getElementById('receipt-order-id').textContent = orderNum;
      document.getElementById('receipt-total').textContent = `$${total.toFixed(2)}`;

      document.getElementById('checkout-form').classList.add('hidden');
      document.getElementById('checkout-receipt').classList.remove('hidden');
      document.getElementById('checkout-modal-title').textContent = 'Order Receipt';

      // Clear cart after successful order
      state.cart = [];
      state.promoApplied = false;
      saveCartState();
      updateCartUI();
    }

    function closeCheckoutModal() {
      const modal = document.getElementById('checkout-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // ---------------------------------------------------------------------
    // 7. LIVE BRAND CUSTOMIZER DRAWER LOGIC
    // ---------------------------------------------------------------------
    function toggleCustomizerDrawer(open) {
      const overlay = document.getElementById('customizer-overlay');
      const drawer = document.getElementById('customizer-drawer');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function updateBrandSettings() {
      const brandVal = document.getElementById('custom-brand-input').value.trim() || 'Your Brand';
      const headlineVal = document.getElementById('custom-headline-input').value.trim();
      const taglineVal = document.getElementById('custom-tagline-input').value.trim();

      state.brandName = brandVal;
      state.headline = headlineVal;
      state.tagline = taglineVal;

      document.getElementById('header-brand-name').textContent = brandVal;
      document.getElementById('footer-brand-name').textContent = brandVal;
      document.getElementById('copyright-brand-name').textContent = brandVal;
      document.title = `${brandVal} — Online Storefront`;

      if (headlineVal) document.getElementById('hero-headline').textContent = headlineVal;
      if (taglineVal) document.getElementById('hero-tagline').textContent = taglineVal;
    }

    function applyTheme(themeKey) {
      const t = THEMES[themeKey];
      if (!t) return;
      state.theme = themeKey;

      const root = document.documentElement;
      root.style.setProperty('--brand-primary', t.primary);
      root.style.setProperty('--brand-hover', t.hover);
      root.style.setProperty('--brand-soft', t.soft);
      root.style.setProperty('--brand-accent', t.accent);
      root.style.setProperty('--brand-surface', t.surface);

      document.querySelectorAll('.theme-btn').forEach(btn => {
        if (btn.dataset.theme === themeKey) {
          btn.classList.add('border-2', 'border-slate-900', 'bg-slate-50');
          btn.classList.remove('border', 'border-slate-200');
        } else {
          btn.classList.remove('border-2', 'border-slate-900', 'bg-slate-50');
          btn.classList.add('border', 'border-slate-200');
        }
      });
    }

    function setOfferingMode(mode) {
      state.offeringMode = mode;

      document.querySelectorAll('.mode-btn').forEach(btn => {
        if (btn.dataset.mode === mode) {
          btn.className = 'mode-btn py-2.5 px-3 rounded-xl border-2 border-slate-900 bg-slate-900 text-white text-xs font-bold cursor-pointer';
        } else {
          btn.className = 'mode-btn py-2.5 px-3 rounded-xl border border-slate-200 bg-white text-slate-700 text-xs font-bold cursor-pointer';
        }
      });

      const sub = document.getElementById('catalog-mode-subtitle');
      const badge = document.getElementById('hero-badge-text');
      const headerSub = document.getElementById('header-brand-sub');

      if (mode === 'products') {
        sub.textContent = 'Showing physical goods, digital toolkits, and curated product bundles.';
        badge.textContent = 'Curated Physical & Digital Goods';
        headerSub.textContent = 'Official Store';
      } else if (mode === 'services') {
        sub.textContent = 'Showing 1-on-1 advisory sessions, creative sprints, and client retainers.';
        badge.textContent = 'Professional Advisory & Services';
        headerSub.textContent = 'Client Services';
      } else {
        sub.textContent = 'Showing our complete hybrid catalog of physical goods, digital toolkits, and advisory services.';
        badge.textContent = 'Curated Goods & Expert Services';
        headerSub.textContent = 'Products & Advisory';
      }

      filterByCategory('all');
    }

    function resetCustomizer() {
      document.getElementById('custom-brand-input').value = 'Atelier & Co.';
      document.getElementById('custom-headline-input').value = 'Thoughtfully crafted essentials & strategy for modern teams.';
      document.getElementById('custom-tagline-input').value = 'Explore our signature collection of physical tools, digital frameworks, and 1-on-1 advisory sessions—built to elevate your everyday workflow with transparent pricing and instant booking.';
      updateBrandSettings();
      applyTheme('cobalt');
      setOfferingMode('hybrid');
      showToast('Storefront restored to default branding.');
    }

    // ---------------------------------------------------------------------
    // 8. FAQ ACCORDION, NEWSLETTER & TOAST NOTIFICATIONS
    // ---------------------------------------------------------------------
    function renderFAQs() {
      const container = document.getElementById('faq-list');
      container.innerHTML = FAQ_ITEMS.map((faq, idx) => `
        <div class="border border-slate-200 rounded-2xl overflow-hidden bg-slate-50/50">
          <button 
            type="button"
            onclick="toggleFAQ(${idx})"
            class="w-full px-6 py-4 text-left flex items-center justify-between gap-4 font-display font-bold text-sm sm:text-base text-slate-900 hover:bg-slate-100/70 transition-colors cursor-pointer"
          >
            <span>${faq.q}</span>
            <i id="faq-icon-${idx}" class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform duration-200"></i>
          </button>
          <div id="faq-body-${idx}" class="hidden px-6 pb-5 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3 bg-white">
            ${faq.a}
          </div>
        </div>
      `).join('');
    }

    function toggleFAQ(idx) {
      const body = document.getElementById(`faq-body-${idx}`);
      const icon = document.getElementById(`faq-icon-${idx}`);
      const isHidden = body.classList.contains('hidden');

      if (isHidden) {
        body.classList.remove('hidden');
        icon.classList.add('rotate-180');
      } else {
        body.classList.add('hidden');
        icon.classList.remove('rotate-180');
      }
    }

    function handleNewsletterSubmit(event) {
      event.preventDefault();
      event.target.reset();
      showToast('Subscribed! Watch your inbox for updates.');
    }

    function showToast(message) {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      toast.className = 'pointer-events-auto bg-slate-900 text-white px-4 py-3 rounded-2xl shadow-xl border border-slate-700/80 text-xs sm:text-sm font-medium flex items-center gap-3 animate-card';
      toast.innerHTML = `
        <span class="w-6 h-6 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center shrink-0">
          <i class="fa-solid fa-check text-xs"></i>
        </span>
        <span class="flex-1">${message}</span>
      `;
      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(-6px)';
        toast.style.transition = 'all 0.25s ease';
        setTimeout(() => toast.remove(), 250);
      }, 2800);
    }

    // Initialize Storefront on Load
    window.addEventListener('DOMContentLoaded', () => {
      loadState();
      renderCatalog();
      renderFAQs();
      updateCartUI();
    });
  </script>
</body>
</html>
