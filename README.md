# index.html
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Roynex Mintt – King Admin Panel</title>

<!-- FONT & ICONS -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">

<style>
/* ================= ROOT THEME ================= */
:root{
--bg:#0f0518;
--card:#1a103c;
--gold:#d4af37;
--gold2:#f9d976;
--text:#e0e0e0;
--border:#3d2c5e;
}

*{box-sizing:border-box}
body{
margin:0;
font-family:Segoe UI, sans-serif;
background:radial-gradient(circle at top,#2b1551,#0f0518);
color:var(--text);
overflow-x:hidden;
}

/* ================= BACKGROUND PARTICLES ================= */
#particles{position:fixed;inset:0;z-index:-1}
.particle{
position:absolute;width:6px;height:6px;
background:radial-gradient(circle,var(--gold2),transparent);
animation:float 6s linear infinite;opacity:.6
}
@keyframes float{
from{transform:translateY(100vh)}
to{transform:translateY(-10vh)}
}

/* ================= LOGIN ================= */
#login-section{
height:100vh;display:flex;justify-content:center;align-items:center
}
.login-box{
background:rgba(26,16,60,.85);
padding:40px;border-radius:15px;
text-align:center;width:90%;max-width:400px;
border:1px solid var(--border);
backdrop-filter:blur(12px);
animation:boxFloat 6s infinite ease-in-out
}
@keyframes boxFloat{50%{transform:translateY(-10px)}}

.animated-logo{
font-size:70px;color:var(--gold);
animation:bounce 2s infinite
}
@keyframes bounce{
50%{transform:translateY(-20px) scale(1.1);color:#fff;
text-shadow:0 0 30px var(--gold2)}
}

input{
width:100%;padding:12px;margin:10px 0;
background:#08030f;color:#fff;
border:1px solid var(--border);border-radius:5px
}

.btn{
width:100%;padding:12px;margin-top:10px;
background:linear-gradient(135deg,#b88a2d,var(--gold2));
border:none;font-weight:bold;cursor:pointer;
border-radius:5px;position:relative;overflow:hidden
}
.btn:active::after{
content:'';position:absolute;width:200px;height:200px;
background:rgba(255,255,255,.4);border-radius:50%;
left:50%;top:50%;transform:translate(-50%,-50%);
animation:ripple .6s
}
@keyframes ripple{to{opacity:0}}

/* ================= ADMIN ================= */
.hidden{display:none}
.container{max-width:1100px;margin:auto;padding:20px}

header{
display:flex;justify-content:space-between;align-items:center;
border-bottom:1px solid var(--border);padding-bottom:10px
}
.king-badge{
margin-left:10px;padding:4px 10px;
border:1px solid gold;border-radius:20px;
font-size:12px;color:gold;
animation:pulse 1.5s infinite alternate
}
@keyframes pulse{to{box-shadow:0 0 20px gold}}

.grid-container{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(160px,1fr));
gap:20px;margin-top:30px
}

.grid-item{
background:rgba(26,16,60,.85);
padding:25px;border-radius:15px;
text-align:center;cursor:pointer;
border:1px solid transparent;
backdrop-filter:blur(14px);
transform-style:preserve-3d;
animation:cardIn .8s ease forwards;
opacity:0
}
@keyframes cardIn{to{opacity:1;transform:none}}

.grid-item:hover{
transform:translateY(-14px) scale(1.08);
border:2px solid gold;
box-shadow:0 0 60px rgba(212,175,55,.8)
}

.grid-item i{
font-size:30px;color:gold;margin-bottom:10px;
transition:.4s
}
.grid-item:hover i{
transform:scale(1.3) rotate(-5deg);
filter:drop-shadow(0 0 10px gold)
}

/* ================= SERVICE SECTION ================= */
.service-card{
background:rgba(26,16,60,.9);
padding:25px;border-radius:15px;
border:1px solid var(--border);
animation:sectionOpen .7s ease forwards
}
@keyframes sectionOpen{
from{opacity:0;transform:scale(.9) translateY(30px)}
to{opacity:1}
}

