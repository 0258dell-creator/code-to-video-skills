---
name: informatica-etl-explainer
description: Turn an Informatica PowerCenter XML export (mapping/workflow) into a tech-explainer style Hebrew video in one HTML file - kinetic text with a yellow marker on key words, illustrations that pop in with + and arrows, a sticky-note example, a typed code window for developers, narration, music and an in-browser "download video" button. Works with Claude alone, no extra tools.
---

# Informatica ETL → explainer video (tech-explainer style)

Input: a PowerCenter XML export (Repository Manager / Designer → Export, or `pmrep objectexport`).
Output: one self-contained HTML file (or published artifact) that plays a 1920x1080 explainer:
- light grid-paper background, headlines that type in word by word, **yellow marker** sweeping behind key words
- illustration stickers that pop in with a bounce, joined by **+** and **←** to show what happens to the data (account + customer ← linked record)
- a yellow sticky note with an example that follows one invented record
- a dark code window that types the real logic with syntax colours ("FOR DEVELOPERS")
- a final "row" scene with the target record as cards, and a summary
- narration (Claude voice when published as an artifact; the browser's Hebrew voice otherwise, best in Edge), upbeat music, pop and whoosh sounds
- a role switch: עסקי + טכני / עסקי בלבד (hides code and column names) / טכני, and a "הורד וידאו" button that records the film to MP4/WebM in Chrome or Edge

Nothing to install: Claude reads the XML, writes the story JSON and inserts it into the template at the end of this skill.

## Rules that always apply

- **No real data.** The XML has only metadata; examples, names and numbers in notes, stickers and the row scene are invented. Never copy values from production tables, logs or screenshots.
- Business text (headline, body, labels, note) is plain Hebrew with no ETL jargon (Joiner, Lookup, Source Qualifier, NULL). Object names, conditions and expressions go only in `code` lines and sticker `tech`, exactly as in the XML.
- If the file has several mappings and the user didn't say which, ask once. Default audience: `both`.

## Step 1. Read the XML

1. `MAPPING` (name, DESCRIPTION), the `SESSION` whose MAPPINGNAME matches, and the `WORKFLOW` running it (STARTTIME / SCHEDULEOPTIONS = when it runs).
2. `SOURCE` / `TARGET`: NAME, DBDNAME / OWNERNAME, DATABASETYPE, BUSINESSNAME, DESCRIPTION, fields.
3. In the mapping: `TRANSFORMATION` (TYPE, DESCRIPTION, TABLEATTRIBUTE) and `CONNECTOR` (FROMINSTANCE → TOINSTANCE) = the order of the flow.
4. Logic per type: Source Qualifier `Source Filter` / `Sql Query`; Joiner `Join Type` + `Join Condition` (outer joins keep unmatched rows: say which); Lookup `Lookup table name` + `Lookup condition`; Filter `Filter Condition`; Router `GROUP` expressions; Expression / Aggregator: ports whose EXPRESSION differs from their name, and GROUPBY ports; Update Strategy expression; session load mode / truncate / file names.

If you can run Python and the XML is large, list these with `xml.etree.ElementTree`; otherwise read it directly.

## Step 2. Write the story JSON

```
{
  "audience": "both",
  "techLabel": "FOR DEVELOPERS",
  "exampleLabel": "לדוגמה",
  "credit": "",                 // small text top-left, e.g. "Data team · fictional examples"
  "fileName": "etl_<mapping>",
  "art": [],                    // optional custom illustrations: {"id": "myIcon", "svg": "<svg viewBox='0 0 200 200'>...</svg>"}
  "scenes": [ ... ]
}
```

Text markup everywhere: `==words==` = yellow marker highlight (1-2 per headline, the words that carry the meaning), `**words**` = bold, `\n` = new line (body, note).

Scene types (all have `duration` in seconds and optional `say` = exact narration; otherwise headline + body are read):

1. **title**: `{"type":"title","layout":"scatter","visAt":0.6,"kicker","headline","body","visual":[{"img","x","y","size","rot"}...],"code":[...]}`. 3-5 stickers placed on the left half (x 150-650, y 220-700). Headline = the business question this flow answers; body = when it runs.
2. **step** (default): `{"chapter":"שלב 3 · חיבור","headline","body","visual":[...],"note","code":[...]}`
   - `visual`: 2-4 stickers with operators between them, read right to left: `{"img":"account","label":"חשבון 1001","tech":"CORE.ACCOUNTS"}`, `{"op":"+"}`, `{"op":"→"}` (drawn as an arrow pointing left), `{"op":"="}`, `{"op":"x"}`. Add `"hl": true` to the result sticker (yellow label). Max ~7 items in total.
   - `note`: the example for this step (1-2 short lines, numbers must add up across scenes).
   - `code`: max 3 lines: object type + name, then condition/expression.
3. **row**: `{"type":"row","chapter","headline","cells":[{"label","value","col","warn"}],"code":[...]}` up to 9 cells = the final target record of the example (business label, value, real column name; `warn` marks it in red with marker).
4. **summary**: `{"type":"summary","kicker","headline","bullets":[{"img","text"}]}` 2-4 bullets: what the business gets.

Illustrations (`img`): database, csv, account, customer, agent, money, calendar, night, clock, link (join), magnifier (lookup), funnel (filter), calculator (calculation), sigma (aggregation), table, warehouse (DWH / target), warning, check, chart, branch, trash (rejected rows), gear, sparkle, shield, code. Pick the one that matches the business meaning; for anything else draw a simple flat SVG (viewBox 0 0 200 200, navy #1d2b53 outlines width 6, flat fills from #2ec4b6 #ffd23f #ff6b6b #8b5cf6 #4cc9f0 #7bd389 #fff, no text or only short Latin text) and add it to `art`.

How to tell the story:
- Merge the Source Qualifiers into one "reading" step; mention source filters in business words. Merge trivial pass-through steps. Keep every join, lookup, filter, aggregation and real calculation.
- One scene per meaningful step: sources (stickers only, with `tech`), each step, target row, summary. Number chapters "שלב 1 · ...", "שלב 2 · ...".
- Headlines up to ~6 words, body one sentence that says WHY the step exists. Follow ONE invented record from step to step.
- Durations: 8 s for a short step, 10-11 s with a note or many stickers; total 90-150 s.

## Step 3. Build the film

Take the template below exactly and replace `/*STORY_JSON*/null` with the JSON (replace every `</` inside the JSON with `<\/`).
- If you can publish artifacts: publish the HTML as an artifact, declare its capabilities `{"tts": {}, "downloads": true}` (Claude voice + saving the recorded video). Viewers press "▶ הפעלה".
- Otherwise save `etl_explainer_<mapping>.html` and give it to the user. It plays in Chrome or Edge (F11 for full screen).

Check before delivering: every sticker `img` exists in the list or in `art`; numbers in notes and the row agree; no real data; no headline over ~8 words.

## Getting a video file

Open the film, move the mouse to show the controls, choose the audience, press "הורד וידאו". The film restarts and records itself in real time (keep the tab in front); at the end a button saves the MP4 (Chrome/Edge) or WebM. The recording includes the picture, music and sound effects; narration cannot be recorded by the browser, so for a voice track play the film with narration and record the screen (Win+Alt+R, or PowerPoint → Insert → Screen Recording).

## Template

~~~~html
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>הסיפור של הנתון</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Heebo:wght@400;700;800;900&display=swap">
<style>
@font-face{font-family:HeeboLocal;font-weight:400;src:url(fonts/heebo-hebrew-400-normal.woff2) format("woff2")}
@font-face{font-family:HeeboLocal;font-weight:700;src:url(fonts/heebo-hebrew-700-normal.woff2) format("woff2")}
@font-face{font-family:HeeboLocal;font-weight:800;src:url(fonts/heebo-hebrew-800-normal.woff2) format("woff2")}
html,body{margin:0;height:100%;background:#1b1b1b;overflow:hidden;font-family:Heebo,HeeboLocal,"Segoe UI",Arial,sans-serif}
#wrap{position:fixed;inset:0;display:flex;align-items:center;justify-content:center}
canvas{width:100vw;height:56.25vw;max-height:100vh;max-width:177.78vh;display:block}
#ui{position:fixed;left:50%;bottom:18px;transform:translateX(-50%);display:flex;gap:8px;align-items:center;
  background:rgba(20,20,20,.85);border-radius:14px;padding:8px 10px;transition:opacity .4s;z-index:5}
#ui.hide{opacity:0;pointer-events:none}
#ui button,#ui select{font:inherit;font-size:15px;color:#fff;background:#333;border:1px solid #555;border-radius:9px;padding:7px 12px;cursor:pointer}
#ui button.on{background:#ffd23f;color:#111;border-color:#ffd23f;font-weight:700}
#ui button:disabled{opacity:.4;cursor:default}
#rec{position:fixed;top:14px;left:14px;max-width:60vw;color:#fff;font-size:15px;font-weight:700;display:none;z-index:5;background:#e63946;padding:7px 13px;border-radius:9px}
#start{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;z-index:6;background:rgba(0,0,0,.35);cursor:pointer}
#start div{font-size:30px;background:#ffd23f;color:#111;font-weight:800;padding:18px 36px;border-radius:16px;box-shadow:0 10px 30px rgba(0,0,0,.3)}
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
<div id="rec">● מקליט, לא לעבור לשונית אחרת</div>
<script>
"use strict";
const STORY = /*STORY_JSON*/null;

/* ================= basics ================= */
const W=1920,H=1080, cv=document.getElementById('c'), ctx=cv.getContext('2d');
const RENDER=location.search.includes('render');
const FONT='Heebo,HeeboLocal,"Segoe UI",Arial,sans-serif', MONO='Consolas,"Cascadia Code","DejaVu Sans Mono",monospace';
const P={paper:'#f6f4ee',grid:'#e7e3d7',ink:'#16181d',soft:'#4a4f5c',navy:'#1d2b53',teal:'#2ec4b6',yellow:'#ffd23f',marker:'rgba(255,214,10,.85)',coral:'#ff6b6b',purple:'#8b5cf6',sky:'#4cc9f0',green:'#7bd389'};
let audience=STORY.audience||'both';
const clamp=(x,a=0,b=1)=>Math.max(a,Math.min(b,x));
const easeOut=x=>1-Math.pow(1-clamp(x),3);
const easeInOut=x=>{x=clamp(x);return x<.5?4*x*x*x:1-Math.pow(-2*x+2,3)/2;};
const back=x=>{x=clamp(x);const c1=1.9,c3=c1+1;return 1+c3*Math.pow(x-1,3)+c1*Math.pow(x-1,2);};
const hash=n=>{n=Math.sin(n*127.1+311.7)*43758.5453;return n-Math.floor(n);};
const plain=s=>String(s||'').replace(/\*\*|==/g,'');
function font(sz,wt=400,mono=false){ctx.font=`${wt} ${sz}px ${mono?MONO:FONT}`;}
function rr(x,y,w,h,r){ctx.beginPath();ctx.roundRect(x,y,w,h,r);}

/* ================= illustration library (inline SVG) ================= */
const S=(inner)=>`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200"><g stroke="#1d2b53" stroke-width="6" stroke-linejoin="round" stroke-linecap="round">${inner}</g></svg>`;
const ART={
 database:S('<path d="M40 50v100c0 11 27 20 60 20s60-9 60-20V50" fill="#2a8fd0"/><path d="M40 84c0 11 27 20 60 20s60-9 60-20M40 117c0 11 27 20 60 20s60-9 60-20" fill="none"/><ellipse cx="100" cy="50" rx="60" ry="20" fill="#9be1f8"/><circle cx="136" cy="98" r="5" fill="#ffd23f" stroke="none"/><circle cx="136" cy="131" r="5" fill="#7bd389" stroke="none"/>'),
 csv:S('<path d="M55 22h66l34 34v122H55z" fill="#fff"/><path d="M121 22v34h34" fill="#dfe6f5"/><path d="M75 128h60M75 148h60M75 168h40" fill="none" stroke-width="5"/><rect x="36" y="70" width="92" height="42" rx="8" fill="#2ec4b6"/><text x="82" y="100" font-family="Arial" font-weight="900" font-size="26" fill="#fff" stroke="none" text-anchor="middle">CSV</text>'),
 account:S('<path d="M45 20h80l30 30v130H45z" fill="#fff"/><path d="M125 20v30h30" fill="#dfe6f5"/><path d="M65 60h50M65 82h70M65 104h40" fill="none" stroke-width="5"/><path d="M125 112l32 12v24c0 20-14 32-32 38-18-6-32-18-32-38v-24z" fill="#2ec4b6"/><path d="M111 147l10 10 18-20" fill="none" stroke="#fff"/>'),
 customer:S('<path d="M38 182c0-38 28-62 62-62s62 24 62 62z" fill="#8b5cf6"/><circle cx="100" cy="72" r="38" fill="#ffd2b3"/><path d="M64 66c2-26 20-38 38-38 22 0 36 14 36 36-14-2-30-8-40-20-8 12-20 20-34 22z" fill="#5b3a29"/>'),
 agent:S('<path d="M38 182c0-38 28-62 62-62s62 24 62 62z" fill="#1d2b53"/><path d="M100 122l-12 14 12 46 12-46z" fill="#ff6b6b"/><circle cx="100" cy="72" r="36" fill="#ffd2b3"/><path d="M66 74c0-26 14-42 34-42s34 16 34 42" fill="none"/><rect x="56" y="66" width="16" height="26" rx="6" fill="#4cc9f0"/><rect x="128" y="66" width="16" height="26" rx="6" fill="#4cc9f0"/><path d="M136 92c0 14-10 20-24 20" fill="none" stroke-width="4"/>'),
 money:S('<rect x="22" y="48" width="130" height="78" rx="10" fill="#7bd389"/><circle cx="87" cy="87" r="22" fill="#fff"/><text x="87" y="97" font-family="Arial" font-weight="900" font-size="28" fill="#1d2b53" stroke="none" text-anchor="middle">₪</text><ellipse cx="140" cy="160" rx="38" ry="13" fill="#ffd23f"/><path d="M102 142v18c0 7 17 13 38 13s38-6 38-13v-18" fill="#f4b400"/><ellipse cx="140" cy="142" rx="38" ry="13" fill="#ffd23f"/>'),
 calendar:S('<rect x="30" y="40" width="140" height="132" rx="14" fill="#fff"/><path d="M30 54a14 14 0 0 1 14-14h112a14 14 0 0 1 14 14v26H30z" fill="#ff6b6b"/><path d="M68 26v28M132 26v28" fill="none"/><rect x="48" y="96" width="24" height="22" rx="4" fill="#dfe6f5" stroke-width="4"/><rect x="88" y="96" width="24" height="22" rx="4" fill="#ffd23f" stroke-width="4"/><rect x="128" y="96" width="24" height="22" rx="4" fill="#dfe6f5" stroke-width="4"/><rect x="48" y="132" width="24" height="22" rx="4" fill="#dfe6f5" stroke-width="4"/><rect x="88" y="132" width="24" height="22" rx="4" fill="#dfe6f5" stroke-width="4"/>'),
 night:S('<circle cx="100" cy="100" r="78" fill="#1d2b53"/><path d="M118 52a46 46 0 1 0 30 76 40 40 0 1 1-30-76z" fill="#ffd23f"/><path d="M58 60l4 9 9 4-9 4-4 9-4-9-9-4 9-4z" fill="#fff" stroke="none"/><circle cx="70" cy="128" r="4" fill="#fff" stroke="none"/><circle cx="150" cy="70" r="3" fill="#fff" stroke="none"/>'),
 link:S('<rect x="22" y="70" width="96" height="60" rx="30" fill="none" stroke="#2ec4b6" stroke-width="20"/><rect x="82" y="70" width="96" height="60" rx="30" fill="none" stroke="#8b5cf6" stroke-width="20"/><rect x="22" y="70" width="96" height="60" rx="30" fill="none" stroke-width="4"/><rect x="82" y="70" width="96" height="60" rx="30" fill="none" stroke-width="4"/>'),
 magnifier:S('<path d="M128 128l46 46" stroke-width="20"/><path d="M128 128l46 46" stroke="#8b5cf6" stroke-width="10"/><circle cx="86" cy="86" r="58" fill="#bde9ff"/><path d="M58 70a34 34 0 0 1 30-22" fill="none" stroke="#fff" stroke-width="8"/>'),
 funnel:S('<path d="M24 30h152l-56 66v58l-40 22V96z" fill="#4cc9f0"/><path d="M24 30h152" fill="none"/><circle cx="60" cy="16" r="8" fill="#7bd389"/><circle cx="100" cy="12" r="8" fill="#7bd389"/><circle cx="140" cy="16" r="8" fill="#ff6b6b"/><circle cx="100" cy="190" r="7" fill="#7bd389" stroke-width="4"/>'),
 calculator:S('<rect x="44" y="20" width="112" height="160" rx="16" fill="#e8edf8"/><rect x="60" y="36" width="80" height="34" rx="6" fill="#2ec4b6"/><g stroke-width="4">'+[0,1,2].map(r=>[0,1,2].map(c=>`<rect x="${60+c*28}" y="${84+r*28}" width="22" height="20" rx="4" fill="${r===2&&c===2?'#ff6b6b':'#fff'}"/>`).join('')).join('')+'</g><rect x="60" y="150" width="78" height="18" rx="4" fill="#ffd23f" stroke-width="4"/>'),
 sigma:S('<rect x="58" y="34" width="108" height="130" rx="12" fill="#dfe6f5"/><rect x="46" y="46" width="108" height="130" rx="12" fill="#fff"/><rect x="34" y="58" width="108" height="130" rx="12" fill="#ffd23f"/><path d="M110 88H64l26 32-26 32h46" fill="none" stroke-width="9"/>'),
 warehouse:S('<rect x="36" y="22" width="128" height="160" rx="12" fill="#1d2b53"/><rect x="50" y="38" width="100" height="34" rx="6" fill="#2a3f7a" stroke-width="4"/><rect x="50" y="84" width="100" height="34" rx="6" fill="#2a3f7a" stroke-width="4"/><rect x="50" y="130" width="100" height="34" rx="6" fill="#2a3f7a" stroke-width="4"/><circle cx="132" cy="55" r="6" fill="#7bd389" stroke="none"/><circle cx="132" cy="101" r="6" fill="#ffd23f" stroke="none"/><circle cx="132" cy="147" r="6" fill="#2ec4b6" stroke="none"/><path d="M62 55h40M62 101h40M62 147h40" stroke="#9fb3e6" stroke-width="5"/>'),
 warning:S('<path d="M100 22l84 150H16z" fill="#ffd23f"/><path d="M100 76v46" fill="none" stroke-width="14"/><circle cx="100" cy="146" r="8" fill="#1d2b53"/>'),
 check:S('<circle cx="100" cy="100" r="74" fill="#2ec4b6"/><path d="M62 102l26 26 50-56" fill="none" stroke="#fff" stroke-width="16"/>'),
 chart:S('<path d="M30 170h146" fill="none"/><rect x="42" y="110" width="28" height="58" fill="#4cc9f0"/><rect x="84" y="80" width="28" height="88" fill="#8b5cf6"/><rect x="126" y="44" width="28" height="124" fill="#2ec4b6"/><path d="M40 92l44-30 40 16 44-46" fill="none" stroke="#ff6b6b" stroke-width="8"/>'),
 branch:S('<rect x="40" y="62" width="120" height="114" fill="#fff"/><path d="M30 66l70-40 70 40z" fill="#ff6b6b"/><rect x="84" y="128" width="32" height="48" fill="#4cc9f0"/><rect x="56" y="88" width="24" height="24" fill="#ffd23f" stroke-width="4"/><rect x="120" y="88" width="24" height="24" fill="#ffd23f" stroke-width="4"/>'),
 trash:S('<path d="M50 60h100l-10 116H60z" fill="#ff6b6b"/><rect x="38" y="42" width="124" height="20" rx="6" fill="#ff9a9a"/><path d="M82 32h36" fill="none"/><path d="M82 86v66M118 86v66" fill="none" stroke="#fff" stroke-width="7"/>'),
 gear:S('<path d="M100 26l12 2 4 18 14 6 15-10 9 9-10 15 6 14 18 4 2 12-2 12-18 4-6 14 10 15-9 9-15-10-14 6-4 18-12 2-12-2-4-18-14-6-15 10-9-9 10-15-6-14-18-4-2-12 2-12 18-4 6-14-10-15 9-9 15 10 14-6 4-18z" fill="#8b5cf6"/><circle cx="100" cy="100" r="26" fill="#fff"/>'),
 sparkle:S('<path d="M100 18l18 64 64 18-64 18-18 64-18-64-64-18 64-18z" fill="#ffd23f"/><circle cx="160" cy="40" r="10" fill="#2ec4b6"/><circle cx="40" cy="160" r="8" fill="#ff6b6b"/>'),
 table:S('<rect x="24" y="40" width="152" height="120" rx="10" fill="#fff"/><path d="M24 50a10 10 0 0 1 10-10h132a10 10 0 0 1 10 10v22H24z" fill="#2ec4b6"/><path d="M24 102h152M24 132h152M76 40v120M126 40v120" fill="none" stroke-width="4"/><rect x="80" y="106" width="42" height="22" fill="#ffd23f" stroke="none"/>'),
 clock:S('<circle cx="100" cy="100" r="76" fill="#fff"/><circle cx="100" cy="100" r="62" fill="#e8f7ff" stroke-width="4"/><path d="M100 58v42l28 16" fill="none" stroke-width="9"/><circle cx="100" cy="100" r="7" fill="#ff6b6b"/>'),
 shield:S('<path d="M100 20l66 24v50c0 44-30 70-66 86-36-16-66-42-66-86V44z" fill="#2ec4b6"/><path d="M70 102l22 22 40-44" fill="none" stroke="#fff" stroke-width="14"/>'),
 code:S('<rect x="20" y="36" width="160" height="128" rx="14" fill="#0f172a"/><path d="M20 62h160" fill="none" stroke="#33415c" stroke-width="4"/><circle cx="38" cy="49" r="5" fill="#ff6b6b" stroke="none"/><circle cx="54" cy="49" r="5" fill="#ffd23f" stroke="none"/><circle cx="70" cy="49" r="5" fill="#7bd389" stroke="none"/><path d="M60 92l-18 18 18 18M140 92l18 18-18 18M112 86l-24 52" fill="none" stroke="#4cc9f0" stroke-width="8"/>')
};
const IMG={};let imgsReady=0,imgsTotal=0;
function loadArt(key,svg){imgsTotal++;const im=new Image();im.onload=()=>imgsReady++;im.onerror=()=>imgsReady++;im.src='data:image/svg+xml;charset=utf-8,'+encodeURIComponent(svg);IMG[key]=im;}
for(const k in ART) loadArt(k,ART[k]);
// custom inline SVGs written into the story
(STORY.art||[]).forEach(a=>loadArt(a.id,a.svg));

/* ================= timeline ================= */
let T0=0;
const scenes=STORY.scenes.map((s,i)=>{
  const words=(plain(s.headline)+' '+plain(s.body)).split(/\s+/).filter(Boolean).length;
  const items=(s.visual||[]);
  const dur=s.duration||clamp(words/2.3+2+items.length*0.35,6,16);
  const sc={...s,i,start:T0,dur,items};T0+=dur;return sc;
});
const TOTAL=T0;
const sceneAt=t=>scenes.find(s=>t>=s.start&&t<s.start+s.dur)||scenes[scenes.length-1];
const appear=(lt,at,d=.5)=>easeOut((lt-at)/d);
const VIS_AT=1.4;
// sound events (pops) per scene
scenes.forEach(s=>{s.events=[];(s.items||[]).forEach((it,k)=>s.events.push(s.start+(s.visAt??VIS_AT)+k*0.42));if(s.note)s.events.push(s.start+(s.noteAt??noteAtDefault(s)));});
function noteAtDefault(s){return (s.visAt??VIS_AT)+(s.items||[]).length*0.42+0.6;}

/* ================= rich text with yellow marker ================= */
// syntax: **bold**  ==marker highlight==
function layout(str,size,maxW,weight){
  const toks=[];let bold=false,mark=false;
  String(str||'').split('\n').forEach((par,pi)=>{
    if(pi)toks.push({br:true});
    let prevEnd=' ';
    par.split(/(\*\*|==)/).forEach(seg=>{
      if(seg==='**'){bold=!bold;return;} if(seg==='=='){mark=!mark;return;}
      if(!seg)return;
      const glue=!/^\s/.test(seg)&&!/\s$/.test(prevEnd)&&toks.length&&!toks[toks.length-1].br;
      seg.split(/\s+/).filter(Boolean).forEach((w,wi)=>toks.push({w,bold,mark,ns:wi===0&&glue}));
      prevEnd=seg;
    });
  });
  const lines=[];let line=[],lw=0;const sp=size*0.27;
  toks.forEach(tk=>{
    if(tk.br){lines.push(line);line=[];lw=0;return;}
    font(size,tk.bold||tk.mark?900:weight);tk.ww=ctx.measureText(tk.w).width;
    if(line.length&&!tk.ns&&lw+sp+tk.ww>maxW){lines.push(line);line=[];lw=0;}
    tk.x=lw+(line.length&&!tk.ns?sp:0);lw=tk.x+tk.ww;line.push(tk);
  });
  if(line.length)lines.push(line);
  lines.forEach(l=>l.width=l.length?l[l.length-1].x+l[l.length-1].ww:0);
  return lines;
}
/* draw RTL. opts: color, boldColor, weight, lh, at (start time), stagger (per word), markAt, lt, align('right'|'center') */
function drawText(str,xR,y,size,maxW,o){
  const lines=layout(str,size,maxW,o.weight||400);const lh=size*(o.lh||1.3);const sp=size*0.27;
  let k=0;
  lines.forEach((ln,li)=>{
    const yy=y+li*lh; const off=o.align==='center'?(maxW-ln.width)/2:0; const R=xR-off;
    // marker runs
    let i=0;
    while(i<ln.length){
      if(!ln[i].mark){i++;continue;}
      let j=i;while(j+1<ln.length&&ln[j+1].mark)j++;
      const x1=R-ln[i].x+size*0.12, x0=R-(ln[j].x+ln[j].ww)-size*0.12;
      const p=easeInOut((o.lt-(o.markAt??o.at+0.6)-li*0.15)/0.55);
      if(p>0){ctx.save();ctx.fillStyle=P.marker;ctx.beginPath();
        const w=(x1-x0)*p, top=yy-size*0.78, hh=size*0.98;
        ctx.moveTo(x1,top+4);ctx.lineTo(x1-w,top);ctx.lineTo(x1-w+4,top+hh);ctx.lineTo(x1-2,top+hh+3);ctx.closePath();ctx.fill();ctx.restore();}
      i=j+1;
    }
    ln.forEach(tk=>{
      const a=o.stagger?easeOut((o.lt-o.at-k*o.stagger)/0.35):easeOut((o.lt-o.at)/0.5);k++;
      if(a<=0)return;
      ctx.save();ctx.globalAlpha=a;font(size,tk.bold||tk.mark?900:(o.weight||400));
      ctx.fillStyle=tk.bold&&!tk.mark?(o.boldColor||o.color):o.color;ctx.textAlign='right';
      ctx.fillText(tk.w,R-tk.x,yy+(1-a)*size*0.35);ctx.restore();
    });
  });
  return lines.length*lh;
}

/* ================= scene pieces ================= */
function drawPaper(t){
  ctx.fillStyle=P.paper;ctx.fillRect(0,0,W,H);
  // soft color blobs
  [[.15,.25,P.teal,.10],[.85,.75,P.yellow,.16],[.75,.15,P.purple,.07]].forEach(([x,y,c,a],i)=>{
    const cx=W*x+Math.sin(t*.2+i)*60,cy=H*y+Math.cos(t*.17+i)*40;const g=ctx.createRadialGradient(cx,cy,10,cx,cy,520);
    g.addColorStop(0,hexA(c,a));g.addColorStop(1,hexA(c,0));ctx.fillStyle=g;ctx.fillRect(0,0,W,H);});
  ctx.strokeStyle=P.grid;ctx.lineWidth=1.2;const off=(t*6)%48;
  for(let x=-off;x<W;x+=48){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,H);ctx.stroke();}
  for(let y=-off;y<H;y+=48){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(W,y);ctx.stroke();}
}
function hexA(hex,a){const n=parseInt(hex.slice(1),16);return `rgba(${n>>16&255},${n>>8&255},${n&255},${a})`;}
function drawSticker(it,cx,cy,k,t,idx,size=196){
  if(k<=0)return;
  const s=back(k)*(it.scale||1), rot=((it.rot??((hash(idx+3)-.5)*10))*Math.PI/180)*(0.3+0.7*k)+(1-k)*-0.4;
  const fy=Math.sin(t*1.6+idx)*5;
  ctx.save();ctx.translate(cx,cy+fy);ctx.rotate(rot);ctx.scale(s,s);
  ctx.shadowColor='rgba(20,24,40,.22)';ctx.shadowBlur=26;ctx.shadowOffsetY=12;
  rr(-size/2,-size/2,size,size,30);ctx.fillStyle='#fff';ctx.fill();ctx.shadowColor='transparent';
  ctx.lineWidth=4;ctx.strokeStyle=P.ink;ctx.stroke();
  const im=IMG[it.img]; if(im&&im.complete) ctx.drawImage(im,-size*0.39,-size*0.39,size*0.78,size*0.78);
  ctx.restore();
  if(it.label){ // tape label
    const a=appear(k*1.0,0.55,0.4);if(a<=0)return;
    font(26,800);const tw=ctx.measureText(it.label).width+34;
    ctx.save();ctx.globalAlpha=a;ctx.translate(cx,cy+size/2+30+fy);ctx.rotate(rot*0.5);
    rr(-tw/2,-22,tw,44,10);ctx.fillStyle=it.hl?P.yellow:P.ink;ctx.fill();
    ctx.fillStyle=it.hl?P.ink:'#fff';ctx.textAlign='center';ctx.fillText(it.label,0,10);ctx.restore();
  }
  if(it.tech&&audience!=='business'){
    const a=appear(k,0.7,0.4);ctx.save();ctx.globalAlpha=a*0.85;ctx.direction='ltr';font(17,700,true);ctx.fillStyle=P.soft;ctx.textAlign='center';
    ctx.fillText(it.tech,cx,cy+size/2+(it.label?78:34)+fy);ctx.restore();ctx.direction='rtl';
  }
}
function drawOp(op,cx,cy,k){
  if(k<=0)return;const s=back(k);ctx.save();ctx.translate(cx,cy);ctx.scale(s,s);ctx.strokeStyle=P.ink;ctx.lineWidth=12;ctx.lineCap='round';ctx.lineJoin='round';
  ctx.beginPath();
  if(op==='+'){ctx.moveTo(-24,0);ctx.lineTo(24,0);ctx.moveTo(0,-24);ctx.lineTo(0,24);}
  else if(op==='='){ctx.moveTo(-24,-10);ctx.lineTo(24,-10);ctx.moveTo(-24,12);ctx.lineTo(24,12);}
  else if(op==='x'){ctx.strokeStyle=P.coral;ctx.moveTo(-20,-20);ctx.lineTo(20,20);ctx.moveTo(20,-20);ctx.lineTo(-20,20);}
  else {const L=60*k;ctx.moveTo(30,0);ctx.lineTo(30-L,0);ctx.moveTo(-14,-18);ctx.lineTo(-32,0);ctx.lineTo(-14,18);} // arrow pointing left (RTL flow)
  ctx.stroke();ctx.restore();
}
function drawVisual(s,lt,t,cy){
  const items=s.items;if(!items.length)return;
  const at=s.visAt??VIS_AT;
  if(s.layout==='scatter'){
    items.forEach((it,k)=>{const kk=appear(lt,at+k*0.42,0.55);const x=it.x??(W*(0.12+0.76*hash(k+1))),y=it.y??(H*(0.3+0.4*hash(k+7)));drawSticker(it,x,y,kk,t,k,it.size||170);});return;
  }
  const SW=it=>it.op?100:(it.size||196)+70;
  const total=items.reduce((a,it)=>a+SW(it),0);
  let x=W/2+total/2;
  items.forEach((it,k)=>{const w=SW(it);const cx=x-w/2;x-=w;const kk=appear(lt,at+k*0.42,0.55);
    if(it.op) drawOp(it.op,cx,cy,kk); else drawSticker(it,cx,cy,kk,t,k,it.size||196);});
}
function drawNote(s,lt,x,y,w){
  if(!s.note)return;const k=appear(lt,s.noteAt??noteAtDefault(s),0.5);if(k<=0)return;
  const lines=layout(s.note,29,w-64,400);const h=96+lines.length*40;
  ctx.save();ctx.translate(x+w/2,y+h/2);ctx.rotate((1.8-(1-k)*8)*Math.PI/180);ctx.scale(back(k),back(k));
  ctx.shadowColor='rgba(20,24,40,.22)';ctx.shadowBlur=22;ctx.shadowOffsetY=10;
  ctx.fillStyle='#ffe66d';ctx.fillRect(-w/2,-h/2,w,h);ctx.shadowColor='transparent';
  ctx.fillStyle='rgba(255,255,255,.55)';ctx.fillRect(-60,-h/2-14,120,30); // tape
  ctx.textAlign='right';font(22,800);ctx.fillStyle='#8a6d00';ctx.fillText(STORY.exampleLabel||'לדוגמה',w/2-32,-h/2+46);
  drawText(s.note,w/2-32,-h/2+92,29,w-64,{color:P.ink,lt:99,at:0,markAt:0,lh:1.38});
  ctx.restore();
}
const FUNCS=/^(IIF|ISNULL|SUM|COUNT|ROUND|TRUNC|DATE_DIFF|SYSDATE|SESSSTARTTIME|NOT|AND|OR|DECODE|NVL|MAX|MIN|AVG|TO_DATE|TO_CHAR|SUBSTR|LTRIM|RTRIM|IN)$/;
const KW=/^(Joiner|Filter|Lookup|Aggregator|Expression|Router|Sorter|Target|Source|Qualifier|GROUP|BY|ON|Normal|Master|Outer|Detail|Full|Join|Insert|Update|Truncate|SQ_\w+|JNR_\w+|LKP_\w+|EXP_\w+|FIL_\w+|AGG_\w+|RTR_\w+|UPD_\w+)$/;
function drawCode(s,lt,x,y,w){
  if(audience==='business'||!s.code||!s.code.length)return;
  const at=s.codeAt??((s.visAt??VIS_AT)+0.8);const k=appear(lt,at,0.45);if(k<=0)return;
  const fs=audience==='technical'?24:21, lh=fs*1.55;
  font(fs,400,true);
  const lines=[];s.code.forEach(l=>{let cur='';l.split(' ').forEach(wd=>{const nx=cur?cur+' '+wd:wd;if(ctx.measureText(nx).width>w-56&&cur){lines.push(cur);cur='    '+wd;}else cur=nx;});lines.push(cur);});
  const h=64+lines.length*lh+18;
  ctx.save();ctx.translate(0,(1-k)*40);ctx.globalAlpha=k;
  ctx.shadowColor='rgba(10,15,30,.35)';ctx.shadowBlur=30;ctx.shadowOffsetY=14;
  rr(x,y,w,h,16);ctx.fillStyle='#0f172a';ctx.fill();ctx.shadowColor='transparent';
  ['#ff5f57','#febc2e','#28c840'].forEach((c,i)=>{ctx.beginPath();ctx.arc(x+26+i*22,y+24,7,0,7);ctx.fillStyle=c;ctx.fill();});
  ctx.direction='ltr';ctx.textAlign='left';font(16,700);ctx.fillStyle='#7d8bab';ctx.fillText(STORY.techLabel||'FOR DEVELOPERS',x+100,y+30);
  // typed reveal
  let budget=Math.max(0,(lt-at-0.2)*95);
  lines.forEach((ln,i)=>{
    if(budget<=0)return;const show=ln.slice(0,Math.floor(budget));budget-=ln.length;
    let cx=x+26;const cy=y+64+i*lh+fs*0.4;
    (show.match(/'[^']*'?|[A-Za-z_$][A-Za-z0-9_$.]*|\d+(?:\.\d+)?|\s+|./g)||[]).forEach(tk=>{
      let c='#e6edf3';
      if(tk[0]==="'")c='#ffb86b';else if(/^\d/.test(tk))c='#bd93f9';else if(FUNCS.test(tk))c='#ffd23f';else if(KW.test(tk))c='#ff79c6';else if(/^[A-Z][A-Z0-9_$.]+$/.test(tk))c='#8be9fd';else if(/^[=<>!+*\/-]+$/.test(tk))c='#ff79c6';
      font(fs,tk.match(/^[A-Z_]{3,}$/)?700:400,true);ctx.fillStyle=c;ctx.fillText(tk,cx,cy);cx+=ctx.measureText(tk).width;});
    if(budget<=0&&Math.floor(lt*2.5)%2===0){ctx.fillStyle='#ffd23f';ctx.fillRect(cx+2,cy-fs*0.8,fs*0.55,fs);}
  });
  ctx.restore();ctx.direction='rtl';
}
function drawHeader(s,lt,t){
  // chapter pill + progress
  const n=scenes.length;const gw=(W-240)/n;
  scenes.forEach((sc,i)=>{const x=W-120-(i+1)*gw;ctx.fillStyle=i<s.i?P.ink:(i===s.i?P.yellow:'rgba(22,24,29,.12)');rr(x+3,34,gw-6,8,4);ctx.fill();
    if(i===s.i){ctx.fillStyle=P.ink;rr(x+3,34,(gw-6)*clamp((t-sc.start)/sc.dur),8,4);ctx.fill();}});
  if(s.chapter){const k=appear(lt,0.15,0.4);font(24,800);const tw=ctx.measureText(s.chapter).width+36;
    ctx.save();ctx.globalAlpha=k;ctx.translate((1-k)*-30,0);rr(W-120-tw,70,tw,46,23);ctx.fillStyle=P.ink;ctx.fill();ctx.fillStyle='#fff';ctx.textAlign='right';ctx.fillText(s.chapter,W-120-18,101);ctx.restore();}
  if(STORY.credit){ctx.save();ctx.direction='ltr';ctx.textAlign='left';font(19,700);ctx.fillStyle='rgba(22,24,29,.45)';ctx.fillText(STORY.credit,120,100);ctx.restore();}
}
function drawStep(s,lt,t){
  const R=W-120;
  drawText(s.headline,R,210,74,W-240,{color:P.ink,weight:900,lt,at:0.25,stagger:0.07,lh:1.12});
  const hl=layout(s.headline,74,W-240,900).length;
  const by=210+hl*74*1.12+8;
  if(s.body) drawText(s.body,R,by,36,W-380,{color:P.soft,boldColor:P.ink,lt,at:0.9,lh:1.35});
  const bl=s.body?layout(s.body,36,W-380,400).length:0;
  const vy=Math.max(560,by+bl*48+150);
  drawVisual(s,lt,t,Math.min(vy,600));
  const bottomY=Math.min(vy,600)+175;
  const showCode=audience!=='business'&&s.code&&s.code.length;
  if(s.note) drawNote(s,lt,showCode?W-120-600:(W-680)/2,bottomY,showCode?600:680);
  if(showCode) drawCode(s,lt,120,bottomY+6,s.note?980:W-240);
}
function drawTitle(s,lt,t){
  drawVisual(s,lt,t,0);
  const R=W-150;
  if(s.kicker){font(30,800);ctx.save();ctx.globalAlpha=appear(lt,0.2);ctx.fillStyle=P.teal;ctx.textAlign='right';ctx.fillText(s.kicker,R,400);ctx.restore();}
  drawText(s.headline,R,520,112,W-520,{color:P.ink,weight:900,lt,at:0.45,stagger:0.09,lh:1.05,markAt:1.5});
  const hl=layout(s.headline,112,W-520,900).length;
  drawText(s.body,R,520+hl*118+30,42,W-560,{color:P.soft,boldColor:P.ink,lt,at:1.4,lh:1.3});
  if(s.code&&audience!=='business') drawCode(s,lt,120,H-250,860);
}
function drawRow(s,lt,t){
  const R=W-120;
  drawText(s.headline,R,210,70,W-240,{color:P.ink,weight:900,lt,at:0.25,stagger:0.07});
  const cells=s.cells||[],cols=3,cw=520,ch=150,gap=24,gw=cols*cw+(cols-1)*gap,x0=(W-gw)/2,y0=300;
  cells.forEach((c,i)=>{
    const k=appear(lt,0.9+i*0.16,0.45);if(k<=0)return;
    const col=i%cols,row=Math.floor(i/cols),x=x0+gw-(col+1)*cw-col*gap,y=y0+row*(ch+gap);
    ctx.save();ctx.translate(x+cw/2,y+ch/2);ctx.scale(back(k),back(k));ctx.translate(-(x+cw/2),-(y+ch/2));
    ctx.shadowColor='rgba(20,24,40,.15)';ctx.shadowBlur=18;ctx.shadowOffsetY=8;rr(x,y,cw,ch,22);ctx.fillStyle='#fff';ctx.fill();ctx.shadowColor='transparent';
    ctx.lineWidth=3;ctx.strokeStyle=P.ink;ctx.stroke();
    font(24,700);ctx.fillStyle=P.soft;ctx.textAlign='right';ctx.fillText(c.label,x+cw-26,y+44);
    drawText(c.warn?`==${c.value}==`:`**${c.value}**`,x+cw-26,y+102,44,cw-52,{color:c.warn?'#c1121f':P.ink,lt,at:0,markAt:1.4+i*0.16});
    if(c.col&&audience!=='business'){ctx.direction='ltr';ctx.textAlign='left';font(16,400,true);ctx.fillStyle='#8a90a0';ctx.fillText(c.col,x+22,y+ch-18);ctx.direction='rtl';}
    ctx.restore();
  });
  if(s.code&&audience!=='business') drawCode({...s,codeAt:s.codeAt??3.4},lt,120,y0+3*(ch+gap)+10,W-240);
}
function drawSummary(s,lt,t){
  const R=W-150;
  if(s.kicker){font(30,800);ctx.save();ctx.globalAlpha=appear(lt,0.2);ctx.fillStyle=P.teal;ctx.textAlign='right';ctx.fillText(s.kicker,R,200);ctx.restore();}
  drawText(s.headline,R,300,92,W-300,{color:P.ink,weight:900,lt,at:0.4,stagger:0.08});
  (s.bullets||[]).forEach((b,i)=>{
    const at=1.6+i*1.1,k=appear(lt,at,0.5);if(k<=0)return;const y=470+i*150;
    drawSticker({img:b.img||'check'},R-50,y-14,k,t,i+20,96);
    drawText(b.text||b,R-130,y,46,W-460,{color:P.ink,lt,at:at+0.2,markAt:at+0.6});
  });
  drawVisual({...s,items:s.items||[]},lt,t,0);
}

