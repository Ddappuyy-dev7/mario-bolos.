<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Mario Bolos</title>
<meta name="description" content="Mario Bolos - platformer 2D bergaya retro dengan 10 dunia, combo musuh, power-up, dan progres tersimpan. Main langsung di browser!">
<meta property="og:title" content="Mario Bolos">
<meta property="og:description" content="Platformer 2D retro: lompat, kumpulkan koin, kalahkan musuh beruntun, dan taklukkan 10 dunia!">
<meta property="og:type" content="website">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' fill='%235c94fc'/%3E%3Crect x='6' y='2' width='20' height='8' fill='%23e4000f'/%3E%3Crect x='4' y='10' width='24' height='14' fill='%23ffcf9e'/%3E%3Crect x='4' y='24' width='24' height='6' fill='%233355dd'/%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body {
    -webkit-font-smoothing: none;
    text-rendering: optimizeSpeed;
  }
  body {
    background: linear-gradient(#5c94fc, #a0d8ff);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    font-family: 'Press Start 2P', 'Courier New', monospace;
    overflow: hidden;
  }
  @keyframes titleBob {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-4px); }
  }
  @keyframes twinkle {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.4; }
  }
  #title {
    color: #ffd700;
    font-size: 24px;
    letter-spacing: 3px;
    margin-bottom: 12px;
    text-shadow: 4px 4px 0 #b02a00, -2px -2px 0 #000, 2px -2px 0 #000, -2px 2px 0 #000, 2px 2px 0 #000, 6px 6px 0 rgba(0,0,0,0.25);
    -webkit-text-stroke: 1.5px #000;
    animation: titleBob 1.6s ease-in-out infinite;
  }
  #title .spark { display: inline-block; animation: twinkle 1s steps(2) infinite; }
  #gameWrap { position: relative; }
  canvas {
    background: linear-gradient(#5c94fc, #a0d8ff);
    border: 6px solid #6b3f1d;
    border-radius: 6px;
    box-shadow: 0 0 0 4px #f0d090, 0 10px 30px rgba(0,0,0,0.4);
    image-rendering: pixelated;
    image-rendering: -moz-crisp-edges;
    image-rendering: crisp-edges;
  }
  .pixel-panel {
    background: rgba(10,10,20,0.55);
    border: 2px solid #000;
    box-shadow: 0 0 0 2px #fff, 0 0 0 4px #000, 3px 3px 0 rgba(0,0,0,0.35);
    clip-path: polygon(0 6px, 6px 6px, 6px 0, calc(100% - 6px) 0, calc(100% - 6px) 6px, 100% 6px, 100% calc(100% - 6px), calc(100% - 6px) calc(100% - 6px), calc(100% - 6px) 100%, 6px 100%, 6px calc(100% - 6px), 0 calc(100% - 6px));
  }
  #hud {
    position: absolute;
    top: 10px;
    left: 10px;
    right: 10px;
    display: flex;
    justify-content: space-between;
    align-items: stretch;
    color: #fff;
    font-size: 10px;
    text-shadow: 2px 2px 0 #000;
    letter-spacing: 0.5px;
    pointer-events: none;
  }
  #hudLeft, #hudRight {
    display: flex;
    align-items: center;
    gap: 14px;
    padding: 7px 12px;
  }
  .hud-label { color: #ffd700; margin-right: 4px; }
  #lives { display: inline-flex; gap: 3px; vertical-align: middle; }
  .heart { width: 15px; height: 15px; display: inline-block; }
  #powerIcon { font-size: 15px; min-width: 18px; display: inline-block; text-align: center; }
  #comboText {
    position: absolute;
    color: #fff700;
    font-size: 13px;
    text-shadow: 2px 2px 0 #000, 0 0 8px rgba(255,247,0,0.7);
    pointer-events: none;
    opacity: 0;
    white-space: nowrap;
  }
  #muteBtn, #pauseBtn {
    pointer-events: all;
    cursor: pointer;
    background: rgba(0,0,0,0.35);
    border: 2px solid #fff;
    border-radius: 4px;
    color: #fff;
    font-size: 13px;
    padding: 4px 7px;
    font-family: inherit;
  }
  #pauseOverlay {
    position: absolute;
    top: 0; left: 0; right: 0; bottom: 0;
    display: none;
    align-items: center;
    justify-content: center;
    background: rgba(5,5,15,0.6);
    z-index: 15;
    pointer-events: auto;
  }
  #pauseBox {
    text-align: center;
    color: #fff700;
    font-size: 16px;
    line-height: 2.4;
    text-shadow: 2px 2px 0 #000;
    background: rgba(10,10,20,0.75);
    padding: 20px 28px;
    border: 2px solid #000;
    box-shadow: 0 0 0 2px #ffd700, 0 0 0 4px #000;
  }
  #pauseBox button {
    display: block;
    margin: 10px auto 0;
    font-family: 'Press Start 2P', 'Courier New', monospace;
    font-size: 10px;
    padding: 10px 16px;
    background: #e4000f;
    color: #fff;
    border: 2px solid #000;
    box-shadow: 0 0 0 2px #fff, 3px 3px 0 rgba(0,0,0,0.4);
    cursor: pointer;
    pointer-events: auto;
    letter-spacing: 1px;
    touch-action: manipulation;
  }
  #pauseBox button:active { transform: translate(2px, 2px); box-shadow: 0 0 0 2px #fff; }
  #banner {
    position: absolute;
    top: 40%;
    left: 50%;
    transform: translate(-50%, -50%);
    color: #fff700;
    font-size: 13px;
    line-height: 2;
    text-align: center;
    text-shadow: 2px 2px 0 #000;
    display: none;
    pointer-events: none;
    background: rgba(10,10,20,0.7);
    padding: 18px 24px;
    border: 2px solid #000;
    box-shadow: 0 0 0 2px #ffd700, 0 0 0 4px #000;
  }
  #msg {
    position: absolute;
    top: 45%;
    left: 50%;
    transform: translate(-50%, -50%);
    color: #fff;
    font-size: 18px;
    text-align: center;
    text-shadow: 3px 3px 0 #000;
    display: none;
    pointer-events: none;
    background: rgba(10,10,20,0.75);
    padding: 22px 28px;
    border: 2px solid #000;
    box-shadow: 0 0 0 2px #ffd700, 0 0 0 4px #000, 6px 6px 0 rgba(0,0,0,0.35);
  }
  #msg .sub { font-size: 10px; margin-top: 16px; line-height: 2; color: #d7f0ff; }
  #msg button, #startScreen button {
    margin-top: 18px;
    font-family: 'Press Start 2P', 'Courier New', monospace;
    font-size: 11px;
    padding: 12px 18px;
    background: #e4000f;
    color: #fff;
    border: 2px solid #000;
    box-shadow: 0 0 0 2px #fff, 3px 3px 0 rgba(0,0,0,0.4);
    cursor: pointer;
    pointer-events: auto;
    letter-spacing: 1px;
    position: relative;
    z-index: 20;
    touch-action: manipulation;
    -webkit-tap-highlight-color: transparent;
    user-select: none;
  }
  #msg button:active, #startScreen button:active { transform: translate(2px, 2px); box-shadow: 0 0 0 2px #fff; }
  #startScreen {
    position: absolute;
    top: 0; left: 0; right: 0; bottom: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: #fff;
    background: rgba(10,10,25,0.55);
    z-index: 10;
    pointer-events: auto;
  }
  #startScreen h2 {
    font-size: 16px;
    color: #ffd700;
    text-shadow: 3px 3px 0 #000;
    margin-bottom: 20px;
    letter-spacing: 1px;
  }
  #startScreen .instructions {
    font-size: 9px;
    line-height: 2.1;
    text-shadow: 1px 1px 0 #000;
    background: rgba(0,0,0,0.4);
    border: 2px solid #000;
    box-shadow: 0 0 0 2px #fff;
    padding: 14px 20px;
    max-width: 520px;
  }
  .em { color: #ffd700; }
  #controls {
    margin-top: 14px;
    color: #fff;
    font-size: 9px;
    line-height: 2;
    text-align: center;
    text-shadow: 1px 1px 0 #000;
    letter-spacing: 0.5px;
  }
  #controls b { color: #ffd700; }
  #mobileBtns {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 800px;
    max-width: 95vw;
    margin-top: 14px;
  }
  #dpad { display: flex; gap: 10px; }
  #mobileBtns button {
    width: 70px;
    height: 60px;
    font-size: 22px;
    border-radius: 12px;
    border: none;
    border-bottom: 5px solid rgba(0,0,0,0.35);
    background: rgba(255,255,255,0.92);
    font-weight: bold;
    cursor: pointer;
    user-select: none;
    touch-action: manipulation;
    -webkit-tap-highlight-color: transparent;
    pointer-events: auto;
    position: relative;
    z-index: 20;
    transition: transform 0.05s, background 0.05s;
  }
  #mobileBtns button:active,
  #mobileBtns button.pressed {
    transform: translateY(3px);
    border-bottom-width: 2px;
    background: #ffd700;
  }
  #btnJump {
    width: 110px;
    font-size: 12px;
    font-family: 'Press Start 2P', 'Courier New', monospace;
    background: rgba(228,0,15,0.92) !important;
    color: #fff;
  }
  #btnJump:active, #btnJump.pressed {
    background: #ff5a5a !important;
  }