.service-card h3{
color:gold;
animation:royalGlow 2s infinite alternate
}
@keyframes royalGlow{
to{text-shadow:0 0 30px var(--gold2)}
}

/* ================= KING INTRO ================= */
#kingIntro{
position:fixed;inset:0;
background:radial-gradient(circle,#2b1551,#0f0518);
display:flex;flex-direction:column;
align-items:center;justify-content:center;
z-index:9999;animation:introOut 1s ease 2.5s forwards
}
.crown{font-size:90px;animation:drop 1.5s}
@keyframes drop{from{transform:translateY(-120px);opacity:0}}
@keyframes introOut{to{opacity:0;visibility:hidden}}
</style>
</head>

<body>

<!-- PARTICLES -->
<div id="particles"></div>

<!-- KING INTRO -->
<div id="kingIntro">
<div class="crown">👑</div>
<h1 style="color:gold;letter-spacing:6px">WELCOME KING</h1>
</div>

<!-- LOGIN -->
<section id="login-section">
<div class="login-box">
<i class="fas fa-trident animated-logo"></i>
<h2 style="color:gold">ROYNEX MINTT</h2>
<input id="username" placeholder="admin">
<input id="password" type="password" placeholder="1234">
<button class="btn" onclick="login()">LOGIN</button>
</div>
</section>

<!-- ADMIN -->
<div id="main" class="container hidden">
<header>
<h2 style="color:gold">ROYNEX PANEL <span class="king-badge">KING</span></h2>
<button class="btn" onclick="logout()">LOGOUT</button>
</header>

<div class="grid-container">
<div class="grid-item" onclick="openSec('smm')"><i class="fas fa-thumbs-up"></i>SMM</div>
<div class="grid-item" onclick="openSec('apps')"><i class="fas fa-mobile"></i>Apps</div>
<div class="grid-item" onclick="openSec('reviews')"><i class="fas fa-star"></i>Reviews</div>
<div class="grid-item" onclick="openSec('marketing')"><i class="fas fa-bullhorn"></i>Marketing</div>
</div>

<div id="smm" class="service-card hidden"><h3>SMM Panel</h3></div>
<div id="apps" class="service-card hidden"><h3>Paid Apps</h3></div>
<div id="reviews" class="service-card hidden"><h3>Google Reviews</h3></div>
<div id="marketing" class="service-card hidden"><h3>Digital Marketing</h3></div>
</div>

<!-- AUDIO -->
<audio id="clickSound" src="https://assets.mixkit.co/active_storage/sfx/2568/2568-preview.mp3"></audio>

<script>
/* LOGIN */
function login(){
if(username.value==="admin" && password.value==="1234"){
login-section.classList.add("hidden");
main.classList.remove("hidden");
}else alert("Use admin / 1234");
}
function logout(){location.reload()}

/* SECTIONS */
function openSec(id){
document.querySelectorAll('.service-card').forEach(s=>s.classList.add('hidden'));
document.getElementById(id).classList.remove('hidden');
document.getElementById('clickSound').play();
}

/* PARTICLES */
for(let i=0;i<35;i++){
let p=document.createElement('div');
p.className='particle';
p.style.left=Math.random()*100+'%';
p.style.animationDuration=4+Math.random()*6+'s';
particles.appendChild(p);
}

/* CURSOR TRAIL */
document.addEventListener('mousemove',e=>{
let d=document.createElement('div');
d.style.cssText=`position:fixed;width:10px;height:10px;
background:radial-gradient(circle,${getComputedStyle(document.documentElement).getPropertyValue('--gold2')},transparent);
left:${e.clientX}px;top:${e.clientY}px;border-radius:50%;
pointer-events:none;animation:fade .8s forwards`;
document.body.appendChild(d);
setTimeout(()=>d.remove(),800);
});
</script>

</body>
</html>
