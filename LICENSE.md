<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FF Tournament</title>

<style>
body {
  font-family: Arial;
  background: #0f172a;
  color: white;
  margin: 0;
  padding: 0;
}

.header {
  background: #22c55e;
  padding: 15px;
  text-align: center;
  font-size: 18px;
}

.container {
  padding: 15px;
}

input, button {
  width: 100%;
  padding: 12px;
  margin-top: 10px;
  border-radius: 8px;
  border: none;
  font-size: 16px;
}

button {
  background: #22c55e;
  color: white;
}

.card {
  background: #1e293b;
  padding: 15px;
  margin-top: 15px;
  border-radius: 10px;
}

.small {
  color: #94a3b8;
  font-size: 14px;
}
</style>
</head>

<body>

<div class="header">🔥 FF Tournament</div>

<!-- LOGIN -->
<div class="container" id="loginPage">
  <h3>Login / Register</h3>
  <p class="small">Entry Fee: 500৳ (Demo)</p>

  <input type="text" id="username" placeholder="Enter your name">
  <button onclick="login()">Pay & Login</button>
</div>

<!-- HOME -->
<div class="container" id="homePage" style="display:none;">
  <h3>Available Matches</h3>

  <div class="card">
    <h4>BR Squad</h4>
    <p class="small">Entry: 50৳ | Prize: 1000৳</p>
    <button onclick="joinMatch('BR Squad')">Join</button>
  </div>

  <div class="card">
    <h4>Clash Squad</h4>
    <p class="small">Entry: 20৳ | Prize: 400৳</p>
    <button onclick="joinMatch('Clash Squad')">Join</button>
  </div>

  <p id="status"></p>
</div>

<script>
function login() {
  let name = document.getElementById("username").value;

  if(name === "") {
    alert("Enter name!");
    return;
  }

  alert("Payment Success (Demo)");
  document.getElementById("loginPage").style.display = "none";
  document.getElementById("homePage").style.display = "block";
}

function joinMatch(match) {
  document.getElementById("status").innerText = 
    "✅ Joined: " + match;
}
</script>

</body>
</html>
