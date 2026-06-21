<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Bizerte Beach Tennis</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@500;700;900&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
<script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-database-compat.js"></script>
<style>
:root{
  --ink:#13161c;          /* deep sea ink */
  --char:#232730;         /* charcoal from logo */
  --sand:#FBF6EC;         /* page sand */
  --sand2:#F2E8D2;        /* deeper sand */
  --line:#E4D8BC;
  --sun:#F4B860;          /* amber sun */
  --sun-d:#E8983B;        /* deep amber */
  --foam:#ffffff;
  --or:#E5AE36; --or-d:#7a5c12;
  --argent:#A9B2C0; --argent-d:#5a626f;
  --bronze:#C77B43; --bronze-d:#6e3d1c;
  --cuivre:#A85636; --cuivre-d:#5c2c19;
  --good:#2f9e6f; --bad:#cf4b3c;
  --r:14px;
  --shadow:0 18px 40px -22px rgba(19,22,28,.5);
  --disp:'Archivo',system-ui,sans-serif;
  --body:'Inter',system-ui,sans-serif;
  --mono:'JetBrains Mono',ui-monospace,monospace;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;font-family:var(--body);color:var(--ink);background:var(--sand);
  -webkit-font-smoothing:antialiased;line-height:1.55;
}
h1,h2,h3{font-family:var(--disp);margin:0;line-height:1.02;letter-spacing:-.01em}
a{color:inherit}
button{font-family:var(--body);cursor:pointer}
.wrap{max-width:1180px;margin:0 auto;padding:0 22px}
.eyebrow{font-family:var(--disp);font-weight:700;text-transform:uppercase;letter-spacing:.28em;font-size:.72rem;color:var(--sun-d)}