</style>
</head>
<body>
<div id="title"><span class="spark">★</span> MARIO BOLOS <span class="spark">★</span></div>
<div id="gameWrap">
  <canvas id="game" width="800" height="450"></canvas>
  <div id="hud">
    <div id="hudLeft" class="pixel-panel">
      <span><span class="hud-label">SKOR</span><span id="score">0</span></span>
      <span id="lives"></span>
      <span id="powerIcon"></span>
    </div>
    <div id="hudRight" class="pixel-panel">
      <span><span class="hud-label">WORLD</span><span id="worldLabel">1-1</span></span>
      <span><span class="hud-label">TOP</span><span id="highscore">0</span></span>
      <button id="pauseBtn">⏸</button>
      <button id="muteBtn">🔊</button>
    </div>
  </div>
  <div id="comboText"></div>
  <div id="banner"></div>
  <div id="pauseOverlay">
    <div id="pauseBox">
      <div>⏸ JEDA</div>
      <button id="resumeBtn">▶ LANJUT</button>
      <button id="pauseRestartBtn">↺ ULANGI</button>
    </div>
  </div>
  <div id="msg">
    <div id="msgText"></div>
    <div class="sub" id="msgSub"></div>
    <button id="msgBtn" onclick="resetGame()">MAIN LAGI</button>
  </div>
  <div id="startScreen">
    <h2>DUNIA JAMUR MENANTIMU!</h2>
    <div class="instructions">
      <b>← → / A D</b> GERAK &nbsp; <b>SPASI / ↑ / W</b> LOMPAT &nbsp; <b>P</b> JEDA &nbsp; <b>R</b> ULANGI<br>
      <span class="em">🍄 JAMUR</span> TAHAN 1 SERANGAN<br>
      <span class="em">⭐ BINTANG</span> KEBAL + CEPAT SEMENTARA<br>
      <span class="em">🟢 1-UP</span> NYAWA TAMBAHAN<br>
      HANCURKAN MUSUH BERUNTUN UNTUK <span class="em">COMBO!</span>
    </div>
    <button id="startBtn">▶ MULAI MAIN</button>
    <button id="continueBtn" style="display:none;">⏩ LANJUT DUNIA <span id="continueWorldNum"></span></button>
  </div>
