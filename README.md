# Quicktoolo.github.io
Mobile Charging Time Calculator – How Long Does It Take to Charge a Phone?
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Mobile Charging Time Calculator</title>
  <meta name="description" content="Calculate how long your phone will take to charge based on battery mAh and charger watt. Simple mobile charging time calculator." />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root {
      --card-bg: #fff;
      --page-bg: #f5f7fa;
      --accent: #007bff;
      --muted: #6b7280;
    }
    html,body {
      height: 100%;
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: var(--page-bg);
      color: #111827;
    }
    .container {
      min-height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
    }
    .card {
      width: 100%;
      max-width: 460px;
      background: var(--card-bg);
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 6px 20px rgba(17,24,39,0.08);
    }
    h1 {
      margin: 0 0 8px 0;
      font-size: 1.25rem;
      text-align: center;
    }
    p.lead {
      margin: 0 0 14px 0;
      color: var(--muted);
      text-align: center;
      font-size: 0.95rem;
    }
    label {
      display: block;
      font-size: 0.9rem;
      margin-top: 10px;
      color: #374151;
    }
    input[type="number"], select {
      width: 100%;
      padding: 10px 12px;
      margin-top: 6px;
      font-size: 15px;
      border-radius: 8px;
      border: 1px solid #e5e7eb;
      box-sizing: border-box;
    }
    .row { display:flex; gap:10px; }
    .row > * { flex:1; }
    .btn {
      display:block;
      width:100%;
      margin-top:14px;
      padding: 10px 12px;
      background: var(--accent);
      color: #fff;
      border:none;
      border-radius: 8px;
      font-size: 15px;
      cursor: pointer;
    }
    .result {
      margin-top: 14px;
      padding: 12px;
      border-radius: 8px;
      background: #f8fafc;
      text-align: center;
      color: #111827;
      font-weight: 600;
    }
    .small {
      font-size: 0.9rem;
      color: var(--muted);
      margin-top: 8px;
    }
    details { margin-top:12px; }
    summary { cursor: pointer; font-weight:600; }
    .note { font-size:0.85rem; color:var(--muted); margin-top:10px; }
  </style>
