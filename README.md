<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ladies Ride — Women-Only Ride-Hailing & Driver Portal</title>
  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Load Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            rosebrand: {
              50: '#fff1f5',
              100: '#ffe4ec',
              200: '#fecdd9',
              300: '#fda4bc',
              400: '#fb7185',
              500: '#e11d48',
              600: '#be123c',
              700: '#9f1239',
              800: '#881337',
              900: '#4c0519',
            },
            plumbrand: {
              800: '#2e1065',
              900: '#1e0b42',
              950: '#120629',
            }
          }
        }
      }
    };
  </script>
  <style>
    /* Custom subtle map grid & animations for live ride simulation */
    .city-map-bg {
      background-color: #fdf4f7;
      background-image:
        linear-gradient(to right, rgba(225, 29, 72, 0.06) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(225, 29, 72, 0.06) 1px, transparent 1px),
        radial-gradient(circle at 25% 30%, rgba(251, 113, 133, 0.14), transparent 45%),
        radial-gradient(circle at 80% 70%, rgba(159, 18, 57, 0.1), transparent 50%);
      background-size: 28px 28px, 28px 28px, 100% 100%, 100% 100%;
    }

    @keyframes pulseRing {
      0% { transform: scale(0.85); opacity: 0.85; }
      70% { transform: scale(1.9); opacity: 0; }
      100% { transform: scale(1.9); opacity: 0; }
    }

    .pulse-ring {
      animation: pulseRing 2.2s cubic-bezier(0.24, 0, 0.38, 1) infinite;
    }

    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-4px); }
    }

    .float-slow {
      animation: floatSlow 3.4s ease-in-out infinite;
    }
  </style>