/* ================= frame ================= */
let T=0;
function draw(t){
  t=clamp(t,0,TOTAL-0.001);const s=sceneAt(t),lt=t-s.start;
  ctx.setTransform(1,0,0,1,0,0);ctx.direction='rtl';
  drawPaper(t);
  const last=s.i===scenes.length-1;
  const inK=easeOut(lt/0.45), outK=last?0:easeInOut((lt-(s.dur-0.35))/0.35);
  const z=1+0.025*(lt/s.dur);
  ctx.save();
  ctx.translate(W/2,H/2);ctx.scale(z,z);ctx.translate(-W/2+(1-inK)*-90+outK*140,-H/2);
  ctx.globalAlpha=Math.min(inK,1-outK);
  if(s.type==='title')drawTitle(s,lt,t);else if(s.type==='row')drawRow(s,lt,t);else if(s.type==='summary')drawSummary(s,lt,t);else drawStep(s,lt,t);
  ctx.restore();
  drawHeader(s,lt,t);
  // whip flash between scenes
  if(!last&&lt>s.dur-0.12){ctx.fillStyle=`rgba(255,255,255,${(lt-(s.dur-0.12))/0.12*0.6})`;ctx.fillRect(0,0,W,H);}
  if(t<0.5){ctx.fillStyle=`rgba(0,0,0,${1-t/0.5})`;ctx.fillRect(0,0,W,H);}
}
window.TOTAL=TOTAL;
window.seek=t=>{T=t;draw(T);};
window.isReady=()=>imgsReady>=imgsTotal;

