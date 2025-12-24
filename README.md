# tap-game
Newcoin like tap bot
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>NewCoin Tap</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      background: #0b0b0b;
      color: white;
      text-align: center;
      font-family: Arial;
    }
    h1 {
      margin-top: 40px;
    }
    #tap {
      width: 220px;
      height: 220px;
      background: gold;
      border-radius: 50%;
      margin: 40px auto;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 30px;
      font-weight: bold;
      cursor: pointer;
      user-select: none;
    }
  </style>
</head>
<body>

<h1>NEWCOIN</h1>
<p>Ball: <span id="score">0</span></p>

<div id="tap">TAP</div>

<script>
  let score = 0;
  document.getElementById("tap").onclick = () => {
    score++;
    document.getElementById("score").innerText = score;
  };
</script>

</body>
</html>
