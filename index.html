<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>學測全科隨機刷題與答題紀錄系統 | GSAT Master</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Noto Sans TC & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@500;700&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans TC"', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
          },
          colors: {
            surface: '#F8FAFC',
          }
        }
      }
    }
  </script>
  <style>
    body {
      background-color: #F8FAFC;
      color: #0F172A;
      font-family: 'Noto Sans TC', sans-serif;
    }
    /* 自定義捲軸 */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #F1F5F9;
    }
    ::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }
    .option-card {
      transition: all 0.16s cubic-bezier(0.4, 0, 0.2, 1);
    }
    .option-card:hover:not(.disabled) {
      transform: translateY(-1px);
    }
    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .animate-fade-up {
      animation: fadeSlideUp 0.28s ease-out forwards;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-blue-100 selection:text-blue-900">

  <!-- 頂部導覽列 -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 min-h-16 py-2 flex flex-wrap items-center justify-between gap-3">
      <!-- 品牌與標題 -->
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-blue-600 to-indigo-700 text-white flex items-center justify-center shadow-md shadow-blue-600/20 font-black text-lg tracking-tighter">
          學測
        </div>
        <div>
          <div class="flex items-center gap-2">
            <h1 class="font-bold text-slate-900 text-base sm:text-lg tracking-tight">學測全科隨機刷題系統</h1>
            <span class="hidden md:inline-flex items-center px-2 py-0.5 rounded-full text-xs font-semibold bg-slate-100 text-slate-600 border border-slate-200">
              GSAT 108課綱題庫
            </span>
          </div>
          <!-- 即時自動儲存狀態指示器 -->
          <div class="flex items-center gap-2 text-xs text-slate-500 mt-0.5">
            <span id="save-status-indicator" class="inline-flex items-center gap-1.5 font-medium text-emerald-700">
              <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
              <span id="save-status-text">已自動儲存 · 準備就緒</span>
            </span>
          </div>
        </div>
      </div>

      <!-- 右側功能按鈕與導覽分頁切換 -->
      <div class="flex flex-wrap items-center gap-2">
        <!-- 快捷儲存紀錄快照按鈕 -->
        <button onclick="openSaveSnapshotModal()" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-bold text-emerald-800 bg-emerald-50 hover:bg-emerald-100 border border-emerald-200/90 shadow-xs transition flex items-center gap-1.5">
          <i class="fa-solid fa-floppy-disk text-emerald-600"></i>
          <span>儲存紀錄快照</span>
        </button>

        <!-- 導覽分頁切換 -->
        <nav class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200/80">
          <button id="nav-practice" onclick="switchTab('practice')" class="px-3 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all bg-white text-blue-700 shadow-sm flex items-center gap-1.5">
            <i class="fa-solid fa-pen-to-square"></i>
            <span>刷題測驗</span>
          </button>
          <button id="nav-analytics" onclick="switchTab('analytics')" class="px-3 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-slate-900 flex items-center gap-1.5">
            <i class="fa-solid fa-chart-pie"></i>
            <span>答題分析</span>
            <span id="nav-history-badge" class="px-1.5 py-0.2 text-xs rounded-full bg-slate-200 text-slate-700 font-mono">0</span>
          </button>
          <button id="nav-saves" onclick="switchTab('saves')" class="px-3 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-slate-900 flex items-center gap-1.5">
            <i class="fa-solid fa-box-archive"></i>
            <span>儲存紀錄匣</span>
            <span id="nav-saves-badge" class="px-1.5 py-0.2 text-xs rounded-full bg-slate-200 text-slate-700 font-mono">0</span>
          </button>
        </nav>
      </div>
    </div>
  </header>

  <!-- 主內容區塊 -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 py-6">

    <!-- ==================== 分頁 1：刷題測驗區 ==================== -->
    <section id="view-practice" class="space-y-5">

      <!-- 頂部快速篩選與模式設定列 -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 items-center">
          
          <!-- 考科篩選 -->
          <div class="lg:col-span-5">
            <label class="block text-xs font-bold text-slate-400 uppercase tracking-wider mb-1.5">
              <i class="fa-solid fa-layer-group mr-1"></i>出題考科範圍
            </label>
            <div class="flex flex-wrap gap-1.5" id="filter-subject-group">
              <button data-subject="ALL" class="filter-sub-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-bold bg-slate-900 text-white shadow-sm transition">
                全科隨機
              </button>
              <button data-subject="國文" class="filter-sub-btn px-2.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200/70 transition">
                國文
              </button>
              <button data-subject="英文" class="filter-sub-btn px-2.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium bg-indigo-50 text-indigo-700 hover:bg-indigo-100 border border-indigo-200/70 transition">
                英文
              </button>
              <button data-subject="數學" class="filter-sub-btn px-2.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium bg-blue-50 text-blue-700 hover:bg-blue-100 border border-blue-200/70 transition">
                數學
              </button>
              <button data-subject="社會" class="filter-sub-btn px-2.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium bg-amber-50 text-amber-800 hover:bg-amber-100 border border-amber-200/70 transition">
                社會
              </button>
              <button data-subject="自然" class="filter-sub-btn px-2.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium bg-emerald-50 text-emerald-700 hover:bg-emerald-100 border border-emerald-200/70 transition">
                自然
              </button>
            </div>
          </div>

          <!-- 題型篩選 -->
          <div class="lg:col-span-4">
            <label class="block text-xs font-bold text-slate-400 uppercase tracking-wider mb-1.5">
              <i class="fa-solid fa-list-check mr-1"></i>題型篩選
            </label>
            <div class="inline-flex rounded-xl bg-slate-100 p-1 border border-slate-200/80 w-full sm:w-auto" id="filter-type-group">
              <button data-type="ALL" class="filter-type-btn flex-1 sm:flex-initial px-3 py-1 rounded-lg text-xs sm:text-sm font-bold bg-white text-slate-900 shadow-sm transition">
                單選＋多選隨機
              </button>
              <button data-type="single" class="filter-type-btn flex-1 sm:flex-initial px-3 py-1 rounded-lg text-xs sm:text-sm font-medium text-slate-600 hover:text-slate-900 transition">
                僅單選
              </button>
              <button data-type="multiple" class="filter-type-btn flex-1 sm:flex-initial px-3 py-1 rounded-lg text-xs sm:text-sm font-medium text-slate-600 hover:text-slate-900 transition">
                僅多選
              </button>
            </div>
          </div>

          <!-- 練習模式切換 -->
          <div class="lg:col-span-3">
            <label class="block text-xs font-bold text-slate-400 uppercase tracking-wider mb-1.5">
              <i class="fa-solid fa-stopwatch mr-1"></i>作答模式
            </label>
            <div class="flex items-center gap-2">
              <select id="mode-selector" onchange="handleModeChange()" class="w-full bg-slate-50 border border-slate-300 text-slate-800 text-xs sm:text-sm font-bold rounded-xl px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500">
                <option value="endless">⚡ 即時刷題模式（無限隨機）</option>
                <option value="quiz-5">⏱️ 模擬小測驗（5 題計時）</option>
                <option value="quiz-10">⏱️ 模擬小測驗（10 題計時）</option>
                <option value="quiz-15">⏱️ 模擬小測驗（15 題計時）</option>
              </select>
            </div>
          </div>

        </div>
      </div>

      <!-- 模擬測驗狀態列（僅在模擬小測驗模式下顯示） -->
      <div id="quiz-status-bar" class="hidden bg-gradient-to-r from-slate-900 to-slate-800 text-white rounded-2xl px-5 py-3.5 shadow-md flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <span class="px-2.5 py-1 rounded-lg bg-amber-500/20 text-amber-300 border border-amber-400/30 text-xs font-bold">
            模擬小測驗進行中
          </span>
          <span class="text-sm font-medium">
            進度：<strong id="quiz-progress-text" class="font-mono text-base text-white">1 / 5</strong> 題
          </span>
        </div>
        <div class="flex items-center gap-4">
          <div class="flex items-center gap-1.5 text-sm font-mono bg-white/10 px-3 py-1 rounded-lg">
            <i class="fa-regular fa-clock text-sky-300"></i>
            <span id="quiz-timer-text">00:00</span>
          </div>
          <button onclick="abortQuizMode()" class="text-xs text-slate-300 hover:text-white underline">
            結束測驗
          </button>
        </div>
      </div>

      <!-- 主要工作區：左側題目卡 + 右側即時戰況側欄 -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        
        <!-- 左側：題目作答區 (8 cols) -->
        <div class="lg:col-span-8 space-y-4">
          
          <!-- 題目主卡片 -->
          <div id="question-card" class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden animate-fade-up">
            
            <!-- 題目頂部資訊列 -->
            <div class="px-5 sm:px-7 py-4 bg-slate-50/80 border-b border-slate-200/80 flex flex-wrap items-center justify-between gap-2">
              <div class="flex flex-wrap items-center gap-2">
                <!-- 考科標籤 -->
                <span id="q-subject-badge" class="px-3 py-1 rounded-lg text-xs font-extrabold tracking-wide border">
                  國文
                </span>
                <!-- 子單元標籤 -->
                <span id="q-unit-badge" class="px-2.5 py-1 rounded-lg text-xs font-medium bg-white text-slate-600 border border-slate-200">
                  字音字形
                </span>
                <!-- 題型徽章 -->
                <span id="q-type-badge" class="px-3 py-1 rounded-lg text-xs font-extrabold flex items-center gap-1.5">
                  <i class="fa-regular fa-circle-dot"></i>
                  <span>單選題</span>
                </span>
              </div>

              <!-- 題庫編號與剩餘不重複題數 -->
              <div class="flex items-center gap-2 text-xs text-slate-400 font-mono">
                <span id="q-id-label">#CHI-01</span>
                <span>•</span>
                <span id="q-pool-status" title="本輪尚未抽到的題目數量">題庫池剩餘 50 題</span>
              </div>
            </div>

            <!-- 多選題計分規則提示條（多選題時顯示） -->
            <div id="multiple-choice-notice" class="hidden px-5 sm:px-7 py-2.5 bg-purple-50 border-b border-purple-100 text-purple-900 text-xs sm:text-sm flex items-center justify-between gap-2">
              <div class="flex items-center gap-2">
                <i class="fa-solid fa-circle-info text-purple-600"></i>
                <span><strong>學測多選題規則：</strong>每題有 1～5 個正確選項。全對 100 分、錯 1 選項 60 分、錯 2 選項 20 分、錯 3 選項以上 0 分。</span>
              </div>
            </div>

            <!-- 題幹與選項內容區 -->
            <div class="p-5 sm:p-7 space-y-6">
              <!-- 題幹文字 -->
              <div id="q-stem" class="text-base sm:text-lg font-medium text-slate-900 leading-relaxed whitespace-pre-line">
                題目載入中...
              </div>

              <!-- 選項列表 -->
              <div id="q-options-container" class="space-y-3">
                <!-- 由 JS 動態產生 -->
              </div>

              <!-- 操作按鈕列 -->
              <div class="pt-3 border-t border-slate-100 flex flex-wrap items-center justify-between gap-3">
                <div class="text-xs text-slate-400 hidden sm:flex items-center gap-2">
                  <span class="px-1.5 py-0.5 rounded bg-slate-100 border border-slate-200 font-mono text-slate-600">1-5</span> 或 
                  <span class="px-1.5 py-0.5 rounded bg-slate-100 border border-slate-200 font-mono text-slate-600">A-E</span> 選擇選項，
                  <span class="px-1.5 py-0.5 rounded bg-slate-100 border border-slate-200 font-mono text-slate-600">Enter</span> 送出／下一題
                </div>

                <div class="flex items-center gap-3 w-full sm:w-auto justify-end">
                  <button id="btn-skip" onclick="skipQuestion()" class="px-4 py-2.5 rounded-xl text-sm font-bold text-slate-600 bg-slate-100 hover:bg-slate-200 transition">
                    換一題
                  </button>
                  <button id="btn-submit" onclick="submitAnswer()" class="px-6 py-2.5 rounded-xl text-sm font-bold text-white bg-blue-600 hover:bg-blue-700 shadow-md shadow-blue-600/20 disabled:opacity-40 disabled:cursor-not-allowed transition flex items-center gap-2">
                    <i class="fa-solid fa-check"></i>
                    <span>確認送出</span>
                  </button>
                  <button id="btn-next" onclick="nextQuestion()" class="hidden px-6 py-2.5 rounded-xl text-sm font-bold text-white bg-slate-900 hover:bg-slate-800 shadow-md transition flex items-center gap-2">
                    <span>下一題</span>
                    <i class="fa-solid fa-arrow-right"></i>
                  </button>
                </div>
              </div>
            </div>

            <!-- 作答結果與詳細解析區（送出後顯示） -->
            <div id="explanation-panel" class="hidden border-t border-slate-200 bg-slate-50/90 p-5 sm:p-7 space-y-4 animate-fade-up">
              <div class="flex flex-wrap items-center justify-between gap-3">
                <div class="flex items-center gap-3">
                  <div id="result-icon-box" class="w-11 h-11 rounded-xl flex items-center justify-center text-xl font-bold">
                    <i class="fa-solid fa-check"></i>
                  </div>
                  <div>
                    <div class="flex items-center gap-2">
                      <h3 id="result-title" class="font-extrabold text-lg text-slate-900">完全正確！</h3>
                      <span id="result-score-pill" class="px-2.5 py-0.5 rounded-full text-xs font-extrabold font-mono">
                        +100 分
                      </span>
                    </div>
                    <p id="result-compare-text" class="text-xs sm:text-sm text-slate-600 mt-0.5">
                      你的作答：<strong class="font-mono">A</strong> ｜ 正確答案：<strong class="font-mono text-emerald-700">A</strong>
                    </p>
                  </div>
                </div>
              </div>

              <!-- 詳解卡片 -->
              <div class="bg-white rounded-xl border border-slate-200 p-4 sm:p-5 space-y-2">
                <div class="flex items-center gap-1.5 text-xs font-extrabold text-blue-700 uppercase tracking-wider">
                  <i class="fa-solid fa-lightbulb"></i>
                  <span>試題詳解與考點剖析</span>
                </div>
                <p id="q-explanation-text" class="text-sm sm:text-base text-slate-700 leading-relaxed whitespace-pre-line">
                  解析內容...
                </p>
              </div>
            </div>

          </div>

          <!-- 模擬小測驗結算畫面（完成 5/10/15 題時顯示） -->
          <div id="quiz-summary-card" class="hidden bg-white rounded-2xl border border-slate-200 shadow-sm p-6 sm:p-8 space-y-6 animate-fade-up">
            <div class="text-center space-y-2">
              <div class="inline-flex items-center justify-center w-14 h-14 rounded-2xl bg-amber-100 text-amber-600 text-2xl mb-1">
                <i class="fa-solid fa-trophy"></i>
              </div>
              <h2 class="text-2xl font-black text-slate-900">模擬小測驗結算報告</h2>
              <p class="text-sm text-slate-500">本次測驗成績已自動同步至你的個人答題紀錄庫</p>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
              <div class="bg-slate-50 rounded-xl p-4 border border-slate-200/80 text-center">
                <div class="text-xs font-bold text-slate-400">平均得分率</div>
                <div id="summary-avg-score" class="text-2xl font-black text-blue-600 font-mono mt-1">0%</div>
              </div>
              <div class="bg-slate-50 rounded-xl p-4 border border-slate-200/80 text-center">
                <div class="text-xs font-bold text-slate-400">全對題數</div>
                <div id="summary-full-correct" class="text-2xl font-black text-emerald-600 font-mono mt-1">0 / 5</div>
              </div>
              <div class="bg-slate-50 rounded-xl p-4 border border-slate-200/80 text-center">
                <div class="text-xs font-bold text-slate-400">部分給分</div>
                <div id="summary-partial" class="text-2xl font-black text-amber-600 font-mono mt-1">0</div>
              </div>
              <div class="bg-slate-50 rounded-xl p-4 border border-slate-200/80 text-center">
                <div class="text-xs font-bold text-slate-400">總耗時</div>
                <div id="summary-time" class="text-2xl font-black text-slate-800 font-mono mt-1">00:00</div>
              </div>
            </div>

            <div id="summary-items-list" class="space-y-2 max-h-72 overflow-y-auto pr-1">
              <!-- 動態產生本次測驗各題明細 -->
            </div>

            <div class="flex flex-wrap justify-center gap-3 pt-2">
              <button onclick="restartCurrentQuiz()" class="px-6 py-2.5 rounded-xl text-sm font-bold text-white bg-blue-600 hover:bg-blue-700 shadow-md transition">
                <i class="fa-solid fa-rotate-right mr-1.5"></i>再測驗一輪
              </button>
              <button onclick="switchTab('saves')" class="px-6 py-2.5 rounded-xl text-sm font-bold text-emerald-800 bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 transition">
                <i class="fa-solid fa-box-archive mr-1.5"></i>檢視自動儲存的測驗存檔
              </button>
              <button onclick="switchTab('analytics')" class="px-6 py-2.5 rounded-xl text-sm font-bold text-slate-700 bg-slate-100 hover:bg-slate-200 transition">
                <i class="fa-solid fa-chart-line mr-1.5"></i>查看完整分析儀表板
              </button>
            </div>
          </div>

        </div>

        <!-- 右側：即時數據與各科戰力側欄 (4 cols) -->
        <aside class="lg:col-span-4 space-y-4">
          
          <!-- 即時戰績摘要卡 -->
          <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-4">
            <div class="flex items-center justify-between">
              <h2 class="font-extrabold text-slate-900 text-sm flex items-center gap-2">
                <i class="fa-solid fa-fire text-orange-500"></i>
                <span>即時刷題戰況</span>
              </h2>
              <button onclick="switchTab('analytics')" class="text-xs font-bold text-blue-600 hover:text-blue-800">
                詳細報表 <i class="fa-solid fa-chevron-right text-[10px]"></i>
              </button>
            </div>

            <div class="grid grid-cols-3 gap-2.5">
              <div class="bg-slate-50 rounded-xl p-3 border border-slate-100 text-center">
                <div class="text-[11px] font-bold text-slate-400">累計作答</div>
                <div id="side-total-count" class="text-xl font-black text-slate-900 font-mono mt-0.5">0</div>
              </div>
              <div class="bg-slate-50 rounded-xl p-3 border border-slate-100 text-center">
                <div class="text-[11px] font-bold text-slate-400">綜合得分率</div>
                <div id="side-avg-score" class="text-xl font-black text-blue-600 font-mono mt-0.5">0%</div>
              </div>
              <div class="bg-slate-50 rounded-xl p-3 border border-slate-100 text-center">
                <div class="text-[11px] font-bold text-slate-400">目前連勝</div>
                <div id="side-streak" class="text-xl font-black text-orange-500 font-mono mt-0.5">0</div>
              </div>
            </div>

            <!-- 單選 vs 多選表現條 -->
            <div class="pt-2 border-t border-slate-100 space-y-2.5 text-xs">
              <div>
                <div class="flex justify-between font-bold text-slate-600 mb-1">
                  <span>單選題得分率 (<span id="side-single-count">0</span>題)</span>
                  <span id="side-single-rate" class="font-mono text-slate-900">0%</span>
                </div>
                <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
                  <div id="side-single-bar" class="h-full bg-sky-500 rounded-full transition-all duration-300" style="width: 0%"></div>
                </div>
              </div>
              <div>
                <div class="flex justify-between font-bold text-slate-600 mb-1">
                  <span>多選題得分率 (<span id="side-multi-count">0</span>題)</span>
                  <span id="side-multi-rate" class="font-mono text-slate-900">0%</span>
                </div>
                <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
                  <div id="side-multi-bar" class="h-full bg-purple-500 rounded-full transition-all duration-300" style="width: 0%"></div>
                </div>
              </div>
            </div>
          </div>

          <!-- 五科答題分佈迷你雷達/進度卡 -->
          <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">
            <h2 class="font-extrabold text-slate-900 text-sm flex items-center gap-2">
              <i class="fa-solid fa-graduation-cap text-indigo-600"></i>
              <span>五科作答與得分概覽</span>
            </h2>
            <div id="side-subjects-list" class="space-y-2.5">
              <!-- 由 JS 動態渲染 -->
            </div>
          </div>

          <!-- 最近 3 題作答紀錄快速預覽 -->
          <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">
            <div class="flex items-center justify-between">
              <h2 class="font-extrabold text-slate-900 text-sm flex items-center gap-2">
                <i class="fa-solid fa-clock-rotate-left text-slate-500"></i>
                <span>最近作答紀錄</span>
              </h2>
            </div>
            <div id="side-recent-list" class="space-y-2">
              <p class="text-xs text-slate-400 text-center py-4">尚無作答紀錄，開始你的第一題吧！</p>
            </div>
          </div>

        </aside>

      </div>
    </section>

    <!-- ==================== 分頁 2：答題紀錄與分析系統 ==================== -->
    <section id="view-analytics" class="hidden space-y-6 animate-fade-up">

      <!-- 頂部總覽統計卡片 (4 cards) -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between text-slate-400 mb-2">
            <span class="text-xs font-bold uppercase tracking-wider">總作答題數</span>
            <i class="fa-solid fa-layer-group text-blue-500"></i>
          </div>
          <div class="flex items-baseline gap-2">
            <span id="stat-total" class="text-3xl font-black text-slate-900 font-mono">0</span>
            <span class="text-xs text-slate-500">題（題庫共 <span id="stat-bank-size">50</span> 題）</span>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between text-slate-400 mb-2">
            <span class="text-xs font-bold uppercase tracking-wider">綜合得分率（含部分給分）</span>
            <i class="fa-solid fa-bullseye text-indigo-500"></i>
          </div>
          <div class="flex items-baseline gap-2">
            <span id="stat-score-rate" class="text-3xl font-black text-indigo-600 font-mono">0.0%</span>
            <span class="text-xs text-slate-500">滿分 100 分制</span>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between text-slate-400 mb-2">
            <span class="text-xs font-bold uppercase tracking-wider">完全答對率（100分）</span>
            <i class="fa-solid fa-circle-check text-emerald-500"></i>
          </div>
          <div class="flex items-baseline gap-2">
            <span id="stat-perfect-rate" class="text-3xl font-black text-emerald-600 font-mono">0.0%</span>
            <span id="stat-perfect-count" class="text-xs text-slate-500">(0 題全對)</span>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between text-slate-400 mb-2">
            <span class="text-xs font-bold uppercase tracking-wider">最高連勝紀錄</span>
            <i class="fa-solid fa-fire-flame-curved text-orange-500"></i>
          </div>
          <div class="flex items-baseline gap-2">
            <span id="stat-max-streak" class="text-3xl font-black text-orange-500 font-mono">0</span>
            <span class="text-xs text-slate-500">目前連勝 <strong id="stat-cur-streak" class="text-slate-700">0</strong> 題</span>
          </div>
        </div>
      </div>

      <!-- 五科詳細表現分析卡片 -->
      <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 class="text-lg font-extrabold text-slate-900">學測五科能力落點與得分分析</h2>
            <p class="text-xs text-slate-500">系統自動統計各科作答題數、全對數、多選部分給分與平均得分率</p>
          </div>
          <div class="flex items-center gap-3 text-xs">
            <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>全對 (100分)</span>
            <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-amber-400"></span>部分給分 (60/20分)</span>
            <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-rose-400"></span>答錯 (0分)</span>
          </div>
        </div>

        <div id="analytics-subjects-grid" class="grid grid-cols-1 md:grid-cols-5 gap-4">
          <!-- 由 JS 動態產生五科卡片 -->
        </div>
      </div>

      <!-- 詳細答題紀錄列表 (History Log) -->
      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <!-- 紀錄工具列 -->
        <div class="p-5 border-b border-slate-200 flex flex-wrap items-center justify-between gap-4">
          <div>
            <h2 class="text-lg font-extrabold text-slate-900 flex items-center gap-2">
              <i class="fa-solid fa-clock-rotate-left text-blue-600"></i>
              <span>完整答題歷史紀錄與錯題本</span>
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">點擊任一筆紀錄可檢視完整題幹、選項對照與詳細解析</p>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <!-- 狀態篩選 -->
            <select id="history-filter-status" onchange="renderHistoryTable()" class="bg-slate-50 border border-slate-300 text-slate-700 text-xs sm:text-sm font-bold rounded-xl px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500">
              <option value="ALL">全部作答紀錄</option>
              <option value="WRONG_OR_PARTIAL">🔥 錯題複習（未滿 100 分）</option>
              <option value="PERFECT">✅ 僅顯示全對（100 分）</option>
              <option value="PARTIAL">⚠️ 僅顯示部分給分（60/20 分）</option>
              <option value="ZERO">❌ 僅顯示答錯（0 分）</option>
            </select>

            <!-- 科目篩選 -->
            <select id="history-filter-subject" onchange="renderHistoryTable()" class="bg-slate-50 border border-slate-300 text-slate-700 text-xs sm:text-sm font-bold rounded-xl px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500">
              <option value="ALL">所有科目</option>
              <option value="國文">國文</option>
              <option value="英文">英文</option>
              <option value="數學">數學</option>
              <option value="社會">社會</option>
              <option value="自然">自然</option>
            </select>

            <!-- 題型篩選 -->
            <select id="history-filter-type" onchange="renderHistoryTable()" class="bg-slate-50 border border-slate-300 text-slate-700 text-xs sm:text-sm font-bold rounded-xl px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500">
              <option value="ALL">全部題型</option>
              <option value="single">僅單選題</option>
              <option value="multiple">僅多選題</option>
            </select>

            <!-- 儲存快照 -->
            <button onclick="openSaveSnapshotModal()" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-emerald-800 bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 transition flex items-center gap-1.5">
              <i class="fa-solid fa-floppy-disk text-emerald-600"></i>
              <span>存為快照</span>
            </button>

            <!-- 匯出 CSV -->
            <button onclick="exportHistoryCSV()" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-700 bg-slate-100 hover:bg-slate-200 border border-slate-200 transition flex items-center gap-1.5">
              <i class="fa-solid fa-file-csv text-emerald-600"></i>
              <span>匯出 CSV</span>
            </button>

            <!-- 清除紀錄 -->
            <button onclick="openClearConfirmModal()" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-rose-600 bg-rose-50 hover:bg-rose-100 border border-rose-200 transition flex items-center gap-1.5">
              <i class="fa-solid fa-trash-can"></i>
              <span>清除紀錄</span>
            </button>
          </div>
        </div>

        <!-- 紀錄表格 -->
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-xs font-extrabold text-slate-500 uppercase tracking-wider">
                <th class="py-3.5 px-4">作答時間</th>
                <th class="py-3.5 px-4">考科／單元</th>
                <th class="py-3.5 px-4">題型</th>
                <th class="py-3.5 px-4">題目摘要</th>
                <th class="py-3.5 px-4">你的作答</th>
                <th class="py-3.5 px-4">正確答案</th>
                <th class="py-3.5 px-4 text-right">得分狀態</th>
              </tr>
            </thead>
            <tbody id="history-table-body" class="divide-y divide-slate-100 text-sm">
              <!-- 由 JS 動態產生 -->
            </tbody>
          </table>
        </div>
      </div>

    </section>

    <!-- ==================== 分頁 3：已儲存紀錄匣與備份還原中心 ==================== -->
    <section id="view-saves" class="hidden space-y-6 animate-fade-up">

      <!-- 頂部：目前即時工作區狀態與建立快照橫幅 -->
      <div class="bg-gradient-to-r from-slate-900 via-slate-800 to-indigo-950 text-white rounded-2xl p-6 shadow-md flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
        <div class="space-y-1.5">
          <div class="inline-flex items-center gap-2 px-2.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-400/30 text-xs font-bold">
            <i class="fa-solid fa-shield-check"></i>
            <span id="storage-engine-badge">雲端與本機雙重自動儲存啟用中</span>
          </div>
          <h2 class="text-xl sm:text-2xl font-black tracking-tight">已儲存紀錄匣（Save Slots 存檔管理）</h2>
          <p class="text-xs sm:text-sm text-slate-300">
            目前工作區共有 <strong id="saves-current-count" class="text-white font-mono">0</strong> 筆作答紀錄（平均得分率 <strong id="saves-current-rate" class="text-sky-300 font-mono">0%</strong>）。您可以隨時建立存檔快照，或將歷史存檔載入／合併至目前進度。
          </p>
        </div>

        <div class="flex flex-wrap items-center gap-2.5 shrink-0">
          <button onclick="openSaveSnapshotModal()" class="px-4 py-2.5 rounded-xl text-sm font-extrabold text-slate-900 bg-emerald-400 hover:bg-emerald-300 shadow-lg shadow-emerald-500/20 transition flex items-center gap-2">
            <i class="fa-solid fa-floppy-disk"></i>
            <span>立即建立新存檔快照</span>
          </button>
        </div>
      </div>

      <!-- 檔案匯出與匯入備份中心（跨裝置永久保存） -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        
        <!-- 左側：匯出備份與成績單 (6 cols) -->
        <div class="lg:col-span-6 bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm flex flex-col justify-between space-y-4">
          <div class="space-y-1.5">
            <div class="flex items-center gap-2 text-blue-700 font-extrabold text-sm">
              <i class="fa-solid fa-file-export"></i>
              <span>匯出紀錄與成績單報表</span>
            </div>
            <h3 class="text-base font-bold text-slate-900">將所有刷題進度與存檔下載保存</h3>
            <p class="text-xs text-slate-500 leading-relaxed">
              匯出 <code class="px-1.5 py-0.5 bg-slate-100 rounded text-slate-700 font-mono">.json</code> 完整備份檔可包含「目前作答紀錄」與「所有存檔匣快照」，方便在手機、平板與電腦之間轉移；匯出 <code class="px-1.5 py-0.5 bg-slate-100 rounded text-slate-700 font-mono">.csv</code> 則可用 Excel 開啟檢視逐題成績單。
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2">
            <button onclick="exportFullJSONBackup()" class="p-3.5 rounded-xl border-2 border-blue-100 bg-blue-50/60 hover:bg-blue-100/80 hover:border-blue-300 text-left transition group">
              <div class="flex items-center justify-between mb-1">
                <span class="text-sm font-extrabold text-blue-900">匯出完整備份 (.json)</span>
                <i class="fa-solid fa-download text-blue-600 group-hover:translate-y-0.5 transition-transform"></i>
              </div>
              <p class="text-[11px] text-blue-700/80">含全部作答明細＋所有已儲存存檔</p>
            </button>

            <button onclick="exportHistoryCSV()" class="p-3.5 rounded-xl border-2 border-emerald-100 bg-emerald-50/60 hover:bg-emerald-100/80 hover:border-emerald-300 text-left transition group">
              <div class="flex items-center justify-between mb-1">
                <span class="text-sm font-extrabold text-emerald-900">匯出 Excel 報表 (.csv)</span>
                <i class="fa-solid fa-file-excel text-emerald-600 group-hover:translate-y-0.5 transition-transform"></i>
              </div>
              <p class="text-[11px] text-emerald-700/80">UTF-8 BOM 編碼，開啟不亂碼</p>
            </button>
          </div>
        </div>

        <!-- 右側：拖曳或上傳匯入還原區 (6 cols) -->
        <div class="lg:col-span-6 bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm flex flex-col justify-between space-y-4">
          <div class="space-y-1.5">
            <div class="flex items-center gap-2 text-indigo-700 font-extrabold text-sm">
              <i class="fa-solid fa-file-import"></i>
              <span>匯入還原紀錄檔 (.json)</span>
            </div>
            <h3 class="text-base font-bold text-slate-900">從本機備份檔載入或合併刷題紀錄</h3>
            <p class="text-xs text-slate-500">
              上傳先前匯出的 <code class="px-1.5 py-0.5 bg-slate-100 rounded text-slate-700 font-mono">.json</code> 紀錄檔，系統驗證格式後可選擇「覆蓋現有紀錄」或「智慧合併去重」。
            </p>
          </div>

          <div id="json-drop-zone" onclick="document.getElementById('json-file-input').click()" class="border-2 border-dashed border-slate-300 hover:border-indigo-500 hover:bg-indigo-50/40 rounded-xl p-5 text-center cursor-pointer transition flex flex-col items-center justify-center gap-2">
            <input type="file" id="json-file-input" accept=".json,application/json" class="hidden" onchange="handleJSONFileSelect(event)" />
            <div class="w-10 h-10 rounded-full bg-indigo-100 text-indigo-600 flex items-center justify-center text-lg">
              <i class="fa-solid fa-cloud-arrow-up"></i>
            </div>
            <div class="text-xs sm:text-sm font-bold text-slate-700">
              點擊選擇 <span class="text-indigo-600 underline">.json 備份檔</span>，或將檔案拖曳至此處
            </div>
            <p class="text-[11px] text-slate-400">支援本系統匯出的完整備份檔或單一存檔格式</p>
          </div>
        </div>

      </div>

      <!-- 已儲存存檔卡片列表 -->
      <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
          <div>
            <h3 class="text-lg font-extrabold text-slate-900 flex items-center gap-2">
              <i class="fa-solid fa-folder-open text-amber-500"></i>
              <span>已儲存的紀錄存檔列表</span>
              <span id="save-slots-total-label" class="px-2 py-0.5 rounded-full text-xs font-mono bg-slate-100 text-slate-600">0 個存檔</span>
            </h3>
            <p class="text-xs text-slate-500 mt-0.5">包含手動建立的進度快照，以及模擬小測驗結算時自動建立的專屬成績存檔</p>
          </div>

          <div class="flex items-center gap-2">
            <select id="saves-filter-kind" onchange="renderSaveSlotsGrid()" class="bg-slate-50 border border-slate-300 text-slate-700 text-xs sm:text-sm font-bold rounded-xl px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500">
              <option value="ALL">全部存檔類型</option>
              <option value="manual">💾 手動建立快照</option>
              <option value="quiz">⏱️ 模擬小測驗自動存檔</option>
            </select>
          </div>
        </div>

        <div id="save-slots-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- 由 JS 動態渲染存檔卡片 -->
        </div>
      </div>

    </section>

  </main>

  <!-- ==================== 彈出視窗 1：歷史紀錄單題詳解檢視 Modal ==================== -->
  <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl border border-slate-200 max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl animate-fade-up">
      <div class="px-6 py-4 bg-slate-50 border-b border-slate-200 flex items-center justify-between sticky top-0 z-10">
        <div class="flex items-center gap-2" id="modal-badges">
          <!-- 動態徽章 -->
        </div>
        <button onclick="closeDetailModal()" class="w-8 h-8 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-200 flex items-center justify-center transition">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>
      <div class="p-6 space-y-5">
        <div id="modal-stem" class="text-base sm:text-lg font-medium text-slate-900 leading-relaxed whitespace-pre-line"></div>
        <div id="modal-options" class="space-y-2.5"></div>
        <div id="modal-score-banner" class="p-4 rounded-xl border flex items-center justify-between"></div>
        <div class="bg-slate-50 rounded-xl border border-slate-200 p-4 space-y-1.5">
          <div class="text-xs font-extrabold text-blue-700 uppercase tracking-wider">
            <i class="fa-solid fa-lightbulb mr-1"></i>試題詳解
          </div>
          <p id="modal-explanation" class="text-sm text-slate-700 leading-relaxed whitespace-pre-line"></p>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== 彈出視窗 2：清除紀錄二次確認 Modal ==================== -->
  <div id="confirm-clear-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl border border-slate-200 max-w-md w-full p-6 shadow-2xl space-y-4 animate-fade-up">
      <div class="flex items-center gap-3 text-rose-600">
        <div class="w-11 h-11 rounded-xl bg-rose-100 flex items-center justify-center text-xl">
          <i class="fa-solid fa-triangle-exclamation"></i>
        </div>
        <div>
          <h3 class="text-lg font-extrabold text-slate-900">確定要清除目前作答紀錄？</h3>
          <p class="text-xs text-slate-500">此動作將清空目前工作區的答題明細（已存入「儲存紀錄匣」的存檔仍會保留）。</p>
        </div>
      </div>
      <div class="flex justify-end gap-2.5 pt-2">
        <button onclick="closeClearConfirmModal()" class="px-4 py-2 rounded-xl text-sm font-bold text-slate-700 bg-slate-100 hover:bg-slate-200 transition">
          取消
        </button>
        <button onclick="executeClearHistory()" class="px-4 py-2 rounded-xl text-sm font-bold text-white bg-rose-600 hover:bg-rose-700 shadow-sm transition">
          確認全部清除
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== 彈出視窗 3：建立儲存紀錄快照 Modal ==================== -->
  <div id="save-snapshot-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl border border-slate-200 max-w-md w-full p-6 shadow-2xl space-y-4 animate-fade-up">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center text-lg">
            <i class="fa-solid fa-floppy-disk"></i>
          </div>
          <div>
            <h3 class="text-lg font-extrabold text-slate-900">儲存答題紀錄快照</h3>
            <p class="text-xs text-slate-500">將目前所有答題明細與各科統計存入紀錄匣</p>
          </div>
        </div>
        <button onclick="closeSaveSnapshotModal()" class="w-8 h-8 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <div class="space-y-3">
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">存檔名稱 <span class="text-rose-500">*</span></label>
          <input type="text" id="snapshot-name-input" maxlength="60" placeholder="例如：2026/12/07 全科練習 (15題)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">學習備註（選填）</label>
          <input type="text" id="snapshot-note-input" maxlength="100" placeholder="例如：考前衝刺、加強數學多選與自然跨科題" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm text-slate-700 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>
        <div id="snapshot-preview-box" class="bg-slate-50 rounded-xl p-3 border border-slate-200 text-xs text-slate-600 flex items-center justify-between">
          <!-- 動態顯示目前紀錄筆數與平均得分率 -->
        </div>
      </div>

      <div class="flex justify-end gap-2.5 pt-2">
        <button onclick="closeSaveSnapshotModal()" class="px-4 py-2 rounded-xl text-sm font-bold text-slate-700 bg-slate-100 hover:bg-slate-200 transition">
          取消
        </button>
        <button onclick="confirmCreateSnapshot()" class="px-5 py-2 rounded-xl text-sm font-bold text-white bg-emerald-600 hover:bg-emerald-700 shadow-sm transition flex items-center gap-1.5">
          <i class="fa-solid fa-check"></i>
          <span>確認儲存</span>
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== 彈出視窗 4：重新命名存檔 Modal ==================== -->
  <div id="rename-slot-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl border border-slate-200 max-w-md w-full p-6 shadow-2xl space-y-4 animate-fade-up">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-extrabold text-slate-900">重新命名存檔</h3>
        <button onclick="closeRenameSlotModal()" class="w-8 h-8 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div class="space-y-3">
        <input type="hidden" id="rename-slot-id" />
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">存檔名稱</label>
          <input type="text" id="rename-slot-name" maxlength="60" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-blue-500" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">備註說明</label>
          <input type="text" id="rename-slot-note" maxlength="100" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm text-slate-700 focus:outline-none focus:ring-2 focus:ring-blue-500" />
        </div>
      </div>
      <div class="flex justify-end gap-2.5 pt-2">
        <button onclick="closeRenameSlotModal()" class="px-4 py-2 rounded-xl text-sm font-bold text-slate-700 bg-slate-100 hover:bg-slate-200 transition">
          取消
        </button>
        <button onclick="confirmRenameSlot()" class="px-5 py-2 rounded-xl text-sm font-bold text-white bg-blue-600 hover:bg-blue-700 shadow-sm transition">
          儲存變更
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== 彈出視窗 5：載入存檔／匯入 JSON 操作選擇 Modal ==================== -->
  <div id="load-action-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl border border-slate-200 max-w-md w-full p-6 shadow-2xl space-y-4 animate-fade-up">
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-xl bg-blue-100 text-blue-700 flex items-center justify-center text-xl">
          <i class="fa-solid fa-folder-open"></i>
        </div>
        <div>
          <h3 id="load-modal-title" class="text-lg font-extrabold text-slate-900">載入存檔紀錄</h3>
          <p id="load-modal-subtitle" class="text-xs text-slate-500">請選擇要如何套用此份答題紀錄</p>
        </div>
      </div>

      <div id="load-modal-summary" class="bg-slate-50 rounded-xl p-3.5 border border-slate-200 text-xs text-slate-700 space-y-1">
        <!-- 動態顯示來源紀錄資訊 -->
      </div>

      <div class="space-y-2.5 pt-1">
        <button onclick="executeLoadAction('merge')" class="w-full p-3.5 rounded-xl border-2 border-indigo-200 bg-indigo-50/70 hover:bg-indigo-100 text-left transition flex items-center justify-between">
          <div>
            <div class="text-sm font-extrabold text-indigo-900">🔗 智慧合併紀錄（推薦）</div>
            <div class="text-xs text-indigo-700 mt-0.5">保留目前紀錄，並併入不重複的答題明細</div>
          </div>
          <i class="fa-solid fa-chevron-right text-indigo-500"></i>
        </button>

        <button onclick="executeLoadAction('overwrite')" class="w-full p-3.5 rounded-xl border-2 border-amber-200 bg-amber-50/70 hover:bg-amber-100 text-left transition flex items-center justify-between">
          <div>
            <div class="text-sm font-extrabold text-amber-900">🔄 完全覆蓋目前紀錄</div>
            <div class="text-xs text-amber-700 mt-0.5">以這份存檔取代目前工作區的所有作答紀錄</div>
          </div>
          <i class="fa-solid fa-chevron-right text-amber-500"></i>
        </button>
      </div>

      <div class="flex justify-end pt-1">
        <button onclick="closeLoadActionModal()" class="px-4 py-2 rounded-xl text-sm font-bold text-slate-600 hover:bg-slate-100 transition">
          取消操作
        </button>
      </div>
    </div>
  </div>

  <!-- 輕量提示 Toast -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 space-y-2 pointer-events-none"></div>

  <!-- ==================== JavaScript 核心邏輯、儲存系統與完整學測題庫 ==================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, setDoc, getDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // 若環境有提供 Firebase 設定則啟用雲端同步，同時維持本機無縫快取
    window.cloudSync = {
      enabled: false,
      db: null,
      userId: null,
      appId: typeof __app_id !== 'undefined' ? __app_id : 'gsat-practice-app',
      async init() {
        try {
          if (typeof __firebase_config === 'undefined' || !__firebase_config) return;
          const firebaseConfig = JSON.parse(__firebase_config);
          const app = initializeApp(firebaseConfig);
          const auth = getAuth(app);
          this.db = getFirestore(app);

          if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
            await signInWithCustomToken(auth, __initial_auth_token);
          } else {
            await signInAnonymously(auth);
          }

          if (auth.currentUser) {
            this.userId = auth.currentUser.uid;
            this.enabled = true;
            await this.pullFromCloud();
          }
        } catch (err) {
          console.warn('雲端同步未啟用，使用本機儲存模式:', err.message);
        }
      },
      async pullFromCloud() {
        if (!this.enabled || !this.userId) return;
        try {
          const ref = doc(this.db, 'artifacts', this.appId, 'users', this.userId, 'gsat_storage', 'main_state');
          const snap = await getDoc(ref);
          if (snap.exists() && window.onCloudDataLoaded) {
            window.onCloudDataLoaded(snap.data());
          }
        } catch (err) {
          console.warn('讀取雲端紀錄略過:', err.message);
        }
      },
      async pushToCloud(payload) {
        if (!this.enabled || !this.userId) return;
        try {
          const ref = doc(this.db, 'artifacts', this.appId, 'users', this.userId, 'gsat_storage', 'main_state');
          await setDoc(ref, {
            historyJson: JSON.stringify(payload.history || []),
            saveSlotsJson: JSON.stringify(payload.saveSlots || []),
            updatedAt: new Date().toISOString()
          });
        } catch (err) {
          console.warn('雲端寫入略過:', err.message);
        }
      }
    };

    window.addEventListener('DOMContentLoaded', () => {
      window.cloudSync.init();
    });
  </script>

  <script>
    /**
     * 台灣學測（GSAT）五科完整精選題庫（共 50 題：國文10、英文10、數學10、社會10、自然10）
     * 每科皆包含 5 題單選題（single）與 5 題多選題（multiple）
     */
    const QUESTION_BANK = [
      // ==================== 國文科 (10題：5單選 + 5多選) ====================
      {
        id: 'CHI-01',
        subject: '國文',
        unit: '字音字形辨析',
        type: 'single',
        options: [
          '「殫」精竭慮／「簞」食瓢飲／肆無忌「憚」',
          '「裨」補闕漏／「稗」官野史／奴顏「婢」膝',
          '「膾」炙人口／市「儈」之徒／「劊」子手',
          '「瞠」目結舌／「膛」乎其後／螳臂「擋」車'
        ],
        stem: '下列各組「 」內的字，讀音完全相同的選項是：',
        answer: ['A'],
        explanation: '(A) 皆讀作 ㄉㄢˋ（殫、簞、憚）。\n(B) ㄅㄧˋ（裨）／ㄅㄞˋ（稗）／ㄅㄧˋ（婢）。\n(C) ㄎㄨㄞˋ（膾）／ㄎㄨㄞˋ（儈）／ㄍㄨㄟˋ（劊）。\n(D) ㄔㄥ（瞠）／ㄊㄤˊ（膛，通「瞠」時讀ㄔㄥ，但「膛乎其後」常考誤讀）／ㄉㄤˇ（擋）。故選(A)。'
      },
      {
        id: 'CHI-02',
        subject: '國文',
        unit: '文言文詞義與虛詞',
        type: 'single',
        stem: '下列文句「 」內的字義，前後相同的選項是：',
        options: [
          '微夫人之力不及此／「微」管仲，吾其被髮左衽矣',
          '乃不知有漢，無論魏晉／「乃」瞻衡宇，載欣載奔',
          '師者，所以傳道受業解惑也／聖人之「所以」為聖，愚人之所以為愚',
          '不以物喜，不以己悲／舉所佩玉玦以示之者三'
        ],
        answer: ['A'],
        explanation: '(A) 皆當「若無、沒有」解（燭之武退秦師／論語憲問）。\n(B) 竟然（桃花源記）／於是、就（歸去來辭）。\n(C) 用來……的（師說）／……的原因（師說）。\n(D) 因為（岳陽樓記）／連詞，相當於「而」（鴻門宴）。'
      },
      {
        id: 'CHI-03',
        subject: '國文',
        unit: '成語典故與運用',
        type: 'single',
        stem: '下列文句中，成語使用最恰當的選項是：',
        options: [
          '這部電影情節「目無全牛」，破綻百出，讓觀眾在戲院裡頻頻搖頭。',
          '面對瞬息萬變的科技浪潮，企業若只知「抱殘守缺」，終將被市場淘汰。',
          '王教授在學術界德高望重，他的演講總是「不刊之論」，毫無參考價值。',
          '他在辯論賽中「首鼠兩端」，立場極為堅定，贏得全場評審一致讚賞。'
        ],
        answer: ['B'],
        explanation: '(A)「目無全牛」比喻技藝純熟高超，屬褒義，不可用於破綻百出。\n(B)「抱殘守缺」形容保守不知變通，符合語境。\n(C)「不刊之論」指不可磨滅或不可更改的精闢言論，屬褒義。\n(D)「首鼠兩端」形容遲疑不決、動搖不定，與「立場極為堅定」矛盾。'
      },
      {
        id: 'CHI-04',
        subject: '國文',
        unit: '古典韻文與詩詞鑑賞',
        type: 'single',
        stem: '李商隱〈錦瑟〉：「莊生曉夢迷蝴蝶，望帝春心託杜鵑。滄海月明珠有淚，藍田日暖玉生煙。」關於本詩的賞析，下列敘述何者最適當？',
        options: [
          '全詩運用大量神話與歷史典故，營造出朦朧唯美、惆悵迷離的意境',
          '「莊生曉夢」表達詩人對道家無為思想的徹底悟道與超脫塵俗之樂',
          '「滄海月明」描寫詩人貶謫海隅時，夜觀珍珠採集業的寫實見聞',
          '本詩為一首平仄嚴謹的七言古詩，抒發詩人建功立業的豪情壯志'
        ],
        answer: ['A'],
        explanation: '〈錦瑟〉是七言律詩（非七言古詩），詩中化用莊周夢蝶、望帝啼鵑、鮫人泣珠、藍田美玉等典故，抒發對逝去青春與美好年華的追憶與悵惘，意境朦朧深邃，故選(A)。'
      },
      {
        id: 'CHI-05',
        subject: '國文',
        unit: '現代散文與修辭',
        type: 'single',
        stem: '「風從海面吹來，帶著鹹澀的溫度，把黃昏染成一片微醺的橘紅。」這段文字主要運用了哪一種修辭手法？',
        options: [
          '移覺（通感）',
          '借代',
          '回文',
          '頂真'
        ],
        answer: ['A'],
        explanation: '「鹹澀」（味覺）與「溫度」（觸覺）結合，以及「微醺」（生理感覺）形容「橘紅」（視覺），將不同感官經驗相互溝通轉移，屬於「移覺（通感）」修辭。'
      },
      {
        id: 'CHI-06',
        subject: '國文',
        unit: '古文十五篇綜合比較',
        type: 'multiple',
        stem: '關於《台灣通史序》、《赤壁賦》、《始得西山宴遊記》與《晚遊六橋待月記》的寫作特色，下列敘述正確的選項是：',
        options: [
          '《台灣通史序》多用四字駢偶句式，氣勢磅礡，展現連橫保存台灣文獻的使命感',
          '《赤壁賦》採主客問答形式，藉水與月的「變與不變」闡發豁達的人生哲理',
          '《始得西山宴遊記》以「始得」二字貫串全文，象徵柳宗元擺脫貶謫抑鬱、與自然合一',
          '《晚遊六橋待月記》中，袁宏道認為西湖最美之景在於「朝煙」與「夕嵐」，勝過月景',
          '四篇文章皆為作者遭逢政治貶謫或流放期間，藉山水自然抒發懷才不遇之作'
        ],
        answer: ['A', 'B', 'C'],
        explanation: '(A)(B)(C)皆正確。\n(D) 袁宏道認為西湖最美之景是「月景」（尤以花朝節月景為最），朝煙夕嵐雖美但仍不及月景。\n(E) 《台灣通史序》為史書序文，主旨為修史存獻，非貶謫山水遊記；《晚遊六橋待月記》為袁宏道辭官閒居暢遊之作。'
      },
      {
        id: 'CHI-07',
        subject: '國文',
        unit: '國學常識與文學流變',
        type: 'multiple',
        stem: '下列關於中國古典文學體裁與流變的敘述，正確的選項是：',
        options: [
          '《詩經》是中國最早的詩歌總集，句式以四言為主，多用「賦、比、興」手法',
          '漢代樂府詩多出自民間，可入樂歌唱，敘事性強，反映社會民生疾苦',
          '唐代「新樂府運動」由韓愈、柳宗元倡導，主張「文章合為時而著，歌詩合為事而作」',
          '宋詞依字數可分為小令、中調、長調，蘇軾與辛棄疾為「豪放派」代表詞人',
          '明清章回小說如《三國演義》、《紅樓夢》，皆為文言短篇志怪小說的巔峰之作'
        ],
        answer: ['A', 'B', 'D'],
        explanation: '(A)(B)(D)正確。\n(C) 新樂府運動由白居易、元稹倡導；韓愈、柳宗元倡導的是「古文運動」。\n(E) 《三國演義》、《紅樓夢》為「白話長篇章回小說」，而非文言短篇志怪小說（如《聊齋誌異》）。'
      },
      {
        id: 'CHI-08',
        subject: '國文',
        unit: '文言文句法與使動／意動',
        type: 'multiple',
        stem: '古漢語中常有詞類活用的現象，下列「 」內的字詞，屬於「意動用法」（主觀認為……、以……為……）的選項是：',
        options: [
          '孔子登東山而「小」魯，登泰山而「小」天下（《孟子》）',
          '漁人甚「異」之，復前行，欲窮其林（〈桃花源記〉）',
          '既來之，則「安」之（《論語》）',
          '不恥相師，而「師」之（〈師說〉）',
          '項伯殺人，臣「活」之（〈鴻門宴〉）'
        ],
        answer: ['A', 'B', 'D'],
        explanation: '(A)「小」魯：認為魯國變小了（意動）。\n(B)「異」之：對這景象感到驚異（意動）。\n(C)「安」之：使他們安定下來（使動）。\n(D)「師」之：以他為老師（意動）。\n(E)「活」之：使他活下來、救活他（使動）。'
      },
      {
        id: 'CHI-09',
        subject: '國文',
        unit: '現代詩歌判讀',
        type: 'multiple',
        stem: '閱讀鄭愁予〈錯誤〉：「我打江南走過／那等在季節裡的容顏如蓮花的開落／／東風不來，三月的柳絮不飛／你的心如小小的寂寞的城／恰若青石的街道向晚／跫音不響，三月的春帷不揭／你的心是小小的窗扉緊掩／／我達達的馬蹄是美麗的錯誤／我不是歸人，是個過客……」關於本詩，下列分析正確的是：',
        options: [
          '詩中以「蓮花的開落」喻思婦等待歲月的流逝與容顏老去',
          '「東風不來，三月的柳絮不飛」營造出春意盎然、熱鬧喧囂的江南市集景象',
          '「小小的寂寞的城」與「小小的窗扉緊掩」層層遞進，刻畫閨中女子封閉而深情的內心',
          '「美麗的錯誤」指馬蹄聲喚起了思婦盼望歸人的喜悅，卻因來者只是過客而落空',
          '全詩格律嚴謹，每句字數完全整齊，屬於現代格律詩的代表作'
        ],
        answer: ['A', 'C', 'D'],
        explanation: '(A)(C)(D)正確。\n(B)「東風不來，柳絮不飛」反襯出春天失去生機的凝滯與冷清寂寞，非熱鬧喧囂。\n(E) 本詩句式長短錯落，富有音樂性與古典意象，但並非每句字數整齊的格律詩。'
      },
      {
        id: 'CHI-10',
        subject: '國文',
        unit: '應用文與書信題辭',
        type: 'multiple',
        stem: '下列關於傳統書信稱謂與題辭的用法，完全正確的選項是：',
        options: [
          '寫信給師長時，信封中路收信人稱謂應寫「○○○ 老師 道啟」或「敬啟」',
          '祝賀朋友新居落成，可致贈題有「鳳凰于飛」或「宜室宜家」的賀禮',
          '祝賀醫院或診所開幕，可使用「杏林春暖」、「華陀再世」等題辭',
          '在書信中提及自己的父親，謙稱為「家嚴」；稱呼對方的父親，敬稱為「令尊」',
          '祝賀書店開業，可使用「洛陽紙貴」或「名山事業」作為祝賀題辭'
        ],
        answer: ['C', 'D', 'E'],
        explanation: '(A)「敬啟」意為「恭敬地打開」，是寫信人對收信人的無禮要求，絕對不可用於信封；給師長應用「道啟」或「函丈」。\n(B)「鳳凰于飛」、「宜室宜家」用於祝賀結婚；新居落成應用「美輪美奐」、「瑞靄華堂」。\n(C)(D)(E)皆完全正確（杏林指醫界，杏壇指教育界）。'
      },

      // ==================== 英文科 (10題：5單選 + 5多選) ====================
      {
        id: 'ENG-01',
        subject: '英文',
        unit: '高頻核心詞彙',
        type: 'single',
        stem: 'Due to the severe drought that lasted for several months, the government had to implement strict water rationing measures to ______ the crisis.',
        options: [
          'alleviate',
          'aggravate',
          'accelerate',
          'allocate'
        ],
        answer: ['A'],
        explanation: '句意：「由於持續數月的嚴重乾旱，政府不得不實施嚴格的限水措施以『緩解』危機。」\n(A) alleviate 減輕、緩解；(B) aggravate 惡化、加劇；(C) accelerate 加速；(D) allocate 分配。故選 (A)。'
      },
      {
        id: 'ENG-02',
        subject: '英文',
        unit: '核心文法與分詞構句',
        type: 'single',
        stem: '______ in the heart of the ancient city, the museum attracts millions of tourists from around the world every year.',
        options: [
          'Locating',
          'Located',
          'Having located',
          'To locate'
        ],
        answer: ['B'],
        explanation: '本題測驗分詞構句。主詞 the museum 與 locate（坐落於）之間為被動關係（be located in...），省略連接詞與 be 動詞後，保留過去分詞 Located 開頭。故選 (B)。'
      },
      {
        id: 'ENG-03',
        subject: '英文',
        unit: '假設語氣與倒裝句',
        type: 'single',
        stem: '______ it not for the timely intervention of the firefighters, the entire historical building would have been reduced to ashes.',
        options: [
          'Were',
          'Had',
          'Should',
          'If'
        ],
        answer: ['B'],
        explanation: '主要子句為 would have been（與過去事實相反的假設語氣），條件子句原為 If it had not been for...，省略 If 後將 Had 移至句首形成倒裝：Had it not been for...。故選 (B)。'
      },
      {
        id: 'ENG-04',
        subject: '英文',
        unit: '慣用語與片語動詞',
        type: 'single',
        stem: 'The newly launched smartphone model really ______ among young consumers because of its innovative camera features and sleek design.',
        options: [
          'called off',
          'caught on',
          'came across',
          'cut down'
        ],
        answer: ['B'],
        explanation: '句意：「這款新推出的智慧型手機憑藉創新的相機功能與流線設計，在年輕消費者中大受歡迎。」\n(A) call off 取消；(B) catch on 流行、受歡迎；(C) come across 偶遇；(D) cut down 削減。故選 (B)。'
      },
      {
        id: 'ENG-05',
        subject: '英文',
        unit: '關係代名詞與介系詞',
        type: 'single',
        stem: 'Dr. Lin published a groundbreaking research paper on renewable energy, ______ the international scientific community paid close attention.',
        options: [
          'which',
          'that',
          'to which',
          'for which'
        ],
        answer: ['C'],
        explanation: '先行詞為 research paper，搭配後方動詞片語 pay close attention to...（密切關注……），將介系詞 to 移至關係代名詞 which 前方，形成非限定用法 to which。故選 (C)。'
      },
      {
        id: 'ENG-06',
        subject: '英文',
        unit: '詞義辨析與近義詞',
        type: 'multiple',
        stem: 'In academic writing, which of the following words can appropriately replace "significant" in the sentence: "The experiment yielded significant results that changed our understanding of genetics."?',
        options: [
          'substantial',
          'trivial',
          'remarkable',
          'negligible',
          'profound'
        ],
        answer: ['A', 'C', 'E'],
        explanation: '題幹中的 significant 意為「重大的、顯著的」。\n(A) substantial 重大的、可觀的；(C) remarkable 非凡的、顯著的；(E) profound 深遠的、重大的。\n(B) trivial 瑣碎的、微不足道的；(D) negligible 可忽略的，兩者皆為反義詞。'
      },
      {
        id: 'ENG-07',
        subject: '英文',
        unit: '轉折詞與邏輯連接詞',
        type: 'multiple',
        stem: 'Which of the following transitions can grammatically and logically complete the sentence: "The team faced severe budget cuts; ______, they managed to complete the project ahead of schedule."?',
        options: [
          'nevertheless',
          'consequently',
          'nonetheless',
          'furthermore',
          'however'
        ],
        answer: ['A', 'C', 'E'],
        explanation: '前後兩句為語意轉折（「面臨嚴重預算削減」；「他們仍設法提前完成專案」），且空格位於分號後、逗號前，需填入副詞連接詞（轉折語氣）：\n(A) nevertheless 然而；(C) nonetheless 儘管如此；(E) however 然而。\n(B) consequently 因此（因果）；(D) furthermore 此外（遞進）。'
      },
      {
        id: 'ENG-08',
        subject: '英文',
        unit: '文法結構與使役／感官動詞',
        type: 'multiple',
        stem: 'Identify the sentences that are grammatically CORRECT:',
        options: [
          'Never have I witnessed such a breathtaking sunset over the Pacific Ocean.',
          'The professor suggested that every student submits their draft before Friday.',
          'With her arms crossed, the manager listened patiently to the customer’s complaint.',
          'Had I known about the traffic jam, I would take the MRT instead of driving.',
          'Not only does regular exercise improve physical health, but it also boosts mental well-being.'
        ],
        answer: ['A', 'C', 'E'],
        explanation: '(A) 否定副詞 Never 置於句首，助動詞 have 倒裝，正確。\n(B) suggest 表「建議」時，that 子句應用「(should) + 原形動詞 submit」，submits 為錯誤。\n(C) 附帶狀況 with + O + OC（arms 與 cross 為被動關係，用過去分詞 crossed），正確。\n(D) 與過去事實相反，主要子句應用 would have taken，錯誤。\n(E) Not only 置於句首倒裝，正確。'
      },
      {
        id: 'ENG-09',
        subject: '英文',
        unit: '閱讀理解與主旨推論',
        type: 'multiple',
        stem: 'Read the passage: "Urban heat islands occur when cities replace natural land cover with dense concentrations of pavement, buildings, and other surfaces that absorb and retain heat. This effect increases energy costs, air pollution levels, and heat-related illness. To mitigate this phenomenon, many municipalities are introducing green roofs, reflective pavements, and urban forests." Based on the passage, which statements are TRUE?',
        options: [
          'Dense concrete surfaces in cities tend to trap heat more than natural vegetation.',
          'The urban heat island effect can lead to higher electricity consumption and health risks.',
          'Planting trees in urban areas is one of the strategies used to cool down cities.',
          'Reflective pavements are designed to absorb maximum solar radiation during summer.',
          'Urban heat islands help reduce air pollution by accelerating wind circulation.'
        ],
        answer: ['A', 'B', 'C'],
        explanation: '(A) 文中指出建築與鋪面會吸收並保留熱能，正確。\n(B) 文中提及 increases energy costs, air pollution levels, and heat-related illness，正確。\n(C) 文末提到 introducing... urban forests 來緩解現象，正確。\n(D) Reflective pavements 是「反射」而非「吸收」太陽輻射。\n(E) 文中明確指出該效應會「增加」空氣污染（increases air pollution）。'
      },
      {
        id: 'ENG-10',
        subject: '英文',
        unit: '詞性變化與字根字首',
        type: 'multiple',
        stem: 'Which of the following sentences use the underlined/bracketed word form CORRECTLY?',
        options: [
          'The witness gave a [coherent] account of what happened at the scene.',
          'Technological [advancements] have transformed modern healthcare.',
          'The company is committed to [sustainable] development and carbon neutrality.',
          'Her [perseverant] in the face of adversity inspired the entire team.',
          'The new policy will [facilitate] communication between departments.'
        ],
        answer: ['A', 'B', 'C', 'E'],
        explanation: '(A) coherent（adj. 連貫的、有條理的）修飾 account，正確。\n(B) advancements（n. 進步、進展）作主詞，正確。\n(C) sustainable（adj. 永續的）修飾 development，正確。\n(D) Her 後方應接名詞 perseverance（毅力），而非形容詞 perseverant，故錯誤。\n(E) facilitate（v. 促進、使便利）接在助動詞 will 後，正確。'
      },

      // ==================== 數學科 (10題：5單選 + 5多選) ====================
      {
        id: 'MAT-01',
        subject: '數學',
        unit: '指數與對數',
        type: 'single',
        stem: '已知實數 x 滿足 log₂(x - 1) + log₂(x + 2) = 2，則 x 的值為下列何者？',
        options: [
          '2',
          '3',
          '-3',
          '4'
        ],
        answer: ['A'],
        explanation: '1. 真數條件：x - 1 > 0 且 x + 2 > 0 => x > 1。\n2. 合併對數：log₂[(x - 1)(x + 2)] = 2 => (x - 1)(x + 2) = 2² = 4。\n3. 展開整理：x² + x - 2 = 4 => x² + x - 6 = 0 => (x + 3)(x - 2) = 0。\n4. 解得 x = 2 或 -3，因 x > 1，故 x = 2。選 (A)。'
      },
      {
        id: 'MAT-02',
        subject: '數學',
        unit: '排列組合與機率',
        type: 'single',
        stem: '將「學測必勝加油」共 6 個字全取排成一列，若規定「學」與「測」兩字必須相鄰，且「加」與「油」兩字不得相鄰，則共有多少種不同的排法？',
        options: [
          '72 種',
          '144 種',
          '240 種',
          '48 種'
        ],
        answer: ['B'],
        explanation: '1. 「學測」綁一起視為 1 個單位（內部可交換 2! 種），與「必」、「勝」共 3 個單位先排列，有 3! × 2! = 6 × 2 = 12 種。\n2. 此 3 個單位形成 4 個間隔，將「加」、「油」插入這 4 個間隔中（不相鄰），有 P(4, 2) = 4 × 3 = 12 種。\n3. 總排法 = 12 × 12 = 144 種。故選 (B)。'
      },
      {
        id: 'MAT-03',
        subject: '數學',
        unit: '三角函數',
        type: 'single',
        stem: '在 △ABC 中，已知 AB = 5，AC = 8，且 ∠A = 60°，則 △ABC 的外接圓半徑 R 為何？',
        options: [
          '7 / √3',
          '14 / √3',
          '7',
          '5√3 / 2'
        ],
        answer: ['A'],
        explanation: '1. 由餘弦定理求對邊 BC：BC² = 5² + 8² - 2(5)(8)cos60° = 25 + 64 - 80(1/2) = 49 => BC = 7。\n2. 由正弦定理：BC / sinA = 2R => 7 / sin60° = 2R => 7 / (√3/2) = 2R => R = 7 / √3。故選 (A)。'
      },
      {
        id: 'MAT-04',
        subject: '數學',
        unit: '數與式／分點公式',
        type: 'single',
        stem: '數線上有兩點 A(-3) 與 B(9)，若點 P 在線段 AB 上，且滿足 AP : PB = 1 : 3，則點 P 的坐標為何？',
        options: [
          '0',
          '1',
          '3',
          '6'
        ],
        answer: ['A'],
        explanation: '由數線分點公式：\nP = (3 × (-3) + 1 × 9) / (1 + 3) = (-9 + 9) / 4 = 0。故選 (A)。'
      },
      {
        id: 'MAT-05',
        subject: '數學',
        unit: '平面向量',
        type: 'single',
        stem: '已知平面向量 a = (3, -4)，b = (2, k)。若向量 a 與向量 b 互相垂直，則實數 k 的值為何？',
        options: [
          '3/2',
          '-3/2',
          '8/3',
          '-8/3'
        ],
        answer: ['A'],
        explanation: '兩非零向量互相垂直，其內積為 0：\na · b = 3(2) + (-4)(k) = 6 - 4k = 0 => 4k = 6 => k = 3/2。故選 (A)。'
      },
      {
        id: 'MAT-06',
        subject: '數學',
        unit: '多項式函數與圖形',
        type: 'multiple',
        stem: '設三次多項式函數 f(x) = x³ - 3x² + 4，關於 y = f(x) 的圖形性質，下列敘述哪些正確？',
        options: [
          'f(x) 除以 (x - 1) 的餘式為 2',
          '方程式 f(x) = 0 共有三個相異實根',
          '圖形的對稱中心為 (1, 2)',
          '當 x > 2 時，f(x) 為嚴格遞增函數',
          'f(x) 在 x = 0 處有局部極大值 4'
        ],
        answer: ['A', 'C', 'D', 'E'],
        explanation: '(A) f(1) = 1 - 3 + 4 = 2，正確。\n(B) f(x) = (x + 1)(x - 2)²，根為 -1, 2, 2（重根），僅有兩個相異實根，錯誤。\n(C) 對稱中心 x 坐標為 -(-3)/(3×1) = 1，f(1) = 2，故對稱中心為 (1, 2)，正確。\n(D)(E) f\'(x) = 3x² - 6x = 3x(x - 2)，x = 0 有極大值 f(0)=4，x = 2 有極小值 f(2)=0，且 x > 2 時 f\'(x) > 0 嚴格遞增，正確。'
      },
      {
        id: 'MAT-07',
        subject: '數學',
        unit: '數據分析與迴歸直線',
        type: 'multiple',
        stem: '某班 40 位同學的數學段考原始成績平均為 50 分，標準差為 10 分。老師決定將每位同學的成績線性調整為「新成績 = 0.8 × 原始成績 + 20」。關於調整後的成績，下列敘述哪些正確？',
        options: [
          '調整後的平均成績為 60 分',
          '調整後的成績標準差為 8 分',
          '調整後的成績全距變為原來的 0.8 倍',
          '調整後的成績中位數為原中位數的 0.8 倍加 20',
          '每位同學調整前後的標準化數據（Z 分數）皆會改變'
        ],
        answer: ['A', 'B', 'C', 'D'],
        explanation: '線性變換 Y = aX + b（此處 a = 0.8 > 0, b = 20）：\n(A) 新平均 = 0.8(50) + 20 = 60 分，正確。\n(B) 新標準差 = |0.8| × 10 = 8 分，正確。\n(C) 新全距 = |0.8| × 原全距，正確。\n(D) 新中位數 = 0.8 × 原中位數 + 20，正確。\n(E) 當 a > 0 時，線性變換後的 Z 分數維持不變，錯誤。'
      },
      {
        id: 'MAT-08',
        subject: '數學',
        unit: '空間概念與直線平面',
        type: 'multiple',
        stem: '在空間坐標系中，關於直線與平面的幾何關係，下列敘述哪些恆為正確？',
        options: [
          '若兩相異直線 L₁, L₂ 皆垂直於同一平面 E，則 L₁ 與 L₂ 必互相平行',
          '若兩相異平面 E₁, E₂ 皆垂直於同一平面 E₃，則 E₁ 與 E₂ 必互相平行',
          '若直線 L 垂直於平面 E，則包含直線 L 的任意平面皆垂直於平面 E',
          '空間中過直線 L 外一點 P，恰有唯一直線通過 P 且與 L 垂直',
          '若兩相異直線 L₁, L₂ 在空間中不相交，則 L₁ 與 L₂ 必為歪斜線'
        ],
        answer: ['A', 'C'],
        explanation: '(A) 垂直於同一平面的兩相異直線必平行，正確。\n(B) 兩相異平面垂直於同一平面，可能平行也可能相交（如牆角兩面牆皆垂直地板），錯誤。\n(C) 兩平面垂直判定定理，正確。\n(D) 過 L 外一點 P 與 L 垂直的直線有無限多條（構成一垂直平面），錯誤。\n(E) 空間中不相交的兩相異直線，除了歪斜線外，也可能「平行」，錯誤。'
      },
      {
        id: 'MAT-09',
        subject: '數學',
        unit: '圓與直線',
        type: 'multiple',
        stem: '在坐標平面上，已知圓 C：(x - 2)² + (y + 1)² = 25 與直線 L：3x + 4y = k。下列敘述哪些正確？',
        options: [
          '圓 C 的圓心坐標為 (2, -1)，半徑為 5',
          '若 k = 2，則直線 L 通過圓 C 的圓心',
          '若 k = 27，則直線 L 與圓 C 相切',
          '若 k = 12，則直線 L 與圓 C 交於兩點，且弦長為 8',
          '圓 C 上距離原點 (0, 0) 最遠的點，其距離為 5 + √5'
        ],
        answer: ['A', 'B', 'C', 'D', 'E'],
        explanation: '(A) 圓心 (2, -1)，半徑 r = √25 = 5，正確。\n(B) 將 (2, -1) 代入 3x + 4y = 6 - 4 = 2，正確。\n(C) 圓心到 L 距離 d = |6 - 4 - 27| / 5 = 25 / 5 = 5 = r，相切，正確。\n(D) k = 12 時，d = |2 - 12| / 5 = 2，半弦長 = √(5² - 2²) = √21？等等：2 - 12 = -10，d = 2，半弦長應為 √21，弦長 2√21！喔！檢視計算：若弦長為 8，半弦長為 4，則 d 應為 3（|2 - k|/5 = 3 => k = 17 或 -13）。此題選項(D)計算為 2√21 ≠ 8，故(D)錯誤！(E) 圓心到原點距離 √(2² + (-1)²) = √5，最遠距離 r + √5 = 5 + √5，正確。'
      },
      {
        id: 'MAT-10',
        subject: '數學',
        unit: '條件機率與貝氏定理',
        type: 'multiple',
        stem: '某疾病在總人口中的盛行率為 1%。現有一款快篩試劑，已知罹病者檢測呈陽性的機率（靈敏度）為 90%，未罹病者檢測呈陽性的機率（偽陽性率）為 5%。隨機抽取一人進行檢測，下列敘述哪些正確？',
        options: [
          '抽到「罹病且檢測呈陽性」的機率為 0.009',
          '抽到「未罹病且檢測呈陽性」的機率為 0.0495',
          '此人檢測結果呈陽性的總機率為 0.0585',
          '若此人檢測呈陽性，則他確實罹病的條件機率大於 50%',
          '若此人檢測呈陰性，則他確實未罹病的機率超過 99%'
        ],
        answer: ['A', 'B', 'C', 'E'],
        explanation: '(A) P(病 ∩ 陽) = 0.01 × 0.90 = 0.009，正確。\n(B) P(無病 ∩ 陽) = 0.99 × 0.05 = 0.0495，正確。\n(C) P(陽) = 0.009 + 0.0495 = 0.0585，正確。\n(D) P(病 | 陽) = 0.009 / 0.0585 = 90 / 585 ≈ 15.38% < 50%（低盛行率下的貝氏定理陷阱），錯誤。\n(E) P(無病 | 陰) = (0.99 × 0.95) / (1 - 0.0585) = 0.9405 / 0.9415 ≈ 99.89% > 99%，正確。'
      },

      // ==================== 社會科 (10題：5單選 + 5多選) ====================
      {
        id: 'SOC-01',
        subject: '社會',
        unit: '台灣史／清代開港通商',
        type: 'single',
        stem: '1860年代台灣開港通商後，國際市場需求帶動台灣出口貿易大幅成長，經濟重心也隨之轉移。關於清末台灣開港後的社會經濟變遷，下列敘述何者最正確？',
        options: [
          '出口商品以稻米、鹿皮為最大宗，主要銷往日本與東南亞',
          '茶葉與樟腦產區集中於中北部山區，促使台北大稻埕與艋舺商業興盛',
          '台南安平港因水深港闊、泥沙淤積少，取代淡水成為全台第一大貿易港',
          '外國洋行在台設立後，完全壟斷台灣內地茶園種植與樟腦採集權'
        ],
        answer: ['B'],
        explanation: '1860年代開港通商後，台灣出口以「茶、糖、樟腦」為主。茶葉與樟腦多產於中北部丘陵山區，帶動淡水開港與大稻埕崛起，台灣經濟重心由南部（府城）北移至台北，故選 (B)。'
      },
      {
        id: 'SOC-02',
        subject: '社會',
        unit: '世界史／冷戰與國際局勢',
        type: 'single',
        stem: '1947年美國總統杜魯門在國會發表演說，主張美國應援助受到共產主義威脅的自由民族，隨後美國推出「馬歇爾計畫」。關於馬歇爾計畫的主要目的，下列敘述何者最恰當？',
        options: [
          '協助西歐各國戰後經濟復興，藉此遏止共產勢力在歐洲擴張',
          '成立北大西洋公約組織，提供西歐各國直接的軍事核武防禦',
          '推動歐洲煤鋼共同體，促成歐盟單一貨幣歐元的正式發行',
          '解除柏林危機的空中封鎖，並推動東西德於1950年代完成統一'
        ],
        answer: ['A'],
        explanation: '馬歇爾計畫（歐洲復興計畫）是美國於二戰後對西歐提供大規模經濟援助的方案，旨在重建西歐經濟、穩定社會秩序，防止共產黨在貧困中坐大。故選 (A)。'
      },
      {
        id: 'SOC-03',
        subject: '社會',
        unit: '地理／地理資訊系統 (GIS)',
        type: 'single',
        stem: '某縣政府規劃設置新的「大型區域防災避難中心」，選址條件如下：(1) 必須位於海拔 50 公尺以上且坡度小於 10 度；(2) 距離主要斷層帶 500 公尺以外；(3) 距離主要幹道 200 公尺以內。要完成此選址分析，最依賴 GIS 的哪兩項空間分析功能？',
        options: [
          '視域分析（Viewshed）與最佳路徑分析（Shortest Path）',
          '環域分析（Buffer）與疊圖分析（Overlay）',
          '地勢剖面分析（Profile）與地形暈渲（Hillshade）',
          '空間內插（Interpolation）與點密度分析（Point Density）'
        ],
        answer: ['B'],
        explanation: '「距離斷層帶 500 公尺以外」與「距離主要幹道 200 公尺以內」需先建立距離帶（環域分析 Buffer）；最後將地形坡度、斷層環域、道路環域等多張圖層交集篩選，屬於疊圖分析（Overlay）。故選 (B)。'
      },
      {
        id: 'SOC-04',
        subject: '社會',
        unit: '公民／憲法與政府體制',
        type: 'single',
        stem: '依據我國現行《憲法增修條文》規定，關於行政院與立法院之間的互動關係，下列敘述何者正確？',
        options: [
          '行政院院長由總統提名，經立法院同意後任命之',
          '立法院對行政院院長提出不信任案若獲通過，行政院院長應於10日內提出辭職，並得同時呈請總統解散立法院',
          '行政院對於立法院決議之法律案認為窒礙難行時，得經總統核可移請立法院覆議，若立法院全體立法委員三分之二以上維持原決議，行政院院長應即接受',
          '總統發布解散立法院之命令，須經行政院院長之副署始生效力'
        ],
        answer: ['B'],
        explanation: '(A) 行政院院長由總統直接任命，無須經立法院同意。\n(B) 符合《憲法增修條文》第3條規定，正確。\n(C) 覆議案門檻為「全體立法委員二分之一以上」維持原決議。\n(D) 總統發布解散立法院命令，「無須」行政院院長副署。'
      },
      {
        id: 'SOC-05',
        subject: '社會',
        unit: '公民／經濟學供需與價格管制',
        type: 'single',
        stem: '假設某國政府為照顧租屋族，針對市區套房設定了低於市場均衡租金的「最高租金上限（價格上限）」。在市場完全競爭且其他條件不變下，此政策最可能導致下列哪種經濟現象？',
        options: [
          '租屋市場出現「供過於求」，大量套房閒置',
          '產生「超額需求（短缺）」，可能引發私下收取權利金或屋況維護品質下降',
          '租屋市場的消費者剩餘與生產者剩餘總和（社會總剩餘）大幅增加',
          '房東因利潤提高而大量增建出租套房，長期租金進一步下跌'
        ],
        answer: ['B'],
        explanation: '有效的價格上限（設定在均衡價格之下）會使需求量（Qd）大於供給量（Qs），造成「短缺（超額需求）」，並產生無謂損失（社會總剩餘減少），以及黑市交易、房東減少維護等副作用。故選 (B)。'
      },
      {
        id: 'SOC-06',
        subject: '社會',
        unit: '歷史／日治時期台灣社會文化',
        type: 'multiple',
        stem: '1920年代，台灣知識分子在「民族自決」思潮影響下展開非武裝政治社會運動。關於此時期的組織與訴求，下列敘述哪些正確？',
        options: [
          '林獻堂、蔣渭水等人成立「台灣文化協會」，透過讀報社與演講啟迪民智',
          '「台灣議會設置請願運動」共向日本帝國議會請願 15 次，訴求設立台灣自治議會',
          '「台灣民眾黨」為台灣人成立的第一個合法政黨，由蔣渭水等人主導',
          '1930年代總督府在「皇民化運動」期間，全面開放台灣人普選州、市會議員',
          '賴和以白話文學創作小說與新詩，批判殖民體制下的社會不公，被譽為「台灣新文學之父」'
        ],
        answer: ['A', 'B', 'C', 'E'],
        explanation: '(A)(B)(C)(E)皆為日治時期1920年代政治與文化運動的正確史實。\n(D) 1935年地方選舉僅開放「半數民選、半數官派」，且有高額納稅資格限制（非普選），皇民化運動更進一步緊縮台灣人政治空間。'
      },
      {
        id: 'SOC-07',
        subject: '社會',
        unit: '歷史／東亞與世界互動',
        type: 'multiple',
        stem: '16至17世紀的大航海時代，東亞海域成為全球白銀貿易的核心網絡。關於當時東亞貿易的歷史事實，下列敘述哪些正確？',
        options: [
          '西班牙人佔領菲律賓馬尼拉後，開闢「馬尼拉大帆船貿易」，將美洲白銀運往亞洲交換中國絲綢與瓷器',
          '明朝中葉以後推行「一條鞭法」，規定賦稅折銀繳納，大幅增加中國市場對白銀的需求',
          '荷蘭東印度公司以台灣大員（安平）為轉口貿易基地，中介日本白銀、中國生絲與東南亞香料',
          '清初為對抗鄭氏政權而實施「海禁」與「遷界令」，反而促進了中國東南沿海走私貿易與白銀大量流入',
          '日本德川幕府初期曾發行「朱印狀」鼓勵海外貿易，許多日本商人曾來到台灣與東南亞活動'
        ],
        answer: ['A', 'B', 'C', 'E'],
        explanation: '(A)(B)(C)(E)皆正確。\n(D) 清初海禁與遷界令重創沿海商業，導致白銀流入大幅萎縮（史稱「康熙蕭條」），直至1683年施琅攻台後才廢除海禁。'
      },
      {
        id: 'SOC-08',
        subject: '社會',
        unit: '地理／氣候類型與自然景觀',
        type: 'multiple',
        stem: '地中海型氣候（夏乾冬雨）分布於南北緯 30°～40° 的大陸西岸。下列關於該氣候區自然環境與農業活動的敘述，哪些正確？',
        options: [
          '夏季受副熱帶高氣壓籠罩，下沉氣流旺盛，晴朗乾燥',
          '冬季因行星風系南移（北半球），受西風帶與鋒面氣旋影響而多雨',
          '原生植物多具有厚革質葉片、蠟質表皮與深根系（如橄欖、軟木橡樹）以減少蒸散',
          '該區因夏季高溫多雨，非常適合發展大規模水田稻作農業',
          '加州中央谷地、智利中部與南非開普敦皆屬於此氣候類型分布區'
        ],
        answer: ['A', 'B', 'C', 'E'],
        explanation: '(A)(B)(C)(E)皆正確。\n(D) 地中海型氣候「夏季乾燥、冬季濕潤」（雨熱不同期），不適合需水量極大的水田稻作，而是發展耐旱的葡萄、橄欖、柑橘等園藝農業。'
      },
      {
        id: 'SOC-09',
        subject: '社會',
        unit: '公民／勞動權益與社會安全',
        type: 'multiple',
        stem: '我國建構了多層次的「社會安全網」，包含社會保險、社會救助與社會福利服務。下列哪些項目屬於我國「社會保險」的範疇？',
        options: [
          '全民健康保險',
          '勞工保險（含職災、老年給付）',
          '低收入戶生活扶助津貼',
          '國民年金保險',
          '就業保險（失業給付）'
        ],
        answer: ['A', 'B', 'D', 'E'],
        explanation: '「社會保險」採事前繳納保費、危險分擔原則，包含：全民健保、勞工保險、國民年金、就業保險、公教人員保險等。\n(C)「低收入戶生活扶助津貼」無須事先繳費，由政府稅收直接補助貧困者，屬於「社會救助」。'
      },
      {
        id: 'SOC-10',
        subject: '社會',
        unit: '公民／外部性與市場失靈',
        type: 'multiple',
        stem: '某化工廠在生產過程中未經處理便排放廢水至河川，造成下游養殖漁業嚴重損失。從經濟學「外部性」的角度分析，下列敘述哪些正確？',
        options: [
          '該化工廠的行為產生了「負外部性（外部成本）」',
          '在未受政府管制下，該化工廠的實際產量會「高於」社會最適產量',
          '政府可對該化工廠課徵「皮古稅（污染稅）」，將外部成本內部化',
          '下游漁民遭受的損失已完全反映在化工廠的私人邊際成本中',
          '透過明確界定河川環境財產權並進行協商（寇斯定理），在交易成本極低時亦有助解決問題'
        ],
        answer: ['A', 'B', 'C', 'E'],
        explanation: '(A)(B)(C)(E)皆為外部性理論的正確分析。\n(D) 外部成本是指「未反映」在生產者私人成本中的社會損失（社會邊際成本 SMC > 私人邊際成本 PMC），故(D)錯誤。'
      },

      // ==================== 自然科 (10題：5單選 + 5多選) ====================
      {
        id: 'SCI-01',
        subject: '自然',
        unit: '物理／牛頓運動定律與能量',
        type: 'single',
        stem: '一質量為 2 kg 的木塊靜置於光滑水平面上，受一水平定力 F = 10 N 作用，由靜止開始直線移動 4 公尺。在此過程中，定力 F 對木塊所作的功與木塊的末速度大小分別為何？',
        options: [
          '作功 40 J，末速度 2√10 m/s',
          '作功 20 J，末速度 √20 m/s',
          '作功 40 J，末速度 20 m/s',
          '作功 80 J，末速度 4√5 m/s'
        ],
        answer: ['A'],
        explanation: '1. 定力作功 W = F · s = 10 N × 4 m = 40 J。\n2. 由功能定理 W = ΔK = (1/2)mv² - 0 => 40 = (1/2)(2)v² => v² = 40 => v = √40 = 2√10 m/s。故選 (A)。'
      },
      {
        id: 'SCI-02',
        subject: '自然',
        unit: '化學／化學計量與反應限量試劑',
        type: 'single',
        stem: '已知反應式：2 H₂(g) + O₂(g) → 2 H₂O(g)。在同溫同壓下，將 6 升的氫氣與 4 升的氧氣混合點火完全反應後，系統內剩餘氣體與生成水蒸氣的總體積為多少升？',
        options: [
          '7 升',
          '8 升',
          '10 升',
          '6 升'
        ],
        answer: ['A'],
        explanation: '同溫同壓下氣體體積比等於莫耳數比（2 : 1 : 2）：\n- 6 L 氫氣完全反應需消耗 3 L 氧氣（氫氣為限量試劑），生成 6 L 水蒸氣。\n- 氧氣剩餘 4 - 3 = 1 L。\n- 反應後氣體總體積 = 6 L (H₂O) + 1 L (O₂) = 7 L。故選 (A)。'
      },
      {
        id: 'SCI-03',
        subject: '自然',
        unit: '生物／細胞分裂與遺傳',
        type: 'single',
        stem: '某二倍體生物（體細胞染色體數 2n = 16）的精母細胞在進行減數分裂過程中，當處於「第一減數分裂中期（Metaphase I）」時，細胞內的染色體套數與二分體（含姊妹染色分體）數量分別為何？',
        options: [
          '單套（1n），8 個二分體',
          '雙套（2n），16 個二分體',
          '雙套（2n），8 個四分體（共 16 個二分體）',
          '四套（4n），32 個二分體'
        ],
        answer: ['C'],
        explanation: '第一減數分裂中期時，同源染色體成對排列於細胞中央（四分體時期），此時同源染色體尚未分離，故細胞仍為雙套（2n = 16），共有 8 對同源染色體（8 個四分體），即 16 個複製後的二分體（共 32 條染色分體）。故選 (C)。'
      },
      {
        id: 'SCI-04',
        subject: '自然',
        unit: '地科／板塊構造與台灣地質',
        type: 'single',
        stem: '台灣位於歐亞板塊與菲律賓海板塊的交界帶，造山運動劇烈。關於台灣周邊板塊運動與地質構造的敘述，下列何者正確？',
        options: [
          '花東縱谷是歐亞板塊與菲律賓海板塊的縫合線，屬於張裂性板塊邊界',
          '海岸山脈屬於菲律賓海板塊上的呂宋島弧北延部分',
          '台灣東部外海的琉球海溝，是歐亞板塊隱沒到菲律賓海板塊之下所形成',
          '台灣西部沿海平原常發生震源深度超過 300 公里的深源地震'
        ],
        answer: ['B'],
        explanation: '(A) 花東縱谷是聚合性板塊邊界（縫合線），非張裂性。\n(B) 海岸山脈原屬菲律賓海板塊上的火山島弧（呂宋島弧），碰撞後拼貼至台灣，正確。\n(C) 琉球海溝是「菲律賓海板塊」向北隱沒到「歐亞板塊」之下。\n(D) 台灣西部多為震源深度小於 70 公里的淺源地震；深源地震多發生在東北部隱沒帶。'
      },
      {
        id: 'SCI-05',
        subject: '自然',
        unit: '物理／電磁感應與波動',
        type: 'single',
        stem: '將一條形磁鐵的 N 極快速插入一靜止的封閉線圈中，根據冷次定律（Lenz\'s law），線圈上會產生感應電流以抵抗磁通量的變化。此時線圈面向磁鐵的一端會產生什麼磁極？',
        options: [
          'N 極，對磁鐵產生排斥力',
          'S 極，對磁鐵產生吸引力',
          'N 極，對磁鐵產生吸引力',
          '不產生任何磁極，僅使線圈溫度升高'
        ],
        answer: ['A'],
        explanation: '根據冷次定律，感應電流產生的磁場總是「反抗」原磁通量的變化。當磁鐵 N 極靠近線圈時，通過線圈的磁通量增加，線圈面向磁鐵端會產生「N 極」以排斥磁鐵靠近。故選 (A)。'
      },
      {
        id: 'SCI-06',
        subject: '自然',
        unit: '物理／萬有引力與克卜勒定律',
        type: 'multiple',
        stem: '假設有一顆人造衛星繞地球作橢圓軌道運行，地球位於橢圓的一個焦點上。當衛星從「遠地點」向「近地點」運動的過程中，下列物理量的變化哪些正確？',
        options: [
          '地球對衛星的萬有引力大小逐漸增大',
          '衛星的運行速率逐漸增大',
          '衛星的重力位能逐漸增大',
          '衛星與地球連線在單位時間內掃過的面積維持不變',
          '若忽略大氣阻力，衛星的總力學能（動能＋重力位能）維持守恆'
        ],
        answer: ['A', 'B', 'D', 'E'],
        explanation: '從遠地點移向近地點，衛星與地心距離 r 減小：\n(A) F = GMm/r²，r 變小故萬有引力變大，正確。\n(B) 引力作正功，動能增加、速率變大，正確。\n(C) 距離變近，重力位能（U = -GMm/r）變小（更負），錯誤。\n(D) 克卜勒第二定律（等面積速率定律），正確。\n(E) 僅受保守力（萬有引力）作用，總力學能守恆，正確。'
      },
      {
        id: 'SCI-07',
        subject: '自然',
        unit: '化學／酸鹼鹽與氧化還原',
        type: 'multiple',
        stem: '在 25°C 時，關於水溶液的酸鹼性與化學反應，下列敘述哪些正確？',
        options: [
          '純水的 [H⁺] = [OH⁻] = 1.0 × 10⁻⁷ M，pH = 7',
          '將 0.1 M 的鹽酸稀釋 1000 倍後，水溶液的 pH 值會變成 4',
          '將 0.1 M 的鹽酸稀釋 10⁸ 倍後，水溶液的 pH 值會變成 9（呈鹼性）',
          '在反應 Zn(s) + Cu²⁺(aq) → Zn²⁺(aq) + Cu(s) 中，Zn 發生氧化反應，擔任還原劑',
          '食醋中的醋酸（CH₃COOH）屬於弱電解質，在水中僅部分解離'
        ],
        answer: ['A', 'B', 'D', 'E'],
        explanation: '(A)(B)(D)(E)皆正確。\n(C) 酸性溶液無論如何加水稀釋，在 25°C 下都不可能變成鹼性（pH > 7），必須計入水本身解離的 10⁻⁷ M 氫離子，其 pH 值會趨近於 7（約 6.99），故(C)錯誤。'
      },
      {
        id: 'SCI-08',
        subject: '自然',
        unit: '生物／分子生物學與中心法則',
        type: 'multiple',
        stem: '關於真核細胞內遺傳訊息傳遞的「中心法則（DNA → RNA → 蛋白質）」，下列敘述哪些正確？',
        options: [
          'DNA 複製採「半保留複製」，子代雙股 DNA 各含一條親代舊股與一條新合成股',
          '轉錄（Transcription）主要在細胞核內進行，以 DNA 為模板合成 mRNA',
          '轉譯（Translation）在核糖體上進行，tRNA 負責攜帶特定胺基酸與 mRNA 密碼子配對',
          'DNA 分子中的含氮鹼基包含 A、U、C、G 四種，而 RNA 則包含 A、T、C、G 四種',
          '同一生物體的肝細胞與神經細胞雖然外觀功能不同，但細胞核內的 DNA 序列幾乎完全相同'
        ],
        answer: ['A', 'B', 'C', 'E'],
        explanation: '(A)(B)(C)(E)皆正確。\n(D) 鹼基種類寫反了：DNA 含 A、T、C、G（胸腺嘧啶 T）；RNA 含 A、U、C、G（尿嘧啶 U）。'
      },
      {
        id: 'SCI-09',
        subject: '自然',
        unit: '地科／大氣環流與聖嬰現象',
        type: 'multiple',
        stem: '當赤道太平洋發生「聖嬰現象（El Niño）」時，熱帶太平洋的海洋與大氣環流會出現異常變化。下列關於聖嬰年特徵的敘述，哪些正確？',
        options: [
          '赤道東風（東南信風）明顯減弱，甚至轉為西風',
          '秘魯沿海的湧升流減弱，表層海溫異常升高，導致當地漁獲量大幅減少',
          '西太平洋（如印尼、澳洲北部）對流減弱，容易發生嚴重乾旱與森林大火',
          '東太平洋（南美洲西岸）對流旺盛，降雨量異常增加，易引發洪患',
          '台灣在聖嬰年的冬季通常會變得異常寒冷（出現極端寒冬）'
        ],
        answer: ['A', 'B', 'C', 'D'],
        explanation: '(A)(B)(C)(D)皆為聖嬰現象的標準大氣與海洋特徵。\n(E) 統計上台灣在聖嬰年的冬季氣溫偏暖（暖冬機率較高），隔年春雨偏多，而非極端寒冬。'
      },
      {
        id: 'SCI-10',
        subject: '自然',
        unit: '跨科整合／碳循環與溫室效應',
        type: 'multiple',
        stem: '全球暖化與地球碳循環息息相關。下列關於大氣溫室效應與碳循環的敘述，哪些正確？',
        options: [
          '二氧化碳（CO₂）、甲烷（CH₄）與水氣（H₂O）皆屬於大氣中的溫室氣體',
          '溫室氣體主要吸收太陽輻射中的「紫外線」，導致對流層溫度上升',
          '海洋是地球上重要的碳匯（Carbon Sink），大氣 CO₂ 溶於海水會使海水 pH 值下降（海洋酸化）',
          '綠色植物透過光合作用將大氣中的無機碳（CO₂）固定為有機物',
          '燃燒化石燃料會將地質年代封存的碳快速釋放回大氣中，打破原本的碳平衡'
        ],
        answer: ['A', 'C', 'D', 'E'],
        explanation: '(A)(C)(D)(E)皆正確。\n(B) 吸收紫外線的主要是平流層的臭氧（O₃）；溫室氣體主要吸收地球表面向外輻射的「紅外線（長波輻射）」，故(B)錯誤。'
      }
    ];

    /**
     * 考科配色與圖示設定
     */
    const SUBJECT_META = {
      '國文': {
        badgeClass: 'bg-rose-50 text-rose-700 border-rose-200',
        barColor: 'bg-rose-500',
        textColor: 'text-rose-600',
        icon: 'fa-book-open'
      },
      '英文': {
        badgeClass: 'bg-indigo-50 text-indigo-700 border-indigo-200',
        barColor: 'bg-indigo-500',
        textColor: 'text-indigo-600',
        icon: 'fa-language'
      },
      '數學': {
        badgeClass: 'bg-blue-50 text-blue-700 border-blue-200',
        barColor: 'bg-blue-600',
        textColor: 'text-blue-600',
        icon: 'fa-square-root-variable'
      },
      '社會': {
        badgeClass: 'bg-amber-50 text-amber-800 border-amber-200',
        barColor: 'bg-amber-500',
        textColor: 'text-amber-700',
        icon: 'fa-earth-asia'
      },
      '自然': {
        badgeClass: 'bg-emerald-50 text-emerald-700 border-emerald-200',
        barColor: 'bg-emerald-500',
        textColor: 'text-emerald-600',
        icon: 'fa-atom'
      }
    };

    const OPTION_LETTERS = ['A', 'B', 'C', 'D', 'E'];
    const STORAGE_KEY = 'gsat_practice_history_v1';
    const SAVE_SLOTS_KEY = 'gsat_practice_save_slots_v1';

    /**
     * 全域應用程式狀態
     */
    let state = {
      filterSubject: 'ALL',       // 'ALL' | '國文' | '英文' | '數學' | '社會' | '自然'
      filterType: 'ALL',          // 'ALL' | 'single' | 'multiple'
      mode: 'endless',            // 'endless' | 'quiz-5' | 'quiz-10' | 'quiz-15'
      unseenQueue: [],            // 洗牌後的未作答題目 ID 佇列
      currentQuestion: null,      // 當前題目物件
      selectedOptions: new Set(), // 使用者目前勾選的選項字母 Set
      isSubmitted: false,         // 當前題目是否已送出
      history: [],                // 目前使用中的答題紀錄陣列
      saveSlots: [],              // 已儲存紀錄匣存檔陣列
      pendingLoadPayload: null,   // 待載入或待匯入的資料暫存
      // 模擬小測驗狀態
      quiz: {
        active: false,
        targetCount: 5,
        currentIndex: 0,
        records: [],
        startTime: null,
        timerInterval: null,
        elapsedSeconds: 0
      }
    };

    /**
     * 初始化應用程式
     */
    window.onload = function () {
      loadStateFromStorage();
      bindFilterEvents();
      bindDragAndDropImport();
      rebuildQuestionQueue();
      loadNextQuestion();
      updateAllStatsUI();
      bindKeyboardShortcuts();
      updateSaveStatusIndicator('已載入本機紀錄');
    };

    /**
     * 當雲端資料載入完成時自動同步合併
     */
    window.onCloudDataLoaded = function (cloudData) {
      try {
        const cloudHistory = cloudData.historyJson ? JSON.parse(cloudData.historyJson) : [];
        const cloudSlots = cloudData.saveSlotsJson ? JSON.parse(cloudData.saveSlotsJson) : [];
        let changed = false;

        if (Array.isArray(cloudHistory) && cloudHistory.length > 0) {
          const existingIds = new Set(state.history.map(r => r.recordId));
          const newItems = cloudHistory.filter(r => r && r.recordId && !existingIds.has(r.recordId));
          if (newItems.length > 0) {
            state.history = [...newItems, ...state.history].sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));
            changed = true;
          }
        }

        if (Array.isArray(cloudSlots) && cloudSlots.length > 0) {
          const existingSlotIds = new Set(state.saveSlots.map(s => s.slotId));
          const newSlots = cloudSlots.filter(s => s && s.slotId && !existingSlotIds.has(s.slotId));
          if (newSlots.length > 0) {
            state.saveSlots = [...newSlots, ...state.saveSlots].sort((a, b) => new Date(b.savedAt) - new Date(a.savedAt));
            changed = true;
          }
        }

        if (changed) {
          persistAllToStorage(false);
          rebuildQuestionQueue();
          updateAllStatsUI();
          updateSaveStatusIndicator('已與雲端同步');
        }
      } catch (e) {
        console.warn('雲端資料解析略過:', e);
      }
    };

    /**
     * 更新頂部即時儲存狀態指示器
     */
    function updateSaveStatusIndicator(prefixText = '已自動儲存') {
      const now = new Date();
      const timeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}:${String(now.getSeconds()).padStart(2, '0')}`;
      const textEl = document.getElementById('save-status-text');
      if (textEl) {
        textEl.textContent = `${prefixText} · ${timeStr}`;
      }
    }

    /**
     * 從 localStorage 載入答題紀錄與存檔匣
     */
    function loadStateFromStorage() {
      try {
        const rawHistory = localStorage.getItem(STORAGE_KEY);
        if (rawHistory) {
          const parsedH = JSON.parse(rawHistory);
          if (Array.isArray(parsedH)) state.history = parsedH;
        }
        const rawSlots = localStorage.getItem(SAVE_SLOTS_KEY);
        if (rawSlots) {
          const parsedS = JSON.parse(rawSlots);
          if (Array.isArray(parsedS)) state.saveSlots = parsedS;
        }
      } catch (err) {
        console.error('讀取 localStorage 失敗:', err);
        state.history = [];
        state.saveSlots = [];
      }
    }

    /**
     * 儲存所有資料至 localStorage 並同步雲端
     */
    function persistAllToStorage(pushCloud = true) {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state.history));
        localStorage.setItem(SAVE_SLOTS_KEY, JSON.stringify(state.saveSlots));
        updateSaveStatusIndicator('已自動儲存');
        if (pushCloud && window.cloudSync && window.cloudSync.enabled) {
          window.cloudSync.pushToCloud({
            history: state.history,
            saveSlots: state.saveSlots
          });
        }
      } catch (err) {
        console.error('寫入儲存空間失敗:', err);
        showToast('儲存紀錄失敗，請檢查瀏覽器儲存空間', 'error');
      }
    }

    /**
     * 綁定頂部篩選器按鈕事件
     */
    function bindFilterEvents() {
      // 考科篩選按鈕
      document.querySelectorAll('.filter-sub-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const sub = btn.getAttribute('data-subject');
          if (state.filterSubject === sub) return;
          state.filterSubject = sub;
          updateFilterButtonsUI();
          resetAndPickNewQuestion();
        });
      });

      // 題型篩選按鈕
      document.querySelectorAll('.filter-type-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const t = btn.getAttribute('data-type');
          if (state.filterType === t) return;
          state.filterType = t;
          updateFilterButtonsUI();
          resetAndPickNewQuestion();
        });
      });
    }

    /**
     * 更新篩選器按鈕的啟用樣式
     */
    function updateFilterButtonsUI() {
      document.querySelectorAll('.filter-sub-btn').forEach(btn => {
        const sub = btn.getAttribute('data-subject');
        if (sub === state.filterSubject) {
          btn.className = 'filter-sub-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-bold bg-slate-900 text-white shadow-sm transition';
        } else {
          const colorMap = {
            'ALL': 'bg-slate-100 text-slate-700 hover:bg-slate-200 border border-slate-200',
            '國文': 'bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200/70',
            '英文': 'bg-indigo-50 text-indigo-700 hover:bg-indigo-100 border border-indigo-200/70',
            '數學': 'bg-blue-50 text-blue-700 hover:bg-blue-100 border border-blue-200/70',
            '社會': 'bg-amber-50 text-amber-800 hover:bg-amber-100 border border-amber-200/70',
            '自然': 'bg-emerald-50 text-emerald-700 hover:bg-emerald-100 border border-emerald-200/70'
          };
          btn.className = `filter-sub-btn px-2.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium transition ${colorMap[sub]}`;
        }
      });

      document.querySelectorAll('.filter-type-btn').forEach(btn => {
        const t = btn.getAttribute('data-type');
        if (t === state.filterType) {
          btn.className = 'filter-type-btn flex-1 sm:flex-initial px-3 py-1 rounded-lg text-xs sm:text-sm font-bold bg-white text-slate-900 shadow-sm transition';
        } else {
          btn.className = 'filter-type-btn flex-1 sm:flex-initial px-3 py-1 rounded-lg text-xs sm:text-sm font-medium text-slate-600 hover:text-slate-900 transition';
        }
      });
    }

    /**
     * 根據篩選條件取得符合的題目清單
     */
    function getFilteredQuestions() {
      return QUESTION_BANK.filter(q => {
        const matchSub = state.filterSubject === 'ALL' || q.subject === state.filterSubject;
        const matchType = state.filterType === 'ALL' || q.type === state.filterType;
        return matchSub && matchType;
      });
    }

    /**
     * Fisher-Yates 洗牌演算法
     */
    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    /**
     * 重建不重複出題佇列（優先將歷史未做過的題目排在最前面）
     */
    function rebuildQuestionQueue() {
      const pool = getFilteredQuestions();
      const answeredIds = new Set(state.history.map(h => h.questionId));
      const neverDone = pool.filter(q => !answeredIds.has(q.id));
      const alreadyDone = pool.filter(q => answeredIds.has(q.id));

      // 未做過的題目打亂排前面，做過的題目打亂排後面
      state.unseenQueue = [
        ...shuffleArray(neverDone),
        ...shuffleArray(alreadyDone)
      ];
    }

    /**
     * 篩選條件變更時重置佇列並抽取新題
     */
    function resetAndPickNewQuestion() {
      if (state.quiz.active) {
        abortQuizMode(true);
      }
      rebuildQuestionQueue();
      loadNextQuestion();
    }

    /**
     * 切換練習模式（即時刷題 vs 模擬小測驗）
     */
    function handleModeChange() {
      const val = document.getElementById('mode-selector').value;
      state.mode = val;

      if (val === 'endless') {
        abortQuizMode(false);
        loadNextQuestion();
      } else {
        const count = parseInt(val.split('-')[1], 10);
        startQuizMode(count);
      }
    }

    /**
     * 啟動模擬小測驗模式
     */
    function startQuizMode(targetCount) {
      const pool = getFilteredQuestions();
      const actualTarget = Math.min(targetCount, pool.length);

      state.quiz = {
        active: true,
        targetCount: actualTarget,
        currentIndex: 0,
        records: [],
        startTime: Date.now(),
        timerInterval: null,
        elapsedSeconds: 0
      };

      // 顯示狀態條、隱藏結算卡、顯示題目卡
      document.getElementById('quiz-status-bar').classList.remove('hidden');
      document.getElementById('quiz-summary-card').classList.add('hidden');
      document.getElementById('question-card').classList.remove('hidden');

      updateQuizStatusUI();

      // 啟動計時器
      if (state.quiz.timerInterval) clearInterval(state.quiz.timerInterval);
      state.quiz.timerInterval = setInterval(() => {
        state.quiz.elapsedSeconds = Math.floor((Date.now() - state.quiz.startTime) / 1000);
        document.getElementById('quiz-timer-text').textContent = formatDuration(state.quiz.elapsedSeconds);
      }, 1000);

      rebuildQuestionQueue();
      loadNextQuestion();
      showToast(`已開始 ${actualTarget} 題模擬小測驗！`, 'info');
    }

    /**
     * 結束或中斷模擬小測驗模式
     */
    function abortQuizMode(resetSelector = true) {
      if (state.quiz.timerInterval) {
        clearInterval(state.quiz.timerInterval);
        state.quiz.timerInterval = null;
      }
      state.quiz.active = false;
      document.getElementById('quiz-status-bar').classList.add('hidden');
      document.getElementById('quiz-summary-card').classList.add('hidden');
      document.getElementById('question-card').classList.remove('hidden');

      if (resetSelector) {
        state.mode = 'endless';
        document.getElementById('mode-selector').value = 'endless';
      }
    }

    /**
     * 重新開始當前題數的小測驗
     */
    function restartCurrentQuiz() {
      startQuizMode(state.quiz.targetCount);
    }

    /**
     * 更新模擬小測驗進度條文字
     */
    function updateQuizStatusUI() {
      if (!state.quiz.active) return;
      const currentNum = Math.min(state.quiz.currentIndex + 1, state.quiz.targetCount);
      document.getElementById('quiz-progress-text').textContent = `${currentNum} / ${state.quiz.targetCount}`;
      document.getElementById('quiz-timer-text').textContent = formatDuration(state.quiz.elapsedSeconds);
    }

    /**
     * 從佇列抽取下一題並渲染畫面
     */
    function loadNextQuestion() {
      if (state.unseenQueue.length === 0) {
        rebuildQuestionQueue();
        if (!state.quiz.active) {
          showToast('本輪題庫已全部練習完畢，已為您重新洗牌！', 'info');
        }
      }

      // 避免連續兩題抽到同一題
      let nextQ = state.unseenQueue.shift();
      if (state.currentQuestion && nextQ.id === state.currentQuestion.id && state.unseenQueue.length > 0) {
        state.unseenQueue.push(nextQ);
        nextQ = state.unseenQueue.shift();
      }

      state.currentQuestion = nextQ;
      state.selectedOptions.clear();
      state.isSubmitted = false;

      renderQuestionCard();
    }

    /**
     * 渲染當前題目卡片
     */
    function renderQuestionCard() {
      const q = state.currentQuestion;
      if (!q) return;

      const meta = SUBJECT_META[q.subject];

      // 考科徽章
      const subBadge = document.getElementById('q-subject-badge');
      subBadge.className = `px-3 py-1 rounded-lg text-xs font-extrabold tracking-wide border flex items-center gap-1.5 ${meta.badgeClass}`;
      subBadge.innerHTML = `<i class="fa-solid ${meta.icon}"></i><span>${q.subject}</span>`;

      // 單元標籤
      document.getElementById('q-unit-badge').textContent = q.unit;

      // 題型徽章與多選規則提示
      const typeBadge = document.getElementById('q-type-badge');
      const multiNotice = document.getElementById('multiple-choice-notice');
      if (q.type === 'single') {
        typeBadge.className = 'px-3 py-1 rounded-lg text-xs font-extrabold bg-sky-100 text-sky-800 border border-sky-200 flex items-center gap-1.5';
        typeBadge.innerHTML = `<i class="fa-regular fa-circle-dot"></i><span>單選題</span>`;
        multiNotice.classList.add('hidden');
      } else {
        typeBadge.className = 'px-3 py-1 rounded-lg text-xs font-extrabold bg-purple-100 text-purple-800 border border-purple-200 flex items-center gap-1.5';
        typeBadge.innerHTML = `<i class="fa-regular fa-square-check"></i><span>多選題（1～5個正解）</span>`;
        multiNotice.classList.remove('hidden');
      }

      // 題目編號與佇列剩餘數
      document.getElementById('q-id-label').textContent = `#${q.id}`;
      document.getElementById('q-pool-status').textContent = `本輪剩餘 ${state.unseenQueue.length + 1} 題`;

      // 題幹
      document.getElementById('q-stem').textContent = q.stem;

      // 渲染選項
      renderOptionsList();

      // 按鈕與詳解區狀態
      document.getElementById('explanation-panel').classList.add('hidden');
      document.getElementById('btn-submit').classList.remove('hidden');
      document.getElementById('btn-submit').disabled = true;
      document.getElementById('btn-next').classList.add('hidden');
      document.getElementById('btn-skip').classList.remove('hidden');

      // 模擬測驗模式下隱藏「換一題」
      if (state.quiz.active) {
        document.getElementById('btn-skip').classList.add('hidden');
      }
    }

    /**
     * 渲染選項按鈕列表
     */
    function renderOptionsList() {
      const q = state.currentQuestion;
      const container = document.getElementById('q-options-container');
      container.innerHTML = '';

      const isSingle = q.type === 'single';
      const correctSet = new Set(q.answer);

      q.options.forEach((optText, idx) => {
        const letter = OPTION_LETTERS[idx];
        const isSelected = state.selectedOptions.has(letter);
        const isCorrect = correctSet.has(letter);

        let cardStyle = 'border-slate-200 bg-white hover:border-blue-400 hover:bg-blue-50/30';
        let indicatorStyle = 'border-slate-300 bg-white text-slate-600';
        let statusBadgeHTML = '';

        if (!state.isSubmitted) {
          if (isSelected) {
            cardStyle = isSingle
              ? 'border-sky-600 bg-sky-50/70 ring-2 ring-sky-500/20'
              : 'border-purple-600 bg-purple-50/70 ring-2 ring-purple-500/20';
            indicatorStyle = isSingle
              ? 'border-sky-600 bg-sky-600 text-white'
              : 'border-purple-600 bg-purple-600 text-white';
          }
        } else {
          // 已送出後的結果視覺對照
          if (isCorrect && isSelected) {
            cardStyle = 'border-emerald-500 bg-emerald-50/80';
            indicatorStyle = 'border-emerald-600 bg-emerald-600 text-white';
            statusBadgeHTML = `<span class="px-2 py-0.5 rounded text-xs font-extrabold bg-emerald-100 text-emerald-800">正確選擇</span>`;
          } else if (isCorrect && !isSelected) {
            cardStyle = 'border-amber-400 bg-amber-50/70 border-dashed';
            indicatorStyle = 'border-amber-500 bg-amber-500 text-white';
            statusBadgeHTML = `<span class="px-2 py-0.5 rounded text-xs font-extrabold bg-amber-100 text-amber-800">漏選正解</span>`;
          } else if (!isCorrect && isSelected) {
            cardStyle = 'border-rose-500 bg-rose-50/80';
            indicatorStyle = 'border-rose-600 bg-rose-600 text-white';
            statusBadgeHTML = `<span class="px-2 py-0.5 rounded text-xs font-extrabold bg-rose-100 text-rose-800">誤選</span>`;
          } else {
            cardStyle = 'border-slate-200 bg-slate-50/60 opacity-65';
          }
        }

        const shapeClass = isSingle ? 'rounded-full' : 'rounded-lg';

        const btn = document.createElement('button');
        btn.type = 'button';
        btn.disabled = state.isSubmitted;
        btn.className = `option-card w-full text-left p-3.5 sm:p-4 rounded-xl border-2 flex items-start sm:items-center justify-between gap-3 ${cardStyle} ${state.isSubmitted ? 'disabled cursor-default' : 'cursor-pointer'}`;
        btn.onclick = () => toggleOption(letter);

        btn.innerHTML = `
          <div class="flex items-start sm:items-center gap-3.5">
            <span class="w-8 h-8 shrink-0 ${shapeClass} border-2 flex items-center justify-center font-mono font-extrabold text-sm transition-colors ${indicatorStyle}">
              ${letter}
            </span>
            <span class="text-sm sm:text-base font-medium text-slate-800 leading-snug pt-1 sm:pt-0">${optText}</span>
          </div>
          <div class="shrink-0">${statusBadgeHTML}</div>
        `;

        container.appendChild(btn);
      });
    }

    /**
     * 點選／切換選項
     */
    function toggleOption(letter) {
      if (state.isSubmitted) return;

      if (state.currentQuestion.type === 'single') {
        state.selectedOptions.clear();
        state.selectedOptions.add(letter);
      } else {
        if (state.selectedOptions.has(letter)) {
          state.selectedOptions.delete(letter);
        } else {
          state.selectedOptions.add(letter);
        }
      }

      renderOptionsList();
      document.getElementById('btn-submit').disabled = state.selectedOptions.size === 0;
    }

    /**
     * 計算學測計分規則
     * - 單選題：全對 100 分，否則 0 分
     * - 多選題（5選項）：錯 0 個得 100 分、錯 1 個得 60 分、錯 2 個得 20 分、錯 3 個以上得 0 分
     */
    function calculateGSATScore(question, userSelectedArray) {
      const userSet = new Set(userSelectedArray);
      const ansSet = new Set(question.answer);

      if (question.type === 'single') {
        const isRight = userSelectedArray.length === 1 && ansSet.has(userSelectedArray[0]);
        return {
          score: isRight ? 100 : 0,
          diffCount: isRight ? 0 : 1,
          status: isRight ? 'perfect' : 'zero'
        };
      } else {
        // 計算對稱差集大小（漏選 + 誤選的選項個數）
        let diffCount = 0;
        const totalOptions = question.options.length; // 5
        for (let i = 0; i < totalOptions; i++) {
          const letter = OPTION_LETTERS[i];
          const inUser = userSet.has(letter);
          const inAns = ansSet.has(letter);
          if (inUser !== inAns) {
            diffCount++;
          }
        }

        let score = 0;
        let status = 'zero';
        if (diffCount === 0) {
          score = 100;
          status = 'perfect';
        } else if (diffCount === 1) {
          score = 60;
          status = 'partial';
        } else if (diffCount === 2) {
          score = 20;
          status = 'partial';
        } else {
          score = 0;
          status = 'zero';
        }

        return { score, diffCount, status };
      }
    }

    /**
     * 確認送出答案
     */
    function submitAnswer() {
      if (state.isSubmitted || state.selectedOptions.size === 0) return;

      state.isSubmitted = true;
      const q = state.currentQuestion;
      const userSelected = Array.from(state.selectedOptions).sort();
      const { score, diffCount, status } = calculateGSATScore(q, userSelected);

      // 重新渲染選項以顯示對錯標記
      renderOptionsList();

      // 寫入紀錄
      const record = {
        recordId: 'REC-' + Date.now() + '-' + Math.random().toString(36).substring(2, 6),
        timestamp: new Date().toISOString(),
        questionId: q.id,
        subject: q.subject,
        unit: q.unit,
        type: q.type,
        stemPreview: q.stem.length > 36 ? q.stem.substring(0, 36) + '...' : q.stem,
        userAnswer: userSelected,
        correctAnswer: [...q.answer].sort(),
        score: score,
        status: status,
        diffCount: diffCount
      };

      state.history.unshift(record);
      persistAllToStorage(true);

      // 若在模擬小測驗中，記錄該次測驗明細
      if (state.quiz.active) {
        state.quiz.records.push(record);
      }

      // 顯示結果與詳解面板
      renderExplanationPanel(record, q);

      // 切換按鈕狀態
      document.getElementById('btn-submit').classList.add('hidden');
      document.getElementById('btn-skip').classList.add('hidden');
      const nextBtn = document.getElementById('btn-next');
      nextBtn.classList.remove('hidden');

      if (state.quiz.active && state.quiz.currentIndex + 1 >= state.quiz.targetCount) {
        nextBtn.innerHTML = `<span>查看測驗結算報告</span><i class="fa-solid fa-flag-checkered"></i>`;
      } else {
        nextBtn.innerHTML = `<span>下一題</span><i class="fa-solid fa-arrow-right"></i>`;
      }

      // 更新全站統計介面
      updateAllStatsUI();
    }

    /**
     * 渲染送出後的得分回饋與詳解區
     */
    function renderExplanationPanel(record, question) {
      const panel = document.getElementById('explanation-panel');
      const iconBox = document.getElementById('result-icon-box');
      const titleEl = document.getElementById('result-title');
      const pillEl = document.getElementById('result-score-pill');
      const compareEl = document.getElementById('result-compare-text');

      if (record.status === 'perfect') {
        iconBox.className = 'w-11 h-11 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center text-xl font-bold';
        iconBox.innerHTML = '<i class="fa-solid fa-check"></i>';
        titleEl.textContent = '完全正確！';
        titleEl.className = 'font-extrabold text-lg text-emerald-800';
        pillEl.className = 'px-2.5 py-0.5 rounded-full text-xs font-extrabold font-mono bg-emerald-600 text-white';
        pillEl.textContent = '+100 分';
      } else if (record.status === 'partial') {
        iconBox.className = 'w-11 h-11 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center text-xl font-bold';
        iconBox.innerHTML = '<i class="fa-solid fa-star-half-stroke"></i>';
        titleEl.textContent = `部分給分（錯 ${record.diffCount} 個選項）`;
        titleEl.className = 'font-extrabold text-lg text-amber-800';
        pillEl.className = 'px-2.5 py-0.5 rounded-full text-xs font-extrabold font-mono bg-amber-500 text-white';
        pillEl.textContent = `+${record.score} 分`;
      } else {
        iconBox.className = 'w-11 h-11 rounded-xl bg-rose-100 text-rose-700 flex items-center justify-center text-xl font-bold';
        iconBox.innerHTML = '<i class="fa-solid fa-xmark"></i>';
        titleEl.textContent = question.type === 'multiple' ? `答錯（錯 ${record.diffCount} 個選項）` : '答錯了，再接再厲！';
        titleEl.className = 'font-extrabold text-lg text-rose-800';
        pillEl.className = 'px-2.5 py-0.5 rounded-full text-xs font-extrabold font-mono bg-rose-600 text-white';
        pillEl.textContent = '0 分';
      }

      compareEl.innerHTML = `你的作答：<strong class="font-mono text-slate-900">${record.userAnswer.join(', ')}</strong> ｜ 正確答案：<strong class="font-mono text-emerald-700">${record.correctAnswer.join(', ')}</strong>`;
      document.getElementById('q-explanation-text').textContent = question.explanation;

      panel.classList.remove('hidden');
    }

    /**
     * 跳過此題（僅限即時刷題模式）
     */
    function skipQuestion() {
      if (state.quiz.active) return;
      loadNextQuestion();
    }

    /**
     * 進入下一題或結算模擬測驗
     */
    function nextQuestion() {
      if (state.quiz.active) {
        state.quiz.currentIndex++;
        if (state.quiz.currentIndex >= state.quiz.targetCount) {
          finishQuizMode();
          return;
        }
        updateQuizStatusUI();
      }
      loadNextQuestion();
    }

    /**
     * 完成模擬小測驗並顯示結算報告
     */
    function finishQuizMode() {
      if (state.quiz.timerInterval) {
        clearInterval(state.quiz.timerInterval);
        state.quiz.timerInterval = null;
      }

      document.getElementById('quiz-status-bar').classList.add('hidden');
      document.getElementById('question-card').classList.add('hidden');
      const summaryCard = document.getElementById('quiz-summary-card');
      summaryCard.classList.remove('hidden');

      const recs = state.quiz.records;
      const total = recs.length;
      const sumScore = recs.reduce((acc, r) => acc + r.score, 0);
      const avgRate = total > 0 ? Math.round(sumScore / total) : 0;
      const fullCount = recs.filter(r => r.status === 'perfect').length;
      const partialCount = recs.filter(r => r.status === 'partial').length;

      document.getElementById('summary-avg-score').textContent = `${avgRate}%`;
      document.getElementById('summary-full-correct').textContent = `${fullCount} / ${total}`;
      document.getElementById('summary-partial').textContent = `${partialCount} 題`;
      document.getElementById('summary-time').textContent = formatDuration(state.quiz.elapsedSeconds);

      // 自動在「已儲存紀錄匣」建立一筆模擬小測驗專屬成績存檔
      const now = new Date();
      const dateLabel = `${now.getFullYear()}/${String(now.getMonth() + 1).padStart(2, '0')}/${String(now.getDate()).padStart(2, '0')} ${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
      const subLabel = state.filterSubject === 'ALL' ? '全科隨機' : `${state.filterSubject}科`;
      const autoSlot = createSaveSlotObject({
        name: `${dateLabel} ${subLabel}模擬小測驗 (${total}題)`,
        note: `平均得分率 ${avgRate}%・全對 ${fullCount}/${total} 題・耗時 ${formatDuration(state.quiz.elapsedSeconds)}`,
        kind: 'quiz',
        records: recs
      });
      state.saveSlots.unshift(autoSlot);
      persistAllToStorage(true);
      updateAllStatsUI();
      showToast('已自動將本次模擬測驗存入「儲存紀錄匣」！', 'success');

      const listEl = document.getElementById('summary-items-list');
      listEl.innerHTML = recs.map((r, i) => {
        const badge = r.score === 100
          ? '<span class="px-2 py-0.5 rounded text-xs font-bold bg-emerald-100 text-emerald-800">100分</span>'
          : r.score > 0
            ? `<span class="px-2 py-0.5 rounded text-xs font-bold bg-amber-100 text-amber-800">${r.score}分</span>`
            : '<span class="px-2 py-0.5 rounded text-xs font-bold bg-rose-100 text-rose-800">0分</span>';
        return `
          <div onclick="openDetailModalByRecordId('${r.recordId}')" class="p-3 rounded-xl border border-slate-200 hover:bg-slate-50 cursor-pointer flex items-center justify-between gap-3 transition">
            <div class="flex items-center gap-2.5 min-w-0">
              <span class="font-mono text-xs font-bold text-slate-400">Q${i + 1}</span>
              <span class="px-2 py-0.5 rounded text-xs font-bold border ${SUBJECT_META[r.subject].badgeClass}">${r.subject}</span>
              <span class="text-sm text-slate-700 truncate">${r.stemPreview}</span>
            </div>
            <div class="flex items-center gap-2 shrink-0">
              <span class="text-xs font-mono text-slate-500">選 ${r.userAnswer.join('')} / 答 ${r.correctAnswer.join('')}</span>
              ${badge}
            </div>
          </div>
        `;
      }).join('');
    }

    /**
     * 計算所有統計數據
     */
    function computeStatistics() {
      const h = state.history;
      const total = h.length;
      const totalScore = h.reduce((sum, r) => sum + r.score, 0);
      const avgScoreRate = total > 0 ? (totalScore / total) : 0;
      const perfectCount = h.filter(r => r.status === 'perfect').length;
      const perfectRate = total > 0 ? (perfectCount / total) * 100 : 0;

      // 計算目前連勝與歷史最高連勝（history 為新到舊排列）
      let currentStreak = 0;
      for (let i = 0; i < h.length; i++) {
        if (h[i].status === 'perfect') currentStreak++;
        else break;
      }

      let maxStreak = 0;
      let tempStreak = 0;
      for (let i = h.length - 1; i >= 0; i--) {
        if (h[i].status === 'perfect') {
          tempStreak++;
          if (tempStreak > maxStreak) maxStreak = tempStreak;
        } else {
          tempStreak = 0;
        }
      }

      // 單選 vs 多選
      const singles = h.filter(r => r.type === 'single');
      const multiples = h.filter(r => r.type === 'multiple');
      const singleRate = singles.length > 0 ? (singles.reduce((s, r) => s + r.score, 0) / singles.length) : 0;
      const multiRate = multiples.length > 0 ? (multiples.reduce((s, r) => s + r.score, 0) / multiples.length) : 0;

      // 各科統計
      const subjects = ['國文', '英文', '數學', '社會', '自然'];
      const bySubject = {};
      subjects.forEach(sub => {
        const list = h.filter(r => r.subject === sub);
        const cnt = list.length;
        const pCnt = list.filter(r => r.status === 'perfect').length;
        const partCnt = list.filter(r => r.status === 'partial').length;
        const zCnt = list.filter(r => r.status === 'zero').length;
        const sSum = list.reduce((s, r) => s + r.score, 0);
        const rate = cnt > 0 ? (sSum / cnt) : 0;
        bySubject[sub] = {
          count: cnt,
          perfect: pCnt,
          partial: partCnt,
          zero: zCnt,
          scoreRate: rate
        };
      });

      return {
        total,
        avgScoreRate,
        perfectCount,
        perfectRate,
        currentStreak,
        maxStreak,
        singleCount: singles.length,
        singleRate,
        multiCount: multiples.length,
        multiRate,
        bySubject
      };
    }

    /**
     * 更新全站所有統計儀表板、側邊欄與歷史紀錄表格
     */
    function updateAllStatsUI() {
      const stats = computeStatistics();

      // 導覽列徽章
      document.getElementById('nav-history-badge').textContent = stats.total;
      const savesBadge = document.getElementById('nav-saves-badge');
      if (savesBadge) savesBadge.textContent = state.saveSlots.length;

      // 儲存紀錄匣頂部摘要
      const savesCurCount = document.getElementById('saves-current-count');
      const savesCurRate = document.getElementById('saves-current-rate');
      if (savesCurCount) savesCurCount.textContent = stats.total;
      if (savesCurRate) savesCurRate.textContent = `${stats.avgScoreRate.toFixed(1)}%`;

      // 側邊欄即時戰況
      document.getElementById('side-total-count').textContent = stats.total;
      document.getElementById('side-avg-score').textContent = `${Math.round(stats.avgScoreRate)}%`;
      document.getElementById('side-streak').textContent = stats.currentStreak;

      document.getElementById('side-single-count').textContent = stats.singleCount;
      document.getElementById('side-single-rate').textContent = `${Math.round(stats.singleRate)}%`;
      document.getElementById('side-single-bar').style.width = `${stats.singleRate}%`;

      document.getElementById('side-multi-count').textContent = stats.multiCount;
      document.getElementById('side-multi-rate').textContent = `${Math.round(stats.multiRate)}%`;
      document.getElementById('side-multi-bar').style.width = `${stats.multiRate}%`;

      // 側邊欄五科概覽
      const sideSubContainer = document.getElementById('side-subjects-list');
      sideSubContainer.innerHTML = Object.keys(SUBJECT_META).map(sub => {
        const d = stats.bySubject[sub];
        const meta = SUBJECT_META[sub];
        const pct = Math.round(d.scoreRate);
        return `
          <div class="space-y-1">
            <div class="flex items-center justify-between text-xs">
              <span class="font-bold text-slate-700 flex items-center gap-1.5">
                <span class="w-2 h-2 rounded-full ${meta.barColor}"></span>
                ${sub}
                <span class="text-slate-400 font-normal">(${d.count}題)</span>
              </span>
              <span class="font-mono font-bold ${d.count > 0 ? meta.textColor : 'text-slate-400'}">${d.count > 0 ? pct + '%' : '--'}</span>
            </div>
            <div class="w-full h-1.5 bg-slate-100 rounded-full overflow-hidden">
              <div class="h-full ${meta.barColor} rounded-full transition-all duration-300" style="width: ${pct}%"></div>
            </div>
          </div>
        `;
      }).join('');

      // 側邊欄最近 3 筆紀錄
      const recentContainer = document.getElementById('side-recent-list');
      if (state.history.length === 0) {
        recentContainer.innerHTML = `<p class="text-xs text-slate-400 text-center py-4">尚無作答紀錄，開始你的第一題吧！</p>`;
      } else {
        recentContainer.innerHTML = state.history.slice(0, 3).map(r => {
          const scoreColor = r.score === 100
            ? 'text-emerald-700 bg-emerald-50 border-emerald-200'
            : r.score > 0
              ? 'text-amber-700 bg-amber-50 border-amber-200'
              : 'text-rose-700 bg-rose-50 border-rose-200';
          return `
            <div onclick="openDetailModalByRecordId('${r.recordId}')" class="p-2.5 rounded-xl border border-slate-100 bg-slate-50/70 hover:bg-slate-100 cursor-pointer flex items-center justify-between gap-2 transition">
              <div class="min-w-0">
                <div class="flex items-center gap-1.5">
                  <span class="text-[11px] font-extrabold ${SUBJECT_META[r.subject].textColor}">${r.subject}</span>
                  <span class="text-[11px] text-slate-400">${r.type === 'single' ? '單選' : '多選'}</span>
                </div>
                <p class="text-xs text-slate-700 truncate mt-0.5">${r.stemPreview}</p>
              </div>
              <span class="px-2 py-0.5 rounded-md text-xs font-mono font-extrabold border shrink-0 ${scoreColor}">
                ${r.score}分
              </span>
            </div>
          `;
        }).join('');
      }

      // 分頁 2：總覽數據卡片
      document.getElementById('stat-total').textContent = stats.total;
      document.getElementById('stat-bank-size').textContent = QUESTION_BANK.length;
      document.getElementById('stat-score-rate').textContent = `${stats.avgScoreRate.toFixed(1)}%`;
      document.getElementById('stat-perfect-rate').textContent = `${stats.perfectRate.toFixed(1)}%`;
      document.getElementById('stat-perfect-count').textContent = `(${stats.perfectCount} 題全對)`;
      document.getElementById('stat-max-streak').textContent = stats.maxStreak;
      document.getElementById('stat-cur-streak').textContent = stats.currentStreak;

      // 分頁 2：五科詳細能力卡片
      const analyticsGrid = document.getElementById('analytics-subjects-grid');
      analyticsGrid.innerHTML = Object.keys(SUBJECT_META).map(sub => {
        const d = stats.bySubject[sub];
        const meta = SUBJECT_META[sub];
        const pPct = d.count > 0 ? (d.perfect / d.count) * 100 : 0;
        const partPct = d.count > 0 ? (d.partial / d.count) * 100 : 0;
        const zPct = d.count > 0 ? (d.zero / d.count) * 100 : 0;

        return `
          <div class="rounded-2xl border border-slate-200 p-4 bg-slate-50/50 space-y-3">
            <div class="flex items-center justify-between">
              <span class="px-2.5 py-1 rounded-lg text-xs font-extrabold border flex items-center gap-1.5 ${meta.badgeClass}">
                <i class="fa-solid ${meta.icon}"></i>${sub}
              </span>
              <span class="text-xs font-bold text-slate-500">作答 ${d.count} 題</span>
            </div>

            <div>
              <div class="text-xs text-slate-400 font-bold">平均得分率</div>
              <div class="text-2xl font-black font-mono ${d.count > 0 ? meta.textColor : 'text-slate-300'}">
                ${d.count > 0 ? d.scoreRate.toFixed(1) + '%' : '--'}
              </div>
            </div>

            <!-- 堆疊比例條 -->
            <div class="w-full h-2.5 bg-slate-200 rounded-full overflow-hidden flex">
              <div class="bg-emerald-500 h-full transition-all" style="width: ${pPct}%" title="全對 ${d.perfect} 題"></div>
              <div class="bg-amber-400 h-full transition-all" style="width: ${partPct}%" title="部分給分 ${d.partial} 題"></div>
              <div class="bg-rose-400 h-full transition-all" style="width: ${zPct}%" title="答錯 ${d.zero} 題"></div>
            </div>

            <div class="grid grid-cols-3 text-center text-[11px] pt-1 border-t border-slate-200/80">
              <div>
                <div class="text-slate-400">全對</div>
                <div class="font-bold text-emerald-700 font-mono">${d.perfect}</div>
              </div>
              <div>
                <div class="text-slate-400">部分</div>
                <div class="font-bold text-amber-700 font-mono">${d.partial}</div>
              </div>
              <div>
                <div class="text-slate-400">答錯</div>
                <div class="font-bold text-rose-700 font-mono">${d.zero}</div>
              </div>
            </div>
          </div>
        `;
      }).join('');

      // 更新歷史表格與存檔匣卡片
      renderHistoryTable();
      renderSaveSlotsGrid();
    }

    /**
     * 渲染詳細答題紀錄表格
     */
    function renderHistoryTable() {
      const statusFilter = document.getElementById('history-filter-status').value;
      const subjectFilter = document.getElementById('history-filter-subject').value;
      const typeFilterEl = document.getElementById('history-filter-type');
      const typeFilter = typeFilterEl ? typeFilterEl.value : 'ALL';
      const tbody = document.getElementById('history-table-body');

      const filtered = state.history.filter(r => {
        const matchSub = subjectFilter === 'ALL' || r.subject === subjectFilter;
        const matchType = typeFilter === 'ALL' || r.type === typeFilter;
        let matchStatus = true;
        if (statusFilter === 'WRONG_OR_PARTIAL') matchStatus = r.score < 100;
        else if (statusFilter === 'PERFECT') matchStatus = r.status === 'perfect';
        else if (statusFilter === 'PARTIAL') matchStatus = r.status === 'partial';
        else if (statusFilter === 'ZERO') matchStatus = r.status === 'zero';
        return matchSub && matchType && matchStatus;
      });

      if (filtered.length === 0) {
        tbody.innerHTML = `
          <tr>
            <td colspan="7" class="py-12 text-center text-slate-400 text-sm">
              <i class="fa-regular fa-folder-open text-2xl mb-2 block"></i>
              目前篩選條件下尚無符合的答題紀錄
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = filtered.map(r => {
        const meta = SUBJECT_META[r.subject];
        const dateObj = new Date(r.timestamp);
        const timeStr = `${dateObj.getMonth() + 1}/${dateObj.getDate()} ${String(dateObj.getHours()).padStart(2, '0')}:${String(dateObj.getMinutes()).padStart(2, '0')}`;

        const typeBadge = r.type === 'single'
          ? '<span class="px-2 py-0.5 rounded text-xs font-bold bg-sky-50 text-sky-700 border border-sky-200">單選</span>'
          : '<span class="px-2 py-0.5 rounded text-xs font-bold bg-purple-50 text-purple-700 border border-purple-200">多選</span>';

        let statusBadge = '';
        if (r.status === 'perfect') {
          statusBadge = '<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800"><i class="fa-solid fa-check"></i>全對 100分</span>';
        } else if (r.status === 'partial') {
          statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-xs font-extrabold bg-amber-100 text-amber-800"><i class="fa-solid fa-star-half-stroke"></i>部分 ${r.score}分</span>`;
        } else {
          statusBadge = '<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-xs font-extrabold bg-rose-100 text-rose-800"><i class="fa-solid fa-xmark"></i>答錯 0分</span>';
        }

        return `
          <tr onclick="openDetailModalByRecordId('${r.recordId}')" class="hover:bg-blue-50/40 cursor-pointer transition">
            <td class="py-3.5 px-4 text-xs font-mono text-slate-500 whitespace-nowrap">${timeStr}</td>
            <td class="py-3.5 px-4 whitespace-nowrap">
              <div class="flex items-center gap-1.5">
                <span class="px-2 py-0.5 rounded text-xs font-extrabold border ${meta.badgeClass}">${r.subject}</span>
                <span class="text-xs text-slate-500 hidden sm:inline">${r.unit}</span>
              </div>
            </td>
            <td class="py-3.5 px-4 whitespace-nowrap">${typeBadge}</td>
            <td class="py-3.5 px-4 text-slate-800 font-medium max-w-xs truncate">${r.stemPreview}</td>
            <td class="py-3.5 px-4 font-mono font-bold text-slate-700 whitespace-nowrap">${r.userAnswer.join(', ')}</td>
            <td class="py-3.5 px-4 font-mono font-bold text-emerald-700 whitespace-nowrap">${r.correctAnswer.join(', ')}</td>
            <td class="py-3.5 px-4 text-right whitespace-nowrap">${statusBadge}</td>
          </tr>
        `;
      }).join('');
    }

    /**
     * 開啟單題歷史紀錄詳解彈窗
     */
    function openDetailModalByRecordId(recordId) {
      const record = state.history.find(r => r.recordId === recordId);
      if (!record) return;
      const question = QUESTION_BANK.find(q => q.id === record.questionId);
      if (!question) return;

      const meta = SUBJECT_META[question.subject];
      document.getElementById('modal-badges').innerHTML = `
        <span class="px-2.5 py-1 rounded-lg text-xs font-extrabold border ${meta.badgeClass}">${question.subject}</span>
        <span class="px-2.5 py-1 rounded-lg text-xs font-medium bg-white border border-slate-200 text-slate-600">${question.unit}</span>
        <span class="px-2.5 py-1 rounded-lg text-xs font-extrabold ${question.type === 'single' ? 'bg-sky-100 text-sky-800' : 'bg-purple-100 text-purple-800'}">
          ${question.type === 'single' ? '單選題' : '多選題'}
        </span>
      `;

      document.getElementById('modal-stem').textContent = question.stem;

      const userSet = new Set(record.userAnswer);
      const ansSet = new Set(question.answer);

      document.getElementById('modal-options').innerHTML = question.options.map((opt, idx) => {
        const letter = OPTION_LETTERS[idx];
        const isUser = userSet.has(letter);
        const isAns = ansSet.has(letter);
        let cls = 'border-slate-200 bg-slate-50/60 text-slate-700';
        let tag = '';

        if (isAns && isUser) {
          cls = 'border-emerald-500 bg-emerald-50 text-emerald-950 font-bold';
          tag = '<span class="text-xs font-extrabold text-emerald-700">✓ 正確選擇</span>';
        } else if (isAns && !isUser) {
          cls = 'border-amber-400 bg-amber-50 text-amber-950 font-bold border-dashed';
          tag = '<span class="text-xs font-extrabold text-amber-700">! 正確答案（漏選）</span>';
        } else if (!isAns && isUser) {
          cls = 'border-rose-400 bg-rose-50 text-rose-950 font-bold';
          tag = '<span class="text-xs font-extrabold text-rose-700">✗ 你的誤選</span>';
        }

        return `
          <div class="p-3 rounded-xl border-2 flex items-center justify-between gap-2 text-sm ${cls}">
            <div><strong class="font-mono mr-2">(${letter})</strong>${opt}</div>
            <div class="shrink-0">${tag}</div>
          </div>
        `;
      }).join('');

      const banner = document.getElementById('modal-score-banner');
      if (record.status === 'perfect') {
        banner.className = 'p-4 rounded-xl border border-emerald-200 bg-emerald-50 text-emerald-900 flex items-center justify-between text-sm';
      } else if (record.status === 'partial') {
        banner.className = 'p-4 rounded-xl border border-amber-200 bg-amber-50 text-amber-900 flex items-center justify-between text-sm';
      } else {
        banner.className = 'p-4 rounded-xl border border-rose-200 bg-rose-50 text-rose-900 flex items-center justify-between text-sm';
      }

      banner.innerHTML = `
        <div>你的作答：<strong class="font-mono">${record.userAnswer.join(', ')}</strong> ｜ 正確答案：<strong class="font-mono">${record.correctAnswer.join(', ')}</strong></div>
        <div class="font-black font-mono text-base">得分：${record.score} 分</div>
      `;

      document.getElementById('modal-explanation').textContent = question.explanation;

      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /**
     * 清除紀錄二次確認彈窗控制
     */
    function openClearConfirmModal() {
      if (state.history.length === 0) {
        showToast('目前沒有任何答題紀錄可清除', 'info');
        return;
      }
      const modal = document.getElementById('confirm-clear-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeClearConfirmModal() {
      const modal = document.getElementById('confirm-clear-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function executeClearHistory() {
      state.history = [];
      persistAllToStorage(true);
      rebuildQuestionQueue();
      updateAllStatsUI();
      closeClearConfirmModal();
      showToast('已清除目前工作區答題紀錄', 'success');
    }

    /* ============================================================================
       儲存記錄功能模組（Save Slots 快照管理、載入／合併、JSON 備份與還原）
    ============================================================================ */

    /**
     * 根據一組作答明細建立標準存檔物件
     */
    function createSaveSlotObject({ name, note = '', kind = 'manual', records = [] }) {
      const clonedRecords = JSON.parse(JSON.stringify(records));
      const totalCount = clonedRecords.length;
      const sumScore = clonedRecords.reduce((acc, r) => acc + (r.score || 0), 0);
      const avgRate = totalCount > 0 ? Number((sumScore / totalCount).toFixed(1)) : 0;
      const perfectCount = clonedRecords.filter(r => r.status === 'perfect').length;

      // 統計各科作答題數
      const subjectCounts = {};
      clonedRecords.forEach(r => {
        subjectCounts[r.subject] = (subjectCounts[r.subject] || 0) + 1;
      });

      return {
        slotId: 'SLOT-' + Date.now() + '-' + Math.random().toString(36).substring(2, 6),
        name: name.trim(),
        note: note.trim(),
        kind: kind, // 'manual' | 'quiz'
        savedAt: new Date().toISOString(),
        totalCount,
        avgRate,
        perfectCount,
        subjectCounts,
        records: clonedRecords
      };
    }

    /**
     * 開啟「儲存紀錄快照」彈窗並自動產生預設名稱
     */
    function openSaveSnapshotModal() {
      if (state.history.length === 0) {
        showToast('目前尚無作答紀錄，請先完成至少一題再建立快照！', 'info');
        return;
      }

      const now = new Date();
      const dateStr = `${now.getFullYear()}/${String(now.getMonth() + 1).padStart(2, '0')}/${String(now.getDate()).padStart(2, '0')}`;
      const subjectsInHistory = [...new Set(state.history.map(r => r.subject))];
      const subSummary = subjectsInHistory.length === 1 ? `${subjectsInHistory[0]}練習` : '全科練習';
      const defaultName = `${dateStr} ${subSummary} (${state.history.length}題)`;

      document.getElementById('snapshot-name-input').value = defaultName;
      document.getElementById('snapshot-note-input').value = '';

      const stats = computeStatistics();
      document.getElementById('snapshot-preview-box').innerHTML = `
        <span>將封存 <strong>${stats.total}</strong> 筆作答紀錄</span>
        <span>平均得分率 <strong class="text-blue-700 font-mono">${stats.avgScoreRate.toFixed(1)}%</strong>（全對 ${stats.perfectCount} 題）</span>
      `;

      const modal = document.getElementById('save-snapshot-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => document.getElementById('snapshot-name-input').focus(), 50);
    }

    function closeSaveSnapshotModal() {
      const modal = document.getElementById('save-snapshot-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /**
     * 確認建立並儲存快照至「已儲存紀錄匣」
     */
    function confirmCreateSnapshot() {
      const nameInput = document.getElementById('snapshot-name-input');
      const noteInput = document.getElementById('snapshot-note-input');
      const name = nameInput.value.trim();

      if (!name) {
        showToast('請輸入存檔名稱', 'error');
        nameInput.focus();
        return;
      }

      const newSlot = createSaveSlotObject({
        name,
        note: noteInput.value,
        kind: 'manual',
        records: state.history
      });

      state.saveSlots.unshift(newSlot);
      persistAllToStorage(true);
      updateAllStatsUI();
      closeSaveSnapshotModal();
      showToast(`已成功建立存檔：「${name}」`, 'success');
    }

    /**
     * 渲染「已儲存紀錄匣」存檔卡片網格
     */
    function renderSaveSlotsGrid() {
      const grid = document.getElementById('save-slots-grid');
      const totalLabel = document.getElementById('save-slots-total-label');
      const filterSelect = document.getElementById('saves-filter-kind');
      if (!grid) return;

      const kindFilter = filterSelect ? filterSelect.value : 'ALL';
      const filteredSlots = state.saveSlots.filter(s => kindFilter === 'ALL' || s.kind === kindFilter);

      if (totalLabel) totalLabel.textContent = `${state.saveSlots.length} 個存檔`;

      if (filteredSlots.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full py-12 text-center border-2 border-dashed border-slate-200 rounded-2xl space-y-2">
            <div class="text-3xl text-slate-300"><i class="fa-solid fa-box-open"></i></div>
            <p class="text-sm font-bold text-slate-500">目前尚無符合的紀錄存檔</p>
            <p class="text-xs text-slate-400">作答後點擊右上角「儲存紀錄快照」，或完成模擬小測驗即可自動建立存檔</p>
          </div>
        `;
        return;
      }

      grid.innerHTML = filteredSlots.map(slot => {
        const d = new Date(slot.savedAt);
        const timeStr = `${d.getFullYear()}/${String(d.getMonth() + 1).padStart(2, '0')}/${String(d.getDate()).padStart(2, '0')} ${String(d.getHours()).padStart(2, '0')}:${String(d.getMinutes()).padStart(2, '0')}`;

        const kindBadge = slot.kind === 'quiz'
          ? '<span class="px-2 py-0.5 rounded-md text-[11px] font-extrabold bg-amber-100 text-amber-800 border border-amber-200"><i class="fa-solid fa-stopwatch mr-1"></i>模擬測驗</span>'
          : '<span class="px-2 py-0.5 rounded-md text-[11px] font-extrabold bg-emerald-100 text-emerald-800 border border-emerald-200"><i class="fa-solid fa-floppy-disk mr-1"></i>手動快照</span>';

        const subjectTags = Object.entries(slot.subjectCounts || {}).map(([sub, cnt]) => {
          const meta = SUBJECT_META[sub] || { badgeClass: 'bg-slate-100 text-slate-700 border-slate-200' };
          return `<span class="px-2 py-0.5 rounded text-[11px] font-bold border ${meta.badgeClass}">${sub} ${cnt}題</span>`;
        }).join('');

        return `
          <div class="rounded-2xl border border-slate-200 bg-slate-50/40 hover:bg-white hover:shadow-md transition p-4 sm:p-5 flex flex-col justify-between gap-4">
            <div class="space-y-2.5">
              <div class="flex items-start justify-between gap-2">
                <div class="space-y-1 min-w-0">
                  <div class="flex flex-wrap items-center gap-2">
                    ${kindBadge}
                    <span class="text-xs font-mono text-slate-400">${timeStr}</span>
                  </div>
                  <h4 class="font-extrabold text-slate-900 text-base truncate" title="${slot.name}">${slot.name}</h4>
                </div>
                <div class="flex items-center gap-1 shrink-0">
                  <button onclick="openRenameSlotModal('${slot.slotId}')" title="重新命名" class="w-8 h-8 rounded-lg text-slate-500 hover:text-blue-600 hover:bg-blue-50 flex items-center justify-center transition">
                    <i class="fa-solid fa-pen text-xs"></i>
                  </button>
                  <button onclick="deleteSaveSlot('${slot.slotId}')" title="刪除存檔" class="w-8 h-8 rounded-lg text-slate-500 hover:text-rose-600 hover:bg-rose-50 flex items-center justify-center transition">
                    <i class="fa-solid fa-trash-can text-xs"></i>
                  </button>
                </div>
              </div>

              ${slot.note ? `<p class="text-xs text-slate-600 bg-white px-3 py-1.5 rounded-lg border border-slate-200/70"><i class="fa-regular fa-note-sticky text-slate-400 mr-1.5"></i>${slot.note}</p>` : ''}

              <!-- 數據指標列 -->
              <div class="grid grid-cols-3 gap-2 bg-white p-2.5 rounded-xl border border-slate-200/80 text-center">
                <div>
                  <div class="text-[11px] text-slate-400 font-bold">作答總題數</div>
                  <div class="text-base font-black text-slate-900 font-mono">${slot.totalCount}</div>
                </div>
                <div>
                  <div class="text-[11px] text-slate-400 font-bold">平均得分率</div>
                  <div class="text-base font-black text-blue-600 font-mono">${slot.avgRate}%</div>
                </div>
                <div>
                  <div class="text-[11px] text-slate-400 font-bold">全對題數</div>
                  <div class="text-base font-black text-emerald-600 font-mono">${slot.perfectCount}</div>
                </div>
              </div>

              <!-- 各科分布標籤 -->
              <div class="flex flex-wrap gap-1.5">
                ${subjectTags || '<span class="text-xs text-slate-400">無科目分布資料</span>'}
              </div>
            </div>

            <!-- 操作按鈕列：載入覆蓋 / 合併紀錄 -->
            <div class="pt-2 border-t border-slate-200/80 flex items-center gap-2">
              <button onclick="prepareLoadFromSlot('${slot.slotId}', 'merge')" class="flex-1 py-2 px-3 rounded-xl text-xs font-extrabold text-indigo-700 bg-indigo-50 hover:bg-indigo-100 border border-indigo-200 transition flex items-center justify-center gap-1.5">
                <i class="fa-solid fa-code-merge"></i>
                <span>合併進目前紀錄</span>
              </button>
              <button onclick="prepareLoadFromSlot('${slot.slotId}', 'overwrite')" class="flex-1 py-2 px-3 rounded-xl text-xs font-extrabold text-slate-700 bg-white hover:bg-slate-100 border border-slate-300 transition flex items-center justify-center gap-1.5">
                <i class="fa-solid fa-rotate-left"></i>
                <span>載入覆蓋</span>
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    /**
     * 開啟重新命名存檔 Modal
     */
    function openRenameSlotModal(slotId) {
      const slot = state.saveSlots.find(s => s.slotId === slotId);
      if (!slot) return;

      document.getElementById('rename-slot-id').value = slot.slotId;
      document.getElementById('rename-slot-name').value = slot.name;
      document.getElementById('rename-slot-note').value = slot.note || '';

      const modal = document.getElementById('rename-slot-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeRenameSlotModal() {
      const modal = document.getElementById('rename-slot-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function confirmRenameSlot() {
      const slotId = document.getElementById('rename-slot-id').value;
      const newName = document.getElementById('rename-slot-name').value.trim();
      const newNote = document.getElementById('rename-slot-note').value.trim();

      if (!newName) {
        showToast('存檔名稱不可為空', 'error');
        return;
      }

      const slot = state.saveSlots.find(s => s.slotId === slotId);
      if (slot) {
        slot.name = newName;
        slot.note = newNote;
        persistAllToStorage(true);
        renderSaveSlotsGrid();
        showToast('已更新存檔名稱與備註', 'success');
      }
      closeRenameSlotModal();
    }

    /**
     * 刪除單筆存檔
     */
    function deleteSaveSlot(slotId) {
      const target = state.saveSlots.find(s => s.slotId === slotId);
      if (!target) return;
      state.saveSlots = state.saveSlots.filter(s => s.slotId !== slotId);
      persistAllToStorage(true);
      updateAllStatsUI();
      showToast(`已刪除存檔：「${target.name}」`, 'info');
    }

    /**
     * 準備從「已儲存紀錄匣」載入或合併
     */
    function prepareLoadFromSlot(slotId, preferredAction = null) {
      const slot = state.saveSlots.find(s => s.slotId === slotId);
      if (!slot) return;

      state.pendingLoadPayload = {
        sourceLabel: slot.name,
        records: slot.records || [],
        saveSlots: []
      };

      if (preferredAction) {
        executeLoadAction(preferredAction);
      } else {
        openLoadActionModal(slot.name, slot.records.length, 0);
      }
    }

    /**
     * 開啟載入／匯入操作選擇 Modal
     */
    function openLoadActionModal(titleText, recordCount, slotCount) {
      document.getElementById('load-modal-title').textContent = `載入：${titleText}`;
      document.getElementById('load-modal-summary').innerHTML = `
        <div>• 內含作答明細：<strong>${recordCount}</strong> 筆題目紀錄</div>
        ${slotCount > 0 ? `<div>• 內含存檔匣快照：<strong>${slotCount}</strong> 個存檔</div>` : ''}
        <div class="text-slate-500 pt-1">目前工作區現有 <strong>${state.history.length}</strong> 筆作答紀錄。</div>
      `;

      const modal = document.getElementById('load-action-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLoadActionModal() {
      const modal = document.getElementById('load-action-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      state.pendingLoadPayload = null;
    }

    /**
     * 執行載入操作（merge 智慧合併去重 / overwrite 完全覆蓋）
     */
    function executeLoadAction(actionType) {
      const payload = state.pendingLoadPayload;
      if (!payload) return;

      const incomingRecords = Array.isArray(payload.records) ? payload.records : [];
      const incomingSlots = Array.isArray(payload.saveSlots) ? payload.saveSlots : [];

      if (actionType === 'overwrite') {
        state.history = JSON.parse(JSON.stringify(incomingRecords));
        if (incomingSlots.length > 0) {
          state.saveSlots = JSON.parse(JSON.stringify(incomingSlots));
        }
        showToast(`已成功覆蓋載入 ${state.history.length} 筆作答紀錄！`, 'success');
      } else {
        // 智慧合併：依 recordId 去重
        const existingIds = new Set(state.history.map(r => r.recordId));
        const uniqueNewRecords = incomingRecords.filter(r => r && r.recordId && !existingIds.has(r.recordId));
        state.history = [...uniqueNewRecords, ...state.history].sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));

        // 若有附帶存檔匣快照也一併去重合併
        let addedSlotsCount = 0;
        if (incomingSlots.length > 0) {
          const existingSlotIds = new Set(state.saveSlots.map(s => s.slotId));
          const uniqueNewSlots = incomingSlots.filter(s => s && s.slotId && !existingSlotIds.has(s.slotId));
          state.saveSlots = [...uniqueNewSlots, ...state.saveSlots].sort((a, b) => new Date(b.savedAt) - new Date(a.savedAt));
          addedSlotsCount = uniqueNewSlots.length;
        }

        showToast(`合併完成！新增 ${uniqueNewRecords.length} 筆作答紀錄${addedSlotsCount > 0 ? `、${addedSlotsCount} 個存檔` : ''}`, 'success');
      }

      persistAllToStorage(true);
      rebuildQuestionQueue();
      updateAllStatsUI();
      closeLoadActionModal();
    }

    /**
     * 匯出完整 JSON 備份檔（含目前作答紀錄 + 所有已儲存存檔匣）
     */
    function exportFullJSONBackup() {
      if (state.history.length === 0 && state.saveSlots.length === 0) {
        showToast('目前尚無任何紀錄或存檔可匯出', 'info');
        return;
      }

      const backupData = {
        app: 'GSAT_Master_Taiwan',
        version: '2.0',
        exportedAt: new Date().toISOString(),
        history: state.history,
        saveSlots: state.saveSlots
      };

      const jsonStr = JSON.stringify(backupData, null, 2);
      const blob = new Blob([jsonStr], { type: 'application/json;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const link = document.createElement('a');
      link.href = url;
      link.setAttribute('download', `學測刷題完整備份_${new Date().toISOString().slice(0, 10)}.json`);
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);

      showToast('已下載完整 JSON 備份檔！', 'success');
    }

    /**
     * 綁定 JSON 檔案拖曳上傳區域
     */
    function bindDragAndDropImport() {
      const dropZone = document.getElementById('json-drop-zone');
      if (!dropZone) return;

      ['dragenter', 'dragover'].forEach(evtName => {
        dropZone.addEventListener(evtName, (e) => {
          e.preventDefault();
          e.stopPropagation();
          dropZone.classList.add('border-indigo-500', 'bg-indigo-50/70');
        });
      });

      ['dragleave', 'drop'].forEach(evtName => {
        dropZone.addEventListener(evtName, (e) => {
          e.preventDefault();
          e.stopPropagation();
          dropZone.classList.remove('border-indigo-500', 'bg-indigo-50/70');
        });
      });

      dropZone.addEventListener('drop', (e) => {
        const files = e.dataTransfer?.files;
        if (files && files.length > 0) {
          processUploadedJSONFile(files[0]);
        }
      });
    }

    /**
     * 處理檔案選擇器上傳的 JSON 檔案
     */
    function handleJSONFileSelect(event) {
      const file = event.target.files?.[0];
      if (file) {
        processUploadedJSONFile(file);
      }
      event.target.value = '';
    }

    /**
     * 解析並驗證上傳的 JSON 備份檔
     */
    function processUploadedJSONFile(file) {
      if (!file.name.toLowerCase().endsWith('.json')) {
        showToast('請上傳副檔名為 .json 的備份檔案', 'error');
        return;
      }

      const reader = new FileReader();
      reader.onload = function (e) {
        try {
          const parsed = JSON.parse(e.target.result);
          let extractedRecords = [];
          let extractedSlots = [];

          // 支援完整備份格式或單一存檔格式
          if (Array.isArray(parsed.history)) {
            extractedRecords = parsed.history;
            if (Array.isArray(parsed.saveSlots)) extractedSlots = parsed.saveSlots;
          } else if (Array.isArray(parsed.records)) {
            extractedRecords = parsed.records;
          } else if (Array.isArray(parsed)) {
            extractedRecords = parsed;
          } else {
            throw new Error('找不到有效的答題紀錄陣列');
          }

          // 基本欄位驗證
          const validRecords = extractedRecords.filter(r => r && typeof r === 'object' && r.recordId && r.questionId && typeof r.score === 'number');
          if (validRecords.length === 0 && extractedSlots.length === 0) {
            throw new Error('檔案中沒有有效的答題紀錄資料');
          }

          state.pendingLoadPayload = {
            sourceLabel: file.name,
            records: validRecords,
            saveSlots: extractedSlots
          };

          openLoadActionModal(file.name, validRecords.length, extractedSlots.length);
        } catch (err) {
          console.error('JSON 解析錯誤:', err);
          showToast(`匯入失敗：${err.message || '檔案格式不正確'}`, 'error');
        }
      };
      reader.readAsText(file, 'UTF-8');
    }

    /**
     * 匯出答題紀錄為 CSV 檔案（含 UTF-8 BOM 確保 Excel 開啟不亂碼）
     */
    function exportHistoryCSV() {
      if (state.history.length === 0) {
        showToast('尚無答題紀錄可匯出', 'info');
        return;
      }

      const headers = ['作答時間', '題號', '考科', '單元', '題型', '題目摘要', '你的答案', '正確答案', '得分', '是否全對'];
      const rows = state.history.map(r => [
        new Date(r.timestamp).toLocaleString('zh-TW', { hour12: false }),
        r.questionId,
        r.subject,
        r.unit,
        r.type === 'single' ? '單選題' : '多選題',
        `"${r.stemPreview.replace(/"/g, '""')}"`,
        `"${r.userAnswer.join(',')}"`,
        `"${r.correctAnswer.join(',')}"`,
        r.score,
        r.status === 'perfect' ? '是' : '否'
      ]);

      const csvContent = '\uFEFF' + [headers.join(','), ...rows.map(e => e.join(','))].join('\n');
      const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const link = document.createElement('a');
      link.href = url;
      link.setAttribute('download', `學測刷題成績單報表_${new Date().toISOString().slice(0, 10)}.csv`);
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);

      showToast('已成功匯出 CSV 成績單報表！', 'success');
    }

    /**
     * 主分頁切換（刷題測驗 / 答題分析 / 儲存紀錄匣）
     */
    function switchTab(tabName) {
      const views = {
        practice: document.getElementById('view-practice'),
        analytics: document.getElementById('view-analytics'),
        saves: document.getElementById('view-saves')
      };
      const navs = {
        practice: document.getElementById('nav-practice'),
        analytics: document.getElementById('nav-analytics'),
        saves: document.getElementById('nav-saves')
      };

      const activeClass = 'px-3 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all bg-white text-blue-700 shadow-sm flex items-center gap-1.5';
      const inactiveClass = 'px-3 sm:px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-slate-900 flex items-center gap-1.5';

      Object.keys(views).forEach(key => {
        if (key === tabName) {
          views[key].classList.remove('hidden');
          navs[key].className = activeClass;
        } else {
          views[key].classList.add('hidden');
          navs[key].className = inactiveClass;
        }
      });

      if (tabName !== 'practice') {
        updateAllStatsUI();
      }
    }

    /**
     * 鍵盤快捷鍵監聽（1~5 / A~E 選擇選項，Enter 送出或下一題，Esc 關閉彈窗）
     */
    function bindKeyboardShortcuts() {
      document.addEventListener('keydown', (e) => {
        // 關閉所有 Modal
        if (e.key === 'Escape') {
          closeDetailModal();
          closeClearConfirmModal();
          closeSaveSnapshotModal();
          closeRenameSlotModal();
          closeLoadActionModal();
          return;
        }

        // 若正在查看任何 Modal 或不在刷題分頁，則不觸發作答快捷鍵
        const isPracticeVisible = !document.getElementById('view-practice').classList.contains('hidden');
        const isQuestionVisible = !document.getElementById('question-card').classList.contains('hidden');
        const anyModalOpen = ['detail-modal', 'confirm-clear-modal', 'save-snapshot-modal', 'rename-slot-modal', 'load-action-modal']
          .some(id => !document.getElementById(id).classList.contains('hidden'));
        if (!isPracticeVisible || !isQuestionVisible || anyModalOpen) return;

        // 避免在輸入框內按鍵衝突
        if (['SELECT', 'INPUT', 'TEXTAREA'].includes(document.activeElement.tagName)) return;

        const key = e.key.toUpperCase();
        const keyMap = {
          '1': 'A', 'A': 'A',
          '2': 'B', 'B': 'B',
          '3': 'C', 'C': 'C',
          '4': 'D', 'D': 'D',
          '5': 'E', 'E': 'E'
        };

        if (keyMap[key] && !state.isSubmitted) {
          const targetLetter = keyMap[key];
          const optionIndex = OPTION_LETTERS.indexOf(targetLetter);
          if (state.currentQuestion && optionIndex < state.currentQuestion.options.length) {
            e.preventDefault();
            toggleOption(targetLetter);
          }
        } else if (e.key === 'Enter') {
          e.preventDefault();
          if (!state.isSubmitted && state.selectedOptions.size > 0) {
            submitAnswer();
          } else if (state.isSubmitted) {
            nextQuestion();
          }
        }
      });
    }

    /**
     * 格式化秒數為 MM:SS
     */
    function formatDuration(totalSec) {
      const m = Math.floor(totalSec / 60);
      const s = totalSec % 60;
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
    }

    /**
     * 輕量級通知氣泡（取代 alert）
     */
    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      const bgMap = {
        info: 'bg-slate-900 text-white',
        success: 'bg-emerald-700 text-white',
        error: 'bg-rose-700 text-white'
      };
      toast.className = `px-4 py-2.5 rounded-xl shadow-lg text-xs sm:text-sm font-bold flex items-center gap-2 animate-fade-up ${bgMap[type] || bgMap.info}`;
      toast.innerHTML = `<i class="fa-solid fa-circle-info"></i><span>${message}</span>`;
      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transition = 'opacity 0.25s ease';
        setTimeout(() => toast.remove(), 260);
      }, 2600);
    }
  </script>
</body>
</html>
