<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>네온 타이밍 러시 (모바일)</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
    html, body {
      width: 100%; height: 100%;
      background: #070913; color: #f8fafc;
      font-family: system-ui, -apple-system, sans-serif;
      overflow: hidden; touch-action: none; user-select: none;
    }
    canvas { display: block; width: 100vw; height: 100vh; }

    /* 상단 HUD */
    #hud {
      position: fixed; top: env(safe-area-inset-top, 12px); left: 12px; right: 12px;
      display: grid; grid-template-columns: 1fr auto auto; gap: 8px;
      pointer-events: none; z-index: 10;
    }
    .pill {
      background: rgba(15, 23, 42, 0.82);
      border: 1px solid rgba(148, 163, 184, 0.25);
      padding: 9px 12px; border-radius: 14px;
      font-weight: 800; font-size: 13px; white-space: nowrap;
      backdrop-filter: blur(8px);
    }

    /* 하단 엄지 패드 */
    #pad {
      position: fixed; left: 12px; right: 12px;
      bottom: calc(env(safe-area-inset-bottom, 12px) + 10px);
      display: grid; grid-template-columns: 1fr 1fr; gap: 12px;
      height: 112px; z-index: 12;
    }
    .hit-btn {
      border-radius: 22px;
      border: 2px solid rgba(255,255,255,0.22);
      background: linear-gradient(180deg, rgba(56,189,248,0.22), rgba(15,23,42,0.88));
      color: #fff; font-size: 20px; font-weight: 900;
      display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 4px;
      box-shadow: 0 10px 28px rgba(0,0,0,0.45);
      transition: transform 0.06s ease, background 0.06s ease;
    }
    .hit-btn.right {
      background: linear-gradient(180deg, rgba(244,114,182,0.24), rgba(15,23,42,0.88));
    }
    .hit-btn.pressed {
      transform: scale(0.95);
      border-color: #fff;
      filter: brightness(1.35);
    }
    .hit-sub { font-size: 11px; opacity: 0.78; font-weight: 700; }

    /* 상단 작은 모드/리셋 버튼 */
    #mini-bar {
      position: fixed; top: calc(env(safe-area-inset-top, 12px) + 54px); right: 12px;
      display: flex; gap: 6px; z-index: 15;
    }
    .mini-btn {
      padding: 6px 10px; border-radius: 10px; font-size: 12px; font-weight: 800;
      background: rgba(30,41,59,0.88); color: #e2e8f0; border: 1px solid #475569;
    }
    .mini-btn.active { background: #2563eb; border-color: #60a5fa; color: #fff; }

    #overlay {
      position: fixed; inset: 0; display: none;
      align-items: center; justify-content: center; flex-direction: column; gap: 14px;
      background: rgba(4, 6, 15, 0.88); z-index: 30; text-align: center; padding: 24px;
    }
    #overlay.open { display: flex; }
    #overlay h1 { font-size: 32px; }
    #overlay p { color: #cbd5e1; font-size: 15px; line-height: 1.5; }
    .start-btn {
      padding: 14px 28px; border-radius: 16px; border: none;
      background: #3b82f6; color: #fff; font-size: 17px; font-weight: 900;
    }
  </style>
</head>
<body>
  <canvas id="c"></canvas>

  <div id="hud">
    <div class="pill" id="score-pill">점수 0</div>
    <div class="pill" id="combo-pill">0 COMBO</div>
    <div class="pill" id="time-pill">60.0s</div>
  </div>

  <div id="mini-bar">
    <button class="mini-btn active" id="m-norm" onclick="setMode('normal')">보통</button>
    <button class="mini-btn" id="m-fast" onclick="setMode('insane')">미친</button>
    <button class="mini-btn" onclick="startGame()">리셋</button>
  </div>

  <div id="pad">
    <button class="hit-btn left" id="btn-left">
      <span>◀ LEFT</span>
      <span class="hit-sub">파랑/골드 노트</span>
    </button>
    <button class="hit-btn right" id="btn-right">
      <span>RIGHT ▶</span>
      <span class="hit-sub">핑크/골드 노트</span>
    </button>
  </div>

  <div id="overlay">
    <h1>타임 업!</h1>
    <p id="ov-desc"></p>
    <button class="start-btn" onclick="startGame()">한 판 더!</button>
  </div>

<script>
const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d');
function resize() {
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  canvas.width = innerWidth * dpr;
  canvas.height = innerHeight * dpr;
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
}
addEventListener('resize', resize);
resize();

