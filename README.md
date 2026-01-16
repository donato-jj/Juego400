<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Visa Virtual</title>

<style>
:root{
  --w:340px;
  --h:215px;
  --r:18px;
  --bg:radial-gradient(circle at top left,#2a2a2a,#0b0b0b 70%);
  --gold:linear-gradient(135deg,#cfae60,#f7e29b,#9e7b32);
  --shadow:0 30px 60px rgba(0,0,0,.6);
  --txt:#f5f5f5;
  --muted:#b3b3b3;
}

*{box-sizing:border-box;font-family:Segoe UI,Roboto,Helvetica,Arial,sans-serif;}

body{
  margin:0;
  min-height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  background:#050505;
}

.scene{perspective:1200px;}

.card{
  width:var(--w);
  height:var(--h);
  position:relative;
  transform-style:preserve-3d;
  transition:transform .9s cubic-bezier(.4,.2,.2,1);
}

.card.flip{transform:rotateY(180deg);}

.face{
  position:absolute;
  inset:0;
  border-radius:var(--r);
  background:var(--bg);
  box-shadow:var(--shadow);
  backface-visibility:hidden;
  color:var(--txt);
  overflow:hidden;
}

/* Micro textura */
.face::after{
  content:"";
  position:absolute;
  inset:0;
  background:
    linear-gradient(120deg,rgba(255,255,255,.08),transparent 60%),
    repeating-linear-gradient(45deg,
      rgba(255,255,255,.02),
      rgba(255,255,255,.02) 1px,
      transparent 1px,
      transparent 3px);
  pointer-events:none;
}

/* FRONT */
.front{padding:20px;}

.chip{
  width:48px;height:36px;border-radius:6px;
  background:linear-gradient(135deg,#dadada,#9e9e9e);
  box-shadow:inset 0 0 0 1px rgba(0,0,0,.35);
}

.nfc{
  position:absolute;top:22px;right:20px;
  animation:pulse 2s infinite;
  opacity:.9;
}

@keyframes pulse{
  0%,100%{opacity:.5}
  50%{opacity:1}
}

.number{
  margin-top:26px;
  font-size:1.15rem;
  letter-spacing:2px;
  text-shadow:0 1px 0 rgba(255,255,255,.25);
}

.meta{
  margin-top:18px;
  display:flex;
  justify-content:space-between;
  font-size:.7rem;
  color:var(--muted);
}

.meta span{
  display:block;
  font-size:.9rem;
  color:var(--txt);
  letter-spacing:.6px;
}

.visa{
  position:absolute;
  bottom:18px;right:20px;
  font-size:1.9rem;font-weight:700;
  background:var(--gold);
  -webkit-background-clip:text;
  -webkit-text-fill-color:transparent;
}

/* BACK */
.back{
  transform:rotateY(180deg);
  padding:18px;
}

.mag{
  height:40px;
  background:#000;
  border-radius:4px;
  margin-bottom:18px;
}

.legal{
  font-size:.7rem;
  color:var(--muted);
  line-height:1.4;
}

/* Fade */
.scene{animation:fade .8s ease forwards;}
@keyframes fade{from{opacity:0;transform:translateY(10px)}to{opacity:1}}

@media(max-width:420px){
  :root{--w:300px;--h:190px;}
}
</style>
</head>

<body>

<div class="scene">
  <div class="card" id="card">
    <!-- FRONT -->
    <div class="face front">
      <div class="chip"></div>

      <svg class="nfc" width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="1.6">
        <path d="M5 12a7 7 0 0 1 7-7"/>
        <path d="M5 12a11 11 0 0 1 11-11"/>
        <path d="M5 12a3 3 0 0 1 3-3"/>
      </svg>

      <div class="number" id="num"></div>

      <div class="meta">
        <div>CARDHOLDER<span id="name"></span></div>
        <div>EXP<span id="exp"></span></div>
      </div>

      <div class="visa">VISA</div>
    </div>

    <!-- BACK -->
    <div class="face back">
      <div class="mag"></div>
      <div class="legal">
        Tarjeta emitida por entidad financiera autorizada.
        Uso exclusivo del titular. Protección PCI DSS.
      </div>
    </div>
  </div>
</div>

<script>
const data = {
  cardholder:"DONATO CONTURLA",
  number:"4539 •••• •••• 8845",
  expiry:"08/29"
};

document.getElementById("name").textContent = data.cardholder;
document.getElementById("num").textContent = data.number;
document.getElementById("exp").textContent = data.expiry;

// Flip tap / click
document.getElementById("card").addEventListener("click",()=>{
  document.getElementById("card").classList.toggle("flip");
});
</script>

</body>
</html>
