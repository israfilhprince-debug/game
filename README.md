<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Virtual Slot Demo</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #111827;
      color: white;
      font-family: Arial, sans-serif;
    }

    .game {
      width: 420px;
      padding: 25px;
      text-align: center;
      background: #1f2937;
      border-radius: 20px;
      box-shadow: 0 20px 50px rgba(0,0,0,.4);
    }

    h1 {
      margin-top: 0;
      color: #fbbf24;
    }

    .balance {
      margin-bottom: 20px;
      font-size: 20px;
    }

    .reels {
      display: flex;
      gap: 10px;
      justify-content: center;
      margin: 25px 0;
    }

    .reel {
      width: 90px;
      height: 90px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: white;
      color: #111;
      border-radius: 12px;
      font-size: 48px;
    }

    button {
      border: 0;
      padding: 14px 35px;
      border-radius: 10px;
      background: #f59e0b;
      color: #111;
      font-size: 18px;
      font-weight: bold;
      cursor: pointer;
    }

    button:hover {
      background: #fbbf24;
    }

    button:disabled {
      opacity: .5;
      cursor: not-allowed;
    }

    #message {
      min-height: 25px;
      margin-top: 20px;
      font-weight: bold;
    }
  </style>
</head>

<body>

  <div class="game">
    <h1>🎰 Lucky Demo</h1>

    <div class="balance">
      Virtual Coins: <span id="balance">1000</span>
    </div>

    <div class="reels">
      <div class="reel" id="reel1">🍒</div>
      <div class="reel" id="reel2">🍋</div>
      <div class="reel" id="reel3">🍊</div>
    </div>

    <button id="spinBtn">SPIN</button>

    <div id="message"></div>
  </div>

  <script>
    const symbols = ["🍒", "🍋", "🍊", "🍇", "🔔", "⭐"];

    let balance = 1000;
    const spinCost = 10;

    const balanceEl = document.getElementById("balance");
    const messageEl = document.getElementById("message");
    const spinBtn = document.getElementById("spinBtn");

    function randomSymbol() {
      const index = Math.floor(Math.random() * symbols.length);
      return symbols[index];
    }

    function spin() {

      if (balance < spinCost) {
        messageEl.textContent = "Not enough virtual coins!";
        return;
      }

      balance -= spinCost;
      balanceEl.textContent = balance;

      spinBtn.disabled = true;
      messageEl.textContent = "Spinning...";

      setTimeout(() => {

        const result = [
          randomSymbol(),
          randomSymbol(),
          randomSymbol()
        ];

        document.getElementById("reel1").textContent = result[0];
        document.getElementById("reel2").textContent = result[1];
        document.getElementById("reel3").textContent = result[2];

        checkWin(result);

        spinBtn.disabled = false;

      }, 700);
    }

    function checkWin(result) {

      if (
        result[0] === result[1] &&
        result[1] === result[2]
      ) {

        const reward = 100;

        balance += reward;
        balanceEl.textContent = balance;

        messageEl.textContent =
          `🎉 JACKPOT! +${reward} virtual coins`;

      } else if (
        result[0] === result[1] ||
        result[1] === result[2] ||
        result[0] === result[2]
      ) {

        const reward = 25;

        balance += reward;
        balanceEl.textContent = balance;

        messageEl.textContent =
          `✨ Small win! +${reward} virtual coins`;

      } else {

        messageEl.textContent = "Try again!";
      }
    }

    spinBtn.addEventListener("click", spin);
  </script>

</body>
</html>
