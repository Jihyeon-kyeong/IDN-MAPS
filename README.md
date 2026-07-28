[idn-map.html](https://github.com/user-attachments/files/30439793/idn-map.html)
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- PWA 연동 메타태그 및 매니페스트 설정 -->
    <link rel="manifest" href="manifest.json">
    <meta name="theme-color" content="#312e81">
    <link rel="apple-touch-icon" href="https://placehold.co/192x192/312e81/ffffff?text=LM">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">

    <title>인도네시아 자와 공장 매칭 시스템</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin=""/>
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        body { font-family: 'Inter', sans-serif; }
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #f1f1f1; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
        .selected-marker-pulse { animation: pinPulse 1.5s infinite ease-in-out; }
        @keyframes pinPulse {
            0% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.25); opacity: 0.9; }
            100% { transform: scale(1); opacity: 1; }
        }
        .path-flow-animation { stroke-dasharray: 8, 8; animation: dashFlow 30s linear infinite; }
        @keyframes dashFlow { to { stroke-dashoffset: -1000; } }
        
        /* Custom modal styles */
        #custom-modal { display: none; }
        #custom-modal.show { display: flex; }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 h-screen flex flex-col overflow-hidden">

    <header class="bg-indigo-900 text-white shadow-md px-6 py-4 flex flex-wrap items-center justify-between z-20 relative">
        <div class="flex items-center space-x-3">
            <div class="bg-white text-indigo-900 p-2 rounded-lg font-bold shadow-inner">
                <i class="fa-solid fa-map-location-dot text-xl"></i>
            </div>
            <div>
                <h1 class="text-xl font-bold tracking-tight">Java LinkMap <span class="text-xs font-normal text-indigo-200 px-2 py-0.5 rounded-full bg-indigo-800 ml-2">v4.0 (드롭다운 수동 매칭)</span></h1>
                <p class="text-xs text-indigo-200">인도네시아 서부/중부 자와 공장 자동 매칭 & 수동 거리 분석기</p>
            </div>
        </div>
        
        <div class="flex items-center flex-wrap gap-2.5 mt-2 sm:mt-0">
            <span class="bg-indigo-800 text-indigo-100 text-xs font-semibold px-3 py-1.5 rounded-full flex items-center gap-1">
                <span class="w-2 h-2 rounded-full bg-blue-400 inline-block"></span> 서부 자와
            </span>
            <span class="bg-indigo-800 text-indigo-100 text-xs font-semibold px-3 py-1.5 rounded-full flex items-center gap-1">
                <span class="w-2 h-2 rounded-full bg-emerald-400 inline-block"></span> 중부 자와
            </span>
            <button onclick="downloadStandaloneApp()" class="bg-indigo-600 hover:bg-indigo-700 text-white border border-indigo-500 text-xs font-bold px-3 py-1.5 rounded-full flex items-center gap-1.5 transition-colors shadow-sm">
                <i class="fa-solid fa-download"></i> 앱 다운로드
            </button>
            <button id="admin-status-badge" onclick="handleAdminAuthToggle()" class="bg-rose-950 text-rose-300 border border-rose-800/60 text-xs font-bold px-3 py-1.5 rounded-full flex items-center gap-1.5 hover:bg-rose-900 transition-colors">
                <i class="fa-solid fa-lock text-[10px]"></i> 일반 사용자
            </button>
        </div>
    </header>

    <div class="flex-1 flex flex-col md:flex-row overflow-hidden relative">
        
        <!-- Sidebar -->
        <aside id="sidebar" class="w-full md:w-[420px] bg-white border-r border-slate-200 flex flex-col flex-shrink-0 z-10 transition-all duration-300">
            
            <!-- Tabs -->
            <div class="flex border-b border-slate-200 bg-slate-50 shrink-0">
                <button id="tab-matching-btn" onclick="switchTab('matching')" class="flex-1 py-3 px-4 font-semibold text-sm border-b-2 border-indigo-600 text-indigo-600 focus:outline-none flex items-center justify-center gap-2">
                    <i class="fa-solid fa-route"></i> 거리 및 매칭 분석
                </button>
                <button id="tab-list-btn" onclick="switchTab('list')" class="flex-1 py-3 px-4 font-semibold text-sm border-b-2 border-transparent text-slate-500 hover:text-slate-800 focus:outline-none flex items-center justify-center gap-2">
                    <i class="fa-solid fa-industry"></i> 공장 DB 설정
                </button>
            </div>

            <div id="tab-matching" class="flex-1 overflow-y-auto p-4 space-y-4">
                
                <!-- Mode Switcher -->
                <div class="bg-slate-100 p-1.5 rounded-xl flex border border-slate-200 shrink-0">
                    <button id="mode-auto-btn" onclick="setAnalysisMode('auto')" class="flex-1 py-2 text-xs font-bold rounded-lg transition-all bg-white text-indigo-900 shadow-sm">
                        <i class="fa-solid fa-wand-magic-sparkles mr-1"></i> 자동 최적 매칭
                    </button>
                    <button id="mode-manual-btn" onclick="setAnalysisMode('manual')" class="flex-1 py-2 text-xs font-bold rounded-lg transition-all text-slate-600 hover:text-slate-900">
                        <i class="fa-solid fa-hand-pointer mr-1"></i> 수동 선택 매칭
                    </button>
                </div>
                
                <!-- AUTO MODE PANEL -->
                <div id="panel-mode-auto" class="space-y-4">
                    <div class="bg-indigo-50/50 rounded-xl p-4 border border-indigo-100">
                        <label class="block text-xs font-bold text-indigo-800 uppercase tracking-wider mb-2">기준 봉제공장 선택</label>
                        <select id="main-factory-select" onchange="handleMainFactoryChange()" class="w-full bg-white border border-indigo-200 rounded-lg px-3 py-2.5 text-slate-800 shadow-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 font-medium text-sm">
                            <option value="">-- 봉제 공장을 선택하세요 --</option>
                        </select>
                        <p class="text-xs text-indigo-600 mt-2"><i class="fa-solid fa-info-circle mr-1"></i> 선택 시 가장 가까운 워싱/자수 파트너를 자동 매칭합니다.</p>
                    </div>

                    <div id="match-results-container" class="hidden space-y-4">
                        <div class="bg-blue-50 rounded-xl p-4 border border-blue-100 shadow-sm">
                            <span class="bg-blue-600 text-white text-[10px] font-bold px-2 py-0.5 rounded-full uppercase">기준 봉제공장</span>
                            <h4 class="font-bold text-slate-900 mt-1.5 text-base" id="selected-factory-name">-</h4>
                            <p class="text-[11px] text-slate-600 mt-1" id="selected-factory-address">-</p>
                        </div>

                        <!-- Embroidery Match -->
                        <div class="bg-white rounded-xl p-4 border border-purple-100 shadow-sm relative overflow-hidden">
                            <div class="absolute top-0 left-0 w-1.5 h-full bg-purple-500"></div>
                            <div class="flex justify-between items-start pl-2">
                                <div>
                                    <span class="bg-purple-100 text-purple-800 text-[10px] font-bold px-2 py-0.5 rounded-full uppercase">최적 자수 / 나염 파트너</span>
                                    <h4 class="font-bold text-slate-900 mt-1.5 text-sm" id="match-emb-name">-</h4>
                                </div>
                                <div class="text-right bg-purple-50 px-2 py-1 rounded">
                                    <span class="text-[9px] block text-purple-700 font-semibold">도로 환산거리</span>
                                    <span class="text-sm font-bold text-purple-950" id="match-emb-dist">0.0 km</span>
                                </div>
                            </div>
                            <div class="mt-2 pl-2 flex justify-between items-center bg-slate-50 p-2 rounded text-xs">
                                <span class="text-slate-500">예상 주행 시간:</span>
                                <span class="font-bold text-amber-600" id="match-emb-time">-</span>
                            </div>
                        </div>

                        <!-- Washing Match -->
                        <div class="bg-white rounded-xl p-4 border border-teal-100 shadow-sm relative overflow-hidden">
                            <div class="absolute top-0 left-0 w-1.5 h-full bg-teal-500"></div>
                            <div class="flex justify-between items-start pl-2">
                                <div>
                                    <span class="bg-teal-100 text-teal-800 text-[10px] font-bold px-2 py-0.5 rounded-full uppercase">최적 워싱 파트너</span>
                                    <h4 class="font-bold text-slate-900 mt-1.5 text-sm" id="match-wash-name">-</h4>
                                </div>
                                <div class="text-right bg-teal-50 px-2 py-1 rounded">
                                    <span class="text-[9px] block text-teal-700 font-semibold">도로 환산거리</span>
                                    <span class="text-sm font-bold text-teal-950" id="match-wash-dist">0.0 km</span>
                                </div>
                            </div>
                            <div class="mt-2 pl-2 flex justify-between items-center bg-slate-50 p-2 rounded text-xs">
                                <span class="text-slate-500">예상 주행 시간:</span>
                                <span class="font-bold text-amber-600" id="match-wash-time">-</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- MANUAL MODE PANEL (UPDATED) -->
                <div id="panel-mode-manual" class="hidden space-y-4">
                    <div class="bg-amber-50 rounded-xl p-4 border border-amber-200 text-slate-700 space-y-3 shadow-sm">
                        <h4 class="font-bold text-sm text-amber-900 flex items-center gap-1.5">
                            <i class="fa-solid fa-list-check"></i> 수동 공장 매칭
                        </h4>
                        <p class="text-xs text-slate-600 leading-relaxed mb-2">원하는 공장을 직접 선택하여 상호간의 물류 이동 거리를 계산합니다.</p>
                        
                        <div class="space-y-3 pt-2">
                            <!-- Dropdown A -->
                            <div>
                                <label class="block text-[10px] uppercase font-bold text-amber-800 mb-1">1. 출발지 공장 선택 (지점 A)</label>
                                <select id="manual-select-a" onchange="handleManualSelectChange()" class="w-full bg-white border border-amber-300 rounded-lg px-3 py-2 text-slate-800 shadow-sm focus:outline-none focus:ring-2 focus:ring-amber-500 font-medium text-xs">
                                    <option value="">-- 공장을 선택하세요 --</option>
                                </select>
                            </div>
                            
                            <!-- Dropdown B -->
                            <div>
                                <label class="block text-[10px] uppercase font-bold text-amber-800 mb-1">2. 목적지 공장 선택 (지점 B)</label>
                                <select id="manual-select-b" onchange="handleManualSelectChange()" class="w-full bg-white border border-amber-300 rounded-lg px-3 py-2 text-slate-800 shadow-sm focus:outline-none focus:ring-2 focus:ring-amber-500 font-medium text-xs">
                                    <option value="">-- 파트너 업체를 선택하세요 --</option>
                                </select>
                            </div>
                        </div>
                        
                        <div id="manual-clear-wrapper" class="hidden text-right pt-2 border-t border-amber-200/50 mt-3">
                            <button onclick="clearManualSelection()" class="text-xs text-rose-600 font-bold hover:underline">
                                <i class="fa-solid fa-rotate-left"></i> 선택 초기화
                            </button>
                        </div>
                    </div>

                    <!-- Manual Result -->
                    <div id="manual-result-card" class="hidden bg-white border-2 border-amber-500 rounded-xl p-4 shadow-md space-y-3 relative overflow-hidden">
                        <div class="absolute top-0 left-0 w-1.5 h-full bg-amber-500"></div>
                        <div class="flex justify-between items-center border-b pb-2 pl-2">
                            <span class="text-xs font-bold text-amber-900"><i class="fa-solid fa-calculator mr-1"></i> 지점 간 연계 계산 완료</span>
                            <span class="bg-amber-100 text-amber-800 text-[10px] font-bold px-2 py-0.5 rounded">수동 매칭</span>
                        </div>
                        <div class="flex justify-between items-center pl-2">
                            <div>
                                <span class="text-xs text-slate-400 block">실도로 환산 거리</span>
                                <span id="manual-res-dist" class="text-2xl font-black text-slate-900">0.0 km</span>
                            </div>
                            <div class="text-right">
                                <span class="text-xs text-slate-400 block">예상 주행 시간</span>
                                <span id="manual-res-time" class="text-xl font-extrabold text-amber-600">-</span>
                            </div>
                        </div>
                        <p class="text-[11px] text-slate-400 bg-slate-50 p-2 rounded leading-tight ml-2 mt-2">
                            <i class="fa-solid fa-circle-info mr-1"></i> 자와섬 국도 가중치(1.35x) 및 평균 속도(38km/h) 대입 수치.
                        </p>
                    </div>
                </div>

                <div id="matching-empty-state" class="py-12 px-4 text-center">
                    <div class="text-slate-300 mb-4"><i class="fa-solid fa-map-location text-6xl"></i></div>
                    <h3 class="text-slate-700 font-bold mb-1">분석을 시작하세요</h3>
                    <p class="text-xs text-slate-400 max-w-xs mx-auto">상단에서 원하는 모드를 선택 후 공장을 지정하시면 물류 이동 거리와 소요 시간을 연산합니다.</p>
                </div>

            </div>

            <div id="tab-list" class="flex-1 overflow-y-auto p-4 hidden space-y-4">
                <div class="bg-slate-50 border border-slate-200 rounded-xl p-3">
                    <div class="flex justify-between items-center">
                        <span class="text-xs font-bold text-slate-600 uppercase">공장 데이터 설정</span>
                        <div id="admin-locked-notice" class="text-[10px] text-slate-400 flex items-center gap-1">
                            <i class="fa-solid fa-lock text-rose-500"></i> 수정 권한 제한됨
                        </div>
                        <div id="admin-action-buttons" class="hidden gap-1 flex-wrap justify-end">
                            <button onclick="toggleForm()" class="bg-indigo-600 text-white text-[11px] font-semibold px-2 py-1 rounded hover:bg-indigo-700 transition"><i class="fa-solid fa-plus"></i> 추가</button>
                            <button onclick="toggleJsonEditor()" class="bg-slate-700 text-white text-[11px] font-semibold px-2 py-1 rounded hover:bg-slate-800 transition"><i class="fa-solid fa-code"></i> JSON 편집</button>
                        </div>
                    </div>

                    <form id="factory-form" class="hidden mt-3 bg-white p-3 border border-slate-200 rounded-lg space-y-3" onsubmit="handleFormSubmit(event)">
                        <input type="text" id="form-name" placeholder="공장명" class="w-full text-xs border rounded p-2" required>
                        <select id="form-category" class="w-full text-xs border rounded p-2" required>
                            <option value="sewing">봉제공장</option>
                            <option value="embroidery_print">자수/나염공장</option>
                            <option value="washing">워싱공장</option>
                        </select>
                        <select id="form-region" class="w-full text-xs border rounded p-2" required>
                            <option value="서부 자와">서부 자와</option>
                            <option value="중부 자와">중부 자와</option>
                        </select>
                        <input type="text" id="form-address" placeholder="주소" class="w-full text-xs border rounded p-2" required>
                        <div class="grid grid-cols-2 gap-2">
                            <input type="number" step="any" id="form-lat" placeholder="위도" class="w-full text-xs border rounded p-2" required>
                            <input type="number" step="any" id="form-lng" placeholder="경도" class="w-full text-xs border rounded p-2" required>
                        </div>
                        <div class="flex gap-2 justify-end">
                            <button type="button" onclick="toggleForm()" class="px-2 py-1 border rounded text-xs hover:bg-slate-50">취소</button>
                            <button type="submit" class="px-2 py-1 bg-indigo-600 text-white rounded text-xs hover:bg-indigo-700">등록</button>
                        </div>
                    </form>

                    <div id="json-editor-container" class="hidden mt-3 bg-slate-900 text-white p-3 rounded-lg space-y-2">
                        <textarea id="json-textarea" rows="10" class="w-full font-mono text-[10px] bg-slate-950 border border-slate-700 text-green-400 p-2 rounded focus:outline-none"></textarea>
                        <div class="flex justify-between items-center">
                            <button onclick="resetDefaultData()" class="text-[10px] text-rose-400 font-bold hover:underline">기본 데이터 복원</button>
                            <div class="flex gap-1">
                                <button onclick="toggleJsonEditor()" class="px-2 py-1 text-[10px] bg-slate-700 hover:bg-slate-600 rounded transition">닫기</button>
                                <button onclick="applyJsonData()" class="px-2 py-1 text-[10px] bg-emerald-600 hover:bg-emerald-500 rounded transition">적용</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="relative">
                    <input type="text" id="db-search" oninput="renderFactoryList()" placeholder="공장명, 주소 검색..." class="w-full border border-slate-300 rounded-lg pl-8 pr-3 py-2 text-xs focus:outline-none focus:ring-1 focus:ring-indigo-500">
                    <i class="fa-solid fa-magnifying-glass text-slate-400 text-xs absolute left-3 top-3"></i>
                </div>

                <div id="factory-list-items" class="space-y-2 max-h-[400px] overflow-y-auto pr-1"></div>
            </div>

            <!-- Footer -->
            <footer class="mt-auto bg-slate-50 border-t border-slate-200 p-3 text-center text-[10px] text-slate-400 shrink-0">
                <p>인도네시아 자와섬 물류 연계 분석 시스템 • 평균 속도 38km/h 기준</p>
            </footer>
        </aside>

        <!-- Map Content -->
        <main class="flex-1 h-full relative z-0">
            <div id="map" class="w-full h-full bg-slate-200"></div>
        </main>
        
        <!-- Custom Alert Modal -->
        <div id="custom-modal" class="fixed inset-0 bg-slate-900/50 z-50 items-center justify-center backdrop-blur-sm">
            <div class="bg-white rounded-xl shadow-xl p-6 max-w-sm w-full mx-4 transform transition-all">
                <h3 id="modal-title" class="text-lg font-bold text-slate-900 mb-2">알림</h3>
                <p id="modal-message" class="text-sm text-slate-600 mb-6">메시지 내용</p>
                <div class="text-right">
                    <button onclick="closeModal()" class="bg-indigo-600 text-white px-4 py-2 rounded-lg text-sm font-semibold hover:bg-indigo-700 transition">확인</button>
                </div>
            </div>
        </div>

    </div>

    <script>
        if ('serviceWorker' in navigator) {
            window.addEventListener('load', () => {
                navigator.serviceWorker.register('sw.js')
                    .then(reg => console.log('PWA ServiceWorker 등록 완료:', reg.scope))
                    .catch(err => console.log('PWA ServiceWorker 등록 실패:', err));
            });
        }

        const DEFAULT_FACTORIES = [
            { id: "sewing-01", name: "PT LE BAEK INDONESIA", category: "sewing", region: "서부 자와", address: "Sukabumi, Jawa Barat", lat: -6.8378, lng: 106.7725, features: "봉제" },
            { id: "sewing-02", name: "PT. KWANGLIM YH INDAH", category: "sewing", region: "서부 자와", address: "Subang, Jawa Barat", lat: -6.4950, lng: 107.7850, features: "봉제" },
            { id: "sewing-03", name: "PT, SUNWOO GARMENT INDO", category: "sewing", region: "중부 자와", address: "Sukoharjo, Central Java", lat: -7.6115, lng: 110.8190, features: "봉제" },
            { id: "sewing-04", name: "PT. YB APPAREL JAYA", category: "sewing", region: "중부 자와", address: "Temanggung, Jawa Tengah", lat: -7.3450, lng: 110.2780, features: "봉제" },
            { id: "sewing-05", name: "PT,ANUGERAH ABADI MAGELANG", category: "sewing", region: "중부 자와", address: "Magelang, Jawa Tengah", lat: -7.5310, lng: 110.1620, features: "봉제" },
            { id: "sewing-06", name: "PT,CITRA UNGGUL PERKASA", category: "sewing", region: "서부 자와", address: "Cikembar, Sukabumi", lat: -6.9580, lng: 106.8430, features: "봉제" },
            { id: "sewing-07", name: "PT,DASAN PAN PACIFIC INDO", category: "sewing", region: "서부 자와", address: "Parakansalak, Sukabumi", lat: -6.8485, lng: 106.7410, features: "봉제, 자수 겸업" },
            { id: "sewing-08", name: "PT,HAN TOP JAYA", category: "sewing", region: "중부 자와", address: "Klaten, Jawa Tengah", lat: -7.6710, lng: 110.6690, features: "봉제" },
            { id: "sewing-09", name: "PT,ING INTERNATIONAL", category: "sewing", region: "서부 자와", address: "Bandung, Jawa Barat", lat: -6.9850, lng: 107.7650, features: "봉제" },
            { id: "sewing-10", name: "PT,MUARA TUNGGAL", category: "sewing", region: "서부 자와", address: "Cibadak, Sukabumi", lat: -6.8920, lng: 106.7920, features: "봉제" },
            { id: "sewing-11", name: "PT,WINNERS", category: "sewing", region: "중부 자와", address: "Tegal, Jawa Tengah", lat: -7.0850, lng: 109.0550, features: "봉제라인 보유" },
            { id: "sewing-12", name: "PT,YEON HEUNG MEGA SARI", category: "sewing", region: "중부 자와", address: "Brebes, Jawa Tengah", lat: -6.9240, lng: 108.9280, features: "봉제" },
            { id: "emb-01", name: "PT. HANDSOMEKOVI INDONESIA", category: "embroidery_print", region: "서부 자와", address: "Purwadadi, Subang", lat: -6.4420, lng: 107.7210, features: "자수, 나염" },
            { id: "emb-02", name: "PT, Hwashin Global Indonesia", category: "embroidery_print", region: "중부 자와", address: "Sragen, Central Java", lat: -7.3880, lng: 110.9580, features: "나염 파트너" },
            { id: "emb-03", name: "PT. ILSUNG UTAMA", category: "embroidery_print", region: "중부 자와", address: "Kersana, Brebes", lat: -6.9210, lng: 108.9190, features: "자수, 나염" },
            { id: "emb-04", name: "PT. BASILLIEA INDONESIA", category: "embroidery_print", region: "중부 자와", address: "Semarang, Central Java", lat: -7.1850, lng: 110.4280, features: "자수" },
            { id: "emb-05", name: "PT. DAESANG", category: "embroidery_print", region: "서부 자와", address: "Bogor, West Java", lat: -6.3720, lng: 106.9850, features: "자수" },
            { id: "wash-01", name: "PT. JAVA COLOR TECH", category: "washing", region: "중부 자와", address: "Tugu, Semarang", lat: -6.9690, lng: 110.3120, features: "워싱" },
            { id: "wash-02", name: "PT, RAPI SARANA TEXPRO", category: "washing", region: "서부 자와", address: "Jakarta Barat", lat: -6.1620, lng: 106.7880, features: "워싱" },
            { id: "wash-03", name: "PT,DK INTERNATIONAL", category: "washing", region: "서부 자와", address: "Karawang, West Java", lat: -6.3535, lng: 107.3620, features: "워싱" }
        ];

        let factories = [];
        let map;
        let markers = {};
        let activePolylines = [];
        let activeTab = 'matching';
        let analysisMode = 'auto'; // 'auto' or 'manual'
        
        let manualNodeA = null;
        let manualNodeB = null;
        
        let isAdmin = false;

        const markerColors = { sewing: "#2563eb", embroidery_print: "#8b5cf6", washing: "#0d9488" };

        window.onload = function() {
            isAdmin = sessionStorage.getItem('java_linkmap_is_admin') === 'true';
            const savedDb = localStorage.getItem('java_linkmap_custom_db');
            factories = savedDb ? JSON.parse(savedDb) : [...DEFAULT_FACTORIES];

            initMap();
            loadFactoriesData();
            
            // Populate Dropdowns
            populateMainFactoriesDropdown();
            populateManualDropdowns();
            
            updateAdminUI();
            renderFactoryList();
        };

        function initMap() {
            map = L.map('map', { center: [-6.9, 108.8], zoom: 8, attributionControl: false, zoomControl: false });
            L.control.zoom({ position: 'bottomright' }).addTo(map);
            L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png', {
                maxZoom: 19
            }).addTo(map);
        }

        function createCustomMarkerIcon(category, isSelected = false) {
            const color = markerColors[category] || "#475569";
            const pulseClass = isSelected ? "selected-marker-pulse ring-4 ring-offset-2 ring-indigo-500 scale-110" : "";
            let iconMarkup = category === 'sewing' ? '<i class="fa-solid fa-shirt text-[11px] text-white"></i>' : (category === 'embroidery_print' ? '<i class="fa-solid fa-scissors text-[10px] text-white"></i>' : '<i class="fa-solid fa-droplet text-[11px] text-white"></i>');
            return L.divIcon({
                className: 'custom-div-icon',
                html: `<div class="flex items-center justify-center w-8 h-8 rounded-full shadow-lg border-2 border-white transition-all ${pulseClass}" style="background-color: ${color};">${iconMarkup}</div>`,
                iconSize: [32, 32], iconAnchor: [16, 16]
            });
        }

        function loadFactoriesData() {
            for (let id in markers) map.removeLayer(markers[id]);
            markers = {};

            factories.forEach(factory => {
                const marker = L.marker([factory.lat, factory.lng], { icon: createCustomMarkerIcon(factory.category) });
                
                marker.on('click', () => {
                    if (analysisMode === 'manual') {
                        handleManualMapClick(factory);
                    } else {
                        // Auto mode popup
                        const popupContent = `
                            <div class="p-2 min-w-[200px]">
                                <h4 class="font-bold text-sm text-slate-900">${factory.name}</h4>
                                <p class="text-xs text-slate-500 mt-1">${factory.address}</p>
                                <div class="mt-2 text-[10px] font-semibold text-slate-400">종류: ${factory.category === 'sewing' ? '봉제' : (factory.category === 'washing' ? '워싱' : '자수/나염')}</div>
                                ${factory.category === 'sewing' ? `<button onclick="selectMainFactoryDirectly('${factory.id}')" class="mt-2 w-full bg-indigo-600 text-white text-[10px] py-1.5 px-2 rounded font-bold hover:bg-indigo-700 transition">이 공장 기준 최적 매칭</button>` : ''}
                            </div>
                        `;
                        marker.bindPopup(popupContent).openPopup();
                    }
                });

                marker.addTo(map);
                markers[factory.id] = marker;
            });
        }

        function switchTab(tab) {
            activeTab = tab;
            document.getElementById('tab-matching').classList.toggle('hidden', tab !== 'matching');
            document.getElementById('tab-list').classList.toggle('hidden', tab !== 'list');
            
            const btnMatching = document.getElementById('tab-matching-btn');
            const btnList = document.getElementById('tab-list-btn');
            
            if(tab === 'matching') {
                btnMatching.className = "flex-1 py-3 px-4 font-semibold text-sm border-b-2 border-indigo-600 text-indigo-600 focus:outline-none flex items-center justify-center gap-2";
                btnList.className = "flex-1 py-3 px-4 font-semibold text-sm border-b-2 border-transparent text-slate-500 hover:text-slate-800 focus:outline-none flex items-center justify-center gap-2";
            } else {
                btnList.className = "flex-1 py-3 px-4 font-semibold text-sm border-b-2 border-indigo-600 text-indigo-600 focus:outline-none flex items-center justify-center gap-2";
                btnMatching.className = "flex-1 py-3 px-4 font-semibold text-sm border-b-2 border-transparent text-slate-500 hover:text-slate-800 focus:outline-none flex items-center justify-center gap-2";
            }
        }

        function setAnalysisMode(mode) {
            analysisMode = mode;
            const autoBtn = document.getElementById('mode-auto-btn');
            const manualBtn = document.getElementById('mode-manual-btn');
            const autoPanel = document.getElementById('panel-mode-auto');
            const manualPanel = document.getElementById('panel-mode-manual');

            // Reset States
            clearRouteLines();
            resetMarkersToDefault();
            document.getElementById('main-factory-select').value = "";
            document.getElementById('match-results-container').classList.add('hidden');
            document.getElementById('matching-empty-state').classList.remove('hidden');

            if (mode === 'auto') {
                autoBtn.className = "flex-1 py-2 text-xs font-bold rounded-lg transition-all bg-white text-indigo-900 shadow-sm";
                manualBtn.className = "flex-1 py-2 text-xs font-bold rounded-lg transition-all text-slate-500 hover:text-slate-900 bg-transparent";
                autoPanel.classList.remove('hidden');
                manualPanel.classList.add('hidden');
            } else {
                manualBtn.className = "flex-1 py-2 text-xs font-bold rounded-lg transition-all bg-white text-amber-900 shadow-sm border border-amber-200";
                autoBtn.className = "flex-1 py-2 text-xs font-bold rounded-lg transition-all text-slate-500 hover:text-slate-900 bg-transparent border border-transparent";
                manualPanel.classList.remove('hidden');
                autoPanel.classList.add('hidden');
                clearManualSelection();
            }
        }

        function populateMainFactoriesDropdown() {
            const select = document.getElementById('main-factory-select');
            select.innerHTML = '<option value="">-- 봉제 공장을 선택하세요 --</option>';
            factories.filter(f => f.category === 'sewing').forEach(f => {
                select.innerHTML += `<option value="${f.id}">${f.name} (${f.region})</option>`;
            });
        }

        function populateManualDropdowns() {
            const selectA = document.getElementById('manual-select-a');
            const selectB = document.getElementById('manual-select-b');
            
            selectA.innerHTML = '<option value="">-- 출발 공장을 선택하세요 --</option>';
            selectB.innerHTML = '<option value="">-- 도착 업체를 선택하세요 --</option>';
            
            // 모든 공장을 A, B에 넣되, 구분하기 쉽게 카테고리 기호 추가
            factories.forEach(f => {
                let catLabel = f.category === 'sewing' ? '👕 봉제' : (f.category === 'washing' ? '💧 워싱' : '✂️ 자수/나염');
                let optionHTML = `<option value="${f.id}">[${catLabel}] ${f.name}</option>`;
                selectA.innerHTML += optionHTML;
                selectB.innerHTML += optionHTML;
            });
        }

        function handleMainFactoryChange() {
            const select = document.getElementById('main-factory-select');
            if (!select.value) {
                clearRouteLines();
                resetMarkersToDefault();
                document.getElementById('match-results-container').classList.add('hidden');
                document.getElementById('matching-empty-state').classList.remove('hidden');
                map.setView([-6.9, 108.8], 8);
                return;
            }
            findBestMatchesAndRender(select.value);
        }

        function selectMainFactoryDirectly(id) {
            if (analysisMode === 'manual') setAnalysisMode('auto');
            document.getElementById('main-factory-select').value = id;
            findBestMatchesAndRender(id);
        }

        function findBestMatchesAndRender(mainFactoryId) {
            const mainFactory = factories.find(f => f.id === mainFactoryId);
            if (!mainFactory) return;

            resetMarkersToDefault();
            markers[mainFactory.id].setIcon(createCustomMarkerIcon(mainFactory.category, true));

            let bestEmb = null, minEmbDist = Infinity;
            let bestWash = null, minWashDist = Infinity;

            factories.forEach(f => {
                const dist = calculateDistance(mainFactory.lat, mainFactory.lng, f.lat, f.lng);
                if (f.category === 'embroidery_print' && dist < minEmbDist) { minEmbDist = dist; bestEmb = f; }
                if (f.category === 'washing' && dist < minWashDist) { minWashDist = dist; bestWash = f; }
            });

            clearRouteLines();
            document.getElementById('matching-empty-state').classList.add('hidden');
            document.getElementById('match-results-container').classList.remove('hidden');

            document.getElementById('selected-factory-name').textContent = mainFactory.name;
            document.getElementById('selected-factory-address').textContent = mainFactory.address;

            let boundsArr = [[mainFactory.lat, mainFactory.lng]];

            // Update Embroidery UI & Map
            if (bestEmb) {
                const roadDist = (minEmbDist * 1.35).toFixed(1);
                document.getElementById('match-emb-name').textContent = bestEmb.name;
                document.getElementById('match-emb-dist').textContent = `${roadDist} km`;
                document.getElementById('match-emb-time').textContent = calculateDrivingTime(roadDist);
                markers[bestEmb.id].setIcon(createCustomMarkerIcon(bestEmb.category, true));
                drawRouteOnMap(mainFactory, bestEmb, "#a855f7"); // Purple
                boundsArr.push([bestEmb.lat, bestEmb.lng]);
            } else {
                document.getElementById('match-emb-name').textContent = "조건에 맞는 업체 없음";
                document.getElementById('match-emb-dist').textContent = "-";
                document.getElementById('match-emb-time').textContent = "-";
            }

            // Update Washing UI & Map
            if (bestWash) {
                const roadDist = (minWashDist * 1.35).toFixed(1);
                document.getElementById('match-wash-name').textContent = bestWash.name;
                document.getElementById('match-wash-dist').textContent = `${roadDist} km`;
                document.getElementById('match-wash-time').textContent = calculateDrivingTime(roadDist);
                markers[bestWash.id].setIcon(createCustomMarkerIcon(bestWash.category, true));
                drawRouteOnMap(mainFactory, bestWash, "#14b8a6"); // Teal
                boundsArr.push([bestWash.lat, bestWash.lng]);
            } else {
                document.getElementById('match-wash-name').textContent = "조건에 맞는 업체 없음";
                document.getElementById('match-wash-dist').textContent = "-";
                document.getElementById('match-wash-time').textContent = "-";
            }

            if(boundsArr.length > 1) {
                map.fitBounds(boundsArr, { padding: [50, 50] });
            } else {
                map.setView([mainFactory.lat, mainFactory.lng], 12);
            }
        }

        function handleManualSelectChange() {
            const valA = document.getElementById('manual-select-a').value;
            const valB = document.getElementById('manual-select-b').value;
            
            resetMarkersToDefault();
            clearRouteLines();
            document.getElementById('matching-empty-state').classList.add('hidden');
            
            manualNodeA = valA ? factories.find(f => f.id === valA) : null;
            manualNodeB = valB ? factories.find(f => f.id === valB) : null;
            
            if (manualNodeA) markers[manualNodeA.id].setIcon(createCustomMarkerIcon(manualNodeA.category, true));
            if (manualNodeB) markers[manualNodeB.id].setIcon(createCustomMarkerIcon(manualNodeB.category, true));

            if (manualNodeA || manualNodeB) {
                document.getElementById('manual-clear-wrapper').classList.remove('hidden');
            }

            if (manualNodeA && manualNodeB) {
                if(manualNodeA.id === manualNodeB.id) {
                    showModal("오류", "출발지와 목적지가 같습니다. 다른 공장을 선택해 주세요.");
                    document.getElementById('manual-result-card').classList.add('hidden');
                    return;
                }
                calculateAndRenderManualDistance();
            } else {
                document.getElementById('manual-result-card').classList.add('hidden');
                
                // If only one is selected, center map on it
                if(manualNodeA) map.setView([manualNodeA.lat, manualNodeA.lng], 12);
                if(manualNodeB) map.setView([manualNodeB.lat, manualNodeB.lng], 12);
                
                if(!manualNodeA && !manualNodeB) {
                    document.getElementById('matching-empty-state').classList.remove('hidden');
                    document.getElementById('manual-clear-wrapper').classList.add('hidden');
                    map.setView([-6.9, 108.8], 8);
                }
            }
        }

        // Allow map clicks to sync with manual dropdowns
        function handleManualMapClick(factory) {
            const selectA = document.getElementById('manual-select-a');
            const selectB = document.getElementById('manual-select-b');

            if (!manualNodeA || (manualNodeA && manualNodeB)) {
                // If nothing selected OR both selected, start fresh on A
                selectA.value = factory.id;
                selectB.value = "";
                handleManualSelectChange();
            } else if (manualNodeA && !manualNodeB) {
                // If A is selected, set B
                if(manualNodeA.id !== factory.id) {
                    selectB.value = factory.id;
                    handleManualSelectChange();
                }
            }
        }

        function calculateAndRenderManualDistance() {
            const straightLineKm = calculateDistance(manualNodeA.lat, manualNodeA.lng, manualNodeB.lat, manualNodeB.lng);
            const roadDist = (straightLineKm * 1.35).toFixed(1);
            const driveTime = calculateDrivingTime(roadDist);

            document.getElementById('manual-res-dist').textContent = `${roadDist} km`;
            document.getElementById('manual-res-time').textContent = driveTime;
            document.getElementById('manual-result-card').classList.remove('hidden');

            drawRouteOnMap(manualNodeA, manualNodeB, "#f59e0b"); // Amber line
            map.fitBounds([[manualNodeA.lat, manualNodeA.lng], [manualNodeB.lat, manualNodeB.lng]], { padding: [60, 60] });
        }

        function clearManualSelection() {
            document.getElementById('manual-select-a').value = "";
            document.getElementById('manual-select-b').value = "";
            handleManualSelectChange();
        }

        function calculateDistance(lat1, lon1, lat2, lon2) {
            const R = 6371; // km
            const dLat = (lat2 - lat1) * Math.PI / 180;
            const dLon = (lon2 - lon1) * Math.PI / 180;
            const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
                      Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) * 
                      Math.sin(dLon/2) * Math.sin(dLon/2);
            const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
            return R * c;
        }

        function calculateDrivingTime(distanceKm) {
            const avgSpeed = 38; // km/h (Java standard)
            const totalHours = parseFloat(distanceKm) / avgSpeed;
            const hours = Math.floor(totalHours);
            const minutes = Math.round((totalHours - hours) * 60);
            
            if (hours === 0) return `${minutes}분`;
            return `${hours}시간 ${minutes}분`;
        }

        function drawRouteOnMap(nodeA, nodeB, color) {
            const latlngs = [ [nodeA.lat, nodeA.lng], [nodeB.lat, nodeB.lng] ];
            const polyline = L.polyline(latlngs, { 
                color: color, 
                weight: 4, 
                opacity: 0.8,
                className: 'path-flow-animation'
            }).addTo(map);
            activePolylines.push(polyline);
        }

        function clearRouteLines() {
            activePolylines.forEach(line => map.removeLayer(line));
            activePolylines = [];
        }

        function resetMarkersToDefault() {
            for(let id in markers) {
                const factory = factories.find(f => f.id === id);
                if(factory) {
                    markers[id].setIcon(createCustomMarkerIcon(factory.category, false));
                }
            }
        }

        function showModal(title, message) {
            document.getElementById('modal-title').textContent = title;
            document.getElementById('modal-message').textContent = message;
            document.getElementById('custom-modal').classList.add('show');
        }

        function closeModal() {
            document.getElementById('custom-modal').classList.remove('show');
        }

        function handleAdminAuthToggle() {
            isAdmin = !isAdmin;
            sessionStorage.setItem('java_linkmap_is_admin', isAdmin);
            updateAdminUI();
            
            const msg = isAdmin ? "관리자 모드로 전환되었습니다. 데이터 편집이 가능합니다." : "일반 사용자 모드로 전환되었습니다.";
            showModal("권한 변경", msg);
        }

        function updateAdminUI() {
            const badge = document.getElementById('admin-status-badge');
            const notice = document.getElementById('admin-locked-notice');
            const actions = document.getElementById('admin-action-buttons');
            
            if(isAdmin) {
                badge.innerHTML = '<i class="fa-solid fa-unlock-keyhole text-[10px]"></i> DB 관리자 모드';
                badge.className = "bg-emerald-900 text-emerald-300 border border-emerald-700/60 text-xs font-bold px-3 py-1.5 rounded-full flex items-center gap-1.5 hover:bg-emerald-800 transition-colors cursor-pointer";
                notice.classList.add('hidden');
                actions.classList.remove('hidden');
                actions.classList.add('flex');
            } else {
                badge.innerHTML = '<i class="fa-solid fa-lock text-[10px]"></i> 일반 사용자 모드';
                badge.className = "bg-rose-950 text-rose-300 border border-rose-800/60 text-xs font-bold px-3 py-1.5 rounded-full flex items-center gap-1.5 hover:bg-rose-900 transition-colors cursor-pointer";
                notice.classList.remove('hidden');
                actions.classList.add('hidden');
                actions.classList.remove('flex');
                
                // Hide forms if open
                document.getElementById('factory-form').classList.add('hidden');
                document.getElementById('json-editor-container').classList.add('hidden');
            }
            renderFactoryList();
        }

        function toggleForm() {
            if(!isAdmin) return;
            const form = document.getElementById('factory-form');
            form.classList.toggle('hidden');
            if(!form.classList.contains('hidden')) {
                document.getElementById('json-editor-container').classList.add('hidden');
            }
        }

        function toggleJsonEditor() {
            if(!isAdmin) return;
            const editor = document.getElementById('json-editor-container');
            editor.classList.toggle('hidden');
            if(!editor.classList.contains('hidden')) {
                document.getElementById('factory-form').classList.add('hidden');
                document.getElementById('json-textarea').value = JSON.stringify(factories, null, 2);
            }
        }

        function renderFactoryList() {
            const searchVal = document.getElementById('db-search').value.toLowerCase();
            const container = document.getElementById('factory-list-items');
            container.innerHTML = '';

            const filtered = factories.filter(f => 
                f.name.toLowerCase().includes(searchVal) || 
                f.address.toLowerCase().includes(searchVal)
            );

            if(filtered.length === 0) {
                container.innerHTML = '<div class="text-center py-4 text-xs text-slate-400">검색 결과가 없습니다.</div>';
                return;
            }

            filtered.forEach(f => {
                let badgeColor = f.category === 'sewing' ? 'bg-blue-100 text-blue-700' : (f.category === 'washing' ? 'bg-teal-100 text-teal-700' : 'bg-purple-100 text-purple-700');
                let catName = f.category === 'sewing' ? '봉제' : (f.category === 'washing' ? '워싱' : '자수/나염');
                
                let deleteBtn = isAdmin ? `<button onclick="deleteFactory('${f.id}')" class="text-rose-500 hover:text-rose-700 p-1"><i class="fa-solid fa-trash text-xs"></i></button>` : '';

                container.innerHTML += `
                    <div class="bg-white border border-slate-200 p-3 rounded-lg hover:shadow-md transition-shadow flex justify-between items-center group cursor-pointer" onclick="panToFactory('${f.id}')">
                        <div>
                            <div class="flex items-center gap-2 mb-1">
                                <span class="${badgeColor} text-[9px] font-bold px-1.5 py-0.5 rounded uppercase tracking-wide">${catName}</span>
                                <span class="text-[10px] text-slate-500">${f.region}</span>
                            </div>
                            <h5 class="font-bold text-sm text-slate-900 leading-tight">${f.name}</h5>
                            <p class="text-[10px] text-slate-400 mt-0.5 truncate max-w-[200px]">${f.address}</p>
                        </div>
                        <div class="flex items-center">
                            ${deleteBtn}
                            <button class="text-slate-300 group-hover:text-indigo-600 transition ml-2"><i class="fa-solid fa-location-crosshairs"></i></button>
                        </div>
                    </div>
                `;
            });
        }

        function panToFactory(id) {
            const f = factories.find(x => x.id === id);
            if(f) {
                map.setView([f.lat, f.lng], 14);
                markers[id].openPopup();
                
                // If in manual mode, let clicking the list set the map nodes
                if(analysisMode === 'manual' && window.innerWidth >= 768) {
                    handleManualMapClick(f);
                }
            }
        }

        function handleFormSubmit(e) {
            e.preventDefault();
            if(!isAdmin) return;

            const newFac = {
                id: document.getElementById('form-category').value + '-' + Date.now().toString().slice(-4),
                name: document.getElementById('form-name').value,
                category: document.getElementById('form-category').value,
                region: document.getElementById('form-region').value,
                address: document.getElementById('form-address').value,
                lat: parseFloat(document.getElementById('form-lat').value),
                lng: parseFloat(document.getElementById('form-lng').value),
                features: "수동 등록"
            };

            factories.push(newFac);
            saveData();
            e.target.reset();
            toggleForm();
            showModal("성공", "새로운 공장이 등록되었습니다.");
        }

        function deleteFactory(id) {
            if(!isAdmin) return;
            factories = factories.filter(f => f.id !== id);
            saveData();
        }

        function applyJsonData() {
            if(!isAdmin) return;
            try {
                const parsed = JSON.parse(document.getElementById('json-textarea').value);
                if(Array.isArray(parsed)) {
                    factories = parsed;
                    saveData();
                    toggleJsonEditor();
                    showModal("성공", "JSON 데이터가 성공적으로 반영되었습니다.");
                } else {
                    showModal("오류", "데이터 형식이 올바른 배열이 아닙니다.");
                }
            } catch (e) {
                showModal("JSON 오류", "형식 오류: " + e.message);
            }
        }

        function resetDefaultData() {
            if(!isAdmin) return;
            factories = [...DEFAULT_FACTORIES];
            document.getElementById('json-textarea').value = JSON.stringify(factories, null, 2);
            saveData();
            showModal("초기화 완료", "기본 공장 데이터로 복원되었습니다.");
        }

        function saveData() {
            localStorage.setItem('java_linkmap_custom_db', JSON.stringify(factories));
            loadFactoriesData();
            populateMainFactoriesDropdown();
            populateManualDropdowns();
            renderFactoryList();
            
            // Re-run matching if auto mode is active and factory selected
            if(analysisMode === 'auto') handleMainFactoryChange();
            if(analysisMode === 'manual') handleManualSelectChange();
        }

        function downloadStandaloneApp() {
            const htmlContent = document.documentElement.outerHTML;
            const blob = new Blob([htmlContent], {type: 'text/html'});
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'Java_LinkMap_v4.0.html';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

    </script>
</body>
</html>
