# Fincalchub
Financial calculator


<!DOCTYPE html>

<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>FinCalc Hub – Free Financial Calculators</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    .tab-content { display: none; }
    .tab-content.active { display: block; }
  </style>
</head>
<body class="bg-gray-50 dark:bg-gray-900 text-gray-900 dark:text-gray-100 min-h-screen transition-colors">

  <header class="bg-gradient-to-r from-blue-600 to-indigo-600 text-white py-8 shadow-lg">
    <div class="max-w-5xl mx-auto px-4 text-center">
      <h1 class="text-4xl md:text-5xl font-bold mb-3">FinCalc Hub</h1>
      <p class="text-xl opacity-90">Free, no-signup financial calculators – updated for 2026</p>
    </div>
  </header>

  <main class="max-w-5xl mx-auto px-4 py-10">
    <!-- Tabs -->
    <div class="flex flex-wrap justify-center gap-3 mb-8">
      <button class="tab-btn px-5 py-3 rounded-full font-medium bg-white dark:bg-gray-800 shadow hover:bg-gray-100 dark:hover:bg-gray-700 transition active" data-tab="mortgage">Mortgage</button>
      <button class="tab-btn px-5 py-3 rounded-full font-medium bg-white dark:bg-gray-800 shadow hover:bg-gray-100 dark:hover:bg-gray-700 transition" data-tab="compound">Compound Interest</button>
      <button class="tab-btn px-5 py-3 rounded-full font-medium bg-white dark:bg-gray-800 shadow hover:bg-gray-100 dark:hover:bg-gray-700 transition" data-tab="loan">Loan Payoff</button>
      <button class="tab-btn px-5 py-3 rounded-full font-medium bg-white dark:bg-gray-800 shadow hover:bg-gray-100 dark:hover:bg-gray-700 transition" data-tab="paycheck">Paycheck</button>
    </div>

