<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
<title>Plush Brawl: Ultimate Showdown</title>
<style>
  :root { color-scheme: dark; --panel:#18243b; --line:#354765; --ink:#f5f7ff; --muted:#b8c5dc; --accent:#83d8ff; }
  * { box-sizing:border-box; }
  body { margin:0; padding:18px; background:radial-gradient(ellipse at top,#253e61,#101827 70%); color:var(--ink); font:16px system-ui,sans-serif; }
  main { max-width:1000px; margin:auto; }
  header { display:flex; justify-content:space-between; align-items:center; gap:12px; flex-wrap:wrap; margin-bottom:14px; }
  h1 { margin:0; font-size:clamp(25px,5vw,42px); letter-spacing:-1px; }
  .eyebrow,.muted { color:var(--muted); }
  .panel { background:rgba(24,36,59,.94); border:1px solid var(--line); border-radius:15px; padding:13px; margin:12px 0; }
  .roster { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:8px; margin:10px 0; }
  button { border:1px solid #526584; border-radius:11px; padding:10px 12px; background:#263956; color:white; font-weight:750; font-size:15px; cursor:pointer; touch-action:manipulation; }
  button:hover { filter:brightness(1.15); }
  button:active { transform:scale(.97); }
  button.selected { outline:3px solid var(--accent); background:#315275; }
  button:disabled { opacity:.4; cursor:not-allowed; }
  .fighter { min-height:90px; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:4px; }
  .fighter .emoji { font-size:32px; }
  .row { display:flex; align-items:center; justify-content:space-between; gap:10px; flex-wrap:wrap; }
  #arena { display:block; width:100%; height:auto; border-radius:14px; border:1px solid #526584; background:#17294d; touch-action:none; }
  .stats { display:grid; grid-template-columns:1fr 1fr; gap:10px; }
  .stat { background:#111c30; border:1px solid var(--line); border-radius:12px; padding:10px; }
  .percent { font-size:27px; font-weight:900; }
  .controls { display:grid; grid-template-columns:repeat(4,1fr); gap:8px; }
  .controls button { min-height:52px; font-size:18px; }
  .controls .special { grid-column:span 2; }
  #status { min-height:24px; font-weight:800; }
  @media(max-width:600px) {
    body { padding:10px; }
    .roster { grid-template-columns:repeat(2,minmax(0,1fr)); }
    .fighter { min-height:75px; }
    .controls button { padding:8px 4px; font-size:15px; }
  }
</style>
</head>
<body>
<main>
  <header>
    <div><div class="eyebrow">THE PLUSHIE FIGHTING LEAGUE</div><h1>PLUSH BRAWL</h1><div class="muted">Ultimate Showdown</div></div>
    <div class="panel" style="margin:0"><b>1 VS CPU</b><div class="muted" style="font-size:12px">3 stocks · Knockouts</div></div>
  </header>

  <section class="panel">
    <b>CHOOSE YOUR FIGHTER</b>
    <div class="roster" id="roster">
      <button class="fighter selected" data-f="0"><span class="emoji">🐱</span><b>SNOWY</b><small>Ice snowball</small></button>
      <button class="fighter" data-f="1"><span class="emoji">🐈</span><b>KITTY</b><small>Fast brawler</small></button>
      <button class="fighter" data-f="2"><span class="emoji">🦅</span><b>LORD FALCON</b><small>Grab specialist</small></button>
      <button class="fighter" data-f="3"><span class="emoji">🦫</span><b>BUC BEAVER</b><small>Heavy hitter</small></button>
    </div>
    <div class="row"><span class="muted" id="description">Snowy freezes opponents with icy attacks.</span><button id="start">START FIGHT ⚔️</button></div>
  </section>

  <canvas id="arena" width="960" height="540" aria-label="Plush Brawl fighting arena"></canvas>
  <section class="stats">
    <div class="stat"><div class="muted">YOUR FIGHTER</div><b id="youName">SNOWY</b><div class="percent" id="youDamage">0%</div><div id="youStocks">♥ ♥ ♥</div></div>
    <div class="stat"><div class="muted">CPU OPPONENT</div><b id="cpuName">KITTY</b><div class="percent" id="cpuDamage">0%</div><div id="cpuStocks">♥ ♥ ♥</div></div>
  </section>

  <section class="panel">
    <div class="row"><b>TOUCH CONTROLS</b><span class="muted">Phone · Tablet · PC</span></div>
    <div class="controls" style="margin-top:10px">
      <button data-key="left">◀ LEFT</button><button data-key="right">RIGHT ▶</button><button data-key="jump">⬆ JUMP</button><button data-key="attack">👊 ATTACK</button>
      <button class="special" data-key="special">❄ SPECIAL</button><button class="special" data-key="grab">✊ GRAB</button>
    </div>
    <p class="muted" style="font-size:13px;margin-bottom:0">Keyboard: A/D move, W jump, J attack, K special, L grab. Touch the buttons on mobile.</p>
  </section>
  <div class="row"><div id="status">Choose your fighter and start!</div><button id="reset">↻ Reset match</button></div>
</main>
<script>
(() => {
  const $ = id => document.getElementById(id);
  const canvas = $("arena"), ctx = canvas.getContext("2d");
  const W = 960, H = 540, floor = {x:125,y:405,w:710,h:30};
  const roster = [
    {name:"SNOWY",emoji:"🐱",color:"#dceafa",accent:"#83d8ff",desc:"Snowy freezes opponents with icy attacks.",speed:4.1,power:1,special:"Snowball"},
    {name:"KITTY",emoji:"🐈",color:"#9d876b",accent:"#dfc29e",desc:"Kitty is fast, agile and relentless.",speed:6,power:.85,special:"Pounce"},
    {name:"LORD FALCON",emoji:"🦅",color:"#8b6549",accent:"#f1ca64",desc:"Lord Falcon rules the air and grabs opponents.",speed:4.5,power:1.05,special:"Sky Dive"},
    {name:"BUC BEAVER",emoji:"🦫",color:"#98623c",accent:"#dca66c",desc:"Buc Beaver is slow, but hits with huge impact.",speed:2.8,power:1.8,special:"Timber Slam"}
  ];
  let selected=0, player, cpu, playing=false, raf=0, last=0, keys={}, pressed={}, effects=[], projectiles=[], winner="";
  const keymap={a:"left",ArrowLeft:"left",d:"right",ArrowRight:"right",w:"jump",ArrowUp:"jump"," ":"jump",j:"attack",k:"special",l:"grab"};
  function makeFighter(id,x,face){return {id,x,y:300,vx:0,vy:0,damage:0,stocks:3,face,ground:false,attack:0,cool:0,special:0,grab:0,stun:0,freeze:0,aiTimer:0};}
  function setSelection(id){
    selected=id;
    document.querySelectorAll("[data-f]").forEach(b=>b.classList.toggle("selected",Number(b.dataset.f)===id));
    $("description").textContent=roster[id].desc;
    $("youName").textContent=roster[id].name;
  }
  function updateHUD(){
    $("youDamage").textContent=Math.floor(player.damage)+"%";
    $("cpuDamage").textContent=Math.floor(cpu.damage)+"%";
    $("youStocks").textContent=player.stocks?"♥ ".repeat(player.stocks):"OUT";
    $("cpuStocks").textContent=cpu.stocks?"♥ ".repeat(cpu.stocks):"OUT";
  }
  function reset(){
    cancelAnimationFrame(raf);
    player=makeFighter(selected,320,1);
    let cpuId=(selected+1+Math.floor(Math.random()*3))%4;
    cpu=makeFighter(cpuId,640,-1);
    effects=[];projectiles=[];winner="";playing=true;
    $("youName").textContent=roster[player.id].name;
    $("cpuName").textContent=roster[cpu.id].name;
    $("status").textContent="FIGHT!";
    updateHUD();last=performance.now();draw();raf=requestAnimationFrame(loop);
  }
  function floating(label,x,y,color="#fff"){effects.push({label,x,y,color,life:32});}
  function hit(attacker,target,damage,knock,freeze=0){
    if(target.stun>0||target.freeze>0)return;
    target.damage+=damage;
    const force=knock*(1+target.damage/100);
    target.vx=attacker.face*force;target.vy=-force*.7;
    target.stun=14;target.freeze=freeze;
    floating(damage+"%!",target.x,target.y-55);
    updateHUD();
  }
  function attack(a,b){
    if(a.cool>0||a.stun>0||a.freeze>0)return;
    a.cool=27;a.attack=12;
    const f=roster[a.id];
    if(Math.abs(a.x-b.x)<105&&Math.abs(a.y-b.y)<100&&Math.sign(b.x-a.x)===a.face)hit(a,b,Math.round(7*f.power),5*f.power);
  }
  function special(a,b){
    if(a.special>0||a.stun>0)return;
    a.special=100;
    if(a.id===0){
      projectiles.push({x:a.x+a.face*35,y:a.y+15,vx:a.face*9,owner:a,r:19,color:"#9beaff",life:90});
    } else if(a.id===1){
      a.vx=a.face*13;a.vy=-3;a.attack=20;
      if(Math.abs(a.x-b.x)<140)hit(a,b,11,8);
    } else if(a.id===2){
      a.vy=-12;a.vx=a.face*8;a.attack=18;
      if(Math.abs(a.x-b.x)<145)hit(a,b,12,8);
    } else {
      a.vy=-9;a.vx=a.face*2;floating("TIMBER!",a.x,a.y,"#ffd18b");
      if(Math.abs(a.x-b.x)<155&&Math.abs(a.y-b.y)<130)hit(a,b,22,12);
    }
  }
  function grab(a,b){
    if(a.grab>0||a.stun>0)return;
    a.grab=40;
    if(Math.abs(a.x-b.x)<85&&Math.abs(a.y-b.y)<85&&Math.sign(b.x-a.x)===a.face)hit(a,b,a.id===2?15:8,a.id===2?11:7);
  }
  function process(a,b,isPlayer){
    if(a.stun>0){a.stun--;return;}
    if(a.freeze>0){a.freeze--;return;}
    if(a.cool>0)a.cool--;if(a.special>0)a.special--;if(a.grab>0)a.grab--;if(a.attack>0)a.attack--;
    let left=false,right=false,jump=false,atk=false,sp=false,gr=false;
    if(isPlayer){
      left=keys.left;right=keys.right;jump=pressed.jump;atk=pressed.attack;sp=pressed.special;gr=pressed.grab;
    } else {
      const dx=player.x-a.x,dy=player.y-a.y;
      a.aiTimer--;
      left=dx<-65;right=dx>65;
      if(Math.abs(dx)<100&&Math.abs(dy)<95){atk=a.cool===0&&Math.random()<.075;gr=a.id===2&&a.grab===0&&Math.random()<.025;}
      if(a.aiTimer<0){a.aiTimer=30+Math.random()*35;if(Math.random()<.2)sp=true;if(Math.random()<.2&&a.ground)jump=true;}
    }
    const direction=(right?1:0)-(left?1:0);
    if(direction){a.vx+=direction*roster[a.id].speed*.2;a.face=direction;}else a.vx*=.83;
    a.vx=Math.max(-roster[a.id].speed,Math.min(roster[a.id].speed,a.vx));
    if(jump&&a.ground){a.vy=-12;a.ground=false;}
    if(atk)attack(a,b);if(sp)special(a,b);if(gr)grab(a,b);
    a.vy+=.48;a.x+=a.vx;a.y+=a.vy;a.ground=false;
    if(a.y+55>=floor.y&&a.x>floor.x-30&&a.x<floor.x+floor.w+30&&a.vy>=0){a.y=floor.y-55;a.vy=0;a.ground=true;}
    if(a.x<0||a.x>W||a.y>H+100){
      a.stocks--;updateHUD();
      if(a.stocks>0){a.x=isPlayer?320:640;a.y=250;a.vx=0;a.vy=0;a.damage=0;floating("RESPAWN!",W/2,180);}
      else{playing=false;winner=isPlayer?"CPU WINS!":"YOU WIN!";$("status").textContent=winner;}
    }
    if(isPlayer){pressed.jump=false;pressed.attack=false;pressed.special=false;pressed.grab=false;}
  }
  function drawFighter(a){
    const f=roster[a.id];
    ctx.save();ctx.translate(a.x,a.y);if(a.face<0)ctx.scale(-1,1);
    ctx.fillStyle="rgba(0,0,0,.22)";ctx.beginPath();ctx.ellipse(0,90,36,9,0,0,Math.PI*2);ctx.fill();
    ctx.fillStyle=f.color;ctx.beginPath();ctx.ellipse(0,35,29,42,0,0,Math.PI*2);ctx.fill();
    ctx.fillStyle=f.accent;ctx.beginPath();ctx.arc(0,-8,30,0,Math.PI*2);ctx.fill();
    if(a.id===1){ctx.fillStyle=f.color;ctx.beginPath();ctx.moveTo(-23,-26);ctx.lineTo(-28,-58);ctx.lineTo(-5,-36);ctx.fill();ctx.beginPath();ctx.moveTo(23,-26);ctx.lineTo(28,-58);ctx.lineTo(5,-36);ctx.fill();}
    if(a.id===2){ctx.fillStyle="#f5d15b";ctx.beginPath();ctx.moveTo(22,-15);ctx.lineTo(48,-5);ctx.lineTo(22,0);ctx.fill();}
    if(a.id===3){ctx.fillStyle="#fff";ctx.fillRect(5,-2,12,9);}
    ctx.fillStyle="#17202c";ctx.beginPath();ctx.arc(10,-13,4,0,Math.PI*2);ctx.fill();
    ctx.fillStyle=f.accent;ctx.fillRect(-28,60,20,13);ctx.fillRect(9,60,20,13);
    ctx.fillStyle="#fff";ctx.font="bold 12px system-ui";ctx.textAlign="center";ctx.fillText(f.name,0,-69);
    if(a.attack>0){ctx.strokeStyle=f.accent;ctx.lineWidth=8;ctx.beginPath();ctx.arc(34,25,32,-1,1);ctx.stroke();}
    if(a.freeze>0){ctx.strokeStyle="#9ceaff";ctx.lineWidth=5;ctx.beginPath();ctx.arc(0,20,43,0,Math.PI*2);ctx.stroke();}
    ctx.restore();
  }
  function draw(){
    const g=ctx.createLinearGradient(0,0,0,H);g.addColorStop(0,"#17294d");g.addColorStop(1,"#6c94aa");ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
    for(let i=0;i<8;i++){ctx.fillStyle="rgba(255,255,255,.10)";ctx.beginPath();ctx.arc(i*145+25,100+(i%3)*35,30,0,Math.PI*2);ctx.fill();}
    ctx.fillStyle="#26394d";ctx.fillRect(0,445,W,95);
    ctx.fillStyle="#4e8c72";ctx.fillRect(floor.x,floor.y,floor.w,floor.h);ctx.fillStyle="#a9e6b4";ctx.fillRect(floor.x,floor.y,floor.w,7);
    ctx.fillStyle="rgba(255,255,255,.14)";ctx.fillRect(345,300,270,12);ctx.fillStyle="#91b5c8";ctx.fillRect(345,300,270,6);
    ctx.fillStyle="#fff";ctx.font="bold 28px system-ui";ctx.textAlign="center";ctx.fillText("PLUSH BRAWL",W/2,52);
    if(player)drawFighter(player);if(cpu)drawFighter(cpu);
    for(const e of effects){ctx.globalAlpha=Math.max(0,e.life/32);ctx.fillStyle=e.color;ctx.font="bold 22px system-ui";ctx.fillText(e.label,e.x,e.y);ctx.globalAlpha=1;}
    for(const b of projectiles){ctx.fillStyle=b.color;ctx.beginPath();ctx.arc(b.x,b.y,b.r,0,Math.PI*2);ctx.fill();ctx.strokeStyle="#fff";ctx.lineWidth=3;ctx.stroke();}
    if(!playing){ctx.fillStyle="rgba(5,10,25,.72)";ctx.fillRect(0,0,W,H);ctx.fillStyle="#fff";ctx.font="bold 48px system-ui";ctx.fillText(winner||"PLUSH BRAWL",W/2,220);ctx.font="22px system-ui";ctx.fillText("Press START FIGHT to play again",W/2,275);}
  }
  function loop(now){
    if(!playing)return;
    last=now;process(player,cpu,true);if(playing)process(cpu,player,false);
    for(let i=projectiles.length-1;i>=0;i--){
      const b=projectiles[i];b.x+=b.vx;b.life--;
      const target=b.owner===player?cpu:player;
      if(Math.abs(b.x-target.x)<40&&Math.abs(b.y-target.y)<55){hit(b.owner,target,12,7,b.owner.id===0?40:0);projectiles.splice(i,1);continue;}
      if(b.life<=0||b.x<0||b.x>W)projectiles.splice(i,1);
    }
    effects.forEach(e=>{e.life--;e.y-=.5;});effects=effects.filter(e=>e.life>0);
    draw();raf=requestAnimationFrame(loop);
  }
  document.querySelectorAll("[data-f]").forEach(b=>b.addEventListener("click",()=>{if(!playing)setSelection(Number(b.dataset.f));}));
  $("start").addEventListener("click",reset);$("reset").addEventListener("click",reset);
  window.addEventListener("keydown",e=>{const k=keymap[e.key]||keymap[e.key.toLowerCase()];if(k){e.preventDefault();if(!keys[k])pressed[k]=true;keys[k]=true;}});
  window.addEventListener("keyup",e=>{const k=keymap[e.key]||keymap[e.key.toLowerCase()];if(k){keys[k]=false;pressed[k]=false;}});
  document.querySelectorAll("[data-key]").forEach(b=>{
    const k=b.dataset.key;
    const down=e=>{e.preventDefault();keys[k]=true;pressed[k]=true;};
    const up=e=>{e.preventDefault();keys[k]=false;};
    b.addEventListener("pointerdown",down);b.addEventListener("pointerup",up);b.addEventListener("pointercancel",up);b.addEventListener("pointerleave",up);
  });
  draw();
})();
</script>
</body>
</html>
