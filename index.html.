# royalbetdemo

<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ROYAL BET - Casino Demo</title>
<style>
body{margin:0;background:#101010;color:white;font-family:Arial;text-align:center}
header{background:#080808;padding:20px;border-bottom:2px solid gold}
h1,h2{color:#e8bd52}
.balance{margin:20px;background:#222;padding:20px;border-radius:12px}
#money{font-size:30px;color:gold}
.game{background:#222;margin:20px;padding:22px;border:1px solid #9c792d;border-radius:15px}
.slots{font-size:55px;padding:20px}
button{background:gold;color:#111;padding:13px 22px;border:0;border-radius:8px;font-weight:bold;margin:6px}
input{padding:12px;width:100px}
.result{color:#e8bd52;font-size:19px}
</style>
</head>
<body>
<header>
<h1>👑 ROYAL BET</h1>
<p>CASINO DEMO</p>
</header>

<div class="balance">
رصيدك الافتراضي
<div id="money">1000</div>
</div>

<div class="game">
<h2>🐶 DOG HOUSE SLOT</h2>
<div class="slots" id="slots">🐶 | 🦴 | 🐶</div>
<input id="bet" type="number" value="10" min="1">
<br>
<button onclick="spin()">SPIN 🎰</button>
<p class="result" id="result">ابدأ اللعب!</p>
</div>

<div class="game">
<h2>🎡 LUCKY WHEEL</h2>
<div class="slots" id="wheel">🎡</div>
<button onclick="wheel()">SPIN WHEEL</button>
<p class="result" id="wheelResult"></p>
</div>

<div class="game">
<h2>🎯 ROULETTE DEMO</h2>
<div class="slots" id="roulette">🔴 ⚫ 🔴</div>
<button onclick="roulette()">PLAY</button>
<p class="result" id="rouletteResult"></p>
</div>

<script>
let money=1000;
const symbols=["🐶","🦴","🐕","💎","7️⃣","🎁"];

function update(){
document.getElementById("money").textContent=money;
}

function spin(){
let bet=Number(document.getElementById("bet").value);
if(!Number.isInteger(bet)||bet<1||bet>money){
alert("رصيد غير كافٍ أو مبلغ غير صالح");
return;
}
money-=bet;
let a=symbols[Math.floor(Math.random()*symbols.length)];
let b=symbols[Math.floor(Math.random()*symbols.length)];
let c=symbols[Math.floor(Math.random()*symbols.length)];
document.getElementById("slots").textContent=a+" | "+b+" | "+c;
let win=0;
if(a===b&&b===c)win=bet*5;
else if(a===b||b===c||a===c)win=bet*2;
money+=win;
document.getElementById("result").textContent=
win?"ربحت "+win+" نقطة!":"حظ أوفر في المرة القادمة!";
update();
}

function wheel(){
let bet=10;
if(money<bet){alert("رصيد غير كافٍ");return;}
money-=bet;
let prizes=[0,0,10,20,30,50,100];
let prize=prizes[Math.floor(Math.random()*prizes.length)];
money+=prize;
document.getElementById("wheelResult").textContent=
"نتيجتك: "+prize+" نقطة";
update();
}

function roulette(){
if(money<10){alert("رصيد غير كافٍ");return;}
money-=10;
let colors=["🔴","⚫","🟢"];
let c=colors[Math.floor(Math.random()*colors.length)];
document.getElementById("roulette").textContent=c;
if(c==="🔴")money+=20;
document.getElementById("rouletteResult").textContent=
c==="🔴"?"ربحت 20 نقطة!":"انتهت الجولة";
update();
}
</script>
</body>
</html>

