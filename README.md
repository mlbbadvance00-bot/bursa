<!DOCTYPE html>
<html lang="id" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BursaNusantara - Simulasi Trading Saham</title>
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Crect width='180' height='180' rx='40' fill='%232962ff'/%3E%3Cpath d='M35 120 L70 85 L100 105 L145 55 M115 55 H145 V85' fill='none' stroke='white' stroke-width='14' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E">
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Crect width='180' height='180' rx='40' fill='%232962ff'/%3E%3Cpath d='M35 120 L70 85 L100 105 L145 55 M115 55 H145 V85' fill='none' stroke='white' stroke-width='14' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js untuk Grafik Interaktif -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        bgDark: '#0b0e14',
                        cardDark: '#151921',
                        borderDark: '#232936',
                        upGreen: '#00c805',
                        downRed: '#ff3b30',
                        accentBlue: '#2962ff'
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #0b0e14;
            color: #e2e8f0;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
        }
        /* Animasi Flash saat harga berubah */
        @keyframes flashGreen {
            0% { background-color: rgba(0, 200, 5, 0.35); }
            100% { background-color: transparent; }
        }
        @keyframes flashRed {
            0% { background-color: rgba(255, 59, 48, 0.35); }
            100% { background-color: transparent; }
        }
        .flash-up {
            animation: flashGreen 0.8s ease-out;
        }
        .flash-down {
            animation: flashRed 0.8s ease-out;
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #0b0e14;
        }
        ::-webkit-scrollbar-thumb {
            background: #2d3545;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #3f4a5f;
        }
        /* Animasi Marquee Berita */
        @keyframes marquee {
            0% { transform: translateX(100%); }
            100% { transform: translateX(-100%); }
        }
        .animate-marquee {
            display: inline-block;
            white-space: nowrap;
            animation: marquee 28s linear infinite;
        }
        .animate-marquee:hover {
            animation-play-state: paused;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- Navbar / Header -->
    <header class="bg-cardDark border-b border-borderDark sticky top-0 z-30">
        <div class="max-w-7xl mx-auto px-4 py-3 flex flex-col sm:flex-row justify-between items-center gap-3">
            <div class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-accentBlue flex items-center justify-center shadow-lg shadow-blue-500/20">
                    <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"></path>
                    </svg>
                </div>
                <div>
                    <h1 class="text-lg font-bold tracking-tight text-white">Bursa<span class="text-blue-400">Nusantara</span></h1>
                    <p class="text-[11px] text-slate-400 leading-none">Simulasi Trading Saham Real-Time</p>
                </div>
            </div>

            <!-- Kontrol Waktu & Kecepatan -->
            <div class="flex items-center gap-2 bg-bgDark px-3 py-1.5 rounded-xl border border-borderDark">
                <span class="text-xs text-slate-400 mr-1 hidden sm:inline">Hari ke-<span id="dayCount" class="text-white font-semibold">1</span></span>
                <button id="togglePlayBtn" onclick="togglePlay()" class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold transition">
                    <span id="playIcon">⏸</span>
                    <span id="playText">Pause</span>
                </button>
                <div class="flex bg-cardDark rounded-lg p-0.5 border border-borderDark">
                    <button id="speed1Btn" onclick="setSpeed(1)" class="px-2.5 py-1 rounded-md text-xs font-semibold bg-accentBlue text-white transition">1x</button>
                    <button id="speed2Btn" onclick="setSpeed(2)" class="px-2.5 py-1 rounded-md text-xs font-semibold text-slate-400 hover:text-white transition">2x</button>
                </div>
            </div>
        </div>

        <!-- Ticker Berita Pasar -->
        <div class="bg-[#10141c] border-t border-borderDark py-1.5 overflow-hidden relative flex items-center">
            <div class="bg-blue-600 text-white text-[10px] font-bold uppercase px-2.5 py-0.5 rounded-r-md z-10 shrink-0 shadow-md">
                Berita Pasar
            </div>
            <div class="overflow-hidden w-full ml-2">
                <div id="newsTicker" class="animate-marquee text-xs text-slate-300 font-medium">
                    Selamat datang di BursaNusantara! Pasar dibuka stabil hari ini. Gunakan modal Rp 100.000.000 dengan bijak.
                </div>
            </div>
        </div>
    </header>

    <!-- Notifikasi Toast (Pengganti alert) -->
    <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-xs w-full pointer-events-none"></div>

    <!-- Konten Utama -->
    <main class="max-w-7xl mx-auto px-4 py-5 w-full flex-grow space-y-5">

        <!-- Ringkasan Portofolio & Aset -->
        <section class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
            <!-- Sisa Saldo Kas -->
            <div class="bg-cardDark border border-borderDark rounded-2xl p-4 shadow-sm">
                <p class="text-xs text-slate-400 font-medium mb-1">Sisa Saldo Kas</p>
                <h2 id="cashBalance" class="text-lg sm:text-xl font-bold text-white truncate">Rp 100.000.000</h2>
            </div>
            <!-- Nilai Portofolio Saham -->
            <div class="bg-cardDark border border-borderDark rounded-2xl p-4 shadow-sm">
                <p class="text-xs text-slate-400 font-medium mb-1">Nilai Portofolio Saham</p>
                <h2 id="portfolioValue" class="text-lg sm:text-xl font-bold text-blue-400 truncate">Rp 0</h2>
            </div>
            <!-- Total Kekayaan -->
            <div class="bg-cardDark border border-borderDark rounded-2xl p-4 shadow-sm">
                <p class="text-xs text-slate-400 font-medium mb-1">Total Kekayaan (Ekuitas)</p>
                <h2 id="totalEquity" class="text-lg sm:text-xl font-bold text-white truncate">Rp 100.000.000</h2>
            </div>
            <!-- Total Profit/Loss -->
            <div class="bg-cardDark border border-borderDark rounded-2xl p-4 shadow-sm">
                <p class="text-xs text-slate-400 font-medium mb-1">Total Profit / Loss</p>
                <div class="flex flex-col sm:flex-row sm:items-baseline gap-1">
                    <h2 id="totalPL" class="text-lg sm:text-xl font-bold text-slate-300 truncate">Rp 0</h2>
                    <span id="totalPLPercent" class="text-xs font-semibold text-slate-400">(0.00%)</span>
                </div>
            </div>
        </section>

        <!-- Grid Utama: Tabel Saham & Panel Chart + Transaksi -->
        <section class="grid grid-cols-1 xl:grid-cols-12 gap-5 items-start">

            <!-- Tabel Presentasi Saham Real-Time (Kiri) -->
            <div class="xl:col-span-7 bg-cardDark border border-borderDark rounded-2xl overflow-hidden shadow-lg">
                <div class="px-4 py-3 border-b border-borderDark flex justify-between items-center bg-[#181d27]">
                    <h3 class="text-sm font-bold text-white">Daftar 10 Saham Pilihan</h3>
                    <span class="text-[11px] text-slate-400">Klik baris untuk lihat grafik</span>
                </div>
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="text-[11px] uppercase text-slate-400 border-b border-borderDark bg-[#12161e]">
                                <th class="py-3 px-3 sm:px-4 font-semibold">Kode / Perusahaan</th>
                                <th class="py-3 px-2 font-semibold hidden sm:table-cell">Sektor</th>
                                <th class="py-3 px-2 text-right font-semibold">Harga (Rp)</th>
                                <th class="py-3 px-2 text-right font-semibold">Perubahan</th>
                                <th class="py-3 px-2 text-center font-semibold">Lot Dimiliki</th>
                                <th class="py-3 px-3 sm:px-4 text-center font-semibold">Aksi</th>
                            </tr>
                        </thead>
                        <tbody id="stockTableBody" class="divide-y divide-borderDark text-xs sm:text-sm">
                            <!-- Baris saham akan diisi oleh JavaScript -->
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- Panel Grafik & Transaksi (Kanan) -->
            <div class="xl:col-span-5 flex flex-col gap-5">
                
                <!-- Card Grafik Interaktif -->
                <div class="bg-cardDark border border-borderDark rounded-2xl p-4 shadow-lg">
                    <div class="flex justify-between items-start mb-3">
                        <div>
                            <div class="flex items-center gap-2">
                                <h3 id="chartStockCode" class="text-xl font-bold text-white">BBCA</h3>
                                <span id="chartStockSector" class="text-[10px] px-2 py-0.5 rounded-full bg-slate-800 text-slate-300 border border-slate-700">Perbankan</span>
                            </div>
                            <p id="chartStockName" class="text-xs text-slate-400 mt-0.5">Bank Sentral Nusantara</p>
                        </div>
                        <div class="text-right">
                            <div id="chartStockPrice" class="text-lg font-bold text-white">Rp 9.500</div>
                            <div id="chartStockChange" class="text-xs font-semibold text-upGreen">▲ 0 (0.00%)</div>
                        </div>
                    </div>
                    <!-- Container Chart -->
                    <div class="relative w-full h-56 sm:h-64">
                        <canvas id="stockChart"></canvas>
                    </div>
                </div>

                <!-- Card Panel Transaksi Beli / Jual -->
                <div class="bg-cardDark border border-borderDark rounded-2xl p-4 shadow-lg">
                    <div class="flex justify-between items-center mb-3 pb-2 border-b border-borderDark">
                        <h3 class="text-sm font-bold text-white">Panel Transaksi: <span id="tradeCodeLabel" class="text-blue-400">BBCA</span></h3>
                        <span class="text-xs text-slate-400">1 Lot = 100 Lembar</span>
                    </div>

                    <!-- Tab Beli / Jual -->
                    <div class="grid grid-cols-2 gap-2 mb-4 bg-bgDark p-1 rounded-xl border border-borderDark">
                        <button id="tabBuy" onclick="setTradeMode('buy')" class="py-2 rounded-lg text-xs font-bold bg-upGreen text-black transition">BELI</button>
                        <button id="tabSell" onclick="setTradeMode('sell')" class="py-2 rounded-lg text-xs font-bold text-slate-400 hover:text-white transition">JUAL</button>
                    </div>

                    <!-- Input Jumlah Lot -->
                    <div class="space-y-3">
                        <div>
                            <div class="flex justify-between text-xs mb-1">
                                <label for="lotInput" class="text-slate-400 font-medium">Jumlah Lot</label>
                                <span class="text-slate-400">Dimiliki: <strong id="ownedLotLabel" class="text-white">0</strong> lot</span>
                            </div>
                            <input type="number" id="lotInput" min="1" value="1" oninput="updateTradeSummary()" class="w-full bg-bgDark border border-borderDark rounded-xl px-3 py-2.5 text-white font-semibold text-sm focus:outline-none focus:border-blue-500 transition">
                        </div>

                        <!-- Tombol Cepat Lot -->
                        <div class="grid grid-cols-4 gap-2">
                            <button onclick="setQuickLot(1)" class="py-1.5 rounded-lg bg-[#1d2330] hover:bg-[#2a3245] text-xs font-semibold text-slate-200 border border-borderDark transition">1 Lot</button>
                            <button onclick="setQuickLot(5)" class="py-1.5 rounded-lg bg-[#1d2330] hover:bg-[#2a3245] text-xs font-semibold text-slate-200 border border-borderDark transition">5 Lot</button>
                            <button onclick="setQuickLot(10)" class="py-1.5 rounded-lg bg-[#1d2330] hover:bg-[#2a3245] text-xs font-semibold text-slate-200 border border-borderDark transition">10 Lot</button>
                            <button onclick="setQuickLot('max')" class="py-1.5 rounded-lg bg-[#1d2330] hover:bg-[#2a3245] text-xs font-semibold text-blue-400 border border-borderDark transition">Maks</button>
                        </div>

                        <!-- Ringkasan Harga -->
                        <div class="bg-bgDark rounded-xl p-3 border border-borderDark space-y-1.5 text-xs">
                            <div class="flex justify-between">
                                <span class="text-slate-400">Harga per Lembar</span>
                                <span id="tradeUnitPrice" class="text-white font-medium">Rp 9.500</span>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-slate-400">Total Lembar Saham</span>
                                <span id="tradeTotalShares" class="text-white font-medium">100 lbr</span>
                            </div>
                            <div class="flex justify-between pt-1.5 border-t border-borderDark text-sm font-bold">
                                <span class="text-slate-300">Estimasi Total</span>
                                <span id="tradeTotalAmount" class="text-white">Rp 950.000</span>
                            </div>
                        </div>

                        <!-- Tombol Eksekusi -->
                        <button id="executeTradeBtn" onclick="executeTrade()" class="w-full py-3 rounded-xl font-bold text-sm bg-upGreen hover:brightness-110 text-black shadow-lg transition active:scale-[0.99]">
                            BELI BBCA SEKARANG
                        </button>
                    </div>
                </div>

            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-cardDark border-t border-borderDark py-3 mt-6 text-center text-xs text-slate-500">
        BursaNusantara &copy; 2026 - Game Simulasi Saham Interaktif (Data fiktif untuk edukasi & hiburan)
    </footer>

    <script>
        // --- KONFIGURASI AWAL & DATA SAHAM ---
        const INITIAL_CASH = 100000000; // Rp 100.000.000
        let cash = INITIAL_CASH;
        let selectedCode = 'BBCA';
        let tradeMode = 'buy'; // 'buy' atau 'sell'
        let isPlaying = true;
        let speedMultiplier = 1; // 1x atau 2x
        let dayCount = 1;
        let tickCount = 0;
        let gameInterval = null;
        let chartInstance = null;

        // Daftar 10 Saham Fiktif terinspirasi sektor nyata Indonesia
        const stocks = [
            { code: 'BBCA', name: 'Bank Sentral Nusantara', sector: 'Perbankan', price: 9500, openPrice: 9500, history: [], ownedLots: 0, lastChange: 0 },
            { code: 'TLKM', name: 'Telekomunikasi Indo', sector: 'Telekomunikasi', price: 3850, openPrice: 3850, history: [], ownedLots: 0, lastChange: 0 },
            { code: 'UNVR', name: 'Unilever Nusantara', sector: 'Konsumer', price: 3200, openPrice: 3200, history: [], ownedLots: 0, lastChange: 0 },
            { code: 'ASII', name: 'Astra Mandiri', sector: 'Otomotif', price: 5400, openPrice: 5400, history: [], ownedLots: 0, lastChange: 0 },
            { code: 'ADRO', name: 'Adaro Energi', sector: 'Pertambangan', price: 2750, openPrice: 2750, history: [], ownedLots: 0, lastChange: 0 },
            { code: 'GOTO', name: 'GoTekno Digital', sector: 'Teknologi', price: 110, openPrice: 110, history: [], ownedLots: 0, lastChange: 0 },
            { code: 'ICBP', name: 'Indofood Pangan', sector: 'Makanan', price: 10800, openPrice: 10800, history: [], ownedLots: 0, lastChange: 0 },
            { code: 'KLBF', name: 'Kalbe Sehat', sector: 'Farmasi', price: 1620, openPrice: 1620, history: [], ownedLots: 0, lastChange: 0 },
            { code: 'ANTM', name: 'Aneka Tambang', sector: 'Logam', price: 1850, openPrice: 1850, history: [], ownedLots: 0, lastChange: 0 },
            { code: 'BBRI', name: 'Bank Rakyat Jaya', sector: 'Perbankan', price: 5600, openPrice: 5600, history: [], ownedLots: 0, lastChange: 0 }
        ];

        // Daftar Berita Pasar yang memengaruhi sektor
        const marketNewsList = [
            { text: "Bank Sentral memangkas suku bunga acuan! Saham sektor Perbankan melesat naik.", sector: "Perbankan", impact: 0.045 },
            { text: "Permintaan batu bara global melonjak tajam, sektor Pertambangan diprediksi menguat.", sector: "Pertambangan", impact: 0.05 },
            { text: "Tren belanja digital meningkat 30% di kuartal ini, saham Teknologi diburu investor.", sector: "Teknologi", impact: 0.06 },
            { text: "Harga nikel & emas dunia menguat tajam! Sektor Logam panen sentimen positif.", sector: "Logam", impact: 0.045 },
            { text: "Penjualan mobil listrik nasional mencetak rekor baru, sektor Otomotif menguat.", sector: "Otomotif", impact: 0.04 },
            { text: "Daya beli masyarakat sedikit melambat, sektor Konsumer & Makanan mengalami tekanan.", sector: "Konsumer", impact: -0.035 },
            { text: "Kenaikan biaya distribusi bahan baku membebani margin emiten sektor Makanan.", sector: "Makanan", impact: -0.03 },
            { text: "Persaingan tarif data seluler memanas, saham Telekomunikasi bergerak volatil turun.", sector: "Telekomunikasi", impact: -0.028 },
            { text: "Pemerintah luncurkan insentif riset kesehatan nasional, sektor Farmasi menguat.", sector: "Farmasi", impact: 0.04 },
            { text: "Aksi ambil untung (profit taking) melanda pasar saham Perbankan sore ini.", sector: "Perbankan", impact: -0.032 }
        ];

        // Inisialisasi riwayat harga awal agar grafik langsung terlihat bagus
        stocks.forEach(stock => {
            let p = stock.price;
            for (let i = 0; i < 20; i++) {
                const fluctuation = (Math.random() - 0.5) * 0.02;
                p = Math.max(50, Math.round(p * (1 + fluctuation)));
                stock.history.push(p);
            }
            stock.price = p;
            stock.openPrice = stock.history[0];
        });

        // --- FUNGSI UTILITAS ---
        function formatRupiah(num) {
            return 'Rp ' + Math.round(num).toLocaleString('id-ID');
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toastContainer');
            const toast = document.createElement('div');
            let bgClass = 'bg-slate-800 border-slate-600 text-white';
            if (type === 'success') bgClass = 'bg-emerald-900/95 border-emerald-500 text-emerald-100';
            if (type === 'error') bgClass = 'bg-red-900/95 border-red-500 text-red-100';
            if (type === 'news') bgClass = 'bg-blue-900/95 border-blue-400 text-blue-100';

            toast.className = `pointer-events-auto border px-4 py-3 rounded-xl shadow-xl text-xs font-medium transition-all duration-300 transform translate-y-2 opacity-0 ${bgClass}`;
            toast.innerHTML = message;
            container.appendChild(toast);

            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        // --- RENDER TABEL SAHAM ---
        function renderStockTable(changedCodes = {}) {
            const tbody = document.getElementById('stockTableBody');
            tbody.innerHTML = '';

            stocks.forEach(stock => {
                const diff = stock.price - stock.openPrice;
                const pct = ((diff / stock.openPrice) * 100).toFixed(2);
                const isUp = diff >= 0;
                const isSelected = stock.code === selectedCode;

                let flashClass = '';
                if (changedCodes[stock.code] === 'up') flashClass = 'flash-up';
                if (changedCodes[stock.code] === 'down') flashClass = 'flash-down';

                const row = document.createElement('tr');
                row.className = `cursor-pointer transition-colors hover:bg-[#1e2433] ${isSelected ? 'bg-[#1a2234]' : ''} ${flashClass}`;
                row.onclick = () => selectStock(stock.code);

                row.innerHTML = `
                    <td class="py-3 px-3 sm:px-4">
                        <div class="font-bold text-white flex items-center gap-1.5">
                            ${stock.code}
                            ${isSelected ? '<span class="w-1.5 h-1.5 rounded-full bg-blue-400"></span>' : ''}
                        </div>
                        <div class="text-[11px] text-slate-400 truncate max-w-[130px] sm:max-w-[180px]">${stock.name}</div>
                    </td>
                    <td class="py-3 px-2 hidden sm:table-cell">
                        <span class="text-[10px] px-2 py-0.5 rounded-md bg-bgDark text-slate-300 border border-borderDark">${stock.sector}</span>
                    </td>
                    <td class="py-3 px-2 text-right font-bold text-white">
                        ${stock.price.toLocaleString('id-ID')}
                    </td>
                    <td class="py-3 px-2 text-right font-semibold ${isUp ? 'text-upGreen' : 'text-downRed'}">
                        <div class="text-xs">${isUp ? '▲' : '▼'} ${Math.abs(diff).toLocaleString('id-ID')}</div>
                        <div class="text-[10px]">(${isUp ? '+' : ''}${pct}%)</div>
                    </td>
                    <td class="py-3 px-2 text-center font-semibold ${stock.ownedLots > 0 ? 'text-blue-400' : 'text-slate-500'}">
                        ${stock.ownedLots}
                    </td>
                    <td class="py-3 px-3 sm:px-4 text-center" onclick="event.stopPropagation()">
                        <div class="flex justify-center gap-1.5">
                            <button onclick="quickAction('${stock.code}', 'buy')" class="px-2.5 py-1 rounded-lg bg-upGreen/20 hover:bg-upGreen text-upGreen hover:text-black text-[11px] font-bold transition">Beli</button>
                            <button onclick="quickAction('${stock.code}', 'sell')" class="px-2.5 py-1 rounded-lg bg-downRed/20 hover:bg-downRed text-downRed hover:text-white text-[11px] font-bold transition">Jual</button>
                        </div>
                    </td>
                `;
                tbody.appendChild(row);
            });
        }

        // --- PILIH SAHAM & UPDATE PANEL ---
        function selectStock(code) {
            selectedCode = code;
            renderStockTable();
            updateChart();
            updateTradePanel();
        }

        function quickAction(code, mode) {
            selectedCode = code;
            setTradeMode(mode);
            renderStockTable();
            updateChart();
            document.getElementById('lotInput').focus();
        }

        // --- GRAFIK INTERAKTIF (CHART.JS) ---
        function initChart() {
            const ctx = document.getElementById('stockChart').getContext('2d');
            chartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: [],
                    datasets: [{
                        label: 'Harga Saham (Rp)',
                        data: [],
                        borderColor: '#00c805',
                        backgroundColor: 'rgba(0, 200, 5, 0.1)',
                        borderWidth: 2,
                        fill: true,
                        tension: 0.25,
                        pointRadius: 2,
                        pointHoverRadius: 5
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { display: false },
                        tooltip: {
                            backgroundColor: '#151921',
                            titleColor: '#94a3b8',
                            bodyColor: '#ffffff',
                            borderColor: '#232936',
                            borderWidth: 1,
                            callbacks: {
                                label: function(context) {
                                    return 'Rp ' + context.parsed.y.toLocaleString('id-ID');
                                }
                            }
                        }
                    },
                    scales: {
                        x: {
                            display: false
                        },
                        y: {
                            grid: {
                                color: '#232936'
                            },
                            ticks: {
                                color: '#94a3b8',
                                font: { size: 10 },
                                callback: function(value) {
                                    return value.toLocaleString('id-ID');
                                }
                            }
                        }
                    },
                    animation: {
                        duration: 250
                    }
                }
            });
            updateChart();
        }

        function updateChart() {
            const stock = stocks.find(s => s.code === selectedCode);
            if (!stock || !chartInstance) return;

            const diff = stock.price - stock.openPrice;
            const pct = ((diff / stock.openPrice) * 100).toFixed(2);
            const isUp = diff >= 0;
            const color = isUp ? '#00c805' : '#ff3b30';
            const bgColor = isUp ? 'rgba(0, 200, 5, 0.12)' : 'rgba(255, 59, 48, 0.12)';

            document.getElementById('chartStockCode').textContent = stock.code;
            document.getElementById('chartStockName').textContent = stock.name;
            document.getElementById('chartStockSector').textContent = stock.sector;
            document.getElementById('chartStockPrice').textContent = formatRupiah(stock.price);

            const changeEl = document.getElementById('chartStockChange');
            changeEl.className = `text-xs font-semibold ${isUp ? 'text-upGreen' : 'text-downRed'}`;
            changeEl.textContent = `${isUp ? '▲' : '▼'} ${Math.abs(diff).toLocaleString('id-ID')} (${isUp ? '+' : ''}${pct}%)`;

            chartInstance.data.labels = stock.history.map((_, i) => `T${i + 1}`);
            chartInstance.data.datasets[0].data = stock.history;
            chartInstance.data.datasets[0].borderColor = color;
            chartInstance.data.datasets[0].backgroundColor = bgColor;
            chartInstance.update();
        }

        // --- PANEL TRANSAKSI BELI & JUAL ---
        function setTradeMode(mode) {
            tradeMode = mode;
            const tabBuy = document.getElementById('tabBuy');
            const tabSell = document.getElementById('tabSell');
            const execBtn = document.getElementById('executeTradeBtn');

            if (mode === 'buy') {
                tabBuy.className = 'py-2 rounded-lg text-xs font-bold bg-upGreen text-black transition';
                tabSell.className = 'py-2 rounded-lg text-xs font-bold text-slate-400 hover:text-white transition';
                execBtn.className = 'w-full py-3 rounded-xl font-bold text-sm bg-upGreen hover:brightness-110 text-black shadow-lg transition active:scale-[0.99]';
                execBtn.textContent = `BELI ${selectedCode} SEKARANG`;
            } else {
                tabSell.className = 'py-2 rounded-lg text-xs font-bold bg-downRed text-white transition';
                tabBuy.className = 'py-2 rounded-lg text-xs font-bold text-slate-400 hover:text-white transition';
                execBtn.className = 'w-full py-3 rounded-xl font-bold text-sm bg-downRed hover:brightness-110 text-white shadow-lg transition active:scale-[0.99]';
                execBtn.textContent = `JUAL ${selectedCode} SEKARANG`;
            }
            updateTradePanel();
        }

        function setQuickLot(amount) {
            const stock = stocks.find(s => s.code === selectedCode);
            const input = document.getElementById('lotInput');
            if (amount === 'max') {
                if (tradeMode === 'buy') {
                    const maxLots = Math.floor(cash / (stock.price * 100));
                    input.value = maxLots > 0 ? maxLots : 1;
                } else {
                    input.value = stock.ownedLots > 0 ? stock.ownedLots : 1;
                }
            } else {
                input.value = amount;
            }
            updateTradeSummary();
        }

        function updateTradePanel() {
            const stock = stocks.find(s => s.code === selectedCode);
            document.getElementById('tradeCodeLabel').textContent = stock.code;
            document.getElementById('ownedLotLabel').textContent = stock.ownedLots;
            document.getElementById('tradeUnitPrice').textContent = formatRupiah(stock.price);
            const execBtn = document.getElementById('executeTradeBtn');
            execBtn.textContent = `${tradeMode === 'buy' ? 'BELI' : 'JUAL'} ${stock.code} SEKARANG`;
            updateTradeSummary();
        }

        function updateTradeSummary() {
            const stock = stocks.find(s => s.code === selectedCode);
            let lots = parseInt(document.getElementById('lotInput').value);
            if (isNaN(lots) || lots < 1) lots = 0;

            const totalShares = lots * 100;
            const totalAmount = totalShares * stock.price;

            document.getElementById('tradeTotalShares').textContent = totalShares.toLocaleString('id-ID') + ' lbr';
            document.getElementById('tradeTotalAmount').textContent = formatRupiah(totalAmount);
        }

        function executeTrade() {
            const stock = stocks.find(s => s.code === selectedCode);
            const lots = parseInt(document.getElementById('lotInput').value);

            if (isNaN(lots) || lots <= 0) {
                showToast('Masukkan jumlah lot yang valid (minimal 1).', 'error');
                return;
            }

            const totalShares = lots * 100;
            const totalCost = totalShares * stock.price;

            if (tradeMode === 'buy') {
                if (totalCost > cash) {
                    showToast(`Saldo tidak cukup! Butuh ${formatRupiah(totalCost)}.`, 'error');
                    return;
                }
                cash -= totalCost;
                stock.ownedLots += lots;
                showToast(`Berhasil membeli <b>${lots} lot ${stock.code}</b> seharga ${formatRupiah(totalCost)}.`, 'success');
            } else {
                if (lots > stock.ownedLots) {
                    showToast(`Saham tidak cukup! Anda hanya punya ${stock.ownedLots} lot ${stock.code}.`, 'error');
                    return;
                }
                cash += totalCost;
                stock.ownedLots -= lots;
                showToast(`Berhasil menjual <b>${lots} lot ${stock.code}</b> senilai ${formatRupiah(totalCost)}.`, 'success');
            }

            updatePortfolioSummary();
            updateTradePanel();
            renderStockTable();
        }

        // --- RINGKASAN PORTOFOLIO & ASET ---
        function updatePortfolioSummary() {
            let totalStockVal = 0;
            stocks.forEach(s => {
                totalStockVal += s.ownedLots * 100 * s.price;
            });

            const totalEquity = cash + totalStockVal;
            const pl = totalEquity - INITIAL_CASH;
            const plPct = ((pl / INITIAL_CASH) * 100).toFixed(2);

            document.getElementById('cashBalance').textContent = formatRupiah(cash);
            document.getElementById('portfolioValue').textContent = formatRupiah(totalStockVal);
            document.getElementById('totalEquity').textContent = formatRupiah(totalEquity);

            const plEl = document.getElementById('totalPL');
            const plPctEl = document.getElementById('totalPLPercent');

            if (pl > 0) {
                plEl.className = 'text-lg sm:text-xl font-bold text-upGreen truncate';
                plPctEl.className = 'text-xs font-semibold text-upGreen';
                plEl.textContent = '+' + formatRupiah(pl);
                plPctEl.textContent = `(+${plPct}%)`;
            } else if (pl < 0) {
                plEl.className = 'text-lg sm:text-xl font-bold text-downRed truncate';
                plPctEl.className = 'text-xs font-semibold text-downRed';
                plEl.textContent = '-' + formatRupiah(Math.abs(pl));
                plPctEl.textContent = `(${plPct}%)`;
            } else {
                plEl.className = 'text-lg sm:text-xl font-bold text-slate-300 truncate';
                plPctEl.className = 'text-xs font-semibold text-slate-400';
                plEl.textContent = 'Rp 0';
                plPctEl.textContent = '(0.00%)';
            }
        }

        // --- SIMULASI PERGERAKAN HARGA & BERITA PASAR ---
        function triggerMarketNews() {
            const news = marketNewsList[Math.floor(Math.random() * marketNewsList.length)];
            document.getElementById('newsTicker').textContent = `🔥 BREAKING NEWS: ${news.text}`;
            showToast(`📰 <b>Berita Pasar:</b> ${news.text}`, 'news');

            // Berikan dampak ke sektor terkait
            stocks.forEach(stock => {
                if (stock.sector === news.sector) {
                    stock.price = Math.max(50, Math.round(stock.price * (1 + news.impact)));
                }
            });
        }

        function simulateMarketTick() {
            tickCount++;
            if (tickCount % 5 === 0) {
                dayCount++;
                document.getElementById('dayCount').textContent = dayCount;
            }

            // Berita pasar acak sesekali (setiap ~12 tick)
            if (tickCount % 12 === 0) {
                triggerMarketNews();
            }

            const changedCodes = {};
            stocks.forEach(stock => {
                const oldPrice = stock.price;
                // Volatilitas acak antara -2.5% sampai +2.5%
                const volatility = (Math.random() - 0.495) * 0.045;
                let newPrice = Math.round(stock.price * (1 + volatility));
                if (newPrice < 50) newPrice = 50; // Harga minimum Rp 50

                stock.price = newPrice;
                stock.history.push(newPrice);
                if (stock.history.length > 35) {
                    stock.history.shift();
                }

                if (newPrice > oldPrice) changedCodes[stock.code] = 'up';
                else if (newPrice < oldPrice) changedCodes[stock.code] = 'down';
            });

            renderStockTable(changedCodes);
            updateChart();
            updateTradePanel();
            updatePortfolioSummary();
        }

        // --- KONTROL WAKTU (PLAY / PAUSE / SPEED) ---
        function startLoop() {
            if (gameInterval) clearInterval(gameInterval);
            const intervalMs = speedMultiplier === 2 ? 1200 : 2500;
            gameInterval = setInterval(() => {
                if (isPlaying) {
                    simulateMarketTick();
                }
            }, intervalMs);
        }

        function togglePlay() {
            isPlaying = !isPlaying;
            const btn = document.getElementById('togglePlayBtn');
            const icon = document.getElementById('playIcon');
            const text = document.getElementById('playText');

            if (isPlaying) {
                btn.className = 'flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold transition';
                icon.textContent = '⏸';
                text.textContent = 'Pause';
            } else {
                btn.className = 'flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-amber-600 hover:bg-amber-500 text-white text-xs font-semibold transition';
                icon.textContent = '▶';
                text.textContent = 'Play';
            }
        }

        function setSpeed(speed) {
            speedMultiplier = speed;
            const b1 = document.getElementById('speed1Btn');
            const b2 = document.getElementById('speed2Btn');

            if (speed === 1) {
                b1.className = 'px-2.5 py-1 rounded-md text-xs font-semibold bg-accentBlue text-white transition';
                b2.className = 'px-2.5 py-1 rounded-md text-xs font-semibold text-slate-400 hover:text-white transition';
            } else {
                b2.className = 'px-2.5 py-1 rounded-md text-xs font-semibold bg-accentBlue text-white transition';
                b1.className = 'px-2.5 py-1 rounded-md text-xs font-semibold text-slate-400 hover:text-white transition';
            }
            startLoop();
        }

        // --- INISIALISASI SAAT HALAMAN DIMUAT ---
        window.onload = function () {
            renderStockTable();
            initChart();
            updateTradePanel();
            updatePortfolioSummary();
            startLoop();
        };
    </script>
</body>
</html>
```

<ElicitationsGroup message="Kalau ada kendala setelah commit ke GitHub:">
  <Elicitation label="Halaman masih kosong" query="Saya sudah commit kode BursaNusantara ke index.html, tapi halamannya masih kosong atau tidak berubah. Apa yang harus dicek?"/>
  <Elicitation label="Grafik tidak muncul" query="Halaman BursaNusantara sudah muncul, tapi grafik sahamnya tidak tampil. Bagaimana cara memperbaikinya?"/>
  <Elicitation label="Tambah fitur riwayat" query="Dashboard BursaNusantara sudah jalan. Bisa tambahkan fitur riwayat transaksi beli dan jual di index.html?"/>
</ElicitationsGroup>
