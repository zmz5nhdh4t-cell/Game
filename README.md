# Game
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover" />
<title>Energy Rescue: School Edition</title>
<meta name="description" content="Top-down mobile-friendly energy conservation game. Drag to move, tap to interact, buy upgrades." />
<style>
  :root{
    --bg:#eefaf8; --card:#ffffff; --accent:#1be0c9; --accent-2:#7ef57a;
    --dark:#083034; --muted:#55646a;
    --ui-size:16px;
    font-family:Inter,system-ui,-apple-system,'Segoe UI',Roboto,Arial;
  }
  html,body{height:100%;margin:0;background:linear-gradient(180deg,#f5fffb,#eefaf8);color:var(--dark)-webkit-font-smoothing:antialiased}
  .wrap{max-width:900px;margin:12px auto;padding:12px}
  header{display:flex;align-items:center;gap:12px;margin-bottom:8px}
  .mark{width:46px;height:46px;border-radius:8px;background:linear-gradient(135deg,var(--accent),var(--accent-2));display:grid;place-items:center;color:#022; font-weight:900}
  h1{font-size:18px;margin:0}
  .small{font-size:13px;color:var(--muted)}
  .card{background:var(--card);border-radius:12px;padding:10px;box-shadow:0 10px 30px rgba(5,20,18,0.06)}
  #gameWrap{position:relative;border-radius:12px;overflow:hidden;margin-top:10px}
  canvas{display:block;width:100%;height:auto;touch-action:none;background:linear-gradient(180deg,#f8fffb,#e9fff6)}
  .ui-top{position:absolute;left:12px;top:12px;display:flex;gap:8px;align-items:center}
  .meter{backdrop-filter: blur(4px);background:rgba(255,255,255,0.7);padding:8px;border-radius:8px;box-shadow:0 8px 20px rgba(2,10,12,0.06);display:flex;gap:8px;align-items:center}
  .meter .bar{width:120px;height:12px;background:#f0f6f5;border-radius:8px;overflow:hidden;border:1px solid rgba(8,48,52,0.04)}
  .meter .fill{height:100%;background:linear-gradient(90deg,var(--accent),var(--accent-2));width:10%}
  .ui-right{position:absolute;right:12px;top:12px;display:flex;flex-direction:column;gap:8px}
  .btn {padding:10px 12px;border-radius:10px;background:linear-gradient(90deg,var(--accent),#26d7b2);color:white;font-weight:700;border:0;box-shadow:0 8px 18px rgba(15,40,35,0.08)}
  .btn-soft{background:rgba(255,255,255,0.9);color:var(--dark);border:1px solid rgba(8,48,52,0.06)}
  .hud-bottom{position:absolute;left:12px;right:12px;bottom:12px;display:flex;justify-content:space-between;gap:8px;align-items:center}
  .hud-card{background:rgba(255,255,255,0.9);padding:8px;border-radius:10px;box-shadow:0 8px 20px rgba(2,10,12,0.06);display:flex;gap:8px;align-items:center}
  .big {font-weight:800;font-size:16px}
  .overlay-interact{position:absolute;display:none;left:50%;top:50%;transform:translate(-50%,-50%);z-index:40}
  .interact-btn{padding:14px 18px;border-radius:12px;background:linear-gradient(90deg,var(--accent),var(--accent-2));color:white;font-weight:900;border:0;box-shadow:0 12px 40px rgba(27,224,201,0.16)}
  .panel{margin-top:10px;padding:10px;border-radius:10px;background:#fff;border:1px solid rgba(8,48,52,0.03)}
  /* responsive sizing */
  @media (max-width:520px){
    .mark{width:40px;height:40px}
    h1{font-size:16px}
    .btn{padding:8px 10px}
  }
  /* simple tooltip for glowing device indicator */
  .glow-dot{width:14px;height:14px;border-radius:50%;background:linear-gradient(90deg,var(--accent),var(--accent-2));box-shadow:0 8px 18px rgba(27,224,201,0.12)}
</style>
</head>
<body>
  <main class="wrap">
    <header>
      <div class="mark">K</div>
      <div>
        <h1>Energy Rescue: School Edition</h1>
        <div class="small">Top-down mobile game — drag to move, tap to interact. Pixel character selected.</div>
      </div>
    </header>

    <section class="card">
      <div id="gameWrap">
        <canvas id="game" width="720" height="440" aria-label="Energy Rescue game"></canvas>

        <div class="ui-top">
          <div class="meter" title="Energy Drain">
            <div style="font-size:12px;font-weight:700;color:#093">Energy</div>
            <div class="bar"><div class="fill" id="drainFill" style="width:10%"></div></div>
            <div id="energyVal" class="small">10%</div>
          </div>
        </div>

        <div class="ui-right">
          <button class="btn" id="openUpgrades">Upgrades</button>
          <button class="btn btn-soft" id="resetBtn">Restart</button>
        </div>

        <div class="hud-bottom">
          <div class="hud-card"><div class="big" id="points">0</div><div class="small">Energy Points</div></div>
          <div class="hud-card" id="nearHint"><div class="small">Nearby:</div><strong style="margin-left:8px" id="nearName">—</strong></div>
        </div>

        <div class="overlay-interact" id="interactBox" aria-hidden="true">
          <button class="interact-btn" id="interactBtn">Turn Off</button>
        </div>
      </div>

      <div class="panel" id="instructions">
        <div style="display:flex;justify-content:space-between;gap:12px;align-items:center">
          <div>
            <div style="font-weight:800">How to play</div>
            <div class="small">Drag your finger (or click & drag) to move. When you approach a glowing device, tap "Turn Off" to save energy. Visit the Faculty Room to buy upgrades.</div>
          </div>
          <div style="text-align:right">
            <div class="small">Character: <strong>Pixel Student</strong></div>
            <div class="small">Designed for phone & iPad</div>
          </div>
        </div>
      </div>

      <div id="upgradeModal" class="panel" style="display:none;margin-top:8px">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div style="font-weight:800">Upgrades Terminal</div>
          <button id="closeUp" class="btn btn-soft">Close</button>
        </div>
        <div style="margin-top:8px" id="upgradesList"></div>
        <div style="margin-top:8px;display:flex;gap:8px;flex-wrap:wrap">
          <button id="advanceMinute" class="btn btn-soft">Simulate 1 minute</button>
          <div class="small" style="align-self:center">Simulating reduces drain if you have solar</div>
        </div>
      </div>
    </section>
  </main>

<script>
/* ===================
   Energy Rescue: School Edition
   Top-down mobile-first game (pixel character)
   =================== */

/* Canvas and device scaling */
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d', { alpha: true });
let W = canvas.width, H = canvas.height;
function resizeCanvas(){
  // scale canvas to fit container width while preserving aspect ratio
  const wrap = document.getElementById('gameWrap');
  const maxW = Math.min(900, wrap.clientWidth);
  canvas.style.width = maxW + 'px';
  // keep drawing buffer fixed to maintain pixel-art look
}
resizeCanvas();
window.addEventListener('resize', resizeCanvas);

/* Game map definition (tile-based) */
const TILE = 32; // tile size for drawing grid
const MAP_COLS = 22, MAP_ROWS = 13; // 22x13 produces 704x416 which fits canvas
const MAP_W = MAP_COLS * TILE, MAP_H = MAP_ROWS * TILE;
canvas.width = MAP_W; canvas.height = MAP_H;
W = canvas.width; H = canvas.height;

/* Simple map layout
  0 = floor
  1 = wall
  2 = door/entry (not blocking)
  We'll define rooms as rectangles (for simplicity) and mark where devices and hazards go.
*/
const map = [];
for(let r=0;r<MAP_ROWS;r++){
  const row = [];
  for(let c=0;c<MAP_COLS;c++){
    // border walls
    const isEdge = (r===0||c===0||r===MAP_ROWS-1||c===MAP_COLS-1);
    row.push(isEdge ? 1 : 0);
  }
  map.push(row);
}

// Define rooms by rectangles: [x,y,w,h]
const rooms = {
  hallway: {x:1, y:1, w:MAP_COLS-2, h:3},
  classA: {x:1, y:4, w:10, h:4},
  classB: {x:11, y:4, w:10, h:4},
  faculty: {x:1, y:9, w:10, h:3},
  lab: {x:11, y:9, w:10, h:3}
};
// draw dividing walls for rooms
function carveRooms(){
  // simple separators: horizontal between hallway and rooms
  for(let c=1;c<MAP_COLS-1;c++){
    map[3][c] = 1; // wall
  }
  for(let r=4;r<9;r++){
    map[r][10] = 1; // central partition
  }
  for(let c=1;c<MAP_COLS-1;c++){
    map[8][c] = 1; // between rooms and bottom rooms
  }
}
carveRooms();

/* Entities: devices, hazards */
let devices = []; // {xTile,yTile,type,on,glowRadius,points}
let hazards = []; // {x,y,ttl,vy,vx,type}

/* Place devices inside rooms */
function placeDevices(){
  devices = [];
  // classroom A devices
  devices.push({x:3, y:5, type:'lamp', on:true, points:10}); // lamp
  devices.push({x:6, y:6, type:'fan', on:true, points:12});
  devices.push({x:4, y:7, type:'charger', on:true, points:8});
  // classroom B
  devices.push({x:13, y:5, type:'lamp', on:true, points:10});
  devices.push({x:16, y:6, type:'monitor', on:true, points:14});
  devices.push({x:14, y:7, type:'ac', on:true, points:18});
  // faculty (upgrade terminal present)
  devices.push({x:4, y:10, type:'terminal', on:true, points:0}); // upgrade terminal, not turn-off-able
  devices.push({x:6, y:11, type:'coffee', on:true, points:6});
  // lab
  devices.push({x:13, y:10, type:'lab-machine', on:true, points:16});
  devices.push({x:16, y:11, type:'charger', on:true, points:8});
}
placeDevices();

/* player (pixel-art) */
const player = {
  tx: 2, ty: 2, // tile coords
  x: 2 * TILE, y: 2 * TILE,
  px: 2 * TILE, py: 2 * TILE,
  size: 10, // pixel sprite size unit
  speed: 220, // pixels per second
  target: null // {x,y} world coords for touch drag
};

/* game state */
let energyPoints = Number(localStorage.getItem('energy_points') || 0);
let energyDrain = 10; // percent (0-100) higher = worse
let upgrades = {
  leds: {installed:false, cost:80, effect: -6}, // reduces drain
  timers: {installed:false, cost:70, effect: -5},
  solar: {installed:false, cost:140, effect: -12}
};
let lastTime = performance.now();
let isRunning = true;

/* helpers */
function worldToTile(x,y){ return {tx: Math.floor(x / TILE), ty: Math.floor(y / TILE)} }
function tileToWorld(tx,ty){ return {x: tx * TILE + TILE/2, y: ty * TILE + TILE/2}; }
function insideRoom(room, tx, ty){
  return tx >= room.x && tx < room.x + room.w && ty >= room.y && ty < room.y + room.h;
}

/* Input: touch & mouse drag to move; tap to interact */
let isTouching = false;
let touchId = null;

canvas.addEventListener('touchstart', (e)=>{
  e.preventDefault();
  const t = e.changedTouches[0];
  touchId = t.identifier;
  const rect = canvas.getBoundingClientRect();
  const x = (t.clientX - rect.left) * (canvas.width / rect.width);
  const y = (t.clientY - rect.top) * (canvas.height / rect.height);
  player.target = {x,y};
  isTouching = true;
});
canvas.addEventListener('touchmove', (e)=>{
  e.preventDefault();
  for(const t of e.changedTouches){
    if(t.identifier === touchId){
      const rect = canvas.getBoundingClientRect();
      const x = (t.clientX - rect.left) * (canvas.width / rect.width);
      const y = (t.clientY - rect.top) * (canvas.height / rect.height);
      player.target = {x,y};
    }
  }
});
canvas.addEventListener('touchend', (e)=>{
  e.preventDefault();
  for(const t of e.changedTouches){
    if(t.identifier === touchId){
      // interpretation: if short tap (no movement) then treat as tap for interact
      // we'll handle taps by checking if target exists near a device, else clear movement
      touchId = null;
      isTouching = false;
      // set a tiny timeout: if player is near a glowing device, open interact
      setTimeout(()=> {
        const near = getNearbyDevice();
        if(near) showInteract(near);
      }, 120);
      player.target = null;
    }
  }
});

/* mouse support (for desktop testing) */
let mouseDown = false;
canvas.addEventListener('mousedown', (e)=>{
  mouseDown = true;
  const rect = canvas.getBoundingClientRect();
  const x = (e.clientX - rect.left) * (canvas.width / rect.width);
  const y = (e.clientY - rect.top) * (canvas.height / rect.height);
  player.target = {x,y};
});
canvas.addEventListener('mousemove', (e)=>{
  if(!mouseDown) return;
  const rect = canvas.getBoundingClientRect();
  const x = (e.clientX - rect.left) * (canvas.width / rect.width);
  const y = (e.clientY - rect.top) * (canvas.height / rect.height);
  player.target = {x,y};
});
canvas.addEventListener('mouseup', (e)=>{
  mouseDown = false;
  player.target = null;
  const near = getNearbyDevice();
  if(near) showInteract(near);
});

/* Device interaction UI */
const interactBox = document.getElementById('interactBox');
const interactBtn = document.getElementById('interactBtn');
let currentNearbyDevice = null;
function getNearbyDevice(){
  // detect device within 1.2 tile radius of player's center
  const px = player.x + TILE/2, py = player.y + TILE/2;
  for(const d of devices){
    const w = tileToWorld(d.x, d.y);
    const dx = Math.abs(w.x - px);
    const dy = Math.abs(w.y - py);
    if(Math.hypot(dx,dy) < TILE * 1.1){
      return d;
    }
  }
  return null;
}
function showInteract(device){
  if(!device) return;
  // don't show for terminal (we handle upgrades differently)
  if(device.type === 'terminal'){
    openUpgrades();
    return;
  }
  // place overlay near device on screen
  const rect = canvas.getBoundingClientRect();
  const w = tileToWorld(device.x, device.y);
  const sx = (w.x / canvas.width) * rect.width + rect.left;
  const sy = (w.y / canvas.height) * rect.height + rect.top;
  interactBox.style.left = sx + 'px';
  interactBox.style.top = sy + 'px';
  interactBox.style.display = 'block';
  interactBtn.textContent = device.on ? `Turn Off (${device.points} pts)` : `Turn On`;
  interactBox.setAttribute('aria-hidden','false');
  currentNearbyDevice = device;
}
interactBtn.addEventListener('click', ()=> {
  if(!currentNearbyDevice) return;
  // toggle device if not terminal
  if(currentNearbyDevice.type !== 'terminal'){
    if(currentNearbyDevice.on){
      // turning off yields points and reduces drain
      let pointGain = currentNearbyDevice.points;
      if(upgrades.leds.installed) pointGain = Math.round(pointGain * 1.2);
      energyPoints += pointGain;
      // reduce drain a bit
      energyDrain = Math.max(0, energyDrain - 2 - (upgrades.timers.installed ? 1 : 0));
      currentNearbyDevice.on = false;
      savePoints();
      updateHUD();
      hideInteract();
    } else {
      currentNearbyDevice.on = true;
      energyDrain = Math.min(100, energyDrain + 3);
      hideInteract();
    }
  }
});

/* hide interact */
function hideInteract(){ currentNearbyDevice = null; interactBox.style.display = 'none'; interactBox.setAttribute('aria-hidden','true'); }

/* Upgrades modal logic */
const upgradeModal = document.getElementById('upgradeModal');
document.getElementById('openUpgrades').addEventListener('click', openUpgrades);
document.getElementById('closeUp').addEventListener('click', ()=> { upgradeModal.style.display = 'none'; });
document.getElementById('advanceMinute').addEventListener('click', ()=> {
  simulateMinute();
  renderUpgrades();
});

/* render upgrade options */
function renderUpgrades(){
  const list = document.getElementById('upgradesList');
  list.innerHTML = '';
  for(const [k,v] of Object.entries(upgrades)){
    const item = document.createElement('div');
    item.style.display='flex'; item.style.justifyContent='space-between'; item.style.alignItems='center';
    item.style.padding='8px 0'; item.style.borderBottom='1px solid rgba(2,10,12,0.03)';
    item.innerHTML = `<div>
      <div style="font-weight:800">${k.toUpperCase()}</div>
      <div class="small">Cost: ${v.cost} pts • Effect: ${v.effect>0? '+': '' }${v.effect} drain%</div>
    </div>
    <div>
      <button ${v.installed ? 'disabled' : ''} data-key="${k}" class="btn ${v.installed? 'btn-soft':''}">${v.installed ? 'Installed' : 'Buy'}</button>
    </div>`;
    list.appendChild(item);
  }
  // hook up buy handlers
  list.querySelectorAll('button').forEach(b=>{
    b.addEventListener('click', ()=> {
      const key = b.dataset.key;
      buyUpgrade(key);
    });
  });
}
function openUpgrades(){
  upgradeModal.style.display = 'block';
  renderUpgrades();
}

/* buy upgrade */
function buyUpgrade(key){
  const u = upgrades[key];
  if(energyPoints >= u.cost && !u.installed){
    energyPoints -= u.cost;
    u.installed = true;
    // apply effect immediately
    energyDrain = Math.max(0, energyDrain + u.effect);
    // store points
    savePoints();
    renderUpgrades();
    updateHUD();
    alert(`Upgrade ${key} installed!`);
  } else {
    alert('Not enough Energy Points.');
  }
}

/* simulate minute: effect of solar if installed */
function simulateMinute(){
  if(upgrades.solar.installed){
    // small regen
    const regen = 6;
    energyPoints += regen;
    energyDrain = Math.max(0, energyDrain - 1);
    savePoints();
    updateHUD();
    alert(`Solar produced ${regen} points this minute.`);
  } else {
    alert('No solar installed.');
  }
}

/* hazards: spawn occasionally */
function spawnHazard(){
  // pick random tile in rooms (not walls)
  let tries = 0;
  while(tries < 200){
    const tx = Math.floor(Math.random()*(MAP_COLS-2))+1;
    const ty = Math.floor(Math.random()*(MAP_ROWS-2))+1;
    // avoid walls
    if(map[ty][tx] === 0){
      // avoid terminal tile
      if(devices.some(d=>d.x===tx && d.y===ty && d.type==='terminal')) { tries++; continue; }
      const pos = tileToWorld(tx, ty);
      hazards.push({x: pos.x, y: pos.y, vx: (Math.random()-0.5)*24, vy: (Math.random()-0.5)*24, ttl: 8000});
      break;
    }
    tries++;
  }
}

/* update & draw loop */
function savePoints(){ localStorage.setItem('energy_points', energyPoints); }
function updateHUD(){
  document.getElementById('points').textContent = energyPoints;
  const fill = document.getElementById('drainFill');
  fill.style.width = energyDrain + '%';
  document.getElementById('energyVal').textContent = Math.round(energyDrain) + '%';
  // near hint
  const near = getNearbyDevice();
  document.getElementById('nearName').textContent = near ? (near.type === 'terminal' ? 'Upgrades Terminal' : `${near.type}${near.on ? ' (ON)' : ' (OFF)'}`) : '—';
}
updateHUD();

/* pixel drawing: simple function to draw pixel sprite */
function drawPixelSprite(x,y,scale,pattern,colors){
  // pattern is array of rows where each row is string of character keys mapping to color index
  for(let r=0;r<pattern.length;r++){
    const row = pattern[r];
    for(let c=0;c<row.length;c++){
      const ch = row[c];
      if(ch === '.' ) continue;
      const color = colors[ch];
      if(!color) continue;
      ctx.fillStyle = color;
      ctx.fillRect(Math.round(x + c * scale), Math.round(y + r * scale), Math.ceil(scale), Math.ceil(scale));
    }
  }
}

/* pixel sprite pattern for player (8x8) simple */
const playerPattern = [
  '........',
  '..xx..xx',
  '.xxxxxxx',
  '.xxyyxx.',
  '.xxxxxxx',
  '..x..x..',
  '.x....x.',
  '...xx...'
];
const playerColors = { 'x': '#102b2a', 'y':'#ffd79e' };

/* drawing helpers */
function drawMap(){
  // floor
  ctx.fillStyle = '#f7fff9';
  ctx.fillRect(0,0,W,H);
  // draw tiles as subtle rectangles
  for(let r=0;r<MAP_ROWS;r++){
    for(let c=0;c<MAP_COLS;c++){
      const x = c * TILE, y = r * TILE;
      if(map[r][c] === 1){
        ctx.fillStyle = '#cfe9e2';
        roundRect(x+1,y+1,TILE-2,TILE-2,6);
      } else {
        ctx.fillStyle = '#ffffff';
        roundRect(x+1,y+1,TILE-2,TILE-2,4);
      }
    }
  }
  // draw room labels (small)
  ctx.fillStyle = '#083034'; ctx.font = '12px Inter';
  ctx.fillText('Hallway', TILE*4, TILE*1.8);
  ctx.fillText('Classroom A', TILE*2, TILE*5.2);
  ctx.fillText('Classroom B', TILE*13, TILE*5.2);
  ctx.fillText('Faculty', TILE*2, TILE*10.4);
  ctx.fillText('Science Lab', TILE*13, TILE*10.4);
}

/* draw devices */
function drawDevices(){
  for(const d of devices){
    const w = tileToWorld(d.x, d.y);
    // if device on => small glow
    if(d.on){
      const g = d.type === 'ac' ? 18 : 12;
      const grad = ctx.createRadialGradient(w.x, w.y, 0, w.x, w.y, g);
      grad.addColorStop(0, 'rgba(30,230,200,0.14)');
      grad.addColorStop(1, 'rgba(30,230,200,0)');
      ctx.fillStyle = grad;
      ctx.beginPath();
      ctx.arc(w.x, w.y, g, 0, Math.PI*2);
      ctx.fill();
    }
    // draw icon as small rectangle + emoji-like label
    ctx.fillStyle = d.on ? '#fff' : '#f6f6f6';
    roundRect(w.x - 10, w.y - 10, 20, 20, 4, true);
    ctx.fillStyle = '#0b2b2a';
    ctx.font = '12px serif';
    const icon = deviceIcon(d.type);
    ctx.fillText(icon, w.x - 6, w.y + 6);
  }
}

/* draw hazards */
function drawHazards(dt){
  for(const h of hazards){
    // simple red particle
    ctx.fillStyle = 'rgba(255,100,70,0.95)';
    ctx.beginPath();
    ctx.arc(h.x, h.y, 8, 0, Math.PI*2);
    ctx.fill();
    ctx.fillStyle = '#500000';
    ctx.font = '12px serif';
    ctx.fillText('🔥', h.x - 6, h.y + 6);
  }
}

/* round rect helper */
function roundRect(x,y,w,h,r,fill=false){
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.arcTo(x + w, y, x + w, y + h, r);
  ctx.arcTo(x + w, y + h, x, y + h, r);
  ctx.arcTo(x, y + h, x, y, r);
  ctx.arcTo(x, y, x + w, y, r);
  ctx.closePath();
  if(fill) ctx.fill(); else ctx.stroke();
}

/* device icon mapping for small label */
function deviceIcon(type){
  switch(type){
    case 'lamp': return '💡';
    case 'fan': return '🌀';
    case 'charger': return '🔌';
    case 'monitor': return '🖥️';
    case 'ac': return '❄️';
    case 'terminal': return '⚙️';
    case 'coffee': return '☕';
    case 'lab-machine': return '🔬';
    default: return '🔆';
  }
}

/* player movement interpolation */
function movePlayer(dt){
  if(player.target){
    // move toward target
    const dx = player.target.x - player.x;
    const dy = player.target.y - player.y;
    const dist = Math.hypot(dx,dy);
    if(dist > 4){
      const vx = (dx / dist) * player.speed * (dt/1000);
      const vy = (dy / dist) * player.speed * (dt/1000);
      // tentative new pos
      let nx = player.x + vx;
      let ny = player.y + vy;
      // collision with walls (tile 1) simple: check center tile
      const ct = worldToTile(nx + TILE/2, ny + TILE/2);
      if(map[ct.ty] && map[ct.ty][ct.tx] === 1){
        // don't enter wall; stop movement
        player.target = null;
      } else {
        player.x = nx; player.y = ny;
      }
    }
  }
  // update tile coords for convenience
  player.tx = Math.floor((player.x + TILE/2)/TILE);
  player.ty = Math.floor((player.y + TILE/2)/TILE);
}

/* update hazards */
function updateHazards(dt){
  for(let i = hazards.length-1;i>=0;i--){
    const h = hazards[i];
    h.x += h.vx * (dt/1000);
    h.y += h.vy * (dt/1000);
    h.ttl -= dt;
    // slow friction
    h.vx *= 0.995; h.vy *= 0.995;
    // check collision with walls -> bounce
    const tile = worldToTile(h.x, h.y);
    if(map[tile.ty] && map[tile.ty][tile.tx] === 1){
      h.vx *= -0.6; h.vy *= -0.6;
    }
    if(h.ttl <= 0) hazards.splice(i,1);
    // collision with player
    const px = player.x + TILE/2, py = player.y + TILE/2;
    const d = Math.hypot(px - h.x, py - h.y);
    if(d < 18){
      // hit: lose points and increase drain a bit
      energyPoints = Math.max(0, energyPoints - 8);
      energyDrain = Math.min(100, energyDrain + 4);
      hazards.splice(i,1);
      savePoints();
      updateHUD();
    }
  }
}

/* main loop */
let last = performance.now();
let hazardTimer = 0;
function loop(now){
  const dt = now - last; last = now;
  if(!isRunning) return;
  // update player
  movePlayer(dt);
  // update hazards
  updateHazards(dt);
  // occasionally spawn hazards based on drain
  hazardTimer += dt;
  const spawnEvery = 4500 - Math.min(3000, energyDrain * 18); // more drain => more hazards
  if(hazardTimer > spawnEvery){
    hazardTimer = 0;
    spawnHazard();
  }
  // energy drain slowly increases over time (unless improved)
  energyDrain = Math.min(100, energyDrain + 0.002 * dt);
  // if upgrades installed, reduce drain over time
  if(upgrades.leds.installed) energyDrain = Math.max(0, energyDrain - 0.0008 * dt);
  if(upgrades.timers.installed) energyDrain = Math.max(0, energyDrain - 0.0006 * dt);

  // drawing
  ctx.clearRect(0,0,W,H);
  drawMap();
  drawDevices();
  drawHazards(dt);

  // draw player as pixel sprite scaled up
  const scale = 3; // scale factor of pixels
  const spriteX = Math.round(player.x + TILE/2 - (8*scale)/2);
  const spriteY = Math.round(player.y + TILE/2 - (8*scale)/2);
  drawPixelSprite(spriteX, spriteY, scale, playerPattern, playerColors);

  // update HUD
  updateHUD();

  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);

/* initial player world coords */
player.x = tileToWorld(player.tx, player.ty).x - TILE/2;
player.y = tileToWorld(player.tx, player.ty).y - TILE/2;

/* Quick helper: clicking near a device on desktop shows interact */
canvas.addEventListener('click', (e)=>{
  const rect = canvas.getBoundingClientRect();
  const x = (e.clientX - rect.left) * (canvas.width / rect.width);
  const y = (e.clientY - rect.top) * (canvas.height / rect.height);
  // determine tile clicked
  const tt = worldToTile(x,y);
  // if clicked near device, show interact
  const near = getNearbyDevice(); // easier: relies on player pos
  if(near) showInteract(near);
});

/* Hide interact on outside click */
document.addEventListener('click', (e)=>{
  if(!e.target.closest('#interactBox') && !e.target.closest('canvas')) {
    hideInteract();
  }
});

/* reset handler */
document.getElementById('resetBtn').addEventListener('click', ()=> {
  energyPoints = 0; energyDrain = 10;
  upgrades = { leds:{installed:false,cost:80,effect:-6}, timers:{installed:false,cost:70,effect:-5}, solar:{installed:false,cost:140,effect:-12} };
  placeDevices();
  hazards = [];
  savePoints();
  updateHUD();
  alert('Game reset. Start exploring!');
});

/* Save regularly */
setInterval(()=> savePoints(), 5000);

/* Initial HUD update */
updateHUD();

/* small utility for alert to behave on mobile gently */
function alert(msg){ setTimeout(()=> window.alert(msg), 10); }

</script>
</body>
</html>
