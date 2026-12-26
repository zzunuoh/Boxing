<!doctype html><html lang="ko"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
<title>지하격투장</title>
<meta name="claude:search" content="휴대폰 세로 화면용 1인칭 복싱 게임입니다. 지하 격투장에서 잽, 훅, 가드, 회피 버튼으로 세 명의 상대를 차례로 이깁니다.">
<style>
:root{color-scheme:dark;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
*{box-sizing:border-box;margin:0;-webkit-user-select:none;user-select:none;-webkit-touch-callout:none}
html,body{height:100%;overflow:hidden}body{background:#100c0a;color:#f3e6cf;font:600 15px system-ui,sans-serif}
#g{max-width:460px;height:100%;margin:auto;display:flex;flex-direction:column;position:relative}
canvas{flex:1;min-height:0;width:100%}
#pad{display:grid;grid-template-columns:1fr 1fr;gap:8px;padding:10px}
button{font:800 1.1rem system-ui,sans-serif;padding:18px;border:2px solid #7a5b33;border-radius:10px;background:#2a1f18;color:#f3e6cf;touch-action:none}
button:active{background:#a3271f}
#ov{position:absolute;inset:0;background:#100c0aee;display:flex;flex-direction:column;justify-content:center;gap:14px;padding:30px;text-align:center}
#ov[hidden],[hidden]{display:none!important}input{-webkit-user-select:text;user-select:text;font:inherit;font-size:16px;padding:14px;text-align:center;border-radius:10px;border:2px solid #7a5b33;background:#2a1f18;color:#f3e6cf}h1{font-size:2.6rem;color:#ffb84d}
</style></head><body><div id="g">
<canvas id="c" aria-label="경기 화면"></canvas>
<div id="pad"><button id="guard">가드 (꾹)</button><button id="dodge">피하기</button><button id="jab">잽</button><button id="hook">훅</button></div>
<div id="ov"><h1 id="t">지하격투장</h1><p id="d">상대 눈이 빨개지면 곧 주먹이 옵니다.<br>타이밍 맞춰 피하면 반격 피해가 2배!</p><input id="nick" maxlength="10" placeholder="닉네임 (최대 10자)" aria-label="닉네임"><button id="start">경기 시작</button><button id="reset">처음부터 (기록 삭제)</button></div>
</div><script>
const $=id=>document.getElementById(id),c=$('c'),x=c.getContext('2d');
const titles=['지역','내셔널','대륙','세계'],champs=['골목의 망치','강철 턱','대륙의 곰','무패의 황제'];
const names=['고철 주먹','불독','면도날','트럭','하이에나','돌주먹','까마귀','불곰','독사','해머'],cols=['#8a9a5b','#b0643c','#6d5a8c','#4f7f86','#9a4a55'];
const fresh={name:'',tier:0,step:0,down:false,streak:0,def:0,skip:0,w:0,l:0,d:0};let round=1,clock=0,rest=0;const rounds=()=>title?4:3;let S={...fresh};
try{S={...fresh,...JSON.parse(localStorage.getItem('ugbox'))}}catch(e){}
const save=()=>{try{localStorage.setItem('ugbox',JSON.stringify(S))}catch(e){}};
let foe,title=false;
function next(){title=S.down?S.streak>=3:S.tier===4||S.step===4;
const L=Math.min(20,S.tier*5+S.step)+Math.min(8,S.def),k=S.tier*4+S.step+S.skip+S.streak;
const n=!title?names[k%10]:S.tier<4?champs[S.tier]:'도전자 '+names[(S.def*3)%10];
foe={n,hp:Math.round((90+L*6)*(title?1.15:1)),pow:Math.min(27,10+L*.7),wind:Math.max(400,800-L*18),gap:Math.max(750,1600-L*38),col:title?'#c9a227':cols[k%5]}}
const label=()=>title?(S.tier===4?(S.down?'세계 타이틀 탈환전':(S.def+1)+'차 방어전'):titles[S.tier]+(S.down?' 타이틀 재도전':' 챔피언전')):S.down?'재기전 '+(S.streak+1)+'/3':titles[S.tier]+' 랭킹전 '+(S.step+1)+'/5';
function menu(head){next();$('t').textContent=head||'지하격투장';
$('d').textContent=(S.tier?titles[Math.min(3,S.tier-1)]+' 챔피언 '+(S.def?'· '+S.def+'회 방어':''):'무명 선수')+' | 다음: '+label()+' vs '+foe.n;
$('nick').hidden=!!S.name;$('start').textContent='경기 시작';$('reset').hidden=!S.name;$('ov').hidden=false}
let me,st,hp,on=false,state,timer,guard=false,dodge=0,punch=0,side=1,hurt=0,msg='',mt=0,last=0;
const say=s=>{msg=s;mt=700};
function start(){if(!S.name){S.name=$('nick').value.trim()||'신인';save()}next();me=100;st=100;hp=foe.hp;state='idle';timer=1200;guard=false;dodge=punch=hurt=0;on=true;round=1;clock=60000;rest=2000;$('ov').hidden=true;say(label())}
function end(win,how){on=false;let head=how+(win===null?'':win?'승':'패');const score=how==='판정'||win===null?' (체력 '+Math.round(me)+'% : '+Math.round(hp/foe.hp*100)+'%)':'';
if(win===null){S.d++;head='무승부'}
else if(win){S.w++;if(title){if(S.down){S.down=false;S.streak=0}
if(S.tier<4){head=titles[S.tier]+' 챔피언!';S.tier++;S.step=0}else{S.def++;head='방어 성공'}}
else if(S.down){S.streak++;if(S.streak===3)head='재도전권 획득!'}else S.step++}
else{S.l++;if(title){S.down=true;S.streak=0;head='타이틀전 '+how+'패'}else{S.streak=0;S.skip++}}
save();menu(head+score)}
function judge(){const a=Math.round(me),b=Math.round(hp/foe.hp*100);end(a===b?null:a>b,'판정')}
function hit(cost,dmg,s){if(!on||rest>0||punch>0||guard||st<cost)return;st-=cost;punch=cost>10?420:220;side=s;
if(state==='stun'){dmg*=2;say('반격!')}else if(state==='idle'&&Math.random()<.3){dmg=Math.round(dmg*.3);say('막혔다')}
hp-=dmg;hurt=150;navigator.vibrate&&navigator.vibrate(20);if(hp<=0){hp=0;end(true,'KO ')}}
function update(dt){if(rest>0){rest-=dt;mt-=dt;return}
clock-=dt;if(clock<=0){if(round>=rounds())return judge();round++;clock=60000;rest=3000;st=100;state='idle';timer=1200;guard=false;say(round+'라운드');return}st=Math.min(100,st+dt*(guard?.008:.025));punch-=dt;dodge-=dt;hurt-=dt;mt-=dt;timer-=dt;const f=foe;
if(timer>0)return;
if(state==='idle'){state='wind';timer=f.wind*(.8+Math.random()*.5)}
else if(state==='wind'){state='strike';timer=200;
if(dodge>0){state='stun';timer=900;say('회피!')}else{const d=guard?Math.round(f.pow*.2):f.pow;me-=d;say(guard?'가드':'맞았다!');navigator.vibrate&&navigator.vibrate(guard?30:120);if(me<=0){me=0;end(false,'KO ')}}}
else{state='idle';timer=f.gap*(.6+Math.random()*.8)}}
const circ=(a,b,r,col)=>{x.fillStyle=col;x.beginPath();x.arc(a,b,r,0,7);x.fill()};
const rect=(a,b,w,h,col)=>{x.fillStyle=col;x.fillRect(a,b,w,h)};
function bar(a,b,w,v,col){rect(a,b,w,10,'#000a');rect(a,b,w*Math.max(0,v),10,col)}
function draw(t){const W=c.clientWidth,H=c.clientHeight,d=devicePixelRatio||1;if(c.width!==Math.round(W*d)){c.width=W*d}if(c.height!==Math.round(H*d)){c.height=H*d}x.setTransform(d,0,0,d,0,0);
const f=foe,u=Math.min(W/360,H/440);rect(0,0,W,H,'#1b1411');
const g=x.createRadialGradient(W/2,0,10,W/2,H*.4,H);g.addColorStop(0,'#ffcf7a55');g.addColorStop(1,'#0000');rect(0,0,W,H,g);
x.strokeStyle='#ffffff14';x.lineWidth=1;for(let k=-H;k<W+H;k+=28){x.beginPath();x.moveTo(k,0);x.lineTo(k+H,H);x.moveTo(k,0);x.lineTo(k-H,H);x.stroke()}
for(let k=0;k<12;k++){const a=k*W/11,b=H*.56+Math.sin(t/200+k*2)*4;circ(a,b,18,'#090605');rect(a-24,b+14,48,H,'#090605')}
rect(0,H*.82,W,H,'#3b2a1f');rect(0,H*.7,W,5,'#a3271f');
const cx=W/2+(on?Math.sin(t/350)*18*u:0)+(dodge>0?70*u:0),cy=H*.42+(hurt>0?-8:0);
x.save();x.translate(cx,cy);x.scale(u,u);
rect(-70,40,140,150,f.col);rect(-70,170,140,40,'#222');circ(0,0,52,hurt>0?'#fff':'#c99572');rect(-52,-42,104,18,'#2b1d16');
const eye=state==='wind'?'#ff2a1a':'#1a100c';circ(-18,-4,7,eye);circ(18,-4,7,eye);rect(-18,24,36,6,'#5a2a20');
const w=state==='wind',s=state==='strike';
if(state==='stun'){circ(-95,110,30,'#7d1f1a');circ(95,110,30,'#7d1f1a');x.fillStyle='#ffd34d';x.font='30px system-ui';x.fillText('★ ★',-30,-65)}
else{circ(s?-20:-82,s?90:60,s?85:34,'#a3271f');circ(w?120:66,w?-30:66,34,'#a3271f')}
x.restore();
for(const k of[-1,1]){const p=punch>0&&side===k;circ(W/2+k*(p?30:guard?55:125)*u,p?H*.5:guard?H*.68:H*.92,(p?38:58)*u,'#1f5f9e')}
bar(16,30,W-32,hp/f.hp,'#e0443a');bar(16,H-38,W-32,me/100,'#4cc46b');bar(16,H-22,W-32,st/100,'#ffb84d');
x.fillStyle='#f3e6cf';x.textAlign='left';x.font='700 14px system-ui';x.fillText(f.n,16,22);x.fillText(S.name||'나',16,H-44);
x.fillStyle='#f3e6cf';x.font='700 14px system-ui';if(on){x.textAlign='left';x.fillText(round+'/'+rounds()+'R  '+Math.ceil(Math.max(0,clock)/1000)+'초',16,60)}
x.textAlign='right';x.fillText(S.w+'승 '+S.l+'패 '+S.d+'무',W-16,60);
const belts=S.tier===4&&S.down?3:S.tier;for(let k=0;k<belts;k++){const bx=W-46-k*36;rect(bx,74,30,8,['#8b5a2b','#b83a32','#2f6fb5','#222'][k]);circ(bx+15,78,9,'#ffcf4d');circ(bx+15,78,4,'#a97a12')}
if(mt>0){x.textAlign='center';x.font='900 32px system-ui';x.fillText(msg,W/2,H*.17)}x.textAlign='left'}
function loop(t){const dt=Math.min(50,t-last);last=t;if(on)update(dt);draw(t);requestAnimationFrame(loop)}
const press=(id,fn)=>$(id).onpointerdown=e=>{e.preventDefault();fn(e)};
press('jab',()=>hit(9,7,-1));press('hook',()=>hit(24,18,1));
press('dodge',()=>{if(on&&dodge<=-300&&st>=12){st-=12;dodge=350;guard=false}});
press('guard',e=>{$('guard').setPointerCapture(e.pointerId);guard=true});
$('guard').onpointerup=$('guard').onpointercancel=$('guard').onlostpointercapture=()=>guard=false;
$('start').onclick=start;$('reset').onclick=()=>{S={...fresh};$('nick').value='';save();menu()};menu();document.oncontextmenu=e=>e.preventDefault();requestAnimationFrame(loop);
</script></body></html>