</div>
<div id="controls">← → / A D GERAK &nbsp;|&nbsp; SPASI / ↑ / W LOMPAT &nbsp;|&nbsp; P JEDA<br><b>🍄</b> JAMUR: TAHAN 1 SERANGAN &nbsp; <b>⭐</b> BINTANG: KEBAL + CEPAT &nbsp; <b>🟢</b> 1-UP: NYAWA TAMBAHAN</div>
<div id="mobileBtns">
  <div id="dpad">
    <button id="btnLeft">◀</button>
    <button id="btnRight">▶</button>
  </div>
  <button id="btnJump">⤴ LOMPAT</button>
</div>

<script>
const canvas = document.getElementById('game');
let ctx = canvas.getContext('2d');
ctx.imageSmoothingEnabled = false;
const W = canvas.width, H = canvas.height;
const GRAVITY = 0.55;
const scoreEl = document.getElementById('score');
const livesEl = document.getElementById('lives');
const powerIconEl = document.getElementById('powerIcon');
const highscoreEl = document.getElementById('highscore');
const worldLabelEl = document.getElementById('worldLabel');
const msgEl = document.getElementById('msg');
const msgTextEl = document.getElementById('msgText');
const msgSubEl = document.getElementById('msgSub');
const bannerEl = document.getElementById('banner');
const muteBtn = document.getElementById('muteBtn');
const startScreenEl = document.getElementById('startScreen');
const startBtn = document.getElementById('startBtn');
const continueBtn = document.getElementById('continueBtn');
const continueWorldNumEl = document.getElementById('continueWorldNum');
const comboTextEl = document.getElementById('comboText');
const pauseBtn = document.getElementById('pauseBtn');
const pauseOverlay = document.getElementById('pauseOverlay');
const resumeBtn = document.getElementById('resumeBtn');
const pauseRestartBtn = document.getElementById('pauseRestartBtn');

