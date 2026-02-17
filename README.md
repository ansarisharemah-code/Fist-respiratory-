# Fist-respiratory<!DOCTYPE html>
<html>
<head>
    <title>Click Game</title>
    <style>
        body {
            text-align: center;
            font-family: Arial;
            background-color: #fce4ec;
        }
        h1 {
            color: #d81b60;
        }
        button {
            padding: 20px 40px;
            font-size: 20px;
            background-color: #ff4081;
            color: white;
            border: none;
            border-radius: 10px;
            cursor: pointer;
        }
        button:hover {
            background-color: #c2185b;
        }
    </style>
</head>
<body>

<h1>✨ Mini Click Game ✨</h1>
<p>Score: <span id="score">0</span></p>

<button onclick="addScore()">Click Me!</button>

<script>
    let score = 0;

    function addScore() {
        score++;
        document.getElementById("score").innerText = score;
    }
</script>

</body>
</html>