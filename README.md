<!doctype html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Ein geheimer Brief</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Aref+Ruqaa:wght@400;700&display=swap">
<style>
:root {
  --bg: #4e0c10;
  --bg-deep: #260406;
  --ink: #f8ece6;
  --ink-soft: #e7cfc7;
  --petal: #d4161c;
  --petal-hi: #ff4a3d;
  --lace: #f1e2dd;
  --gold: #e9c872;
  --font-display: "Aref Ruqaa", "Amiri", "Noto Naskh Arabic", serif;
  --font-body: "Amiri", "Noto Naskh Arabic", "Geeza Pro", serif;
  color-scheme: dark;
}
* { box-sizing: border-box; }
html { background: var(--bg-deep); }
body {
  margin: 0;
  min-height: 100%;
  background:
    radial-gradient(60rem 40rem at 20% 10%, rgba(150,30,30,.55), transparent 60%),
    radial-gradient(50rem 40rem at 90% 70%, rgba(120,15,20,.6), transparent 62%),
    radial-gradient(40rem 30rem at 40% 95%, rgba(90,10,14,.7), transparent 65%),
    var(--bg);
  color: var(--ink);
  font-family: var(--font-body);
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
  padding-block: 2.5rem 3rem;
  overflow-x: hidden;
  position: relative;
}
body::after {
  content: "";
  position: fixed;
  inset: 0;
  pointer-events: none;
  opacity: .22;
  mix-blend-mode: multiply;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='300' height='300'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='.012 .02' numOctaves='4' seed='7'/><feColorMatrix values='0 0 0 0 0.1  0 0 0 0 0  0 0 0 0 0  0 0 0 1.1 -.15'/></filter><rect width='300' height='300' filter='url(%23n)'/></svg>");
  background-size: 600px 600px;
}
.flora { position: absolute; pointer-events: none; z-index: 0; }
.flora svg { display: block; width: 100%; height: auto; overflow: visible; }
.flora.a { top: 1rem; left: -9%; width: clamp(7rem, 24vw, 15rem); }
.flora.b { top: 20rem; right: -10%; width: clamp(6rem, 20vw, 13rem); transform: rotate(40deg); }
.flora.c { bottom: 6rem; left: -8%; width: clamp(6rem, 19vw, 12rem); transform: rotate(-25deg); }
.flora.d { bottom: -1rem; right: -9%; width: clamp(7rem, 24vw, 15rem); transform: rotate(15deg); }
.dim { filter: brightness(.62) saturate(.95); }
.stage {
  position: relative;
  z-index: 1;
  max-width: 40rem;
  margin-inline: auto;
  display: grid;
  gap: 2.5rem;
  justify-items: center;
}
.env-wrap { width: 100%; display: grid; justify-items: center; gap: 1.25rem; }
.env {
  position: relative;
  width: min(100%, 34rem);
  aspect-ratio: 3 / 2;
  padding: 0;
  border: 0;
  background: none;
  cursor: pointer;
  perspective: 1400px;
  filter: drop-shadow(0 18px 28px rgba(0,0,0,.45));
  -webkit-tap-highlight-color: transparent;
}
.env:focus-visible { outline: 3px solid var(--gold); outline-offset: 6px; }
.env-back {
  position: absolute; inset: 0;
  background: linear-gradient(165deg, #cfa9a4, #ae817c);
}
.env-paper {
  position: absolute; left: 7%; right: 7%; top: 8%; bottom: 3%;
  background: linear-gradient(#fbf1e6, #f1e2d3);
  transition: transform .9s cubic-bezier(.3,.7,.2,1) .35s;
  display: grid; align-content: start; gap: .55rem; padding: 14% 12% 0;
}
.env-paper i { display: block; height: 2px; background: rgba(120,50,40,.25); border-radius: 2px; }
.env-paper i:nth-child(2) { width: 82%; }
.env-paper i:nth-child(3) { width: 64%; }
.env-front { position: absolute; inset: 0; z-index: 3; }
.env-front span { position: absolute; inset: 0; }
.env-front .l { background: linear-gradient(90deg, #e6d1cb, #d9bfb8); clip-path: polygon(0 0, 53% 56%, 0 100%); }
.env-front .r { background: linear-gradient(270deg, #e6d1cb, #d6bbb4); clip-path: polygon(100% 0, 47% 56%, 100% 100%); }
.env-front .b { background: linear-gradient(0deg, #f1e0da, #e3cbc4); clip-path: polygon(0 100%, 50% 47%, 100% 100%); }
.flap {
  position: absolute; left: 0; right: 0; top: 0; height: 64%;
  z-index: 4;
  transform-origin: top center;
  transition: transform .85s cubic-bezier(.4,.1,.2,1), z-index 0s .4s;
  clip-path: polygon(0 0, 100% 0, 50% 100%);
  background: linear-gradient(180deg, #f3e6e2, #dcc4be);
  backface-visibility: visible;
}
.flap svg { position: absolute; inset: 0; width: 100%; height: 100%; }
.seal {
  position: absolute; left: 50%; top: 61%; z-index: 6;
  width: 21%; aspect-ratio: 1;
  transform: translate(-50%, -50%);
  display: grid; place-items: center;
  border-radius: 50%;
  background: radial-gradient(circle at 35% 30%, #fff7f2, #e8d3cc 70%);
  box-shadow: 0 0 0 .35rem rgba(241,226,221,.55), 0 4px 10px rgba(0,0,0,.25);
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(1.3rem, 5.4vw, 2.1rem);
  color: #14070a;
  transition: opacity .35s, transform .5s;
}
.env.open .flap { transform: rotateX(180deg); z-index: 1; }
.env.open .seal { opacity: 0; transform: translate(-50%, -50%) scale(.6); }
.env.open .env-paper { transform: translateY(-16%); }
.hint { margin: 0; color: var(--ink-soft); font-size: 1.15rem; text-align: center; }
.music-btn {
  position: fixed;
  z-index: 20;
  bottom: calc(16px + env(safe-area-inset-bottom, 0px));
  left: max(16px, env(safe-area-inset-left, 0px));
  width: 3.25rem; height: 3.25rem;
  border-radius: 50%;
  border: 1px solid rgba(248,236,230,.45);
  background: rgba(38,4,6,.7);
  color: var(--ink);
  font-size: 1.4rem;
  cursor: pointer;
  display: grid; place-items: center;
}
.music-btn:focus-visible { outline: 3px solid var(--gold); outline-offset: 3px; }
.music-btn[aria-pressed="false"] { opacity: .65; }
.letter {
  width: 100%;
  padding: clamp(1.5rem, 5vw, 2.75rem);
  background: rgba(30,3,6,.58);
  border: 1px solid rgba(248,236,230,.14);
  box-shadow: 0 20px 50px rgba(0,0,0,.35);
  text-align: right;
}
.letter.show { animation: rise 1.1s cubic-bezier(.2,.7,.2,1) both; }
@keyframes rise { from { opacity: 0; transform: translateY(2rem); } to { opacity: 1; transform: none; } }
.letter h1 {
  margin: 0 0 1.4rem;
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(1.6rem, 5vw, 2.1rem);
  color: var(--gold);
  text-wrap: balance;
}
.letter p {
  margin: 0 0 1.35rem;
  font-size: clamp(1.15rem, 3.4vw, 1.4rem);
  line-height: 2.1;
  text-wrap: pretty;
}
@media (prefers-reduced-motion: reduce) {
  .flap, .seal, .env-paper { transition: none; }
  .letter.show { animation: none; }
}
[hidden]{display:none!important}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <radialGradient id="petal" cx="50%" cy="85%" r="95%">
      <stop offset="0" stop-color="#5e0610"/>
      <stop offset=".35" stop-color="#b8101a"/>
      <stop offset=".8" stop-color="#e0231f"/>
      <stop offset="1" stop-color="#ff4a3d"/>
    </radialGradient>
    <radialGradient id="throat" cx="50%" cy="50%" r="50%">
      <stop offset="0" stop-color="#3d0309"/>
      <stop offset="1" stop-color="#8a0a14" stop-opacity="0"/>
    </radialGradient>
    <symbol id="hib" viewBox="-110 -110 220 220">
      <g fill="url(#petal)" stroke="#7a0712" stroke-width="1.2" stroke-opacity=".6">
        <path id="pt" d="M0 0 C-50 -28 -62 -88 -6 -104 C6 -108 20 -106 30 -98 C60 -80 44 -30 0 0Z"/>
        <use href="#pt" transform="rotate(72)"/>
        <use href="#pt" transform="rotate(144)"/>
        <use href="#pt" transform="rotate(216)"/>
        <use href="#pt" transform="rotate(288)"/>
      </g>
      <g stroke="#7a0712" stroke-opacity=".35" stroke-width="1" fill="none">
        <path d="M0 0 L-12 -70"/><path d="M0 0 L30 -66"/><path d="M0 0 L66 8"/><path d="M0 0 L20 70"/><path d="M0 0 L-62 28"/>
      </g>
      <circle r="30" fill="url(#throat)"/>
      <path d="M0 0 C6 -22 14 -40 30 -58" stroke="#c6141e" stroke-width="3.5" fill="none" stroke-linecap="round"/>
      <g fill="#f0b840">
        <circle cx="30" cy="-58" r="4"/><circle cx="23" cy="-52" r="3.2"/><circle cx="35" cy="-50" r="3.2"/><circle cx="27" cy="-44" r="2.8"/>
      </g>
    </symbol>
  </defs>
</svg>

<div class="flora a" aria-hidden="true"><svg viewBox="-110 -110 220 220"><use href="#hib"/></svg></div>
<div class="flora b dim" aria-hidden="true"><svg viewBox="-110 -110 220 220"><use href="#hib"/></svg></div>
<div class="flora c" aria-hidden="true"><svg viewBox="-110 -110 220 220"><use href="#hib"/></svg></div>
<div class="flora d dim" aria-hidden="true"><svg viewBox="-110 -110 220 220"><use href="#hib"/></svg></div>

<main class="stage" lang="ar" dir="rtl">
  <section class="env-wrap">
    <button class="env" id="env" type="button" aria-expanded="false" aria-controls="letter" aria-label="اضغط لفتح الظرف">
      <span class="env-back"></span>
      <span class="env-paper" aria-hidden="true"><i></i><i></i><i></i></span>
      <span class="env-front" aria-hidden="true"><span class="l"></span><span class="r"></span><span class="b"></span></span>
      <span class="flap" aria-hidden="true">
        <svg viewBox="0 0 300 192" preserveAspectRatio="none">
          <g fill="none" stroke="#ffffff" stroke-opacity=".85" stroke-width="2.2" stroke-linecap="round">
            <path d="M8 6 C40 40 70 52 105 70"/>
            <path d="M292 6 C260 40 230 52 195 70"/>
            <path d="M22 8 C36 24 52 30 64 30"/>
            <path d="M278 8 C264 24 248 30 236 30"/>
            <path d="M110 76 C124 98 140 110 150 128 C160 110 176 98 190 76"/>
          </g>
          <g fill="#ffffff" fill-opacity=".8">
            <ellipse cx="36" cy="22" rx="9" ry="4.5" transform="rotate(40 36 22)"/>
            <ellipse cx="60" cy="38" rx="9" ry="4.5" transform="rotate(30 60 38)"/>
            <ellipse cx="86" cy="54" rx="9" ry="4.5" transform="rotate(28 86 54)"/>
            <ellipse cx="264" cy="22" rx="9" ry="4.5" transform="rotate(-40 264 22)"/>
            <ellipse cx="240" cy="38" rx="9" ry="4.5" transform="rotate(-30 240 38)"/>
            <ellipse cx="214" cy="54" rx="9" ry="4.5" transform="rotate(-28 214 54)"/>
            <circle cx="120" cy="92" r="5"/><circle cx="180" cy="92" r="5"/><circle cx="150" cy="118" r="5"/>
          </g>
        </svg>
      </span>
      <span class="seal" aria-hidden="true">سري</span>
    </button>
    <p class="hint" id="hint">اضغط على الظرف لفتح الرسالة</p>
  </section>

  <article class="letter" id="letter" hidden>
    <h1>حبيبي عبودي</h1>
    <p>أريدك تعرف شغلة، إنت مو مجرد شخص بحياتي، إنت الإنسان اللي صار إله مكانة خاصة بقلبي، واللي أتمنى أشوفه وياي بكل أيامي الجاية. أحبك بكل تفاصيلك، بحضورك، بكلامك، وحتى بالأشياء الصغيرة اللي يمكن إنت ما تنتبه إلها، بس بالنسبة إلي تعني هواية.</p>
    <p>يمكن مرات ما أعرف أعبّر عن كل اللي بداخلي، ويمكن أزعل أو أعاتبك، بس صدقني كل هذا لأنك تعنيلي، ولأن علاقتنا غالية على قلبي. أنا ما أريد من الدنيا غير أشوفك مرتاح وسعيد، وأكون الشخص اللي تلجأ إله من تتعب، واللي يوقف وياك بكل ظروفك.</p>
    <p>أتمنى الله يجمعنا بالحلال، ويكتب إلنا نصيب حلو، ونعيش الأيام اللي نحلم بيها سوا. أتمنى يجي يوم أكون بيه زوجتك، وأفتخر بيك وبوجودك بحياتي، ونبني بيت مليان حب وراحة وحنان.</p>
    <p>أحبك يا عبدالله، وأتمنى تبقى إنت اختياري اليوم وباچر وكل العمر. الله لا يحرمني منك، ويحفظك إلي، ويجعل كل خطوة نخطوها تقرّبنا من بعض أكثر.</p>
  </article>
</main>

<audio id="song" src="musik.mp3" loop preload="auto"></audio>
<button class="music-btn" id="musicBtn" type="button" aria-pressed="true" aria-label="Musik an oder aus" hidden>♪</button>

<script>
(function () {
  var env = document.getElementById('env');
  var letter = document.getElementById('letter');
  var hint = document.getElementById('hint');
  var song = document.getElementById('song');
  var musicBtn = document.getElementById('musicBtn');
  musicBtn.addEventListener('click', function () {
    var on = musicBtn.getAttribute('aria-pressed') === 'true';
    if (on) { song.pause(); } else { try { song.play().catch(function () {}); } catch (e) {} }
    musicBtn.setAttribute('aria-pressed', on ? 'false' : 'true');
  });
  var reduce = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  env.addEventListener('click', function () {
    if (env.classList.contains('open')) return;
    env.classList.add('open');
    env.setAttribute('aria-expanded', 'true');
    hint.hidden = true;
    try {
      song.volume = 0.6;
      var p = song.play();
      if (p && p.catch) p.catch(function () {});
    } catch (e) {}
    musicBtn.hidden = false;
    setTimeout(function () {
      letter.hidden = false;
      letter.classList.add('show');
      try { letter.scrollIntoView({ behavior: reduce ? 'auto' : 'smooth', block: 'start' }); } catch (e) {}
    }, reduce ? 0 : 900);
  });
})();
</script>
</body>
</html>
