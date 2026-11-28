
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080b12">
<title>NEXUS FPS ULTRA</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080b12;color:#edf4ff;font-family:Arial,sans-serif}
header{padding:25px 20px;background:linear-gradient(135deg,#111a2c,#10101c);border-bottom:1px solid #26344b}
.logo{font-size:25px;font-weight:900;letter-spacing:2px}
.logo span{color:#00e5ff}
.sub{color:#8193a9;font-size:12px;margin-top:7px}
main{padding:18px;max-width:750px;margin:auto}
.card{background:#111927;border:1px solid #25364d;border-radius:16px;padding:18px;margin-bottom:15px}
.heading{font-size:13px;color:#8fa4bd;letter-spacing:1.5px;margin-bottom:15px}
.big{font-size:43px;font-weight:900;color:#00e5ff}
.small{font-size:12px;color:#899bb1}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
button,input{font:inherit}
button{background:#10283b;color:#00e5ff;border:1px solid #00a9c5;padding:12px;border-radius:10px;font-weight:bold}
button:active{background:#17435a}
input[type=range]{width:100%;accent-color:#00e5ff}
input[type=color]{width:100%;height:42px;background:none;border:0}
.crossbox{height:160px;background:#080d16;border:1px solid #26364a;border-radius:12px;display:grid;place-items:center;position:relative}
#cross{font-size:35px;color:#00ffae;text-shadow:0 0 12px currentColor}
.status{color:#00ffae;font-size:12px}
footer{text-align:center;color:#61748c;padding:25px;font-size:11px}
</style>
</head>
<body>
<header>
<div class="logo">NEXUS <span>FPS</span> ULTRA</div>
<div class="sub">GAMING PERFORMANCE DASHBOARD</div>
</header>
<main>
<div class="card">
<div class="heading">LIVE PERFORMANCE</div>
<div class="grid">
<div><div class="big" id="fps">--</div><div class="small">BROWSER FPS</div></div>
<div><div class="big" id="clock">--</div><div class="small">SESSION (SEC)</div></div>
</div>
<p class="status">● MONITORING ACTIVE</p>
</div>

<div class="grid">
<div class="card">
<div class="heading">DEVICE TEMP</div>
<div class="big" style="font-size:25px">N/A</div>
<div class="small">Not exposed by iOS browser</div>
</div>
<div class="card">
<div class="heading">DEVICE STATUS</div>
<div class="big" style="font-size:25px" id="battery">--</div>
<div class="small">Battery level</div>
</div>
</div>

<div class="card">
<div class="heading">CUSTOM CROSSHAIR</div>
<div class="crossbox"><div id="cross">+</div></div>
<br>
<div class="small">CROSSHAIR STYLE</div>
<div class="grid">
<button onclick="setCross('+')">PLUS</button>
<button onclick="setCross('⊙')">CIRCLE</button>
<button onclick="setCross('×')">X STYLE</button>
<button onclick="setCross('•')">DOT</button>
</div>
<br>
<div class="small">CROSSHAIR COLOR</div>
<input type="color" value="#00ffae" oninput="document.getElementById('cross').style.color=this.value">
<div class="small">CROSSHAIR SIZE</div>
<input type="range" min="15" max="65" value="35" oninput="document.getElementById('cross').style.fontSize=this.value+'px'">
</div>

<div class="card">
<div class="heading">GAMING TOOLS</div>
<button style="width:100%" onclick="startTest()">START FPS TEST</button>
<br><br>
<button style="width:100%" onclick="location.reload()">RESET DASHBOARD</button>
<p class="small">FPS testing measures this dashboard's browser rendering, not COD Mobile's actual FPS.</p>
</div>
</main>
<footer>NEXUS FPS ULTRA · MOBILE EDITION · 2026</footer>
<script>
let frames=0,last=performance.now(),elapsed=0;
function monitor(now){
frames++;
if(now-last>=1000){
document.getElementById('fps').textContent=Math.round(frames*1000/(now-last));
frames=0;last=now;
}
requestAnimationFrame(monitor);
}
requestAnimationFrame(monitor);
setInterval(()=>{
elapsed++;
document.getElementById('clock').textContent=elapsed;
},1000);
function setCross(value){
document.getElementById('cross').textContent=value;
}
async function startTest(){
elapsed=0;
alert('FPS monitoring is active!');
}
if(navigator.getBattery){
navigator.getBattery().then(b=>{
function update(){
document.getElementById('battery').textContent=Math.round(b.level*100)+'%';
}
update();b.addEventListener('levelchange',update);
});
}else{
document.getElementById('battery').textContent='N/A';
}
</script>
</body>
</html>

