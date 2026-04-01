<!DOCTYPE html>
<html lang="ar" dir="rtl">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Night Shift Dashboard | لوحة تحكم الوردية الليلية</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        :root {
            --bg-color: #0f172a;
            --surface-color: #1e293b;
            --primary-color: #3b82f6;
            --text-main: #f8fafc;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            min-height: 100vh;
        }

        .glass-panel {
            background: rgba(30, 41, 59, 0.7);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 1rem;
        }

        .glowing-text { text-shadow: 0 0 15px rgba(59, 130, 246, 0.5); }
        .table-container::-webkit-scrollbar { width: 8px; height: 8px; }
        .table-container::-webkit-scrollbar-track { background: #0f172a; }
        .table-container::-webkit-scrollbar-thumb { background: #3b82f6; border-radius: 4px; }

        .loader {
            border: 4px solid rgba(255, 255, 255, 0.1);
            border-top: 4px solid var(--primary-color);
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        
        tbody tr.normal-row:hover { background-color: rgba(59, 130, 246, 0.15); }
        th.sortable:hover { background-color: rgba(255, 255, 255, 0.05); color: white; cursor: pointer; }
        input[type="date"]::-webkit-calendar-picker-indicator { filter: invert(1); cursor: pointer; }

        .tab-btn { transition: all 0.3s ease; }
        .tab-btn.active { background-color: rgba(59, 130, 246, 0.2); border-color: #3b82f6; color: #fff; }
        
        .filter-btn { transition: all 0.3s ease; }
        .filter-btn.active { background-color: #1e293b; border-color: #3b82f6; color: #60a5fa; box-shadow: 0 0 10px rgba(59, 130, 246, 0.3); }
        .filter-btn.active-red { background-color: rgba(153, 27, 27, 0.2); border-color: #ef4444; color: #f87171; box-shadow: 0 0 10px rgba(239, 68, 68, 0.3); }
        .filter-btn.active-amber { background-color: rgba(245, 158, 11, 0.2); border-color: #f59e0b; color: #fbbf24; box-shadow: 0 0 10px rgba(245, 158, 11, 0.3); }
        
        .sticky-col { position: sticky; right: 0; background-color: #1e293b; z-index: 5; border-left: 1px solid rgba(255,255,255,0.1); }
        thead .sticky-col { z-index: 20; background-color: #1e293b; }
    </style>
</head>

<body class="p-6 md:p-10 relative overflow-x-hidden">

    <div class="fixed top-[-10%] left-[-10%] w-[40%] h-[40%] rounded-full bg-blue-600 opacity-20 blur-[120px] pointer-events-none"></div>
    <div class="fixed bottom-[-10%] right-[-10%] w-[40%] h-[40%] rounded-full bg-indigo-600 opacity-20 blur-[120px] pointer-events-none"></div>

    <div class="max-w-7xl mx-auto relative z-10">
        <header class="mb-8 text-center md:text-right flex flex-col xl:flex-row justify-between items-center gap-6">
            <div>
                <h1 class="text-4xl font-extrabold glowing-text text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-indigo-500">
                    متابعة أداء الوردية الليلية
                </h1>
                <p class="text-slate-400 mt-2">لوحة تحكم ذكية لدمج وحساب ساعات وأداء فريق Room 106</p>
            </div>

            <div class="glass-panel p-4 flex flex-wrap items-center justify-center gap-3">
                <div class="flex items-center gap-2 bg-slate-800 border border-slate-600 rounded-lg px-3 py-1.5">
                    <span class="text-slate-400 text-sm font-bold">التاريخ:</span>
                    <input type="date" id="selectedDate" class="bg-transparent text-white focus:outline-none text-sm cursor-pointer" title="اختر التاريخ">
                </div>
                
                <button onclick="fetchData('day')" class="bg-indigo-600 hover:bg-indigo-500 transition-colors px-4 py-2 rounded-lg font-bold shadow-lg shadow-indigo-500/30 flex items-center gap-2 text-sm">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                    <span>يوم واحد</span>
                </button>

                <button onclick="fetchData('week')" id="fetchBtn" class="bg-blue-600 hover:bg-blue-500 transition-colors px-4 py-2 rounded-lg font-bold shadow-lg shadow-blue-500/30 flex items-center gap-2 text-sm">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path></svg>
                    <span>أسبوع كامل</span>
                </button>
                
                <button onclick="exportToGoogleSheets()" id="exportBtn" disabled class="bg-[#0f9d58] hover:bg-[#0b8043] transition-colors px-4 py-2 rounded-lg font-bold shadow-lg shadow-green-500/30 flex items-center gap-2 text-sm disabled:opacity-50 disabled:cursor-not-allowed">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path></svg>
                    <span id="exportBtnText">إرسال للشيت</span>
                </button>
            </div>
        </header>

        <div id="loading" class="hidden flex-col items-center justify-center py-20">
            <div class="loader mb-4"></div>
            <p class="text-blue-400 font-semibold animate-pulse mt-4">جاري جلب ودمج البيانات...</p>
        </div>
        
        <div id="errorBox" class="hidden bg-amber-900/30 border border-amber-500/50 text-amber-200 p-4 rounded-xl mb-8 flex items-start gap-3">
            <span class="text-2xl">⚠️</span>
            <div>
                <h3 class="font-bold">ملاحظة:</h3>
                <p id="errorMsg" class="text-sm mt-1"></p>
            </div>
        </div>

        <div id="dashboardContent" class="hidden">
            
            <div class="flex justify-center flex-wrap items-center gap-3 mb-8 bg-slate-800/50 p-2 rounded-xl border border-white/5 w-fit mx-auto shadow-lg">
                <div class="flex gap-2">
                    <button onclick="setTab('main')" id="tab-main" class="tab-btn active px-4 md:px-6 py-2.5 rounded-lg border border-transparent text-slate-300 font-bold flex items-center gap-2 text-sm md:text-base">
                        <span>الجدول الرئيسي</span> <span class="hidden md:inline">📋</span>
                    </button>
                    <button onclick="setTab('alerts')" id="tab-alerts" class="tab-btn px-4 md:px-6 py-2.5 rounded-lg border border-transparent text-slate-300 font-bold flex items-center gap-2 text-sm md:text-base">
                        <span class="text-amber-400">التنبيهات</span> <span class="hidden md:inline">⚠️</span>
                    </button>
                    <button onclick="setTab('stats')" id="tab-stats" class="tab-btn px-4 md:px-6 py-2.5 rounded-lg border border-transparent text-slate-300 font-bold flex items-center gap-2 text-sm md:text-base">
                        <span>الإحصائيات</span> <span class="hidden md:inline">📊</span>
                    </button>
                    <button onclick="setTab('report')" id="tab-report" class="tab-btn px-4 md:px-6 py-2.5 rounded-lg border border-transparent text-slate-300 font-bold flex items-center gap-2 text-sm md:text-base bg-indigo-900/30 text-indigo-300 border-indigo-500/30">
                        <span>التقرير المجمع</span> <span class="hidden md:inline">📅</span>
                    </button>
                </div>
            </div>

            <div id="statsSection" class="hidden">
                <div class="grid grid-cols-2 md:grid-cols-4 gap-6 mb-8">
                    <div class="glass-panel p-6 flex flex-col items-center justify-center text-center">
                        <span class="text-slate-400 text-sm font-bold mb-1">إجمالي الحركات</span>
                        <span id="statTotal" class="text-4xl font-extrabold text-white">0</span>
                    </div>
                    <div class="glass-panel p-6 flex flex-col items-center justify-center text-center">
                        <span class="text-emerald-400 text-sm font-bold mb-1">حاضر (P)</span>
                        <span id="statPresent" class="text-4xl font-extrabold text-emerald-400">0</span>
                    </div>
                    <div class="glass-panel p-6 flex flex-col items-center justify-center text-center">
                        <span class="text-amber-400 text-sm font-bold mb-1">تدريب (T/PT)</span>
                        <span id="statTraining" class="text-4xl font-extrabold text-amber-400">0</span>
                    </div>
                    <div class="glass-panel p-6 flex flex-col items-center justify-center text-center">
                        <span class="text-rose-400 text-sm font-bold mb-1">إجمالي ساعات التعطل</span>
                        <span id="statDelay" class="text-4xl font-extrabold text-rose-400">0</span>
                    </div>
                </div>
            </div>

            <div id="tableSection" class="glass-panel overflow-hidden">
                <div class="p-4 border-b border-white/10 flex flex-col md:flex-row justify-between items-center gap-4">
                    <h2 id="tableTitle" class="text-xl font-bold">تفاصيل الأفراد للفترة المحددة</h2>

                    <div id="filtersContainer" class="flex flex-wrap justify-center gap-2">
                        <button onclick="setFilter('all')" id="filter-all" class="filter-btn active px-4 py-1.5 rounded-full border border-slate-600 text-sm font-bold text-slate-300 bg-slate-800/80">الكل</button>
                        <button onclick="setFilter('P')" id="filter-P" class="filter-btn px-4 py-1.5 rounded-full border border-slate-600 text-sm font-bold text-slate-300 bg-slate-800/80 hover:bg-slate-700">P حاضر</button>
                        <button onclick="setFilter('PT')" id="filter-PT" class="filter-btn px-4 py-1.5 rounded-full border border-slate-600 text-sm font-bold text-slate-300 bg-slate-800/80 hover:bg-slate-700">PT جزئي</button>
                        <button onclick="setFilter('T')" id="filter-T" class="filter-btn px-4 py-1.5 rounded-full border border-slate-600 text-sm font-bold text-slate-300 bg-slate-800/80 hover:bg-slate-700">T تدريب</button>
                        <button onclick="setFilter('0')" id="filter-0" class="filter-btn px-4 py-1.5 rounded-full border border-red-500/50 text-sm font-bold text-red-400 bg-red-900/10 hover:bg-red-900/30">غائب</button>
                    </div>

                    <input type="text" id="searchInput" onkeyup="filterSearch()" placeholder="ابحث بالاسم أو رقم الجهاز..."
                        class="bg-slate-800 border border-slate-600 rounded-lg px-4 py-1.5 text-sm text-white focus:outline-none focus:border-blue-500 w-full md:w-64">
                </div>

                <div class="table-container overflow-x-auto max-h-[600px]">
                    <table class="w-full text-right border-collapse select-none">
                        <thead class="sticky top-0 bg-slate-800 text-slate-300 text-sm uppercase font-semibold z-10">
                            <tr>
                                <th class="p-4 border-b border-slate-700 text-center sortable transition-colors" onclick="sortData('date')">التاريخ ↕</th>
                                <th class="p-4 border-b border-slate-700 sortable transition-colors" onclick="sortData('name')">الاسم ↕</th>
                                <th class="p-4 border-b border-slate-700 text-center sortable transition-colors" onclick="sortData('pc')">رقم الـ PC ↕</th>
                                <th class="p-4 border-b border-slate-700 text-center sortable transition-colors" onclick="sortData('attendance')">الحضور ↕</th>
                                <th class="p-4 border-b border-slate-700">طبيعة العمل</th>
                                <th class="p-4 border-b border-slate-700 text-center text-amber-300 sortable transition-colors" onclick="sortData('prodHours')">ساعات الإنتاج ↕</th>
                                <th class="p-4 border-b border-slate-700 text-center text-rose-300 sortable transition-colors" onclick="sortData('delay')">التعطل ↕</th>
                                <th class="p-4 border-b border-slate-700 text-center text-emerald-300 sortable transition-colors" onclick="sortData('totalHours')">الإجمالي ↕</th>
                            </tr>
                        </thead>
                        <tbody id="tableBody" class="text-sm"></tbody>
                    </table>
                </div>
            </div>

            <div id="reportSection" class="hidden glass-panel overflow-hidden">
                <div class="p-4 border-b border-white/10 bg-indigo-900/20 flex flex-col md:flex-row justify-between items-center gap-4">
                    <div>
                        <h2 class="text-xl font-bold text-indigo-300">التقرير المجمع الشامل للأفراد</h2>
                        <p class="text-xs text-slate-400 mt-1">تتبع (الإنتاج) و (التعطل) لكل فرد يومياً وإجمالي الإنجاز مقارنة بالمطلوب.</p>
                    </div>

                    <div class="flex items-center gap-2 bg-indigo-950/60 rounded-lg px-3 py-1.5 border border-indigo-500/30">
                        <span class="text-slate-300 text-sm font-bold">من</span>
                        <input type="date" id="customDateFrom" class="bg-transparent text-white focus:outline-none text-sm cursor-pointer">
                        <span class="text-slate-300 text-sm font-bold">إلى</span>
                        <input type="date" id="customDateTo" class="bg-transparent text-white focus:outline-none text-sm cursor-pointer">
                        
                        <button onclick="fetchReportData()" class="bg-indigo-600 hover:bg-indigo-500 text-white p-1.5 rounded-md transition-colors shadow-lg shadow-indigo-500/20 flex items-center justify-center" title="بحث في هذه الفترة">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg>
                        </button>
                    </div>
                </div>
                
                <div class="p-4 border-b border-white/10 flex flex-col md:flex-row justify-between items-center gap-4 bg-slate-800/30">
                    <div id="reportFiltersContainer" class="flex flex-wrap justify-center items-center gap-3">
                        
                        <div class="flex items-center gap-2 bg-slate-900 border border-slate-600 rounded-lg px-2 py-1.5 shadow-inner">
                            <span class="text-slate-400 text-xs font-bold whitespace-nowrap">تطبيق الفلتر على يوم:</span>
                            <select id="reportFilterDateSelect" onchange="renderReportTable()" class="bg-transparent text-white text-sm font-bold focus:outline-none cursor-pointer outline-none">
                                <option value="all" class="bg-slate-800 text-white">كل الأيام</option>
                            </select>
                        </div>
                        
                        <div class="w-px h-6 bg-slate-600 mx-1 hidden md:block"></div>

                        <div class="flex flex-wrap justify-center gap-2">
                            <button onclick="setReportFilter('all')" id="rep-filter-all" class="filter-btn active px-4 py-1.5 rounded-full border border-slate-600 text-sm font-bold text-slate-300 bg-slate-800/80">الكل</button>
                            <button onclick="setReportFilter('alerts')" id="rep-filter-alerts" class="filter-btn px-4 py-1.5 rounded-full border border-amber-500/50 text-sm font-bold text-amber-400 bg-amber-900/10 hover:bg-amber-900/30">⚠️ التنبيهات</button>
                            <button onclick="setReportFilter('P')" id="rep-filter-P" class="filter-btn px-4 py-1.5 rounded-full border border-slate-600 text-sm font-bold text-slate-300 bg-slate-800/80 hover:bg-slate-700">P حاضر</button>
                            <button onclick="setReportFilter('PT')" id="rep-filter-PT" class="filter-btn px-4 py-1.5 rounded-full border border-slate-600 text-sm font-bold text-slate-300 bg-slate-800/80 hover:bg-slate-700">PT جزئي</button>
                            <button onclick="setReportFilter('T')" id="rep-filter-T" class="filter-btn px-4 py-1.5 rounded-full border border-slate-600 text-sm font-bold text-slate-300 bg-slate-800/80 hover:bg-slate-700">T تدريب</button>
                            <button onclick="setReportFilter('0')" id="rep-filter-0" class="filter-btn px-4 py-1.5 rounded-full border border-red-500/50 text-sm font-bold text-red-400 bg-red-900/10 hover:bg-red-900/30">غائب</button>
                        </div>
                    </div>

                    <input type="text" id="reportSearchInput" onkeyup="filterReportSearch()" placeholder="ابحث بالاسم أو رقم الجهاز..."
                        class="bg-slate-900 border border-slate-600 rounded-lg px-4 py-1.5 text-sm text-white focus:outline-none focus:border-indigo-500 w-full xl:w-64 shadow-inner">
                </div>

                <div class="table-container overflow-x-auto max-h-[600px]">
                    <table class="w-full text-right border-collapse select-none">
                        <thead id="reportTableHead" class="sticky top-0 bg-[#1e293b] text-slate-300 text-sm font-semibold z-10 whitespace-nowrap shadow-md">
                        </thead>
                        <tbody id="reportTableBody" class="text-sm">
                            <tr><td colspan="15" class="p-8 text-center text-slate-400">حدد التاريخ واضغط بحث لجلب التقرير المجمع.</td></tr>
                        </tbody>
                    </table>
                </div>
            </div>

        </div>
    </div>

    <script>
        const SHEET_1_ID = '1B9KkhmfNLr_yjf6OXXr8s86XJA-jfKoUX5DVN_CcYvY'; 
        const SHEET_2_ID = '1lhK95iH9o8zlGVvwR1Zkb013GT2dcm9A9nkKiqSWpiM'; 
        const SHEET_3_ID = '10YdpMgmzn8uHl2al9zx4i8UNXNnpzuOwNDZsnxbG-AA'; 
        const SHEET_3_GID = '458436496'; 
        
        const WEB_APP_URL = 'https://script.google.com/macros/s/AKfycbwXKFozUfOsdKJ6SQ_O6bbCFE014-oF35IbWH3krSCC-JB84OPBHNU495sQC6B3ijG2AA/exec';

        let globalData = [];
        let sortCol = '';
        let sortAsc = false;
        let currentTab = 'main'; 
        let currentFilter = 'all';
        
        let reportAggregatedData = {};
        let reportDatesList = [];
        let currentReportFilter = 'all'; 

        window.onload = () => {
            const today = new Date();
            const yyyy = today.getFullYear();
            const mm = String(today.getMonth() + 1).padStart(2, '0');
            const dd = String(today.getDate()).padStart(2, '0');
            const dateString = `${yyyy}-${mm}-${dd}`;
            
            document.getElementById('selectedDate').value = dateString;
            document.getElementById('customDateFrom').value = dateString;
            document.getElementById('customDateTo').value = dateString;
        };

        function setTab(tab) {
            currentTab = tab;
            document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
            document.getElementById(`tab-${tab}`).classList.add('active');

            const statsSection = document.getElementById('statsSection');
            const tableSection = document.getElementById('tableSection');
            const reportSection = document.getElementById('reportSection');

            statsSection.classList.add('hidden');
            tableSection.classList.add('hidden');
            reportSection.classList.add('hidden');

            if (tab === 'stats') {
                statsSection.classList.remove('hidden');
            } else if (tab === 'report') {
                reportSection.classList.remove('hidden');
            } else {
                tableSection.classList.remove('hidden');
                
                if (tab === 'alerts') {
                    document.getElementById('filtersContainer').classList.add('hidden');
                    document.getElementById('tableTitle').innerHTML = '<span class="text-amber-400">أقل من الحد المطلوب ⚠️</span>';
                } else {
                    document.getElementById('filtersContainer').classList.remove('hidden');
                    document.getElementById('tableTitle').innerText = 'تفاصيل الأفراد للفترة المحددة';
                }
                renderTable(); 
            }
        }

        function setFilter(filterVal) {
            currentFilter = filterVal;
            document.querySelectorAll('#filtersContainer .filter-btn').forEach(btn => btn.classList.remove('active', 'active-red'));
            const activeBtn = document.getElementById(`filter-${filterVal}`);
            if (filterVal === '0') activeBtn.classList.add('active-red');
            else activeBtn.classList.add('active');
            renderTable();
        }
        
        function setReportFilter(filterVal) {
            currentReportFilter = filterVal;
            document.querySelectorAll('#reportFiltersContainer .filter-btn').forEach(btn => btn.classList.remove('active', 'active-red', 'active-amber'));
            
            const activeBtn = document.getElementById(`rep-filter-${filterVal}`);
            if (filterVal === '0') activeBtn.classList.add('active-red');
            else if (filterVal === 'alerts') activeBtn.classList.add('active-amber');
            else activeBtn.classList.add('active');
            
            renderReportTable();
        }

        function getDatesInRange(startDate, endDate) {
            const dates = [];
            let currentDate = new Date(startDate.getTime());
            while (currentDate <= endDate) {
                dates.push(new Date(currentDate));
                currentDate.setDate(currentDate.getDate() + 1);
            }
            return dates;
        }

        async function fetchSafe(sheetId, queryParam) {
            try {
                const url = `https://docs.google.com/spreadsheets/d/${sheetId}/gviz/tq?tqx=out:json&${queryParam}`;
                const response = await fetch(url);
                if (!response.ok) return null;
                const text = await response.text();
                const matches = text.match(/google\.visualization\.Query\.setResponse\((.+)\);/);
                if (!matches) return null;
                const jsonObj = JSON.parse(matches[1]);
                if (jsonObj.status === 'error') return null;
                return jsonObj.table;
            } catch (e) {
                return null;
            }
        }

        function isSameDate(dateStr, dateObj) {
            let y = dateObj.getFullYear().toString();
            let m = (dateObj.getMonth() + 1).toString();
            let d = dateObj.getDate().toString();
            let mm = m.padStart(2, '0');
            let dd = d.padStart(2, '0');
            
            let s = String(dateStr).trim();
            if (!s) return false;
            if (s.includes(`${m}/${d}/${y}`) || s.includes(`${mm}/${dd}/${y}`) || s.includes(`${d}/${m}/${y}`) || s.includes(`${dd}/${mm}/${y}`) || s.includes(`${y}-${mm}-${dd}`) || s.includes(`${y}-${m}-${d}`)) return true;
            if (s.includes(`Date(${y}, ${dateObj.getMonth()}`) || s.includes(`Date(${y},${dateObj.getMonth()}`)) return true;
            return false;
        }

        function getMatchIndex(table, dateObj) {
            if (table.cols) {
                let headerRow = table.cols.map(c => c ? String(c.label || c.id || '') : '');
                let idx = headerRow.findIndex(val => isSameDate(val, dateObj));
                if (idx !== -1) return idx;
            }
            if (table.rows) {
                for (let i = 0; i < Math.min(5, table.rows.length); i++) {
                    let r = table.rows[i];
                    if (!r || !r.c) continue;
                    let rowStrs = r.c.map(cell => cell ? String(cell.f || cell.v || '') : '');
                    let idx = rowStrs.findIndex(val => isSameDate(val, dateObj));
                    if (idx !== -1) return idx;
                }
            }
            return -1;
        }

        function extractVal(col) {
            if (!col) return '';
            return col.f ? col.f : (col.v !== null ? col.v : '');
        }

        async function fetchData(mode = 'week') {
            const dateInput = document.getElementById('selectedDate').value;
            if (!dateInput) return alert('يرجى تحديد تاريخ صحيح.');
            
            let startDate, endDate;

            if (mode === 'day') {
                startDate = new Date(dateInput);
                endDate = new Date(dateInput);
            } else if (mode === 'week') {
                endDate = new Date(dateInput);
                startDate = new Date(endDate);
                startDate.setDate(endDate.getDate() - 6);
            }

            const dates = getDatesInRange(startDate, endDate);
            await executeFetchAndProcess(dates, false);
        }

        async function fetchReportData() {
            const fromInput = document.getElementById('customDateFrom').value;
            const toInput = document.getElementById('customDateTo').value;
            
            if (!fromInput || !toInput) return alert('يرجى تحديد فترة صحيحة (من - إلى).');
            
            const startDate = new Date(fromInput);
            const endDate = new Date(toInput);
            
            if (startDate > endDate) return alert('تاريخ "من" يجب أن يكون قبل أو يساوي تاريخ "إلى".');

            const dates = getDatesInRange(startDate, endDate);
            await executeFetchAndProcess(dates, true);
        }

        async function executeFetchAndProcess(dates, isReportMode) {
            const loading = document.getElementById('loading');
            const dashboard = document.getElementById('dashboardContent');
            const errorBox = document.getElementById('errorBox');
            const fetchBtn = document.getElementById('fetchBtn');

            loading.classList.remove('hidden');
            loading.classList.add('flex');
            dashboard.classList.add('hidden');
            errorBox.classList.add('hidden');
            fetchBtn.disabled = true;

            if (isReportMode) {
                reportAggregatedData = {};
                reportDatesList = dates.map(d => `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`);
            } else {
                globalData = [];
            }
            
            let missingDates = [];

            try {
                const table3 = await fetchSafe(SHEET_3_ID, `gid=${SHEET_3_GID}`);
                let delayDataMap = {}; 

                if (table3) {
                    let delayDateCols = {};
                    dates.forEach(d => {
                        let formattedDate = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
                        delayDateCols[formattedDate] = getMatchIndex(table3, d);
                    });
                    
                    table3.rows.forEach(r => {
                        if (!r || !r.c || !r.c[3]) return; 
                        let email = extractVal(r.c[3]).toLowerCase().trim();
                        if (!email || email === 'empty') return;
                        
                        delayDataMap[email] = {};
                        for (let fDate in delayDateCols) {
                            let colIdx = delayDateCols[fDate];
                            if (colIdx !== -1 && r.c[colIdx]) {
                                let rawVal = extractVal(r.c[colIdx]);
                                delayDataMap[email][fDate] = String(rawVal).replace(',', '.').trim();
                            } else {
                                delayDataMap[email][fDate] = '0';
                            }
                        }
                    });
                }

                for (let d of dates) {
                    const tabName = `${d.getDate()}/${d.getMonth() + 1}`;
                    const formattedDate = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
                    const safeTabName = encodeURIComponent(tabName);
                    
                    const [table1, table2] = await Promise.all([
                        fetchSafe(SHEET_1_ID, `sheet=${safeTabName}`),
                        fetchSafe(SHEET_2_ID, `sheet=${safeTabName}`)
                    ]);

                    if (table1) {
                        if (isReportMode) {
                            processDataForReport(table1.rows, table2 ? table2.rows : [], formattedDate, delayDataMap);
                        } else {
                            processDataForDate(table1.rows, table2 ? table2.rows : [], formattedDate, delayDataMap);
                        }
                    } else {
                        missingDates.push(tabName);
                    }
                }

                if (isReportMode) {
                    const dateSelect = document.getElementById('reportFilterDateSelect');
                    dateSelect.innerHTML = '<option value="all" class="bg-slate-800 text-white">كل الأيام</option>';
                    reportDatesList.forEach(date => {
                        let shortDate = date.split('-').slice(1).join('/');
                        dateSelect.innerHTML += `<option value="${date}" class="bg-slate-800 text-white">${shortDate}</option>`;
                    });
                    
                    renderReportTable();
                } else {
                    if (globalData.length === 0) throw new Error("لم يتم العثور على أي بيانات في الفترة المحددة.");
                    calculateStats();
                    
                    globalData.sort((a, b) => new Date(b.date) - new Date(a.date));
                    
                    renderTable();
                    document.getElementById('exportBtn').disabled = false;
                }

                if (missingDates.length > 0) {
                    document.getElementById('errorMsg').innerText = `لم يتم العثور على بيانات لهذه الأيام (قد تكون إجازات): ${missingDates.join(' ، ')}`;
                    errorBox.classList.remove('hidden');
                }

            } catch (err) {
                errorBox.classList.remove('hidden');
                document.getElementById('errorMsg').innerText = err.toString();
            } finally {
                loading.classList.add('hidden');
                loading.classList.remove('flex');
                dashboard.classList.remove('hidden');
                fetchBtn.disabled = false;
            }
        }

        function processDataForDate(rows1, rows2, dateStr, delayDataMap) {
            const map2 = {};
            rows2.forEach(r => {
                if (r && r.c && r.c[1]) {
                    const key = String(extractVal(r.c[1])).toLowerCase().trim();
                    if (key) map2[key] = r;
                }
            });

            rows1.forEach((r) => {
                if (!r || !r.c) return;
                const name = extractVal(r.c[4]);
                if (!name || String(name).toLowerCase().includes("name") || String(name).toLowerCase().includes("total")) return;

                const pc = extractVal(r.c[2]); 
                const id = extractVal(r.c[3]);
                const mail = extractVal(r.c[11]);
                const attendance = extractVal(r.c[5]);
                const workingOn = extractVal(r.c[6]);

                let matchedRow2 = null;
                const search1 = String(id).toLowerCase().trim();
                const search2 = String(mail).toLowerCase().trim();

                if (search1 && map2[search1]) matchedRow2 = map2[search1];
                else if (search2 && map2[search2]) matchedRow2 = map2[search2];

                let prodHours = '-';
                if (matchedRow2) prodHours = String(extractVal(matchedRow2.c[6])).replace(',', '.').trim(); 

                let delayVal = '0';
                if (delayDataMap[search1] && delayDataMap[search1][dateStr] && delayDataMap[search1][dateStr] !== '0') delayVal = delayDataMap[search1][dateStr];
                else if (delayDataMap[search2] && delayDataMap[search2][dateStr] && delayDataMap[search2][dateStr] !== '0') delayVal = delayDataMap[search2][dateStr];

                let pHours = parseFloat(prodHours) || 0;
                let dHours = parseFloat(delayVal) || 0;
                let totalHoursCalc = (pHours + dHours).toFixed(2);

                globalData.push({
                    date: dateStr, name, pc, attendance: String(attendance).toUpperCase(),
                    workingOn, delay: delayVal || '0', prodHours, totalHours: totalHoursCalc 
                });
            });
        }

        function processDataForReport(rows1, rows2, dateStr, delayDataMap) {
            const map2 = {};
            rows2.forEach(r => {
                if (r && r.c && r.c[1]) {
                    const key = String(extractVal(r.c[1])).toLowerCase().trim();
                    if (key) map2[key] = r;
                }
            });

            rows1.forEach((r) => {
                if (!r || !r.c) return;
                const name = extractVal(r.c[4]);
                if (!name || String(name).toLowerCase().includes("name") || String(name).toLowerCase().includes("total")) return;

                const pc = extractVal(r.c[2]); 
                const id = extractVal(r.c[3]);
                const mail = extractVal(r.c[11]);
                const attendance = String(extractVal(r.c[5])).toUpperCase(); 
                
                let matchedRow2 = null;
                const search1 = String(id).toLowerCase().trim();
                const search2 = String(mail).toLowerCase().trim();

                if (search1 && map2[search1]) matchedRow2 = map2[search1];
                else if (search2 && map2[search2]) matchedRow2 = map2[search2];

                let prodHours = 0;
                if (matchedRow2) prodHours = parseFloat(String(extractVal(matchedRow2.c[6])).replace(',', '.').trim()) || 0; 

                let delayVal = 0;
                if (delayDataMap[search1] && delayDataMap[search1][dateStr] && delayDataMap[search1][dateStr] !== '0') delayVal = parseFloat(delayDataMap[search1][dateStr]) || 0;
                else if (delayDataMap[search2] && delayDataMap[search2][dateStr] && delayDataMap[search2][dateStr] !== '0') delayVal = parseFloat(delayDataMap[search2][dateStr]) || 0;
                
                const uniqueKey = name.trim(); 
                
                if (!reportAggregatedData[uniqueKey]) {
                    reportAggregatedData[uniqueKey] = {
                        name: uniqueKey,
                        pc: pc || '-',
                        dailyProd: {},    
                        dailyDelay: {},   
                        dailyAttendance: {},
                        totalProd: 0,
                        totalDelay: 0,
                        grandTotal: 0
                    };
                }
                
                reportAggregatedData[uniqueKey].dailyProd[dateStr] = prodHours;
                reportAggregatedData[uniqueKey].dailyDelay[dateStr] = delayVal;
                
                reportAggregatedData[uniqueKey].totalProd += prodHours;
                reportAggregatedData[uniqueKey].totalDelay += delayVal;
                reportAggregatedData[uniqueKey].grandTotal += (prodHours + delayVal);
                
                if (attendance) {
                    reportAggregatedData[uniqueKey].dailyAttendance[dateStr] = attendance;
                }
            });
        }

        function renderReportTable() {
            const thead = document.getElementById('reportTableHead');
            const tbody = document.getElementById('reportTableBody');
            
            const requiredHours = (reportDatesList.length * 6.5).toFixed(2);
            
            let headHTML1 = `<tr>
                <th rowspan="2" class="p-4 border-b border-l border-white/10 sticky-col z-20">الاسم</th>
                <th rowspan="2" class="p-4 border-b border-l border-white/10 text-center">الـ PC</th>`;
            
            let headHTML2 = `<tr>`;
                
            reportDatesList.forEach(date => {
                let shortDate = date.split('-').slice(1).join('/');
                headHTML1 += `<th colspan="2" class="p-2 border-b border-l border-white/10 text-center text-indigo-300 bg-slate-800/80">${shortDate}</th>`;
                
                headHTML2 += `
                    <th class="p-2 border-b border-l border-white/10 text-center text-amber-300/80 text-xs">إنتاج</th>
                    <th class="p-2 border-b border-l border-white/10 text-center text-rose-300/80 text-xs">تعطل</th>`;
            });
            
            headHTML1 += `
                <th colspan="3" class="p-2 border-b border-l border-white/10 text-center text-emerald-300 bg-slate-800/80">الإجماليات (الجمع)</th>
                <th rowspan="2" class="p-4 border-b border-l border-white/10 text-center text-amber-300 bg-slate-800">المطلوب</th>
                <th rowspan="2" class="p-4 border-b border-white/10 text-center bg-slate-800">الفرق</th>
            </tr>`;
            
            headHTML2 += `
                <th class="p-2 border-b border-l border-white/10 text-center text-amber-300 text-xs bg-slate-800/50">إجمالي إنتاج</th>
                <th class="p-2 border-b border-l border-white/10 text-center text-rose-300 text-xs bg-slate-800/50">إجمالي تعطل</th>
                <th class="p-2 border-b border-l border-white/10 text-center text-emerald-300 font-bold text-xs bg-slate-800/50">الإجمالي الكلي</th>
            </tr>`;

            thead.innerHTML = headHTML1 + headHTML2;
            tbody.innerHTML = '';
            
            let users = Object.values(reportAggregatedData);
            const selectedFilterDate = document.getElementById('reportFilterDateSelect').value;
            
            if (currentReportFilter === 'alerts') {
                users = users.filter(user => user.grandTotal < requiredHours);
            } else if (currentReportFilter !== 'all') {
                users = users.filter(user => {
                    if (selectedFilterDate === 'all') {
                        return Object.values(user.dailyAttendance).includes(currentReportFilter);
                    } else {
                        return user.dailyAttendance[selectedFilterDate] === currentReportFilter;
                    }
                });
            }

            if (users.length === 0) {
                let totalCols = (reportDatesList.length * 2) + 7;
                tbody.innerHTML = `<tr><td colspan="${totalCols}" class="p-8 text-center text-slate-400">لا توجد بيانات تطابق بحثك أو الفلتر المختار.</td></tr>`;
                return;
            }
            
            users.sort((a, b) => a.name.localeCompare(b.name));
            
            users.forEach(user => {
                let diff = (user.grandTotal - requiredHours).toFixed(2);
                let isUnderTarget = user.grandTotal < requiredHours;
                
                let rowClass = isUnderTarget ? 'border-b border-red-500/30 bg-red-900/10 hover:bg-red-900/30 transition-colors report-row-item' : 'border-b border-white/5 hover:bg-white/5 transition-colors report-row-item';
                let diffColor = isUnderTarget ? 'text-red-400 font-bold' : 'text-emerald-400 font-bold';
                let totalColor = isUnderTarget ? 'text-red-300' : 'text-emerald-300';
                
                let tr = document.createElement('tr');
                tr.className = rowClass;
                
                let html = `
                    <td class="p-4 whitespace-nowrap font-semibold sticky-col border-l border-white/5 rep-search-target1">${user.name}</td>
                    <td class="p-4 text-center text-slate-400 font-mono border-l border-white/5 rep-search-target2">${user.pc}</td>
                `;
                
                reportDatesList.forEach(date => {
                    let pScore = user.dailyProd[date] ? user.dailyProd[date].toFixed(2) : '-';
                    let dScore = user.dailyDelay[date] ? user.dailyDelay[date].toFixed(2) : '-';
                    
                    let pColor = (pScore === '-' || pScore === '0.00') ? 'text-slate-600' : 'text-amber-200';
                    let dColor = (dScore === '-' || dScore === '0.00') ? 'text-slate-600' : 'text-rose-200';
                    
                    html += `<td class="p-3 text-center border-l border-white/5 ${pColor}">${pScore}</td>`;
                    html += `<td class="p-3 text-center border-l border-white/5 ${dColor}">${dScore}</td>`;
                });
                
                html += `
                    <td class="p-3 text-center border-l border-white/5 text-amber-300 font-bold bg-slate-800/20">${user.totalProd.toFixed(2)}</td>
                    <td class="p-3 text-center border-l border-white/5 text-rose-300 font-bold bg-slate-800/20">${user.totalDelay.toFixed(2)}</td>
                    <td class="p-4 text-center border-l border-white/5 ${totalColor} font-bold text-lg bg-slate-800/40">${user.grandTotal.toFixed(2)}</td>
                `;

                html += `
                    <td class="p-4 text-center border-l border-white/5 text-amber-300/70 font-mono">${requiredHours}</td>
                    <td class="p-4 text-center ${diffColor}" dir="ltr">${diff > 0 ? '+'+diff : diff}</td>
                `;
                
                tr.innerHTML = html;
                tbody.appendChild(tr);
            });
            
            filterReportSearch(); 
        }

        function filterReportSearch() {
            const input = document.getElementById('reportSearchInput').value.toLowerCase();
            const rows = document.querySelectorAll('.report-row-item');
            rows.forEach(row => {
                const text1 = row.querySelector('.rep-search-target1').innerText.toLowerCase();
                const text2 = row.querySelector('.rep-search-target2').innerText.toLowerCase();
                row.style.display = (text1.includes(input) || text2.includes(input)) ? '' : 'none';
            });
        }

        function renderTable() {
            const tbody = document.getElementById('tableBody');
            tbody.innerHTML = '';
            let dataToRender = globalData;

            if (currentTab === 'alerts') {
                dataToRender = globalData.filter(item => item.attendance === 'P' && parseFloat(item.totalHours) < 6.5);
            } else if (currentTab === 'main' && currentFilter !== 'all') {
                dataToRender = globalData.filter(item => item.attendance === currentFilter);
            }

            if (dataToRender.length === 0) {
                tbody.innerHTML = '<tr><td colspan="8" class="p-8 text-center text-slate-400">لا توجد بيانات تطابق بحثك.</td></tr>';
                return;
            }

            dataToRender.forEach(item => {
                let attBadge = '';
                if (item.attendance === 'P') attBadge = `<div class="relative w-14 h-[42px] mx-auto my-1"><div class="absolute top-0 right-0 bg-emerald-500/20 border border-emerald-500/40 text-emerald-400 px-2 py-0.5 rounded text-xs font-bold z-10 backdrop-blur-sm shadow-sm">حاضر</div><div class="absolute bottom-0 left-0 bg-emerald-500/10 border border-emerald-500/30 text-emerald-600 px-2 py-0.5 rounded text-xs font-bold z-0 backdrop-blur-sm">(P)</div></div>`;
                else if (item.attendance === 'T' || item.attendance === 'PT') attBadge = `<div class="relative w-14 h-[42px] mx-auto my-1"><div class="absolute top-0 right-0 bg-amber-500/20 border border-amber-500/40 text-amber-400 px-2 py-0.5 rounded text-xs font-bold z-10 backdrop-blur-sm shadow-sm">تدريب</div><div class="absolute bottom-0 left-0 bg-amber-500/10 border border-amber-500/30 text-amber-600 px-2 py-0.5 rounded text-[10px] font-bold z-0 backdrop-blur-sm">(${item.attendance})</div></div>`;
                else if (item.attendance === '0') attBadge = `<div class="relative w-14 h-[42px] mx-auto my-1"><div class="absolute top-0 right-0 bg-red-500/20 border border-red-500/40 text-red-400 px-2 py-0.5 rounded text-xs font-bold z-10 backdrop-blur-sm shadow-sm">غائب</div><div class="absolute bottom-0 left-0 bg-red-500/10 border border-red-500/30 text-red-600 px-2 py-0.5 rounded text-xs font-bold z-0 backdrop-blur-sm">(0)</div></div>`;
                else attBadge = `<div class="relative w-14 h-[42px] mx-auto my-1"><div class="absolute top-0 right-0 bg-slate-500/20 border border-slate-500/40 text-slate-300 px-2 py-0.5 rounded text-xs font-bold z-10 backdrop-blur-sm shadow-sm">أخرى</div><div class="absolute bottom-0 left-0 bg-slate-500/10 border border-slate-500/30 text-slate-500 px-2 py-0.5 rounded text-[10px] font-bold z-0 backdrop-blur-sm">(${item.attendance || '-'})</div></div>`;

                let isUnderPerforming = (item.attendance === 'P' && parseFloat(item.totalHours) < 6.5);
                let rowClass = isUnderPerforming ? 'border-b border-red-500/30 bg-red-900/20 hover:bg-red-900/40 row-item transition-colors' : 'border-b border-white/5 normal-row row-item transition-colors';
                
                const tr = document.createElement('tr');
                tr.className = rowClass;
                tr.innerHTML = `
                    <td class="p-4 text-center text-slate-300 font-mono text-sm whitespace-nowrap">${item.date}</td>
                    <td class="p-4 ${isUnderPerforming ? 'text-red-400 font-bold' : 'text-white font-semibold'} whitespace-nowrap search-target1">${item.name}</td>
                    <td class="p-4 text-center ${isUnderPerforming ? 'text-red-300' : 'text-blue-200'} search-target2 font-mono whitespace-nowrap">${item.pc || '-'}</td>
                    <td class="p-4 text-center">${attBadge}</td>
                    <td class="p-4 ${isUnderPerforming ? 'text-red-300' : 'text-indigo-300'} font-medium">${item.workingOn || '-'}</td>
                    <td class="p-4 text-center ${isUnderPerforming ? 'text-red-400 font-extrabold' : 'text-amber-300 font-bold'} text-lg">${item.prodHours}</td>
                    <td class="p-4 text-center ${isUnderPerforming ? 'text-red-400 font-extrabold' : 'text-rose-300 font-bold'}">${item.delay === '0' || !item.delay ? '-' : item.delay}</td>
                    <td class="p-4 text-center ${isUnderPerforming ? 'text-red-400 font-extrabold' : 'text-emerald-300 font-extrabold text-base'}">${item.totalHours}</td>
                `;
                tbody.appendChild(tr);
            });
            filterSearch();
        }

        function calculateStats() {
            let totalP = 0, totalT = 0, totalDelayValue = 0;
            globalData.forEach(item => {
                if (item.attendance === 'P') totalP++;
                else if (item.attendance.includes('T')) totalT++;
                totalDelayValue += (parseFloat(item.delay) || 0);
            });
            document.getElementById('statTotal').innerText = globalData.length;
            document.getElementById('statPresent').innerText = totalP;
            document.getElementById('statTraining').innerText = totalT;
            document.getElementById('statDelay').innerText = Number(totalDelayValue).toFixed(2);
        }

        function sortData(key) {
            sortAsc = (sortCol === key) ? !sortAsc : true;
            sortCol = key;
            globalData.sort((a, b) => {
                let valA = a[key] === '-' ? -1 : a[key];
                let valB = b[key] === '-' ? -1 : b[key];
                let numA = parseFloat(valA), numB = parseFloat(valB);
                if (!isNaN(numA) && !isNaN(numB)) return sortAsc ? numA - numB : numB - numA;
                valA = String(valA).toLowerCase(); valB = String(valB).toLowerCase();
                if (valA < valB) return sortAsc ? -1 : 1;
                if (valA > valB) return sortAsc ? 1 : -1;
                return 0;
            });
            renderTable();
        }

        function filterSearch() {
            const input = document.getElementById('searchInput').value.toLowerCase();
            const rows = document.querySelectorAll('.row-item');
            rows.forEach(row => {
                const text1 = row.querySelector('.search-target1').innerText.toLowerCase();
                const text2 = row.querySelector('.search-target2').innerText.toLowerCase();
                row.style.display = (text1.includes(input) || text2.includes(input)) ? '' : 'none';
            });
        }

        async function exportToGoogleSheets() {
            let rowsToExport = Array.from(document.querySelectorAll('#tableBody tr')).filter(tr => tr.style.display !== 'none' && !tr.querySelector('td[colspan]'));
            if (rowsToExport.length === 0) return alert('لا توجد بيانات ظاهرة لإرسالها.');
            const exportBtn = document.getElementById('exportBtn');
            const btnText = document.getElementById('exportBtnText');
            exportBtn.disabled = true;
            btnText.innerText = 'جاري الإرسال... ⏳';
            let dataToExport = [];
            rowsToExport.forEach(row => {
                let cols = row.querySelectorAll('td');
                dataToExport.push([ cols[0].innerText, currentTab === 'alerts' ? 'تنبيه (أقل من الحد)' : 'طبيعي', cols[1].innerText, cols[2].innerText, cols[3].innerText, cols[4].innerText, cols[5].innerText, cols[6].innerText, cols[7].innerText ]);
            });
            try {
                await fetch(WEB_APP_URL, { method: 'POST', mode: 'no-cors', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ data: dataToExport }) });
                alert('✅ تم إرسال البيانات بنجاح إلى الشيت المجمع!');
            } catch (error) {
                alert('❌ حدث خطأ أثناء إرسال البيانات.');
            } finally {
                exportBtn.disabled = false;
                btnText.innerText = 'إرسال للشيت';
            }
        }
    </script>
</body>

</html>
