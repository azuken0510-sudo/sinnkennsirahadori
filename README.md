<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>真剣白刃取り</title>
<style>
*{box-sizing:border-box;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none}
body{margin:0;background:radial-gradient(circle,#2c241d 0%,#0f0c0a 100%);color:#f4ebd9;font-family:"Hiragino Mincho ProN","Yu Mincho",serif;height:100dvh;display:flex;flex-direction:column;align-items:center;justify-content:space-between;overflow:hidden;touch-action:manipulation}
#title-screen{position:fixed;inset:0;background:radial-gradient(circle,#2c241d 0%,#0d0a08 100%);display:flex;flex-direction:column;align-items:center;justify-content:center;z-index:50;padding:20px;text-align:center}
.emblem{width:96px;height:96px;border:2px solid #d4af37;border-radius:50%;display:flex;align-items:center;justify-content:center;margin-bottom:16px;background:rgba(212,175,55,.08)}
h1{font-size:2.5rem;margin:0;letter-spacing:.15em;text-shadow:0 4px 12px #000}
.sub{color:#d4af37;letter-spacing:.2em;margin:6px 0 22px}
.rules{background:rgba(0,0,0,.45);border:1px solid #5c4d3c;border-radius:6px;padding:12px 18px;font-size:.88rem;line-height:1.7;color:#d6c8b8;margin-bottom:22px}
.start-btn{background:linear-gradient(180deg,#e5c158,#b89028);color:#14110f;font-family:inherit;font-size:1.25rem;font-weight:900;letter-spacing:.1em;padding:15px 36px;border:2px solid #fff3c4;border-radius:6px;cursor:pointer;box-shadow:0 6px 20px rgba(212,175,55,.4)}
.start-btn:active{transform:scale(.95)}
header{width:100%;padding:14px 18px;display:flex;justify-content:space-between;align-items:center;z-index:10}
.best{font-size:.9rem;color:#d4af37;border:1px solid #d4af37;padding:4px 10px;border-radius:4px;background:rgba(0,0,0,.5)}
.s-btn{background:none;border:1px solid #8c7a6b;color:#f4ebd9;padding:5px 10px;border-radius:4px;font-family:inherit;font-size:.85rem}
#stage{position:relative;width:100%;flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center}
#flash{position:fixed;inset:0;background:#fff;opacity:0;pointer-events:none;z-index:20;transition:opacity .12s}
#guide{font-size:1.25rem;color:#d4af37;font-weight:bold;letter-spacing:.15em;min-height:32px;pointer-events:none}
#shout{position:absolute;top:10%;font-size:4rem;font-weight:900;color:#e63946;text-shadow:0 0 20px rgba(230,57,70,.8),2px 2px 0 #000;opacity:0;transform:scale(.5);transition:all .07s;z-index:15;pointer-events:none}
#shout.on{opacity:1;transform:scale(1)}
svg{width:270px;height:280px;overflow:visible;pointer-events:none}
#katana{transform-origin:240px 60px;transform:rotate(-75deg);transition:transform .06s ease-in}
#katana.strike{transform:rotate(0deg)}
#katana.blocked{transform:rotate(-12deg)}
.catch{display:none}.ok .ready{display:none}.ok .catch{display:block}
#res{display:none;flex-direction:column;align-items:center;background:rgba(20,17,15,.95);border:2px solid #d4af37;padding:18px 22px;border-radius:8px;text-align:center;z-index:30;max-width:92%}
.rank{font-size:1.9rem;color:#d4af37;font-weight:900;margin:4px 0}
.time{font-size:1.3rem;margin:4px 0 10px}
.desc{font-size:.88rem;color:#cbbba8;margin-bottom:16px;line-height:1.5}
.btns{display:flex;flex-wrap:wrap;justify-content:center;gap:8px}
.btn{padding:10px 14px;font-size:.9rem;font-family:inherit;font-weight:bold;border:none;border-radius:4px;cursor:pointer}
.b1{background:#d4af37;color:#14110f}.b2{background:#3d332a;color:#f4ebd9;border:1px solid #8c7a6b}.b3{background:#1da1f2;color:#fff}
footer{padding:12px;font-size:.8rem;color:#9e8e7e;text-align:center}
@keyframes shk{0%,100%{transform:translate(0,0)}25%{transform:translate(-7px,5px)}50%{transform:translate(7px,-5px)}75%{transform:translate(-5px,-4px)}}
.shake{animation:shk .25s}
</style>
</head>
<body>
<div id="flash"></div>
<div id="title-screen">
  <div class="emblem"><svg width="54" height="54" viewBox="0 0 64 64"><line x1="12" y1="52" x2="52" y2="12" stroke="#d4af37" stroke-width="4" stroke-linecap="round"/><line x1="52" y1="52" x2="12" y2="12" stroke="#d4af37" stroke-width="4" stroke-linecap="round"/></svg></div>
  <h1>真剣白刃取り</h1>
  <div class="sub">反射神経の極み</div>
  <div class="rules">一、合図があるまで動かずに気配を読め<br>二、「斬！」の声と同時に画面をタップせよ<br>三、早すぎればお手つき、遅ければ斬られる</div>
  <div style="color:#d4af37;margin-bottom:20px">最速記録：<span id="t-best">--</span> ms</div>
  <button class="start-btn" onclick="startGame()">いざ尋常に勝負</button>
</div>
<header>
  <div class="best">最速記録: <span id="g-best">--</span> ms</div>
  <button class="s-btn" id="s-btn" onclick="toggleSound()">音：入</button>
</header>
<div id="stage" onpointerdown="tapStage(event)">
  <div id="guide">……気配を読め……</div>
  <div id="shout">斬！</div>
  <svg id="samurai" viewBox="0 0 300 300">
    <circle cx="150" cy="130" r="95" fill="rgba(212,175,55,.08)"/>
    <path d="M95,280 L110,185 L190,185 L205,280 Z" fill="#2b3a4a" stroke="#111" stroke-width="3"/>
    <path d="M130,185 L150,225 L170,185" fill="none" stroke="#f4ebd9" stroke-width="5"/>
    <rect x="105" y="245" width="90" height="22" fill="#4a3525"/>
    <circle cx="150" cy="145" r="32" fill="#e8c39e" stroke="#111" stroke-width="3"/>
    <path d="M118,140 C118,110 182,110 182,140 C182,125 118,125 118,140 Z" fill="#1a1a1a"/>
    <rect x="142" y="98" width="16" height="20" rx="5" fill="#1a1a1a"/>
    <rect x="118" y="130" width="64" height="8" fill="#f4ebd9"/>
    <path d="M130,145 L143,149 M170,145 L157,149" stroke="#111" stroke-width="3" stroke-linecap="round"/>
    <circle cx="137" cy="152" r="2.5" fill="#111"/><circle cx="163" cy="152" r="2.5" fill="#111"/>
    <path d="M143,165 L157,165" stroke="#111" stroke-width="2.5" stroke-linecap="round"/>
    <g class="ready"><path d="M110,195 Q85,220 115,235 M190,195 Q215,220 185,235" fill="none" stroke="#2b3a4a" stroke-width="18" stroke-linecap="round"/><circle cx="118" cy="235" r="8" fill="#e8c39e"/><circle cx="182" cy="235" r="8" fill="#e8c39e"/></g>
    <g class="catch"><path d="M110,195 Q95,130 142,88 M190,195 Q205,130 158,88" fill="none" stroke="#2b3a4a" stroke-width="18" stroke-linecap="round"/><circle cx="143" cy="85" r="9" fill="#e8c39e" stroke="#111" stroke-width="2"/><circle cx="157" cy="85" r="9" fill="#e8c39e" stroke="#111" stroke-width="2"/><circle cx="150" cy="85" r="28" fill="none" stroke="#d4af37" stroke-width="3" stroke-dasharray="8 6"/></g>
    <g id="katana"><path d="M240,56 L115,82 L120,89 L240,64 Z" fill="#e0e6ed" stroke="#7f8c8d" stroke-width="1.5"/><rect x="238" y="48" width="6" height="24" rx="2" fill="#d4af37"/><rect x="244" y="55" width="45" height="10" rx="2" fill="#1a1a1a"/></g>
  </svg>
  <div id="res">
    <div style="color:#b8a898">判定結果</div>
    <div class="rank" id="r-rank">剣聖</div>
    <div class="time" id="r-time">185 ms</div>
    <div class="desc" id="r-desc">神業の白刃取り！</div>
    <div class="btns">
      <button class="btn b1" onclick="startWait()">もう一戦</button>
      <button class="btn b2" onclick="goTitle()">タイトルへ</button>
      <button class="btn b3" onclick="shareX()">Xで報告</button>
    </div>
  </div>
</div>
<footer>「斬！」の合図と同時に画面をタップせよ</footer>
<script>
let st='title',tm=null,t0=0,snd=true,ctx=null,best=localStorage.getItem('sb_best')||'';
const $=id=>document.getElementById(id);
function updBest(){$('t-best').textContent=best||'--';$('g-best').textContent=best||'--'}
updBest();
function tone(f1,f2,d,tp,v){
  if(!snd)return;
  try{
    if(!ctx)ctx=new(window.AudioContext||window.webkitAudioContext)();
    if(ctx.state==='suspended')ctx.resume();
    const o=ctx.createOscillator(),g=ctx.createGain(),n=ctx.currentTime;
    o.type=tp;o.frequency.setValueAtTime(f1,n);o.frequency.exponentialRampToValueAtTime(f2,n+d);
    g.gain.setValueAtTime(v,n);g.gain.exponentialRampToValueAtTime(.01,n+d);
    o.connect(g);g.connect(ctx.destination);o.start(n);o.stop(n+d);
  }catch(e){}
}
function toggleSound(){snd=!snd;$('s-btn').textContent=snd?'音：入':'音：切'}
function flash(c){$('flash').style.background=c;$('flash').style.opacity=.7;setTimeout(()=>$('flash').style.opacity=0,80)}
function startGame(){$('title-screen').style.display='none';startWait()}
function goTitle(){clearTimeout(tm);st='title';$('res').style.display='none';$('title-screen').style.display='flex'}
function startWait(){
  st='wait';$('res').style.display='none';$('guide').style.display='block';$('guide').textContent='……気配を読め……';
  $('shout').classList.remove('on');$('katana').className='';$('samurai').classList.remove('ok');
  tone(140,60,.25,'sine',.4);
  tm=setTimeout(()=>{st='strike';t0=performance.now();$('guide').textContent='';$('shout').classList.add('on');$('katana').classList.add('strike');tone(900,180,.12,'sawtooth',.3)},1500+Math.random()*3000);
}
function showRes(rk,tmTxt,ds,ok){
  st='res';$('guide').style.display='none';$('shout').classList.remove('on');
  $('r-rank').textContent=rk;$('r-rank').style.color=ok?'#d4af37':'#e63946';
  $('r-time').textContent=tmTxt;$('r-desc').textContent=ds;$('res').style.display='flex';
}
function tapStage(e){
  if(e.target.tagName==='BUTTON')return;
  if(st==='wait'){
    clearTimeout(tm);tone(90,45,.4,'sawtooth',.5);flash('#e63946');
    document.body.classList.add('shake');setTimeout(()=>document.body.classList.remove('shake'),250);
    showRes('お手つき（敗北）','早すぎた！','焦って手を出し、虚空を掴んだ隙に斬られた……。',false);
  }else if(st==='strike'){
    const ms=Math.round(performance.now()-t0);
    if(ms<=450){
      tone(2400,1800,.4,'triangle',.5);flash('#fff');$('katana').className='blocked';$('samurai').classList.add('ok');
      if(!best||ms<+best){best=ms;localStorage.setItem('sb_best',best);updBest()}
      let rk='免許皆伝',ds='見事な白刃取り！鋭い刃を両手で完璧に受け止めた。';
      if(ms<=160){rk='神域・剣聖';ds='人間を超越した神速！未来が見えていたかのような白刃取り。'}
      else if(ms<=210){rk='達人・剣豪';ds='電光石火の反応！紙一重のところで白刃をピタリと止めた。'}
      else if(ms>=320){rk='辛勝・町道場級';ds='ギリギリ受け止めたが、額から冷や汗が流れている。'}
      showRes(rk,`反応速度：${ms} ms`,ds,true);
    }else{
      tone(90,45,.4,'sawtooth',.5);flash('#e63946');