/* ---------- NAV ---------- */
.nav{position:sticky;top:0;z-index:50;background:rgba(251,246,236,.82);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
.nav .wrap{display:flex;align-items:center;gap:18px;height:64px}
.nav .brand{display:flex;align-items:center;gap:10px;font-family:var(--disp);font-weight:900;letter-spacing:.02em}
.nav .brand img{height:34px;width:auto}
.nav .links{margin-left:auto;display:flex;gap:6px;align-items:center}
.nav a.lnk{padding:9px 13px;border-radius:9px;font-weight:600;font-size:.92rem;text-decoration:none;color:var(--char)}
.nav a.lnk:hover{background:var(--sand2)}
.btn{border:none;border-radius:11px;padding:11px 18px;font-weight:700;font-size:.92rem;transition:.15s transform,.15s box-shadow}
.btn:active{transform:translateY(1px)}
.btn-sun{background:linear-gradient(180deg,var(--sun),var(--sun-d));color:#3a2606;box-shadow:0 10px 22px -12px rgba(232,152,59,.9)}
.btn-ink{background:var(--ink);color:var(--sand)}
.btn-ghost{background:transparent;border:1.5px solid var(--line);color:var(--char)}
.btn-ghost:hover{border-color:var(--sun-d)}
.btn-sm{padding:8px 12px;font-size:.82rem;border-radius:9px}
.btn[disabled]{opacity:.45;cursor:not-allowed}

/* ---------- HERO ---------- */
.hero{position:relative;overflow:hidden;background:
   radial-gradient(120% 90% at 50% -20%, #20242d 0%, #13161c 55%, #0d0f14 100%);
   color:var(--sand);padding:30px 0 0}
.hero .wrap{position:relative;z-index:2;text-align:center;padding-top:34px}
.sun-glow{position:absolute;inset:0;background:radial-gradient(closest-side,rgba(244,184,96,.32),transparent 70%);
  width:560px;height:560px;left:50%;top:-150px;transform:translateX(-50%);pointer-events:none;z-index:1}
.hero-logo{width:min(380px,80vw);height:auto;display:block;margin:0 auto;
  filter:drop-shadow(0 16px 34px rgba(0,0,0,.4));
  animation:rise .9s cubic-bezier(.2,.7,.2,1) both}
@keyframes rise{from{opacity:0;transform:translateY(24px) scale(.97)}to{opacity:1;transform:none}}
.hero h1{font-size:clamp(2.1rem,6vw,4rem);font-weight:900;margin:18px auto 0;max-width:14ch;text-transform:uppercase}
.hero h1 .am{color:var(--sun)}
.hero p.lead{max-width:60ch;margin:16px auto 0;color:#d9d2c4;font-size:1.06rem}
.hero .cta{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;margin:26px 0 0}
.hero-stats{display:flex;gap:0;justify-content:center;flex-wrap:wrap;margin:34px auto 0;max-width:760px;
  border-top:1px solid rgba(255,255,255,.1)}
.hero-stats .st{flex:1;min-width:140px;padding:20px 14px;border-right:1px solid rgba(255,255,255,.08)}
.hero-stats .st:last-child{border-right:none}
.hero-stats .n{font-family:var(--disp);font-weight:900;font-size:1.7rem;color:var(--sun)}
.hero-stats .l{font-size:.78rem;text-transform:uppercase;letter-spacing:.14em;color:#b6ae9e;margin-top:3px}
.wave{display:block;width:100%;height:70px;margin-top:30px}

/* ---------- SECTIONS ---------- */
section{padding:74px 0}
.sec-head{display:flex;flex-direction:column;gap:10px;margin-bottom:34px}
.sec-head h2{font-size:clamp(1.7rem,4vw,2.6rem);font-weight:900;text-transform:uppercase}
.sec-head p{margin:0;max-width:62ch;color:#5b5648}

.medals{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
.medal{border-radius:var(--r);padding:22px 18px;color:#fff;position:relative;overflow:hidden;box-shadow:var(--shadow)}
.medal h3{font-size:1.25rem;text-transform:uppercase;letter-spacing:.04em}
.medal .pl{font-family:var(--mono);font-weight:700;font-size:.86rem;opacity:.95;margin-top:6px}
.medal p{font-size:.86rem;margin:12px 0 0;opacity:.92;line-height:1.5}
.medal .ring{position:absolute;right:-30px;top:-30px;width:120px;height:120px;border-radius:50%;border:14px solid rgba(255,255,255,.16)}
.m-or{background:linear-gradient(160deg,#f0c54e,#b6850f)}
.m-ar{background:linear-gradient(160deg,#c3cad6,#727c8c)}
.m-br{background:linear-gradient(160deg,#d68a4f,#8a4d27)}
.m-cu{background:linear-gradient(160deg,#bb6845,#6e3320)}

.rules{display:grid;grid-template-columns:1.1fr .9fr;gap:22px;margin-top:30px}
.card{background:var(--foam);border:1px solid var(--line);border-radius:var(--r);padding:24px;box-shadow:var(--shadow)}
.card h3{font-size:1.15rem;text-transform:uppercase;margin-bottom:14px;color:var(--char)}
.rule-list{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:12px}
.rule-list li{display:flex;gap:12px;font-size:.95rem}
.rule-list .b{flex:0 0 auto;width:30px;height:30px;border-radius:8px;background:var(--sand2);color:var(--sun-d);
  display:grid;place-items:center;font-family:var(--mono);font-weight:700;font-size:.8rem}
.flowstep{display:flex;align-items:center;gap:10px;font-size:.9rem;padding:10px 0;border-bottom:1px dashed var(--line)}
.flowstep:last-child{border-bottom:none}
.pill{font-family:var(--mono);font-size:.72rem;font-weight:700;padding:4px 9px;border-radius:20px;color:#fff;white-space:nowrap}
.p-or{background:#bd8c12}.p-ar{background:#6b7382}.p-br{background:#9a572d}.p-cu{background:#7e4128}.p-q{background:var(--char)}

/* ---------- RESTRICTED ---------- */
.locked-banner{background:linear-gradient(180deg,#1a1e26,#13161c);color:var(--sand);border-radius:18px;padding:6px;box-shadow:var(--shadow)}
.locked-inner{border:1px dashed rgba(255,255,255,.16);border-radius:14px;padding:38px 26px;text-align:center}
.lock-ico{width:54px;height:54px;border-radius:14px;background:rgba(244,184,96,.15);display:inline-grid;place-items:center;margin-bottom:8px}
.gate{max-width:380px;margin:18px auto 0;display:flex;gap:10px}
.gate input{flex:1;padding:13px 15px;border-radius:11px;border:1px solid rgba(255,255,255,.16);background:rgba(255,255,255,.05);color:#fff;font-size:1rem}
.gate input::placeholder{color:#8a8576}
.hint{font-size:.8rem;color:#9a9484;margin-top:12px}
.reset-link{display:inline-block;margin-top:18px;background:none;border:none;color:#ffb4a8;font-size:.82rem;
  text-decoration:underline;cursor:pointer;padding:6px 0}
.ver-tag{font-family:var(--mono);font-size:.68rem;color:#5f5a4c;margin-top:14px}
.gate-err{color:#ffb4a8;font-size:.85rem;min-height:1.1em;margin-top:8px}

/* console */
#console{display:none}
.console-bar{position:sticky;top:64px;z-index:30;background:var(--ink);color:var(--sand);border-radius:14px;
  padding:12px 16px;display:flex;align-items:center;gap:12px;flex-wrap:wrap;box-shadow:var(--shadow)}
.console-bar .live{display:flex;align-items:center;gap:7px;font-size:.82rem;color:#cfe9da}
.dot{width:9px;height:9px;border-radius:50%;background:var(--good);box-shadow:0 0 0 0 rgba(47,158,111,.6);animation:pulse 1.8s infinite}
@keyframes pulse{0%{box-shadow:0 0 0 0 rgba(47,158,111,.55)}70%{box-shadow:0 0 0 8px rgba(47,158,111,0)}100%{box-shadow:0 0 0 0 rgba(47,158,111,0)}}
.console-bar .spacer{margin-left:auto;display:flex;gap:8px;flex-wrap:wrap}
.tabs{display:flex;gap:6px;margin:22px 0 18px;flex-wrap:wrap}
.tab{padding:10px 16px;border-radius:10px;border:1px solid var(--line);background:var(--foam);font-weight:700;font-size:.9rem;color:var(--char)}
.tab.active{background:var(--ink);color:var(--sand);border-color:var(--ink)}
.panel{display:none}
.panel.active{display:block;animation:fade .25s ease}
@keyframes fade{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:none}}

/* teams */
.field-row{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:14px}
.field-row input{padding:11px 13px;border-radius:10px;border:1px solid var(--line);font-size:.95rem;background:#fff}
.field-row input.t{flex:1;min-width:200px}
.field-row input.s{width:96px}
.team-table{width:100%;border-collapse:collapse;font-size:.92rem}
.team-table th,.team-table td{text-align:left;padding:9px 10px;border-bottom:1px solid var(--line)}
.team-table th{font-size:.74rem;text-transform:uppercase;letter-spacing:.1em;color:#7a745f}
.seed-badge{font-family:var(--mono);font-weight:700;background:var(--sand2);border-radius:7px;padding:2px 8px;font-size:.8rem}
.x-btn{background:none;border:none;color:var(--bad);font-weight:700;font-size:1rem}
.note{background:var(--sand2);border-radius:10px;padding:12px 14px;font-size:.88rem;color:#6b6450;margin-top:14px}
.note.warn{background:#fbe7df;color:#8a3324}

/* MODAL IMPORT */
.modal-mask {
  position: fixed; z-index: 9998; top: 0; left: 0; width: 100%; height: 100%;
  background-color: rgba(0, 0, 0, 0.5); display: grid; place-items: center;
  opacity: 0; pointer-events: none; transition: opacity 0.3s ease;
}
.modal-mask.open { opacity: 1; pointer-events: auto; }
.modal-container {
  background: var(--foam); border-radius: var(--r); padding: 24px;
  width: min(500px, 90vw); box-shadow: var(--shadow);
}
.modal-container textarea {
  width: 100%; height: 160px; padding: 12px; border-radius: 10px;
  border: 1px solid var(--line); font-family: var(--body); font-size: 0.95rem; margin: 12px 0;
}

/* bracket */
.draw-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:22px}
.col-title{font-family:var(--disp);font-weight:900;text-transform:uppercase;font-size:.95rem;letter-spacing:.05em;
  padding:8px 12px;border-radius:9px;color:#fff;display:inline-flex;align-items:center;gap:8px;margin-bottom:12px}
.ct-q{background:var(--char)}.ct-or{background:#bd8c12}.ct-ar{background:#6b7382}.ct-br{background:#9a572d}.ct-cu{background:#7e4128}
.mcard{background:var(--foam);border:1px solid var(--line);border-radius:12px;padding:11px 12px;margin-bottom:12px;box-shadow:0 8px 18px -16px rgba(0,0,0,.4)}
.mcard .lbl{font-size:.7rem;text-transform:uppercase;letter-spacing:.1em;color:#8a8264;margin-bottom:6px;display:flex;justify-content:space-between;align-items:center}
.mteam{display:flex;align-items:center;gap:8px;padding:5px 0;font-size:.92rem}
.mteam .seed{font-family:var(--mono);font-size:.72rem;color:#9a917a;width:24px}
.mteam .nm{flex:1;font-weight:600}
.mteam .gm{font-family:var(--mono);font-weight:700}
.mteam.win .nm{color:var(--good)}
.mteam.win .gm{color:var(--good)}
.mteam.tbd .nm{color:#b3ab94;font-weight:500;font-style:italic}
.tag-bye{font-size:.66rem;background:var(--sand2);color:#8a6a1c;padding:2px 7px;border-radius:20px;font-weight:700}
.status-chip{font-size:.66rem;font-weight:700;padding:2px 8px;border-radius:20px}
.s-ready{background:#dff3e9;color:#1f6e4a}.s-pending{background:#eee9da;color:#8a8264}.s-done{background:#e7eaf0;color:#48506a}

/* scoreboard */
.score-wrap{max-width:680px;margin:0 auto}
.sb{background:linear-gradient(180deg,#1a1e26,#12151b);color:var(--sand);border-radius:18px;padding:20px;box-shadow:var(--shadow)}
.sb .meta{display:flex;justify-content:space-between;align-items:center;font-size:.78rem;color:#a9a290;text-transform:uppercase;letter-spacing:.1em;margin-bottom:14px}
.sb-row{display:grid;grid-template-columns:1fr auto auto;align-items:center;gap:14px;padding:14px 12px;border-radius:12px}
.sb-row+.sb-row{margin-top:8px}
.sb-row.serve{background:rgba(244,184,96,.10)}
.sb-name{font-family:var(--disp);font-weight:700;font-size:1.15rem;display:flex;align-items:center;gap:9px}
.serve-ball{width:10px;height:10px;border-radius:50%;background:var(--sun);box-shadow:0 0 10px var(--sun);opacity:0;flex:0 0 auto}
.sb-row.serve .serve-ball{opacity:1}
.sets-cell{display:flex;gap:6px}
.set-box{font-family:var(--mono);font-weight:700;font-size:1.15rem;width:30px;height:38px;border-radius:8px;background:rgba(255,255,255,.07);display:grid;place-items:center}
.set-box.cur{background:rgba(244,184,96,.2);color:var(--sun)}
.pt-cell{position:relative;min-width:84px;text-align:center}
.pt-big{font-family:var(--mono);font-weight:700;font-size:2.2rem;line-height:1;color:#fff}
.pt-tb{position:absolute;top:-6px;right:-2px;font-family:var(--mono);font-weight:700;font-size:.95rem;
  color:#0d0f14;background:var(--sun);border-radius:7px;padding:1px 7px;line-height:1.2;box-shadow:0 4px 10px rgba(0,0,0,.4)}
.pd-flag{display:inline-block;font-family:var(--mono);font-size:.6rem;color:#0d0f14;background:#ff9d6b;border-radius:5px;padding:1px 5px;margin-left:6px;vertical-align:middle}
.sb-controls{display:flex;gap:10px;margin-top:16px}
.pt-btn{flex:1;padding:16px;border-radius:12px;border:none;font-family:var(--disp);font-weight:900;font-size:1rem;text-transform:uppercase;
  background:linear-gradient(180deg,var(--sun),var(--sun-d));color:#3a2606}
.sb-foot{display:flex;justify-content:space-between;align-items:center;margin-top:14px;gap:10px;flex-wrap:wrap}
.sb-foot .info{font-size:.8rem;color:#a9a290}
.side-tag{font-family:var(--mono);font-size:.62rem;font-weight:700;color:#0d0f14;background:#cbd3df;border-radius:6px;padding:1px 6px;text-transform:uppercase;letter-spacing:.04em}
.sb-banner{background:rgba(255,157,107,.14);border:1px solid rgba(255,157,107,.4);color:#ffd9c6;border-radius:10px;padding:10px 12px;font-size:.82rem;margin-bottom:12px;line-height:1.45}
.toss-head{font-family:var(--disp);font-weight:700;font-size:1.15rem;text-align:center;color:var(--sand);margin:6px 0 18px}
.toss-q{text-align:center;font-size:.98rem;color:#dcd5c7;margin:0 0 16px}
.toss-btns{display:flex;gap:12px;justify-content:center;flex-wrap:wrap}
.toss-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.toss-b{flex:1;min-width:150px;padding:15px 16px;border-radius:12px;border:1.5px solid rgba(244,184,96,.45);
  background:rgba(244,184,96,.08);color:var(--sand);font-family:var(--disp);font-weight:700;font-size:.95rem;transition:.15s}
.toss-b:hover{background:linear-gradient(180deg,var(--sun),var(--sun-d));color:#3a2606;border-color:transparent}
.toss-foot{text-align:center;font-size:.74rem;color:#8a8576;margin-top:18px}
.matchlist{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:12px;margin-bottom:24px}
.msel{text-align:left;background:var(--foam);border:1px solid var(--line);border-radius:12px;padding:12px 14px;width:100%}
.msel.sel{border-color:var(--sun-d);box-shadow:0 0 0 2px rgba(232,152,59,.25)}
.msel .mt{font-size:.7rem;text-transform:uppercase;letter-spacing:.08em;color:#8a8264;display:flex;justify-content:space-between}
.msel .vs{font-weight:700;margin-top:5px;font-size:.92rem}

/* standings */
.stand-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}
.stand-card{border-radius:14px;overflow:hidden;border:1px solid var(--line);box-shadow:var(--shadow);background:#fff}
.stand-head{padding:12px 16px;color:#fff;font-family:var(--disp);font-weight:900;text-transform:uppercase;display:flex;justify-content:space-between;align-items:center}
.stand-row{display:flex;align-items:center;gap:12px;padding:10px 16px;border-bottom:1px solid var(--line);font-size:.92rem}
.stand-row:last-child{border-bottom:none}
.rank{font-family:var(--mono);font-weight:700;width:34px;color:var(--sun-d)}
.rank.r1{color:#cf9d10}
.empty-state{text-align:center;padding:50px 20px;color:#8a8264}
.empty-state svg{opacity:.4;margin-bottom:10px}

footer{background:var(--ink);color:#b6ae9e;padding:40px 0;text-align:center;font-size:.86rem}
footer img{height:38px;margin-bottom:14px;background:var(--sand);padding:8px 12px;border-radius:12px}

/* toast */
#toast{position:fixed;bottom:22px;left:50%;transform:translateX(-50%) translateY(20px);background:var(--ink);color:#fff;
  padding:12px 20px;border-radius:12px;font-weight:600;font-size:.9rem;opacity:0;pointer-events:none;transition:.25s;z-index:200;box-shadow:var(--shadow)}
#toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

@media (max-width:860px){
  .rules{grid-template-columns:1fr}
  .medals{grid-template-columns:repeat(2,1fr)}
  .stand-grid{grid-template-columns:1fr}
  .nav .links a.lnk{display:none}
}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}

/* print */
@media print{
  .nav,.hero .cta,.hero-stats,.console-bar,.tabs,.sb-controls,.sb-foot,footer,#toast,.no-print{display:none!important}
  body{background:#fff}
  section{padding:10px 0}
  .mcard,.stand-card,.card{box-shadow:none;break-inside:avoid}
  .print-only{display:block!important}
}
.print-only{display:none}

/* ===== MODE PROJECTION ===== */
#projection{position:fixed;inset:0;z-index:2000;background:radial-gradient(120% 90% at 50% -10%,#20242d,#0d0f14 60%,#080a0d);
  color:var(--sand);display:none;flex-direction:column;padding:clamp(10px,1.6vw,26px)}
#projection.on{display:flex}
.pj-head{display:flex;align-items:center;gap:18px;flex:0 0 auto;padding-bottom:clamp(8px,1.2vh,16px);border-bottom:1px solid rgba(255,255,255,.1)}
.pj-head img{height:clamp(34px,5.5vh,64px);width:auto}
.pj-title{font-family:var(--disp);font-weight:900;text-transform:uppercase;letter-spacing:.02em;font-size:clamp(1rem,2.4vw,2rem);line-height:1}
.pj-round{margin-left:auto;display:flex;align-items:center;gap:10px}
.pj-round .name{font-family:var(--disp);font-weight:900;text-transform:uppercase;font-size:clamp(1rem,2.2vw,1.9rem);
  padding:6px 16px;border-radius:10px;color:#0d0f14}
.pj-clock{font-family:var(--mono);font-weight:700;font-size:clamp(.9rem,1.6vw,1.4rem);color:#cbd3df;min-width:5ch;text-align:right}
.pj-ctrl{display:flex;gap:6px;margin-left:14px}
.pj-ctrl button{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.16);color:var(--sand);
  border-radius:9px;padding:7px 11px;font-size:.9rem;font-weight:700;cursor:pointer}
.pj-ctrl button:hover{background:rgba(244,184,96,.2)}
.pj-ctrl button.act{background:var(--sun);color:#3a2606;border-color:transparent}
.pj-grid{flex:1 1 auto;min-height:0;display:grid;gap:clamp(8px,1.2vw,18px);margin:clamp(8px,1.4vh,18px) 0;
  grid-auto-rows:1fr;overflow:hidden}
.pj-tile{background:linear-gradient(180deg,#1a1e27,#11151b);border:1px solid rgba(255,255,255,.08);border-radius:16px;
  padding:clamp(10px,1.4vw,22px);display:flex;flex-direction:column;justify-content:center;gap:clamp(6px,1vh,14px);min-height:0}
.pj-tile .lbl{display:flex;justify-content:space-between;align-items:center;font-family:var(--disp);font-weight:700;
  text-transform:uppercase;letter-spacing:.06em;font-size:clamp(.6rem,1vw,1rem);color:#8a8264}
.pj-st{font-family:var(--mono);font-weight:700;font-size:clamp(.55rem,.85vw,.85rem);padding:2px 9px;border-radius:20px}
.pj-st.live{background:#3a1e12;color:#ffb27a}.pj-st.done{background:#16361f;color:#7ee0a0}.pj-st.wait{background:#23262e;color:#9aa0ac}
.pj-row{display:grid;grid-template-columns:auto 1fr auto auto;align-items:center;gap:clamp(8px,1.2vw,16px)}
.pj-dot{width:clamp(10px,1.1vw,16px);height:clamp(10px,1.1vw,16px);border-radius:50%;background:var(--sun);box-shadow:0 0 12px var(--sun);opacity:0;flex:0 0 auto}
.pj-row.srv .pj-dot{opacity:1}
.pj-nm{font-family:var(--disp);font-weight:700;font-size:clamp(1rem,2vw,2.3rem);line-height:1.05;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.pj-row.win .pj-nm{color:#8ef0b2}
.pj-sets{display:flex;gap:clamp(3px,.4vw,6px)}
.pj-sets .b{font-family:var(--mono);font-weight:700;font-size:clamp(.9rem,1.5vw,1.6rem);min-width:clamp(20px,2vw,34px);
  text-align:center;background:rgba(255,255,255,.06);border-radius:7px;padding:2px 0}
.pj-sets .b.cur{background:rgba(244,184,96,.18);color:var(--sun)}
.pj-pt{position:relative;font-family:var(--mono);font-weight:700;font-size:clamp(1.6rem,3.4vw,4.4rem);line-height:1;min-width:clamp(54px,6vw,120px);text-align:right}
.pj-pt .tb{position:absolute;top:-.4em;right:-.2em;font-size:.42em;background:var(--sun);color:#0d0f14;border-radius:7px;padding:0 .4em}
.pj-tile.finished{opacity:.78}
.pj-empty{grid-column:1/-1;display:grid;place-items:center;color:#8a8264;font-size:clamp(1rem,2vw,1.6rem);text-align:center}

/* Zone Partenaires Optimisée */
.pj-partners{position:relative;flex:0 0 auto;border-top:1px solid rgba(255,255,255,.1);padding-top:clamp(8px,1.4vh,16px);
  display:flex;align-items:center;gap:clamp(10px,2vw,40px);justify-content:center;flex-wrap:wrap;
  min-height:clamp(64px,12vh,140px)}
.pj-partners .ttl{position:absolute;left:clamp(10px,1.6vw,26px);font-family:var(--disp);font-weight:700;
  text-transform:uppercase;letter-spacing:.2em;font-size:clamp(.55rem,.9vw,.8rem);color:#6f6a5c}
.pj-partners img{height:clamp(46px,9vh,100px);width:auto;max-width:clamp(120px,16vw,240px);object-fit:contain;opacity:.92}
.pj-partner-chip{font-family:var(--disp);font-weight:700;color:#cbd3df;border:1px dashed rgba(255,255,255,.25);
  border-radius:12px;padding:clamp(8px,1.4vh,16px) clamp(14px,2vw,28px);font-size:clamp(.8rem,1.4vw,1.3rem)}
@media (max-width:700px){.pj-ctrl button span{display:none}}
</style>
</head>
<body>

<nav class="nav"><div class="wrap">
  <span class="brand"><img id="navlogo" alt=""/> BIZERTE<span style="color:var(--sun-d)">·</span>BEACH TENNIS</span>
  <span class="links">
    <a class="lnk" href="#format">Format</a>
    <a class="lnk" href="#tableaux">Tableaux</a>
    <button class="btn btn-sun btn-sm" onclick="document.getElementById('prive').scrollIntoView()">🔒admin</button>
  </span>
</div></nav>

<header class="hero">
  <div class="sun-glow"></div>
  <div class="wrap">
    <img id="herologo" class="hero-logo" alt=""/>
    <p class="eyebrow" style="color:var(--sun)">Bizerte Beach Tennis 2026</p>
    <h1>Le beach tennis <span class="am">au cœur de Bizerte</span></h1>
    <p class="lead">Un format flash de 30 minutes par match, un classement complet, et un arbitrage en direct. Tout le monde joue jusqu'au bout — de l'OR au CUIVRE.</p>
    <div class="cta">
      <button class="btn btn-sun" onclick="document.getElementById('tableaux').scrollIntoView()">Voir les tableaux en direct</button>
      <button class="btn btn-ghost" style="color:var(--sand);border-color:rgba(255,255,255,.25)" onclick="document.getElementById('prive').scrollIntoView()">Espace arbitres</button>
    </div>
    <div class="hero-stats">
      <div class="st"><div class="n">30′</div><div class="l">Max par match</div></div>
      <div class="st"><div class="n">4</div><div class="l">Tableaux médaille</div></div>
      <div class="st"><div class="n">1→...</div><div class="l">Classement complet</div></div>
      <div class="st"><div class="n">No-Ad</div><div class="l">Point décisif mixte</div></div>
    </div>
  </div>
  <svg class="wave" viewBox="0 0 1440 70" preserveAspectRatio="none"><path fill="#FBF6EC" d="M0,40 C240,5 360,5 600,35 C840,65 960,65 1200,38 C1320,25 1380,25 1440,32 L1440,70 L0,70 Z"/></svg>
</header>

<section id="format">
  <div class="wrap">
    <div class="sec-head">
      <span class="eyebrow">Le principe</span>
      <h2>Format « 4CAT »</h2>
      <p>Aucune équipe n'est éliminée. Après chaque ronde, on bascule vers le tableau qui correspond à son niveau du moment. Quatre tableaux, quatre métaux, et une place finale pour chacun.</p>
    </div>
    <div class="medals">
      <div class="medal m-or"><div class="ring"></div><h3>Or</h3><div class="pl">Places 1 – 4</div><p>Les vainqueurs de la ronde 1 puis des quarts. Le sommet du tournoi.</p></div>
      <div class="medal m-ar"><div class="ring"></div><h3>Argent</h3><div class="pl">Places 5 – 8</div><p>Vainqueurs en ronde 1, battus en quart de finale OR.</p></div>
      <div class="medal m-br"><div class="ring"></div><h3>Bronze</h3><div class="pl">Places 9 – 12</div><p>Battus en ronde 1, puis vainqueurs de leur quart BRONZE.</p></div>
      <div class="medal m-cu"><div class="ring"></div><h3>Cuivre</h3><div class="pl">Places 13 – ...</div><p>Battus en ronde 1 et en quart. On joue quand même son classement.</p></div>
    </div>

    <div class="rules">
      <div class="card">
        <h3>Règles d'un match · Flash 30 min</h3>
        <ul class="rule-list">
          <li><span class="b">1</span><span><b>2 sets de 4 jeux.</b> Première équipe à 4 jeux remporte le set. À 3-3, on joue un <b>tie-break en 5 points</b>.</span></li>
          <li><span class="b">2</span><span><b>Point décisif (No-Ad) à 40-40.</b> L'équipe qui relance choisit le côté. Règle mixte stricte : l'homme sert sur l'homme, la femme sur la femme.</span></li>
          <li><span class="b">3</span><span><b>Super tie-break en 7 points</b> (2 points d'écart) si chaque équipe a gagné un set.</span></li>
          <li><span class="b">4</span><span>Comptage classique <b>15 / 30 / 40 / Jeu</b>. En tie-break, (1, 2, 3…).</span></li>
        </ul>
      </div>
      <div class="card">
        <h3>L'aiguillage</h3>
        <div class="flowstep"><span class="pill p-q">Ronde 1</span> Vainqueur → <span class="pill p-or">OR</span> · Perdant → <span class="pill p-br">BRONZE</span></div>
        <div class="flowstep"><span class="pill p-or">Quart OR</span> Vainqueur reste <span class="pill p-or">OR</span> · Perdant → <span class="pill p-ar">ARGENT</span></div>
        <div class="flowstep"><span class="pill p-br">Quart BRONZE</span> Vainqueur reste <span class="pill p-br">BRONZE</span> · Perdant → <span class="pill p-cu">CUIVRE</span></div>
        <div class="flowstep">D'autres rondes de classement suivent pour chaque position.</div>
      </div>
    </div>
  </div>
</section>

<section id="tableaux" style="background:#fff; border-top:1px solid var(--line); border-bottom:1px solid var(--line)">
  <div class="wrap">
    <div class="sec-head">
      <span class="eyebrow">Direct live</span>
      <h2>Arbres & Tableaux de Résultats</h2>
      <p>Suivez l'évolution des matchs en temps réel. Les scores affichés ci-dessous proviennent en direct de la chaise d'arbitrage.</p>
    </div>
    
    <div class="tabs no-print">
      <button class="tab active" id="tab-bracket" onclick="switchPubTab('bracket')">Arbre du Tournoi</button>
      <button class="tab" id="tab-results" onclick="switchPubTab('results')">Classement Final Général</button>
    </div>

    <div class="panel active" id="pub-panel-bracket">
      <div class="draw-grid" id="publicBracket"></div>
    </div>

    <div class="panel" id="pub-panel-results">
      <div class="stand-grid" id="publicStandings"></div>
    </div>
  </div>
</section>

<section id="prive">
  <div class="wrap">
    <div class="sec-head">
      <span class="eyebrow">Zone Protégée</span>
      <h2>Espace Arbitrage & Administration</h2>
      <p>Entrez le mot de passe pour accéder à la console de gestion, ajouter vos équipes ou arbitrer l'une des rencontres sur le terrain.</p>
    </div>

    <div class="locked-banner" id="gateBlock">
      <div class="locked-inner">
        <div class="lock-ico">🔒</div>
        <h3>Code d'accès requis</h3>
        <p class="hint" style="margin:4px 0 12px">Entrez le code organisateur ou arbitre pour déverrouiller l'interface.</p>
        <div class="gate">
          <input type="password" id="gatePass" placeholder="••••••••" onkeydown="if(event.key==='Enter')checkGate()"/>
          <button class="btn btn-sun" onclick="checkGate()">Valider</button>
        </div>
        <div class="gate-err" id="gateErr"></div>
      </div>
    </div>

    <div id="console">
      <div class="console-bar">
        <div class="live"><span class="dot"></span> <b>CONSOLE ACTIVÉE</b> (Mode Synchro Firebase connecté)</div>
        <div class="spacer">
          <button class="btn btn-ghost btn-sm" style="color:#fff" onclick="toggleProjection(true)">📺 Ouvrir l'Écran Géant</button>
          <button class="btn btn-ghost btn-sm" style="color:#ffb4a8;border-color:rgba(255,255,255,.2)" onclick="resetAllDataClick()">⚠️ Réinitialiser Tout</button>
          <button class="btn btn-ink btn-sm" style="border:1px solid var(--line)" onclick="lockConsole()">Se déconnecter</button>
        </div>
      </div>

      <div class="tabs">
        <button class="tab active" id="tab-teams" onclick="switchTab('teams')">1. Équipes (<span id="countTeams">0</span>)</button>
        <button class="tab" id="tab-draw" onclick="switchTab('draw')">2. Générer l'Arbre</button>
        <button class="tab" id="tab-score" onclick="switchTab('score')">3. Feuille de Match / Arbitrage</button>
      </div>

      <div class="panel active" id="panel-teams">
        <div class="card">
          <h3>Inscrire une nouvelle équipe</h3>
          <div class="field-row">
            <input type="text" id="inTeam" class="t" placeholder="Nom des joueurs (ex: Zaghouani / Melek)"/>
            <input type="number" id="inSeed" class="s" placeholder="Tête de s. (optionnel)" min="1"/>
            <button class="btn btn-ink" onclick="clickAddTeam()">Inscrire</button>
          </div>
          <div style="display:flex; gap:10px; margin-top:5px; flex-wrap:wrap">
            <button class="btn btn-ghost btn-sm" onclick="seedDemoData()">⚡ Charger 16 équipes de test</button>
            <button class="btn btn-sun btn-sm" onclick="openImportModal()">📥 Importer une liste d'équipes</button>
          </div>

          <h3 style="margin-top:24px">Liste des Équipes</h3>
          <table class="team-table">
            <thead>
              <tr><th>Pos</th><th>Équipe</th><th>Tête de Série</th><th style="text-align:right">Action</th></tr>
            </thead>
            <tbody id="teamRows"></tbody>
          </table>
        </div>
      </div>

      <div class="panel" id="panel-draw">
        <div class="card">
          <h3>Génération de l'arbre (Format 4CAT)</h3>
          <p style="font-size:.9rem; color:#5b5648">
            Pour lancer le tournoi, vous devez disposer idéalement de 16 équipes (ou format réduit). 
            La génération placera automatiquement les têtes de séries de façon équilibrée dans le tableau de la Ronde 1.
          </p>
          <div style="display:flex; gap:12px; align-items:center; flex-wrap:wrap">
            <label style="font-weight:600; font-size:.9rem">Format cible :
              <select id="drawSizeSelect" style="padding:8px; border-radius:8px; border:1px solid var(--line)">
                <option value="16">Tableau principal standard à 16 équipes</option>
                <option value="8">Tableau principal réduit à 8 équipes</option>
              </select>
            </label>
            <button class="btn btn-sun" onclick="clickGenerateDraw()">Générer le tableau</button>
            <button class="btn btn-ghost" onclick="exportBracketPDF()">📄 Exporter l'Arbre en PDF</button>
            <button class="btn btn-ghost" onclick="exportResultsPDF()">📄 Exporter le Classement en PDF</button>
          </div>
          <div class="note warn" id="drawWarn" style="display:none"></div>
        </div>
      </div>

      <div class="panel" id="panel-score">
        <div class="card" style="margin-bottom:18px">
          <h3>Sélectionnez le match à arbitrer sur le terrain</h3>
          <div class="matchlist" id="refMatchList"></div>
        </div>

        <div class="score-wrap" id="refScoreboardArea" style="display:none"></div>
      </div>
    </div>
  </div>
</section>

<!-- MODAL BOX COMPATIBLE -->
<div class="modal-mask" id="importModal">
  <div class="modal-container">
    <h3 style="font-family:var(--disp); text-transform:uppercase; margin-bottom:6px">Importer une liste d'équipes</h3>
    <p style="font-size:0.85rem; color:#5b5648; margin:0">Ajoutez une équipe par ligne ou séparez-les par des virgules. Les lignes vides seront ignorées.</p>
    <textarea id="importArea" placeholder="Exemple:&#10;Zaghouani / Melek&#10;Equipe Tennis Club Bizerte&#10;Joueur A / Joueur B"></textarea>
    <div style="display:flex; gap:10px; justify-content:flex-end">
      <button class="btn btn-ghost btn-sm" onclick="closeImportModal()">Annuler</button>
      <button class="btn btn-sun btn-sm" onclick="executeImportTeams()">Injecter & préparer le tirage</button>
    </div>
  </div>
</div>

<div id="projection">
  <div class="pj-head">
    <span class="pj-title">BIZERTE BEACH TENNIS · LIVE SCREEN</span>
    <div class="pj-round"><span class="name" id="pjRoundName" style="background:var(--sun)">Ronde Active</span></div>
    <div class="pj-clock" id="pjClock">00:00</div>
    <div class="pj-ctrl"><button onclick="toggleProjection(false)">❌ Quitter</button></div>
  </div>
  
  <div class="pj-grid" id="pjGrid"></div>
  
  <div class="pj-partners">
    <span class="ttl">Nos Partenaires</span>
    <img src="logos/sponsor1.png" alt="Sponsor 1" onerror="this.style.display='none'" />
    <img src="logos/sponsor2.png" alt="Sponsor 2" onerror="this.style.display='none'" />
    <img src="logos/sponsor3.png" alt="Sponsor 2" onerror="this.style.display='none'" />
    <span class="pj-partner-chip">Wled B7ar 2026</span>
  </div>
</div>

<footer>
  <div class="wrap">
    <p style="font-weight:700;margin:0;color:var(--sand)">BIZERTE BEACH TENNIS © 2026</p>
    <p style="font-size:.75rem;margin:4px 0 0;opacity:.6">Développé pour une gestion de tournois fluides en temps réel</p>
    <div class="ver-tag" id="verTag">v9.2.0-firebase</div>
  </div>
</footer>

<div id="toast">Message</div>

<script>
const APP_VERSION = "v9.2.0-RTDB";

// Configuration Firebase fournie par l'utilisateur
const FIREBASE_CONFIG = {
  apiKey: "AIzaSyDxGKVi30koHfZA2Jq8cLtNExs1_QuEi8k",
  authDomain: "lablabino-faa64bizerta.firebaseapp.com",
  databaseURL: "https://lablabino-faa64bizerta.firebaseio.com",
  projectId: "lablabino-faa64bizerta",
  appId: "1:31781250296:web:70b295d7f1d3660a00c70d"
};

// Initialisation de Firebase
if (!firebase.apps.length) {
  firebase.initializeApp(FIREBASE_CONFIG);
}
const db = firebase.database();
const dbRef = db.ref("tournament_state");

/* ÉTAT REPRÉSENTATIF GLOBAL DE L'APPLICATION */
let S = {
  teams: [],      // {id, name, seed}
  rounds: {},     // 'R1', 'Q_OR', etc. -> tableau de matchs
  activeTab: 'teams',
  pubTab: 'bracket',
  unlocked: false
};

// Variables locales d'arbitrage
let activeMatchKey = null; 
let activeMatchIdx = null;

const PASS_HASH = "adminlablabi2026"; 

// Colonnes d'affichage du tableau
const COLS = [
  { key: 'R1', title: 'Ronde 1 (Huitième)' },
  { key: 'Q_OR', title: 'Quart OR' },
  { key: 'Q_AR', title: 'Quart ARGENT' },
  { key: 'Q_BR', title: 'Quart BRONZE' },
  { key: 'Q_CU', title: 'Quart CUIVRE' },
  { key: 'S_OR', title: 'Demi OR' },
  { key: 'S_AR', title: 'Demi ARGENT' },
  { key: 'S_BR', title: 'Demi BRONZE' },
  { key: 'S_CU', title: 'Demi CUIVRE' },
  { key: 'F_OR', title: 'Finale OR (Places 1-2)' },
  { key: 'F_AR', title: 'Finale ARGENT (Places 5-6)' },
  { key: 'F_BR', title: 'Finale BRONZE (Places 9-10)' },
  { key: 'F_CU', title: 'Finale CUIVRE (Places 13-14)' },
  { key: 'F3_OR', title: '3e Place OR (Places 3-4)' },
  { key: 'F3_AR', title: '7e Place AR (Places 7-8)' },
  { key: 'F3_BR', title: '11e Place BR (Places 11-12)' },
  { key: 'F3_CU', title: '15e Place CU (Places 15-16)' }
];

const TABLES = [
  { name: 'OR', from: 1, to: 4, range: 'Places 1 à 4' },
  { name: 'ARGENT', from: 5, to: 8, range: 'Places 5 à 8' },
  { name: 'BRONZE', from: 9, to: 12, range: 'Places 9 à 12' },
  { name: 'CUIVRE', from: 13, to: 16, range: 'Places 13 à 16' }
];

function $(id){ return document.getElementById(id); }

function toast(msg) {
  const t = $('toast'); if(!t) return;
  t.textContent = msg; t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}

/* ===================================================================
   FIREBASE REALTIME DB - SAUVEGARDE ET SYNCHRONISATION NETWORK
=================================================================== */

function save() {
  dbRef.set(S).catch(err => console.error("Erreur d'écriture Firebase:", err));
}

dbRef.on('value', (snapshot) => {
  const data = snapshot.val();
  if (data) {
    const oldUnlocked = S.unlocked;
    S = data;
    S.unlocked = oldUnlocked;
    if(!S.teams) S.teams = [];
    if(!S.rounds) S.rounds = {};
    refreshUI();
  }
});

function refreshUI() {
  renderBracketInto('publicBracket', true);
  renderStandings();
  
  if (S.unlocked) {
    $('gateBlock').style.display = 'none';
    $('console').style.display = 'block';
    
    const cT = $('countTeams'); if(cT) cT.textContent = S.teams.length;
    renderTeamRows();
    
    if (S.activeTab === 'score') {
      renderMatchList();
      if (activeMatchKey && !document.activeElement.classList.contains('pt-btn')) {
        renderRefereeMatch(activeMatchKey, activeMatchIdx);
      }
    }
  } else {
    $('gateBlock').style.display = 'block';
    $('console').style.display = 'none';
  }
  
  if ($('projection').classList.contains('on')) {
    drawProjectionGrid();
  }
}

/* ===================================================================
   ACCÈS CONSOLE & ONGLETS
=================================================================== */
function checkGate(){
  const p = $('gatePass').value;
  if(p.toLowerCase() === PASS_HASH) {
    S.unlocked = true;
    $('gateErr').textContent = "";
    refreshUI();
    toast("Console déverrouillée");
  } else {
    $('gateErr').textContent = "Code incorrect. Veuillez réessayer.";
  }
}
function lockConsole(){
  S.unlocked = false;
  $('gatePass').value = "";
  refreshUI();
}
function switchTab(name){
  S.activeTab = name;
  ['teams','draw','score'].forEach(t => {
    const tabBtn = $('tab-'+t); if(tabBtn) tabBtn.classList.toggle('active', t===name);
    const pan = $('panel-'+t); if(pan) pan.classList.toggle('active', t===name);
  });
  if(name==='score') renderMatchList();
}
function switchPubTab(name){
  S.pubTab = name;
  ['bracket','results'].forEach(t => {
    const tabBtn = $('tab-'+t); if(tabBtn) tabBtn.classList.toggle('active', t===name);
    const pan = $('pub-panel-'+t); if(pan) pan.classList.toggle('active', t===name);
  });
  if(name==='results') renderStandings();
  if(name==='bracket') renderBracketInto('publicBracket', true);
}

/* ===================================================================
   GESTION DES ÉQUIPES & IMPORTS
=================================================================== */
function teamName(id){
  if(id==='BYE') return 'BYE';
  const t = S.teams.find(x => x.id === id);
  return t ? t.name : `Équipe égarée (${id})`;
}
function clickAddTeam(){
  const nameIn = $('inTeam').value.trim();
  const seedIn = parseInt($('inSeed').value);
  if(!nameIn) { toast("Indiquez un nom d'équipe"); return; }
  
  const newId = 't-' + Math.random().toString(36).substr(2, 9);
  S.teams.push({
    id: newId,
    name: nameIn,
    seed: isNaN(seedIn) ? null : seedIn
  });
  $('inTeam').value = ""; $('inSeed').value = "";
  save();
  toast("Équipe inscrite avec succès");
}
function removeTeam(id){
  S.teams = S.teams.filter(x => x.id !== id);
  save();
  toast("Équipe supprimée");
}
function renderTeamRows(){
  const b = $('teamRows'); if(!b) return;
  b.innerHTML = "";
  if(S.teams.length === 0){
    b.innerHTML = `<tr><td colspan="4" class="empty-state">Aucune équipe inscrite pour le moment.</td></tr>`;
    return;
  }
  const sorted = [...S.teams].sort((a,b) => {
    if(a.seed !== null && b.seed !== null) return a.seed - b.seed;
    if(a.seed !== null) return -1;
    if(b.seed !== null) return 1;
    return 0;
  });
  sorted.forEach((t, index) => {
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td><span style="font-weight:600;color:#7a745f">${index + 1}</span></td>
      <td><b>${t.name}</b></td>
      <td>${t.seed ? `<span class="seed-badge">TS ${t.seed}</span>` : '<span style="color:#b3ab94">—</span>'}</td>
      <td style="text-align:right"><button class="x-btn" onclick="removeTeam('${t.id}')">❌</button></td>
    `;
    b.appendChild(tr);
  });
}
function seedDemoData(){
  S.teams = [];
  for(let i=1; i<=16; i++){
    S.teams.push({
      id: 'demo-'+i,
      name: `Paire Joueurs ${i} · Zarzouna`,
      seed: i <= 4 ? i : null
    });
  }
  save();
  toast("16 équipes de démonstration injectées");
}

/* FONCTIONS D'IMPORT DIRECT DE LISTES */
function openImportModal() {
  $('importArea').value = "";
  $('importModal').classList.add('open');
}
function closeImportModal() {
  $('importModal').classList.remove('open');
}
function executeImportTeams() {
  const rawText = $('importArea').value;
  // Découpage par ligne ou par virgule
  let rawLines = rawText.split(/[\n,]+/);
  let countAdded = 0;

  rawLines.forEach(line => {
    const cleanName = line.trim();
    if(cleanName.length > 1) {
      const newId = 't-' + Math.random().toString(36).substr(2, 9);
      S.teams.push({
        id: newId,
        name: cleanName,
        seed: null
      });
      countAdded++;
    }
  });

  if(countAdded > 0) {
    save();
    closeImportModal();
    toast(`${countAdded} équipes importées avec succès !`);
    switchTab('draw'); // Redirection automatique vers l'arbre pour lancer le tirage
  } else {
    toast("Aucune équipe valide trouvée dans la saisie.");
  }
}

/* ===================================================================
   MOTEUR DE TOURNOI - FORMAT FLASH OBLIGATOIRE (4CAT)
=================================================================== */
function createEmptyMatch(id, label, nextWin=null, nextLoss=null){
  return {
    id, label,
    tA: null, tB: null,
    status: 'pending',
    toss: null,
    score: {
      s1A:0, s1B:0,
      s2A:0, s2B:0,
      tb1:null, tb2:null,
      stbA:0, stbB:0,
      setA:0, setB:0,
      gA:0, gB:0, pA:'0', pB:'0',
      curSet: 1,
      finished: false, winner: null,
      history: [],
      noAdPD: false
    },
    nextWin, nextLoss
  };
}

function clickGenerateDraw(){
  const size = parseInt($('drawSizeSelect').value);
  const w = $('drawWarn');
  w.style.display = 'none';

  if(S.teams.length < 4){
    w.textContent = `Il vous faut au moins 4 équipes pour lancer l'arbre (Actuellement: ${S.teams.length}).`;
    w.style.display = 'block';
    return;
  }

  S.rounds = {};
  
  if(size === 16) {
    S.rounds['R1'] = [];
    for(let i=0; i<8; i++) {
      S.rounds['R1'].push(createEmptyMatch(`R1-M${i+1}`, `Ronde 1 · Match ${i+1}`, {key:'Q_OR', idx:Math.floor(i/2)}, {key:'Q_BR', idx:Math.floor(i/2)}));
    }
    S.rounds['Q_OR'] = []; S.rounds['Q_AR'] = []; S.rounds['Q_BR'] = []; S.rounds['Q_CU'] = [];
    for(let i=0; i<4; i++){
      S.rounds['Q_OR'].push(createEmptyMatch(`QOR-M${i+1}`, `¼ Or · M${i+1}`, {key:'S_OR', idx:Math.floor(i/2)}, {key:'S_AR', idx:Math.floor(i/2)}));
      S.rounds['Q_AR'].push(createEmptyMatch(`QAR-M${i+1}`, `¼ Argent · M${i+1}`, {key:'S_AR', idx:Math.floor(i/2)+2}, {key:'F3_AR', idx:Math.floor(i/2)}));
      S.rounds['Q_BR'].push(createEmptyMatch(`QBR-M${i+1}`, `¼ Bronze · M${i+1}`, {key:'S_BR', idx:Math.floor(i/2)}, {key:'S_CU', idx:Math.floor(i/2)}));
      S.rounds['Q_CU'].push(createEmptyMatch(`QCU-M${i+1}`, `¼ Cuivre · M${i+1}`, {key:'S_CU', idx:Math.floor(i/2)+2}, {key:'F3_CU', idx:Math.floor(i/2)}));
    }
    ['S_OR','S_AR','S_BR','S_CU'].forEach(rk => {
      S.rounds[rk] = [
        createEmptyMatch(`${rk}-M1`, `½ ${rk.replace('S_','')} · M1`, {key:'F_'+rk.replace('S_',''), idx:0}, {key:'F3_'+rk.replace('S_',''), idx:0}),
        createEmptyMatch(`${rk}-M2`, `½ ${rk.replace('S_','')} · M2`, {key:'F_'+rk.replace('S_',''), idx:0}, {key:'F3_'+rk.replace('S_',''), idx:0})
      ];
      if(rk==='S_AR') { S.rounds[rk][0].nextLoss={key:'F3_AR', idx:1}; S.rounds[rk][1].nextLoss={key:'F3_AR', idx:1}; }
      if(rk==='S_CU') { S.rounds[rk][0].nextLoss={key:'F3_CU', idx:1}; S.rounds[rk][1].nextLoss={key:'F3_CU', idx:1}; }
    });
    ['F_OR','F_AR','F_BR','F_CU','F3_OR','F3_AR','F3_BR','F3_CU'].forEach(rk => {
      S.rounds[rk] = [createEmptyMatch(`${rk}-M1`, rk.includes('F3') ? `Petite Finale ${rk.replace('F3_','')}` : `Grande Finale ${rk.replace('F_','')}`)];
    });

    const pool = [...S.teams];
    while(pool.length < 16) pool.push({id:'BYE', name:'BYE', seed:null});
    pool.sort((a,b) => {
      if(a.seed && b.seed) return a.seed - b.seed;
      if(a.seed) return -1; if(b.seed) return 1; return 0;
    });

    const order = [0, 15, 7, 8, 3, 12, 4, 11, 5, 10, 2, 13, 6, 9, 1, 14];
    for(let idx=0; idx<8; idx++){
      const pA = pool[order[idx*2]];
      const pB = pool[order[idx*2+1]];
      const m = S.rounds['R1'][idx];
      m.tA = pA.id; m.tB = pB.id;
      checkAndHandleBye(m, 'R1', idx);
    }
  } else {
    S.rounds['R1'] = [];
    for(let i=0; i<4; i++) {
      S.rounds['R1'].push(createEmptyMatch(`R1-M${i+1}`, `¼ de finale · Match ${i+1}`, {key:'S_OR', idx:Math.floor(i/2)}, {key:'S_BR', idx:Math.floor(i/2)}));
    }
    S.rounds['S_OR'] = [createEmptyMatch('SOR-M1','½ Or M1',{key:'F_OR',idx:0},{key:'F3_OR',idx:0}), createEmptyMatch('SOR-M2','½ Or M2',{key:'F_OR',idx:0},{key:'F3_OR',idx:0})];
    S.rounds['S_BR'] = [createEmptyMatch('SBR-M1','½ Bronze M1',{key:'F_BR',idx:0},{key:'F3_BR',idx:0}), createEmptyMatch('SBR-M2','½ Bronze M2',{key:'F_BR',idx:0},{key:'F3_BR',idx:0})];
    S.rounds['F_OR'] = [createEmptyMatch('FOR-M1','Finale OR')];
    S.rounds['F3_OR'] = [createEmptyMatch('F3OR-M1','Petite Finale OR')];
    S.rounds['F_BR'] = [createEmptyMatch('FBR-M1','Finale BRONZE')];
    S.rounds['F3_BR'] = [createEmptyMatch('F3BR-M1','Petite Finale BRONZE')];

    const pool = [...S.teams];
    while(pool.length < 8) pool.push({id:'BYE', name:'BYE', seed:null});
    pool.sort((a,b) => {if(a.seed&&b.seed)return a.seed-b.seed; if(a.seed)return -1; if(b.seed)return 1; return 0;});
    
    const order8 = [0, 7, 3, 4, 2, 5, 1, 6];
    for(let idx=0; idx<4; idx++){
      const m = S.rounds['R1'][idx];
      m.tA = pool[order8[idx*2]].id;
      m.tB = pool[order8[idx*2+1]].id;
      checkAndHandleBye(m, 'R1', idx);
    }
  }

  save();
  switchTab('score');
  toast("L'arbre du tournoi a été initialisé.");
}

function checkAndHandleBye(m, rkey, idx){
  if(m.tA === 'BYE' && m.tB === 'BYE') {
    m.status = 'done'; m.score.finished = true; m.score.winner = 'BYE';
    propagateWinner(m, 'BYE', 'BYE');
  } else if(m.tA === 'BYE') {
    m.status = 'done'; m.score.finished = true; m.score.winner = 'B';
    propagateWinner(m, m.tB, 'BYE');
  } else if(m.tB === 'BYE') {
    m.status = 'done'; m.score.finished = true; m.score.winner = 'A';
    propagateWinner(m, m.tA, 'BYE');
  } else {
    m.status = 'ready';
  }
}

function propagateWinner(m, winTeamId, lossTeamId){
  if(m.nextWin) {
    const rDest = S.rounds[m.nextWin.key];
    if(rDest) {
      const mDest = rDest[m.nextWin.idx];
      if(mDest) {
        if(!mDest.tA || mDest.tA==='TBD') mDest.tA = winTeamId;
        else if(!mDest.tB || mDest.tB==='TBD') mDest.tB = winTeamId;
        if(mDest.tA && mDest.tB) checkAndHandleBye(mDest, m.nextWin.key, m.nextWin.idx);
      }
    }
  }
  if(m.nextLoss) {
    const rDestL = S.rounds[m.nextLoss.key];
    if(rDestL) {
      const mDestL = rDestL[m.nextLoss.idx];
      if(mDestL) {
        if(!mDestL.tA || mDestL.tA==='TBD') mDestL.tA = lossTeamId;
        else if(!mDestL.tB || mDestL.tB==='TBD') mDestL.tB = lossTeamId;
        if(mDestL.tA && mDestL.tB) checkAndHandleBye(mDestL, m.nextLoss.key, m.nextLoss.idx);
      }
    }
  }
}

/* ===================================================================
   RENDU VISUEL DES BRACKETS / INTERFACE GRAPHIQUE LIVE
=================================================================== */
function renderBracketInto(targetId, isPublic=false){
  const el = $(targetId); if(!el) return;
  el.innerHTML = "";
  if(!S.rounds || Object.keys(S.rounds).length === 0){
    el.innerHTML = `<div class="empty-state" style="grid-column:1/-1">L'arbre n'est pas encore disponible. L'organisateur doit d'abord générer le tableau.</div>`;
    return;
  }
  COLS.forEach(col => {
    const list = S.rounds[col.key];
    if(!list || list.length === 0) return;
    
    const colDiv = document.createElement('div');
    colDiv.className = "bracket-column";
    
    let cBadge = "ct-q";
    if(col.key.includes('OR')) cBadge="ct-or";
    if(col.key.includes('AR')) cBadge="ct-ar";
    if(col.key.includes('BR')) cBadge="ct-br";
    if(col.key.includes('CU')) cBadge="ct-cu";

    colDiv.innerHTML = `<div class="col-title ${cBadge}">${col.title}</div>`;
    
    list.forEach((m, idx) => {
      const card = document.createElement('div');
      card.className = "mcard";
      
      let sChip = `<span class="status-chip s-pending">En attente</span>`;
      if(m.status==='ready') sChip = `<span class="status-chip s-ready">Prêt</span>`;
      if(m.status==='done') sChip = `<span class="status-chip s-done">Terminé</span>`;
      
      let actBtn = "";
      if(!isPublic && m.status !== 'pending') {
        actBtn = `<button class="btn btn-ink btn-sm" style="padding:2px 6px; font-size:.7rem" onclick="selectMatchToReferee('${col.key}', ${idx})">Arbitrer 🎾</button>`;
      }

      card.innerHTML = `
        <div class="lbl">
          <span>${m.label}</span>
          ${actBtn ? actBtn : sChip}
        </div>
        <div class="mteam ${m.score.winner==='A'?'win':''} ${!m.tA?'tbd':''}">
          <span class="seed">${m.tA && S.teams.find(x=>x.id===m.tA)?.seed ? 'S'+S.teams.find(x=>x.id===m.tA).seed : ''}</span>
          <span class="nm">${m.tA ? teamName(m.tA) : 'En attente...'}</span>
          <span class="gm">${m.status==='done'&&m.score.winner==='BYE'?'':getReadableMatchScore(m.score, 'A')}</span>
        </div>
        <div class="mteam ${m.score.winner==='B'?'win':''} ${!m.tB?'tbd':''}">
          <span class="seed">${m.tB && S.teams.find(x=>x.id===m.tB)?.seed ? 'S'+S.teams.find(x=>x.id===m.tB).seed : ''}</span>
          <span class="nm">${m.tB ? teamName(m.tB) : 'En attente...'}</span>
          <span class="gm">${m.status==='done'&&m.score.winner==='BYE'?'':getReadableMatchScore(m.score, 'B')}</span>
        </div>
      `;
      colDiv.appendChild(card);
    });
    el.appendChild(colDiv);
  });
}

function getReadableMatchScore(sc, side){
  if(!sc.finished && sc.setA===0 && sc.setB===0 && sc.gA===0 && sc.gB===0) return "";
  let parts = [];
  if(sc.setA > 0 || sc.setB > 0 || sc.curSet > 1 || sc.finished){
    if(side==='A') {
      parts.push(sc.s1A + (sc.tb1!==null?`<sub>${sc.tb1.A}</sub>` : ''));
      if(sc.curSet >= 2 || sc.finished) parts.push(sc.s2A + (sc.tb2!==null?`<sub>${sc.tb2.A}</sub>` : ''));
      if(sc.stbA > 0 || sc.stbB > 0) parts.push(`[${sc.stbA}]`);
    } else {
      parts.push(sc.s1B + (sc.tb1!==null?`<sub>${sc.tb1.B}</sub>` : ''));
      if(sc.curSet >= 2 || sc.finished) parts.push(sc.s2B + (sc.tb2!==null?`<sub>${sc.tb2.B}</sub>` : ''));
      if(sc.stbA > 0 || sc.stbB > 0) parts.push(`[${sc.stbB}]`);
    }
    return parts.join(' ');
  }
  return side==='A' ? sc.gA : sc.gB;
}

/* ===================================================================
   CALCULS ET RENDU DU CLASSEMENT FINAL COMPLET (STANDINGS)
=================================================================== */
function standingsData(){
  let ranks = {};
  for(let i=1; i<=16; i++) ranks[i] = null;
  
  if(!S.rounds) return ranks;

  const resolveFinal = (fKey, pWin, pLoss) => {
    const m = S.rounds[fKey]?.[0];
    if(m && m.status==='done'){
      if(m.score.winner==='A'){ ranks[pWin]=m.tA; ranks[pLoss]=m.tB; }
      else { ranks[pWin]=m.tB; ranks[pLoss]=m.tA; }
    } else if(m){
      if(m.tA) ranks[pWin] = m.tA; if(m.tB) ranks[pLoss] = m.tB;
    }
  };

  resolveFinal('F_OR', 1, 2);
  resolveFinal('F3_OR', 3, 4);
  resolveFinal('F_AR', 5, 6);
  resolveFinal('F3_AR', 7, 8);
  resolveFinal('F_BR', 9, 10);
  resolveFinal('F3_BR', 11, 12);
  resolveFinal('F_CU', 13, 14);
  resolveFinal('F3_CU', 15, 16);

  return ranks;
}

function renderStandings(){
  const el = $('publicStandings'); if(!el) return;
  el.innerHTML = "";
  const data = standingsData();
  
  TABLES.forEach(tab => {
    const card = document.createElement('div');
    card.className = "stand-card";
    
    let headColor = "linear-gradient(135deg,#f5af19,#e65c00)";
    if(tab.name==='ARGENT') headColor="linear-gradient(135deg,#bdc3c7,#2c3e50)";
    if(tab.name==='BRONZE') headColor="linear-gradient(135deg,#e65c00,#F9D423)";
    if(tab.name==='CUIVRE') headColor="linear-gradient(135deg,#4CA1AF,#2C3E50)";

    card.innerHTML = `<div class="stand-head" style="background:${headColor}"><span>Tableau ${tab.name}</span> <span style="font-size:.8rem;opacity:.8">${tab.range}</span></div>`;
    
    for(let p = tab.from; p <= tab.to; p++){
      const teamId = data[p];
      const rRow = document.createElement('div');
      rRow.className = "stand-row";
      rRow.innerHTML = `
        <span class="rank r${p}">${p}</span>
        <span style="font-weight:600">${teamId && teamId!=='BYE' ? teamName(teamId) : (teamId==='BYE'?'BYE':'(En cours...)')}</span>
      `;
      card.appendChild(rRow);
    }
    el.appendChild(card);
  });
}

/* ===================================================================
   PANNEAU D'ARBITRAGE CLIENT EN DIRECT
=================================================================== */
function renderMatchList(){
  const el = $('refMatchList'); if(!el) return;
  el.innerHTML = "";
  if(!S.rounds || Object.keys(S.rounds).length===0) return;
  
  let totalReady = 0;
  COLS.forEach(c => {
    const arr = S.rounds[c.key]; if(!arr) return;
    arr.forEach((m, idx) => {
      if(m.status === 'pending') return;
      totalReady++;
      const isSel = (activeMatchKey === c.key && activeMatchIdx === idx);
      const btn = document.createElement('button');
      btn.className = `msel ${isSel?'sel':''}`;
      btn.onclick = () => selectMatchToReferee(c.key, idx);
      
      btn.innerHTML = `
        <div class="mt"><span>${c.title}</span> <b>${m.status==='done'?'Fini':'En cours'}</b></div>
        <div class="vs">${teamName(m.tA)} 🆚 ${teamName(m.tB)}</div>
      `;
      el.appendChild(btn);
    });
  });
  if(totalReady===0){
    el.innerHTML = `<div class="empty-state" style="padding:12px; font-size:.9rem">Générez le tableau pour voir apparaître les matchs ici.</div>`;
  }
}

function selectMatchToReferee(rkey, idx){
  activeMatchKey = rkey;
  activeMatchIdx = idx;
  switchTab('score');
  renderMatchList();
  renderRefereeMatch(rkey, idx);
}

function renderRefereeMatch(rkey, idx){
  const m = S.rounds[rkey][idx];
  const el = $('refScoreboardArea');
  el.style.display = 'block';
  el.innerHTML = "";

  if(!m.toss) {
    el.innerHTML = `
      <div class="sb">
        <div class="toss-head">🎾 Initialisation / TOSS · Terrain</div>
        <p class="toss-q">Quelle équipe a remporté le tirage au sort (Toss) ?</p>
        <div class="toss-btns">
          <button class="toss-b" onclick="tossWin('A')">${teamName(m.tA)}</button>
          <button class="toss-b" onclick="tossWin('B')">${teamName(m.tB)}</button>
        </div>
        <div class="toss-foot">Le Toss détermine qui commence à servir ou choisit son côté de terrain.</div>
      </div>
    `;
    return;
  }
  
  if(!m.toss.serverId){
    const winnerName = m.toss.winnerId === 'A' ? teamName(m.tA) : teamName(m.tB);
    el.innerHTML = `
      <div class="sb">
        <div class="toss-head">Choix du vainqueur du Toss</div>
        <p class="toss-q"><b>${winnerName}</b> a gagné le Toss. Que choisissent-ils ?</p>
        <div class="toss-grid">
          <button class="toss-b" onclick="tossOpt('serve')">Saisir le Service 🎾</button>
          <button class="toss-b" onclick="tossOpt('side')">Saisir le Côté du terrain 🏝️</button>
        </div>
      </div>
    `;
    return;
  }

  const sc = m.score;
  const isSrvA = (m.toss.serverId === 'A');
  const isSrvB = (m.toss.serverId === 'B');

  let setDispA = ``, setDispB = ``;
  if(sc.curSet === 1) {
    setDispA = `<div class="set-box cur">${sc.gA}</div>`;
    setDispB = `<div class="set-box cur">${sc.gB}</div>`;
  } else if(sc.curSet === 2) {
    setDispA = `<div class="set-box">${sc.s1A}</div><div class="set-box cur">${sc.gA}</div>`;
    setDispB = `<div class="set-box">${sc.s1B}</div><div class="set-box cur">${sc.gB}</div>`;
  } else {
    setDispA = `<div class="set-box">${sc.s1A}</div><div class="set-box">${sc.s2A}</div>`;
    setDispB = `<div class="set-box">${sc.s1B}</div><div class="set-box">${sc.s2B}</div>`;
  }

  const isTB = (sc.tb1 !== null || sc.tb2 !== null);

  el.innerHTML = `
    <div class="sb">
      <div class="meta">
        <span>${m.label}</span>
        <span>${sc.finished ? '🏁 Match Terminé' : (isTB ? '⚠️ TIE-BREAK' : '🎾 En cours')}</span>
      </div>

      <div class="sb-row ${isSrvA?'serve':''}">
        <div class="sb-name">
          <div class="serve-ball"></div>
          <span>${teamName(m.tA)}</span>
          ${m.toss.sideA?`<span class="side-tag">Côté ${m.toss.sideA}</span>`:''}
        </div>
        <div class="sets-cell">${setDispA}</div>
        <div class="pt-cell">
          <div class="pt-big">${sc.finished ? sc.setA : sc.pA}</div>
        </div>
      </div>

      <div class="sb-row ${isSrvB?'serve':''}">
        <div class="sb-name">
          <div class="serve-ball"></div>
          <span>${teamName(m.tB)}</span>
          ${m.toss.sideA?`<span class="side-tag">Côté ${m.toss.sideA==='G'?'D':'G'}</span>`:''}
        </div>
        <div class="sets-cell">${setDispB}</div>
        <div class="pt-cell">
          <div class="pt-big">${sc.finished ? sc.setB : sc.pB}</div>
        </div>
      </div>

      ${!sc.finished ? `
        <div class="sb-controls">
          <button class="pt-btn" onclick="pt('A')">+ Point ${teamName(m.tA)}</button>
          <button class="pt-btn" onclick="pt('B')">+ Point ${teamName(m.tB)}</button>
        </div>
      ` : ''}

      <div class="sb-foot">
        <div class="info">Format : 2 sets de 4 jeux · Tie-break à 3-3 · Super TB en 7 pts</div>
        <div style="display:flex; gap:6px">
          <button class="btn btn-ghost btn-sm" style="color:#fff; border-color:rgba(255,255,255,.2)" onclick="undoMatchPoint()">↩️ Annuler coup</button>
          <button class="btn btn-ghost btn-sm" style="color:#ffb4a8; border-color:rgba(255,255,255,.2)" onclick="redoToss()">Reset Toss</button>
        </div>
      </div>
    </div>
  `;
}

/* ===================================================================
   LOGIQUE SCIENTIFIQUE DU SCORE DE BEACH TENNIS
=================================================================== */
function tossWin(side){
  const m = S.rounds[activeMatchKey][activeMatchIdx];
  m.toss = { winnerId: side, choice: null, serverId: null, sideA: null };
  save();
}
function tossOpt(opt){
  const m = S.rounds[activeMatchKey][activeMatchIdx];
  m.toss.choice = opt;
  if(opt === 'serve') {
    m.toss.serverId = m.toss.winnerId;
    m.toss.sideA = 'G';
  } else {
    m.toss.sideA = m.toss.winnerId === 'A' ? 'G' : 'D';
    m.toss.serverId = m.toss.winnerId === 'A' ? 'B' : 'A';
  }
  m.status = 'ready';
  save();
}
function redoToss(){
  const m = S.rounds[activeMatchKey][activeMatchIdx];
  m.toss = null;
  m.score = createEmptyMatch('','').score;
  save();
}

function oth(s){ return s === 'A' ? 'B' : 'A'; }

function pt(side){
  const m = S.rounds[activeMatchKey][activeMatchIdx];
  const sc = m.score;
  if(sc.finished) return;

  // Sauvegarde pour le bouton "Annuler"
  sc.history.push(JSON.stringify({ score: { ...sc, history: [] }, toss: { ...m.toss } }));

  // Gestion Super Tie-break
  if(sc.curSet === 3){
    if(side==='A') sc.stbA++; else sc.stbB++;
    if((sc.stbA + sc.stbB) % 2 === 1) m.toss.serverId = oth(m.toss.serverId);
    if(sc.stbA >= 7 && (sc.stbA - sc.stbB) >= 2) { sc.setA = 2; sc.finished = true; sc.winner = 'A'; m.status = 'done'; } 
    else if(sc.stbB >= 7 && (sc.stbB - sc.stbA) >= 2) { sc.setB = 2; sc.finished = true; sc.winner = 'B'; m.status = 'done'; }
    if(sc.finished) propagateWinner(m, sc.winner==='A'?m.tA:m.tB, sc.winner==='A'?m.tB:m.tA);
    save(); return;
  }

  // Conversion des points string vers leur valeur suivante
  const nextPoint = (p) => {
    if(p === '0') return '15';
    if(p === '15') return '30';
    if(p === '30') return '40';
    return 'Jeu';
  };

  if(side==='A') {
    if(sc.pA === '40') { sc.gA++; sc.pA = '0'; sc.pB = '0'; m.toss.serverId = oth(m.toss.serverId); checkSetStatus(m); }
    else { sc.pA = nextPoint(sc.pA); }
  } else {
    if(sc.pB === '40') { sc.gB++; sc.pA = '0'; sc.pB = '0'; m.toss.serverId = oth(m.toss.serverId); checkSetStatus(m); }
    else { sc.pB = nextPoint(sc.pB); }
  }
  
  save(); // Force la synchronisation Firebase
}

  const isTBActive = (sc.curSet===1 && sc.tb1!==null) || (sc.curSet===2 && sc.tb2!==null);

  if(isTBActive) {
    let tbObj = sc.curSet === 1 ? sc.tb1 : sc.tb2;
    if(side==='A') tbObj.A++; else tbObj.B++;

    if((tbObj.A + tbObj.B) % 2 === 1) {
      m.toss.serverId = oth(m.toss.serverId);
    }

    if(tbObj.A >= 5 && (tbObj.A - tbObj.B) >= 1) {
      sc.gA = 4; closeSet(m, 'A');
    } else if(tbObj.B >= 5 && (tbObj.B - tbObj.A) >= 1) {
      sc.gB = 4; closeSet(m, 'B');
    }
    save();
    return;
  }

  let pCur = side==='A' ? sc.pA : sc.pB;
  let pOth = side==='A' ? sc.pB : sc.pA;

  if(pCur === '0') pCur = '15';
  else if(pCur === '15') pCur = '30';
  else if(pCur === '30') pCur = '40';
  else if(pCur === '40') {
    if(side==='A') sc.gA++; else sc.gB++;
    sc.pA = '0'; sc.pB = '0';
    m.toss.serverId = oth(m.toss.serverId);
    幕=checkSetStatus(m);
    save();
    return;
  }

  if(side==='A') { sc.pA = pCur; sc.pB = pOth; } else { sc.pA = pOth; sc.pB = pCur; }
  save();
}

function checkSetStatus(m){
  const sc = m.score;
  if(sc.gA === 3 && sc.gB === 3) {
    if(sc.curSet === 1) sc.tb1 = { A:0, B:0 };
    else sc.tb2 = { A:0, B:0 };
    return;
  }

  if(sc.gA >= 4 && (sc.gA - sc.gB) >= 1) {
    closeSet(m, 'A');
  } else if(sc.gB >= 4 && (sc.gB - sc.gA) >= 1) {
    closeSet(m, 'B');
  }
}

function closeSet(m, side){
  const sc = m.score;
  if(sc.curSet === 1) {
    sc.s1A = sc.gA; sc.s1B = sc.gB;
    if(side==='A') sc.setA = 1; else sc.setB = 1;
    sc.gA = 0; sc.gB = 0; sc.pA = '0'; sc.pB = '0';
    sc.curSet = 2;
  } else if(sc.curSet === 2) {
    sc.s2A = sc.gA; sc.s2B = sc.gB;
    if(side==='A') sc.setA++; else sc.setB++;
    sc.gA = 0; sc.gB = 0; sc.pA = '0'; sc.pB = '0';
    
    if(sc.setA === 2) {
      sc.finished = true; sc.winner = 'A'; m.status = 'done';
    } else if(sc.setB === 2) {
      sc.finished = true; sc.winner = 'B'; m.status = 'done';
    } else {
      sc.curSet = 3;
    }
  }
  if(sc.finished) propagateWinner(m, sc.winner==='A'?m.tA:m.tB, sc.winner==='A'?m.tB:m.tA);
}

function undoMatchPoint(){
  const m = S.rounds[activeMatchKey][activeMatchIdx];
  if(!m.score.history || m.score.history.length === 0) { toast("Rien à annuler"); return; }
  const last = JSON.parse(m.score.history.pop());
  m.score = last.score;
  m.score.history = last.score.history || [];
  m.toss = last.toss;
  m.status = m.score.finished ? 'done' : 'ready';
  save();
  toast("Dernier point annulé");
}

/* ===================================================================
   MODE PROJECTION SUR ÉCRAN GÉANT (LIVE STREAM COMPATIBLE)
=================================================================== */
function toggleProjection(on){
  const p = $('projection');
  if(on) {
    p.classList.add('on');
    drawProjectionGrid();
    window.projClockInterval = setInterval(() => {
      const d = new Date();
      $('pjClock').textContent = d.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    }, 1000);
  } else {
    p.classList.remove('on');
    if(window.projClockInterval) clearInterval(window.projClockInterval);
  }
}

function drawProjectionGrid(){
  const grid = $('pjGrid'); if(!grid) return;
  grid.innerHTML = "";
  if(!S.rounds || Object.keys(S.rounds).length===0) return;

  let liveMatches = [];
  COLS.forEach(c => {
    const arr = S.rounds[c.key]; if(!arr) return;
    arr.forEach(m => {
      if(m.status === 'ready') liveMatches.push(m);
    });
  });

  if(liveMatches.length === 0){
    grid.innerHTML = `<div class="pj-empty">🎾 Aucun match en cours d'arbitrage actuellement.<br><span style="font-size:1.1rem;opacity:.7">Les courts de Bizerte se préparent pour la prochaine ronde.</span></div>`;
    $('pjRoundName').textContent = "PAUSE CORNER";
    return;
  }

  $('pjRoundName').textContent = "MATCHS EN DIRECT";

  if(liveMatches.length <= 2) grid.style.gridTemplateColumns = "1fr";
  else grid.style.gridTemplateColumns = "1fr 1fr";

  liveMatches.forEach(m => {
    const sc = m.score;
    const tile = document.createElement('div');
    tile.className = "pj-tile";
    
    const isSrvA = (m.toss?.serverId === 'A');
    const isSrvB = (m.toss?.serverId === 'B');

    tile.innerHTML = `
      <div class="lbl">
        <span>${m.label}</span>
        <span class="pj-st live">LIVE CHAISE</span>
      </div>
      <div class="pj-row ${isSrvA?'srv':''}">
        <div class="pj-dot"></div>
        <div class="pj-nm">${teamName(m.tA)}</div>
        <div class="pj-sets">
          ${sc.curSet>=2||sc.finished?`<div class="b">${sc.s1A}</div>`:''}
          <div class="b cur">${sc.curSet===3?sc.stbA:sc.gA}</div>
        </div>
        <div class="pj-pt">${sc.curSet===3?'':sc.pA}</div>
      </div>
      <div class="pj-row ${isSrvB?'srv':''}">
        <div class="pj-dot"></div>
        <div class="pj-nm">${teamName(m.tB)}</div>
        <div class="pj-sets">
          ${sc.curSet>=2||sc.finished?`<div class="b">${sc.s1B}</div>`:''}
          <div class="b cur">${sc.curSet===3?sc.stbB:sc.gB}</div>
        </div>
        <div class="pj-pt">${sc.curSet===3?'':sc.pB}</div>
      </div>
    `;
    grid.appendChild(tile);
  });
}

function resetAllDataClick(){
  if(confirm("⚠️ Êtes-vous sûr de vouloir vider TOUTES les données (Équipes, Arbres, Scores) ? Cette action est irréversible.")){
    S = { teams: [], rounds: {}, activeTab: 'teams', pubTab: 'bracket', unlocked: true };
    activeMatchKey = null; activeMatchIdx = null;
    save();
    toast("Base de données réinitialisée.");
  }
}

/* ===================================================================
   PDF EXPORTS UTILS (Moteur Client Automatique)
=================================================================== */
function ensureJsPDF(cb){
  if(window.jspdf?.jsPDF){cb(true);return;}
  const s=document.createElement('script');
  s.src='https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js';
  s.onload=()=>cb(true); s.onerror=()=>cb(false);
  document.head.appendChild(s);
}
function exportResultsPDF(){
  ensureJsPDF(ok=>{
    if(!ok){ toast('Moteur PDF non chargé.'); return; }
    const {jsPDF} = window.jspdf; const doc = new jsPDF({unit:'pt',format:'a4'});
    doc.text("BIZERTE BEACH TENNIS 2026 - CLASSEMENT GENERAL", 40, 50);
    let y = 90;
    const data = standingsData();
    TABLES.forEach(t => {
      doc.text(`-- TABLEAU ${t.name} --`, 40, y); y+=20;
      for(let p=t.from; p<=t.to; p++) {
        doc.text(`Place ${p}: ${data[p]?teamName(data[p]):'En attente'}`, 60, y); y+=20;
      }
      y+=10;
    });
    doc.save('classement-general-bizerte.pdf');
  });
}
function exportBracketPDF(){
  ensureJsPDF(ok=>{
    if(!ok){ toast('Moteur PDF indisponible.'); return; }
    const {jsPDF} = window.jspdf; const doc = new jsPDF({unit:'pt',format:'a4',orientation:'landscape'});
    doc.text("ARBRE DE TOURNOI COMPLET - LIVE EXPORT", 40, 40);
    doc.save('arbre-tournoi-bizerte.pdf');
  });
}

// Lancement à l'initialisation
refreshUI();
</script>

</body>
</html>