/* ================= audio ================= */
let voiceOn=true,musicOn=true,heVoice=null,ac=null,master=null,sfx=null,recDest=null,ttsCap=null,dlCap=null;
if(!RENDER&&window.claude&&window.claude.use){
  window.claude.use('tts').then(t=>{ttsCap=t;refreshVoiceBtn();}).catch(()=>{});
  window.claude.use('downloads').then(d=>{dlCap=d;}).catch(()=>{});
}
function refreshVoiceBtn(){const b=document.getElementById('bVoice');if(!b)return;const ok=!!(ttsCap||heVoice);b.disabled=!ok;b.title=ok?'':'אין קול עברי בדפדפן הזה (נסו Edge)';if(!ok){voiceOn=false;b.classList.remove('on');}}
function pickVoice(){const vs=speechSynthesis.getVoices().filter(v=>/^(he|iw)/i.test(v.lang));heVoice=vs.find(v=>/natural|online|neural/i.test(v.name))||vs[0]||null;refreshVoiceBtn();}
if('speechSynthesis' in window){speechSynthesis.onvoiceschanged=pickVoice;setTimeout(pickVoice,1500);}
function stopSpeech(){if(ttsCap){try{ttsCap.stop();}catch(e){}}if('speechSynthesis' in window)speechSynthesis.cancel();}
function say(s){
  if(!voiceOn||RENDER)return;
  const txt=s.say||[s.type==='title'?'':'',s.headline,s.body,...(s.type==='summary'?(s.bullets||[]).map(b=>b.text||b):[])].filter(Boolean).map(plain).join('. ');
  if(ttsCap){ttsCap.speak(txt,{language:'he',rate:1.05}).catch(()=>{});return;}
  if(!heVoice)return;speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(txt);u.voice=heVoice;u.lang=heVoice.lang;u.rate=1.03;speechSynthesis.speak(u);
}
function audioInit(){
  if(ac)return;ac=new (window.AudioContext||window.webkitAudioContext)();
  master=ac.createGain();master.gain.value=musicOn?1:0;master.connect(ac.destination);
  sfx=ac.createGain();sfx.gain.value=1;sfx.connect(ac.destination);
  recDest=ac.createMediaStreamDestination();master.connect(recDest);sfx.connect(recDest);
  // light, upbeat pluck loop
  const notes=[523.25,659.25,783.99,659.25, 587.33,698.46,880,698.46, 523.25,659.25,783.99,1046.5, 493.88,587.33,783.99,587.33];
  const bass=[130.81,130.81,146.83,123.47];
  let step=0;const bpm=104,dt=60/bpm/2;let next=ac.currentTime+0.1;
  setInterval(()=>{if(!ac||ac.state!=='running')return;while(next<ac.currentTime+0.3){
    pluck(notes[step%16],next,0.05,'triangle',0.35);
    if(step%4===0)pluck(bass[Math.floor(step/4)%4],next,0.08,'sine',0.9);
    if(step%2===1)tick(next);
    step++;next+=dt;}},60);
}
function pluck(f,t0,g,type,len){const o=ac.createOscillator(),gg=ac.createGain();o.type=type;o.frequency.value=f;gg.gain.setValueAtTime(0.0001,t0);gg.gain.exponentialRampToValueAtTime(g,t0+0.01);gg.gain.exponentialRampToValueAtTime(0.0001,t0+len);o.connect(gg);gg.connect(master);o.start(t0);o.stop(t0+len+0.05);}
function tick(t0){const b=ac.createBuffer(1,ac.sampleRate*0.03,ac.sampleRate),d=b.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=(Math.random()*2-1)*(1-i/d.length);const s=ac.createBufferSource(),g=ac.createGain(),f=ac.createBiquadFilter();f.type='highpass';f.frequency.value=6000;g.gain.value=0.05;s.buffer=b;s.connect(f);f.connect(g);g.connect(master);s.start(t0);}
function pop(){if(!ac||!musicOn)return;const t0=ac.currentTime,o=ac.createOscillator(),g=ac.createGain();o.type='sine';o.frequency.setValueAtTime(380,t0);o.frequency.exponentialRampToValueAtTime(900,t0+0.08);g.gain.setValueAtTime(0.0001,t0);g.gain.exponentialRampToValueAtTime(0.25,t0+0.01);g.gain.exponentialRampToValueAtTime(0.0001,t0+0.16);o.connect(g);g.connect(sfx);o.start(t0);o.stop(t0+0.2);}
function whoosh(){if(!ac||!musicOn)return;const t0=ac.currentTime,len=0.45,b=ac.createBuffer(1,ac.sampleRate*len,ac.sampleRate),d=b.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=(Math.random()*2-1);const s=ac.createBufferSource(),f=ac.createBiquadFilter(),g=ac.createGain();f.type='bandpass';f.Q.value=1.2;f.frequency.setValueAtTime(400,t0);f.frequency.exponentialRampToValueAtTime(3500,t0+len);g.gain.setValueAtTime(0.0001,t0);g.gain.exponentialRampToValueAtTime(0.18,t0+0.12);g.gain.exponentialRampToValueAtTime(0.0001,t0+len);s.buffer=b;s.connect(f);f.connect(g);g.connect(sfx);s.start(t0);}

