<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>PlayHub – Free Games</title>
<style>
:root{--bg:#f4f5fb;--card:#fff;--tx:#1b1d2a;--mut:#6b6f85;--ac:#6c4cff;--ac2:#ff4c8b;--bd:#e3e5f0;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#12131c;--card:#1d1f2e;--tx:#f1f2fa;--mut:#9a9eb8;--bd:#2c2f45;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#12131c;--card:#1d1f2e;--tx:#f1f2fa;--mut:#9a9eb8;--bd:#2c2f45;color-scheme:dark}
*{box-sizing:border-box}html,body{margin:0}
body{background:var(--bg);color:var(--tx);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;min-height:100%}
header{display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between;padding:16px 20px;max-width:1000px;margin:auto}
h1{margin:0;font-size:1.6rem;background:linear-gradient(90deg,var(--ac),var(--ac2));-webkit-background-clip:text;background-clip:text;color:transparent}
input{flex:1;min-width:160px;max-width:320px;padding:10px 14px;border-radius:999px;border:1px solid var(--bd);background:var(--card);color:var(--tx);font-size:1rem}
main{max-width:1000px;margin:auto;padding:0 20px 40px}
.sub{color:var(--mut);margin:0 0 16px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:14px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:18px;padding:18px 12px;text-align:center;cursor:pointer;color:var(--tx);font:inherit;transition:transform .15s}
.card:hover{transform:translateY(-4px)}
.card .e{font-size:2.8rem}.card b{display:block;margin-top:6px}.card small{color:var(--mut)}
.tag{display:inline-block;margin-top:8px;font-size:.7rem;padding:2px 8px;border-radius:99px;background:var(--ac);color:#fff}
#ov{position:fixed;inset:0;background:var(--bg);display:none;flex-direction:column;z-index:9;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);overflow:auto}
#ov.on{display:flex}
.bar{display:flex;align-items:center;gap:10px;padding:10px 14px;border-bottom:1px solid var(--bd)}
.bar span{flex:1;font-weight:700}
button.b{background:var(--ac);color:#fff;border:0;border-radius:10px;padding:9px 14px;font:inherit;cursor:pointer}
button.g{background:var(--card);color:var(--tx);border:1px solid var(--bd)}
#st{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:14px;gap:10px;user-select:none;-webkit-user-select:none}
canvas{max-width:100%;border-radius:14px;background:var(--card);border:1px solid var(--bd);touch-action:none}
.h{color:var(--mut);margin:0;font-size:.9rem}
.bd{display:grid;gap:8px;width:min(92vw,340px)}
.bd button{aspect-ratio:1;font-size:2rem;border-radius:14px;border:1px solid var(--bd);background:var(--card);color:var(--tx);cursor:pointer}
.big{width:min(92vw,340px);height:220px;border-radius:18px;border:0;font-size:1.4rem;font-weight:700;color:#fff;cursor:pointer}
.pad{display:grid;grid-template-columns:repeat(3,56px);gap:6px}.pad button{height:48px;font-size:1.2rem;border-radius:10px;border:1px solid var(--bd);background:var(--card);color:var(--tx)}
</style></head><body>
<header><h1>🎮 PlayHub</h1><input id="q" placeholder="Search games…" aria-label="Search games"></header>
<main><p class="sub">Free games that work on phone, tablet and PC. Tap a game to play!</p><div class="grid" id="gr"></div></main>
<div id="ov"><div class="bar"><button class="b g" id="x">✕ Back</button><span id="tt"></span><small id="sc"></small><button class="b" id="rs">↻</button></div><div id="st"></div></div>
<script>
const $=s=>document.querySelector(s),R=n=>Math.floor(Math.random()*n);
const el=(t,c,h)=>{const e=document.createElement(t);if(c)e.className=c;if(h!=null)e.innerHTML=h;return e};
let cur=null,clean=null,best=0,cn=0;
function key(id){return'ph_'+id}
function sc(n){cn=n;if(n>best){best=n;try{localStorage.setItem(key(cur.id),n)}catch(e){}}$('#sc').textContent='Score '+n+' · Best '+best}

/* SNAKE */
function snake(st){st.innerHTML='<canvas width="300" height="300"></canvas><div class="pad"><i></i><button>▲</button><i></i><button>◀</button><button>▼</button><button>▶</button></div><p class="h">Arrow keys, swipe or use the pad</p>';
const c=st.firstChild,x=c.getContext('2d');let s=[[7,7]],d=[1,0],nd=d,f=[10,7],n=0,dead=0;
const place=()=>{do f=[R(15),R(15)];while(s.some(p=>p[0]==f[0]&&p[1]==f[1]))};
const turn=m=>{if(m[0]+d[0]||m[1]+d[1])nd=m};
const K={ArrowUp:[0,-1],w:[0,-1],ArrowDown:[0,1],s:[0,1],ArrowLeft:[-1,0],a:[-1,0],ArrowRight:[1,0],d:[1,0]};
const kd=e=>{if(K[e.key]){e.preventDefault();turn(K[e.key])}};addEventListener('keydown',kd);
[[0,-1],[-1,0],[0,1],[1,0]].forEach((m,i)=>st.querySelectorAll('.pad button')[i].onclick=()=>turn(m));
let sx,sy;c.ontouchstart=e=>{sx=e.touches[0].clientX;sy=e.touches[0].clientY};
c.ontouchend=e=>{const t=e.changedTouches[0],dx=t.clientX-sx,dy=t.clientY-sy;if(Math.abs(dx)>Math.abs(dy))turn([dx>0?1:-1,0]);else turn([0,dy>0?1:-1])};
const draw=()=>{x.fillStyle='#1d1f2e';x.fillRect(0,0,300,300);x.fillStyle='#ff4c8b';x.fillRect(f[0]*20+2,f[1]*20+2,16,16);x.fillStyle='#6c4cff';s.forEach(p=>x.fillRect(p[0]*20+1,p[1]*20+1,18,18));
if(dead){x.fillStyle='#fff';x.font='bold 28px sans-serif';x.textAlign='center';x.fillText('Game over',150,150)}};
const iv=setInterval(()=>{if(dead)return;d=nd;const h=[s[0][0]+d[0],s[0][1]+d[1]];
if(h[0]<0||h[1]<0||h[0]>14||h[1]>14||s.some(p=>p[0]==h[0]&&p[1]==h[1])){dead=1;draw();return}
s.unshift(h);if(h[0]==f[0]&&h[1]==f[1]){sc(++n);place()}else s.pop();draw()},120);draw();
return()=>{clearInterval(iv);removeEventListener('keydown',kd)}}

/* FLAPPY */
function flappy(st){st.innerHTML='<canvas width="320" height="480"></canvas><p class="h">Tap, click or press Space</p>';
const c=st.firstChild,x=c.getContext('2d');let y=200,v=0,P=[],t=0,n=0,dead=0,raf;
const flap=()=>{if(!dead)v=-6};
const kd=e=>{if(e.code=='Space'){e.preventDefault();flap()}};addEventListener('keydown',kd);
c.onpointerdown=flap;
const loop=()=>{if(!dead){v+=.35;y+=v;t++;if(t%90==1)P.push({x:320,g:80+R(240)});
P.forEach(p=>{p.x-=2.3;if(!p.s&&p.x+50<68){p.s=1;sc(++n)}if(p.x<92&&p.x+50>68&&(y-12<p.g||y+12>p.g+130))dead=1});
P=P.filter(p=>p.x>-60);if(y>480||y<0)dead=1}
x.fillStyle='#8fd3ff';x.fillRect(0,0,320,480);x.fillStyle='#3ec46d';P.forEach(p=>{x.fillRect(p.x,0,50,p.g);x.fillRect(p.x,p.g+130,50,480)});
x.fillStyle='#ffd23f';x.beginPath();x.arc(80,y,12,0,7);x.fill();
if(dead){x.fillStyle='#000';x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,240)}
raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* MEMORY */
function memory(st){const E=['🍎','🐶','🚀','⚽','🎸','🌈'],D=[...E,...E].sort(()=>Math.random()-.5);
const b=el('div','bd');b.style.gridTemplateColumns='repeat(4,1fr)';st.append(b,el('p','h','Find all the pairs'));
let open=[],lock=0,mv=0,got=0;
D.forEach(e=>{const k=el('button','',' ? '.trim());k.onclick=()=>{if(lock||k.textContent!='?')return;k.textContent=e;open.push(k);
if(open.length==2){mv++;lock=1;const[a,c]=open;if(a.textContent==c.textContent){got++;open=[];lock=0;if(got==6)sc(Math.max(10,130-mv*10))}
else setTimeout(()=>{a.textContent=c.textContent='?';open=[];lock=0},700)}};b.append(k)});
return()=>{}}

/* TIC TAC TOE */
function ttt(st){const L=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
const win=b=>{for(const[a,c,d]of L)if(b[a]&&b[a]==b[c]&&b[a]==b[d])return b[a];return b.every(Boolean)?'T':0};
const mm=(b,p)=>{const w=win(b);if(w)return w=='O'?1:w=='X'?-1:0;let r=p=='O'?-2:2;for(let i=0;i<9;i++)if(!b[i]){b[i]=p;const v=mm(b,p=='O'?'X':'O');b[i]=0;r=p=='O'?Math.max(r,v):Math.min(r,v)}return r};
let b=Array(9).fill(0),wins=0;const g=el('div','bd');g.style.gridTemplateColumns='repeat(3,1fr)';const m=el('p','h','You are ❌ — your move');st.append(g,m);
const draw=()=>{g.innerHTML='';b.forEach((v,i)=>{const k=el('button','',v=='X'?'❌':v=='O'?'⭕':'');k.onclick=()=>go(i);g.append(k)})};
const end=w=>{if(w=='X'){sc(++wins);m.textContent='You win! Tap a square for next round'}else m.textContent=w=='T'?'Draw. Tap a square to go again':'I win! Tap a square to go again'};
function go(i){const w0=win(b);if(w0){b=Array(9).fill(0);return draw()}if(b[i])return;b[i]='X';let w=win(b);
if(!w){let mv=-1,bs=-3;const bl=[];for(let j=0;j<9;j++)if(!b[j])bl.push(j);
if(Math.random()<.3)mv=bl[R(bl.length)];else for(const j of bl){b[j]='O';const v=mm(b,'X');b[j]=0;if(v>bs){bs=v;mv=j}}b[mv]='O';w=win(b)}
draw();if(w)end(w)}
draw();return()=>{}}

/* WHACK */
function whack(st){const h=el('p','h','Time: 20'),g=el('div','bd');g.style.gridTemplateColumns='repeat(3,1fr)';st.append(h,g);
let n=0,t=20,a=-1;const K=[];for(let i=0;i<9;i++){const k=el('button','','🕳️');k.onclick=()=>{if(a==i){sc(++n);a=-1;k.textContent='💥'}};g.append(k);K.push(k)}
const iv=setInterval(()=>{K.forEach(k=>k.textContent='🕳️');if(t>0){a=R(9);K[a].textContent='🐹'}else a=-1},650);
const tm=setInterval(()=>{if(t>0){t--;h.textContent=t?'Time: '+t:'Time’s up! Score '+n}},1000);
return()=>{clearInterval(iv);clearInterval(tm)}}

/* REACTION */
function react(st){const b=el('button','big','Tap to start');b.style.background='#6c4cff';st.append(b,el('p','h','Tap as soon as it turns green'));
let state=0,t0,to;b.onclick=()=>{if(state==0||state==3){state=1;b.style.background='#e5484d';b.textContent='Wait…';to=setTimeout(()=>{state=2;t0=performance.now();b.style.background='#2fb344';b.textContent='TAP!'},1000+R(3000))}
else if(state==1){clearTimeout(to);state=3;b.style.background='#6c4cff';b.textContent='Too soon! Tap to retry'}
else{const ms=Math.round(performance.now()-t0);state=3;b.style.background='#6c4cff';b.textContent=ms+' ms — tap to retry';sc(Math.max(0,1000-ms))}};
return()=>clearTimeout(to)}

/* 2048 */
function g2048(st){const c=el('div','bd');c.style.cssText='grid-template-columns:repeat(4,1fr);touch-action:none';const m=el('p','h','Swipe or use arrow keys');st.append(c,m);
let b=Array(16).fill(0),s=0;
const add=()=>{const e=b.map((v,i)=>v?-1:i).filter(i=>i>=0);if(e.length)b[e[R(e.length)]]=Math.random()<.9?2:4};
const draw=()=>{c.innerHTML='';b.forEach(v=>{const k=el('div','',v||'');const l=v?Math.log2(v):0;k.style.cssText='aspect-ratio:1;border-radius:12px;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:1.4rem;background:'+(v?'hsl('+(260-l*22)+',70%,55%)':'var(--card)')+';color:#fff';c.append(k)})};
const slide=l=>{l=l.filter(Boolean);for(let i=0;i<l.length-1;i++)if(l[i]==l[i+1]){l[i]*=2;s+=l[i];l.splice(i+1,1)}while(l.length<4)l.push(0);return l};
const move=d=>{const o=b.join();for(let i=0;i<4;i++){let ix=[0,1,2,3].map(j=>d<2?i*4+j:j*4+i);if(d%2)ix.reverse();const nl=slide(ix.map(k=>b[k]));ix.forEach((k,j)=>b[k]=nl[j])}
if(b.join()!=o){add();sc(s)}draw();if(!b.includes(0)&&!b.some((v,i)=>(i%4<3&&v==b[i+1])||(i<12&&v==b[i+4])))m.textContent='Game over'};
const K={ArrowLeft:0,ArrowRight:1,ArrowUp:2,ArrowDown:3};const kd=e=>{if(e.key in K){e.preventDefault();move(K[e.key])}};addEventListener('keydown',kd);
let sx,sy;c.ontouchstart=e=>{sx=e.touches[0].clientX;sy=e.touches[0].clientY};c.ontouchend=e=>{const t=e.changedTouches[0],dx=t.clientX-sx,dy=t.clientY-sy;if(Math.abs(dx)<20&&Math.abs(dy)<20)return;move(Math.abs(dx)>Math.abs(dy)?(dx>0?1:0):(dy>0?3:2))};
add();add();draw();return()=>removeEventListener('keydown',kd)}

/* BREAKOUT */
function breakout(st){st.innerHTML='<canvas width="320" height="400"></canvas><p class="h">Move mouse, drag, or use arrow keys</p>';const c=st.firstChild,x=c.getContext('2d');
let px=130,bx=160,by=300,vx=2.6,vy=-3.4,n=0,lives=3,raf,end='',B=[];for(let r=0;r<5;r++)for(let q=0;q<8;q++)B.push({x:q*40+2,y:r*18+30,a:1,c:C5[r]});
const mv=e=>{const r=c.getBoundingClientRect();px=Math.max(0,Math.min(260,(e.clientX-r.left)*320/r.width-30))};c.onpointermove=mv;c.onpointerdown=mv;
const kd=e=>{if(e.key=='ArrowLeft')px=Math.max(0,px-24);if(e.key=='ArrowRight')px=Math.min(260,px+24)};addEventListener('keydown',kd);
const loop=()=>{if(!end){bx+=vx;by+=vy;if(bx<5||bx>315)vx=-vx;if(by<5)vy=-vy;
if(by>380&&by<392&&bx>px&&bx<px+60&&vy>0){vy=-vy;vx=(bx-px-30)/10}
if(by>410){if(--lives<=0)end='Game over';else{bx=160;by=300;vy=-3.4;vx=2.6}}
B.forEach(k=>{if(k.a&&bx>k.x&&bx<k.x+38&&by>k.y&&by<k.y+16){k.a=0;vy=-vy;sc(++n);if(n==40)end='You win!'}})}
x.fillStyle='#1d1f2e';x.fillRect(0,0,320,400);B.forEach(k=>{if(k.a){x.fillStyle=k.c;x.fillRect(k.x,k.y,38,16)}});
x.fillStyle='#fff';x.fillRect(px,386,60,8);x.beginPath();x.arc(bx,by,5,0,7);x.fill();x.font='14px sans-serif';x.fillText('Lives: '+lives,8,16);
if(end){x.font='bold 30px sans-serif';x.textAlign='center';x.fillText(end,160,240)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}
const C5=['#e5484d','#ff9f1c','#ffd23f','#2fb344','#4c7dff'];

/* MINESWEEPER */
function mines(st){const g=el('div','bd');g.style.cssText='grid-template-columns:repeat(9,1fr);gap:3px';const fb=el('button','b g','⛏️ Dig mode'),m=el('p','h','Tap to dig. Switch to flag mode to mark mines.');st.append(fb,g,m);
let fl=0,mine=[],open=[],flag=[],first=1,dead=0,cnt=0;fb.onclick=()=>{fl=!fl;fb.textContent=fl?'🚩 Flag mode':'⛏️ Dig mode'};
const nb=i=>{const r=[],y=i/9|0,x=i%9;for(let dy=-1;dy<2;dy++)for(let dx=-1;dx<2;dx++){const a=x+dx,b=y+dy;if((dx||dy)&&a>=0&&a<9&&b>=0&&b<9)r.push(b*9+a)}return r};
const cc=i=>nb(i).filter(j=>mine[j]).length;
const draw=()=>{g.innerHTML='';for(let i=0;i<81;i++){const k=el('button','',open[i]?(mine[i]?'💣':cc(i)||''):flag[i]?'🚩':'');k.style.cssText='font-size:1rem;padding:0;font-weight:700'+(open[i]?';background:var(--bd)':'');k.onclick=()=>tap(i);g.append(k)}};
const reveal=i=>{if(open[i]||flag[i])return;open[i]=1;if(!mine[i]){cnt++;if(!cc(i))nb(i).forEach(reveal)}};
const tap=i=>{if(dead)return;if(fl){if(!open[i])flag[i]=!flag[i];return draw()}
if(first){first=0;const ex=[i,...nb(i)];while(mine.filter(Boolean).length<10){const r=R(81);if(!ex.includes(r))mine[r]=1}}
if(flag[i]||open[i])return;if(mine[i]){dead=1;mine.forEach((v,j)=>{if(v)open[j]=1});m.textContent='Boom! 💥 Tap restart ↻';return draw()}
reveal(i);sc(cnt);if(cnt==71){dead=1;m.textContent='You cleared it! 🎉'}draw()};
draw();return()=>{}}

/* TETRIS */
function tetris(st){st.innerHTML='<canvas width="200" height="400"></canvas><div class="pad"><button>⟳</button><button>▼</button><button>⤓</button><button>◀</button><i></i><button>▶</button></div>';
const c=st.firstChild,x=c.getContext('2d');
const S=[[[1,1,1,1]],[[1,1],[1,1]],[[0,1,0],[1,1,1]],[[1,0,0],[1,1,1]],[[0,0,1],[1,1,1]],[[0,1,1],[1,1,0]],[[1,1,0],[0,1,1]]],C=['#4cc9f0','#ffd23f','#b16cff','#4c7dff','#ff9f1c','#2fb344','#e5484d'];
let B=Array.from({length:20},()=>Array(10).fill(0)),p,n=0,dead=0;
const hit=(m,px,py)=>m.some((r,j)=>r.some((v,i)=>v&&(px+i<0||px+i>9||py+j>19||B[py+j][px+i])));
const nw=()=>{const i=R(7);p={m:S[i],c:C[i],x:3,y:0};if(hit(p.m,p.x,p.y))dead=1};
const rot=m=>m[0].map((_,i)=>m.map(r=>r[i]).reverse());
const draw=()=>{x.fillStyle='#1d1f2e';x.fillRect(0,0,200,400);B.forEach((r,j)=>r.forEach((v,i)=>{if(v){x.fillStyle=v;x.fillRect(i*20+1,j*20+1,18,18)}}));
if(!dead){x.fillStyle=p.c;p.m.forEach((r,j)=>r.forEach((v,i)=>{if(v)x.fillRect((p.x+i)*20+1,(p.y+j)*20+1,18,18)}))}else{x.fillStyle='#fff';x.font='bold 28px sans-serif';x.textAlign='center';x.fillText('Game over',100,200)}};
const lock=()=>{p.m.forEach((r,j)=>r.forEach((v,i)=>{if(v)B[p.y+j][p.x+i]=p.c}));let l=0;B=B.filter(r=>{const f=r.every(Boolean);if(f)l++;return!f});while(B.length<20)B.unshift(Array(10).fill(0));if(l){n+=[0,10,30,60,100][l];sc(n)}nw()};
const mv=(dx,dy)=>{if(dead)return;if(!hit(p.m,p.x+dx,p.y+dy)){p.x+=dx;p.y+=dy}else if(dy)lock();draw()};
const ro=()=>{if(dead)return;const r=rot(p.m);if(!hit(r,p.x,p.y))p.m=r;draw()};
const drop=()=>{if(dead)return;while(!hit(p.m,p.x,p.y+1))p.y++;lock();draw()};
const A=[ro,()=>mv(0,1),drop,()=>mv(-1,0),()=>mv(1,0)];st.querySelectorAll('.pad button').forEach((b,i)=>b.onclick=A[i]);
const kd=e=>{const a={ArrowUp:0,ArrowDown:1,' ':2,ArrowLeft:3,ArrowRight:4}[e.key];if(a!=null){e.preventDefault();A[a]()}};addEventListener('keydown',kd);
nw();draw();const iv=setInterval(()=>mv(0,1),500);return()=>{clearInterval(iv);removeEventListener('keydown',kd)}}

/* COOKIE CLICKER */
function cookie(st){let n=0,per=0;const b=el('button','big','🍪'),u=el('button','b',''),i=el('p','h','');b.style.cssText+=';font-size:5rem;background:var(--card);border:1px solid var(--bd)';st.append(b,u,i);
const up=()=>{u.textContent='Buy auto-baker (+1/sec): '+(20+per*15)+' 🍪';i.textContent=n+' cookies · '+per+'/sec'};
b.onclick=()=>{sc(++n);up()};u.onclick=()=>{const c=20+per*15;if(n>=c){n-=c;per++}up()};
const iv=setInterval(()=>{if(per){n+=per;sc(n);up()}},1000);up();return()=>clearInterval(iv)}

/* PONG */
function pong(st){st.innerHTML='<canvas width="320" height="400"></canvas><p class="h">Drag, move the mouse or use arrow keys. First to 5 wins a point race vs the bot.</p>';const c=st.firstChild,x=c.getContext('2d');
let px=130,ax=130,bx=160,by=200,vx=2.5,vy=3,n=0,ai=0,raf;
const rs=()=>{bx=160;by=200;vx=2.5*(R(2)?1:-1);vy=3};
const mv=e=>{const r=c.getBoundingClientRect();px=Math.max(0,Math.min(260,(e.clientX-r.left)*320/r.width-30))};c.onpointermove=mv;c.onpointerdown=mv;
const kd=e=>{if(e.key=='ArrowLeft')px=Math.max(0,px-24);if(e.key=='ArrowRight')px=Math.min(260,px+24)};addEventListener('keydown',kd);
const loop=()=>{if(ai<5){bx+=vx;by+=vy;if(bx<5||bx>315)vx=-vx;ax+=Math.max(-2.6,Math.min(2.6,bx-30-ax));
if(by>380&&by<392&&vy>0&&bx>px&&bx<px+60){vy=-vy*1.04;vx=(bx-px-30)/9}
if(by<20&&by>8&&vy<0&&bx>ax&&bx<ax+60){vy=-vy;vx=(bx-ax-30)/9}
if(by<0){sc(++n);rs()}if(by>400){ai++;rs()}}
x.fillStyle='#1d1f2e';x.fillRect(0,0,320,400);x.fillStyle='#fff';x.fillRect(px,386,60,8);x.fillRect(ax,6,60,8);x.beginPath();x.arc(bx,by,5,0,7);x.fill();x.font='14px sans-serif';x.textAlign='left';x.fillText('You '+n+'  Bot '+ai,8,200);
if(ai>=5){x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,260)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* CONNECT 4 */
function c4(st){const g=el('div','bd');g.style.cssText='grid-template-columns:repeat(7,1fr);gap:4px';const m=el('p','h','You are 🔴. Tap a column.');st.append(g,m);
let b=Array(42).fill(0),w=0,over=0;
const put=(c,p)=>{for(let r=5;r>=0;r--)if(!b[r*7+c]){b[r*7+c]=p;return r*7+c}return-1};
const win=p=>{for(let r=0;r<6;r++)for(let c=0;c<7;c++)for(const[dr,dc]of[[0,1],[1,0],[1,1],[1,-1]]){let k=0;for(let i=0;i<4;i++){const rr=r+dr*i,cc=c+dc*i;if(rr<0||rr>5||cc<0||cc>6||b[rr*7+cc]!=p)break;k++}if(k==4)return 1}return 0};
const draw=()=>{g.innerHTML='';b.forEach((v,i)=>{const k=el('button','',v==1?'🔴':v==2?'🟡':'');k.style.fontSize='1.3rem';k.style.padding=0;k.onclick=()=>tap(i%7);g.append(k)})};
const full=()=>b.every(Boolean);
const tap=c=>{if(over)return;if(put(c,1)<0)return;if(win(1)){over=1;sc(++w);m.textContent='You win! Tap restart for another round';return draw()}
if(full()){over=1;m.textContent='Draw!';return draw()}
let pick=-1;const ok=[0,1,2,3,4,5,6].filter(j=>!b[j]);for(const p of[2,1]){for(const j of ok){const i=put(j,p);const f=win(p);b[i]=0;if(f){pick=j;break}}if(pick>=0)break}
if(pick<0)pick=ok.includes(3)&&Math.random()<.4?3:ok[R(ok.length)];put(pick,2);if(win(2)){over=1;m.textContent='Bot wins. Tap restart'}else if(full()){over=1;m.textContent='Draw!'}draw()};
draw();return()=>{}}

/* HANGMAN */
function hangman(st){const W=['planet','rocket','guitar','jungle','castle','dragon','pirate','island','puzzle','wizard','bridge','volcano','diamond','penguin','history'];
const h=el('p','h',''),wd=el('div','',''),kb=el('div','bd');wd.style.cssText='font-size:2rem;letter-spacing:.3em;font-weight:700';kb.style.cssText='grid-template-columns:repeat(7,1fr);gap:5px';st.append(h,wd,kb);
let w,got,lives,wins=0,done=0;
const show=()=>{wd.textContent=[...w].map(l=>got.has(l)?l:'_').join(' ');h.textContent='Lives: '+'❤️'.repeat(lives)};
const nw=()=>{w=W[R(W.length)];got=new Set();lives=6;done=0;kb.querySelectorAll('button').forEach(k=>k.disabled=0);show()};
'abcdefghijklmnopqrstuvwxyz'.split('').forEach(l=>{const k=el('button','',l);k.style.cssText='font-size:1rem;aspect-ratio:1;padding:0';k.onclick=()=>{if(done)return;k.disabled=1;got.add(l);if(!w.includes(l))lives--;show();
if([...w].every(q=>got.has(q))){done=1;sc(++wins);setTimeout(nw,1000)}else if(lives<1){done=1;wd.textContent=w;h.textContent='Out of lives! Tap restart'}};kb.append(k)});
nw();return()=>{}}

/* SIMON */
function simon(st){const g=el('div','bd');g.style.cssText='grid-template-columns:1fr 1fr;gap:10px;width:min(80vw,300px)';const m=el('p','h','Watch, then repeat the pattern');st.append(g,m);
const Cl=['#e5484d','#2fb344','#4c7dff','#ffd23f'],bt=[];let seq=[],pos=0,lock=1,gone=0;
const flash=i=>{if(gone)return;bt[i].style.opacity=1;setTimeout(()=>bt[i]&&(bt[i].style.opacity=.45),300)};
Cl.forEach((c,i)=>{const k=el('button','');k.style.cssText='aspect-ratio:1;border:0;border-radius:18px;opacity:.45;background:'+c;k.onclick=()=>press(i);g.append(k);bt.push(k)});
const next=()=>{if(gone)return;seq.push(R(4));pos=0;lock=1;m.textContent='Watch…';seq.forEach((s,i)=>setTimeout(()=>flash(s),600*i+500));setTimeout(()=>{lock=0;m.textContent='Your turn'},600*seq.length+500)};
const press=i=>{if(lock)return;flash(i);if(i!=seq[pos]){lock=1;m.textContent='Wrong! Tap restart to try again';return}pos++;if(pos==seq.length){sc(seq.length);lock=1;setTimeout(next,800)}};
next();return()=>{gone=1}}

/* TRIVIA */
function trivia(st){const Q=[['Capital of Australia?',['Sydney','Melbourne','Canberra','Perth'],2],['Planet closest to the Sun?',['Venus','Mercury','Mars','Earth'],1],['Largest ocean?',['Atlantic','Indian','Pacific','Arctic'],2],['Chemical symbol for gold?',['Ag','Au','Gd','Go'],1],['How many continents are there?',['5','6','7','8'],2],['Who painted the Mona Lisa?',['Michelangelo','Leonardo da Vinci','Raphael','Picasso'],1],['Largest mammal?',['African elephant','Blue whale','Giraffe','Orca'],1],['Hardest natural substance?',['Gold','Iron','Diamond','Quartz'],2],['Year World War II ended?',['1918','1939','1945','1950'],2],['Smallest prime number?',['0','1','2','3'],2],['Fastest land animal?',['Lion','Cheetah','Horse','Leopard'],1],['Which gas do plants absorb?',['Oxygen','Nitrogen','Carbon dioxide','Helium'],2],['Sides on a hexagon?',['5','6','7','8'],1],['Where are the Great Pyramids of Giza?',['Mexico','Egypt','Peru','India'],1],['Boiling point of water at sea level (°C)?',['90','100','110','120'],1]].sort(()=>Math.random()-.5).slice(0,10);
let i=0,n=0;const q=el('h3',''),o=el('div','bd'),m=el('p','h','');o.style.gap='10px';st.append(m,q,o);
const show=()=>{if(i>=10){q.textContent='Finished! '+n+'/10 correct';o.innerHTML='';m.textContent='Tap restart for new questions';return}
m.textContent='Question '+(i+1)+' of 10';q.textContent=Q[i][0];o.innerHTML='';Q[i][1].forEach((t,j)=>{const k=el('button','b g',t);k.style.aspectRatio='auto';k.style.fontSize='1rem';k.onclick=()=>{const ok=j==Q[i][2];if(ok){n++;sc(n*10)}k.style.background=ok?'#2fb344':'#e5484d';k.style.color='#fff';o.querySelectorAll('button').forEach(z=>z.disabled=1);i++;setTimeout(show,800)};o.append(k)})};
show();return()=>{}}

/* DINO RUNNER */
function runner(st){st.innerHTML='<canvas width="400" height="160"></canvas><p class="h">Tap, click or press Space to jump</p>';const c=st.firstChild,x=c.getContext('2d');
let y=0,v=0,O=[],t=0,nx=40,n=0,dead=0,raf;
const jump=()=>{if(y==0&&!dead)v=10};c.onpointerdown=jump;const kd=e=>{if(e.code=='Space'||e.key=='ArrowUp'){e.preventDefault();jump()}};addEventListener('keydown',kd);
const loop=()=>{if(!dead){t++;if(y>0||v>0){v-=.7;y+=v;if(y<=0){y=0;v=0}}
if(t>=nx){O.push({x:400,h:20+R(16)});nx=t+50+R(50)}
const sp=4+n*.08;O.forEach(o=>{o.x-=sp;if(!o.s&&o.x+16<40){o.s=1;sc(++n)}if(o.x<60&&o.x+16>40&&y<o.h)dead=1});O=O.filter(o=>o.x>-20)}
x.fillStyle='#1d1f2e';x.fillRect(0,0,400,160);x.fillStyle='#9a9eb8';x.fillRect(0,140,400,2);x.fillStyle='#6c4cff';x.fillRect(40,120-y,20,20);x.fillStyle='#2fb344';O.forEach(o=>x.fillRect(o.x,140-o.h,16,o.h));
if(dead){x.fillStyle='#fff';x.font='bold 26px sans-serif';x.textAlign='center';x.fillText('Game over',200,80)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* ROCK PAPER SCISSORS */
function rps(st){const E=['✊','✋','✌️'],r=el('div','','?'),m=el('p','h','Pick one'),b=el('div','');r.style.fontSize='3rem';b.style.cssText='display:flex;gap:12px';let w=0;
E.forEach((e,i)=>{const k=el('button','b g',e);k.style.fontSize='2.2rem';k.onclick=()=>{const c=R(3),res=(i-c+3)%3;r.textContent=e+' vs '+E[c];if(res==0)m.textContent='Draw';else if(res==1){m.textContent='You win!';sc(++w)}else m.textContent='You lose'};b.append(k)});
st.append(r,b,m);return()=>{}}

/* COLOR CLASH */
function stroop(st){const N=['Red','Green','Blue','Yellow'],C=['#e5484d','#2fb344','#4c7dff','#d9a400'];const h=el('p','h','Tap the COLOR of the text, not the word. Time: 30'),w=el('div',''),g=el('div','bd');w.style.cssText='font-size:3rem;font-weight:800;height:70px';g.style.cssText='grid-template-columns:1fr 1fr;gap:10px';st.append(h,w,g);let t=30,n=0,ink;
const nx=()=>{ink=R(4);w.textContent=N[R(4)];w.style.color=C[ink]};
N.forEach((nm,i)=>{const k=el('button','b g',nm);k.style.cssText='aspect-ratio:auto;font-size:1.1rem;padding:14px';k.onclick=()=>{if(t<=0)return;if(i==ink)sc(++n);nx()};g.append(k)});
const iv=setInterval(()=>{if(t>0){t--;h.textContent=t?'Tap the COLOR of the text, not the word. Time: '+t:'Time is up!'}},1000);nx();return()=>clearInterval(iv)}

/* TYPING SPRINT */
function typing(st){const W=['apple','river','cloud','tiger','music','light','stone','dream','ocean','flame','green','storm','happy','quick','bread','night'];
const h=el('p','h','Type the word shown. Time: 30'),w=el('div',''),i=el('input','');w.style.cssText='font-size:2.4rem;font-weight:700;letter-spacing:.1em';i.style.textAlign='center';i.autocapitalize='off';i.autocomplete='off';st.append(h,w,i);let t=30,n=0,cw;
const nx=()=>{cw=W[R(W.length)];w.textContent=cw;i.value=''};
i.oninput=()=>{if(t<=0){i.value='';return}if(i.value.trim().toLowerCase()==cw){sc(++n);nx()}};
const iv=setInterval(()=>{if(t>0){t--;h.textContent=t?'Type the word shown. Time: '+t:'Time is up!'}},1000);nx();i.focus();return()=>clearInterval(iv)}

/* SLIDING PUZZLE */
function slide8(st){const g=el('div','bd');g.style.cssText='grid-template-columns:repeat(3,1fr);gap:6px;width:min(80vw,300px)';const m=el('p','h','Slide the tiles into order 1–8');st.append(g,m);let b=[1,2,3,4,5,6,7,8,0],mv=0,z=8;
const nb=i=>{const r=[],y=i/3|0,x=i%3;if(x>0)r.push(i-1);if(x<2)r.push(i+1);if(y>0)r.push(i-3);if(y<2)r.push(i+3);return r};
const sw=i=>{[b[i],b[z]]=[b[z],b[i]];z=i};
for(let k=0;k<150;k++){const o=nb(z);sw(o[R(o.length)])}
const draw=()=>{g.innerHTML='';b.forEach((v,i)=>{const k=el('button','',v||'');k.style.cssText='font-size:1.8rem;font-weight:700'+(v?'':';visibility:hidden');k.onclick=()=>{if(nb(z).includes(i)){sw(i);mv++;m.textContent='Moves: '+mv;draw();if(b.slice(0,8).every((q,j)=>q==j+1)){m.textContent='Solved in '+mv+' moves! 🎉';sc(Math.max(10,200-mv))}}};g.append(k)})};
draw();return()=>{}}

/* MATH SPRINT */
function mathg(st){const h=el('p','h','Time: 30'),q=el('div',''),g=el('div','bd');q.style.cssText='font-size:2.6rem;font-weight:800';g.style.cssText='grid-template-columns:repeat(3,1fr);gap:10px';st.append(h,q,g);let t=30,n=0;
const nx=()=>{const a=2+R(11),b=2+R(11),op=R(3),ans=op==0?a+b:op==1?a*b:a-b;q.textContent=a+(op==0?' + ':op==1?' × ':' − ')+b;const o=new Set([ans]);while(o.size<3)o.add(ans+R(9)-4);
g.innerHTML='';[...o].sort(()=>Math.random()-.5).forEach(v=>{const k=el('button','b g',v);k.style.cssText='aspect-ratio:auto;font-size:1.4rem;padding:16px';k.onclick=()=>{if(t<=0)return;if(v==ans)sc(++n);nx()};g.append(k)})};
const iv=setInterval(()=>{if(t>0){t--;h.textContent=t?'Time: '+t:'Time is up!'}},1000);nx();return()=>clearInterval(iv)}

/* LIGHTS OUT */
function lights(st){const g=el('div','bd');g.style.cssText='grid-template-columns:repeat(5,1fr);gap:6px;width:min(80vw,320px)';const m=el('p','h','Tap a light to flip it and its neighbors. Turn them all off.');st.append(g,m);let b=Array(25).fill(0),mv=0;
const tg=i=>{const y=i/5|0,x=i%5;[[0,0],[1,0],[-1,0],[0,1],[0,-1]].forEach(([dx,dy])=>{const a=x+dx,c=y+dy;if(a>=0&&a<5&&c>=0&&c<5)b[c*5+a]^=1})};
do{for(let k=0;k<12;k++)tg(R(25))}while(!b.some(Boolean));
const draw=()=>{g.innerHTML='';b.forEach((v,i)=>{const k=el('button','');k.style.cssText='background:'+(v?'#ffd23f':'var(--card)');k.onclick=()=>{tg(i);mv++;draw();m.textContent='Moves: '+mv;if(!b.some(Boolean)){m.textContent='All off in '+mv+' moves! 🎉';sc(Math.max(10,150-mv*3))}};g.append(k)})};
draw();return()=>{}}

/* SPACE SHOOTER */
function shooter(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Drag, move the mouse or use arrow keys. Your ship fires automatically.</p>';const c=st.firstChild,x=c.getContext('2d');let px=160,Bl=[],E=[],t=0,n=0,dead=0,raf;
const mv=e=>{const r=c.getBoundingClientRect();px=Math.max(15,Math.min(305,(e.clientX-r.left)*320/r.width))};c.onpointermove=mv;c.onpointerdown=mv;
const kd=e=>{if(e.key=='ArrowLeft')px=Math.max(15,px-20);if(e.key=='ArrowRight')px=Math.min(305,px+20)};addEventListener('keydown',kd);
const loop=()=>{if(!dead){t++;if(t%14==0)Bl.push({x:px,y:400});if(t%Math.max(20,55-n)==0)E.push({x:15+R(290),y:-10,s:1.2+Math.random()+n*.03});Bl.forEach(b=>b.y-=6);E.forEach(e=>e.y+=e.s);
Bl.forEach(b=>E.forEach(e=>{if(!b.d&&!e.d&&Math.abs(b.x-e.x)<14&&Math.abs(b.y-e.y)<14){b.d=e.d=1;sc(++n)}}));
Bl=Bl.filter(b=>!b.d&&b.y>0);E=E.filter(e=>!e.d);if(E.some(e=>e.y>420||(e.y>385&&Math.abs(e.x-px)<20)))dead=1}
x.fillStyle='#10111a';x.fillRect(0,0,320,440);x.fillStyle='#4cc9f0';x.beginPath();x.moveTo(px,385);x.lineTo(px-15,410);x.lineTo(px+15,410);x.fill();x.fillStyle='#ffd23f';Bl.forEach(b=>x.fillRect(b.x-2,b.y,4,10));x.fillStyle='#e5484d';E.forEach(e=>x.fillRect(e.x-10,e.y-10,20,20));
if(dead){x.fillStyle='#fff';x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,220)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* CATCH FRUIT */
function catchf(st){st.innerHTML='<canvas width="320" height="400"></canvas><p class="h">Drag, move the mouse or use arrow keys to catch the fruit</p>';const c=st.firstChild,x=c.getContext('2d');let px=160,F=[],t=0,n=0,lives=3,raf;
const mv=e=>{const r=c.getBoundingClientRect();px=Math.max(35,Math.min(285,(e.clientX-r.left)*320/r.width))};c.onpointermove=mv;c.onpointerdown=mv;
const kd=e=>{if(e.key=='ArrowLeft')px=Math.max(35,px-24);if(e.key=='ArrowRight')px=Math.min(285,px+24)};addEventListener('keydown',kd);
const loop=()=>{if(lives>0){t++;if(t%Math.max(25,50-n)==0)F.push({x:20+R(280),y:-20,s:2+Math.random()*1.5+n*.04,e:['🍎','🍌','🍇','🍊','🍓'][R(5)]});F.forEach(f=>f.y+=f.s);
F=F.filter(f=>{if(f.y>360&&f.y<390&&Math.abs(f.x-px)<40){sc(++n);return false}if(f.y>420){lives--;return false}return true})}
x.fillStyle='#1d1f2e';x.fillRect(0,0,320,400);x.fillStyle='#ff9f1c';x.fillRect(px-35,378,70,14);x.font='28px sans-serif';x.textAlign='center';F.forEach(f=>x.fillText(f.e,f.x,f.y));x.font='14px sans-serif';x.fillStyle='#fff';x.textAlign='left';x.fillText('Lives: '+lives,8,18);
if(lives<=0){x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,200)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* AIM TRAINER */
function aim(st){const h=el('p','h','Tap the targets! Time: 30'),a=el('div','');a.style.cssText='position:relative;width:min(92vw,340px);height:340px;background:var(--card);border:1px solid var(--bd);border-radius:14px;overflow:hidden';
const t=el('button','','🎯');t.style.cssText='position:absolute;width:52px;height:52px;border-radius:50%;border:0;background:var(--ac2);font-size:1.4rem;padding:0';a.append(t);st.append(h,a);let n=0,tm=30;
const mv=()=>{t.style.left=R(a.clientWidth-52)+'px';t.style.top=R(a.clientHeight-52)+'px'};t.onclick=()=>{if(tm<=0)return;sc(++n);mv()};
const iv=setInterval(()=>{if(tm>0){tm--;h.textContent=tm?'Tap the targets! Time: '+tm:'Time is up!'}},1000);mv();return()=>clearInterval(iv)}

/* HIGHER OR LOWER */
function hilo(st){const c=el('div',''),m=el('p','h','Will the next number (1–13) be higher or lower?'),b=el('div','');c.style.cssText='font-size:5rem;font-weight:800;width:140px;height:190px;display:flex;align-items:center;justify-content:center;background:var(--card);border:1px solid var(--bd);border-radius:16px';b.style.cssText='display:flex;gap:12px';
let cur=1+R(13),n=0,over=0;c.textContent=cur;
['⬆️ Higher','⬇️ Lower'].forEach((l,i)=>{const k=el('button','b',l);k.onclick=()=>{if(over)return;let nx;do nx=1+R(13);while(nx==cur);const ok=(nx>cur)==(i==0);c.textContent=nx;cur=nx;if(ok)sc(++n);else{over=1;m.textContent='Wrong! Tap restart to try again'}};b.append(k)});
st.append(c,b,m);return()=>{}}

/* WORD SCRAMBLE */
function scramble(st){const W=['planet','garden','monkey','bottle','window','pencil','rocket','purple','guitar','forest','camera','school','banana','orange','castle'];
const h=el('p','h','Unscramble the word. Time: 60'),w=el('div',''),i=el('input',''),s=el('button','b g','Skip');w.style.cssText='font-size:2.4rem;font-weight:700;letter-spacing:.2em';i.style.textAlign='center';i.autocapitalize='off';i.autocomplete='off';st.append(h,w,i,s);let t=60,n=0,cw;
const nx=()=>{cw=W[R(W.length)];let q;do q=[...cw].sort(()=>Math.random()-.5).join('');while(q==cw);w.textContent=q.toUpperCase();i.value=''};
i.oninput=()=>{if(t>0&&i.value.trim().toLowerCase()==cw){sc(++n);nx()}};s.onclick=()=>{if(t>0)nx()};
const iv=setInterval(()=>{if(t>0){t--;h.textContent=t?'Unscramble the word. Time: '+t:'Time is up!'}},1000);nx();return()=>clearInterval(iv)}

/* BALLOON POP */
function balloons(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Pop the balloons before they escape</p>';const c=st.firstChild,x=c.getContext('2d');let B=[],t=0,n=0,lives=5,raf;
c.onpointerdown=e=>{const r=c.getBoundingClientRect(),px=(e.clientX-r.left)*320/r.width,py=(e.clientY-r.top)*440/r.height;for(let i=B.length-1;i>=0;i--){const b=B[i];if(Math.hypot(b.x-px,b.y-py)<b.r+6){B.splice(i,1);sc(++n);break}}};
const loop=()=>{if(lives>0){t++;if(t%Math.max(18,50-n)==0)B.push({x:25+R(270),y:460,r:18+R(10),s:1+Math.random()*1.5+n*.03,c:'hsl('+R(360)+',80%,60%)'});B.forEach(b=>b.y-=b.s);B=B.filter(b=>{if(b.y<-b.r){lives--;return false}return true})}
x.fillStyle='#8fd3ff';x.fillRect(0,0,320,440);B.forEach(b=>{x.fillStyle=b.c;x.beginPath();x.ellipse(b.x,b.y,b.r*.85,b.r,0,0,7);x.fill()});x.fillStyle='#000';x.font='14px sans-serif';x.textAlign='left';x.fillText('Lives: '+lives,8,18);
if(lives<=0){x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,220)}raf=requestAnimationFrame(loop)};loop();
return()=>cancelAnimationFrame(raf)}

/* STACK TOWER */
function stack(st){st.innerHTML='<canvas width="300" height="440"></canvas><p class="h">Tap, click or press Space to drop the block</p>';const c=st.firstChild,x=c.getContext('2d');
let L=[{x:100,w:100}],cur={x:0,w:100,d:2.5},n=0,dead=0,raf;
const place=()=>{if(dead)return;const l=L[L.length-1],ov=Math.min(cur.x+cur.w,l.x+l.w)-Math.max(cur.x,l.x);if(ov<=0){dead=1;return}L.push({x:Math.max(cur.x,l.x),w:ov});cur={x:0,w:ov,d:Math.abs(cur.d)*1.04};sc(++n)};
c.onpointerdown=place;const kd=e=>{if(e.code=='Space'){e.preventDefault();place()}};addEventListener('keydown',kd);
const loop=()=>{if(!dead){cur.x+=cur.d;if(cur.x<0||cur.x+cur.w>300)cur.d=-cur.d}
const off=Math.max(0,L.length*20-300);x.fillStyle='#1d1f2e';x.fillRect(0,0,300,440);
L.forEach((b,i)=>{x.fillStyle='hsl('+(i*22)+',70%,55%)';x.fillRect(b.x,420-(i+1)*20+off,b.w,19)});
if(!dead){x.fillStyle='hsl('+(L.length*22)+',70%,55%)';x.fillRect(cur.x,420-(L.length+1)*20+off,cur.w,19)}else{x.fillStyle='#fff';x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',150,120)}
raf=requestAnimationFrame(loop)};loop();return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* METEOR DODGE */
function dodge(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Drag, move the mouse or use arrow keys to dodge. Score = seconds survived.</p>';const c=st.firstChild,x=c.getContext('2d');let px=160,E=[],t=0,dead=0,raf;
const mv=e=>{const r=c.getBoundingClientRect();px=Math.max(12,Math.min(308,(e.clientX-r.left)*320/r.width))};c.onpointermove=mv;c.onpointerdown=mv;
const kd=e=>{if(e.key=='ArrowLeft')px=Math.max(12,px-22);if(e.key=='ArrowRight')px=Math.min(308,px+22)};addEventListener('keydown',kd);
const loop=()=>{if(!dead){t++;if(t%30==0)sc(t/30);if(t%Math.max(10,28-t/120|0)==0)E.push({x:R(320),y:-20,w:20+R(30),s:2.5+Math.random()*2+t/900});E.forEach(e=>e.y+=e.s);E=E.filter(e=>e.y<460);
if(E.some(e=>e.y+10>400&&e.y-10<420&&Math.abs(e.x-px)<e.w/2+10))dead=1}
x.fillStyle='#10111a';x.fillRect(0,0,320,440);x.fillStyle='#ff9f1c';E.forEach(e=>x.fillRect(e.x-e.w/2,e.y-10,e.w,20));x.fillStyle='#4cc9f0';x.fillRect(px-10,400,20,20);
if(dead){x.fillStyle='#fff';x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,220)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* NUMBER GUESS */
function numguess(st){const m=el('p','h','I picked a number from 1 to 100. You have 7 tries.'),i=el('input',''),b=el('button','b','Guess');i.type='number';i.style.textAlign='center';st.append(m,i,b);let s=1+R(100),tr=7,w=0;
const go=()=>{const v=+i.value;i.value='';if(!v)return;if(v==s){sc(++w);m.textContent='Correct! New number picked. Tries: 7';s=1+R(100);tr=7;return}tr--;if(tr<=0){m.textContent='Out of tries! It was '+s+'. New number picked.';s=1+R(100);tr=7;return}m.textContent=(v<s?'Higher':'Lower')+'. Tries left: '+tr};
b.onclick=go;i.onkeydown=e=>{if(e.key=='Enter')go()};return()=>{}}

/* CLICK SPEED */
function cps(st){const b=el('button','big','Tap to start'),h=el('p','h','10 seconds. Tap as fast as you can.');b.style.background='#6c4cff';st.append(b,h);let n=0,t=10,run=0,iv;
b.onclick=()=>{if(t<=0)return;if(!run){run=1;iv=setInterval(()=>{t--;h.textContent=t>0?'Time: '+t:'Done! '+n+' taps ('+(n/10).toFixed(1)+' per second). Tap restart to retry.';if(t<=0){clearInterval(iv);b.textContent='Finished'}},1000)}sc(++n);if(t>0)b.textContent=n};
return()=>clearInterval(iv)}

/* WORDLE-STYLE */
function wordle(st){const W=['apple','brave','crane','dream','eagle','flame','ghost','heart','input','joker','knife','lemon','magic','night','ocean','piano','queen','river','smile','tiger','uncle','vivid','water','young','zebra','plant','stone','cloud','bread','light'];
const g=el('div',''),i=el('input',''),m=el('p','h','Guess the 5-letter word. Press Enter.');g.style.cssText='display:grid;gap:5px';i.maxLength=5;i.autocapitalize='off';i.autocomplete='off';i.style.textAlign='center';st.append(g,i,m);let w,rows,pts=0,done=0;
const draw=()=>{g.innerHTML='';for(let r=0;r<6;r++){const row=el('div','');row.style.cssText='display:flex;gap:5px';for(let c=0;c<5;c++){const gs=rows[r],t=el('div','',gs?gs[c]:'');let bg='var(--card)',col='var(--tx)';if(gs){bg=gs[c]==w[c]?'#2fb344':w.includes(gs[c])?'#d9a400':'#6b6f85';col='#fff'}
t.style.cssText='width:46px;height:46px;display:flex;align-items:center;justify-content:center;font-weight:800;font-size:1.4rem;text-transform:uppercase;border-radius:8px;border:1px solid var(--bd);background:'+bg+';color:'+col;row.append(t)}g.append(row)}};
const nw=()=>{w=W[R(W.length)];rows=[];done=0;i.value='';draw()};
i.onkeydown=e=>{if(e.key!='Enter'||done)return;const v=i.value.trim().toLowerCase();if(!/^[a-z]{5}$/.test(v)){m.textContent='Enter 5 letters';return}rows.push(v);i.value='';draw();
if(v==w){done=1;pts+=7-rows.length;sc(pts);m.textContent='Correct! Next word…';setTimeout(nw,1500)}else if(rows.length==6){done=1;m.textContent='The word was '+w.toUpperCase()+'. Next word…';setTimeout(nw,2000)}else m.textContent='Guess '+(rows.length+1)+' of 6'};
nw();return()=>{}}

/* SLOTS */
function slots(st){const S=['🍒','🍋','🔔','⭐','7️⃣','🍉'];const r=el('div',''),m=el('p','h','Just for fun: play credits only. Each spin costs 10.'),b=el('button','b','Spin (10)');r.style.cssText='font-size:3.5rem;background:var(--card);padding:14px 20px;border-radius:16px;border:1px solid var(--bd)';
let cr=100,spin=0,iv;const rnd=()=>[S[R(6)],S[R(6)],S[R(6)]];r.textContent='🎰 🎰 🎰';
b.onclick=()=>{if(spin||cr<10)return;spin=1;cr-=10;let k=0;iv=setInterval(()=>{r.textContent=rnd().join(' ');if(++k>10){clearInterval(iv);const a=rnd();r.textContent=a.join(' ');const win=a[0]==a[1]&&a[1]==a[2]?100:(a[0]==a[1]||a[1]==a[2]||a[0]==a[2])?15:0;cr+=win;sc(cr);m.textContent=(win?'You won '+win+'! ':'No win. ')+'Credits: '+cr+(cr<10?'. Out of credits, tap restart':'');spin=0}},90)};
sc(cr);st.append(r,b,m);return()=>clearInterval(iv)}

/* ODD ONE OUT */
function odd(st){const h=el('p','h','Tap the square with a different shade. Time: 30'),g=el('div','bd');g.style.gap='6px';st.append(h,g);let n=0,t=30;
const nx=()=>{const d=Math.min(6,2+(n/3|0)),hu=R(360),df=Math.max(4,22-n),o=R(d*d);g.style.gridTemplateColumns='repeat('+d+',1fr)';g.innerHTML='';for(let i=0;i<d*d;i++){const k=el('button','');k.style.cssText='border:0;background:hsl('+hu+',65%,'+(i==o?50+df:50)+'%)';k.onclick=()=>{if(t<=0)return;if(i==o)sc(++n);nx()};g.append(k)}};
const iv=setInterval(()=>{if(t>0){t--;h.textContent=t?'Tap the square with a different shade. Time: '+t:'Time is up!'}},1000);nx();return()=>clearInterval(iv)}

/* TOWER OF HANOI */
function hanoi(st){const g=el('div',''),m=el('p','h','Move all disks to the last tower. Tap a tower to pick up, tap another to drop.');g.style.cssText='display:flex;gap:10px';st.append(g,m);let P=[[4,3,2,1],[],[]],sel=-1,mv=0;
const draw=()=>{g.innerHTML='';P.forEach((p,i)=>{const t=el('div','');t.style.cssText='width:min(28vw,110px);height:190px;display:flex;flex-direction:column-reverse;align-items:center;gap:3px;padding:6px;border-radius:12px;cursor:pointer;border:2px solid '+(sel==i?'var(--ac)':'var(--bd)')+';background:var(--card)';p.forEach(d=>{const k=el('div','');k.style.cssText='height:22px;border-radius:6px;width:'+(d*20+10)+'%;background:hsl('+(d*70)+',70%,55%)';t.append(k)});t.onclick=()=>tap(i);g.append(t)})};
const tap=i=>{if(sel<0){if(P[i].length)sel=i}else{if(sel!=i){const d=P[sel][P[sel].length-1],tp=P[i][P[i].length-1];if(!tp||d<tp){P[i].push(P[sel].pop());mv++;m.textContent='Moves: '+mv;if(P[2].length==4){m.textContent='Solved in '+mv+' moves! 🎉';sc(Math.max(10,100-(mv-15)*4))}}}sel=-1}draw()};draw();return()=>{}}

/* ROAD CROSS */
function roadx(st){st.innerHTML='<canvas width="320" height="400"></canvas><div class="pad"><i></i><button>▲</button><i></i><button>◀</button><button>▼</button><button>▶</button></div><p class="h">Arrow keys or the pad. Cross the road!</p>';const c=st.firstChild,x=c.getContext('2d');
let fc=4,fr=9,n=0,dead=0,raf,Ln=[];for(let r=1;r<=8;r++){const s=(1+Math.random()*1.4)*(R(2)?1:-1),X=[];for(let k=0;k<3;k++)X.push(k*110+R(40));Ln.push({s,X})}
const step=(dc,dr)=>{if(dead)return;fc=Math.max(0,Math.min(7,fc+dc));fr=Math.max(0,Math.min(9,fr+dr));if(fr==0){sc(++n);fr=9;fc=4;Ln.forEach(l=>l.s*=1.06)}};
const M=[[0,-1],[-1,0],[0,1],[1,0]];st.querySelectorAll('.pad button').forEach((b,i)=>b.onclick=()=>step(M[i][0],M[i][1]));
const kd=e=>{const k={ArrowUp:0,ArrowLeft:1,ArrowDown:2,ArrowRight:3}[e.key];if(k!=null){e.preventDefault();step(M[k][0],M[k][1])}};addEventListener('keydown',kd);
const loop=()=>{x.fillStyle='#3a9d4f';x.fillRect(0,0,320,400);x.fillStyle='#4a4d5e';x.fillRect(0,40,320,320);
Ln.forEach((l,i)=>{const y=(i+1)*40;l.X=l.X.map(a=>{if(!dead)a+=l.s;return a<-60?320:a>320?-60:a});l.X.forEach(a=>{x.fillStyle=i%2?'#e5484d':'#ffd23f';x.fillRect(a,y+6,55,28);if(!dead&&fr==i+1&&fc*40+32>a&&fc*40+8<a+55)dead=1})});
x.font='30px sans-serif';x.textAlign='center';x.fillText('🐸',fc*40+20,fr*40+30);if(dead){x.fillStyle='#fff';x.font='bold 30px sans-serif';x.fillText('Game over',160,200)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* NUMBER MEMORY */
function nummem(st){const d=el('div',''),i=el('input',''),b=el('button','b','Submit'),m=el('p','h','Memorize the number!');d.style.cssText='font-size:2.6rem;font-weight:800;letter-spacing:.15em;height:60px';i.type='tel';i.style.textAlign='center';i.disabled=1;st.append(d,i,b,m);let len=3,num='',tm,over=0;
const nx=()=>{num='';for(let k=0;k<len;k++)num+=R(10);d.textContent=num;i.value='';i.disabled=1;m.textContent='Memorize it!';tm=setTimeout(()=>{d.textContent='?';i.disabled=0;i.focus();m.textContent='Type the number you saw'},800+len*500)};
const go=()=>{if(i.disabled||over)return;if(i.value.trim()==num){sc(len);len++;m.textContent='Correct! Next…';i.disabled=1;tm=setTimeout(nx,800)}else{over=1;d.textContent=num;m.textContent='Wrong. It was '+num+'. Tap restart to try again'}};
b.onclick=go;i.onkeydown=e=>{if(e.key=='Enter')go()};nx();return()=>clearTimeout(tm)}

/* SKY HOP */
function sky(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Drag, move the mouse or use arrow keys. Bounce up the platforms!</p>';const c=st.firstChild,x=c.getContext('2d');
let px=160,py=400,vy=-11,h=0,dead=0,raf,P=[{x:130,y:420}];for(let i=1;i<9;i++)P.push({x:R(260),y:420-i*52});
const mv=e=>{const r=c.getBoundingClientRect();px=(e.clientX-r.left)*320/r.width};c.onpointermove=mv;c.onpointerdown=mv;
const kd=e=>{if(e.key=='ArrowLeft')px-=20;if(e.key=='ArrowRight')px+=20};addEventListener('keydown',kd);
const loop=()=>{if(!dead){vy+=.4;py+=vy;if(px<0)px=320;if(px>320)px=0;
if(vy>0)P.forEach(p=>{if(px>p.x-10&&px<p.x+70&&py>=p.y-4&&py-vy<=p.y)vy=-11});
if(py<200){const d=200-py;py=200;P.forEach(p=>p.y+=d);h+=d;sc(h/10|0)}
P=P.filter(p=>p.y<450);while(P.length<9)P.push({x:R(260),y:Math.min(...P.map(p=>p.y))-(45+R(35))});if(py>460)dead=1}
x.fillStyle='#8fd3ff';x.fillRect(0,0,320,440);x.fillStyle='#3ec46d';P.forEach(p=>x.fillRect(p.x,p.y,60,8));x.fillStyle='#ffd23f';x.beginPath();x.arc(px,py-10,10,0,7);x.fill();
if(dead){x.fillStyle='#000';x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,220)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* MAZE */
function maze(st){st.innerHTML='<canvas width="300" height="300"></canvas><div class="pad"><i></i><button>▲</button><i></i><button>◀</button><button>▼</button><button>▶</button></div><p class="h">Reach the green square. Arrow keys, WASD or the pad.</p>';const c=st.firstChild,x=c.getContext('2d');let m,px,py,n=0;
const gen=()=>{m=Array.from({length:15},()=>Array(15).fill(1));const S=[[1,1]];m[1][1]=0;px=1;py=1;while(S.length){const[cx,cy]=S[S.length-1];const nb=[[2,0],[-2,0],[0,2],[0,-2]].filter(([dx,dy])=>m[cy+dy]&&m[cy+dy][cx+dx]===1).sort(()=>Math.random()-.5);if(!nb.length){S.pop();continue}const[dx,dy]=nb[0];m[cy+dy/2][cx+dx/2]=0;m[cy+dy][cx+dx]=0;S.push([cx+dx,cy+dy])}};
const draw=()=>{x.fillStyle='#2c2f45';x.fillRect(0,0,300,300);x.fillStyle='#10111a';m.forEach((r,j)=>r.forEach((v,i)=>{if(!v)x.fillRect(i*20,j*20,20,20)}));x.fillStyle='#2fb344';x.fillRect(13*20+3,13*20+3,14,14);x.fillStyle='#ffd23f';x.beginPath();x.arc(px*20+10,py*20+10,7,0,7);x.fill()};
const go=(dx,dy)=>{if(m[py+dy][px+dx]===0){px+=dx;py+=dy;if(px==13&&py==13){sc(++n);gen()}draw()}};
const M=[[0,-1],[-1,0],[0,1],[1,0]];st.querySelectorAll('.pad button').forEach((b,i)=>b.onclick=()=>go(M[i][0],M[i][1]));
const kd=e=>{const k={ArrowUp:0,w:0,ArrowLeft:1,a:1,ArrowDown:2,s:2,ArrowRight:3,d:3}[e.key];if(k!=null){e.preventDefault();go(M[k][0],M[k][1])}};addEventListener('keydown',kd);
gen();draw();return()=>removeEventListener('keydown',kd)}

/* PIANO TILES */
function tiles(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Tap the black tiles from the bottom up. Keys: D F J K</p>';const c=st.firstChild,x=c.getContext('2d');
let rows=[],n=0,dead=0,raf;for(let i=0;i<6;i++)rows.push({c:R(4),y:250-i*110});
const tap=col=>{if(dead)return;const r=rows.find(q=>!q.h);if(r&&col==r.c&&r.y+110>0){r.h=1;sc(++n)}else dead=1};
c.onpointerdown=e=>{const b=c.getBoundingClientRect();tap(Math.floor((e.clientX-b.left)*4/b.width))};
const kd=e=>{const k='dfjk'.indexOf(e.key);if(k>=0)tap(k)};addEventListener('keydown',kd);
const loop=()=>{if(!dead){const sp=2+n*.06;rows.forEach(r=>r.y+=sp);const f=rows.find(q=>!q.h);if(f&&f.y>440)dead=1;rows=rows.filter(r=>!(r.h&&r.y>440));while(rows[rows.length-1].y>-110)rows.push({c:R(4),y:rows[rows.length-1].y-110})}
x.fillStyle='#fff';x.fillRect(0,0,320,440);x.fillStyle='#10111a';rows.forEach(r=>{x.fillStyle=r.h?'#9a9eb8':'#10111a';x.fillRect(r.c*80+2,r.y+2,76,106)});x.strokeStyle='#ccc';for(let i=1;i<4;i++){x.beginPath();x.moveTo(i*80,0);x.lineTo(i*80,440);x.stroke()}
if(dead){x.fillStyle='#e5484d';x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,220)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* COLOR FLOOD */
function flood(st){const C=['#e5484d','#2fb344','#4c7dff','#ffd23f','#b16cff','#ff9f1c'];const g=el('div',''),pal=el('div',''),m=el('p','h','');g.style.cssText='display:grid;grid-template-columns:repeat(10,1fr);width:min(92vw,320px);gap:1px';pal.style.cssText='display:flex;gap:8px';st.append(g,pal,m);
let b=Array.from({length:100},()=>R(6)),mv=0,max=22,over=0;
const draw=()=>{g.innerHTML='';b.forEach(v=>{const k=el('div','');k.style.cssText='aspect-ratio:1;background:'+C[v];g.append(k)});m.textContent='Fill the board with one color. Moves: '+mv+' / '+max};
const fill=c=>{const o=b[0];if(o==c)return;const S=[0],seen=new Set([0]);while(S.length){const i=S.pop();b[i]=c;[[1,0],[-1,0],[0,1],[0,-1]].forEach(([dx,dy])=>{const xx=i%10+dx,yy=(i/10|0)+dy,j=yy*10+xx;if(xx>=0&&xx<10&&yy>=0&&yy<10&&!seen.has(j)&&b[j]==o){seen.add(j);S.push(j)}})}};
C.forEach((c,i)=>{const k=el('button','');k.style.cssText='width:42px;height:42px;border-radius:50%;border:0;background:'+c;k.onclick=()=>{if(over)return;fill(i);mv++;draw();if(b.every(v=>v==b[0])){over=1;m.textContent='Flooded in '+mv+' moves! 🎉';sc((max-mv+1)*10)}else if(mv>=max){over=1;m.textContent='Out of moves. Tap restart'}};pal.append(k)});draw();return()=>{}}

/* CODE BREAKER */
function mastermind(st){const C=['🔴','🟢','🔵','🟡','🟣','🟠'];const hist=el('div',''),cur=el('div',''),pal=el('div',''),act=el('div',''),m=el('p','h','Crack the 4-color code in 8 tries. ● right spot, ○ right color wrong spot.');
[pal,act].forEach(e=>e.style.cssText='display:flex;gap:8px;justify-content:center');hist.style.cssText='display:flex;flex-direction:column;gap:4px;font-size:1.4rem;min-height:40px;text-align:center';cur.style.fontSize='2rem';st.append(hist,cur,pal,act,m);
let code,guess=[],rows=0,pts=0;const nw=()=>{code=[R(6),R(6),R(6),R(6)];guess=[];rows=0;hist.innerHTML='';show()};const show=()=>{cur.textContent=guess.map(i=>C[i]).join('')+'⚪'.repeat(4-guess.length)};
C.forEach((c,i)=>{const k=el('button','b g',c);k.onclick=()=>{if(guess.length<4){guess.push(i);show()}};pal.append(k)});
const ck=el('button','b','Check'),cl=el('button','b g','Clear');cl.onclick=()=>{guess=[];show()};
ck.onclick=()=>{if(guess.length<4)return;let ex=0,cm=0;for(let i=0;i<4;i++)if(guess[i]==code[i])ex++;for(let k=0;k<6;k++)cm+=Math.min(guess.filter(v=>v==k).length,code.filter(v=>v==k).length);
hist.append(el('div','',guess.map(i=>C[i]).join('')+'  '+'●'.repeat(ex)+'○'.repeat(cm-ex)));rows++;
if(ex==4){pts+=(9-rows)*10;sc(pts);m.textContent='Cracked it! New code ready.';nw()}else if(rows>=8){m.textContent='Out of tries! The code was '+code.map(i=>C[i]).join('');nw()}else guess=[];show()};
act.append(ck,cl);nw();return()=>{}}

/* EMOJI HUNT */
function hunt(st){const P=[['🙂','🙃'],['😀','😃'],['🐶','🐱'],['🍎','🍊'],['🌕','🌝'],['😠','😡'],['🐻','🐼'],['⭐','🌟']];
const h=el('p','h','Find the different emoji. Time: 30'),g=el('div','bd');g.style.gap='4px';st.append(h,g);let n=0,t=30;
const nx=()=>{const d=Math.min(7,4+(n/4|0)),p=P[R(P.length)],[a,b]=R(2)?p:[p[1],p[0]],o=R(d*d);g.style.gridTemplateColumns='repeat('+d+',1fr)';g.innerHTML='';for(let i=0;i<d*d;i++){const k=el('button','',i==o?b:a);k.style.cssText='padding:0;font-size:1.4rem';k.onclick=()=>{if(t<=0)return;if(i==o)sc(++n);nx()};g.append(k)}};
const iv=setInterval(()=>{if(t>0){t--;h.textContent=t?'Find the different emoji. Time: '+t:'Time is up!'}},1000);nx();return()=>clearInterval(iv)}

/* PIG DICE */
function pig(st){const DI=['⚀','⚁','⚂','⚃','⚄','⚅'];const d=el('div','','🎲'),i=el('p','h',''),b=el('div',''),rb=el('button','b','Roll'),hb=el('button','b g','Hold');d.style.fontSize='4rem';b.style.cssText='display:flex;gap:10px';b.append(rb,hb);st.append(d,i,b);
let ps=0,bs=0,tp=0,w=0,busy=0;const show=m=>{i.textContent='First to 50. You '+ps+' · Bot '+bs+' · Turn points '+tp+(m?' — '+m:'')};
const win=who=>{if(who=='p')sc(++w);ps=bs=tp=0;busy=0;show(who=='p'?'You win! New game':'Bot wins. New game')};
const bot=()=>{busy=1;tp=0;const step=()=>{const r=1+R(6);d.textContent=DI[r-1];if(r==1){tp=0;busy=0;show('Bot rolled a 1. Your turn');return}tp+=r;if(tp>=15||bs+tp>=50){bs+=tp;tp=0;if(bs>=50)return win('b');busy=0;show('Bot holds. Your turn');return}show('Bot rolling…');setTimeout(step,600)};show('Bot turn');setTimeout(step,600)};
rb.onclick=()=>{if(busy)return;const r=1+R(6);d.textContent=DI[r-1];if(r==1){tp=0;bot()}else{tp+=r;show()}};
hb.onclick=()=>{if(busy||!tp)return;ps+=tp;tp=0;if(ps>=50)return win('p');bot()};show('Roll to start');return()=>{}}

/* FRUIT SLICE */
function slice(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Swipe across the fruit. Avoid the bombs!</p>';const c=st.firstChild,x=c.getContext('2d');let F=[],t=0,n=0,lives=3,dead=0,dn=0,raf;
const hit=e=>{if(dead)return;const r=c.getBoundingClientRect(),px=(e.clientX-r.left)*320/r.width,py=(e.clientY-r.top)*440/r.height;F.forEach(f=>{if(!f.s&&Math.hypot(f.x-px,py-f.y)<30){f.s=1;if(f.b)dead=1;else sc(++n)}})};
c.onpointerdown=e=>{dn=1;hit(e)};c.onpointermove=e=>{if(dn)hit(e)};c.onpointerup=c.onpointerleave=()=>dn=0;
const loop=()=>{if(!dead){t++;if(t%Math.max(25,45-n)==0){const px=40+R(240);F.push({x:px,y:460,vx:(160-px)/70+Math.random()-.5,vy:-(10+Math.random()*3),b:Math.random()<.15,e:['🍉','🍊','🍎','🍍','🥝'][R(5)]})}
F.forEach(f=>{f.vy+=.22;f.x+=f.vx;f.y+=f.vy;if(f.y>470&&f.vy>0){if(!f.b&&!f.s)lives--;f.s=1}});F=F.filter(f=>!(f.s&&(f.y>470||!f.b)));if(lives<=0)dead=1}
x.fillStyle='#1d1f2e';x.fillRect(0,0,320,440);x.font='36px sans-serif';x.textAlign='center';F.forEach(f=>x.fillText(f.b?'💣':f.e,f.x,f.y));x.font='14px sans-serif';x.fillStyle='#fff';x.textAlign='left';x.fillText('Lives: '+lives,8,18);
if(dead){x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,220)}raf=requestAnimationFrame(loop)};loop();return()=>cancelAnimationFrame(raf)}

/* CHIMP MEMORY */
function chimp(st){const g=el('div','bd'),m=el('p','h','Tap the numbers in order. After the first tap they hide!');g.style.cssText='grid-template-columns:repeat(5,1fr);gap:6px';st.append(g,m);let N=4,nxt=1,over=0,hid=0,pos=[];
const draw=()=>{g.innerHTML='';for(let i=0;i<30;i++){const v=pos.indexOf(i)+1,k=el('button','',v&&v>=nxt&&!hid?v:'');k.style.cssText='font-size:1.2rem;font-weight:700;padding:0'+(v&&v>=nxt?'':';visibility:hidden');
k.onclick=()=>{if(over||!v)return;if(v!=nxt){over=1;hid=0;m.textContent='Wrong! You reached level '+(N-4)+'. Tap restart';draw();return}hid=1;nxt++;if(nxt>N){sc(N);N++;m.textContent='Next level: '+N+' numbers';setTimeout(lvl,600)}else draw()};g.append(k)}};
const lvl=()=>{pos=[...Array(30).keys()].sort(()=>Math.random()-.5).slice(0,N);nxt=1;hid=0;draw()};lvl();return()=>{}}

/* FIVE IN A ROW */
function gomoku(st){const g=el('div','bd'),m=el('p','h','Get 5 in a row before the bot does. You are ⚫');g.style.cssText='grid-template-columns:repeat(9,1fr);gap:2px;width:min(94vw,360px)';st.append(g,m);let b=Array(81).fill(0),over=0,w=0;
const D=[[1,0],[0,1],[1,1],[1,-1]];
const cnt=(i,p,dx,dy)=>{let c=1,o=0;for(const s of[1,-1]){let x=i%9+dx*s,y=(i/9|0)+dy*s;while(x>=0&&x<9&&y>=0&&y<9&&b[y*9+x]==p){c++;x+=dx*s;y+=dy*s}if(x>=0&&x<9&&y>=0&&y<9&&!b[y*9+x])o++}return[c,o]};
const won=(i,p)=>D.some(([dx,dy])=>cnt(i,p,dx,dy)[0]>=5);
const val=(i,p)=>D.reduce((t,[dx,dy])=>{const[c,o]=cnt(i,p,dx,dy);return t+Math.pow(10,Math.min(c,5))*(o+1)},0);
const draw=()=>{g.innerHTML='';b.forEach((v,i)=>{const k=el('button','',v==1?'⚫':v==2?'⚪':'');k.style.cssText='padding:0;font-size:1.1rem;background:#d9b87a;border:1px solid #b8955a';k.onclick=()=>tap(i);g.append(k)})};
const tap=i=>{if(over||b[i])return;b[i]=1;if(won(i,1)){over=1;sc(++w);m.textContent='You win! Tap restart';return draw()}
let best=-1,pk=-1;for(let j=0;j<81;j++)if(!b[j]){const v=val(j,2)*1.1+val(j,1)+Math.random()*5-Math.abs(j%9-4)-Math.abs((j/9|0)-4);if(v>best){best=v;pk=j}}
if(pk>=0){b[pk]=2;if(won(pk,2)){over=1;m.textContent='Bot wins. Tap restart'}}draw()};draw();return()=>{}}

/* TAP DUEL (2 PLAYERS) */
function duel(st){const m=el('p','h','Two players! Sit opposite and tap your button faster than your friend.'),a=el('button','big','Player 2'),b=el('button','big','Player 1'),bar=el('div',''),mk=el('div','');
a.style.cssText+=';height:110px;background:#e5484d;transform:rotate(180deg)';b.style.cssText+=';height:110px;background:#2fb344';bar.style.cssText='position:relative;width:min(92vw,340px);height:18px;background:var(--bd);border-radius:9px';mk.style.cssText='position:absolute;top:-4px;width:26px;height:26px;border-radius:50%;background:var(--ac);transform:translateX(-50%);left:50%';bar.append(mk);st.append(a,bar,b,m);
let p=50,r=0,lock=0;const tap=d=>{if(lock)return;p+=d*5;mk.style.left=p+'%';if(p>=100||p<=0){lock=1;m.textContent=(p>=100?'Player 1':'Player 2')+' wins! Next round…';sc(++r);setTimeout(()=>{p=50;mk.style.left='50%';lock=0;m.textContent='Go!'},1500)}};
a.onpointerdown=()=>tap(-1);b.onpointerdown=()=>tap(1);return()=>{}}

/* GRAVITY FLIP */
function gflip(st){st.innerHTML='<canvas width="400" height="200"></canvas><p class="h">Tap, click or press Space to flip gravity</p>';const c=st.firstChild,x=c.getContext('2d');let ty=160,py=160,O=[],t=0,nx=40,n=0,dead=0,raf;
const flip=()=>{if(!dead)ty=ty==160?20:160};c.onpointerdown=flip;const kd=e=>{if(e.code=='Space'||e.key=='ArrowUp'){e.preventDefault();flip()}};addEventListener('keydown',kd);
const loop=()=>{if(!dead){t++;py+=Math.sign(ty-py)*Math.min(9,Math.abs(ty-py));if(t>=nx){O.push({x:400,s:R(2)?1:-1});nx=t+45+R(45)}const sp=4+n*.06;
O.forEach(o=>{o.x-=sp;if(!o.p&&o.x+16<50){o.p=1;sc(++n)}const oy=o.s==1?150:20;if(o.x<70&&o.x+16>50&&py<oy+30&&py+20>oy)dead=1});O=O.filter(o=>o.x>-20)}
x.fillStyle='#1d1f2e';x.fillRect(0,0,400,200);x.fillStyle='#9a9eb8';x.fillRect(0,180,400,2);x.fillRect(0,18,400,2);x.fillStyle='#e5484d';O.forEach(o=>x.fillRect(o.x,o.s==1?150:20,16,30));x.fillStyle='#6c4cff';x.fillRect(50,py,20,20);
if(dead){x.fillStyle='#fff';x.font='bold 26px sans-serif';x.textAlign='center';x.fillText('Game over',200,105)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* MINI SUDOKU */
function sudoku4(st){const g=el('div','bd'),m=el('p','h','Each row, column and 2×2 box needs 1–4. Tap a cell to cycle numbers.');g.style.cssText='grid-template-columns:repeat(4,1fr);gap:3px;width:min(80vw,280px)';st.append(g,m);let cur,fix,w=0;
const GR=[];for(let i=0;i<4;i++){GR.push([0,1,2,3].map(j=>i*4+j));GR.push([0,1,2,3].map(j=>j*4+i))}GR.push([0,1,4,5],[2,3,6,7],[8,9,12,13],[10,11,14,15]);
const ok=()=>GR.every(q=>new Set(q.map(i=>cur[i])).size==4&&!q.some(i=>!cur[i]));
const draw=()=>{g.innerHTML='';cur.forEach((v,i)=>{const k=el('button','',v||'');k.style.cssText='font-size:1.8rem;font-weight:700;padding:0'+(fix[i]?';background:var(--bd)':'');k.onclick=()=>{if(fix[i])return;cur[i]=(cur[i]+1)%5;draw();if(ok()){sc(++w);m.textContent='Solved! New puzzle…';setTimeout(nw,1200)}};g.append(k)})};
const nw=()=>{const pm=[1,2,3,4].sort(()=>Math.random()-.5);let s=[[1,2,3,4],[3,4,1,2],[2,1,4,3],[4,3,2,1]].map(r=>r.map(v=>pm[v-1]));if(R(2))s=[s[1],s[0],s[2],s[3]];if(R(2))s=[s[0],s[1],s[3],s[2]];if(R(2))s=s.map(r=>[r[1],r[0],r[2],r[3]]);if(R(2))s=s.map(r=>[r[0],r[1],r[3],r[2]]);
const sol=s.flat();fix=sol.map(()=>1);for(let k=0;k<8;k++)fix[R(16)]=0;cur=sol.map((v,i)=>fix[i]?v:0);m.textContent='Each row, column and 2×2 box needs 1–4. Tap a cell to cycle numbers.';draw()};nw();return()=>{}}

/* PERFECT TIMING */
function timing(st){const bar=el('div',''),zone=el('div',''),mid=el('div',''),mk=el('div',''),m=el('p','h','Tap Stop when the marker is in the green zone. Closer to the middle scores more.'),b=el('button','b','Stop!');
bar.style.cssText='position:relative;width:min(92vw,340px);height:44px;background:var(--card);border:1px solid var(--bd);border-radius:10px;overflow:hidden';zone.style.cssText='position:absolute;left:38%;width:24%;top:0;bottom:0;background:#2fb34455';mid.style.cssText='position:absolute;left:48.5%;width:3%;top:0;bottom:0;background:#2fb344';mk.style.cssText='position:absolute;top:0;bottom:0;width:4px;background:var(--ac2)';bar.append(zone,mid,mk);st.append(bar,b,m);
let p=0,d=1,sp=1.2,pts=0,over=0,raf;const loop=()=>{if(!over){p+=d*sp;if(p>100){p=100;d=-1}if(p<0){p=0;d=1}}mk.style.left=p+'%';raf=requestAnimationFrame(loop)};loop();
const stop=()=>{if(over)return;const dist=Math.abs(p-50);if(dist>12){over=1;m.textContent='Missed! Score '+pts+'. Tap restart';return}const g=dist<3?3:dist<7?2:1;pts+=g;sc(pts);sp*=1.06;m.textContent=g==3?'Perfect! +3':g==2?'Great! +2':'Good! +1'};
b.onclick=stop;const kd=e=>{if(e.code=='Space'){e.preventDefault();stop()}};addEventListener('keydown',kd);return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* SINK THE FLEET */
function fleet(st){const g=el('div','bd'),m=el('p','h','');g.style.cssText='grid-template-columns:repeat(7,1fr);gap:3px;width:min(92vw,340px)';st.append(g,m);let sh,shot,left,hits,pts=0,over=0;
const draw=()=>{g.innerHTML='';sh.forEach((v,i)=>{const k=el('button','',shot[i]?(v?'💥':'💧'):'');k.style.cssText='padding:0;font-size:1.3rem;background:'+(shot[i]?'var(--bd)':'var(--card)');k.onclick=()=>fire(i);g.append(k)});m.textContent='Find the 3 hidden ships (3+2+2 squares). Shots left: '+left};
const nw=()=>{sh=Array(49).fill(0);shot=Array(49).fill(0);left=22;hits=0;over=0;for(const L of[3,2,2]){for(;;){const h=R(2),xx=R(h?7-L+1:7),yy=R(h?7:7-L+1),c=[...Array(L).keys()].map(i=>(yy+(h?0:i))*7+xx+(h?i:0));if(c.every(i=>!sh[i])){c.forEach(i=>sh[i]=1);break}}}draw()};
const fire=i=>{if(over||shot[i])return;shot[i]=1;left--;if(sh[i])hits++;draw();if(hits==7){over=1;pts+=left+10;sc(pts);m.textContent='Fleet sunk! +'+(left+10)+'. New fleet…';setTimeout(nw,1500)}else if(left<=0){over=1;sh.forEach((v,j)=>{if(v)shot[j]=1});draw();m.textContent='Out of shots! Tap restart'}};
nw();return()=>{}}

/* MOON LANDER */
function lander(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Move to steer, hold to fire thrusters (or Space). Land softly on the pad!</p>';const c=st.firstChild,x=c.getContext('2d');let px=160,py=40,vy=0,fuel=100,thr=0,n=0,dead=0,pad=40+R(200),raf;
const mv=e=>{const r=c.getBoundingClientRect();px=Math.max(12,Math.min(308,(e.clientX-r.left)*320/r.width))};c.onpointermove=mv;c.onpointerdown=e=>{mv(e);thr=1};c.onpointerup=c.onpointerleave=()=>thr=0;
const kd=e=>{if(e.code=='Space'||e.key=='ArrowUp'){e.preventDefault();thr=1}if(e.key=='ArrowLeft')px=Math.max(12,px-14);if(e.key=='ArrowRight')px=Math.min(308,px+14)},ku=e=>{if(e.code=='Space'||e.key=='ArrowUp')thr=0};addEventListener('keydown',kd);addEventListener('keyup',ku);
const loop=()=>{if(!dead){vy+=.05;if(thr&&fuel>0){vy-=.13;fuel-=.35}py+=vy;if(py>=400){if(vy<=2.2&&px>=pad&&px<=pad+70){sc(++n);py=40;vy=0;fuel=Math.min(100,fuel+40);pad=20+R(230)}else dead=1}}
x.fillStyle='#10111a';x.fillRect(0,0,320,440);x.fillStyle='#6b6f85';x.fillRect(0,408,320,32);x.fillStyle='#2fb344';x.fillRect(pad,404,70,6);
x.fillStyle='#fff';x.beginPath();x.moveTo(px,Math.min(py,400)-20);x.lineTo(px-10,Math.min(py,400));x.lineTo(px+10,Math.min(py,400));x.fill();if(thr&&fuel>0&&!dead){x.fillStyle='#ff9f1c';x.fillRect(px-4,py,8,10)}
x.font='14px sans-serif';x.textAlign='left';x.fillStyle=vy<=2.2?'#2fb344':'#e5484d';x.fillText('Fuel '+Math.max(0,fuel|0)+'   Speed '+vy.toFixed(1),8,18);
if(dead){x.fillStyle='#fff';x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Crashed!',160,220)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd);removeEventListener('keyup',ku)}}

/* GEOGRAPHY QUIZ */
const mkQuiz=Q=>st=>{Q=[...Q].sort(()=>Math.random()-.5).slice(0,10);let i=0,n=0;const q=el('h3',''),o=el('div','bd'),m=el('p','h','');o.style.gap='10px';st.append(m,q,o);
const show=()=>{if(i>=10){q.textContent='Finished! '+n+'/10 correct';o.innerHTML='';m.textContent='Tap restart for new questions';return}m.textContent='Question '+(i+1)+' of 10';q.textContent=Q[i][0];o.innerHTML='';
Q[i][1].forEach((t,j)=>{const k=el('button','b g',t);k.style.aspectRatio='auto';k.style.fontSize='1rem';k.onclick=()=>{const ok=j==Q[i][2];if(ok){n++;sc(n*10)}k.style.background=ok?'#2fb344':'#e5484d';k.style.color='#fff';o.querySelectorAll('button').forEach(z=>z.disabled=1);i++;setTimeout(show,800)};o.append(k)})};show();return()=>{}};
const geo=mkQuiz([['Capital of France?',['Lyon','Paris','Nice','Marseille'],1],['Capital of Japan?',['Osaka','Kyoto','Tokyo','Nagoya'],2],['Capital of Canada?',['Toronto','Ottawa','Vancouver','Montreal'],1],['Capital of Brazil?',['Rio de Janeiro','São Paulo','Brasília','Salvador'],2],['Capital of Egypt?',['Alexandria','Cairo','Luxor','Giza'],1],['Capital of Saudi Arabia?',['Jeddah','Mecca','Riyadh','Dammam'],2],['Highest mountain above sea level?',['K2','Mount Everest','Kilimanjaro','Mont Blanc'],1],['Largest country by area?',['Canada','China','Russia','USA'],2],['Largest hot desert?',['Gobi','Sahara','Kalahari','Arabian'],1],['Capital of Spain?',['Barcelona','Madrid','Seville','Valencia'],1],['Capital of Turkey?',['Istanbul','Izmir','Ankara','Bursa'],2],['Capital of Italy?',['Milan','Rome','Naples','Venice'],1],['Capital of Thailand?',['Phuket','Bangkok','Chiang Mai','Hanoi'],1],['Which continent is Kenya in?',['Asia','Africa','South America','Europe'],1],['Capital of Argentina?',['Buenos Aires','Santiago','Lima','Bogotá'],0]]);

/* CANNON SHOT */
function cannon(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Drag back from the cannon (bottom-left) and release to fire. 5 misses and it is over.</p>';const c=st.firstChild,x=c.getContext('2d');
let tg={x:180+R(120),y:120+R(240)},ball=null,aim=null,lives=5,n=0,dead=0,raf;const pt=e=>{const r=c.getBoundingClientRect();return{x:(e.clientX-r.left)*320/r.width,y:(e.clientY-r.top)*440/r.height}};
c.onpointerdown=e=>{if(!ball&&!dead)aim=pt(e)};c.onpointermove=e=>{if(aim)aim=pt(e)};
c.onpointerup=()=>{if(aim){let vx=(30-aim.x)*.12,vy=(400-aim.y)*.12;const s=Math.hypot(vx,vy);if(s>15){vx*=15/s;vy*=15/s}if(s>1)ball={x:30,y:400,vx,vy};aim=null}};
const loop=()=>{if(ball){ball.vy+=.25;ball.x+=ball.vx;ball.y+=ball.vy;if(Math.hypot(ball.x-tg.x,ball.y-tg.y)<22){sc(++n);ball=null;tg={x:180+R(120),y:120+R(240)}}else if(ball.y>450||ball.x>340||ball.x<-20){ball=null;if(--lives<=0)dead=1}}
x.fillStyle='#8fd3ff';x.fillRect(0,0,320,440);x.fillStyle='#3ec46d';x.fillRect(0,410,320,30);x.fillStyle='#333';x.beginPath();x.arc(30,400,14,0,7);x.fill();x.font='36px sans-serif';x.textAlign='center';x.fillText('🎯',tg.x,tg.y+12);
if(aim){x.strokeStyle='#e5484d';x.lineWidth=3;x.beginPath();x.moveTo(30,400);x.lineTo(30-(aim.x-30),400-(aim.y-400));x.stroke()}if(ball){x.fillStyle='#222';x.beginPath();x.arc(ball.x,ball.y,6,0,7);x.fill()}
x.fillStyle='#000';x.font='14px sans-serif';x.textAlign='left';x.fillText('Lives: '+lives,8,18);if(dead){x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,220)}raf=requestAnimationFrame(loop)};loop();return()=>cancelAnimationFrame(raf)}

/* CUP SHUFFLE */
function cups(st){const box=el('div',''),m=el('p','h','Watch the ball…');box.style.cssText='position:relative;width:300px;max-width:100%;height:130px';st.append(box,m);let slot=[0,1,2],b=R(3),C=[],lock=1,n=0,over=0,gone=0;
const lift=(i,on)=>{C[i].u.style.transform=on?'translateY(-40px)':'';C[i].o.textContent=on&&i==b?'⚽':''};const pos=()=>C.forEach((q,i)=>q.e.style.left=slot[i]*100+'px');
for(let i=0;i<3;i++){const e=el('div','','<div class="u" style="font-size:4rem;transition:transform .3s;position:relative;z-index:2">🥤</div><div class="o" style="font-size:2rem;margin-top:-20px"></div>');e.style.cssText='position:absolute;top:30px;width:100px;text-align:center;cursor:pointer;transition:left .3s';e.onclick=()=>pick(i);box.append(e);C.push({e,u:e.children[0],o:e.children[1]})}pos();
const wait=(f,ms)=>setTimeout(()=>{if(!gone)f()},ms);
const round=()=>{lock=1;m.textContent='Watch the ball…';lift(b,1);wait(()=>{lift(b,0);const N=Math.min(14,5+n*2);for(let k=0;k<N;k++)wait(()=>{const i=R(3);let j;do j=R(3);while(j==i);[slot[i],slot[j]]=[slot[j],slot[i]];pos()},500+k*420);wait(()=>{lock=0;m.textContent='Which cup has the ball?'},500+N*420+300)},1100)};
const pick=i=>{if(lock||over)return;lock=1;lift(i,1);if(i==b){sc(++n);m.textContent='Correct!';wait(()=>{lift(i,0);b=R(3);round()},1000)}else{over=1;lift(b,1);m.textContent='Wrong! Tap restart to try again'}};
round();return()=>{gone=1}}

/* BUG SMASH */
function bugs(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Tap the ants before they reach the cake!</p>';const c=st.firstChild,x=c.getContext('2d');let B=[],t=0,n=0,lives=5,raf;
c.onpointerdown=e=>{const r=c.getBoundingClientRect(),px=(e.clientX-r.left)*320/r.width,py=(e.clientY-r.top)*440/r.height;for(let i=B.length-1;i>=0;i--)if(Math.hypot(B[i].x-px,B[i].y-py)<26){B.splice(i,1);sc(++n);break}};
const loop=()=>{if(lives>0){t++;if(t%Math.max(18,48-n)==0){const a=Math.random()*6.283,s=.8+n*.02+Math.random()*.5;B.push({x:160+Math.cos(a)*250,y:220+Math.sin(a)*250,vx:-Math.cos(a)*s,vy:-Math.sin(a)*s})}
B=B.filter(b=>{b.x+=b.vx;b.y+=b.vy;if(Math.hypot(b.x-160,b.y-220)<24){lives--;return false}return true})}
x.fillStyle='#f2e3c0';x.fillRect(0,0,320,440);x.font='40px sans-serif';x.textAlign='center';x.fillText('🍰',160,234);x.font='26px sans-serif';B.forEach(b=>x.fillText('🐜',b.x,b.y+9));x.fillStyle='#000';x.font='14px sans-serif';x.textAlign='left';x.fillText('Lives: '+lives,8,18);
if(lives<=0){x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,120)}raf=requestAnimationFrame(loop)};loop();return()=>cancelAnimationFrame(raf)}

/* BLOCK POP (SameGame) */
function same(st){const C=['#e5484d','#2fb344','#4c7dff','#ffd23f'],W=8,H=9;const g=el('div','bd'),m=el('p','h','Tap groups of 2+ same-colored blocks. Bigger groups score more.');g.style.cssText='grid-template-columns:repeat(8,1fr);gap:2px;width:min(94vw,340px)';st.append(g,m);
let b=Array.from({length:W*H},()=>R(4)),pts=0;
const grp=i=>{const v=b[i];if(v<0)return[];const S=[i],seen=new Set([i]);while(S.length){const p=S.pop(),px=p%W,py=p/W|0;[[1,0],[-1,0],[0,1],[0,-1]].forEach(([dx,dy])=>{const xx=px+dx,yy=py+dy,j=yy*W+xx;if(xx>=0&&xx<W&&yy>=0&&yy<H&&!seen.has(j)&&b[j]==v){seen.add(j);S.push(j)}})}return[...seen]};
const draw=()=>{g.innerHTML='';b.forEach((v,i)=>{const k=el('button','');k.style.cssText='padding:0;border:0;background:'+(v<0?'transparent':C[v]);k.onclick=()=>tap(i);g.append(k)})};
const norm=()=>{const cols=[];for(let x=0;x<W;x++){const c=[];for(let y=H-1;y>=0;y--)if(b[y*W+x]>=0)c.push(b[y*W+x]);if(c.length)cols.push(c)}for(let x=0;x<W;x++)for(let y=0;y<H;y++)b[(H-1-y)*W+x]=cols[x]&&cols[x][y]!=null?cols[x][y]:-1};
const tap=i=>{const gp=grp(i);if(gp.length<2)return;gp.forEach(j=>b[j]=-1);pts+=(gp.length-1)**2;norm();if(b.every(v=>v<0))pts+=50;sc(pts);draw();
if(!b.some((v,k)=>v>=0&&((k%W<W-1&&b[k+1]==v)||(k+W<W*H&&b[k+W]==v))))m.textContent='No more moves! Final score '+pts+'. Tap restart'};draw();return()=>{}}

/* HELICOPTER */
function heli(st){st.innerHTML='<canvas width="400" height="280"></canvas><p class="h">Hold click, touch or Space to rise. Release to fall.</p>';const c=st.firstChild,x=c.getContext('2d');let y=120,v=0,hold=0,O=[],t=0,n=0,dead=0,raf;
c.onpointerdown=()=>hold=1;c.onpointerup=c.onpointerleave=()=>hold=0;const kd=e=>{if(e.code=='Space'){e.preventDefault();hold=1}},ku=e=>{if(e.code=='Space')hold=0};addEventListener('keydown',kd);addEventListener('keyup',ku);
const loop=()=>{if(!dead){t++;v+=hold?-.45:.35;v=Math.max(-5,Math.min(6,v));y+=v;if(t%65==0)O.push({x:400,y:25+R(170),h:60+R(30)});const sp=3+n*.05;
O.forEach(o=>{o.x-=sp;if(!o.p&&o.x+26<60){o.p=1;sc(++n)}if(o.x<84&&o.x+26>60&&y+14>o.y&&y<o.y+o.h)dead=1});O=O.filter(o=>o.x>-30);if(y<0||y>266)dead=1}
x.fillStyle='#1d1f2e';x.fillRect(0,0,400,280);x.fillStyle='#2fb344';O.forEach(o=>x.fillRect(o.x,o.y,26,o.h));x.font='26px sans-serif';x.textAlign='left';x.fillText('🚁',58,y+18);
if(dead){x.fillStyle='#fff';x.font='bold 28px sans-serif';x.textAlign='center';x.fillText('Game over',200,140)}raf=requestAnimationFrame(loop)};loop();
return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd);removeEventListener('keyup',ku)}}

/* KNIFE HIT */
function knife(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Tap, click or press Space to throw. Do not hit another knife!</p>';const c=st.firstChild,x=c.getContext('2d');let a=0,K=[R(300)/100,3.5+R(250)/100],fly=null,n=0,dead=0,t=0,raf;
const th=()=>{if(!fly&&!dead)fly={y:395}};c.onpointerdown=th;const kd=e=>{if(e.code=='Space'){e.preventDefault();th()}};addEventListener('keydown',kd);
const loop=()=>{if(!dead){t++;a+=.035+.012*Math.sin(t/70);if(fly){fly.y-=14;if(fly.y<=205){const rel=Math.PI/2-a;if(K.some(k=>Math.abs(Math.atan2(Math.sin(rel-k),Math.cos(rel-k)))<.25))dead=1;else{K.push(rel);sc(++n)}fly=null}}}
x.fillStyle='#1d1f2e';x.fillRect(0,0,320,440);x.strokeStyle='#cfd3e6';x.lineWidth=4;K.forEach(k=>{const w=k+a;x.beginPath();x.moveTo(160+Math.cos(w)*50,150+Math.sin(w)*50);x.lineTo(160+Math.cos(w)*88,150+Math.sin(w)*88);x.stroke()});
x.fillStyle='#a0693a';x.beginPath();x.arc(160,150,50,0,7);x.fill();x.strokeStyle='#cfd3e6';const fy=fly?fly.y:395;x.beginPath();x.moveTo(160,fy);x.lineTo(160,fy+45);x.stroke();
if(dead){x.fillStyle='#fff';x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,330)}raf=requestAnimationFrame(loop)};loop();return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* REVERSI */
function reversi(st){const g=el('div','bd'),m=el('p','h','');g.style.cssText='grid-template-columns:repeat(6,1fr);gap:2px;width:min(92vw,340px)';st.append(g,m);let b=Array(36).fill(0),over=0,w=0;b[14]=b[21]=2;b[15]=b[20]=1;const D=[-1,0,1];
const fl=(i,p)=>{if(b[i])return[];const x0=i%6,y0=i/6|0,r=[];for(const dx of D)for(const dy of D){if(!dx&&!dy)continue;let xx=x0+dx,yy=y0+dy,t=[];while(xx>=0&&xx<6&&yy>=0&&yy<6&&b[yy*6+xx]==3-p){t.push(yy*6+xx);xx+=dx;yy+=dy}if(t.length&&xx>=0&&xx<6&&yy>=0&&yy<6&&b[yy*6+xx]==p)r.push(...t)}return r};
const moves=p=>b.map((v,i)=>i).filter(i=>fl(i,p).length);const play=(i,p)=>{fl(i,p).forEach(j=>b[j]=p);b[i]=p};const cn=p=>b.filter(v=>v==p).length;
const draw=()=>{const mv=over?[]:moves(1);g.innerHTML='';b.forEach((v,i)=>{const k=el('button','',v==1?'⚫':v==2?'⚪':mv.includes(i)?'·':'');k.style.cssText='padding:0;font-size:1.3rem;background:#2f8f4e;border:1px solid #226b3a;color:#fff';k.onclick=()=>tap(i);g.append(k)});m.textContent='You ⚫ '+cn(1)+'  ·  Bot ⚪ '+cn(2)};
const fin=()=>{over=1;const a=cn(1),c=cn(2);draw();m.textContent=(a>c?'You win ':a<c?'Bot wins ':'Draw ')+a+'–'+c+'. Tap restart';if(a>c)sc(++w)};
const bot=()=>{const bm=moves(2);if(bm.length){const s=i=>fl(i,2).length+([0,5,30,35].includes(i)?5:0);play(bm.sort((a,c)=>s(c)-s(a))[0],2)}draw();if(moves(1).length)return;if(moves(2).length){m.textContent='You have no move. Bot plays again…';setTimeout(bot,600)}else fin()};
const tap=i=>{if(over||!fl(i,1).length)return;play(i,1);draw();setTimeout(()=>{if(moves(2).length||!moves(1).length)bot();else draw()},400)};draw();return()=>{}}

/* SCIENCE QUIZ */
const sci=mkQuiz([['What gas do humans need to breathe?',['Nitrogen','Oxygen','Helium','Hydrogen'],1],['Which planet is called the Red Planet?',['Venus','Jupiter','Mars','Saturn'],2],['What is H2O?',['Salt','Water','Oxygen','Hydrogen'],1],['What force pulls objects toward Earth?',['Magnetism','Gravity','Friction','Inertia'],1],['How many bones does an adult human have?',['106','206','306','406'],1],['What is the center of an atom called?',['Electron','Nucleus','Orbit','Shell'],1],['Which organ pumps blood?',['Lungs','Liver','Heart','Kidney'],2],['Plants make food using which process?',['Digestion','Photosynthesis','Respiration','Fermentation'],1],['Which is the largest planet?',['Earth','Saturn','Jupiter','Neptune'],2],['Water freezes at what temperature (°C)?',['-10','0','10','32'],1],['What is Earth’s natural satellite?',['Sun','Moon','Mars','Venus'],1],['Which blood cells carry oxygen?',['White cells','Red cells','Platelets','Plasma'],1],['What do bees make?',['Milk','Honey','Silk','Oil'],1],['Which gas makes up most of Earth’s air?',['Oxygen','Carbon dioxide','Nitrogen','Argon'],2],['What is the closest star to Earth?',['Sirius','The Sun','Polaris','Alpha Centauri'],1]]);

/* POP THE LOCK */
function plock(st){st.innerHTML='<canvas width="320" height="320"></canvas><p class="h">Tap or press Space when the needle is on the green dot</p>';const c=st.firstChild,x=c.getContext('2d');let a=0,dir=1,ta=2,n=0,dead=0,raf;
const nm=v=>Math.atan2(Math.sin(v),Math.cos(v));const tap=()=>{if(dead)return;if(Math.abs(nm(a-ta))<.28){sc(++n);dir=-dir;ta=a+dir*(1.2+Math.random()*3)}else dead=1};c.onpointerdown=tap;const kd=e=>{if(e.code=='Space'){e.preventDefault();tap()}};addEventListener('keydown',kd);
const loop=()=>{if(!dead){a+=dir*(.035+.002*n);const d=nm(a-ta);if(dir*d>.28&&dir*d<1)dead=1}
x.fillStyle='#1d1f2e';x.fillRect(0,0,320,320);x.strokeStyle='#9a9eb8';x.lineWidth=6;x.beginPath();x.arc(160,160,110,0,7);x.stroke();x.fillStyle='#2fb344';x.beginPath();x.arc(160+Math.cos(ta)*110,160+Math.sin(ta)*110,14,0,7);x.fill();
x.strokeStyle='#ff4c8b';x.lineWidth=5;x.beginPath();x.moveTo(160,160);x.lineTo(160+Math.cos(a)*110,160+Math.sin(a)*110);x.stroke();x.fillStyle='#fff';x.font='bold 40px sans-serif';x.textAlign='center';x.fillText(n,160,172);
if(dead){x.font='bold 26px sans-serif';x.fillText('Game over',160,290)}raf=requestAnimationFrame(loop)};loop();return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* SPACE INVADERS */
function invaders(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Drag, move the mouse or use arrow keys. Auto-fire is on.</p>';const c=st.firstChild,x=c.getContext('2d');let px=160,A=[],Bl=[],dir=1,wv=0,t=0,n=0,dead=0,raf;
const wave=()=>{A=[];for(let r=0;r<3;r++)for(let q=0;q<6;q++)A.push({x:30+q*44,y:40+r*36});wv++};wave();
const mv=e=>{const r=c.getBoundingClientRect();px=Math.max(15,Math.min(305,(e.clientX-r.left)*320/r.width))};c.onpointermove=mv;c.onpointerdown=mv;
const kd=e=>{if(e.key=='ArrowLeft')px=Math.max(15,px-20);if(e.key=='ArrowRight')px=Math.min(305,px+20)};addEventListener('keydown',kd);
const loop=()=>{if(!dead){t++;if(t%22==0)Bl.push({x:px,y:395});Bl.forEach(b=>b.y-=7);const sp=.4+wv*.2;let edge=0;A.forEach(a=>{a.x+=dir*sp;if(a.x<12||a.x>308)edge=1});if(edge){dir=-dir;A.forEach(a=>{a.y+=14;a.x+=dir*4})}
Bl.forEach(b=>A.forEach(a=>{if(!b.d&&!a.d&&Math.abs(b.x-a.x)<16&&Math.abs(b.y-a.y)<14){b.d=a.d=1;sc(++n)}}));Bl=Bl.filter(b=>!b.d&&b.y>0);A=A.filter(a=>!a.d);if(!A.length)wave();if(A.some(a=>a.y>380))dead=1}
x.fillStyle='#10111a';x.fillRect(0,0,320,440);x.font='22px sans-serif';x.textAlign='center';A.forEach(a=>x.fillText('👾',a.x,a.y+8));x.fillStyle='#ffd23f';Bl.forEach(b=>x.fillRect(b.x-2,b.y,4,10));x.fillStyle='#4cc9f0';x.beginPath();x.moveTo(px,400);x.lineTo(px-15,425);x.lineTo(px+15,425);x.fill();
if(dead){x.fillStyle='#fff';x.font='bold 30px sans-serif';x.fillText('Game over',160,220)}raf=requestAnimationFrame(loop)};loop();return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* LANE RUNNER */
function lanes(st){st.innerHTML='<canvas width="300" height="440"></canvas><p class="h">Tap the left or right side (or use arrow keys) to switch lanes. Grab coins!</p>';const c=st.firstChild,x=c.getContext('2d');let ln=1,I=[],t=0,coins=0,dead=0,raf;
const mv=d=>{if(!dead)ln=Math.max(0,Math.min(2,ln+d))};c.onpointerdown=e=>{const r=c.getBoundingClientRect();mv((e.clientX-r.left)<r.width/2?-1:1)};
const kd=e=>{if(e.key=='ArrowLeft')mv(-1);if(e.key=='ArrowRight')mv(1)};addEventListener('keydown',kd);
const loop=()=>{if(!dead){t++;const sp=4+t/600;if(t%Math.max(24,50-(t/200|0))==0){const f=R(3);for(let q=0;q<3;q++)if(q!=f&&Math.random()<.55)I.push({l:q,y:-30,k:'b'});if(Math.random()<.6)I.push({l:f,y:-30,k:'c'})}
I.forEach(o=>o.y+=sp);I=I.filter(o=>{if(o.l==ln&&o.y>350&&o.y<405){if(o.k=='b')dead=1;else{coins++;return false}}return o.y<460});if(t%20==0||coins)sc((t/20|0)+coins*5)}
x.fillStyle='#1d1f2e';x.fillRect(0,0,300,440);x.fillStyle='#2c2f45';x.fillRect(100,0,2,440);x.fillRect(200,0,2,440);I.forEach(o=>{if(o.k=='b'){x.fillStyle='#e5484d';x.fillRect(o.l*100+14,o.y,72,30)}else{x.fillStyle='#ffd23f';x.beginPath();x.arc(o.l*100+50,o.y+15,12,0,7);x.fill()}});
x.fillStyle='#4cc9f0';x.fillRect(ln*100+30,365,40,40);if(dead){x.fillStyle='#fff';x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',150,200)}raf=requestAnimationFrame(loop)};loop();return()=>{cancelAnimationFrame(raf);removeEventListener('keydown',kd)}}

/* PEG SOLITAIRE */
function peg(st){const g=el('div','bd'),m=el('p','h','Tap a peg, then tap the empty hole two steps away to jump over a peg. Leave just one!');g.style.cssText='grid-template-columns:repeat(7,1fr);gap:4px;width:min(92vw,340px)';st.append(g,m);
let b=Array(49).fill(-1),sel=-1,pegs=32;for(let i=0;i<49;i++){const xx=i%7,yy=i/7|0;if((xx>1&&xx<5)||(yy>1&&yy<5))b[i]=1}b[24]=0;
const can=()=>b.some((v,i)=>v==1&&[[2,0],[-2,0],[0,2],[0,-2]].some(([dx,dy])=>{const xx=i%7+dx,yy=(i/7|0)+dy;return xx>=0&&xx<7&&yy>=0&&yy<7&&b[yy*7+xx]==0&&b[i+(dy*7+dx)/2]==1}));
const draw=()=>{g.innerHTML='';b.forEach((v,i)=>{const k=el('button','');k.style.cssText='padding:0;border-radius:50%;'+(v<0?'visibility:hidden;':'')+'background:'+(v==1?(i==sel?'#ffd23f':'var(--ac)'):'var(--bd)');k.onclick=()=>tap(i);g.append(k)})};
const tap=i=>{if(b[i]==1)sel=i;else if(b[i]==0&&sel>=0){const dx=i%7-sel%7,dy=(i/7|0)-(sel/7|0);if(((Math.abs(dx)==2&&!dy)||(Math.abs(dy)==2&&!dx))&&b[(sel+i)/2]==1){b[sel]=0;b[(sel+i)/2]=0;b[i]=1;pegs--;sc(32-pegs);if(pegs==1)m.textContent='Perfect! Only one peg left! 🎉';else if(!can())m.textContent='No more moves. Pegs left: '+pegs+'. Tap restart'}sel=-1}draw()};draw();return()=>{}}

/* TYPE RAIN */
function typerain(st){const W=['cat','sun','moon','star','tree','fish','bird','rain','wind','fire','book','game','play','jump','swim','cloud','river','tiger','happy','smile','dream','storm','light','music','green'];
const c=el('canvas','');c.width=320;c.height=400;const x=c.getContext('2d'),i=el('input','');i.autocapitalize='off';i.autocomplete='off';i.style.textAlign='center';i.placeholder='Type the falling words';st.append(c,i);i.focus();
let Ws=[],t=0,n=0,lives=5,raf;const loop=()=>{if(lives>0){t++;if(t%Math.max(45,100-n*3)==0)Ws.push({w:W[R(W.length)],x:10+R(230),y:0,s:.5+n*.02+Math.random()*.3});Ws=Ws.filter(o=>{o.y+=o.s;if(o.y>390){lives--;return false}return true})}
x.fillStyle='#1d1f2e';x.fillRect(0,0,320,400);x.fillStyle='#fff';x.font='bold 20px sans-serif';x.textAlign='left';Ws.forEach(o=>x.fillText(o.w,o.x,o.y+18));x.fillStyle='#ff4c8b';x.font='14px sans-serif';x.fillText('Lives: '+lives,8,392);
if(lives<=0){x.fillStyle='#fff';x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,200)}raf=requestAnimationFrame(loop)};loop();
i.oninput=()=>{const v=i.value.trim().toLowerCase();let k=-1;Ws.forEach((o,j)=>{if(o.w==v&&(k<0||o.y>Ws[k].y))k=j});if(k>=0&&lives>0){Ws.splice(k,1);sc(++n);i.value=''}};return()=>cancelAnimationFrame(raf)}

/* NUMBER HUNT */
function numhunt(st){const h=el('p','h','Tap 1 to 25 in order as fast as you can!'),g=el('div','bd');g.style.cssText='grid-template-columns:repeat(5,1fr);gap:5px;width:min(92vw,340px)';st.append(h,g);
const N=[...Array(25).keys()].map(i=>i+1).sort(()=>Math.random()-.5);let nx=1,t0=0,iv;
N.forEach(v=>{const k=el('button','',v);k.style.cssText='padding:0;font-size:1.2rem;font-weight:700';k.onclick=()=>{if(v!=nx)return;if(nx==1){t0=Date.now();iv=setInterval(()=>h.textContent='Time: '+((Date.now()-t0)/1000).toFixed(1)+'s · next: '+nx,100)}
k.style.visibility='hidden';nx++;if(nx>25){clearInterval(iv);const s=(Date.now()-t0)/1000;h.textContent='Done in '+s.toFixed(1)+' seconds! 🎉';sc(Math.max(10,Math.round(200-s*3)))}};g.append(k)});
return()=>clearInterval(iv)}

/* BLACKJACK */
function bj(st){const dh=el('div',''),ph=el('div',''),m=el('p','h','Just for fun: play chips only. Each hand costs 10.'),b=el('div','');dh.style.cssText=ph.style.cssText='font-size:1.4rem;text-align:center;min-height:36px';b.style.cssText='display:flex;gap:8px';st.append(dh,ph,b,m);
let ch=100,P=[],Dl=[],pl=0;const card=()=>({r:1+R(13),s:'♠♥♦♣'[R(4)]});const nm=c=>['A',2,3,4,5,6,7,8,9,10,'J','Q','K'][c.r-1]+c.s;
const tot=h=>{let t=0,a=0;h.forEach(c=>{if(c.r==1){a++;t+=11}else t+=Math.min(c.r,10)});while(t>21&&a>0){t-=10;a--}return t};
const show=hide=>{dh.textContent='Dealer: '+(hide?nm(Dl[0])+' ??':Dl.map(nm).join(' ')+' ('+tot(Dl)+')');ph.textContent='You: '+P.map(nm).join(' ')+' ('+tot(P)+')'};
const end=(msg,mult)=>{pl=0;show(0);ch+=mult*10;sc(ch);m.textContent=msg+' Chips: '+ch+(ch<10?'. Out of chips, tap restart':'')};
const stand=()=>{if(!pl)return;while(tot(Dl)<17)Dl.push(card());const p=tot(P),d=tot(Dl);end(d>21||p>d?'You win!':p==d?'Push.':'Dealer wins.',d>21||p>d?2:p==d?1:0)};
const hit=()=>{if(!pl)return;P.push(card());show(1);if(tot(P)>21)end('Bust!',0);else if(tot(P)==21)stand()};
const deal=()=>{if(pl||ch<10)return;ch-=10;P=[card(),card()];Dl=[card(),card()];pl=1;show(1);m.textContent='Hit or stand? Chips: '+ch;if(tot(P)==21)stand()};
[['Deal',deal,'b'],['Hit',hit,'b g'],['Stand',stand,'b g']].forEach(([l,f,c])=>{const k=el('button',c,l);k.onclick=f;b.append(k)});sc(ch);P=[];Dl=[];dh.textContent='Dealer';ph.textContent='Tap Deal to start';return()=>{}}

/* MANCALA */
function mancala(st){const g=el('div',''),m=el('p','h','Your pits are on the bottom row. Your store is on the right. Last seed in your store = extra turn.');g.style.cssText='display:grid;grid-template-columns:repeat(8,1fr);gap:5px;width:min(94vw,360px)';st.append(g,m);let b=[4,4,4,4,4,4,0,4,4,4,4,4,4,0],turn=1,over=0,w=0;
const mv=(a,i,p)=>{let s=a[i];a[i]=0;let j=i;while(s>0){j=(j+1)%14;if((p==1&&j==13)||(p==2&&j==6))continue;a[j]++;s--}const sto=p==1?6:13,own=p==1?j<6:(j>6&&j<13);if(j==sto)return 1;if(own&&a[j]==1&&a[12-j]>0){a[sto]+=a[12-j]+1;a[j]=0;a[12-j]=0}return 0};
const draw=()=>{g.innerHTML='';const cell=(i,st2)=>{const k=el('button','',b[i]);k.style.cssText='padding:0;font-size:1.3rem;font-weight:700;aspect-ratio:auto;min-height:56px;'+(st2?'grid-row:span 2;border-radius:14px;background:var(--bd);':'border-radius:50%;aspect-ratio:1;');if(i<6)k.onclick=()=>tap(i);g.append(k)};
cell(13,1);for(let i=12;i>6;i--)cell(i,0);cell(6,1);for(let i=0;i<6;i++)cell(i,0)};
const fin=()=>{const e1=b.slice(0,6).every(v=>!v),e2=b.slice(7,13).every(v=>!v);if(!e1&&!e2)return 0;for(let i=0;i<6;i++){b[6]+=b[i];b[i]=0;b[13]+=b[7+i];b[7+i]=0}over=1;draw();m.textContent=(b[6]>b[13]?'You win ':b[6]<b[13]?'Bot wins ':'Draw ')+b[6]+'–'+b[13]+'. Tap restart';if(b[6]>b[13])sc(++w);return 1};
const bot=()=>{let best=-1,pk=-1;for(let i=7;i<13;i++)if(b[i]){const a=b.slice(),ex=mv(a,i,2),v=a[13]+(ex?100:0)+Math.random();if(v>best){best=v;pk=i}}const ex=mv(b,pk,2);draw();if(fin())return;if(ex){m.textContent='Bot gets an extra turn…';setTimeout(bot,700)}else{turn=1;m.textContent='Your move'}};
const tap=i=>{if(over||turn!=1||!b[i])return;const ex=mv(b,i,1);draw();if(fin())return;if(ex){m.textContent='Extra turn! Go again.';return}turn=2;m.textContent='Bot thinking…';setTimeout(bot,700)};draw();return()=>{}}

/* PATTERN MEMORY */
function pattern(st){const g=el('div','bd'),m=el('p','h','Memorize the lit squares, then tap them!');g.style.cssText='grid-template-columns:repeat(4,1fr);gap:6px;width:min(80vw,300px)';st.append(g,m);let L=1,S=new Set(),F=new Set(),show=1,over=0,gone=0;
const draw=()=>{g.innerHTML='';for(let i=0;i<16;i++){const k=el('button','');k.style.cssText='border:1px solid var(--bd);background:'+(show&&S.has(i)?'var(--ac2)':F.has(i)?'var(--ac)':'var(--card)');k.onclick=()=>tap(i);g.append(k)}};
const lvl=()=>{S=new Set();F=new Set();while(S.size<Math.min(L+2,12))S.add(R(16));show=1;over=0;draw();m.textContent='Memorize…';setTimeout(()=>{if(gone)return;show=0;draw();m.textContent='Now tap them!'},1200+L*150)};
const tap=i=>{if(show||over||F.has(i))return;if(!S.has(i)){over=1;show=1;draw();m.textContent='Wrong! You reached level '+(L-1)+'. Tap restart';return}F.add(i);draw();if(F.size==S.size){sc(L);L++;m.textContent='Correct! Next level…';over=1;setTimeout(()=>{if(!gone)lvl()},800)}};lvl();return()=>{gone=1}}

/* STOPWATCH CHALLENGE */
function stopw(st){const d=el('div','','0.00'),b=el('button','big','Start'),m=el('p','h','Stop the timer at exactly 5.00 seconds. It hides after 2 seconds!');d.style.cssText='font-size:3rem;font-weight:800;font-variant-numeric:tabular-nums';b.style.background='#6c4cff';st.append(d,b,m);let t0=0,run=0,iv;
b.onclick=()=>{if(!run){run=1;t0=performance.now();b.textContent='Stop!';b.style.background='#e5484d';iv=setInterval(()=>{const t=(performance.now()-t0)/1000;d.textContent=t<2?t.toFixed(2):'?.??'},30)}else{run=0;clearInterval(iv);const t=(performance.now()-t0)/1000;d.textContent=t.toFixed(2);const s=Math.max(0,Math.round(100-Math.abs(t-5)*50));m.textContent=(Math.abs(t-5)<.05?'Amazing! ':'Off by '+Math.abs(t-5).toFixed(2)+'s. ')+'Score '+s;b.textContent='Try again';b.style.background='#6c4cff';sc(s)}};return()=>clearInterval(iv)}

/* TRUE OR FALSE MATH */
function tfmath(st){const h=el('p','h','Is the equation true? Time: 30'),q=el('div',''),b=el('div','');q.style.cssText='font-size:2.6rem;font-weight:800';b.style.cssText='display:flex;gap:12px';st.append(h,q,b);let t=30,n=0,tr;
const nx=()=>{const a=2+R(15),c=2+R(15),op=R(3),real=op==0?a+c:op==1?a-c:a*c;tr=R(2)==0;const shown=tr?real:real+(R(2)?1:-1)*(1+R(3));q.textContent=a+(op==0?' + ':op==1?' − ':' × ')+c+' = '+shown};
[['✅ True',true],['❌ False',false]].forEach(([l,v])=>{const k=el('button','b',l);k.style.cssText='font-size:1.2rem;padding:14px 20px';k.onclick=()=>{if(t<=0)return;if(v==tr)sc(++n);nx()};b.append(k)});
const iv=setInterval(()=>{if(t>0){t--;h.textContent=t?'Is the equation true? Time: '+t:'Time is up!'}},1000);nx();return()=>clearInterval(iv)}

/* ANIMAL QUIZ */
const animal=mkQuiz([['Which animal is the largest on land?',['African elephant','Giraffe','Hippo','Rhino'],0],['How many legs does a spider have?',['6','8','10','12'],1],['Which bird cannot fly?',['Eagle','Penguin','Owl','Parrot'],1],['What is a baby kangaroo called?',['Cub','Joey','Pup','Calf'],1],['Which of these mammals can truly fly?',['Bat','Flying squirrel','Sugar glider','Lemur'],0],['What do giant pandas mainly eat?',['Fish','Bamboo','Meat','Grass'],1],['A group of lions is called a…',['Pack','Pride','Herd','Flock'],1],['Which sea animal has eight arms?',['Octopus','Starfish','Crab','Shark'],0],['Which animal is a marsupial?',['Koala','Rabbit','Squirrel','Deer'],0],['Which animal has a hump (or two)?',['Camel','Horse','Cow','Pig'],0],['Which is the tallest animal?',['Elephant','Giraffe','Ostrich','Camel'],1],['How many hearts does an octopus have?',['1','2','3','4'],2],['Which animal lays eggs?',['Dog','Cat','Chicken','Cow'],2],['Which animal has black and white stripes?',['Zebra','Horse','Deer','Goat'],0],['Which bird is famous for its colorful tail display?',['Peacock','Crow','Sparrow','Pigeon'],0]]);

/* HOOP SHOT */
function hoop(st){st.innerHTML='<canvas width="320" height="440"></canvas><p class="h">Tap where you want the ball to go up. Time it with the moving hoop!</p>';const c=st.firstChild,x=c.getContext('2d');let t=0,n=0,lives=3,ball=null,dead=0,raf;
c.onpointerdown=e=>{if(ball||dead)return;const r=c.getBoundingClientRect();ball={x:Math.max(20,Math.min(300,(e.clientX-r.left)*320/r.width)),y:400}};
const loop=()=>{t++;const hx=160+100*Math.sin(t*(.02+n*.002)),hw=Math.max(40,80-n*2);if(ball){ball.y-=10;if(ball.y<=100){if(Math.abs(ball.x-hx)<hw/2)sc(++n);else if(--lives<=0)dead=1;ball=null}}
x.fillStyle='#1d1f2e';x.fillRect(0,0,320,440);x.fillStyle='#fff';x.fillRect(hx-hw/2-4,60,hw+8,6);x.fillStyle='#ff9f1c';x.fillRect(hx-hw/2,88,hw,5);x.font='30px sans-serif';x.textAlign='center';x.fillText('🏀',ball?ball.x:160,ball?ball.y+10:420);x.font='14px sans-serif';x.fillStyle='#fff';x.textAlign='left';x.fillText('Lives: '+lives,8,430);
if(dead){x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('Game over',160,230)}raf=requestAnimationFrame(loop)};loop();return()=>cancelAnimationFrame(raf)}

const G=[
{id:'snake',n:'Snake',e:'🐍',d:'Classic arcade',f:snake},
{id:'flappy',n:'Flappy Bird',e:'🐤',d:'Tap to fly',f:flappy},
{id:'memory',n:'Memory Match',e:'🧠',d:'Find the pairs',f:memory},
{id:'ttt',n:'Tic-Tac-Toe',e:'❌',d:'Beat the bot',f:ttt},
{id:'whack',n:'Whack-a-Mole',e:'🐹',d:'20 seconds',f:whack},
{id:'react',n:'Reaction Test',e:'⚡',d:'How fast are you?',f:react},
{id:'g2048',n:'2048',e:'🔢',d:'Merge the tiles',f:g2048},
{id:'tetris',n:'Tetris',e:'🧱',d:'Stack the blocks',f:tetris},
{id:'breakout',n:'Breakout',e:'🏓',d:'Smash all bricks',f:breakout},
{id:'mines',n:'Minesweeper',e:'💣',d:'Avoid the mines',f:mines},
{id:'cookie',n:'Cookie Clicker',e:'🍪',d:'Bake, upgrade, repeat',f:cookie},
{id:'pong',n:'Pong',e:'🕹️',d:'Beat the bot',f:pong},
{id:'c4',n:'Connect 4',e:'🔴',d:'Get four in a row',f:c4},
{id:'hangman',n:'Hangman',e:'🔤',d:'Guess the word',f:hangman},
{id:'simon',n:'Simon Says',e:'🎵',d:'Repeat the pattern',f:simon},
{id:'trivia',n:'Trivia Quiz',e:'❓',d:'10 quick questions',f:trivia},
{id:'runner',n:'Dino Runner',e:'🦖',d:'Jump the cacti',f:runner},
{id:'rps',n:'Rock Paper Scissors',e:'✌️',d:'Beat the bot',f:rps},
{id:'stroop',n:'Color Clash',e:'🎨',d:'Trick your brain',f:stroop},
{id:'typing',n:'Typing Sprint',e:'⌨️',d:'30 second test',f:typing},
{id:'slide8',n:'Sliding Puzzle',e:'🧩',d:'Put tiles in order',f:slide8},
{id:'mathg',n:'Math Sprint',e:'➕',d:'Quick mental maths',f:mathg},
{id:'lights',n:'Lights Out',e:'💡',d:'Switch them all off',f:lights},
{id:'shooter',n:'Space Shooter',e:'🚀',d:'Blast the invaders',f:shooter},
{id:'catchf',n:'Catch Fruit',e:'🍎',d:'Fill your basket',f:catchf},
{id:'aim',n:'Aim Trainer',e:'🎯',d:'Tap targets fast',f:aim},
{id:'hilo',n:'Higher or Lower',e:'🃏',d:'Build a streak',f:hilo},
{id:'scramble',n:'Word Scramble',e:'🔀',d:'Unscramble words',f:scramble},
{id:'balloons',n:'Balloon Pop',e:'🎈',d:'Pop them all',f:balloons},
{id:'stack',n:'Stack Tower',e:'🏗️',d:'Build it sky high',f:stack},
{id:'dodge',n:'Meteor Dodge',e:'☄️',d:'Survive the storm',f:dodge},
{id:'numguess',n:'Number Guess',e:'🤔',d:'Find my number',f:numguess},
{id:'cps',n:'Click Speed',e:'👆',d:'Taps in 10 seconds',f:cps},
{id:'wordle',n:'Word Guess',e:'🟩',d:'Wordle-style puzzle',f:wordle},
{id:'slots',n:'Lucky Slots',e:'🎰',d:'Play credits only',f:slots},
{id:'odd',n:'Odd One Out',e:'🔍',d:'Spot the different shade',f:odd},
{id:'hanoi',n:'Tower of Hanoi',e:'🗼',d:'Move the disks',f:hanoi},
{id:'roadx',n:'Road Cross',e:'🐸',d:'Dodge the traffic',f:roadx},
{id:'nummem',n:'Number Memory',e:'🔟',d:'How many digits can you recall?',f:nummem},
{id:'sky',n:'Sky Hop',e:'☁️',d:'Bounce up and up',f:sky},
{id:'maze',n:'Maze Runner',e:'🌀',d:'Find the way out',f:maze},
{id:'tiles',n:'Piano Tiles',e:'🎹',d:'Never tap white',f:tiles},
{id:'flood',n:'Color Flood',e:'🌊',d:'Fill the board',f:flood},
{id:'mastermind',n:'Code Breaker',e:'🔐',d:'Crack the color code',f:mastermind},
{id:'hunt',n:'Emoji Hunt',e:'👀',d:'Spot the odd emoji',f:hunt},
{id:'pig',n:'Pig Dice',e:'🎲',d:'Push your luck vs bot',f:pig},
{id:'slice',n:'Fruit Slice',e:'🍉',d:'Swipe to slice',f:slice},
{id:'chimp',n:'Chimp Memory',e:'🐵',d:'Tap numbers in order',f:chimp},
{id:'gomoku',n:'Five in a Row',e:'⚫',d:'Beat the bot',f:gomoku},
{id:'duel',n:'Tap Duel (2P)',e:'🥊',d:'Two players, one screen',f:duel},
{id:'gflip',n:'Gravity Flip',e:'🔄',d:'Flip floor and ceiling',f:gflip},
{id:'sudoku4',n:'Mini Sudoku',e:'🧮',d:'4×4 number puzzle',f:sudoku4},
{id:'timing',n:'Perfect Timing',e:'⏱️',d:'Stop in the zone',f:timing},
{id:'fleet',n:'Sink the Fleet',e:'🚢',d:'Find hidden ships',f:fleet},
{id:'lander',n:'Moon Lander',e:'🌙',d:'Land softly',f:lander},
{id:'geo',n:'Geography Quiz',e:'🌍',d:'Capitals and more',f:geo},
{id:'cannon',n:'Cannon Shot',e:'💥',d:'Aim, drag, fire',f:cannon},
{id:'cups',n:'Cup Shuffle',e:'🥤',d:'Follow the ball',f:cups},
{id:'bugs',n:'Bug Smash',e:'🐜',d:'Protect the cake',f:bugs},
{id:'same',n:'Block Pop',e:'🟦',d:'Clear the colors',f:same},
{id:'heli',n:'Helicopter',e:'🚁',d:'Hold to fly',f:heli},
{id:'knife',n:'Knife Hit',e:'🔪',d:'Hit the spinning log',f:knife},
{id:'reversi',n:'Reversi',e:'⚪',d:'Flip the discs vs bot',f:reversi},
{id:'sci',n:'Science Quiz',e:'🔬',d:'10 quick questions',f:sci},
{id:'plock',n:'Pop the Lock',e:'🔓',d:'Time your tap',f:plock},
{id:'invaders',n:'Space Invaders',e:'👾',d:'Stop the alien waves',f:invaders},
{id:'lanes',n:'Lane Runner',e:'🏃',d:'Switch lanes, grab coins',f:lanes},
{id:'peg',n:'Peg Solitaire',e:'📍',d:'Jump pegs, leave one',f:peg},
{id:'typerain',n:'Type Rain',e:'🌧️',d:'Type the falling words',f:typerain},
{id:'numhunt',n:'Number Hunt',e:'#️⃣',d:'Tap 1 to 25 fast',f:numhunt},
{id:'bj',n:'Blackjack',e:'♠️',d:'Play chips only',f:bj},
{id:'mancala',n:'Mancala',e:'🌰',d:'Sow seeds vs bot',f:mancala},
{id:'pattern',n:'Pattern Memory',e:'🔲',d:'Remember the lit tiles',f:pattern},
{id:'stopw',n:'Stopwatch Challenge',e:'⏲️',d:'Stop at exactly 5s',f:stopw},
{id:'tfmath',n:'True or False Math',e:'✅',d:'Spot wrong equations',f:tfmath},
{id:'animal',n:'Animal Quiz',e:'🐘',d:'10 wild questions',f:animal},
{id:'hoop',n:'Hoop Shot',e:'🏀',d:'Time your shot',f:hoop}];
function render(){const q=$('#q').value.toLowerCase(),gr=$('#gr');gr.innerHTML='';
G.filter(g=>g.n.toLowerCase().includes(q)).forEach(g=>{let b=0;try{b=localStorage.getItem(key(g.id))||0}catch(e){}
const c=el('button','card','<div class="e">'+g.e+'</div><b>'+g.n+'</b><small>'+g.d+'</small><br><span class="tag">Best '+b+'</span>');c.onclick=()=>play(g);gr.append(c)})}
function play(g){if(clean)clean();cur=g;best=0;try{best=+localStorage.getItem(key(g.id))||0}catch(e){}
$('#tt').textContent=g.e+' '+g.n;$('#st').innerHTML='';$('#ov').classList.add('on');sc(0);clean=g.f($('#st'))}
$('#rs').onclick=()=>play(cur);
$('#x').onclick=()=>{if(clean)clean();clean=null;$('#ov').classList.remove('on');render()};
$('#q').oninput=render;render();
</script></body></html>
