<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Love Checker 💖</title>

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, pink, lightcoral);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: Arial, sans-serif;
    }

    .container {
      background: white;
      padding: 30px;
      width: 300px;
      text-align: center;
      border-radius: 15px;
      box-shadow: 0 0 20px rgba(0,0,0,0.2);
    }

    h1 {
      color: crimson;
    }

    input {
      width: 90%;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid #ccc;
      margin-top: 10px;
    }

    button {
      margin-top: 15px;
      padding: 10px 20px;
      background: crimson;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
    }

    button:hover {
      background: darkred;
    }

    #result {
      margin-top: 20px;
      font-size: 20px;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1>💖 Love Checker 💖</h1>
    <p>Enter her name</p>

    <input type="text" id="loveInput" placeholder="Type name here...">
    <br>
    <button onclick="checkLove()">Check</button>

    <p id="result"></p>
  </div>

  <script>
    function checkLove() {
      const realLove = "jonhson";
      const inputName = document.getElementById("loveInput").value.toLowerCase();
      const result = document.getElementById("result");

      if (inputName === realLove) {
        result.innerHTML = "❤️ You love Jonhson ❤️";
        result.style.color = "green";
      } else {
        result.innerHTML = "jonh son";
        result.style.color = "crimson";
      }
    }
  </script>

</body>
</html>