// ---------- Pixel-art render buffer ----------
const PIXEL = 2;
const buffer = document.createElement('canvas');
buffer.width = W / PIXEL;
buffer.height = H / PIXEL;
const bctx = buffer.getContext('2d');
bctx.imageSmoothingEnabled = false;

// ---------- Sound ----------
let audioCtx = null;
let muted = false;
function ensureAudio() {
  if (!audioCtx) {
    try { audioCtx = new (window.AudioContext || window.webkitAudioContext)(); } catch (e) { return; }
  }
  if (audioCtx.state === 'suspended') audioCtx.resume();
}
function beep(freq, duration, type, vol, delay) {
  if (muted) return;
  ensureAudio();
  if (!audioCtx) return;
  type = type || 'square'; vol = vol == null ? 0.15 : vol; delay = delay || 0;
  const t0 = audioCtx.currentTime + delay;
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.type = type;
  osc.frequency.setValueAtTime(freq, t0);
  gain.gain.setValueAtTime(vol, t0);
  gain.gain.exponentialRampToValueAtTime(0.001, t0 + duration);
  osc.connect(gain); gain.connect(audioCtx.destination);
  osc.start(t0); osc.stop(t0 + duration);
}
function sfxJump() { beep(600, 0.1, 'square', 0.12); beep(950, 0.09, 'square', 0.08, 0.05); }
function sfxBounce() { beep(300, 0.08, 'square', 0.14); beep(750, 0.14, 'square', 0.12, 0.05); beep(1100, 0.1, 'square', 0.1, 0.11); }
function sfxCoin() { beep(1200, 0.07, 'square', 0.14); beep(1600, 0.11, 'square', 0.12, 0.06); }
function sfxStomp() { beep(180, 0.14, 'square', 0.18); }
function sfxCrumble() { beep(140, 0.18, 'triangle', 0.12); }
function sfxHit() { beep(220, 0.28, 'sawtooth', 0.18); beep(140, 0.28, 'sawtooth', 0.14, 0.1); }
function sfxPowerUp() { [400, 600, 800, 1000].forEach((f, i) => beep(f, 0.09, 'square', 0.13, i * 0.05)); }
function sfx1up() { [660, 880, 990, 1320].forEach((f, i) => beep(f, 0.1, 'triangle', 0.13, i * 0.06)); }
function sfxLevelComplete() { [523, 659, 784, 1047].forEach((f, i) => beep(f, 0.16, 'square', 0.14, i * 0.12)); }
function sfxWin() { [523, 659, 784, 1047, 1319].forEach((f, i) => beep(f, 0.2, 'square', 0.15, i * 0.13)); }
function sfxGameOver() { [400, 350, 300, 250, 180].forEach((f, i) => beep(f, 0.24, 'sawtooth', 0.14, i * 0.14)); }
function sfxCombo(n) { const base = 500 + n * 90; beep(base, 0.09, 'square', 0.15); beep(base * 1.5, 0.1, 'square', 0.12, 0.05); }

