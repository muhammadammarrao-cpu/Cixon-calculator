<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Mobile Calculator</title>
<style>
  body {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
    background: #121212; /* Dark theme */
    font-family: 'Segoe UI', sans-serif;
  }
  .calculator {
    background: #222;
    padding: 15px;
    border-radius: 20px;
    width: 90%;
    max-width: 350px;
    box-shadow: 0 15px 35px rgba(0,0,0,0.5);
  }
  .display {
    width: 100%;
    height: 70px;
    font-size: 2.5rem;
    text-align: right;
    padding: 10px;
    margin-bottom: 20px;
    border-radius: 10px;
    border: none;
    background: #333;
    color: #fff;
    box-sizing: border-box;
  }
  .buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-gap: 12px;
  }
  button {
    padding: 20px 0;
    font-size: 1.4rem;
    border: none;
    border-radius: 50%; /* Round buttons like iPhone */
    cursor: pointer;
    background: #333;
    color: white;
    transition: 0.1s;
  }
  button:active { transform: scale(0.9); background: #444; }
  .operator { background: #f39c12; }
  .equal { background: #27ae60; grid-column: span 2; border-radius: 30px; }
  .clear { background: #e74c3c; }
</style>
</head>
<body>

<div class="calculator">
  <input type="text" class="display" id="display" disabled placeholder="0">
  <div class="buttons">
    <button class="clear" onclick="clearDisplay()">C</button>
    <button onclick="appendNumber('7')">7</button>
    <button onclick="appendNumber('8')">8</button>
    <button class="operator" onclick="appendOperator('/')">÷</button>
    <button onclick="appendNumber('4')">4</button>
    <button onclick="appendNumber('5')">5</button>
    <button onclick="appendNumber('6')">6</button>
    <button class="operator" onclick="appendOperator('*')">×</button>
    <button onclick="appendNumber('1')">1</button>
    <button onclick="appendNumber('2')">2</button>
    <button onclick="appendNumber('3')">3</button>
    <button class="operator" onclick="appendOperator('-')">-</button>
    <button onclick="appendNumber('0')">0</button>
    <button onclick="appendNumber('.')">.</button>
    <button class="equal" onclick="calculate()">=</button>
    <button class="operator" onclick="appendOperator('+')">+</button>
  </div>
</div>

<script>
  const display = document.getElementById('display');
  let currentInput = '';
  function appendNumber(num) { currentInput += num; display.value = currentInput; }
  function appendOperator(op) {
    if (currentInput === '') return;
    if ('+-*/'.includes(currentInput.slice(-1))) currentInput = currentInput.slice(0, -1);
    currentInput += op;
    display.value = currentInput;
  }
  function clearDisplay() { currentInput = ''; display.value = ''; }
  function calculate() {
    try {
      currentInput = eval(currentInput).toString();
      display.value = currentInput;
    } catch { display.value = 'Error'; currentInput = ''; }
  }
</script>
</body>
</html>
