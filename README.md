<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nama Travel Anda | Private Driver & Tour Package</title>
  <script src="https://tailwindcss.com"></script>
  <style>
    html { scroll-behavior: smooth; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans">

  <!-- NAVBAR -->
  <header class="bg-white shadow-sm sticky top-0 z-50">
    <div class="max-w-6xl mx-auto px-4 py-4 flex justify-between items-center">
      <a href="#" class="text-xl font-extrabold text-sky-700 tracking-tight">
        NAMA TRAVEL <span class="text-amber-500">TOUR</span>
      </a>
      <nav class="hidden md:flex space-x-6 text-sm font-medium text-slate-600">
        <a href="#philosophy" class="hover:text-sky-700">Tentang Kami</a>
        <a href="#services" class="hover:text-sky-700">Layanan</a>
        <a href="#cars" class="hover:text-sky-700">Armada Mobil</a>
        <a href="#destinations" class="hover:text-sky-700">Destinasi</a>
        <a href="#reviews" class="hover:text-sky-700">Testimoni</a>
        <a href="#contact" class="hover:text-sky-700">Kontak</a>
      </nav>
      <a href="https://wa.me"
         target="_blank"
         class="bg-sky-700 hover:bg-sky-800 text-white text-sm font-semibold px-4 py-2 rounded-lg transition">
        Book Now
      </a>
    </div>
  </header>

  <!-- HERO SECTION -->
  <section class="bg-gradient-to-br from-sky-900 via-sky-800 to-slate-900 text-white py-20 px-4">
    <div class="max-w-5xl mx-auto text-center">
      <div class="flex flex-wrap justify-center gap-2 mb-5 text-xs font-semibold text-sky-200">
        <span class="bg-white/10 px-3 py-1 rounded-full">Adventure</span>
        <span class="bg-white/10 px-3 py-1 rounded-full">City Tour</span>
        <span class="bg-white/10 px-3 py-1 rounded-full">Airport Transfer</span>
        <span class="bg-white/10 px-3 py-1 rounded-full">Private Driver</span>
      </div>
      <h1 class="text-3xl md:text-5xl font-extrabold leading-tight mb-6">
        Jelajahi Wisata Terbaik Bersama Private Driver Profesional
      </h1>
      <p class="text-sky-100 text-base md:text-lg max-w-2xl mx-auto mb-8">
        Layanan sewa mobil bersih, nyaman, termasuk sopir berpengalaman dan ramah untuk liburan keluarga, perjalanan dinas, maupun antar-jemput bandara.
      </p>
      <div class="flex flex-col sm:flex-row justify-center gap-4">
        <a href="#cars" class="bg-amber-500 hover:bg-amber-600 text-slate-900 font-bold px-6 py-3 rounded-lg transition">
          Pilih Mobil Sekarang
        </a>
        <a href="#services" class="bg-white/10 hover:bg-white/20 border border-white/30 text-white font-semibold px-6 py-3 rounded-lg transition">
          Lihat Paket Layanan
        </a>
      </div>
    </div>
  </section>

  <!-- PHILOSOPHY -->
  <section id="philosophy" class="py-16 px-4 max-w-6xl mx-auto">
    <div class="text-center max-w-2xl mx-auto mb-12">
      <h2 class="text-2xl md:text-3xl font-bold text-slate-900 mb-3">Filosofi Layanan Kami</h2>
      <p class="text-slate-600">Sinergi antara armada terawat, sopir profesional, dan rute terbaik untuk menciptakan momen liburan yang berkesan.</p>
    </div>
    <div class="grid md:grid-cols-3 gap-6">
      <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-100">
        <h3 class="font-bold text-lg text-sky-800 mb-2">Mobil & Sopir Terbaik</h3>
        <p class="text-sm text-slate-600">Unit kendaraan selalu bersih, wangi, dan prima dengan sopir yang menguasai rute wisata serta ramah melayani.</p>
      </div>
      <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-100">
        <h3 class="font-bold text-lg text-sky-800 mb-2">Rute Wisata Fleksibel</h3>
        <p class="text-sm text-slate-600">Bebas mengatur jadwal perjalanan sesuai keinginan Anda, mulai dari wisata alam, kuliner, hingga pusat belanja.</p>
      </div>
      <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-100">
        <h3 class="font-bold text-lg text-sky-800 mb-2">Harga Jelas & Transparan</h3>
        <p class="text-sm text-slate-600">Tanpa biaya tersembunyi. Tersedia paket harian (*all-in* maupun mobil + sopir) sesuai anggaran perjalanan Anda.</p>
      </div>
    </div>
  </section>

  <!-- SERVICES -->
  <section id="services" class="py-16 px-4 bg-white">
    <div class="max-w-6xl mx-auto">
      <div class="text-center max-w-2xl mx-auto mb-12">
        <h2 class="text-2xl md:text-3xl font-bold text-slate-900 mb-3">Pilih Layanan Perjalanan Anda</h2>
        <p class="text-slate-600">Berbagai pilihan layanan transportasi dan paket wisata yang siap menemani kebutuhan Anda.</p>
      </div>

      <div class="grid md:grid-cols-3 gap-8 mb-10">
        <!-- Service 1 -->
        <div class="border border-slate-200 rounded-2xl p-6 flex flex-col justify-between hover:shadow-md transition">
          <div>
            <span class="text-xs font-bold uppercase text-sky-700 bg-sky-50 px-3 py-1 rounded-full">Tour Services</span>
            <h3 class="text-xl font-bold mt-4 mb-2">City Tour & Wisata Alam</h3>
            <p class="text-sm text-slate-600 mb-6">Nikmati perjalanan wisata sehari penuh ke destinasi favorit dengan penjemputan langsung di hotel atau stasiun.</p>
          </div>
          <a href="https://wa.me"
             target="_blank"
             class="block text-center bg-sky-700 hover:bg-sky-800 text-white font-semibold py-2.5 rounded-lg transition">
            Choose Service
          </a>
        </div>

        <!-- Service 2 -->
        <div class="border border-slate-200 rounded-2xl p-6 flex flex-col justify-between hover:shadow-md transition">
          <div>
            <span class="text-xs font-bold uppercase text-sky-700 bg-sky-50 px-3 py-1 rounded-full">Airport Transfer</span>
            <h3 class="text-xl font-bold mt-4 mb-2">Antar Jemput Bandara</h3>
            <p class="text-sm text-slate-600 mb-6">Layanan penjemputan dan pengantaran bandara yang aman, tepat waktu, dan bebas repot mencari transportasi mendadak.</p>
          </div>
          <a href="https://wa.me"
             target="_blank"
             class="block text-center bg-sky-700 hover:bg-sky-800 text-white font-semibold py-2.5 rounded-lg transition">
            Choose Service
          </a>
        </div>

        <!-- Service 3 -->
        <div class="border border-slate-200 rounded-2xl p-6 flex flex-col justify-between hover:shadow-md transition">
          <div>
            <span class="text-xs font-bold uppercase text-sky-700 bg-sky-50 px-3 py-1 rounded-full">Official & Wedding</span>
            <h3 class="text-xl font-bold mt-4 mb-2">Perjalanan Dinas & Wedding</h3>
            <p class="text-sm text-slate-600 mb-6">Armada eksekutif dan mobil pengantin dengan sopir berpakaian rapi untuk acara resmi maupun keperluan bisnis.</p>
          </div>
          <a href="https://wa.me"
             target="_blank"
             class="block text-center bg-sky-700 hover:bg-sky-800 text-white font-semibold py-2.5 rounded-lg transition">
            Choose Service
          </a>
        </div>
      </div>

      <!-- CUSTOM ITINERARY BANNER -->
      <div class="bg-sky-900 text-white rounded-2xl p-8 flex flex-col md:flex-row items-center justify-between gap-6">
        <div>
          <h3 class="text-2xl font-bold mb-2">Customize Your Itinerary</h3>
          <p class="text-sky-100 text-sm max-w-xl">Bebas tentukan destinasi favorit, jam berangkat, dan aktivitas liburan Anda sendiri. Tim kami siap membantu menyusun rute terbaik.</p>
        </div>
        <a href="https://wa.me"
           target="_blank"
           class="bg-amber-500 hover:bg-amber-600 text-slate-900 font-bold px-6 py-3 rounded-lg whitespace-nowrap transition">
          Send Your Travel Plan
        </a>
      </div>
    </div>
  </section>

  <!-- CARS FLEET -->
  <section id="cars" class="py-16 px-4 max-w-6xl mx-auto">
    <div class="text-center max-w-2xl mx-auto mb-12">
      <h2 class="text-2xl md:text-3xl font-bold text-slate-900 mb-3">Explore With Your Chosen Car</h2>
      <p class="text-slate-600">Pilih unit kendaraan yang sesuai dengan jumlah rombongan Anda (semua unit sudah termasuk sopir).</p>
    </div>

    <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
      <!-- Car 1 -->
      <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-200 flex flex-col justify-between">
        <div>
          <span class="text-xs font-semibold text-slate-500 uppercase">Regular Car</span>
          <h3 class="text-xl font-bold text-slate-900 mt-1 mb-3">Innova Reborn</h3>
          <ul class="text-sm text-slate-600 space-y-1 mb-6">
            <li>• Kapasitas: 4–6 Penumpang</li>
            <li>• Sudah termasuk Sopir (*Include Driver*)</li>
            <li>• AC Dingin & Kabin Luas</li>
          </ul>
        </div>
        <a href="https://wa.me"
           target="_blank"
           class="block text-center bg-sky-700 hover:bg-sky-800 text-white font-semibold py-2.5 rounded-lg transition">
          Booking Now
        </a>
      </div>

      <!-- Car 2 -->
      <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-200 flex flex-col justify-between">
        <div>
          <span class="text-xs font-semibold text-slate-500 uppercase">Regular Car</span>
          <h3 class="text-xl font-bold text-slate-900 mt-1 mb-3">New Avanza</h3>
          <ul class="text-sm text-slate-600 space-y-1 mb-6">
