<!DOCTYPE html><html lang="vi"><head><meta charset="utf-8"><title>Vườn Dừa 3D – Cocos nucifera</title>
<meta name="claude:search" content="Trò chơi 3D giáo dục khám phá vườn dừa nhiệt đới ven biển Việt Nam. Người chơi đi bộ quanh 10 cây dừa, xem 4 giai đoạn phát triển (hạt, nảy mầm, cây con, cây trưởng thành) và bảng thông tin Cocos nucifera. Cảnh nắng gió, biển, biệt thự, kiểu resort Maldives.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--pn:#f4fbf2;--tx:#163a2c;--ac:#1f8a4c;--bt:#e3f2e0;color-scheme:light dark;box-sizing:border-box}
@media (prefers-color-scheme:dark){:root{--pn:#12261f;--tx:#e6f4ea;--ac:#3fbf74;--bt:#1f3a2f}}
html,body{margin:0;height:100%;overflow:hidden;font-family:system-ui,-apple-system,sans-serif;background:#8fd3f4}
#g{position:fixed;inset:0;width:100%;height:100%;touch-action:none}
.hud{position:fixed;left:12px;top:calc(env(safe-area-inset-top,0px) + 10px);background:rgba(0,0,0,.35);color:#fff;padding:8px 12px;border-radius:12px;font-size:14px}
#hint{position:fixed;left:0;right:0;bottom:calc(env(safe-area-inset-bottom,0px) + 6px);text-align:center;color:#fff;font-size:12px;text-shadow:0 1px 3px #000;pointer-events:none}
#js{position:fixed;left:22px;bottom:calc(env(safe-area-inset-bottom,0px) + 34px);width:120px;height:120px;border-radius:50%;background:rgba(255,255,255,.22);border:2px solid rgba(255,255,255,.5);touch-action:none;display:none}
#kn{position:absolute;left:40px;top:40px;width:40px;height:40px;border-radius:50%;background:rgba(255,255,255,.7)}
#ask{position:fixed;left:50%;top:38%;transform:translate(-50%,-50%);background:var(--pn);color:var(--tx);padding:16px 18px;border-radius:16px;box-shadow:0 8px 30px rgba(0,0,0,.35);text-align:center;display:none;width:min(80vw,300px)}
#ask b{display:block;font-size:18px;margin-bottom:12px}
button{font:inherit;border:0;border-radius:10px;padding:9px 14px;background:var(--bt);color:var(--tx);cursor:pointer}
button.on,.yes{background:var(--ac);color:#fff}
#pn{position:fixed;inset:0;display:none;flex-direction:column;background:var(--pn);color:var(--tx);padding:env(safe-area-inset-top,0px) 0 env(safe-area-inset-bottom,0px)}
#hd{display:flex;align-items:center;gap:8px;padding:10px 12px}
#hd h2{flex:1;font-size:16px;margin:0}
#x{width:40px;height:40px;padding:0;font-size:20px}
#sb{display:flex;gap:4px;align-items:center;padding:0 12px 8px;overflow-x:auto}
#sb i{font-style:normal;opacity:.6}
#vw{position:relative;flex:1;min-height:0}
#vc{width:100%;height:100%;display:block;touch-action:none}
#bt{position:absolute;left:10px;top:8px;z-index:2;box-shadow:0 2px 8px rgba(0,0,0,.25)}
#tb{position:absolute;left:10px;top:52px;right:10px;max-height:68%;overflow:auto;background:var(--pn);border-radius:12px;box-shadow:0 6px 24px rgba(0,0,0,.35);display:none;z-index:2}
#tb table{border-collapse:collapse;width:100%;font-size:13px}
#tb td{padding:7px 9px;border-bottom:1px solid rgba(128,128,128,.25);vertical-align:top}
#tb td:first-child{font-weight:600;width:34%;color:var(--ac)}
#pt{display:flex;gap:6px;flex-wrap:wrap;padding:8px 12px 0}
#ds{padding:8px 12px 12px;font-size:14px;line-height:1.45;max-height:26vh;overflow:auto}
#st{position:fixed;inset:0;background:linear-gradient(#7fd0f0,#2f9d6b);display:flex;flex-direction:column;align-items:center;justify-content:center;color:#fff;text-align:center;padding:20px;gap:12px}
#st h1{margin:0;font-size:28px}
#st button{background:#fff;color:#14603a;font-size:18px;padding:12px 24px}
#fl{position:fixed;inset:0;background:#fff;opacity:0;pointer-events:none}#tt{position:fixed;left:0;right:0;top:22%;text-align:center;color:#fff;font-size:26px;font-weight:700;text-shadow:0 2px 10px rgba(0,0,0,.6);opacity:0;transition:opacity 1s;pointer-events:none}#sk{position:fixed;right:12px;bottom:calc(env(safe-area-inset-bottom,0px) + 16px);display:none;background:rgba(0,0,0,.4);color:#fff}
#vg{position:fixed;inset:0;pointer-events:none;background:radial-gradient(ellipse at 50% 45%,rgba(255,235,190,0) 50%,rgba(20,40,30,.38) 100%),linear-gradient(180deg,rgba(255,214,150,.10),rgba(255,170,90,.12))}#mu{position:fixed;right:12px;top:calc(env(safe-area-inset-top,0px) + 10px);background:rgba(0,0,0,.35);color:#fff;padding:8px 11px}
#ac{position:fixed;right:12px;bottom:calc(env(safe-area-inset-bottom,0px) + 60px);display:flex;flex-direction:column;gap:8px;align-items:flex-end}#ac button{display:none;padding:12px 16px;font-size:16px;background:rgba(255,255,255,.92);color:#173a2e;box-shadow:0 3px 12px rgba(0,0,0,.3)}#mn{position:fixed;left:50%;top:45%;transform:translate(-50%,-50%);display:none;flex-direction:column;gap:8px;background:var(--pn);color:var(--tx);padding:14px;border-radius:16px;box-shadow:0 8px 30px rgba(0,0,0,.4);min-width:220px}#ts{position:fixed;left:0;right:0;top:30%;text-align:center;color:#fff;font-weight:700;font-size:20px;text-shadow:0 2px 8px rgba(0,0,0,.7);opacity:0;transition:opacity .4s;pointer-events:none;padding:0 16px}
#cap{position:absolute;left:10px;right:10px;bottom:8px;background:rgba(0,0,0,.6);color:#fff;border-radius:12px;padding:8px 12px 10px;font-size:13px;line-height:1.4;pointer-events:none;opacity:0;transition:opacity .4s;z-index:2;overflow:hidden}#cap b{display:block;color:#ffd54a;margin-bottom:2px}#pg{position:absolute;left:0;bottom:0;height:3px;background:#ffd54a;width:0}#rp{position:absolute;right:10px;top:8px;z-index:2;box-shadow:0 2px 8px rgba(0,0,0,.25)}.bar{position:absolute;left:0;right:0;height:0;background:#000;transition:height .5s;pointer-events:none;z-index:1}#vw.cine .bar{height:6%}
</style></head><body>
<canvas id="g"></canvas><div id="vg"></div><button id="mu">🎵</button><div id="ac"><button id="kk">🦵 Đá cây (F)</button><button id="sr">🤲 Lục tìm (E)</button><button id="it"></button></div><div id="mn"></div><div id="ts"></div>
<div class="hud">🌴 Vườn Dừa Việt Nam · Chill &amp; dạo chơi<b id="cn" hidden>0</b></div><div id="fl"></div><div id="tt">Chill thôi nào 🌴</div><button id="sk">Bỏ qua ⏭</button>
<div id="hint">Di chuyển: WASD / phím mũi tên hoặc cần điều khiển · Nhìn quanh: kéo chuột / ngón tay · F đá cây · E lục dừa · Q vật phẩm</div>
<div id="js"><div id="kn"></div></div>
<div id="ask"><b>Cây dừa: xem thông tin?</b><button class="yes" id="y">Có</button> <button id="n">Không</button></div>
<div id="pn"><div id="hd"><h2>🥥 Cây dừa – <i>Cocos nucifera</i></h2><button id="x" aria-label="Đóng">✕</button></div>
<div id="sb"></div><div id="vw"><button id="bt">⚛️: thông tin cụ thể</button><div id="tb"></div><canvas id="vc"></canvas><div class="bar" style="top:0"></div><div class="bar" style="bottom:0"></div><button id="rp">▶ Phát lại video</button><div id="cap"><b id="ct"></b><span id="cp"></span><i id="pg"></i></div></div>
<div id="pt"></div><div id="ds"></div></div>
<div id="st"><h1>🌴 Khám phá vườn dừa</h1><div>Đi bộ tới vòng sáng quanh mỗi cây dừa để học về cây.<br>Bật âm thanh để nghe gió và sóng biển.</div><button id="go">Bắt đầu</button></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const T=THREE,$=i=>document.getElementById(i);
let sd=7;const rnd=()=>(sd=sd*16807%2147483647)/2147483647;
const M=(c,o)=>new T.MeshLambertMaterial(Object.assign({color:c},o||{}));
const E=(m,x,y,z,px,py,pz)=>{const s=new T.Mesh(new T.SphereGeometry(1,24,18),m);s.scale.set(x,y,z);s.position.set(px||0,py||0,pz||0);return s};
const rd=new T.WebGLRenderer({canvas:$('g'),antialias:true});rd.setPixelRatio(Math.min(devicePixelRatio,2));rd.shadowMap.enabled=true;rd.shadowMap.type=T.PCFSoftShadowMap;rd.toneMapping=T.ACESFilmicToneMapping;rd.toneMappingExposure=1.15;
const sc=new T.Scene();sc.background=new T.Color(0x8fd3f4);sc.fog=new T.Fog(0xe9efe6,60,230);
const cam=new T.PerspectiveCamera(65,1,.1,500);
sc.add(new T.HemisphereLight(0xcfe8ff,0x7a9a3a,.6));
const sun=new T.DirectionalLight(0xffe2a8,1.9);sun.position.set(-40,70,30);sun.castShadow=true;sun.shadow.mapSize.set(2048,2048);
Object.assign(sun.shadow.camera,{left:-60,right:60,top:60,bottom:-60,far:220});sun.shadow.bias=-.0004;sun.shadow.normalBias=.05;sun.shadow.radius=3;sc.add(sun);
// ---- fronds & coconut tree
const fgs={};
function frondGeo(L){if(fgs[L])return fgs[L];const N=38,v=[],c=[],P=t=>new T.Vector3(L*t,L*(.3*t-.42*t*t),0);
for(let i=0;i<N;i++){const t=i/N,A=P(t),B=P(t+1/N),Ls=L*.3*Math.sin(Math.PI*(.1+.9*t));
for(const s of[-1,1]){const k=A.clone().add(new T.Vector3(Ls*.4,-Ls*.5,s*Ls*.85));
v.push(A.x,A.y,A.z,B.x,B.y,B.z,k.x,k.y,k.z);for(let j=0;j<3;j++)c.push(.16,j==2?.42:.6,.12)}}
const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(v,3));g.setAttribute('color',new T.Float32BufferAttribute(c,3));g.computeVertexNormals();return fgs[L]=g}
function coco(H){const g=new T.Group(),m1=M(0x8a7458),m2=M(0x786350),ml=new T.MeshLambertMaterial({vertexColors:true,side:T.DoubleSide}),mf=M(0x9cbf3c),N=16,bend=H*.12,pts=[];
for(let i=0;i<=N;i++){const t=i/N;pts.push(new T.Vector3(bend*t*t,H*t,0))}
for(let i=0;i<N;i++){const a=pts[i],b=pts[i+1],t=i/N,r1=.4-.17*t+(t<.1?.3*(1-t/.1):0),r2=.4-.17*(t+1/N)+(t<.1?.3*(1-(t+1/N)/.1):0),d=b.clone().sub(a);
const s=new T.Mesh(new T.CylinderGeometry(Math.max(r2,.2),r1,d.length(),9),i%2?m1:m2);s.position.copy(a).add(b).multiplyScalar(.5);s.quaternion.setFromUnitVectors(new T.Vector3(0,1,0),d.normalize());s.castShadow=true;g.add(s)}
const cr=new T.Group();cr.position.copy(pts[N]);g.add(cr);const L=Math.min(6,H*.32),n=16;
for(let k=0;k<n;k++){const f=new T.Mesh(frondGeo(L),ml);f.rotation.order='YZX';f.rotation.y=k/n*6.283+rnd()*.3;f.userData.z0=f.rotation.z=(k%2?.55:.05)+rnd()*.3-.2;f.userData.ph=rnd()*6;f.castShadow=true;cr.add(f)}
for(let k=0;k<9;k++){const a=k/9*6.283,s=E(mf,.3,.38,.3,Math.cos(a)*.55,-.35-rnd()*.2,Math.sin(a)*.55);s.castShadow=true;cr.add(s)}
g.userData={cr,parts:{trunk:[m1,m2],leaves:[ml],fruit:[mf]},ph:rnd()*6};return g}
function sway(g,t){const cr=g.userData.cr,p=g.userData.ph;const s=g.userData.sk||0;if(s>.002)g.userData.sk=s*Math.pow(.12,DT);g.rotation.x=Math.sin(t*31)*s*.06;g.rotation.z=Math.cos(t*27)*s*.06;cr.rotation.z=Math.sin(t*1.4+p)*.035+Math.sin(t*19)*s*.05;cr.rotation.x=Math.sin(t*1.1+p)*.02;
for(const f of cr.children)if(f.userData.z0!==undefined)f.rotation.z=f.userData.z0+Math.sin(t*2.6+f.userData.ph)*(.06+s*.35)+Math.sin(t*33+f.userData.ph)*s*.12}
// ---- environment
const cv=document.createElement('canvas');cv.width=cv.height=128;let cx=cv.getContext('2d');cx.fillStyle='#55a03c';cx.fillRect(0,0,128,128);
for(let i=0;i<900;i++){cx.fillStyle=`hsl(${85+rnd()*30},${45+rnd()*25}%,${30+rnd()*22}%)`;cx.fillRect(rnd()*128,rnd()*128,2,3)}
const gt=new T.CanvasTexture(cv);gt.wrapS=gt.wrapT=T.RepeatWrapping;gt.repeat.set(26,26);
const grass=new T.Mesh(new T.PlaneGeometry(90,90),new T.MeshLambertMaterial({map:gt}));grass.rotation.x=-Math.PI/2;grass.receiveShadow=true;sc.add(grass);
const out=new T.Mesh(new T.PlaneGeometry(400,400),M(0x5fa83e));out.rotation.x=-Math.PI/2;out.position.y=-.05;sc.add(out);
const sand=new T.Mesh(new T.BoxGeometry(34,.3,400),M(0xf0dca8));sand.position.set(-63,-.1,0);sand.receiveShadow=true;sc.add(sand);
const seaG=new T.PlaneGeometry(260,300,30,40),sea=new T.Mesh(seaG,new T.MeshPhongMaterial({color:0x1fb5c9,shininess:90,transparent:true,opacity:.92}));sea.rotation.x=-Math.PI/2;sea.position.set(-197,-.15,0);sc.add(sea);
const box=(w,h,d,c,x,y,z)=>{const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(c));m.position.set(x,y,z);m.castShadow=m.receiveShadow=true;sc.add(m);return m};
box(3,.06,88,0xe3d6b8,0,.03,0);box(88,.06,3,0xe3d6b8,0,.04,0);box(3,.06,11,0xe3d6b8,30,.05,-2.5);
// fence
const wood=0xa87b4f,posts=new T.InstancedMesh(new T.BoxGeometry(.25,1.5,.25),M(wood),88),dm=new T.Object3D();let pi=0;
for(let i=-22;i<22;i++){const q=i*4;[[q,-44],[q,44],[-44,q],[44,q]].forEach(([x,z])=>{dm.position.set(x,.75,z);dm.updateMatrix();posts.setMatrixAt(pi++,dm.matrix)})}
posts.castShadow=true;sc.add(posts);
for(const y of[.55,1.1]){box(88,.1,.1,wood,0,y,-44);box(88,.1,.1,wood,0,y,44);box(.1,.1,88,wood,-44,y,0);box(.1,.1,88,wood,44,y,0)}
// shrubs
const sh=new T.InstancedMesh(new T.SphereGeometry(1,8,6),M(0x2f7d32),64);for(let i=0;i<64;i++){const s=i%4,q=-40+rnd()*80,r=42.4-rnd()*1.2,x=s<2?q:(s==2?-r:r),z=s<2?(s?r:-r):q,k=.7+rnd()*.7;dm.position.set(x,k*.6,z);dm.scale.set(k*1.3,k,k*1.3);dm.updateMatrix();sh.setMatrixAt(i,dm.matrix)}sc.add(sh);dm.scale.set(1,1,1);
// villa
box(14,5,9,0xfaf3e3,30,2.5,13);const roof=new T.Mesh(new T.ConeGeometry(10.6,3.2,4),M(0xc4572f));roof.rotation.y=Math.PI/4;roof.position.set(30,6.6,13);roof.scale.set(1.12,1,.74);roof.castShadow=true;sc.add(roof);
box(3,3.4,.2,0x6b4a2f,30,1.7,8.45);for(const x of[24.5,35.5])box(2.4,2,.2,0x9fd8ee,x,2.6,8.45);box(14,.3,3,0xd9c9a3,30,.15,6.5);
for(const x of[23.5,36.5])box(.4,3.4,.4,0xfaf3e3,x,1.7,5.2);
box(8,.12,5,0x27b4d6,16,.06,12);box(8.6,.2,5.6,0xf5efe0,16,.03,12);
for(let i=0;i<24;i++){const f=E(M([0xff6f91,0xffd54a,0xff8c42,0xffffff][i%4]),.18,.18,.18,22+rnd()*18,.2,19+rnd()*4);sc.add(f)}
box(14,.7,.7,0x2f7d32,30,.35,19.5);
// beach loungers & umbrellas
for(let i=0;i<3;i++){const z=10+i*5;box(1,.35,2.2,0xffffff,-41,.2,z);const u=new T.Mesh(new T.ConeGeometry(1.9,.7,10),M(i%2?0xff6f91:0xffd54a));u.position.set(-41,2.6,z);u.castShadow=true;sc.add(u);box(.08,2.4,.08,0xeeeeee,-41,1.3,z)}
// trees
const TP=[[-30,-28],[-8,-32],[26,-30],[-34,-4],[-14,-13],[14,-14],[-30,24],[-8,26],[14,32],[37,-6]],trees=[],rings=[],found=new Set();
TP.forEach(([x,z],i)=>{const t=coco(15+rnd()*5);t.position.set(x,0,z);t.rotation.y=rnd()*6.28;sc.add(t);trees.push(t);
const r=new T.Mesh(new T.RingGeometry(4.2,5,48),new T.MeshBasicMaterial({color:0xffe066,transparent:true,side:T.DoubleSide,depthWrite:false}));r.rotation.x=-Math.PI/2;r.position.set(x,.1,z);sc.add(r);
const d=new T.Mesh(new T.CircleGeometry(4.2,40),new T.MeshBasicMaterial({color:0xfff3a0,transparent:true,opacity:.13,depthWrite:false}));d.rotation.x=-Math.PI/2;d.position.set(x,.09,z);sc.add(d);rings.push(r)});
// sun sprite
const sg=document.createElement('canvas');sg.width=sg.height=128;cx=sg.getContext('2d');const gr=cx.createRadialGradient(64,64,0,64,64,64);gr.addColorStop(0,'rgba(255,255,240,1)');gr.addColorStop(.25,'rgba(255,230,140,.7)');gr.addColorStop(1,'rgba(255,200,80,0)');cx.fillStyle=gr;cx.fillRect(0,0,128,128);
const ss=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(sg),blending:T.AdditiveBlending,fog:false,depthWrite:false}));ss.position.copy(sun.position).multiplyScalar(3.2);ss.scale.set(120,120,1);sc.add(ss);
// wind vfx
const WN=140,wp=new Float32Array(WN*6),wb=[];for(let i=0;i<WN;i++)wb.push([rnd()*90-45,1+rnd()*12,rnd()*90-45,rnd()*6]);
const wg=new T.BufferGeometry();wg.setAttribute('position',new T.BufferAttribute(wp,3));sc.add(new T.LineSegments(wg,new T.LineBasicMaterial({color:0xffffff,transparent:true,opacity:.55})));
const LN=70,lp=new Float32Array(LN*3),lb=[];for(let i=0;i<LN;i++)lb.push([rnd()*90-45,1+rnd()*9,rnd()*90-45,rnd()*6]);
const lg=new T.BufferGeometry();lg.setAttribute('position',new T.BufferAttribute(lp,3));sc.add(new T.Points(lg,new T.PointsMaterial({color:0xffb7cc,size:.3})));
// ---- player
const P={x:0,z:4,yaw:Math.PI,pit:-.05},K={};let jx=0,jz=0,panelOpen=false,cur=-1,askOn=false;const dis={};
addEventListener('keydown',e=>K[e.code]=1);addEventListener('keyup',e=>K[e.code]=0);
let drag=null;const cvs=$('g');
cvs.addEventListener('pointerdown',e=>{drag={x:e.clientX,y:e.clientY};cvs.setPointerCapture(e.pointerId)});
cvs.addEventListener('pointermove',e=>{if(!drag)return;P.yaw-=(e.clientX-drag.x)*.005;P.pit=Math.max(-1.1,Math.min(1.1,P.pit-(e.clientY-drag.y)*.004));drag={x:e.clientX,y:e.clientY}});
cvs.addEventListener('pointerup',()=>drag=null);
const js=$('js'),kn=$('kn');if(matchMedia('(pointer:coarse)').matches)js.style.display='block';
function jm(e){const r=js.getBoundingClientRect();let dx=e.clientX-r.left-60,dy=e.clientY-r.top-60,l=Math.hypot(dx,dy);if(l>45){dx*=45/l;dy*=45/l}kn.style.left=40+dx+'px';kn.style.top=40+dy+'px';jx=dx/45;jz=dy/45}
js.addEventListener('pointerdown',e=>{js.setPointerCapture(e.pointerId);jm(e)});js.addEventListener('pointermove',e=>{if(e.buttons||e.pointerType=='touch')jm(e)});
js.addEventListener('pointerup',()=>{jx=jz=0;kn.style.left=kn.style.top='40px'});
// ---- audio
let ac;function audio(){if(ac)return;try{ac=new(window.AudioContext||webkitAudioContext)()}catch(e){return}
const nb=ac.createBuffer(1,ac.sampleRate*2,ac.sampleRate),d=nb.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;
const mk=(f,q,ty,gv,lf,lg)=>{const s=ac.createBufferSource();s.buffer=nb;s.loop=true;const fl=ac.createBiquadFilter();fl.type=ty;fl.frequency.value=f;fl.Q.value=q;const gn=ac.createGain();gn.gain.value=gv;s.connect(fl);fl.connect(gn);gn.connect(ac.destination);const o=ac.createOscillator(),og=ac.createGain();o.frequency.value=lf;og.gain.value=lg;o.connect(og);og.connect(gn.gain);o.start();s.start()};
mk(500,.7,'bandpass',.11,.15,.07);mk(1400,1,'bandpass',.035,.3,.03);mk(450,.3,'lowpass',.1,.12,.07);
setInterval(()=>{if(rnd()<.6)return;const o=ac.createOscillator(),g=ac.createGain(),t=ac.currentTime;o.frequency.setValueAtTime(2400,t);o.frequency.exponentialRampToValueAtTime(3600,t+.12);g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(.05,t+.03);g.gain.exponentialRampToValueAtTime(.0001,t+.2);o.connect(g);g.connect(ac.destination);o.start(t);o.stop(t+.22)},3500)}
$('go').onclick=()=>{audio();music();$('st').style.display='none';intro.on=true;$('sk').style.display='block'};
// ---- info data
const ROWS=[["Tên Việt Nam","Dừa (cây dừa)"],["Tên khoa học","Cocos nucifera L. (Linnaeus, 1753)"],["Giới","Thực vật (Plantae)"],["Lớp","Một lá mầm (Liliopsida)"],["Bộ","Cau (Arecales)"],["Họ","Cau (Arecaceae / Palmae)"],["Phân họ · Tông","Arecoideae · Cocoseae"],["Chi","Cocos – chi đơn loài, loài duy nhất còn tồn tại là dừa"],["Nguồn gốc","Vùng Đông Nam Á – Tây Thái Bình Dương (Indo-Malaya, Melanesia); quả nổi trôi biển và con người đưa đi khắp vùng nhiệt đới. Nguồn gốc chính xác còn tranh luận."],["Môi trường sống","Bờ biển nhiệt đới, đất cát tơi xốp thoát nước tốt, nắng đầy đủ, nhiệt độ ~27 °C, mưa 1.500–2.500 mm/năm, chịu mặn tốt"],["Phân bố ở VN","Tập trung ở Đồng bằng sông Cửu Long (Bến Tre – “xứ dừa”, Trà Vinh, Tiền Giang) và duyên hải miền Trung"],["Thân","Thân trụ không phân nhánh, cao 20–30 m, cong nhẹ theo gió; rễ chùm"],["Lá","Kép lông chim, dài 4–6 m, gồm 150–200 lá chét dài 60–90 cm"],["Quả","Quả hạch có xơ gồm 3 lớp: vỏ ngoài – xơ (trung quả bì) – sọ cứng (nội quả bì, có 3 “mắt”); chứa cơm dừa và nước dừa"],["Vòng đời","Ra quả sau 6–10 năm (giống lùn 3–4 năm); sống 60–80 năm"],["Công dụng","Nước, cơm, dầu dừa, xơ, gáo, gỗ thân, lá lợp nhà…"],["Vai trò sinh thái","Giữ cát và chắn sóng, gió ven biển; tạo bóng mát; quả/hoa nuôi côn trùng, chim, dơi"],["Nguồn","Wikipedia (Cocos nucifera; Dừa) và tài liệu tìm trên Google"]];
const ST=[
{n:"Hạt giống",i:"Quả dừa chín (khoảng 12 tháng) rụng xuống. Phôi nằm dưới một trong 3 “mắt” của sọ dừa; cơm và nước dừa là kho dinh dưỡng nuôi phôi. Lớp xơ giúp quả nổi, trôi theo biển đến bờ mới.",p:[["Vỏ + xơ dừa","Vỏ ngoài và lớp xơ dày: bảo vệ, chống va đập, giúp quả nổi trên nước biển."],["Sọ dừa","Nội quả bì cứng màu nâu với 3 mắt; mắt mềm là nơi chồi mầm nhú ra."],["Cơm + nước dừa","Nội nhũ: cơm dừa và nước dừa cung cấp năng lượng cho phôi."],["Phôi","Phôi nhỏ nằm dưới một mắt dừa – nơi cây con sẽ bắt đầu."]]},
{n:"Nảy mầm & bén rễ",i:"Nằm trên đất ẩm 3–6 tháng, phôi phá mắt dừa. Chồi mầm vươn lên, rễ đầu tiên đâm sâu xuống đất để neo giữ và hút nước, trong khi hạt vẫn nuôi cây.",p:[["Hạt dừa","Vẫn là nguồn dự trữ dinh dưỡng của cây mầm."],["Rễ mầm","Rễ chùm đầu tiên đâm xuống đất, hút nước và neo cây."],["Chồi mầm","Mầm màu vàng nhạt hướng lên ánh sáng."],["Đất","Đất cát ẩm, tơi xốp, thoát nước tốt."]]},
{n:"Cây con",i:"Sau vài tháng, lá đầu tiên xuất hiện, ban đầu nguyên rồi xẻ thành các lá chét. Một cơ quan hút trong hạt chuyển cơm dừa thành chất nuôi cây. Rễ chùm lan rộng.",p:[["Lá non","Lá quang hợp, tạo đường nuôi cây; dần xẻ thùy."],["Thân non","Thân ngắn gốc phình, chưa vươn cao."],["Rễ","Rễ chùm mọc thêm, hút nước và muối khoáng."],["Hạt mẹ","Cung cấp dinh dưỡng trong vài năm đầu."]]},
{n:"Cây trưởng thành",i:"Cây cao 20–30 m (mô hình này thu nhỏ), tán lá kép lông chim dài 4–6 m, ra hoa và quả quanh năm. Thân giữ nước và dẫn dinh dưỡng; rễ chùm bám chắc trên đất cát ven biển.",p:[["Thân","Thân trụ không phân nhánh, vết sẹo cuống lá tạo thành vòng; uốn mềm trong gió."],["Lá","Lá kép lông chim quang hợp, thoát hơi nước, che bóng cho hệ sinh thái bên dưới."],["Quả","Mỗi buồng có nhiều quả; cung cấp thức ăn, nước uống và là phương tiện phát tán hạt trôi biển."],["Rễ","Hàng nghìn rễ chùm bám đất cát, giữ bờ khỏi xói mòn."]]}];
// ---- viewer
const vc=$('vc'),rv=new T.WebGLRenderer({canvas:vc,antialias:true,alpha:true});rv.setPixelRatio(Math.min(devicePixelRatio,2));
const vs=new T.Scene(),vcam=new T.PerspectiveCamera(45,1,.1,200);vs.add(new T.HemisphereLight(0xffffff,0x88aa66,1));const vl=new T.DirectionalLight(0xffffff,.9);vl.position.set(5,10,8);vs.add(vl);
let vg=null,parts=[],stage=3,spin=true,t0=0;
const tube=(a,b,c,r,m)=>new T.Mesh(new T.TubeGeometry(new T.QuadraticBezierCurve3(new T.Vector3(...a),new T.Vector3(...b),new T.Vector3(...c)),10,r,5),m);
function build(s){const g=new T.Group(),ms=[],sm=M(0x6b4423,{transparent:true,opacity:.5}),rm=M(0xe9dcb0),sd2=M(0x7a6a30),sh2=M(0x4a2c17,{transparent:true,opacity:.35}),ct=[0,.6,0];
if(s==0){const hu=M(0x9a8f3c,{transparent:true,opacity:.4}),me=M(0xfaf6e8),wa=M(0x9fd8ee,{transparent:true,opacity:.85}),em=M(0xe8a53a);
g.add(E(hu,1.5,1.9,1.4),E(sh2,1.15,1.45,1.08),E(me,.95,1.25,.9),E(wa,.6,.9,.55),E(em,.2,.2,.2,.35,1.15,.3));for(const[x,z]of[[0,.9],[.7,-.5],[-.7,-.5]])g.add(E(M(0x1e120a),.14,.14,.14,x*1.0,1.3,z*.85));
ms.push([hu],[sh2],[me,wa],[em]);cmv=[8,.3]}
if(s==1){const b=new T.Mesh(new T.BoxGeometry(8,3,6),sm);b.position.y=-1.5;g.add(b);const sd3=E(sd2,1.4,.9,.9,0,.2,0);g.add(sd3);
const rts=[];for(let i=0;i<6;i++){const a=i/6*6.28;rts.push(tube([-.4,-.5,0],[Math.cos(a)*1,-1.6,Math.sin(a)*1],[Math.cos(a)*1.6,-2.7,Math.sin(a)*1.6],.07,rm))}rts.forEach(r=>g.add(r));
const sp=new T.Mesh(new T.ConeGeometry(.2,1.4,8),M(0xe8e08a));sp.position.set(.9,1.2,0);g.add(sp);ms.push([sd2],[rm],[sp.material],[sm]);cmv=[9,0]}
if(s==2){const b=new T.Mesh(new T.BoxGeometry(8,3,6),sm);b.position.y=-1.5;g.add(b);g.add(E(sd2,1.1,.8,.8,0,.15,0));
const lm=new T.MeshLambertMaterial({vertexColors:true,side:T.DoubleSide});for(let k=0;k<4;k++){const f=new T.Mesh(frondGeo(2.4),lm);f.rotation.order='YZX';f.rotation.y=k*1.57+.4;f.rotation.z=.7+k%2*.3;f.position.set(.3,.8,0);g.add(f)}
const st2=new T.Mesh(new T.CylinderGeometry(.15,.25,.9,8),M(0xb9cf7a));st2.position.set(.3,.6,0);g.add(st2);
for(let i=0;i<6;i++){const a=i/6*6.28;g.add(tube([-.4,-.5,0],[Math.cos(a)*1.4,-1.5,Math.sin(a)*1.4],[Math.cos(a)*2.4,-2.7,Math.sin(a)*2.4],.07,rm))}
ms.push([lm],[st2.material],[rm],[sd2]);cmv=[11,1]}
if(s==3){const tr=coco(16);g.add(tr);const d=new T.Mesh(new T.CylinderGeometry(6,6,3,24),sm);d.position.y=-1.5;g.add(d);
const rts=[];for(let i=0;i<14;i++){const a=i/14*6.28;g.add(tube([0,-.2,0],[Math.cos(a)*2.5,-1.1,Math.sin(a)*2.5],[Math.cos(a)*4.5,-2.7,Math.sin(a)*4.5],.09,rm))}
const q=tr.userData.parts;ms.push(q.trunk,q.leaves,q.fruit,[rm]);g.userData.tr=tr;cmv=[32,9]}
g.userData.cam=cmv;return{g,ms}}
let cam_,cmv=[8,0];
function setStage(s){stage=s;if(vg)vs.remove(vg);const b=build(s);vg=b.g;vs.add(vg);parts=b.ms;const d=ST[s];
$('sb').innerHTML=ST.map((x,i)=>`<button data-s="${i}" class="${i==s?'on':''}">${i+1}. ${x.n}</button>`).join('<i>—</i>');
$('sb').querySelectorAll('button').forEach(b=>b.onclick=()=>setStage(+b.dataset.s));
$('pt').innerHTML=d.p.map((p,i)=>`<button data-p="${i}">${p[0]}</button>`).join('');
$('pt').querySelectorAll('button').forEach(b=>b.onclick=()=>pick(+b.dataset.p));
$('ds').innerHTML=`<b>Giai đoạn ${s+1}: ${d.n}.</b> ${d.i}`;vg.rotation.y=0;const c=vg.userData.cam;vcam.position.set(0,c[1]+c[0]*.3,c[0]);vcam.lookAt(0,c[1],0);playVid(-1)}
function pick(i){const d=ST[stage];parts.forEach(a=>a.forEach(m=>m.emissive&&m.emissive.setHex(0)));parts[i].forEach(m=>m.emissive&&m.emissive.setHex(0x3a7a2a));
$('pt').querySelectorAll('button').forEach((b,j)=>b.className=j==i?'on':'');$('ds').innerHTML=`<b>${d.p[i][0]}.</b> ${d.p[i][1]}`;playVid(i)}
$('bt').onclick=()=>{const t=$('tb');if(t.style.display=='block'){t.style.display='none';return}t.innerHTML='<table>'+ROWS.map(r=>`<tr><td>${r[0]}</td><td>${r[1]}</td></tr>`).join('')+'</table>';t.style.display='block'};
let vd=null;vc.addEventListener('pointerdown',e=>{vd=e.clientX;vc.setPointerCapture(e.pointerId)});vc.addEventListener('pointermove',e=>{if(vd!==null&&vg&&!vid){vg.rotation.y+=(e.clientX-vd)*.01;vd=e.clientX}});vc.addEventListener('pointerup',()=>vd=null);
function sizeV(){const r=$('vw').getBoundingClientRect();rv.setSize(r.width,r.height,false);vcam.aspect=r.width/r.height;vcam.updateProjectionMatrix()}
function openP(){panelOpen=true;askHide();$('pn').style.display='flex';$('tb').style.display='none';sizeV();setStage(3)}
$('x').onclick=()=>{panelOpen=false;$('pn').style.display='none';dis[cur]=1};
function askHide(){askOn=false;$('ask').style.display='none'}
$('y').onclick=openP;
$('n').onclick=()=>{askHide();dis[cur]=1;const t=TP[cur],dx=P.x-t[0],dz=P.z-t[1],l=Math.hypot(dx,dz)||1;P.x=t[0]+dx/l*6.5;P.z=t[1]+dz/l*6.5};
// ---- loop
function resize(){rd.setSize(innerWidth,innerHeight,false);cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix();if(panelOpen)sizeV()}
addEventListener('resize',resize);resize();
let last=performance.now(),T0=0;
function loop(now){requestAnimationFrame(loop);const dt=Math.min((now-last)/1000,.05);last=now;T0+=dt;const t=T0;
if(!panelOpen&&!intro&&!cut){let f=(K.KeyW||K.ArrowUp?1:0)-(K.KeyS||K.ArrowDown?1:0)-jz,s=(K.KeyD?1:0)-(K.KeyA?1:0)+jx;if(K.ArrowLeft)P.yaw+=dt*1.8;if(K.ArrowRight)P.yaw-=dt*1.8;
const l=Math.hypot(f,s);if(l>1){f/=l;s/=l}const sp=7*dt,sy=Math.sin(P.yaw),cy=Math.cos(P.yaw);P.x+=(-sy*f+cy*s)*sp;P.z+=(-cy*f-sy*s)*sp;
P.x=Math.max(-42.5,Math.min(42.5,P.x));P.z=Math.max(-42.5,Math.min(42.5,P.z));
for(const[x,z]of TP){const dx=P.x-x,dz=P.z-z,d=Math.hypot(dx,dz);if(d<1){P.x=x+dx/d;P.z=z+dz/d}}
if(P.x>22.5&&P.x<37.5&&P.z>8&&P.z<18){const a=[P.x-22.5,37.5-P.x,P.z-8,18-P.z],m=Math.min(...a);if(m==a[0])P.x=22.5;else if(m==a[1])P.x=37.5;else if(m==a[2])P.z=8;else P.z=18}
// proximity
let near=-1;TP.forEach(([x,z],i)=>{const d=Math.hypot(P.x-x,P.z-z);if(d<5)near=i;else if(d>6.5)dis[i]=0});
if(near>=0&&!dis[near]&&!askOn){cur=near;askOn=true;$('ask').style.display='block';found.add(near);$('cn').textContent=found.size}
if(askOn&&near!=cur)askHide()}
if(intro)introStep(dt);else if(cut)cutStep(dt);else{cam.position.set(P.x,1.7,P.z);cam.rotation.set(P.pit,P.yaw,0,'YXZ')}if(SHK>.01&&!intro){cam.position.x+=Math.sin(et*70)*SHK;cam.position.y+=Math.cos(et*61)*SHK*.8;cam.rotateZ(Math.sin(et*45)*SHK*.05)}
trees.forEach(tr=>sway(tr,t));rings.forEach((r,i)=>{r.material.opacity=.55+.35*Math.sin(t*3+i)});
const sp=seaG.attributes.position;for(let i=0;i<sp.count;i++)sp.setZ(i,Math.sin(sp.getX(i)*.12+t*1.2)*.25+Math.cos(sp.getY(i)*.1+t)*.2);sp.needsUpdate=true;
for(let i=0;i<WN;i++){const b=wb[i];b[0]+=11*dt;if(b[0]>45)b[0]-=90;const y=b[1]+Math.sin(t*2+b[3])*.4;wp.set([b[0],y,b[2],b[0]-2.6,y,b[2]],i*6)}wg.attributes.position.needsUpdate=true;
for(let i=0;i<LN;i++){const b=lb[i];b[0]+=5*dt;if(b[0]>45)b[0]-=90;lp.set([b[0],b[1]+Math.sin(t*2+b[3])*.8,b[2]+Math.cos(t+b[3])*1.2],i*3)}lg.attributes.position.needsUpdate=true;
fxStep(dt);rd.render(sc,cam);
if(panelOpen){vidStep(dt);if(vd===null&&vg&&!vid)vg.rotation.y+=dt*.4;if(vg&&vg.userData.tr)sway(vg.userData.tr,t);rv.render(vs,vcam)}}
// ---- đồ hoạ chill: trời, mây, nắng, cỏ, bọt biển
const sky=new T.Mesh(new T.SphereGeometry(400,24,16),new T.ShaderMaterial({side:T.BackSide,depthWrite:false,vertexShader:'varying vec3 p;void main(){p=normalize(position);gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}',fragmentShader:'varying vec3 p;void main(){float h=clamp(p.y,0.,1.);vec3 c=mix(vec3(.95,.91,.8),vec3(.22,.55,.92),pow(h,.5));vec3 s=normalize(vec3(-40.,70.,30.));float d=max(dot(p,s),0.);c+=vec3(1.,.78,.45)*pow(d,10.)*.4+vec3(1.,.95,.8)*pow(d,250.);gl_FragColor=vec4(c,1.);}'}));sky.renderOrder=-1;sc.add(sky);
sea.material.color.set(0x12a9c8);sea.material.specular.set(0xffffff);
const cc=document.createElement('canvas');cc.width=cc.height=64;cx=cc.getContext('2d');const cg=cx.createRadialGradient(32,32,0,32,32,32);cg.addColorStop(0,'rgba(255,255,255,.95)');cg.addColorStop(1,'rgba(255,255,255,0)');cx.fillStyle=cg;cx.fillRect(0,0,64,64);const cT=new T.CanvasTexture(cc),clouds=[];
for(let i=0;i<10;i++){const c=new T.Sprite(new T.SpriteMaterial({map:cT,transparent:true,opacity:.75,fog:false,depthWrite:false}));c.position.set(rnd()*500-250,90+rnd()*50,rnd()*400-200);c.scale.set(80+rnd()*60,30+rnd()*14,1);sc.add(c);clouds.push(c)}
const rc=document.createElement('canvas');rc.width=16;rc.height=128;cx=rc.getContext('2d');const rg2=cx.createLinearGradient(0,0,0,128);rg2.addColorStop(0,'rgba(255,230,160,0)');rg2.addColorStop(.3,'rgba(255,230,160,.5)');rg2.addColorStop(1,'rgba(255,230,160,0)');cx.fillStyle=rg2;cx.fillRect(0,0,16,128);
const rt=new T.CanvasTexture(rc),sd3=sun.position.clone().normalize().negate(),rays=[];
for(let i=0;i<9;i++){const g=new T.Group(),w=4+rnd()*4,mt=new T.MeshBasicMaterial({map:rt,transparent:true,blending:T.AdditiveBlending,depthWrite:false,side:T.DoubleSide,opacity:.3,fog:false}),a=new T.Mesh(new T.PlaneGeometry(w,70),mt),b=new T.Mesh(new T.PlaneGeometry(w,70),mt);b.rotation.y=Math.PI/2;g.add(a,b);g.quaternion.setFromUnitVectors(new T.Vector3(0,1,0),sd3);g.position.set(rnd()*70-35,0,rnd()*70-35).addScaledVector(sd3,-30);sc.add(g);rays.push(mt)}
const GN=3500,gi=new T.InstancedMesh(new T.ConeGeometry(.07,.55,3),new T.MeshLambertMaterial({color:0xffffff}),GN),gcol=new T.Color();let gc=0;
while(gc<GN){const x=rnd()*86-43,z=rnd()*86-43;if(Math.abs(x)<2||Math.abs(z)<2||(x>21&&x<39&&z>5&&z<20)||(x>11&&x<21&&z>9&&z<15)||(x<-39&&z>8&&z<23))continue;dm.position.set(x,.25,z);dm.rotation.set((rnd()-.5)*.4,rnd()*6,(rnd()-.5)*.4);dm.scale.set(1,.7+rnd()*.9,1);dm.updateMatrix();gi.setMatrixAt(gc,dm.matrix);gcol.setHSL(.24+rnd()*.07,.5+rnd()*.2,.28+rnd()*.18);gi.setColorAt(gc,gcol);gc++}
dm.rotation.set(0,0,0);dm.scale.set(1,1,1);sc.add(gi);
const foam=new T.Mesh(new T.PlaneGeometry(3,300),new T.MeshBasicMaterial({color:0xffffff,transparent:true,opacity:.4,depthWrite:false}));foam.rotation.x=-Math.PI/2;foam.position.set(-78.5,.07,0);sc.add(foam);
const DN=90,dp=new Float32Array(DN*3),db=[];for(let i=0;i<DN;i++)db.push([rnd()*80-40,1+rnd()*9,rnd()*80-40,rnd()*6]);const dg=new T.BufferGeometry();dg.setAttribute('position',new T.BufferAttribute(dp,3));sc.add(new T.Points(dg,new T.PointsMaterial({color:0xffe9b0,size:.18,transparent:true,opacity:.8,blending:T.AdditiveBlending,depthWrite:false})));
let et=0;function envStep(dt){et+=dt;DT=dt;fx2(dt);ui();SHK*=Math.pow(.03,dt);clouds.forEach(c=>{c.position.x+=2*dt;if(c.position.x>260)c.position.x=-260});rays.forEach((m,i)=>m.opacity=.22+.14*Math.sin(et*.5+i*1.7));foam.material.opacity=.3+.2*Math.sin(et*1.3);foam.position.x=-78.5+Math.sin(et*.65)*.9;
for(let i=0;i<DN;i++){const b=db[i];b[0]+=.6*dt;if(b[0]>40)b[0]-=80;dp.set([b[0],b[1]+Math.sin(et*.8+b[3])*.6,b[2]+Math.cos(et*.6+b[3])*.6],i*3)}dg.attributes.position.needsUpdate=true}
// ---- nhạc nhẹ: Mi Mi Sol Mi Mi Sol Mi Sol Fa La Si
let mg;function music(){if(!ac||mg)return;mg=ac.createGain();const dl=ac.createDelay(1),fb=ac.createGain(),lp=ac.createBiquadFilter(),mm=ac.createGain();dl.delayTime.value=.42;fb.gain.value=.38;lp.type='lowpass';lp.frequency.value=2600;mm.gain.value=.22;mg.connect(mm);mm.connect(ac.destination);mg.connect(dl);dl.connect(lp);lp.connect(fb);fb.connect(dl);lp.connect(mm);
const B=.85,F={Mi:659.25,Sol:784,Fa:698.5,La:880,Si:987.8},mel=[['Mi',0,1],['Mi',1,1],['Sol',2,2],['Mi',4,1],['Mi',5,1],['Sol',6,2],['Mi',8,1],['Sol',9,1],['Fa',10,1],['La',11,1],['Si',12,3]],ch=[[130.8,164.8,196],[130.8,164.8,196],[174.6,220,261.6],[196,246.9,293.7]];
const tone=(f,t,d,v,h)=>{[1,2.01].forEach((m,i)=>{const o=ac.createOscillator(),g=ac.createGain();o.type=i?'sine':'triangle';o.frequency.value=f*m;g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(v*(i?.25:1),t+(h||.02));g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g);g.connect(mg);o.start(t);o.stop(t+d+.05)})};
const phrase=()=>{const t0=ac.currentTime+.1;mel.forEach(([n,b,l])=>tone(F[n],t0+b*B,l*B*1.3,.16));ch.forEach((c,i)=>c.forEach(f=>tone(f,t0+i*4*B,4*B*1.1,.05,.6)));setTimeout(phrase,16*B*1000)};phrase()}
$('mu').onclick=()=>{if(mg){mg.gain.value=mg.gain.value?0:1;$('mu').textContent=mg.gain.value?'🎵':'🔇'}};
// ---- cảnh cắt: rơi từ trên cao
const Tf=3.4,H0=80;let intro={t:0,on:false,landed:false};
const body=new T.Group(),bd=new T.Group();bd.position.y=-1;body.add(bd);
const jk=M(0xff6a1a),dk=M(0x24303a),skn=M(0xf1c6a0);
const bx=(w,h,d,m,x,y,z)=>{const a=new T.Mesh(new T.BoxGeometry(w,h,d),m);a.position.set(x,y,z);a.castShadow=true;bd.add(a);return a};
bx(.6,.8,.32,jk,0,1.15,0);bd.add(E(skn,.22,.24,.22,0,1.72,0));bx(.46,.12,.46,dk,0,1.92,0);bx(.5,.6,.16,dk,0,1.2,-.22);
const mk=(x,y,m,h)=>{const g=new T.Group();g.position.set(x,y,0);const a=new T.Mesh(new T.BoxGeometry(.2,h,.22),m);a.position.y=-h/2;a.castShadow=true;g.add(a);bd.add(g);return g};
const aL=mk(-.42,1.5,jk,.7),aR=mk(.42,1.5,jk,.7),lL=mk(-.15,.8,dk,.8),lR=mk(.15,.8,dk,.8);
body.position.set(0,H0+1,4);sc.add(body);
const SN=48,sbp=new Float32Array(SN*6),sbd=[];for(let i=0;i<SN;i++)sbd.push([rnd()*6.28,3+rnd()*7,rnd()*50-25,3+rnd()*4]);
const sg2=new T.BufferGeometry();sg2.setAttribute('position',new T.BufferAttribute(sbp,3));const stk=new T.LineSegments(sg2,new T.LineBasicMaterial({color:0xffffff,transparent:true,opacity:.6}));stk.frustumCulled=false;sc.add(stk);
const smc=document.createElement('canvas');smc.width=smc.height=64;cx=smc.getContext('2d');const g2=cx.createRadialGradient(32,32,0,32,32,32);g2.addColorStop(0,'rgba(215,205,190,.95)');g2.addColorStop(.6,'rgba(170,160,145,.5)');g2.addColorStop(1,'rgba(150,140,130,0)');cx.fillStyle=g2;cx.fillRect(0,0,64,64);const smT=new T.CanvasTexture(smc);
const smk=[],rks=[],rgs=[];
function boom(){if(!ac)return;const t=ac.currentTime,o=ac.createOscillator(),g=ac.createGain();o.frequency.setValueAtTime(110,t);o.frequency.exponentialRampToValueAtTime(28,t+.5);g.gain.setValueAtTime(.7,t);g.gain.exponentialRampToValueAtTime(.001,t+.7);o.connect(g);g.connect(ac.destination);o.start(t);o.stop(t+.8);
const b=ac.createBuffer(1,ac.sampleRate*.6,ac.sampleRate),d=b.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=(Math.random()*2-1)*Math.pow(1-i/d.length,2);const s=ac.createBufferSource();s.buffer=b;const f=ac.createBiquadFilter();f.type='lowpass';f.frequency.value=1800;const g3=ac.createGain();g3.gain.value=.5;s.connect(f);f.connect(g3);g3.connect(ac.destination);s.start(t)}
function impact(){intro.landed=true;stk.visible=false;body.position.set(0,1,4);
const fl=$('fl');fl.style.transition='none';fl.style.opacity=.85;requestAnimationFrame(()=>{fl.style.transition='opacity .7s';fl.style.opacity=0});
for(let i=0;i<38;i++){const a=rnd()*6.28,v=3+rnd()*6,s=new T.Sprite(new T.SpriteMaterial({map:smT,transparent:true,depthWrite:false,opacity:.8}));s.position.set(Math.cos(a)*1.2,.4+rnd()*.6,4+Math.sin(a)*1.2);s.scale.setScalar(2);sc.add(s);smk.push({s,v:[Math.cos(a)*v,1+rnd()*2.5,Math.sin(a)*v],a:0,l:2.8+rnd()*1.5})}
for(let i=0;i<46;i++){const r=.1+rnd()*.28,m=new T.Mesh(new T.DodecahedronGeometry(r),M([0x8a8378,0x6e6860,0x9a7b52,0x5a554e][i%4])),a=rnd()*6.28,v=3+rnd()*8;m.position.set(0,.3,4);m.castShadow=true;sc.add(m);rks.push({m,r,v:[Math.cos(a)*v,9+rnd()*9,Math.sin(a)*v],w:[rnd()*8,rnd()*8,rnd()*8],a:0})}
const rg=new T.Mesh(new T.RingGeometry(.8,1,40),new T.MeshBasicMaterial({color:0xffffff,transparent:true,side:T.DoubleSide,depthWrite:false}));rg.rotation.x=-Math.PI/2;rg.position.set(0,.12,4);sc.add(rg);rgs.push({m:rg,a:0});
const cr=new T.Mesh(new T.CircleGeometry(2.2,32),new T.MeshBasicMaterial({color:0x3b2a1c,transparent:true,opacity:.7,depthWrite:false}));cr.rotation.x=-Math.PI/2;cr.position.set(0,.06,4);sc.add(cr);boom()}
function fxStep(dt){envStep(dt);for(const q of smk){q.a+=dt;const k=q.a/q.l;if(k>=1){q.s.visible=false;continue}const p=q.s.position;p.x+=q.v[0]*dt;p.y+=q.v[1]*dt;p.z+=q.v[2]*dt;const d=Math.pow(.2,dt);q.v[0]*=d;q.v[2]*=d;q.v[1]*=Math.pow(.5,dt);q.s.scale.setScalar(2+q.a*3.2);q.s.material.opacity=.8*Math.pow(1-k,1.3)}
for(const q of rks){q.a+=dt;if(q.a>9){q.m.visible=false;continue}const p=q.m.position;q.v[1]-=22*dt;p.x+=q.v[0]*dt;p.y+=q.v[1]*dt;p.z+=q.v[2]*dt;if(p.y<q.r){p.y=q.r;q.v[1]=Math.abs(q.v[1])>1.2?-q.v[1]*.35:0;q.v[0]*=.7;q.v[2]*=.7;q.w=q.w.map(x=>x*.8)}q.m.rotation.x+=q.w[0]*dt;q.m.rotation.y+=q.w[1]*dt;q.m.rotation.z+=q.w[2]*dt}
for(const q of rgs){q.a+=dt;q.m.scale.setScalar(1+q.a*24);q.m.material.opacity=Math.max(0,.7*(1-q.a/.8))}}
const sstep=x=>x*x*(3-2*x);
function endIntro(){intro=null;P.x=0;P.z=4;P.yaw=Math.PI;P.pit=0;cam.fov=65;cam.updateProjectionMatrix();body.visible=false;$('sk').style.display='none';const tt=$('tt');tt.style.opacity=1;setTimeout(()=>tt.style.opacity=0,3500)}
function introStep(dt){if(intro.on)intro.t+=dt;const t=intro.t;
if(t<Tf){const k=t/Tf,y=H0*(1-k*k)+1;body.position.set(0,y,4);body.rotation.set(1.3+Math.sin(t*3)*.1,Math.sin(t*1.5)*.4,Math.sin(t*2)*.15);const w=Math.sin(t*14)*.25;aR.rotation.z=1.3+w;aL.rotation.z=-1.3-w;lL.rotation.z=-.3;lR.rotation.z=.3;
cam.position.set(Math.sin(t*.9)*3,y+4.5,-5);cam.lookAt(0,y,4);cam.fov=62+28*k;cam.updateProjectionMatrix();
if(intro.on){for(let i=0;i<SN;i++){const d=sbd[i];d[2]+=70*dt;if(d[2]>25)d[2]-=50;const x=Math.cos(d[0])*d[1],z=4+Math.sin(d[0])*d[1],yy=y+d[2];sbp.set([x,yy,z,x,yy-d[3],z],i*6)}sg2.attributes.position.needsUpdate=true}return}
if(!intro.landed)impact();const u=t-Tf,e=sstep(Math.max(0,Math.min(1,(u-.6)/2))),shk=Math.max(0,1-u/.9)*.5;
body.rotation.set(0,Math.PI,0);bd.scale.y=.72+.28*Math.min(1,u/.6);aR.rotation.z=.15;aL.rotation.z=-.15;lL.rotation.z=lR.rotation.z=0;body.visible=e<.6;
const qq=sstep(Math.min(1,u/.5)),ax=.24*(1-qq),ay=5.5-2.3*qq,az=-5-2*qq,am=.45*Math.exp(-u*4.5);
cam.position.set(ax*(1-e)+Math.sin(u*55)*am,ay*(1-e)+1.7*e+Math.cos(u*47)*am*1.2,az*(1-e)+4*e);cam.lookAt(0,1.2+.5*e,4+8*e);cam.rotateZ(Math.sin(u*38)*am*.04);cam.fov=90-25*Math.min(1,u);cam.updateProjectionMatrix();
if(u>=2.6)endIntro()}
$('sk').onclick=()=>{if(intro){intro.landed=true;stk.visible=false;endIntro()}};
// ---- kỹ năng: đá cây, lục dừa, chẻ, uống, ném
const NM={nut:'🥥 Quả dừa',half:'🥥 Dừa chẻ đôi (còn nước)',husk:'🟤 Xác & xơ dừa'},D={kick:2.9,search:2.5,split:2.8,drink:3.4,throw:3.4},nuts=[],pp=[];
let cut=null,SHK=0,DT=.016,inv=null,held=false,hm=null,nearT=-1,nearN=null,lastUI='';
sc.add(cam);
const knife=new T.Group(),kh=new T.Mesh(new T.BoxGeometry(.05,.16,.05),M(0x5a3a1e)),kb=new T.Mesh(new T.BoxGeometry(.1,.5,.015),M(0xd0d8de));kh.position.y=-.08;kb.position.y=-.41;knife.add(kh,kb);knife.position.y=-.7;knife.visible=false;aR.add(knife);
const lvG=new T.PlaneGeometry(.45,.13),lvM=M(0x3f8f2a,{side:T.DoubleSide}),bG=new T.SphereGeometry(1,5,4);
function mkItem(k){const g=new T.Group();if(k=='nut')g.add(E(M(0x8aa83a),.3,.4,.3));else{const mk=(r,c)=>{const s=new T.Mesh(new T.SphereGeometry(1,18,10,0,6.283,Math.PI/2,Math.PI/2),M(c,{side:T.DoubleSide}));s.scale.setScalar(r);return s};g.add(mk(.32,k=='husk'?0x8a6a3a:0x5d3f22));if(k=='half'){g.add(mk(.27,0xf7f2e2));const w=new T.Mesh(new T.CircleGeometry(.25,20),new T.MeshPhongMaterial({color:0xbfeaff,transparent:true,opacity:.85,shininess:90}));w.rotation.x=-Math.PI/2;w.position.y=-.03;g.add(w);g.userData.w=w}}return g}
function emit(m,x,y,z,v,g,life,grow){m.position.set(x,y,z);sc.add(m);pp.push({m,v,g,life,grow,a:0})}
function dust(x,y,z,n,sz,cl){for(let i=0;i<n;i++){const a=rnd()*6.28,v=1+rnd()*3,s=new T.Sprite(new T.SpriteMaterial({map:smT,transparent:true,depthWrite:false,opacity:.7,color:cl||0xffffff}));s.scale.setScalar(sz);emit(s,x+Math.cos(a)*.3,y,z+Math.sin(a)*.3,[Math.cos(a)*v,.5+rnd()*1.5,Math.sin(a)*v],-.2,1.2+rnd(),1.6)}}
function bits(x,y,z,n,col,sz,sp){const mt=new T.MeshBasicMaterial({color:col});for(let i=0;i<n;i++){const m=new T.Mesh(bG,mt);m.scale.setScalar(sz);emit(m,x,y,z,[(rnd()-.5)*sp,2+rnd()*sp,(rnd()-.5)*sp],-16,1.4,0)}}
function leaves(tr,n){const w=new T.Vector3();tr.userData.cr.getWorldPosition(w);for(let i=0;i<n;i++){const m=new T.Mesh(lvG,lvM);m.userData.sp=1;emit(m,w.x+(rnd()-.5)*5,w.y-.3-rnd()*1.5,w.z+(rnd()-.5)*5,[(rnd()-.5)*2,-.5,(rnd()-.5)*2],-2.2,6,0)}}
function rng(x,z){const r=new T.Mesh(new T.RingGeometry(.8,1,40),new T.MeshBasicMaterial({color:0xfff2c0,transparent:true,side:T.DoubleSide,depthWrite:false}));r.rotation.x=-Math.PI/2;r.position.set(x,.13,z);sc.add(r);rgs.push({m:r,a:0})}
function nz(d,f,ty,v,fe){if(!ac)return;const b=ac.createBuffer(1,ac.sampleRate*d,ac.sampleRate),a=b.getChannelData(0);for(let i=0;i<a.length;i++)a[i]=(Math.random()*2-1)*Math.pow(1-i/a.length,fe||2);const s=ac.createBufferSource();s.buffer=b;const fl=ac.createBiquadFilter();fl.type=ty;fl.frequency.value=f;const g=ac.createGain();g.gain.value=v;s.connect(fl);fl.connect(g);g.connect(ac.destination);s.start()}
function tn(f0,f1,d,v,ty){if(!ac)return;const t=ac.currentTime,o=ac.createOscillator(),g=ac.createGain();o.type=ty||'sine';o.frequency.setValueAtTime(f0,t);o.frequency.exponentialRampToValueAtTime(f1,t+d);g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(g);g.connect(ac.destination);o.start(t);o.stop(t+d+.02)}
const thud=d=>{const k=Math.max(.3,1-d/35);tn(120,35,.5,.9*k);nz(.45,500,'lowpass',.7*k,2)},rustle=()=>nz(.9,3500,'bandpass',.3,.6),crack=()=>{nz(.15,2500,'highpass',.8,3);tn(320,110,.12,.4,'square')};
function toast(s){const e=$('ts');e.textContent=s;e.style.opacity=1;clearTimeout(e._t);e._t=setTimeout(()=>e.style.opacity=0,2800)}
function dropNut(tr){const w=new T.Vector3();tr.userData.cr.getWorldPosition(w);const m=mkItem('nut'),a=rnd()*6.28,v=1+rnd()*2.5;m.position.set(w.x+Math.cos(a)*.6,w.y-.6,w.z+Math.sin(a)*.6);sc.add(m);nuts.push({m,v:[Math.cos(a)*v,1,Math.sin(a)*v],st:0});if(nuts.length>14){const o=nuts.shift();sc.remove(o.m)}}
function treeHit(i,s){const tr=trees[i],ud=tr.userData,[x,z]=TP[i];ud.sk=Math.max(ud.sk||0,s);if(ud.n===undefined)ud.n=6;dust(x,.4,z,9,1.3,0xd8c9a8);leaves(tr,18);rng(x,z);const d=Math.hypot(P.x-x,P.z-z);SHK=Math.max(SHK,.5*s*Math.max(.25,1-d/35));thud(d);setTimeout(rustle,150);const k=Math.min(ud.n,1+(rnd()<.5?1:0));ud.n-=k;for(let j=0;j<k;j++)setTimeout(()=>dropNut(tr),200+j*250)}
setInterval(()=>trees.forEach(t=>{const u=t.userData;u.n=Math.min(6,(u.n===undefined?6:u.n)+1)}),30000);
function pose(a,b,c,d){aR.rotation.x=a;aL.rotation.x=b;lR.rotation.x=c;lL.rotation.x=d;aR.rotation.z=.15;aL.rotation.z=-.15;lR.rotation.z=lL.rotation.z=0}
function showHeld(){if(hm){cam.remove(hm);hm=null}if(held&&inv){hm=mkItem(inv);hm.scale.setScalar(.8);hm.position.set(.33,-.32,-.7);hm.rotation.set(.3,0,.2);cam.add(hm)}}
function closeMenu(){$('mn').style.display='none'}
function itemPress(){if(!inv||cut||intro||panelOpen)return;if($('mn').style.display=='flex'){closeMenu();return}if(!held){held=true;showHeld();toast('Đang cầm: '+NM[inv]+' — bấm lần nữa để chọn');return}
const o={nut:[['🔪 Chẻ dừa','split']],half:[['🥤 Uống nước dừa','drink']],husk:[['🎯 Ném vào thân dừa','throw']]}[inv],m=$('mn');m.innerHTML='<b>'+NM[inv]+'</b>'+o.map(a=>`<button class="yes" data-a="${a[1]}">${a[0]}</button>`).join('')+'<button data-a="put">Cất đi</button>';m.style.display='flex';m.querySelectorAll('button').forEach(b=>b.onclick=()=>menuPick(b.dataset.a))}
function pickTree(){let b=-1,bs=-9;const fx=-Math.sin(P.yaw),fz=-Math.cos(P.yaw);TP.forEach(([x,z],i)=>{const dx=x-P.x,dz=z-P.z,d=Math.hypot(dx,dz);if(d>32||d<1.5)return;const s=(dx*fx+dz*fz)/d*2-d/30;if(s>bs){bs=s;b=i}});return b}
function menuPick(a){closeMenu();if(a=='put'){held=false;showHeld();return}if(a=='throw'){const i=pickTree();if(i<0){toast('Không có cây dừa nào đủ gần để ném');return}startCut('throw',{i,tx:TP[i][0],tz:TP[i][1]});return}startCut(a,{})}
function doKick(){if(nearT<0||cut||intro||panelOpen)return;startCut('kick',{i:nearT,tx:TP[nearT][0],tz:TP[nearT][1]})}
function doSearch(){if(!nearN||cut||intro||panelOpen)return;startCut('search',{n:nearN,tx:nearN.m.position.x,tz:nearN.m.position.z})}
function startCut(type,o){askHide();closeMenu();cut=Object.assign({type,t:0,dur:D[type]},o);let fx,fz;if(o.tx!==undefined){fx=o.tx-P.x;fz=o.tz-P.z;const l=Math.hypot(fx,fz)||1;fx/=l;fz/=l}else{fx=-Math.sin(P.yaw);fz=-Math.cos(P.yaw)}cut.fx=fx;cut.fz=fz;cut.x0=P.x;cut.z0=P.z;body.visible=true;body.rotation.order='YXZ';body.rotation.set(0,Math.atan2(fx,fz),0);bd.scale.y=1;pose(0,0,0,0);body.position.set(P.x,1,P.z);if(hm)hm.visible=false}
function endCut(){const c=cut;cut=null;body.visible=false;bd.scale.y=1;body.rotation.set(0,0,0);pose(0,0,0,0);knife.visible=false;if(c.ex!==undefined){P.x=c.ex;P.z=c.ez}P.yaw=Math.atan2(-c.fx,-c.fz);P.pit=0;cam.fov=65;cam.updateProjectionMatrix();showHeld()}
function cutStep(dt){const c=cut,sl=c.sl&&c.t>c.sl[0]&&c.t<c.sl[1]?.35:1;c.t+=dt*sl;const t=c.t,fx=c.fx,fz=c.fz,sx=-fz,sz=fx,bp=body.position,cl=(k,a,b)=>Math.max(a,Math.min(b,k)),lp=(a,b,k)=>a+(b-a)*cl(k,0,1);
if(cam.fov<64.9){cam.fov+=(65-cam.fov)*Math.min(1,dt*5);cam.updateProjectionMatrix()}
if(c.type=='kick'){const[tx,tz]=TP[c.i];if(!c.set){c.set=1;c.sl=[.5,.95];P.x=tx-fx*2.3;P.z=tz-fz*2.3}
const w=cl(t/.5,0,1),st=cl((t-.5)/.12,0,1),rc=cl((t-1.5)/.5,0,1),q=1-rc;pose(-.6*w*q,.6*w*q,(.9*w-2.4*st)*q,0);bp.set(P.x+fx*.55*st*q,1,P.z+fz*.55*st*q);
if(t>=.55&&!c.fi){c.fi=1;treeHit(c.i,1);SHK=Math.max(SHK,.55);cam.fov=56}
cam.position.set(bp.x+sx*5.5+fx*1.2,2.2,bp.z+sz*5.5+fz*1.2);cam.lookAt(bp.x+fx*1.2,2.6,bp.z+fz*1.2)}
else if(c.type=='search'){const np=c.n.m.position;if(!c.set){c.set=1;c.ex=np.x-fx*1;c.ez=np.z-fz*1}
const cr=cl((t-.5)/.4,0,1);bp.set(lp(c.x0,c.ex,t/.6),1,lp(c.z0,c.ez,t/.6));body.rotation.x=.55*cr;bd.scale.y=1-.3*cr;pose(-1.3*cr+Math.sin(t*16)*.5*cr,-1.3*cr+Math.cos(t*16)*.5*cr,.3*cr,-.3*cr);
const qq=t*8|0;if(t>.8&&t<1.6&&qq!=c.q){c.q=qq;bits(np.x,.4,np.z,4,0x4f9a3a,.07,3);dust(np.x,.3,np.z,1,.8,0x9fcf6a);nz(.2,3000,'bandpass',.18,.5)}
if(t>1.5){np.y=.3+cl((t-1.5)/.5,0,1)*1.2}if(t>1.5&&!c.fi){c.fi=1;tn(500,900,.15,.25);inv='nut';held=false;showHeld();toast('Lục thấy một quả dừa! 🥥')}
if(t>2&&!c.fj){c.fj=1;sc.remove(c.n.m);nuts.splice(nuts.indexOf(c.n),1)}
cam.position.set(bp.x+sx*3.2-fx*.5,1.4,bp.z+sz*3.2-fz*.5);cam.lookAt(bp.x+fx*.4,.6,bp.z+fz*.4)}
else if(c.type=='split'){if(!c.set){c.set=1;c.sl=[.95,1.4];c.p=mkItem('nut');sc.add(c.p);knife.visible=true}
const w=cl(t/.6,0,1),st=cl((t-.9)/.12,0,1),hx=P.x+fx*.5,hz=P.z+fz*.5;bp.set(P.x,1,P.z);pose(-2.9*w+2.1*st,-1.1*w,0,0);if(!c.fi)c.p.position.set(hx,1.45,hz);
if(t>=1&&!c.fi){c.fi=1;sc.remove(c.p);crack();for(let s=-1;s<=1;s+=2){const h=mkItem('half');h.rotation.z=s*.3;emit(h,hx,1.4,hz,[sx*s*2.2+fx*.8,3,sz*s*2.2+fz*.8],-14,1.3,0)}bits(hx,1.4,hz,22,0xcdeeff,.06,5);dust(hx,1.4,hz,3,.8,0xffffff);SHK=.2;cam.fov=58}
cam.position.set(bp.x+sx*3+fx*1.2,1.9,bp.z+sz*3+fz*1.2);cam.lookAt(hx,1.3,hz);
if(t>2.7){inv='half';held=false;toast('Quả dừa đã chẻ đôi! Bấm vật phẩm để uống 🥤')}}
else if(c.type=='drink'){if(!c.set){c.set=1;c.p=mkItem('half');c.p.rotation.order='YXZ';c.p.rotation.y=Math.atan2(fx,fz);sc.add(c.p)}
const a=cl(t/.8,0,1),b=cl((t-.8)/1.2,0,1),off=.5-.14*a;c.p.position.set(P.x+fx*off,1.25+.37*a,P.z+fz*off);c.p.rotation.x=-1.9*b;c.p.userData.w.visible=b<.75;bp.set(P.x,1,P.z);body.rotation.x=-.22*b;pose(-1.5*a,-1.5*a,0,0);
[1.2,1.6,2,2.4].forEach((g,k)=>{if(t>=g&&(c.g||0)<=k){c.g=k+1;tn(260,140,.16,.3);bits(P.x+fx*.4,1.5,P.z+fz*.4,3,0xcdeeff,.04,1.5)}});
const d=3.2-.8*cl(t/3,0,1);cam.position.set(P.x+fx*d,1.8,P.z+fz*d);cam.lookAt(P.x,1.55,P.z);
if(t>3.3&&!c.fi){c.fi=1;sc.remove(c.p);inv='husk';held=false;toast('Ahhh… ngọt mát quá! 😋 Thử ném xác dừa vào thân cây xem')}}
else if(c.type=='throw'){const[tx,tz]=TP[c.i];if(!c.set){c.set=1;c.p=mkItem('husk');sc.add(c.p)}
const w=cl(t/.8,0,1),st=cl((t-.85)/.15,0,1);bp.set(P.x,1,P.z);pose(.9*w-3.1*st,-.3*w,0,0);
const sxp=P.x+fx*.1,syp=1.3+.3*w,szp=P.z+fz*.1,k=cl((t-1)/.8,0,1);
if(t>=.95&&!c.wh){c.wh=1;nz(.4,1500,'bandpass',.4,.3)}
if(!c.fi){const Tx=tx-fx*.5,Tz=tz-fz*.5;c.p.position.set(lp(sxp,Tx,k),lp(syp,3.2,k)+2.5*Math.sin(Math.PI*k),lp(szp,Tz,k));c.p.rotation.x+=dt*12;
if(t>=1.8){c.fi=1;sc.remove(c.p);bits(Tx,3.2,Tz,12,0x8a6a3a,.07,4);treeHit(c.i,1);trees.forEach((_,j)=>{if(j==c.i)return;const d=Math.hypot(TP[j][0]-tx,TP[j][1]-tz);if(d<26)setTimeout(()=>treeHit(j,1),150+d*38)});SHK=Math.max(SHK,.5)}}
cam.position.set(bp.x+sx*8,3,bp.z+sz*8);cam.lookAt((bp.x+tx)/2,2.8,(bp.z+tz)/2);
if(t>3.2&&!c.fj){c.fj=1;inv=null;held=false}}
if(c.t>c.dur)endCut()}
function fx2(dt){for(let i=pp.length-1;i>=0;i--){const q=pp[i],m=q.m,p=m.position;q.a+=dt;if(q.a>=q.life){sc.remove(m);pp.splice(i,1);continue}q.v[1]+=q.g*dt;if(m.userData.sp){if(q.v[1]<-1.2)q.v[1]=-1.2;q.v[0]+=Math.sin(et*3+q.a*5)*dt*4;m.rotation.x+=4*dt;m.rotation.z+=3*dt;if(p.y<.04)q.a=q.life}
p.x+=q.v[0]*dt;p.y+=q.v[1]*dt;p.z+=q.v[2]*dt;if(m.isSprite){m.scale.addScalar(q.grow*dt);m.material.opacity=.7*(1-q.a/q.life);q.v[0]*=Math.pow(.3,dt);q.v[2]*=Math.pow(.3,dt)}else if(!m.userData.sp){m.rotation.x+=6*dt;if(p.y<.05&&q.g<-5){p.y=.05;q.v=[0,0,0]}}}
for(const n of nuts){if(n.st)continue;const p=n.m.position;n.v[1]-=20*dt;p.x+=n.v[0]*dt;p.y+=n.v[1]*dt;p.z+=n.v[2]*dt;n.m.rotation.x+=n.v[2]*dt*2;n.m.rotation.z-=n.v[0]*dt*2;if(p.y<.3){p.y=.3;if(n.v[1]<-2){if(n.v[1]<-6)tn(160,60,.2,.3);n.v[1]*=-.38;n.v[0]*=.6;n.v[2]*=.6;dust(p.x,.3,p.z,3,.8,0xc9b58a)}else{n.v=[0,0,0];n.st=1}}}}
function ui(){const free=!cut&&!intro&&!panelOpen;let ti=-1,bd2=3.8;if(free)TP.forEach(([x,z],i)=>{const d=Math.hypot(P.x-x,P.z-z);if(d<bd2){bd2=d;ti=i}});nearT=ti;let nn=null,nd=3.4;if(free)for(const n of nuts)if(n.st){const d=Math.hypot(P.x-n.m.position.x,P.z-n.m.position.z);if(d<nd){nd=d;nn=n}}nearN=nn;
$('kk').style.display=ti>=0?'block':'none';$('sr').style.display=nn?'block':'none';$('it').style.display=inv&&free?'block':'none';if(hm)hm.visible=free;const l=inv?(held?'✋ ':'')+NM[inv]:'';if(l!==lastUI){lastUI=l;$('it').textContent=l}}
$('kk').onclick=doKick;$('sr').onclick=doSearch;$('it').onclick=itemPress;
addEventListener('keydown',e=>{if(e.repeat)return;if(e.code=='KeyF')doKick();if(e.code=='KeyE')doSearch();if(e.code=='KeyQ')itemPress();if(e.code=='Escape')closeMenu()});
// ---- mô hình dừa chi tiết hơn (ghi đè coco)
var TRK,RMG,SG;
function rachis(L){RMG=RMG||{};if(RMG[L])return RMG[L];const pts=[];for(let i=0;i<=8;i++){const t=i/8;pts.push(new T.Vector3(L*t,L*(.3*t-.42*t*t),0))}return RMG[L]=new T.TubeGeometry(new T.CatmullRomCurve3(pts),12,.045,5)}
function coco(H){const g=new T.Group();
if(!TRK){const c=document.createElement('canvas');c.width=64;c.height=128;const x=c.getContext('2d');x.fillStyle='#9a8466';x.fillRect(0,0,64,128);for(let i=0;i<120;i++){x.fillStyle=`rgba(${60+rnd()*50|0},${45+rnd()*40|0},30,.25)`;x.fillRect(rnd()*64,0,1+rnd()*1.5,128)}for(let y=0;y<128;y+=11){x.fillStyle='rgba(50,38,26,.55)';x.fillRect(0,y,64,3);x.fillStyle='rgba(190,170,130,.3)';x.fillRect(0,y+3,64,2)}TRK=new T.CanvasTexture(c);TRK.wrapS=TRK.wrapT=T.RepeatWrapping}
const e2=(m,x,y,z,px,py,pz)=>{SG=SG||new T.SphereGeometry(1,10,8);const s=new T.Mesh(SG,m);s.scale.set(x,y,z);s.position.set(px,py,pz);s.castShadow=true;return s};
const m1=M(0xffffff,{map:TRK}),ml=new T.MeshLambertMaterial({vertexColors:true,side:T.DoubleSide}),md=new T.MeshLambertMaterial({vertexColors:true,side:T.DoubleSide,color:0xc9a35a}),rm=M(0xb4bd72),mf=M(0x8fb53a),mf2=M(0xc2b53c),mfl=M(0xf3e2a8),sh=M(0x6b5a3a),N=22,bend=H*.12,pts=[];
for(let i=0;i<=N;i++){const t=i/N;pts.push(new T.Vector3(bend*t*t,H*t,0))}
const fl=t=>t<.1?.3*(1-t/.1):0;
for(let i=0;i<N;i++){const a=pts[i],b=pts[i+1],t=i/N,t2=(i+1)/N,r1=.4-.17*t+fl(t),r2=Math.max(.2,.4-.17*t2+fl(t2)),d=b.clone().sub(a),s=new T.Mesh(new T.CylinderGeometry(r2,r1,d.length(),10),m1);s.position.copy(a).add(b).multiplyScalar(.5);s.quaternion.setFromUnitVectors(new T.Vector3(0,1,0),d.normalize());s.castShadow=true;g.add(s)}
for(let i=0;i<12;i++){const a=i/12*6.28,s=new T.Mesh(new T.ConeGeometry(.12,1.6,5),sh);s.position.set(Math.cos(a)*.55,.05,Math.sin(a)*.55);s.rotation.set(Math.sin(a)*1.35,0,-Math.cos(a)*1.35);g.add(s)}
const cr=new T.Group();cr.position.copy(pts[N]);g.add(cr);
const cs=new T.Mesh(new T.CylinderGeometry(.38,.5,1,9),sh);cs.position.y=-.4;cr.add(cs);const sp=new T.Mesh(new T.ConeGeometry(.14,2.4,6),M(0xcfe27a));sp.position.y=1.5;cr.add(sp);
const L=Math.min(6,H*.32),n=18;
for(let k=0;k<n;k++){const dead=k>=n-3,f=new T.Mesh(frondGeo(L),dead?md:ml);f.rotation.order='YZX';f.rotation.y=k/n*6.283+rnd()*.3;f.userData.z0=f.rotation.z=dead?-.9-rnd()*.3:(k%3==0?.75:k%3==1?.3:-.05)+rnd()*.25-.12;f.userData.ph=rnd()*6;f.castShadow=true;f.add(new T.Mesh(rachis(L),dead?sh:rm));cr.add(f)}
for(let b=0;b<3;b++){const a=b/3*6.283+.5,bx=Math.cos(a)*.7,bz=Math.sin(a)*.7,st=new T.Mesh(new T.CylinderGeometry(.05,.08,.9,6),sh);st.position.set(bx,-.85,bz);cr.add(st);for(let j=0;j<6;j++){const aa=rnd()*6.28,rr=.12+rnd()*.15;cr.add(e2(j%3?mf:mf2,.27,.34,.27,bx+Math.cos(aa)*rr*2,-1.2-rnd()*.4,bz+Math.sin(aa)*rr*2))}}
for(let s=0;s<2;s++){const a=s*3+1,c2=new T.Mesh(new T.ConeGeometry(.12,1.1,6),mfl);c2.position.set(Math.cos(a)*.5,-.3,Math.sin(a)*.5);c2.rotation.z=.4;cr.add(c2);for(let j=0;j<7;j++)cr.add(e2(mfl,.07,.07,.07,Math.cos(a)*.5+(rnd()-.5)*.7,-.2+rnd()*.5,Math.sin(a)*.5+(rnd()-.5)*.7))}
g.userData={cr,parts:{trunk:[m1,sh],leaves:[ml,md,rm],fruit:[mf,mf2,mfl]},ph:rnd()*6};return g}
// ---- chi tiết môi trường
const mtn=new T.MeshBasicMaterial({color:0x7d9db0,fog:false});for(let i=0;i<7;i++){const m=new T.Mesh(new T.ConeGeometry(50+rnd()*40,40+rnd()*40,7),mtn);m.position.set(-240+i*80+rnd()*30,15,-290);sc.add(m)}
const lmt=new T.MeshBasicMaterial({color:0xffe6a0});for(const z of[-36,-24,-12,12,24,36])for(const x of[-2.7,2.7]){box(.12,2.2,.12,0x3a2a1c,x,1.1,z);const l=new T.Mesh(new T.SphereGeometry(.22,10,8),lmt);l.position.set(x,2.35,z);sc.add(l)}
for(let i=0;i<16;i++)sc.add(E(M(0x2f7d32),.9,.7,.9,20+rnd()*20,.6,19.8+rnd()*2.4));
const fli=new T.InstancedMesh(new T.SphereGeometry(.12,6,5),M(0xffffff),90),fcl=new T.Color();for(let i=0;i<90;i++){dm.position.set(20+rnd()*20,.7+rnd()*.5,19.4+rnd()*3.2);dm.updateMatrix();fli.setMatrixAt(i,dm.matrix);fcl.setHex([0xff3d5a,0xff7a45,0xffd54a,0xff8fb8][i%4]);fli.setColorAt(i,fcl)}sc.add(fli);
const pbl=new T.InstancedMesh(new T.CylinderGeometry(.18,.2,.08,6),M(0xb9b2a2),160);for(let i=0;i<160;i++){const a=i%2?1:-1,t=rnd()*84-42,o=1.9+rnd()*.5;if(i%4<2)dm.position.set(a*o,.05,t);else dm.position.set(t,.05,a*o);dm.updateMatrix();pbl.setMatrixAt(i,dm.matrix)}sc.add(pbl);
box(2.2,.12,.6,0x9b6b3e,3.8,.5,-9);box(2.2,.5,.1,0x9b6b3e,3.8,.85,-9.3);box(.1,.5,.5,0x6b4a2f,2.8,.25,-9);box(.1,.5,.5,0x6b4a2f,4.8,.25,-9);
box(4.5,.6,1.5,0xf2f2f2,-74,.4,-8);box(4.5,.15,1.5,0x2a7fc4,-74,.75,-8);
box(36,.18,2.6,0x8b6a44,-98,.5,-22);for(let i=0;i<6;i++)box(.2,1.4,.2,0x5a3a1e,-82-i*6,.1,-20.9);
// ---- video giới thiệu từng bộ phận
const PF=[[[0,0,0,6,.3],[0,0,0,4.5,.4],[0,0,0,3.5,.5],[.35,1.15,.3,2.6,.3]],[[0,.2,0,6,.4],[0,-1.8,0,6,.1],[.9,1.2,0,4,.3],[0,-1,0,11,.5]],[[.3,2.2,0,7,.3],[.3,.6,0,4.5,.3],[0,-1.8,0,8,.2],[0,.15,0,5,.4]],[[1.2,6,0,13,.15],[1.9,16,0,12,.2],[1.9,15.3,0,6,.05],[0,-1.4,0,11,.35]]];
let vid=null,curP=-1;
function playVid(i){const c=vg.userData.cam,d=ST[stage];curP=i;vg.rotation.y=0;vid={t:0,i,c,f:i<0?null:PF[stage][i],dur:i<0?3.2:4.4,txt:i<0?d.i:d.p[i][1]};$('ct').textContent=i<0?`Giai đoạn ${stage+1}: ${d.n}`:d.p[i][0];$('cp').textContent='';$('cap').style.opacity=1;$('vw').classList.add('cine')}
function vidStep(dt){if(!vid)return;const v=vid,c=v.c;v.t+=dt;const k=Math.min(1,v.t/(v.dur-1)),u=k*k*(3-2*k),ov=v.i<0,L=(a,b)=>a+(b-a)*u,s=ov?[0,c[1],0,c[0]*1.5,-.9,.5]:[0,c[1],0,c[0]*1.04,0,.29],e=ov?[0,c[1],0,c[0]*1.04,.3,.29]:[v.f[0],v.f[1],v.f[2],v.f[3],1.1,v.f[4]];
const lx=L(s[0],e[0]),ly=L(s[1],e[1]),lz=L(s[2],e[2]),r=L(s[3],e[3]),az=L(s[4],e[4]),el=L(s[5],e[5]);vcam.position.set(lx+r*Math.sin(az)*Math.cos(el),ly+r*Math.sin(el),lz+r*Math.cos(az)*Math.cos(el));vcam.lookAt(lx,ly,lz);
$('cp').textContent=v.txt.slice(0,v.t*40|0);$('pg').style.width=Math.min(100,v.t/v.dur*100)+'%';if(v.t>v.dur+1.8){$('cap').style.opacity=0;$('vw').classList.remove('cine');vid=null}}
$('rp').onclick=()=>playVid(curP);
requestAnimationFrame(loop);
</script></body></html>
