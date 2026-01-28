<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HNZIN</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial}
body{background:#050b18;height:100vh;overflow:hidden;color:#fff}
canvas{position:fixed;inset:0;z-index:0}

.card{
  position:relative;z-index:1;
  width:92%;max-width:360px;
  margin:8vh auto;
  background:#0a0f23;
  border-radius:22px;
  padding:16px;
  box-shadow:0 0 40px rgba(0,120,255,.45)
}

.header{display:flex;gap:12px;align-items:center;margin-bottom:10px}
.logo{
  width:48px;height:48px;border-radius:16px;
  background:linear-gradient(135deg,#0af,#0055ff);
  display:flex;align-items:center;justify-content:center;
  font-size:22px
}

.tabs{display:flex;gap:6px;margin-bottom:12px}
.tab{
  flex:1;text-align:center;padding:8px;
  border-radius:12px;background:#101a33;
  font-size:12px;opacity:.6;cursor:pointer
}
.tab.active{background:linear-gradient(135deg,#0af,#0055ff);opacity:1}

.content{display:none}
.content.active{display:block}

.option{
  display:flex;justify-content:space-between;align-items:center;
  padding:12px;background:rgba(255,255,255,.05);
  border-radius:14px;margin-bottom:10px;cursor:pointer
}

.switch{
  width:44px;height:24px;background:#1f2a44;
  border-radius:20px;position:relative
}
.switch::after{
  content:'';width:18px;height:18px;
  background:#555;border-radius:50%;
  position:absolute;top:3px;left:3px;transition:.3s
}
.switch.active{background:#0af}
.switch.active::after{left:23px;background:#fff}

.slider{background:rgba(255,255,255,.05);padding:10px;border-radius:14px}
.slider input{width:100%}

.user-box{text-align:center;padding:20px}
.user-logo{
  width:70px;height:70px;border-radius:22px;
  background:linear-gradient(135deg,#0af,#0055ff);
  display:flex;align-items:center;justify-content:center;
  font-size:30px;margin:0 auto 10px
}
.dot{width:10px;height:10px;background:#00ff6a;border-radius:50%;box-shadow:0 0 8px #00ff6a}

button{
  width:100%;padding:14px;border:none;border-radius:16px;
  background:linear-gradient(135deg,#0af,#0055ff);
  color:#fff;font-weight:bold;margin-top:12px
}
</style>
</head>

<body>
<canvas id="bg"></canvas>

<div class="card">
  <div class="header">
    <div class="logo">🎭</div>
    <div>
      <strong>HNZIN</strong><br>
      <small>Free Fire</small>
    </div>
  </div>

  <div class="tabs">
    <div class="tab active" onclick="openTab(0)">Painel</div>
    <div class="tab" onclick="openTab(1)">Extra</div>
    <div class="tab" onclick="openTab(2)">Usuário</div>
  </div>

  <div class="content active">
    <div class="option" onclick="toggle(this)">
      <span>Assistência Avançada</span><div class="switch"></div>
    </div>
    <div class="option" onclick="toggle(this)">
      <span>Precisão Inteligente</span><div class="switch"></div>
    </div>

    <div class="slider">
      <small>FOV: <span id="fov">50%</span></small>
      <input type="range" min="0" max="100" value="50" oninput="fov.innerText=this.value+'%'">
    </div>

    <button onclick="location.href='https://play.google.com/store/apps/details?id=com.dts.freefireth'">
      ABRIR NA PLAY STORE
    </button>
  </div>

  <div class="content">
    <div class="option" onclick="toggle(this)">
      <span>Otimização do Sistema</span><div class="switch"></div>
    </div>
    <div class="option" onclick="toggle(this)">
      <span>Prioridade de Alvos</span><div class="switch"></div>
    </div>
    <div class="option" onclick="toggle(this)">
      <span>Proteção Avançada</span><div class="switch"></div>
    </div>
  </div>

  <div class="content">
    <div class="user-box">
      <div class="user-logo">🥏</div>
      <strong>hnzin 🎭🥏</strong>
      <div style="margin-top:6px;display:flex;justify-content:center;gap:6px">
        <div class="dot"></div> Online
      </div>
    </div>
  </div>
</div>

<script>
function toggle(el){el.querySelector('.switch').classList.toggle('active')}
function openTab(i){
  document.querySelectorAll('.tab').forEach((t,x)=>t.classList.toggle('active',x===i))
  document.querySelectorAll('.content').forEach((c,x)=>c.classList.toggle('active',x===i))
}

/* FUNDO */
const c=document.getElementById('bg'),x=c.getContext('2d')
c.width=innerWidth;c.height=innerHeight
let p=Array.from({length:120},()=>({x:Math.random()*c.width,y:Math.random()*c.height,v:Math.random()*1.5+0.5}))
;(function d(){
  x.clearRect(0,0,c.width,c.height)
  x.fillStyle="#0af"
  p.forEach(e=>{x.fillRect(e.x,e.y,2,8);e.y+=e.v;if(e.y>c.height){e.y=0;e.x=Math.random()*c.width}})
  requestAnimationFrame(d)
})()
</script>
</body>
</html>
