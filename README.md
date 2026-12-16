[index.html](https://github.com/user-attachments/files/36456142/index.html)
# training<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>יומן אימונים</title>
<meta name="claude:search" content="A Hebrew workout tracker for a 16 week strength, running, swimming and rucking program. Tap sets as you finish them; weights for the next session update automatically. Dark style, similar to GreySkull lifting logs, with history and progress charts.">
<style>
:root{--bg:#0d0d0f;--card:#1c1c1f;--line:#313136;--text:#f2f2f2;--dim:#9a9aa3;--red:#d3151c;--redt:#ff3b42;--ok:#2fb457}
*{box-sizing:border-box}
html,body{margin:0;background:var(--bg);color:var(--text);font:16px/1.45 system-ui,-apple-system,"Segoe UI",Arial,sans-serif;color-scheme:dark}
main{max-width:560px;margin:0 auto;padding:calc(env(safe-area-inset-top) + 12px) 12px calc(env(safe-area-inset-bottom) + 130px)}
h1{margin:4px 2px 2px;font-size:24px}
.sub{color:var(--dim);font-size:14px;margin:0 2px 12px}
.card{background:var(--card);border-radius:12px;padding:14px;margin-bottom:12px}
.card h2{margin:0 0 6px;font-size:17px}
.tag{color:var(--redt);font-weight:700;font-size:14px}
.row{display:flex;justify-content:space-between;align-items:center;gap:8px}
.ex{border-top:1px solid var(--line);padding:6px 0;font-size:15px}
.dim{color:var(--dim);font-size:14px}
button{font:inherit;color:var(--text);background:#2b2b30;border:0;border-radius:10px;padding:10px 14px;cursor:pointer;touch-action:manipulation}
button.primary{background:var(--red);font-weight:700}
button.wide{width:100%;margin-top:8px}
button:focus-visible,input:focus-visible,select:focus-visible{outline:2px solid #fff;outline-offset:2px}
.sets{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px}
.set{width:52px;height:52px;border-radius:50%;padding:0;font-weight:700;background:#2b2b30;color:var(--dim);border:2px solid var(--line);direction:ltr}
.set.hit{background:var(--red);border-color:var(--red);color:#fff}
.set.miss{border-color:var(--redt);color:var(--redt)}
.step{display:flex;align-items:center;gap:6px;direction:ltr}
.step button{width:40px;height:40px;padding:0;font-size:20px}
.step b{min-width:74px;text-align:center}
.next{margin-top:8px;font-size:14px;color:var(--ok)}
.next.bad{color:var(--redt)}
nav{position:fixed;bottom:0;left:0;right:0;background:#161619;border-top:1px solid var(--line);display:flex;padding-bottom:env(safe-area-inset-bottom)}
nav button{flex:1;background:none;border-radius:0;color:var(--dim);font-size:14px;padding:14px 4px}
nav button.on{color:var(--redt);font-weight:700}
#rest{position:fixed;left:12px;right:12px;max-width:536px;margin:0 auto;bottom:calc(env(safe-area-inset-bottom) + 62px);background:var(--red);border-radius:12px;padding:8px 12px;display:none}
input,select,textarea{font:inherit;font-size:16px;color:var(--text);background:#111114;border:1px solid var(--line);border-radius:8px;padding:9px;width:100%}
label{display:block;font-size:14px;color:var(--dim);margin-top:8px}
svg{width:100%;height:auto;direction:ltr;display:block}
.warn{background:#3a2a08;color:#ffd479;border-radius:10px;padding:10px;font-size:14px;margin-bottom:12px}
</style>
</head>
<body>
<main>
  <h1>יומן אימונים</h1>
  <p class="sub" id="sub">טוען…</p>
  <div id="warn"></div>
  <div id="view"></div>
</main>
<div id="rest"><div class="row"><span>מנוחה <b id="clock"></b></span><button id="skip">דלג</button></div></div>
<nav id="nav"></nav>
<script>
"use strict";
const DAYS=[["mon","שני","כוח"],["tue","שלישי","אינטרוולים ובטן"],["wed","רביעי","סיבולת שריר"],["thu","חמישי","שחייה"],["sat","שבת","מסע עם תיק"],["sun","ראשון","ריצה קלה"]];
const LIFTS={
 squat:{n:"Front Squat",sets:3,reps:5,inc:2.5,w:82.5},
 rdl:{n:"Romanian Deadlift",sets:3,reps:8,inc:5,w:115},
 bench:{n:"Bench Press",sets:3,reps:8,inc:2.5,w:70},
 pull:{n:"מתח",sets:5,reps:5,inc:2.5,w:0},
 row:{n:"Barbell Row",sets:3,reps:8,inc:2.5,w:65},
 farmer:{n:"Farmer Carry, 40 מטר (לכל יד)",sets:4,reps:1,inc:2,w:32}
};
const TESTS=[["run2","ריצת 2 ק\"מ (דק:שנ)"],["run5","ריצת 5 ק\"מ (דק:שנ)"],["swim","שחייה 500 מ' (דק:שנ)"],["pullups","מקסימום מתח"],["pushups","מקסימום שכיבות סמיכה"]];

const block=w=>Math.min(3,Math.floor((w-1)/4));
const isDeload=w=>w===4||w===8||w===12;
const cut=(n,w)=>isDeload(w)?Math.max(1,Math.round(n*2/3)):n;

function plan(day){
  const w=S.week,b=block(w);
  if(day==="mon")return Object.keys(LIFTS).map(k=>{const l=LIFTS[k],c=S.lifts[k];
    return {id:k,lift:k,name:l.n,sets:isDeload(w)?2:l.sets,reps:k==="pull"?c.reps:l.reps,weight:c.w}});
  if(day==="tue"){const i=[[6,"400 מ'","2:12"],[5,"800 מ'","4:20"],[5,"1000 מ'","5:15"],[8,"400 מ'","1:55"]][b];
    return [{id:"int",name:"אינטרוולים "+i[1],note:"זמן יעד "+i[2]+", הליכה בין אינטרוולים",sets:cut(i[0],w),reps:1},
      {id:"plank",name:"פלאנק 45 שניות",sets:3,reps:1},{id:"knee",name:"הרמות ברכיים בתלייה",sets:3,reps:12}]}
  if(day==="wed"){const r=cut([4,5,5,6][b],w);
    return [["c1","מתח",5],["c2","שכיבות סמיכה",25],["c3","כפיפות בטן",30],["c4","מכרעים בהליכה, 12 ק\"ג בכל יד",20],["c5","הנפות קטלבל 24 ק\"ג",20],["c6","ברפיז",10]]
      .map(x=>({id:x[0],name:x[1],sets:r,reps:x[2],note:x[0]==="c1"?"90 שניות מנוחה בין סבבים":""}))}
  if(day==="thu"){const main=w===1?[{id:"sw",name:"מבחן 500 מ' ברצף",sets:1,reps:1,note:"לרשום את הזמן בהערות"}]:
      [[{id:"sw",name:"100 מ'",note:"מנוחה 20–30 שניות",sets:10}],[{id:"sw",name:"200 מ'",note:"מנוחה 30 שניות",sets:6}],[{id:"sw",name:"300 מ'",note:"מנוחה 45 שניות",sets:4}],
       [{id:"sw",name:"500 מ' בקצב מבחן",note:"מנוחה 2 דקות",sets:2},{id:"sw2",name:"100 מ' מהיר",sets:4}]][b].map(x=>({...x,sets:cut(x.sets,w),reps:1}));
    if(w===8||w===16)main.push({id:"swt",name:"מבחן 500 מ'",sets:1,reps:1,note:"לרשום את הזמן בהערות"});
    return [{id:"warm",name:"חימום 200 מ'",sets:1,reps:1},...main,{id:"cool",name:"רגיעה 100 מ'",sets:1,reps:1}]}
  if(day==="sat"){const m=cut([45,60,75,90][b],w),kg=["10","15","20","20–25"][b];
    return [{id:"ruck",name:"מסע: "+m+" דקות עם "+kg+" ק\"ג",note:"הליכה, לא ריצה",sets:1,reps:1}]}
  return [{id:"easy",name:"ריצה קלה "+cut([30,40,45,50][b],w)+" דקות",note:"6:45–7:15 לק\"מ, קצב שאפשר לדבר בו",sets:1,reps:1}];
}

/* ---------- progression ---------- */
const round=x=>Math.round(x*2)/2;
function outcome(ex,done){
  const c={...S.lifts[ex.lift]},l=LIFTS[ex.lift];
  const touched=done.some(v=>v!=null);
  if(!touched)return {c,text:"",bad:false};
  if(isDeload(S.week))return {c,text:"שבוע קל, המשקל לא משתנה",bad:false};
  const ok=done.length>=ex.sets&&done.every(v=>v!=null&&v>=ex.reps);
  if(ok){c.fails=0;
    if(ex.lift==="pull"){ if(c.reps<8)c.reps++; else{c.reps=5;c.w=round(c.w+l.inc)} return {c,text:"↑ בפעם הבאה: "+l.sets+"×"+c.reps+(c.w?" עם +"+c.w+" ק\"ג":""),bad:false}}
    c.w=round(c.w+l.inc);return {c,text:"↑ בפעם הבאה: "+c.w+" ק\"ג",bad:false}}
  c.fails=(c.fails||0)+1;
  if(c.fails>=2){c.fails=0;
    if(ex.lift==="pull"){c.reps=Math.max(3,c.reps-1);return {c,text:"פעם שנייה: יורדים ל-"+c.reps+" חזרות",bad:true}}
    c.w=Math.round(c.w*0.9/2.5)*2.5;return {c,text:"פעם שנייה: יורדים ל-"+c.w+" ק\"ג ובונים מחדש",bad:true}}
  return {c,text:"בפעם הבאה אותו משקל",bad:true};
}

/* ---------- storage ---------- */
const KEY="trainlog-v1";
const fresh=()=>({week:1,done:{},draft:null,form:{},updatedAt:0,lifts:Object.fromEntries(Object.entries(LIFTS).map(([k,l])=>[k,{w:l.w,reps:l.reps,fails:0}]))});
let S=fresh(),LOG=[],pending={},ref=null,ready=false,syncNote="";
const local=()=>{try{localStorage.setItem(KEY,JSON.stringify({S,LOG,pending}))}catch(e){}};
let chain=Promise.resolve(),timer=null;
function save(){S.updatedAt=Date.now();local();clearTimeout(timer);timer=setTimeout(push,600)}
function push(){
  if(!ref)return;
  chain=chain.then(async()=>{
    for(const id of Object.keys(pending)){
      const d=ref.log.doc(id);
      if(pending[id]==="del")await d.delete();else{const e=LOG.find(x=>x.id===id);if(e)await d.set(e)}
      delete pending[id];local();
    }
    await ref.state.set(JSON.parse(JSON.stringify(S)));
    if(syncNote){syncNote="";warn()}
  }).catch(()=>{syncNote="השמירה לענן נכשלה. הנתונים שמורים במכשיר ויישלחו בשינוי הבא.";warn()});
}
function warn(){
  const t=!ready?"":syncNote||(!ref?"אין חיבור לשמירה בענן, הנתונים נשמרים רק בדפדפן הזה. כדאי לגבות מדי פעם מההגדרות.":"");
  const w=document.getElementById("warn");w.textContent=t;w.className=t?"warn":"";
}
async function connect(){
  if(!window.claude?.use)return;
  const within=p=>Promise.race([p,new Promise((_,no)=>setTimeout(()=>no(new Error("timeout")),10000))]);
  try{
    const [db,user]=await within(Promise.all([claude.use("db"),claude.use("user")]));
    if(!db||!user)return;
    const id=await within(user.id());if(!id)return;
    const r={state:db.doc("data/users/"+id+"/state"),log:db.collection("data/users/"+id+"/app/log")};
    const [st,lg]=await within(Promise.all([r.state.get(),r.log.orderBy("t","desc").limit(500).get()]));
    if(st.metadata?.fromCache&&!st.exists)return;
    if(st.exists){const remote=JSON.parse(JSON.stringify(st.data()));if(remote.updatedAt>=S.updatedAt)S={...fresh(),...remote};}
    const byId=new Map(lg.docs.map(d=>{const e=JSON.parse(JSON.stringify(d.data()));return [e.id,e]}));
    for(const [pid,op] of Object.entries(pending)){if(op==="del")byId.delete(pid);else{const e=LOG.find(x=>x.id===pid);if(e)byId.set(pid,e)}}
    LOG=[...byId.values()].sort((a,b)=>b.t-a.t);
    ref=r;local();
    if(Object.keys(pending).length)push();
  }catch(e){ref=null}
}

/* ---------- ui ---------- */
let tab="home",open=null,confirmKey=null,restEnd=0;
const $=id=>document.getElementById(id);
const esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const date=t=>new Date(t).toLocaleDateString("he-IL",{day:"numeric",month:"numeric",year:"2-digit"});
const dayOf=id=>DAYS.find(d=>d[0]===id);
const kgLabel=ex=>ex.lift?(ex.lift==="pull"?(ex.weight?"+"+ex.weight+" ק\"ג":"משקל גוף"):ex.weight+" ק\"ג"):"";

function home(){
  const next=DAYS.find(d=>!S.done[d[0]])?.[0];
  return DAYS.map(([id,dn,title])=>{
    const ex=plan(id),done=S.done[id],cur=S.draft?.day===id;
    return `<section class="card"><div class="row"><span class="tag">${done?"✓ בוצע":cur?"באמצע":id===next?"הבא בתור":"בהמשך"}</span><span class="dim">יום ${dn}</span></div>
    <h2>${title}</h2>${ex.map(e=>`<div class="ex row"><span>${esc(e.name)}</span><span class="dim">${[e.reps>1?`<bdi dir="ltr">${e.sets}×${e.reps}</bdi>`:e.sets>1?e.sets+" סטים":"",kgLabel(e)].filter(Boolean).join(" · ")}</span></div>`).join("")}
    <button class="wide ${id===next||cur?"primary":""}" data-a="start" data-d="${id}">${cur?"המשך אימון":done?"לבצע שוב":"התחל אימון"}</button></section>`}).join("");
}
function workout(){
  const d=S.draft,[,dn,title]=dayOf(d.day);
  return `<div class="row" style="margin-bottom:10px"><button data-a="back">→ חזרה</button><b>יום ${dn}: ${title}</b></div>
  <p class="dim">לחיצה על עיגול מסמנת סט שהושלם. לחיצות נוספות מורידות חזרה, אם לא הגעת ליעד.</p>`+
  plan(d.day).map(e=>{
    const v=d.sets[e.id]||[];
    let o=e.lift?outcome(e,Array.from({length:e.sets},(_,i)=>v[i])):null;
    const all=Array.from({length:e.sets},(_,i)=>v[i]).every(x=>x!=null);
    return `<section class="card"><div class="row"><h2>${esc(e.name)}</h2>${all?'<span style="color:var(--ok)">✓</span>':""}</div>
    ${e.note?`<div class="dim">${esc(e.note)}</div>`:""}
    ${e.lift?`<div class="row"><span class="dim">${e.lift==="pull"?"משקל נוסף":"ק\"ג"}</span><span class="step"><button data-a="w" data-k="${e.lift}" data-v="-1" aria-label="פחות משקל">−</button><b>${e.weight}</b><button data-a="w" data-k="${e.lift}" data-v="1" aria-label="יותר משקל">+</button></span></div>`:""}
    <div class="sets">${Array.from({length:e.sets},(_,i)=>{const x=v[i];return `<button class="set ${x==null?"":x>=e.reps?"hit":"miss"}" data-a="set" data-k="${e.id}" data-i="${i}" data-r="${e.reps}" aria-label="סט ${i+1}">${x==null?(e.reps>1?e.reps:i+1):x>=e.reps&&e.reps===1?"✓":x}</button>`}).join("")}</div>
    ${o&&o.text&&(all||isDeload(S.week))?`<div class="next ${o.bad?"bad":""}">${o.text}</div>`:""}</section>`}).join("")+
  `<section class="card"><label for="note">הערות (זמנים, הרגשה, כאבים)</label><textarea id="note" rows="3" data-f="note">${esc(d.note||"")}</textarea>
  <button class="wide primary" data-a="finish">סיום ושמירת האימון</button>
  <button class="wide" data-a="discard">${confirmKey==="discard"?"לחץ שוב כדי למחוק את הסימונים":"ביטול אימון"}</button></section>`;
}
function history(){
  if(!LOG.length)return `<section class="card">עוד אין אימונים שמורים. אחרי האימון הראשון הוא יופיע כאן.</section>`;
  return LOG.map(e=>{
    let body="",head="";
    if(e.type==="workout"){head=dayOf(e.day)[2]+" · שבוע "+e.week;
      body=e.items.map(i=>`<div class="ex row"><span>${esc(i.name)}${i.weight?" · "+i.weight+" ק\"ג":""}</span><bdi dir="ltr" class="dim">${i.done.map(x=>x??"–").join("/")}</bdi></div>`).join("")+(e.note?`<div class="ex dim">${esc(e.note)}</div>`:"")}
    else if(e.type==="bw"){head="שקילה: "+e.kg+" ק\"ג"}
    else{head="מבחן";body=TESTS.filter(t=>e.values[t[0]]).map(t=>`<div class="ex row"><span>${t[1]}</span><span>${esc(e.values[t[0]])}</span></div>`).join("")}
    return `<section class="card"><div class="row"><b>${esc(head)}</b><span class="dim">${date(e.t)}</span></div>${body}
    <button class="wide" data-a="del" data-id="${esc(e.id)}">${confirmKey===e.id?"לחץ שוב למחיקה":"מחק"}</button></section>`}).join("");
}
function chart(title,pts,unit,goal){
  if(!pts.length)return `<section class="card"><h2>${title}</h2><div class="dim">אין עדיין נתונים</div></section>`;
  const ys=pts.map(p=>p.y).concat(goal?[goal]:[]),lo=Math.min(...ys)-2,hi=Math.max(...ys)+2;
  const X=i=>pts.length===1?170:30+i*290/(pts.length-1),Y=v=>110-(v-lo)/(hi-lo)*90;
  return `<section class="card"><div class="row"><h2>${title}</h2><span>${pts.at(-1).y} ${unit}</span></div>
  <svg viewBox="0 0 340 130" role="img" aria-label="${title}">
  ${goal?`<line x1="30" x2="320" y1="${Y(goal)}" y2="${Y(goal)}" stroke="#2fb457" stroke-dasharray="4 4"/><text x="320" y="${Y(goal)-4}" fill="#2fb457" font-size="10" text-anchor="end">${goal}</text>`:""}
  <polyline fill="none" stroke="#ff3b42" stroke-width="2.5" points="${pts.map((p,i)=>X(i)+","+Y(p.y)).join(" ")}"/>
  ${pts.map((p,i)=>`<circle cx="${X(i)}" cy="${Y(p.y)}" r="3.5" fill="#ff3b42"><title>${date(p.t)}: ${p.y}</title></circle>`).join("")}
  <text x="30" y="126" fill="#9a9aa3" font-size="10">${date(pts[0].t)}</text><text x="320" y="126" fill="#9a9aa3" font-size="10" text-anchor="end">${date(pts.at(-1).t)}</text></svg></section>`;
}
function progress(){
  const asc=[...LOG].reverse(),bws=asc.filter(e=>e.type==="bw");
  const week=bws.filter(e=>Date.now()-e.t<7*864e5);
  const avg=week.length?(week.reduce((a,e)=>a+e.kg,0)/week.length).toFixed(1):null;
  const f=S.form;
  return `<section class="card"><h2>שקילה</h2><div class="dim">${avg?"ממוצע 7 ימים: "+avg+" ק\"ג. ":""}יעד: 95 ק"ג</div>
    <label for="bw">משקל היום (ק"ג)</label><input id="bw" inputmode="decimal" data-f="bw" value="${esc(f.bw)}">
    <button class="wide primary" data-a="bw">שמור שקילה</button></section>`+
  chart("משקל גוף",bws.map(e=>({t:e.t,y:e.kg})),"ק\"ג",95)+
  Object.entries(LIFTS).map(([k,l])=>chart(l.n,asc.filter(e=>e.type==="workout").flatMap(e=>e.items.filter(i=>i.lift===k&&i.done.some(x=>x!=null)).map(i=>({t:e.t,y:k==="pull"?i.done.reduce((a,x)=>a+(x||0),0):i.weight}))),k==="pull"?"חזרות":"ק\"ג")).join("")+
  `<section class="card"><h2>מבחן כושר (שבועות 1, 8, 16)</h2>${TESTS.map(([k,n])=>`<label for="t_${k}">${n}</label><input id="t_${k}" data-f="${k}" value="${esc(f[k])}">`).join("")}
    <button class="wide primary" data-a="test">שמור מבחן</button></section>`;
}
function settings(){
  return `<section class="card"><h2>שבוע בתוכנית</h2><select data-s="week" aria-label="שבוע">${Array.from({length:16},(_,i)=>`<option value="${i+1}" ${S.week===i+1?"selected":""}>שבוע ${i+1}${isDeload(i+1)?" (קל)":""}</option>`).join("")}</select>
  <div class="dim">השבוע מתקדם לבד כשמסיימים את כל 6 האימונים.</div></section>
  <section class="card"><h2>משקלי עבודה (ק"ג)</h2>${Object.entries(LIFTS).map(([k,l])=>`<label for="s_${k}">${l.n}</label><input id="s_${k}" type="number" step="0.5" min="0" data-s="${k}" value="${S.lifts[k].w}">`).join("")}</section>
  <section class="card"><h2>גיבוי</h2><button class="wide" data-a="copy">העתק את כל הנתונים</button><textarea id="backup" rows="3" readonly hidden></textarea>
  <label for="restore">שחזור מגיבוי: להדביק כאן ולאשר (מחליף את הנתונים הקיימים)</label><textarea id="restore" rows="3"></textarea><button class="wide" data-a="import">שחזר נתונים</button></section>`;
}
function render(){
  if(!ready)return;
  const done=DAYS.filter(d=>S.done[d[0]]).length;
  $("sub").textContent="שבוע "+S.week+" מתוך 16"+(isDeload(S.week)?" · שבוע קל":"")+" · "+done+"/6 אימונים";
  $("view").innerHTML=tab==="home"?(open&&S.draft?workout():home()):tab==="history"?history():tab==="progress"?progress():settings();
  $("nav").innerHTML=[["home","אימונים"],["history","היסטוריה"],["progress","מעקב"],["settings","הגדרות"]].map(([k,n])=>`<button class="${tab===k?"on":""}" data-a="tab" data-k="${k}">${n}</button>`).join("");
  warn();
}
function addLog(e){e.t=Date.now();e.id=e.t+"-"+Math.random().toString(36).slice(2,6);LOG.unshift(e);pending[e.id]="set"}
function finish(){
  const d=S.draft,ex=plan(d.day);
  if(!ex.some(e=>(d.sets[e.id]||[]).some(x=>x!=null))){alertMsg("עוד לא סימנת אף סט.");return}
  const before={lifts:JSON.parse(JSON.stringify(S.lifts)),done:{...S.done},week:S.week};
  const items=ex.map(e=>({name:e.name,lift:e.lift||null,weight:e.lift?e.weight:null,done:Array.from({length:e.sets},(_,i)=>d.sets[e.id]?.[i]??null)}));
  const msgs=[];
  ex.forEach((e,i)=>{if(!e.lift)return;const o=outcome(e,items[i].done);S.lifts[e.lift]=o.c;if(o.text)msgs.push(e.name+": "+o.text)});
  addLog({type:"workout",day:d.day,week:S.week,items,note:d.note||"",before});
  S.done[d.day]=true;S.draft=null;open=null;stopRest();
  if(DAYS.every(x=>S.done[x[0]])&&S.week<16){S.week++;S.done={};msgs.push("סיימת את השבוע! עוברים לשבוע "+S.week)}
  save();render();window.scrollTo(0,0);
  alertMsg("האימון נשמר.\n"+msgs.join("\n"));
}
function alertMsg(t){const c=document.createElement("section");c.className="card";c.style.whiteSpace="pre-line";c.style.border="1px solid var(--ok)";c.setAttribute("role","status");c.textContent=t;$("view").prepend(c);c.scrollIntoView({block:"nearest"})}
function startRest(s){restEnd=Date.now()+s*1000;tick()}
function stopRest(){restEnd=0;$("rest").style.display="none"}
function tick(){
  if(!restEnd)return;
  const s=Math.ceil((restEnd-Date.now())/1000);
  if(s<=0){stopRest();navigator.vibrate?.(300);return}
  $("rest").style.display="block";$("clock").textContent=Math.floor(s/60)+":"+String(s%60).padStart(2,"0");
}
setInterval(tick,500);
$("skip").onclick=stopRest;

document.addEventListener("click",ev=>{
  const b=ev.target.closest("[data-a]");if(!b||!ready)return;
  const a=b.dataset.a,k=b.dataset.k;
  if(a!=="discard"&&a!=="del")confirmKey=null;
  if(a==="tab"){tab=k;open=null}
  else if(a==="start"){const day=b.dataset.d;if(S.draft?.day!==day){S.draft={day,sets:{},note:""};save()}open=day;window.scrollTo(0,0)}
  else if(a==="back")open=null;
  else if(a==="set"){const v=S.draft.sets[k]||(S.draft.sets[k]=[]),i=+b.dataset.i,r=+b.dataset.r;
    if(v[i]==null){v[i]=r;const d=S.draft.day;if(d==="mon")startRest(k==="farmer"?90:150);else if(d==="wed"&&k==="c6")startRest(90)}
    else if(v[i]>0&&r>1)v[i]--;else v[i]=null;
    save()}
  else if(a==="w"){const c=S.lifts[k];c.w=Math.max(0,round(c.w+ +b.dataset.v*LIFTS[k].inc));save()}
  else if(a==="finish"){finish();return}
  else if(a==="discard"){if(confirmKey!=="discard")confirmKey="discard";else{S.draft=null;open=null;confirmKey=null;stopRest();save()}}
  else if(a==="del"){const id=b.dataset.id;if(confirmKey!==id)confirmKey=id;else{
      const i=LOG.findIndex(e=>e.id===id),e=LOG[i];
      /* deleting the newest workout also restores weights and week */
      if(e?.type==="workout"&&e.before&&!LOG.slice(0,i).some(x=>x.type==="workout")){S.lifts=e.before.lifts;S.done=e.before.done;S.week=e.before.week}
      LOG.splice(i,1);pending[id]="del";confirmKey=null;save()}}
  else if(a==="bw"){const kg=parseFloat(String(S.form.bw||"").replace(",","."));if(!(kg>40&&kg<250)){alertMsg("הזן משקל תקין בק\"ג.");return}
    addLog({type:"bw",kg});delete S.form.bw;save()}
  else if(a==="test"){const values=Object.fromEntries(TESTS.map(t=>[t[0],(S.form[t[0]]||"").trim()]).filter(x=>x[1]));
    if(!Object.keys(values).length){alertMsg("מלא לפחות תוצאה אחת.");return}
    addLog({type:"test",values});TESTS.forEach(t=>delete S.form[t[0]]);save()}
  else if(a==="copy"){const t=JSON.stringify({S,LOG}),box=$("backup");
    const fail=()=>{box.hidden=false;box.value=t;box.select();alertMsg("ההעתקה נחסמה. סמן והעתק מהתיבה למטה.")};
    try{navigator.clipboard.writeText(t).then(()=>alertMsg("הנתונים הועתקו. הדבק אותם בפתק."),fail)}catch(e){fail()}
    return}
  else if(a==="import"){let o=null;try{o=JSON.parse($("restore").value)}catch(e){}
    if(!o?.S?.lifts||!Array.isArray(o.LOG)){alertMsg("הטקסט לא נראה כמו גיבוי מהיומן.");return}
    S={...fresh(),...o.S};LOG=o.LOG;pending={};save();render();alertMsg("הנתונים שוחזרו.");return}
  render();
});
document.addEventListener("input",ev=>{
  const f=ev.target.dataset.f;if(!f)return;
  if(f==="note"){if(S.draft)S.draft.note=ev.target.value}else S.form[f]=ev.target.value;
  save();
});
document.addEventListener("change",ev=>{
  const s=ev.target.dataset.s;if(!s)return;
  if(s==="week"){S.week=+ev.target.value;S.done={};S.draft=null}
  else{const v=parseFloat(ev.target.value);if(v>=0)S.lifts[s].w=round(v)}
  save();render();
});

(async()=>{
  try{const o=JSON.parse(localStorage.getItem(KEY));if(o){S={...fresh(),...o.S};LOG=o.LOG||[];pending=o.pending||{}}}catch(e){}
  await connect();
  ready=true;render();
})();
</script>
</body>
</html>
