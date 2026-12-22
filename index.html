<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
<title>Lightair Space Tag</title>
<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
<style>
  html, body { margin:0; height:100%; background:#000; overflow:hidden; font-family:system-ui, sans-serif; color:#fff; touch-action:none; user-select:none; -webkit-user-select:none; }
  .screen { position:fixed; inset:0; display:none; flex-direction:column; align-items:center; justify-content:center; gap:14px; background:#050818; z-index:20; text-align:center; padding:20px; box-sizing:border-box; }
  .screen.on { display:flex; }
  .btn { font-size:24px; font-weight:800; border:0; border-radius:14px; padding:18px 36px; color:#fff; background:#c22; box-shadow:0 0 18px #f44; }
  #cam { position:fixed; inset:0; width:100%; height:100%; object-fit:cover; transition:transform .25s, filter .25s; }
  #fx { position:fixed; inset:0; width:100%; height:100%; pointer-events:none; }
  #frame { position:fixed; inset:0; pointer-events:none; z-index:2; }
  #hitflash { position:fixed; inset:0; background:rgba(255,0,0,.55); opacity:0; pointer-events:none; z-index:15; transition:opacity .35s; }
  #hitflash.on { opacity:1; transition:none; }
  @keyframes shake {
    0% { transform:translate(0,0); } 15% { transform:translate(-14px,8px); } 30% { transform:translate(12px,-10px); }
    45% { transform:translate(-10px,-6px); } 60% { transform:translate(9px,9px); } 80% { transform:translate(-5px,3px); } 100% { transform:translate(0,0); }
  }
  body.shake #cam, body.shake #top, body.shake #who, body.shake #bars, body.shake .circle, body.shake #cross { animation:shake .5s; }
  #cross { position:fixed; left:50%; top:50%; width:70px; height:70px; margin:-35px 0 0 -35px; border:2px solid #0ff; border-radius:50%; pointer-events:none; box-shadow:0 0 12px #0ff; z-index:3; }
  #cross::before, #cross::after { content:''; position:absolute; background:#0ff; }
  #cross::before { left:50%; top:-12px; width:2px; height:94px; margin-left:-1px; }
  #cross::after { top:50%; left:-12px; height:2px; width:94px; margin-top:-1px; }
  #top { position:fixed; top:14px; left:0; right:0; display:flex; justify-content:center; align-items:center; gap:22px; font-weight:800; font-size:26px; text-shadow:0 0 6px #000; z-index:4; pointer-events:none; }
  #sr { color:#f55; } #sb { color:#59f; } #timer { font-size:32px; min-width:80px; text-align:center; }
  #who { position:fixed; top:56px; left:0; right:0; text-align:center; font-weight:700; font-size:16px; text-shadow:0 0 6px #000; z-index:4; pointer-events:none; }
  #msg { position:fixed; top:36%; width:100%; text-align:center; font-size:28px; font-weight:800; pointer-events:none; text-shadow:0 0 10px #000; z-index:4; }
  .circle { position:fixed; border:0; border-radius:50%; color:#fff; font-weight:800; z-index:6; touch-action:none; }
  #fire { right:18px; bottom:90px; width:92px; height:92px; font-size:20px; background:#c22; box-shadow:0 0 16px #f44; }
  #scope { right:30px; bottom:196px; width:66px; height:66px; background:#238; box-shadow:0 0 12px #48f; }
  #reload { left:18px; bottom:90px; width:76px; height:76px; background:#860; box-shadow:0 0 12px #fa4; }
  #night { left:26px; bottom:180px; width:60px; height:60px; background:#164; box-shadow:0 0 10px #4f8; }
  body.editing .circle { outline:3px dashed #ff0; }
  #edit { position:fixed; top:14px; right:10px; z-index:7; background:#333; color:#fff; border:1px solid #888; border-radius:8px; padding:6px 10px; font-size:13px; }
  #bars { position:fixed; left:14px; right:14px; bottom:12px; display:flex; flex-direction:column; gap:6px; z-index:4; pointer-events:none; }
  .bar { height:16px; border:1px solid #fff; background:#0007; border-radius:8px; overflow:hidden; position:relative; }
  .bar i { display:block; height:100%; }
  #hpf { background:#3f3; width:100%; } #enf { background:#4cf; width:100%; }
  .bar b { position:absolute; left:8px; top:-1px; font-size:12px; }
  #dead { background:#000c; font-size:34px; }
</style>
</head>
<body>

<div id="home" class="screen on">
  <h1>Lightair Space Tag</h1>
  <div>4 v 4 camera laser tag</div>
  <button class="btn" id="play">PLAY 4v4</button>
  <div id="err" style="color:#f66"></div>
</div>

<div id="lobby" class="screen">
  <h2 id="role">Connecting...</h2>
  <div>Your name: <b id="lname"></b></div>
  <div id="count" style="font-size:40px;font-weight:800">1 / 8</div>
  <button class="btn" id="startbtn" style="background:#1a7">START MATCH</button>
  <div>Any player can start. Up to 8 players.</div>
</div>

<div id="dead" class="screen"><div id="deadtxt"></div></div>
<div id="over" class="screen"><h2 id="winner"></h2><div id="board"></div><button class="btn" onclick="location.reload()">Play again</button></div>

<video id="cam" playsinline muted autoplay></video>
<canvas id="fx"></canvas>
<div id="frame"></div>
<div id="hitflash"></div>
<div id="cross"></div>
<div id="top"><span id="sr">RED 0</span><span id="timer">3:00</span><span id="sb">BLUE 0</span></div>
<div id="who"></div>
<div id="msg"></div>
<button id="edit">Edit layout</button>
<button class="circle" id="night">NV</button>
<button class="circle" id="reload">RELOAD</button>
<button class="circle" id="scope">2x</button>
<button class="circle" id="fire">FIRE</button>
<div id="bars">
  <div class="bar"><i id="hpf"></i><b>HEALTH <span id="hpn">100</span></b></div>
  <div class="bar"><i id="enf"></i><b>ENERGY <span id="ammo">15</span>/15</b></div>
</div>

<script>
const ROOM_ID = 'lightair-4v4-room-1';
const MAX_PLAYERS = 8, MATCH_SEC = 180, DAMAGE = 20, RESPAWN_MS = 5000;
const MAX_AMMO = 15, RELOAD_MS = 3000;
const NAMES = ['Comet','Nova','Orbit','Pulsar','Quasar','Nebula','Photon','Meteor','Galaxy','Cosmo','Astro','Zenith','Eclipse','Vortex','Lunar','Stellar'];

let ammo = MAX_AMMO, reloading = false, scoped = false, night = false, alive = false;
let myId = 0, myTeam = '', myName = '', isHost = false, peer = null, hostConn = null, editing = false;
const $ = id => document.getElementById(id);
const cam = $('cam'), fx = $('fx'), fctx = fx.getContext('2d');
const probe = document.createElement('canvas'), pctx = probe.getContext('2d', { willReadFrequently: true });
probe.width = 40; probe.height = 40;

let players = [];
let started = false, left = MATCH_SEC, clock = null;

function show(id) { document.querySelectorAll('.screen').forEach(s => s.classList.remove('on')); if (id) $(id).classList.add('on'); }
function msg(t, ms = 800) { $('msg').textContent = t; setTimeout(() => $('msg').textContent = '', ms); }
function resize() { fx.width = innerWidth; fx.height = innerHeight; }
addEventListener('resize', resize); resize();

const stars = Array.from({ length: 70 }, () => ({ x: Math.random(), y: Math.random(), s: Math.random() * 2 + .5, v: Math.random() * .0006 + .0002 }));
const beams = [];
(function loop() {
  fctx.clearRect(0, 0, fx.width, fx.height); fctx.fillStyle = '#fff8';
  for (const s of stars) { s.y += s.v; if (s.y > 1) s.y = 0; fctx.fillRect(s.x * fx.width, s.y * fx.height, s.s, s.s); }
  for (let i = beams.length - 1; i >= 0; i--) {
    const b = beams[i]; b.life--;
    fctx.strokeStyle = b.color; fctx.lineWidth = 4; fctx.globalAlpha = b.life / 12;
    fctx.beginPath(); fctx.moveTo(fx.width / 2, fx.height - 120); fctx.lineTo(fx.width / 2, fx.height / 2); fctx.stroke(); fctx.globalAlpha = 1;
    if (b.life <= 0) beams.splice(i, 1);
  }
  requestAnimationFrame(loop);
})();

// ---------- movable buttons ----------
const MOVABLE = ['fire', 'scope', 'reload', 'night'];
function loadLayout() {
  try {
    const saved = JSON.parse(localStorage.getItem('lightairLayout') || '{}');
    MOVABLE.forEach(id => {
      if (saved[id]) { const el = $(id); el.style.left = saved[id].x + 'px'; el.style.top = saved[id].y + 'px'; el.style.right = 'auto'; el.style.bottom = 'auto'; }
    });
  } catch (e) {}
}
function saveLayout() {
  const out = {};
  MOVABLE.forEach(id => { const r = $(id).getBoundingClientRect(); out[id] = { x: Math.round(r.left), y: Math.round(r.top) }; });
  localStorage.setItem('lightairLayout', JSON.stringify(out));
}
MOVABLE.forEach(id => {
  const el = $(id); let dx = 0, dy = 0, drag = false;
  el.addEventListener('pointerdown', e => {
    if (!editing) return;
    drag = true; const r = el.getBoundingClientRect(); dx = e.clientX - r.left; dy = e.clientY - r.top;
    el.setPointerCapture(e.pointerId); e.preventDefault(); e.stopPropagation();
  });
  el.addEventListener('pointermove', e => {
    if (!editing || !drag) return;
    const x = Math.max(0, Math.min(innerWidth - el.offsetWidth, e.clientX - dx));
    const y = Math.max(0, Math.min(innerHeight - el.offsetHeight, e.clientY - dy));
    el.style.left = x + 'px'; el.style.top = y + 'px'; el.style.right = 'auto'; el.style.bottom = 'auto';
  });
  el.addEventListener('pointerup', () => { if (drag) { drag = false; saveLayout(); } });
});
$('edit').onclick = () => {
  editing = !editing; document.body.classList.toggle('editing', editing);
  $('edit').textContent = editing ? 'Done' : 'Edit layout';
  if (editing) msg('Drag the buttons where you want them', 2000);
};
loadLayout();

// ---------- connecting ----------
$('play').onclick = async () => {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: { ideal: 'environment' } }, audio: false });
    cam.srcObject = stream; await cam.play();
  } catch (e) { $('err').textContent = 'Allow camera access and open this page over HTTPS.'; return; }
  myName = NAMES[Math.floor(Math.random() * NAMES.length)] + ' ' + (10 + Math.floor(Math.random() * 90));
  $('lname').textContent = myName;
  show('lobby');
  becomeHostOrJoin();
};

function becomeHostOrJoin() {
  peer = new Peer(ROOM_ID);
  peer.on('open', () => {
    isHost = true;
    $('role').textContent = 'You are the host';
    players.push({ id: 1, name: myName, conn: null, team: '', hp: 100, kills: 0, deaths: 0, hits: 0, dead: false });
    myId = 1; lobbyUpdate();
    peer.on('connection', conn => {
      conn.on('open', () => {
        if (started || players.length >= MAX_PLAYERS) { conn.send({ t: 'full' }); return setTimeout(() => conn.close(), 500); }
        const id = nextFreeId();
        players.push({ id, name: 'Player ' + id, conn, team: '', hp: 100, kills: 0, deaths: 0, hits: 0, dead: false });
        conn.send({ t: 'welcome', id });
        lobbyUpdate();
      });
      conn.on('data', d => hostGets(conn, d));
      conn.on('close', () => { if (!started) { players = players.filter(p => p.conn !== conn); lobbyUpdate(); } });
    });
  });
  peer.on('error', err => {
    if (err.type === 'unavailable-id') { peer.destroy(); joinAsPlayer(); }
    else $('role').textContent = 'Connection problem: ' + err.type;
  });
}
function nextFreeId() { for (let i = 1; i <= MAX_PLAYERS; i++) if (!players.find(p => p.id === i)) return i; }

function joinAsPlayer() {
  peer = new Peer();
  peer.on('open', () => {
    hostConn = peer.connect(ROOM_ID, { reliable: true });
    hostConn.on('data', handlePlayerMsg);
    hostConn.on('open', () => { $('role').textContent = 'Joined the match'; hostConn.send({ t: 'name', name: myName }); });
    hostConn.on('close', () => msg('Host left the match', 4000));
  });
  peer.on('error', err => { $('role').textContent = 'Connection problem: ' + err.type; });
}

// ---------- host logic ----------
function lobbyUpdate() {
  $('count').textContent = players.length + ' / ' + MAX_PLAYERS;
  sendAll({ t: 'count', n: players.length });
}
function sendAll(o) { players.forEach(p => { if (p.conn && p.conn.open) p.conn.send(o); }); }

function hostGets(conn, d) {
  const me = players.find(p => p.conn === conn);
  if (!me) return;
  if (d.t === 'name') me.name = String(d.name).slice(0, 14);
  if (d.t === 'start' && !started) hostStart();
  if (d.t === 'hit') applyHit(me);
}

function hostStart() {
  if (started) return; started = true;
  const shuffled = [...players].sort(() => Math.random() - 0.5);
  shuffled.forEach((p, i) => { p.team = i % 2 === 0 ? 'red' : 'blue'; });
  left = MATCH_SEC;
  players.forEach(p => { if (p.conn) p.conn.send({ t: 'start', id: p.id, team: p.team, name: p.name }); else beginMatch(p.id, p.team, p.name); });
  clock = setInterval(() => { left--; pushState(); if (left <= 0) endMatch(); }, 1000);
}

function scores() {
  const s = { red: 0, blue: 0 };
  players.forEach(p => { if (p.team) s[p.team] += p.kills; });
  return s;
}
function pushState() {
  const st = { t: 'state', left, score: scores(), players: players.map(p => ({ id: p.id, hp: p.hp })) };
  sendAll(st); updateState(st);
}

// a hit by the shooter lands on one living enemy player
function applyHit(shooter) {
  if (!started || !shooter || shooter.dead) return;
  const enemies = players.filter(p => p.team && p.team !== shooter.team && !p.dead);
  if (!enemies.length) return;
  const target = enemies[Math.floor(Math.random() * enemies.length)];
  shooter.hits++; target.hp -= DAMAGE;
  if (target.conn) target.conn.send({ t: 'gothit' }); else gotHit();
  if (target.hp <= 0) {
    target.hp = 0; target.dead = true; target.deaths++; shooter.kills++;
    const died = { t: 'died', by: shooter.name, respawn: RESPAWN_MS };
    if (target.conn) target.conn.send(died); else handlePlayerMsg(died);
    setTimeout(() => {
      target.hp = 100; target.dead = false;
      if (target.conn) target.conn.send({ t: 'respawn' }); else handlePlayerMsg({ t: 'respawn' });
      pushState();
    }, RESPAWN_MS);
  }
  pushState();
}

function endMatch() {
  clearInterval(clock);
  const s = scores();
  const winner = s.red === s.blue ? 'draw' : (s.red > s.blue ? 'red' : 'blue');
  const board = [...players].sort((a, b) => b.kills - a.kills || a.deaths - b.deaths)
    .map(p => ({ name: p.name, team: p.team, kills: p.kills, deaths: p.deaths, hits: p.hits }));
  const over = { t: 'over', winner, score: s, board };
  sendAll(over); showOver(over);
}

// ---------- player side ----------
function handlePlayerMsg(d) {
  if (d.t === 'gothit') gotHit();
  if (d.t === 'welcome') myId = d.id;
  if (d.t === 'count') $('count').textContent = d.n + ' / ' + MAX_PLAYERS;
  if (d.t === 'full') $('role').textContent = 'Match full or already started';
  if (d.t === 'start') beginMatch(d.id, d.team, d.name);
  if (d.t === 'state') updateState(d);
  if (d.t === 'died') {
    alive = false; show('dead'); let s = d.respawn / 1000;
    const set = () => $('deadtxt').textContent = 'Hit by ' + d.by + '. Respawn in ' + s;
    set(); const t = setInterval(() => { s--; set(); if (s <= 0) clearInterval(t); }, 1000);
  }
  if (d.t === 'respawn') { alive = true; show(null); }
  if (d.t === 'over') showOver(d);
}

$('startbtn').onclick = () => { if (isHost) hostStart(); else if (hostConn && hostConn.open) hostConn.send({ t: 'start' }); };

function beginMatch(id, team, name) {
  myId = id; myTeam = team; myName = name || myName; alive = true; show(null);
  const col = team === 'red' ? '#f33' : '#38f';
  $('frame').style.boxShadow = 'inset 0 0 0 14px ' + col + ', inset 0 0 60px 18px ' + col;
  $('who').innerHTML = myName + ' · <span style="color:' + col + '">' + team.toUpperCase() + ' TEAM</span>';
  msg('You are ' + myName + ', ' + team.toUpperCase() + ' team', 2500);
}

function gotHit() {
  const f = $('hitflash');
  f.classList.add('on');
  document.body.classList.remove('shake'); void document.body.offsetWidth; document.body.classList.add('shake');
  if (navigator.vibrate) navigator.vibrate([120, 40, 160]);
  setTimeout(() => { f.classList.remove('on'); document.body.classList.remove('shake'); }, 500);
}

function updateState(m) {
  $('sr').textContent = 'RED ' + m.score.red; $('sb').textContent = 'BLUE ' + m.score.blue;
  $('timer').textContent = Math.floor(m.left / 60) + ':' + String(m.left % 60).padStart(2, '0');
  const me = m.players.find(p => p.id === myId);
  if (me) { $('hpf').style.width = me.hp + '%'; $('hpn').textContent = me.hp; }
}

function showOver(m) {
  show('over');
  $('winner').textContent = m.winner === 'draw' ? 'Draw' : m.winner.toUpperCase() + ' team wins  ' + m.score.red + ' : ' + m.score.blue;
  $('board').innerHTML = m.board.map((p, i) => '<div>' + (i + 1) + '. ' + p.name + ' (' + p.team + ')  kills ' + p.kills + '  deaths ' + p.deaths + '  hits ' + p.hits + '</div>').join('');
}

// ---------- shooting: look for the enemy color under the crosshair ----------
function enemyColorUnderCrosshair() {
  const w = cam.videoWidth, h = cam.videoHeight; if (!w) return false;
  const zoom = scoped ? 2 : 1, size = Math.min(w, h) * 0.2 / zoom;
  pctx.drawImage(cam, (w - size) / 2, (h - size) / 2, size, size, 0, 0, 40, 40);
  const d = pctx.getImageData(0, 0, 40, 40).data;
  const enemy = myTeam === 'red' ? 'blue' : 'red';
  let match = 0, total = 0;
  for (let i = 0; i < d.length; i += 4) {
    const r = d[i], g = d[i + 1], b = d[i + 2]; total++;
    if (enemy === 'red' && r > 150 && r > g * 1.8 && r > b * 1.8) match++;
    if (enemy === 'blue' && b > 150 && b > r * 1.8 && b > g * 1.2) match++;
  }
  return match / total > 0.25;
}

function setEnergy() { $('enf').style.width = (ammo / MAX_AMMO * 100) + '%'; $('ammo').textContent = ammo; }

function fire() {
  if (editing || !alive || reloading) return;
  if (ammo <= 0) return reload();
  ammo--; setEnergy();
  beams.push({ life: 12, color: myTeam === 'red' ? '#f44' : '#48f' });
  if (navigator.vibrate) navigator.vibrate(30);
  if (enemyColorUnderCrosshair()) {
    if (isHost) applyHit(players.find(p => p.id === myId));
    else if (hostConn && hostConn.open) hostConn.send({ t: 'hit' });
  }
  if (ammo === 0) reload();
}

function reload() {
  if (editing || reloading || ammo === MAX_AMMO) return;
  reloading = true; msg('RELOADING...', RELOAD_MS);
  const start = Date.now(), from = ammo;
  const iv = setInterval(() => {
    const p = Math.min(1, (Date.now() - start) / RELOAD_MS);
    $('enf').style.width = ((from + (MAX_AMMO - from) * p) / MAX_AMMO * 100) + '%';
    if (p >= 1) { clearInterval(iv); ammo = MAX_AMMO; reloading = false; setEnergy(); }
  }, 50);
}

function applyView() {
  cam.style.transform = scoped ? 'scale(2)' : 'scale(1)';
  cam.style.filter = night ? 'brightness(2.2) contrast(1.2) sepia(1) hue-rotate(60deg) saturate(3)' : 'none';
}
$('scope').addEventListener('click', () => { if (!editing) { scoped = !scoped; applyView(); } });
$('night').addEventListener('click', () => { if (!editing) { night = !night; applyView(); } });
$('reload').addEventListener('click', reload);
$('fire').addEventListener('pointerdown', e => { if (editing) return; e.preventDefault(); fire(); });
</script>
</body>
</html>
