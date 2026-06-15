<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Org Chart – Live Editor</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:#f0f0ee;color:#1a1a1a;height:100vh;display:flex;flex-direction:column;overflow:hidden}

/* Join screen */
#join-screen{position:fixed;inset:0;background:#1a2f5e;display:flex;align-items:center;justify-content:center;z-index:999}
.join-box{background:#fff;border-radius:14px;padding:36px 40px;width:360px;text-align:center;box-shadow:0 12px 48px rgba(0,0,0,.3)}
.join-box h1{font-size:22px;font-weight:700;color:#1a2f5e;margin-bottom:6px}
.join-box p{font-size:13px;color:#888;margin-bottom:24px}
.join-box input{width:100%;padding:11px 14px;font-size:15px;border:1.5px solid #d8d8d4;border-radius:8px;margin-bottom:14px;outline:none}
.join-box input:focus{border-color:#378add}
.join-box button{width:100%;padding:12px;font-size:15px;font-weight:600;background:#1a2f5e;color:#fff;border:none;border-radius:8px;cursor:pointer}
.join-box button:hover{background:#253f7a}

/* App layout */
#header{background:#1a2f5e;color:#fff;padding:10px 16px;display:flex;align-items:center;gap:10px;flex-wrap:wrap;flex-shrink:0}
#header h1{font-size:15px;font-weight:600;margin-right:auto}
.hbtn{font-size:12px;padding:6px 13px;border-radius:6px;border:1px solid rgba(255,255,255,.3);background:rgba(255,255,255,.1);color:#fff;cursor:pointer;white-space:nowrap}
.hbtn:hover{background:rgba(255,255,255,.22)}
.hbtn.accent{background:#378add;border-color:#378add}
.hbtn.danger{background:#a32d2d;border-color:#a32d2d}

#toolbar{background:#fff;border-bottom:1px solid #e0e0dc;padding:7px 14px;display:flex;align-items:center;gap:8px;flex-wrap:wrap;flex-shrink:0}
.tbtn{font-size:12px;padding:5px 12px;border-radius:5px;border:1px solid #d0d0cc;background:#fff;color:#333;cursor:pointer;display:flex;align-items:center;gap:4px}
.tbtn:hover{background:#f0f0ee}
.tbtn.danger{border-color:#e24b4a;color:#a32d2d}
.tbtn.danger:hover{background:#fcebeb}
#hint{font-size:12px;color:#888;margin-left:auto}

/* User avatars */
#users-bar{display:flex;gap:5px;align-items:center}
.avatar{width:28px;height:28px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;color:#fff;border:2px solid rgba(255,255,255,.4);title-attr:attr(title)}
.you-badge{font-size:10px;background:rgba(255,255,255,.2);padding:2px 7px;border-radius:10px;margin-left:2px}

/* Live indicator */
#live-dot{width:8px;height:8px;border-radius:50%;background:#4caf50;display:inline-block;margin-right:4px;animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.4}}
#conn-status{font-size:11px;color:rgba(255,255,255,.7);display:flex;align-items:center;gap:4px}

#main{display:flex;flex:1;overflow:hidden}
#canvas-wrap{flex:1;overflow:auto;position:relative;background:#eaeae8}
svg#chart{display:block}

/* Side panel */
#side-panel{width:220px;background:#fff;border-left:1px solid #e0e0dc;padding:14px;display:none;flex-direction:column;gap:10px;overflow-y:auto;flex-shrink:0}
#side-panel h3{font-size:13px;font-weight:600;color:#555;border-bottom:1px solid #eee;padding-bottom:8px}
.flabel{font-size:11px;color:#888;margin-bottom:3px;font-weight:500;text-transform:uppercase;letter-spacing:.4px}
#side-panel input,#side-panel select{width:100%;font-size:13px;padding:7px 9px;border:1px solid #d8d8d4;border-radius:6px;background:#fff;color:#1a1a1a}
#side-panel input:focus,#side-panel select:focus{outline:2px solid #378add;border-color:transparent}
.btn-row{display:flex;gap:6px}
.sbtn{flex:1;font-size:12px;padding:6px 10px;border-radius:5px;border:1px solid #d0d0cc;background:#fff;color:#333;cursor:pointer}
.sbtn:hover{background:#f5f5f3}
.sbtn.primary{background:#378add;border-color:#378add;color:#fff}
.sbtn.primary:hover{background:#185fa5}
.sbtn.del{border-color:#e24b4a;color:#a32d2d}
.sbtn.del:hover{background:#fcebeb}

/* Activity feed */
#activity{font-size:11px;color:#aaa;padding-top:8px;border-top:1px solid #eee;max-height:100px;overflow-y:auto;display:flex;flex-direction:column;gap:3px}

/* Remote cursors */
.remote-cursor{position:absolute;pointer-events:none;transition:left .1s,top .1s;z-index:50}
.remote-cursor svg{display:block}
.cursor-label{font-size:10px;background:#1a2f5e;color:#fff;padding:2px 6px;border-radius:4px;white-space:nowrap;margin-top:2px}

.node-group{cursor:pointer}
.node-rect{transition:filter .12s}
.node-group:hover .node-rect{filter:brightness(.92)}

/* Toast */
#toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#1a2f5e;color:#fff;padding:9px 18px;border-radius:8px;font-size:13px;display:none;z-index:500;box-shadow:0 4px 16px rgba(0,0,0,.2)}
</style>
</head>
<body>

<!-- Join screen -->
<div id="join-screen">
  <div class="join-box">
    <h1>🏢 Org Chart Editor</h1>
    <p>Enter your name to join the live session</p>
    <input id="name-input" placeholder="Your name" maxlength="24" autofocus />
    <button onclick="joinSession()">Join →</button>
  </div>
</div>

<!-- Header -->
<div id="header">
  <h1>🏢 Org Chart – Live Editor</h1>
  <div id="conn-status"><span id="live-dot"></span><span id="conn-text">Connecting…</span></div>
  <div id="users-bar"></div>
  <button class="hbtn accent" onclick="exportPNG()">⬇ Export PNG</button>
  <button class="hbtn" onclick="exportJSON()">⬇ Save .json</button>
  <button class="hbtn danger" onclick="resetChart()">↺ Reset chart</button>
</div>

<div id="toolbar">
  <button class="tbtn" onclick="addChild()">+ Add child role</button>
  <button class="tbtn" onclick="addSibling()">⇔ Add sibling role</button>
  <button class="tbtn danger" onclick="deleteSelected()">🗑 Delete selected</button>
  <span id="hint">Click any box to select &amp; edit it</span>
</div>

<div id="main">
  <div id="canvas-wrap">
    <svg id="chart" xmlns="http://www.w3.org/2000/svg"></svg>
  </div>
  <div id="side-panel">
    <h3>Edit Role</h3>
    <div>
      <div class="flabel">Title</div>
      <input id="edit-name" placeholder="Role title" />
    </div>
    <div>
      <div class="flabel">Color</div>
      <select id="edit-color">
        <option value="navy">■ Navy – top level</option>
        <option value="dkgreen">■ Dark green</option>
        <option value="dkblue">■ Dark blue</option>
        <option value="purple">■ Purple</option>
        <option value="ltgreen">■ Light green</option>
        <option value="ltblue">■ Light blue</option>
        <option value="ltpurple">■ Light purple</option>
        <option value="yellow">■ Yellow / gold</option>
        <option value="pink">■ Pink</option>
        <option value="white">■ White / neutral</option>
      </select>
    </div>
    <div class="btn-row">
      <button class="sbtn primary" onclick="applyEdit()">Apply</button>
      <button class="sbtn del" onclick="deleteSelected()">Delete</button>
    </div>
    <div id="activity"></div>
  </div>
</div>

<div id="toast"></div>

<script>
const COLOR_MAP = {
  navy:    {fill:'#1a2f5e',stroke:'#1a2f5e',text:'#fff',bold:true},
  dkgreen: {fill:'#1a6b2e',stroke:'#1a6b2e',text:'#fff',bold:true},
  dkblue:  {fill:'#1e4db7',stroke:'#1e4db7',text:'#fff',bold:true},
  purple:  {fill:'#6b2fa0',stroke:'#6b2fa0',text:'#fff',bold:true},
  ltgreen: {fill:'#c8e6c9',stroke:'#4caf50',text:'#1b5e20',bold:false},
  ltblue:  {fill:'#cce5ff',stroke:'#5b9bd5',text:'#0c447c',bold:false},
  ltpurple:{fill:'#e1d5f0',stroke:'#9c68c8',text:'#3c3489',bold:false},
  yellow:  {fill:'#fff3a3',stroke:'#c8a000',text:'#5a3e00',bold:false},
  pink:    {fill:'#f4c2d8',stroke:'#d4537e',text:'#4b1528',bold:false},
  white:   {fill:'#ffffff',stroke:'#888780',text:'#2c2c2a',bold:false},
};

const AVATAR_COLORS = ['#378add','#1a6b2e','#6b2fa0','#d85a30','#0f6e56','#993556'];

let nodes = [];
let selectedId = null;
let myName = '';
let ws = null;
let remoteCursors = {};
const PAD_X = 20, LEVEL_H = 105;

// ── Join ──────────────────────────────────────────────────────────────────────
document.getElementById('name-input').addEventListener('keydown', e => {
  if (e.key === 'Enter') joinSession();
});

function joinSession() {
  const val = document.getElementById('name-input').value.trim();
  if (!val) { document.getElementById('name-input').focus(); return; }
  myName = val;
  document.getElementById('join-screen').style.display = 'none';
  connectWS();
}

// ── WebSocket ─────────────────────────────────────────────────────────────────
function connectWS() {
  const proto = location.protocol === 'https:' ? 'wss' : 'ws';
  ws = new WebSocket(`${proto}://${location.host}/ws/${encodeURIComponent(myName)}`);

  ws.onopen = () => {
    document.getElementById('conn-text').textContent = 'Live';
    document.getElementById('live-dot').style.background = '#4caf50';
  };

  ws.onclose = () => {
    document.getElementById('conn-text').textContent = 'Reconnecting…';
    document.getElementById('live-dot').style.background = '#e24b4a';
    setTimeout(connectWS, 2000);
  };

  ws.onmessage = e => {
    const msg = JSON.parse(e.data);
    if (msg.type === 'full_state') {
      nodes = msg.nodes;
      updateUsersBar(msg.users);
      render();
      if (msg.by) logActivity(`${msg.by} reset the chart`);
    } else if (msg.type === 'update_nodes') {
      nodes = msg.nodes;
      render();
      logActivity(`${msg.by} updated the chart`);
    } else if (msg.type === 'user_joined') {
      updateUsersBar(msg.users);
      logActivity(`${msg.name} joined`);
      showToast(`${msg.name} joined the session`);
    } else if (msg.type === 'user_left') {
      updateUsersBar(msg.users);
      logActivity(`${msg.name} left`);
      removeRemoteCursor(msg.name);
    } else if (msg.type === 'cursor') {
      updateRemoteCursor(msg.name, msg.x, msg.y);
    }
  };
}

function send(msg) {
  if (ws && ws.readyState === 1) ws.send(JSON.stringify(msg));
}

function pushState() {
  send({ type: 'update_nodes', nodes });
}

// ── Users bar ─────────────────────────────────────────────────────────────────
function updateUsersBar(users) {
  const bar = document.getElementById('users-bar');
  bar.innerHTML = '';
  users.forEach((u, i) => {
    const av = document.createElement('div');
    av.className = 'avatar';
    av.style.background = AVATAR_COLORS[i % AVATAR_COLORS.length];
    av.title = u;
    av.textContent = u.slice(0,2).toUpperCase();
    bar.appendChild(av);
    if (u === myName) {
      const badge = document.createElement('span');
      badge.className = 'you-badge';
      badge.textContent = 'you';
      bar.appendChild(badge);
    }
  });
}

// ── Remote cursors ────────────────────────────────────────────────────────────
document.getElementById('canvas-wrap').addEventListener('mousemove', e => {
  const rect = e.currentTarget.getBoundingClientRect();
  send({ type: 'cursor', x: e.clientX - rect.left, y: e.clientY - rect.top });
});

function updateRemoteCursor(name, x, y) {
  let el = remoteCursors[name];
  if (!el) {
    el = document.createElement('div');
    el.className = 'remote-cursor';
    el.innerHTML = `<svg width="16" height="20"><path d="M0 0 L0 16 L5 12 L8 20 L10 19 L7 11 L13 11 Z" fill="#1a2f5e"/></svg><div class="cursor-label">${name}</div>`;
    document.getElementById('canvas-wrap').appendChild(el);
    remoteCursors[name] = el;
  }
  el.style.left = x + 'px';
  el.style.top = y + 'px';
}

function removeRemoteCursor(name) {
  if (remoteCursors[name]) { remoteCursors[name].remove(); delete remoteCursors[name]; }
}

// ── Layout & Render ───────────────────────────────────────────────────────────
function getChildren(id) { return nodes.filter(n => n.parent === id); }
function getNode(id) { return nodes.find(n => n.id === id); }

function subtreeWidth(id) {
  const ch = getChildren(id);
  if (!ch.length) return (getNode(id)?.w || 120) + PAD_X;
  return ch.reduce((s, c) => s + subtreeWidth(c.id), 0);
}

function layoutTree() {
  function setDepth(id, d) {
    const n = getNode(id); if (!n) return;
    n.depth = d;
    getChildren(id).forEach(c => setDepth(c.id, d + 1));
  }
  const root = nodes.find(n => !n.parent);
  if (!root) return;
  setDepth(root.id, 0);
  function place(id, xStart) {
    const n = getNode(id), ch = getChildren(id), sw = subtreeWidth(id);
    n.x = xStart + sw / 2 - n.w / 2;
    n.y = n.depth * LEVEL_H + 16;
    let cx = xStart;
    ch.forEach(c => { place(c.id, cx); cx += subtreeWidth(c.id); });
  }
  place(root.id, 0);
}

function totalSize() {
  let mx = 0, my = 0;
  nodes.forEach(n => { mx = Math.max(mx, (n.x||0) + n.w + PAD_X); my = Math.max(my, (n.y||0) + n.h + 40); });
  return { w: Math.max(mx, 800), h: Math.max(my, 400) };
}

function makeSVGEl(tag) { return document.createElementNS('http://www.w3.org/2000/svg', tag); }

function render() {
  layoutTree();
  const { w, h } = totalSize();
  const svg = document.getElementById('chart');
  svg.setAttribute('width', w); svg.setAttribute('height', h);
  svg.innerHTML = '';

  // Lines
  const lg = makeSVGEl('g'); svg.appendChild(lg);
  nodes.forEach(n => {
    if (!n.parent) return;
    const p = getNode(n.parent); if (!p) return;
    const x1 = p.x + p.w / 2, y1 = p.y + p.h, x2 = n.x + n.w / 2, y2 = n.y, my = (y1 + y2) / 2;
    const path = makeSVGEl('path');
    path.setAttribute('d', `M${x1},${y1} L${x1},${my} L${x2},${my} L${x2},${y2}`);
    path.setAttribute('fill', 'none'); path.setAttribute('stroke', '#999'); path.setAttribute('stroke-width', '1.5');
    lg.appendChild(path);
  });

  // Nodes
  nodes.forEach(n => {
    const c = COLOR_MAP[n.color] || COLOR_MAP.white;
    const g = makeSVGEl('g'); g.setAttribute('data-id', n.id); g.setAttribute('class', 'node-group');
    g.addEventListener('click', e => { e.stopPropagation(); selectNode(n.id); });

    const rect = makeSVGEl('rect');
    rect.setAttribute('class', 'node-rect');
    rect.setAttribute('x', n.x); rect.setAttribute('y', n.y);
    rect.setAttribute('width', n.w); rect.setAttribute('height', n.h);
    rect.setAttribute('rx', 4); rect.setAttribute('fill', c.fill);
    rect.setAttribute('stroke', selectedId === n.id ? '#378add' : c.stroke);
    rect.setAttribute('stroke-width', selectedId === n.id ? '2.5' : '1.5');
    g.appendChild(rect);

    const lines = n.label.split('\n');
    const lh = 14, totalTH = lines.length * lh;
    lines.forEach((line, i) => {
      const t = makeSVGEl('text');
      t.setAttribute('x', n.x + n.w / 2);
      t.setAttribute('y', n.y + (n.h - totalTH) / 2 + i * lh + 12);
      t.setAttribute('text-anchor', 'middle');
      t.setAttribute('font-size', '10.5');
      t.setAttribute('font-weight', c.bold ? '700' : '600');
      t.setAttribute('fill', c.text);
      t.setAttribute('font-family', '-apple-system,BlinkMacSystemFont,Segoe UI,sans-serif');
      t.textContent = line;
      g.appendChild(t);
    });
    svg.appendChild(g);
  });

  svg.addEventListener('click', () => {
    selectedId = null;
    document.getElementById('side-panel').style.display = 'none';
    document.getElementById('hint').textContent = 'Click any box to select & edit it';
    render();
  }, { once: true });
}

// ── Select & Edit ─────────────────────────────────────────────────────────────
function selectNode(id) {
  selectedId = id;
  const n = getNode(id);
  document.getElementById('side-panel').style.display = 'flex';
  document.getElementById('edit-name').value = n.label.replace(/\n/g, ' ');
  document.getElementById('edit-color').value = n.color;
  document.getElementById('hint').textContent = 'Editing: ' + n.label.replace(/\n/g, ' ');
  render();
}

function applyEdit() {
  if (!selectedId) return;
  const n = getNode(selectedId);
  const raw = document.getElementById('edit-name').value.trim().toUpperCase();
  n.label = wrapLabel(raw);
  n.color = document.getElementById('edit-color').value;
  const lines = n.label.split('\n');
  n.h = Math.max(40, lines.length * 14 + 22);
  n.w = Math.max(100, Math.min(190, longestLine(lines) * 6.8 + 28));
  render(); pushState();
}

document.getElementById('edit-name').addEventListener('keydown', e => { if (e.key === 'Enter') applyEdit(); });

function wrapLabel(text) {
  const words = text.split(' '); let lines = [], cur = '';
  words.forEach(w => {
    if ((cur + ' ' + w).trim().length > 18 && cur) { lines.push(cur.trim()); cur = w; }
    else cur = (cur + ' ' + w).trim();
  });
  if (cur) lines.push(cur);
  return lines.join('\n');
}
function longestLine(lines) { return lines.reduce((m, l) => Math.max(m, l.length), 0); }
function uid() { return 'n_' + Date.now().toString(36) + '_' + Math.random().toString(36).slice(2, 5); }

// ── Add / Delete ──────────────────────────────────────────────────────────────
function addChild() {
  if (!selectedId) { alert('Select a box first'); return; }
  const id = uid();
  nodes.push({ id, label: 'NEW ROLE', color: 'white', parent: selectedId, w: 110, h: 40 });
  selectedId = id; render(); pushState();
  document.getElementById('side-panel').style.display = 'flex';
  document.getElementById('edit-name').value = 'NEW ROLE';
  document.getElementById('edit-color').value = 'white';
}

function addSibling() {
  if (!selectedId) { alert('Select a box first'); return; }
  const n = getNode(selectedId);
  if (!n.parent) { alert('Cannot add a sibling to the root node'); return; }
  const id = uid();
  nodes.push({ id, label: 'NEW ROLE', color: n.color, parent: n.parent, w: 110, h: 40 });
  selectedId = id; render(); pushState();
  document.getElementById('side-panel').style.display = 'flex';
  document.getElementById('edit-name').value = 'NEW ROLE';
  document.getElementById('edit-color').value = n.color;
}

function deleteSelected() {
  if (!selectedId) { alert('Select a box first'); return; }
  const root = nodes.find(n => !n.parent);
  if (selectedId === root?.id) { alert('Cannot delete the root node'); return; }
  if (!confirm('Delete this role and all roles beneath it?')) return;
  function rm(id) { getChildren(id).forEach(c => rm(c.id)); nodes = nodes.filter(n => n.id !== id); }
  rm(selectedId);
  selectedId = null;
  document.getElementById('side-panel').style.display = 'none';
  render(); pushState();
}

function resetChart() {
  if (!confirm('Reset to the original org chart? This will clear all changes for everyone.')) return;
  send({ type: 'reset' });
}

// ── Export ────────────────────────────────────────────────────────────────────
function exportJSON() {
  const data = JSON.stringify({ nodes, savedAt: new Date().toISOString() }, null, 2);
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([data], { type: 'application/json' }));
  a.download = 'OrgChart_' + new Date().toISOString().slice(0, 10) + '.json';
  a.click();
}

function exportPNG() {
  layoutTree();
  const { w, h } = totalSize();
  const svg = document.getElementById('chart');
  const svgData = new XMLSerializer().serializeToString(svg);
  const canvas = document.createElement('canvas');
  const scale = 2; canvas.width = w * scale; canvas.height = h * scale;
  const ctx = canvas.getContext('2d');
  ctx.fillStyle = '#ffffff'; ctx.fillRect(0, 0, canvas.width, canvas.height);
  const img = new Image();
  img.onload = () => {
    ctx.scale(scale, scale); ctx.drawImage(img, 0, 0);
    const a = document.createElement('a');
    a.download = 'OrgChart_' + new Date().toISOString().slice(0, 10) + '.png';
    a.href = canvas.toDataURL('image/png'); a.click();
  };
  img.src = URL.createObjectURL(new Blob([svgData], { type: 'image/svg+xml' }));
}

// ── Activity log ──────────────────────────────────────────────────────────────
function logActivity(msg) {
  const feed = document.getElementById('activity');
  const div = document.createElement('div');
  div.textContent = '• ' + msg;
  feed.appendChild(div);
  feed.scrollTop = feed.scrollHeight;
  if (feed.children.length > 20) feed.removeChild(feed.firstChild);
}

function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg; t.style.display = 'block';
  clearTimeout(t._timer);
  t._timer = setTimeout(() => t.style.display = 'none', 3000);
}
</script>
</body>
</html>
