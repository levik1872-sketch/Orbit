<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Орбита</title>
<meta name="claude:search" content="Кинематографичный сайт о космосе на русском с 3D-ракетой и планетами, которые вращаются при прокрутке. Есть лунный пейзаж, проявляющийся текст, карусель космических объектов и советы, как наблюдать небо.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600&family=Inter:wght@300;400;600&display=swap">
<style>
html{scroll-behavior:smooth;background:#07040f}
body{margin:0;color:#f4ecff;font:300 15px/1.6 Inter,system-ui,sans-serif;overflow-x:hidden}
h1,h2,h3{font-family:'Cormorant Garamond',Georgia,serif;font-weight:500;line-height:1.05;margin:0}
h2{font-size:clamp(40px,8vw,76px)}a{color:inherit;text-decoration:none}
section{position:relative;z-index:2;padding:90px 6vw;box-sizing:border-box}
#gl{position:fixed;left:0;top:0;width:100%;height:100vh;height:100lvh;z-index:1;pointer-events:none}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}html{scroll-behavior:auto}}
</style>
</head>
<body>

<style>
nav{position:fixed;top:0;left:0;right:0;z-index:5;display:flex;align-items:center;justify-content:space-between;padding:14px 5vw;background:linear-gradient(#07040fee,#07040f00);letter-spacing:.3em;font-size:12px}
nav div{display:flex;gap:28px;letter-spacing:0}
nav .pill{background:#f1e7ff;color:#1a0f2e;border-radius:99px;padding:8px 18px;letter-spacing:0;font-weight:600}
@media(max-width:700px){nav div{display:none}}
</style>
<nav><a href="#top">✦ ОРБИТА</a><div><a href="#worlds">Миры</a><a href="#deep">Глубокий космос</a><a href="#watch">Как наблюдать</a></div><a class="pill" href="#watch">К звёздам</a></nav>

<canvas id="gl" aria-hidden="true"></canvas>

<section id="top">
<style>
#top{height:100vh;min-height:560px;padding:0;background:radial-gradient(ellipse 90% 45% at 50% 82%,#ff8a5c 0,#a3357f 30%,#3a1663 62%,#07040f 100%);z-index:0}
#top h1{position:absolute;font-size:clamp(70px,17vw,230px);letter-spacing:-.01em;white-space:nowrap}
#w1{top:13vh;left:5vw}
#w2{top:60vh;right:5vw;font-family:Inter,sans-serif!important;font-weight:300;font-size:clamp(56px,13vw,180px)!important}
#top .tag{position:absolute;right:6vw;top:31vh;text-align:right;font-size:11px;letter-spacing:.25em;text-transform:uppercase}
#top .low{position:absolute;z-index:3;left:6vw;right:6vw;bottom:28px;display:flex;justify-content:space-between;align-items:end;gap:16px;text-shadow:0 1px 10px #000}
#top .glass{border:1px solid #ffffff33;background:#ffffff14;border-radius:14px;padding:16px 20px;white-space:nowrap}
</style>
<h1 id="w1">ORBITA</h1>
<div class="tag">Ракеты<br>Планеты<br>Туманности</div>
<h1 id="w2">BEYOND</h1>
<div class="low"><span>Путешествие за пределы<br>земной атмосферы</span><a class="glass" href="#about">Старт ↗</a></div>
</section>

<section id="about">
<style>
#about{min-height:90vh;display:flex;align-items:center;background:linear-gradient(#07040f,#150a29)}
#about p{font:500 clamp(30px,5.5vw,60px)/1.25 'Cormorant Garamond',Georgia,serif;max-width:900px;margin:0}
#about span{opacity:.13;transition:opacity .1s}
</style>
<p id="reveal">Мы смотрим на небо и видим прошлое. Свет далёких звёзд летит к нам тысячи лет, и каждая ночь хранит историю, которую можно прочитать.</p>
</section>

<div id="worlds">
<style>
#worlds{background:linear-gradient(#150a29,#241046 45%,#4a2260)}
.world{min-height:100vh;display:flex;flex-direction:column;justify-content:center;align-items:flex-end}
.world article{width:min(440px,100%);text-shadow:0 1px 12px #000}
.world h2{padding-bottom:18px;border-bottom:1px solid #ffffff2a}
.world h3{font-size:24px;margin:20px 0 4px}.world p{margin:0;color:#cfc2e6}
@media(max-width:800px){.world{justify-content:flex-end;align-items:stretch;padding-bottom:50px}}
</style>
<section class="world" data-obj="1"><article><h2>Марс</h2><h3>Гора Олимп</h3><p>Высочайший вулкан Солнечной системы, около 22 км.</p><h3>Долгий год</h3><p>Один оборот вокруг Солнца занимает 687 земных суток.</p></article></section>
<section class="world" data-obj="2"><article><h2>Сатурн</h2><h3>Кольца изо льда</h3><p>В основном это куски водяного льда: от пылинок до глыб размером с дом.</p><h3>Неспешная орбита</h3><p>Год на Сатурне длится около 29 земных лет.</p></article></section>
<section class="world" data-obj="3"><article><h2>Луна</h2><h3>384 400 км</h3><p>Среднее расстояние от Земли. Между ними поместились бы все остальные планеты в ряд.</p><h3>Она удаляется</h3><p>Каждый год Луна отходит примерно на 3,8 см.</p></article></section>
</div>

<section id="deep">
<style>
#deep{background:linear-gradient(#4a2260,#c57fa0 18%,#f1dcea 40%,#f4e8f2);color:#1d1030;padding-left:0;padding-right:0}
#deep h2,#deep>p{padding:0 6vw}
#rail{display:flex;gap:16px;overflow-x:auto;scroll-snap-type:x mandatory;padding:30px 6vw 14px;scroll-padding:0 6vw;scrollbar-width:none}
#rail figure{flex:0 0 min(70vw,300px);margin:0;min-width:0;scroll-snap-align:start;text-align:center;font:500 22px 'Cormorant Garamond',Georgia,serif}
#rail i{display:block;overflow:hidden;background:#05030a;height:min(95vw,400px);border-radius:200px 200px 16px 16px;margin-bottom:10px;transition:transform .5s}
#rail canvas{width:100%;height:100%;object-fit:cover;display:block}
#rail figure:hover i{transform:translateY(-10px)}
.ctl{text-align:center}.ctl button{width:44px;height:44px;margin:0 6px;border-radius:50%;border:1px solid #1d103055;background:none;color:inherit;font-size:18px;cursor:pointer}
</style>
<h2>Куда заглянем<br>дальше?</h2>
<p>Объекты, ради которых строят гигантские телескопы.</p>
<div id="rail">
<figure><i></i>Чёрная дыра</figure>
<figure><i></i>Туманность</figure>
<figure><i></i>Галактика</figure>
<figure><i></i>Пульсар</figure>
</div>
<div class="ctl"><button id="prev" aria-label="Назад">←</button><button id="next" aria-label="Вперёд">→</button></div>
</section>

<section id="watch">
<style>
#watch{background:linear-gradient(#f4e8f2,#8d6a9c 30%,#2a1848 75%,#07040f);padding-top:160px}
.steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:30px;margin-top:50px}
.steps div{border-top:1px solid #ffffff44;padding-top:14px}.steps b{font:400 44px 'Cormorant Garamond',Georgia,serif}.steps h3{font-size:26px;margin:8px 0}
</style>
<h2>Как наблюдать</h2>
<div class="steps">
<div><b>1</b><h3>Уйди от фонарей</h3><p>Чем темнее место, тем больше звёзд видно.</p></div>
<div><b>2</b><h3>Дай глазам привыкнуть</h3><p>Минут 20 без яркого экрана, и небо станет глубже.</p></div>
<div><b>3</b><h3>Возьми бинокль</h3><p>Даже в простой бинокль видны кратеры Луны и спутники Юпитера.</p></div>
</div>
</section>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id);
const calm=matchMedia('(prefers-reduced-motion:reduce)').matches;
const rv=$('reveal');
rv.innerHTML=rv.textContent.split(' ').map(w=>'<span>'+w+'</span>').join(' ');
const words=[...rv.children],clamp=v=>Math.max(0,Math.min(1,v));
function text(){
  const r=rv.getBoundingClientRect(),p=clamp((innerHeight*.85-r.top)/(r.height+innerHeight*.25));
  words.forEach((w,i)=>w.style.opacity=i<p*words.length?1:.13);
  if(!calm){$('w1').style.transform=`translateX(${-scrollY*.6}px)`;$('w2').style.transform=`translateX(${scrollY*.6}px)`}
}
addEventListener('scroll',text,{passive:true});text();
const step=d=>$('rail').scrollBy({left:d*Math.min(innerWidth*.7+16,316),behavior:calm?'auto':'smooth'});
$('prev').onclick=()=>step(-1);$('next').onclick=()=>step(1);

// noise used to paint all surfaces
function hash(x,y,z){let h=Math.imul(x,374761393)^Math.imul(y,668265263)^Math.imul(z,1274126177);h=Math.imul(h^(h>>>13),1103515245);return((h^(h>>>16))>>>0)/4294967295}
function noise(x,y,z){const X=Math.floor(x),Y=Math.floor(y),Z=Math.floor(z);let u=x-X,v=y-Y,w=z-Z;u=u*u*(3-2*u);v=v*v*(3-2*v);w=w*w*(3-2*w);
  const L=(a,b,t)=>a+(b-a)*t,q=(j,k)=>L(hash(X,Y+j,Z+k),hash(X+1,Y+j,Z+k),u);return L(L(q(0,0),q(1,0),v),L(q(0,1),q(1,1),v),w)}
function fbm(x,y,z,n){let s=0,a=.5,f=1;for(let i=0;i<n;i++){s+=a*noise(x*f,y*f,z*f);f*=2.03;a*=.5}return s}
const mix=(a,b,t)=>{t=clamp(t);return[a[0]+(b[0]-a[0])*t,a[1]+(b[1]-a[1])*t,a[2]+(b[2]-a[2])*t]};
function canvas(w,h,fn){const c=document.createElement('canvas');c.width=w;c.height=h;fn(c.getContext('2d'),w,h);return c}
function pixels(w,h,fn){return canvas(w,h,g=>{const d=g.createImageData(w,h);for(let y=0,i=0;y<h;y++)for(let x=0;x<w;x++,i+=4){const c=fn(x,y);d.data[i]=c[0];d.data[i+1]=c[1];d.data[i+2]=c[2];d.data[i+3]=c[3]===undefined?255:c[3]}g.putImageData(d,0,0)})}

// planet maps: returns colour canvas and height canvas
const TW=768,TH=384;
function planet(kind){
  const col=new Array(TW*TH),ht=new Float32Array(TW*TH),dir=(x,y)=>{const lo=x/TW*Math.PI*2,la=(y/TH)*Math.PI;return[Math.sin(la)*Math.cos(lo),Math.cos(la),Math.sin(la)*Math.sin(lo)]};
  for(let y=0;y<TH;y++)for(let x=0;x<TW;x++){const i=y*TW+x,[a,b,c]=dir(x,y);
    if(kind==='mars'){const n=fbm(a*2.3+5,b*2.3,c*2.3,6),d=fbm(a*7,b*7+9,c*7,4),dark=clamp((fbm(a*1.6,b*1.6+3,c*1.6,5)-.46)*6);
      let k=mix([150,70,40],[212,128,78],(n-.35)*3);k=mix(k,[96,52,40],dark*.85);k=mix(k,[232,170,118],(d-.55)*2.5);
      k=mix(k,[238,232,226],(Math.abs(b)+d*.08-.975)*45);col[i]=k;ht[i]=n*.7+d*.4}
    else if(kind==='moon'){const n=fbm(a*3,b*3,c*3,6),m=clamp((fbm(a*1.5+2,b*1.5,c*1.5+7,5)-.47)*7),d=fbm(a*22,b*22,c*22,3);
      let k=mix([120,118,116],[186,182,176],(n-.3)*2.4);k=mix(k,[76,76,82],m*.9);col[i]=mix(k,[205,202,196],(d-.58)*2);ht[i]=n*.35+d*.22-m*.1}
    else{const t=fbm(a*3,b*9,c*3,5),v=b+(t-.5)*.11,n=fbm(1.7,v*13,.3,4),f=fbm(a*5,v*40,c*5,3);
      let k=mix([166,128,88],[232,208,160],(n-.3)*2.6);k=mix(k,[246,232,200],(f-.5)*1.3);k=mix(k,[128,116,104],(Math.abs(b)-.68)*3.5);col[i]=k;ht[i]=0}}
  if(kind!=='saturn'){let seed=7;const rnd=()=>(seed=(seed*16807)%2147483647)/2147483647;
    const count=kind==='moon'?520:170;
    for(let n=0;n<count;n++){const cy=Math.acos(2*rnd()-1)/Math.PI*TH,cx=rnd()*TW,r=.012+Math.pow(rnd(),5)*(kind==='moon'?.17:.11),C=dir(cx,cy),depth=Math.min(1,r*9)*(kind==='moon'?1:.6),bright=kind==='moon'&&rnd()>.93;
      const ry=Math.ceil(r*1.7/Math.PI*TH),y0=Math.max(0,cy-ry|0),y1=Math.min(TH-1,cy+ry|0);
      for(let y=y0;y<=y1;y++){const sl=Math.max(.06,Math.sin(y/TH*Math.PI)),rx=Math.min(TW/2,Math.ceil(r*1.7/(Math.PI*2*sl)*TW));
        for(let dx=-rx;dx<=rx;dx++){const x=((Math.round(cx)+dx)%TW+TW)%TW,p=dir(x,y),q=Math.hypot(p[0]-C[0],p[1]-C[1],p[2]-C[2])/r;if(q>1.6)continue;const i=y*TW+x;
          const bowl=q<1?(q*q-1)*.55:0,rim=Math.exp(-((q-1)*(q-1))*22)*.28;ht[i]+=(bowl+rim)*depth;
          col[i]=mix(col[i],[228,224,216],rim*(bright?2.6:.55));if(q<.8)col[i]=mix(col[i],[60,48,46],.14*depth);
          if(bright)col[i]=mix(col[i],[232,230,224],(1.6-q)*noise(p[0]*40,p[1]*40,p[2]*40)*.6)}}}}
  return[pixels(TW,TH,(x,y)=>col[y*TW+x]),pixels(TW,TH,(x,y)=>{const v=clamp(.5+(ht[y*TW+x]-.35)*.6)*255;return[v,v,v]})];
}

// gallery pictures
function gallery(){
  const W=300,H=400,stars=(g,n)=>{for(let i=0;i<n;i++){g.fillStyle=`rgba(${220+Math.random()*35},${225+Math.random()*30},255,${Math.random()**3})`;const r=Math.random()<.02?2:1;g.fillRect(Math.random()*W,Math.random()*H,r,r)}};
  const glow=(a,k)=>[clamp(a*k[0])*255,clamp(a*k[1])*255,clamp(a*k[2])*255];
  const makers=[
    (x,y)=>{const dx=(x-150)/100,dy=(y-200)/100,r=Math.hypot(dx,dy),an=Math.atan2(dy,dx),ex=dx,ey=dy*3.6,er=Math.hypot(ex,ey),ea=Math.atan2(ey,ex);
      const tex=(q,a)=>.45+fbm(q*9,Math.cos(a)*2,Math.sin(a)*2,4)*1.1,band=q=>clamp((q-.62)*6)*clamp((1.55-q)*1.6),dop=1.15-dx*.45;
      let v=band(er)*tex(er,ea)*((dy>0||r>.52)?1:0);
      if(r>.52)v+=Math.exp(-Math.pow((r-.66)*9,2))*tex(r*1.7,an)*(dy<0?.95:.35);
      v+=Math.exp(-Math.pow((r-.53)*55,2))*.8;v*=dop;if(r<.51&&!(dy>0&&band(er)>0))v=0;
      return glow(v,[1.45,.82,.42])},
    (x,y)=>{const a=x/110,b=y/110,wx=fbm(a,b,1,5),wy=fbm(a+4,b,2,5),n=fbm(a+wx*2.4,b+wy*2.4,3,6),d=fbm(a*2+wy*3,b*2,7,5);
      let k=mix([8,6,20],[190,52,96],(n-.34)*3.2);k=mix(k,[46,170,184],(wx-.5)*3.5*n*2);k=mix(k,[255,214,170],(n-.6)*4);return mix(k,[14,6,14],(d-.52)*4)},
    (x,y)=>{const dx=(x-150)/130,dy=(y-200)/130,u=dx*.82+dy*.57,v=(-dx*.57+dy*.82)*2.1,r=Math.hypot(u,v),an=Math.atan2(v,u);
      const arm=Math.pow(.5+.5*Math.cos(2*an-9*Math.log(r+.08)),2.5),n=fbm(u*9,v*9,4,5),disk=Math.exp(-r*2.3),core=Math.exp(-r*r*38);
      let I=disk*(.18+arm*1.9)*(.35+n*1.3);const k=mix([255,210,160],[130,170,255],r*1.7);
      I*=1-clamp((fbm(u*15+2,v*15,9,4)-.52)*5)*arm*.6;return[clamp(I*k[0]/255+core)*255+3,clamp(I*k[1]/255+core*.9)*255+3,clamp(I*k[2]/255+core*.72)*255+9]},
    (x,y)=>{const dx=(x-150)/100,dy=(y-200)/100,r=Math.hypot(dx,dy),u=dx*.5-dy*.866,v=dx*.866+dy*.5;
      const beam=Math.exp(-Math.pow(u/(.025+Math.abs(v)*.11),2))*Math.exp(-Math.abs(v)*.9)*(.6+fbm(u*14,v*3,2,4)*.8);
      const neb=Math.exp(-r*r*1.1)*Math.pow(fbm(dx*3,dy*3,5,5),2)*1.5,star=Math.exp(-r*r*90)*1.6+Math.exp(-r*7)*.5;
      return[clamp(beam*.55+neb*.25+star)*255+3,clamp(beam*.85+neb*.55+star)*255+4,clamp(beam*1.2+neb+star)*255+11]}];
  document.querySelectorAll('#rail i').forEach((el,i)=>setTimeout(()=>{const c=pixels(W,H,makers[i]),g=c.getContext('2d');if(i!==1)stars(g,260);else stars(g,420);el.appendChild(c)},200+i*120));
}
gallery();

function scene3d(){
const T=THREE,R=new T.WebGLRenderer({canvas:$('gl'),antialias:true,alpha:true,powerPreference:'high-performance'});
R.setPixelRatio(Math.min(devicePixelRatio,1.75));R.outputEncoding=T.sRGBEncoding;
const S=new T.Scene(),cam=new T.PerspectiveCamera(35,1,.1,100);cam.position.z=14;
const tex=c=>{const t=new T.CanvasTexture(c);t.encoding=T.sRGBEncoding;t.anisotropy=4;return t};
const env=tex(canvas(512,256,(g,w,h)=>{const l=g.createLinearGradient(0,0,0,h);l.addColorStop(0,'#1a1434');l.addColorStop(.48,'#c9a59c');l.addColorStop(.56,'#7a3a3c');l.addColorStop(1,'#0c0710');g.fillStyle=l;g.fillRect(0,0,w,h);g.fillStyle='#fff';g.fillRect(70,30,45,150);g.fillStyle='#8f9cff';g.fillRect(360,50,18,120)}));
env.mapping=T.EquirectangularReflectionMapping;
S.add(new T.HemisphereLight(0x8c86c8,0x1a0c0c,.28));
const sun=new T.DirectionalLight(0xfff0e0,1.5);sun.position.set(-6,2.5,4);S.add(sun);
const rim=new T.DirectionalLight(0x7a62ff,.55);rim.position.set(6,1,-4);S.add(rim);
const mat=(c,m,r,extra)=>new T.MeshStandardMaterial(Object.assign({color:c,metalness:m,roughness:r,envMap:env},extra));

// rocket
const rocket=new T.Group(),body=new T.Group();
const skin=tex(canvas(1024,1024,(g,w,h)=>{g.fillStyle='#e8e6e2';g.fillRect(0,0,w,h);
  for(let i=0;i<5000;i++){g.fillStyle=`rgba(70,60,60,${Math.random()*.06})`;g.fillRect(Math.random()*w,Math.random()*h,1+Math.random()*3,4+Math.random()*30)}
  g.fillStyle='#17161a';g.fillRect(0,430,w,46);g.fillRect(0,850,w,70);for(let x=0;x<w;x+=256)g.fillRect(x,920,128,104);
  g.strokeStyle='rgba(40,35,45,.35)';g.lineWidth=2;for(let y=60;y<h;y+=95){g.beginPath();g.moveTo(0,y);g.lineTo(w,y);g.stroke();for(let x=6;x<w;x+=14){g.fillStyle='rgba(60,55,65,.45)';g.fillRect(x,y+6,3,3)}}
  for(let x=0;x<w;x+=128){g.beginPath();g.moveTo(x,0);g.lineTo(x,h);g.stroke()}
  g.fillStyle='#b3242a';g.font='bold 54px sans-serif';g.textAlign='center';'ORBITA'.split('').forEach((l,i)=>g.fillText(l,256,520+i*52))}));
const add=(geo,m,y)=>{const o=new T.Mesh(geo,m);o.position.y=y;body.add(o);return o};
const white=mat(0xffffff,.35,.38,{map:skin}),dark=mat(0x0c0b10,.8,.35),steel=mat(0x8c8a90,.95,.28);
add(new T.CylinderGeometry(.46,.46,3.3,64,1,true),white,-.35);
const nose=[];for(let i=0;i<=24;i++){const t=i/24;nose.push(new T.Vector2(Math.max(.001,.46*Math.pow(1-t*t,.72)),t*1.35))}
add(new T.LatheGeometry(nose,64),mat(0xece9e4,.35,.35),1.3);
[1.3,-.2,-2].forEach(y=>add(new T.TorusGeometry(.465,.022,10,64),steel,y).rotation.x=Math.PI/2);
add(new T.CylinderGeometry(.46,.5,.16,48),dark,-2.07);
[[0,0],[.24,0],[-.12,.21],[-.12,-.21]].forEach(p=>{const n=add(new T.CylinderGeometry(.07,.15,.32,24,1,true),mat(0x55504e,.95,.35,{side:T.DoubleSide}),-2.3);n.position.x=p[0];n.position.z=p[1]});
const sh=new T.Shape();sh.moveTo(.44,-1.15);sh.lineTo(1.02,-1.95);sh.lineTo(1.02,-2.3);sh.lineTo(.44,-2.05);
const fin=new T.ExtrudeGeometry(sh,{depth:.04,bevelEnabled:true,bevelSize:.012,bevelThickness:.012,bevelSegments:2});fin.translate(0,0,-.02);
for(let i=0;i<4;i++)add(fin,dark,0).rotation.y=i*Math.PI/2+.4;
const fire=tex(canvas(64,256,(g,w,h)=>{const l=g.createLinearGradient(0,0,0,h);l.addColorStop(0,'rgba(190,220,255,1)');l.addColorStop(.18,'rgba(255,225,150,.95)');l.addColorStop(.55,'rgba(255,110,40,.5)');l.addColorStop(1,'rgba(120,30,20,0)');g.fillStyle=l;g.fillRect(0,0,w,h)}));
const flames=[.34,.18].map((r,i)=>{const geo=new T.ConeGeometry(r,i?1.1:2,32,1,true);geo.rotateX(Math.PI);geo.translate(0,i?-.55:-1,0);
  return add(geo,new T.MeshBasicMaterial({map:fire,transparent:true,blending:T.AdditiveBlending,depthWrite:false}),-2.45)});
rocket.add(body);

// planets
const atmo=(color,strength)=>new T.Mesh(new T.SphereGeometry(1.75*1.07,64,48),new T.ShaderMaterial({transparent:true,depthWrite:false,side:T.BackSide,blending:T.AdditiveBlending,
  uniforms:{c:{value:new T.Color(color)},k:{value:strength}},
  vertexShader:'varying vec3 n;varying vec3 v;void main(){vec4 m=modelViewMatrix*vec4(position,1.);n=normalize(normalMatrix*normal);v=-m.xyz;gl_Position=projectionMatrix*m;}',
  fragmentShader:'uniform vec3 c;uniform float k;varying vec3 n;varying vec3 v;void main(){float d=clamp(abs(dot(normalize(n),normalize(v)))/.36,0.,1.);gl_FragColor=vec4(c,d*d*k);}'}));
const sphere=new T.SphereGeometry(1.75,96,64);
const make=()=>{const g=new T.Group(),m=new T.Mesh(sphere,new T.MeshStandardMaterial({color:0x777777,roughness:1,metalness:0}));g.add(m);g.userData.ball=m;return g};
const mars=make(),saturn=make(),moon=make();
mars.add(atmo(0xff9066,.75));
const sb=saturn.userData.ball;sb.scale.set(.8,.72,.8);
const rg=new T.RingGeometry(1.7,3.15,160,1),pos=rg.attributes.position,uv=rg.attributes.uv,v=new T.Vector3();
for(let i=0;i<pos.count;i++){v.fromBufferAttribute(pos,i);uv.setXY(i,(v.length()-1.7)/1.45,.5)}
const rt=tex(pixels(1024,4,x=>{const u=x/1024,n=fbm(u*90,0,0,4),m=fbm(u*17,5,0,3);
  let a=u<.24?.22+n*.25:u<.66?.55+m*.55:u<.71?.05:.45+n*.45;if(u>.9&&u<.915)a=.08;a*=clamp(u*14)*clamp((1-u)*25);
  const c=mix([150,128,108],[232,214,182],(m-.3)*2.2+(u>.24&&u<.66?.3:0));return[c[0],c[1],c[2],clamp(a)*255]}));
const ring=new T.Mesh(rg,new T.MeshBasicMaterial({map:rt,transparent:true,side:T.DoubleSide,depthWrite:false}));ring.rotation.x=-Math.PI/2;
saturn.add(ring);saturn.rotation.set(.4,0,-.32);
const objs=[rocket,mars,saturn,moon];objs.forEach(o=>S.add(o));
[['mars',mars,.07],['saturn',saturn,0],['moon',moon,.09]].forEach(([k,g,bump],i)=>setTimeout(()=>{
  const [c,h]=planet(k),m=g.userData.ball.material;m.map=tex(c);if(bump){m.bumpMap=new T.CanvasTexture(h);m.bumpScale=bump}m.color.set(0xffffff);m.needsUpdate=true;if(calm)frame(0)},80+i*150));

// rocky ground
const gg=new T.PlaneGeometry(40,14,220,90),gp=gg.attributes.position,cols=[];
for(let i=0;i<gp.count;i++){const x=gp.getX(i),y=gp.getY(i),ridge=1-Math.abs(fbm(x*.55,y*.55,0,5)*2-1),n=fbm(x*2.6,y*2.6,3,4),h=Math.pow(ridge,3)*1.25+n*.45;
  gp.setZ(i,h);const c=mix([52,28,32],[138,82,70],h-.35+(n-.5));cols.push(...c.map(q=>Math.pow(q/255,2.2)))}
gg.setAttribute('color',new T.Float32BufferAttribute(cols,3));gg.computeVertexNormals();
const ground=new T.Mesh(gg,new T.MeshStandardMaterial({vertexColors:true,roughness:1,flatShading:true}));
ground.rotation.x=-Math.PI/2;ground.position.set(0,-4.7,-5);S.add(ground);

const dot=tex(canvas(32,32,g=>{const r=g.createRadialGradient(16,16,0,16,16,16);r.addColorStop(0,'#fff');r.addColorStop(.3,'rgba(255,255,255,.7)');r.addColorStop(1,'rgba(255,255,255,0)');g.fillStyle=r;g.fillRect(0,0,32,32)}));
const sp=[],sc=[];for(let i=0;i<1400;i++){sp.push((Math.random()-.5)*50,(Math.random()-.5)*34,-8-Math.random()*12);const k=Math.pow(Math.random(),3)*.8+.2,w=Math.random();sc.push(k,k*.92,k*(w<.3?.75:1))}
const sg=new T.BufferGeometry();sg.setAttribute('position',new T.Float32BufferAttribute(sp,3));sg.setAttribute('color',new T.Float32BufferAttribute(sc,3));
const stars=new T.Points(sg,new T.PointsMaterial({size:.14,map:dot,vertexColors:true,transparent:true,depthWrite:false}));S.add(stars);

let W,H,mobile;
function size(){W=$('gl').clientWidth;H=$('gl').clientHeight;mobile=W<800;R.setSize(W,H,false);cam.aspect=W/H;cam.updateProjectionMatrix()}
addEventListener('resize',()=>{size();if(calm)frame(0)});size();
const worlds=[...document.querySelectorAll('.world')],show=[1,0,0,0];
let last=0;
function frame(ms){
  const dt=Math.min(.05,(ms-last)/1000);last=ms;
  const ease=calm?1:1-Math.exp(-dt*16),t=calm?0:ms/1000,vh=innerHeight,half=Math.tan(cam.fov*Math.PI/360)*14,wide=half*cam.aspect;
  const hero=clamp(scrollY/vh);
  let active=scrollY<vh*.8?0:-1;
  worlds.forEach(w=>{const r=w.getBoundingClientRect();if(r.top<vh*.75&&r.bottom>vh*.35)active=+w.dataset.obj});
  let any=false;
  objs.forEach((o,i)=>{
    show[i]+=((i===active?1:0)-show[i])*ease;
    const s=show[i];o.visible=s>.01;any=any||o.visible;
    if(i===0){o.scale.setScalar((mobile?.8:.95)*s);o.position.set(0,.3+hero*hero*7+Math.sin(t*1.4)*.1,0)}
    else{o.scale.setScalar((mobile?Math.min(1,wide/(i===2?3.2:2.4)):1.1)*(.6+.4*s));o.position.set(mobile?0:-wide*.45,(mobile?half*.42:0)+Math.sin(t)*.08,0);
      o.userData.ball.rotation.y=t*.12+scrollY*.0025+(1-s)*2;o.visible=s>.3}
  });
  body.rotation.y=t*.4+scrollY*.006;rocket.rotation.z=-.14+hero*.45;
  flames.forEach((f,i)=>f.scale.set(1+Math.sin(t*41+i)*.05,1+hero*1.4+Math.sin(t*33+i*2)*.1+Math.sin(t*57)*.06,1));
  ground.visible=scrollY<vh*1.1;ground.position.y=-4.7+scrollY/vh*2*half;
  stars.rotation.z=t*.006;stars.position.y=(scrollY*.001)%4;stars.visible=any||ground.visible;
  R.render(S,cam);
  if(!calm)requestAnimationFrame(frame);
}
frame(0);
if(calm)addEventListener('scroll',()=>frame(0),{passive:true});
}
try{scene3d()}catch(e){console.error(e)}
</script>
</body>
</html>