let audioCtx;
function playTone(freq, type = 'sine', dur = 0.08, vol = 0.12) {
  try {
    audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type; osc.frequency.value = freq;
    gain.gain.setValueAtTime(vol, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
    osc.connect(gain); gain.connect(audioCtx.destination);
    osc.start(); osc.stop(audioCtx.currentTime + dur);
  } catch {}
}

function vibrate(ms) {
  if (navigator.vibrate) {
    try { navigator.vibrate(ms); } catch {}
  }
}

let mode = 'normal';
let best = Number(localStorage.getItem('neon_mobile_best') || 0);
let g;

function setMode(m) {
  mode = m;
  document.getElementById('m-norm').classList.toggle('active', m === 'normal');
  document.getElementById('m-fast').classList.toggle('active', m === 'insane');
  startGame();
}

function startGame() {
  g = {
    time: 60, score: 0, combo: 0, maxCombo: 0, fever: 0,
    notes: [], particles: [], popups: [],
    spawn: 0.25, shake: 0, ended: false,
    flash: { left: 0, right: 0 }
  };
  document.getElementById('overlay').classList.remove('open');
}
startGame();

function spawnNote() {
  const lane = Math.random() < 0.5 ? 'left' : 'right';
  const gold = Math.random() < 0.18;
  const speed = (mode === 'insane' ? 420 : 275) + Math.min(160, (60 - g.time) * 2.2);
  g.notes.push({ lane, gold, y: -30, speed });
}

function hitLane(lane) {
  if (g.ended) return;
  g.flash[lane] = 1;

  const h = innerHeight;
  const targetY = h - 185;

  let bestIdx = -1, bestDiff = Infinity;
  for (let i = 0; i < g.notes.length; i++) {
    const n = g.notes[i];
    const laneOk = n.lane === lane || n.gold;
    if (!laneOk) continue;
    const diff = Math.abs(n.y - targetY);
    if (diff < bestDiff) { bestDiff = diff; bestIdx = i; }
  }

  const x = lane === 'left' ? innerWidth * 0.27 : innerWidth * 0.73;

  if (bestIdx !== -1 && bestDiff <= 78) {
    const n = g.notes[bestIdx];
    g.notes.splice(bestIdx, 1);

    const perfect = bestDiff <= 28;
    const mult = 1 + Math.floor(g.combo / 10) + (g.fever >= 100 ? 1 : 0);
    const pts = (n.gold ? 350 : (perfect ? 150 : 80)) * mult;

    g.score += pts;
    g.combo++;
    g.maxCombo = Math.max(g.maxCombo, g.combo);
    g.fever = Math.min(100, g.fever + (perfect ? 18 : 10));
    g.shake = perfect ? 7 : 3;

    playTone(perfect ? 820 : 540, perfect ? 'triangle' : 'sine', 0.08, 0.13);
    vibrate(perfect ? 20 : 10);
    addPopup(x, targetY - 26, `${n.gold ? 'GOLD' : (perfect ? 'PERFECT' : 'GOOD')} +${pts}`, n.gold ? '#facc15' : '#38bdf8');
    spawnBurst(x, targetY, n.gold ? '#facc15' : (lane === 'left' ? '#38bdf8' : '#f472b6'), perfect ? 16 : 9);
  } else {
    g.combo = 0;
    g.fever = Math.max(0, g.fever - 18);
    g.shake = 5;
    playTone(150, 'sawtooth', 0.11, 0.08);
    vibrate(35);
    addPopup(x, targetY - 26, 'MISS', '#fb7185');
  }
}

function addPopup(x, y, text, color) {
  g.popups.push({ x, y, text, color, life: 0.6 });
}
function spawnBurst(x, y, color, n) {
  for (let i = 0; i < n; i++) {
    const a = (Math.PI * 2 * i) / n + Math.random() * 0.4;
    const s = 90 + Math.random() * 190;
    g.particles.push({ x, y, vx: Math.cos(a) * s, vy: Math.sin(a) * s, color, life: 0.4 });
  }
}

function bindBtn(id, lane) {
  const el = document.getElementById(id);
  el.addEventListener('pointerdown', e => {
    e.preventDefault();
    el.classList.add('pressed');
    hitLane(lane);
  });
  const release = () => el.classList.remove('pressed');
  el.addEventListener('pointerup', release);
  el.addEventListener('pointercancel', release);
  el.addEventListener('pointerleave', release);
}
bindBtn('btn-left', 'left');
bindBtn('btn-right', 'right');

addEventListener('keydown', e => {
  if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') hitLane('left');
  if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd' || e.code === 'Space') hitLane('right');
});

function update(dt) {
  if (g.ended) return;
  g.time = Math.max(0, g.time - dt);
  g.shake = Math.max(0, g.shake - dt * 26);
  g.flash.left = Math.max(0, g.flash.left - dt * 5);
  g.flash.right = Math.max(0, g.flash.right - dt * 5);
  if (g.fever >= 100) g.fever = Math.max(0, g.fever - dt * 15);

  g.spawn -= dt;
  if (g.spawn <= 0) {
    spawnNote();
    g.spawn = Math.max(0.24, (mode === 'insane' ? 0.42 : 0.62) - Math.random() * 0.16);
  }

  const targetY = innerHeight - 185;
  for (let i = g.notes.length - 1; i >= 0; i--) {
    const n = g.notes[i];
    n.y += n.speed * dt;
    if (n.y > targetY + 86) {
      g.notes.splice(i, 1);
      g.combo = 0;
      g.fever = Math.max(0, g.fever - 20);
      addPopup(n.lane === 'left' ? innerWidth * 0.27 : innerWidth * 0.73, targetY - 10, 'MISS', '#fb7185');
    }
  }

  for (let i = g.particles.length - 1; i >= 0; i--) {
    const p = g.particles[i];
    p.x += p.vx * dt; p.y += p.vy * dt; p.life -= dt;
    if (p.life <= 0) g.particles.splice(i, 1);
  }
  for (let i = g.popups.length - 1; i >= 0; i--) {
    const p = g.popups[i];
    p.y -= 55 * dt; p.life -= dt;
    if (p.life <= 0) g.popups.splice(i, 1);
  }

  const mult = 1 + Math.floor(g.combo / 10) + (g.fever >= 100 ? 1 : 0);
  document.getElementById('score-pill').textContent = `점수 ${g.score.toLocaleString()} · 최고 ${best.toLocaleString()}`;
  document.getElementById('combo-pill').textContent = `${g.combo} (x${mult})${g.fever >= 100 ? '🔥' : ''}`;
  document.getElementById('time-pill').textContent = `${g.time.toFixed(1)}s`;

  if (g.time <= 0) {
    g.ended = true;
    if (g.score > best) { best = g.score; localStorage.setItem('neon_mobile_best', String(best)); }
    document.getElementById('ov-desc').innerHTML =
      `최종 점수 <b>${g.score.toLocaleString()}</b>점<br>최대 콤보 ${g.maxCombo} · 최고 기록 ${best.toLocaleString()}점`;
    document.getElementById('overlay').classList.add('open');
  }
}

function draw() {
  const w = innerWidth, h = innerHeight;
  const targetY = h - 185;
  const lx = w * 0.27, rx = w * 0.73;

  ctx.fillStyle = g.fever >= 100 ? '#160b2c' : '#070913';
  ctx.fillRect(0, 0, w, h);

  ctx.save();
  ctx.translate((Math.random() - 0.5) * g.shake, (Math.random() - 0.5) * g.shake);

  // 레인 가이드
  ctx.strokeStyle = 'rgba(255,255,255,0.08)';
  ctx.lineWidth = 2;
  [lx, rx].forEach(x => {
    ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h - 125); ctx.stroke();
  });

  // 피버 바
  ctx.fillStyle = 'rgba(255,255,255,0.12)';
  ctx.fillRect(16, 102, w - 32, 8);
  ctx.fillStyle = g.fever >= 100 ? '#facc15' : '#38bdf8';
  ctx.fillRect(16, 102, (w - 32) * (g.fever / 100), 8);

  // 판정선
  ctx.strokeStyle = g.flash.left > 0 ? '#fff' : '#38bdf8';
  ctx.lineWidth = 4 + g.flash.left * 5;
  ctx.beginPath(); ctx.arc(lx, targetY, 34, 0, Math.PI * 2); ctx.stroke();

  ctx.strokeStyle = g.flash.right > 0 ? '#fff' : '#f472b6';
  ctx.lineWidth = 4 + g.flash.right * 5;
  ctx.beginPath(); ctx.arc(rx, targetY, 34, 0, Math.PI * 2); ctx.stroke();

  // 노트
  for (const n of g.notes) {
    const x = n.lane === 'left' ? lx : rx;
    ctx.fillStyle = n.gold ? '#facc15' : (n.lane === 'left' ? '#38bdf8' : '#f472b6');
    ctx.beginPath();
    ctx.roundRect(x - 42, n.y - 14, 84, 28, 12);
    ctx.fill();
  }

  // 파티클
  for (const p of g.particles) {
    ctx.globalAlpha = Math.max(0, p.life / 0.4);
    ctx.fillStyle = p.color;
    ctx.beginPath(); ctx.arc(p.x, p.y, 4.5, 0, Math.PI * 2); ctx.fill();
  }
  ctx.globalAlpha = 1;

  // 팝업
  ctx.textAlign = 'center';
  for (const p of g.popups) {
    ctx.globalAlpha = Math.min(1, p.life * 2);
    ctx.fillStyle = p.color;
    ctx.font = '900 16px system-ui, sans-serif';
    ctx.fillText(p.text, p.x, p.y);
  }
  ctx.globalAlpha = 1;

  ctx.restore();
}

let last = performance.now();
function loop(now) {
  const dt = Math.min(0.05, (now - last) / 1000);
  last = now;
  update(dt);
  draw();
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
</script>
</body>
</html>
