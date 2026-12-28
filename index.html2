# Site_Report_Residential_Building Final
<!doctype html><html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Daily Site Report</title>
<meta name="claude:search" content="A phone-friendly daily construction site report. Fill in manpower, work progress, materials, problems, tomorrow's plan, photos and approval, then see a clean boss summary and copy it for WhatsApp.">
<style>
:root{--bg:#eef0f2;--card:#fff;--ink:#16202a;--mut:#5d6873;--line:#d5dae0;--acc:#0b5cad;--ok:#17703a;--bad:#b3261e;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#10161c;--card:#19222b;--ink:#eef2f5;--mut:#9ba7b2;--line:#323e49;--acc:#6cb2ff;--ok:#6fd393;--bad:#ff8a80;color-scheme:dark}}
:root[data-theme=dark]{--bg:#10161c;--card:#19222b;--ink:#eef2f5;--mut:#9ba7b2;--line:#323e49;--acc:#6cb2ff;--ok:#6fd393;--bad:#ff8a80;color-scheme:dark}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.4 -apple-system,system-ui,sans-serif}
main{max-width:640px;margin:auto;padding:10px}
section,header{background:var(--card);border-radius:10px;padding:12px;margin-bottom:10px}
h1{font-size:22px;margin:0 0 8px}h2{font-size:17px;margin:0 0 8px;border-bottom:2px solid var(--ink);padding-bottom:4px}
label{display:block;font-size:13px;color:var(--mut);margin-top:6px}
input,select,textarea,button{font:inherit;font-size:16px;min-height:48px;width:100%;border:1px solid var(--line);border-radius:8px;padding:8px;background:var(--card);color:var(--ink)}
button{font-weight:600;cursor:pointer}.pri{background:var(--acc);color:var(--card);border-color:var(--acc)}
.g{display:grid;gap:6px;grid-template-columns:1fr 1fr}.g3{grid-template-columns:1fr 1fr 1fr}
.row{border-bottom:1px solid var(--line);padding:8px 0}
.step{display:grid;grid-template-columns:1fr 48px 64px 48px;gap:6px;align-items:center;margin:4px 0}.step input{text-align:center}
table{width:100%;border-collapse:collapse;font-size:14px}td,th{text-align:left;padding:4px;border-bottom:1px solid var(--line);vertical-align:top}
.b{display:inline-block;border:1.5px solid;border-radius:99px;padding:1px 9px;font-size:13px;font-weight:700;color:var(--ok)}.b.bad{color:var(--bad)}
.ph{display:grid;grid-template-columns:1fr 1fr;gap:8px}.ph img{width:100%;border-radius:6px}
#msg{min-height:20px;color:var(--mut);font-size:14px}pre{white-space:pre-wrap;font:inherit;font-size:14px}
.pdf-export .no{display:none!important}.pdf-export main{max-width:none;padding:0}.pdf-export section,.pdf-export header{background:#fff!important;color:#000!important;border:1px solid #d5dae0}.pdf-export h2{border-bottom-color:#000!important}
@media print{:root{--bg:#fff;--card:#fff;--ink:#000;--mut:#444;--line:#bbb;--ok:#17703a;--bad:#b3261e;padding:0}.no{display:none!important}main{max-width:none;padding:0}section,header{padding:4px 0;margin:0 0 6px}tr,figure{break-inside:avoid}.ph{grid-template-columns:repeat(3,1fr)}}
</style>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js" defer></script>
</head><body><main>
<div class="g no" style="margin-bottom:8px"><button id="eb">Edit View</button><button id="bb">Boss View</button></div>
<div id="app"></div>
<div class="no"><div class="g"><button class="pri" data-a="wa">Copy WhatsApp Summary</button><button id="pr" data-a="print">Save PDF</button></div>
<button data-a="dup" style="margin-top:6px">Duplicate for tomorrow</button><div id="msg" role="status"></div><textarea id="out" rows="8" hidden></textarea></div>
</main><script>
const KEY='dsr1',CATS=['Site Engineer','Supervisor','Mason','Bar Bender','Carpenter','Helpers','Electrician','Plumber','Equipment Operators','Other Workers'],
ACTS=['Excavation','PCC Work','Footing Work','Column Work','Beam Work','Slab Work','Brickwork','Plastering','Waterproofing','Other Work'],
MATS=[['Cement','Bags'],['Steel','MT'],['Sand','m³'],['Aggregate','m³'],['Bricks','Nos.'],['Admixture','Ltr.']],
PH=['Morning site condition','Work in progress','Completed activities','Quality inspection','Safety condition'];
const iso=d=>new Date(d-d.getTimezoneOffset()*6e4).toISOString().slice(0,10);
const blank=()=>({h:{project:'',location:'',date:iso(new Date()),no:'1',weather:'',by:''},man:Array(10).fill(0),work:[{}],mat:MATS.map(()=>({})),prob:[{}],plan:[{}],photo:Array(5).fill(''),ap:{}});
let S=blank(),boss=false,armed=0,canSave=true;
try{const s=localStorage.getItem(KEY);if(s)S=Object.assign(S,JSON.parse(s))}catch(e){canSave=false}
const $=s=>document.querySelector(s),say=t=>$('#msg').textContent=t;
const save=()=>{try{if(!canSave)throw 0;localStorage.setItem(KEY,JSON.stringify(S))}catch(e){say('Not saved on this phone. Storage is full or blocked.')}};
const esc=v=>String(v??'').replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const n=v=>Number(v)||0,r=v=>Math.round(v*1000)/1000,total=()=>S.man.reduce((a,v)=>a+n(v),0);
const close=m=>r(n(m.o)+n(m.r)-n(m.c)),used=m=>['o','r','c'].some(k=>m[k]!==undefined&&m[k]!=='');
const filled=(a,k)=>a.filter(x=>k.some(f=>String(x[f]??'').trim()));
const work=()=>filled(S.work,['a','l','q']),probs=()=>filled(S.prob,['p','r','t']),plan=()=>filled(S.plan,['a','l','q']);
const inp=(p,label,type='text')=>{const v=p.split('.').reduce((o,k)=>o?.[k],S);return `<label>${label}<input data-p="${p}" type="${type}" ${type=='number'?'inputmode="decimal" min="0" step="any"':''} value="${esc(v)}"></label>`};
const sel=(p,label,opts,v)=>`<label>${label}<select data-p="${p}"><option value="">Choose</option>${[...new Set([...opts,...(v?[v]:[])])].map(o=>`<option ${o==v?'selected':''}>${esc(o)}</option>`).join('')}</select></label>`;
const sec=(t,b)=>`<section><h2>${t}</h2>${b}</section>`;
const acts=(k,q)=>S[k].map((w,i)=>`<div class="row">${sel(`${k}.${i}.a`,'Activity',ACTS,w.a)}<div class="g">${inp(`${k}.${i}.l`,'Location')}${inp(`${k}.${i}.q`,q)}</div></div>`).join('')+`<button data-a="add" data-k="${k}">Add activity</button>`;
const T=['1. Manpower Details','2. Daily Work Progress','3. Material Consumption','4. Problems &amp; Delays',"5. Tomorrow's Work Plan",'6. Site Photographs','7. Approval'];
function edit(){return `<header><h1>Daily Site Report</h1>${inp('h.project','Project')}${inp('h.location','Location')}<div class="g">${inp('h.date','Date','date')}${inp('h.no','Report #','number')}</div>${sel('h.weather','Weather',['Sunny','Cloudy','Rainy','Foggy','Windy','Hot','Cold'],S.h.weather)}${inp('h.by','Prepared By')}</header>`
+sec(T[0],CATS.map((c,i)=>`<div class="step"><span>${c}</span><button data-a="step" data-i="${i}" data-d="-1" aria-label="Less ${c}">−</button><input data-p="man.${i}" type="number" inputmode="numeric" min="0" value="${n(S.man[i])}" aria-label="${c}"><button data-a="step" data-i="${i}" data-d="1" aria-label="More ${c}">+</button></div>`).join('')+`<b>Total manpower: <span id="tot">${total()}</span></b>`)
+sec(T[1],acts('work','Quantity (with unit)'))
+sec(T[2],MATS.map(([m,u],i)=>`<div class="row"><b>${m} (${u})</b><div class="g g3">${inp(`mat.${i}.o`,'Opening','number')}${inp(`mat.${i}.r`,'Received','number')}${inp(`mat.${i}.c`,'Consumed','number')}</div>Closing: <b id="cl${i}">${close(S.mat[i])}</b> ${u}</div>`).join(''))
+sec(T[3],'<small>Record any accident or near miss here too.</small>'+S.prob.map((x,i)=>`<div class="row">${inp(`prob.${i}.p`,'Problem')}${inp(`prob.${i}.r`,'Reason')}${inp(`prob.${i}.t`,'Action taken')}</div>`).join('')+'<button data-a="add" data-k="prob">Add problem</button>')
+sec(T[4],acts('plan','Target quantity'))
+sec(T[5],PH.map((p,i)=>`<label>${p}${S.photo[i]?' (added, tap to replace)':''}<input type="file" accept="image/*" data-f="${i}"></label>${S.photo[i]?`<button data-a="rm" data-i="${i}">Remove photo</button>`:''}`).join(''))
+sec(T[6],inp('ap.prep','Prepared By')+inp('ap.check','Checked By')+inp('ap.pm','Project Manager')+inp('ap.at','Date &amp; Time','datetime-local'))}
const tb=(h,rows)=>rows.length?`<table><tr>${h.map(x=>`<th>${x}</th>`).join('')}</tr>${rows.map(a=>`<tr>${a.map(c=>`<td>${c}</td>`).join('')}</tr>`).join('')}</table>`:'Nothing recorded';
const badge=(t,bad)=>`<span class="b${bad?' bad':''}">${t}</span>`,d=v=>esc(v||'–');
function view(){const h=S.h,p=probs(),ph=S.photo.map((s,i)=>s&&`<figure style="margin:0"><img src="${s}" alt="${PH[i]}"><figcaption>${PH[i]}</figcaption></figure>`).filter(Boolean),ap=[['Prepared By',S.ap.prep],['Checked By',S.ap.check],['Project Manager',S.ap.pm],['Date &amp; Time',(S.ap.at||'').replace('T',' ')]].filter(x=>x[1]);
return `<header><h1>Daily Site Report #${d(h.no)}</h1>${[['Project',h.project],['Location',h.location],['Date',h.date],['Weather',h.weather],['Prepared By',h.by]].filter(x=>x[1]).map(x=>`<div><b>${x[0]}:</b> ${esc(x[1])}</div>`).join('')}<p>${badge(p.length?p.length+' problem(s) reported':'No problems reported',p.length)} ${badge(total()+' workers')}</p></header>`
+sec(T[0],tb(['Category','No.'],CATS.map((c,i)=>[c,n(S.man[i])]).filter(x=>x[1]>0))+`<p><b>Total: ${total()}</b></p>`)
+sec(T[1],tb(['Activity','Location','Quantity'],work().map(w=>[d(w.a),d(w.l),d(w.q)])))
+sec(T[2],tb(['Material','Open','In','Used','Close'],S.mat.map((m,i)=>[m,i]).filter(x=>used(x[0])).map(([m,i])=>[`${MATS[i][0]} (${MATS[i][1]})`,n(m.o),n(m.r),n(m.c),close(m)<0?badge(close(m)+' check',1):`<b>${close(m)}</b>`])))
+sec(T[3],tb(['Problem','Reason','Action'],p.map(x=>[d(x.p),d(x.r),x.t?esc(x.t):badge('Action pending',1)])))
+sec(T[4],tb(['Activity','Location','Target'],plan().map(w=>[d(w.a),d(w.l),d(w.q)])))
+sec(T[5],ph.length?`<div class="ph">${ph.join('')}</div>`:'No photos')
+sec(T[6],badge(S.ap.pm?'PM name entered':'Awaiting approval',!S.ap.pm)+ap.map(x=>`<div><b>${x[0]}:</b> ${esc(x[1])}</div>`).join(''))}
function summary(){const h=S.h,L=[`*Daily Site Report #${h.no}* | ${h.date}`,[h.project,h.location].filter(Boolean).join(', '),h.weather&&'Weather: '+h.weather,h.by&&'By: '+h.by,'',`*Manpower:* ${total()}`];
const list=(t,a)=>a.length&&L.push('',`*${t}*`,...a.map(x=>'• '+x)),j=a=>a.filter(Boolean).join(', ');
list('Done today',work().map(w=>j([w.a,w.l,w.q])));
list('Materials used / balance',S.mat.map((m,i)=>used(m)&&`${MATS[i][0]}: ${n(m.c)} / ${close(m)} ${MATS[i][1]}${close(m)<0?' (CHECK)':''}`).filter(Boolean));
const p=probs();p.length?list('⚠️ Problems',p.map(x=>`${x.p||x.r}${x.t?' → '+x.t:' (action pending)'}`)):L.push('','✅ No problems reported');
list('Tomorrow',plan().map(w=>j([w.a,w.l,w.q])));return L.filter(x=>x||x==='').join('\n')}
function render(){$('#app').innerHTML=boss?view():edit();$('#bb').className=boss?'pri':'';$('#eb').className=boss?'':'pri'}
function tomorrow(){const x=blank(),t=new Date((S.h.date||iso(new Date()))+'T12:00');t.setDate(t.getDate()+1);
x.h={...S.h,date:iso(t),no:String(n(S.h.no)+1),weather:''};x.man=[...S.man];x.mat=S.mat.map(m=>used(m)?{o:close(m),r:'',c:''}:{});
if(plan().length)x.work=plan().map(w=>({a:w.a,l:w.l,q:''}));x.ap={prep:S.ap.prep};S=x}
async function exportPdf(){
  const prevBoss=boss,pr=$('#pr'),orig=pr.textContent;
  boss=true;render();scrollTo(0,0);
  const el=$('#app'),name=`Daily_Site_Report_${S.h.no||'1'}_${S.h.date||iso(new Date())}.pdf`;
  if(!window.html2pdf){print();boss=prevBoss;render();return}
  pr.disabled=true;pr.textContent='Saving PDF...';
  document.documentElement.classList.add('pdf-export');
  try{
    await html2pdf().set({margin:[8,8,8,8],filename:name,image:{type:'jpeg',quality:.92},html2canvas:{scale:2,useCORS:true,backgroundColor:'#ffffff'},jsPDF:{unit:'mm',format:'a4',orientation:'portrait'},pagebreak:{mode:['css','legacy']}}).from(el).save();
    say('PDF downloaded. Attach it in WhatsApp.');
  }catch(_){print()}
  finally{
    document.documentElement.classList.remove('pdf-export');
    pr.disabled=false;pr.textContent=orig;
    boss=prevBoss;render();
  }
}
document.addEventListener('input',e=>{const p=e.target.dataset.p;if(!p)return;const k=p.split('.'),last=k.pop();k.reduce((o,i)=>o[i],S)[last]=e.target.value;save();
if($('#tot'))$('#tot').textContent=total();S.mat.forEach((m,i)=>{const c=$('#cl'+i);if(c)c.textContent=close(m)+(close(m)<0?' (check entries)':'')})});
document.addEventListener('change',e=>{const i=e.target.dataset.f,f=e.target.files?.[0];if(i===undefined||!f)return;const u=URL.createObjectURL(f),im=new Image();
im.onload=()=>{const k=Math.min(1,900/Math.max(im.width,im.height)),c=document.createElement('canvas');c.width=im.width*k;c.height=im.height*k;c.getContext('2d').drawImage(im,0,0,c.width,c.height);S.photo[i]=c.toDataURL('image/jpeg',.65);URL.revokeObjectURL(u);render();save()};im.onerror=()=>say('Could not read that photo. Try another.');im.src=u});
document.addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;const a=b.dataset.a,i=+b.dataset.i;
if(b.id=='bb'||b.id=='eb'){boss=b.id=='bb';render();scrollTo(0,0)}
if(a=='step'){S.man[i]=Math.max(0,n(S.man[i])+ +b.dataset.d);save();render()}
if(a=='add'){S[b.dataset.k].push({});save();render()}
if(a=='rm'){S.photo[i]='';save();render()}
if(a=='print'){exportPdf()}
if(a=='wa'){const t=summary(),o=$('#out'),fail=()=>{o.hidden=false;o.value=t;o.select();say('Copy the text below.')};try{navigator.clipboard.writeText(t).then(()=>say('Copied. Paste into WhatsApp.'),fail)}catch(x){fail()}}
if(a=='dup'){if(Date.now()-armed>4000){armed=Date.now();say("Tap again to start tomorrow's report. Today's is replaced, so send it first.")}else{armed=0;tomorrow();boss=false;save();render();scrollTo(0,0);say("Tomorrow's report is ready.")}}});
render();
</script></body></html>
