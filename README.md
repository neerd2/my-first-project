<!doctype html>
<html class="h-full">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TradeHub - Global Personal Shopping</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    * { font-family: 'Inter', sans-serif; }
    .hero-bg { 
      background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%); 
    }
    .card-hover {
      transition: all 0.3s ease;
    }
    .card-hover:hover {
      transform: translateY(-8px);
      box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
    }
    .star-filled { color: #f59e0b; }
  </style>
</head>
<body class="bg-zinc-50 text-zinc-900">

  <!-- Navigation -->
  <nav class="bg-white border-b sticky top-0 z-50 shadow-sm">
    <div class="max-w-7xl mx-auto px-6 py-5 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 bg-blue-600 rounded-2xl flex items-center justify-center text-white">
          <i data-lucide="globe" class="w-6 h-6"></i>
        </div>
        <span class="text-3xl font-bold tracking-tight text-zinc-900">TradeHub</span>
      </div>

      <div class="hidden md:flex items-center gap-8 text-sm font-medium">
        <button onclick="showSection('home')" class="hover:text-blue-600 transition">Home</button>
        <button onclick="showSection('workers')" class="hover:text-blue-600 transition">Workers</button>
        <button onclick="showSection('requests')" class="hover:text-blue-600 transition">Requests</button>
        <button onclick="showSection('passes')" class="hover:text-blue-600 transition">Passes</button>
        <button onclick="showSection('orders')" class="hover:text-blue-600 transition">My Orders</button>
      </div>

      <div class="flex items-center gap-4">
        <button onclick="toggleLogin()" id="login-btn"
          class="px-6 py-2.5 font-semibold border border-zinc-300 rounded-2xl hover:bg-zinc-100 transition">
          Login
        </button>
        <button onclick="logout()" id="logout-btn" class="hidden px-6 py-2.5 font-semibold bg-red-500 text-white rounded-2xl hover:bg-red-600 transition">
          Logout
        </button>
      </div>
    </div>
  </nav>

  <!-- ====================== HOME PAGE ====================== -->
  <section id="section-home" class="max-w-7xl mx-auto px-6 py-12">

    <!-- Hero -->
    <div class="hero-bg rounded-3xl p-12 md:p-20 text-center mb-20">
      <h1 class="text-5xl md:text-6xl font-bold mb-6 leading-tight">
        Get Anything from<br>Anywhere in the World
      </h1>
      <p class="text-xl text-zinc-600 max-w-2xl mx-auto mb-10">
        Real local workers find the best prices, authentic products, and ship directly to your door.
      </p>
      <div class="flex flex-col sm:flex-row gap-4 justify-center">
        <button onclick="showSection('requests'); document.getElementById('create-request-modal').classList.remove('hidden');" 
          class="px-10 py-4 bg-blue-600 text-white font-semibold rounded-2xl text-lg hover:bg-blue-700 transition shadow-lg">
          Post a Request Now
        </button>
        <button onclick="showSection('workers')" 
          class="px-10 py-4 bg-white border border-zinc-300 font-semibold rounded-2xl text-lg hover:bg-zinc-50 transition">
          Browse Workers
        </button>
      </div>
    </div>

    <!-- Live Stats -->
    <div class="grid grid-cols-2 md:grid-cols-4 gap-6 mb-16">
      <div class="bg-white rounded-3xl p-6 text-center card-hover">
        <p class="text-4xl font-bold text-blue-600">1,847</p>
        <p class="text-zinc-500">Active Shoppers</p>
      </div>
      <div class="bg-white rounded-3xl p-6 text-center card-hover">
        <p class="text-4xl font-bold text-emerald-600">127</p>
        <p class="text-zinc-500">Workers Online</p>
      </div>
      <div class="bg-white rounded-3xl p-6 text-center card-hover">
        <p class="text-4xl font-bold text-amber-600">89</p>
        <p class="text-zinc-500">Requests Today</p>
      </div>
      <div class="bg-white rounded-3xl p-6 text-center card-hover">
        <p class="text-4xl font-bold text-purple-600">4.92</p>
        <p class="text-zinc-500">Average Rating</p>
      </div>
    </div>

    <!-- Categories -->
    <h2 class="text-2xl font-semibold mb-6">Popular Categories</h2>
    <div class="grid grid-cols-3 md:grid-cols-6 gap-4 mb-20">
      <div class="bg-white p-8 rounded-3xl text-center card-hover cursor-pointer">📱 Electronics</div>
      <div class="bg-white p-8 rounded-3xl text-center card-hover cursor-pointer">👟 Fashion & Sneakers</div>
      <div class="bg-white p-8 rounded-3xl text-center card-hover cursor-pointer">💄 Beauty & Skincare</div>
      <div class="bg-white p-8 rounded-3xl text-center card-hover cursor-pointer">🍜 Food & Spices</div>
      <div class="bg-white p-8 rounded-3xl text-center card-hover cursor-pointer">⌚ Luxury Watches</div>
      <div class="bg-white p-8 rounded-3xl text-center card-hover cursor-pointer">🎮 Gaming Gear</div>
    </div>

    <!-- Trending Requests -->
    <h2 class="text-2xl font-semibold mb-6">Trending Requests Right Now</h2>
    <div class="grid md:grid-cols-3 gap-6 mb-20" id="trending-list"></div>

    <!-- How It Works -->
    <h2 class="text-2xl font-semibold mb-8 text-center">How TradeHub Works</h2>
    <div class="grid md:grid-cols-3 gap-8">
      <div class="text-center">
        <div class="w-16 h-16 mx-auto bg-blue-100 rounded-2xl flex items-center justify-center mb-4">
          <i data-lucide="plus-circle" class="w-8 h-8 text-blue-600"></i>
        </div>
        <h3 class="font-semibold mb-2">1. Post Your Request</h3>
        <p class="text-zinc-600">Tell us what you want. Add photos and budget.</p>
      </div>
      <div class="text-center">
        <div class="w-16 h-16 mx-auto bg-emerald-100 rounded-2xl flex items-center justify-center mb-4">
          <i data-lucide="users" class="w-8 h-8 text-emerald-600"></i>
        </div>
        <h3 class="font-semibold mb-2">2. Workers Bid</h3>
        <p class="text-zinc-600">Local experts find the best price and options.</p>
      </div>
      <div class="text-center">
        <div class="w-16 h-16 mx-auto bg-amber-100 rounded-2xl flex items-center justify-center mb-4">
          <i data-lucide="truck" class="w-8 h-8 text-amber-600"></i>
        </div>
        <h3 class="font-semibold mb-2">3. Get It Delivered</h3>
        <p class="text-zinc-600">Gold Pass members get direct shipping.</p>
      </div>
    </div>
  </section>

  <!-- ====================== PASSES SECTION ====================== -->
  <section id="section-passes" class="max-w-7xl mx-auto px-6 py-16 hidden">
    <div class="text-center mb-12">
      <h2 class="text-4xl font-bold mb-3">Choose Your Pass</h2>
      <p class="text-zinc-600">Unlock faster responses, better workers, and direct shipping</p>
    </div>

    <div class="grid md:grid-cols-3 gap-8 max-w-5xl mx-auto">
      <!-- Bronze -->
      <div class="bg-white rounded-3xl p-8 border border-zinc-200 card-hover">
        <div class="w-14 h-14 bg-amber-100 rounded-2xl flex items-center justify-center mb-6">
          <i data-lucide="shield" class="w-8 h-8 text-amber-600"></i>
        </div>
        <h3 class="text-2xl font-bold mb-1">Bronze Pass</h3>
        <p class="text-3xl font-semibold mb-6">$4.99<span class="text-sm font-normal text-zinc-500">/month</span></p>
        <ul class="space-y-4 mb-8">
          <li class="flex items-center gap-3"><i data-lucide="check" class="w-5 h-5 text-emerald-500"></i> Faster worker responses</li>
          <li class="flex items-center gap-3"><i data-lucide="check" class="w-5 h-5 text-emerald-500"></i> Priority matching</li>
          <li class="flex items-center gap-3 text-zinc-400"><i data-lucide="x" class="w-5 h-5"></i> Best workers</li>
          <li class="flex items-center gap-3 text-zinc-400"><i data-lucide="x" class="w-5 h-5"></i> Direct shipping</li>
        </ul>
        <button class="w-full py-4 border border-zinc-300 rounded-2xl font-semibold hover:bg-zinc-50">Get Bronze</button>
      </div>

      <!-- Silver -->
      <div class="bg-white rounded-3xl p-8 border-2 border-blue-500 relative card-hover scale-105">
        <div class="absolute -top-3 right-6 bg-blue-600 text-white text-xs font-bold px-4 py-1 rounded-full">MOST POPULAR</div>
        <div class="w-14 h-14 bg-blue-100 rounded-2xl flex items-center justify-center mb-6">
          <i data-lucide="shield" class="w-8 h-8 text-blue-600"></i>
        </div>
        <h3 class="text-2xl font-bold mb-1">Silver Pass</h3>
        <p class="text-3xl font-semibold mb-6">$9.99<span class="text-sm font-normal text-zinc-500">/month</span></p>
        <ul class="space-y-4 mb-8">
          <li class="flex items-center gap-3"><i data-lucide="check" class="w-5 h-5 text-emerald-500"></i> Fastest responses</li>
          <li class="flex items-center gap-3"><i data-lucide="check" class="w-5 h-5 text-emerald-500"></i> Best workers (7+ stars)</li>
          <li class="flex items-center gap-3"><i data-lucide="check" class="w-5 h-5 text-emerald-500"></i> Lower commission (8%)</li>
          <li class="flex items-center gap-3 text-zinc-400"><i data-lucide="x" class="w-5 h-5"></i> Direct shipping</li>
        </ul>
        <button class="w-full py-4 bg-blue-600 text-white rounded-2xl font-semibold hover:bg-blue-700">Get Silver</button>
      </div>

      <!-- Gold -->
      <div class="bg-white rounded-3xl p-8 border border-amber-400 card-hover">
        <div class="w-14 h-14 bg-amber-100 rounded-2xl flex items-center justify-center mb-6">
          <i data-lucide="crown" class="w-8 h-8 text-amber-600"></i>
        </div>
        <h3 class="text-2xl font-bold mb-1">Gold Pass</h3>
        <p class="text-3xl font-semibold mb-6">$19.99<span class="text-sm font-normal text-zinc-500">/month</span></p>
        <ul class="space-y-4 mb-8">
          <li class="flex items-center gap-3"><i data-lucide="check" class="w-5 h-5 text-emerald-500"></i> Instant responses</li>
          <li class="flex items-center gap-3"><i data-lucide="check" class="w-5 h-5 text-emerald-500"></i> Top workers (9+ stars)</li>
          <li class="flex items-center gap-3"><i data-lucide="check" class="w-5 h-5 text-emerald-500"></i> Direct shipping to your address</li>
          <li class="flex items-center gap-3"><i data-lucide="check" class="w-5 h-5 text-emerald-500"></i> Free shipping insurance</li>
        </ul>
        <button class="w-full py-4 bg-amber-500 text-white rounded-2xl font-semibold hover:bg-amber-600">Get Gold</button>
      </div>
    </div>
  </section>

  <!-- Create Request Modal -->
  <div id="create-request-modal" class="hidden fixed inset-0 bg-black/70 flex items-center justify-center z-50 p-4">
    <div class="bg-white rounded-3xl p-8 max-w-lg w-full">
      <h2 class="text-2xl font-bold mb-6">Create New Request</h2>
      <button onclick="useAIHelper()" class="w-full mb-6 py-3 border border-blue-200 bg-blue-50 rounded-2xl text-blue-600 font-medium flex items-center justify-center gap-2">
        <i data-lucide="sparkles"></i> Use AI to Write Request
      </button>
      <!-- Form here (same as before) -->
    </div>
  </div>

  <script>
    function showSection(section) {
      document.querySelectorAll('section[id^="section-"]').forEach(s => s.classList.add('hidden'));
      document.getElementById(`section-${section}`).classList.remove('hidden');
    }

    function useAIHelper() {
      alert("🤖 AI Helper:\n\nOptimized Request:\n'I want a gaming laptop under $900 with at least 8 hours battery life from South Korea or Japan.'\n\nWould you like me to post this?");
    }

    function toggleLogin() {
      alert("Login system ready (Demo)");
    }

    function logout() {
      alert("Logged out successfully");
    }

    // Render Trending
    function renderTrending() {
      document.getElementById('trending-list').innerHTML = `
        <div class="bg-white rounded-3xl p-6 card-hover">
          <p class="text-emerald-600 font-medium">🇰🇷 South Korea</p>
          <p class="font-semibold text-lg mt-2">Samsung Galaxy S25 Ultra</p>
          <p class="text-zinc-500 text-sm">12 workers offering • Avg $920</p>
        </div>
        <div class="bg-white rounded-3xl p-6 card-hover">
          <p class="text-rose-600 font-medium">🇯🇵 Japan</p>
          <p class="font-semibold text-lg mt-2">Sony WH-1000XM6 Headphones</p>
          <p class="text-zinc-500 text-sm">19 offers • Fast shipping</p>
        </div>
        <div class="bg-white rounded-3xl p-6 card-hover">
          <p class="text-amber-600 font-medium">🇹🇭 Thailand</p>
          <p class="font-semibold text-lg mt-2">Premium Thai Spices Set</p>
          <p class="text-zinc-500 text-sm">Authentic • 8 offers</p>
        </div>
      `;
    }

    window.onload = () => {
      lucide.createIcons();
      renderTrending();
      showSection('home');
    };
  </script>
</body>
</html>