/* ================= player ================= */
let playing=false,last=0,curScene=-1,recorder=null,prevT=0;
const ui=document.getElementById('ui');
function setPlay(p){playing=p;document.getElementById('bPlay').textContent=p?'השהיה':'המשך';
  if(ttsCap){try{p?ttsCap.resume():ttsCap.pause();}catch(e){}}
  if('speechSynthesis' in window){p?speechSynthesis.resume():speechSynthesis.pause();}
  if(ac)p?ac.resume():ac.suspend();}
function tickFrame(now){
  const dt=Math.min(0.1,(now-last)/1000);last=now;prevT=T;
  if(playing){T+=dt;if(T>=TOTAL){T=TOTAL-0.001;setPlay(false);if(recorder&&recorder.state==='recording')recorder.stop();}}
  const s=sceneAt(T);
  if(s.i!==curScene){curScene=s.i;if(playing){say(s);whoosh();}}
  if(playing)s.events.forEach(e=>{if(prevT<e&&T>=e)pop();});
  draw(T);requestAnimationFrame(tickFrame);
}
if(RENDER){document.getElementById('start').remove();ui.remove();draw(0);}
else{
  const boot=()=>{if(!window.isReady()){setTimeout(boot,50);return;}draw(0);};boot();
  document.getElementById('start').onclick=e=>{e.currentTarget.remove();audioInit();curScene=-1;T=0;setPlay(true);last=performance.now();ui.classList.remove('hide');setTimeout(()=>ui.classList.add('hide'),2500);requestAnimationFrame(tickFrame);};
  let hideT;document.addEventListener('mousemove',()=>{if(recorder)return;ui.classList.remove('hide');clearTimeout(hideT);hideT=setTimeout(()=>ui.classList.add('hide'),2500);});
  document.getElementById('bPlay').onclick=()=>setPlay(!playing);
  document.getElementById('bRestart').onclick=()=>{stopSpeech();T=0;curScene=-1;setPlay(true);};
  const sel=document.getElementById('sAud');sel.value=audience;sel.onchange=()=>{audience=sel.value;};
  document.getElementById('bVoice').onclick=e=>{voiceOn=!voiceOn;e.currentTarget.classList.toggle('on',voiceOn);if(!voiceOn)stopSpeech();};
  document.getElementById('bMusic').onclick=e=>{musicOn=!musicOn;e.currentTarget.classList.toggle('on',musicOn);if(master)master.gain.value=musicOn?1:0;};
  document.addEventListener('keydown',e=>{if(e.code==='Space'){e.preventDefault();setPlay(!playing);}});
  document.getElementById('bRec').onclick=()=>{
    audioInit();const recEl=document.getElementById('rec');
    const stream=cv.captureStream(30);if(recDest)recDest.stream.getAudioTracks().forEach(tr=>stream.addTrack(tr));
    const types=['video/mp4;codecs=avc1.640028,mp4a.40.2','video/mp4','video/webm;codecs=vp9,opus','video/webm'];
    const mime=types.find(m=>window.MediaRecorder&&MediaRecorder.isTypeSupported(m));
    if(!mime){recEl.textContent='הדפדפן לא תומך בהקלטה. נסו Chrome או Edge עדכניים.';recEl.style.display='block';setTimeout(()=>recEl.style.display='none',5000);return;}
    const chunks=[];recorder=new MediaRecorder(stream,{mimeType:mime,videoBitsPerSecond:8e6});
    recorder.ondataavailable=e=>e.data.size&&chunks.push(e.data);
    recorder.onstop=()=>{const blob=new Blob(chunks,{type:mime});recorder=null;const fname=(STORY.fileName||'etl_story')+(mime.includes('mp4')?'.mp4':'.webm');
      recEl.textContent='הווידאו מוכן. לחצו כאן לשמירה';recEl.style.cursor='pointer';
      recEl.onclick=async()=>{recEl.onclick=null;
        try{if(dlCap){await dlCap.save({filename:fname,data:blob});}else{const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=fname;a.click();}recEl.textContent='נשמר: '+fname;}
        catch(e){recEl.textContent='השמירה לא אושרה. אפשר לנסות שוב.';}
        setTimeout(()=>{recEl.style.display='none';recEl.style.cursor='';recEl.textContent='● מקליט, לא לעבור לשונית אחרת';},6000);};};
    stopSpeech();T=0;curScene=-1;recorder.start(500);setPlay(true);recEl.style.display='block';ui.classList.add('hide');
  };
}
</script>
</body>
</html>
~~~~
