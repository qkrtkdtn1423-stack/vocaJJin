<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JLPT N1 365일 단어장</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Noto Sans KR & Noto Sans JP -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700;900&family=Noto+Sans+KR:wght@300;400;500;700;900&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        kr: ['"Noto Sans KR"', 'sans-serif'],
                        jp: ['"Noto Sans JP"', '"Noto Sans KR"', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #F8FAFC;
            color: #0F172A;
            font-family: 'Noto Sans KR', sans-serif;
        }
        .font-jp {
            font-family: 'Noto Sans JP', 'Noto Sans KR', sans-serif;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: #CBD5E1; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #94A3B8; }

        /* Etymology Animation Keyframes */
        @keyframes etySlideIn {
            0% { opacity: 0; transform: translateY(10px) scale(0.96); }
            100% { opacity: 1; transform: translateY(0) scale(1); }
        }
        .ety-step-enter {
            animation: etySlideIn 0.4s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        /* Drag & Drop Visual Cues */
        .dragging-card {
            opacity: 0.45;
            transform: scale(0.98);
        }
        .drag-over-tab {
            background-color: #EEF2FF !important;
            border-color: #4F46E5 !important;
            color: #4338CA !important;
            transform: scale(1.05);
            box-shadow: 0 0 0 3px rgba(79, 70, 229, 0.25);
        }
        .drag-over-column {
            background-color: #EEF2FF !important;
            border-color: #6366F1 !important;
        }
        .drag-over-card {
            border-top: 3px solid #4F46E5 !important;
        }

        @keyframes toastSlideUp {
            0% { opacity: 0; transform: translate(-50%, 16px); }
            100% { opacity: 1; transform: translate(-50%, 0); }
        }
        .toast-anim {
            animation: toastSlideUp 0.28s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-indigo-100 selection:text-indigo-900">

    <!-- ==================== TOP HEADER ==================== -->
    <header class="sticky top-0 z-30 bg-white/90 backdrop-blur-md border-b border-slate-200/80 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-3">
                <!-- Brand & Sync Status -->
                <div class="flex items-center justify-between gap-3">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-jp font-black text-lg shadow-sm shrink-0">
                            N1
                        </div>
                        <div>
                            <div class="flex items-center gap-2 flex-wrap">
                                <h1 class="text-base sm:text-lg font-extrabold tracking-tight text-slate-900">JLPT N1 365일 단어장</h1>
                                <span id="sync-status-badge" class="inline-flex items-center gap-1 text-[11px] font-bold px-2 py-0.5 rounded-full bg-slate-100 text-slate-600 border border-slate-200">
                                    💾 로컬 저장 모드
                                </span>
                            </div>
                            <p class="text-xs text-slate-500" id="header-substats">2개 Day · 총 20단어 등록 / 3,650단어 목표</p>
                        </div>
                    </div>

                    <!-- Mobile Settings Button -->
                    <button onclick="openSettingsModal()" class="md:hidden p-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">
                        ☁️ 설정
                    </button>
                </div>

                <!-- Action Buttons -->
                <div class="flex items-center gap-2 flex-wrap">
                    <button onclick="openJsonModal()" class="flex-1 sm:flex-none px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-bold shadow-sm transition flex items-center justify-center gap-1.5 active:scale-[0.98]">
                        <span>➕</span> JSON으로 단어 추가
                    </button>
                    <button id="btn-toggle-board" onclick="toggleViewMode()" class="flex-1 sm:flex-none px-3.5 py-2 rounded-xl bg-white hover:bg-slate-50 text-slate-700 border border-slate-200 text-xs sm:text-sm font-bold shadow-sm transition flex items-center justify-center gap-1.5 active:scale-[0.98]">
                        <span>🔀</span> 단어 이동 보드
                    </button>
                    <button onclick="openSettingsModal()" class="hidden md:flex px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-bold transition items-center gap-1.5">
                        <span>☁️</span> Firebase / AI 설정
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- ==================== DASHBOARD & DAY TABS ==================== -->
    <div class="max-w-7xl w-full mx-auto px-4 sm:px-6 pt-4 space-y-3">
        <!-- 365-Day Goal Progress & Filters -->
        <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm p-4">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                <!-- Progress Bar -->
                <div class="flex-1">
                    <div class="flex items-center justify-between text-xs mb-1.5">
                        <span class="font-bold text-slate-600">1년 3,650단어 암기 목표 달성률</span>
                        <div class="flex items-center gap-2">
                            <span id="progress-count-text" class="font-bold text-slate-800">0 / 3,650</span>
                            <span id="progress-pct-text" class="font-extrabold text-indigo-600">0.0%</span>
                        </div>
                    </div>
                    <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
                        <div id="progress-bar-fill" class="h-full bg-gradient-to-r from-indigo-500 to-violet-500 rounded-full transition-all duration-500" style="width: 0%"></div>
                    </div>
                </div>

                <!-- Filters & Furigana Toggle -->
                <div class="flex flex-wrap items-center gap-2 shrink-0">
                    <div class="inline-flex bg-slate-100 p-1 rounded-xl">
                        <button onclick="setMemorizedFilter('all')" id="filter-all" class="px-3 py-1 rounded-lg text-xs font-bold transition bg-white text-slate-900 shadow-sm">전체</button>
                        <button onclick="setMemorizedFilter('unmemorized')" id="filter-unmemorized" class="px-3 py-1 rounded-lg text-xs font-bold transition text-slate-500 hover:text-slate-800">미암기</button>
                        <button onclick="setMemorizedFilter('memorized')" id="filter-memorized" class="px-3 py-1 rounded-lg text-xs font-bold transition text-slate-500 hover:text-slate-800">암기완료</button>
                    </div>
                    <button onclick="toggleGlobalReading()" id="btn-global-reading" class="px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">
                        읽기 보이기: ON
                    </button>
                </div>
            </div>
        </div>

        <!-- Day Tabs Bar (Drop targets for dragging words!) -->
        <div id="day-tabs-section" class="bg-white rounded-2xl border border-slate-200/80 shadow-sm p-2.5 flex items-center justify-between gap-2">
            <div id="day-tabs-container" class="flex items-center gap-1.5 overflow-x-auto pb-1 sm:pb-0 flex-1">
                <!-- Day tabs injected dynamically -->
            </div>
            <div class="flex items-center gap-1.5 shrink-0 pl-2 border-l border-slate-200">
                <button onclick="createNewDay()" class="px-3 py-1.5 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-bold transition whitespace-nowrap">
                    + 새 Day
                </button>
                <button onclick="openDayEditModal()" class="px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition whitespace-nowrap" title="현재 Day 이름 변경 또는 삭제">
                    ✏️ Day 편집
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main class="max-w-7xl w-full mx-auto px-4 sm:px-6 py-5 flex-1">

        <!-- MODE 1: STUDY VIEW -->
        <section id="study-view" class="space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-2">
                    <h2 id="active-day-heading" class="text-lg font-extrabold text-slate-900">Day 1 · 필수 N1 10단어</h2>
                    <span class="text-xs text-slate-400 hidden sm:inline">💡 카드를 드래그해서 순서를 바꾸거나 위 Day 탭으로 끌어다 놓으면 이동됩니다.</span>
                </div>
                <button onclick="openWordEditModal(null)" class="px-3 py-1.5 rounded-xl bg-white hover:bg-slate-50 border border-slate-200 text-slate-700 text-xs font-bold shadow-sm transition">
                    + 단어 직접 추가
                </button>
            </div>

            <div id="word-cards-grid" class="grid grid-cols-1 lg:grid-cols-2 gap-4">
                <!-- Word study cards injected dynamically -->
            </div>
        </section>

        <!-- MODE 2: KANBAN MOVE BOARD VIEW -->
        <section id="board-view" class="hidden space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2 bg-indigo-50/70 border border-indigo-200/70 rounded-2xl px-4 py-3">
                <div>
                    <h2 class="text-sm sm:text-base font-extrabold text-indigo-950">🔀 단어 자유 이동 보드 (Kanban)</h2>
                    <p class="text-xs text-indigo-700 mt-0.5">단어 카드를 드래그해서 원하는 Day로 자유롭게 옮기거나 순서를 바꿀 수 있습니다.</p>
                </div>
                <div class="flex items-center gap-2">
                    <button onclick="createNewDay()" class="px-3 py-1.5 rounded-xl bg-white text-indigo-700 border border-indigo-200 text-xs font-bold hover:bg-indigo-50 transition">
                        + 새 Day 컬럼
                    </button>
                    <button onclick="toggleViewMode()" class="px-3.5 py-1.5 rounded-xl bg-indigo-600 text-white text-xs font-bold hover:bg-indigo-700 transition">
                        학습 모드로 돌아가기
                    </button>
                </div>
            </div>

            <div id="kanban-columns-container" class="flex gap-4 overflow-x-auto pb-4 items-start min-h-[520px]">
                <!-- Kanban columns injected dynamically -->
            </div>
        </section>
    </main>

    <!-- ==================== MODAL 1: CUSTOM JSON PROMPT & IMPORTER ==================== -->
    <div id="json-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/50 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-2xl w-full max-h-[90vh] flex flex-col shadow-2xl border border-slate-200 overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between bg-slate-50/70">
                <div>
                    <h3 class="text-lg font-extrabold text-slate-900">➕ JSON으로 단어 추가</h3>
                    <p class="text-xs text-slate-500 mt-0.5">원하는 단어를 입력해 프롬프트를 복사한 뒤, 받은 JSON을 붙여넣으세요.</p>
                </div>
                <button onclick="closeModal('json-modal')" class="p-2 rounded-xl text-slate-400 hover:bg-slate-200/70 hover:text-slate-700 transition">✕</button>
            </div>

            <div class="p-6 overflow-y-auto space-y-5">
                <!-- STEP 1: Custom Prompt Generator -->
                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-3">
                    <div class="flex items-center justify-between gap-2">
                        <span class="text-xs font-extrabold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded-md">STEP 1 · 내 단어 프롬프트 생성</span>
                    </div>
                    <div>
                        <label for="custom-words-input" class="block text-xs font-bold text-slate-700 mb-1.5">추가하고 싶은 단어들을 쉼표(,)로 구분해 입력하세요</label>
                        <input id="custom-words-input" type="text" oninput="updatePromptPreview()" placeholder="예: 홍차, 반고항, 이케, 키라이, 우스이, 오오제이, 하쿠, 니시, 마이반, 시즈카" class="w-full rounded-xl border border-slate-300 bg-white px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-indigo-500/40">
                    </div>

                    <div class="bg-white rounded-xl border border-slate-200 p-3">
                        <div class="flex items-center justify-between mb-1.5">
                            <span class="text-[11px] font-bold text-slate-400">생성된 프롬프트 미리보기</span>
                            <div class="flex items-center gap-1.5">
                                <button onclick="copyCustomPrompt(false)" class="px-3 py-1.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold transition">
                                    📋 프롬프트 복사
                                </button>
                                <button onclick="copyCustomPrompt(true)" class="px-2.5 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition" title="입력 없이 랜덤 N1 10단어 요청 프롬프트 복사">
                                    🎲 랜덤 10단어
                                </button>
                            </div>
                        </div>
                        <pre id="prompt-preview-box" class="text-[11px] font-mono text-slate-600 whitespace-pre-wrap max-h-28 overflow-y-auto leading-relaxed"></pre>
                    </div>
                </div>

                <!-- STEP 2: Paste JSON & Target Day -->
                <div class="space-y-3">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <span class="text-xs font-extrabold text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded-md">STEP 2 · JSON 붙여넣기 & 추가 대상 선택</span>
                        <div class="flex items-center gap-2">
                            <select id="import-target-mode" onchange="toggleTargetDaySelect()" class="text-xs font-bold bg-slate-100 border border-slate-200 rounded-lg px-2.5 py-1.5 text-slate-800">
                                <option value="new">새 Day로 추가</option>
                                <option value="existing">기존 Day에 추가</option>
                            </select>
                            <select id="import-existing-day-select" class="hidden text-xs font-bold bg-white border border-slate-300 rounded-lg px-2.5 py-1.5 text-slate-800">
                                <!-- Populated dynamically -->
                            </select>
                        </div>
                    </div>

                    <textarea id="json-paste-input" rows="7" oninput="validateJsonPaste()" placeholder='[
  {
    "word": "紅茶",
    "reading": "こうちゃ",
    "meaning": "홍차",
    ...
  }
]' class="w-full rounded-2xl border border-slate-300 bg-slate-50 p-3.5 text-xs font-mono text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500/40 focus:bg-white transition"></textarea>
                    <div id="json-paste-status" class="text-xs min-h-[20px]"></div>
                </div>
            </div>

            <div class="px-6 py-4 border-t border-slate-100 bg-slate-50/70 flex items-center justify-end gap-2">
                <button onclick="closeModal('json-modal')" class="px-4 py-2 rounded-xl text-sm font-bold text-slate-500 hover:bg-slate-200/60 transition">취소</button>
                <button id="btn-submit-json" onclick="confirmJsonImport()" disabled class="px-5 py-2 rounded-xl text-sm font-bold bg-indigo-600 text-white hover:bg-indigo-700 disabled:opacity-40 disabled:cursor-not-allowed transition shadow-sm">
                    단어 추가하기
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL 2: WORD EDIT / ADD MODAL ==================== -->
    <div id="word-edit-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/50 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-2xl w-full max-h-[90vh] flex flex-col shadow-2xl border border-slate-200 overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between bg-slate-50/70">
                <h3 id="word-edit-modal-title" class="text-lg font-extrabold text-slate-900">✏️ 단어 편집</h3>
                <button onclick="closeModal('word-edit-modal')" class="p-2 rounded-xl text-slate-400 hover:bg-slate-200/70 hover:text-slate-700 transition">✕</button>
            </div>

            <div class="p-6 overflow-y-auto space-y-4">
                <input type="hidden" id="edit-word-id">
                <input type="hidden" id="edit-word-day-id">

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">단어 (한자)</label>
                        <input id="edit-word-text" type="text" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm font-jp font-bold">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">읽기 (히라가나)</label>
                        <input id="edit-word-reading" type="text" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm font-jp">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">한국어 뜻</label>
                        <input id="edit-word-meaning" type="text" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm">
                    </div>
                </div>

                <!-- Etymology -->
                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-3">
                    <h4 class="text-xs font-extrabold text-slate-700">단어 기원 (4단계 애니메이션)</h4>
                    <div>
                        <label class="block text-[11px] font-bold text-slate-500 mb-1">기원 한 줄 요약</label>
                        <input id="edit-ety-summary" type="text" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs">
                    </div>
                    <div id="edit-ety-steps-container" class="space-y-2">
                        <!-- 4 steps inputs -->
                    </div>
                </div>

                <!-- 2 Examples -->
                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-3">
                    <h4 class="text-xs font-extrabold text-slate-700">예문 2개</h4>
                    <div id="edit-examples-container" class="space-y-3">
                        <!-- 2 example inputs -->
                    </div>
                </div>
            </div>

            <div class="px-6 py-4 border-t border-slate-100 bg-slate-50/70 flex items-center justify-end gap-2">
                <button onclick="closeModal('word-edit-modal')" class="px-4 py-2 rounded-xl text-sm font-bold text-slate-500 hover:bg-slate-200/60 transition">취소</button>
                <button onclick="saveWordEdit()" class="px-5 py-2 rounded-xl text-sm font-bold bg-indigo-600 text-white hover:bg-indigo-700 transition shadow-sm">저장하기</button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL 3: DAY EDIT MODAL ==================== -->
    <div id="day-edit-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/50 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between bg-slate-50/70">
                <h3 class="text-base font-extrabold text-slate-900">✏️ 현재 Day 편집</h3>
                <button onclick="closeModal('day-edit-modal')" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-200/70">✕</button>
            </div>
            <div class="p-6 space-y-4">
                <div>
                    <label for="edit-day-title-input" class="block text-xs font-bold text-slate-600 mb-1.5">Day 이름</label>
                    <input id="edit-day-title-input" type="text" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-indigo-500/40">
                </div>
                <div class="pt-2 border-t border-slate-100 flex items-center justify-between">
                    <button onclick="requestDeleteCurrentDay()" class="px-3.5 py-2 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-600 text-xs font-bold transition">
                        🗑️ 이 Day 삭제
                    </button>
                    <div class="flex items-center gap-2">
                        <button onclick="closeModal('day-edit-modal')" class="px-4 py-2 rounded-xl text-xs font-bold text-slate-500 hover:bg-slate-100">취소</button>
                        <button onclick="saveDayEdit()" class="px-4 py-2 rounded-xl text-xs font-bold bg-indigo-600 text-white hover:bg-indigo-700">이름 저장</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL 4: FIREBASE / AI SETTINGS MODAL ==================== -->
    <div id="settings-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/50 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-2xl w-full max-h-[90vh] flex flex-col shadow-2xl border border-slate-200 overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between bg-slate-50/70">
                <div>
                    <h3 class="text-lg font-extrabold text-slate-900">☁️ Firebase / AI / 백업 설정</h3>
                    <p class="text-xs text-slate-500 mt-0.5">GitHub Pages에서 PC·모바일 실시간 동기화 및 AI 예문 생성을 설정합니다.</p>
                </div>
                <button onclick="closeModal('settings-modal')" class="p-2 rounded-xl text-slate-400 hover:bg-slate-200/70">✕</button>
            </div>

            <div class="p-6 overflow-y-auto space-y-6">
                <!-- Firebase Firestore Sync -->
                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-3">
                    <div class="flex items-center justify-between">
                        <h4 class="text-sm font-extrabold text-slate-900">🔥 Firebase Firestore 동기화</h4>
                        <span id="settings-fb-status" class="text-xs font-bold text-slate-500">미연결 (로컬 모드)</span>
                    </div>
                    <p class="text-xs text-slate-500 leading-relaxed">
                        Firebase 콘솔의 웹 앱 설정(<code class="bg-slate-200/70 px-1 rounded">firebaseConfig</code> JSON)을 붙여넣으세요. Firestore에 <code class="bg-slate-200/70 px-1 rounded">vocab_sync/{동기화ID}</code> 문서로 실시간 저장됩니다.
                    </p>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">동기화 ID (문서 이름)</label>
                        <input id="fb-doc-id-input" type="text" placeholder="my_jlpt_n1_vocab" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-mono">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">firebaseConfig JSON</label>
                        <textarea id="fb-config-input" rows="5" placeholder='{
  "apiKey": "AIzaSy...",
  "authDomain": "your-app.firebaseapp.com",
  "projectId": "your-app",
  "appId": "1:123456:web:..."
}' class="w-full rounded-xl border border-slate-300 bg-white p-3 text-xs font-mono"></textarea>
                    </div>
                    <div class="flex items-center gap-2">
                        <button onclick="saveFirebaseSettings()" class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold transition">
                            연결 및 저장
                        </button>
                        <button onclick="disconnectFirebase()" class="px-3.5 py-2 rounded-xl bg-white hover:bg-slate-100 border border-slate-300 text-slate-600 text-xs font-bold transition">
                            연결 해제 (로컬 모드)
                        </button>
                    </div>
                </div>

                <!-- Gemini AI Settings -->
                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-3">
                    <h4 class="text-sm font-extrabold text-slate-900">✨ Gemini AI 설정 (예문 자동 생성용)</h4>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Gemini API Key</label>
                        <input id="gemini-key-input" type="password" placeholder="AIzaSy... (Canvas 미리보기에서는 비워둬도 동작할 수 있습니다)" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-mono">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">모델 이름</label>
                        <input id="gemini-model-input" type="text" placeholder="gemini-2.5-flash" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs font-mono">
                        <div class="flex items-center gap-1.5 mt-2 flex-wrap">
                            <span class="text-[11px] text-slate-400">빠른 선택:</span>
                            <button onclick="setModelChip('gemini-2.5-flash')" class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 hover:border-indigo-400 text-[11px] font-bold text-slate-700">gemini-2.5-flash</button>
                            <button onclick="setModelChip('gemini-3-flash-preview')" class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 hover:border-indigo-400 text-[11px] font-bold text-slate-700">gemini-3-flash-preview</button>
                        </div>
                    </div>
                    <button onclick="saveAiSettings()" class="px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold transition">
                        AI 설정 저장
                    </button>
                </div>

                <!-- JSON Backup & Restore -->
                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-3">
                    <h4 class="text-sm font-extrabold text-slate-900">💾 전체 단어장 JSON 백업 / 불러오기</h4>
                    <div class="flex flex-wrap items-center gap-2">
                        <button onclick="exportBackupJson()" class="px-4 py-2 rounded-xl bg-white hover:bg-slate-100 border border-slate-300 text-slate-800 text-xs font-bold transition">
                            ⬇️ JSON 백업 다운로드
                        </button>
                        <label class="px-4 py-2 rounded-xl bg-white hover:bg-slate-100 border border-slate-300 text-slate-800 text-xs font-bold transition cursor-pointer">
                            ⬆️ 백업 JSON 불러오기
                            <input type="file" accept=".json" onchange="importBackupJson(event)" class="hidden">
                        </label>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== CUSTOM CONFIRM MODAL (No window.confirm) ==================== -->
    <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/50 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl border border-slate-200 space-y-4">
            <h3 id="confirm-title" class="text-base font-extrabold text-slate-900">확인</h3>
            <p id="confirm-message" class="text-sm text-slate-600 leading-relaxed"></p>
            <div class="flex items-center justify-end gap-2 pt-2">
                <button onclick="closeConfirmModal()" class="px-4 py-2 rounded-xl text-xs font-bold text-slate-500 hover:bg-slate-100">취소</button>
                <button id="confirm-ok-btn" class="px-4 py-2 rounded-xl text-xs font-bold bg-rose-600 text-white hover:bg-rose-700">확인</button>
            </div>
        </div>
    </div>

    <!-- ==================== TOAST NOTIFICATION ==================== -->
    <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 hidden">
        <div class="bg-slate-900 text-white text-xs sm:text-sm font-bold px-5 py-3 rounded-2xl shadow-xl flex items-center gap-2 toast-anim">
            <span id="toast-icon">✨</span>
            <span id="toast-text">알림</span>
        </div>
    </div>

    <!-- ==================== APPLICATION SCRIPT (ES MODULE + FIREBASE v10) ==================== -->
    <script type="module">
        import { initializeApp, getApps, deleteApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
        import { getFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

        // =====================================================================
        // 1. PRE-LOADED INITIAL DATA (Day 1 & Day 2)
        // =====================================================================
        const STORAGE_DATA_KEY = 'jlpt_n1_365_days_v2';
        const STORAGE_FB_KEY = 'jlpt_n1_fb_settings_v1';
        const STORAGE_AI_KEY = 'jlpt_n1_ai_settings_v1';
        const GOAL_WORDS = 3650;

        const INITIAL_DAYS = [
            {
                id: 'day-1',
                title: 'Day 1 · 필수 N1 10단어',
                words: [
                    {
                        id: 'w-1-1', word: '曖昧', reading: 'あいまい', meaning: '애매함, 모호함', memorized: false,
                        etymology: {
                            summary: '해(日)가 가려져 어둡고 흐릿한 두 한자가 만나 "분명하지 않고 흐릿한 상태"를 뜻합니다.',
                            steps: [
                                { symbol: '曖', title: '흐릴 애 (日 + 愛)', desc: '태양(日)이 구름에 가려져 어둡고 희미한 모양을 나타냅니다.' },
                                { symbol: '昧', title: '어두울 매 (日 + 未)', desc: '해(日)가 아직(未) 뜨지 않아 사물이 잘 보이지 않는 어둠을 뜻합니다.' },
                                { symbol: '曖昧', title: '어둠과 흐림의 결합', desc: '두 가지 어둡고 흐릿한 이미지가 합쳐져 윤곽이 뚜렷하지 않음을 강조합니다.' },
                                { symbol: '의미 확장', title: '태도나 표현이 모호함', desc: '말, 태도, 기억 등이 확실하지 않고 애매모호할 때 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '彼の返事は曖昧で、賛成なのか反対なのか分からなかった。', reading: 'かれのへんじはあいまいで、さんせいなのかはんたいなのかわからなかった。', kr: '그의 대답은 애매해서 찬성인지 반대인지 알 수 없었다.' },
                            { jp: '曖昧な記憶を頼りに、昔の住所を探し出した。', reading: 'あいまいなきおくをたよりに、むかしのじゅうしょをさがしだした。', kr: '모호한 기억에 의지해 옛날 주소를 찾아냈다.' }
                        ]
                    },
                    {
                        id: 'w-1-2', word: '把握', reading: 'はあく', meaning: '파악, 확실히 이해함', memorized: false,
                        etymology: {
                            summary: '손(扌)으로 단단히 붙잡고 쥐는 동작에서 "상황이나 핵심을 완전히 이해하다"로 발전했습니다.',
                            steps: [
                                { symbol: '把', title: '잡을 파 (扌 + 巴)', desc: '손(扌)으로 물건을 꼭 끌어안듯 붙잡는 동작을 뜻합니다.' },
                                { symbol: '握', title: '쥘 악 (扌 + 屋)', desc: '손(扌) 안에 물건을 감싸고 단단히 꽉 쥐는 모양입니다.' },
                                { symbol: '把握', title: '두 손으로 단단히 쥠', desc: '놓치지 않도록 손아귀에 완전히 넣는 강력한 이미지를 형성합니다.' },
                                { symbol: '의미 확장', title: '본질과 현황을 완전히 파악', desc: '상황, 문제의 핵심, 데이터 등을 정확히 이해하고 장악함을 뜻합니다.' }
                            ]
                        },
                        examples: [
                            { jp: 'まず現状を正確に把握することが、問題解決の第一歩だ。', reading: 'まずげんじょうをせいかくにはあくすることが、もんだいかいけつのだいいっぽだ。', kr: '먼저 현황을 정확히 파악하는 것이 문제 해결의 첫걸음이다.' },
                            { jp: '新しいプロジェクトの全体像を把握するのに時間がかかった。', reading: 'あたらしいぷろじぇくとのぜんたいぞうをはあくするのにじかんがかかった。', kr: '새 프로젝트의 전체상을 파악하는 데 시간이 걸렸다.' }
                        ]
                    },
                    {
                        id: 'w-1-3', word: '葛藤', reading: 'かっとう', meaning: '갈등, 마음속 대립', memorized: false,
                        etymology: {
                            summary: '칡(葛)과 등나무(藤) 덩굴이 서로 얽히고설켜 풀기 어려운 모습에서 유래했습니다.',
                            steps: [
                                { symbol: '葛', title: '칡 갈 (艹 + 曷)', desc: '왼쪽으로 감아 올라가는 덩굴 식물인 칡을 의미합니다.' },
                                { symbol: '藤', title: '등나무 등 (艹 + 滕)', desc: '오른쪽으로 감아 올라가는 덩굴 식물인 등나무를 의미합니다.' },
                                { symbol: '葛藤', title: '서로 반대로 얽힌 덩굴', desc: '반대 방향으로 감기는 두 덩굴이 만나 복잡하게 엉켜 풀리지 않습니다.' },
                                { symbol: '의미 확장', title: '심리적·인간적 갈등', desc: '마음속의 상반된 욕구나 사람 사이의 대립으로 괴로워하는 상태를 뜻합니다.' }
                            ]
                        },
                        examples: [
                            { jp: '理想と現実の間で激しい葛藤を抱えている。', reading: 'りそうとげんじつのあいだではげしいかっとうをかかえている。', kr: '이상과 현실 사이에서 격렬한 갈등을 겪고 있다.' },
                            { jp: '長年の葛藤を乗り越え、ようやく和解に至った。', reading: 'ながねんのかっとうをのりこえ、ようやくわかいにいたった。', kr: '오랜 갈등을 극복하고 마침내 화해에 이르렀다.' }
                        ]
                    },
                    {
                        id: 'w-1-4', word: '妥協', reading: 'だきょう', meaning: '타협, 양보하여 합의함', memorized: false,
                        etymology: {
                            summary: '마음을 가라앉히고(妥) 힘을 하나로 합치는(協) 모습에서 유래했습니다.',
                            steps: [
                                { symbol: '妥', title: '온당할 타 (爫 + 女)', desc: '손으로 부드럽게 어루만져 안정되고 차분해진 상태를 뜻합니다.' },
                                { symbol: '協', title: '화합할 협 (十 + 办)', desc: '여러 사람의 힘(力)을 한곳으로 모아 서로 돕고 조화를 이룹니다.' },
                                { symbol: '妥協', title: '안정과 조화의 만남', desc: '대립을 가라앉히고 서로 맞출 수 있는 지점을 찾아 힘을 합칩니다.' },
                                { symbol: '의미 확장', title: '양보를 통한 합의', desc: '서로 주장을 조금씩 굽혀 합의하거나 기준을 낮출 때 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '双方の意見が対立したが、最終的には妥協点を見つけた。', reading: 'そうほうのいけんがたいりつしたが、さいしゅうてきにはだきょうてんをみつけた。', kr: '양측의 의견이 대립했지만 최종적으로는 타협점을 찾았다.' },
                            { jp: '品質に関しては一切妥協しないのが我が社のモットーだ。', reading: 'ひんしつにかんしてはいっさいだきょうしないのがわがしゃのもっとーだ。', kr: '품질에 관해서는 일절 타협하지 않는 것이 우리 회사의 모토다.' }
                        ]
                    },
                    {
                        id: 'w-1-5', word: '蓄積', reading: 'ちくせき', meaning: '축적, 쌓아 모음', memorized: false,
                        etymology: {
                            summary: '곡식을 모아 저축하고(蓄) 차곡차곡 높이 쌓아 올리는(積) 이미지가 결합되었습니다.',
                            steps: [
                                { symbol: '蓄', title: '쌓을 축 (艹 + 畜)', desc: '식량이나 물자를 흩어지지 않게 모아 저장해 두는 것을 뜻합니다.' },
                                { symbol: '積', title: '쌓을 적 (禾 + 責)', desc: '수확한 벼(禾)를 차곡차곡 위로 쌓아 올리는 모양입니다.' },
                                { symbol: '蓄積', title: '모아서 높이 쌓아 올림', desc: '오랜 시간에 걸쳐 조금씩 모으고 쌓아 큰 양을 만드는 과정입니다.' },
                                { symbol: '의미 확장', title: '지식·경험·피로의 누적', desc: '데이터, 노하우, 자본뿐 아니라 피로가 쌓일 때도 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '日々の小さな努力の蓄積が、やがて大きな成果につながる。', reading: 'ひびのちいさなどりょくのちくせきが、やがておおきなせいかにつながる。', kr: '매일의 작은 노력의 축적이 이윽고 큰 성과로 이어진다.' },
                            { jp: '長年の疲労が蓄積し、ついに体調を崩してしまった。', reading: 'ながねんのひろうがちくせきし、ついにたいちょうをくずしてしまった。', kr: '오랜 피로가 축적되어 결국 컨디션이 무너지고 말았다.' }
                        ]
                    },
                    {
                        id: 'w-1-6', word: '躊躇', reading: 'ちゅうちょ', meaning: '주저, 망설임', memorized: false,
                        etymology: {
                            summary: '두 글자 모두 발(足) 부수를 가져, 발걸음을 내딛지 못하고 머뭇거리는 모습을 그렸습니다.',
                            steps: [
                                { symbol: '躊', title: '머뭇거릴 주 (足 + 壽)', desc: '발(足)을 떼려다가 앞으로 나아가지 못하고 멈칫하는 모습입니다.' },
                                { symbol: '躇', title: '머뭇거릴 저 (足 + 著)', desc: '발(足)이 땅에 붙은 듯 다음 걸음을 옮기지 못하고 망설입니다.' },
                                { symbol: '躊躇', title: '발걸음이 멈춘 상태', desc: '두 개의 발(足) 한자가 겹쳐 결단을 못 내리고 서성이는 모습을 강조합니다.' },
                                { symbol: '의미 확장', title: '행동이나 결정을 망설임', desc: '확신이 서지 않아 행동을 선뜻 시작하지 못하고 망설일 때 사용합니다.' }
                            ]
                        },
                        examples: [
                            { jp: 'あまりにも高額だったので、購入を躊躇してしまった。', reading: 'あまりにもこうがくだったので、こうにゅうをちゅうちょしてしまった。', kr: '너무 고액이어서 구매를 주저해 버렸다.' },
                            { jp: '彼女は一瞬躊躇したものの、意を決して発言した。', reading: 'かのじょはいっしゅんちゅうちょしたものの、いをけしてはつげんした。', kr: '그녀는 한순간 망설였지만 마음을 굳히고 발언했다.' }
                        ]
                    },
                    {
                        id: 'w-1-7', word: '払拭', reading: 'ふっしょく', meaning: '불식, 깨끗이 씻어 없앰', memorized: false,
                        etymology: {
                            summary: '손(扌)으로 먼지를 털어내고(払) 천으로 깨끗이 닦아내는(拭) 동작에서 유래했습니다.',
                            steps: [
                                { symbol: '払', title: '털 불 (扌 + 厶)', desc: '손(扌)으로 붙어 있는 먼지나 불필요한 것을 툭툭 털어냅니다.' },
                                { symbol: '拭', title: '닦을 식 (扌 + 式)', desc: '손(扌)에 천을 쥐고 흔적이 남지 않게 말끔히 닦아냅니다.' },
                                { symbol: '払拭', title: '털어내고 닦아냄', desc: '더러움이나 찌꺼기를 단 하나도 남기지 않고 완전히 제거합니다.' },
                                { symbol: '의미 확장', title: '불안·의혹·악평의 완전 해소', desc: '부정적인 이미지, 불안감, 편견 등을 말끔히 없애 버릴 때 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '消費者の不安を払拭するため、安全性のデータを公開した。', reading: 'しょうひしゃのふあんをふっしょくするため、あんぜんせいのでーたをこうかいした。', kr: '소비자의 불안을 불식시키기 위해 안전성 데이터를 공개했다.' },
                            { jp: '一度ついた悪いイメージを払拭するのは容易ではない。', reading: 'いちどついたわるいいめーじをふっしょくするのはよういではない。', kr: '한 번 생긴 나쁜 이미지를 불식시키는 것은 쉽지 않다.' }
                        ]
                    },
                    {
                        id: 'w-1-8', word: '網羅', reading: 'もうら', meaning: '망라, 빠짐없이 모두 포함함', memorized: false,
                        etymology: {
                            summary: '물고기 잡는 그물(網)과 새 잡는 그물(羅)을 펼쳐 하나도 놓치지 않고 다 거두어들이는 모습입니다.',
                            steps: [
                                { symbol: '網', title: '그물 망 (糸 + 罔)', desc: '실(糸)을 엮어 만든 물고기 잡는 큰 그물을 뜻합니다.' },
                                { symbol: '羅', title: '새그물 라 (罒 + 維)', desc: '하늘을 나는 새를 잡기 위해 쳐 놓은 촘촘한 그물입니다.' },
                                { symbol: '網羅', title: '물과 하늘의 모든 그물', desc: '바다와 하늘에 그물을 모두 쳐서 빠지는 것이 없게 만듭니다.' },
                                { symbol: '의미 확장', title: '모든 항목을 빠짐없이 수록', desc: '책, 보고서, 데이터베이스 등이 관련 정보를 전부 포함할 때 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: 'この参考書はJLPT N1の重要語彙をすべて網羅している。', reading: 'このさんこうしょはJLPT N1のじゅうようごいをすべてもうらしている。', kr: '이 참고서는 JLPT N1의 중요 어휘를 모두 망라하고 있다.' },
                            { jp: 'あらゆる可能性を網羅した上で、対策を検討する必要がある。', reading: 'あらゆるかのうせいをもうらしたうえで、たいさくをけんとうするひつようがある。', kr: '모든 가능성을 망라한 상태에서 대책을 검토할 필요가 있다.' }
                        ]
                    },
                    {
                        id: 'w-1-9', word: '顕著', reading: 'けんちょ', meaning: '현저함, 두드러짐', memorized: false,
                        etymology: {
                            summary: '햇빛 아래 밝게 드러나고(顕) 누구나 볼 수 있게 뚜렷이 나타난(著) 상태를 의미합니다.',
                            steps: [
                                { symbol: '顕', title: '나타날 현 (日 + 頁)', desc: '밝은 빛 아래 미세한 것까지 선명하게 드러나 보이는 모습입니다.' },
                                { symbol: '著', title: '드러날 저 (艹 + 者)', desc: '풀 사이로 겉으로 확연히 나타나 눈에 잘 띄는 상태를 뜻합니다.' },
                                { symbol: '顕著', title: '선명하게 밖으로 드러남', desc: '숨길 수 없을 만큼 변화나 특징이 명확하게 눈에 보입니다.' },
                                { symbol: '의미 확장', title: '경향·효과가 매우 뚜렷함', desc: '통계적 경향, 기후 변화, 치료 효과 등이 눈에 띄게 나타날 때 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '近年、若者の活字離れが顕著になってきている。', reading: 'きんねん、わかもののかつじばなれがけんちょになってきている。', kr: '최근 젊은이들의 활자 이탈 현상이 현저해지고 있다.' },
                            { jp: '新薬の投与により、症状に顕著な改善が見られた。', reading: 'しんやくのとうよにより、しょうじょうにけんちょなかいぜんがみられた。', kr: '신약 투여로 인해 증상에 현저한 개선이 나타났다.' }
                        ]
                    },
                    {
                        id: 'w-1-10', word: '培う', reading: 'つちかう', meaning: '기르다, 배양하다', memorized: false,
                        etymology: {
                            summary: '식물 뿌리에 흙(土, つち)을 북돋아 잘 자라게 돌보는 농사일에서 유래했습니다.',
                            steps: [
                                { symbol: '土', title: '흙 (つち)', desc: '생명이 자라나는 기반이 되는 영양분 풍부한 흙을 뜻합니다.' },
                                { symbol: '培', title: '북돋울 배 (土 + 咅)', desc: '식물 뿌리 주위에 흙을 덮어 튼튼하게 자라도록 돕는 모양입니다.' },
                                { symbol: '培う', title: '흙을 북돋아 키우다', desc: '정성을 들여 기초를 단단하게 다지며 서서히 성장시킵니다.' },
                                { symbol: '의미 확장', title: '실력·신뢰·문화를 기르다', desc: '오랜 시간 노력해 실력, 감성, 신뢰를 키워 나갈 때 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '長年の経験で培った技術は、簡単に真似できるものではない。', reading: 'ながねんのけいけんでつちかったぎじゅつは、かんたんにまねできるものではない。', kr: '오랜 경험으로 기른 기술은 쉽게 흉내 낼 수 있는 것이 아니다.' },
                            { jp: '子どもの頃から豊かな感性を培うことが大切だ。', reading: 'こどものころからゆたかなかんせいをつちかうことがたいせつだ。', kr: '어릴 때부터 풍부한 감성을 배양하는 것이 중요하다.' }
                        ]
                    }
                ]
            },
            {
                id: 'day-2',
                title: 'Day 2 · 내가 고른 10단어',
                words: [
                    {
                        id: 'w-2-1', word: '紅茶', reading: 'こうちゃ', meaning: '홍차', memorized: false,
                        etymology: {
                            summary: '붉은빛(紅)이 도는 차(茶)라는 뜻에서 유래했습니다.',
                            steps: [
                                { symbol: '紅', title: '붉을 홍 (こう)', desc: '실(糸)을 붉게 물들인다는 뜻에서 선명한 붉은색을 의미합니다.' },
                                { symbol: '茶', title: '차 차 (ちゃ)', desc: '풀(艹) 아래 사람이 나무(木)에서 잎을 따는 모습으로 찻잎을 뜻합니다.' },
                                { symbol: '紅茶', title: '붉은 차', desc: '찻잎을 완전 발효시켜 우려냈을 때 물빛이 붉게 변하는 특징을 담았습니다.' },
                                { symbol: '의미 확장', title: '현대적 쓰임', desc: '서양에서는 Black Tea라 부르지만 동아시아에서는 우린 물의 색을 보고 홍차라 부릅니다.' }
                            ]
                        },
                        examples: [
                            { jp: '午後の静かなひとときに、香り高い紅茶を味わうのが日課だ。', reading: 'ごごのしずかなひとときに、かおりたかいこうちゃをあじわうのがにっかだ。', kr: '오후의 조용한 한때에 향기로운 홍차를 음미하는 것이 일과다.' },
                            { jp: 'この専門店では、世界各地から厳選された紅茶を取り揃えている。', reading: 'このせんもんてんでは、せかいかくちからげんせんされたこうちゃをとりそろえている。', kr: '이 전문점에서는 세계 각지에서 엄선된 홍차를 두루 갖추고 있다.' }
                        ]
                    },
                    {
                        id: 'w-2-2', word: '晩ご飯', reading: 'ばんごはん', meaning: '저녁밥', memorized: false,
                        etymology: {
                            summary: '해 질 녘(晩)에 먹는 정중한 밥(ご飯)이라는 결합어입니다.',
                            steps: [
                                { symbol: '晩', title: '늦을 만 (ばん)', desc: '해(日)가 저물어 면(免)해진다는 뜻에서 저녁, 밤을 가리킵니다.' },
                                { symbol: 'ご飯', title: '밥 반 (ごはん)', desc: '먹을 식(食)과 돌이킬 반(反)이 합쳐져 식사를 뜻하며 ご로 정중함을 더했습니다.' },
                                { symbol: '晩ご飯', title: '저녁의 식사', desc: '하루를 마무리하는 저녁 시간대에 먹는 식사를 일상적으로 이르는 말입니다.' },
                                { symbol: '의미 확장', title: '현대적 쓰임', desc: '격식 있는 夕食(ゆうしょく)보다 가족·친구 사이에서 친근하게 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '残業が長引き、帰宅して晩ご飯を食べたのは深夜近くだった。', reading: 'ざんぎょうがながびき、きたくしてばんごはんをたべたのはしんやちかくだった。', kr: '야근이 길어져 귀가해 저녁밥을 먹은 것은 한밤중에 가까웠다.' },
                            { jp: 'たまには外食せず、家族全員で食卓を囲んで晩ご飯を食べたい。', reading: 'たまにはがいしょくせず、かぞくぜんいんでしょくたくをかこんでばんごはんをたべたい。', kr: '가끔은 외식하지 않고 가족 모두가 식탁에 둘러앉아 저녁밥을 먹고 싶다.' }
                        ]
                    },
                    {
                        id: 'w-2-3', word: '池', reading: 'いけ', meaning: '연못', memorized: false,
                        etymology: {
                            summary: '땅을 파서 물(氵)을 가두어 둔 곳을 뜻하는 한자입니다.',
                            steps: [
                                { symbol: '氵', title: '물 수 (さんずい)', desc: '흐르거나 고여 있는 물과 관련된 의미를 나타냅니다.' },
                                { symbol: '也', title: '잇기 야 (や)', desc: '본래 물이 흐르는 물길이나 구불구불 이어진 형태를 본뜬 글자입니다.' },
                                { symbol: '池', title: '물이 고인 곳', desc: '물길이 넓게 파여 물이 고여 있는 지형, 즉 연못을 뜻하게 되었습니다.' },
                                { symbol: '의미 확장', title: '현대적 쓰임', desc: '자연 연못뿐 아니라 電池(전지)처럼 에너지를 저장하는 곳의 비유로도 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '日本庭園の中央にある大きな池には、色鮮やかな錦鯉が泳いでいる。', reading: 'にほんていえんのちゅうおうにあるおおきないけには、いろあざやかなにしきごいがおよいでいる。', kr: '일본 정원 중앙에 있는 큰 연못에는 색이 선명한 비단잉어가 헤엄치고 있다.' },
                            { jp: '昨夜の大雨で、公園のくぼみがまるで池のようになってしまった。', reading: 'さくやのおおあめで、こうえんのくぼみがまるでいけのようになってしまった。', kr: '어젯밤 폭우로 공원의 움푹 패인 곳이 마치 연못처럼 되어 버렸다.' }
                        ]
                    },
                    {
                        id: 'w-2-4', word: '嫌い', reading: 'きらい', meaning: '싫어함, 싫음', memorized: false,
                        etymology: {
                            summary: '마음에 들지 않아 가려내고 피한다는 동사 嫌う에서 유래했습니다.',
                            steps: [
                                { symbol: '女', title: '계집 녀', desc: '사람의 감정이나 섬세한 마음의 움직임을 나타내는 부수로 쓰였습니다.' },
                                { symbol: '兼', title: '겸할 겸', desc: '두 가지를 한꺼번에 쥐어 망설이거나 꺼리는 심리를 나타냅니다.' },
                                { symbol: '嫌い', title: '꺼리고 피함', desc: '고대 일본어 きらふ(가려내다)에서 마음에 안 드는 것을 배제한다는 뜻으로 발전했습니다.' },
                                { symbol: '의미 확장', title: '현대적 쓰임', desc: '〜のきらいがある(~하는 경향이 있다)처럼 N1 문법 표현으로도 자주 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '彼は自分の意見に反論されるのを極端に嫌う性格だが、実は寂しがり屋だ。', reading: 'かれはじぶんのいけんにはんろんされるのをきょくたんにきらうせいかくだが、じつはさびしがりやだ。', kr: '그는 자기 의견에 반론받는 것을 극도로 싫어하는 성격이지만 사실 외로움을 많이 탄다.' },
                            { jp: '人前で話すのが嫌いだった私が、今では講師として教壇に立っている。', reading: 'ひとまえではなすのがきらいだったわたしが、いまではこうしとしてきょうだんにたっている。', kr: '남 앞에서 말하는 것을 싫어했던 내가 지금은 강사로 교단에 서 있다.' }
                        ]
                    },
                    {
                        id: 'w-2-5', word: '薄い', reading: 'うすい', meaning: '얇다, 연하다, 희박하다', memorized: false,
                        etymology: {
                            summary: '풀(艹)이 물(氵) 위에 엷게 퍼져 있는 모습에서 유래했습니다.',
                            steps: [
                                { symbol: '艹', title: '풀 초', desc: '식물이나 잎이 넓게 덮여 있는 모습을 나타냅니다.' },
                                { symbol: '溥', title: '넓을 부', desc: '물(氵)이 넓고 얇게 퍼져 나가는 이미지를 담고 있습니다.' },
                                { symbol: '薄い', title: '두께가 얇고 엷음', desc: '물질이 넓게 퍼지면서 두께나 농도가 옅어지는 상태를 가리킵니다.' },
                                { symbol: '의미 확장', title: '현대적 쓰임', desc: '可能性が薄い(가능성이 희박하다), 関心が薄い(관심이 적다) 등 추상적 표현으로 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '現状のデータを見る限り、この計画が成功する可能性は極めて薄い。', reading: 'げんじょうのでーたをみるかぎり、このけいかくがせいこうするかのうせいはきわめてうすい。', kr: '현재 데이터를 보는 한, 이 계획이 성공할 가능성은 지극히 희박하다.' },
                            { jp: '健康のために、最近はなるべく味の薄い料理を心がけている。', reading: 'けんこうのために、さいきんはなるべくあじのうすいりょうりをこころがけている。', kr: '건강을 위해 최근에는 되도록 간이 심심한(연한) 요리를 먹으려 노력하고 있다.' }
                        ]
                    },
                    {
                        id: 'w-2-6', word: '大勢', reading: 'おおぜい', meaning: '많은 사람, 여럿', memorized: false,
                        etymology: {
                            summary: '큰(大) 기세(勢)를 이룰 만큼 사람이 많이 모인 모습에서 유래했습니다.',
                            steps: [
                                { symbol: '大', title: '클 대 (おお)', desc: '사람이 팔다리를 크게 벌리고 선 모습으로 규모가 큼을 뜻합니다.' },
                                { symbol: '勢', title: '기세 세 (ぜい)', desc: '힘(力)을 들여 무언가를 일으키는 기세나 무리를 뜻합니다.' },
                                { symbol: '大勢', title: '큰 무리', desc: '원래는 전쟁터에 모인 많은 군사(군세)를 가리키던 말에서 유래했습니다.' },
                                { symbol: '의미 확장', title: '현대적 쓰임', desc: 'おおぜい는 많은 사람, たいせい는 대세(전반적 흐름)를 뜻하므로 구분이 중요합니다.' }
                            ]
                        },
                        examples: [
                            { jp: '新製品の発表会には、国内外から大勢の報道陣が詰めかけた。', reading: 'しんせいひんのはっぴょうかいには、こくないがいからおおぜいのほうどうじんがつめかけた。', kr: '신제품 발표회에는 국내외에서 수많은 취재진이 몰려들었다.' },
                            { jp: '大勢の前でプレゼンテーションを行うのは、何度経験しても緊張する。', reading: 'おおぜいのまえでぷれぜんてーしょんをおこなうのは、なんどけいけんしてもきんちょうする。', kr: '많은 사람 앞에서 프레젠테이션을 하는 것은 몇 번을 경험해도 긴장된다.' }
                        ]
                    },
                    {
                        id: 'w-2-7', word: '履く', reading: 'はく', meaning: '(신발·바지·양말 등을) 신다, 입다', memorized: false,
                        etymology: {
                            summary: '몸(尸) 아래로 발을 디뎌 나아간다(彳+復)는 뜻에서 유래했습니다.',
                            steps: [
                                { symbol: '尸', title: '주검 시 (몸)', desc: '사람의 신체, 특히 하체나 몸의 자세를 나타냅니다.' },
                                { symbol: '彳・夂', title: '걸을 척 · 걸을 치', desc: '발을 내디뎌 걷는 동작을 형상화했습니다.' },
                                { symbol: '履く', title: '발에 걸치고 밟다', desc: '발에 신발을 신어 땅을 밟는다는 의미에서 하의 전반을 착용하는 동사로 넓어졌습니다.' },
                                { symbol: '의미 확장', title: '현대적 쓰임', desc: '신발·양말뿐 아니라 바지·치마처럼 허리 아래에 입는 모든 의류에 사용합니다.' }
                            ]
                        },
                        examples: [
                            { jp: '長時間のトレッキングに備えて、足にしっかり馴染んだ靴を履いてきた。', reading: 'ちょうじかんのとれっきんぐにそなえて、あしにしっかりなじんだくつをはいてきた。', kr: '장시간 트레킹에 대비해 발에 잘 길들여진 신발을 신고 왔다.' },
                            { jp: '面接当日は、しわのない清潔なスラックスを履いて臨むべきだ。', reading: 'めんせつとうじつは、しわのないせいけつなすらっくすをはいてのぞむべきだ。', kr: '면접 당일에는 주름 없는 깔끔한 슬랙스를 입고 임해야 한다.' }
                        ]
                    },
                    {
                        id: 'w-2-8', word: '西', reading: 'にし', meaning: '서쪽', memorized: false,
                        etymology: {
                            summary: '해가 질 무렵 새가 둥지로 돌아오는 모습에서 유래했습니다.',
                            steps: [
                                { symbol: '西(상형)', title: '새의 둥지', desc: '갑골문에서 西는 나뭇가지로 엮은 새 둥지의 모양을 본뜬 글자입니다.' },
                                { symbol: '帰巣', title: '둥지로 돌아옴', desc: '새들이 둥지로 돌아오는 시간은 해가 지는 저녁 무렵입니다.' },
                                { symbol: '西', title: '해가 지는 방위', desc: '해가 저무는 쪽을 가리키며 자연스럽게 방위 서쪽을 뜻하게 되었습니다.' },
                                { symbol: '의미 확장', title: '현대적 쓰임', desc: '방위뿐 아니라 서양(西洋)이나 간사이(関西) 지역을 가리킬 때도 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '西の空が茜色に染まり始め、ようやく一日の終わりを実感した。', reading: 'にしのそらがあかねいろにそまりはじめ、ようやくいちにちのおわりをじっかんした。', kr: '서쪽 하늘이 노을빛으로 물들기 시작하자 비로소 하루의 끝을 실감했다.' },
                            { jp: '台風は勢力を維持したまま、ゆっくりと西へ進路を変えている。', reading: 'たいふうはせいりょくをいじしたまま、ゆっくりとにしへしんろをかえている。', kr: '태풍은 세력을 유지한 채 천천히 서쪽으로 진로를 바꾸고 있다.' }
                        ]
                    },
                    {
                        id: 'w-2-9', word: '毎晩', reading: 'まいばん', meaning: '매일 밤', memorized: false,
                        etymology: {
                            summary: '매번 반복됨(毎)과 저녁·밤(晩)이 합쳐진 시간 부사입니다.',
                            steps: [
                                { symbol: '毎', title: '매양 매 (まい)', desc: '거듭되고 반복되는 매번을 뜻합니다.' },
                                { symbol: '晩', title: '늦을 만 (ばん)', desc: '해가 지고 어두워진 저녁부터 밤까지의 시간대를 가리킵니다.' },
                                { symbol: '毎晩', title: '밤마다 빠짐없이', desc: '하루도 거르지 않고 밤마다 반복되는 습관이나 현상을 나타냅니다.' },
                                { symbol: '의미 확장', title: '현대적 쓰임', desc: '명사이면서 조사 없이 그대로 부사처럼 문장 앞이나 중간에 쓰입니다.' }
                            ]
                        },
                        examples: [
                            { jp: '資格試験の合格を目指し、毎晩欠かさず二時間は机に向かっている。', reading: 'しかくしけんのごうかくをめざし、まいばんかかさずにじかんはつくえにむかっている。', kr: '자격시험 합격을 목표로 매일 밤 빠짐없이 두 시간은 책상 앞에 앉고 있다.' },
                            { jp: '毎晩のように悪夢にうなされていたが、環境を変えてからぐっすり眠れるようになった。', reading: 'まいばんのようにあくむにうなされていたが、かんきょうをかえてからぐっすりねむれるようになった。', kr: '매일 밤처럼 악몽에 시달렸지만 환경을 바꾼 뒤로 푹 잘 수 있게 되었다.' }
                        ]
                    },
                    {
                        id: 'w-2-10', word: '静か', reading: 'しずか', meaning: '조용함, 고요함', memorized: false,
                        etymology: {
                            summary: '맑고 푸름(青)과 다툼이 가라앉음(争)이 만난 고요한 상태입니다.',
                            steps: [
                                { symbol: '青', title: '푸를 청', desc: '티 없이 맑고 깨끗한 상태를 나타냅니다.' },
                                { symbol: '争', title: '다툴 쟁', desc: '원래 두 손으로 무언가를 당겨 균형을 맞추며 가라앉히는 모습을 뜻합니다.' },
                                { symbol: '静か', title: '소란이 가라앉음', desc: '움직임이나 소리가 차분히 가라앉아 평온하고 고요해진 상태를 가리킵니다.' },
                                { symbol: '의미 확장', title: '현대적 쓰임', desc: '静かなブーム(조용한 유행), 静かな決意(차분한 결의)처럼 내면의 차분함도 묘사합니다.' }
                            ]
                        },
                        examples: [
                            { jp: '都会の喧騒を離れ、静かな山間の温泉地で心身を休めたい。', reading: 'とかいのけんそうをはなれ、しずかなやまあいのおんせんちでしんしんをやすめたい。', kr: '도심의 소란을 떠나 조용한 산골 온천지에서 심신을 쉬고 싶다.' },
                            { jp: '彼女は表面上は静かに微笑んでいたが、その瞳には強い意志が宿っていた。', reading: 'かのじょはひょうめんじょうはしずかにほほえんでいたが、そのひとみにはつよいいしがやどっていた。', kr: '그녀는 겉으로는 조용히 미소 짓고 있었지만 그 눈동자에는 강한 의지가 깃들어 있었다.' }
                        ]
                    }
                ]
            }
        ];

        // =====================================================================
        // 2. APP STATE
        // =====================================================================
        let days = [];
        let activeDayId = 'day-1';
        let viewMode = 'study'; // 'study' | 'board'
        let memorizedFilter = 'all'; // 'all' | 'unmemorized' | 'memorized'
        let showGlobalReading = true;

        // Per-word etymology UI state: { [wordId]: { open: boolean, step: number, timers: [] } }
        const etyState = {};

        // Drag & Drop State
        let dragPayload = null; // { wordId, fromDayId }

        // Firebase Sync State
        let fbApp = null;
        let fbDb = null;
        let fbUnsub = null;
        let fbConnected = false;
        let isApplyingRemoteUpdate = false;
        let fbSettings = { configText: '', docId: 'my_jlpt_n1_vocab' };
        let aiSettings = { apiKey: '', model: 'gemini-2.5-flash' };

        // =====================================================================
        // 3. LOAD / SAVE & FIREBASE REAL-TIME SYNC
        // =====================================================================
        function loadLocalState() {
            try {
                const rawDays = localStorage.getItem(STORAGE_DATA_KEY);
                if (rawDays) {
                    const parsed = JSON.parse(rawDays);
                    if (Array.isArray(parsed) && parsed.length > 0) days = parsed;
                }
            } catch (e) { console.error(e); }

            if (days.length === 0) {
                days = JSON.parse(JSON.stringify(INITIAL_DAYS));
                localStorage.setItem(STORAGE_DATA_KEY, JSON.stringify(days));
            }
            activeDayId = days[0].id;

            try {
                const rawFb = localStorage.getItem(STORAGE_FB_KEY);
                if (rawFb) fbSettings = { ...fbSettings, ...JSON.parse(rawFb) };
            } catch (e) {}

            try {
                const rawAi = localStorage.getItem(STORAGE_AI_KEY);
                if (rawAi) aiSettings = { ...aiSettings, ...JSON.parse(rawAi) };
            } catch (e) {}
        }

        async function persistData() {
            try {
                localStorage.setItem(STORAGE_DATA_KEY, JSON.stringify(days));
            } catch (e) {
                showToast('로컬 저장 공간이 부족합니다.', '⚠️');
            }

            if (fbConnected && fbDb && !isApplyingRemoteUpdate) {
                try {
                    const docRef = doc(fbDb, 'vocab_sync', fbSettings.docId || 'my_jlpt_n1_vocab');
                    await setDoc(docRef, {
                        days: days,
                        updatedAt: Date.now()
                    }, { merge: true });
                } catch (err) {
                    console.error('Firestore save error:', err);
                    showToast('Firebase 저장 실패 (권한 또는 네트워크 확인)', '⚠️');
                }
            }
        }

        async function connectFirebase(showFeedback = false) {
            if (fbUnsub) { fbUnsub(); fbUnsub = null; }
            fbConnected = false;
            updateSyncBadge();

            if (!fbSettings.configText || !fbSettings.configText.trim()) return;

            try {
                const configObj = JSON.parse(fbSettings.configText);
                if (!configObj.projectId || !configObj.apiKey) {
                    throw new Error('apiKey와 projectId가 필요합니다.');
                }

                // Clean up previous Firebase app instance if any
                for (const existingApp of getApps()) {
                    await deleteApp(existingApp);
                }

                fbApp = initializeApp(configObj);
                fbDb = getFirestore(fbApp);
                const docId = (fbSettings.docId || 'my_jlpt_n1_vocab').trim();
                const docRef = doc(fbDb, 'vocab_sync', docId);

                fbUnsub = onSnapshot(docRef, (snap) => {
                    fbConnected = true;
                    updateSyncBadge();
                    if (snap.exists() && Array.isArray(snap.data().days) && snap.data().days.length > 0) {
                        isApplyingRemoteUpdate = true;
                        days = snap.data().days;
                        localStorage.setItem(STORAGE_DATA_KEY, JSON.stringify(days));
                        if (!days.some(d => d.id === activeDayId)) {
                            activeDayId = days[0].id;
                        }
                        renderAll();
                        isApplyingRemoteUpdate = false;
                    } else {
                        // First time: push local days to Firestore
                        persistData();
                    }
                }, (error) => {
                    console.error('Firestore snapshot error:', error);
                    fbConnected = false;
                    updateSyncBadge();
                    if (showFeedback) showToast('Firebase 연결 오류: 보안 규칙(Rules)을 확인해 주세요.', '⚠️');
                });

                if (showFeedback) showToast('Firebase Firestore에 연결되었습니다!', '☁️');
            } catch (err) {
                fbConnected = false;
                updateSyncBadge();
                if (showFeedback) showToast(`Firebase 설정 오류: ${err.message}`, '⚠️');
            }
        }

        function updateSyncBadge() {
            const badge = document.getElementById('sync-status-badge');
            const settingsStatus = document.getElementById('settings-fb-status');
            if (fbConnected) {
                badge.className = 'inline-flex items-center gap-1 text-[11px] font-bold px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200';
                badge.textContent = '☁️ Firebase 동기화됨';
                if (settingsStatus) {
                    settingsStatus.textContent = `연결됨 (vocab_sync/${fbSettings.docId})`;
                    settingsStatus.className = 'text-xs font-bold text-emerald-600';
                }
            } else {
                badge.className = 'inline-flex items-center gap-1 text-[11px] font-bold px-2 py-0.5 rounded-full bg-slate-100 text-slate-600 border border-slate-200';
                badge.textContent = '💾 로컬 저장 모드';
                if (settingsStatus) {
                    settingsStatus.textContent = '미연결 (로컬 모드)';
                    settingsStatus.className = 'text-xs font-bold text-slate-500';
                }
            }
        }

        // =====================================================================
        // 4. RENDERING (DASHBOARD, TABS, STUDY CARDS, KANBAN BOARD)
        // =====================================================================
        function renderAll() {
            renderDashboard();
            renderDayTabs();
            if (viewMode === 'study') {
                renderStudyView();
            } else {
                renderKanbanBoard();
            }
        }

        function renderDashboard() {
            const allWords = days.flatMap(d => d.words);
            const totalWords = allWords.length;
            const memorizedCount = allWords.filter(w => w.memorized).length;
            const pct = Math.min(100, (memorizedCount / GOAL_WORDS) * 100).toFixed(1);

            document.getElementById('header-substats').textContent = `${days.length}개 Day · 총 ${totalWords}단어 등록 / ${GOAL_WORDS.toLocaleString()}단어 목표`;
            document.getElementById('progress-count-text').textContent = `${memorizedCount.toLocaleString()} / ${GOAL_WORDS.toLocaleString()}`;
            document.getElementById('progress-pct-text').textContent = `${pct}%`;
            document.getElementById('progress-bar-fill').style.width = `${Math.max(pct, memorizedCount > 0 ? 1.5 : 0)}%`;

            // Update filter buttons
            ['all', 'unmemorized', 'memorized'].forEach(f => {
                const btn = document.getElementById(`filter-${f}`);
                if (f === memorizedFilter) {
                    btn.className = 'px-3 py-1 rounded-lg text-xs font-bold transition bg-white text-slate-900 shadow-sm';
                } else {
                    btn.className = 'px-3 py-1 rounded-lg text-xs font-bold transition text-slate-500 hover:text-slate-800';
                }
            });

            document.getElementById('btn-global-reading').textContent = `읽기 보이기: ${showGlobalReading ? 'ON' : 'OFF'}`;
        }

        function renderDayTabs() {
            const container = document.getElementById('day-tabs-container');
            container.innerHTML = days.map(d => {
                const isActive = d.id === activeDayId;
                const memCount = d.words.filter(w => w.memorized).length;
                return `
                    <button
                        onclick="selectDay('${d.id}')"
                        ondragover="handleDayTabDragOver(event, '${d.id}')"
                        ondragleave="handleDayTabDragLeave(event)"
                        ondrop="handleDayTabDrop(event, '${d.id}')"
                        class="shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold border transition flex items-center gap-2 ${
                            isActive
                                ? 'bg-indigo-600 text-white border-indigo-600 shadow-sm'
                                : 'bg-slate-50 hover:bg-slate-100 text-slate-700 border-slate-200'
                        }">
                        <span>${escapeHtml(d.title)}</span>
                        <span class="px-1.5 py-0.5 rounded-md text-[10px] ${
                            isActive ? 'bg-indigo-500 text-white' : 'bg-white text-slate-500 border border-slate-200'
                        }">${memCount}/${d.words.length}</span>
                    </button>
                `;
            }).join('');
        }

        function filterWordsList(wordsList) {
            if (memorizedFilter === 'memorized') return wordsList.filter(w => w.memorized);
            if (memorizedFilter === 'unmemorized') return wordsList.filter(w => !w.memorized);
            return wordsList;
        }

        function renderStudyView() {
            const activeDay = days.find(d => d.id === activeDayId) || days[0];
            if (!activeDay) return;

            document.getElementById('active-day-heading').textContent = `${activeDay.title} (${activeDay.words.length}단어)`;
            const grid = document.getElementById('word-cards-grid');
            const filtered = filterWordsList(activeDay.words);

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full bg-white rounded-3xl border border-dashed border-slate-300 p-12 text-center">
                        <p class="text-sm font-bold text-slate-500 mb-2">표시할 단어가 없습니다.</p>
                        <p class="text-xs text-slate-400">필터를 변경하거나 상단의 [➕ JSON으로 단어 추가] 버튼으로 단어를 추가해 보세요.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(w => renderWordCardHtml(w, activeDay.id)).join('');
        }

        function renderWordCardHtml(w, dayId) {
            const state = etyState[w.id] || { open: false, step: 4 };
            const hasEty = w.etymology && Array.isArray(w.etymology.steps) && w.etymology.steps.length > 0;
            const hasEx = Array.isArray(w.examples) && w.examples.length > 0;

            const moveOptions = days.map(d =>
                `<option value="${d.id}" ${d.id === dayId ? 'selected' : ''}>${escapeHtml(d.title)}</option>`
            ).join('');

            return `
                <article
                    draggable="true"
                    ondragstart="handleWordDragStart(event, '${w.id}', '${dayId}')"
                    ondragend="handleWordDragEnd(event)"
                    ondragover="handleCardDragOver(event)"
                    ondragleave="handleCardDragLeave(event)"
                    ondrop="handleCardDrop(event, '${w.id}', '${dayId}')"
                    class="bg-white rounded-3xl border ${w.memorized ? 'border-emerald-200 bg-emerald-50/20' : 'border-slate-200/90'} shadow-sm hover:shadow-md transition p-5 flex flex-col gap-4 cursor-grab active:cursor-grabbing">

                    <!-- Card Header -->
                    <div class="flex items-start justify-between gap-3">
                        <div class="min-w-0">
                            <div class="flex items-baseline gap-2.5 flex-wrap">
                                <h3 class="font-jp text-2xl sm:text-3xl font-black text-slate-900">${escapeHtml(w.word)}</h3>
                                ${showGlobalReading ? `<span class="font-jp text-sm font-bold text-indigo-600">${escapeHtml(w.reading)}</span>` : ''}
                                <button onclick="speakJapanese('${escapeJs(w.word)}')" title="발음 듣기" class="p-1.5 rounded-full bg-slate-100 hover:bg-indigo-600 hover:text-white text-slate-500 transition">
                                    🔊
                                </button>
                            </div>
                            <p class="text-base font-bold text-slate-700 mt-1">${escapeHtml(w.meaning)}</p>
                        </div>

                        <!-- Memorized Toggle -->
                        <button onclick="toggleMemorized('${dayId}', '${w.id}')" class="shrink-0 px-3 py-1.5 rounded-xl text-xs font-bold transition flex items-center gap-1 ${
                            w.memorized
                                ? 'bg-emerald-600 text-white shadow-sm'
                                : 'bg-slate-100 hover:bg-emerald-50 text-slate-600 hover:text-emerald-700'
                        }">
                            ${w.memorized ? '✓ 암기완료' : '○ 암기체크'}
                        </button>
                    </div>

                    <!-- Etymology Expandable Animation Panel -->
                    <div class="bg-slate-50 rounded-2xl border border-slate-200/80 p-3.5">
                        <div class="flex items-center justify-between gap-2">
                            <span class="text-xs font-extrabold text-slate-700 flex items-center gap-1.5">
                                <span class="w-2 h-2 rounded-full bg-indigo-500"></span> 단어 기원 애니메이션
                            </span>
                            <button onclick="playCardEtymology('${w.id}')" class="px-2.5 py-1 rounded-lg bg-white hover:bg-indigo-50 text-indigo-600 border border-slate-200 text-[11px] font-bold transition">
                                ▶ ${state.open ? '다시 재생' : '기원 애니메이션 재생'}
                            </button>
                        </div>
                        ${hasEty ? `<p class="text-xs text-slate-500 mt-1.5 leading-relaxed">${escapeHtml(w.etymology.summary || '')}</p>` : `<p class="text-xs text-slate-400 mt-1.5">등록된 기원 설명이 없습니다. 편집에서 추가해 보세요.</p>`}

                        ${state.open && hasEty ? renderEtymologyStageHtml(w, state.step) : ''}
                    </div>

                    <!-- 2 Example Sentences -->
                    <div class="space-y-2">
                        <div class="flex items-center justify-between gap-2">
                            <span class="text-xs font-extrabold text-slate-600">실전 예문 2개</span>
                            <button id="ai-btn-${w.id}" onclick="generateAiExamples('${dayId}', '${w.id}')" class="px-2.5 py-1 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-[11px] font-bold transition">
                                ✨ AI 예문 2개 자동 생성
                            </button>
                        </div>

                        ${hasEx ? w.examples.map((ex, idx) => `
                            <div class="bg-slate-50/80 rounded-xl p-3 border border-slate-200/60 flex items-start justify-between gap-2">
                                <div class="space-y-0.5 min-w-0">
                                    <p class="font-jp text-sm font-medium text-slate-900 leading-relaxed">${escapeHtml(ex.jp)}</p>
                                    ${showGlobalReading && ex.reading ? `<p class="font-jp text-[11px] text-slate-400">${escapeHtml(ex.reading)}</p>` : ''}
                                    <p class="text-xs text-slate-600 pt-0.5">${escapeHtml(ex.kr)}</p>
                                </div>
                                <button onclick="speakJapanese('${escapeJs(ex.jp)}')" title="예문 듣기" class="shrink-0 p-1.5 rounded-lg bg-white hover:bg-indigo-600 hover:text-white text-slate-400 border border-slate-200 text-xs transition">
                                    🔊
                                </button>
                            </div>
                        `).join('') : `
                            <div class="text-xs text-slate-400 bg-slate-50 rounded-xl p-3 border border-dashed border-slate-200 text-center">
                                예문이 없습니다. 위 [✨ AI 예문 2개 자동 생성]을 눌러보세요.
                            </div>
                        `}
                    </div>

                    <!-- Card Footer: Quick Move, Edit, Delete -->
                    <div class="pt-3 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 mt-auto">
                        <div class="flex items-center gap-1.5">
                            <span class="text-[11px] font-bold text-slate-400">이동:</span>
                            <select onchange="moveWordToDay('${w.id}', '${dayId}', this.value)" class="text-[11px] font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 rounded-lg px-2 py-1 border border-slate-200 cursor-pointer max-w-[160px]">
                                ${moveOptions}
                            </select>
                        </div>
                        <div class="flex items-center gap-1.5">
                            <button onclick="openWordEditModal('${dayId}', '${w.id}')" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] font-bold transition">
                                ✏️ 편집
                            </button>
                            <button onclick="requestDeleteWord('${dayId}', '${w.id}')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-600 text-[11px] font-bold transition">
                                🗑️ 삭제
                            </button>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderEtymologyStageHtml(w, currentStep) {
            const steps = w.etymology.steps || [];
            const visibleSteps = steps.slice(0, currentStep);
            return `
                <div class="mt-3 pt-3 border-t border-slate-200/80 space-y-2.5">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        ${visibleSteps.map((st, idx) => `
                            <div class="ety-step-enter bg-white rounded-xl p-2.5 border ${idx === visibleSteps.length - 1 ? 'border-indigo-300 ring-1 ring-indigo-100' : 'border-slate-200'}">
                                <div class="flex items-center gap-2 mb-1">
                                    <span class="font-jp text-base font-black text-indigo-600">${escapeHtml(st.symbol)}</span>
                                    <span class="text-[11px] font-bold text-slate-800">${escapeHtml(st.title)}</span>
                                </div>
                                <p class="text-[11px] text-slate-500 leading-snug">${escapeHtml(st.desc)}</p>
                            </div>
                        `).join('')}
                    </div>
                    <div class="flex items-center justify-between pt-1">
                        <div class="flex items-center gap-1.5">
                            ${steps.map((_, i) => `
                                <button onclick="jumpCardEtyStep('${w.id}', ${i + 1})" class="h-2 rounded-full transition-all ${
                                    i + 1 === currentStep ? 'w-6 bg-indigo-600' : i + 1 < currentStep ? 'w-2 bg-indigo-300' : 'w-2 bg-slate-300'
                                }" title="${i + 1}단계"></button>
                            `).join('')}
                        </div>
                        <button onclick="closeCardEty('${w.id}')" class="text-[11px] font-bold text-slate-400 hover:text-slate-600">접기</button>
                    </div>
                </div>
            `;
        }

        // =====================================================================
        // 5. KANBAN BOARD VIEW (FREE DRAG & DROP BETWEEN DAYS)
        // =====================================================================
        function renderKanbanBoard() {
            const container = document.getElementById('kanban-columns-container');
            container.innerHTML = days.map(d => {
                const filtered = filterWordsList(d.words);
                return `
                    <div
                        ondragover="handleKanbanColDragOver(event)"
                        ondragleave="handleKanbanColDragLeave(event)"
                        ondrop="handleKanbanColDrop(event, '${d.id}')"
                        class="w-72 sm:w-80 shrink-0 bg-slate-100/90 rounded-2xl border-2 border-slate-200/80 p-3 flex flex-col gap-2.5 transition">
                        <div class="flex items-center justify-between px-1">
                            <h3 class="text-sm font-extrabold text-slate-800 truncate">${escapeHtml(d.title)}</h3>
                            <span class="text-xs font-bold px-2 py-0.5 rounded-lg bg-white text-slate-600 border border-slate-200">${filtered.length}</span>
                        </div>
                        <div class="space-y-2 min-h-[120px]">
                            ${filtered.length === 0 ? `<div class="text-xs text-slate-400 text-center py-8 border border-dashed border-slate-300 rounded-xl">여기로 단어를 드래그하세요</div>` : ''}
                            ${filtered.map(w => `
                                <div
                                    draggable="true"
                                    ondragstart="handleWordDragStart(event, '${w.id}', '${d.id}')"
                                    ondragend="handleWordDragEnd(event)"
                                    ondragover="handleCardDragOver(event)"
                                    ondragleave="handleCardDragLeave(event)"
                                    ondrop="handleCardDrop(event, '${w.id}', '${d.id}')"
                                    class="bg-white rounded-xl p-3 border border-slate-200 shadow-sm hover:border-indigo-300 cursor-grab active:cursor-grabbing transition">
                                    <div class="flex items-center justify-between gap-2">
                                        <div class="flex items-baseline gap-1.5 min-w-0">
                                            <span class="font-jp font-black text-base text-slate-900 truncate">${escapeHtml(w.word)}</span>
                                            <span class="font-jp text-xs text-indigo-600 truncate">${escapeHtml(w.reading)}</span>
                                        </div>
                                        ${w.memorized ? '<span class="text-emerald-600 text-xs font-bold">✓</span>' : ''}
                                    </div>
                                    <p class="text-xs text-slate-500 mt-0.5 truncate">${escapeHtml(w.meaning)}</p>
                                </div>
                            `).join('')}
                        </div>
                    </div>
                `;
            }).join('');
        }

        // =====================================================================
        // 6. DRAG & DROP HANDLERS
        // =====================================================================
        window.handleWordDragStart = (e, wordId, fromDayId) => {
            dragPayload = { wordId, fromDayId };
            e.dataTransfer.effectAllowed = 'move';
            e.dataTransfer.setData('text/plain', JSON.stringify(dragPayload));
            e.currentTarget.classList.add('dragging-card');
        };

        window.handleWordDragEnd = (e) => {
            e.currentTarget.classList.remove('dragging-card');
            document.querySelectorAll('.drag-over-tab, .drag-over-column, .drag-over-card').forEach(el => {
                el.classList.remove('drag-over-tab', 'drag-over-column', 'drag-over-card');
            });
            dragPayload = null;
        };

        window.handleDayTabDragOver = (e, targetDayId) => {
            e.preventDefault();
            e.currentTarget.classList.add('drag-over-tab');
        };

        window.handleDayTabDragLeave = (e) => {
            e.currentTarget.classList.remove('drag-over-tab');
        };

        window.handleDayTabDrop = (e, targetDayId) => {
            e.preventDefault();
            e.currentTarget.classList.remove('drag-over-tab');
            if (!dragPayload) return;
            window.moveWordToDay(dragPayload.wordId, dragPayload.fromDayId, targetDayId);
        };

        window.handleKanbanColDragOver = (e) => {
            e.preventDefault();
            e.currentTarget.classList.add('drag-over-column');
        };

        window.handleKanbanColDragLeave = (e) => {
            e.currentTarget.classList.remove('drag-over-column');
        };

        window.handleKanbanColDrop = (e, targetDayId) => {
            e.preventDefault();
            e.currentTarget.classList.remove('drag-over-column');
            if (!dragPayload) return;
            if (dragPayload.fromDayId !== targetDayId) {
                window.moveWordToDay(dragPayload.wordId, dragPayload.fromDayId, targetDayId);
            }
        };

        window.handleCardDragOver = (e) => {
            e.preventDefault();
            e.stopPropagation();
            e.currentTarget.classList.add('drag-over-card');
        };

        window.handleCardDragLeave = (e) => {
            e.currentTarget.classList.remove('drag-over-card');
        };

        window.handleCardDrop = (e, targetWordId, targetDayId) => {
            e.preventDefault();
            e.stopPropagation();
            e.currentTarget.classList.remove('drag-over-card');
            if (!dragPayload) return;
            const { wordId, fromDayId } = dragPayload;
            if (wordId === targetWordId && fromDayId === targetDayId) return;

            const sourceDay = days.find(d => d.id === fromDayId);
            const targetDay = days.find(d => d.id === targetDayId);
            if (!sourceDay || !targetDay) return;

            const srcIdx = sourceDay.words.findIndex(w => w.id === wordId);
            if (srcIdx === -1) return;
            const [movedWord] = sourceDay.words.splice(srcIdx, 1);

            const tgtIdx = targetDay.words.findIndex(w => w.id === targetWordId);
            targetDay.words.splice(tgtIdx === -1 ? targetDay.words.length : tgtIdx, 0, movedWord);

            persistData();
            renderAll();
            showToast(`'${movedWord.word}' 이동 완료!`, '🔀');
        };

        window.moveWordToDay = (wordId, fromDayId, targetDayId) => {
            if (fromDayId === targetDayId) return;
            const sourceDay = days.find(d => d.id === fromDayId);
            const targetDay = days.find(d => d.id === targetDayId);
            if (!sourceDay || !targetDay) return;

            const idx = sourceDay.words.findIndex(w => w.id === wordId);
            if (idx === -1) return;
            const [movedWord] = sourceDay.words.splice(idx, 1);
            targetDay.words.push(movedWord);

            persistData();
            renderAll();
            showToast(`'${movedWord.word}' → ${targetDay.title} 이동 완료!`, '🔀');
        };

        // =====================================================================
        // 7. ETYMOLOGY ANIMATION CONTROLS
        // =====================================================================
        window.playCardEtymology = (wordId) => {
            if (etyState[wordId]?.timers) {
                etyState[wordId].timers.forEach(t => clearTimeout(t));
            }
            etyState[wordId] = { open: true, step: 1, timers: [] };
            renderStudyView();

            for (let s = 2; s <= 4; s++) {
                const timer = setTimeout(() => {
                    if (etyState[wordId]?.open) {
                        etyState[wordId].step = s;
                        renderStudyView();
                    }
                }, (s - 1) * 750);
                etyState[wordId].timers.push(timer);
            }
        };

        window.jumpCardEtyStep = (wordId, stepNum) => {
            if (etyState[wordId]?.timers) etyState[wordId].timers.forEach(t => clearTimeout(t));
            etyState[wordId] = { open: true, step: stepNum, timers: [] };
            renderStudyView();
        };

        window.closeCardEty = (wordId) => {
            if (etyState[wordId]?.timers) etyState[wordId].timers.forEach(t => clearTimeout(t));
            etyState[wordId] = { open: false, step: 4, timers: [] };
            renderStudyView();
        };

        // =====================================================================
        // 8. DAY & WORD ACTIONS
        // =====================================================================
        window.selectDay = (dayId) => {
            activeDayId = dayId;
            renderAll();
        };

        window.toggleViewMode = () => {
            viewMode = viewMode === 'study' ? 'board' : 'study';
            const studyEl = document.getElementById('study-view');
            const boardEl = document.getElementById('board-view');
            const tabsEl = document.getElementById('day-tabs-section');
            const btn = document.getElementById('btn-toggle-board');

            if (viewMode === 'board') {
                studyEl.classList.add('hidden');
                tabsEl.classList.add('hidden');
                boardEl.classList.remove('hidden');
                btn.innerHTML = `<span>📖</span> 학습 모드로`;
                btn.classList.add('bg-indigo-50', 'text-indigo-700', 'border-indigo-300');
            } else {
                boardEl.classList.add('hidden');
                studyEl.classList.remove('hidden');
                tabsEl.classList.remove('hidden');
                btn.innerHTML = `<span>🔀</span> 단어 이동 보드`;
                btn.classList.remove('bg-indigo-50', 'text-indigo-700', 'border-indigo-300');
            }
            renderAll();
        };

        window.setMemorizedFilter = (f) => {
            memorizedFilter = f;
            renderAll();
        };

        window.toggleGlobalReading = () => {
            showGlobalReading = !showGlobalReading;
            renderAll();
        };

        window.toggleMemorized = (dayId, wordId) => {
            const d = days.find(x => x.id === dayId);
            const w = d?.words.find(x => x.id === wordId);
            if (!w) return;
            w.memorized = !w.memorized;
            persistData();
            renderAll();
            showToast(w.memorized ? `'${w.word}' 암기 완료! 🎉` : `'${w.word}' 암기 해제`, w.memorized ? '✅' : '↩️');
        };

        window.createNewDay = () => {
            const nextNum = days.length + 1;
            const newDay = {
                id: `day-${Date.now()}`,
                title: `Day ${nextNum}`,
                words: []
            };
            days.push(newDay);
            activeDayId = newDay.id;
            persistData();
            renderAll();
            showToast(`'${newDay.title}'가 생성되었습니다.`, '📅');
        };

        window.openDayEditModal = () => {
            const d = days.find(x => x.id === activeDayId);
            if (!d) return;
            document.getElementById('edit-day-title-input').value = d.title;
            openModal('day-edit-modal');
        };

        window.saveDayEdit = () => {
            const d = days.find(x => x.id === activeDayId);
            const newTitle = document.getElementById('edit-day-title-input').value.trim();
            if (!d || !newTitle) return;
            d.title = newTitle;
            persistData();
            closeModal('day-edit-modal');
            renderAll();
            showToast('Day 이름이 변경되었습니다.', '✏️');
        };

        window.requestDeleteCurrentDay = () => {
            if (days.length <= 1) {
                showToast('최소 1개의 Day는 남겨두어야 합니다.', '⚠️');
                return;
            }
            const d = days.find(x => x.id === activeDayId);
            closeModal('day-edit-modal');
            openConfirmModal(
                'Day 삭제 확인',
                `'${d.title}'와 그 안에 포함된 ${d.words.length}개의 단어를 모두 삭제할까요?`,
                () => {
                    days = days.filter(x => x.id !== activeDayId);
                    activeDayId = days[0].id;
                    persistData();
                    renderAll();
                    showToast('Day가 삭제되었습니다.', '🗑️');
                }
            );
        };

        // Word Edit / Manual Add Modal
        window.openWordEditModal = (dayId, wordId = null) => {
            const targetDayId = dayId || activeDayId;
            const d = days.find(x => x.id === targetDayId);
            const w = wordId ? d?.words.find(x => x.id === wordId) : null;

            document.getElementById('word-edit-modal-title').textContent = w ? '✏️ 단어 편집' : '➕ 새 단어 직접 추가';
            document.getElementById('edit-word-id').value = w ? w.id : '';
            document.getElementById('edit-word-day-id').value = targetDayId;
            document.getElementById('edit-word-text').value = w ? w.word : '';
            document.getElementById('edit-word-reading').value = w ? w.reading : '';
            document.getElementById('edit-word-meaning').value = w ? w.meaning : '';
            document.getElementById('edit-ety-summary').value = w?.etymology?.summary || '';

            // 4 etymology steps
            const steps = w?.etymology?.steps || [];
            const stepsHtml = [0, 1, 2, 3].map(i => `
                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 bg-white p-2.5 rounded-xl border border-slate-200">
                    <input id="edit-step-sym-${i}" value="${escapeHtml(steps[i]?.symbol || '')}" placeholder="한자/기호" class="sm:col-span-3 rounded-lg border border-slate-200 px-2 py-1.5 text-xs font-jp font-bold">
                    <input id="edit-step-title-${i}" value="${escapeHtml(steps[i]?.title || '')}" placeholder="단계 제목" class="sm:col-span-4 rounded-lg border border-slate-200 px-2 py-1.5 text-xs">
                    <input id="edit-step-desc-${i}" value="${escapeHtml(steps[i]?.desc || '')}" placeholder="어원 설명" class="sm:col-span-5 rounded-lg border border-slate-200 px-2 py-1.5 text-xs">
                </div>
            `).join('');
            document.getElementById('edit-ety-steps-container').innerHTML = stepsHtml;

            // 2 examples
            const exs = w?.examples || [];
            const exHtml = [0, 1].map(i => `
                <div class="bg-white p-3 rounded-xl border border-slate-200 space-y-1.5">
                    <span class="text-[11px] font-bold text-slate-400">예문 ${i + 1}</span>
                    <input id="edit-ex-jp-${i}" value="${escapeHtml(exs[i]?.jp || '')}" placeholder="일본어 예문" class="w-full rounded-lg border border-slate-200 px-2.5 py-1.5 text-xs font-jp">
                    <input id="edit-ex-rd-${i}" value="${escapeHtml(exs[i]?.reading || '')}" placeholder="히라가나 읽기" class="w-full rounded-lg border border-slate-200 px-2.5 py-1.5 text-xs font-jp">
                    <input id="edit-ex-kr-${i}" value="${escapeHtml(exs[i]?.kr || '')}" placeholder="한국어 번역" class="w-full rounded-lg border border-slate-200 px-2.5 py-1.5 text-xs">
                </div>
            `).join('');
            document.getElementById('edit-examples-container').innerHTML = exHtml;

            openModal('word-edit-modal');
        };

        window.saveWordEdit = () => {
            const wordId = document.getElementById('edit-word-id').value;
            const dayId = document.getElementById('edit-word-day-id').value;
            const wordText = document.getElementById('edit-word-text').value.trim();
            if (!wordText) {
                showToast('단어(한자)를 입력해 주세요.', '⚠️');
                return;
            }

            const steps = [0, 1, 2, 3].map(i => ({
                symbol: document.getElementById(`edit-step-sym-${i}`).value.trim(),
                title: document.getElementById(`edit-step-title-${i}`).value.trim(),
                desc: document.getElementById(`edit-step-desc-${i}`).value.trim()
            })).filter(s => s.symbol || s.title || s.desc);

            const examples = [0, 1].map(i => ({
                jp: document.getElementById(`edit-ex-jp-${i}`).value.trim(),
                reading: document.getElementById(`edit-ex-rd-${i}`).value.trim(),
                kr: document.getElementById(`edit-ex-kr-${i}`).value.trim()
            })).filter(e => e.jp);

            const d = days.find(x => x.id === dayId);
            if (!d) return;

            const updatedObj = {
                id: wordId || `w-${Date.now()}`,
                word: wordText,
                reading: document.getElementById('edit-word-reading').value.trim(),
                meaning: document.getElementById('edit-word-meaning').value.trim() || '뜻 미입력',
                memorized: false,
                etymology: steps.length > 0 ? {
                    summary: document.getElementById('edit-ety-summary').value.trim(),
                    steps
                } : null,
                examples
            };

            if (wordId) {
                const idx = d.words.findIndex(x => x.id === wordId);
                if (idx !== -1) {
                    updatedObj.memorized = d.words[idx].memorized;
                    d.words[idx] = updatedObj;
                }
            } else {
                d.words.push(updatedObj);
            }

            persistData();
            closeModal('word-edit-modal');
            renderAll();
            showToast(wordId ? '단어가 수정되었습니다.' : '새 단어가 추가되었습니다.', '✅');
        };

        window.requestDeleteWord = (dayId, wordId) => {
            const d = days.find(x => x.id === dayId);
            const w = d?.words.find(x => x.id === wordId);
            if (!w) return;
            openConfirmModal(
                '단어 삭제 확인',
                `'${w.word} (${w.meaning})' 단어를 삭제할까요?`,
                () => {
                    d.words = d.words.filter(x => x.id !== wordId);
                    persistData();
                    renderAll();
                    showToast('단어가 삭제되었습니다.', '🗑️');
                }
            );
        };

        // =====================================================================
        // 9. CUSTOM JSON PROMPT GENERATOR & IMPORTER
        // =====================================================================
        const JSON_SCHEMA_TEMPLATE = `[
  {
    "word": "일본어 단어(한자)",
    "reading": "히라가나 읽기",
    "meaning": "한국어 뜻",
    "etymology": {
      "summary": "단어 기원 한 줄 요약",
      "steps": [
        { "symbol": "첫번째 한자", "title": "한자 뜻과 음", "desc": "어원 설명" },
        { "symbol": "두번째 한자", "title": "한자 뜻과 음", "desc": "어원 설명" },
        { "symbol": "결합 단어", "title": "결합 이미지", "desc": "두 요소가 만나 생긴 의미" },
        { "symbol": "의미 확장", "title": "현대적 쓰임", "desc": "오늘날의 의미 설명" }
      ]
    },
    "examples": [
      { "jp": "N1 수준 일본어 예문 1", "reading": "예문 1 히라가나", "kr": "예문 1 한국어 번역" },
      { "jp": "N1 수준 일본어 예문 2", "reading": "예문 2 히라가나", "kr": "예문 2 한국어 번역" }
    ]
  }
]`;

        function buildPromptText(forceRandom = false) {
            const rawInput = document.getElementById('custom-words-input').value.trim();
            if (!forceRandom && rawInput) {
                const items = rawInput.split(',').map(s => s.trim()).filter(Boolean);
                return `JLPT N1 합격을 위한 필수 일본어 단어 ${items.length}개 (${items.join(', ')})를 추가해줘.\n반드시 아래 JSON 배열 형식(코드 블록 안에 순수 JSON만)으로 출력해줘:\n\n${JSON_SCHEMA_TEMPLATE}`;
            }
            const existing = days.flatMap(d => d.words).map(w => w.word).slice(-60).join(', ');
            return `JLPT N1 합격을 위한 필수 일본어 단어 10개를 추천해줘.\n이미 등록된 단어(${existing})는 제외하고 새로운 단어로 골라줘.\n반드시 아래 JSON 배열 형식(코드 블록 안에 순수 JSON만)으로 출력해줘:\n\n${JSON_SCHEMA_TEMPLATE}`;
        }

        window.openJsonModal = () => {
            document.getElementById('json-paste-input').value = '';
            document.getElementById('json-paste-status').innerHTML = '';
            document.getElementById('btn-submit-json').disabled = true;

            const existingSel = document.getElementById('import-existing-day-select');
            existingSel.innerHTML = days.map(d => `<option value="${d.id}">${escapeHtml(d.title)}</option>`).join('');
            existingSel.value = activeDayId;

            window.updatePromptPreview();
            window.toggleTargetDaySelect();
            openModal('json-modal');
        };

        window.updatePromptPreview = () => {
            document.getElementById('prompt-preview-box').textContent = buildPromptText(false);
        };

        window.copyCustomPrompt = (forceRandom) => {
            const text = buildPromptText(forceRandom);
            copyToClipboard(text);
            showToast(forceRandom ? '랜덤 10단어 프롬프트가 복사되었습니다!' : '내 단어 맞춤 프롬프트가 복사되었습니다!', '📋');
        };

        window.toggleTargetDaySelect = () => {
            const mode = document.getElementById('import-target-mode').value;
            const sel = document.getElementById('import-existing-day-select');
            if (mode === 'existing') sel.classList.remove('hidden');
            else sel.classList.add('hidden');
        };

        function parseCleanJson(raw) {
            let cleaned = raw.trim();
            cleaned = cleaned.replace(/^```(?:json)?\s*/i, '').replace(/\s*```$/i, '').trim();
            return JSON.parse(cleaned);
        }

        window.validateJsonPaste = () => {
            const raw = document.getElementById('json-paste-input').value;
            const statusEl = document.getElementById('json-paste-status');
            const btn = document.getElementById('btn-submit-json');

            if (!raw.trim()) {
                statusEl.innerHTML = '';
                btn.disabled = true;
                return null;
            }
            try {
                const parsed = parseCleanJson(raw);
                if (!Array.isArray(parsed) || parsed.length === 0) throw new Error('단어 배열([ ... ]) 형식이어야 합니다.');
                const valid = parsed.filter(item => item && typeof item.word === 'string' && item.word.trim());
                if (valid.length === 0) throw new Error('각 항목에 "word" 필드가 필요합니다.');

                statusEl.innerHTML = `<span class="text-emerald-700 font-bold">✅ 유효한 JSON입니다! 총 ${valid.length}개 단어가 준비되었습니다.</span>`;
                btn.disabled = false;
                return valid;
            } catch (err) {
                statusEl.innerHTML = `<span class="text-rose-600 font-bold">⚠️ JSON 오류: ${escapeHtml(err.message)}</span>`;
                btn.disabled = true;
                return null;
            }
        };

        window.confirmJsonImport = () => {
            const valid = window.validateJsonPaste();
            if (!valid) return;

            const mode = document.getElementById('import-target-mode').value;
            const ts = Date.now();
            const mapped = valid.map((item, idx) => ({
                id: `w-${ts}-${idx}`,
                word: String(item.word || '').trim(),
                reading: String(item.reading || '').trim(),
                meaning: String(item.meaning || '뜻 미입력').trim(),
                memorized: false,
                etymology: item.etymology && Array.isArray(item.etymology.steps) ? item.etymology : null,
                examples: Array.isArray(item.examples) ? item.examples.slice(0, 2) : []
            }));

            if (mode === 'new') {
                const nextNum = days.length + 1;
                const newDay = { id: `day-${ts}`, title: `Day ${nextNum}`, words: mapped };
                days.push(newDay);
                activeDayId = newDay.id;
            } else {
                const targetId = document.getElementById('import-existing-day-select').value;
                const targetDay = days.find(d => d.id === targetId);
                if (targetDay) {
                    targetDay.words.push(...mapped);
                    activeDayId = targetDay.id;
                }
            }

            persistData();
            closeModal('json-modal');
            renderAll();
            showToast(`${mapped.length}단어가 추가되었습니다! 🎉`, '📚');
        };

        // =====================================================================
        // 10. GEMINI AI EXAMPLE GENERATOR
        // =====================================================================
        window.generateAiExamples = async (dayId, wordId) => {
            const d = days.find(x => x.id === dayId);
            const w = d?.words.find(x => x.id === wordId);
            if (!w) return;

            const btn = document.getElementById(`ai-btn-${wordId}`);
            if (btn) {
                btn.disabled = true;
                btn.textContent = '✨ 생성 중...';
            }

            const model = (aiSettings.model || 'gemini-2.5-flash').trim();
            const apiKey = (aiSettings.apiKey || '').trim();
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(model)}:generateContent?key=${encodeURIComponent(apiKey)}`;

            const prompt = `일본어 단어 "${w.word}" (${w.reading}, 뜻: ${w.meaning})를 사용한 자연스러운 JLPT N1 수준의 일본어 예문 2개를 만들어주세요. 각 예문에는 일본어 원문(jp), 전체 히라가나 읽기(reading), 한국어 번역(kr)을 포함하세요.`;

            const payload = {
                contents: [{ parts: [{ text: prompt }] }],
                generationConfig: {
                    responseMimeType: "application/json",
                    responseSchema: {
                        type: "ARRAY",
                        items: {
                            type: "OBJECT",
                            properties: {
                                jp: { type: "STRING" },
                                reading: { type: "STRING" },
                                kr: { type: "STRING" }
                            },
                            required: ["jp", "reading", "kr"]
                        }
                    }
                }
            };

            try {
                const res = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                if (!res.ok) throw new Error(`HTTP ${res.status}`);
                const data = await res.json();
                const text = data?.candidates?.[0]?.content?.parts?.[0]?.text;
                if (!text) throw new Error('응답이 비어 있습니다.');
                const parsed = JSON.parse(text);
                if (Array.isArray(parsed) && parsed.length > 0) {
                    w.examples = parsed.slice(0, 2);
                    persistData();
                    renderAll();
                    showToast(`'${w.word}' 새 예문 2개가 생성되었습니다!`, '✨');
                }
            } catch (err) {
                showToast('AI 생성 실패: 상단 [☁️ Firebase / AI 설정]에서 Gemini API Key를 확인해 주세요.', '⚠️');
                if (btn) {
                    btn.disabled = false;
                    btn.textContent = '✨ AI 예문 2개 자동 생성';
                }
            }
        };

        // =====================================================================
        // 11. SETTINGS & BACKUP
        // =====================================================================
        window.openSettingsModal = () => {
            document.getElementById('fb-doc-id-input').value = fbSettings.docId || 'my_jlpt_n1_vocab';
            document.getElementById('fb-config-input').value = fbSettings.configText || '';
            document.getElementById('gemini-key-input').value = aiSettings.apiKey || '';
            document.getElementById('gemini-model-input').value = aiSettings.model || 'gemini-2.5-flash';
            updateSyncBadge();
            openModal('settings-modal');
        };

        window.saveFirebaseSettings = () => {
            fbSettings.docId = document.getElementById('fb-doc-id-input').value.trim() || 'my_jlpt_n1_vocab';
            fbSettings.configText = document.getElementById('fb-config-input').value.trim();
            localStorage.setItem(STORAGE_FB_KEY, JSON.stringify(fbSettings));
            connectFirebase(true);
        };

        window.disconnectFirebase = () => {
            if (fbUnsub) { fbUnsub(); fbUnsub = null; }
            fbConnected = false;
            fbSettings.configText = '';
            localStorage.setItem(STORAGE_FB_KEY, JSON.stringify(fbSettings));
            document.getElementById('fb-config-input').value = '';
            updateSyncBadge();
            showToast('Firebase 연결이 해제되었습니다. 로컬 저장 모드로 전환됩니다.', '💾');
        };

        window.setModelChip = (modelName) => {
            document.getElementById('gemini-model-input').value = modelName;
        };

        window.saveAiSettings = () => {
            aiSettings.apiKey = document.getElementById('gemini-key-input').value.trim();
            aiSettings.model = document.getElementById('gemini-model-input').value.trim() || 'gemini-2.5-flash';
            localStorage.setItem(STORAGE_AI_KEY, JSON.stringify(aiSettings));
            showToast('Gemini AI 설정이 저장되었습니다.', '✨');
        };

        window.exportBackupJson = () => {
            const blob = new Blob([JSON.stringify(days, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `jlpt_n1_365_backup_${new Date().toISOString().slice(0, 10)}.json`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('전체 단어장 백업 파일이 다운로드되었습니다.', '💾');
        };

        window.importBackupJson = (e) => {
            const file = e.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (ev) => {
                try {
                    const parsed = JSON.parse(ev.target.result);
                    if (!Array.isArray(parsed) || !parsed[0]?.words) throw new Error('올바른 백업 파일이 아닙니다.');
                    days = parsed;
                    activeDayId = days[0].id;
                    persistData();
                    renderAll();
                    closeModal('settings-modal');
                    showToast('백업 데이터를 성공적으로 불러왔습니다!', '🎉');
                } catch (err) {
                    showToast(`불러오기 실패: ${err.message}`, '⚠️');
                }
            };
            reader.readAsText(file);
            e.target.value = '';
        };

        // =====================================================================
        // 12. UTILITIES (TTS, Clipboard, Modals, Toast, Escaping)
        // =====================================================================
        window.speakJapanese = (text) => {
            if (!('speechSynthesis' in window)) {
                showToast('음성 합성을 지원하지 않는 브라우저입니다.', '🔇');
                return;
            }
            window.speechSynthesis.cancel();
            const utter = new SpeechSynthesisUtterance(text);
            utter.lang = 'ja-JP';
            utter.rate = 0.92;
            window.speechSynthesis.speak(utter);
        };

        function copyToClipboard(text) {
            const ta = document.createElement('textarea');
            ta.value = text;
            ta.style.position = 'fixed';
            ta.style.left = '-9999px';
            document.body.appendChild(ta);
            ta.select();
            try { document.execCommand('copy'); } catch (e) {}
            document.body.removeChild(ta);
        }

        window.openModal = (id) => {
            const el = document.getElementById(id);
            el.classList.remove('hidden');
            el.classList.add('flex');
        };

        window.closeModal = (id) => {
            const el = document.getElementById(id);
            el.classList.add('hidden');
            el.classList.remove('flex');
        };

        let confirmCallback = null;
        function openConfirmModal(title, message, onOk) {
            document.getElementById('confirm-title').textContent = title;
            document.getElementById('confirm-message').textContent = message;
            confirmCallback = onOk;
            openModal('confirm-modal');
        }
        window.closeConfirmModal = () => {
            confirmCallback = null;
            closeModal('confirm-modal');
        };
        document.getElementById('confirm-ok-btn').addEventListener('click', () => {
            if (confirmCallback) confirmCallback();
            window.closeConfirmModal();
        });

        let toastTimer = null;
        function showToast(msg, icon = '✨') {
            document.getElementById('toast-text').textContent = msg;
            document.getElementById('toast-icon').textContent = icon;
            const toast = document.getElementById('toast');
            toast.classList.remove('hidden');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => toast.classList.add('hidden'), 3000);
        }

        function escapeHtml(str) {
            if (!str) return '';
            return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;').replace(/'/g, '&#039;');
        }

        function escapeJs(str) {
            if (!str) return '';
            return String(str).replace(/\\/g, '\\\\').replace(/'/g, "\\'").replace(/\n/g, ' ');
        }

        // =====================================================================
        // 13. BOOTSTRAP
        // =====================================================================
        loadLocalState();
        renderAll();
        if (fbSettings.configText) {
            connectFirebase(false);
        }
    </script>
</body>
</html>