</head>
<body>
  <div class="container">
    <main class="card" aria-labelledby="title">
      <h1 id="title">📱 Mobile Charging Time Calculator</h1>
      <p class="lead">Estimate how long a phone will take to charge. Results are approximate — actual times vary with thermal throttling, battery health, and charge curve behavior.</p>

      <label for="battery">Battery Capacity (mAh)</label>
      <input id="battery" type="number" inputmode="numeric" min="1" step="1" placeholder="e.g. 5000" aria-describedby="batteryHelp" />

      <label for="watt">Charger Power (Watt)</label>
      <select id="watt" aria-describedby="wattHelp">
        <option value="5">5W (Slow)</option>
        <option value="10">10W (Normal)</option>
        <option value="18">18W (Fast)</option>
        <option value="25">25W (Super Fast)</option>
        <option value="33">33W</option>
        <option value="45">45W</option>
        <option value="67">67W</option>
        <option value="120">120W</option>
      </select>

      <div class="row">
        <div>
          <label for="fromPercent">From (%)</label>
          <input id="fromPercent" type="number" min="0" max="99" step="1" value="0" />
        </div>
        <div>
          <label for="toPercent">To (%)</label>
          <input id="toPercent" type="number" min="1" max="100" step="1" value="100" />
        </div>
      </div>

      <button id="calc" class="btn">Calculate Charging Time</button>

      <div id="result" class="result" role="status" aria-live="polite" hidden></div>

      <details>
        <summary>Advanced settings (optional)</summary>
        <div class="small">
          <label for="voltage">Battery nominal voltage (V)</label>
          <input id="voltage" type="number" step="0.1" min="2.5" max="5" value="3.7" />
          <label for="efficiency" style="margin-top:8px;">Charging efficiency (0-1)</label>
          <input id="efficiency" type="number" step="0.01" min="0.6" max="1" value="0.90" />
          <p class="note">We use battery energy (mAh × voltage) vs charger power (W). Typical nominal cell voltage ≈ 3.6–3.8V. Efficiency accounts for conversion losses and heat.</p>
        </div>
      </details>

      <p class="small" id="batteryHelp">Enter the battery capacity in milliamp-hours (mAh).</p>
      <p class="small" id="wattHelp">Select the charger's rated power in watts (W).</p>
    </main>
  </div>

  <script>
    // Utility: format hours to "X hour(s) Y minute(s)"
    function formatHoursToHMM(hoursFloat) {
      if (!isFinite(hoursFloat) || hoursFloat <= 0) return "—";
      const totalMinutes = Math.round(hoursFloat * 60);
      const h = Math.floor(totalMinutes / 60);
      const m = totalMinutes % 60;
      return `${h} ${h === 1 ? 'hour' : 'hours'} ${m} ${m === 1 ? 'minute' : 'minutes'}`;
    }

    document.getElementById('calc').addEventListener('click', () => {
      const batteryEl = document.getElementById('battery');
      const wattEl = document.getElementById('watt');
      const resultEl = document.getElementById('result');
      const voltageEl = document.getElementById('voltage');
      const efficiencyEl = document.getElementById('efficiency');
      const fromEl = document.getElementById('fromPercent');
      const toEl = document.getElementById('toPercent');

      const battery = parseFloat(batteryEl.value);
      const watt = parseFloat(wattEl.value);
      const voltage = parseFloat(voltageEl.value);
      const efficiency = parseFloat(efficiencyEl.value);
      const fromPct = parseFloat(fromEl.value);
      const toPct = parseFloat(toEl.value);

      // Basic validation
      if (!battery || battery <= 0) {
        resultEl.hidden = false;
        resultEl.textContent = "❌ Please enter a valid battery capacity (mAh).";
        return;
      }
      if (!watt || watt <= 0) {
        resultEl.hidden = false;
        resultEl.textContent = "❌ Please select a valid charger wattage.";
        return;
      }
      if (!voltage || voltage <= 0 || efficiency <= 0 || efficiency > 1) {
        resultEl.hidden = false;
        resultEl.textContent = "❌ Invalid advanced settings (voltage/efficiency).";
        return;
      }
      if (isNaN(fromPct) || isNaN(toPct) || fromPct < 0 || toPct > 100 || fromPct >= toPct) {
        resultEl.hidden = false;
        resultEl.textContent = "❌ Enter a valid from/to percentage range (0–100), and from < to.";
        return;
      }

      // Energy in watt-hours: (mAh / 1000) * voltage = Ah * V = Wh
      const batteryWh = (battery / 1000) * voltage;

      // Effective power delivered to battery = charger watt * efficiency
      const effectivePower = watt * efficiency;

      // Total time (hours) to go from 0% -> 100%
      const timeFullHours = batteryWh / effectivePower;

      // Time for selected range
      const fraction = (toPct - fromPct) / 100;
      const timeRangeHours = timeFullHours * fraction;

      // Extra quick estimates for common targets
      const timeTo80 = timeFullHours * (0.80 - Math.max(0, fromPct)/100);
      const timeTo50 = timeFullHours * (0.50 - Math.max(0, fromPct)/100);

      // Build result message
      const lines = [];
      lines.push("⏱ Estimated charging time:");
      lines.push(`${fromPct}% → ${toPct}% : ${formatHoursToHMM(timeRangeHours)} (${Math.round(timeRangeHours*60)} minutes)`);
      if (toPct === 100) {
        // show common checkpoint times only when asking to 100%
        lines.push(`⚡ 0% → 80% (approx): ${formatHoursToHMM(timeFullHours * 0.80)} (${Math.round(timeFullHours*0.80*60)} min)`);
        lines.push(`⚡ 0% → 50% (approx): ${formatHoursToHMM(timeFullHours * 0.50)} (${Math.round(timeFullHours*0.50*60)} min)`);
      }
      lines.push("");
      lines.push("Note: This model uses battery nominal voltage and a constant efficiency to estimate energy-based time. Real phones use variable-voltage charge controllers and charge curves — fast charging often slows after ~80%.");
      lines.push(`Assumptions: battery voltage = ${voltage} V, efficiency = ${Math.round(efficiency*100)}%`);

      resultEl.hidden = false;
      resultEl.textContent = lines.join("\n");
    });
  </script>
</body>
</html>