```
<!-- Mortgage Calculator -->
<section id="mortgage" class="tab-content active bg-white dark:bg-gray-800 p-6 md:p-10 rounded-xl shadow-lg">
  <h2 class="text-3xl font-bold mb-6 text-center">Mortgage Calculator</h2>
  <div class="grid md:grid-cols-2 gap-8">
    <div>
      <label class="block mb-2 font-medium">Home Price ($)</label>
      <input id="homePrice" type="number" value="400000" class="w-full p-3 border rounded dark:bg-gray-700 dark:border-gray-600">

      <label class="block mt-4 mb-2 font-medium">Down Payment (%)</label>
      <input id="downPct" type="number" value="20" class="w-full p-3 border rounded dark:bg-gray-700 dark:border-gray-600">

      <label class="block mt-4 mb-2 font-medium">Interest Rate (%)</label>
      <input id="rate" type="number" step="0.125" value="6.5" class="w-full p-3 border rounded dark:bg-gray-700 dark:border-gray-600">

      <label class="block mt-4 mb-2 font-medium">Loan Term (years)</label>
      <input id="years" type="number" value="30" class="w-full p-3 border rounded dark:bg-gray-700 dark:border-gray-600">

      <button id="calcMortgage" class="mt-6 w-full bg-blue-600 text-white py-4 rounded-lg font-bold hover:bg-blue-700 transition">Calculate</button>
    </div>
    <div>
      <div id="mortgageResult" class="text-2xl font-bold text-center mt-10"></div>
      <canvas id="amortChart" class="mt-6 max-h-80"></canvas>
    </div>
  </div>
</section>

<!-- Compound Interest -->
<section id="compound" class="tab-content bg-white dark:bg-gray-800 p-6 md:p-10 rounded-xl shadow-lg">
  <h2 class="text-3xl font-bold mb-6 text-center">Compound Interest / Savings Growth</h2>
  <div class="grid md:grid-cols-2 gap-8">
    <div>
      <label class="block mb-2 font-medium">Initial Amount ($)</label>
      <input id="principal" type="number" value="10000" class="w-full p-3 border rounded dark:bg-gray-700 dark:border-gray-600">

      <label class="block mt-4 mb-2 font-medium">Monthly Contribution ($)</label>
      <input id="monthly" type="number" value="500" class="w-full p-3 border rounded dark:bg-gray-700 dark:border-gray-600">

      <label class="block mt-4 mb-2 font-medium">Annual Rate (%)</label>
      <input id="intRate" type="number" step="0.1" value="5.5" class="w-full p-3 border rounded dark:bg-gray-700 dark:border-gray-600">

      <label class="block mt-4 mb-2 font-medium">Years</label>
      <input id="yearsComp" type="number" value="20" class="w-full p-3 border rounded dark:bg-gray-700 dark:border-gray-600">

      <button id="calcCompound" class="mt-6 w-full bg-green-600 text-white py-4 rounded-lg font-bold hover:bg-green-700 transition">Calculate</button>
    </div>
    <div>
      <div id="compoundResult" class="text-2xl font-bold text-center mt-10"></div>
      <canvas id="growthChart" class="mt-6 max-h-80"></canvas>
    </div>
  </div>
</section>

<!-- Add more sections here later (Loan Payoff, Paycheck, etc.) -->

<section id="loan" class="tab-content bg-white dark:bg-gray-800 p-6 md:p-10 rounded-xl shadow-lg">
  <h2 class="text-3xl font-bold mb-6 text-center">Loan Payoff Calculator</h2>
  <p class="text-center text-gray-600 dark:text-gray-400 mb-6">Coming soon – basic version below</p>
  <!-- You can copy-paste logic from mortgage and adapt -->
</section>

<section id="paycheck" class="tab-content bg-white dark:bg-gray-800 p-6 md:p-10 rounded-xl shadow-lg">
  <h2 class="text-3xl font-bold mb-6 text-center">Paycheck Take-Home Estimator</h2>
  <p class="text-center text-gray-600 dark:text-gray-400 mb-6">Basic 2026 CA estimate (federal + state + FICA)</p>
  <!-- Placeholder – expand with real brackets later -->
</section>
```

  </main>

  <footer class="bg-gray-800 text-gray-300 py-6 text-center">
    <p>© 2026 FinCalc Hub • Built for speed & accuracy • Not financial advice</p>
  </footer>

  <script>
    // Tab switching
    document.querySelectorAll('.tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active', 'bg-blue-600', 'text-white'));
        btn.classList.add('active', 'bg-blue-600', 'text-white');
        document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
        document.getElementById(btn.dataset.tab).classList.add('active');
      });
    });

    // Mortgage
    const mortgageChart = new Chart(document.getElementById('amortChart'), {
      type: 'line', data: { labels: [], datasets: [{ label: 'Balance', data: [], borderColor: '#3b82f6' }] },
      options: { responsive: true, scales: { y: { beginAtZero: true } } }
    });

    document.getElementById('calcMortgage').addEventListener('click', () => {
      const price = +document.getElementById('homePrice').value;
      const downPct = +document.getElementById('downPct').value / 100;
      const rate = +document.getElementById('rate').value / 100 / 12;
      const term = +document.getElementById('years').value * 12;
      const loan = price * (1 - downPct);

      if (loan <= 0) return alert('Invalid inputs');

      const pmt = loan * rate * Math.pow(1 + rate, term) / (Math.pow(1 + rate, term) - 1);
      document.getElementById('mortgageResult').innerHTML = `Monthly Payment: <span class="text-4xl text-blue-600">$${pmt.toFixed(2)}</span>`;

      // Simple amortization preview (first 360 months max)
      let balance = loan;
      const labels = [], data = [];
      for (let i = 0; i <= term && i < 361; i += Math.max(1, Math.floor(term/60))) {
        labels.push(`Month ${i}`);
        data.push(balance.toFixed(0));
        let interest = balance * rate;
        let principal = pmt - interest;
        balance -= principal;
        if (balance < 0) balance = 0;
      }
      mortgageChart.data.labels = labels;
      mortgageChart.data.datasets[0].data = data;
      mortgageChart.update();
    });

    // Compound Interest
    const growthChart = new Chart(document.getElementById('growthChart'), {
      type: 'line', data: { labels: [], datasets: [{ label: 'Balance', data: [], borderColor: '#10b981', fill: true }] },
      options: { responsive: true, scales: { y: { beginAtZero: true } } }
    });

    document.getElementById('calcCompound').addEventListener('click', () => {
      let p = +document.getElementById('principal').value;
      const monthly = +document.getElementById('monthly').value;
      const r = +document.getElementById('intRate').value / 100 / 12;
      const n = +document.getElementById('yearsComp').value * 12;

      let total = p;
      const labels = [], data = [p];
      labels.push('Year 0');

      for (let yr = 1; yr <= +document.getElementById('yearsComp').value; yr++) {
        for (let m = 0; m < 12; m++) {
          total = total * (1 + r) + monthly;
        }
        labels.push(`Year ${yr}`);
        data.push(total.toFixed(0));
      }

      const final = total;
      document.getElementById('compoundResult').innerHTML = `Final Balance: <span class="text-4xl text-green-600">$${final.toLocaleString(undefined,{minimumFractionDigits:2})}</span>`;

      growthChart.data.labels = labels;
      growthChart.data.datasets[0].data = data;
      growthChart.update();
    });
  </script>

</body>
</html>
