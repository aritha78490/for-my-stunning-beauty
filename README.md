<title>Sorry, Senuuuu</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Caveat:wght@600&family=Figtree:wght@400;500;600&family=Young+Serif&display=swap">
<style>
/* Layout: one calm night-sky column. Hero, sealed letter, star constellation, promises, forgiveness question. Boldness lives in the stars; everything else stays quiet. */
:root {
  --night: #140f24;
  --night-2: #211a3a;
  --ink: #f6eef7;
  --muted: #b9a9c9;
  --rose: #ff8fab;
  --glow: #ffd29a;
  --lilac: #b8a1ff;
  --line: rgba(246, 238, 247, 0.14);
  --font-display: "Young Serif", Georgia, "Times New Roman", serif;
  --font-body: "Figtree", system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-hand: "Caveat", "Segoe Script", cursive;
  color-scheme: dark;
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background: radial-gradient(120% 80% at 50% 0%, var(--night-2) 0%, var(--night) 62%) fixed, var(--night);
  color: var(--ink);
  font-family: var(--font-body);
  font-size: 1.0625rem;
  line-height: 1.6;
  padding-block: 0;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
}
#sky { position: fixed; inset: 0; width: 100%; height: 100%; pointer-events: none; z-index: 0; }
#confetti { position: fixed; inset: 0; width: 100%; height: 100%; pointer-events: none; z-index: 5; }
main { position: relative; z-index: 1; max-width: 34rem; margin: 0 auto; display: flex; flex-direction: column; gap: 4.5rem; padding-block: 3.5rem 5rem; }
section { min-width: 0; display: flex; flex-direction: column; gap: 1.25rem; }
h1, h2 { font-family: var(--font-display); font-weight: 400; margin: 0; text-wrap: balance; line-height: 1.12; }
h1 { font-size: clamp(2.6rem, 11vw, 3.8rem); }
h2 { font-size: clamp(1.6rem, 6vw, 2rem); }
p { margin: 0; }
.eyebrow { font-size: 0.78rem; letter-spacing: 0.16em; text-transform: uppercase; color: var(--muted); font-weight: 600; }
.lede { color: var(--muted); max-width: 30rem; }

