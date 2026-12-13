Action: edit
Url: https://claude.ai/artifact/V3RdgboPswtgNQFUkf2FGs
File path: /mnt/user-data/outputs/carrom.html
Edits:
  • New str: .rc{background:linear-gradient(#1c3f8f,#0f2557);border:3px solid #6aa3ff;border-radius:10px;padding:14px;width:160px;display:flex;flex-direction:column;align-items:center;gap:4px;animation:popc .6s;color:#fff}.rc img{width:96px;height:96px}.rc .sw{display:flex;gap:4px;height:70px;align-items:center}.rc .sw u{width:28px;height:28px;border-radius:50%;display:block;border:1px solid #0006}
      │ @keyframes popc{from{transform:scale(.3) translateY(120px);opacity:0}to{transform:none;opacity:1}}.shk{animation:shk .5s infinite}@keyframes shk{0%,100%{transform:rotate(-3deg)}50%{transform:rotate(3deg) scale(1.04)}}
      │ </style>
    Old str: </style>
  • New str: fr:.977,pow:.22,
    Old str: fr:.9935,pow:.1,
  • New str: rg('pow','💪 Shot power',.1,.4,.01)
    Old str: rg('pow','💪 Shot power',.05,.16,.005)
  • New str: rg('fr','🧊 Glide (phisalna)',.95,.995,.001)
    Old str: rg('fr','🧊 Glide (phisalna)',.985,.997,.0005)
  • New str: function sub1(){
    Old str: function sub(){
  • New str: b.x+=b.vx*.25;b.y+=b.vy*.25;b.vx*=FQ();b.vy*=FQ();
    Old str: b.x+=b.vx*.5;b.y+=b.vy*.5;b.vx*=O.fr;b.vy*=O.fr;
  • New str: if(b.x<m){b.x=m;wl(b.vx);b.vx=Math.abs(b.vx)*.8}
    Old str: if(b.x<m){b.x=m;b.vx=Math.abs(b.vx)*.8}
  • New str: if(b.x>S-m){b.x=S-m;wl(b.vx);b.vx=-Math.abs(b.vx)*.8}
    Old str: if(b.x>S-m){b.x=S-m;b.vx=-Math.abs(b.vx)*.8}
  • New str: if(b.y<m){b.y=m;wl(b.vy);b.vy=Math.abs(b.vy)*.8}
    Old str: if(b.y<m){b.y=m;b.vy=Math.abs(b.vy)*.8}
  • New str: if(b.y>S-m){b.y=S-m;wl(b.vy);b.vy=-Math.abs(b.vy)*.8}
    Old str: if(b.y>S-m){b.y=S-m;b.vy=-Math.abs(b.vy)*.8}
  • New str: if(rv<-.8)clack(-rv)
    Old str: if(rv<-.8)snd(500+Math.random()*200,-rv*.06,.06)
  • New str: drop();
    Old str: snd(110,.35,.25);
  • New str: const p=Math.min(d*O.pow*fm(),48);
    Old str: const p=d*O.pow*fm();
  • New str: const k=Math.min(d*O.pow*fm(),48);drawTr(u*k,v*k,30+aimT()*10)
    Old str: const k=d*O.pow*fm();drawTr(u*k,v*k,30+aimT()*10)
  • New str: const fm=()=>1+.08*stT(O.str).f,
    Old str: const fm=()=>.88+.03*stT(O.str).f,
  • New str: function drawTr(vx,vy,fr,lw=1){
    Old str: function drawTr(vx,vy,fr){
  • New str: g.lineWidth=(t=='s'?3.5:3)*lw;
    Old str: g.lineWidth=t=='s'?3.5:3;
  • New str: a.forEach(([x,y],i)=>i?g.lineTo(x,y):g.moveTo(x,y));g.stroke();const e=a[a.length-1],inP=P.some(([px,py])=>Math.hypot(e[0]-px,e[1]-py)<40),sc0=g.strokeStyle;g.beginPath();g.arc(e[0],e[1],t=='s'?O.size:R,0,7);g.globalAlpha=.4;g.fillStyle=inP?'#3fb950':sc0;g.fill();g.globalAlpha=1;g.stroke()}
    Old str: a.forEach(([x,y],i)=>i?g.lineTo(x,y):g.moveTo(x,y));g.stroke()}
  • New str: drawTr(plan.vx,plan.vy,400,2)
    Old str: drawTr(plan.vx,plan.vy,300)
  • New str: function aiPerfect3(){
    Old str: function aiPerfect(){
  • New str: function luckyOld(){
    Old str: function lucky(){
  • New str: function openChestOld(i){
    Old str: function openChest(i){
  • New str: if(O.fr>.99||O.pow<.15){O.fr=DEF.fr;O.pow=DEF.pow}
      │ let _fo=0,_fq=1;function FQ(){if(_fo!=O.fr){_fo=O.fr;_fq=Math.sqrt(O.fr)}return _fq}
      │ function sub(){sub1();sub1()}
      │ let NB=null;
      │ function nbuf(){if(!NB&&AC){NB=AC.createBuffer(1,Math.floor(AC.sampleRate*.3),AC.sampleRate);const d=NB.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1}return NB}
      │ function wood(f,q,v,d,lp){if(SIM||!O.sound||!AC||!nbuf())return;const t=AC.currentTime,s=AC.createBufferSource(),b=AC.createBiquadFilter(),gn=AC.createGain();s.buffer=NB;b.type=lp?'lowpass':'bandpass';b.frequency.value=f;b.Q.value=q;gn.gain.setValueAtTime(Math.min(v,.9),t);gn.gain.exponentialRampToValueAtTime(.001,t+d);s.connect(b);b.connect(gn);gn.connect(AC.destination);s.start(t);s.stop(t+d)}
      │ function clack(v){if(SIM||!O.sound||!AC)return;const a=Math.min(1,v/14);wood(1800+Math.random()*700,3,.25+a*.6,.07);tone(240+Math.random()*60,AC.currentTime,.07,.14*a,'sine')}
      │ function wl(v){if(SIM||Math.abs(v)<3)return;wood(500,1,Math.min(.5,Math.abs(v)/30),.1,1)}
      │ function drop(){if(SIM||!O.sound||!AC)return;wood(300,1,.7,.25,1);tone(90,AC.currentTime,.3,.25,'sine');setTimeout(()=>wood(1500,3,.25,.05),90);setTimeout(()=>wood(1300,3,.18,.05),170)}
      │ function aiPerfect(){
      │   const tm=M.mode=='carrom'?(cur%2?'b':'w'):null,r=O.size,k=1-O.fr*O.fr,maxv=48;
      │   let T=coins.filter(c=>!tm||c.t==tm||c.t=='q');if(!T.length)T=coins;
      │   const wl2=[B+r,S-B-r],wc=[B+R,S-B-R],TG=[];
      │   for(const [px,py] of P){TG.push([px,py,0]);for(const w of wc){TG.push([2*w-px,py,1]);TG.push([px,2*w-py,1])}}
      │   const L=[];
      │   for(let sx=110;sx<=490;sx+=12)for(const c of T)for(const [tx,ty,bk] of TG){
      │     const dx=tx-c.x,dy=ty-c.y,D2=Math.hypot(dx,dy);if(D2<30)continue;
      │     const ux=dx/D2,uy=dy/D2,gx=c.x-ux*(R+r),gy=c.y-uy*(R+r);
      │     if(gx<B+r||gx>S-B-r||gy<B+r||gy>S-B-r)continue;
      │     const A=[[gx,gy,0]];for(const w of wl2)A.push([2*w-gx,gy,1],[gx,2*w-gy,1]);
      │     for(const [ax,ay,rf] of A){
      │       const vx=ax-sx,vy=ay-BY,D1=Math.hypot(vx,vy);if(D1<20||vy>-5)continue;
      │       let cs=.8;if(!rf){cs=(vx*ux+vy*uy)/D1;if(cs<.3)continue}
      │       L.push({s:PT[c.t]*.5-D1*.02-D2*.05-(rf||bk?20:0),x:sx,a:Math.atan2(vy,vx),D1,D2,cs,tr:rf||bk});
      │     }
      │   }
      │   L.sort((a,b)=>b.s-a.s);
      │   let best=null,bv=-1e9;
      │   const go=(x,a,v,bn)=>{v=Math.min(v,maxv);const w=outv(sim(x,Math.cos(a)*v,Math.sin(a)*v)),q=w>=1000?w+bn:w;if(q>bv){bv=q;best={x,vx:Math.cos(a)*v,vy:Math.sin(a)*v}}};
      │   const ev=c=>{const v0=(c.D2*k+1.6)/(1.14*Math.max(c.cs,.5))+c.D1*k;for(const m of c.tr?[1.3,1.7,1.05,2.2]:[1,1.25,.85,1.6])go(c.x,c.a,v0*m,c.tr?40:0)};
      │   const Dd=L.filter(c=>!c.tr).slice(0,6),Bb=L.filter(c=>c.tr).slice(0,8);
      │   for(let i=0;i<8;i++){if(Bb[i])ev(Bb[i]);if(Dd[i])ev(Dd[i])}
      │   for(let i=0;i<36;i++){const c=coins[Math.floor(Math.random()*coins.length)]||{x:300,y:300},sx=110+Math.random()*380,tx=(i%2?c.x:300)+(Math.random()-.5)*40,ty=(i%2?c.y:300)+(Math.random()-.5)*40;go(sx,Math.atan2(ty-BY,tx-sx),30+Math.random()*(maxv-30),0)}
      │   if(bv<1000)for(let i=0;i<50;i++){go(110+Math.random()*380,-.3-Math.random()*2.5,8+Math.random()*(maxv-8),0);if(bv>=1000)break}
      │   return best||aiPick(2);
      │ }
      │ const CHo=document.createElement('div');CHo.id='chest';CHo.className='ov';CHo.style.cssText='z-index:8;background:radial-gradient(circle at 50% 60%,#d9552b,#5a160a);flex-direction:column;color:#fff;text-align:center';document.body.appendChild(CHo);
      │ let CHs=null;
      │ const chestSvg=o=>`<svg viewBox='0 0 160 140' width='230' height='200'>${o?`<circle cx='80' cy='60' r='70' fill='#ffe066' opacity='.4'/>`:''}<rect x='20' y='60' width='120' height='70' rx='8' fill='#7a2aa8' stroke='#e0a800' stroke-width='6'/><rect x='20' y='60' width='120' height='16' fill='#e0a800'/><g transform='${o?'translate(-6,-26) rotate(-16 20 60)':''}'><path d='M20 60 Q20 20 80 20 Q140 20 140 60 Z' fill='#e0a800' stroke='#9a6b00' stroke-width='5'/><rect x='70' y='38' width='20' height='22' rx='4' fill='#7a2aa8'/></g><circle cx='80' cy='85' r='10' fill='#ffe066' stroke='#9a6b00' stroke-width='3'/></svg>`;
      │ function openChest(i){
      │   if(!V.ch[i])return;V.ch[i]=0;
      │   const us=STK.map((s,j)=>j).filter(j=>!V.own.str.includes(j)),up=CS.map((c,j)=>j).filter(j=>!V.own.coin.includes(j)),r=Math.random(),p2=a=>a[Math.floor(Math.random()*a.length)];
      │   CHs=r<.06?{t:'dia',v:100}:r<.26?{t:'dia',v:p2([5,10,25])}:r<.48&&us.length?{t:'str',v:p2(us)}:r<.64&&up.length?{t:'coin',v:p2(up)}:{t:'coins',v:p2([200,300,500,800,1000])};
      │   svp();chStage(0);CHo.style.display='flex';
      │ }
      │ function chStage(s){
      │   const R2=CHs;CHs.s=s;
      │   const card=R2.t=='str'?`<img src='${stkURL(R2.v,96)}'><b>${STK[R2.v].n}</b><small style='color:#ffd23f'>${STK[R2.v].r}</small><small>Naya Striker!</small>`:R2.t=='coin'?`<div class=sw><u style='background:${CS[R2.v][1]}'></u><u style='background:${CS[R2.v][2]}'></u><u style='background:${CS[R2.v][3]}'></u></div><b>${CS[R2.v][0]} Pucks</b><small>Naye Pucks!</small>`:R2.t=='dia'?`<div style='font-size:54px'>💎</div><b>${R2.v} Diamonds</b>`:`<div style='font-size:54px'>🪙</div><b>${R2.v} Coins</b>`;
      │   CHo.innerHTML=`<div style='height:210px;display:flex;align-items:flex-end;justify-content:center'>${s?`<div class=rc>${card}</div>`:''}</div><div class='${s?'':'shk'}' onclick='chTap()'>${chestSvg(s)}</div><p style='font-size:18px;font-weight:700'>${s?'Tap to collect':'Tap chest to open'}</p>`;
      │ }
      │ function chTap(){
      │   const R2=CHs;
      │   if(R2.s==0){if(R2.t=='dia')V.dia=(V.dia||0)+R2.v;else if(R2.t=='coins')V.coins+=R2.v;else if(R2.t=='str')V.own.str.push(R2.v);else V.own.coin.push(R2.v);svp();chStage(1);if(AC&&O.sound)[523,659,784,1047].forEach((f,i)=>tone(f,AC.currentTime+i*.1,.3,.12,'triangle'))}
      │   else{CHo.style.display='none';hubUi()}
      │ }
      │ const LKo=document.createElement('div');LKo.id='lk';LKo.className='ov';LKo.style.cssText='z-index:8;background:linear-gradient(#3a2a8a,#12103a);flex-direction:column;color:#fff;text-align:center';
      │ LKo.innerHTML=`<h2 style='margin:4px'>🎯 LUCKY SHOT</h2><p style='margin:0 0 6px;color:#ffd23f'>Gold puck ko target par land karo!</p><canvas id='lkc' width='400' height='520' style='width:min(92vw,360px);touch-action:none;border-radius:14px'></canvas><p id='lkm' style='min-height:24px;font-size:16px'></p><button onclick='lkClose()'>⬅ Home</button>`;document.body.appendChild(LKo);
      │ const lkc=$('lkc'),lx=lkc.getContext('2d');let LK={st:3};
      │ function lucky(){
      │   const w=1800000-(Date.now()-(V.lucky||0));if(w>0){hmsg='Lucky Shot '+Math.ceil(w/60000)+' min baad';hubUi();return}
      │   $('hub').style.display='none';LKo.style.display='flex';initAudio();
      │   LK={x:200,y:450,vx:0,vy:0,tx:90+Math.random()*220,ty:110+Math.random()*110,st:0,dr:null};$('lkm').textContent='Puck ko peeche kheench kar chhodo';lkLoop();
      │ }
      │ function lkClose(){LK.st=3;LKo.style.display='none';openHub()}
      │ const lkp=e=>{const r=lkc.getBoundingClientRect();return{x:(e.clientX-r.left)*400/r.width,y:(e.clientY-r.top)*520/r.height}};
      │ lkc.onpointerdown=e=>{if(LK.st==0){LK.dr=lkp(e);lkc.setPointerCapture(e.pointerId)}};
      │ lkc.onpointermove=e=>{if(LK.dr)LK.dr=lkp(e)};
      │ lkc.onpointerup=()=>{if(!LK.dr||LK.st!=0)return;const dx=LK.x-LK.dr.x,dy=LK.y-LK.dr.y,h=Math.hypot(dx,dy);LK.dr=null;if(h<12)return;const v=Math.min(h*.14,26);LK.vx=dx/h*v;LK.vy=dy/h*v;LK.st=1;V.lucky=Date.now();svp();$('lkm').textContent=''};
      │ function lkDraw(){
      │   const x=lx;x.clearRect(0,0,400,520);
      │   const bg=x.createLinearGradient(0,0,0,520);bg.addColorStop(0,'#d9a45a');bg.addColorStop(1,'#a8692d');x.fillStyle=bg;x.fillRect(0,0,400,520);
      │   x.strokeStyle='#5b3010';x.lineWidth=14;x.strokeRect(0,0,400,520);
      │   for(const [r,c] of[[75,'#2e9e4f'],[48,'#e67e22'],[22,'#d33']]){x.beginPath();x.arc(LK.tx,LK.ty,r,0,7);x.fillStyle=c;x.globalAlpha=.85;x.fill();x.globalAlpha=1;x.lineWidth=3;x.strokeStyle='#fff';x.stroke()}
      │   x.fillStyle='#fff';x.font='bold 13px sans-serif';x.textAlign='center';x.fillText('5💎',LK.tx,LK.ty-58);x.fillText('20💎',LK.tx,LK.ty-30);x.fillText('100💎',LK.tx,LK.ty+4);
      │   if(LK.dr&&LK.st==0){const dx=LK.x-LK.dr.x,dy=LK.y-LK.dr.y;x.strokeStyle='rgba(255,255,255,.9)';x.setLineDash([3,8]);x.lineWidth=4;x.lineCap='round';x.beginPath();x.moveTo(LK.x,LK.y);x.lineTo(LK.x+dx*3,LK.y+dy*3);x.stroke();x.setLineDash([])}
      │   const gr=x.createRadialGradient(LK.x-4,LK.y-4,1,LK.x,LK.y,16);gr.addColorStop(0,'#fff6b0');gr.addColorStop(1,'#c9a227');
      │   x.beginPath();x.arc(LK.x,LK.y,15,0,7);x.fillStyle=gr;x.fill();x.strokeStyle='#7a5a00';x.lineWidth=2;x.stroke();
      │ }
      │ function lkLoop(){
      │   if(LKo.style.display=='none'||LK.st==3)return;
      │   if(LK.st==1){LK.x+=LK.vx;LK.y+=LK.vy;LK.vx*=.975;LK.vy*=.975;
      │     if(LK.x<24||LK.x>376){LK.x=Math.max(24,Math.min(376,LK.x));LK.vx*=-.8;wl(LK.vx*2)}
      │     if(LK.y<24||LK.y>496){LK.y=Math.max(24,Math.min(496,LK.y));LK.vy*=-.8;wl(LK.vy*2)}
      │     if(Math.hypot(LK.vx,LK.vy)<.15){LK.st=2;const d=Math.hypot(LK.x-LK.tx,LK.y-LK.ty),rw=d<22?100:d<48?20:d<75?5:0;V.dia=(V.dia||0)+rw;svp();$('lkm').textContent=rw?'🎉 +'+rw+' 💎 mile!':'😅 Target miss! Agli baar koshish karo';if(rw&&AC&&O.sound)[523,659,784,1047].forEach((f,i)=>tone(f,AC.currentTime+i*.1,.3,.12,'triangle'))}
      │   }
      │   lkDraw();requestAnimationFrame(lkLoop);
      │ }
      │ const cv=document.getElementById('c'),
