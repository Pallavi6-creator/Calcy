# Calcy
For calculating 





<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simple Calculator</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <main class="calculator" aria-label="Simple calculator">
    <div class="display" id="display" role="textbox" aria-readonly="true" tabindex="0">0</div>

    <div class="buttons" role="group" aria-label="Calculator buttons">
      <button class="btn wide" data-action="clear">C</button>
      <button class="btn" data-action="delete">⌫</button>
      <button class="btn operator" data-value="/">÷</button>

      <button class="btn" data-value="7">7</button>
      <button class="btn" data-value="8">8</button>
      <button class="btn" data-value="9">9</button>
      <button class="btn operator" data-value="*">×</button>

      <button class="btn" data-value="4">4</button>
      <button class="btn" data-value="5">5</button>
      <button class="btn" data-value="6">6</button>
      <button class="btn operator" data-value="-">−</button>

      <button class="btn" data-value="1">1</button>
      <button class="btn" data-value="2">2</button>
      <button class="btn" data-value="3">3</button>
      <button class="btn operator" data-value="+">+</button>

      <button class="btn" data-value="0">0</button>
      <button class="btn" data-value=".">.</button>
      <button class="btn wide equals" data-action="equals">=</button>
    </div>
  </main>

  <script src="script.js" defer></script>
</body>
</html>
root{
  --bg:#0f1724;
  --panel:#0b1220;
  --accent:#3b82f6;
  --btn:#1f2937;
  --btn-operator:#111827;
  --text:#e6eef8;
  --muted:#9aa8bf;
  --radius:12px;
}

*{box-sizing:border-box;font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial}
html,body{height:100%;margin:0;background:linear-gradient(180deg,#071028 0%, #071022 100%);color:var(--text);display:flex;align-items:center;justify-content:center;padding:20px}

.calculator{
  width:340px;
  max-width:100%;
  background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(0,0,0,0.02));
  border-radius:var(--radius);
  padding:16px;
  box-shadow: 0 8px 30px rgba(2,6,23,0.6);
}

.display{
  background:var(--panel);
  padding:18px;
  border-radius:10px;
  font-size:28px;
  text-align:right;
  color:var(--text);
  min-height:56px;
  display:flex;
  align-items:center;
  justify-content:flex-end;
  margin-bottom:12px;
  word-break:break-all;
}

.keys{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:10px;
}

.btn{
  background:var(--btn);
  color:var(--text);
  border:0;
  padding:14px;
  border-radius:10px;
  font-size:18px;
  cursor:pointer;
  transition:transform .06s ease, box-shadow .06s;
  user-select:none;
  box-shadow:*


  // Simple calculator logic
const display = document.getElementById('display');
const keys = document.querySelector('.keys');

let expression = '';

function updateDisplay() {
  display.textContent = expression === '' ? '0' : expression;
}

function appendValue(val) {
  // Prevent too long expressions
  if (expression.length > 60) return;
  expression += val;
  updateDisplay();
}

function clearAll() {
  expression = '';
  updateDisplay();
}

function deleteLast() {
  expression = expression.slice(0, -1);
  updateDisplay();
}

function calculate() {
  if (!expression) return;
  // Convert × and ÷ to * and /
  const sanitized = expression.replace(/×/g, '*').replace(/÷/g, '/');

  // Allow only digits, operators, parentheses, decimal point, and spaces
  if (!/^[0-9+\-*/().\s]+$/.test(sanitized)) {
    display.textContent = 'Error';
    expression = '';
    return;
  }

  try {
    // Use Function constructor to evaluate the math expression
    // This is simple and ok for local use because we've validated allowed chars.
    const result = Function(`"use strict"; return (${sanitized})`)();
    expression = String(result);
    updateDisplay();
  } catch (e) {
    display.textContent = 'Error';
    expression = '';
  }
}

// Button click handling
keys.addEventListener('click', (e) => {
  const btn = e.target.closest('button');
  if (!btn) return;

  const action = btn.dataset.action;
  const value = btn.dataset.value;

  if (action === 'clear') {
    clearAll();
  } else if (action === 'delete') {
    deleteLast();
  } else if (action === 'calculate') {
    calculate();
  } else if (value !== undefined) {
    appendValue(value);
  }
});

// Keyboard support
window.addEventListener('keydown', (e) => {
  const key = e.key;
  if ((/^[0-9]$/).test(key)) {
    appendValue(key);
    return;
  }
  if (key === '.') { appendValue('.'); return; }
  if (key === '+') { appendValue('+'); return; }
  if (key === '-') { appendValue('-'); return; }
  if (key === '*') { appendValue('×'); return; } // show × but internally convert
  if (key === '/') { appendValue('÷'); return; }
  if (key === 'Enter' || key === '=') { e.preventDefault(); calculate(); return; }
  if (key === 'Backspace') { deleteLast(); return; }
  if (key === 'Escape
  
