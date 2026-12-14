<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>華語教學備課與AI提示詞生成器平台 | TCFL Teaching & AI Prompt Hub</title>
  <!-- 載入 Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- 載入 Google Fonts: Noto Sans TC & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+TC:wght@400;500;600;700&display=swap" rel="stylesheet">
  <!-- 載入 Font Awesome 圖示庫 -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans TC"', '"Inter"', 'sans-serif'],
          },
          colors: {
            brand: {
              bg: '#F7F6F2',       // 溫暖米白底色
              surface: '#FFFFFF',  // 卡片白
              indigo: '#1E4E68',   // 沉穩青黛藍
              indigoLight: '#2B6CB0',
              jade: '#2A7B6F',     // 翡翠綠
              amber: '#D97706',    // 暖橘
              ink: '#1F2937',
              muted: '#6B7280',
              border: '#E5E2DC',
            }
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #F7F6F2;
      color: #1F2937;
      font-family: 'Noto Sans TC', 'Inter', sans-serif;
    }

    /* 自訂捲軸美化 */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #F1EFEA;
    }
    ::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }

    /* 載入動畫 */
    .loader-spinner {
      border: 3px solid rgba(30, 78, 104, 0.15);
      border-top-color: #1E4E68;
      border-radius: 50%;
      width: 24px;
      height: 24px;
      animation: spin 0.8s linear infinite;
    }
    @keyframes spin {
      to { transform: rotate(360deg); }
    }

    /* 列印專用樣式：針對 Information Gap 工作單列印 */
    @media print {
      body * {
        visibility: hidden;
      }
      #printable-worksheet-area, #printable-worksheet-area * {
        visibility: visible;
      }
      #printable-worksheet-area {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
        background: white !important;
        padding: 0 !important;
        margin: 0 !important;
      }
      .no-print {
        display: none !important;
      }
      .print-page-break {
        page-break-after: always;
        break-after: page;
        margin-bottom: 2rem;
      }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- 全域訊息提示框 (Toast) -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- 頂部導覽列 -->
  <header class="bg-white border-b border-brand-border sticky top-0 z-30 shadow-sm no-print">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-wrap items-center justify-between py-3 gap-3">
        <!-- 品牌 Logo 與標題 -->
        <div class="flex items-center gap-3 cursor-pointer" onclick="switchTab('overview')">
          <div class="w-10 h-10 rounded-xl bg-brand-indigo text-white flex items-center justify-center shadow-sm font-bold text-lg">
            華
          </div>
          <div>
            <div class="flex items-center gap-2">
              <h1 class="text-base sm:text-lg font-bold text-brand-indigo tracking-tight">華語教學備課與AI提示詞生成器</h1>
              <span class="hidden sm:inline-block text-[11px] font-semibold px-2 py-0.5 rounded-full bg-brand-jade/10 text-brand-jade border border-brand-jade/20">TCFL Hub</span>
            </div>
            <p class="text-xs text-brand-muted hidden sm:block">專為對外華語教師打造的智能備課、視覺示意與教材比對工作站</p>
          </div>
        </div>

        <!-- 全域教學語標偏好設定 -->
        <div class="flex items-center gap-2 bg-[#F7F6F2] px-3 py-1.5 rounded-xl border border-brand-border">
          <span class="text-xs font-medium text-brand-muted hidden md:inline"><i class="fa-solid fa-language mr-1 text-brand-indigo"></i>全域標音偏好：</span>
          <select id="global-phonetic-pref" onchange="syncGlobalPreference()" class="text-xs font-medium bg-white border border-brand-border rounded-lg px-2.5 py-1 text-brand-ink focus:outline-none focus:ring-2 focus:ring-brand-indigo">
            <option value="繁體中文 + 漢語拼音">繁體中文 + 漢語拼音</option>
            <option value="繁體中文 + 注音符號">繁體中文 + 注音符號</option>
            <option value="繁體中文（純漢字）">繁體中文（純漢字）</option>
            <option value="繁簡對照 + 漢語拼音">繁簡對照 + 漢語拼音</option>
          </select>
        </div>
      </div>

      <!-- 模組導覽分頁 (Tabs) -->
      <nav class="flex overflow-x-auto pb-1 -mb-px gap-1 sm:gap-2 no-scrollbar" aria-label="功能模組選單">
        <button onclick="switchTab('overview')" id="tab-overview" class="nav-tab whitespace-nowrap px-3.5 py-2.5 text-xs sm:text-sm font-semibold rounded-t-xl border-b-2 transition-all flex items-center gap-2 border-brand-indigo text-brand-indigo bg-brand-indigo/5">
          <i class="fa-solid fa-compass"></i> 總覽首頁
        </button>
        <button onclick="switchTab('vocab')" id="tab-vocab" class="nav-tab whitespace-nowrap px-3.5 py-2.5 text-xs sm:text-sm font-medium rounded-t-xl border-b-2 border-transparent text-brand-muted hover:text-brand-ink hover:bg-gray-50 transition-all flex items-center gap-2">
          <i class="fa-solid fa-layer-group text-brand-indigo"></i> 1. 生詞簡報生成器
        </button>
        <button onclick="switchTab('grammar')" id="tab-grammar" class="nav-tab whitespace-nowrap px-3.5 py-2.5 text-xs sm:text-sm font-medium rounded-t-xl border-b-2 border-transparent text-brand-muted hover:text-brand-ink hover:bg-gray-50 transition-all flex items-center gap-2">
          <i class="fa-solid fa-diagram-project text-brand-jade"></i> 2. 語法點簡報生成器
        </button>
        <button onclick="switchTab('visual')" id="tab-visual" class="nav-tab whitespace-nowrap px-3.5 py-2.5 text-xs sm:text-sm font-medium rounded-t-xl border-b-2 border-transparent text-brand-muted hover:text-brand-ink hover:bg-gray-50 transition-all flex items-center gap-2">
          <i class="fa-solid fa-palette text-brand-amber"></i> 3. 生詞示意圖/影片
        </button>
        <button onclick="switchTab('database')" id="tab-database" class="nav-tab whitespace-nowrap px-3.5 py-2.5 text-xs sm:text-sm font-medium rounded-t-xl border-b-2 border-transparent text-brand-muted hover:text-brand-ink hover:bg-gray-50 transition-all flex items-center gap-2">
          <i class="fa-solid fa-book-bookmark text-teal-700"></i> 4. 教材與TBCL比對庫
        </button>
        <button onclick="switchTab('infogap')" id="tab-infogap" class="nav-tab whitespace-nowrap px-3.5 py-2.5 text-xs sm:text-sm font-medium rounded-t-xl border-b-2 border-transparent text-brand-muted hover:text-brand-ink hover:bg-gray-50 transition-all flex items-center gap-2">
          <i class="fa-solid fa-people-arrows text-rose-600"></i> 5. Information Gap工作單
        </button>
        <button onclick="switchTab('games')" id="tab-games" class="nav-tab whitespace-nowrap px-3.5 py-2.5 text-xs sm:text-sm font-medium rounded-t-xl border-b-2 border-transparent text-brand-muted hover:text-brand-ink hover:bg-gray-50 transition-all flex items-center gap-2">
          <i class="fa-solid fa-gamepad text-purple-600"></i> 6. 課室破冰與遊戲台 <span class="text-[10px] px-1.5 py-0.2 rounded-full bg-purple-100 text-purple-700 font-bold">NEW</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- 主內容區塊 -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

    <!-- ===================================================================== -->
    <!-- 模組 0：總覽首頁 (Overview Dashboard)                                  -->
    <!-- ===================================================================== -->
    <section id="panel-overview" class="tab-panel space-y-6">
      <!-- 歡迎橫幅 -->
      <div class="bg-gradient-to-br from-[#1E4E68] via-[#235B78] to-[#2A7B6F] rounded-2xl p-6 sm:p-8 text-white shadow-md relative overflow-hidden">
        <div class="max-w-3xl relative z-10 space-y-3">
          <span class="inline-flex items-center gap-1.5 text-xs font-semibold px-3 py-1 rounded-full bg-white/15 backdrop-blur-sm">
            <i class="fa-solid fa-sparkles text-amber-300"></i> 華語教師專屬 AI 備課工作台
          </span>
          <h2 class="text-2xl sm:text-3xl font-bold leading-snug">將繁瑣的簡報架構、視覺教具與任務工作單，轉化為精準高效的華語課堂設計</h2>
          <p class="text-sm sm:text-base text-white/90 leading-relaxed">
            內建針對 <strong>TBCL 臺灣華語文能力基準</strong>、<strong>跨教材（當代、時代、視聽）詞彙分級</strong> 以及 <strong>二語習得偏誤預測</strong> 調校的提示詞引擎。您可以一鍵複製專業提示詞至 ChatGPT、Gamma、Midjourney，或直接在網頁上即時預覽 AI 生成成果。
          </p>
          <div class="pt-2 flex flex-wrap gap-3">
            <button onclick="switchTab('vocab')" class="px-4 py-2.5 bg-white text-brand-indigo font-semibold text-sm rounded-xl shadow hover:bg-amber-50 transition flex items-center gap-2">
              <i class="fa-solid fa-rocket"></i> 開始製作生詞簡報
            </button>
            <button onclick="switchTab('infogap')" class="px-4 py-2.5 bg-white/15 hover:bg-white/25 text-white font-semibold text-sm rounded-xl border border-white/25 transition flex items-center gap-2">
              <i class="fa-solid fa-file-pen"></i> 立即生成資訊差工作單
            </button>
          </div>
        </div>
        <!-- 裝飾幾何 -->
        <div class="hidden lg:flex absolute right-8 bottom-4 opacity-15 text-[140px] font-serif select-none pointer-events-none">
          語
        </div>
      </div>

      <!-- 五大核心功能卡片矩陣 -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
        <!-- 卡片 1 -->
        <div onclick="switchTab('vocab')" class="group bg-white rounded-2xl p-6 border border-brand-border shadow-sm hover:shadow-md hover:border-brand-indigo/40 transition-all cursor-pointer flex flex-col justify-between">
          <div class="space-y-3">
            <div class="w-12 h-12 rounded-xl bg-brand-indigo/10 text-brand-indigo flex items-center justify-center text-xl group-hover:scale-105 transition-transform">
              <i class="fa-solid fa-layer-group"></i>
            </div>
            <h3 class="text-lg font-bold text-brand-ink group-hover:text-brand-indigo transition-colors">1. 生詞簡報製作提示詞生成器</h3>
            <p class="text-sm text-brand-muted leading-relaxed">
              支援多詞批次輸入、TBCL/CEFR 分級與標音設定。自動產出適用於 Gamma、Canva 與 PPT 的生詞教學簡報提示詞，並可直接線上預覽生詞卡片。
            </p>
          </div>
          <div class="pt-4 mt-4 border-t border-gray-100 flex items-center justify-between text-xs font-semibold text-brand-indigo">
            <span>進入生詞簡報工具</span>
            <i class="fa-solid fa-arrow-right group-hover:translate-x-1 transition-transform"></i>
          </div>
        </div>

        <!-- 卡片 2 -->
        <div onclick="switchTab('grammar')" class="group bg-white rounded-2xl p-6 border border-brand-border shadow-sm hover:shadow-md hover:border-brand-jade/40 transition-all cursor-pointer flex flex-col justify-between">
          <div class="space-y-3">
            <div class="w-12 h-12 rounded-xl bg-brand-jade/10 text-brand-jade flex items-center justify-center text-xl group-hover:scale-105 transition-transform">
              <i class="fa-solid fa-diagram-project"></i>
            </div>
            <h3 class="text-lg font-bold text-brand-ink group-hover:text-brand-jade transition-colors">2. 語法點簡報製作提示詞生成器</h3>
            <p class="text-sm text-brand-muted leading-relaxed">
              結合情境導入 (Lead-in)、句型公式拆解、母語負遷移偏誤預測（英/日/韓/越）以及由機械到交際的練習階梯，一鍵生成語法教案與簡報大綱。
            </p>
          </div>
          <div class="pt-4 mt-4 border-t border-gray-100 flex items-center justify-between text-xs font-semibold text-brand-jade">
            <span>進入語法簡報工具</span>
            <i class="fa-solid fa-arrow-right group-hover:translate-x-1 transition-transform"></i>
          </div>
        </div>

        <!-- 卡片 3 -->
        <div onclick="switchTab('visual')" class="group bg-white rounded-2xl p-6 border border-brand-border shadow-sm hover:shadow-md hover:border-brand-amber/40 transition-all cursor-pointer flex flex-col justify-between">
          <div class="space-y-3">
            <div class="w-12 h-12 rounded-xl bg-amber-500/10 text-brand-amber flex items-center justify-center text-xl group-hover:scale-105 transition-transform">
              <i class="fa-solid fa-palette"></i>
            </div>
            <h3 class="text-lg font-bold text-brand-ink group-hover:text-brand-amber transition-colors">3. 生詞示意表徵圖／影片生成器</h3>
            <p class="text-sm text-brand-muted leading-relaxed">
              專為華語情境設計的雙語視覺提示詞轉譯器，自動過濾畫面亂碼文字，支援吉卜力手繪、扁平插畫、短影音動態腳本，並內建即時 AI 繪圖預覽。
            </p>
          </div>
          <div class="pt-4 mt-4 border-t border-gray-100 flex items-center justify-between text-xs font-semibold text-brand-amber">
            <span>進入視覺示意工具</span>
            <i class="fa-solid fa-arrow-right group-hover:translate-x-1 transition-transform"></i>
          </div>
        </div>

        <!-- 卡片 4 -->
        <div onclick="switchTab('database')" class="group bg-white rounded-2xl p-6 border border-brand-border shadow-sm hover:shadow-md hover:border-teal-600/40 transition-all cursor-pointer flex flex-col justify-between">
          <div class="space-y-3">
            <div class="w-12 h-12 rounded-xl bg-teal-600/10 text-teal-700 flex items-center justify-center text-xl group-hover:scale-105 transition-transform">
              <i class="fa-solid fa-book-bookmark"></i>
            </div>
            <h3 class="text-lg font-bold text-brand-ink group-hover:text-teal-700 transition-colors">4. 教材比對資料庫 & TBCL 連結</h3>
            <p class="text-sm text-brand-muted leading-relaxed">
              內建《當代中文》、《時代華語》、《實用視聽華語》與國教院 TBCL 1~7級對照資料庫，附帶「課文詞彙等級批次檢測器」與官方辭典直達車。
            </p>
          </div>
          <div class="pt-4 mt-4 border-t border-gray-100 flex items-center justify-between text-xs font-semibold text-teal-700">
            <span>查詢教材與 TBCL 等級</span>
            <i class="fa-solid fa-arrow-right group-hover:translate-x-1 transition-transform"></i>
          </div>
        </div>

        <!-- 卡片 5 -->
        <div onclick="switchTab('infogap')" class="group bg-white rounded-2xl p-6 border border-brand-border shadow-sm hover:shadow-md hover:border-rose-500/40 transition-all cursor-pointer flex flex-col justify-between">
          <div class="space-y-3">
            <div class="flex items-center justify-between">
              <div class="w-12 h-12 rounded-xl bg-rose-500/10 text-rose-600 flex items-center justify-center text-xl group-hover:scale-105 transition-transform">
                <i class="fa-solid fa-people-arrows"></i>
              </div>
              <span class="text-xs font-semibold px-2.5 py-1 rounded-full bg-rose-50 text-rose-600 border border-rose-200">支援 A/B 雙版列印</span>
            </div>
            <h3 class="text-lg font-bold text-brand-ink group-hover:text-rose-600 transition-colors">5. Information Gap（資訊差）任務工作單生成器</h3>
            <p class="text-sm text-brand-muted leading-relaxed">
              根據課堂主題與目標句型，一鍵生成結構互補的 <strong>Student A</strong> 與 <strong>Student B</strong> 雙人任務工作單！內建問路交通、餐廳點餐、租屋看房等情境模板，支援一鍵匯出列印版面。
            </p>
          </div>
          <div class="pt-4 mt-4 border-t border-gray-100 flex items-center justify-between text-xs font-semibold text-rose-600">
            <span>立即製作雙人資訊差工作單</span>
            <i class="fa-solid fa-arrow-right group-hover:translate-x-1 transition-transform"></i>
          </div>
        </div>

        <!-- 卡片 6 (新增創意功能) -->
        <div onclick="switchTab('games')" class="group bg-white rounded-2xl p-6 border border-purple-200/80 shadow-sm hover:shadow-md hover:border-purple-500/50 transition-all cursor-pointer flex flex-col justify-between relative overflow-hidden">
          <div class="space-y-3">
            <div class="flex items-center justify-between">
              <div class="w-12 h-12 rounded-xl bg-purple-600/10 text-purple-600 flex items-center justify-center text-xl group-hover:scale-105 transition-transform">
                <i class="fa-solid fa-gamepad"></i>
              </div>
              <span class="text-xs font-semibold px-2.5 py-1 rounded-full bg-purple-100 text-purple-700 border border-purple-200">創意新功能 · 課堂即時互動</span>
            </div>
            <h3 class="text-lg font-bold text-brand-ink group-hover:text-purple-600 transition-colors">6. 課室破冰與分組競賽遊戲台</h3>
            <p class="text-sm text-brand-muted leading-relaxed">
              整合<strong>投影用分組計分板、課堂倒數計時器</strong>，以及可一鍵帶入生詞庫的「<strong>猜詞比手畫腳 / 禁忌詞 (Taboo) / 情境接龍</strong>」題庫抽籤機與 AI 遊戲教案提示詞！
            </p>
          </div>
          <div class="pt-4 mt-4 border-t border-gray-100 flex items-center justify-between text-xs font-semibold text-purple-600">
            <span>開啟課堂互動遊戲控制台</span>
            <i class="fa-solid fa-arrow-right group-hover:translate-x-1 transition-transform"></i>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- 模組 1：生詞簡報製作提示詞生成器 (Vocabulary Slides Prompt Generator)   -->
    <!-- ===================================================================== -->
    <section id="panel-vocab" class="tab-panel hidden space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-brand-border pb-4">
        <div>
          <h2 class="text-xl font-bold text-brand-indigo flex items-center gap-2">
            <i class="fa-solid fa-layer-group"></i> 生詞簡報製作提示詞生成器
          </h2>
          <p class="text-xs sm:text-sm text-brand-muted mt-1">輸入目標生詞與教學設定，即時產生結構化簡報提示詞，並可直接試產生詞教學卡片。</p>
        </div>
        <button onclick="fillSampleVocab()" class="self-start sm:self-auto text-xs font-medium px-3 py-1.5 rounded-lg bg-brand-indigo/10 text-brand-indigo hover:bg-brand-indigo/20 transition">
          <i class="fa-solid fa-wand-magic-sparkles mr-1"></i> 帶入範例生詞（看病掛號）
        </button>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- 左側參數設定區 (5欄) -->
        <div class="lg:col-span-5 bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-4">
          <div>
            <label class="block text-sm font-semibold text-brand-ink mb-1.5">目標生詞清單 <span class="text-rose-500">*</span></label>
            <textarea id="vocab-words" rows="3" oninput="updateVocabPrompt()" placeholder="請輸入生詞，可用頓號、逗號或換行分隔&#10;例如：預約、掛號、診所、過敏、開藥" class="w-full rounded-xl border border-brand-border px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-brand-indigo">預約、掛號、診所、過敏、開藥</textarea>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-brand-ink mb-1">適用等級 (TBCL / CEFR)</label>
              <select id="vocab-level" onchange="updateVocabPrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-indigo">
                <option value="TBCL 第1級 (CEFR A1 - 基礎入門)">TBCL 第1級 (CEFR A1)</option>
                <option value="TBCL 第2級 (CEFR A1+ - 基礎初階)" selected>TBCL 第2級 (CEFR A1+)</option>
                <option value="TBCL 第3級 (CEFR A2 - 初中級)">TBCL 第3級 (CEFR A2)</option>
                <option value="TBCL 第4級 (CEFR B1 - 中級)">TBCL 第4級 (CEFR B1)</option>
                <option value="TBCL 第5級 (CEFR B2 - 中高級)">TBCL 第5級 (CEFR B2)</option>
                <option value="TBCL 第6-7級 (CEFR C1-C2 - 高級)">TBCL 第6-7級 (CEFR C1-C2)</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-brand-ink mb-1">目標簡報工具</label>
              <select id="vocab-tool" onchange="updateVocabPrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-indigo">
                <option value="Gamma (自動排版簡報卡片指令)">Gamma 簡報指令</option>
                <option value="Canva Magic Design (視覺化投影片大綱)">Canva 投影片大綱</option>
                <option value="PowerPoint / Google Slides (逐頁講稿與版面配置)">PowerPoint / Google Slides</option>
                <option value="ChatGPT / Claude (結構化生詞教學講義)">ChatGPT 教學大綱</option>
              </select>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-brand-ink mb-1">教學對象</label>
              <select id="vocab-audience" onchange="updateVocabPrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-indigo">
                <option value="成人華語學習者（零起點/初學）">成人學習者（零起點/初學）</option>
                <option value="大學華語中心留學生" selected>大學華語中心留學生</option>
                <option value="海外華裔兒童/青少年">海外華裔兒童 / 青少年</option>
                <option value="外商商務人士">外商商務人士</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-brand-ink mb-1">語言與標音輔助</label>
              <select id="vocab-phonetic" onchange="updateVocabPrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-indigo">
                <option value="繁體中文 + 漢語拼音">繁體中文 + 漢語拼音</option>
                <option value="繁體中文 + 注音符號">繁體中文 + 注音符號</option>
                <option value="繁體中文（純漢字）">繁體中文（純漢字）</option>
                <option value="繁簡對照 + 漢語拼音">繁簡對照 + 漢語拼音</option>
              </select>
            </div>
          </div>

          <div>
            <label class="block text-xs font-semibold text-brand-ink mb-2">勾選簡報包含元素</label>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs">
              <label class="flex items-center gap-2 p-2 rounded-lg border border-brand-border bg-[#F7F6F2]/60 cursor-pointer hover:bg-gray-50">
                <input type="checkbox" class="vocab-opt accent-brand-indigo" value="詞性標註與精準中英雙語釋義" checked onchange="updateVocabPrompt()">
                <span>詞性與釋義</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg border border-brand-border bg-[#F7F6F2]/60 cursor-pointer hover:bg-gray-50">
                <input type="checkbox" class="vocab-opt accent-brand-indigo" value="高頻生詞搭配詞 (Collocations，如：動賓搭配、修飾語)" checked onchange="updateVocabPrompt()">
                <span>生詞搭配詞 (Collocations)</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg border border-brand-border bg-[#F7F6F2]/60 cursor-pointer hover:bg-gray-50">
                <input type="checkbox" class="vocab-opt accent-brand-indigo" value="貼近台灣生活的情境例句（附英文翻譯與目標詞高亮）" checked onchange="updateVocabPrompt()">
                <span>情境例句（附英文翻譯）</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg border border-brand-border bg-[#F7F6F2]/60 cursor-pointer hover:bg-gray-50">
                <input type="checkbox" class="vocab-opt accent-brand-indigo" value="易混淆近義詞辨析與使用語境限制" onchange="updateVocabPrompt()">
                <span>易混淆詞辨析</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg border border-brand-border bg-[#F7F6F2]/60 cursor-pointer hover:bg-gray-50">
                <input type="checkbox" class="vocab-opt accent-brand-indigo" value="課堂互動練習題（選詞填空、情境問答、看圖造句）" checked onchange="updateVocabPrompt()">
                <span>互動練習題</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg border border-brand-border bg-[#F7F6F2]/60 cursor-pointer hover:bg-gray-50">
                <input type="checkbox" class="vocab-opt accent-brand-indigo" value="每頁投影片的視覺配圖建議與版面配色提示" checked onchange="updateVocabPrompt()">
                <span>版面視覺設計建議</span>
              </label>
            </div>
          </div>
        </div>

        <!-- 右側提示詞輸出與 AI 試產預覽區 (7欄) -->
        <div class="lg:col-span-7 space-y-5">
          <!-- 生成的提示詞卡片 -->
          <div class="bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span class="text-sm font-bold text-brand-ink flex items-center gap-2">
                <i class="fa-solid fa-terminal text-brand-indigo"></i> 即時組合專業 AI 提示詞
              </span>
              <div class="flex items-center gap-2">
                <button onclick="copyPrompt('vocab-prompt-output')" class="px-3.5 py-1.5 rounded-xl bg-brand-indigo text-white text-xs font-semibold hover:bg-[#163B4F] transition flex items-center gap-1.5 shadow-sm">
                  <i class="fa-regular fa-copy"></i> 一鍵複製提示詞
                </button>
                <button onclick="runVocabAIPreview()" id="btn-vocab-ai" class="px-3.5 py-1.5 rounded-xl bg-brand-jade text-white text-xs font-semibold hover:bg-[#216359] transition flex items-center gap-1.5 shadow-sm">
                  <i class="fa-solid fa-wand-magic-sparkles"></i> 線上試產生詞卡片
                </button>
              </div>
            </div>
            <textarea id="vocab-prompt-output" rows="9" readonly class="w-full rounded-xl bg-[#F7F6F2] border border-brand-border p-3.5 text-xs sm:text-sm font-mono text-gray-800 leading-relaxed focus:outline-none"></textarea>
          </div>

          <!-- AI 試產預覽結果區 -->
          <div class="bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-4">
            <div class="flex items-center justify-between border-b border-gray-100 pb-3">
              <h3 class="text-sm font-bold text-brand-ink flex items-center gap-2">
                <i class="fa-solid fa-eye text-brand-jade"></i> 生詞教學簡報卡片即時預覽
              </h3>
              <span id="vocab-ai-status" class="text-xs text-brand-muted">點擊上方「線上試產生詞卡片」立即生成</span>
            </div>
            <div id="vocab-preview-container" class="space-y-4">
              <div class="text-center py-8 px-4 rounded-xl bg-[#F7F6F2]/70 border border-dashed border-brand-border">
                <i class="fa-solid fa-chalkboard-user text-3xl text-brand-indigo/40 mb-2"></i>
                <p class="text-sm font-medium text-brand-muted">尚未生成預覽內容</p>
                <p class="text-xs text-brand-muted mt-1">點擊右上角綠色按鈕，AI 將直接為您的生詞生成含標音、搭配詞、情境例句與互動練習的簡報卡片！</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- 模組 2：語法點簡報製作提示詞生成器 (Grammar Point Slides Generator)     -->
    <!-- ===================================================================== -->
    <section id="panel-grammar" class="tab-panel hidden space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-brand-border pb-4">
        <div>
          <h2 class="text-xl font-bold text-brand-jade flex items-center gap-2">
            <i class="fa-solid fa-diagram-project"></i> 語法點簡報製作提示詞生成器
          </h2>
          <p class="text-xs sm:text-sm text-brand-muted mt-1">針對二語習得特點設計，涵蓋情境導入、句型拆解、母語偏誤預測與交際任務階梯。</p>
        </div>
        <button onclick="fillSampleGrammar()" class="self-start sm:self-auto text-xs font-medium px-3 py-1.5 rounded-lg bg-brand-jade/10 text-brand-jade hover:bg-brand-jade/20 transition">
          <i class="fa-solid fa-wand-magic-sparkles mr-1"></i> 帶入範例語法（連……都/也……）
        </button>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- 左側設定區 -->
        <div class="lg:col-span-5 bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-4">
          <div>
            <label class="block text-sm font-semibold text-brand-ink mb-1">目標語法結構 <span class="text-rose-500">*</span></label>
            <input type="text" id="grammar-pattern" value="連 + N / V / 句子 + 都 / 也 + VP" oninput="updateGrammarPrompt()" placeholder="例如：把字句、越A越B、連……都/也……" class="w-full rounded-xl border border-brand-border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-brand-jade" />
          </div>

          <div>
            <label class="block text-sm font-semibold text-brand-ink mb-1">語法語用功能說明</label>
            <textarea id="grammar-func" rows="2" oninput="updateGrammarPrompt()" placeholder="簡述該語法的語意焦點與使用時機..." class="w-full rounded-xl border border-brand-border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-brand-jade">強調極端情況或出乎意料的程度，隱含「其他一般情況更不用說」的語氣。</textarea>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-brand-ink mb-1">適用等級 (TBCL)</label>
              <select id="grammar-level" onchange="updateGrammarPrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-jade">
                <option value="TBCL 第1級 (A1)">TBCL 第1級 (A1)</option>
                <option value="TBCL 第2級 (A1+)">TBCL 第2級 (A1+)</option>
                <option value="TBCL 第3級 (A2)" selected>TBCL 第3級 (A2)</option>
                <option value="TBCL 第4級 (B1)">TBCL 第4級 (B1)</option>
                <option value="TBCL 第5級 (B2)">TBCL 第5級 (B2)</option>
                <option value="TBCL 第6-7級 (C1-C2)">TBCL 第6-7級 (C1-C2)</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-brand-ink mb-1">學生母語背景（偏誤預測）</label>
              <select id="grammar-l1" onchange="updateGrammarPrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-jade">
                <option value="英語母語者 (English L1)" selected>英語母語者 (English)</option>
                <option value="日語母語者 (Japanese L1)">日語母語者 (Japanese)</option>
                <option value="韓語母語者 (Korean L1)">韓語母語者 (Korean)</option>
                <option value="越南語母語者 (Vietnamese L1)">越南語母語者 (Vietnamese)</option>
                <option value="多國籍混合班級">多國籍混合班級</option>
              </select>
            </div>
          </div>

          <div>
            <label class="block text-xs font-semibold text-brand-ink mb-1">目標簡報 / 教案工具</label>
            <select id="grammar-tool" onchange="updateGrammarPrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-jade">
              <option value="Gamma 互動簡報（逐頁視覺化結構）">Gamma 互動簡報</option>
              <option value="Canva 教學投影片">Canva 教學投影片</option>
              <option value="PowerPoint 講稿與動畫步驟建議">PowerPoint 講稿與動畫步驟</option>
              <option value="完整 PPP (Presentation-Practice-Production) 教案大綱">完整 PPP 教案大綱</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-semibold text-brand-ink mb-2">勾選語法簡報模組</label>
            <div class="space-y-2 text-xs">
              <label class="flex items-center gap-2 p-2 rounded-lg border border-brand-border bg-[#F7F6F2]/60 cursor-pointer hover:bg-gray-50">
                <input type="checkbox" class="grammar-opt accent-brand-jade" value="情境導入 (Lead-in)：設計一個自然的微型生活對話或小故事引出目標語法" checked onchange="updateGrammarPrompt()">
                <span>情境導入 (Lead-in 故事/對話)</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg border border-brand-border bg-[#F7F6F2]/60 cursor-pointer hover:bg-gray-50">
                <input type="checkbox" class="grammar-opt accent-brand-jade" value="句型公式拆解 (Formula Breakdown)：用顏色區分主語、焦點詞與謂語結構" checked onchange="updateGrammarPrompt()">
                <span>句型公式拆解 (Formula)</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg border border-brand-border bg-[#F7F6F2]/60 cursor-pointer hover:bg-gray-50">
                <input type="checkbox" class="grammar-opt accent-brand-jade" value="由淺入深例句組：包含肯定句、否定句（如：連……也沒/不……）與疑問形式" checked onchange="updateGrammarPrompt()">
                <span>由淺入深例句（肯定/否定/疑問）</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg border border-brand-border bg-[#F7F6F2]/60 cursor-pointer hover:bg-gray-50">
                <input type="checkbox" class="grammar-opt accent-brand-jade" value="針對學生母語背景的常見偏誤分析與病句糾正 (Error Analysis)" checked onchange="updateGrammarPrompt()">
                <span>常見偏誤分析與糾正 (Error Analysis)</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg border border-brand-border bg-[#F7F6F2]/60 cursor-pointer hover:bg-gray-50">
                <input type="checkbox" class="grammar-opt accent-brand-jade" value="三階段練習設計：機械性替換練習 -> 半開放情境造句 -> 交際性小組任務" checked onchange="updateGrammarPrompt()">
                <span>機械性到交際性練習 (Drills to Communicative Tasks)</span>
              </label>
            </div>
          </div>
        </div>

        <!-- 右側輸出與 AI 試產區 -->
        <div class="lg:col-span-7 space-y-5">
          <div class="bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span class="text-sm font-bold text-brand-ink flex items-center gap-2">
                <i class="fa-solid fa-terminal text-brand-jade"></i> 語法簡報結構化 AI 提示詞
              </span>
              <div class="flex items-center gap-2">
                <button onclick="copyPrompt('grammar-prompt-output')" class="px-3.5 py-1.5 rounded-xl bg-brand-indigo text-white text-xs font-semibold hover:bg-[#163B4F] transition flex items-center gap-1.5 shadow-sm">
                  <i class="fa-regular fa-copy"></i> 一鍵複製提示詞
                </button>
                <button onclick="runGrammarAIPreview()" id="btn-grammar-ai" class="px-3.5 py-1.5 rounded-xl bg-brand-jade text-white text-xs font-semibold hover:bg-[#216359] transition flex items-center gap-1.5 shadow-sm">
                  <i class="fa-solid fa-wand-magic-sparkles"></i> 線上試產語法簡報大綱
                </button>
              </div>
            </div>
            <textarea id="grammar-prompt-output" rows="9" readonly class="w-full rounded-xl bg-[#F7F6F2] border border-brand-border p-3.5 text-xs sm:text-sm font-mono text-gray-800 leading-relaxed focus:outline-none"></textarea>
          </div>

          <div class="bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-4">
            <div class="flex items-center justify-between border-b border-gray-100 pb-3">
              <h3 class="text-sm font-bold text-brand-ink flex items-center gap-2">
                <i class="fa-solid fa-chalkboard text-brand-jade"></i> 語法教學簡報大綱預覽
              </h3>
              <span id="grammar-ai-status" class="text-xs text-brand-muted">點擊上方按鈕即時生成逐頁簡報大綱</span>
            </div>
            <div id="grammar-preview-container" class="space-y-4">
              <div class="text-center py-8 px-4 rounded-xl bg-[#F7F6F2]/70 border border-dashed border-brand-border">
                <i class="fa-solid fa-sitemap text-3xl text-brand-jade/40 mb-2"></i>
                <p class="text-sm font-medium text-brand-muted">尚未生成語法簡報大綱</p>
                <p class="text-xs text-brand-muted mt-1">點擊右上角「線上試產語法簡報大綱」，系統將立即產出包含 Lead-in、公式拆解、母語偏誤分析與練習設計的投影片結構。</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- 模組 3：生詞示意表徵圖／影片生成器 (Vocabulary Visual & Video Prompt)  -->
    <!-- ===================================================================== -->
    <section id="panel-visual" class="tab-panel hidden space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-brand-border pb-4">
        <div>
          <h2 class="text-xl font-bold text-brand-amber flex items-center gap-2">
            <i class="fa-solid fa-palette"></i> 生詞示意表徵圖／影片生成器
          </h2>
          <p class="text-xs sm:text-sm text-brand-muted mt-1">自動轉譯為適用於 Midjourney / Imagen 或 Sora / Runway 的雙語視覺提示詞，內建「無亂碼文字」防護與即時 AI 繪圖預覽。</p>
        </div>
        <div class="flex flex-wrap gap-1.5">
          <button onclick="setVisualPreset('排隊', '台灣夜市小吃攤前，幾位顧客整齊排成一列等待購買珍珠奶茶與鹽酥雞，表情期待且有秩序')" class="text-xs px-2.5 py-1 rounded-lg bg-amber-500/10 text-brand-amber hover:bg-amber-500/20 font-medium transition">範例：排隊</button>
          <button onclick="setVisualPreset('討價還價', '在傳統市場水果攤前，一位顧客微笑著比出數字手勢與親切的老闆娘商量價格')" class="text-xs px-2.5 py-1 rounded-lg bg-amber-500/10 text-brand-amber hover:bg-amber-500/20 font-medium transition">範例：討價還價</button>
          <button onclick="setVisualPreset('迷路', '一位背著後背包的年輕遊客站在台北街頭十字路口，手拿地圖看著路牌露出困惑的表情')" class="text-xs px-2.5 py-1 rounded-lg bg-amber-500/10 text-brand-amber hover:bg-amber-500/20 font-medium transition">範例：迷路</button>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- 左側參數設定區 -->
        <div class="lg:col-span-5 bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-4">
          <div>
            <label class="block text-sm font-semibold text-brand-ink mb-1">目標生詞 <span class="text-rose-500">*</span></label>
            <input type="text" id="visual-word" value="排隊" oninput="updateVisualPrompt()" placeholder="例如：排隊、打折、迷路、中暑" class="w-full rounded-xl border border-brand-border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-brand-amber" />
          </div>

          <div>
            <label class="block text-sm font-semibold text-brand-ink mb-1">具體教學情境畫面描述 <span class="text-rose-500">*</span></label>
            <textarea id="visual-scene" rows="3" oninput="updateVisualPrompt()" placeholder="描述人物動作、表情、地點與互動細節，讓學生一看圖就能猜出詞義..." class="w-full rounded-xl border border-brand-border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-brand-amber">台灣夜市小吃攤前，幾位顧客整齊排成一列等待購買飲料，動作清晰易懂</textarea>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-brand-ink mb-1">媒體類型</label>
              <select id="visual-media" onchange="updateVisualPrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-amber">
                <option value="image" selected>靜態示意圖 (Image)</option>
                <option value="video">短秒數動態影片 (Video 4~6s)</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-brand-ink mb-1">畫面比例</label>
              <select id="visual-ratio" onchange="updateVisualPrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-amber">
                <option value="16:9" selected>16:9（簡報投影片用）</option>
                <option value="1:1">1:1（單字卡 / 互動遊戲）</option>
                <option value="9:16">9:16（手機短影音 / IG）</option>
              </select>
            </div>
          </div>

          <div>
            <label class="block text-xs font-semibold text-brand-ink mb-1">視覺藝術風格</label>
            <select id="visual-style" onchange="updateVisualPrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-amber">
              <option value="flat-vector" selected>扁平化教育插畫 (Flat Vector Educational Illustration)</option>
              <option value="ghibli">吉卜力溫暖手繪風 (Studio Ghibli Warm Watercolor Anime)</option>
              <option value="realistic">寫實生活攝影 (Natural Candid Lifestyle Photography)</option>
              <option value="clay-3d">3D 黏土可愛模型風 (3D Cute Clay Render, Soft Lighting)</option>
              <option value="minimal-icon">極簡線條純視覺示意 (Minimalist Clean Line Art, White Background)</option>
            </select>
          </div>

          <div class="p-3 rounded-xl bg-amber-50 border border-amber-200/80 text-xs text-amber-900 space-y-1">
            <div class="font-semibold flex items-center gap-1.5">
              <i class="fa-solid fa-shield-halved text-brand-amber"></i> 華語教學專用視覺防護機制已啟用
            </div>
            <p class="text-amber-800/90 leading-relaxed">
              自動加入 <code class="bg-white px-1 py-0.5 rounded border border-amber-200">no text, no Chinese characters, no watermark, clear body language</code>，避免 AI 生成扭曲漢字誤導初學者。
            </p>
          </div>
        </div>

        <!-- 右側雙語提示詞輸出與即時 AI 圖像生成預覽 -->
        <div class="lg:col-span-7 space-y-5">
          <div class="bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span class="text-sm font-bold text-brand-ink flex items-center gap-2">
                <i class="fa-solid fa-wand-sparkles text-brand-amber"></i> 中英雙語視覺/影片提示詞
              </span>
              <div class="flex items-center gap-2">
                <button onclick="copyPrompt('visual-prompt-en')" class="px-3 py-1.5 rounded-xl bg-brand-indigo text-white text-xs font-semibold hover:bg-[#163B4F] transition flex items-center gap-1.5 shadow-sm">
                  <i class="fa-regular fa-copy"></i> 複製英文 Prompt
                </button>
                <button onclick="runVisualAIGenerate()" id="btn-visual-ai" class="px-3.5 py-1.5 rounded-xl bg-brand-amber text-white text-xs font-semibold hover:bg-amber-700 transition flex items-center gap-1.5 shadow-sm">
                  <i class="fa-solid fa-image"></i> 即時 AI 生成示意圖預覽
                </button>
              </div>
            </div>

            <div class="space-y-2">
              <div>
                <span class="text-[11px] font-semibold text-brand-muted uppercase tracking-wider">English Prompt (適用於 Midjourney / DALL-E 3 / Imagen / Sora)</span>
                <textarea id="visual-prompt-en" rows="4" readonly class="mt-1 w-full rounded-xl bg-[#F7F6F2] border border-brand-border p-3 text-xs font-mono text-gray-800 leading-relaxed focus:outline-none"></textarea>
              </div>
              <div>
                <span class="text-[11px] font-semibold text-brand-muted uppercase tracking-wider">中文教學情境腳本說明（適用於可靈 Kling / 即夢 / 備課備註）</span>
                <textarea id="visual-prompt-zh" rows="3" readonly class="mt-1 w-full rounded-xl bg-[#F7F6F2] border border-brand-border p-3 text-xs text-gray-700 leading-relaxed focus:outline-none"></textarea>
              </div>
            </div>
          </div>

          <!-- AI 生成圖像預覽畫布 -->
          <div class="bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-3">
            <div class="flex items-center justify-between border-b border-gray-100 pb-3">
              <h3 class="text-sm font-bold text-brand-ink flex items-center gap-2">
                <i class="fa-regular fa-images text-brand-amber"></i> 生詞示意圖即時預覽
              </h3>
              <span id="visual-ai-status" class="text-xs text-brand-muted">支援一鍵呼叫 AI 繪製無文字教學示意圖</span>
            </div>

            <div id="visual-image-container" class="flex flex-col items-center justify-center min-h-[260px] rounded-xl bg-[#F7F6F2]/70 border border-dashed border-brand-border p-4">
              <i class="fa-regular fa-image text-3xl text-brand-amber/40 mb-2"></i>
              <p class="text-sm font-medium text-brand-muted">點擊上方「即時 AI 生成示意圖預覽」</p>
              <p class="text-xs text-brand-muted mt-1 text-center">系統將根據您設定的生詞、情境與藝術風格，即時繪製一張可直接放入簡報的教學示意圖。</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- 模組 4：教材比對資料庫 & 國教院等級比對連結 (Textbook & TBCL DB)       -->
    <!-- ===================================================================== -->
    <section id="panel-database" class="tab-panel hidden space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-brand-border pb-4">
        <div>
          <h2 class="text-xl font-bold text-teal-700 flex items-center gap-2">
            <i class="fa-solid fa-book-bookmark"></i> 教材比對資料庫 & 國教院 TBCL 等級查詢
          </h2>
          <p class="text-xs sm:text-sm text-brand-muted mt-1">對照《當代中文課程》、《時代華語》、《實用視聽華語》與國教院 TBCL 1~7 級分級，支援單詞檢索與課文批次檢測。</p>
        </div>
      </div>

      <!-- 外部官方權威資源快速直達區 -->
      <div class="bg-white rounded-2xl p-5 border border-brand-border shadow-sm space-y-3">
        <div class="flex items-center justify-between">
          <h3 class="text-sm font-bold text-brand-ink flex items-center gap-2">
            <i class="fa-solid fa-arrow-up-right-from-square text-teal-700"></i> 台灣與華語教學官方權威資料庫直達車
          </h3>
          <span class="text-xs text-brand-muted">點擊將於新分頁開啟官方查詢系統</span>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
          <a href="https://coerll.naer.edu.tw/" target="_blank" rel="noopener noreferrer" class="group p-3.5 rounded-xl border border-brand-border bg-[#F7F6F2]/60 hover:bg-teal-50 hover:border-teal-300 transition flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between">
                <span class="text-[11px] font-bold px-2 py-0.5 rounded bg-teal-700 text-white">國教院官方</span>
                <i class="fa-solid fa-external-link text-xs text-gray-400 group-hover:text-teal-700"></i>
              </div>
              <h4 class="text-sm font-bold text-brand-ink mt-2 group-hover:text-teal-800">臺灣華語文能力基準 (TBCL)</h4>
            </div>
            <p class="text-[11px] text-brand-muted mt-1.5">查詢 1~7 級詞彙、漢字與語法點官方分級標準。</p>
          </a>

          <a href="https://tocfl.edu.tw/index.php/exam/download" target="_blank" rel="noopener noreferrer" class="group p-3.5 rounded-xl border border-brand-border bg-[#F7F6F2]/60 hover:bg-indigo-50 hover:border-indigo-300 transition flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between">
                <span class="text-[11px] font-bold px-2 py-0.5 rounded bg-brand-indigo text-white">華測會官方</span>
                <i class="fa-solid fa-external-link text-xs text-gray-400 group-hover:text-brand-indigo"></i>
              </div>
              <h4 class="text-sm font-bold text-brand-ink mt-2 group-hover:text-brand-indigo">TOCFL 華語文能力測驗詞彙表</h4>
            </div>
            <p class="text-[11px] text-brand-muted mt-1.5">下載準備級至流利精通級八千詞彙對照表。</p>
          </a>

          <a href="https://dict.revised.moe.edu.tw/" target="_blank" rel="noopener noreferrer" class="group p-3.5 rounded-xl border border-brand-border bg-[#F7F6F2]/60 hover:bg-amber-50 hover:border-amber-300 transition flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between">
                <span class="text-[11px] font-bold px-2 py-0.5 rounded bg-brand-amber text-white">教育部辭典</span>
                <i class="fa-solid fa-external-link text-xs text-gray-400 group-hover:text-brand-amber"></i>
              </div>
              <h4 class="text-sm font-bold text-brand-ink mt-2 group-hover:text-amber-800">重編國語辭典修訂本</h4>
            </div>
            <p class="text-[11px] text-brand-muted mt-1.5">查閱標準國語注音、漢語拼音、詞義與典故。</p>
          </a>

          <a href="https://www.moedict.tw/" target="_blank" rel="noopener noreferrer" class="group p-3.5 rounded-xl border border-brand-border bg-[#F7F6F2]/60 hover:bg-emerald-50 hover:border-emerald-300 transition flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between">
                <span class="text-[11px] font-bold px-2 py-0.5 rounded bg-brand-jade text-white">快速查詢</span>
                <i class="fa-solid fa-external-link text-xs text-gray-400 group-hover:text-brand-jade"></i>
              </div>
              <h4 class="text-sm font-bold text-brand-ink mt-2 group-hover:text-brand-jade">萌典 Moedict 線上辭典</h4>
            </div>
            <p class="text-[11px] text-brand-muted mt-1.5">支援筆順動畫、英法德文對照與兩岸詞彙比較。</p>
          </a>

          <a href="https://www.zdic.net/" target="_blank" rel="noopener noreferrer" class="group p-3.5 rounded-xl border border-brand-border bg-[#F7F6F2]/60 hover:bg-rose-50 hover:border-rose-300 transition flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between">
                <span class="text-[11px] font-bold px-2 py-0.5 rounded bg-rose-600 text-white">漢字字源</span>
                <i class="fa-solid fa-external-link text-xs text-gray-400 group-hover:text-rose-600"></i>
              </div>
              <h4 class="text-sm font-bold text-brand-ink mt-2 group-hover:text-rose-700">漢典 Zdic 漢字字源庫</h4>
            </div>
            <p class="text-[11px] text-brand-muted mt-1.5">查詢甲骨文、金文演變、部首結構與繁簡對照。</p>
          </a>
        </div>
      </div>

      <!-- 批次詞彙等級檢測器 -->
      <div class="bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h3 class="text-base font-bold text-brand-ink flex items-center gap-2">
              <i class="fa-solid fa-microscope text-teal-700"></i> 課文 / 生詞表「TBCL 與教材等級批次檢測器」
            </h3>
            <p class="text-xs text-brand-muted mt-0.5">貼上一段課文或生詞清單，系統將自動比對資料庫並標出各詞的 TBCL 級別與對應教材冊數。</p>
          </div>
          <button onclick="fillSampleAnalyzerText()" class="text-xs font-medium px-3 py-1.5 rounded-lg bg-teal-700/10 text-teal-700 hover:bg-teal-700/20 transition">
            帶入示範課文段落
          </button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
          <div class="lg:col-span-5 space-y-2.5">
            <textarea id="analyzer-input" rows="4" placeholder="請貼上一段華語課文或生詞表..." class="w-full rounded-xl border border-brand-border p-3 text-sm focus:outline-none focus:ring-2 focus:ring-teal-700">週末我打算跟朋友去夜市逛街。因為那家小吃攤非常有名，每次去都要排隊，所以我們決定提早出發，順便看看有沒有打折的衣服。雖然天氣有點悶熱，不過大家還是玩得很開心。</textarea>
            <button onclick="analyzeTextVocabulary()" class="w-full py-2.5 rounded-xl bg-teal-700 text-white text-sm font-semibold hover:bg-teal-800 transition shadow-sm flex items-center justify-center gap-2">
              <i class="fa-solid fa-magnifying-glass-chart"></i> 立即執行等級與教材比對分析
            </button>
          </div>

          <div class="lg:col-span-7 bg-[#F7F6F2] rounded-xl p-4 border border-brand-border flex flex-col justify-between">
            <div id="analyzer-result" class="space-y-3">
              <p class="text-xs text-brand-muted">點擊左側「立即執行等級與教材比對分析」，檢視文本中的分級詞彙分佈。</p>
            </div>
          </div>
        </div>
      </div>

      <!-- 內建跨教材與 TBCL 詞彙/語法對照資料庫檢索表格 -->
      <div class="bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-4">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-3">
          <div>
            <h3 class="text-base font-bold text-brand-ink">跨教材核心詞彙與語法點對照資料庫（內建 48 筆精選指標項目）</h3>
            <p class="text-xs text-brand-muted">涵蓋《當代中文課程》、《時代華語》、《實用視聽華語》與國教院 TBCL 級別對照</p>
          </div>

          <!-- 搜尋與篩選控制列 -->
          <div class="flex flex-wrap items-center gap-2">
            <div class="relative">
              <i class="fa-solid fa-search absolute left-3 top-1/2 -translate-y-1/2 text-xs text-gray-400"></i>
              <input type="text" id="db-search" oninput="filterDatabase()" placeholder="搜尋詞彙、拼音、語法或釋義..." class="pl-8 pr-3 py-1.5 rounded-xl border border-brand-border text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-teal-700" />
            </div>
            <select id="db-type-filter" onchange="filterDatabase()" class="rounded-xl border border-brand-border px-3 py-1.5 text-xs sm:text-sm bg-white focus:outline-none focus:ring-2 focus:ring-teal-700">
              <option value="all">全部類別（詞彙+語法）</option>
              <option value="詞彙">僅看詞彙</option>
              <option value="語法">僅看語法點</option>
            </select>
            <select id="db-level-filter" onchange="filterDatabase()" class="rounded-xl border border-brand-border px-3 py-1.5 text-xs sm:text-sm bg-white focus:outline-none focus:ring-2 focus:ring-teal-700">
              <option value="all">全部 TBCL 等級</option>
              <option value="TBCL 1">TBCL 第 1 級</option>
              <option value="TBCL 2">TBCL 第 2 級</option>
              <option value="TBCL 3">TBCL 第 3 級</option>
              <option value="TBCL 4">TBCL 第 4 級</option>
              <option value="TBCL 5">TBCL 第 5 級</option>
              <option value="TBCL 6">TBCL 第 6 級</option>
            </select>
          </div>
        </div>

        <div class="overflow-x-auto rounded-xl border border-brand-border">
          <table class="w-full text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-[#F7F6F2] text-brand-ink border-b border-brand-border">
                <th class="py-3 px-3.5 font-bold">項目 / 拼音</th>
                <th class="py-3 px-3 font-bold">類別</th>
                <th class="py-3 px-3 font-bold">國教院 TBCL</th>
                <th class="py-3 px-3 font-bold">《當代中文》</th>
                <th class="py-3 px-3 font-bold">《時代華語》</th>
                <th class="py-3 px-3 font-bold">《實用視聽》</th>
                <th class="py-3 px-3.5 font-bold">教學重點 / 英文釋義</th>
                <th class="py-3 px-3 font-bold text-center">操作</th>
              </tr>
            </thead>
            <tbody id="db-table-body" class="divide-y divide-gray-100">
              <!-- 由 JavaScript 動態渲染 -->
            </tbody>
          </table>
        </div>
        <div class="flex items-center justify-between text-xs text-brand-muted">
          <span id="db-count-label">顯示 48 筆資料</span>
          <span>提示：點擊右側「備課」按鈕可直接將該詞彙或語法帶入簡報生成器！</span>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- 模組 5：Information Gap（資訊差）工作單生成器 (Info Gap Generator)      -->
    <!-- ===================================================================== -->
    <section id="panel-infogap" class="tab-panel hidden space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-brand-border pb-4 no-print">
        <div>
          <h2 class="text-xl font-bold text-rose-600 flex items-center gap-2">
            <i class="fa-solid fa-people-arrows"></i> Information Gap（資訊差）工作單生成器
          </h2>
          <p class="text-xs sm:text-sm text-brand-muted mt-1">一鍵產出資訊互補的 Student A 與 Student B 雙人任務工作單，支援直接列印或另存 PDF。</p>
        </div>
        <div class="flex flex-wrap gap-2">
          <button onclick="window.print()" class="px-4 py-2 rounded-xl bg-brand-indigo text-white text-xs sm:text-sm font-semibold hover:bg-[#163B4F] transition flex items-center gap-2 shadow-sm">
            <i class="fa-solid fa-print"></i> 列印 / 匯出 A&B 工作單 (PDF)
          </button>
        </div>
      </div>

      <!-- 設定控制列 -->
      <div class="bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-4 no-print">
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <div>
            <label class="block text-xs font-semibold text-brand-ink mb-1">任務情境主題</label>
            <select id="ig-topic" onchange="onInfoGapConfigChange()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-rose-500">
              <option value="restaurant" selected>餐廳點餐與價格詢問</option>
              <option value="directions">問路與台北捷運/公車交通</option>
              <option value="schedule">週末行程表協調與邀約</option>
              <option value="renting">租屋看房條件與租金比較</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-semibold text-brand-ink mb-1">教學等級</label>
            <select id="ig-level" onchange="onInfoGapConfigChange()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-rose-500">
              <option value="初級 (Novice / TBCL 1-2)" selected>初級 (TBCL 1-2 級)</option>
              <option value="中級 (Intermediate / TBCL 3-4)">中級 (TBCL 3-4 級)</option>
              <option value="高級 (Advanced / TBCL 5+)">高級 (TBCL 5+ 級)</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-semibold text-brand-ink mb-1">活動互動形式</label>
            <select id="ig-format" onchange="onInfoGapConfigChange()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-rose-500">
              <option value="A/B 雙人資訊配對補全表" selected>A/B 雙人資訊配對表</option>
              <option value="時間/行程空缺協調任務">行程表空缺填補</option>
              <option value="路線與地點方位尋寶差">地點與方位路線差</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-semibold text-brand-ink mb-1">核心目標句型</label>
            <input type="text" id="ig-grammar" value="請問……多少錢？ / ……有什麼特色？" oninput="updateInfoGapPrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-rose-500" />
          </div>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-3 pt-2 border-t border-gray-100">
          <div class="flex items-center gap-2 text-xs text-brand-muted">
            <i class="fa-solid fa-lightbulb text-amber-500"></i>
            <span>切換上方主題可立即切換內建工作單模板，或點擊右側按鈕請 AI 根據您的自訂句型重新生成全新內容。</span>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="copyPrompt('ig-prompt-output')" class="px-3.5 py-1.5 rounded-xl bg-gray-100 text-brand-ink text-xs font-semibold hover:bg-gray-200 transition flex items-center gap-1.5">
              <i class="fa-regular fa-copy"></i> 複製 AI 擴充提示詞
            </button>
            <button onclick="runInfoGapAI()" id="btn-ig-ai" class="px-4 py-1.5 rounded-xl bg-rose-600 text-white text-xs font-semibold hover:bg-rose-700 transition flex items-center gap-1.5 shadow-sm">
              <i class="fa-solid fa-wand-magic-sparkles"></i> AI 客製化重新生成工作單
            </button>
          </div>
        </div>
      </div>

      <!-- 並排預覽兩張工作單 (可列印區) -->
      <div id="printable-worksheet-area" class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <!-- Student A 工作單 -->
        <div id="worksheet-a" class="bg-white rounded-2xl p-6 border-2 border-brand-indigo/30 shadow-sm space-y-4 print-page-break">
          <!-- 動態渲染 Student A -->
        </div>

        <!-- Student B 工作單 -->
        <div id="worksheet-b" class="bg-white rounded-2xl p-6 border-2 border-brand-jade/30 shadow-sm space-y-4">
          <!-- 動態渲染 Student B -->
        </div>
      </div>

      <!-- 附帶的 AI 提示詞折疊/檢視區塊 -->
      <div class="bg-white rounded-2xl p-5 border border-brand-border shadow-sm space-y-2 no-print">
        <div class="flex items-center justify-between">
          <span class="text-xs font-bold text-brand-ink flex items-center gap-1.5">
            <i class="fa-solid fa-code text-rose-600"></i> 同步生成的「AI 客製化資訊差工作單提示詞」（可貼至 ChatGPT 產出更多變體）
          </span>
          <button onclick="copyPrompt('ig-prompt-output')" class="text-xs font-semibold text-brand-indigo hover:underline">
            複製提示詞
          </button>
        </div>
        <textarea id="ig-prompt-output" rows="4" readonly class="w-full rounded-xl bg-[#F7F6F2] border border-brand-border p-3 text-xs font-mono text-gray-700 focus:outline-none"></textarea>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- 模組 6：課室破冰與分組遊戲控制台 (Classroom Games & Live Scoreboard)   -->
    <!-- ===================================================================== -->
    <section id="panel-games" class="tab-panel hidden space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-brand-border pb-4">
        <div>
          <h2 class="text-xl font-bold text-purple-700 flex items-center gap-2">
            <i class="fa-solid fa-gamepad"></i> 課室破冰與分組競賽遊戲台
          </h2>
          <p class="text-xs sm:text-sm text-brand-muted mt-1">專為華語實體與線上課堂設計的即時互動工具：分組計分板、限時倒數鐘、生詞抽籤大螢幕與 AI 遊戲設計提示詞。</p>
        </div>
        <button onclick="importVocabToGame()" class="self-start sm:self-auto text-xs font-semibold px-3.5 py-2 rounded-xl bg-purple-600 text-white hover:bg-purple-700 transition shadow-sm flex items-center gap-1.5">
          <i class="fa-solid fa-file-import"></i> 從「模組1生詞生成器」匯入題庫
        </button>
      </div>

      <!-- 頂部：課堂即時投影控制台（左：倒數計時器 / 右：紅藍雙隊計分板） -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <!-- 課堂限時倒數鐘 (5欄) -->
        <div class="lg:col-span-5 bg-white rounded-2xl p-5 border border-brand-border shadow-sm flex flex-col justify-between space-y-4">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold uppercase tracking-wider text-purple-700 bg-purple-50 px-2.5 py-1 rounded-lg border border-purple-200">
              <i class="fa-solid fa-stopwatch mr-1"></i> 課堂活動倒數鐘
            </span>
            <div class="flex gap-1">
              <button onclick="setGameTimer(30)" class="text-xs px-2 py-1 rounded-lg bg-gray-100 hover:bg-purple-100 text-gray-700 font-semibold transition">30秒</button>
              <button onclick="setGameTimer(60)" class="text-xs px-2 py-1 rounded-lg bg-gray-100 hover:bg-purple-100 text-gray-700 font-semibold transition">60秒</button>
              <button onclick="setGameTimer(120)" class="text-xs px-2 py-1 rounded-lg bg-gray-100 hover:bg-purple-100 text-gray-700 font-semibold transition">2分鐘</button>
            </div>
          </div>

          <div class="text-center py-2">
            <div id="game-timer-display" class="text-5xl sm:text-6xl font-extrabold font-mono tracking-tight text-brand-ink transition-colors">
              01:00
            </div>
            <p id="game-timer-hint" class="text-xs text-brand-muted mt-1">點擊開始進行搶答或小組討論計時</p>
          </div>

          <div class="flex items-center justify-center gap-2.5">
            <button onclick="toggleGameTimer()" id="btn-timer-toggle" class="flex-1 py-2.5 rounded-xl bg-brand-indigo text-white text-sm font-semibold hover:bg-[#163B4F] transition flex items-center justify-center gap-1.5 shadow-sm">
              <i class="fa-solid fa-play"></i> 開始計時
            </button>
            <button onclick="resetGameTimer()" class="px-4 py-2.5 rounded-xl bg-gray-100 text-gray-700 text-sm font-semibold hover:bg-gray-200 transition">
              <i class="fa-solid fa-rotate-left"></i> 重設
            </button>
          </div>
        </div>

        <!-- 紅藍雙隊即時計分板 (7欄) -->
        <div class="lg:col-span-7 bg-white rounded-2xl p-5 border border-brand-border shadow-sm flex flex-col justify-between space-y-4">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold uppercase tracking-wider text-brand-indigo bg-brand-indigo/10 px-2.5 py-1 rounded-lg">
              <i class="fa-solid fa-trophy mr-1 text-amber-500"></i> 分組競賽計分板（可點擊隊名修改）
            </span>
            <button onclick="resetTeamScores()" class="text-xs text-brand-muted hover:text-rose-600 transition flex items-center gap-1">
              <i class="fa-solid fa-arrows-rotate"></i> 分數歸零
            </button>
          </div>

          <div class="grid grid-cols-2 gap-4">
            <!-- A 隊 -->
            <div class="rounded-2xl bg-gradient-to-b from-sky-50 to-white border-2 border-sky-200 p-4 text-center space-y-2">
              <input type="text" id="team-a-name" value="小籠包隊 (Team A)" class="w-full text-center font-bold text-sm sm:text-base text-sky-900 bg-transparent border-b border-transparent hover:border-sky-300 focus:border-sky-500 focus:outline-none" />
              <div id="team-a-score" class="text-4xl sm:text-5xl font-black text-sky-700 font-mono py-1">0</div>
              <div class="flex items-center justify-center gap-2 pt-1">
                <button onclick="updateTeamScore('a', -1)" class="w-9 h-9 rounded-xl bg-white border border-sky-200 text-sky-700 font-bold hover:bg-sky-100 transition">-1</button>
                <button onclick="updateTeamScore('a', 1)" class="px-4 h-9 rounded-xl bg-sky-600 text-white font-bold hover:bg-sky-700 transition shadow-sm">+1 分</button>
                <button onclick="updateTeamScore('a', 2)" class="px-3 h-9 rounded-xl bg-amber-500 text-white font-bold text-xs hover:bg-amber-600 transition shadow-sm">+2</button>
              </div>
            </div>

            <!-- B 隊 -->
            <div class="rounded-2xl bg-gradient-to-b from-rose-50 to-white border-2 border-rose-200 p-4 text-center space-y-2">
              <input type="text" id="team-b-name" value="珍珠奶茶隊 (Team B)" class="w-full text-center font-bold text-sm sm:text-base text-rose-900 bg-transparent border-b border-transparent hover:border-rose-300 focus:border-rose-500 focus:outline-none" />
              <div id="team-b-score" class="text-4xl sm:text-5xl font-black text-rose-700 font-mono py-1">0</div>
              <div class="flex items-center justify-center gap-2 pt-1">
                <button onclick="updateTeamScore('b', -1)" class="w-9 h-9 rounded-xl bg-white border border-rose-200 text-rose-700 font-bold hover:bg-rose-100 transition">-1</button>
                <button onclick="updateTeamScore('b', 1)" class="px-4 h-9 rounded-xl bg-rose-600 text-white font-bold hover:bg-rose-700 transition shadow-sm">+1 分</button>
                <button onclick="updateTeamScore('b', 2)" class="px-3 h-9 rounded-xl bg-amber-500 text-white font-bold text-xs hover:bg-amber-600 transition shadow-sm">+2</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 下半部：左邊「大螢幕題卡抽籤機」 / 右邊「AI 遊戲規則與破冰提示詞生成器」 -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- 大螢幕抽籤互動卡片機 (6欄) -->
        <div class="lg:col-span-6 bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-base font-bold text-brand-ink flex items-center gap-2">
              <i class="fa-solid fa-shuffle text-purple-600"></i> 課堂大螢幕抽籤題卡機
            </h3>
            <select id="game-deck-mode" onchange="switchGameDeck()" class="rounded-xl border border-brand-border px-3 py-1.5 text-xs font-semibold bg-[#F7F6F2] text-brand-ink focus:outline-none focus:ring-2 focus:ring-purple-500">
              <option value="charades">比手畫腳 / 畫圖猜詞庫</option>
              <option value="taboo">華語禁忌詞 (Taboo 只能解釋不能說)</option>
              <option value="icebreaker">新生破冰話題快問快答</option>
              <option value="custom">自訂生詞匯入題庫</option>
            </select>
          </div>

          <!-- 題卡展示舞台 -->
          <div class="relative rounded-2xl bg-gradient-to-br from-purple-700 via-indigo-800 to-brand-indigo text-white p-6 min-h-[210px] flex flex-col items-center justify-center text-center shadow-inner">
            <span id="game-card-tag" class="text-[11px] font-bold uppercase tracking-widest px-3 py-1 rounded-full bg-white/15 mb-3">
              比手畫腳猜生詞
            </span>
            <div id="game-card-main" class="text-2xl sm:text-3xl font-extrabold tracking-wide leading-snug">
              點擊下方「抽下一張題卡」開始！
            </div>
            <div id="game-card-sub" class="text-xs sm:text-sm text-purple-200 mt-3 max-w-md">
              提示：可搭配上方 60 秒倒數計時器與分組計分板進行班級對抗賽
            </div>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2">
            <span id="game-deck-counter" class="text-xs text-brand-muted">題庫剩餘：8 張</span>
            <div class="flex items-center gap-2">
              <button onclick="resetGameDeck()" class="px-3 py-2 rounded-xl bg-gray-100 text-gray-700 text-xs font-semibold hover:bg-gray-200 transition">
                重新洗牌
              </button>
              <button onclick="drawNextGameCard()" class="px-5 py-2.5 rounded-xl bg-purple-600 text-white text-sm font-semibold hover:bg-purple-700 transition shadow-sm flex items-center gap-2">
                <i class="fa-solid fa-wand-sparkles"></i> 抽下一張題卡
              </button>
            </div>
          </div>
        </div>

        <!-- AI 華語課堂遊戲教案提示詞生成器 (6欄) -->
        <div class="lg:col-span-6 bg-white rounded-2xl p-5 sm:p-6 border border-brand-border shadow-sm space-y-4">
          <div class="flex items-center justify-between">
            <h3 class="text-base font-bold text-brand-ink flex items-center gap-2">
              <i class="fa-solid fa-dice text-purple-600"></i> AI 課堂破冰 / 遊戲設計提示詞生成器
            </h3>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-brand-ink mb-1">遊戲玩法類型</label>
              <select id="game-ai-type" onchange="updateGamePrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-xs sm:text-sm bg-white focus:outline-none focus:ring-2 focus:ring-purple-500">
                <option value="華語版禁忌詞 (Taboo) 口語解釋競賽">華語禁忌詞 (Taboo) 競賽</option>
                <option value="「誰是臥底」詞彙推理破冰遊戲">「誰是臥底」詞彙推理遊戲</option>
                <option value="賓果 (Bingo) 句型訪談大風吹">賓果 (Bingo) 句型訪談任務</option>
                <option value="情境角色扮演：限時危機任務 (Role-play)">限時情境危機角色扮演</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-brand-ink mb-1">班級規模與環境</label>
              <select id="game-ai-env" onchange="updateGamePrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-xs sm:text-sm bg-white focus:outline-none focus:ring-2 focus:ring-purple-500">
                <option value="實體教室（6~15人小組對抗）">實體教室（6~15人分組）</option>
                <option value="線上 Zoom / Google Meet 遠距課堂">線上遠距同步課堂</option>
                <option value="一對一華語家教互動">一對一華語家教互動</option>
              </select>
            </div>
          </div>

          <div>
            <label class="block text-xs font-semibold text-brand-ink mb-1">融入本週生詞或語法主題</label>
            <input type="text" id="game-ai-topic" value="看病掛號、飲食文化、問路交通（TBCL 2-3級）" oninput="updateGamePrompt()" class="w-full rounded-xl border border-brand-border px-3 py-2 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-purple-500" />
          </div>

          <div class="space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-xs font-semibold text-brand-muted">生成的遊戲教案與題卡提示詞：</span>
              <button onclick="copyPrompt('game-prompt-output')" class="px-3 py-1 rounded-lg bg-brand-indigo text-white text-xs font-semibold hover:bg-[#163B4F] transition flex items-center gap-1">
                <i class="fa-regular fa-copy"></i> 複製提示詞
              </button>
            </div>
            <textarea id="game-prompt-output" rows="6" readonly class="w-full rounded-xl bg-[#F7F6F2] border border-brand-border p-3 text-xs font-mono text-gray-800 leading-relaxed focus:outline-none"></textarea>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- 頁尾 -->
  <footer class="bg-white border-t border-brand-border py-4 mt-8 no-print">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-brand-muted">
      <div>© 2026 華語教學備課與AI提示詞生成器平台 (TCFL Teaching & AI Prompt Hub)</div>
      <div>結合臺灣華語文能力基準 (TBCL) 與生成式 AI 教學設計</div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- JavaScript 核心互動與 Gemini API 整合邏輯                           -->
  <!-- ===================================================================== -->
  <script>
    // -----------------------------------------------------------------------
    // 1. 全域狀態與工具函式
    // -----------------------------------------------------------------------
    const apiKey = ""; // 執行環境將自動注入金鑰

    // 顯示優雅的非阻塞 Toast 提示
    function showToast(message, type = "success") {
      const container = document.getElementById("toast-container");
      const toast = document.createElement("div");
      const bgClass = type === "success" ? "bg-brand-indigo text-white" : (type === "error" ? "bg-rose-600 text-white" : "bg-gray-800 text-white");
      const iconClass = type === "success" ? "fa-circle-check" : (type === "error" ? "fa-circle-exclamation" : "fa-circle-info");

      toast.className = `${bgClass} px-4 py-2.5 rounded-xl shadow-lg text-xs sm:text-sm font-medium flex items-center gap-2 pointer-events-auto transform transition-all duration-300 translate-y-2 opacity-0`;
      toast.innerHTML = `<i class="fa-solid ${iconClass}"></i><span>${message}</span>`;
      container.appendChild(toast);

      requestAnimationFrame(() => {
        toast.classList.remove("translate-y-2", "opacity-0");
      });

      setTimeout(() => {
        toast.classList.add("translate-y-2", "opacity-0");
        setTimeout(() => toast.remove(), 300);
      }, 2800);
    }

    // 一鍵複製提示詞 (使用相容性最高的 execCommand 備援機制)
    function copyPrompt(elementId) {
      const el = document.getElementById(elementId);
      if (!el) return;
      el.select();
      el.setSelectionRange(0, 99999);
      try {
        document.execCommand("copy");
        showToast("已成功複製提示詞到剪貼簿！可直接貼至 AI 工具使用");
      } catch (err) {
        showToast("複製失敗，請手動選取文字複製", "error");
      }
      window.getSelection().removeAllRanges();
    }

    // 分頁切換控制
    function switchTab(tabName) {
      document.querySelectorAll(".tab-panel").forEach(panel => {
        panel.classList.add("hidden");
      });
      const targetPanel = document.getElementById(`panel-${tabName}`);
      if (targetPanel) targetPanel.classList.remove("hidden");

      document.querySelectorAll(".nav-tab").forEach(tab => {
        tab.classList.remove("border-brand-indigo", "text-brand-indigo", "bg-brand-indigo/5", "font-semibold");
        tab.classList.add("border-transparent", "text-brand-muted", "font-medium");
      });

      const activeTab = document.getElementById(`tab-${tabName}`);
      if (activeTab) {
        activeTab.classList.remove("border-transparent", "text-brand-muted", "font-medium");
        activeTab.classList.add("border-brand-indigo", "text-brand-indigo", "bg-brand-indigo/5", "font-semibold");
      }
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    // 同步全域標音偏好至生詞生成器
    function syncGlobalPreference() {
      const globalPref = document.getElementById("global-phonetic-pref").value;
      const vocabPhonetic = document.getElementById("vocab-phonetic");
      if (vocabPhonetic) {
        vocabPhonetic.value = globalPref;
      }
      updateVocabPrompt();
      updateGrammarPrompt();
      updateInfoGapPrompt();
      showToast(`已將全域標音偏好切換為「${globalPref}」`, "info");
    }

    // 指數退避 Fetch 封裝 (遵循 API 呼叫規範)
    async function fetchWithBackoff(url, options, maxRetries = 4) {
      let delay = 1000;
      for (let attempt = 0; attempt <= maxRetries; attempt++) {
        try {
          const response = await fetch(url, options);
          if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
          }
          return await response.json();
        } catch (err) {
          if (attempt === maxRetries) throw err;
          await new Promise(resolve => setTimeout(resolve, delay));
          delay *= 2;
        }
      }
    }

    // -----------------------------------------------------------------------
    // 2. 模組一：生詞簡報製作提示詞生成器
    // -----------------------------------------------------------------------
    function fillSampleVocab() {
      document.getElementById("vocab-words").value = "預約、掛號、診所、過敏、開藥";
      document.getElementById("vocab-level").value = "TBCL 第2級 (CEFR A1+ - 基礎初階)";
      updateVocabPrompt();
      showToast("已帶入「看病掛號」主題生詞範例", "info");
    }

    function updateVocabPrompt() {
      const words = document.getElementById("vocab-words").value.trim() || "預約、掛號、診所";
      const level = document.getElementById("vocab-level").value;
      const tool = document.getElementById("vocab-tool").value;
      const audience = document.getElementById("vocab-audience").value;
      const phonetic = document.getElementById("vocab-phonetic").value;

      const selectedOpts = Array.from(document.querySelectorAll(".vocab-opt:checked")).map(cb => `- ${cb.value}`);
      const elementsText = selectedOpts.length > 0 ? selectedOpts.join("\n") : "- 詞性與精準釋義\n- 情境例句";

      const prompt = `你是一位擁有 15 年經驗的台灣專業對外華語（TCFL）教材設計師。請為我設計一份適用於【${tool}】的生詞教學簡報大綱與投影片內容。

【教學基本設定】
1. 目標生詞清單：${words}
2. 適用等級標準：${level}（請嚴格控制例句與解釋的用詞難度，不出現超綱生詞）
3. 教學對象：${audience}
4. 文字與標音格式：全程採用「${phonetic}」呈現所有華語例句與目標生詞

【每張生詞投影片必須包含以下教學元素】
${elementsText}

【輸出結構要求】
- 第 1 頁：課程封面與暖身導入問題（Warm-up Questions，1~2題與主題相關的提問）。
- 中間頁數：每個生詞獨立一頁投影片，版面清晰留白，並標註目標詞在句中的位置。
- 最後 2 頁：綜合複習小遊戲（如選詞填空、情境角色扮演任務卡）。
- 請以清楚的「投影片分頁格式（Slide 1, Slide 2...）」輸出，方便我直接匯入簡報工具使用。`;

      document.getElementById("vocab-prompt-output").value = prompt;
    }

    // 呼叫 Gemini 生成結構化生詞卡片預覽
    async function runVocabAIPreview() {
      const wordsRaw = document.getElementById("vocab-words").value.trim();
      if (!wordsRaw) {
        showToast("請先輸入至少一個目標生詞！", "error");
        return;
      }
      const level = document.getElementById("vocab-level").value;
      const phonetic = document.getElementById("vocab-phonetic").value;
      const btn = document.getElementById("btn-vocab-ai");
      const statusEl = document.getElementById("vocab-ai-status");
      const container = document.getElementById("vocab-preview-container");

      btn.disabled = true;
      btn.innerHTML = `<div class="loader-spinner !w-4 !h-4 !border-white/30 !border-t-white"></div> 生成中...`;
      statusEl.textContent = "正在透過 Gemini 產生生詞教學投影片卡片...";

      const systemPrompt = "你是台灣資深對外華語教師，請以繁體中文輸出結構化 JSON 資料，為指定生詞建立教學投影片卡片。";
      const userPrompt = `請針對以下華語生詞：「${wordsRaw}」（最多取前 5 個詞），依據等級「${level}」與標音格式「${phonetic}」，生成生詞教學簡報卡片資料。`;

      const payload = {
        contents: [{ parts: [{ text: userPrompt }] }],
        systemInstruction: { parts: [{ text: systemPrompt }] },
        generationConfig: {
          responseMimeType: "application/json",
          responseSchema: {
            type: "ARRAY",
            items: {
              type: "OBJECT",
              properties: {
                word: { type: "STRING", description: "目標生詞" },
                phonetic: { type: "STRING", description: "漢語拼音或注音" },
                pos: { type: "STRING", description: "詞性，如 V., N., Adj." },
                meaningEn: { type: "STRING", description: "精準英文釋義" },
                collocations: { type: "ARRAY", items: { type: "STRING" }, description: "2至3個常見搭配詞" },
                exampleZh: { type: "STRING", description: "貼近台灣生活的情境例句" },
                exampleEn: { type: "STRING", description: "例句英文翻譯" },
                slideTip: { type: "STRING", description: "投影片配圖或互動提問建議" }
              },
              required: ["word", "phonetic", "pos", "meaningEn", "collocations", "exampleZh", "exampleEn", "slideTip"]
            }
          }
        }
      };

      try {
        const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
        const result = await fetchWithBackoff(url, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(payload)
        });

        const rawText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
        const cards = JSON.parse(rawText);

        container.innerHTML = cards.map((card, idx) => `
          <div class="rounded-xl border border-brand-border bg-gradient-to-r from-[#F7F6F2] to-white p-4 shadow-sm space-y-2.5">
            <div class="flex flex-wrap items-baseline justify-between gap-2 border-b border-gray-200/70 pb-2">
              <div class="flex items-baseline gap-2.5">
                <span class="text-xs font-bold px-2 py-0.5 rounded bg-brand-indigo text-white">Slide ${idx + 1}</span>
                <span class="text-xl font-bold text-brand-indigo">${card.word}</span>
                <span class="text-sm font-medium text-brand-jade">${card.phonetic}</span>
                <span class="text-xs font-semibold px-2 py-0.5 rounded bg-gray-200/80 text-gray-700">${card.pos}</span>
              </div>
              <span class="text-xs sm:text-sm font-semibold text-gray-700">${card.meaningEn}</span>
            </div>
            <div class="flex flex-wrap items-center gap-1.5 text-xs">
              <span class="font-semibold text-brand-muted">常用搭配：</span>
              ${card.collocations.map(c => `<span class="px-2 py-0.5 rounded-md bg-brand-indigo/10 text-brand-indigo font-medium">${c}</span>`).join("")}
            </div>
            <div class="p-2.5 rounded-lg bg-white border border-gray-100 space-y-1">
              <p class="text-sm font-medium text-brand-ink">「${card.exampleZh}」</p>
              <p class="text-xs text-brand-muted">${card.exampleEn}</p>
            </div>
            <div class="text-xs text-amber-800 bg-amber-50/90 px-3 py-1.5 rounded-lg flex items-center gap-1.5">
              <i class="fa-regular fa-lightbulb text-brand-amber"></i>
              <span><strong>教學與視覺建議：</strong>${card.slideTip}</span>
            </div>
          </div>
        `).join("");

        statusEl.textContent = `已成功生成 ${cards.length} 張生詞簡報卡片！`;
        showToast("生詞教學簡報卡片生成完成！");
      } catch (err) {
        statusEl.textContent = "生成遇到暫時性問題，請稍後再試";
        showToast("AI 試產連線異常，請重試或直接複製提示詞使用", "error");
      } finally {
        btn.disabled = false;
        btn.innerHTML = `<i class="fa-solid fa-wand-magic-sparkles"></i> 線上試產生詞卡片`;
      }
    }

    // -----------------------------------------------------------------------
    // 3. 模組二：語法點簡報製作提示詞生成器
    // -----------------------------------------------------------------------
    function fillSampleGrammar() {
      document.getElementById("grammar-pattern").value = "連 + N / V / 句子 + 都 / 也 + VP";
      document.getElementById("grammar-func").value = "強調極端情況或出乎意料的程度，隱含「其他一般情況更不用說」的語氣。";
      document.getElementById("grammar-level").value = "TBCL 第3級 (A2)";
      updateGrammarPrompt();
      showToast("已帶入「連……都/也……」語法點範例", "info");
    }

    function updateGrammarPrompt() {
      const pattern = document.getElementById("grammar-pattern").value.trim() || "把字句";
      const func = document.getElementById("grammar-func").value.trim();
      const level = document.getElementById("grammar-level").value;
      const l1 = document.getElementById("grammar-l1").value;
      const tool = document.getElementById("grammar-tool").value;
      const phonetic = document.getElementById("global-phonetic-pref").value;

      const selectedOpts = Array.from(document.querySelectorAll(".grammar-opt:checked")).map(cb => `- ${cb.value}`);

      const prompt = `你是一位專精於「漢語作為第二語言習得（CSL/TCFL）」的資深語法教學專家。請為我設計一份適用於【${tool}】的語法教學簡報大綱。

【語法教學設定】
1. 目標語法結構：${pattern}
2. 語法語用功能：${func}
3. 適用等級：${level}
4. 學生母語背景：${l1}
5. 語言標示規範：${phonetic}

【簡報教學步驟與必備模組】
${selectedOpts.join("\n")}

【教學設計原則】
- 避免使用艱澀的語言學專有名詞向學生解釋，改用「視覺化句型公式」與「對比情境」引導學生自行歸納規則（Inductive Approach）。
- 針對【${l1}】學習者，明確列出 2 個最容易受母語負遷移影響的病句（標記 * 號）並提供糾正策略。
- 請以「逐頁投影片大綱（Slide 1 ~ Slide 8）」格式呈現。`;

      document.getElementById("grammar-prompt-output").value = prompt;
    }

    async function runGrammarAIPreview() {
      const pattern = document.getElementById("grammar-pattern").value.trim();
      if (!pattern) {
        showToast("請輸入目標語法結構！", "error");
        return;
      }
      const func = document.getElementById("grammar-func").value.trim();
      const level = document.getElementById("grammar-level").value;
      const l1 = document.getElementById("grammar-l1").value;
      const btn = document.getElementById("btn-grammar-ai");
      const statusEl = document.getElementById("grammar-ai-status");
      const container = document.getElementById("grammar-preview-container");

      btn.disabled = true;
      btn.innerHTML = `<div class="loader-spinner !w-4 !h-4 !border-white/30 !border-t-white"></div> 生成中...`;
      statusEl.textContent = "正在建構語法教學簡報逐頁大綱...";

      const userPrompt = `請針對華語語法點「${pattern}」（功能：${func}，等級：${level}，學生母語：${l1}），生成一份 5 頁精華語法教學簡報大綱（包含情境導入、句型公式、分級例句、母語偏誤分析、交際任務），使用繁體中文。`;

      const payload = {
        contents: [{ parts: [{ text: userPrompt }] }],
        generationConfig: {
          responseMimeType: "application/json",
          responseSchema: {
            type: "OBJECT",
            properties: {
              leadInDialogue: { type: "STRING", description: "Slide 1 情境導入微型對話" },
              formula: { type: "STRING", description: "Slide 2 視覺化句型公式" },
              examples: { type: "ARRAY", items: { type: "STRING" }, description: "Slide 3 肯定/否定/疑問例句組" },
              errorAnalysis: {
                type: "OBJECT",
                properties: {
                  wrongSentence: { type: "STRING", description: "常見偏誤病句" },
                  correctSentence: { type: "STRING", description: "正確句子" },
                  explanation: { type: "STRING", description: "針對該母語背景的偏誤原因與教學提醒" }
                },
                required: ["wrongSentence", "correctSentence", "explanation"]
              },
              communicativeTask: { type: "STRING", description: "Slide 5 課堂交際性口語練習活動設計" }
            },
            required: ["leadInDialogue", "formula", "examples", "errorAnalysis", "communicativeTask"]
          }
        }
      };

      try {
        const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
        const result = await fetchWithBackoff(url, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(payload)
        });

        const data = JSON.parse(result?.candidates?.[0]?.content?.parts?.[0]?.text);

        container.innerHTML = `
          <div class="space-y-3 text-sm">
            <div class="p-3.5 rounded-xl bg-[#F7F6F2] border border-brand-border">
              <span class="text-xs font-bold px-2 py-0.5 rounded bg-brand-jade text-white">Slide 1 · 情境導入 (Lead-in)</span>
              <p class="mt-2 text-brand-ink whitespace-pre-line leading-relaxed">${data.leadInDialogue}</p>
            </div>
            <div class="p-3.5 rounded-xl bg-brand-indigo/5 border border-brand-indigo/20">
              <span class="text-xs font-bold px-2 py-0.5 rounded bg-brand-indigo text-white">Slide 2 · 句型公式拆解</span>
              <p class="mt-2 text-base font-bold text-brand-indigo font-mono">${data.formula}</p>
            </div>
            <div class="p-3.5 rounded-xl bg-white border border-brand-border">
              <span class="text-xs font-bold px-2 py-0.5 rounded bg-teal-700 text-white">Slide 3 · 由淺入深例句組</span>
              <ul class="mt-2 space-y-1.5 list-disc list-inside text-brand-ink">
                ${data.examples.map(ex => `<li>${ex}</li>`).join("")}
              </ul>
            </div>
            <div class="p-3.5 rounded-xl bg-rose-50/70 border border-rose-200">
              <span class="text-xs font-bold px-2 py-0.5 rounded bg-rose-600 text-white">Slide 4 · ${l1} 偏誤預測與糾正</span>
              <div class="mt-2 space-y-1 text-xs sm:text-sm">
                <p class="text-rose-700 font-medium"><i class="fa-solid fa-xmark mr-1"></i>常見病句：${data.errorAnalysis.wrongSentence}</p>
                <p class="text-brand-jade font-medium"><i class="fa-solid fa-check mr-1"></i>正確表達：${data.errorAnalysis.correctSentence}</p>
                <p class="text-gray-700 text-xs mt-1 pt-1 border-t border-rose-200/60"><strong>教學提示：</strong>${data.errorAnalysis.explanation}</p>
              </div>
            </div>
            <div class="p-3.5 rounded-xl bg-amber-50/70 border border-amber-200">
              <span class="text-xs font-bold px-2 py-0.5 rounded bg-brand-amber text-white">Slide 5 · 交際性產出任務</span>
              <p class="mt-2 text-brand-ink text-xs sm:text-sm leading-relaxed">${data.communicativeTask}</p>
            </div>
          </div>
        `;
        statusEl.textContent = "語法簡報大綱生成完成！";
        showToast("語法教學簡報大綱已生成！");
      } catch (err) {
        statusEl.textContent = "生成遇到暫時性問題，請稍後再試";
        showToast("AI 試產連線異常，請重試", "error");
      } finally {
        btn.disabled = false;
        btn.innerHTML = `<i class="fa-solid fa-wand-magic-sparkles"></i> 線上試產語法簡報大綱`;
      }
    }

    // -----------------------------------------------------------------------
    // 4. 模組三：生詞示意表徵圖／影片生成器
    // -----------------------------------------------------------------------
    function setVisualPreset(word, scene) {
      document.getElementById("visual-word").value = word;
      document.getElementById("visual-scene").value = scene;
      updateVisualPrompt();
      showToast(`已載入「${word}」視覺情境範例`, "info");
    }

    function updateVisualPrompt() {
      const word = document.getElementById("visual-word").value.trim() || "排隊";
      const scene = document.getElementById("visual-scene").value.trim() || "台灣夜市小吃攤前人們整齊排隊等待購買飲料";
      const media = document.getElementById("visual-media").value;
      const ratio = document.getElementById("visual-ratio").value;
      const style = document.getElementById("visual-style").value;

      const styleMap = {
        "flat-vector": "clean flat vector educational illustration, warm pastel palette, clear facial expressions and body language, modern textbook art style",
        "ghibli": "Studio Ghibli inspired warm hand-painted watercolor anime illustration, soft natural sunlight, cozy Taiwanese street atmosphere, expressive characters",
        "realistic": "candid lifestyle photography, natural daylight, 35mm lens, authentic Taiwanese daily life setting, shallow depth of field",
        "clay-3d": "cute 3D clay render style, soft studio lighting, rounded tactile shapes, vibrant yet gentle educational colors, Pixar-like charm",
        "minimal-icon": "minimalist clean line art illustration on pure soft white background, high visual clarity for vocabulary flashcard, subtle accent color"
      };

      const styleZhMap = {
        "flat-vector": "扁平化現代華語教材插畫風格，人物動作與表情清晰易懂",
        "ghibli": "吉卜力溫暖手繪水彩動畫風格，充滿台灣日常陽光氛圍",
        "realistic": "自然寫實生活攝影風格，真實台灣街景與日常互動",
        "clay-3d": "3D 可愛黏土模型質感，柔和立體光影，適合兒童與初學者",
        "minimal-icon": "極簡純白背景線條示意圖，單一視覺焦點，適合字卡辨識"
      };

      const mediaTagEn = media === "video"
        ? "5-second smooth cinematic loop video, subtle natural camera pan, clear continuous action demonstrating the verb/concept,"
        : "single clear educational flashcard illustration,";

      const enPrompt = `${mediaTagEn} depicting the concept of "${word}": ${scene}. Style: ${styleMap[style]}. Composition: clear focal point, easy for language learners to understand at a glance. Strict constraints: NO text, NO Chinese characters, NO English letters, NO subtitles, NO watermark. --ar ${ratio}`;

      const zhPrompt = `【華語生詞視覺教具腳本】\n目標生詞：${word}（${media === "video" ? "4~6秒動態示意短片" : "靜態教學示意圖"}，比例 ${ratio}）\n畫面情境：${scene}。\n藝術風格：${styleZhMap[style]}。\n教學要求：人物肢體動作與情境線索必須明確，畫面中「不可出現任何文字、招牌亂碼或浮水印」，讓學習者能透過視覺線索直接推論詞義。`;

      document.getElementById("visual-prompt-en").value = enPrompt;
      document.getElementById("visual-prompt-zh").value = zhPrompt;
    }

    async function runVisualAIGenerate() {
      const enPrompt = document.getElementById("visual-prompt-en").value.trim();
      const word = document.getElementById("visual-word").value.trim() || "生詞";
      const ratio = document.getElementById("visual-ratio").value;
      const btn = document.getElementById("btn-visual-ai");
      const statusEl = document.getElementById("visual-ai-status");
      const container = document.getElementById("visual-image-container");

      btn.disabled = true;
      btn.innerHTML = `<div class="loader-spinner !w-4 !h-4 !border-white/30 !border-t-white"></div> 繪製中...`;
      statusEl.textContent = "正在呼叫 Gemini 圖像引擎繪製教學示意圖...";
      container.innerHTML = `
        <div class="flex flex-col items-center py-10 space-y-3">
          <div class="loader-spinner !w-10 !h-10 !border-amber-200 !border-t-brand-amber"></div>
          <p class="text-sm font-medium text-brand-ink">正在為生詞「${word}」繪製無文字情境示意圖...</p>
          <p class="text-xs text-brand-muted">約需 5~10 秒，請稍候</p>
        </div>
      `;

      // 清理 --ar 參數以符合 Imagen/Gemini 圖片生成格式
      const cleanPrompt = enPrompt.replace(/--ar\s+\S+/g, "").trim();

      const payload = {
        contents: [{
          role: "user",
          parts: [{ text: cleanPrompt }]
        }],
        generationConfig: {
          responseModalities: ["IMAGE"],
          imageConfig: { aspectRatio: ratio }
        }
      };

      try {
        const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-flash-image:generateContent?key=${apiKey}`;
        const result = await fetchWithBackoff(url, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(payload)
        });

        const part = result?.candidates?.[0]?.content?.parts?.find(p => p.inlineData);
        if (!part || !part.inlineData?.data) {
          throw new Error("未回傳圖像資料");
        }

        const imageUrl = `data:${part.inlineData.mimeType || "image/png"};base64,${part.inlineData.data}`;

        container.innerHTML = `
          <div class="w-full space-y-3 flex flex-col items-center">
            <img src="${imageUrl}" alt="生詞「${word}」教學示意圖" class="max-h-[380px] w-auto rounded-xl shadow-md border border-brand-border object-contain" />
            <div class="flex flex-wrap items-center justify-between w-full gap-2 pt-2 border-t border-gray-200">
              <span class="text-xs font-semibold text-brand-ink">生詞「${word}」示意圖（比例 ${ratio}）</span>
              <a href="${imageUrl}" download="TCFL_${word}_visual.png" class="px-3 py-1.5 rounded-lg bg-brand-indigo text-white text-xs font-semibold hover:bg-[#163B4F] transition flex items-center gap-1.5">
                <i class="fa-solid fa-download"></i> 下載示意圖 PNG
              </a>
            </div>
          </div>
        `;
        statusEl.textContent = "教學示意圖生成成功！可直接下載放入投影片";
        showToast(`生詞「${word}」示意圖繪製完成！`);
      } catch (err) {
        container.innerHTML = `
          <div class="text-center py-8 px-4 space-y-2">
            <i class="fa-solid fa-triangle-exclamation text-2xl text-amber-500"></i>
            <p class="text-sm font-medium text-brand-ink">即時圖像生成暫時無法連線</p>
            <p class="text-xs text-brand-muted">您可以直接點擊上方「複製英文 Prompt」，貼至 Midjourney、ImageFX 或 ChatGPT 立即生圖。</p>
          </div>
        `;
        statusEl.textContent = "請複製上方英文 Prompt 至外部繪圖工具";
        showToast("圖像引擎暫時忙碌，建議直接複製英文 Prompt 使用", "error");
      } finally {
        btn.disabled = false;
        btn.innerHTML = `<i class="fa-solid fa-image"></i> 即時 AI 生成示意圖預覽`;
      }
    }

    // -----------------------------------------------------------------------
    // 5. 模組四：教材比對資料庫 & 國教院等級比對連結
    // -----------------------------------------------------------------------
    const tcflDatabase = [
      // TBCL 1
      { item: "請", pinyin: "qǐng", type: "詞彙", tbcl: "TBCL 1", dangdai: "第一冊 L1", shidai: "第一冊 L1", pavc: "第一冊 L1", desc: "please; to invite" },
      { item: "謝謝", pinyin: "xièxie", type: "詞彙", tbcl: "TBCL 1", dangdai: "第一冊 L1", shidai: "第一冊 L1", pavc: "第一冊 L1", desc: "thank you" },
      { item: "喜歡", pinyin: "xǐhuān", type: "詞彙", tbcl: "TBCL 1", dangdai: "第一冊 L2", shidai: "第一冊 L2", pavc: "第一冊 L3", desc: "to like" },
      { item: "週末", pinyin: "zhōumò", type: "詞彙", tbcl: "TBCL 1", dangdai: "第一冊 L4", shidai: "第一冊 L4", pavc: "第一冊 L5", desc: "weekend" },
      { item: "方便", pinyin: "fāngbiàn", type: "詞彙", tbcl: "TBCL 1", dangdai: "第一冊 L8", shidai: "第一冊 L7", pavc: "第一冊 L9", desc: "convenient" },
      { item: "A 是 B", pinyin: "A shì B", type: "語法", tbcl: "TBCL 1", dangdai: "第一冊 L1", shidai: "第一冊 L1", pavc: "第一冊 L1", desc: "判斷句基本結構" },
      { item: "V + 過", pinyin: "V + guò", type: "語法", tbcl: "TBCL 1", dangdai: "第一冊 L11", shidai: "第一冊 L10", pavc: "第一冊 L12", desc: "表示曾經有過的經驗" },
      { item: "太 + Adj + 了", pinyin: "tài + Adj + le", type: "語法", tbcl: "TBCL 1", dangdai: "第一冊 L3", shidai: "第一冊 L3", pavc: "第一冊 L4", desc: "表示程度高或讚嘆" },

      // TBCL 2
      { item: "打算", pinyin: "dǎsuàn", type: "詞彙", tbcl: "TBCL 2", dangdai: "第一冊 L10", shidai: "第一冊 L9", pavc: "第一冊 L11", desc: "to plan; to intend" },
      { item: "順便", pinyin: "shùnbiàn", type: "詞彙", tbcl: "TBCL 2", dangdai: "第二冊 L2", shidai: "第二冊 L1", pavc: "第二冊 L3", desc: "conveniently; on the way" },
      { item: "預約", pinyin: "yùyuē", type: "詞彙", tbcl: "TBCL 2", dangdai: "第二冊 L5", shidai: "第二冊 L4", pavc: "第二冊 L6", desc: "to make an appointment / reservation" },
      { item: "掛號", pinyin: "guàhào", type: "詞彙", tbcl: "TBCL 2", dangdai: "第二冊 L7", shidai: "第二冊 L6", pavc: "第二冊 L8", desc: "to register (at a hospital/clinic)" },
      { item: "打折", pinyin: "dǎzhé", type: "詞彙", tbcl: "TBCL 2", dangdai: "第二冊 L3", shidai: "第二冊 L2", pavc: "第二冊 L4", desc: "to give a discount" },
      { item: "逛街", pinyin: "guàngjiē", type: "詞彙", tbcl: "TBCL 2", dangdai: "第一冊 L9", shidai: "第一冊 L8", pavc: "第一冊 L10", desc: "to go window shopping / stroll" },
      { item: "決定", pinyin: "juédìng", type: "詞彙", tbcl: "TBCL 2", dangdai: "第二冊 L1", shidai: "第一冊 L12", pavc: "第二冊 L2", desc: "to decide; decision" },
      { item: "雖然……，可是/不過……", pinyin: "suīrán..., kěshì...", type: "語法", tbcl: "TBCL 2", dangdai: "第一冊 L12", shidai: "第一冊 L11", pavc: "第二冊 L1", desc: "轉折複句（讓步轉折）" },
      { item: "越 A 越 B", pinyin: "yuè A yuè B", type: "語法", tbcl: "TBCL 2", dangdai: "第二冊 L4", shidai: "第二冊 L3", pavc: "第二冊 L5", desc: "表示程度隨條件同步遞增" },
      { item: "從 A 到 B 怎麼走", pinyin: "cóng A dào B zěnme zǒu", type: "語法", tbcl: "TBCL 2", dangdai: "第一冊 L7", shidai: "第一冊 L6", pavc: "第一冊 L8", desc: "詢問交通路線與方位移動" },

      // TBCL 3
      { item: "排隊", pinyin: "páiduì", type: "詞彙", tbcl: "TBCL 3", dangdai: "第二冊 L9", shidai: "第二冊 L8", pavc: "第二冊 L10", desc: "to stand in line / queue up" },
      { item: "過敏", pinyin: "guòmǐn", type: "詞彙", tbcl: "TBCL 3", dangdai: "第二冊 L7", shidai: "第二冊 L6", pavc: "第三冊 L2", desc: "to be allergic; allergy" },
      { item: "習慣", pinyin: "xíguàn", type: "詞彙", tbcl: "TBCL 3", dangdai: "第二冊 L6", shidai: "第二冊 L5", pavc: "第二冊 L7", desc: "habit; to be accustomed to" },
      { item: "環境", pinyin: "huánjìng", type: "詞彙", tbcl: "TBCL 3", dangdai: "第二冊 L11", shidai: "第二冊 L10", pavc: "第三冊 L1", desc: "environment; surroundings" },
      { item: "經驗", pinyin: "jīngyàn", type: "詞彙", tbcl: "TBCL 3", dangdai: "第二冊 L12", shidai: "第二冊 L11", pavc: "第三冊 L3", desc: "experience" },
      { item: "悶熱", pinyin: "mēnrè", type: "詞彙", tbcl: "TBCL 3", dangdai: "第三冊 L2", shidai: "第二冊 L12", pavc: "第三冊 L4", desc: "sultry; hot and humid" },
      { item: "把 + O + V + 結果/趨向", pinyin: "bǎ + O + V...", type: "語法", tbcl: "TBCL 3", dangdai: "第二冊 L8", shidai: "第二冊 L7", pavc: "第二冊 L9", desc: "處置式「把」字句基礎結構" },
      { item: "連 + N/V + 都/也 + VP", pinyin: "lián... dōu/yě...", type: "語法", tbcl: "TBCL 3", dangdai: "第二冊 L10", shidai: "第二冊 L9", pavc: "第三冊 L1", desc: "強調極端例子以突顯程度" },
      { item: "被字句（被動式）", pinyin: "N1 + bèi + (N2) + VP", type: "語法", tbcl: "TBCL 3", dangdai: "第二冊 L13", shidai: "第二冊 L12", pavc: "第三冊 L2", desc: "表示受事者遭遇某種動作結果" },

      // TBCL 4
      { item: "效率", pinyin: "xiàolǜ", type: "詞彙", tbcl: "TBCL 4", dangdai: "第三冊 L5", shidai: "第三冊 L4", pavc: "第三冊 L8", desc: "efficiency" },
      { item: "壓力", pinyin: "yālì", type: "詞彙", tbcl: "TBCL 4", dangdai: "第三冊 L3", shidai: "第三冊 L2", pavc: "第三冊 L6", desc: "pressure; stress" },
      { item: "尊重", pinyin: "zūnzhòng", type: "詞彙", tbcl: "TBCL 4", dangdai: "第三冊 L7", shidai: "第三冊 L6", pavc: "第三冊 L10", desc: "to respect" },
      { item: "現象", pinyin: "xiànxiàng", type: "詞彙", tbcl: "TBCL 4", dangdai: "第三冊 L9", shidai: "第三冊 L8", pavc: "第四冊 L1", desc: "phenomenon" },
      { item: "溝通", pinyin: "gōutōng", type: "詞彙", tbcl: "TBCL 4", dangdai: "第三冊 L6", shidai: "第三冊 L5", pavc: "第三冊 L9", desc: "to communicate; communication" },
      { item: "不但……，而且……", pinyin: "búdàn..., érqiě...", type: "語法", tbcl: "TBCL 4", dangdai: "第三冊 L1", shidai: "第二冊 L14", pavc: "第三冊 L3", desc: "遞進複句（進一層說明）" },
      { item: "除了……以外，還/都……", pinyin: "chúle... yǐwài...", type: "語法", tbcl: "TBCL 4", dangdai: "第二冊 L15", shidai: "第三冊 L1", pavc: "第三冊 L5", desc: "表示排除或附加範圍" },
      { item: "對……來說", pinyin: "duì... láishuō", type: "語法", tbcl: "TBCL 4", dangdai: "第三冊 L4", shidai: "第三冊 L3", pavc: "第三冊 L7", desc: "引出觀點或立場的對象" },

      // TBCL 5
      { item: "趨勢", pinyin: "qūshì", type: "詞彙", tbcl: "TBCL 5", dangdai: "第四冊 L2", shidai: "第四冊 L1", pavc: "第四冊 L5", desc: "trend; tendency" },
      { item: "永續", pinyin: "yǒngxù", type: "詞彙", tbcl: "TBCL 5", dangdai: "第四冊 L8", shidai: "第四冊 L7", pavc: "第五冊 L2", desc: "sustainable; sustainability" },
      { item: "觀念", pinyin: "guānniàn", type: "詞彙", tbcl: "TBCL 5", dangdai: "第四冊 L1", shidai: "第三冊 L12", pavc: "第四冊 L3", desc: "concept; notion; mindset" },
      { item: "偏見", pinyin: "piānjiàn", type: "詞彙", tbcl: "TBCL 5", dangdai: "第四冊 L5", shidai: "第四冊 L4", pavc: "第四冊 L8", desc: "prejudice; bias" },
      { item: "矛盾", pinyin: "máodùn", type: "詞彙", tbcl: "TBCL 5", dangdai: "第四冊 L6", shidai: "第四冊 L5", pavc: "第四冊 L9", desc: "contradiction; contradictory" },
      { item: "既然……，就……", pinyin: "jìrán..., jiù...", type: "語法", tbcl: "TBCL 5", dangdai: "第三冊 L11", shidai: "第三冊 L10", pavc: "第四冊 L2", desc: "推論因果複句（根據已知事實推論）" },
      { item: "與其 A，不如 B", pinyin: "yǔqí A, bùrú B", type: "語法", tbcl: "TBCL 5", dangdai: "第四冊 L3", shidai: "第四冊 L2", pavc: "第四冊 L6", desc: "選擇複句（權衡利弊後捨A取B）" },

      // TBCL 6
      { item: "潛移默化", pinyin: "qiányímòhuà", type: "詞彙", tbcl: "TBCL 6", dangdai: "第五冊 L3", shidai: "第五冊 L2", pavc: "第五冊 L6", desc: "imperceptible influence (idiom)" },
      { item: "循序漸進", pinyin: "xúnxùjiànjìn", type: "詞彙", tbcl: "TBCL 6", dangdai: "第五冊 L5", shidai: "第五冊 L4", pavc: "第五冊 L8", desc: "to proceed step by step" },
      { item: "相輔相成", pinyin: "xiāngfǔxiāngchéng", type: "詞彙", tbcl: "TBCL 6", dangdai: "第五冊 L7", shidai: "第五冊 L6", pavc: "第五冊 L10", desc: "to complement each other" },
      { item: "權衡", pinyin: "quánhéng", type: "詞彙", tbcl: "TBCL 6", dangdai: "第五冊 L2", shidai: "第五冊 L1", pavc: "第五冊 L4", desc: "to weigh; to balance (pros and cons)" },
      { item: "總而言之", pinyin: "zǒng'éryánzhī", type: "語法", tbcl: "TBCL 6", dangdai: "第四冊 L10", shidai: "第四冊 L9", pavc: "第五冊 L1", desc: "篇章總結連接詞（書面與正式演講）" },
      { item: "無可厚非", pinyin: "wúkěhòufēi", type: "詞彙", tbcl: "TBCL 6", dangdai: "第六冊 L1", shidai: "第五冊 L9", pavc: "第五冊 L12", desc: "understandable; beyond reproach" }
    ];

    function getLevelBadgeColor(tbcl) {
      if (tbcl.includes("1")) return "bg-emerald-100 text-emerald-800 border-emerald-200";
      if (tbcl.includes("2")) return "bg-teal-100 text-teal-800 border-teal-200";
      if (tbcl.includes("3")) return "bg-sky-100 text-sky-800 border-sky-200";
      if (tbcl.includes("4")) return "bg-indigo-100 text-indigo-800 border-indigo-200";
      if (tbcl.includes("5")) return "bg-amber-100 text-amber-800 border-amber-200";
      return "bg-rose-100 text-rose-800 border-rose-200";
    }

    function filterDatabase() {
      const query = document.getElementById("db-search").value.trim().toLowerCase();
      const typeFilter = document.getElementById("db-type-filter").value;
      const levelFilter = document.getElementById("db-level-filter").value;

      const filtered = tcflDatabase.filter(row => {
        const matchQuery = !query ||
          row.item.toLowerCase().includes(query) ||
          row.pinyin.toLowerCase().includes(query) ||
          row.desc.toLowerCase().includes(query) ||
          row.dangdai.toLowerCase().includes(query) ||
          row.shidai.toLowerCase().includes(query);
        const matchType = typeFilter === "all" || row.type === typeFilter;
        const matchLevel = levelFilter === "all" || row.tbcl === levelFilter;
        return matchQuery && matchType && matchLevel;
      });

      const tbody = document.getElementById("db-table-body");
      tbody.innerHTML = filtered.map(row => `
        <tr class="hover:bg-[#F7F6F2]/70 transition">
          <td class="py-3 px-3.5">
            <div class="font-bold text-brand-ink">${row.item}</div>
            <div class="text-[11px] text-brand-muted font-mono">${row.pinyin}</div>
          </td>
          <td class="py-3 px-3">
            <span class="text-[11px] font-semibold px-2 py-0.5 rounded-md ${row.type === "詞彙" ? "bg-gray-100 text-gray-700" : "bg-purple-100 text-purple-800"}">${row.type}</span>
          </td>
          <td class="py-3 px-3">
            <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full border ${getLevelBadgeColor(row.tbcl)}">${row.tbcl}</span>
          </td>
          <td class="py-3 px-3 text-xs text-gray-700 font-medium">${row.dangdai}</td>
          <td class="py-3 px-3 text-xs text-gray-700 font-medium">${row.shidai}</td>
          <td class="py-3 px-3 text-xs text-gray-700 font-medium">${row.pavc}</td>
          <td class="py-3 px-3.5 text-xs text-brand-muted">${row.desc}</td>
          <td class="py-3 px-3 text-center">
            <button onclick="sendItemToGenerator('${row.item.replace(/'/g, "\\'")}', '${row.type}', '${row.tbcl}')" class="px-2.5 py-1 rounded-lg bg-brand-indigo/10 text-brand-indigo hover:bg-brand-indigo hover:text-white text-xs font-semibold transition whitespace-nowrap">
              <i class="fa-solid fa-share mr-1"></i>備課
            </button>
          </td>
        </tr>
      `).join("");

      document.getElementById("db-count-label").textContent = `顯示 ${filtered.length} / ${tcflDatabase.length} 筆資料`;
    }

    // 從資料庫一鍵帶入生詞或語法生成器
    function sendItemToGenerator(item, type, tbcl) {
      if (type === "詞彙") {
        document.getElementById("vocab-words").value = item;
        updateVocabPrompt();
        switchTab("vocab");
        showToast(`已將生詞「${item}」(${tbcl}) 帶入生詞簡報生成器！`);
      } else {
        document.getElementById("grammar-pattern").value = item;
        updateGrammarPrompt();
        switchTab("grammar");
        showToast(`已將語法「${item}」(${tbcl}) 帶入語法簡報生成器！`);
      }
    }

    function fillSampleAnalyzerText() {
      document.getElementById("analyzer-input").value = "週末我打算跟朋友去夜市逛街。因為那家小吃攤非常有名，每次去都要排隊，所以我們決定提早出發，順便看看有沒有打折的衣服。雖然天氣有點悶熱，不過大家還是玩得很開心。";
      analyzeTextVocabulary();
    }

    function analyzeTextVocabulary() {
      const text = document.getElementById("analyzer-input").value.trim();
      const resultBox = document.getElementById("analyzer-result");
      if (!text) {
        showToast("請先貼上一段課文或生詞表！", "error");
        return;
      }

      const matched = tcflDatabase.filter(entry => entry.type === "詞彙" && text.includes(entry.item));

      if (matched.length === 0) {
        resultBox.innerHTML = `
          <div class="text-xs text-brand-ink space-y-1">
            <p class="font-semibold">比對完成：內建精選核心詞庫中暫無完全相符之目標詞。</p>
            <p class="text-brand-muted">建議點擊上方「臺灣華語文能力基準 (TBCL)」官方查詢系統進行完整全文斷詞分析。</p>
          </div>
        `;
        return;
      }

      // 依 TBCL 等級排序
      matched.sort((a, b) => a.tbcl.localeCompare(b.tbcl));

      resultBox.innerHTML = `
        <div class="flex items-center justify-between border-b border-brand-border pb-2">
          <span class="text-xs font-bold text-teal-800">偵測到 ${matched.length} 個資料庫核心分級詞彙：</span>
          <button onclick="sendMatchedToVocab()" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-brand-indigo text-white hover:bg-[#163B4F] transition">
            全部匯入生詞簡報生成器
          </button>
        </div>
        <div class="flex flex-wrap gap-2 pt-1" id="matched-vocab-chips" data-words="${matched.map(m => m.item).join("、")}">
          ${matched.map(m => `
            <div class="px-2.5 py-1.5 rounded-xl bg-white border border-brand-border shadow-sm flex items-center gap-2 text-xs">
              <span class="font-bold text-brand-ink">${m.item}</span>
              <span class="text-[10px] font-bold px-1.5 py-0.5 rounded border ${getLevelBadgeColor(m.tbcl)}">${m.tbcl}</span>
              <span class="text-[11px] text-brand-muted">當代${m.dangdai}</span>
            </div>
          `).join("")}
        </div>
      `;
      showToast(`完成比對！共標註出 ${matched.length} 個分級核心詞彙`);
    }

    function sendMatchedToVocab() {
      const chips = document.getElementById("matched-vocab-chips");
      if (!chips) return;
      const words = chips.getAttribute("data-words");
      document.getElementById("vocab-words").value = words;
      updateVocabPrompt();
      switchTab("vocab");
      showToast("已將檢測出的分級生詞匯入簡報生成器！");
    }

    // -----------------------------------------------------------------------
    // 6. 模組五：Information Gap（資訊差）工作單生成器
    // -----------------------------------------------------------------------
    const infoGapPresets = {
      restaurant: {
        grammar: "請問……多少錢？ / ……有什麼特色？ / 我想點……",
        taskTitle: "任務主題：台灣特色夜市美食攤位點餐與價格調查",
        instructionA: "你和同學正在逛台灣夜市，你想點餐但菜單上有部分價格或特色沒寫清楚。請用目標句型詢問 Student B，並把缺少的資訊填進表格裡（不可偷看對方的紙！）。",
        instructionB: "你和同學正在逛台灣夜市，你想點餐但菜單上有部分價格或特色沒寫清楚。請用目標句型詢問 Student A，並把缺少的資訊填進表格裡（不可偷看對方的紙！）。",
        headers: ["餐點名稱", "價格 (NTD)", "口味 / 特色", "辣度選擇"],
        rowsA: [
          ["珍珠奶茶", "65 元", "黑糖珍珠、鮮奶", "無辣"],
          ["牛肉麵", "（問 B）", "紅燒湯頭、半筋半肉", "（問 B）"],
          ["小籠包", "120 元", "（問 B）", "不辣"],
          ["鹽酥雞", "（問 B）", "九層塔香氣、酥脆", "小辣 / 大辣"]
        ],
        rowsB: [
          ["珍珠奶茶", "（問 A）", "（問 A）", "無辣"],
          ["牛肉麵", "180 元", "紅燒湯頭、半筋半肉", "可選微辣"],
          ["小籠包", "（問 A）", "皮薄湯汁多（一籠8顆）", "（問 A）"],
          ["鹽酥雞", "85 元", "（問 A）", "小辣 / 大辣"]
        ]
      },
      directions: {
        grammar: "請問從 A 到 B 怎麼走？ / 坐捷運幾號線？ / 在哪一站下車？",
        taskTitle: "任務主題：台北一日遊景點交通路線大接力",
        instructionA: "你和夥伴要帶外國朋友玩台北，但你們手上的交通指南各缺了一半。請用目標句型互相詢問，補齊完整的捷運與步行路線。",
        instructionB: "你和夥伴要帶外國朋友玩台北，但你們手上的交通指南各缺了一半。請用目標句型互相詢問，補齊完整的捷運與步行路線。",
        headers: ["起點 → 目的地", "搭乘捷運路線", "下車站名與出口", "出站後步行時間"],
        rowsA: [
          ["台北車站 → 台北101", "淡水信義線（紅線）", "台北101/世貿站 4號出口", "約 2 分鐘"],
          ["台北101 → 象山步道", "（問 B）", "象山站 2號出口", "（問 B）"],
          ["象山站 → 西門町", "板南線（藍線）", "（問 B）", "約 1 分鐘"],
          ["西門町 → 士林夜市", "（問 B）", "劍潭站 1號出口", "（問 B）"]
        ],
        rowsB: [
          ["台北車站 → 台北101", "（問 A）", "台北101/世貿站 4號出口", "（問 A）"],
          ["台北101 → 象山步道", "淡水信義線（往象山）", "（問 A）", "約 10 分鐘"],
          ["象山站 → 西門町", "（問 A）", "西門站 6號出口", "（問 A）"],
          ["西門町 → 士林夜市", "淡水信義線（往淡水）", "（問 A）", "約 5 分鐘"]
        ]
      },
      schedule: {
        grammar: "你星期六上午有空嗎？ / 我們約幾點在……見面？",
        taskTitle: "任務主題：週末小組報告與看電影時間協調",
        instructionA: "你們這週末要一起準備華語課報告，還要去看一場電影。請透過對話找出兩人「都有空」的共同時段，並記錄對方的行程。",
        instructionB: "你們這週末要一起準備華語課報告，還要去看一場電影。請透過對話找出兩人「都有空」的共同時段，並記錄對方的行程。",
        headers: ["時段", "星期六 (Saturday)", "星期日 (Sunday)", "共同決定事項"],
        rowsA: [
          ["上午 09:00-12:00", "【我有事】去圖書館還書", "【我有空】", "（討論後填寫）"],
          ["下午 14:00-17:00", "【我有空】", "【我有事】跟家人吃飯", "（討論後填寫）"],
          ["晚上 19:00-21:00", "【我有空】", "【我有空】", "（討論後填寫）"]
        ],
        rowsB: [
          ["上午 09:00-12:00", "【我有空】", "【我有事】上游泳課", "（討論後填寫）"],
          ["下午 14:00-17:00", "【我有空】", "【我有空】", "（討論後填寫）"],
          ["晚上 19:00-21:00", "【我有事】打工到八點半", "【我有空】", "（討論後填寫）"]
        ]
      },
      renting: {
        grammar: "一個月房租多少錢？ / 離捷運站近不近？ / 房子裡有什麼設備？",
        taskTitle: "任務主題：留學生台北租屋看房條件比一比",
        instructionA: "你和室友正在找校外租屋，你們各自打電話問了兩間房子的部分資訊。請互相詢問並比較哪一間最符合預算（每月15,000元以下、近捷運）。",
        instructionB: "你和室友正在找校外租屋，你們各自打電話問了兩間房子的部分資訊。請互相詢問並比較哪一間最符合預算（每月15,000元以下、近捷運）。",
        headers: ["房屋編號", "每月租金", "距離捷運站", "包含設備與水電"],
        rowsA: [
          ["A 套房（師大路）", "13,500 元", "（問 B）", "冷氣、洗衣機、含網路"],
          ["B 雅房（公館站）", "（問 B）", "走路 3 分鐘", "（問 B）"],
          ["C 套房（古亭站）", "16,000 元", "（問 B）", "全套家具、電費一度5元"]
        ],
        rowsB: [
          ["A 套房（師大路）", "（問 A）", "走路 8 分鐘", "（問 A）"],
          ["B 雅房（公館站）", "9,500 元", "（問 A）", "共用廚房、水電費平分"],
          ["C 套房（古亭站）", "（問 A）", "走路 2 分鐘", "（問 A）"]
        ]
      }
    };

    function renderWorksheetCards(data) {
      const level = document.getElementById("ig-level").value;
      const grammar = document.getElementById("ig-grammar").value;

      const buildHTML = (role, badgeColor, borderColor, instruction, rows) => `
        <div class="flex items-center justify-between border-b-2 ${borderColor} pb-3">
          <div>
            <span class="text-xs font-bold px-2.5 py-1 rounded-md ${badgeColor} text-white tracking-wide">${role}</span>
            <h3 class="text-base sm:text-lg font-bold text-brand-ink mt-1.5">${data.taskTitle}</h3>
          </div>
          <div class="text-right text-xs text-brand-muted">
            <div>等級：${level.split(" ")[0]}</div>
            <div class="mt-1">姓名：_____________</div>
          </div>
        </div>

        <div class="p-3 rounded-xl bg-[#F7F6F2] border border-brand-border text-xs text-brand-ink leading-relaxed">
          <strong><i class="fa-solid fa-circle-info mr-1 text-brand-indigo"></i>任務說明：</strong>${instruction}
        </div>

        <div class="p-3 rounded-xl bg-amber-50/80 border border-amber-200 text-xs">
          <span class="font-bold text-amber-900"><i class="fa-solid fa-comments mr-1 text-brand-amber"></i>可用參考句型：</span>
          <span class="font-medium text-amber-950">${grammar}</span>
        </div>

        <div class="overflow-x-auto rounded-xl border border-gray-300">
          <table class="w-full text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-gray-100 border-b border-gray-300 text-brand-ink">
                ${data.headers.map(h => `<th class="py-2.5 px-3 font-bold border-r border-gray-300 last:border-r-0">${h}</th>`).join("")}
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-300">
              ${rows.map(r => `
                <tr>
                  ${r.map(cell => {
                    const isGap = cell.includes("問") || cell.includes("討論");
                    return `<td class="py-3 px-3 border-r border-gray-300 last:border-r-0 ${isGap ? "bg-rose-50/50 text-rose-600 font-semibold italic" : "text-brand-ink"}">${cell}</td>`;
                  }).join("")}
                </tr>
              `).join("")}
            </tbody>
          </table>
        </div>

        <div class="pt-2 text-[11px] text-brand-muted flex items-center justify-between">
          <span>※ 請全程使用華語口頭詢問，勿直接給對方看工作單。</span>
          <span>TCFL Teaching Hub</span>
        </div>
      `;

      document.getElementById("worksheet-a").innerHTML = buildHTML(
        "STUDENT A 工作單",
        "bg-brand-indigo",
        "border-brand-indigo/30",
        data.instructionA,
        data.rowsA
      );

      document.getElementById("worksheet-b").innerHTML = buildHTML(
        "STUDENT B 工作單",
        "bg-brand-jade",
        "border-brand-jade/30",
        data.instructionB,
        data.rowsB
      );
    }

    function onInfoGapConfigChange() {
      const topicKey = document.getElementById("ig-topic").value;
      const preset = infoGapPresets[topicKey];
      if (preset) {
        document.getElementById("ig-grammar").value = preset.grammar;
        renderWorksheetCards(preset);
      }
      updateInfoGapPrompt();
    }

    function updateInfoGapPrompt() {
      const topicSelect = document.getElementById("ig-topic");
      const topicText = topicSelect.options[topicSelect.selectedIndex].text;
      const level = document.getElementById("ig-level").value;
      const format = document.getElementById("ig-format").value;
      const grammar = document.getElementById("ig-grammar").value;
      const phonetic = document.getElementById("global-phonetic-pref").value;

      const prompt = `你是一位專精於「任務型華語教學（TBLT）」的教材設計師。請為我設計一份雙人互動的【Information Gap（資訊差）課堂工作單】。

【工作單設計參數】
1. 任務情境主題：${topicText}
2. 學生華語等級：${level}
3. 活動互動形式：${format}
4. 核心目標句型：${grammar}
5. 文字規範：${phonetic}（台灣慣用語彙）

【嚴格輸出要求】
- 必須分成「Student A 工作單」與「Student B 工作單」兩部分，兩者的資訊必須嚴格互補（A 缺的資料剛好在 B 手上，B 缺的資料剛好在 A 手上）。
- 每份工作單需包含：(1) 簡短任務目標說明、(2) 目標句型提示框、(3) 包含 4~5 列資訊挖空的 Markdown 表格、(4) 任務完成後的口語報告問題（Post-task）。`;

      document.getElementById("ig-prompt-output").value = prompt;
    }

    // 呼叫 Gemini 根據自訂句型動態生成全新的 A/B 工作單
    async function runInfoGapAI() {
      const topicSelect = document.getElementById("ig-topic");
      const topicText = topicSelect.options[topicSelect.selectedIndex].text;
      const level = document.getElementById("ig-level").value;
      const format = document.getElementById("ig-format").value;
      const grammar = document.getElementById("ig-grammar").value.trim();
      const btn = document.getElementById("btn-ig-ai");

      btn.disabled = true;
      btn.innerHTML = `<div class="loader-spinner !w-4 !h-4 !border-white/30 !border-t-white"></div> AI 設計中...`;

      const userPrompt = `請設計一份全新的繁體中文華語課堂 Information Gap 雙人工作單，主題：「${topicText}」，等級：「${level}」，形式：「${format}」，核心句型：「${grammar}」。請確保 A 與 B 表格的挖空（標註「（問 B）」與「（問 A）」）完全互補，共 4 列資料、4 個欄位。`;

      const payload = {
        contents: [{ parts: [{ text: userPrompt }] }],
        generationConfig: {
          responseMimeType: "application/json",
          responseSchema: {
            type: "OBJECT",
            properties: {
              taskTitle: { type: "STRING" },
              instructionA: { type: "STRING" },
              instructionB: { type: "STRING" },
              headers: { type: "ARRAY", items: { type: "STRING" } },
              rowsA: { type: "ARRAY", items: { type: "ARRAY", items: { type: "STRING" } } },
              rowsB: { type: "ARRAY", items: { type: "ARRAY", items: { type: "STRING" } } }
            },
            required: ["taskTitle", "instructionA", "instructionB", "headers", "rowsA", "rowsB"]
          }
        }
      };

      try {
        const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
        const result = await fetchWithBackoff(url, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(payload)
        });

        const generatedData = JSON.parse(result?.candidates?.[0]?.content?.parts?.[0]?.text);
        renderWorksheetCards(generatedData);
        showToast("已透過 AI 重新生成專屬 A/B 雙人資訊差工作單！");
      } catch (err) {
        showToast("AI 生成工作單暫時異常，請稍後再試", "error");
      } finally {
        btn.disabled = false;
        btn.innerHTML = `<i class="fa-solid fa-wand-magic-sparkles"></i> AI 客製化重新生成工作單`;
      }
    }

    // -----------------------------------------------------------------------
    // 7. 頁面初始化
    // -----------------------------------------------------------------------
    // 7. 模組六：課室破冰與分組遊戲控制台邏輯
    // -----------------------------------------------------------------------
    let gameTimerSeconds = 60;
    let gameTimerDefault = 60;
    let gameTimerInterval = null;
    let teamScores = { a: 0, b: 0 };

    const builtInDecks = {
      charades: [
        { main: "排隊買珍珠奶茶", sub: "【比手畫腳】不可發出聲音，只能用動作演出！" },
        { main: "吃牛肉麵太辣了", sub: "【比手畫腳】表演出「吃麵」與「很辣」的表情" },
        { main: "在夜市討價還價", sub: "【比手畫腳】兩人一組或單人演出殺價的樣子" },
        { main: "趕捷運快遲到了", sub: "【比手畫腳】看手錶、跑步、刷悠遊卡進站" },
        { main: "去看醫生量體溫", sub: "【比手畫腳】演出生病不舒服與看診動作" },
        { main: "過敏一直打噴嚏", sub: "【比手畫腳】表演出過敏與揉眼睛、打噴嚏" },
        { main: "逛街試穿打折衣服", sub: "【比手畫腳】照鏡子、看價格標籤、很開心" },
        { main: "迷路看手機地圖", sub: "【比手畫腳】東張西望、轉動手機找方向" }
      ],
      taboo: [
        { main: "目標詞：捷運 (MRT)", sub: "🚫 禁忌詞（不可說）：火車、台北、站、交通工具" },
        { main: "目標詞：夜市 (Night Market)", sub: "🚫 禁忌詞（不可說）：晚上、吃飯、小吃、逛街" },
        { main: "目標詞：掛號 (Register at clinic)", sub: "🚫 禁忌詞（不可說）：醫院、醫生、生病、看病" },
        { main: "目標詞：週末 (Weekend)", sub: "🚫 禁忌詞（不可說）：星期六、星期日、放假、休息" },
        { main: "目標詞：過敏 (Allergy)", sub: "🚫 禁忌詞（不可說）：生病、吃藥、皮膚、不舒服" },
        { main: "目標詞：打折 (Discount)", sub: "🚫 禁忌詞（不可說）：便宜、錢、買東西、特價" }
      ],
      icebreaker: [
        { main: "你來台灣以後，最喜歡的一道台灣小吃是什麼？為什麼？", sub: "【破冰快問快答】請用「因為……，所以……」回答！" },
        { main: "如果週末有兩天假期，你最想去台灣哪裡旅行？", sub: "【破冰快問快答】請說出地點與想做的兩件事" },
        { main: "在你的國家，大家見面打招呼時通常會說什麼或做什麼？", sub: "【跨文化分享】歡迎示範動作！" },
        { main: "學華語到現在，你覺得最難或最有趣的一個漢字是什麼？", sub: "【學習經驗交流】請在白板上寫出來給大家看" },
        { main: "你喝珍珠奶茶時，通常點「全糖、半糖、微糖」還是「無糖」？", sub: "【台灣生活調查】順便問問旁邊同學的習慣！" },
        { main: "請用三個形容詞形容你今天的狀態或心情！", sub: "【暖身破冰】例如：有點累、非常興奮、很餓" }
      ],
      custom: [
        { main: "尚未匯入自訂生詞", sub: "請點擊右上角「從模組1生詞生成器匯入題庫」按鈕！" }
      ]
    };

    let activeDeckList = [...builtInDecks.charades];

    function formatTime(sec) {
      const m = String(Math.floor(sec / 60)).padStart(2, "0");
      const s = String(sec % 60).padStart(2, "0");
      return `${m}:${s}`;
    }

    function setGameTimer(sec) {
      clearInterval(gameTimerInterval);
      gameTimerInterval = null;
      gameTimerDefault = sec;
      gameTimerSeconds = sec;
      const display = document.getElementById("game-timer-display");
      display.textContent = formatTime(sec);
      display.classList.remove("text-rose-600", "animate-pulse");
      display.classList.add("text-brand-ink");
      document.getElementById("btn-timer-toggle").innerHTML = `<i class="fa-solid fa-play"></i> 開始計時`;
      document.getElementById("game-timer-hint").textContent = `已設定為 ${sec} 秒倒數`;
    }

    function toggleGameTimer() {
      const btn = document.getElementById("btn-timer-toggle");
      const display = document.getElementById("game-timer-display");
      if (gameTimerInterval) {
        clearInterval(gameTimerInterval);
        gameTimerInterval = null;
        btn.innerHTML = `<i class="fa-solid fa-play"></i> 繼續計時`;
        document.getElementById("game-timer-hint").textContent = "計時已暫停";
      } else {
        if (gameTimerSeconds <= 0) gameTimerSeconds = gameTimerDefault;
        btn.innerHTML = `<i class="fa-solid fa-pause"></i> 暫停計時`;
        document.getElementById("game-timer-hint").textContent = "倒數計時進行中！";
        gameTimerInterval = setInterval(() => {
          gameTimerSeconds--;
          display.textContent = formatTime(Math.max(0, gameTimerSeconds));
          if (gameTimerSeconds <= 10 && gameTimerSeconds > 0) {
            display.classList.remove("text-brand-ink");
            display.classList.add("text-rose-600");
          }
          if (gameTimerSeconds <= 0) {
            clearInterval(gameTimerInterval);
            gameTimerInterval = null;
            display.classList.add("animate-pulse");
            btn.innerHTML = `<i class="fa-solid fa-play"></i> 重新開始`;
            document.getElementById("game-timer-hint").textContent = "時間到！Time's up!";
            showToast("⏰ 課堂計時時間到！", "info");
          }
        }, 1000);
      }
    }

    function resetGameTimer() {
      setGameTimer(gameTimerDefault);
    }

    function updateTeamScore(team, delta) {
      teamScores[team] = Math.max(0, teamScores[team] + delta);
      document.getElementById(`team-${team}-score`).textContent = teamScores[team];
    }

    function resetTeamScores() {
      teamScores = { a: 0, b: 0 };
      document.getElementById("team-a-score").textContent = "0";
      document.getElementById("team-b-score").textContent = "0";
      showToast("兩隊分數已歸零重設", "info");
    }

    function switchGameDeck() {
      const mode = document.getElementById("game-deck-mode").value;
      activeDeckList = [...(builtInDecks[mode] || [])];
      const tagMap = {
        charades: "比手畫腳猜生詞",
        taboo: "華語禁忌詞 (Taboo)",
        icebreaker: "新生破冰快問快答",
        custom: "自訂生詞挑戰卡"
      };
      document.getElementById("game-card-tag").textContent = tagMap[mode] || "互動題卡";
      document.getElementById("game-card-main").textContent = "已切換題庫，請點擊「抽下一張題卡」";
      document.getElementById("game-card-sub").textContent = `目前題庫共有 ${activeDeckList.length} 張卡片`;
      document.getElementById("game-deck-counter").textContent = `題庫剩餘：${activeDeckList.length} 張`;
    }

    function drawNextGameCard() {
      if (activeDeckList.length === 0) {
        document.getElementById("game-card-main").textContent = "🎉 本輪題庫已全數抽完！";
        document.getElementById("game-card-sub").textContent = "點擊「重新洗牌」可再玩一輪";
        showToast("題庫已抽完，點擊重新洗牌即可繼續！", "info");
        return;
      }
      const randIdx = Math.floor(Math.random() * activeDeckList.length);
      const card = activeDeckList.splice(randIdx, 1)[0];
      document.getElementById("game-card-main").textContent = card.main;
      document.getElementById("game-card-sub").textContent = card.sub;
      document.getElementById("game-deck-counter").textContent = `題庫剩餘：${activeDeckList.length} 張`;
    }

    function resetGameDeck() {
      switchGameDeck();
      showToast("題庫已重新洗牌！", "info");
    }

    function importVocabToGame() {
      const raw = document.getElementById("vocab-words").value.trim();
      if (!raw) {
        showToast("模組 1 目前沒有生詞，請先輸入生詞！", "error");
        return;
      }
      const words = raw.split(/[、,，\n\s]+/).map(w => w.trim()).filter(Boolean);
      builtInDecks.custom = words.map(w => ({
        main: w,
        sub: "【自訂生詞挑戰】請用動作演出詞義，或用華語解釋讓隊友猜出來！"
      }));
      document.getElementById("game-deck-mode").value = "custom";
      switchGameDeck();
      showToast(`已成功從生詞生成器匯入 ${words.length} 個生詞至題卡機！`);
    }

    function updateGamePrompt() {
      const gameType = document.getElementById("game-ai-type").value;
      const env = document.getElementById("game-ai-env").value;
      const topic = document.getElementById("game-ai-topic").value.trim() || "日常會話";
      const phonetic = document.getElementById("global-phonetic-pref").value;

      const prompt = `你是一位擅長「遊戲化華語教學（Gamified TCFL）」的創意教師。請為我設計一套可直接帶進課堂操作的互動遊戲教案與題卡內容。

【遊戲設計參數】
1. 遊戲玩法類型：${gameType}
2. 課堂環境與人數：${env}
3. 融入目標生詞/語法主題：${topic}
4. 文字標音規範：${phonetic}

【請輸出以下完整內容】
1. 遊戲名稱與暖身規則說明（用簡單易懂的課堂指令語言，方便老師直接投影向學生解釋規則）。
2. 計分與勝負機制（包含加分獎勵與趣味小懲罰/任務）。
3. 10 張可直接剪下或投影使用的遊戲題卡（若為禁忌詞 Taboo，請列出目標詞與 3 個不可說的禁忌詞；若為臥底遊戲，請列出 5 組平民詞 vs 臥底詞）。
4. 教師控場與差異化引導提示（如何幫助害羞或程度較弱的學生順利開口）。`;

      document.getElementById("game-prompt-output").value = prompt;
    }

    // -----------------------------------------------------------------------
    // 8. 頁面初始化
    // -----------------------------------------------------------------------
    window.addEventListener("DOMContentLoaded", () => {
      updateVocabPrompt();
      updateGrammarPrompt();
      updateVisualPrompt();
      filterDatabase();
      onInfoGapConfigChange();
      updateGamePrompt();
    });
  </script>
</body>
</html>
