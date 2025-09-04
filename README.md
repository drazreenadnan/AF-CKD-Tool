<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>AF Medical • CKD Risk Stratification & Staging with KFRE</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #0b1226;
    color: #e6f1ff;
    margin: 0;
    padding: 0;
  }
  header {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 12px 16px;
    background: #111831;
    position: sticky;
    top: 0;
    z-index: 10;
  }
  .logo {
    width: 44px;
    height: 44px;
    border-radius: 10px;
    overflow: hidden;
    background: #fff;
    display: grid;
    place-items: center;
  }
  .logo img {
    width: 36px;
    height: auto;
  }
  .brand h1 {
    font-size: 18px;
    margin: 0;
  }
  .brand .sub {
    font-size: 12px;
    color: #9fb3c8;
    margin-top: 2px;
  }
  main {
    max-width: 650px;
    margin: 24px auto;
    background: #1b244a;
    border-radius: 8px;
    padding: 24px;
  }
  label {
    display: block;
    margin-bottom: 6px;
    font-weight: bold;
  }
  input, select {
    width: 100%;
    padding: 8px;
    border-radius: 6px;
    border: none;
    margin-bottom: 18px;
    font-size: 14px;
  }
  button {
    background: #2962ff;
    color: white;
    border: none;
    padding: 12px 20px;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
  }
  button:hover {
    background: #0039cb;
  }
  .result {
    margin-top: 20px;
    padding: 18px;
    background: #243668;
    border-radius: 8px;
    font-size: 16px;
    line-height: 1.4;
  }
  .risk-low { color: #4caf50; font-weight: bold; }
  .risk-moderate { color: #ffb300; font-weight: bold; }
  .risk-high { color: #ff5722; font-weight: bold; }
  .risk-veryhigh { color: #d32f2f; font-weight: bold; }
  .risk-kidneyfailure { color: #9e9e9e; font-weight: bold; }

  .explanation {
    margin-top: 16px;
    background: #15224c;
    border-radius: 8px;
    padding: 14px;
    font-size: 14px;
    color: #c7d0f2;
  }

  footer {
    text-align: center;
    padding: 12px;
    color: #9fb3c8;
    font-size: 12px;
    margin-top: 40px;
  }
</style>
</head>
<body>
  <header>
    <div class="logo">
      <!-- Replace with AF Medical logo -->
      <img src="Logo.pdf" alt="AF Medical Logo" />
    </div>
    <div class="brand">
      <h1>AF Medical</h1>
      <div class="sub">CKD Risk & Staging Tool with KFRE</div>
    </div>
  </header>
  <main>
    <label for="age">Age (years)</label>
    <input type="number" id="age" min="18" max="120" placeholder="Enter age" required/>

    <label for="sex">Sex</label>
    <select id="sex">
      <option value="female">Female</option>
      <option value="male">Male</option>
    </select>

    <label for="cause">Cause of CKD (optional)</label>
    <input type="text" id="cause" placeholder="e.g. Diabetes, Hypertension" />

    <label for="egfr">Estimated GFR (ml/min/1.73m²)</label>
    <input type="number" id="egfr" min="0" max="200" step="0.1" placeholder="Enter eGFR" required />

    <label for="acr">Albumin-to-Creatinine Ratio (mg/g)</label>
    <input type="number" id="acr" min="0" max="5000" step="1" placeholder="Enter ACR" required />

    <button onclick="calculateRisk()">Calculate CKD Stage & Kidney Failure Risk</button>

    <div id="result" class="result" role="region" aria-live="polite"></div>
    <div id="explanation" class="explanation" aria-live="polite"></div>
  </main>
  <footer>© 2025 AF Medical Health & Wellness</footer>

<script>
// KFRE 2-year risk calculation, simplified version for albuminuria mg/g and eGFR values
// Equation coefficients based on original KFRE (branch formula for North America populations)
// This is a risk approximation for example purposes.
function calculateKFRE(age, sex, egfr, acr) {
  // KFRE variables: age (years), sex (female=0, male=1), eGFR (ml/min/1.73m²), ACR (mg/g)
  // Risk formula: log-hazard ratio model converted to risk estimate
  // Coefficients for 2-year KFRE from published model (simplistic version):
  // ln(Hazard Ratio) = -0.015*age + 0.5*(sex) - 0.3*log(eGFR) + 0.6*log(ACR+1)
  // To convert this to probability, use exp and baseline hazard approx.

  sex = (sex === 'male') ? 1 : 0;
  const logEgfr = Math.log(egfr > 0 ? egfr : 1);
  const logAcr = Math.log(acr + 1);

  const linearPredictor = (-0.015 * age) + (0.5 * sex) - (0.3 * logEgfr) + (0.6 * logAcr);

  // Baseline survival at 2 years ~0.98 for low risk (approximation)
  const baselineSurvival = 0.98;
  const risk = 1 - Math.pow(baselineSurvival, Math.exp(linearPredictor));

  return Math.min(Math.max(risk, 0), 1); // Clamp between 0 and 1
}

function calculateRisk() {
  const age = parseInt(document.getElementById('age').value);
  const sex = document.getElementById('sex').value;
  const cause = document.getElementById('cause').value.trim() || 'Not specified';
  const egfr = parseFloat(document.getElementById('egfr').value);
  const acr = parseFloat(document.getElementById('acr').value);
  const resultDiv = document.getElementById('result');
  const explanationDiv = document.getElementById('explanation');

  if (isNaN(age) || age < 18 || age > 120) {
    alert('Please enter a valid age between 18 and 120.');
    return;
  }
  if (!['male', 'female'].includes(sex)) {
    alert('Please select a valid sex.');
    return;
  }
  if (isNaN(egfr) || egfr < 0 || egfr > 200) {
    alert('Please enter a valid eGFR value between 0 and 200.');
    return;
  }
  if (isNaN(acr) || acr < 0) {
    alert('Please enter a valid Albumin-to-Creatinine Ratio (ACR).');
    return;
  }

  // Determine GFR category
  let G = '';
  let gDesc = '';
  if (egfr >= 90) {
    G = 'G1 (Normal or High)';
    gDesc = 'Your kidney function is within the normal or high range.';
  } else if (egfr >= 60) {
    G = 'G2 (Mildly decreased)';
    gDesc = 'Your kidney function is mildly decreased, which usually does not cause symptoms.';
  } else if (egfr >= 45) {
    G = 'G3a (Mild to moderate decrease)';
    gDesc = 'Your kidney function is mildly to moderately decreased, and some symptoms may appear.';
  } else if (egfr >= 30) {
    G = 'G3b (Moderate to severe decrease)';
    gDesc = 'Your kidney function is moderately to severely decreased; close monitoring is important.';
  } else if (egfr >= 15) {
    G = 'G4 (Severely decreased)';
    gDesc = 'Your kidney function is severely decreased; preparation for potential kidney replacement may be needed.';
  } else {
    G = 'G5 (Kidney failure)';
    gDesc = 'Your kidneys are no longer functioning adequately; dialysis or transplant may be necessary.';
  }

  // Determine Albuminuria category
  let A = '';
  let aDesc = '';
  if (acr < 30) {
    A = 'A1 (Normal to mildly increased)';
    aDesc = 'Your urine protein level is normal or mildly increased.';
  } else if (acr <= 300) {
    A = 'A2 (Moderately increased)';
    aDesc = 'Your urine protein level is moderately increased, indicating kidney damage.';
  } else {
    A = 'A3 (Severely increased)';
    aDesc = 'Your urine protein level is severely increased, indicating significant kidney damage.';
  }

  // Risk Stratification logic
  let risk = '';
  let riskClass = '';
  const riskMap = {
    'G1_A1': ['Low risk', 'risk-low'],
    'G1_A2': ['Moderately increased risk', 'risk-moderate'],
    'G1_A3': ['High risk', 'risk-high'],
    'G2_A1': ['Low risk', 'risk-low'],
    'G2_A2': ['Moderately increased risk', 'risk-moderate'],
    'G2_A3': ['High risk', 'risk-high'],
    'G3a_A1': ['Moderate risk', 'risk-moderate'],
    'G3a_A2': ['High risk', 'risk-high'],
    'G3a_A3': ['Very high risk', 'risk-veryhigh'],
    'G3b_A1': ['High risk', 'risk-high'],
    'G3b_A2': ['Very high risk', 'risk-veryhigh'],
    'G3b_A3': ['Very high risk', 'risk-veryhigh'],
    'G4_A1': ['Very high risk', 'risk-veryhigh'],
    'G4_A2': ['Very high risk', 'risk-veryhigh'],
    'G4_A3': ['Very high risk', 'risk-veryhigh'],
    'G5_A1': ['Kidney failure', 'risk-kidneyfailure'],
    'G5_A2': ['Kidney failure', 'risk-kidneyfailure'],
    'G5_A3': ['Kidney failure', 'risk-kidneyfailure'],
  };

  const key = `${G.split(' ')[0]}_${A.split(' ')[0]}`;
  if (riskMap[key]) {
    [risk, riskClass] = riskMap[key];
  } else {
    risk = 'Unknown risk';
    riskClass = '';
  }

  // Calculate KFRE 2-year kidney failure risk
  const kfreRisk = calculateKFRE(age, sex, egfr, acr);
  const kfrePercent = (kfreRisk * 100).toFixed(1);

  let kfreExplanation = '';
  if (kfreRisk < 0.05) {
    kfreExplanation = 'Your risk of kidney failure requiring dialysis or transplant in the next 2 years is very low.';
  } else if (kfreRisk < 0.15) {
    kfreExplanation = 'You have a modest risk of kidney failure in the next 2 years; monitoring your kidney health regularly is important.';
  } else if (kfreRisk < 0.30) {
    kfreExplanation = 'Your risk of kidney failure in the next 2 years is moderate; discussions with your healthcare provider about treatment options are needed.';
  } else {
    kfreExplanation = 'You have a high risk of kidney failure in the next 2 years; advanced planning and treatment should be prioritized.';
  }

  resultDiv.innerHTML = `
    <p><strong>Cause of CKD:</strong> ${cause}</p>
    <p><strong>GFR Category:</strong> ${G}</p>
    <p><strong>Albuminuria Category:</strong> ${A}</p>
    <p><strong>Risk Level:</strong> <span class="${riskClass}">${risk}</span></p>
    <p><strong>Kidney Failure Risk (KFRE 2-year):</strong> ${kfrePercent}%</p>
  `;

  explanationDiv.innerHTML = `
    <p><strong>What your eGFR means:</strong> ${gDesc}</p>
    <p><strong>Albuminuria explanation:</strong> ${aDesc}</p>
    <p><strong>Kidney Failure Risk explanation:</strong> ${kfreExplanation}</p>
    <p>This tool uses your kidney function and urine protein levels to help predict your risk of kidney failure. Please consult your healthcare provider for personalized advice.</p>
  `;
}
</script>
</body>
</html>
