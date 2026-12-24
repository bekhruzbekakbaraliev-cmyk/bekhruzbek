<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Deep Dive</title>
<meta name="claude:search" content="A cinematic scrolling ocean page. Scroll from the surface to the deepest trench through moving water, animated fish, jellyfish, a whale and an anglerfish, with a fun fact at each depth.">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;600&family=Jost:wght@300;500&display=swap" rel="stylesheet">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:dark}
*{box-sizing:inherit;margin:0;padding:0}
body{background:#021a2e;color:#eef8fb;font:300 18px/1.7 Jost,system-ui,sans-serif}
canvas{position:fixed;inset:0;width:100%;height:100%;display:block}
section{position:relative;z-index:1;min-height:260vh;display:flex;flex-direction:column;justify-content:center;padding:8vw;text-shadow:0 2px 16px #000c;opacity:0;transform:translateY(40px);transition:opacity 1.2s,transform 1.2s}
section.on{opacity:1;transform:none}
h1,h2{font:300 clamp(3rem,10vw,7rem)/1 "Cormorant Garamond",Georgia,serif}
h2{font-size:clamp(2.4rem,7vw,4.5rem)}
h1 span,h2 span,p span{display:inline-block}
button{align-self:flex-start;margin-top:24px;padding:12px 28px;border:0;border-radius:99px;font:500 18px Jost,sans-serif;background:#ffd76a;color:#231800;cursor:pointer;box-shadow:0 0 30px #ffd76a99}
button[hidden]{display:none}
p{max-width:34ch;margin-top:16px}
.fact{border-left:1px solid #8fe;padding-left:16px}
#depth{position:fixed;z-index:2;right:16px;bottom:0;padding-bottom:calc(14px + env(safe-area-inset-bottom,0px));font:600 2rem "Cormorant Garamond",serif}
@media(prefers-reduced-motion:reduce){section{transition:none}}
</style>
</head>
<body>
<canvas id="water" aria-hidden="true"></canvas>
<canvas id="life" aria-hidden="true"></canvas>
<div id="depth">0 m</div>
<section><h1>Deep Dive</h1><p>Scroll to descend. Click or drag to stir the water. Eleven kilometres of water are waiting.</p><p class="fact">The ocean covers about 71% of our planet.</p></section>
<section data-d="20"><h2>Coral reef</h2><p class="fact">Reefs cover less than 1% of the seafloor but shelter about a quarter of all marine species.</p></section>
<section data-d="100"><h2>Sunlight zone</h2><p class="fact">About half of the oxygen made on Earth comes from the ocean, mostly from tiny plankton.</p></section>
<section data-d="700"><h2>Twilight zone</h2><p class="fact">Every night, huge numbers of animals swim upward to feed. It is one of the biggest migrations on Earth.</p></section>
<section data-d="2000"><h2>Midnight zone</h2><p class="fact">Sperm whales can hold their breath for more than an hour while hunting down here.</p></section>
<section data-d="2500"><h2>Scalding vents</h2><p class="fact">Water from seafloor vents can be hotter than 350°C. The huge pressure stops it boiling away.</p></section>
<section data-d="3800"><h2>The Titanic</h2><p class="fact">The wreck rests about 3,800 m down. It was not found until 1985.</p></section>
<section data-d="5000"><h2>The abyss</h2><p class="fact">The pressure at 4,000 m is about 400 times what you feel at the surface. Many animals here make their own light.</p></section>
<section data-d="8300"><h2>Hadal trenches</h2><p class="fact">Fish have been filmed more than 8,000 m down. They are soft, pale snailfish.</p></section>
<section data-d="10935"><h2>Challenger Deep</h2><p class="fact">Far more people have been to space than to the bottom of this trench.</p><button id="chest">Open the treasure chest</button><p id="prize" aria-live="polite"></p><button id="up" hidden>Swim back up</button></section>
<script>
const $=id=>document.getElementById(id),W3=$('water'),L=$('life'),c=L.getContext('2d'),gl=W3.getContext('webgl');
const still=matchMedia('(prefers-reduced-motion: reduce)').matches;
let W,H,p=0,u;
if(gl){
const pr=gl.createProgram();
const add=(type,src)=>{const s=gl.createShader(type);gl.shaderSource(s,src);gl.compileShader(s);gl.attachShader(pr,s)};
add(gl.VERTEX_SHADER,'attribute vec2 a;void main(){gl_Position=vec4(a,0,1);}');
add(gl.FRAGMENT_SHADER,`precision mediump float;uniform vec2 r;uniform float t,p;uniform vec3 w[12];
float caustic(vec2 q){vec2 i=q;float v=0.;for(int n=0;n<4;n++){float k=t*.35*(1.-.2*float(n));i=q+vec2(cos(k-i.x)+sin(k+i.y),sin(k-i.y)+cos(k+i.x));v+=1./length(vec2(q.x/(sin(i.x+k)/.005),q.y/(cos(i.y+k)/.005)));}return pow(abs(1.17-pow(v/4.,1.4)),8.);}
void main(){vec2 v=gl_FragCoord.xy/r;float glint=0.;
for(int i=0;i<12;i++){vec2 d=(v-w[i].xy)*vec2(r.x/r.y,1.);float l=length(d)+.001,x=l-w[i].z*.35;float e=exp(-x*x*1800.)*max(0.,1.-w[i].z/2.);v+=d/l*sin(x*90.)*e*.003;glint+=e*sin(x*90.);}
vec3 col=mix(vec3(0.,.42,.58),vec3(0.,.07,.2),smoothstep(0.,.45,p));col=mix(col,vec3(0.,.004,.015),smoothstep(.4,.85,p));
col*=.55+.65*v.y;
float light=1.-smoothstep(0.,.45,p);
col+=caustic(mod(v*vec2(r.x/r.y,1.)*6.283,6.283)-250.)*light*v.y*.4*vec3(.6,.9,1.);
float a=(v.x-.5)/(1.35-v.y);
col+=pow(max(0.,sin(a*18.+t*.4)*sin(a*31.-t*.27)),2.)*v.y*light*.35;
col+=max(0.,glint)*vec3(.025,.06,.075);col*=1.-.55*dot(v-.5,v-.5);gl_FragColor=vec4(col,1.);}`);
gl.linkProgram(pr);gl.useProgram(pr);
gl.bindBuffer(gl.ARRAY_BUFFER,gl.createBuffer());
gl.bufferData(gl.ARRAY_BUFFER,new Float32Array([-1,-1,3,-1,-1,3]),gl.STATIC_DRAW);
gl.enableVertexAttribArray(0);gl.vertexAttribPointer(0,2,gl.FLOAT,false,0,0);
u=n=>gl.getUniformLocation(pr,n);
}
function size(){W=L.width=innerWidth;H=L.height=innerHeight;W3.width=W*.6;W3.height=H*.6;gl&&gl.viewport(0,0,W3.width,W3.height)}
size();addEventListener('resize',size);
const R=Math.random;
const snow=Array.from({length:160},()=>[R(),R(),R()*2+.3]);
const school=Array.from({length:45},()=>[R()*.35,R()*.25,R()*6,.6+R()*.6]);
const jellies=Array.from({length:6},(_,i)=>[.1+i*.16,R(),22+R()*34,R()*6]);
let q=0;
const near=(k,w)=>Math.max(0,Math.min(1,(w-Math.abs(q-k))*2.5));
function reef(t){const cols=['#ff5d73','#ff9f45','#c86bfa','#2ec4a6'];c.lineCap='round';
for(let i=0;i<26;i++){const x=i*W/25,h=H*(.1+.16*Math.abs(Math.sin(i*7.3))),sw=Math.sin(t*1.2+i)*18;c.strokeStyle=cols[i%4];c.lineWidth=5+i%3*4;
c.beginPath();c.moveTo(x,H);c.quadraticCurveTo(x-sw,H-h*.5,x+sw,H-h);c.moveTo(x,H-h*.35);c.quadraticCurveTo(x+22,H-h*.45,x+26+sw*.6,H-h*.75);c.stroke()}}
function vents(t){for(let v=0;v<3;v++){const x=W*(.2+v*.3),top=H*(.68+v%2*.08);c.fillStyle='#17100f';c.beginPath();c.moveTo(x-55,H);c.lineTo(x-16,top);c.lineTo(x+16,top);c.lineTo(x+60,H);c.fill();
const g=c.createRadialGradient(x,top,0,x,top,60);g.addColorStop(0,'rgba(255,130,40,.8)');g.addColorStop(1,'transparent');c.fillStyle=g;c.fillRect(x-60,top-60,120,120);
for(let i=0;i<22;i++){const k=(t*.12+i/22+v*.3)%1;c.fillStyle=`rgba(70,70,80,${.5*(1-k)})`;c.beginPath();c.arc(x+Math.sin(t+i*2+v)*k*45,top-k*H*.6,8+k*38,0,7);c.fill()}}}
function wreck(t){const s=Math.min(W*.42,380);c.save();c.translate(W*.5,H*.8);c.rotate(-.07);c.fillStyle='#07131b';
c.beginPath();c.moveTo(-s,-70);c.lineTo(s,-90);c.lineTo(s*.8,30);c.lineTo(-s*.85,40);c.fill();c.fillRect(-s*.5,-115,s*.9,40);
for(let i=0;i<4;i++)c.fillRect(-s*.4+i*s*.22,-165+i%2*12,s*.08,55);
c.fillStyle='#9fd';for(let i=0;i<14;i++){c.globalAlpha*=1;if(Math.sin(t*.8+i*5)>.3){c.beginPath();c.arc(-s*.75+i*s*.11,-35,3,0,7);c.fill()}}c.restore()}
const rip=[],bub=[];let n=0,mx=-999,my=-999,last=0;
function splash(e,big){mx=e.clientX;my=e.clientY;const now=performance.now();if(!big&&now-last<70)return;last=now;
rip[n++%12]={x:mx,y:my,t:now};
for(let i=0;i<(big?10:1);i++)bub.push({x:mx+(R()-.5)*30,y:my+(R()-.5)*30,r:1+R()*(big?8:4),vx:(R()-.5)*(big?5:1),vy:(R()-.5)*(big?5:1),l:1});
bub.splice(0,bub.length-200)}
addEventListener('pointerdown',e=>splash(e,true));addEventListener('pointermove',e=>splash(e,false));
function flee(x,y){const dx=x-mx,dy=y-my,q=Math.hypot(dx,dy)||1,f=Math.max(0,160-q)*.6;return[x+dx/q*f,y+dy/q*f]}
let near_=0;
const swimmers=Array.from({length:40},(_,i)=>({x:.1+R()*.8,y:.1+R()*.8,h:R()*6.28,v:.35+R()*.7,s:i%3?11+R()*10:7}));
function orbit(x,y,i,rad,t){const a=t*1.4+i,X=mx+Math.cos(a)*rad,Y=my+Math.sin(a)*rad*.7;return[x+(X-x)*near_,y+(Y-y)*near_,a]}
function swim(x,y,s,w,i,rad,t){const [X,Y,a]=orbit(x,y,i,rad,t);c.save();c.translate(X,Y);if(near_>.5){const h=a+Math.PI/2;c.rotate(h);if(Math.cos(h)<0)c.scale(1,-1)}fish(0,0,s,w);c.restore()}
function fish(x,y,s,t){const w=Math.sin(t)*s*.25;const m=s*.2*Math.abs(Math.sin(t*.45));c.beginPath();c.moveTo(x+s,y-m);c.quadraticCurveTo(x,y-s*.45,x-s*.7,y);c.lineTo(x-s*1.15,y-s*.35+w);c.lineTo(x-s*1.05,y+s*.35+w);c.lineTo(x-s*.7,y);c.quadraticCurveTo(x,y+s*.45,x+s,y+m);c.lineTo(x+s*.5,y);c.fill()}
function jelly(x,y,s,t){const b=1+Math.sin(t)*.18;
const g=c.createRadialGradient(x,y-s*.3,0,x,y,s*1.4);g.addColorStop(0,'rgba(220,250,255,.75)');g.addColorStop(1,'rgba(130,90,255,.12)');
c.fillStyle=g;c.shadowColor='#8cf';c.shadowBlur=25;
c.beginPath();c.ellipse(x,y,s*b,s/b,0,Math.PI,0);c.quadraticCurveTo(x,y-s*.3,x-s*b,y);c.fill();c.shadowBlur=0;
c.strokeStyle='rgba(180,220,255,.4)';c.lineWidth=1.2;
for(let i=-4;i<=4;i++){c.beginPath();let X=x+i*s*b/5;c.moveTo(X,y-s*.1);for(let j=1;j<9;j++)c.lineTo(X+Math.sin(t-j*.7+i)*j*1.6,y+j*s*.3);c.stroke()}}
function whale(x,y,s,t){const w=Math.sin(t)*s*.06;c.fillStyle='#000814';c.beginPath();c.moveTo(x+s,y-s*.12);c.quadraticCurveTo(x+s*1.05,y+s*.12,x+s*.55,y+s*.14);c.quadraticCurveTo(x,y+s*.22,x-s*.75,y+w);c.lineTo(x-s,y+s*.17+w);c.quadraticCurveTo(x-s*.9,y+w,x-s,y-s*.17+w);c.lineTo(x-s*.75,y-s*.04+w);c.quadraticCurveTo(x-s*.2,y-s*.25,x+s,y-s*.12);c.fill();const o=s*.09*(1+Math.sin(t*1.5));c.beginPath();c.moveTo(x+s*.5,y+s*.1);c.lineTo(x+s*.98,y+s*.04+o);c.quadraticCurveTo(x+s*.8,y+s*.17+o,x+s*.45,y+s*.14);c.fill()}
function angler(x,y,t){c.fillStyle='#10141c';c.beginPath();c.ellipse(x,y,90,62,0,0,7);c.fill();fish(x-40,y,70,t*2);
c.fillStyle='#000';c.beginPath();c.moveTo(x+95,y-5);c.lineTo(x+25,y+15);const o=18*(1+Math.sin(t*3));c.lineTo(x+80,y+22+o);c.fill();
c.fillStyle='#10141c';c.beginPath();c.moveTo(x+25,y+15);c.lineTo(x+85,y+22+o);c.quadraticCurveTo(x+60,y+50+o,x,y+55);c.fill();
c.fillStyle='#cde';for(let i=0;i<6;i++){c.beginPath();c.moveTo(x+35+i*9,y+12-i*3);c.lineTo(x+39+i*9,y+27-i*2);c.lineTo(x+43+i*9,y+10-i*3);c.fill()}
const lx=x+125,ly=y-55+Math.sin(t*2)*8;c.strokeStyle='#345';c.lineWidth=3;c.beginPath();c.moveTo(x+30,y-55);c.quadraticCurveTo(x+90,y-130,lx,ly);c.stroke();
const g=c.createRadialGradient(lx,ly,0,lx,ly,130);g.addColorStop(0,'#dff');g.addColorStop(.07,'rgba(90,255,230,.6)');g.addColorStop(1,'transparent');c.fillStyle=g;c.fillRect(lx-130,ly-130,260,260);
c.fillStyle='#bfe';c.beginPath();c.arc(x+48,y-20,6,0,7);c.fill()}
for(const e of document.querySelectorAll('h1,h2,p'))e.innerHTML=e.textContent.split(' ').map(w=>'<span>'+w+'</span>').join(' ');
const words=[...document.querySelectorAll('h1 span,h2 span,p span')].map(e=>({e,k:0}));
function bob(t){words.forEach((w,i)=>{const b=w.e.getBoundingClientRect();if(b.bottom<0||b.top>H)return;
const d=Math.hypot(b.left+b.width/2-mx,b.top+b.height/2-my),to=!still&&performance.now()-last<2500?Math.max(0,1-d/150):0;
w.k+=(to-w.k)*.08;w.e.style.transform=w.k>.01?`translateY(${Math.sin(t*5+i)*14*w.k}px) rotate(${Math.cos(t*4+i)*7*w.k}deg)`:''})}
$('chest').onclick=e=>{e.target.hidden=true;$('prize').textContent='You found the pearl of the deep! 🦪 You are now an official deep sea explorer.';$('up').hidden=false;
for(let i=0;i<150;i++)bub.push({x:W/2+(R()-.5)*W*.5,y:H*.7+R()*H*.3,r:2+R()*10,vx:(R()-.5)*4,vy:-R()*4,l:1})};
$('up').onclick=()=>scrollTo({top:0,behavior:still?'auto':'smooth'});
function frame(ms){
const t=still?0:ms/1000,max=document.body.scrollHeight-innerHeight||1;
p=Math.min(1,Math.max(0,scrollY/max));
if(gl){gl.uniform2f(u('r'),W3.width,W3.height);gl.uniform1f(u('t'),t+20);gl.uniform1f(u('p'),p);const a=new Float32Array(36);for(let i=0;i<12;i++){const q=rip[i];a.set(q?[q.x/W,1-q.y/H,(ms-q.t)/1000]:[0,0,9],i*3)}gl.uniform3fv(u('w'),a);gl.drawArrays(gl.TRIANGLES,0,3)}
c.clearRect(0,0,W,H);bob(t);
const mid=scrollY+innerHeight/2,pts=[...document.querySelectorAll('section')].map(e=>[e.offsetTop+e.offsetHeight/2,+(e.dataset.d||0),e]);
let i=0;while(i<pts.length-2&&mid>pts[i+1][0])i++;
const [y0,d0]=pts[i],[y1,d1]=pts[i+1],fr=Math.min(1,Math.max(0,(mid-y0)/(y1-y0)));q=i+fr;
near_+=((!still&&performance.now()-last<4000?.85:0)-near_)*.03;
for(const s of snow){const y=((s[1]+t*.008*s[2]-p*s[2]*2)%1+1)%1;c.fillStyle=`rgba(${p>.65&&s[2]>2?'110,255,220,.9':'220,240,255,.35'})`;c.beginPath();c.arc(s[0]*W+Math.sin(t+s[1]*20)*6,y*H,s[2],0,7);c.fill()}
let a=near(1,.9);if(a){c.globalAlpha=a;reef(t)}
a=near(5,.9);if(a){c.globalAlpha=a;vents(t)}
a=near(6,.9);if(a){c.globalAlpha=a;wreck(t)}
a=near(1.6,1.2);if(a){c.globalAlpha=a;c.fillStyle='#02222f';swimmers.forEach((f,i)=>{
if(!still){f.h+=Math.sin(t*.4+i*1.7)*.012;
if(f.x<.05||f.x>.95||f.y<.08||f.y>.92){const to=Math.atan2((.5-f.y)*H,(.5-f.x)*W);f.h+=Math.atan2(Math.sin(to-f.h),Math.cos(to-f.h))*.03}
f.x+=Math.cos(f.h)*f.v/W;f.y+=Math.sin(f.h)*f.v/H}
const [X,Y,o]=orbit(f.x*W,f.y*H,i,50+(i%9)*30,t*.4);
const h=near_>.4?o+Math.PI/2:f.h;
c.save();c.translate(X,Y);c.rotate(h);if(Math.cos(h)<0)c.scale(1,-1);c.globalAlpha=i%3?a:a*.45;fish(0,0,f.s,t*5+i);c.restore()})}
a=near(3,.9);if(a){c.globalAlpha=a;for(const j of jellies){const y=((j[1]-t*.025)%1+1)%1;{const [X,Y]=orbit(j[0]*W,y*H*1.4-H*.2,j[3],110+j[2]*2,t*.35);jelly(X,Y,j[2],t*2+j[3])}}}
a=near(4,.9);if(a){c.globalAlpha=a;whale((4-q)*W*.9+W*.5,H*.45+Math.sin(t*.5)*20,Math.min(W*.45,420),t*1.3)}
a=near(7.4,1);if(a){c.globalAlpha=a;{const [X,Y]=orbit(W*.55+Math.sin(t*.4)*60,H*.35+Math.sin(t*.7)*25,0,190,t*.3);angler(X,Y,t)}}
a=near(9,1);if(a){c.globalAlpha=a;c.fillStyle='#05070a';c.beginPath();c.moveTo(0,H);for(let i=0;i<=12;i++)c.lineTo(i*W/12,H*(.82+.09*Math.sin(i*2.7)));c.lineTo(W,H);c.fill();jelly(W*.75,H*.35+Math.sin(t)*20,40,t*2)}
c.globalAlpha=1;
if(p>.45&&!still){c.shadowBlur=18;for(let i=0;i<28;i++){const [X,Y]=flee((i*.137+Math.sin(t*.2+i)*.04)%1*W,(i*.291+Math.cos(t*.3+i)*.05)%1*H),k=Math.max(0,Math.sin(t*1.5+i*2));c.fillStyle=c.shadowColor=i%3?'#4fe':'#a7f';c.globalAlpha=k*(p-.45)*1.8;c.beginPath();c.arc(X,Y,2+k*2,0,7);c.fill()}c.shadowBlur=0;c.globalAlpha=1}
c.lineWidth=1.5;for(const q of rip){const g=Math.max(0,(ms-q.t)/1000);if(g<1.5){c.strokeStyle=`rgba(190,240,255,${.12*(1-g/1.5)})`;c.beginPath();c.arc(q.x,q.y,g*H*.16,0,7);c.stroke()}}
for(let i=bub.length-1;i>=0;i--){const b=bub[i];b.x+=b.vx;b.y+=b.vy-=.06;b.vx*=.96;b.vy*=.97;b.l-=.012;if(b.l<=0){bub.splice(i,1);continue}c.strokeStyle=`rgba(220,250,255,${b.l})`;c.beginPath();c.arc(b.x,b.y,b.r,0,7);c.stroke()}
for(const e of pts)e[2].classList.toggle('on',Math.abs(e[0]-mid)<innerHeight*.75);
$('depth').textContent=Math.round(d0+(d1-d0)*fr).toLocaleString()+' m';
requestAnimationFrame(frame)}
requestAnimationFrame(frame);
</script>
</body>
</html>
