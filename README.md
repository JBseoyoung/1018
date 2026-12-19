# <!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>선택의 순간</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans KR", sans-serif; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen">
  <header class="bg-white border-b border-slate-200 sticky top-0 z-10">
    <div class="max-w-4xl mx-auto px-4 py-4 flex items-center justify-between gap-4">
      <div>
        <h1 class="text-xl font-bold text-indigo-600">선택의 순간</h1>
        <p class="text-xs text-slate-500">AI가 선택지를 분석하고, 최종 결정은 내가 내리는 의사결정 도우미</p>
      </div>
      <button type="button" id="fillExampleBtn" class="px-3 py-2 text-xs font-medium bg-indigo-50 text-indigo-700 rounded-lg hover:bg-indigo-100 transition">
        예시 데이터 채우기
      </button>
    </div>
  </header>

  <main class="max-w-4xl mx-auto px-4 py-6 space-y-6">
    <!-- 입력 섹션 -->
    <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 space-y-6">
      <div>
        <label for="dilemmaInput" class="block text-sm font-semibold text-slate-700 mb-2">1. 어떤 고민을 하고 있나요?</label>
        <textarea id="dilemmaInput" rows="3" placeholder="예: 방학 동안 자격증 공부에 집중할지, 관심 있는 대외활동에 참여할지 고민입니다."
          class="w-full rounded-xl border border-slate-300 px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
      </div>

      <!-- 선택지 입력 -->
      <div>
        <div class="flex items-center justify-between mb-2">
          <label class="text-sm font-semibold text-slate-700">2. 고려 중인 선택지 (최대 5개)</label>
          <button type="button" id="addOptionBtn" class="text-xs font-medium text-indigo-600 hover:text-indigo-800">+ 선택지 추가</button>
        </div>
        <div id="optionsList" class="space-y-2"></div>
      </div>

      <!-- 우선순위 가중치 설정 -->
      <div>
        <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
          <label class="text-sm font-semibold text-slate-700">3. 중요 가치 및 우선순위 (가중치, 최대 6개)</label>
          <div class="flex items-center gap-2">
            <span id="totalWeightBadge" class="text-xs font-semibold px-2 py-1 rounded-full bg-emerald-50 text-emerald-700">합계: 100%</span>
            <button type="button" id="normalizeBtn" class="text-xs px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 transition">100% 자동 맞춤</button>
            <button type="button" id="addCriteriaBtn" class="text-xs font-medium text-indigo-600 hover:text-indigo-800">+ 기준 추가</button>
          </div>
        </div>