</head>
<body class="bg-rose-50/40 text-slate-900 font-sans antialiased min-h-screen flex flex-col selection:bg-rose-200 selection:text-rose-900">

  <!-- Toast / Status Notification Banner (Replaces alert/confirm) -->
  <div id="toastBanner" class="fixed top-4 right-4 z-50 max-w-sm w-full sm:w-auto hidden transition-all duration-300">
    <div id="toastInner" class="flex items-start gap-3 p-4 rounded-2xl shadow-xl border bg-white border-rose-200 text-slate-800">
      <div id="toastIcon" class="mt-0.5 shrink-0 w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center font-bold text-xs">i</div>
      <div class="text-sm leading-snug pr-2" id="toastMessage">Notification</div>
      <button type="button" onclick="hideToast()" aria-label="Close notification" class="text-slate-400 hover:text-slate-700 font-semibold text-sm px-1">✕</button>
    </div>
  </div>

  <!-- Top Navigation Bar -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-rose-100">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
      <!-- Brand Logo -->
      <a href="#top" onclick="switchTab('rider'); return false;" class="flex items-center gap-2.5 group focus:outline-none">
        <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-rose-600 to-rose-800 flex items-center justify-center text-white shadow-md shadow-rose-200 group-hover:scale-105 transition-transform">
          <!-- Shield + Heart SVG -->
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
            <path d="M12 14.5c-1.8-1.3-3-2.5-3-3.8a1.7 1.7 0 0 1 3-.9 1.7 1.7 0 0 1 3 .9c0 1.3-1.2 2.5-3 3.8z" fill="currentColor" stroke="none"/>
          </svg>
        </div>
        <div>
          <div class="flex items-center gap-1.5">
            <span class="font-extrabold text-lg sm:text-xl tracking-tight text-slate-900">Ladies<span class="text-rose-600">Ride</span></span>
            <span class="hidden sm:inline-flex items-center px-2 py-0.5 rounded-full text-[11px] font-semibold bg-rose-100 text-rose-700">Women Only</span>
          </div>
          <p class="text-[11px] text-slate-500 -mt-0.5 hidden sm:block">Safe rides by verified women drivers</p>
        </div>
      </a>

      <!-- Primary Mode Switcher (Desktop & Mobile Friendly) -->
      <nav aria-label="Primary sections" class="flex items-center bg-rose-50 p-1 rounded-2xl border border-rose-100">
        <button
          id="navRiderBtn"
          type="button"
          onclick="switchTab('rider')"
          class="px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-rose-600 text-white shadow-sm">
          Book a Ride
        </button>
        <button
          id="navDriverBtn"
          type="button"
          onclick="switchTab('driver')"
          class="px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition-all text-slate-700 hover:text-rose-700">
          Drive as a Lady
        </button>
        <button
          id="navSafetyBtn"
          type="button"
          onclick="switchTab('safety')"
          class="hidden md:inline-flex px-4 py-2 rounded-xl text-sm font-semibold transition-all text-slate-700 hover:text-rose-700">
          Safety Promise
        </button>
      </nav>

      <!-- Emergency SOS Quick Button -->
      <button
        type="button"
        onclick="triggerSosDemo()"
        class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-bold bg-red-50 text-red-700 border border-red-200 hover:bg-red-600 hover:text-white transition-colors shrink-0"
        title="Test Safety SOS & Live Trip Share">
        <span class="w-2 h-2 rounded-full bg-red-600 animate-ping"></span>
        <span>SOS</span>
      </button>
    </div>
  </header>

  <!-- Hero Banner -->
  <section id="top" class="bg-gradient-to-b from-white via-rose-50/70 to-rose-50/30 border-b border-rose-100">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-10">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
        <div class="lg:col-span-7 space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-rose-100/90 text-rose-800 text-xs font-semibold">
            <svg class="w-4 h-4 text-rose-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
            </svg>
            <span>100% Women-Only Riders &amp; ID-Verified Female Drivers</span>
          </div>

          <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-slate-900 leading-tight">
            Rides built to <span class="text-rose-600">protect ladies</span>, driven by women you can trust.
          </h1>

          <p class="text-slate-600 text-sm sm:text-base max-w-2xl leading-relaxed">
            Whether you are heading home late at night, commuting to work, or building flexible income behind the wheel—<strong>Ladies Ride</strong> pairs female passengers exclusively with vetted lady drivers, PIN trip verification, and one-tap trusted contact sharing.
          </p>

          <div class="flex flex-wrap items-center gap-3 pt-1">
            <button
              type="button"
              onclick="switchTab('rider')"
              class="px-5 py-3 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white font-semibold text-sm shadow-lg shadow-rose-200 transition-all">
              Request a Ladies Ride
            </button>
            <button
              type="button"
              onclick="switchTab('driver')"
              class="px-5 py-3 rounded-2xl bg-white hover:bg-rose-50 text-rose-700 border border-rose-200 font-semibold text-sm transition-all">
              Register as a Lady Driver
            </button>
          </div>
        </div>

        <!-- Safety Metrics Cards -->
        <div class="lg:col-span-5 grid grid-cols-2 gap-3 sm:gap-4">
          <div class="bg-white p-4 rounded-2xl border border-rose-100 shadow-sm">
            <div class="text-xs font-semibold text-rose-600 uppercase tracking-wider">Verification</div>
            <div class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">100%</div>
            <p class="text-xs text-slate-500 mt-1">Government ID, selfie &amp; license check for every lady driver</p>
          </div>
          <div class="bg-white p-4 rounded-2xl border border-rose-100 shadow-sm">
            <div class="text-xs font-semibold text-rose-600 uppercase tracking-wider">Ride PIN</div>
            <div class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">4-Digit</div>
            <p class="text-xs text-slate-500 mt-1">Driver must match your secret PIN before trip starts</p>
          </div>
          <div class="bg-white p-4 rounded-2xl border border-rose-100 shadow-sm">
            <div class="text-xs font-semibold text-rose-600 uppercase tracking-wider">Live Tracking</div>
            <div class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">24/7 SOS</div>
            <p class="text-xs text-slate-500 mt-1">Instant safety alert &amp; live route link for trusted contacts</p>
          </div>
          <div class="bg-white p-4 rounded-2xl border border-rose-100 shadow-sm">
            <div class="text-xs font-semibold text-rose-600 uppercase tracking-wider">Driver Earnings</div>
            <div class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">88%</div>
            <p class="text-xs text-slate-500 mt-1">Higher fare share &amp; zero peak-hour cap for lady drivers</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Main Workspace Container -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

    <!-- ==================== TAB 1: BOOK A RIDE (RIDER VIEW) ==================== -->
    <section id="riderSection" class="space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

        <!-- Left Column: Ride Booking & Safety Controls -->
        <div class="lg:col-span-5 space-y-5">
          <div class="bg-white rounded-3xl border border-rose-100 shadow-sm p-5 sm:p-6">
            <div class="flex items-center justify-between mb-4">
              <div>
                <h2 class="text-xl font-bold text-slate-900">Book a Ladies Ride</h2>
                <p class="text-xs text-slate-500">Matched only with verified women drivers</p>
              </div>
              <span class="px-2.5 py-1 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">
                Women-Only Zone
              </span>
            </div>

            <form id="rideBookingForm" onsubmit="handleBookRide(event)" class="space-y-4">
              <!-- Pickup Input -->
              <div>
                <label for="pickupInput" class="block text-xs font-semibold text-slate-700 mb-1.5">Pickup Location</label>
                <div class="relative">
                  <span class="absolute left-3.5 top-1/2 -translate-y-1/2 w-2.5 h-2.5 rounded-full bg-emerald-500 ring-4 ring-emerald-100"></span>
                  <input
                    id="pickupInput"
                    type="text"
                    required
                    value="Victoria Island, Adeola Odeku"
                    placeholder="Enter pickup street or landmark"
                    oninput="updateEstimate()"
                    class="w-full pl-9 pr-4 py-2.5 rounded-2xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-none text-sm transition"
                  />
                </div>
              </div>

              <!-- Destination Input -->
              <div>
                <label for="dropoffInput" class="block text-xs font-semibold text-slate-700 mb-1.5">Destination</label>
                <div class="relative">
                  <span class="absolute left-3.5 top-1/2 -translate-y-1/2 w-2.5 h-2.5 rounded-full bg-rose-600 ring-4 ring-rose-100"></span>
                  <input
                    id="dropoffInput"
                    type="text"
                    required
                    value="Lekki Phase 1, Admiralty Way"
                    placeholder="Where are you heading?"
                    oninput="updateEstimate()"
                    class="w-full pl-9 pr-4 py-2.5 rounded-2xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-none text-sm transition"
                  />
                </div>
              </div>

              <!-- Ride Tier Selection -->
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-2">Choose Ride Tier</label>
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5" id="tierOptions">
                  <button
                    type="button"
                    data-tier="Classic"
                    data-mult="1"
                    data-eta="4 min"
                    onclick="selectTier(this)"
                    class="tier-btn p-3 rounded-2xl border-2 border-rose-600 bg-rose-50/70 text-left transition">
                    <div class="text-xs font-bold text-slate-900">Lady Go</div>
                    <div class="text-[11px] text-slate-500">4 min away</div>
                    <div class="text-sm font-extrabold text-rose-700 mt-1" id="priceClassic">₦3,200</div>
                  </button>

                  <button
                    type="button"
                    data-tier="Comfort"
                    data-mult="1.35"
                    data-eta="6 min"
                    onclick="selectTier(this)"
                    class="tier-btn p-3 rounded-2xl border border-slate-200 bg-white hover:border-rose-300 text-left transition">
                    <div class="text-xs font-bold text-slate-900">Lady Plus</div>
                    <div class="text-[11px] text-slate-500">6 min away</div>
                    <div class="text-sm font-extrabold text-slate-800 mt-1" id="priceComfort">₦4,320</div>
                  </button>

                  <button
                    type="button"
                    data-tier="SchoolRun"
                    data-mult="1.5"
                    data-eta="7 min"
                    onclick="selectTier(this)"
                    class="tier-btn p-3 rounded-2xl border border-slate-200 bg-white hover:border-rose-300 text-left transition">
                    <div class="text-xs font-bold text-slate-900">Mom &amp; Kid</div>
                    <div class="text-[11px] text-slate-500">7 min away</div>
                    <div class="text-sm font-extrabold text-slate-800 mt-1" id="priceSchoolRun">₦4,800</div>
                  </button>
                </div>
              </div>

              <!-- Safety Preferences Toggles -->
              <div class="bg-rose-50/60 rounded-2xl p-3.5 border border-rose-100 space-y-2.5">
                <div class="text-xs font-bold text-rose-900 flex items-center gap-1.5">
                  <span>🛡️</span>
                  <span>Lady Safety Preferences</span>
                </div>

                <label class="flex items-center justify-between gap-2 text-xs text-slate-700 cursor-pointer">
                  <span>Auto-share live trip with trusted contact</span>
                  <input id="autoShareCheck" type="checkbox" checked class="rounded text-rose-600 focus:ring-rose-500 w-4 h-4" />
                </label>

                <label class="flex items-center justify-between gap-2 text-xs text-slate-700 cursor-pointer">
                  <span>Quiet ride / door-to-gate escort mode</span>
                  <input id="escortModeCheck" type="checkbox" checked class="rounded text-rose-600 focus:ring-rose-500 w-4 h-4" />
                </label>

                <div class="pt-1">
                  <label for="trustedContactInput" class="block text-[11px] font-medium text-slate-600 mb-1">Trusted Contact Name / Phone</label>
                  <input
                    id="trustedContactInput"
                    type="text"
                    value="Mama Titi (+234 803 555 0194)"
                    class="w-full px-3 py-1.5 rounded-xl bg-white border border-rose-200 text-xs text-slate-800 focus:outline-none focus:border-rose-500"
                  />
                </div>
              </div>

              <button
                id="requestRideBtn"
                type="submit"
                class="w-full py-3.5 px-5 rounded-2xl bg-rose-600 hover:bg-rose-700 active:scale-[0.99] text-white font-bold text-sm shadow-lg shadow-rose-200 transition-all">
                Find Verified Lady Driver
              </button>
            </form>
          </div>
        </div>

        <!-- Right Column: Live Map Simulation & Matched Lady Driver Card -->
        <div class="lg:col-span-7 space-y-5">
          <!-- Interactive Simulated Route Map -->
          <div class="bg-white rounded-3xl border border-rose-100 shadow-sm overflow-hidden">
            <div class="px-5 py-3.5 border-b border-rose-100 flex flex-wrap items-center justify-between gap-2 bg-white">
              <div class="flex items-center gap-2">
                <span class="relative flex h-3 w-3">
                  <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-rose-400 opacity-75"></span>
                  <span class="relative inline-flex rounded-full h-3 w-3 bg-rose-600"></span>
                </span>
                <span id="tripStatusBadge" class="text-xs sm:text-sm font-bold text-slate-800">Ready to match nearby lady drivers</span>
              </div>
              <div id="tripPinBadge" class="px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-extrabold tracking-wider">
                RIDE PIN: <span id="ridePinValue">7492</span>
              </div>
            </div>

            <!-- Simulated City Canvas -->
            <div class="city-map-bg relative h-64 sm:h-72 w-full p-4 select-none overflow-hidden">
              <!-- Decorative Road Lines -->
              <svg class="absolute inset-0 w-full h-full pointer-events-none" viewBox="0 0 600 280" preserveAspectRatio="none">
                <path d="M 65 215 Q 230 150 310 140 T 525 65" fill="none" stroke="#e11d48" stroke-width="4" stroke-dasharray="8 6" opacity="0.55" />
                <path d="M 0 190 L 600 110" fill="none" stroke="#cbd5e1" stroke-width="2" opacity="0.5" />
                <path d="M 180 0 L 380 280" fill="none" stroke="#cbd5e1" stroke-width="2" opacity="0.5" />
              </svg>

              <!-- Pickup Marker -->
              <div class="absolute left-[10%] bottom-[20%] flex flex-col items-center">
                <div class="px-2.5 py-1 rounded-lg bg-slate-900 text-white text-[11px] font-semibold shadow mb-1 max-w-[140px] truncate" id="mapPickupLabel">
                  Victoria Island
                </div>
                <div class="w-4 h-4 rounded-full bg-emerald-500 border-2 border-white shadow-md"></div>
              </div>

              <!-- Destination Marker -->
              <div class="absolute right-[10%] top-[18%] flex flex-col items-center">
                <div class="px-2.5 py-1 rounded-lg bg-rose-700 text-white text-[11px] font-semibold shadow mb-1 max-w-[140px] truncate" id="mapDropoffLabel">
                  Lekki Phase 1
                </div>
                <div class="w-4 h-4 rounded-full bg-rose-600 border-2 border-white shadow-md"></div>
              </div>

              <!-- Moving Lady Driver Car Marker -->
              <div id="driverCarMarker" class="absolute left-[38%] top-[46%] transition-all duration-700 ease-out flex flex-col items-center">
                <div class="relative flex items-center justify-center">
                  <span class="pulse-ring absolute w-11 h-11 rounded-full bg-rose-400/40"></span>
                  <div class="relative w-10 h-10 rounded-2xl bg-rose-600 text-white shadow-lg border-2 border-white flex items-center justify-center font-bold text-xs float-slow">
                    🚗
                  </div>
                </div>
                <span id="mapCarCaption" class="mt-1 px-2 py-0.5 rounded-full bg-white/95 border border-rose-200 text-[10px] font-bold text-rose-800 shadow-sm">
                  Amaka • 4 min
                </span>
              </div>
            </div>

            <!-- Active Driver / Ride Action Bar -->
            <div id="matchedDriverCard" class="p-4 sm:p-5 bg-rose-50/40 border-t border-rose-100">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div class="flex items-center gap-3.5">
                  <img
                    id="driverAvatar"
                    src="https://placehold.co/96x96/ffe4ec/9f1239?text=AK"
                    alt="Lady Driver Profile"
                    onerror="this.src='https://placehold.co/96x96/ffe4ec/9f1239?text=LR'"
                    class="w-14 h-14 rounded-2xl object-cover border-2 border-rose-200 shrink-0"
                  />
                  <div>
                    <div class="flex flex-wrap items-center gap-2">
                      <h3 id="driverName" class="font-bold text-slate-900 text-base">Amaka Kalu</h3>
                      <span class="px-2 py-0.5 rounded-full text-[11px] font-bold bg-rose-100 text-rose-700">✓ ID Verified Lady</span>
                      <span id="driverRating" class="text-xs font-semibold text-amber-600">★ 4.98 (412 trips)</span>
                    </div>
                    <p id="driverVehicleInfo" class="text-xs text-slate-600 mt-0.5">
                      Silver Toyota Corolla • Plate: <strong class="text-slate-800">LAG-482-WN</strong> • Speaks English &amp; Igbo
                    </p>
                  </div>
                </div>

                <div class="flex items-center gap-2 self-end sm:self-center">
                  <button
                    type="button"
                    onclick="shareLiveTrip()"
                    class="px-3.5 py-2 rounded-xl bg-white hover:bg-rose-50 text-rose-700 border border-rose-200 text-xs font-bold transition">
                    Share Trip
                  </button>
                  <button
                    id="rideActionBtn"
                    type="button"
                    onclick="advanceRideStage()"
                    class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold shadow transition">
                    Start Simulated Trip
                  </button>
                </div>
              </div>
            </div>
          </div>

          <!-- Nearby Available Lady Drivers Roster -->
          <div class="bg-white rounded-3xl border border-rose-100 shadow-sm p-5">
            <div class="flex items-center justify-between mb-3">
              <h3 class="text-sm font-bold text-slate-900">Verified Lady Drivers Nearby</h3>
              <span class="text-xs text-slate-500">Tap a driver to request</span>
            </div>
            <div id="nearbyDriversList" class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <!-- Populated dynamically by JS -->
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- ==================== TAB 2: LADY DRIVER REGISTRATION ==================== -->
    <section id="driverSection" class="hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

        <!-- Left Column: Lady Driver Registration Form -->
        <div class="lg:col-span-7 bg-white rounded-3xl border border-rose-100 shadow-sm p-5 sm:p-7">
          <div class="border-b border-rose-100 pb-4 mb-5">
            <span class="inline-block px-2.5 py-1 rounded-full text-xs font-bold bg-rose-100 text-rose-700 mb-2">
              Lady Driver Onboarding
            </span>
            <h2 class="text-2xl font-extrabold text-slate-900">Register as a Lady Driver</h2>
            <p class="text-xs sm:text-sm text-slate-600 mt-1">
              Drive on your own schedule with female-only passengers, clear earnings, and dedicated women’s support.
            </p>
          </div>

          <form id="driverRegisterForm" onsubmit="handleDriverRegistration(event)" class="space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="driverFullName" class="block text-xs font-semibold text-slate-700 mb-1">Full Legal Name *</label>
                <input
                  id="driverFullName"
                  type="text"
                  required
                  placeholder="e.g., Zainab Bello"
                  class="w-full px-3.5 py-2.5 rounded-2xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-none text-sm"
                />
              </div>

              <div>
                <label for="driverPhone" class="block text-xs font-semibold text-slate-700 mb-1">Mobile Number (WhatsApp) *</label>
                <input
                  id="driverPhone"
                  type="tel"
                  required
                  placeholder="e.g., +234 809 123 4567"
                  class="w-full px-3.5 py-2.5 rounded-2xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-none text-sm"
                />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="driverCity" class="block text-xs font-semibold text-slate-700 mb-1">Primary Operating City / Zone *</label>
                <select
                  id="driverCity"
                  class="w-full px-3.5 py-2.5 rounded-2xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-none text-sm bg-white">
                  <option value="Lagos — Mainland & Island">Lagos — Mainland &amp; Island</option>
                  <option value="Abuja — Wuse, Maitama & Garki">Abuja — Wuse, Maitama &amp; Garki</option>
                  <option value="Port Harcourt — GRA & Trans Amadi">Port Harcourt — GRA &amp; Trans Amadi</option>
                  <option value="Ibadan — Bodija & Ring Road">Ibadan — Bodija &amp; Ring Road</option>
                </select>
              </div>

              <div>
                <label for="driverLicenseNo" class="block text-xs font-semibold text-slate-700 mb-1">Driver’s License Number *</label>
                <input
                  id="driverLicenseNo"
                  type="text"
                  required
                  placeholder="e.g., ABC123456XY"
                  class="w-full px-3.5 py-2.5 rounded-2xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-none text-sm uppercase"
                />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
              <div>
                <label for="vehicleMakeModel" class="block text-xs font-semibold text-slate-700 mb-1">Vehicle Make &amp; Model *</label>
                <input
                  id="vehicleMakeModel"
                  type="text"
                  required
                  placeholder="e.g., Hyundai Elantra"
                  class="w-full px-3.5 py-2.5 rounded-2xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-none text-sm"
                />
              </div>

              <div>
                <label for="vehicleColor" class="block text-xs font-semibold text-slate-700 mb-1">Vehicle Color *</label>
                <input
                  id="vehicleColor"
                  type="text"
                  required
                  placeholder="e.g., Pearl White"
                  class="w-full px-3.5 py-2.5 rounded-2xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-none text-sm"
                />
              </div>

              <div>
                <label for="vehiclePlate" class="block text-xs font-semibold text-slate-700 mb-1">Plate Number *</label>
                <input
                  id="vehiclePlate"
                  type="text"
                  required
                  placeholder="e.g., KRD-891-LR"
                  class="w-full px-3.5 py-2.5 rounded-2xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-none text-sm uppercase"
                />
              </div>
            </div>

            <!-- Safety & Women-Only Commitments -->
            <div class="bg-rose-50/70 rounded-2xl p-4 border border-rose-100 space-y-2.5">
              <div class="text-xs font-bold text-rose-900">Mandatory Lady Driver Safety Standards</div>
              <label class="flex items-start gap-2.5 text-xs text-slate-700 cursor-pointer">
                <input id="confirmWomanDriver" type="checkbox" required class="mt-0.5 rounded text-rose-600 focus:ring-rose-500 w-4 h-4" />
                <span>I confirm I am a woman driver and agree to complete live selfie &amp; ID verification before going online.</span>
              </label>
              <label class="flex items-start gap-2.5 text-xs text-slate-700 cursor-pointer">
                <input id="confirmSafetyProtocol" type="checkbox" required class="mt-0.5 rounded text-rose-600 focus:ring-rose-500 w-4 h-4" />
                <span>I agree to uphold child-lock safety, PIN verification, and respectful conduct for all female riders.</span>
              </label>
            </div>

            <button
              type="submit"
              class="w-full py-3.5 px-6 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm shadow-lg shadow-rose-200 transition-all">
              Submit Lady Driver Application
            </button>
          </form>
        </div>

        <!-- Right Column: Newly Registered Lady Drivers & Benefits -->
        <div class="lg:col-span-5 space-y-5">
          <div class="bg-white rounded-3xl border border-rose-100 shadow-sm p-5 sm:p-6">
            <div class="flex items-center justify-between mb-3">
              <h3 class="text-base font-bold text-slate-900">Recently Registered Lady Drivers</h3>
              <span id="registeredCountBadge" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-rose-100 text-rose-700">3 active</span>
            </div>
            <p class="text-xs text-slate-500 mb-4">
              Applications submitted here are added to our live roster so you can test matching immediately.
            </p>
            <div id="registeredDriversFeed" class="space-y-3 max-h-96 overflow-y-auto pr-1">
              <!-- Populated by JS -->
            </div>
          </div>

          <div class="bg-gradient-to-br from-rose-700 to-rose-900 text-white rounded-3xl p-5 sm:p-6 shadow-md">
            <h3 class="text-base font-bold">Why Ladies Love Driving With Us</h3>
            <ul class="mt-3 space-y-2 text-xs sm:text-sm text-rose-100">
              <li class="flex items-start gap-2">
                <span class="font-bold text-white">✓</span>
                <span>Only pick up verified women passengers—no awkward late-night refusals.</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="font-bold text-white">✓</span>
                <span>Instant SOS &amp; 24/7 women-led dispatch desk support.</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="font-bold text-white">✓</span>
                <span>Flexible hours for school runs, errands, or full-time earning.</span>
              </li>
            </ul>
          </div>
        </div>

      </div>
    </section>

    <!-- ==================== TAB 3: SAFETY PROMISE ==================== -->
    <section id="safetySection" class="hidden space-y-6">
      <div class="bg-white rounded-3xl border border-rose-100 shadow-sm p-6 sm:p-8">
        <div class="max-w-3xl">
          <span class="inline-block px-3 py-1 rounded-full text-xs font-bold bg-rose-100 text-rose-700 mb-2">
            Built Around Women’s Safety
          </span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900">How Ladies Ride Protects Every Journey</h2>
          <p class="text-sm text-slate-600 mt-2">
            Every feature in Ladies Ride is designed to reduce vulnerability during pickup, transit, and drop-off.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-5 mt-6">
          <div class="p-5 rounded-2xl bg-rose-50/60 border border-rose-100">
            <div class="w-10 h-10 rounded-xl bg-rose-600 text-white flex items-center justify-center font-bold mb-3">1</div>
            <h3 class="font-bold text-slate-900 text-base">Strict Lady Verification</h3>
            <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">
              Every driver undergoes identity verification, license validation, vehicle inspection, and periodic liveness checks.
            </p>
          </div>

          <div class="p-5 rounded-2xl bg-rose-50/60 border border-rose-100">
            <div class="w-10 h-10 rounded-xl bg-rose-600 text-white flex items-center justify-center font-bold mb-3">2</div>
            <h3 class="font-bold text-slate-900 text-base">4-Digit Ride PIN &amp; Share</h3>
            <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">
              Confirm your 4-digit PIN before stepping into the car and broadcast live GPS tracking to family or friends with one tap.
            </p>
          </div>

          <div class="p-5 rounded-2xl bg-rose-50/60 border border-rose-100">
            <div class="w-10 h-10 rounded-xl bg-rose-600 text-white flex items-center justify-center font-bold mb-3">3</div>
            <h3 class="font-bold text-slate-900 text-base">One-Tap SOS &amp; Escort Mode</h3>
            <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">
              Instant emergency alert triggers audio/location logging, alerts your trusted contact, and connects you to rapid response.
            </p>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="bg-white border-t border-rose-100 py-6 mt-auto">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-500">
      <div>
        <strong class="text-slate-800">Ladies Ride</strong> — Safe women-only mobility &amp; empowering lady drivers.
      </div>
      <div class="flex items-center gap-4">
        <button type="button" onclick="switchTab('rider')" class="hover:text-rose-600 font-medium">Book Ride</button>
        <button type="button" onclick="switchTab('driver')" class="hover:text-rose-600 font-medium">Driver Signup</button>
        <button type="button" onclick="switchTab('safety')" class="hover:text-rose-600 font-medium">Safety</button>
      </div>
    </div>
  </footer>

  <!-- Application Logic -->
  <script>
    // Initial verified lady drivers dataset
    const state = {
      selectedTier: 'Classic',
      priceMultiplier: 1,
      baseFare: 3200,
      rideStage: 'idle', // 'idle' | 'matched' | 'in_progress' | 'completed'
      drivers: [
        {
          id: 'drv-1',
          name: 'Amaka Kalu',
          initials: 'AK',
          city: 'Lagos — Mainland & Island',
          rating: '4.98',
          trips: 412,
          eta: '4 min',
          vehicle: 'Silver Toyota Corolla',
          color: 'Silver',
          plate: 'LAG-482-WN',
          languages: 'English & Igbo',
          status: 'Verified Lady'
        },
        {
          id: 'drv-2',
          name: 'Zainab Bello',
          initials: 'ZB',
          city: 'Lagos — Mainland & Island',
          rating: '4.95',
          trips: 289,
          eta: '6 min',
          vehicle: 'Blue Honda Civic',
          color: 'Blue',
          plate: 'EPE-309-LR',
          languages: 'English & Hausa',
          status: 'Verified Lady'
        },
        {
          id: 'drv-3',
          name: 'Folasade Adeyemi',
          initials: 'FA',
          city: 'Lagos — Mainland & Island',
          rating: '4.99',
          trips: 634,
          eta: '5 min',
          vehicle: 'Pearl White Lexus RX',
          color: 'Pearl White',
          plate: 'IKJ-714-WN',
          languages: 'English & Yoruba',
          status: 'Verified Lady'
        }
      ],
      activeDriverIndex: 0
    };

    let toastTimeout = null;

    /**
     * Displays a non-blocking toast notification banner.
     */
    function showToast(message, type = 'info') {
      try {
        const banner = document.getElementById('toastBanner');
        const inner = document.getElementById('toastInner');
        const icon = document.getElementById('toastIcon');
        const msgEl = document.getElementById('toastMessage');

        msgEl.textContent = message;

        if (type === 'error' || type === 'sos') {
          inner.className = 'flex items-start gap-3 p-4 rounded-2xl shadow-xl border bg-red-50 border-red-300 text-red-950';
          icon.className = 'mt-0.5 shrink-0 w-6 h-6 rounded-full bg-red-600 text-white flex items-center justify-center font-bold text-xs';
          icon.textContent = '!';
        } else if (type === 'success') {
          inner.className = 'flex items-start gap-3 p-4 rounded-2xl shadow-xl border bg-emerald-50 border-emerald-300 text-emerald-950';
          icon.className = 'mt-0.5 shrink-0 w-6 h-6 rounded-full bg-emerald-600 text-white flex items-center justify-center font-bold text-xs';
          icon.textContent = '✓';
        } else {
          inner.className = 'flex items-start gap-3 p-4 rounded-2xl shadow-xl border bg-white border-rose-200 text-slate-800';
          icon.className = 'mt-0.5 shrink-0 w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center font-bold text-xs';
          icon.textContent = '♥';
        }

        banner.classList.remove('hidden');
        clearTimeout(toastTimeout);
        toastTimeout = setTimeout(() => {
          hideToast();
        }, 4500);
      } catch (err) {
        console.error('Toast error:', err);
      }
    }

    function hideToast() {
      const banner = document.getElementById('toastBanner');
      if (banner) banner.classList.add('hidden');
    }

    /**
     * Switches between 'rider', 'driver', and 'safety' views.
     */
    function switchTab(tabName) {
      const riderSec = document.getElementById('riderSection');
      const driverSec = document.getElementById('driverSection');
      const safetySec = document.getElementById('safetySection');

      const navRider = document.getElementById('navRiderBtn');
      const navDriver = document.getElementById('navDriverBtn');
      const navSafety = document.getElementById('navSafetyBtn');

      riderSec.classList.add('hidden');
      driverSec.classList.add('hidden');
      safetySec.classList.add('hidden');

      const inactiveClass = 'px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition-all text-slate-700 hover:text-rose-700';
      const activeClass = 'px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-rose-600 text-white shadow-sm';

      if (navRider) navRider.className = inactiveClass;
      if (navDriver) navDriver.className = inactiveClass;
      if (navSafety) navSafety.className = 'hidden md:inline-flex px-4 py-2 rounded-xl text-sm font-semibold transition-all text-slate-700 hover:text-rose-700';

      if (tabName === 'driver') {
        driverSec.classList.remove('hidden');
        if (navDriver) navDriver.className = activeClass;
      } else if (tabName === 'safety') {
        safetySec.classList.remove('hidden');
        if (navSafety) navSafety.className = 'hidden md:inline-flex px-4 py-2 rounded-xl text-sm font-semibold transition-all bg-rose-600 text-white shadow-sm';
      } else {
        riderSec.classList.remove('hidden');
        if (navRider) navRider.className = activeClass;
      }
    }

    /**
     * Updates fare estimates dynamically based on pickup/destination text length.
     */
    function updateEstimate() {
      try {
        const pickup = (document.getElementById('pickupInput')?.value || '').trim();
        const dropoff = (document.getElementById('dropoffInput')?.value || '').trim();
        const combinedLen = pickup.length + dropoff.length;

        // Deterministic distance-like fare calculation in NGN (₦)
        const base = Math.max(2400, Math.round((2200 + combinedLen * 28) / 100) * 100);
        state.baseFare = base;

        const classicPrice = Math.round(base / 100) * 100;
        const comfortPrice = Math.round((base * 1.35) / 100) * 100;
        const schoolPrice = Math.round((base * 1.5) / 100) * 100;

        document.getElementById('priceClassic').textContent = `₦${classicPrice.toLocaleString()}`;
        document.getElementById('priceComfort').textContent = `₦${comfortPrice.toLocaleString()}`;
        document.getElementById('priceSchoolRun').textContent = `₦${schoolPrice.toLocaleString()}`;

        document.getElementById('mapPickupLabel').textContent = pickup || 'Pickup';
        document.getElementById('mapDropoffLabel').textContent = dropoff || 'Destination';
      } catch (err) {
        console.error('Estimate update error:', err);
      }
    }

    /**
     * Handles selecting a ride tier button.
     */
    function selectTier(btnEl) {
      document.querySelectorAll('.tier-btn').forEach((btn) => {
        btn.className = 'tier-btn p-3 rounded-2xl border border-slate-200 bg-white hover:border-rose-300 text-left transition';
        const priceSpan = btn.querySelector('div:last-child');
        if (priceSpan) priceSpan.className = priceSpan.className.replace('text-rose-700', 'text-slate-800');
      });

      btnEl.className = 'tier-btn p-3 rounded-2xl border-2 border-rose-600 bg-rose-50/70 text-left transition';
      const activePriceSpan = btnEl.querySelector('div:last-child');
      if (activePriceSpan) activePriceSpan.className = activePriceSpan.className.replace('text-slate-800', 'text-rose-700');

      state.selectedTier = btnEl.getAttribute('data-tier') || 'Classic';
      state.priceMultiplier = parseFloat(btnEl.getAttribute('data-mult') || '1');
      updateEstimate();
    }

    /**
     * Generates a fresh 4-digit ride verification PIN.
     */
    function generatePin() {
      const pin = Math.floor(1000 + Math.random() * 9000);
      document.getElementById('ridePinValue').textContent = String(pin);
      return pin;
    }

    /**
     * Renders the matched driver card & updates the simulated map marker.
     */
    function renderMatchedDriver() {
      const driver = state.drivers[state.activeDriverIndex] || state.drivers[0];
      if (!driver) return;

      document.getElementById('driverAvatar').src = `https://placehold.co/96x96/ffe4ec/9f1239?text=${encodeURIComponent(driver.initials)}`;
      document.getElementById('driverName').textContent = driver.name;
      document.getElementById('driverRating').textContent = `★ ${driver.rating} (${driver.trips} trips)`;
      document.getElementById('driverVehicleInfo').innerHTML =
        `${escapeHtml(driver.vehicle)} • Plate: <strong class="text-slate-800">${escapeHtml(driver.plate)}</strong> • ${escapeHtml(driver.languages)}`;
      document.getElementById('mapCarCaption').textContent = `${driver.name.split(' ')[0]} • ${driver.eta}`;
    }

    /**
     * Selects a specific lady driver from the nearby roster.
     */
    function selectNearbyDriver(index) {
      if (index < 0 || index >= state.drivers.length) return;
      state.activeDriverIndex = index;
      state.rideStage = 'matched';
      generatePin();
      renderMatchedDriver();
      setCarPosition('pickup');
      document.getElementById('tripStatusBadge').textContent = `${state.drivers[index].name} is heading to your pickup`;
      document.getElementById('rideActionBtn').textContent = 'Start Simulated Trip';
      showToast(`Matched with ${state.drivers[index].name} (${state.drivers[index].vehicle}). Share your PIN before boarding.`, 'success');
    }

    /**
     * Moves the car icon along the simulated map route.
     */
    function setCarPosition(stage) {
      const car = document.getElementById('driverCarMarker');
      if (!car) return;

      if (stage === 'pickup') {
        car.style.left = '16%';
        car.style.top = '66%';
      } else if (stage === 'enroute') {
        car.style.left = '52%';
        car.style.top = '42%';
      } else if (stage === 'arrived') {
        car.style.left = '80%';
        car.style.top = '22%';
      } else {
        car.style.left = '38%';
        car.style.top = '46%';
      }
    }

    /**
     * Handles booking a ride form submission.
     */
    function handleBookRide(event) {
      event.preventDefault();
      try {
        const pickup = document.getElementById('pickupInput').value.trim();
        const dropoff = document.getElementById('dropoffInput').value.trim();
        const autoShare = document.getElementById('autoShareCheck').checked;
        const contact = document.getElementById('trustedContactInput').value.trim();

        if (!pickup || !dropoff) {
          showToast('Please enter both pickup and destination locations.', 'error');
          return;
        }

        // Cycle or pick a verified lady driver
        state.activeDriverIndex = (state.activeDriverIndex + 1) % state.drivers.length;
        state.rideStage = 'matched';
        const pin = generatePin();
        renderMatchedDriver();
        setCarPosition('pickup');

        const driver = state.drivers[state.activeDriverIndex];
        document.getElementById('tripStatusBadge').textContent = `${driver.name} matched • PIN ${pin}`;
        document.getElementById('rideActionBtn').textContent = 'Start Simulated Trip';

        if (autoShare && contact) {
          showToast(`Ride matched with ${driver.name}! Live trip & PIN ${pin} shared with ${contact}.`, 'success');
        } else {
          showToast(`Ride matched with ${driver.name}! Confirm PIN ${pin} with your driver.`, 'success');
        }
      } catch (err) {
        console.error('Booking error:', err);
        showToast('Could not complete ride request. Please try again.', 'error');
      }
    }

    /**
     * Advances the simulated trip through stages: matched -> in_progress -> completed.
     */
    function advanceRideStage() {
      const btn = document.getElementById('rideActionBtn');
      const badge = document.getElementById('tripStatusBadge');
      const driver = state.drivers[state.activeDriverIndex] || state.drivers[0];

      if (state.rideStage === 'idle' || state.rideStage === 'matched') {
        state.rideStage = 'in_progress';
        setCarPosition('enroute');
        badge.textContent = `Trip in progress with ${driver.name} — Live GPS active`;
        btn.textContent = 'Complete Trip';
        showToast(`Trip started with ${driver.name}. Safe travels!`, 'info');
      } else if (state.rideStage === 'in_progress') {
        state.rideStage = 'completed';
        setCarPosition('arrived');
        badge.textContent = `Arrived safely at destination • Trip completed`;
        btn.textContent = 'Book Another Ride';
        showToast(`You arrived safely! Thank you for riding with Ladies Ride.`, 'success');
      } else {
        state.rideStage = 'idle';
        setCarPosition('default');
        generatePin();
        badge.textContent = 'Ready to match nearby lady drivers';
        btn.textContent = 'Start Simulated Trip';
      }
    }

    /**
     * Shares live trip details with trusted contact.
     */
    function shareLiveTrip() {
      const contact = document.getElementById('trustedContactInput').value.trim() || 'your trusted contact';
      const pin = document.getElementById('ridePinValue').textContent;
      const driver = state.drivers[state.activeDriverIndex] || state.drivers[0];
      showToast(`Live route, car plate (${driver.plate}), and PIN ${pin} sent to ${contact}.`, 'success');
    }

    /**
     * Triggers a simulated SOS safety alert.
     */
    function triggerSosDemo() {
      const contact = document.getElementById('trustedContactInput')?.value.trim() || 'Trusted Contact';
      showToast(`SOS ALERT ARMED: Location & trip log shared with ${contact} and Ladies Ride 24/7 safety desk.`, 'sos');
    }

    /**
     * Handles Lady Driver registration form submission and adds driver to live roster.
     */
    function handleDriverRegistration(event) {
      event.preventDefault();
      try {
        const fullName = document.getElementById('driverFullName').value.trim();
        const phone = document.getElementById('driverPhone').value.trim();
        const city = document.getElementById('driverCity').value;
        const licenseNo = document.getElementById('driverLicenseNo').value.trim().toUpperCase();
        const vehicleMakeModel = document.getElementById('vehicleMakeModel').value.trim();
        const vehicleColor = document.getElementById('vehicleColor').value.trim();
        const plate = document.getElementById('vehiclePlate').value.trim().toUpperCase();

        if (!fullName || !phone || !licenseNo || !vehicleMakeModel || !vehicleColor || !plate) {
          showToast('Please fill in all required lady driver fields.', 'error');
          return;
        }

        const parts = fullName.split(/\s+/);
        const initials = parts.length > 1
          ? (parts[0][0] + parts[parts.length - 1][0]).toUpperCase()
          : fullName.slice(0, 2).toUpperCase();

        const newDriver = {
          id: `drv-${Date.now()}`,
          name: fullName,
          initials,
          city,
          rating: '5.00',
          trips: 1,
          eta: '3 min',
          vehicle: `${vehicleColor} ${vehicleMakeModel}`,
          color: vehicleColor,
          plate,
          languages: 'English',
          status: 'New Verified Lady'
        };

        state.drivers.unshift(newDriver);
        state.activeDriverIndex = 0;

        renderDriversUI();
        renderMatchedDriver();

        document.getElementById('driverRegisterForm').reset();
        showToast(`${fullName} is now registered as a Lady Driver and available for ride requests!`, 'success');
      } catch (err) {
        console.error('Driver registration error:', err);
        showToast('Error submitting registration. Please check your details.', 'error');
      }
    }

    /**
     * Renders both the nearby drivers cards (rider tab) and registered drivers feed (driver tab).
     */
    function renderDriversUI() {
      const nearbyContainer = document.getElementById('nearbyDriversList');
      const feedContainer = document.getElementById('registeredDriversFeed');
      const countBadge = document.getElementById('registeredCountBadge');

      if (countBadge) {
        countBadge.textContent = `${state.drivers.length} active`;
      }

      if (nearbyContainer) {
        const topThree = state.drivers.slice(0, 3);
        nearbyContainer.innerHTML = topThree.map((drv, idx) => `
          <button
            type="button"
            onclick="selectNearbyDriver(${idx})"
            class="text-left p-3.5 rounded-2xl border border-rose-100 hover:border-rose-400 hover:bg-rose-50/50 transition flex flex-col justify-between gap-2">
            <div class="flex items-center gap-2.5">
              <div class="w-9 h-9 rounded-xl bg-rose-100 text-rose-700 font-bold text-xs flex items-center justify-center shrink-0">
                ${escapeHtml(drv.initials)}
              </div>
              <div class="min-w-0">
                <div class="text-xs font-bold text-slate-900 truncate">${escapeHtml(drv.name)}</div>
                <div class="text-[11px] text-amber-600 font-semibold">★ ${escapeHtml(drv.rating)} • ${escapeHtml(drv.eta)}</div>
              </div>
            </div>
            <div class="text-[11px] text-slate-600 truncate">${escapeHtml(drv.vehicle)} (${escapeHtml(drv.plate)})</div>
          </button>
        `).join('');
      }

      if (feedContainer) {
        feedContainer.innerHTML = state.drivers.map((drv) => `
          <div class="p-3.5 rounded-2xl border border-rose-100 bg-rose-50/30 flex items-center justify-between gap-3">
            <div class="flex items-center gap-3 min-w-0">
              <div class="w-10 h-10 rounded-xl bg-rose-600 text-white font-bold text-xs flex items-center justify-center shrink-0">
                ${escapeHtml(drv.initials)}
              </div>
              <div class="min-w-0">
                <div class="text-sm font-bold text-slate-900 truncate">${escapeHtml(drv.name)}</div>
                <div class="text-xs text-slate-600 truncate">${escapeHtml(drv.vehicle)} • <strong>${escapeHtml(drv.plate)}</strong></div>
                <div class="text-[11px] text-slate-500 truncate">${escapeHtml(drv.city)}</div>
              </div>
            </div>
            <span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-emerald-100 text-emerald-800 shrink-0">
              ${escapeHtml(drv.status)}
            </span>
          </div>
        `).join('');
      }
    }

    /**
     * Escapes HTML special characters to prevent XSS in dynamic content.
     */
    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    // Initialize app on load
    window.addEventListener('DOMContentLoaded', () => {
      updateEstimate();
      renderDriversUI();
      renderMatchedDriver();
    });
  </script>
</body>
</html>