muteBtn.addEventListener('click', () => {
  muted = !muted;
  muteBtn.textContent = muted ? '🔇' : '🔊';
  if (!muted) ensureAudio();
});

startBtn.addEventListener('click', () => {
  ensureAudio();
  startScreenEl.style.display = 'none';
  gameState = 'playing';
});

continueBtn.addEventListener('click', () => {
  ensureAudio();
  startScreenEl.style.display = 'none';
  levelIndex = Math.min(savedProgress, LEVEL_BUILDERS.length - 1);
  level = buildLevel(levelIndex);
  player = makePlayer();
  camX = 0;
  camLookAhead = 0;
  coinsCollected = new Set();
  powerupsCollected = new Set();
  deadEnemies = new Set();
  updateHUD();
  gameState = 'playing';
});

let keys = {};
function isLeftKey() { return keys['ArrowLeft'] || keys['KeyA']; }
function isRightKey() { return keys['ArrowRight'] || keys['KeyD']; }
function isJumpKey() { return keys['Space'] || keys['ArrowUp'] || keys['KeyW']; }
document.addEventListener('keydown', e => {
  ensureAudio();
  keys[e.code] = true;
  if (['Space','ArrowUp','ArrowLeft','ArrowRight'].includes(e.code)) e.preventDefault();
  if (e.code === 'KeyP' || e.code === 'Escape') togglePause();
  if (e.code === 'KeyR' && (gameState === 'lose' || gameState === 'win')) resetGame();
});
document.addEventListener('keyup', e => keys[e.code] = false);

function togglePause() {
  if (gameState === 'playing') {
    gameState = 'paused';
    pauseOverlay.style.display = 'flex';
  } else if (gameState === 'paused') {
    gameState = 'playing';
    pauseOverlay.style.display = 'none';
  }
}
pauseBtn.addEventListener('click', () => { ensureAudio(); togglePause(); });
resumeBtn.addEventListener('click', () => { ensureAudio(); togglePause(); });
pauseRestartBtn.addEventListener('click', () => { pauseOverlay.style.display = 'none'; resetGame(); });

function bindHold(id, code) {
  const el = document.getElementById(id);
  const on = (e) => { e.preventDefault(); ensureAudio(); keys[code] = true; el.classList.add('pressed'); };
  const off = (e) => { e.preventDefault(); keys[code] = false; el.classList.remove('pressed'); };
  el.addEventListener('touchstart', on, {passive: false});
  el.addEventListener('touchend', off, {passive: false});
  el.addEventListener('touchcancel', off, {passive: false});
  el.addEventListener('mousedown', on);
  el.addEventListener('mouseup', off);
  el.addEventListener('mouseleave', off);
  el.addEventListener('contextmenu', e => e.preventDefault());
}
bindHold('btnLeft', 'ArrowLeft');
bindHold('btnRight', 'ArrowRight');
bindHold('btnJump', 'Space');

