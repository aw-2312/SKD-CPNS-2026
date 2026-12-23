# SKD-CPNS-2026
SKD CPNS 2026 materi dari pns pro dan dibuat web interaktif pake gemini plus
skd_cpns_2026_study_hub_mini_tryout.html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SKD CPNS 2026 Study Hub & Mini Tryout</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc; /* slate-50 */
            color: #0f172a; /* slate-900 */
        }
        /* Custom subtle scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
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
        .tab-active {
            background-color: #4f46e5; /* indigo-600 */
            color: #ffffff;
            box-shadow: 0 4px 6px -1px rgba(79, 70, 229, 0.2);
        }
        .tab-inactive {
            color: #475569; /* slate-600 */
            background-color: transparent;
        }
        .tab-inactive:hover {
            background-color: #f1f5f9; /* slate-100 */
            color: #0f172a;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- Header & Navigasi Utama -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-center md:justify-between py-3 gap-3">
                <!-- Brand -->
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-600 to-emerald-500 flex items-center justify-center text-white font-extrabold text-lg shadow-sm">
                        SKD
                    </div>
                    <div>
                        <h1 class="text-base sm:text-lg font-bold text-slate-900 leading-tight">SKD CPNS 2026 Study Hub</h1>
                        <p class="text-xs text-slate-500">Acuan KepmenPANRB No. 674 Tahun 2026 • Offline Ready</p>
                    </div>
                </div>

                <!-- Navigation Tabs -->
                <nav class="flex bg-slate-100 p-1 rounded-xl overflow-x-auto" aria-label="Tabs">
                    <button id="tab-dashboard" onclick="switchTab('dashboard')" class="tab-active flex-1 md:flex-none whitespace-nowrap px-4 py-2 rounded-lg text-sm font-semibold transition-all flex items-center justify-center gap-2">
                        <span>📊</span> <span>Dashboard</span>
                    </button>
                    <button id="tab-checklist" onclick="switchTab('checklist')" class="tab-inactive flex-1 md:flex-none whitespace-nowrap px-4 py-2 rounded-lg text-sm font-semibold transition-all flex items-center justify-center gap-2">
                        <span>✅</span> <span>Kisi-kisi</span>
                    </button>
                    <button id="tab-tryout" onclick="switchTab('tryout')" class="tab-inactive flex-1 md:flex-none whitespace-nowrap px-4 py-2 rounded-lg text-sm font-semibold transition-all flex items-center justify-center gap-2">
                        <span>⏱️</span> <span>Mini Tryout</span>
                    </button>
                </nav>
            </div>
        </div>
    </header>

    <!-- Konten Utama -->
    <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

        <!-- ==================== TAB 1: DASHBOARD & RINGKASAN ==================== -->
        <section id="view-dashboard" class="space-y-6">
            <!-- Hero Card -->
            <div class="bg-gradient-to-br from-slate-900 via-indigo-950 to-slate-900 text-white rounded-3xl p-6 sm:p-8 shadow-lg relative overflow-hidden">
                <div class="absolute -right-12 -top-12 w-56 h-56 bg-indigo-500/20 rounded-full blur-2xl pointer-events-none"></div>
                <div class="absolute -left-12 -bottom-12 w-56 h-56 bg-emerald-500/20 rounded-full blur-2xl pointer-events-none"></div>
                
                <div class="relative z-10 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
                    <div class="max-w-2xl">
                        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-white/10 text-emerald-300 text-xs font-semibold mb-3 border border-white/10">
                            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                            Target SKD CPNS 2026
                        </span>
                        <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight mb-2">
                            Pantau Progres & Latihan Mandiri dalam Satu Tempat
                        </h2>
                        <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
                            Seluruh centang materi dan riwayat skor tryout tersimpan otomatis di browser Anda (<code class="bg-white/10 px-1.5 py-0.5 rounded text-xs">localStorage</code>), sehingga bisa dibuka kapan saja bahkan tanpa koneksi internet.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-3 shrink-0">
                        <button onclick="switchTab('checklist')" class="px-5 py-3 rounded-xl bg-white text-slate-900 hover:bg-slate-100 font-semibold text-sm transition shadow-sm flex items-center gap-2">
                            <span>📚</span> Lanjut Belajar
                        </button>
                        <button onclick="switchTab('tryout')" class="px-5 py-3 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-white font-semibold text-sm transition shadow-sm flex items-center gap-2">
                            <span>🚀</span> Mulai Mini Tryout
                        </button>
                    </div>
                </div>
            </div>

            <!-- Target Passing Grade Grid -->
            <div>
                <div class="flex items-center justify-between mb-3">
                    <h3 class="text-base font-bold text-slate-800">Target Passing Grade SKD 2026 (Total 110 Soal)</h3>
                    <span class="text-xs font-medium text-slate-500">Durasi resmi: 100 Menit</span>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <!-- TWK Card -->
                    <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm hover:border-indigo-300 transition">
                        <div class="flex items-center justify-between mb-3">
                            <span class="px-2.5 py-1 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-bold">TWK</span>
                            <span class="text-xs font-medium text-slate-500">30 Soal</span>
                        </div>
                        <div class="flex items-baseline gap-1.5 mb-1">
                            <span class="text-3xl font-extrabold text-slate-900">65</span>
                            <span class="text-sm font-medium text-slate-500">/ 150</span>
                        </div>
                        <p class="text-xs text-slate-600 mb-3">Passing Grade minimal (43,3%). Benar +5, Salah/Kosong 0.</p>
                        <div class="w-full bg-slate-100 rounded-full h-2">
                            <div class="bg-indigo-600 h-2 rounded-full" style="width: 43.3%"></div>
                        </div>
                    </div>

                    <!-- TIU Card -->
                    <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm hover:border-blue-300 transition">
                        <div class="flex items-center justify-between mb-3">
                            <span class="px-2.5 py-1 rounded-lg bg-sky-50 text-sky-700 text-xs font-bold">TIU</span>
                            <span class="text-xs font-medium text-slate-500">35 Soal</span>
                        </div>
                        <div class="flex items-baseline gap-1.5 mb-1">
                            <span class="text-3xl font-extrabold text-slate-900">80</span>
                            <span class="text-sm font-medium text-slate-500">/ 175</span>
                        </div>
                        <p class="text-xs text-slate-600 mb-3">Passing Grade minimal (45,7%). Benar +5, Salah/Kosong 0.</p>
                        <div class="w-full bg-slate-100 rounded-full h-2">
                            <div class="bg-sky-600 h-2 rounded-full" style="width: 45.7%"></div>
                        </div>
                    </div>

                    <!-- TKP Card -->
                    <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm hover:border-emerald-300 transition">
                        <div class="flex items-center justify-between mb-3">
                            <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 text-xs font-bold">TKP</span>
                            <span class="text-xs font-medium text-slate-500">45 Soal</span>
                        </div>
                        <div class="flex items-baseline gap-1.5 mb-1">
                            <span class="text-3xl font-extrabold text-slate-900">166</span>
                            <span class="text-sm font-medium text-slate-500">/ 225</span>
                        </div>
                        <p class="text-xs text-slate-600 mb-3">Passing Grade minimal (73,8%). Skor opsi 1–5 (Kosong 0).</p>
                        <div class="w-full bg-slate-100 rounded-full h-2">
                            <div class="bg-emerald-600 h-2 rounded-full" style="width: 73.8%"></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Progress Belajar & Riwayat Tryout Terakhir -->
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <!-- Progress Belajar Card -->
                <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-2">
                            <h3 class="text-base font-bold text-slate-900">Progres Checklist Materi</h3>
                            <span id="dash-progress-text" class="text-sm font-bold text-indigo-600">0%</span>
                        </div>
                        <p id="dash-progress-sub" class="text-xs text-slate-500 mb-4">0 dari 14 materi telah dikuasai.</p>
                        
                        <div class="w-full bg-slate-100 rounded-full h-4 overflow-hidden mb-5">
                            <div id="dash-progress-bar" class="bg-gradient-to-r from-indigo-600 to-emerald-500 h-4 rounded-full transition-all duration-500" style="width: 0%"></div>
                        </div>

                        <!-- Mini Breakdown per Kategori -->
                        <div class="grid grid-cols-3 gap-3 text-center">
                            <div class="bg-slate-50 rounded-xl p-3 border border-slate-100">
                                <p class="text-xs font-semibold text-indigo-600 mb-1">TWK</p>
                                <p id="dash-count-twk" class="text-sm font-bold text-slate-800">0 / 5</p>
                            </div>
                            <div class="bg-slate-50 rounded-xl p-3 border border-slate-100">
                                <p class="text-xs font-semibold text-sky-600 mb-1">TIU</p>
                                <p id="dash-count-tiu" class="text-sm font-bold text-slate-800">0 / 3</p>
                            </div>
                            <div class="bg-slate-50 rounded-xl p-3 border border-slate-100">
                                <p class="text-xs font-semibold text-emerald-600 mb-1">TKP</p>
                                <p id="dash-count-tkp" class="text-sm font-bold text-slate-800">0 / 6</p>
                            </div>
                        </div>
                    </div>
                    <button onclick="switchTab('checklist')" class="mt-5 w-full py-2.5 rounded-xl border border-indigo-200 bg-indigo-50/50 hover:bg-indigo-50 text-indigo-700 font-semibold text-sm transition">
                        Buka Kisi-kisi & Checklist →
                    </button>
                </div>

                <!-- Riwayat Tryout Terakhir Card -->
                <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <h3 class="text-base font-bold text-slate-900">Skor Mini Tryout Terakhir</h3>
                            <span id="dash-last-date" class="text-xs text-slate-500">Belum ada data</span>
                        </div>
                        <div id="dash-last-score-container">
                            <div class="bg-slate-50 rounded-xl p-6 border border-dashed border-slate-300 text-center">
                                <p class="text-sm font-medium text-slate-600 mb-1">Belum ada riwayat tryout</p>
                                <p class="text-xs text-slate-500">Kerjakan Mini Tryout untuk melihat evaluasi skor TWK, TIU, dan TKP Anda di sini.</p>
                            </div>
                        </div>
                    </div>
                    <button onclick="switchTab('tryout')" class="mt-5 w-full py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition">
                        Mulai Simulasi Sekarang →
                    </button>
                </div>
            </div>
        </section>

        <!-- ==================== TAB 2: KISI-KISI & CHECKLIST BELAJAR ==================== -->
        <section id="view-checklist" class="hidden space-y-6">
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                <div>
                    <h2 class="text-xl font-bold text-slate-900">Kisi-kisi & Checklist Belajar SKD 2026</h2>
                    <p class="text-xs sm:text-sm text-slate-500 mt-0.5">Mengacu pada KepmenPANRB No. 674 Tahun 2026. Centang materi yang sudah Anda kuasai.</p>
                </div>
                <button onclick="openResetModal()" class="self-start sm:self-auto px-4 py-2 rounded-xl border border-rose-200 text-rose-600 hover:bg-rose-50 text-xs font-semibold transition flex items-center gap-1.5">
                    <span>🔄</span> Reset Progres
                </button>
            </div>

            <!-- Filter Kategori -->
            <div class="flex flex-wrap items-center justify-between gap-3">
                <div class="flex flex-wrap gap-2">
                    <button onclick="setChecklistFilter('ALL')" id="filter-ALL" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-900 text-white transition">Semua (14)</button>
                    <button onclick="setChecklistFilter('TWK')" id="filter-TWK" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition">TWK (5)</button>
                    <button onclick="setChecklistFilter('TIU')" id="filter-TIU" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition">TIU (3)</button>
                    <button onclick="setChecklistFilter('TKP')" id="filter-TKP" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition">TKP (6)</button>
                </div>
                <div class="text-xs font-semibold text-slate-600 bg-white px-3.5 py-2 rounded-xl border border-slate-200">
                    Selesai: <span id="checklist-done-badge" class="text-emerald-600 font-bold">0</span> / 14
                </div>
            </div>

            <!-- Daftar Kartu Materi -->
            <div id="checklist-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <!-- Di-render secara dinamis oleh JS -->
            </div>
        </section>

        <!-- ==================== TAB 3: MINI TRYOUT SKD ==================== -->
        <section id="view-tryout" class="hidden space-y-6">
            
            <!-- State A: Setup / Pilih Mode Tryout -->
            <div id="tryout-setup" class="max-w-3xl mx-auto space-y-6">
                <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm text-center">
                    <div class="w-14 h-14 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center text-2xl mx-auto mb-4">
                        📝
                    </div>
                    <h2 class="text-2xl font-extrabold text-slate-900 mb-2">Mini Tryout SKD CPNS 2026</h2>
                    <p class="text-sm text-slate-600 max-w-xl mx-auto mb-6">
                        Pilih mode simulasi di bawah ini. Soal disusun dengan gaya penalaran terbaru 2026 lengkap dengan timer, penanda ragu-ragu, dan pembahasan skor opsi 4 vs 5 untuk TKP.
                    </p>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-left mb-6">
                        <button onclick="startTryout('ALL')" class="p-4 rounded-2xl border-2 border-indigo-600 bg-indigo-50/40 hover:bg-indigo-50 transition group">
                            <div class="flex items-center justify-between mb-1">
                                <span class="text-sm font-bold text-indigo-900">Tryout Gabungan</span>
                                <span class="text-xs font-bold px-2 py-0.5 rounded bg-indigo-600 text-white">12 Soal</span>
                            </div>
                            <p class="text-xs text-slate-600">4 TWK + 4 TIU + 4 TKP • Waktu 12 Menit</p>
                        </button>

                        <button onclick="startTryout('TWK')" class="p-4 rounded-2xl border border-slate-200 hover:border-indigo-400 hover:bg-slate-50 transition">
                            <div class="flex items-center justify-between mb-1">
                                <span class="text-sm font-bold text-slate-800">Fokus TWK</span>
                                <span class="text-xs font-semibold px-2 py-0.5 rounded bg-indigo-100 text-indigo-700">4 Soal</span>
                            </div>
                            <p class="text-xs text-slate-500">Nasionalisme, Integritas, Bela Negara, B. Indonesia • 4 Menit</p>
                        </button>

                        <button onclick="startTryout('TIU')" class="p-4 rounded-2xl border border-slate-200 hover:border-sky-400 hover:bg-slate-50 transition">
                            <div class="flex items-center justify-between mb-1">
                                <span class="text-sm font-bold text-slate-800">Fokus TIU</span>
                                <span class="text-xs font-semibold px-2 py-0.5 rounded bg-sky-100 text-sky-700">4 Soal</span>
                            </div>
                            <p class="text-xs text-slate-500">Silogisme, Deret, Kuantitatif, Soal Cerita • 5 Menit</p>
                        </button>

                        <button onclick="startTryout('TKP')" class="p-4 rounded-2xl border border-slate-200 hover:border-emerald-400 hover:bg-slate-50 transition">
                            <div class="flex items-center justify-between mb-1">
                                <span class="text-sm font-bold text-slate-800">Fokus TKP</span>
                                <span class="text-xs font-semibold px-2 py-0.5 rounded bg-emerald-100 text-emerald-700">4 Soal</span>
                            </div>
                            <p class="text-xs text-slate-500">Pelayanan Publik, TIK, Profesionalisme, Anti-Radikalisme • 4 Menit</p>
                        </button>
                    </div>

                    <div class="text-xs text-slate-500 bg-slate-50 p-3 rounded-xl inline-block border border-slate-200">
                        💡 <strong>Info Penilaian:</strong> TWK & TIU (Benar +5, Salah/Kosong 0) • TKP (Opsi bernilai 1 hingga 5, Kosong 0)
                    </div>
                </div>
            </div>

            <!-- State B: Sedang Mengerjakan Tryout -->
            <div id="tryout-active" class="hidden space-y-4">
                <!-- Baris Atas: Info Mode & Timer -->
                <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm flex flex-wrap items-center justify-between gap-3">
                    <div class="flex items-center gap-3">
                        <span id="to-mode-badge" class="px-3 py-1 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-bold">Gabungan</span>
                        <span id="to-question-counter" class="text-sm font-semibold text-slate-700">Soal 1 dari 12</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <div class="flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl bg-slate-900 text-white font-mono text-sm font-bold">
                            <span>⏱️</span>
                            <span id="to-timer">12:00</span>
                        </div>
                        <button id="to-pause-btn" onclick="togglePauseTimer()" class="px-3 py-1.5 rounded-xl border border-slate-200 hover:bg-slate-100 text-xs font-semibold text-slate-700 transition">
                            Pause
                        </button>
                        <button onclick="openFinishModal()" class="px-3.5 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition shadow-sm">
                            Selesai & Nilai
                        </button>
                    </div>
                </div>

                <!-- Grid Soal & Navigasi Nomor -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
                    <!-- Area Soal (8 Kolom) -->
                    <div class="lg:col-span-8 bg-white rounded-2xl p-5 sm:p-7 border border-slate-200 shadow-sm space-y-5">
                        <div class="flex items-center justify-between border-b border-slate-100 pb-3">
                            <div class="flex items-center gap-2">
                                <span id="q-category-badge" class="px-2.5 py-1 rounded-md text-xs font-bold bg-indigo-100 text-indigo-700">TWK</span>
                                <span id="q-topic-text" class="text-xs font-medium text-slate-500">Nasionalisme</span>
                            </div>
                            <label class="inline-flex items-center gap-2 cursor-pointer select-none">
                                <input type="checkbox" id="q-flag-checkbox" onchange="toggleFlag()" class="w-4 h-4 rounded border-slate-300 text-amber-500 focus:ring-amber-400">
                                <span class="text-xs font-semibold text-amber-600">Ragu-ragu</span>
                            </label>
                        </div>

                        <p id="q-text" class="text-sm sm:text-base text-slate-800 leading-relaxed font-medium">
                            <!-- Teks soal -->
                        </p>

                        <div id="q-options" class="space-y-2.5">
                            <!-- Opsi A-E -->
                        </div>

                        <!-- Tombol Navigasi Bawah -->
                        <div class="flex items-center justify-between pt-4 border-t border-slate-100">
                            <button id="btn-prev" onclick="prevQuestion()" class="px-4 py-2.5 rounded-xl border border-slate-200 hover:bg-slate-50 text-slate-700 text-sm font-semibold transition disabled:opacity-40 disabled:cursor-not-allowed">
                                ← Sebelumnya
                            </button>
                            <button id="btn-next" onclick="nextQuestion()" class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition">
                                Selanjutnya →
                            </button>
                        </div>
                    </div>

                    <!-- Navigasi Nomor Soal (4 Kolom) -->
                    <div class="lg:col-span-4 bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-4">
                        <h3 class="text-sm font-bold text-slate-800">Navigasi Nomor Soal</h3>
                        <div id="to-nav-grid" class="grid grid-cols-4 sm:grid-cols-6 lg:grid-cols-4 gap-2">
                            <!-- Tombol angka -->
                        </div>
                        <div class="pt-3 border-t border-slate-100 flex flex-wrap gap-x-4 gap-y-2 text-[11px] font-medium text-slate-600">
                            <div class="flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-slate-100 border border-slate-300"></span> Belum</div>
                            <div class="flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-emerald-500"></span> Dijawab</div>
                            <div class="flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-amber-400"></span> Ragu-ragu</div>
                        </div>
                        <button onclick="openFinishModal()" class="w-full py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-bold transition">
                            Selesai & Lihat Nilai
                        </button>
                    </div>
                </div>
            </div>

            <!-- State C: Hasil & Pembahasan -->
            <div id="tryout-result" class="hidden space-y-6">
                <!-- Ringkasan Skor -->
                <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm">
                    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 border-b border-slate-100 pb-5 mb-6">
                        <div>
                            <span class="text-xs font-bold uppercase tracking-wider text-emerald-600">Hasil Simulasi</span>
                            <h2 class="text-2xl font-extrabold text-slate-900">Evaluasi Skor Mini Tryout</h2>
                            <p id="res-meta" class="text-xs text-slate-500 mt-1">Mode Gabungan • Disimpan ke riwayat browser</p>
                        </div>
                        <button onclick="resetTryoutToSetup()" class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition shadow-sm self-start sm:self-auto">
                            🔄 Ulangi Tryout
                        </button>
                    </div>

                    <div id="res-score-cards" class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                        <!-- Diisi oleh JS -->
                    </div>
                </div>

                <!-- Pembahasan Lengkap -->
                <div class="space-y-4">
                    <h3 class="text-lg font-bold text-slate-900">Pembahasan Lengkap Setiap Soal</h3>
                    <div id="res-review-list" class="space-y-4">
                        <!-- Diisi oleh JS -->
                    </div>
                </div>
            </div>

        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-200 py-5 mt-12">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
            <p>© 2026 SKD CPNS Study Hub — Dibuat untuk latihan mandiri offline & online.</p>
            <p>Acuan kisi-kisi: KepmenPANRB No. 674 Tahun 2026</p>
        </div>
    </footer>

    <!-- Custom Modal (Pengganti confirm/alert) -->
    <div id="app-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-900/50 backdrop-blur-sm p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl border border-slate-200 space-y-4">
            <h3 id="modal-title" class="text-base font-bold text-slate-900">Konfirmasi</h3>
            <p id="modal-message" class="text-sm text-slate-600 leading-relaxed">Apakah Anda yakin?</p>
            <div class="flex items-center justify-end gap-2 pt-2">
                <button onclick="closeModal()" class="px-4 py-2 rounded-xl border border-slate-200 text-slate-700 hover:bg-slate-50 text-xs font-semibold transition">Batal</button>
                <button id="modal-confirm-btn" class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition">Ya, Lanjutkan</button>
            </div>
        </div>
    </div>

    <!-- JavaScript Aplikasi -->
    <script>
        // ================= DATA KISI-KISI & CHECKLIST (14 Materi) =================
        const CHECKLIST_DATA = [
            // TWK (5)
            {
                id: 'twk-1', category: 'TWK', title: 'Nasionalisme',
                desc: 'Mampu mewujudkan kepentingan nasional melalui cita-cita dan tujuan yang sama dengan tetap mempertahankan identitas nasional.',
                keywords: ['Persatuan', 'Kepentingan Publik', 'Identitas Nasional', 'Bhinneka'],
                tips: 'Pilih opsi yang mengutamakan persatuan bangsa di atas kepentingan pribadi/golongan dalam konteks kehidupan bermasyarakat.'
            },
            {
                id: 'twk-2', category: 'TWK', title: 'Integritas',
                desc: 'Mampu menjunjung tinggi kejujuran, ketangguhan, komitmen, dan konsistensi sebagai satu kesatuan sikap untuk mencapai tujuan nasional.',
                keywords: ['Kejujuran', 'Anti-Korupsi', 'Konsisten', 'Transparansi'],
                tips: 'Fokus pada keselarasan antara ucapan dan tindakan, menolak segala bentuk gratifikasi meski dengan alasan "tradisi".'
            },
            {
                id: 'twk-3', category: 'TWK', title: 'Bela Negara',
                desc: 'Mampu berperan aktif dalam mempertahankan eksistensi bangsa dan negara.',
                keywords: ['Cinta Tanah Air', 'Sadar Berbangsa', 'Rela Berkorban', 'Kontribusi Profesi'],
                tips: 'Di konteks ASN, bela negara diwujudkan lewat kinerja profesional, menjaga kerahasiaan data negara, dan meluruskan hoaks.'
            },
            {
                id: 'twk-4', category: 'TWK', title: 'Empat Konsensus Kebangsaan',
                desc: 'Pengganti istilah Empat Pilar: Pancasila, UUD NRI 1945, NKRI, dan Bhinneka Tunggal Ika sebagai dasar penguatan karakter.',
                keywords: ['Pancasila', 'UUD 1945', 'NKRI', 'Bhinneka Tunggal Ika'],
                tips: 'Pahami penerapan nyata sila Pancasila dan pasal-pasal krusial UUD 1945 (hak warga negara, kewenangan lembaga).'
            },
            {
                id: 'twk-5', category: 'TWK', title: 'Bahasa Indonesia',
                desc: 'Penggunaan bahasa Indonesia sebagai bahasa persatuan, termasuk penalaran, evaluasi, dan refleksi teks.',
                keywords: ['Ide Pokok', 'Kalimat Efektif', 'PUEBI/EYD V', 'Evaluasi Teks'],
                tips: 'Latih membaca cepat untuk menemukan gagasan utama dan menilai ketepatan logika antarparagraf.'
            },
            // TIU (3)
            {
                id: 'tiu-1', category: 'TIU', title: 'Kemampuan Verbal',
                desc: 'Meliputi Analogi (padanan kata), Silogisme (penarikan kesimpulan), dan Analitis (analisis informasi/urutan).',
                keywords: ['Analogi', 'Silogisme', 'Premis', 'Logika Analitis'],
                tips: 'Untuk silogisme, gunakan hukum modus ponens/tollens dan jangan menambahkan asumsi di luar premis yang diberikan.'
            },
            {
                id: 'tiu-2', category: 'TIU', title: 'Kemampuan Numerik',
                desc: 'Meliputi Berhitung cepat, Deret Angka, Perbandingan Kuantitatif (X vs Y), dan Soal Cerita.',
                keywords: ['Aritmatika', 'Pola Deret', 'Perbandingan Senilai/Berbalik', 'Peluang/Kecepatan'],
                tips: 'Hafalkan pecahan istimewa (1/8=0,125, 1/3=0,333) agar perhitungan persentase dan perbandingan jauh lebih cepat.'
            },
            {
                id: 'tiu-3', category: 'TIU', title: 'Kemampuan Figural',
                desc: 'Meliputi Analogi gambar, Ketidaksamaan (mencari gambar berbeda), dan Serial (melanjutkan pola gambar).',
                keywords: ['Rotasi', 'Pencerminan', 'Jumlah Elemen', 'Pola Serial'],
                tips: 'Amati satu elemen kecil terlebih dahulu (misal titik hitam atau panah) lalu lacak perputarannya searah/berlawanan jarum jam.'
            },
            // TKP (6)
            {
                id: 'tkp-1', category: 'TKP', title: 'Pelayanan Publik',
                desc: 'Mampu menampilkan perilaku keramahtamahan dalam bekerja yang efektif untuk memenuhi kebutuhan dan kepuasan masyarakat.',
                keywords: ['Ramah', 'Cepat Tanggap', 'Solutif', 'Berkesinambungan'],
                tips: 'Pembeda skor 4 vs 5: Skor 5 biasanya menyelesaikan masalah secara tuntas dan memberikan perbaikan layanan berkelanjutan.'
            },
            {
                id: 'tkp-2', category: 'TKP', title: 'Jejaring Kerja',
                desc: 'Mampu membangun dan membina hubungan, bekerja sama, berbagi informasi, dan berkolaborasi dengan pihak lain.',
                keywords: ['Kolaborasi', 'Eksternal', 'Sinergi', 'Berbagi Informasi'],
                tips: 'Pembeda skor 4 vs 5: Skor 5 aktif melibatkan pihak internal maupun eksternal untuk hasil kerja yang lebih luas.'
            },
            {
                id: 'tkp-3', category: 'TKP', title: 'Sosial Budaya',
                desc: 'Mampu beradaptasi dan bekerja efektif dalam masyarakat majemuk (agama, suku, budaya, nilai).',
                keywords: ['Toleransi', 'Inklusif', 'Adaptif', 'Prinsip Etis'],
                tips: 'Pembeda skor 4 vs 5: Skor 5 tidak hanya menghormati perbedaan, tetapi aktif menjembatani harmoni sesuai prinsip etis.'
            },
            {
                id: 'tkp-4', category: 'TKP', title: 'Teknologi Informasi & Komunikasi (TIK)',
                desc: 'Mampu memanfaatkan teknologi informasi secara efektif untuk meningkatkan kinerja dan pelayanan.',
                keywords: ['Adaptasi Digital', 'Efisiensi', 'Keamanan Data', 'Otomasi'],
                tips: 'Pilih opsi yang proaktif mempelajari teknologi baru dan mengajak rekan kerja beradaptasi secara aman.'
            },
            {
                id: 'tkp-5', category: 'TKP', title: 'Profesionalisme',
                desc: 'Mampu melaksanakan tugas dan fungsi sesuai tuntutan jabatan dengan penuh tanggung jawab.',
                keywords: ['Akuntabilitas', 'Mandiri', 'Disiplin', 'Fokus Tugas'],
                tips: 'Pembeda skor 4 vs 5: Skor 5 mengutamakan akuntabilitas pekerjaan dan mencari solusi tanpa menunda atau menyalahkan orang lain.'
            },
            {
                id: 'tkp-6', category: 'TKP', title: 'Anti-Radikalisme',
                desc: 'Menjaring informasi tentang sikap, pengetahuan, dan kecenderungan individu terhadap paham radikal/intoleran.',
                keywords: ['Pancasila', 'Klarifikasi', 'Persatuan', 'Prosedur Resmi'],
                tips: 'Jangan bertindak main hakim sendiri. Skor 5 menggabungkan sikap tegas menolak paham menyimpang dan melapor lewat jalur resmi.'
            }
        ];

        // ================= BANK SOAL MINI TRYOUT (12 Soal Berkualitas) =================
        const QUESTION_BANK = [
            // --- 4 SOAL TWK ---
            {
                id: 'q-twk-1', category: 'TWK', topic: 'Nasionalisme',
                text: 'Di sebuah daerah wisata baru, warga lokal menolak kehadiran investor luar karena khawatir budaya setempat tergeser, padahal proyek tersebut berpotensi membuka banyak lapangan kerja. Sebagai perwakilan pemerintah daerah yang berjiwa nasionalis, langkah terbaik yang Anda ambil adalah...',
                options: [
                    'Membatalkan izin investasi demi menjaga ketenangan warga lokal sepenuhnya.',
                    'Memaksakan proyek tetap berjalan karena pertumbuhan ekonomi lebih penting dari budaya.',
                    'Memfasilitasi dialog antara warga dan investor untuk menyusun kesepakatan pemberdayaan warga lokal serta pelestarian budaya dalam proyek tersebut.',
                    'Menyerahkan keputusan sepenuhnya kepada kementerian pusat tanpa mendengar aspirasi warga.',
                    'Meminta investor memindahkan proyek ke daerah lain yang tidak banyak memiliki tradisi adat.'
                ],
                correctIndex: 2,
                explanation: 'Nasionalisme menuntut keseimbangan antara kepentingan kemajuan ekonomi bersama dan pelestarian identitas budaya bangsa. Musyawarah untuk menghasilkan kesepakatan win-win (pemberdayaan lokal & pelestarian budaya) adalah wujud persatuan nasional.'
            },
            {
                id: 'q-twk-2', category: 'TWK', topic: 'Integritas',
                text: 'Rekan kerja senior Anda menyarankan agar Anda menyetujui laporan perjalanan dinas yang nominalnya sedikit dilebihkan sebagai "kebiasaan lama" untuk mengganti biaya konsumsi kecil yang tidak ada kuitansinya. Sikap berintegritas yang paling tepat adalah...',
                options: [
                    'Menyetujuinya kali ini saja karena jumlahnya tidak seberapa dan demi menjaga hubungan baik.',
                    'Menolak dengan tegas dan menyarankan agar setiap klaim keuangan tetap mengacu pada bukti riil sesuai aturan yang berlaku.',
                    'Membiarkan rekan lain yang menandatangani laporan tersebut agar Anda tidak terlibat langsung.',
                    'Melaporkan rekan senior tersebut ke media sosial agar mendapat sanksi sosial.',
                    'Menyetujui dengan syarat Anda juga mendapatkan bagian dari selisih laporan tersebut.'
                ],
                correctIndex: 1,
                explanation: 'Integritas berarti konsisten menjunjung kejujuran dan menolak segala bentuk penyimpangan meskipun sudah dianggap "kebiasaan". Menolak dengan tegas dan mengarahkan sesuai aturan adalah sikap ASN berintegritas.'
            },
            {
                id: 'q-twk-3', category: 'TWK', topic: 'Empat Konsensus Kebangsaan',
                text: 'Dalam konsep Empat Konsensus Kebangsaan, Bhinneka Tunggal Ika berfungsi sebagai pedoman dalam menghadapi keberagaman di Indonesia. Penerapan nyata nilai tersebut di lingkungan kerja instansi pemerintah adalah...',
                options: [
                    'Memberikan pelayanan prioritas kepada masyarakat yang memiliki latar belakang daerah yang sama.',
                    'Menghindari diskusi dengan rekan kerja yang berbeda pandangan budaya agar tidak terjadi konflik.',
                    'Memberikan hak dan pelayanan yang setara kepada seluruh warga negara tanpa memandang suku, agama, ras, atau golongan.',
                    'Membentuk kelompok kerja berdasarkan kesamaan asal daerah agar komunikasi lebih cepat.',
                    'Mewajibkan seluruh pegawai mengikuti satu tradisi adat tertentu saja di luar acara resmi.'
                ],
                correctIndex: 2,
                explanation: 'Bhinneka Tunggal Ika menekankan persatuan di atas keberagaman. Dalam pelayanan publik, wujud nyatanya adalah perlakuan adil dan setara tanpa diskriminasi.'
            },
            {
                id: 'q-twk-4', category: 'TWK', topic: 'Bahasa Indonesia',
                text: 'Bacalah kutipan berikut: "Transformasi digital di sektor pelayanan publik bukan sekadar memindahkan formulir kertas ke layar gawai. Lebih dari itu, perubahan ini menuntut penyederhanaan birokrasi agar masyarakat benar-benar merasakan kemudahan." Gagasan utama paragraf tersebut adalah...',
                options: [
                    'Penggunaan formulir kertas harus segera dilarang di seluruh instansi.',
                    'Masyarakat lebih menyukai layanan melalui gawai dibandingkan tatap muka.',
                    'Transformasi digital pelayanan publik harus disertai penyederhanaan birokrasi demi kemudahan masyarakat.',
                    'Biaya pengadaan perangkat gawai untuk layanan publik semakin terjangkau.',
                    'Birokrasi tradisional tidak lagi membutuhkan tenaga pegawai manusia.'
                ],
                correctIndex: 2,
                explanation: 'Kalimat pertama dan kedua saling menguatkan inti bahwa transformasi digital bukan hanya soal alat, melainkan penyederhanaan birokrasi agar memudahkan masyarakat.'
            },
            // --- 4 SOAL TIU ---
            {
                id: 'q-tiu-1', category: 'TIU', topic: 'Silogisme (Verbal)',
                text: 'Semua peserta SKD yang lolos passing grade mengikuti tahap SKB. Sebagian peserta dari instansi X tidak mengikuti tahap SKB. Kesimpulan yang paling tepat adalah...',
                options: [
                    'Semua peserta dari instansi X lolos passing grade.',
                    'Sebagian peserta dari instansi X tidak lolos passing grade.',
                    'Tidak ada peserta dari instansi X yang mengikuti tahap SKB.',
                    'Semua peserta yang tidak mengikuti SKB berasal dari instansi X.',
                    'Sebagian peserta yang mengikuti SKB tidak lolos passing grade.'
                ],
                correctIndex: 1,
                explanation: 'Premis 1: P → Q (Lolos PG → Ikut SKB). Kontraposisinya: ~Q → ~P (Tidak ikut SKB → Tidak lolos PG). Karena sebagian peserta instansi X tidak ikut SKB (~Q), maka sebagian peserta instansi X tidak lolos passing grade (~P).'
            },
            {
                id: 'q-tiu-2', category: 'TIU', topic: 'Deret Angka (Numerik)',
                text: 'Perhatikan pola deret angka berikut: 3, 6, 12, 15, 30, 33, ... Angka selanjutnya yang tepat adalah...',
                options: ['36', '48', '66', '69', '72'],
                correctIndex: 2,
                explanation: 'Pola bergantian: ×2, +3, ×2, +3, ×2, +3. Dari 3 ke 6 (×2), 6 ke 12? Tunggu: 3→6 (×2), 6→12 (×2)? Koreksi pola: 3→6 (×2) lalu +3=9... Mari cek: 3, 6 (×2), 12 (×2), 15 (+3), 30 (×2), 33 (+3), maka berikutnya 33 × 2 = 66.'
            },
            {
                id: 'q-tiu-3', category: 'TIU', topic: 'Perbandingan Kuantitatif',
                text: 'Jika x = 35% dari 240 dan y = 1/3 dari 240, manakah hubungan yang benar antara kuantitas x dan y?',
                options: ['x > y', 'x < y', 'x = y', '2x = y', 'Hubungan x dan y tidak dapat ditentukan'],
                correctIndex: 0,
                explanation: 'Karena kedua nilai dikalikan dengan bilangan positif yang sama (240), cukup bandingkan persentasenya: x = 35% dan y = 1/3 ≈ 33,33%. Maka x > y (84 > 80).'
            },
            {
                id: 'q-tiu-4', category: 'TIU', topic: 'Soal Cerita (Numerik)',
                text: 'Sebuah tim terdiri dari 6 pekerja dapat menyelesaikan digitalisasi arsip dalam waktu 12 hari. Jika pimpinan ingin pekerjaan tersebut selesai dalam waktu 8 hari, berapa tambahan pekerja yang dibutuhkan?',
                options: ['2 pekerja', '3 pekerja', '4 pekerja', '6 pekerja', '9 pekerja'],
                correctIndex: 1,
                explanation: 'Perbandingan berbalik nilai: 6 × 12 = P × 8 → 72 = 8P → P = 9 pekerja total. Karena sudah ada 6 pekerja, maka tambahan pekerja yang dibutuhkan adalah 9 - 6 = 3 pekerja.'
            },
            // --- 4 SOAL TKP ---
            {
                id: 'q-tkp-1', category: 'TKP', topic: 'Pelayanan Publik',
                text: 'Seorang warga lansia datang ke loket layanan membawa berkas yang kurang lengkap dan tampak kebingungan menggunakan aplikasi pendaftaran daring. Antrean di belakangnya mulai panjang. Tindakan Anda yang paling tepat adalah...',
                options: [
                    'Meminta beliau pulang dulu untuk melengkapi berkas dan mendaftar lewat aplikasi di rumah.',
                    'Menjelaskan dengan ramah kekurangan berkasnya, membantu mendaftarkan lewat antrean prioritas/pendampingan, lalu mencatat kendala ini sebagai bahan perbaikan panduan layanan bagi lansia.',
                    'Langsung melayani semua permintaannya tanpa syarat meski melanggar prosedur.',
                    'Meminta satpam untuk menggantikan tugas Anda menjelaskan cara memakai aplikasi kepada warga tersebut.',
                    'Melayani warga lansia tersebut dengan tergesa-gesa agar antrean di belakang tidak protes.'
                ],
                scores: [2, 5, 1, 3, 4],
                explanation: 'Skor 5: Menunjukkan empati, solusi cepat/ramah, sekaligus perbaikan layanan berkesinambungan (membuat panduan bagi lansia). Skor 4: Tetap melayani, namun tergesa-gesa sehingga kurang optimal.'
            },
            {
                id: 'q-tkp-2', category: 'TKP', topic: 'Teknologi Informasi & Komunikasi',
                text: 'Instansi Anda baru meluncurkan sistem persuratan elektronik baru untuk menggantikan surat kertas. Sebagian rekan kerja mengeluh sistem ini rumit dan ingin kembali ke cara lama. Bagaimana sikap Anda?',
                options: [
                    'Ikut mengusulkan agar sistem lama tetap dipakai sampai semua pegawai merasa nyaman.',
                    'Menggunakan sistem baru hanya untuk diri sendiri dan tidak memedulikan rekan yang kesulitan.',
                    'Mempelajari fitur sistem baru hingga mahir, lalu berinisiatif membuat ringkasan panduan praktis dan mengajak rekan berdiskusi bersama agar transisi berjalan lancar.',
                    'Melaporkan rekan yang mengeluh kepada atasan karena dianggap menghambat digitalisasi.',
                    'Menunggu jadwal pelatihan resmi dari pusat sebelum mulai menggunakan sistem baru.'
                ],
                scores: [2, 3, 5, 1, 4],
                explanation: 'Skor 5: Proaktif menguasai teknologi baru dan berkolaborasi membantu tim beradaptasi secara efektif. Skor 4: Mau mengikuti sistem baru namun masih pasif menunggu pelatihan resmi.'
            },
            {
                id: 'q-tkp-3', category: 'TKP', topic: 'Profesionalisme',
                text: 'Dua jam sebelum tenggat waktu pengiriman laporan bulanan, Anda menemukan ada kesalahan perhitungan data yang cukup fatal pada bagian yang dikerjakan oleh anggota tim Anda yang sedang izin sakit. Langkah Anda adalah...',
                options: [
                    'Tetap mengirim laporan apa adanya dan memberi catatan bahwa kesalahan berasal dari rekan yang sakit.',
                    'Menunda pengiriman laporan sampai besok ketika rekan tersebut sudah masuk kerja kembali.',
                    'Segera mengambil alih perbaikan data secara teliti dengan memverifikasi sumber aslinya agar laporan tetap akurat dan tepat waktu, lalu menginformasikan perubahannya kepada tim.',
                    'Mengeluh di grup tim agar semua orang tahu bahwa Anda menanggung beban kerja tambahan.',
                    'Meminta atasan untuk memperpanjang tenggat waktu selama tiga hari ke depan.'
                ],
                scores: [1, 2, 5, 3, 4],
                explanation: 'Skor 5: Menunjukkan akuntabilitas tinggi terhadap kualitas dan tenggat waktu tim tanpa menyalahkan orang lain. Skor 4: Berusaha menjaga kualitas dengan meminta perpanjangan waktu, meski tidak sesigap memperbaikinya langsung.'
            },
            {
                id: 'q-tkp-4', category: 'TKP', topic: 'Anti-Radikalisme',
                text: 'Di grup percakapan informal kantor, salah satu rekan membagikan tautan artikel yang bernada provokatif, mendiskreditkan kelompok tertentu, dan mengajak pegawai tidak memercayai aturan negara. Sikap Anda yang paling tepat adalah...',
                options: [
                    'Mendiamkan saja karena itu adalah ruang percakapan informal dan hak kebebasan berpendapat.',
                    'Membalas dengan kalimat keras dan memarahi rekan tersebut di depan semua anggota grup.',
                    'Menyampaikan klarifikasi secara santun berbasis fakta di grup untuk mencegah penyebaran narasi keliru, sekaligus berkoordinasi melalui jalur resmi/atasan sesuai etika instansi.',
                    'Keluar dari grup percakapan tanpa memberikan tanggapan apa pun.',
                    'Menyimpan tautan tersebut lalu meneruskannya ke grup lain untuk menanyakan kebenarannya.'
                ],
                scores: [2, 3, 5, 4, 1],
                explanation: 'Skor 5: Tegas menolak paham/narasi menyimpang, menjaga suasana tetap kondusif dengan klarifikasi santun berbasis fakta, dan menggunakan jalur resmi. Skor 4: Menghindari paparan konten, namun belum mengambil langkah pencegahan aktif.'
            }
        ];

        // ================= STATE APLIKASI =================
        const STORAGE_KEY_CHECKLIST = 'skd2026_checklist_v1';
        const STORAGE_KEY_HISTORY = 'skd2026_tryout_history_v1';

        let completedIds = [];
        let currentFilter = 'ALL';

        // Tryout State
        let activeQuestions = [];
        let currentQIndex = 0;
        let userAnswers = {}; // { questionId: optionIndex }
        let flaggedQuestions = {}; // { questionId: boolean }
        let activeMode = 'ALL';
        let timerSeconds = 0;
        let timerInterval = null;
        let isPaused = false;
        let modalCallback = null;

        // ================= INISIALISASI =================
        document.addEventListener('DOMContentLoaded', () => {
            loadFromStorage();
            renderChecklist();
            updateDashboard();
        });

        function loadFromStorage() {
            try {
                const savedChecklist = localStorage.getItem(STORAGE_KEY_CHECKLIST);
                if (savedChecklist) completedIds = JSON.parse(savedChecklist);
            } catch (e) {
                completedIds = [];
            }
        }

        function saveChecklistToStorage() {
            try {
                localStorage.setItem(STORAGE_KEY_CHECKLIST, JSON.stringify(completedIds));
            } catch (e) {}
        }

        // ================= NAVIGASI TAB =================
        function switchTab(tabName) {
            const views = ['dashboard', 'checklist', 'tryout'];
            views.forEach(v => {
                const viewEl = document.getElementById(`view-${v}`);
                const tabEl = document.getElementById(`tab-${v}`);
                if (v === tabName) {
                    viewEl.classList.remove('hidden');
                    tabEl.className = 'tab-active flex-1 md:flex-none whitespace-nowrap px-4 py-2 rounded-lg text-sm font-semibold transition-all flex items-center justify-center gap-2';
                } else {
                    viewEl.classList.add('hidden');
                    tabEl.className = 'tab-inactive flex-1 md:flex-none whitespace-nowrap px-4 py-2 rounded-lg text-sm font-semibold transition-all flex items-center justify-center gap-2';
                }
            });
            if (tabName === 'dashboard') updateDashboard();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ================= DASHBOARD LOGIC =================
        function updateDashboard() {
            const total = CHECKLIST_DATA.length;
            const done = completedIds.length;
            const pct = total > 0 ? Math.round((done / total) * 100) : 0;

            document.getElementById('dash-progress-text').textContent = `${pct}%`;
            document.getElementById('dash-progress-sub').textContent = `${done} dari ${total} materi telah dikuasai.`;
            document.getElementById('dash-progress-bar').style.width = `${pct}%`;

            const twkDone = CHECKLIST_DATA.filter(i => i.category === 'TWK' && completedIds.includes(i.id)).length;
            const tiuDone = CHECKLIST_DATA.filter(i => i.category === 'TIU' && completedIds.includes(i.id)).length;
            const tkpDone = CHECKLIST_DATA.filter(i => i.category === 'TKP' && completedIds.includes(i.id)).length;

            document.getElementById('dash-count-twk').textContent = `${twkDone} / 5`;
            document.getElementById('dash-count-tiu').textContent = `${tiuDone} / 3`;
            document.getElementById('dash-count-tkp').textContent = `${tkpDone} / 6`;

            // Load Riwayat Tryout Terakhir
            let lastHistory = null;
            try {
                const raw = localStorage.getItem(STORAGE_KEY_HISTORY);
                if (raw) {
                    const arr = JSON.parse(raw);
                    if (arr.length > 0) lastHistory = arr[0];
                }
            } catch (e) {}

            const container = document.getElementById('dash-last-score-container');
            const dateEl = document.getElementById('dash-last-date');

            if (lastHistory) {
                dateEl.textContent = lastHistory.date;
                container.innerHTML = `
                    <div class="bg-slate-50 rounded-xl p-4 border border-slate-200 space-y-3">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-bold px-2.5 py-0.5 rounded bg-indigo-100 text-indigo-700">Mode: ${lastHistory.modeLabel}</span>
                            <span class="text-sm font-extrabold text-slate-900">Total: ${lastHistory.totalScore} / ${lastHistory.totalMax}</span>
                        </div>
                        <div class="grid grid-cols-3 gap-2 text-center">
                            <div class="bg-white rounded-lg p-2 border border-slate-100">
                                <div class="text-[11px] text-slate-500 font-medium">TWK</div>
                                <div class="text-sm font-bold text-indigo-700">${lastHistory.scores.TWK ?? '-'}<span class="text-[10px] font-normal text-slate-400">/${lastHistory.maxes.TWK ?? 0}</span></div>
                            </div>
                            <div class="bg-white rounded-lg p-2 border border-slate-100">
                                <div class="text-[11px] text-slate-500 font-medium">TIU</div>
                                <div class="text-sm font-bold text-sky-700">${lastHistory.scores.TIU ?? '-'}<span class="text-[10px] font-normal text-slate-400">/${lastHistory.maxes.TIU ?? 0}</span></div>
                            </div>
                            <div class="bg-white rounded-lg p-2 border border-slate-100">
                                <div class="text-[11px] text-slate-500 font-medium">TKP</div>
                                <div class="text-sm font-bold text-emerald-700">${lastHistory.scores.TKP ?? '-'}<span class="text-[10px] font-normal text-slate-400">/${lastHistory.maxes.TKP ?? 0}</span></div>
                            </div>
                        </div>
                    </div>
                `;
            }
        }

        // ================= CHECKLIST LOGIC =================
        function setChecklistFilter(filter) {
            currentFilter = filter;
            ['ALL', 'TWK', 'TIU', 'TKP'].forEach(f => {
                const btn = document.getElementById(`filter-${f}`);
                if (f === filter) {
                    btn.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-900 text-white transition';
                } else {
                    btn.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition';
                }
            });
            renderChecklist();
        }

        function toggleChecklistItem(id) {
            if (completedIds.includes(id)) {
                completedIds = completedIds.filter(i => i !== id);
            } else {
                completedIds.push(id);
            }
            saveChecklistToStorage();
            renderChecklist();
            updateDashboard();
        }

        function renderChecklist() {
            const grid = document.getElementById('checklist-grid');
            document.getElementById('checklist-done-badge').textContent = completedIds.length;

            const filtered = currentFilter === 'ALL'
                ? CHECKLIST_DATA
                : CHECKLIST_DATA.filter(item => item.category === currentFilter);

            const catColors = {
                TWK: 'bg-indigo-50 text-indigo-700 border-indigo-100',
                TIU: 'bg-sky-50 text-sky-700 border-sky-100',
                TKP: 'bg-emerald-50 text-emerald-700 border-emerald-100'
            };

            grid.innerHTML = filtered.map(item => {
                const isDone = completedIds.includes(item.id);
                return `
                    <div class="bg-white rounded-2xl p-5 border ${isDone ? 'border-emerald-300 bg-emerald-50/20' : 'border-slate-200'} shadow-sm hover:shadow transition flex flex-col justify-between gap-4">
                        <div class="space-y-3">
                            <div class="flex items-start justify-between gap-3">
                                <label class="flex items-start gap-3 cursor-pointer flex-1">
                                    <input type="checkbox" ${isDone ? 'checked' : ''} onchange="toggleChecklistItem('${item.id}')" class="mt-1 w-5 h-5 rounded border-slate-300 text-emerald-600 focus:ring-emerald-500 cursor-pointer">
                                    <div>
                                        <div class="flex items-center gap-2 mb-1 flex-wrap">
                                            <span class="px-2 py-0.5 rounded-md text-[11px] font-bold border ${catColors[item.category]}">${item.category}</span>
                                            <span class="text-[11px] font-semibold px-2 py-0.5 rounded-full ${isDone ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-100 text-slate-500'}">
                                                ${isDone ? 'Selesai' : 'Belum'}
                                            </span>
                                        </div>
                                        <h4 class="text-base font-bold ${isDone ? 'text-slate-500 line-through' : 'text-slate-900'}">${item.title}</h4>
                                    </div>
                                </label>
                            </div>
                            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed pl-8">${item.desc}</p>
                            <div class="pl-8 flex flex-wrap gap-1.5">
                                ${item.keywords.map(k => `<span class="px-2 py-0.5 rounded bg-slate-100 text-slate-600 text-[11px] font-medium">#${k}</span>`).join('')}
                            </div>
                        </div>
                        <div class="pl-8 pt-2 border-t border-slate-100 text-xs text-slate-600">
                            <strong class="text-slate-800">Tips:</strong> ${item.tips}
                        </div>
                    </div>
                `;
            }).join('');
        }

        function openResetModal() {
            showModal(
                'Reset Progres Belajar?',
                'Semua centang checklist materi (TWK, TIU, TKP) akan dikembalikan ke status "Belum". Riwayat tryout tetap aman.',
                () => {
                    completedIds = [];
                    saveChecklistToStorage();
                    renderChecklist();
                    updateDashboard();
                }
            );
        }

        // ================= MINI TRYOUT LOGIC =================
        function startTryout(mode) {
            activeMode = mode;
            if (mode === 'ALL') {
                activeQuestions = [...QUESTION_BANK];
                timerSeconds = 12 * 60; // 12 menit
            } else {
                activeQuestions = QUESTION_BANK.filter(q => q.category === mode);
                timerSeconds = mode === 'TIU' ? 5 * 60 : 4 * 60;
            }
            currentQIndex = 0;
            userAnswers = {};
            flaggedQuestions = {};
            isPaused = false;

            const modeLabels = { ALL: 'Tryout Gabungan', TWK: 'Fokus TWK', TIU: 'Fokus TIU', TKP: 'Fokus TKP' };
            document.getElementById('to-mode-badge').textContent = modeLabels[mode];
            document.getElementById('to-pause-btn').textContent = 'Pause';

            document.getElementById('tryout-setup').classList.add('hidden');
            document.getElementById('tryout-result').classList.add('hidden');
            document.getElementById('tryout-active').classList.remove('hidden');

            renderQuestion();
            renderNavGrid();
            startTimer();
        }

        function startTimer() {
            clearInterval(timerInterval);
            updateTimerDisplay();
            timerInterval = setInterval(() => {
                if (!isPaused) {
                    timerSeconds--;
                    updateTimerDisplay();
                    if (timerSeconds <= 0) {
                        clearInterval(timerInterval);
                        finishTryout();
                    }
                }
            }, 1000);
        }

        function updateTimerDisplay() {
            const m = Math.floor(Math.max(0, timerSeconds) / 60).toString().padStart(2, '0');
            const s = (Math.max(0, timerSeconds) % 60).toString().padStart(2, '0');
            document.getElementById('to-timer').textContent = `${m}:${s}`;
        }

        function togglePauseTimer() {
            isPaused = !isPaused;
            document.getElementById('to-pause-btn').textContent = isPaused ? 'Lanjut' : 'Pause';
        }

        function renderQuestion() {
            const q = activeQuestions[currentQIndex];
            document.getElementById('to-question-counter').textContent = `Soal ${currentQIndex + 1} dari ${activeQuestions.length}`;

            const badge = document.getElementById('q-category-badge');
            badge.textContent = q.category;
            badge.className = `px-2.5 py-1 rounded-md text-xs font-bold ${
                q.category === 'TWK' ? 'bg-indigo-100 text-indigo-700' :
                q.category === 'TIU' ? 'bg-sky-100 text-sky-700' : 'bg-emerald-100 text-emerald-700'
            }`;

            document.getElementById('q-topic-text').textContent = q.topic;
            document.getElementById('q-text').textContent = q.text;
            document.getElementById('q-flag-checkbox').checked = !!flaggedQuestions[q.id];

            const letters = ['A', 'B', 'C', 'D', 'E'];
            const selected = userAnswers[q.id];

            document.getElementById('q-options').innerHTML = q.options.map((opt, idx) => {
                const isSelected = selected === idx;
                return `
                    <button onclick="selectOption(${idx})" class="w-full text-left p-3.5 rounded-xl border-2 transition flex items-start gap-3 ${
                        isSelected
                            ? 'border-indigo-600 bg-indigo-50/70 text-slate-900'
                            : 'border-slate-200 hover:border-indigo-300 hover:bg-slate-50 text-slate-700'
                    }">
                        <span class="w-6 h-6 rounded-lg shrink-0 flex items-center justify-center text-xs font-bold ${
                            isSelected ? 'bg-indigo-600 text-white' : 'bg-slate-100 text-slate-600'
                        }">${letters[idx]}</span>
                        <span class="text-xs sm:text-sm leading-relaxed">${opt}</span>
                    </button>
                `;
            }).join('');

            document.getElementById('btn-prev').disabled = currentQIndex === 0;
            const nextBtn = document.getElementById('btn-next');
            if (currentQIndex === activeQuestions.length - 1) {
                nextBtn.textContent = 'Selesai & Nilai';
                nextBtn.onclick = openFinishModal;
                nextBtn.className = 'px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold transition';
            } else {
                nextBtn.textContent = 'Selanjutnya →';
                nextBtn.onclick = nextQuestion;
                nextBtn.className = 'px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition';
            }
        }

        function renderNavGrid() {
            const grid = document.getElementById('to-nav-grid');
            grid.innerHTML = activeQuestions.map((q, idx) => {
                const isAnswered = userAnswers[q.id] !== undefined;
                const isFlagged = !!flaggedQuestions[q.id];
                const isCurrent = idx === currentQIndex;

                let bgClass = 'bg-slate-100 text-slate-700 border-slate-200';
                if (isFlagged) bgClass = 'bg-amber-400 text-slate-900 border-amber-500';
                else if (isAnswered) bgClass = 'bg-emerald-500 text-white border-emerald-600';

                return `
                    <button onclick="jumpToQuestion(${idx})" class="h-10 rounded-xl border text-xs font-bold transition ${bgClass} ${isCurrent ? 'ring-2 ring-indigo-600 ring-offset-1' : ''}">
                        ${idx + 1}
                    </button>
                `;
            }).join('');
        }

        function selectOption(idx) {
            const q = activeQuestions[currentQIndex];
            userAnswers[q.id] = idx;
            renderQuestion();
            renderNavGrid();
        }

        function toggleFlag() {
            const q = activeQuestions[currentQIndex];
            flaggedQuestions[q.id] = document.getElementById('q-flag-checkbox').checked;
            renderNavGrid();
        }

        function prevQuestion() {
            if (currentQIndex > 0) {
                currentQIndex--;
                renderQuestion();
                renderNavGrid();
            }
        }

        function nextQuestion() {
            if (currentQIndex < activeQuestions.length - 1) {
                currentQIndex++;
                renderQuestion();
                renderNavGrid();
            }
        }

        function jumpToQuestion(idx) {
            currentQIndex = idx;
            renderQuestion();
            renderNavGrid();
        }

        function openFinishModal() {
            const unanswered = activeQuestions.filter(q => userAnswers[q.id] === undefined).length;
            const msg = unanswered > 0
                ? `Masih ada ${unanswered} soal yang belum dijawab. Apakah Anda yakin ingin mengakhiri dan melihat nilai sekarang?`
                : 'Semua soal sudah terjawab. Yakin ingin mengakhiri dan melihat hasil penilaian?';
            showModal('Akhiri Mini Tryout?', msg, finishTryout);
        }

        function finishTryout() {
            clearInterval(timerInterval);
            document.getElementById('tryout-active').classList.add('hidden');
            document.getElementById('tryout-result').classList.remove('hidden');

            const scores = { TWK: 0, TIU: 0, TKP: 0 };
            const maxes = { TWK: 0, TIU: 0, TKP: 0 };
            const pgPercent = { TWK: 43.3, TIU: 45.7, TKP: 73.8 };

            activeQuestions.forEach(q => {
                maxes[q.category] += 5;
                const ans = userAnswers[q.id];
                if (ans !== undefined) {
                    if (q.category === 'TKP') {
                        scores.TKP += q.scores[ans];
                    } else if (ans === q.correctIndex) {
                        scores[q.category] += 5;
                    }
                }
            });

            const totalScore = scores.TWK + scores.TIU + scores.TKP;
            const totalMax = maxes.TWK + maxes.TIU + maxes.TKP;

            const modeLabels = { ALL: 'Tryout Gabungan', TWK: 'Fokus TWK', TIU: 'Fokus TIU', TKP: 'Fokus TKP' };
            const nowStr = new Date().toLocaleDateString('id-ID', { day: 'numeric', month: 'short', year: 'numeric', hour: '2-digit', minute: '2-digit' });

            // Save to localStorage
            try {
                const raw = localStorage.getItem(STORAGE_KEY_HISTORY);
                const hist = raw ? JSON.parse(raw) : [];
                hist.unshift({
                    date: nowStr,
                    modeLabel: modeLabels[activeMode],
                    scores, maxes, totalScore, totalMax
                });
                localStorage.setItem(STORAGE_KEY_HISTORY, JSON.stringify(hist.slice(0, 10)));
            } catch (e) {}

            document.getElementById('res-meta').textContent = `${modeLabels[activeMode]} • ${nowStr} • Skor Total: ${totalScore}/${totalMax}`;

            // Render Score Cards
            const categoriesToShow = activeMode === 'ALL' ? ['TWK', 'TIU', 'TKP'] : [activeMode];
            document.getElementById('res-score-cards').innerHTML = categoriesToShow.map(cat => {
                const s = scores[cat];
                const m = maxes[cat];
                const pct = m > 0 ? Math.round((s / m) * 100) : 0;
                const pass = pct >= pgPercent[cat];
                const colorText = cat === 'TWK' ? 'text-indigo-700' : cat === 'TIU' ? 'text-sky-700' : 'text-emerald-700';
                const barColor = pass ? 'bg-emerald-500' : 'bg-amber-500';
                return `
                    <div class="bg-slate-50 rounded-2xl p-5 border border-slate-200">
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-sm font-bold ${colorText}">${cat}</span>
                            <span class="text-[11px] font-bold px-2 py-0.5 rounded-full ${pass ? 'bg-emerald-100 text-emerald-700' : 'bg-amber-100 text-amber-700'}">
                                ${pass ? '≥ Standar PG' : '< Standar PG'}
                            </span>
                        </div>
                        <div class="flex items-baseline gap-1.5 mb-1">
                            <span class="text-3xl font-extrabold text-slate-900">${s}</span>
                            <span class="text-sm text-slate-500">/ ${m} (${pct}%)</span>
                        </div>
                        <div class="w-full bg-slate-200 rounded-full h-2 mt-2 mb-1.5">
                            <div class="${barColor} h-2 rounded-full" style="width: ${pct}%"></div>
                        </div>
                        <p class="text-[11px] text-slate-500">Acuan PG SKD: minimal ${pgPercent[cat]}%</p>
                    </div>
                `;
            }).join('');

            // Render Pembahasan
            const letters = ['A', 'B', 'C', 'D', 'E'];
            document.getElementById('res-review-list').innerHTML = activeQuestions.map((q, idx) => {
                const ans = userAnswers[q.id];
                let statusBadge = '';
                if (q.category === 'TKP') {
                    const gained = ans !== undefined ? q.scores[ans] : 0;
                    statusBadge = `<span class="px-2.5 py-0.5 rounded-full text-xs font-bold ${gained === 5 ? 'bg-emerald-100 text-emerald-700' : gained >= 4 ? 'bg-sky-100 text-sky-700' : 'bg-amber-100 text-amber-700'}">Skor Anda: ${gained} / 5</span>`;
                } else {
                    const isRight = ans === q.correctIndex;
                    statusBadge = `<span class="px-2.5 py-0.5 rounded-full text-xs font-bold ${isRight ? 'bg-emerald-100 text-emerald-700' : 'bg-rose-100 text-rose-700'}">${isRight ? 'Benar (+5)' : (ans === undefined ? 'Kosong (0)' : 'Salah (0)')}</span>`;
                }

                return `
                    <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-3">
                        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-2.5">
                            <div class="flex items-center gap-2">
                                <span class="text-xs font-bold text-slate-800">No. ${idx + 1}</span>
                                <span class="px-2 py-0.5 rounded text-[11px] font-bold bg-slate-100 text-slate-700">${q.category} • ${q.topic}</span>
                            </div>
                            ${statusBadge}
                        </div>
                        <p class="text-sm font-medium text-slate-800 leading-relaxed">${q.text}</p>
                        <div class="space-y-1.5">
                            ${q.options.map((opt, i) => {
                                const isUserPick = ans === i;
                                let rowClass = 'bg-slate-50 border-slate-100 text-slate-600';
                                let scoreTag = '';
                                if (q.category === 'TKP') {
                                    const sVal = q.scores[i];
                                    scoreTag = `<span class="ml-auto text-[11px] font-bold px-2 py-0.5 rounded ${sVal === 5 ? 'bg-emerald-100 text-emerald-700' : sVal === 4 ? 'bg-sky-100 text-sky-700' : 'bg-slate-200 text-slate-600'}">Skor ${sVal}</span>`;
                                    if (sVal === 5) rowClass = 'bg-emerald-50 border-emerald-200 text-emerald-900 font-medium';
                                    else if (isUserPick) rowClass = 'bg-indigo-50 border-indigo-200 text-indigo-900';
                                } else {
                                    if (i === q.correctIndex) {
                                        rowClass = 'bg-emerald-50 border-emerald-200 text-emerald-900 font-medium';
                                        scoreTag = `<span class="ml-auto text-[11px] font-bold text-emerald-700">✓ Kunci</span>`;
                                    } else if (isUserPick) {
                                        rowClass = 'bg-rose-50 border-rose-200 text-rose-900';
                                        scoreTag = `<span class="ml-auto text-[11px] font-bold text-rose-700">✗ Pilihan Anda</span>`;
                                    }
                                }
                                return `
                                    <div class="flex items-start gap-2.5 p-2.5 rounded-xl border text-xs ${rowClass}">
                                        <span class="font-bold shrink-0">${letters[i]}.</span>
                                        <span class="flex-1">${opt}</span>
                                        ${scoreTag}
                                    </div>
                                `;
                            }).join('')}
                        </div>
                        <div class="bg-indigo-50/60 border border-indigo-100 rounded-xl p-3.5 text-xs text-slate-700 leading-relaxed">
                            <strong class="text-indigo-800">Pembahasan:</strong> ${q.explanation}
                        </div>
                    </div>
                `;
            }).join('');

            updateDashboard();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function resetTryoutToSetup() {
            clearInterval(timerInterval);
            document.getElementById('tryout-result').classList.add('hidden');
            document.getElementById('tryout-active').classList.add('hidden');
            document.getElementById('tryout-setup').classList.remove('hidden');
        }

        // ================= CUSTOM MODAL =================
        function showModal(title, message, onConfirm) {
            document.getElementById('modal-title').textContent = title;
            document.getElementById('modal-message').textContent = message;
            modalCallback = onConfirm;
            document.getElementById('app-modal').classList.remove('hidden');
            document.getElementById('modal-confirm-btn').onclick = () => {
                closeModal();
                if (modalCallback) modalCallback();
            };
        }

        function closeModal() {
            document.getElementById('app-modal').classList.add('hidden');
            modalCallback = null;
        }
    </script>
</body>
</html>