button { font: inherit; color: inherit; cursor: pointer; }
:focus-visible { outline: 3px solid var(--glow); outline-offset: 3px; }
.btn {
  min-height: 3rem; padding: 0.7rem 1.4rem; border-radius: 999px; border: 1px solid var(--line);
  background: transparent; font-weight: 600; transition: transform .15s ease, background .15s ease;
}
.btn:hover { transform: translateY(-1px); background: rgba(255,255,255,0.06); }
.btn-primary { background: var(--rose); color: #2a0f1c; border-color: var(--rose); }
.btn-primary:hover { background: #ffa3bb; }

/* Hero */
.hero { gap: 1.4rem; padding-top: 1.5rem; }
.hero .btn { align-self: flex-start; }

/* Letter */
.letter-wrap { display: grid; grid-template-rows: 0fr; transition: grid-template-rows .6s ease; }
.letter-wrap.open { grid-template-rows: 1fr; }
.letter-inner { overflow: hidden; min-height: 0; }
.letter {
  margin-top: 0.25rem; padding: 1.6rem 1.4rem 1.4rem; border-radius: 6px 6px 18px 18px;
  background: linear-gradient(180deg, rgba(255,255,255,0.07), rgba(255,255,255,0.03));
  border: 1px solid var(--line); display: flex; flex-direction: column; gap: 1rem;
}
.letter p { max-width: 62ch; }
.sign { font-family: var(--font-hand); font-size: 2rem; color: var(--rose); line-height: 1; }
.seal { display: flex; align-items: center; gap: 0.9rem; }
.seal-btn { min-width: 3.5rem; min-height: 3.5rem; border-radius: 50%; border: 0; background: var(--rose); color: #2a0f1c; font-size: 1.5rem; box-shadow: 0 0 0 6px rgba(255,143,171,0.16); }
.seal-btn[aria-expanded="true"] { background: transparent; color: var(--rose); box-shadow: 0 0 0 1px var(--rose); }

/* Constellation */
.sky-box { position: relative; width: 100%; max-width: 100%; aspect-ratio: 4 / 3; border-radius: 18px; border: 1px solid var(--line); background: rgba(10,7,20,0.45); }
.sky-box svg { position: absolute; inset: 0; width: 100%; height: 100%; }
.sky-box line { stroke: var(--glow); stroke-width: 1.2; stroke-linecap: round; opacity: 0; transition: opacity .6s ease; }
.sky-box line.on { opacity: 0.7; }
.star {
  position: absolute; width: 2.75rem; height: 2.75rem; transform: translate(-50%, -50%);
  border: 0; border-radius: 50%; background: transparent; color: var(--lilac); font-size: 1.7rem; line-height: 1;
  display: grid; place-items: center; animation: pulse 2.8s ease-in-out infinite;
}
.star:nth-of-type(2n) { animation-delay: .7s; }
.star:nth-of-type(3n) { animation-delay: 1.4s; }
.star.found { color: var(--glow); text-shadow: 0 0 16px var(--glow), 0 0 4px var(--glow); animation: none; }
@keyframes pulse { 0%, 100% { opacity: .55; transform: translate(-50%, -50%) scale(.92); } 50% { opacity: 1; transform: translate(-50%, -50%) scale(1.08); } }
.reason { min-height: 4.2rem; padding: 1rem 1.1rem; border-radius: 14px; background: rgba(255,255,255,0.05); border: 1px solid var(--line); }
.count { color: var(--muted); font-size: 0.92rem; font-variant-numeric: tabular-nums; }

/* Promises */
.promises { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; }
.promises li { display: flex; gap: 0.9rem; align-items: baseline; padding: 1rem 0; border-top: 1px solid var(--line); }
.promises li:last-child { border-bottom: 1px solid var(--line); }
.promises .heart { color: var(--rose); flex: none; }

/* Question */
.ask { align-items: flex-start; }
.arena { position: relative; width: 100%; min-height: 9rem; display: flex; flex-wrap: wrap; gap: 0.9rem; align-items: flex-start; align-content: flex-start; }
#no { transition: transform .22s ease, opacity .3s ease; touch-action: manipulation; }
#no.gone { opacity: 0; pointer-events: none; }
.answer { min-height: 1.5rem; font-family: var(--font-display); font-size: 1.35rem; color: var(--glow); text-wrap: balance; }
.small { color: var(--muted); font-size: 0.95rem; }

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  .star { animation: none; opacity: 1; }
  .letter-wrap { transition: none; }
}
</style>

<canvas id="sky" aria-hidden="true"></canvas>
<canvas id="confetti" aria-hidden="true"></canvas>
<audio id="song" src="song.mp3" preload="auto"></audio>

<main>
  <section class="hero">
    <p class="eyebrow">12:30 a.m. and I can't sleep</p>
    <h1>Babe, I'm sorry.</h1>
    <p class="lede">I made you something instead of just sending another text. Give it a minute. It's all true.</p>
    <button class="btn btn-primary" type="button" id="start">Start here</button>
  </section>

  <section id="letter-section" aria-labelledby="letter-title">
    <p class="eyebrow">First</p>
    <h2 id="letter-title">A letter, no excuses</h2>
    <div class="seal">
      <button class="seal-btn" id="seal" type="button" aria-expanded="false" aria-controls="letter" aria-label="Open the letter">♥</button>
      <span class="small" id="seal-hint">Tap the heart to open it</span>
    </div>
    <div class="letter-wrap" id="letter-wrap">
      <div class="letter-inner">
        <article class="letter" id="letter">
          <p>Senuuuu,</p>
          <p>I hurt you, and I hate that. I'm not going to explain it away or turn it around on you. You were right to be upset, and you didn't deserve to feel the way you did.</p>
          <p>I've been going over it all night. I understand why it landed the way it did, and I want to actually change it, not just say sorry and hope it blows over.</p>
          <p>You matter more to me than being right. Take whatever time you need. When you want to talk, I'll be there, and I'll listen first.</p>
          <p class="sign">yours</p>
        </article>
      </div>
    </div>
  </section>

  <section aria-labelledby="stars-title">
    <p class="eyebrow">Next</p>
    <h2 id="stars-title">Six things I'm lucky to have</h2>
    <p class="lede">Tap each star.</p>
    <div class="sky-box" id="skybox">
      <svg viewBox="0 0 100 75" preserveAspectRatio="none" aria-hidden="true" id="lines"></svg>
    </div>
    <p class="count" id="count" aria-live="polite">0 of 6 found</p>
    <p class="reason" id="reason" aria-live="polite">Your reasons show up here.</p>
  </section>

  <section aria-labelledby="promise-title">
    <p class="eyebrow">Then</p>
    <h2 id="promise-title">What I'll do from here</h2>
    <ul class="promises">
      <li><span class="heart" aria-hidden="true">♥</span><span>Listen first, before I explain myself.</span></li>
      <li><span class="heart" aria-hidden="true">♥</span><span>Say sorry for the real thing, not only for the argument.</span></li>
      <li><span class="heart" aria-hidden="true">♥</span><span>Check in on you without waiting to be asked.</span></li>
    </ul>
  </section>

  <section class="ask" aria-labelledby="ask-title">
    <p class="eyebrow">Last</p>
    <h2 id="ask-title">Can you forgive me?</h2>
    <div class="arena" id="arena">
      <button class="btn btn-primary" type="button" id="yes">Yes, come here</button>
      <button class="btn" type="button" id="no">No</button>
    </div>
    <p class="answer" id="answer" aria-live="polite"></p>
    <button class="btn" type="button" id="time">I need a little more time</button>
    <p class="small">That one is allowed too. No pressure at all.</p>
  </section>
</main>

<script>
(function () {
  var reduce = window.matchMedia && window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  /* Edit these to make the page more personal */
  var reasons = [
    "You make plain days feel like something.",
    "I'm completely myself around you.",
    "You make me want to be better, not just look better.",
    "Your laugh fixes my bad moods, even the stubborn ones.",
    "You put up with me on my worst days.",
    "I'd choose you again, every single time."
  ];
  var spots = [[12,64],[28,26],[47,54],[62,22],[80,46],[88,76]];

  /* Background stars */
  var sky = document.getElementById("sky"), sctx = sky.getContext("2d"), stars = [];
  function sizeSky() {
    var dpr = Math.min(window.devicePixelRatio || 1, 2);
    sky.width = innerWidth * dpr; sky.height = innerHeight * dpr;
    sctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    stars = [];
    for (var i = 0; i < 90; i++) stars.push({ x: Math.random() * innerWidth, y: Math.random() * innerHeight, r: Math.random() * 1.3 + 0.3, p: Math.random() * 6.28 });
    drawSky(0);
  }
  function drawSky(t) {
    sctx.clearRect(0, 0, innerWidth, innerHeight);
    for (var i = 0; i < stars.length; i++) {
      var s = stars[i], a = reduce ? 0.6 : 0.35 + 0.35 * Math.sin(t / 1100 + s.p);
      sctx.globalAlpha = a; sctx.fillStyle = "#f6eef7";
      sctx.beginPath(); sctx.arc(s.x, s.y, s.r, 0, 6.283); sctx.fill();
    }
    sctx.globalAlpha = 1;
  }
  function loop(t) { drawSky(t); requestAnimationFrame(loop); }
  sizeSky(); addEventListener("resize", sizeSky);
  if (!reduce) requestAnimationFrame(loop);

  /* Start button */
  var song = document.getElementById("song");
  var START_AT = 53, fadeTimer = null;
  function fadeIn() {
    clearInterval(fadeTimer); song.volume = 0;
    fadeTimer = setInterval(function () {
      song.volume = Math.min(1, song.volume + 0.1);
      if (song.volume >= 1) clearInterval(fadeTimer);
    }, 150);
  }
  function startSong() {
    var p;
    if (song.readyState >= 1) {
      try { song.currentTime = START_AT; } catch (e) {}
      p = song.play();
    } else {
      p = song.play();
      song.addEventListener("loadedmetadata", function () { try { song.currentTime = START_AT; } catch (e) {} }, { once: true });
    }
    fadeIn();
    if (p && p.catch) p.catch(function () {});
  }
  song.addEventListener("ended", function () {
    try { song.currentTime = START_AT; } catch (e) {}
    song.play().catch(function () {});
  });
  document.getElementById("start").addEventListener("click", function () {
    startSong();
    document.getElementById("letter-section").scrollIntoView({ behavior: reduce ? "auto" : "smooth", block: "start" });
  });

  /* Letter */
  var seal = document.getElementById("seal"), wrap = document.getElementById("letter-wrap"), hint = document.getElementById("seal-hint");
  seal.addEventListener("click", function () {
    var open = wrap.classList.toggle("open");
    seal.setAttribute("aria-expanded", open ? "true" : "false");
    seal.setAttribute("aria-label", open ? "Close the letter" : "Open the letter");
    hint.textContent = open ? "Tap again to close it" : "Tap the heart to open it";
  });

  /* Constellation */
  var box = document.getElementById("skybox"), linesSvg = document.getElementById("lines");
  var found = [], countEl = document.getElementById("count"), reasonEl = document.getElementById("reason");
  var segs = [], NS = "http://www.w3.org/2000/svg";
  for (var i = 0; i < spots.length - 1; i++) {
    var l = document.createElementNS(NS, "line");
    l.setAttribute("x1", spots[i][0]); l.setAttribute("y1", spots[i][1] * 0.75);
    l.setAttribute("x2", spots[i + 1][0]); l.setAttribute("y2", spots[i + 1][1] * 0.75);
    linesSvg.appendChild(l); segs.push(l);
  }
  spots.forEach(function (p, idx) {
    var b = document.createElement("button");
    b.type = "button"; b.className = "star"; b.textContent = "★";
    b.style.left = p[0] + "%"; b.style.top = p[1] + "%";
    b.setAttribute("aria-label", "Star " + (idx + 1) + " of " + spots.length);
    b.addEventListener("click", function () {
      b.classList.add("found"); found[idx] = true;
      reasonEl.textContent = reasons[idx];
      var n = found.filter(Boolean).length;
      countEl.textContent = n + " of " + spots.length + " found";
      for (var k = 0; k < segs.length; k++) if (found[k] && found[k + 1]) segs[k].classList.add("on");
      if (n === spots.length) countEl.textContent = "All six. And there are more.";
    });
    box.appendChild(b);
  });

  /* Confetti hearts */
  var cv = document.getElementById("confetti"), cctx = cv.getContext("2d"), bits = [], running = false;
  function sizeC() { var d = Math.min(devicePixelRatio || 1, 2); cv.width = innerWidth * d; cv.height = innerHeight * d; cctx.setTransform(d, 0, 0, d, 0, 0); }
  sizeC(); addEventListener("resize", sizeC);
  function burst() {
    if (reduce) return;
    var colors = ["#ff8fab", "#ffd29a", "#b8a1ff", "#f6eef7"];
    for (var i = 0; i < 70; i++) bits.push({ x: innerWidth / 2, y: innerHeight * 0.6, vx: (Math.random() - 0.5) * 11, vy: -Math.random() * 12 - 3, s: Math.random() * 18 + 12, c: colors[i % 4], life: 0, rot: Math.random() * 6 });
    if (!running) { running = true; requestAnimationFrame(tick); }
  }
  function tick() {
    cctx.clearRect(0, 0, innerWidth, innerHeight);
    bits = bits.filter(function (b) { return b.life < 130 && b.y < innerHeight + 40; });
    bits.forEach(function (b) {
      b.life++; b.vy += 0.28; b.x += b.vx; b.y += b.vy; b.rot += 0.05;
      cctx.save(); cctx.translate(b.x, b.y); cctx.rotate(Math.sin(b.rot) * 0.5);
      cctx.globalAlpha = Math.max(0, 1 - b.life / 130); cctx.fillStyle = b.c; cctx.font = b.s + "px sans-serif"; cctx.textAlign = "center";
      cctx.fillText("♥", 0, 0); cctx.restore();
    });
    if (bits.length) requestAnimationFrame(tick); else { running = false; cctx.clearRect(0, 0, innerWidth, innerHeight); }
  }

  /* Forgiveness */
  var yes = document.getElementById("yes"), no = document.getElementById("no"), ans = document.getElementById("answer"), arena = document.getElementById("arena");
  var dodges = 0, lines = ["Nice try.", "Still no.", "You're fast.", "Okay, that one's broken."];
  function dodge(e) {
    if (e) e.preventDefault();
    dodges++;
    if (dodges > 5) { no.classList.add("gone"); no.disabled = true; ans.textContent = "The 'No' button has left. Only good options remain."; return; }
    var w = arena.clientWidth - no.offsetWidth, h = 70;
    var x = (Math.random() - 0.5) * 2 * Math.max(0, w * 0.5), y = (Math.random() * h);
    no.style.transform = "translate(" + Math.round(x) + "px," + Math.round(y) + "px) scale(" + (1 - dodges * 0.1) + ")";
    ans.textContent = lines[Math.min(dodges - 1, lines.length - 1)];
  }
  no.addEventListener("pointerenter", dodge);
  no.addEventListener("pointerdown", dodge);
  no.addEventListener("click", dodge);
  yes.addEventListener("click", function () {
    ans.textContent = "Thank you, babe. I owe you a long hug and whatever you want to eat.";
    no.classList.add("gone"); no.disabled = true;
    burst();
  });
  document.getElementById("time").addEventListener("click", function () {
    ans.textContent = "Take all the time you need. I'll be right here when you're ready.";
  });
})();
</script>
