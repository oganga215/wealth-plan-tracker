```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kenya 5–10 Year Wealth Plan Tracker</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/inter@5.0.16/index.css" />
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <style>
    body {
      font-family: 'Inter', ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
    }
    .tab-btn[aria-selected="true"] {
      background-color: #0f766e;
      color: #ffffff;
    }
    .tab-btn[aria-selected="false"] {
      color: #334155;
    }
    .tab-btn[aria-selected="false"]:hover {
      background-color: #f1f5f9;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen antialiased">
  <!-- Header -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-3.5 flex flex-col gap-3 md:flex-row md:items-center md:justify-between">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-teal-700 text-white flex items-center justify-center shrink-0">
          <i data-lucide="trending-up" class="w-5 h-5"></i>
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-bold text-slate-900 leading-tight">5–10 Year Wealth Plan Tracker</h1>
          <p class="text-xs text-slate-500">General Wealth Building • Nairobi / Kenya Context • Educational Tool</p>
        </div>
      </div>

      <div class="flex items-center gap-2 flex-wrap">
        <button id="btnQuickLog" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-teal-700 hover:bg-teal-800 text-white text-xs sm:text-sm font-semibold transition">
          <i data-lucide="plus-circle" class="w-4 h-4"></i>
          <span>Log Monthly Deposit</span>
        </button>
        <button id="btnOpenReset" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg border border-slate-300 bg-white hover:bg-slate-100 text-slate-700 text-xs sm:text-sm font-medium transition">
          <i data-lucide="rotate-ccw" class="w-4 h-4"></i>
          <span>Reset</span>
        </button>
      </div>
    </div>

    <!-- Navigation Tabs -->
    <div class="max-w-6xl mx-auto px-4 sm:px-6 pb-3">
      <nav class="flex gap-1.5 overflow-x-auto no-scrollbar" role="tablist" aria-label="Tracker sections">
        <button type="button" role="tab" aria-selected="true" data-tab="dashboard" class="tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium whitespace-nowrap transition">
          Overview &amp; Projections
        </button>
        <button type="button" role="tab" aria-selected="false" data-tab="log" class="tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium whitespace-nowrap transition">
          Log &amp; Balances
        </button>
        <button type="button" role="tab" aria-selected="false" data-tab="checklist" class="tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium whitespace-nowrap transition">
          Checklist &amp; Rebalance
        </button>
        <button type="button" role="tab" aria-selected="false" data-tab="guide" class="tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium whitespace-nowrap transition">
          Kenya Guide &amp; Terms
        </button>
      </nav>
    </div>
  </header>

  <main class="max-w-6xl mx-auto px-4 sm:px-6 py-6 space-y-6">
    <!-- Persistent Plan Parameters Bar -->
    <section class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 items-end">
        <div>
          <label for="inputNetSalary" class="block text-xs font-semibold text-slate-600 uppercase tracking-wide mb-1.5">
            Net Monthly Salary (KES)
          </label>
          <input id="inputNetSalary" type="number" min="1000" step="500" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm font-semibold text-slate-900 focus:outline-none focus:ring-2 focus:ring-teal-600" />
        </div>

        <div>
          <div class="flex items-center justify-between mb-1.5">
            <label for="inputSavingsRate" class="text-xs font-semibold text-slate-600 uppercase tracking-wide">
              Investing Rate (%)
            </label>
            <span id="labelMonthlyTargetInline" class="text-xs font-bold text-teal-700">KES 5,000/mo</span>
          </div>
          <input id="inputSavingsRate" type="number" min="1" max="80" step="0.5" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm font-semibold text-slate-900 focus:outline-none focus:ring-2 focus:ring-teal-600" />
        </div>

        <div>
          <span class="block text-xs font-semibold text-slate-600 uppercase tracking-wide mb-1.5">Quick Rate Presets</span>
          <div class="grid grid-cols-4 gap-1.5">
            <button type="button" data-rate="10" class="rate-preset px-2 py-2 rounded-lg border border-slate-300 text-xs font-semibold hover:bg-slate-100 transition">10%</button>
            <button type="button" data-rate="12.5" class="rate-preset px-2 py-2 rounded-lg border border-slate-300 text-xs font-semibold hover:bg-slate-100 transition">12.5%</button>
            <button type="button" data-rate="15" class="rate-preset px-2 py-2 rounded-lg border border-slate-300 text-xs font-semibold hover:bg-slate-100 transition">15%</button>
            <button type="button" data-rate="20" class="rate-preset px-2 py-2 rounded-lg border border-slate-300 text-xs font-semibold hover:bg-slate-100 transition">20%</button>
          </div>
        </div>

        <div>
          <div class="flex items-center justify-between mb-1.5">
            <label for="inputHorizon" class="text-xs font-semibold text-slate-600 uppercase tracking-wide">
              Time Horizon
            </label>
            <span id="labelHorizonYears" class="text-xs font-bold text-slate-800">7 Years</span>
          </div>
          <input id="inputHorizon" type="range" min="5" max="10" step="1" class="w-full accent-teal-700 cursor-pointer" />
          <div class="flex justify-between text-[11px] text-slate-400 mt-0.5">
            <span>5 yrs</span>
            <span>7 yrs</span>
            <span>10 yrs</span>
          </div>
        </div>
      </div>
    </section>

    <!-- TAB 1: DASHBOARD -->
    <section id="tab-dashboard" class="tab-panel space-y-6">
      <!-- KPI Cards -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
          <div class="flex items-center justify-between text-slate-500 text-xs font-medium mb-1">
            <span>Monthly Target</span>
            <i data-lucide="calendar-check" class="w-4 h-4 text-teal-600"></i>
          </div>
          <div id="kpiMonthlyTarget" class="text-2xl font-bold text-slate-900">KES 5,000</div>
          <p id="kpiMonthlySub" class="text-xs text-slate-500 mt-1">12.5% of KES 40,000 net</p>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
          <div class="flex items-center justify-between text-slate-500 text-xs font-medium mb-1">
            <span>Total Portfolio Value</span>
            <i data-lucide="wallet" class="w-4 h-4 text-teal-600"></i>
          </div>
          <div id="kpiTotalPortfolio" class="text-2xl font-bold text-slate-900">KES 0</div>
          <p id="kpiContributionCount" class="text-xs text-slate-500 mt-1">0 deposits logged yet</p>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
          <div class="flex items-center justify-between text-slate-500 text-xs font-medium mb-1">
            <span>3-Month Emergency Buffer</span>
            <i data-lucide="shield-check" class="w-4 h-4 text-amber-600"></i>
          </div>
          <div id="kpiEmergencyPct" class="text-2xl font-bold text-slate-900">0%</div>
          <div class="w-full bg-slate-100 h-2 rounded-full mt-2 overflow-hidden">
            <div id="kpiEmergencyBar" class="bg-amber-500 h-2 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>
          <p id="kpiEmergencySub" class="text-xs text-slate-500 mt-1">Liquid Reserves vs. 3-mo expenses</p>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
          <div class="flex items-center justify-between text-slate-500 text-xs font-medium mb-1">
            <span>Rebalance Status</span>
            <i data-lucide="scale" class="w-4 h-4 text-indigo-600"></i>
          </div>
          <div id="kpiRebalanceStatus" class="text-lg font-bold text-slate-900">Ready to Start</div>
          <p id="kpiRebalanceSub" class="text-xs text-slate-500 mt-1">5% drift rule active</p>
        </div>
      </div>

      <!-- This Month's Actionable Split -->
      <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 mb-4">
          <div>
            <h2 class="text-base font-bold text-slate-900">Recommended Monthly Split</h2>
            <p class="text-xs text-slate-500">Based on your target 5–10 year allocation (55% Equities / 35% Fixed Income / 10% Liquid Reserves).</p>
          </div>
          <label class="inline-flex items-center gap-2 text-xs font-medium text-slate-700 cursor-pointer select-none">
            <input id="toggleSmartRebalance" type="checkbox" class="rounded border-slate-300 text-teal-700 focus:ring-teal-600" />
            <span>Cash-flow rebalance (prioritize underweight)</span>
          </label>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div class="rounded-xl bg-teal-50/70 border border-teal-200 p-4">
            <div class="flex items-center justify-between mb-1">
              <span class="text-xs font-semibold text-teal-800 uppercase">Equities (Growth)</span>
              <span id="splitEqPct" class="text-xs font-bold text-teal-700">55%</span>
            </div>
            <div id="splitEqAmt" class="text-xl font-bold text-slate-900">KES 2,750 / mo</div>
            <p id="splitEqQuarterly" class="text-xs text-slate-600 mt-1">Batch quarterly: KES 8,250 to reduce ETF/FX fees</p>
          </div>

          <div class="rounded-xl bg-indigo-50/70 border border-indigo-200 p-4">
            <div class="flex items-center justify-between mb-1">
              <span class="text-xs font-semibold text-indigo-800 uppercase">Fixed Income (Stability)</span>
              <span id="splitFiPct" class="text-xs font-bold text-indigo-700">35%</span>
            </div>
            <div id="splitFiAmt" class="text-xl font-bold text-slate-900">KES 1,750 / mo</div>
            <p id="splitFiBondEta" class="text-xs text-slate-600 mt-1">Reaches KES 50,000 T-Bond minimum in ~29 mos</p>
          </div>

          <div class="rounded-xl bg-amber-50/70 border border-amber-200 p-4">
            <div class="flex items-center justify-between mb-1">
              <span class="text-xs font-semibold text-amber-800 uppercase">Liquid Reserves (Buffer)</span>
              <span id="splitLiqPct" class="text-xs font-bold text-amber-700">10%</span>
            </div>
            <div id="splitLiqAmt" class="text-xl font-bold text-slate-900">KES 500 / mo</div>
            <p class="text-xs text-slate-600 mt-1">Top up CMA-licensed Money Market Fund (T+1 access)</p>
          </div>
        </div>
      </div>

      <!-- Charts Row -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <div>
              <h2 class="text-base font-bold text-slate-900">Target vs. Actual Allocation</h2>
              <p id="allocChartSubtitle" class="text-xs text-slate-500">Comparing your target weights with current portfolio balances</p>
            </div>
          </div>
          <div class="relative h-72">
            <canvas id="allocationChart"></canvas>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <div>
              <h2 class="text-base font-bold text-slate-900">Illustrative Compounding Projection</h2>
              <p id="projChartSubtitle" class="text-xs text-slate-500">Educational scenarios (8%, 10%, 12% p.a.) — returns are not guaranteed</p>
            </div>
          </div>
          <div class="relative h-72">
            <canvas id="projectionChart"></canvas>
          </div>
        </div>
      </div>
    </section>

    <!-- TAB 2: LOG & BALANCES -->
    <section id="tab-log" class="tab-panel hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <!-- Log New Monthly Contribution -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between mb-4">
            <div>
              <h2 class="text-base font-bold text-slate-900">Log a Contribution</h2>
              <p class="text-xs text-slate-500">Record your monthly deposit across the three sleeves.</p>
            </div>
            <button id="btnFillRecommended" type="button" class="text-xs font-semibold text-teal-700 hover:text-teal-800 underline">
              Auto-fill recommended split
            </button>
          </div>

          <form id="contributionForm" class="space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label for="contribDate" class="block text-xs font-semibold text-slate-600 mb-1">Date</label>
                <input id="contribDate" type="date" required class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-teal-600" />
              </div>
              <div>
                <label for="contribNote" class="block text-xs font-semibold text-slate-600 mb-1">Note (optional)</label>
                <input id="contribNote" type="text" placeholder="e.g. December payday" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-teal-600" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label for="contribEq" class="block text-xs font-semibold text-teal-800 mb-1">Equities (KES)</label>
                <input id="contribEq" type="number" min="0" step="50" value="0" required class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-600" />
              </div>
              <div>
                <label for="contribFi" class="block text-xs font-semibold text-indigo-800 mb-1">Fixed Income (KES)</label>
                <input id="contribFi" type="number" min="0" step="50" value="0" required class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-600" />
              </div>
              <div>
                <label for="contribLiq" class="block text-xs font-semibold text-amber-800 mb-1">Liquid Reserves (KES)</label>
                <input id="contribLiq" type="number" min="0" step="50" value="0" required class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-600" />
              </div>
            </div>

            <div class="flex items-center justify-between pt-2 border-t border-slate-100">
              <span class="text-xs text-slate-600">Total Deposit: <strong id="formContribTotal" class="text-slate-900">KES 0</strong></span>
              <button type="submit" class="px-4 py-2 rounded-lg bg-teal-700 hover:bg-teal-800 text-white text-sm font-semibold transition">
                Save Contribution
              </button>
            </div>
          </form>
        </div>

        <!-- Direct Balance Editor -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <h2 class="text-base font-bold text-slate-900 mb-1">Update Current Portfolio Balances</h2>
          <p class="text-xs text-slate-500 mb-4">Already have savings or earned interest? Update your current market values directly.</p>

          <form id="balanceForm" class="space-y-4">
            <div class="space-y-3">
              <div class="flex items-center justify-between gap-3">
                <label for="balEq" class="text-sm font-medium text-slate-700">Equities Balance (KES)</label>
                <input id="balEq" type="number" min="0" step="100" class="w-44 px-3 py-2 rounded-lg border border-slate-300 text-sm font-semibold text-right focus:outline-none focus:ring-2 focus:ring-teal-600" />
              </div>
              <div class="flex items-center justify-between gap-3">
                <label for="balFi" class="text-sm font-medium text-slate-700">Fixed Income Balance (KES)</label>
                <input id="balFi" type="number" min="0" step="100" class="w-44 px-3 py-2 rounded-lg border border-slate-300 text-sm font-semibold text-right focus:outline-none focus:ring-2 focus:ring-teal-600" />
              </div>
              <div class="flex items-center justify-between gap-3">
                <label for="balLiq" class="text-sm font-medium text-slate-700">Liquid Reserves / MMF (KES)</label>
                <input id="balLiq" type="number" min="0" step="100" class="w-44 px-3 py-2 rounded-lg border border-slate-300 text-sm font-semibold text-right focus:outline-none focus:ring-2 focus:ring-teal-600" />
              </div>
            </div>
            <div class="flex justify-end pt-2 border-t border-slate-100">
              <button type="submit" class="px-4 py-2 rounded-lg border border-teal-700 text-teal-700 hover:bg-teal-50 text-sm font-semibold transition">
                Update Balances
              </button>
            </div>
          </form>
        </div>
      </div>

      <!-- Contribution History Table -->
      <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
        <div class="flex items-center justify-between mb-4">
          <div>
            <h2 class="text-base font-bold text-slate-900">Contribution History</h2>
            <p class="text-xs text-slate-500">Every deposit updates your portfolio totals and rebalancing drift.</p>
          </div>
          <span id="historyTotalBadge" class="text-xs font-semibold px-2.5 py-1 rounded-full bg-slate-100 text-slate-700">0 entries</span>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-sm">
            <thead>
              <tr class="border-b border-slate-200 text-xs text-slate-500 uppercase">
                <th class="py-2.5 pr-4">Date</th>
                <th class="py-2.5 pr-4">Note</th>
                <th class="py-2.5 pr-4 text-right">Equities</th>
                <th class="py-2.5 pr-4 text-right">Fixed Income</th>
                <th class="py-2.5 pr-4 text-right">Liquid</th>
                <th class="py-2.5 pr-4 text-right">Total</th>
                <th class="py-2.5 text-right">Action</th>
              </tr>
            </thead>
            <tbody id="historyTableBody" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- TAB 3: CHECKLIST & REBALANCE -->
    <section id="tab-checklist" class="tab-panel hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <!-- Monthly Checklist -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <div>
              <h2 class="text-base font-bold text-slate-900">Monthly Contribution Checklist</h2>
              <p class="text-xs text-slate-500">Track your monthly investing routine.</p>
            </div>
            <button id="btnResetChecklist" type="button" class="text-xs font-semibold text-slate-600 hover:text-slate-900 px-2.5 py-1.5 rounded-lg border border-slate-200 hover:bg-slate-50 transition">
              Reset Month
            </button>
          </div>

          <div class="w-full bg-slate-100 h-2 rounded-full mb-4 overflow-hidden">
            <div id="checklistProgressBar" class="bg-teal-600 h-2 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>

          <div id="checklistContainer" class="space-y-2.5"></div>
        </div>

        <!-- Target Allocation Customizer & Rebalance Calculator -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-5">
          <div>
            <h2 class="text-base font-bold text-slate-900">Target Mix &amp; 5% Drift Monitor</h2>
            <p class="text-xs text-slate-500">Adjust your target range within the 5–10 year guidelines (must total 100%).</p>
          </div>

          <div class="grid grid-cols-3 gap-3">
            <div>
              <label for="targetEq" class="block text-xs font-semibold text-teal-800 mb-1">Equities (%)</label>
              <input id="targetEq" type="number" min="0" max="100" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-600" />
            </div>
            <div>
              <label for="targetFi" class="block text-xs font-semibold text-indigo-800 mb-1">Fixed Inc. (%)</label>
              <input id="targetFi" type="number" min="0" max="100" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-600" />
            </div>
            <div>
              <label for="targetLiq" class="block text-xs font-semibold text-amber-800 mb-1">Liquid (%)</label>
              <input id="targetLiq" type="number" min="0" max="100" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-teal-600" />
            </div>
          </div>

          <div class="flex items-center justify-between">
            <span id="targetSumLabel" class="text-xs font-semibold text-teal-700">Total: 100%</span>
            <button id="btnApplyTargets" type="button" class="px-3.5 py-1.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold transition">
              Apply Targets
            </button>
          </div>

          <div class="border-t border-slate-100 pt-4">
            <h3 class="text-sm font-bold text-slate-900 mb-2">Current Portfolio Drift</h3>
            <div id="rebalanceTableContainer" class="space-y-2.5 text-sm"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- TAB 4: KENYA GUIDE & TERMS -->
    <section id="tab-guide" class="tab-panel hidden space-y-6">
      <!-- Kenya Tax-Advantaged Vehicles -->
      <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
        <h2 class="text-base font-bold text-slate-900 mb-1">Tax-Advantaged &amp; Local Vehicles in Kenya</h2>
        <p class="text-xs text-slate-500 mb-4">Key regulatory rules to keep in mind as you build wealth over 5–10 years.</p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-sm">
          <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/70">
            <h3 class="font-bold text-slate-900 mb-1">CBK Infrastructure Bonds (IFBs)</h3>
            <p class="text-slate-600 text-xs leading-relaxed">
              Issued periodically via CBK DhowCSD. Interest earned on IFBs is <strong>exempt from the 15% withholding tax</strong> that applies to ordinary Treasury bonds and Money Market Funds, making them highly tax-efficient for 5–10+ year fixed income.
            </p>
          </div>

          <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/70">
            <h3 class="font-bold text-slate-900 mb-1">CMA-Licensed Money Market Funds (MMFs)</h3>
            <p class="text-slate-600 text-xs leading-relaxed">
              Accessible from KES 100–1,000 with T+1 or 48-hour liquidity. Unit trusts are tax-exempt at the fund level, while individual interest payouts are subject to 15% withholding tax. Ideal for your 10%–15% emergency buffer and batching bond/ETF purchases.
            </p>
          </div>

          <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/70">
            <h3 class="font-bold text-slate-900 mb-1">RBA Individual Pension Plans (IPPs)</h3>
            <p class="text-slate-600 text-xs leading-relaxed">
              Contributions to RBA-registered schemes are tax-deductible up to <strong>KES 30,000/month (KES 360,000/year)</strong>. Under the Finance Act 2025, withdrawals are tax-exempt at retirement age, due to ill health, or after 20 years of membership—best reserved for retirement rather than 5–10 year cash needs.
            </p>
          </div>

          <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/70">
            <h3 class="font-bold text-slate-900 mb-1">NSSF Tier I &amp; II (2026 Rates)</h3>
            <p class="text-slate-600 text-xs leading-relaxed">
              On formal payroll, you contribute 6% (matched 6% by your employer) up to the KES 108,000 ceiling (max KES 6,480 each). Deductions are pre-tax, lowering PAYE while building a baseline retirement pillar alongside your personal 5–10 year plan.
            </p>
          </div>
        </div>
      </div>

      <!-- Searchable Terms to Know -->
      <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 mb-4">
          <div>
            <h2 class="text-base font-bold text-slate-900">Terms to Know</h2>
            <p class="text-xs text-slate-500">Essential investing vocabulary for your plan.</p>
          </div>
          <input id="glossarySearch" type="search" placeholder="Search terms..." class="w-full sm:w-64 px-3 py-2 rounded-lg border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-teal-600" />
        </div>
        <div id="glossaryGrid" class="grid grid-cols-1 md:grid-cols-2 gap-3"></div>
      </div>
    </section>

    <!-- Educational Disclaimer Footer -->
    <footer class="bg-slate-100 border border-slate-200 rounded-2xl p-4 text-xs text-slate-600 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
      <p>
        <strong>Educational Use Only:</strong> Illustrative projections and sample allocations are not personalized financial, tax, or legal advice. Review your plan with a <strong>licensed financial advisor</strong> (e.g., CMA- or RBA-regulated in Kenya) before investing.
      </p>
    </footer>
  </main>

  <!-- In-page Toast -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-xl shadow-lg"></div>

  <!-- In-page Reset Modal -->
  <div id="resetModal" class="fixed inset-0 z-50 hidden bg-slate-900/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-5 shadow-xl space-y-4">
      <h3 class="text-base font-bold text-slate-900">Reset Tracker Data?</h3>
      <p class="text-sm text-slate-600">This will clear your logged contributions, balances, and checklist back to the KES 40,000 net salary defaults.</p>
      <div class="flex justify-end gap-2">
        <button id="btnCancelReset" type="button" class="px-3.5 py-2 rounded-lg border border-slate-300 text-sm font-medium text-slate-700 hover:bg-slate-50">Cancel</button>
        <button id="btnConfirmReset" type="button" class="px-3.5 py-2 rounded-lg bg-rose-600 hover:bg-rose-700 text-sm font-semibold text-white">Reset Everything</button>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = 'ke_wealth_plan_v1';

    const DEFAULT_CHECKLIST = [
      { id: 'c1', title: 'Verify emergency buffer', desc: 'Confirm 3–6 months of core expenses in your liquid MMF before investing surplus cash.', done: false },
      { id: 'c2', title: 'Automate payday transfer', desc: 'Move your monthly investing target on payday before discretionary spending.', done: false },
      { id: 'c3', title: 'Allocate across 3 buckets', desc: 'Split funds into Equities (55%), Fixed Income (35%), and Liquid Reserves (10%).', done: false },
      { id: 'c4', title: 'Review fees & CBK auctions', desc: 'Check fund expense ratios, FX fees, and upcoming CBK Infrastructure Bond (IFB) notices.', done: false },
      { id: 'c5', title: 'Check 5% portfolio drift', desc: 'Verify whether any asset class has drifted 5+ percentage points from target.', done: false }
    ];

    const GLOSSARY_TERMS = [
      { term: 'Asset Allocation', def: 'How your portfolio is divided among equities, fixed income, and cash based on your time horizon and risk tolerance.' },
      { term: 'Diversification', def: 'Spreading investments across asset classes, industries, and regions so a single downturn does not derail your goal.' },
      { term: 'Expense Ratio', def: 'The annual percentage fee charged by a fund or ETF for management and operating costs, deducted from returns.' },
      { term: 'Index Fund / ETF', def: 'A pooled fund that tracks a broad market index (such as global stocks) at low cost rather than active stock picking.' },
      { term: 'Rebalancing', def: 'Periodically adjusting holdings or directing new cash flow so your portfolio returns to its target percentages.' },
      { term: 'Infrastructure Bond (IFB)', def: 'A Government of Kenya bond funding infrastructure projects whose interest is exempt from the 15% withholding tax.' },
      { term: 'Money Market Fund (MMF)', def: 'A low-risk, liquid unit trust investing in short-term debt (T-bills, fixed deposits), typically offering T+1 access.' },
      { term: 'Withholding Tax (WHT)', def: 'Tax deducted at source on interest or dividends (commonly 15% on ordinary Kenyan Treasury bonds and MMFs).' },
      { term: 'Compounding', def: 'Earning returns on both your original contributions and the accumulated returns from prior periods.' },
      { term: 'Time Horizon', def: 'The expected number of years you plan to hold an investment before needing the funds.' }
    ];

    function getDefaultState() {
      return {
        netSalary: 40000,
        savingsRate: 12.5,
        horizonYears: 7,
        targets: { equities: 55, fixedIncome: 35, liquid: 10 },
        balances: { equities: 0, fixedIncome: 0, liquid: 0 },
        contributions: [],
        checklist: DEFAULT_CHECKLIST.map(item => ({ ...item }))
      };
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return getDefaultState();
        const parsed = JSON.parse(raw);
        return {
          ...getDefaultState(),
          ...parsed,
          targets: { ...getDefaultState().targets, ...(parsed.targets || {}) },
          balances: { ...getDefaultState().balances, ...(parsed.balances || {}) },
          contributions: Array.isArray(parsed.contributions) ? parsed.contributions : [],
          checklist: Array.isArray(parsed.checklist) && parsed.checklist.length ? parsed.checklist : getDefaultState().checklist
        };
      } catch (e) {
        return getDefaultState();
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        // Ignore storage errors in restricted environments
      }
    }

    let state = loadState();
    let allocChart = null;
    let projChart = null;

    function formatKES(num) {
      const val = Math.round(Number(num) || 0);
      return 'KES ' + val.toLocaleString('en-KE');
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => el.classList.add('hidden'), 2800);
    }

    function getMonthlyTarget() {
      return Math.max(0, Math.round((state.netSalary * state.savingsRate) / 100));
    }

    function getTotalBalance() {
      return (Number(state.balances.equities) || 0) + (Number(state.balances.fixedIncome) || 0) + (Number(state.balances.liquid) || 0);
    }

    function getRecommendedSplit() {
      const monthly = getMonthlyTarget();
      const smart = document.getElementById('toggleSmartRebalance').checked;
      const total = getTotalBalance();

      if (!smart || total === 0) {
        const eq = Math.round(monthly * (state.targets.equities / 100));
        const fi = Math.round(monthly * (state.targets.fixedIncome / 100));
        const liq = Math.max(0, monthly - eq - fi);
        return {
          eq, fi, liq,
          eqPct: state.targets.equities,
          fiPct: state.targets.fixedIncome,
          liqPct: state.targets.liquid
        };
      }

      // Cash-flow rebalance: compute shortfall vs target at (total + monthly)
      const futureTotal = total + monthly;
      const gaps = {
        eq: Math.max(0, futureTotal * (state.targets.equities / 100) - state.balances.equities),
        fi: Math.max(0, futureTotal * (state.targets.fixedIncome / 100) - state.balances.fixedIncome),
        liq: Math.max(0, futureTotal * (state.targets.liquid / 100) - state.balances.liquid)
      };
      const gapSum = gaps.eq + gaps.fi + gaps.liq;
      if (gapSum <= 0) {
        const eq = Math.round(monthly * (state.targets.equities / 100));
        const fi = Math.round(monthly * (state.targets.fixedIncome / 100));
        const liq = Math.max(0, monthly - eq - fi);
        return { eq, fi, liq, eqPct: state.targets.equities, fiPct: state.targets.fixedIncome, liqPct: state.targets.liquid };
      }

      const eq = Math.round(monthly * (gaps.eq / gapSum));
      const fi = Math.round(monthly * (gaps.fi / gapSum));
      const liq = Math.max(0, monthly - eq - fi);
      return {
        eq, fi, liq,
        eqPct: monthly > 0 ? Math.round((eq / monthly) * 100) : 0,
        fiPct: monthly > 0 ? Math.round((fi / monthly) * 100) : 0,
        liqPct: monthly > 0 ? Math.round((liq / monthly) * 100) : 0
      };
    }

    function computeCompoundSeries(monthlyContrib, initialBal, years, annualRate) {
      const r = annualRate / 12;
      const series = [Math.round(initialBal)];
      let bal = initialBal;
      for (let y = 1; y <= years; y++) {
        for (let m = 0; m < 12; m++) {
          bal = bal * (1 + r) + monthlyContrib;
        }
        series.push(Math.round(bal));
      }
      return series;
    }

    function renderCharts() {
      if (typeof Chart === 'undefined') {
        document.getElementById('allocChartSubtitle').textContent = 'Chart library unavailable offline; allocation calculations still update live.';
        return;
      }
      const total = getTotalBalance();
      const actualEqPct = total > 0 ? Number(((state.balances.equities / total) * 100).toFixed(1)) : 0;
      const actualFiPct = total > 0 ? Number(((state.balances.fixedIncome / total) * 100).toFixed(1)) : 0;
      const actualLiqPct = total > 0 ? Number(((state.balances.liquid / total) * 100).toFixed(1)) : 0;

      document.getElementById('allocChartSubtitle').textContent = total > 0
        ? 'Comparing your target weights with current portfolio balances'
        : 'Showing your target 55/35/10 mix (log a deposit to track actual drift)';

      const allocCtx = document.getElementById('allocationChart').getContext('2d');
      if (allocChart) allocChart.destroy();
      allocChart = new Chart(allocCtx, {
        type: 'bar',
        data: {
          labels: ['Equities', 'Fixed Income', 'Liquid Reserves'],
          datasets: [
            {
              label: 'Target (%)',
              data: [state.targets.equities, state.targets.fixedIncome, state.targets.liquid],
              backgroundColor: 'rgba(15, 118, 110, 0.85)',
              borderRadius: 6
            },
            {
              label: 'Actual (%)',
              data: [actualEqPct, actualFiPct, actualLiqPct],
              backgroundColor: 'rgba(99, 102, 241, 0.85)',
              borderRadius: 6
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          scales: {
            y: {
              beginAtZero: true,
              max: 100,
              ticks: { callback: v => v + '%' }
            }
          },
          plugins: {
            legend: { position: 'bottom' },
            tooltip: {
              callbacks: {
                label: ctx => `${ctx.dataset.label}: ${ctx.parsed.y}%`
              }
            }
          }
        }
      });

      const years = state.horizonYears;
      const monthly = getMonthlyTarget();
      const labels = Array.from({ length: years + 1 }, (_, i) => i === 0 ? 'Now' : `Yr ${i}`);
      const totalContrib = Array.from({ length: years + 1 }, (_, i) => Math.round(total + monthly * 12 * i));
      const s8 = computeCompoundSeries(monthly, total, years, 0.08);
      const s10 = computeCompoundSeries(monthly, total, years, 0.10);
      const s12 = computeCompoundSeries(monthly, total, years, 0.12);

      const projCtx = document.getElementById('projectionChart').getContext('2d');
      if (projChart) projChart.destroy();
      projChart = new Chart(projCtx, {
        type: 'line',
        data: {
          labels,
          datasets: [
            { label: '12% Growth (Illustrative)', data: s12, borderColor: '#0f766e', backgroundColor: 'rgba(15,118,110,0.08)', tension: 0.3, fill: false },
            { label: '10% Balanced (Illustrative)', data: s10, borderColor: '#4f46e5', backgroundColor: 'rgba(79,70,229,0.08)', tension: 0.3, fill: false },
            { label: '8% Conservative (Illustrative)', data: s8, borderColor: '#d97706', backgroundColor: 'rgba(217,119,6,0.08)', tension: 0.3, fill: false },
            { label: 'Total Contributed', data: totalContrib, borderColor: '#94a3b8', borderDash: [5, 5], tension: 0, fill: false }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          scales: {
            y: {
              beginAtZero: true,
              ticks: {
                callback: v => 'KES ' + (v >= 1000000 ? (v / 1000000).toFixed(1) + 'M' : (v / 1000).toFixed(0) + 'k')
              }
            }
          },
          plugins: {
            legend: { position: 'bottom' },
            tooltip: {
              callbacks: {
                label: ctx => `${ctx.dataset.label}: ${formatKES(ctx.parsed.y)}`
              }
            }
          }
        }
      });
    }

    function renderAll() {
      const monthly = getMonthlyTarget();
      const total = getTotalBalance();

      // Sync top controls
      document.getElementById('inputNetSalary').value = state.netSalary;
      document.getElementById('inputSavingsRate').value = state.savingsRate;
      document.getElementById('inputHorizon').value = state.horizonYears;
      document.getElementById('labelMonthlyTargetInline').textContent = `${formatKES(monthly)}/mo`;
      document.getElementById('labelHorizonYears').textContent = `${state.horizonYears} Years`;

      document.querySelectorAll('.rate-preset').forEach(btn => {
        const r = Number(btn.dataset.rate);
        if (Math.abs(r - state.savingsRate) < 0.01) {
          btn.classList.add('bg-teal-700', 'text-white', 'border-teal-700');
          btn.classList.remove('bg-white', 'text-slate-700');
        } else {
          btn.classList.remove('bg-teal-700', 'text-white', 'border-teal-700');
          btn.classList.add('bg-white', 'text-slate-700');
        }
      });

      // KPIs
      document.getElementById('kpiMonthlyTarget').textContent = formatKES(monthly);
      document.getElementById('kpiMonthlySub').textContent = `${state.savingsRate}% of ${formatKES(state.netSalary)} net`;
      document.getElementById('kpiTotalPortfolio').textContent = formatKES(total);
      document.getElementById('kpiContributionCount').textContent = `${state.contributions.length} deposit${state.contributions.length === 1 ? '' : 's'} logged`;

      const monthlyExpenses = Math.max(1000, state.netSalary - monthly);
      const emergencyGoal = monthlyExpenses * 3;
      const emergencyPct = Math.min(100, Math.round((state.balances.liquid / emergencyGoal) * 100));
      document.getElementById('kpiEmergencyPct').textContent = `${emergencyPct}%`;
      document.getElementById('kpiEmergencyBar').style.width = `${emergencyPct}%`;
      document.getElementById('kpiEmergencySub').textContent = `${formatKES(state.balances.liquid)} / ${formatKES(emergencyGoal)} (3-mo goal)`;

      // Rebalance status
      let maxDrift = 0;
      if (total > 0) {
        const eqDrift = Math.abs((state.balances.equities / total) * 100 - state.targets.equities);
        const fiDrift = Math.abs((state.balances.fixedIncome / total) * 100 - state.targets.fixedIncome);
        const liqDrift = Math.abs((state.balances.liquid / total) * 100 - state.targets.liquid);
        maxDrift = Math.max(eqDrift, fiDrift, liqDrift);
      }
      const rebEl = document.getElementById('kpiRebalanceStatus');
      const rebSub = document.getElementById('kpiRebalanceSub');
      if (total === 0) {
        rebEl.textContent = 'Ready to Start';
        rebEl.className = 'text-lg font-bold text-slate-900';
        rebSub.textContent = 'Log first deposit to monitor 5% drift';
      } else if (maxDrift >= 5) {
        rebEl.textContent = `Rebalance (${maxDrift.toFixed(1)}% drift)`;
        rebEl.className = 'text-lg font-bold text-amber-700';
        rebSub.textContent = 'Use cash-flow rebalancing on next deposit';
      } else {
        rebEl.textContent = `On Track (${maxDrift.toFixed(1)}% drift)`;
        rebEl.className = 'text-lg font-bold text-teal-700';
        rebSub.textContent = 'Within 5% target band';
      }

      // Recommended split cards
      const split = getRecommendedSplit();
      document.getElementById('splitEqPct').textContent = `${split.eqPct}%`;
      document.getElementById('splitFiPct').textContent = `${split.fiPct}%`;
      document.getElementById('splitLiqPct').textContent = `${split.liqPct}%`;
      document.getElementById('splitEqAmt').textContent = `${formatKES(split.eq)} / mo`;
      document.getElementById('splitFiAmt').textContent = `${formatKES(split.fi)} / mo`;
      document.getElementById('splitLiqAmt').textContent = `${formatKES(split.liq)} / mo`;
      document.getElementById('splitEqQuarterly').textContent = `Batch quarterly: ${formatKES(split.eq * 3)} to reduce ETF/FX fees`;
      const monthsToBond = split.fi > 0 ? Math.ceil(50000 / split.fi) : 0;
      document.getElementById('splitFiBondEta').textContent = split.fi > 0
        ? `Reaches KES 50,000 T-Bond minimum in ~${monthsToBond} mos`
        : 'Allocate to Fixed Income to build toward T-Bonds';

      // Balances form
      document.getElementById('balEq').value = state.balances.equities;
      document.getElementById('balFi').value = state.balances.fixedIncome;
      document.getElementById('balLiq').value = state.balances.liquid;

      // Target inputs
      document.getElementById('targetEq').value = state.targets.equities;
      document.getElementById('targetFi').value = state.targets.fixedIncome;
      document.getElementById('targetLiq').value = state.targets.liquid;
      updateTargetSumLabel();

      // History table
      renderHistory();
      // Checklist
      renderChecklist();
      // Rebalance table
      renderRebalanceTable();
      // Charts
      renderCharts();
    }

    function renderHistory() {
      const tbody = document.getElementById('historyTableBody');
      document.getElementById('historyTotalBadge').textContent = `${state.contributions.length} entr${state.contributions.length === 1 ? 'y' : 'ies'}`;
      if (state.contributions.length === 0) {
        tbody.innerHTML = `
          <tr>
            <td colspan="7" class="py-8 text-center text-slate-400 text-sm">
              No contributions logged yet. Click <strong>"Auto-fill recommended split"</strong> above to record your first deposit.
            </td>
          </tr>`;
        return;
      }

      tbody.innerHTML = state.contributions.map(c => {
        const rowTotal = (c.equities || 0) + (c.fixedIncome || 0) + (c.liquid || 0);
        return `
          <tr class="hover:bg-slate-50">
            <td class="py-2.5 pr-4 whitespace-nowrap text-slate-700">${c.date}</td>
            <td class="py-2.5 pr-4 text-slate-600">${escapeHtml(c.note || 'Monthly deposit')}</td>
            <td class="py-2.5 pr-4 text-right font-medium text-slate-800">${formatKES(c.equities)}</td>
            <td class="py-2.5 pr-4 text-right font-medium text-slate-800">${formatKES(c.fixedIncome)}</td>
            <td class="py-2.5 pr-4 text-right font-medium text-slate-800">${formatKES(c.liquid)}</td>
            <td class="py-2.5 pr-4 text-right font-bold text-teal-700">${formatKES(rowTotal)}</td>
            <td class="py-2.5 text-right">
              <button type="button" data-delete-id="${c.id}" class="text-xs text-rose-600 hover:text-rose-800 font-medium">Delete</button>
            </td>
          </tr>`;
      }).join('');
    }

    function escapeHtml(str) {
      return String(str).replace(/[&<>"']/g, s => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[s]));
    }

    function renderChecklist() {
      const container = document.getElementById('checklistContainer');
      const doneCount = state.checklist.filter(i => i.done).length;
      const pct = Math.round((doneCount / state.checklist.length) * 100);
      document.getElementById('checklistProgressBar').style.width = `${pct}%`;

      container.innerHTML = state.checklist.map(item => `
        <label class="flex items-start gap-3 p-3 rounded-xl border ${item.done ? 'bg-teal-50/50 border-teal-200' : 'bg-white border-slate-200'} cursor-pointer hover:bg-slate-50 transition">
          <input type="checkbox" data-check-id="${item.id}" ${item.done ? 'checked' : ''} class="mt-0.5 w-4 h-4 rounded border-slate-300 text-teal-700 focus:ring-teal-600" />
          <div>
            <div class="text-sm font-semibold ${item.done ? 'line-through text-slate-400' : 'text-slate-900'}">${item.title}</div>
            <div class="text-xs text-slate-500 mt-0.5">${item.desc}</div>
          </div>
        </label>
      `).join('');
    }

    function renderRebalanceTable() {
      const container = document.getElementById('rebalanceTableContainer');
      const total = getTotalBalance();
      const rows = [
        { name: 'Equities', bal: state.balances.equities, target: state.targets.equities },
        { name: 'Fixed Income', bal: state.balances.fixedIncome, target: state.targets.fixedIncome },
        { name: 'Liquid Reserves', bal: state.balances.liquid, target: state.targets.liquid }
      ];

      container.innerHTML = rows.map(r => {
        const actualPct = total > 0 ? (r.bal / total) * 100 : 0;
        const diff = actualPct - r.target;
        const targetKes = total * (r.target / 100);
        const kesDiff = Math.round(targetKes - r.bal);
        const flagged = total > 0 && Math.abs(diff) >= 5;

        return `
          <div class="flex items-center justify-between p-3 rounded-xl border ${flagged ? 'border-amber-300 bg-amber-50/60' : 'border-slate-200 bg-slate-50/50'}">
            <div>
              <div class="font-semibold text-slate-900">${r.name}</div>
              <div class="text-xs text-slate-500">Actual: ${actualPct.toFixed(1)}% vs Target: ${r.target}%</div>
            </div>
            <div class="text-right">
              <div class="text-xs font-bold ${flagged ? 'text-amber-700' : 'text-slate-700'}">
                ${total === 0 ? '—' : (kesDiff >= 0 ? `Add ${formatKES(kesDiff)}` : `Trim ${formatKES(Math.abs(kesDiff))}`)}
              </div>
              <div class="text-[11px] text-slate-500">${total === 0 ? 'No holdings yet' : (diff >= 0 ? `+${diff.toFixed(1)}%` : `${diff.toFixed(1)}%`)}</div>
            </div>
          </div>`;
      }).join('');
    }

    function renderGlossary(query = '') {
      const q = query.trim().toLowerCase();
      const filtered = GLOSSARY_TERMS.filter(t =>
        t.term.toLowerCase().includes(q) || t.def.toLowerCase().includes(q)
      );
      const grid = document.getElementById('glossaryGrid');
      if (filtered.length === 0) {
        grid.innerHTML = '<p class="text-sm text-slate-400 col-span-2 py-4">No matching terms found.</p>';
        return;
      }
      grid.innerHTML = filtered.map(t => `
        <div class="p-3.5 rounded-xl border border-slate-200 bg-slate-50/60">
          <div class="text-sm font-bold text-slate-900 mb-1">${t.term}</div>
          <p class="text-xs text-slate-600 leading-relaxed">${t.def}</p>
        </div>
      `).join('');
    }

    function switchTab(tabName) {
      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.setAttribute('aria-selected', btn.dataset.tab === tabName ? 'true' : 'false');
      });
      document.querySelectorAll('.tab-panel').forEach(panel => {
        panel.classList.toggle('hidden', panel.id !== `tab-${tabName}`);
      });
      if (tabName === 'dashboard') {
        renderCharts();
      }
    }

    function updateFormTotal() {
      const eq = Number(document.getElementById('contribEq').value) || 0;
      const fi = Number(document.getElementById('contribFi').value) || 0;
      const liq = Number(document.getElementById('contribLiq').value) || 0;
      document.getElementById('formContribTotal').textContent = formatKES(eq + fi + liq);
    }

    function updateTargetSumLabel() {
      const sum = (Number(document.getElementById('targetEq').value) || 0) +
                  (Number(document.getElementById('targetFi').value) || 0) +
                  (Number(document.getElementById('targetLiq').value) || 0);
      const lbl = document.getElementById('targetSumLabel');
      lbl.textContent = `Total: ${sum}%`;
      lbl.className = sum === 100 ? 'text-xs font-semibold text-teal-700' : 'text-xs font-semibold text-rose-600';
      return sum;
    }

    // Event Listeners
    document.querySelectorAll('.tab-btn').forEach(btn => {
      btn.addEventListener('click', () => switchTab(btn.dataset.tab));
    });

    document.getElementById('btnQuickLog').addEventListener('click', () => {
      switchTab('log');
      const split = getRecommendedSplit();
      document.getElementById('contribEq').value = split.eq;
      document.getElementById('contribFi').value = split.fi;
      document.getElementById('contribLiq').value = split.liq;
      updateFormTotal();
      document.getElementById('contribDate').focus();
    });

    document.getElementById('inputNetSalary').addEventListener('input', e => {
      state.netSalary = Math.max(0, Number(e.target.value) || 0);
      saveState();
      renderAll();
    });

    document.getElementById('inputSavingsRate').addEventListener('input', e => {
      state.savingsRate = Math.max(0, Math.min(80, Number(e.target.value) || 0));
      saveState();
      renderAll();
    });

    document.querySelectorAll('.rate-preset').forEach(btn => {
      btn.addEventListener('click', () => {
        state.savingsRate = Number(btn.dataset.rate);
        saveState();
        renderAll();
      });
    });

    document.getElementById('inputHorizon').addEventListener('input', e => {
      state.horizonYears = Number(e.target.value) || 7;
      saveState();
      renderAll();
    });

    document.getElementById('toggleSmartRebalance').addEventListener('change', () => {
      renderAll();
    });

    document.getElementById('btnFillRecommended').addEventListener('click', () => {
      const split = getRecommendedSplit();
      document.getElementById('contribEq').value = split.eq;
      document.getElementById('contribFi').value = split.fi;
      document.getElementById('contribLiq').value = split.liq;
      updateFormTotal();
      showToast('Filled recommended monthly split');
    });

    ['contribEq', 'contribFi', 'contribLiq'].forEach(id => {
      document.getElementById(id).addEventListener('input', updateFormTotal);
    });

    document.getElementById('contributionForm').addEventListener('submit', e => {
      e.preventDefault();
      const date = document.getElementById('contribDate').value || new Date().toISOString().slice(0, 10);
      const note = document.getElementById('contribNote').value.trim();
      const eq = Math.max(0, Number(document.getElementById('contribEq').value) || 0);
      const fi = Math.max(0, Number(document.getElementById('contribFi').value) || 0);
      const liq = Math.max(0, Number(document.getElementById('contribLiq').value) || 0);

      if (eq + fi + liq <= 0) {
        showToast('Enter at least one positive amount to log');
        return;
      }

      state.contributions.unshift({
        id: Date.now().toString(),
        date,
        note,
        equities: eq,
        fixedIncome: fi,
        liquid: liq
      });
      state.balances.equities += eq;
      state.balances.fixedIncome += fi;
      state.balances.liquid += liq;

      saveState();
      renderAll();
      document.getElementById('contribNote').value = '';
      showToast(`Logged ${formatKES(eq + fi + liq)} deposit`);
    });

    document.getElementById('historyTableBody').addEventListener('click', e => {
      const btn = e.target.closest('[data-delete-id]');
      if (!btn) return;
      const id = btn.dataset.deleteId;
      const entry = state.contributions.find(c => c.id === id);
      if (!entry) return;

      state.balances.equities = Math.max(0, state.balances.equities - (entry.equities || 0));
      state.balances.fixedIncome = Math.max(0, state.balances.fixedIncome - (entry.fixedIncome || 0));
      state.balances.liquid = Math.max(0, state.balances.liquid - (entry.liquid || 0));
      state.contributions = state.contributions.filter(c => c.id !== id);
      saveState();
      renderAll();
      showToast('Contribution removed');
    });

    document.getElementById('balanceForm').addEventListener('submit', e => {
      e.preventDefault();
      state.balances.equities = Math.max(0, Number(document.getElementById('balEq').value) || 0);
      state.balances.fixedIncome = Math.max(0, Number(document.getElementById('balFi').value) || 0);
      state.balances.liquid = Math.max(0, Number(document.getElementById('balLiq').value) || 0);
      saveState();
      renderAll();
      showToast('Portfolio balances updated');
    });

    document.getElementById('checklistContainer').addEventListener('change', e => {
      const cb = e.target.closest('[data-check-id]');
      if (!cb) return;
      const item = state.checklist.find(i => i.id === cb.dataset.checkId);
      if (item) {
        item.done = cb.checked;
        saveState();
        renderChecklist();
      }
    });

    document.getElementById('btnResetChecklist').addEventListener('click', () => {
      state.checklist = DEFAULT_CHECKLIST.map(i => ({ ...i, done: false }));
      saveState();
      renderChecklist();
      showToast('Monthly checklist reset');
    });

    ['targetEq', 'targetFi', 'targetLiq'].forEach(id => {
      document.getElementById(id).addEventListener('input', updateTargetSumLabel);
    });

    document.getElementById('btnApplyTargets').addEventListener('click', () => {
      if (updateTargetSumLabel() !== 100) {
        showToast('Target weights must add up to 100%');
        return;
      }
      state.targets.equities = Number(document.getElementById('targetEq').value) || 0;
      state.targets.fixedIncome = Number(document.getElementById('targetFi').value) || 0;
      state.targets.liquid = Number(document.getElementById('targetLiq').value) || 0;
      saveState();
      renderAll();
      showToast('Target allocation updated');
    });

    document.getElementById('glossarySearch').addEventListener('input', e => {
      renderGlossary(e.target.value);
    });

    // Reset modal
    document.getElementById('btnOpenReset').addEventListener('click', () => {
      document.getElementById('resetModal').classList.remove('hidden');
    });
    document.getElementById('btnCancelReset').addEventListener('click', () => {
      document.getElementById('resetModal').classList.add('hidden');
    });
    document.getElementById('btnConfirmReset').addEventListener('click', () => {
      state = getDefaultState();
      saveState();
      document.getElementById('resetModal').classList.add('hidden');
      renderAll();
      showToast('Tracker reset to defaults');
    });

    // Init
    window.addEventListener('DOMContentLoaded', () => {
      document.getElementById('contribDate').value = new Date().toISOString().slice(0, 10);
      renderGlossary();
      renderAll();
      if (window.lucide) {
        window.lucide.createIcons();
      }
    });
  </script>
</body>
</html>
```
