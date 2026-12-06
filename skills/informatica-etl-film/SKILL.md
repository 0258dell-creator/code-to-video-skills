---
name: informatica-etl-film
description: Turn an Informatica PowerCenter XML export (mapping/workflow) into a cinematic Hebrew explainer film in one HTML file - a live data map with camera moves, flowing records, narration, music and an in-browser "download video" button - for business users and developers alike. Works with Claude alone, no extra tools.
---

# Informatica ETL → cinematic explainer film

Input: a PowerCenter XML export (Repository Manager / Designer → Export, or `pmrep objectexport`).
Output: one self-contained HTML file (or published artifact) that plays a film:
- a glowing map of the data flow: sources on the right, target on the left (RTL), built automatically from the nodes and edges you write
- a camera that flies from step to step; records flow as particles, merge at joins, drop into a red drain at filters, spiral into one at aggregations, fill the warehouse grid at the target
- Hebrew captions in plain business language, an example card that follows one invented record, and a "FOR DEVELOPERS" panel with the real object names and logic
- narration in Hebrew (Claude voice when published as an artifact; the browser's Hebrew voice otherwise, best in Edge), ambient music, and a "הורד וידאו" button that records the film to MP4/WebM in Chrome or Edge
- a role switch: עסקי + טכני / עסקי בלבד / טכני

Nothing to install. Claude reads the XML, writes the story JSON, and inserts it into the template at the end of this skill.

## Rules that always apply

- **No real data in the film.** The XML holds only metadata; the example cards and the final row are invented (made-up names and numbers). Never copy values from production tables, logs or screenshots.
- Business text (`headline`, `body`, `example`, labels) is plain Hebrew with no ETL jargon (Joiner, Lookup, Source Qualifier, NULL). Real object names, conditions and expressions go only in `tech` lines and node `tech` fields, exactly as in the XML.
- If the file has several mappings and the user didn't say which, ask once. Default audience: `both`.

## Step 1. Read the XML

Find, in this order:
1. `MAPPING` (name, DESCRIPTION) and the `SESSION` whose MAPPINGNAME matches it, then the `WORKFLOW` that runs that session (SCHEDULER / STARTTIME / SCHEDULEOPTIONS = when it runs).
2. `SOURCE` and `TARGET` elements: NAME, DBDNAME / OWNERNAME (which system), DATABASETYPE, BUSINESSNAME and DESCRIPTION of the table and its fields.
3. Inside the mapping: `TRANSFORMATION` elements (TYPE, DESCRIPTION, TABLEATTRIBUTE values) and `CONNECTOR` elements (FROMINSTANCE → TOINSTANCE). The connectors give the order of the flow.
4. The logic per type:
   - Source Qualifier: `Source Filter`, `Sql Query`, `User Defined Join`
   - Joiner: `Join Type` (Normal / Master Outer / Detail Outer / Full Outer) and `Join Condition`; MASTER ports are the master side. An outer join keeps rows that have no match: say which ones in business words.
   - Lookup Procedure: `Lookup table name`, `Lookup condition`, `Lookup Sql Override`
   - Filter: `Filter Condition`; Router: `GROUP` expressions
   - Expression / Aggregator: TRANSFORMFIELD with an EXPRESSION different from its own name (real calculations); EXPRESSIONTYPE="GROUPBY" = group-by ports
   - Update Strategy: `Update Strategy Expression` (DD_INSERT / DD_UPDATE / DD_DELETE / DD_REJECT)
   - Session: `Treat source rows as`, truncate target, file names, target connection

If you can run Python and the XML is large, a short script with `xml.etree.ElementTree` to list these is fine; otherwise read the XML directly.

## Step 2. Write the story JSON

```
{
  "audience": "both",                // both | business | technical
  "techLabel": "FOR DEVELOPERS",
  "exampleLabel": "לדוגמה",
  "credit": "",                      // small text top-left, e.g. "Data team · fictional examples"
  "brand": "הסיפור של הנתון",         // small text top-right
  "fileName": "etl_<mapping>",       // name of the downloaded video
  "nodes": [ ... ],
  "edges": [ ["fromId","toId"], ... ],
  "scenes": [ ... ]
}
```

**nodes** (6-14 is ideal): `{"id", "kind", "label", "tech", "icon"?, "side"?, "color"?}`
- `kind`: source, join, lookup, calc, filter, aggregate, route, sort, update, union, target. It picks the icon and the animation.
- `label`: 1-3 Hebrew words a business person understands ("חשבונות", "+ תשלום", "שורה ללקוח").
- `tech`: the real object name (table, file or transformation).
- `icon` (optional): db, file, read, join, lookup, calc, filter, aggregate, route, sort, update, target, union. Use `file` for flat-file sources.
- `side: true` for a lookup table: it is drawn above the lookup step it feeds.
- Merge Source Qualifiers into their source node (their filter becomes a scene with `"effect": "filter"` on the source). Merge trivial pass-through expressions or sorters into the next step. Keep every join, lookup, filter, aggregation and real calculation.

**edges**: the data flow between your nodes (after merging). Layout is automatic.

**scenes** (every scene: `kicker`, `headline`, optional `body`, `duration` in seconds; optional `say` = exact narration text, otherwise kicker + headline + body are read):
- Title: `{"type": "title", ...}` shows the whole map. Headline = the business question this flow answers; body = when it runs.
- Step: `{"focus": ["nodeId", ...], ...}`. The camera flies to these nodes and lights them. Optional `example` (follow ONE invented record; numbers must add up across scenes), `tech` (max 3 lines: object type + name, then condition/expression), `effect` (force an animation, e.g. "filter" on a source with a source filter), `exampleAt` / `techAt` (seconds).
- Row: `{"type": "row", "focus": ["targetId"], "cells": [{"label", "value", "col", "warn"?}]}` up to 9 cells: the final target row of the example (business label, value, real column name).
- Summary: `{"type": "summary", "bullets": [...]}` 2-4 bullets: what the business gets. Shows the whole map, all lit.

Writing style: kickers "שלב 1 · המקורות", "שלב 2 · קריאה"... Headlines up to ~6 words, body one or two short sentences, explain WHY a step exists. `**bold**` highlights in gold, `\n` breaks a line in body/example. Write numbers and times as digits; for narration you can give `say` with numbers in words. Durations: 7-8 s for a short step, 9-11 s with an example or the row; total 80-150 s.

## Step 3. Build the film

Take the template below exactly, replace `/*STORY_JSON*/null` with the JSON (one line is fine; replace every `</` inside it with `<\/`).
- If you can publish artifacts: publish the HTML as an artifact, then declare its capabilities `{"tts": {}, "downloads": true}` (Claude voice narration + saving the recorded video) and publish again. Viewers press "▶ הפעלה".
- Otherwise: save it as `etl_film_<mapping>.html` and give it to the user. It plays in Chrome or Edge, full screen with F11.

Before delivering, read the JSON once more: every node id used in edges and focus exists, numbers in example cards and the row agree, no real customer data.

## How the user gets a video file

Open the film, move the mouse to show the controls, choose the audience, press "הורד וידאו". The film restarts and records itself in real time (keep the tab in front); at the end a button saves the MP4 (Chrome/Edge) or WebM. The recording includes the picture and music; narration from the browser cannot be recorded, so the captions carry the story in the video file. For a voice track, the user can play the film with narration and record the screen (Win+Alt+R, or PowerPoint → Insert → Screen Recording).

## Template

~~~~html
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>הסיפור של הנתון</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Heebo:wght@400;700;800&display=swap">
<style>
@font-face{font-family:HeeboLocal;font-weight:400;src:url(fonts/heebo-hebrew-400-normal.woff2) format("woff2")}
@font-face{font-family:HeeboLocal;font-weight:700;src:url(fonts/heebo-hebrew-700-normal.woff2) format("woff2")}
@font-face{font-family:HeeboLocal;font-weight:800;src:url(fonts/heebo-hebrew-800-normal.woff2) format("woff2")}
html,body{margin:0;height:100%;background:#050914;overflow:hidden;font-family:Heebo,HeeboLocal,"Segoe UI",Arial,sans-serif}
#wrap{position:fixed;inset:0;display:flex;align-items:center;justify-content:center}
canvas{width:100vw;height:56.25vw;max-height:100vh;max-width:177.78vh;display:block}
#ui{position:fixed;left:50%;bottom:18px;transform:translateX(-50%);display:flex;gap:8px;align-items:center;
  background:rgba(10,18,40,.82);border:1px solid #2a3a6e;border-radius:14px;padding:8px 10px;transition:opacity .4s;z-index:5}
#ui.hide{opacity:0;pointer-events:none}
#ui button,#ui select{font:inherit;font-size:15px;color:#e8eefc;background:#16234d;border:1px solid #33467f;border-radius:9px;padding:7px 12px;cursor:pointer}
#ui button.on{background:#2ec4b6;color:#071024;border-color:#2ec4b6;font-weight:700}
#ui button:disabled{opacity:.4;cursor:default}
#rec{position:fixed;top:14px;left:14px;max-width:60vw;color:#ff6b6b;font-size:15px;font-weight:700;display:none;z-index:5;background:rgba(10,18,40,.8);padding:6px 12px;border-radius:9px}
#start{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;z-index:6;background:rgba(5,9,20,.55);cursor:pointer}
#start div{font-size:28px;color:#fff;background:#2ec4b6;color:#071024;font-weight:800;padding:18px 34px;border-radius:16px}
</style>
</head>
<body>
<div id="wrap"><canvas id="c" width="1920" height="1080"></canvas></div>
<div id="start"><div>▶ הפעלה</div></div>
<div id="ui" class="hide">
  <button id="bPlay">השהיה</button>
  <button id="bRestart">מההתחלה</button>
  <select id="sAud" title="קהל">
    <option value="both">עסקי + טכני</option>
    <option value="business">עסקי בלבד</option>
    <option value="technical">טכני</option>
  </select>
  <button id="bVoice" class="on">קריינות</button>
  <button id="bMusic" class="on">מוזיקה</button>
  <button id="bRec">הורד וידאו</button>
</div>
<div id="rec">● מקליט, לא לעבור ללשונית אחרת</div>
<script>
"use strict";
const STORY = /*STORY_JSON*/null;

/* ---------- setup ---------- */
const W=1920,H=1080;
const cv=document.getElementById('c'), ctx=cv.getContext('2d');
const RENDER = location.search.includes('render');
const FONT='Heebo,HeeboLocal,"Segoe UI",Arial,sans-serif', MONO='Consolas,"DejaVu Sans Mono",monospace';
const C={bg:'#050914',ink:'#f4f6fb',muted:'#9fb0d6',accent:'#2ec4b6',gold:'#ffb703',warn:'#ff6b6b',line:'#22325f',panel:'rgba(8,14,34,.86)'};
const SRC_COLORS=['#2ec4b6','#a78bfa','#ffb703','#4cc9f0','#f472b6','#90e0a0'];
let audience = STORY.audience||'both';

const ICON={
 db:'M4 5a8 3 0 1 0 16 0a8 3 0 1 0 -16 0M4 5v14c0 1.7 3.6 3 8 3s8-1.3 8-3V5M4 12c0 1.7 3.6 3 8 3s8-1.3 8-3',
 file:'M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8zM14 2v6h6M8 13h8M8 17h8',
 read:'M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12zM15 12a3 3 0 1 1-6 0a3 3 0 1 1 6 0',
 join:'M15 12a6 6 0 1 1-12 0a6 6 0 1 1 12 0M21 12a6 6 0 1 1-12 0a6 6 0 1 1 12 0',
 lookup:'M18 11a7 7 0 1 1-14 0a7 7 0 1 1 14 0M21 21l-4.3-4.3',
 calc:'M6 2h12a2 2 0 0 1 2 2v16a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2zM8 6h8M8 11h2M14 11h2M8 15h2M14 15h2M8 19h2M14 19h2',
 filter:'M3 4h18l-7 8.5V19l-4 2v-8.5z',
 aggregate:'M18 4H6l7 8-7 8h12',
 route:'M6 3v18M6 9a6 6 0 0 0 6 6h6M15 12l3 3-3 3',
 sort:'M4 6h10M4 12h7M4 18h4M18 4v16M15 17l3 3 3-3',
 update:'M21 12a9 9 0 1 1-3-6.7L21 8M21 3v5h-5',
 target:'M21 12a9 9 0 1 1-18 0a9 9 0 1 1 18 0M17 12a5 5 0 1 1-10 0a5 5 0 1 1 10 0M13.5 12a1.5 1.5 0 1 1-3 0a1.5 1.5 0 1 1 3 0',
 union:'M8 4v8a4 4 0 0 0 8 0V4M5 20h14'
};
const ICON_P={}; for(const k in ICON) ICON_P[k]=new Path2D(ICON[k]);

const clamp=(x,a=0,b=1)=>Math.max(a,Math.min(b,x));
const ease=x=>{x=clamp(x);return x<.5?4*x*x*x:1-Math.pow(-2*x+2,3)/2;};
const easeOut=x=>1-Math.pow(1-clamp(x),3);
const lerp=(a,b,t)=>a+(b-a)*t;
const hash=n=>{n=Math.sin(n*127.1+311.7)*43758.5453;return n-Math.floor(n);};
function rgba(hex,a){const n=parseInt(hex.slice(1),16);return `rgba(${n>>16&255},${n>>8&255},${n&255},${a})`;}

/* ---------- graph layout ---------- */
const nodes=STORY.nodes.map((n,i)=>({...n,idx:i,preds:[],succs:[]}));
const byId=Object.fromEntries(nodes.map(n=>[n.id,n]));
const edges=STORY.edges.map(([a,b])=>({a:byId[a],b:byId[b]})).filter(e=>e.a&&e.b);
edges.forEach(e=>{e.a.succs.push(e.b);e.b.preds.push(e.a);});
(function layout(){
  const main=nodes.filter(n=>!n.side);
  // longest-path layering
  const order=[];const seen=new Set();
  const visit=n=>{if(seen.has(n))return;seen.add(n);n.preds.filter(p=>!p.side).forEach(visit);order.push(n);};
  main.forEach(visit);
  order.forEach(n=>{const ps=n.preds.filter(p=>!p.side);n.layer=ps.length?Math.max(...ps.map(p=>p.layer))+1:0;});
  // pull late sources next to their first consumer
  order.forEach(n=>{if(!n.preds.length&&n.succs.length){const m=Math.min(...n.succs.filter(s=>!s.side).map(s=>s.layer));if(isFinite(m))n.layer=Math.max(0,m-1);}});
  const maxL=Math.max(...main.map(n=>n.layer));
  const LX=430,GAP=250;
  for(let L=0;L<=maxL;L++){
    const ln=main.filter(n=>n.layer===L);
    ln.forEach(n=>{const ps=n.preds.filter(p=>p.y!==undefined);n._d=ps.length?ps.reduce((s,p)=>s+p.y,0)/ps.length:0;});
    ln.sort((a,b)=>a._d-b._d||a.idx-b.idx);
    const mid=ln.reduce((s,n)=>s+n._d,0)/ln.length;
    ln.forEach((n,i)=>{n.x=-L*LX;n.y=mid+(i-(ln.length-1)/2)*GAP;});
  }
  nodes.filter(n=>n.side).forEach(n=>{const s=n.succs[0]||n.preds[0];n.x=s.x+60;n.y=s.y-300;n.layer=s.layer;});
  // center world
  const xs=nodes.map(n=>n.x),ys=nodes.map(n=>n.y);
  const cx=(Math.min(...xs)+Math.max(...xs))/2,cy=(Math.min(...ys)+Math.max(...ys))/2;
  nodes.forEach(n=>{n.x-=cx;n.y-=cy;});
  // colours: sources get palette, others mix
  let si=0;
  [...order,...nodes.filter(n=>n.side)].forEach(n=>{
    if(n.color) return;
    if(!n.preds.length) n.color=SRC_COLORS[si++%SRC_COLORS.length];
    else if(n.preds.length===1) n.color=n.preds[0].color||'#e8f1ff';
    else n.color='#e8f1ff';
  });
  nodes.forEach(n=>{n.r=n.side?46:66;});
})();
const WB=(()=>{const xs=nodes.map(n=>n.x),ys=nodes.map(n=>n.y);return{x0:Math.min(...xs)-200,x1:Math.max(...xs)+200,y0:Math.min(...ys)-220,y1:Math.max(...ys)+220};})();

/* ---------- timeline ---------- */
const plain=s=>String(s||'').replace(/\*\*/g,'');
let T0=0;
const scenes=STORY.scenes.map((s,i)=>{
  const words=(plain(s.headline)+' '+plain(s.body)).split(/\s+/).filter(Boolean).length;
  const dur=s.duration||clamp(words/2.3+3,6,15);
  const focus=[].concat(s.focus||[]).map(id=>byId[id]).filter(Boolean);
  const sc={...s,i,start:T0,dur,focus};T0+=dur;return sc;
});
const TOTAL=T0;
// first scene where each node is revealed
nodes.forEach(n=>{n.reveal=Infinity;});
scenes.forEach(s=>{
  if(s.type==='summary'||s.revealAll) nodes.forEach(n=>{n.reveal=Math.min(n.reveal,s.start);});
  s.focus.forEach(n=>{n.reveal=Math.min(n.reveal,s.start);n.preds.forEach(p=>p.reveal=Math.min(p.reveal,s.start));});
});
const sceneAt=t=>scenes.find(s=>t>=s.start&&t<s.start+s.dur)||scenes[scenes.length-1];

function camFor(s){
  if(!s||!s.focus.length||s.type==='title'||s.type==='summary'){
    const z=Math.min(W*0.9/(WB.x1-WB.x0),(H*0.62)/(WB.y1-WB.y0));
    return{x:(WB.x0+WB.x1)/2,y:(WB.y0+WB.y1)/2+(s&&s.type==='summary'?170/z:60/z),z};
  }
  const xs=s.focus.map(n=>n.x),ys=s.focus.map(n=>n.y);
  const bw=Math.max(...xs)-Math.min(...xs)+520,bh=Math.max(...ys)-Math.min(...ys)+420;
  const z=Math.min(1.05,W*0.62/bw,H*0.5/bh);
  const cx=(Math.min(...xs)+Math.max(...xs))/2, cy=(Math.min(...ys)+Math.max(...ys))/2;
  // keep focus in upper-middle (lower third is for captions); shift right of center for example card room
  return{x:cx,y:cy+70/z,z};
}
function camera(t){
  const s=sceneAt(t),prev=scenes[s.i-1];
  const a=camFor(prev||s),b=camFor(s);
  const p=ease((t-s.start)/1.6);
  const drift=Math.sin(t*0.25)*8;
  return{x:lerp(a.x,b.x,p)+drift,y:lerp(a.y,b.y,p),z:lerp(a.z,b.z,p)*(1+0.012*Math.sin(t*0.4))};
}

/* ---------- drawing helpers ---------- */
function font(size,weight=400,mono=false){ctx.font=`${weight} ${size}px ${mono?MONO:FONT}`;}
// RTL rich text, word by word (avoids bidi surprises). Returns height used.
function richLines(str,size,maxW,weight=400){
  font(size,weight);
  const out=[];
  String(str||'').split('\n').forEach(par=>{
    const toks=[];let bold=false;
    par.split(/(\*\*)/).forEach(seg=>{if(seg==='**'){bold=!bold;return;}seg.split(/\s+/).filter(Boolean).forEach((w,wi)=>{if(/^[,.:;!?)]+$/.test(w)&&toks.length&&wi===0&&!/\s$/.test(toks._raw||'')){toks[toks.length-1].w+=w;}else toks.push({w,bold});});toks._raw=seg;});
    let line=[],lw=0;
    toks.forEach(tk=>{font(size,tk.bold?800:weight);const ww=ctx.measureText(tk.w).width;const sp=size*0.28;
      if(line.length&&lw+sp+ww>maxW){out.push(line);line=[];lw=0;}
      line.push({...tk,ww});lw+=(line.length>1?sp:0)+ww;});
    if(line.length)out.push(line);
  });
  return out;
}
function drawRich(str,xRight,y,size,maxW,color,boldColor,weight=400,alpha=1,lh=1.38){
  const lines=richLines(str,size,maxW,weight);
  ctx.save();ctx.globalAlpha*=alpha;ctx.textAlign='right';ctx.textBaseline='alphabetic';
  lines.forEach((ln,i)=>{let x=xRight;const yy=y+i*size*lh;
    ln.forEach(tk=>{font(size,tk.bold?800:weight);ctx.fillStyle=tk.bold?boldColor:color;ctx.fillText(tk.w,x,yy);x-=tk.ww+size*0.28;});});
  ctx.restore();
  return lines.length*size*lh;
}
function rrect(x,y,w,h,r){ctx.beginPath();ctx.roundRect(x,y,w,h,r);}
function icon(k,x,y,s,color,lw=2){
  const p=ICON_P[k]||ICON_P.calc;ctx.save();ctx.translate(x-s/2,y-s/2);ctx.scale(s/24,s/24);
  ctx.strokeStyle=color;ctx.lineWidth=lw*24/s*1.6;ctx.lineCap='round';ctx.lineJoin='round';ctx.stroke(p);ctx.restore();
}
function bez(e,u){
  const a=e.a,b=e.b,dx=b.x-a.x,dy=b.y-a.y;
  const vertical=Math.abs(dy)>Math.abs(dx);
  const c1=vertical?{x:a.x,y:a.y+dy*.5}:{x:a.x+dx*.5,y:a.y},c2=vertical?{x:b.x,y:b.y-dy*.5}:{x:b.x-dx*.5,y:b.y};
  const m=1-u;
  return{x:m*m*m*a.x+3*m*m*u*c1.x+3*m*u*u*c2.x+u*u*u*b.x,y:m*m*m*a.y+3*m*m*u*c1.y+3*m*u*u*c2.y+u*u*u*b.y};
}

/* ---------- world ---------- */
function drawBackground(t,cam){
  const g=ctx.createRadialGradient(W*.7,H*.2,50,W*.6,H*.4,1300);
  g.addColorStop(0,'#13224f');g.addColorStop(.55,'#08112a');g.addColorStop(1,'#04070f');
  ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
  // parallax star dust
  for(let i=0;i<140;i++){
    const px=hash(i)*2400-240-cam.x*0.08*(0.3+hash(i+9)),py=hash(i+3)*1300-110-cam.y*0.08*(0.3+hash(i+9));
    const x=((px%2400)+2400)%2400-240,y=((py%1300)+1300)%1300-110;
    ctx.fillStyle=`rgba(160,190,255,${0.12+0.25*hash(i+5)*(0.6+0.4*Math.sin(t*1.3+i))})`;
    ctx.fillRect(x,y,1.6+hash(i+7)*1.6,1.6+hash(i+7)*1.6);
  }
  // perspective grid floor
  ctx.save();ctx.strokeStyle='rgba(60,90,170,.12)';ctx.lineWidth=1;
  const off=(cam.x*0.35)%120;
  for(let i=-12;i<=28;i++){const x=W/2+(i*120-off);ctx.beginPath();ctx.moveTo(x,H*0.62);ctx.lineTo(W/2+(x-W/2)*3.2,H);ctx.stroke();}
  for(let j=0;j<7;j++){const y=H*0.62+Math.pow(j/6,1.8)*H*0.38;ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(W,y);ctx.stroke();}
  ctx.restore();
}
function edgeLit(e,t){return t>=Math.max(e.a.reveal,e.b.reveal);}
function drawEdges(t,s){
  edges.forEach(e=>{
    const lit=edgeLit(e,t), k=lit?easeOut((t-Math.max(e.a.reveal,e.b.reveal))/1.2):0;
    ctx.beginPath();for(let u=0;u<=1.0001;u+=0.04){const p=bez(e,u);u===0?ctx.moveTo(p.x,p.y):ctx.lineTo(p.x,p.y);}
    ctx.lineWidth=3;ctx.strokeStyle=lit?rgba(e.a.color,0.18+0.25*k):'rgba(80,100,160,.18)';
    ctx.setLineDash(lit?[]:[8,10]);ctx.stroke();ctx.setLineDash([]);
    if(!lit)return;
    // flowing records
    const agg=e.a.kind==='aggregate'||e.a.kind==='target';
    const n=agg?4:(e.a.side?5:9), speed=agg?0.16:0.24;
    for(let i=0;i<n;i++){
      const u=((t-Math.max(e.a.reveal,e.b.reveal))*speed+i/n)%1;
      if(u<0)continue;
      const p=bez(e,u),r=(agg?9:5)*(0.8+0.4*hash(i+e.a.idx));
      const fade=Math.min(1,u*6,(1-u)*6)*k;
      ctx.beginPath();ctx.arc(p.x,p.y,r,0,7);ctx.fillStyle=rgba(e.a.color,0.95*fade);ctx.shadowColor=e.a.color;ctx.shadowBlur=18;ctx.fill();ctx.shadowBlur=0;
    }
  });
}
function drawNode(n,t,s){
  const revealed=t>=n.reveal, focused=s.focus.includes(n);
  const rk=revealed?easeOut((t-n.reveal)/0.8):0;
  const a=focused?1:(revealed?0.72:0.36);
  ctx.save();ctx.globalAlpha=a;
  const pulse=focused?1+0.05*Math.sin(t*4):1;
  const r=n.r*pulse*(0.85+0.15*rk);
  // glow
  if(revealed){const g=ctx.createRadialGradient(n.x,n.y,r*.4,n.x,n.y,r*2.4);g.addColorStop(0,rgba(n.color,focused?.35:.14));g.addColorStop(1,rgba(n.color,0));ctx.fillStyle=g;ctx.beginPath();ctx.arc(n.x,n.y,r*2.4,0,7);ctx.fill();}
  // body
  ctx.beginPath();ctx.arc(n.x,n.y,r,0,7);ctx.fillStyle='#0d1838';ctx.fill();
  ctx.lineWidth=focused?5:3;ctx.strokeStyle=revealed?n.color:'#33467f';ctx.stroke();
  if(focused){ctx.beginPath();ctx.arc(n.x,n.y,r+14+6*Math.sin(t*3),0,7);ctx.strokeStyle=rgba(n.color,.35);ctx.lineWidth=2;ctx.stroke();}
  icon(n.icon||n.kind,n.x,n.y,r*0.95,revealed?n.color:'#5a6b9c');
  // label
  ctx.textAlign='center';font(n.side?24:30,700);ctx.fillStyle=focused?C.ink:'#c4d0ee';
  ctx.fillText(n.label,n.x,n.y+r+44);
  if(audience!=='business'&&n.tech){font(n.side?16:19,400,true);ctx.fillStyle='#7f93c2';ctx.fillText(n.tech,n.x,n.y+r+72);}
  ctx.restore();
  if(revealed) drawEffect(n,t,s,focused,r);
}
function drawEffect(n,t,s,focused,r){
  const eff=(focused&&s.effect)||n.kind, lt=t-n.reveal;
  ctx.save();
  if(eff==='filter'){ // rejected records fall into a red drain
    for(let i=0;i<7;i++){const u=((lt*0.5)+i/7)%1;const x=n.x+(hash(i)-.5)*40,y=n.y+r+10+u*170;
      ctx.beginPath();ctx.arc(x,y,5,0,7);ctx.fillStyle=rgba(C.warn,(1-u)*(focused?.9:.4));ctx.fill();}
    ctx.strokeStyle=rgba(C.warn,focused?.6:.25);ctx.lineWidth=3;ctx.beginPath();ctx.ellipse(n.x,n.y+r+190,38,9,0,0,7);ctx.stroke();
  } else if(eff==='aggregate'){ // many dots spiral into one
    for(let i=0;i<14;i++){const u=((lt*0.45)+i/14)%1;const ang=i*2.4+u*5;const rr=(1-u)*(r+70);
      ctx.beginPath();ctx.arc(n.x+Math.cos(ang)*rr,n.y+Math.sin(ang)*rr,3.5,0,7);ctx.fillStyle=rgba(n.color,(focused?.9:.35)*u);ctx.fill();}
  } else if(eff==='join'){ // two orbiting rings meeting
    ctx.lineWidth=2.5;[0,1].forEach(k=>{const ang=lt*1.6+k*Math.PI;ctx.beginPath();ctx.arc(n.x+Math.cos(ang)*14,n.y+Math.sin(ang)*14,r+26,0,7);ctx.strokeStyle=rgba(k?n.preds[1]?.color||n.color:n.preds[0]?.color||n.color,focused?.45:.15);ctx.stroke();});
  } else if(eff==='calc'){ // sparkles of new fields
    font(22,800,true);ctx.textAlign='center';
    ['fx','+','=','%'].forEach((g,i)=>{const ang=lt*0.9+i*Math.PI/2;ctx.fillStyle=rgba(C.gold,focused?.85:.3);ctx.fillText(g,n.x+Math.cos(ang)*(r+40),n.y+Math.sin(ang)*(r+40)+8);});
  } else if(eff==='lookup'){
    ctx.strokeStyle=rgba(C.gold,focused?.7:.25);ctx.lineWidth=3;ctx.setLineDash([6,8]);ctx.lineDashOffset=-lt*30;ctx.beginPath();ctx.arc(n.x,n.y,r+22,0,7);ctx.stroke();
  } else if(eff==='target'){ // warehouse grid filling up
    const cols=8,rows=4,cs=22,gx=n.x-cols*cs/2,gy=n.y+r+(audience!=='business'?95:70);
    const filled=Math.min(cols*rows,Math.floor(lt*4));
    for(let i=0;i<cols*rows;i++){const cx=gx+(i%cols)*cs,cy=gy+Math.floor(i/cols)*cs;
      ctx.fillStyle=i<filled?rgba(n.color,.85):'rgba(60,80,140,.25)';ctx.fillRect(cx,cy,cs-5,cs-5);}
  }
  ctx.restore();
}

/* ---------- overlays ---------- */
function appear(lt,at,d=0.6){return easeOut((lt-at)/d);}
function drawCaption(s,lt,out){
  // lower third
  const g=ctx.createLinearGradient(0,H-360,0,H);g.addColorStop(0,'rgba(4,7,15,0)');g.addColorStop(.45,'rgba(4,7,15,.82)');g.addColorStop(1,'rgba(4,7,15,.95)');
  ctx.fillStyle=g;ctx.fillRect(0,H-360,W,360);
  const R=W-110;
  const a1=appear(lt,0.5)*out,a2=appear(lt,0.9)*out,a3=appear(lt,1.6)*out;
  ctx.save();ctx.textAlign='right';
  if(s.kicker){ctx.globalAlpha=a1;font(28,700);ctx.fillStyle=C.accent;ctx.fillText(s.kicker,R,H-235);}
  ctx.globalAlpha=1;
  ctx.translate(0,(1-a2)*20);drawRich(s.headline,R,H-160,66,W-260,C.ink,C.gold,800,a2,1.15);
  ctx.translate(0,(1-a3)*14-(1-a2)*20);drawRich(s.body,R,H-88,36,W-260,'#d6def3',C.gold,400,a3,1.35);
  ctx.restore();
}
function drawExample(s,lt,out){
  if(!s.example)return;
  const a=appear(lt,s.exampleAt??2.4)*out; if(a<=0)return;
  const w=660,x=W-90-w,y=150;
  const lines=richLines(s.example,32,w-64);const h=86+lines.length*44;
  ctx.save();ctx.globalAlpha=a;ctx.translate(30*(1-a),0);
  rrect(x,y,w,h,24);ctx.fillStyle='rgba(28,22,6,.94)';ctx.fill();ctx.strokeStyle=rgba(C.gold,.7);ctx.lineWidth=2;ctx.stroke();
  ctx.textAlign='right';font(22,700);ctx.fillStyle=C.gold;ctx.fillText(STORY.exampleLabel||'לדוגמה',x+w-32,y+44);
  drawRich(s.example,x+w-32,y+92,32,w-64,C.ink,C.gold,400,1,1.38);
  ctx.restore();
}
function drawTech(s,lt,out,yPos){
  if(audience==='business'||!s.tech||!s.tech.length)return;
  const a=appear(lt,s.techAt??2.2)*out; if(a<=0)return;
  const big=audience==='technical', fs=big?24:20, w=big?900:780, x=80,y=yPos||150;
  font(fs,400,true);
  const lines=[];s.tech.forEach(l=>{let cur='';l.split(' ').forEach(wd=>{const nx=cur?cur+' '+wd:wd;if(ctx.measureText(nx).width>w-56&&cur){lines.push(cur);cur='  '+wd;}else cur=nx;});lines.push(cur);});
  const h=70+lines.length*fs*1.5;
  ctx.save();ctx.globalAlpha=a;ctx.translate(-30*(1-a),0);
  rrect(x,y,w,h,18);ctx.fillStyle='rgba(4,8,20,.93)';ctx.fill();ctx.strokeStyle='#2a3a6e';ctx.lineWidth=1.5;ctx.stroke();
  ctx.direction='ltr';ctx.textAlign='left';font(17,700);ctx.fillStyle=C.muted;ctx.fillText(STORY.techLabel||'FOR DEVELOPERS',x+28,y+36);
  font(fs,400,true);ctx.fillStyle='#c7d3f0';lines.forEach((l,i)=>ctx.fillText(l,x+28,y+70+i*fs*1.5));
  ctx.restore();ctx.direction='rtl';
}
function drawTitle(s,lt,out){
  ctx.save();const a1=appear(lt,0.4)*out,a2=appear(lt,1.1)*out,a3=appear(lt,1.9)*out;
  const g=ctx.createLinearGradient(0,H*0.45,0,H);g.addColorStop(0,'rgba(4,7,15,0)');g.addColorStop(.5,'rgba(4,7,15,.85)');ctx.fillStyle=g;ctx.fillRect(0,H*0.45,W,H*0.55);
  ctx.textAlign='right';const R=W-130;
  ctx.globalAlpha=a1;font(32,700);ctx.fillStyle=C.accent;ctx.fillText(s.kicker||'',R,H-330);
  ctx.globalAlpha=1;ctx.translate(0,(1-a2)*24);drawRich(s.headline,R,H-225,104,W-300,C.ink,C.gold,800,a2,1.1);
  ctx.translate(0,-(1-a2)*24+(1-a3)*16);drawRich(s.body,R,H-120,42,W-300,'#d6def3',C.gold,400,a3);
  ctx.restore();
}
function drawRow(s,lt,out){
  const a=appear(lt,1.2)*out; if(a<=0)return;
  ctx.save();ctx.globalAlpha=a*0.75;ctx.fillStyle='#040812';ctx.fillRect(0,0,W,H);ctx.restore();
  const cells=s.cells||[],cols=3,cw=500,ch=124,gap=18,gw=cols*cw+(cols-1)*gap,x0=(W-gw)/2,y0=250;
  ctx.save();ctx.textAlign='right';
  ctx.globalAlpha=a;font(26,700);ctx.fillStyle=C.accent;ctx.fillText(s.kicker||'',x0+gw,y0-50);
  cells.forEach((c,i)=>{
    const k=appear(lt,1.5+i*0.18)*out;if(k<=0)return;
    const col=i%cols,row=Math.floor(i/cols),x=x0+gw-(col+1)*cw-col*gap,y=y0+row*(ch+gap);
    ctx.globalAlpha=k;ctx.save();ctx.translate(0,(1-k)*18);
    rrect(x,y,cw,ch,18);ctx.fillStyle='#101c42';ctx.fill();ctx.strokeStyle=c.warn?rgba(C.warn,.7):'#2f437c';ctx.lineWidth=2;ctx.stroke();
    font(22);ctx.fillStyle=C.muted;ctx.fillText(c.label,x+cw-24,y+36);
    drawRich(c.value,x+cw-24,y+82,36,cw-48,c.warn?C.warn:C.ink,C.gold,800);
    if(audience!=='business'&&c.col){ctx.direction='ltr';ctx.textAlign='left';font(16,400,true);ctx.fillStyle='#7f93c2';ctx.fillText(c.col,x+20,y+ch-16);ctx.direction='rtl';ctx.textAlign='right';}
    ctx.restore();
  });
  ctx.restore();
}
function drawSummary(s,lt,out){
  ctx.save();
  const g=ctx.createLinearGradient(0,H*0.38,0,H);g.addColorStop(0,'rgba(4,7,15,0)');g.addColorStop(.35,'rgba(4,7,15,.9)');ctx.fillStyle=g;ctx.fillRect(0,H*0.38,W,H*0.62);
  const R=W-130;ctx.textAlign='right';
  ctx.globalAlpha=appear(lt,0.4)*out;font(30,700);ctx.fillStyle=C.accent;ctx.fillText(s.kicker||'',R,H-430);
  ctx.globalAlpha=1;drawRich(s.headline,R,H-350,72,W-300,C.ink,C.gold,800,appear(lt,0.8)*out,1.1);
  (s.bullets||[]).forEach((b,i)=>{const k=appear(lt,1.8+i*0.9)*out;if(k<=0)return;const y=H-255+i*78;
    ctx.globalAlpha=k;ctx.beginPath();ctx.arc(R-10,y-13,10,0,7);ctx.fillStyle=C.accent;ctx.fill();
    drawRich(b,R-40,y,38,W-340,'#e3e9f8',C.gold,400,k);});
  ctx.restore();
}
function drawChrome(t,s){
  // progress + chapter ticks
  ctx.fillStyle='rgba(255,255,255,.08)';ctx.fillRect(0,H-6,W,6);
  ctx.fillStyle=C.accent;ctx.fillRect(W-(t/TOTAL)*W,H-6,(t/TOTAL)*W,6);
  if(STORY.credit){ctx.save();ctx.textAlign='left';ctx.direction='ltr';font(20);ctx.fillStyle='rgba(159,176,214,.6)';ctx.fillText(STORY.credit,40,50);ctx.restore();}
  ctx.save();ctx.textAlign='right';font(20,700);ctx.fillStyle='rgba(159,176,214,.65)';ctx.fillText(STORY.brand||'',W-40,50);ctx.restore();
}

/* ---------- frame ---------- */
let T=0;
function draw(t){
  t=clamp(t,0,TOTAL-0.001);
  const s=sceneAt(t),lt=t-s.start;
  const out=s.i<scenes.length-1?1-easeOut((lt-(s.dur-0.5))/0.5):1;
  const cam=camera(t);
  ctx.setTransform(1,0,0,1,0,0);ctx.direction='rtl';
  drawBackground(t,cam);
  ctx.save();ctx.translate(W/2,H/2);ctx.scale(cam.z,cam.z);ctx.translate(-cam.x,-cam.y);
  drawEdges(t,s);nodes.forEach(n=>drawNode(n,t,s));
  ctx.restore();
  // vignette
  const v=ctx.createRadialGradient(W/2,H/2,H*0.45,W/2,H/2,H*1.05);v.addColorStop(0,'rgba(0,0,0,0)');v.addColorStop(1,'rgba(0,0,0,.55)');ctx.fillStyle=v;ctx.fillRect(0,0,W,H);
  if(s.type==='title') drawTitle(s,lt,out);
  else if(s.type==='row'){drawRow(s,lt,out);drawTech(s,lt,out,250+Math.ceil((s.cells||[]).length/3)*142+30);}
  else if(s.type==='summary') drawSummary(s,lt,out);
  else {drawCaption(s,lt,out);drawExample(s,lt,out);drawTech(s,lt,out);}
  // scene fade from black at start
  if(t<0.8){ctx.fillStyle=`rgba(0,0,0,${1-t/0.8})`;ctx.fillRect(0,0,W,H);}
  drawChrome(t,s);
}
window.TOTAL=TOTAL;
window.seek=t=>{T=t;draw(T);};

/* ---------- audio: narration + ambient music ---------- */
let voiceOn=true,musicOn=true,heVoice=null,ac=null,master=null,recDest=null,musicNodes=[],ttsCap=null,dlCap=null;
if(!RENDER&&window.claude&&window.claude.use){
  window.claude.use('tts').then(t=>{ttsCap=t;refreshVoiceBtn();}).catch(()=>{});
  window.claude.use('downloads').then(d=>{dlCap=d;}).catch(()=>{});
}
function refreshVoiceBtn(){const b=document.getElementById('bVoice');if(!b)return;const ok=!!(ttsCap||heVoice);
  b.disabled=!ok;b.title=ok?'':'אין קול עברי בדפדפן הזה (נסו Edge)';if(!ok){voiceOn=false;b.classList.remove('on');}}
function pickVoice(){const vs=speechSynthesis.getVoices().filter(v=>/^he|iw/i.test(v.lang));
  heVoice=vs.find(v=>/natural|online|neural/i.test(v.name))||vs[0]||null;refreshVoiceBtn();}
if('speechSynthesis' in window){speechSynthesis.onvoiceschanged=pickVoice;setTimeout(pickVoice,1500);}
function say(s){
  if(!voiceOn||RENDER)return;
  const txt=s.say||[s.type==='title'?'':s.kicker,s.headline,s.body,...(s.type==='summary'?(s.bullets||[]):[])].filter(Boolean).map(plain).join('. ');
  if(ttsCap){ttsCap.speak(txt,{language:'he',rate:1.05}).catch(()=>{});return;}
  if(!heVoice)return;speechSynthesis.cancel();
  const u=new SpeechSynthesisUtterance(txt);u.voice=heVoice;u.lang=heVoice.lang;u.rate=1.02;speechSynthesis.speak(u);
}
function stopSpeech(){if(ttsCap){try{ttsCap.stop();}catch(e){}}if('speechSynthesis' in window)speechSynthesis.cancel();}
function audioInit(){
  if(ac)return;ac=new (window.AudioContext||window.webkitAudioContext)();
  master=ac.createGain();master.gain.value=musicOn?0.9:0;master.connect(ac.destination);
  recDest=ac.createMediaStreamDestination();master.connect(recDest);
  const lp=ac.createBiquadFilter();lp.type='lowpass';lp.frequency.value=900;lp.connect(master);
  const chords=[[220,261.6,329.6],[174.6,220,261.6],[130.8,196,261.6],[196,246.9,293.7]];
  const voices=[0,1,2].map(i=>{const o=ac.createOscillator();o.type='triangle';const g=ac.createGain();g.gain.value=0.045;o.connect(g);g.connect(lp);o.start();
    const o2=ac.createOscillator();o2.type='sine';o2.detune.value=7;o2.connect(g);o2.start();return{o,o2};});
  musicNodes=voices;
  const step=()=>{const c=chords[Math.floor(ac.currentTime/6)%4];voices.forEach((v,i)=>{v.o.frequency.setTargetAtTime(c[i],ac.currentTime,0.8);v.o2.frequency.setTargetAtTime(c[i]/2,ac.currentTime,0.8);});};
  step();setInterval(step,1000);
}
function chime(){if(!ac||!musicOn)return;const o=ac.createOscillator(),g=ac.createGain();o.type='sine';o.frequency.value=880;
  g.gain.setValueAtTime(0.0001,ac.currentTime);g.gain.exponentialRampToValueAtTime(0.08,ac.currentTime+0.02);g.gain.exponentialRampToValueAtTime(0.0001,ac.currentTime+1.2);
  o.connect(g);g.connect(master);o.start();o.stop(ac.currentTime+1.3);}

/* ---------- player ---------- */
let playing=false,last=0,curScene=-1,recorder=null;
const ui=document.getElementById('ui');
function setPlay(p){playing=p;document.getElementById('bPlay').textContent=p?'השהיה':'המשך';
  if(ttsCap){try{p?ttsCap.resume():ttsCap.pause();}catch(e){}}
  if(!p&&'speechSynthesis' in window)speechSynthesis.pause(); else if(p&&'speechSynthesis' in window)speechSynthesis.resume();
  if(ac)p?ac.resume():ac.suspend();}
function tick(now){
  const dt=Math.min(0.1,(now-last)/1000);last=now;
  if(playing){T+=dt;if(T>=TOTAL){T=TOTAL-0.001;setPlay(false);if(recorder)recorder.stop();}}
  const s=sceneAt(T);if(s.i!==curScene){curScene=s.i;if(playing){say(s);chime();}}
  draw(T);requestAnimationFrame(tick);
}
if(RENDER){document.getElementById('start').remove();ui.remove();draw(0);}
else{
  draw(0);
  document.getElementById('start').onclick=e=>{e.currentTarget.remove();audioInit();curScene=-1;T=0;setPlay(true);last=performance.now();ui.classList.remove('hide');setTimeout(()=>ui.classList.add('hide'),2500);requestAnimationFrame(tick);};
  let hideT;document.addEventListener('mousemove',()=>{if(recorder)return;ui.classList.remove('hide');clearTimeout(hideT);hideT=setTimeout(()=>ui.classList.add('hide'),2500);});
  document.getElementById('bPlay').onclick=()=>setPlay(!playing);
  document.getElementById('bRestart').onclick=()=>{stopSpeech();T=0;curScene=-1;setPlay(true);};
  const sel=document.getElementById('sAud');sel.value=audience;sel.onchange=()=>{audience=sel.value;};
  document.getElementById('bVoice').onclick=e=>{voiceOn=!voiceOn;e.currentTarget.classList.toggle('on',voiceOn);if(!voiceOn)stopSpeech();};
  document.getElementById('bMusic').onclick=e=>{musicOn=!musicOn;e.currentTarget.classList.toggle('on',musicOn);if(master)master.gain.value=musicOn?0.9:0;};
  document.addEventListener('keydown',e=>{if(e.code==='Space'){e.preventDefault();setPlay(!playing);}});
  document.getElementById('bRec').onclick=()=>{
    audioInit();
    const stream=cv.captureStream(30);
    if(musicOn&&recDest)recDest.stream.getAudioTracks().forEach(tr=>stream.addTrack(tr));
    const types=['video/mp4;codecs=avc1.640028,mp4a.40.2','video/mp4','video/webm;codecs=vp9,opus','video/webm'];
    const mime=types.find(m=>window.MediaRecorder&&MediaRecorder.isTypeSupported(m));
    const recEl=document.getElementById('rec');
    if(!mime){recEl.textContent='הדפדפן לא תומך בהקלטה. נסו Chrome או Edge עדכניים.';recEl.style.display='block';setTimeout(()=>recEl.style.display='none',5000);return;}
    const chunks=[];recorder=new MediaRecorder(stream,{mimeType:mime,videoBitsPerSecond:8e6});
    recorder.ondataavailable=e=>e.data.size&&chunks.push(e.data);
    recorder.onstop=()=>{const blob=new Blob(chunks,{type:mime});recorder=null;
      const fname=(STORY.fileName||'etl_story')+(mime.includes('mp4')?'.mp4':'.webm');
      recEl.textContent='הווידאו מוכן. לחצו כאן לשמירה';recEl.style.cursor='pointer';
      recEl.onclick=async()=>{recEl.onclick=null;
        try{ if(dlCap){await dlCap.save({filename:fname,data:blob});}
             else{const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=fname;a.click();}
             recEl.textContent='נשמר: '+fname;}
        catch(e){recEl.textContent='השמירה לא אושרה. אפשר לנסות שוב מההתחלה.';}
        setTimeout(()=>{recEl.style.display='none';recEl.style.cursor='';recEl.textContent='● מקליט, לא לעבור ללשונית אחרת';},6000);};};
    stopSpeech();T=0;curScene=-1;recorder.start(500);setPlay(true);
    document.getElementById('rec').style.display='block';ui.classList.add('hide');
  };
}
</script>
</body>
</html>
~~~~
