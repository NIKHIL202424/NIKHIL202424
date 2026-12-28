<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nikhil Misal | Data Science Portfolio</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;700&family=Inter:wght@400;600&family=Fira+Code:wght@400;500&display=swap" rel="stylesheet">
<style>
/* Layout: hero with a live regression plot, then stacked sections */
:root{--bg:#0f2027;--panel:#172d38;--line:#2c5364;--fg:#eaf4f8;--mute:#9dbbc8;--accent:#36bcf7;--hot:#ffc857}
:root[data-theme="light"]{--bg:#f2f7f9;--panel:#fff;--line:#c5dae3;--fg:#10252e;--mute:#4d6873;--accent:#0872a8;--hot:#a86400}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:70px}
body{background:var(--bg);color:var(--fg);font:16px/1.65 Inter,system-ui,sans-serif;overflow-x:hidden}
h1,h2,h3{font-family:'Space Grotesk',system-ui,sans-serif;line-height:1.15}
a{color:var(--accent)}
.wrap{max-width:1040px;margin:auto;padding-inline:20px}
#bar{position:fixed;top:0;left:0;height:3px;width:0;background:var(--hot);z-index:20}
nav{position:sticky;top:0;background:var(--bg);border-bottom:1px solid var(--line);z-index:10}
nav .wrap{display:flex;gap:18px;align-items:center;padding-block:12px;flex-wrap:wrap}
nav a{color:var(--mute);text-decoration:none;font-size:14px}
nav a:hover,nav a.on{color:var(--accent)}
nav b{margin-right:auto;font-family:'Space Grotesk',sans-serif}
button,.btn{font:600 14px Inter,sans-serif;background:var(--panel);color:var(--fg);border:1px solid var(--line);border-radius:6px;padding:8px 14px;cursor:pointer;text-decoration:none;display:inline-block}
button:hover,.btn:hover{border-color:var(--accent)}
button[aria-pressed="true"],.btn.main{background:var(--accent);border-color:var(--accent);color:var(--bg)}
:focus-visible{outline:3px solid var(--hot);outline-offset:2px}
.hero{display:grid;grid-template-columns:1fr 1fr;gap:36px;align-items:center;padding-block:64px}
.hero>*{min-width:0}
h1{font-size:clamp(2.6rem,7vw,4.4rem)}
#type{font:500 1.1rem 'Fira Code',monospace;color:var(--accent);min-height:1.8em;margin:10px 0}
.row{display:flex;gap:10px;flex-wrap:wrap;margin-top:18px}
figure{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:12px}
canvas{display:block;width:100%;height:clamp(260px,44vw,380px);cursor:grab;touch-action:pan-y}
canvas:active{cursor:grabbing}
#globe{height:clamp(280px,50vw,420px);margin-bottom:20px}
figcaption{font:13px 'Fira Code',monospace;color:var(--mute);display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;align-items:center}
section{padding-block:48px;border-top:1px solid var(--line)}
h2{font-size:1.8rem;margin-bottom:22px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(280px,100%),1fr));gap:16px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:20px;transition:transform .15s,border-color .2s,box-shadow .2s;transform-style:preserve-3d}
.card:hover{border-color:var(--accent);box-shadow:0 18px 30px #0006}
.card h3,.card small{transform:translateZ(24px)}
.rise{animation:rise .7s ease-out}
@keyframes rise{from{opacity:.2;transform:perspective(900px) translateY(40px) rotateX(9deg)}}
#menu{display:none}
#links{display:flex;gap:18px;flex-wrap:wrap;align-items:center}
.card small{font-family:'Fira Code',monospace;color:var(--hot);display:block;margin:6px 0 10px}
.card ul,.about ul{padding-left:18px}
summary{cursor:pointer;color:var(--accent);font-size:14px}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin:6px 0 22px}
.chips span{border:1px solid var(--line);background:var(--panel);border-radius:20px;padding:5px 14px;font-size:14px}
blockquote{margin-top:22px;font:500 1.25rem 'Space Grotesk',sans-serif;max-width:60ch;color:var(--mute)}
.num{font:700 2rem 'Space Grotesk',sans-serif;color:var(--accent);display:block}
footer{text-align:center;padding:32px 16px;color:var(--mute);border-top:1px solid var(--line)}
@media(max-width:760px){.hero{grid-template-columns:1fr;padding-block:32px}#menu{display:block}#links{display:none;width:100%;flex-direction:column;align-items:stretch;gap:4px}#links.open{display:flex}#links a{padding:10px 0;font-size:16px}.row .btn,.row button{flex:1 1 auto;text-align:center}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<div id="bar"></div>
<nav><div class="wrap">
  <b>Nikhil Misal</b>
  <button id="menu" type="button" aria-expanded="false" aria-controls="links">Menu</button>
  <div id="links">
  <a href="#about">About</a><a href="#skills">Skills</a><a href="#projects">Projects</a><a href="#research">Research</a><a href="#github">GitHub</a><a href="#contact">Contact</a>
  <button id="theme" type="button">Light mode</button>
  </div>
</div></nav>

<main class="wrap">
<header class="hero">
  <div>
    <h1>Nikhil Misal</h1>
    <div id="type" aria-label="Aspiring Data Scientist">Aspiring Data Scientist</div>
    <p>Computer Science and Engineering student passionate about turning raw data into meaningful insights.</p>
    <div class="row"><a class="btn main" href="#projects">See my projects</a><a class="btn" href="#contact">Contact me</a></div>
  </div>
  <figure>
    <canvas id="plot" role="img" aria-label="Rotating 3D scatter plot with a best-fit plane"></canvas>
    <figcaption><span id="eq">Drag to rotate</span><span><button id="add" type="button">Add point</button> <button id="reset" type="button">Reset</button></span></figcaption>
  </figure>
</header>

<section id="about" class="about">
  <h2>About me</h2>
  <ul>
    <li>Third-year B.Tech student at Government College of Engineering</li>
    <li>Intern at CloudBlitz Technologies, Nagpur</li>
    <li>NCC Cadet, 2 Maharashtra Air Squadron</li>
    <li>Believe in continuous learning and practical implementation</li>
  </ul>
  <blockquote>"I enjoy learning new things, going back to basics and solving problems until I understand them properly."</blockquote>
</section>

<section id="skills">
  <h2>Skills and tools</h2>
  <canvas id="globe" aria-hidden="true"></canvas>
  <h3>Programming</h3><div class="chips"><span>Python</span><span>Java</span><span>C</span></div>
  <h3>Data and analytics</h3><div class="chips"><span>SQL</span><span>MySQL</span><span>PostgreSQL</span><span>Power BI</span><span>Advanced Excel</span><span>Matplotlib</span><span>Seaborn</span></div>
  <h3>Web</h3><div class="chips"><span>HTML</span><span>CSS</span></div>
  <h3>Development</h3><div class="chips"><span>Git</span><span>GitHub</span><span>VS Code</span><span>Jupyter</span></div>
</section>

<section id="projects">
  <h2>Projects</h2>
  <div class="row" id="filters" style="margin:0 0 18px"></div>
  <div class="grid">
    <article class="card" data-t="SQL"><h3>Music Store Data Analysis</h3><small>SQL · PostgreSQL</small><p>Explored customer behaviour, sales and music genres.</p><details><summary>Details</summary><ul><li>Analysed music store databases</li><li>Used joins, aggregate functions and subqueries</li></ul></details></article>
    <article class="card" data-t="Python"><h3>WhatsApp Message Automation</h3><small>Python · Twilio API</small><p>Scheduled WhatsApp messaging.</p><details><summary>Details</summary><ul><li>Date-time validation</li><li>Error handling and message SID confirmation</li></ul></details></article>
    <article class="card" data-t="Power BI"><h3>Flight Data Dashboard</h3><small>Power BI</small><p>Interactive dashboard that analyses and visualises flight data.</p></article>
    <article class="card" data-t="Python|Machine Learning"><h3>Student Score Prediction</h3><small>Python · Machine Learning</small><p>A project exploring predictive modelling of student scores.</p></article>
    <article class="card" data-t="Power BI"><h3>Real-Time E-commerce Sales Trends</h3><small>Data Analytics · Power BI · In progress</small><p>Live project at CloudBlitz Technologies.</p><details><summary>Details</summary><ul><li>Developing an analytics dashboard</li><li>Monitoring and visualising sales trends</li></ul></details></article>
  </div>
</section>

<section id="research">
  <h2>Research</h2>
  <h3>Honeytrap Prevention Model for Defence Personnel</h3>
  <p style="max-width:65ch;margin:10px 0">Ongoing research on identifying and analysing honeytrap-related social engineering threats that target defence personnel.</p>
  <div class="chips"><span>Natural Language Processing</span><span>Machine Learning</span><span>Social Engineering Detection</span><span>Cybersecurity</span><span>Risk Analysis</span></div>
</section>

<section id="github">
  <h2>Live from GitHub</h2>
  <p id="status">Loading repositories…</p>
  <div class="grid" id="stats" style="margin-block:14px"></div>
  <div class="grid" id="repos"></div>
</section>

<section id="contact">
  <h2>Connect with me</h2>
  <p>nikhilmisal917@gmail.com</p>
  <div class="row">
    <button id="copy" type="button">Copy email</button>
    <a class="btn" href="mailto:nikhilmisal917@gmail.com">Send email</a>
    <a class="btn" href="https://linkedin.com/in/nikhil-misal-a7a840336" target="_blank" rel="noopener">LinkedIn</a>
    <a class="btn" href="https://github.com/NIKHIL202424" target="_blank" rel="noopener">GitHub</a>
  </div>
</section>
</main>
<footer>Learn. Build. Analyse. Innovate.</footer>

<script>
const $ = s => document.querySelector(s), $$ = s => [...document.querySelectorAll(s)];
const calm = matchMedia('(prefers-reduced-motion: reduce)').matches;

/* Typing effect */
const roles = ['Aspiring Data Scientist','Python Developer','Machine Learning Enthusiast','Data Analytics Explorer','Always Learning Something New!'];
let r = 0, c = roles[0].length, dir = -1;
function type(){
  c += dir;
  $('#type').textContent = roles[r].slice(0,c) + '▌';
  let wait = dir > 0 ? 70 : 35;
  if (c === roles[r].length) { dir = -1; wait = 1600; }
  if (c === 0) { dir = 1; r = (r+1) % roles.length; }
  setTimeout(type, wait);
}
if (!calm) setTimeout(type, 1600);

/* 3D engine */
const col = n => getComputedStyle(document.documentElement).getPropertyValue(n);
function fit(cv){
  const w = cv.clientWidth, h = cv.clientHeight, d = Math.min(devicePixelRatio || 1, 2);
  if (cv.width !== Math.round(w*d) || cv.height !== Math.round(h*d)) { cv.width = Math.round(w*d); cv.height = Math.round(h*d); }
  const g = cv.getContext('2d'); g.setTransform(d,0,0,d,0,0); g.clearRect(0,0,w,h);
  return [g,w,h];
}
function project([X,Y,Z], v, w, h, scale){
  const a = X*Math.cos(v.ry) - Z*Math.sin(v.ry), z1 = X*Math.sin(v.ry) + Z*Math.cos(v.ry);
  const b = Y*Math.cos(v.rx) - z1*Math.sin(v.rx), z = Y*Math.sin(v.rx) + z1*Math.cos(v.rx);
  const f = 4/(4+z), S = Math.min(w,h)*scale;
  return [w/2 + a*S*f, h/2 - b*S*f, f];
}
function drag(cv, v){
  let last = null;
  cv.onpointerdown = e => { last = [e.clientX,e.clientY]; cv.setPointerCapture(e.pointerId); };
  cv.onpointermove = e => {
    if (!last) return;
    v.ry += (e.clientX-last[0])*.01;
    v.rx = Math.max(-1.2, Math.min(1.2, v.rx + (e.clientY-last[1])*.01));
    last = [e.clientX,e.clientY];
  };
  cv.onpointerup = cv.onpointercancel = () => last = null;
  return () => last !== null;
}

/* 3D regression: y = a·x1 + b·x2 + c. Sample points are illustrative only. */
const sample = (x1,x2) => [x1, .5*x1 + .3*x2 + (Math.random()-.5)*.4, x2];
const seed = () => Array.from({length:28}, () => sample(Math.random()*2-1, Math.random()*2-1));
let pts = seed(), plane = [0,0,0];
function solve(){
  const M = [[0,0,0,0],[0,0,0,0],[0,0,0,0]];
  pts.forEach(([p,y,q]) => { const r = [p,q,1]; r.forEach((u,i) => { r.forEach((t,j) => M[i][j] += u*t); M[i][3] += u*y; }); });
  for (let i=0;i<3;i++) for (let j=0;j<3;j++) if (i!==j) { const f = M[j][i]/M[i][i]; for (let k=0;k<4;k++) M[j][k] -= f*M[i][k]; }
  plane = M.map((r,i) => r[3]/r[i]);
  const [a,b,c] = plane, my = pts.reduce((s,p) => s+p[1],0)/pts.length;
  const res = pts.reduce((s,p) => s+(p[1]-a*p[0]-b*p[2]-c)**2,0), tot = pts.reduce((s,p) => s+(p[1]-my)**2,0);
  $('#eq').textContent = `R² ${(1-res/tot).toFixed(2)} · n=${pts.length} · drag to rotate`;
}
const pv = {rx:.5, ry:.6}, plot = $('#plot'), holding = drag(plot, pv);
function drawPlot(){
  const [g,w,h] = fit(plot), P = p => project(p,pv,w,h,.31);
  const line = (p,q) => { const s = P(p), t = P(q); g.beginPath(); g.moveTo(s[0],s[1]); g.lineTo(t[0],t[1]); g.stroke(); };
  g.strokeStyle = col('--line'); g.lineWidth = 1;
  for (let i=-1;i<=1.01;i+=.5) { line([i,-1,-1],[i,-1,1]); line([-1,-1,i],[1,-1,i]); }
  line([-1,-1,-1],[-1,1,-1]);
  const [a,b,c] = plane, at = (p,q) => [p, a*p+b*q+c, q];
  const corners = [at(-1,-1),at(1,-1),at(1,1),at(-1,1)].map(P);
  g.beginPath(); corners.forEach((p,i) => i ? g.lineTo(p[0],p[1]) : g.moveTo(p[0],p[1])); g.closePath();
  g.fillStyle = col('--hot'); g.globalAlpha = .22; g.fill(); g.globalAlpha = 1; g.strokeStyle = col('--hot'); g.stroke();
  g.strokeStyle = col('--mute'); g.globalAlpha = .5; pts.forEach(p => line(p, at(p[0],p[2]))); g.globalAlpha = 1;
  g.fillStyle = col('--accent');
  pts.map(P).sort((s,t) => s[2]-t[2]).forEach(([sx,sy,f]) => { g.beginPath(); g.arc(sx,sy,4.5*f,0,7); g.fill(); });
}
$('#add').onclick = () => { pts.push(sample(Math.random()*2-1, Math.random()*2-1)); solve(); };
$('#reset').onclick = () => { pts = seed(); solve(); };

/* 3D skills globe */
const names = $$('#skills .chips span').map(n => n.textContent);
const sphere = names.map((n,i) => { const y = 1-2*(i+.5)/names.length, r = Math.sqrt(1-y*y), t = i*2.39996; return [r*Math.cos(t), y, r*Math.sin(t)]; });
const gv = {rx:.2, ry:0}, globe = $('#globe'), grabbed = drag(globe, gv);
function drawGlobe(){
  const [g,w,h] = fit(globe);
  g.textAlign = 'center'; g.textBaseline = 'middle';
  sphere.map((p,i) => [...project(p,gv,w,h,.38), names[i]]).sort((a,b) => a[2]-b[2]).forEach(([sx,sy,f,n]) => {
    g.globalAlpha = Math.max(.3, Math.min(1, (f-.75)*2));
    g.fillStyle = col(f > 1 ? '--accent' : '--fg');
    g.font = `700 ${Math.round(15*f*f)}px 'Space Grotesk', sans-serif`;
    g.fillText(n,sx,sy);
  });
  g.globalAlpha = 1;
}

/* One animation loop, drawing only what is on screen */
const onScreen = cv => { const b = cv.getBoundingClientRect(); return b.bottom > 0 && b.top < innerHeight; };
function frame(){
  if (onScreen(plot)) { if (!calm && !holding()) pv.ry += .004; drawPlot(); }
  if (onScreen(globe)) { if (!calm && !grabbed()) gv.ry += .005; drawGlobe(); }
  requestAnimationFrame(frame);
}

/* Card tilt (mouse only) */
document.addEventListener('pointermove', e => {
  if (calm || e.pointerType !== 'mouse') return;
  $$('.card').forEach(card => {
    if (!card.contains(e.target)) { card.style.transform = ''; return; }
    const b = card.getBoundingClientRect(), px = (e.clientX-b.left)/b.width-.5, py = (e.clientY-b.top)/b.height-.5;
    card.style.transform = `perspective(700px) rotateX(${-py*10}deg) rotateY(${px*10}deg)`;
  });
});

/* Sections swing in as they arrive */
const seen = new IntersectionObserver(list => list.forEach(i => { if (i.isIntersecting) { i.target.classList.add('rise'); seen.unobserve(i.target); } }));
$$('section').forEach(n => seen.observe(n));

/* Phone menu */
const toggle = open => { $('#links').classList.toggle('open',open); $('#menu').setAttribute('aria-expanded',open); };
$('#menu').onclick = () => toggle(!$('#links').classList.contains('open'));
$$('#links a').forEach(a => a.onclick = () => toggle(false));

/* Theme */
$('#theme').onclick = e => {
  const light = document.documentElement.dataset.theme !== 'light';
  document.documentElement.dataset.theme = light ? 'light' : 'dark';
  e.target.textContent = light ? 'Dark mode' : 'Light mode';
};

/* Project filters */
['All','Python','SQL','Power BI','Machine Learning'].forEach((t,i) => {
  const b = document.createElement('button');
  b.type = 'button'; b.textContent = t; b.setAttribute('aria-pressed', !i);
  b.onclick = () => {
    $$('#filters button').forEach(o => o.setAttribute('aria-pressed', o===b));
    $$('#projects .card').forEach(card => card.hidden = t!=='All' && !card.dataset.t.split('|').includes(t));
  };
  $('#filters').append(b);
});

/* Scroll progress and active menu link */
addEventListener('scroll', () => {
  const max = document.documentElement.scrollHeight - innerHeight;
  $('#bar').style.width = (max ? scrollY/max*100 : 0) + '%';
  const cur = $$('section').filter(s => s.getBoundingClientRect().top < 150).pop();
  $$('nav a').forEach(a => a.classList.toggle('on', !!cur && a.hash === '#'+cur.id));
}, {passive:true});

$('#copy').onclick = async e => {
  try { await navigator.clipboard.writeText('nikhilmisal917@gmail.com'); e.target.textContent = 'Email copied'; }
  catch { e.target.textContent = 'Select the address above to copy'; }
};

/* Live GitHub data (public API, no key, rate limited) */
function el(tag, text, cls){ const n = document.createElement(tag); n.textContent = text; if (cls) n.className = cls; return n; }
(async () => {
  try {
    const get = async u => { const res = await fetch(u); if (!res.ok) throw new Error(res.status); return res.json(); };
    const api = 'https://api.github.com/users/NIKHIL202424';
    const [user, repos] = await Promise.all([get(api), get(api + '/repos?per_page=100&sort=updated')]);
    const own = repos.filter(p => !p.fork);
    [[user.public_repos,'Public repositories'],[user.followers,'Followers'],[own.reduce((a,p)=>a+p.stargazers_count,0),'Stars earned']].forEach(([v,l]) => {
      const d = el('div','', 'card'); d.append(el('span',v,'num'), el('span',l)); $('#stats').append(d);
    });
    own.slice(0,6).forEach(p => {
      const d = el('article','','card'), a = el('a',p.name);
      a.href = p.html_url; a.target = '_blank'; a.rel = 'noopener';
      const h = el('h3',''); h.append(a);
      d.append(h, el('small', `${p.language || 'Other'} · updated ${new Date(p.pushed_at).toLocaleDateString('en-IN')}`), el('p', p.description || 'No description yet.'));
      $('#repos').append(d);
    });
    $('#status').textContent = own.length ? 'Most recently updated repositories' : 'No public repositories yet.';
  } catch {
    $('#status').innerHTML = 'GitHub data could not load right now. <a href="https://github.com/NIKHIL202424" target="_blank" rel="noopener">View the profile on GitHub</a>.';
  }
})();

solve();
frame();
</script>
</body>
</html>