// ---------- High score ----------
let highScore = 0;
try {
  const saved = localStorage.getItem('sjb_highscore');
  if (saved) highScore = parseInt(saved, 10) || 0;
} catch (e) {}

function maybeSaveHighScore() {
  if (score > highScore) {
    highScore = score;
    try { localStorage.setItem('sjb_highscore', String(highScore)); } catch (e) {}
  }
  highscoreEl.textContent = highScore;
}

// ---------- Saved progress (continue from last world reached) ----------
let savedProgress = 0;
try {
  const savedP = localStorage.getItem('sjb_progress');
  if (savedP) savedProgress = parseInt(savedP, 10) || 0;
} catch (e) {}

function saveProgress(idx) {
  if (idx > savedProgress) {
    savedProgress = idx;
    try { localStorage.setItem('sjb_progress', String(savedProgress)); } catch (e) {}
  }
}

// ---------- Level data ----------
const groundY = H - 40;

function ground(x, w) { return {x, y: groundY, w, h: 40, type: 'ground'}; }
function float(x, y, w, h) { return {x, y: groundY - y, w, h: h || 20, type: 'float'}; }
// vertical movers only travel UPWARD from their base height (never dip toward/under the ground plane)
function moving(x, y, w, axis, range, speed, h) {
  return {x, y: groundY - y, w, h: h || 20, type: 'moving', axis, baseX: x, baseY: groundY - y, range, speed, phase: Math.random() * 10};
}
function bouncy(x, y, w) { return {x, y: groundY - y, w, h: 16, type: 'bouncy'}; }
function crumble(x, y, w, h) { return {x, y: groundY - y, w, h: h || 18, type: 'crumble', state: 'idle', timer: 0}; }
function ice(x, w) { return {x, y: groundY, w, h: 40, type: 'ice'}; }
function enemy(x, minX, maxX, dir, fly) { return {x, dir: dir || -1, minX, maxX, fly: fly || 0}; }
function mushroom(x, y) { return {x, y: groundY - y, kind: 'mushroom'}; }
function star(x, y) { return {x, y: groundY - y, kind: 'star'}; }
function oneup(x, y) { return {x, y: groundY - y, kind: '1up'}; }

function levelWorld1() {
  return {
    width: 3600,
    flagX: 3550,
    platforms: [
      ground(0, 500), ice(580, 300), ground(960, 400), ground(1440, 250),
      ground(1780, 500), ground(2380, 300), ground(2780, 820),
      float(300, 110, 100), float(700, 160, 100), crumble(1020, 140, 120),
      float(1300, 90, 100), float(1600, 160, 100), float(1850, 130, 120),
      crumble(2050, 200, 100), float(2450, 120, 120), bouncy(2620, 0, 40),
      float(2900, 150, 100), float(3150, 100, 140),
      moving(1180, 60, 90, 'x', 90, 0.03),
    ],
    coins: [
      {x: 330, y: groundY-150}, {x: 380, y: groundY-150},
      {x: 730, y: groundY-200}, {x: 1050, y: groundY-180}, {x: 1090, y: groundY-180},
      {x: 1330, y: groundY-130}, {x: 1630, y: groundY-200},
      {x: 1880, y: groundY-170}, {x: 1910, y: groundY-170},
      {x: 2080, y: groundY-240}, {x: 2480, y: groundY-160},
      {x: 2620, y: groundY-320},
      {x: 2820, y: groundY-80}, {x: 2860, y: groundY-80}, {x: 2900, y: groundY-80},
      {x: 2930, y: groundY-190}, {x: 3180, y: groundY-140}, {x: 3220, y: groundY-140},
    ],
    powerups: [
      mushroom(735, 176),
      star(2660, 300),
      oneup(3
