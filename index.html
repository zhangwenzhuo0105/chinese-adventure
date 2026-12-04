<!doctype html><html lang="en"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Chinese Arcade</title><style>
:root{color-scheme:dark;--back:#211e34;--panel:#302a43;--line:#594b69;--cream:#fff0d6;--muted:#d2bed3;--gold:#ffcf83;--mint:#a5e4c6}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;background:radial-gradient(ellipse at 50% 0%,#443451,var(--back) 52%);color:var(--cream);font:16px/1.5 system-ui,sans-serif}
main{max-width:1120px;margin:auto;padding:26px clamp(12px,3vw,32px) 40px}
header{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}
h1{margin:0;color:var(--gold);font-family:ui-monospace,monospace;font-size:clamp(28px,5vw,44px);letter-spacing:-.055em;text-shadow:3px 4px #6e465f}
nav,#settings,#controls{display:flex;gap:8px;flex-wrap:wrap}
button,select,input{font:inherit}
button,select,.hanzi{color:var(--cream);background:#3c344f;border:1px solid #776687;border-radius:5px;padding:8px 12px}
button,select{cursor:pointer;font-weight:650}
button:hover{background:#594563;color:#fff8ea}
:focus-visible{outline:2px solid var(--mint);outline-offset:3px}
header+small{display:block;margin:4px 0 18px}
small{color:var(--muted)}
section{background:var(--panel);border:1px solid var(--line);padding:14px;margin:14px 0 20px;border-radius:8px}
#settings{gap:10px 24px;align-items:center}
#settings select{margin-inline:5px}
input[type=checkbox]{accent-color:var(--mint)}
#menu{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,225px),1fr));gap:16px}
.tile{padding:0;text-align:left;background:#322a43;border:1px solid #645370;border-radius:8px;overflow:hidden;box-shadow:0 4px #171425;transition:transform .15s,border-color .15s}
.tile:hover{transform:translateY(-2px);border-color:var(--gold)}
.tile canvas{display:block;width:100%;aspect-ratio:3;image-rendering:pixelated}
.tile-caption{display:flex;gap:6px 8px;justify-content:space-between;align-items:center;padding:10px 12px;border-top:1px solid #645370;flex-wrap:wrap}
.tile-caption small{color:var(--mint);white-space:nowrap}
#cv{display:block;width:100%;background:#483854;border:2px solid #776687;border-radius:5px;image-rendering:pixelated;touch-action:none}
#hud{font:700 13px/1.6 ui-monospace,monospace;color:var(--gold);margin:0 0 9px}
#controls{justify-content:center;margin-top:12px}
#controls button{touch-action:none}
#panel{margin-top:12px;padding:14px;background:#242033;border:1px solid var(--line);border-radius:5px}
#panel h2{margin:0 0 10px;font-size:clamp(18px,3vw,24px)}
#panel button{margin:3px 6px 3px 0}
#feedback{color:var(--gold);margin:9px 0 0}
.hanzi{max-width:100%;width:15em;margin-right:8px}
.pinyin{display:block;font-size:1.7rem;letter-spacing:.035em;color:var(--mint);margin-bottom:4px}
table{width:100%;border-collapse:collapse}
td,th{padding:8px;text-align:left;border-bottom:1px solid var(--line)}
.power-shop{background:var(--panel);color:var(--cream);border:2px solid var(--line);border-radius:8px;max-width:min(92vw,420px);padding:20px}
.power-shop::backdrop{background:#191527bd}
.power-shop h2{margin:0}
.power-shop small{display:block;margin-top:4px}
.power-shop button:disabled{opacity:.55;cursor:default}
[hidden]{display:none!important}
@media(max-width:520px){main{padding-top:14px}#menu{grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.tile-caption{padding:8px}.tile-caption strong{font-size:.9rem}#panel,section{padding:8px}td,th{padding:4px}}
@media(prefers-reduced-motion:reduce){.tile{transition:none}}
@media print{body,section{background:white;color:black}header,header+small,#menu,#game,#settings,#report button{display:none!important}small{color:black}}
</style><main><header><h1>Chinese Arcade</h1><nav><button onclick="home()">Home</button><button onclick="pause()">Pause / Resume</button><button onclick="report()">Learning Report</button></nav></header><small>IM1 · Unit 2 · Pet Care · No login · Session only</small><section id="settings"><label>Listening mix <select id="mix"><option value="60">60%</option><option value="30">30%</option><option value="100">100%</option></select></label><label>Session minutes <select id="limit"><option>8</option><option>5</option><option>10</option><option>15</option><option>30</option></select></label><label><input type="checkbox" id="sound"> Game sound</label></section><div id="menu"></div><section id="game" hidden><div id="hud"></div><canvas id="cv" width="960" height="440"></canvas><div id="controls"></div><div id="panel"></div></section><section id="report" hidden></section></main>
<script>
const vocab=[["父母","parents"],["安全","safety"],["培养","develop"],["习惯","habit"],["其实","actually"],["担心","worry"],["照顾","take care of"],["严格","strict"],["帮助","help"],["别人","other people"],["性格","personality"],["已经","already"],["收拾干净","clean up"],["懒","lazy"],["好处","benefit"],["坏处","drawback"],["管理","manage"],["进步","progress"],["责任心","sense of responsibility"],["关心","care about"],["养","raise a pet"],["比较","relatively"],["选择","choose"],["幸运","lucky"],["弄脏","make dirty"],["喂","feed"],["打针","get an injection"],["至少","at least"],["不得不","have to"],["认为","think / believe"]];
const blanks=[["我每天___要喂狗两次。","至少","其实","比较","已经"],["小狗把房间___了。","弄脏","培养","管理","选择"],["养宠物可以___责任心。","培养","打针","弄脏","喂"],["小狗不吃饭，我很___。","担心","严格","懒","幸运"],["我每天给小狗食物，所以我每天都要___它。","喂","打针","弄脏","选择"],["以前我很懒，现在我___改变了。","已经","至少","不得不","别人"],["小狗生病了，我___带它去看医生。","不得不","比较","其实","性格"],["养狗有好处，也有___。","坏处","父母","安全","别人"]];
const sentences=[['我每天至少喂狗两次。','I feed my dog at least twice a day.','我每天/至少/喂狗/两次。'],['养宠物可以培养责任心。','Keeping pets can develop responsibility.','养宠物/可以/培养/责任心。'],['小狗生病了，我很担心。','My dog is sick, so I am worried.','小狗/生病了，/我/很担心。'],['我不得不带小狗去打针。','I have to take my dog to get an injection.','我/不得不/带小狗/去打针。'],['以前我比较懒。','I used to be relatively lazy.','以前/我/比较/懒。'],['我已经收拾干净房间了。','I have already cleaned up the room.','我/已经/收拾干净/房间了。'],['父母对我很严格。','My parents are very strict with me.','父母/对我/很/严格。'],['小狗把地板弄脏了。','The dog made the floor dirty.','小狗/把地板/弄脏/了。'],['我认为养狗有很多好处。','I think keeping a dog has many benefits.','我认为/养狗/有/很多好处。'],['我喜欢帮助别人。','I like helping other people.','我/喜欢/帮助/别人。'],['其实照顾宠物并不容易。','Actually, caring for pets is not easy.','其实/照顾宠物/并不/容易。'],['我们要关心宠物的安全。','We should care about pet safety.','我们/要/关心/宠物的安全。'],['我选择养一只猫。','I choose to keep a cat.','我/选择/养/一只猫。'],['我的学习有了进步。','I have made progress in my studies.','我的学习/有了/进步。'],['我每天管理自己的时间。','I manage my time every day.','我/每天/管理/自己的时间。'],['这只狗的性格很好。','This dog has a good personality.','这只狗/的性格/很/好。']];
const shuffle=a=>{a=[...a];for(let i=a.length-1;i>0;i--){let j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};
const bank=[];function add(type,prompt,a,options,audio,word,parts){bank.push({id:bank.length,type,prompt,a,options,audio,word,parts})}for(const [w,e] of vocab){let other=shuffle(vocab.filter(x=>x[0]!==w)).slice(0,3);add('Reading','What does '+w+' mean?',e,[e,...other.map(x=>x[1])],null,w);add('Listening: meaning','Listen and choose the meaning',e,[e,...other.map(x=>x[1])],w,w);add('Listening: characters','Listen and choose the Chinese word',w,[w,...other.map(x=>x[0])],w,w)}for(const [z,e,p] of sentences){let o=shuffle(sentences.filter(x=>x[0]!==z)).slice(0,3);add('Listening: sentence meaning','Listen and choose the meaning',e,[e,...o.map(x=>x[1])],z,z);add('Listening: sentence','Listen and choose the Chinese sentence',z,[z,...o.map(x=>x[0])],z,z);add('Listening: order','Listen and build the sentence',z,null,z,z,p.split('/'));add('Sentence building','Build the sentence: '+e,z,null,null,z,p.split('/'))}for(const [q,a,...o] of blanks)add('Context',q,a,[a,...o],null,a);

const pinyin = [
  'fù mǔ','ān quán','péi yǎng','xí guàn','qí shí','dān xīn',
  'zhào gù','yán gé','bāng zhù','bié rén','xìng gé','yǐ jīng',
  'shōu shi gān jìng','lǎn','hǎo chu','huài chu','guǎn lǐ','jìn bù',
  'zé rèn xīn','guān xīn','yǎng','bǐ jiào','xuǎn zé','xìng yùn',
  'nòng zāng','wèi','dǎ zhēn','zhì shǎo','bù dé bù','rèn wéi'
];
vocab.forEach(([word,meaning],i)=>{
  add('Pinyin typing','看拼音，输入汉字',word,null,null,word);
  Object.assign(bank.at(-1),{pinyin:pinyin[i],meaning});
});

</script>

<script>
/* Original pixel art. Sprites share a dark outline, a midtone and a highlight. */
const ink = '#202039';
const heroSprite = [
  '...ooooo.......',
  '..ohhhhhooo....',
  '.ohHHHhhhhho...',
  '.ohHhhhhhhho...',
  '.ohhhsssshhho..',
  '.ohhsssssssho..',
  '..osEESSsEsSo..',
  '..osEESssEsSo..',
  '..ospSSSpSsSo..',
  '...ossssssso...',
  '....ooosooo....',
  '...oatgtao.....',
  '..oaatgtaaao...',
  '..oSaagaaSo....',
  '...oaaaaao.....',
  '....obobo......',
  '....obobo......',
  '...oWoooWo.....'
];
const heroColors = {
  o:ink,h:'#47324c',H:'#78536a',s:'#e8a77c',S:'#ffd39c',E:'#30273e',
  p:'#ed876f',a:'#239995',t:'#61d9b2',g:'#ffce76',b:'#485480',W:'#fff2d7'
};
const critter = [
  '...oo......oo...', '..oWWo....oWWo..', '..oWWooooooWWo..',
  '..oaAAaaaaAAao..', '.oaAAaaaaaaaaao.', 'oaWWEaaaaEWWaao',
  'oaWEEaaaaEEWaao', 'oapaaaoooaaapao', 'oaaaaaoWooaaaao',
  '.oabaaaaaaaabo.', '..oobbbbbbboo..', '..ooo....ooo...'
];
const fishSprite = [
  '......oo........', '.....oAAoo......', 'oo..oAAAAAooo...',
  'oaooaAAaaaWWao..', 'oaaaaAaaaaWEaoo.', '.oaaaaaaaaaaaao.',
  'oaoobaaaaaaaao..', 'oo..ooobboooo...', '.......oo.......'
];
function sprite(rows, palette, x, y, size=3, flip=false) {
  c.save();
  c.translate(Math.round(x),Math.round(y));
  if(flip)c.scale(-1,1);
  rows.forEach((row,j)=>{
    const left=-Math.floor(rows[0].length/2)*size;
    for(let k=0;k<row.length;k++){
      const color=palette[row[k]];
      if(color)rect(left+k*size,j*size,size,size,color);
    }
  });
  c.restore();
}
function shadow(x,y,w=21) {
  rect(Math.round(x-w),Math.round(y-2),w*2,4,'#15152e28');
  rect(Math.round(x-w+5),Math.round(y-4),w*2-10,8,'#15152e22');
}
function block(x,y,w,h,col) {
  x=Math.round(x);y=Math.round(y);
  rect(x,y,w,h,ink);
  rect(x+2,y+2,w-4,h-4,col);
  rect(x+2,y+2,w-4,2,'#fff5d55c');
  rect(x+w-4,y+4,2,h-6,'#18163038');
  rect(x+2,y+h-4,w-4,2,'#18163038');
}
function heroArt(x,y) {
  const moving=mode==='play'&&(keys.ArrowLeft||keys.ArrowRight||keys.ArrowUp||keys.ArrowDown);
  const stride=moving?Math.round(Math.sin((g?.t||0)*22)):0;
  const rows=stride ? [...heroSprite.slice(0,-3),
    stride>0?'....oboboo.....':'...oobobo......',
    stride>0?'...oWoobbo.....':'...obooWo......',
    stride>0?'........oWo....':'..oWo..........'] : heroSprite;
  shadow(x,y+15,22);
  sprite(rows,heroColors,x,y-38-Math.abs(stride)*2,3,!!keys.ArrowLeft&&!keys.ArrowRight);
}
function monsterArt(x,y,kind=0,scale=1) {
  const themes=[['#986abd','#daa6e7','#62477f'],['#c35373','#fa8b98','#843f61'],['#6fa65c','#b6dc73','#46745f']];
  const [a,A,b]=themes[kind%3];
  shadow(x,y+15,Math.round(22*scale));
  sprite(critter,{o:ink,a,A,b,W:'#fff1be',E:'#30263f',p:'#ee93a5'},x,
    y-23*scale+Math.round(Math.sin((g?.t||0)*7+x)*2),Math.round(3*scale));
}
function fishArt(x,y,big=false) {
  const [a,A,b]=[['#df8551','#ffcf72','#a65862'],['#bf618d','#f6a8b6','#814978'],
    ['#3b989e','#93e1c7','#47628d']][Math.abs(Math.floor(y))%3];
  sprite(fishSprite,{o:ink,a,A,b,W:'#fff1ce',E:ink},x,y-(big?24:12),big?6:3);
}
function powerArt(x,y) {
  const lift=Math.round(Math.sin((g?.t||0)*5+x)*4);
  sprite(['...oo...','..oWWo..','.oWAAao.','oWAaAaao','oAaAAabo','.oaabbo.','..obbo..','...oo...'],
    {o:'#684760',W:'#fff4c4',A:'#ffdd84',a:'#efa956',b:'#ba6b61'},x,y+lift-12);
}
function towerArt(x,y) {
  shadow(x,y+15);
  sprite(['oo..oo..oo','oAoooAoooA','oAAAAAAAAo','oooAAAAooo','..oabbao..','..oaWWao..',
    '..oaWbao..','..oaaaao..','..oaaaao..','.obbbbbbo.','oooooooooo'],
    {o:ink,A:'#a7bfd0',a:'#66859e',b:'#4e6485',W:'#ffcd76'},x,y-30,4);
}

const themes=[
  ['#629ba0','#ffe0a4','#82a992','#548e7c','#37685e'],
  ['#40365e','#b27f9e','#694e76','#4b3b62','#332d50'],
  ['#769e91','#e8dba5','#729484','#4e7466','#3f635a'],
  ['#388aa2','#9bd6c6','#448b9f','#31758e','#27566f'],
];
const snap=n=>Math.round(n/4)*4;
function skyDisk(x,y,col) {
  rect(x+16,y,52,8,col);rect(x+8,y+8,68,12,col);
  rect(x,y+20,84,40,col);rect(x+8,y+60,68,12,col);rect(x+16,y+72,52,8,col);
}
function cloud(x,y,col) {
  rect(x,y+16,128,12,col);rect(x+12,y+8,102,12,col);
  rect(x+34,y+4,55,8,col);rect(x+48,y,30,8,col);
}
function ridges(i,t,col,base,amp,step) {
  for(let x=0;x<W;x+=step){
    const n=(x+snap(t)+i*113)/88;
    const y=snap(base-(Math.sin(n)*.65+Math.sin(n*2.1)*.35)*amp);
    rect(x,y,step,H-y,col);
  }
}
function plant(x,y,col,stem) {
  rect(x+4,y-24,4,24,stem);rect(x,y-15,6,4,stem);rect(x+8,y-11,7,4,stem);
  rect(x+2,y-26,8,6,col);rect(x+4,y-28,4,10,col);
}
function scene(i=g.i,t=g.t) {
  const [top,light,far,near,floor]=themes[i];
  const grad=c.createLinearGradient(0,0,0,H);
  grad.addColorStop(0,top);grad.addColorStop(1,light);
  c.fillStyle=grad;c.fillRect(0,0,W,H);

  if(i===3){
    for(let j=0;j<8;j++){
      c.fillStyle='#d7f8df1d';
      c.beginPath();c.moveTo(j*148,0);c.lineTo(j*148+24,0);
      c.lineTo(j*148-88,H);c.lineTo(j*148-149,H);c.fill();
    }
    ridges(i,t*3,far,359,47,12);ridges(i,t*6,near,412,27,8);
    for(let j=0;j<48;j++){
      const x=snap((j*147+t*13)%W),y=32+(j*47)%385;
      rect(x,y,12+j%5*8,2,'#e7f7df48');
      if(j%5===0)rect(x+16,y+5,20,2,'#e7f7df38');
    }
    for(let j=0;j<24;j++)plant(j*43,440-j%4*5,near,floor);
  }else if(i===1){
    rect(0,0,W,H,top);
    for(let y=0;y<H;y+=36){
      for(let x=-64;x<W;x+=96){
        const bx=x+(y%72?44:0);
        rect(bx,y,93,33,(x+y)%5===0?'#ffffff12':'#ffffff08');
        rect(bx+2,y+2,86,2,'#ffffff08');
      }
    }
    for(let j=0;j<5;j++){
      const x=75+j*206;
      rect(x,28,38,60,near);rect(x-5,83,48,6,ink);
      rect(x+15,65,8,18,'#a26b71');rect(x+9,53,20,15,'#eb9671');
      rect(x+14,47,10,18,'#ffd58a');
    }
    rect(0,410,W,30,floor);rect(0,410,W,4,far);
  }else{
    skyDisk(742,49,'#ffe3a5');
    for(let j=0;j<6;j++){
      const x=snap(((j*206-t*(5+j%2))%1232+1232)%1232)-140;
      cloud(x,40+(j*43)%116,'#fff1d6a6');
    }
    ridges(i,t*4,far,278,75,14);ridges(i,t*9,near,350,52,10);
    ridges(i,t*13,floor,420,25,8);
    for(let j=0;j<25;j++)plant(j*41+7,425+j%3*7,j%5===0?'#f3c483':near,floor);
  }
  for(let j=0;j<65;j++){
    const x=(j*109+i*37)%W,y=(j*53+47)%H;
    rect(x,y,2,2,'#ffefc339');
  }
}
function platformArt(p) {
  const x=Math.round(p.x),y=p.y,w=p.w;
  rect(x,y,w,15,ink);rect(x+3,y+4,w-6,9,'#9b655e');
  rect(x+3,y,w-6,5,'#61b38f');rect(x+6,y,w-12,2,'#b3dc8d');
  for(let j=8;j<w-7;j+=17){
    rect(x+j,y+5,5,3,'#498675');rect(x+j+4,y+10,7,2,'#cc8f70');
  }
}
function towerLaneArt() {
  rect(0,195,W,55,'#ab876f');rect(0,195,W,3,'#e2c5a1');rect(0,247,W,3,'#735f65');
  for(let j=0;j<40;j++)rect(j*29%W,201+j*17%40,8,2,'#e5c6a76e');
}
function player(x,y) {
  if(g.shield&&g.energy>0){
    c.save();c.translate(x,y);
    for(const [dx,dy,w,h] of [[-16,-33,32,3],[-16,30,32,3],[-33,-16,3,32],[30,-16,3,32],[-25,-25,9,3],[16,-25,9,3],[-25,23,9,3],[16,23,9,3]])
      rect(dx,dy,w,h,'#b6f7e3');
    rect(-25,-23,50,46,'#a4f2e121');c.restore();
  }
  if(g.i===3){
    sprite(['.oo..','o..o.','.oo..','..o..','..o.o','..o.o','..ooo'],{o:'#fff1d1'},x,y-8,3);
    }
  else heroArt(x,y);
}
function boss(x,y) {
  if(g.i===3)fishArt(x,y,true);
    else monsterArt(x,y,1,2);
  const labelY=y<105?y+62:y-57;
  rect(x-49,labelY,98,8,ink);rect(x-47,labelY+2,94*g.boss/100,4,'#ff8b98');
  text('BOSS',x-18,labelY-5,11,'#fff1d1');
}
function enemyArt(e,i) {
  if(i===3)fishingFishArt(e);
    else monsterArt(e.x,e.y,Math.abs(Math.floor(e.x/90))%3);
}
function postcard(i) {
  const preview=document.createElement('canvas');
  preview.width=480;preview.height=160;
  preview.setAttribute('aria-hidden','true');
  const gameContext=c;
  c=preview.getContext('2d');
  try {
    c.scale(.5,.5);
    c.translate(0,-65);
    scene(i,0);
    if(i===2){towerArt(340,235);monsterArt(608,237,2);}
    else if(i===3){c.save();c.translate(475,230);c.scale(1.8,1.8);fishingFishArt({x:-70,y:-10,kind:4,direction:1});fishingFishArt({x:69,y:15,kind:2,direction:-1});c.restore();}
    else {
      if(i===0){platformArt({x:290,y:264,w:150});platformArt({x:525,y:251,w:150});}
      heroArt(365,252);monsterArt(603,236,i%3,1.5);
    }
  }finally{c=gameContext}
  return preview;
}

function arenaAimArt(){
  const x=Math.round(g.x+g.aimX*39);
  const y=Math.round(g.y-9+g.aimY*39);
  rect(x-4,y-4,8,8,ink);
  rect(x-2,y-2,4,4,'#ffdc82');
}

</script>

<script>
const platformGoal=4800;
const trailRewardEvery=240;
const trailReward=25;
const platformBossX=820;

function adventurePlatforms(){
  const period=1150;
  return Array.from({length:7},(_,i)=>{
    const origin=i*151+80+Math.sin(g.t+i)*20;
    const cycle=Math.floor((g.progress-origin-160)/period)+1;
    const x=origin+cycle*period-g.progress;
    return {x,y:390-i*47,w:145,spiked:x+g.progress>250&&(i+cycle+g.level)%3!==1};
  });
}
function adventureSpikes(platforms){
  const spikes=platforms.filter(p=>p.spiked).map(p=>({x:p.x+62,y:p.y,w:36}));
  const first=Math.max(0,Math.ceil((g.progress-450)/470));
  for(let i=first;450+i*470<=g.progress+W;i++){
    const x=450+i*470;
    if(x<platformGoal+755)spikes.push({x:x-g.progress,y:400,w:36});
  }
  return spikes;
}
function spikeArt(spike){
  const x=Math.round(spike.x),{y,w}=spike;
  rect(x,y-3,w,3,'#4a354c');
  for(let dx=0;dx<w;dx+=12){
    rect(x+dx+1,y-7,10,4,'#a4565e');
    rect(x+dx+3,y-12,6,6,'#e08576');
    rect(x+dx+5,y-17,2,6,'#ffe0ad');
  }
}
const adventureShopItems=[
  {name:'Heart',cost:50,detail:'Restore 1 heart.',available:()=>g.hp<5,apply:()=>g.hp++},
  {name:'Speed boots',cost:75,detail:'Run faster for 12 seconds of play.',available:()=>g.boost<=0,apply:()=>g.boost=12},
  {name:'Spike shield',cost:60,detail:'Block the next hit from spikes or a monster.',available:()=>!g.adventureGuard,apply:()=>g.adventureGuard=true}
];
function adventureBalance(){
  return g.score-g.adventureSpent;
}
function openAdventureShop(){
  if(g?.i!==0||!['quiz','play','paused'].includes(mode))return;
  const previous=mode;
  mode='adventureShop';
  keys={};
  if(window.speechSynthesis)speechSynthesis.cancel();
  const dialog=document.createElement('dialog');
  dialog.className='power-shop';
  const heading=document.createElement('h2'),balance=document.createElement('p'),list=document.createElement('div');
  heading.id='power-shop-heading';
  heading.textContent='Power-up Shop';
  dialog.setAttribute('aria-labelledby',heading.id);
  dialog.append(heading,balance,list);
  button('Close',()=>dialog.close(),dialog);
  function render(){
    balance.textContent='Spendable points: '+adventureBalance();
    list.replaceChildren();
    for(const item of adventureShopItems){
      const row=document.createElement('p'),detail=document.createElement('small');
      detail.textContent=item.detail;
      const buy=button(item.name+' · '+item.cost+' points',()=>{
        if(adventureBalance()<item.cost||!item.available())return;
        g.adventureSpent+=item.cost;
        item.apply();
        render();
      },row);
      buy.disabled=adventureBalance()<item.cost||!item.available();
      row.append(detail);
      list.append(row);
    }
  }
  dialog.addEventListener('close',()=>{
    dialog.remove();
    if(mode==='adventureShop')mode=previous;
  });
  document.body.append(dialog);
  render();
  dialog.showModal();
}
function jumpAdventure(){
  if(g.jumps>=2)return;
  g.vy=-380;
  g.jumps++;
}
function updateAdventure(dt,dx,speed){
  const previousY=g.y;
  g.x=clamp(g.x+dx*speed*dt,20,940);
  g.vy+=780*dt;
  g.y+=g.vy*dt;
  const platforms=adventurePlatforms();
  if(g.vy>=0){
    for(const p of [...platforms].reverse()){
      if(previousY+15<=p.y&&g.y+15>=p.y&&g.x>p.x-12&&g.x<p.x+p.w+12){
        g.y=p.y-15;
        g.vy=0;
        g.jumps=0;
        break;
      }
    }
  }
  if(g.y>385){
    g.y=385;
    g.vy=0;
    g.jumps=0;
  }
  if(g.progress<platformGoal&&dx>0&&g.x>700){
    const before=Math.floor(g.progress/trailRewardEvery);
    g.progress=Math.min(platformGoal,g.progress+g.x-700);
    g.score+=(Math.floor(g.progress/trailRewardEvery)-before)*trailReward;
    g.x=700;
  }
  if(adventureSpikes(adventurePlatforms()).some(p=>
    g.x+9>p.x+2&&g.x-9<p.x+p.w-2&&g.y+15>p.y-15&&g.y-26<p.y
  ))hurt();
  if(g.cool>0)return;
  if(g.progress>=platformGoal){
    const distance=Math.abs(g.x-platformBossX);
    if(distance<90&&g.y<340){
      g.cool=.5;
      bossHit(12);
    }else if(distance<70){
      hurt();
      g.cool=.6;
    }
  }else if(Math.abs(g.x-adventureEnemyX())<28&&g.y>345){
    hurt();
    g.cool=.6;
  }
}
function adventureEnemyX(){
  return 450+Math.sin(g.t*2)*150;
}
function drawAdventure(){
  scene(0,g.t+g.progress*.12);
  const platforms=adventurePlatforms();
  rect(0,400,W,40,'#49745f');
  rect(0,400,W,4,'#b0cc87');
  for(const p of platforms)platformArt(p);
  for(const spike of adventureSpikes(platforms))spikeArt(spike);
  monsterArt(adventureEnemyX(),380,2);
  if(g.adventureGuard)circle(g.x,g.y-7,32,'#f9e9a54f');
  player(g.x,g.y);
  if(g.progress>=platformGoal)boss(platformBossX,300);
  const progress=Math.floor(100*g.progress/platformGoal);
  const status=mode==='play'?remaining.toFixed(1)+'s':mode.toUpperCase();
  $('hud').textContent='Platform Adventure · Level '+g.level+'/8 · ♥ '+g.hp+
    ' · Trail '+progress+'% · Boss '+Math.ceil(g.boss)+'% · '+status+' · Score '+g.score+' · Spendable '+adventureBalance()+(g.adventureGuard?' · Shield ready':'');
}

</script>

<script>
const fishSpecies = [
  {name:'金鱼',speed:82,wave:8,tempo:2,radius:25,points:25,colors:['#dc8050','#ffd071','#a65862']},
  {name:'蓝纹鱼',speed:112,wave:22,tempo:3,radius:23,points:35,colors:['#478eaa','#a1e4e0','#4e6089']},
  {name:'爱心鱼',speed:143,wave:32,tempo:4,radius:21,points:60,colors:['#bf537e','#ffc0cf','#854b7c'],effect:'heart',tint:'#c952943a',light:'#ffa8d1'},
  {name:'青蛙鱼',speed:168,wave:43,tempo:4.8,radius:20,points:80,colors:['#5e985b','#c5e985','#426f67'],effect:'frog',tint:'#83d76232',light:'#c4ee8e'},
  {name:'星光鱼',speed:195,wave:54,tempo:5.6,radius:19,points:100,colors:['#e6a74c','#fff4a8','#b46e67'],effect:'star',tint:'#efb85232',light:'#ffe592'},
  {name:'小螃蟹',speed:72,wave:5,tempo:2,radius:25,points:30,colors:['#c66c56','#ffc788','#823f50'],creature:'crab'},
  {name:'水母',speed:95,wave:18,tempo:2,radius:24,points:45,colors:['#a27abd','#f2c9ed','#715689'],creature:'jelly'},
  {name:'海马',speed:122,wave:26,tempo:3,radius:23,points:50,colors:['#bb8f51','#ffdb8b','#7d635b'],creature:'horse'},
  {name:'章鱼',speed:155,wave:36,tempo:4,radius:21,points:70,colors:['#9a678b','#f6acb9','#694772'],creature:'octopus',effect:'bubble',tint:'#876bd63a',light:'#edd5ff'},
  {name:'海龟',speed:69,tempo:2.4,radius:25,points:40,colors:['#688f63','#d3d892','#495b56'],creature:'turtle'},
  {name:'魟鱼',speed:132,tempo:3.4,radius:23,points:55,colors:['#637caa','#c0caef','#474c76'],creature:'ray'}
];
const fishMarks = {
  bubble:['..##..','.####.','##..##','##..##','.####.','..##..'],
  star:['...#...','...#...','..###..','#######','.#####.','..#.#..','.#...#.'],
  heart:['.##.##.','#######','#######','.#####.','..###..','...#...'],
  frog:['.##.##.','#######','#.###.#','#######','#.....#','.#####.']
};
const stripedFish = [
  '......oo........','.....oAAooo....','oo..oAAAAAooo...',
  'oaooaAbAaaWWao..','oaaaaAbaaaWEaoo.','.oaaaaabaaAAAAo.',
  'oaoobaAaAaAAao..','oo..ooobboooo...','......ooo.......'
];
const seaCreatures = {
  crab:['o..o.....o..o','oAAo.....oAAo','.oo..ooo..oo.','..oooaaaooo..','.oaaaWAWaaao.','obaaaaaaaabo.','.ooobbbooo..','oo.o...o.oo.'],
  jelly:['...oooooo...','..oAAAAAAo..','.oAaaaaAAAo.','oaaaaWaaWAAo','oooooooooooo','..b.b.b.b...','..b..b..b...','...b.b...b..'],
  horse:['....ooo.....','...oAAao....','...oAWaoooo.','...oaaaaaao.','....oooooo..','....oAaao...','...oAaaao...','...oAabo....','....oabo.oo.','.....oobbao.','......oooo..'],
  turtle:['...oooooo....','..oAAaAAao.oo','.oAaAaaAaooAo','oaaaaaaaaaaoo','.oobbbbbooo..','..oo...oo....'],
  ray:['.....ooo.....','....oAAAoo...','...oAaWWaao..','..oAaaaaaaao.','ooaaaaaaaaoo.','..oobbooo....','.....bo......','.....o.......'],
  octopus:['....oooo....','..ooAAAAoo..','.oAAaaaaAAo.','.oaaaWaaWao.','.oaaaaaaaao.','oaooaooaooao','oao.ao.ao.ao','.o..o..o..o.']
};
function newSeaAnimal(kind,index){
  const x=95+(index%5)*182+rnd(-24,24);
  const y=125+Math.floor(index/5)*125+rnd(-25,25);
  const heading=rnd(0,Math.PI*2);
  const speed=fishSpecies[kind].speed;
  return {kind,x,y,heading,vx:Math.cos(heading)*speed,vy:Math.sin(heading)*speed,turnIn:rnd(.35,1.3)};
}
function resetFishing(state){
  state.entities=fishSpecies.map((_,kind)=>newSeaAnimal(kind,kind));
}
function swimFish(fish,species,dt){
  fish.turnIn-=dt;
  if(fish.turnIn<=0){
    const near=species.effect&&Math.hypot(fish.x-g.x,fish.y-g.y)<105;
    fish.heading=near?Math.atan2(fish.y-g.y,fish.x-g.x):fish.heading+rnd(-1.45,1.45);
    fish.turnIn=rnd(.6,1.4)*95/species.speed;
  }
  const response=Math.min(1,dt*species.tempo*1.8);
  fish.vx+=(Math.cos(fish.heading)*species.speed-fish.vx)*response;
  fish.vy+=(Math.sin(fish.heading)*species.speed-fish.vy)*response;
  fish.x+=fish.vx*dt;
  fish.y+=fish.vy*dt;
  if(fish.x<27||fish.x>W-27){
    fish.x=clamp(fish.x,27,W-27);
    fish.vx=-fish.vx;
    fish.heading=Math.PI-fish.heading;
  }
  if(fish.y<90||fish.y>H-27){
    fish.y=clamp(fish.y,90,H-27);
    fish.vy=-fish.vy;
    fish.heading=-fish.heading;
  }
}
function updateFishing(dt,dx,dy,speed,action){
  g.x=clamp(g.x+dx*speed*dt,20,940);
  g.y=clamp(g.y+dy*180*dt,70,410);
  for(let i=0;i<g.entities.length;i++){
    const fish=g.entities[i],species=fishSpecies[fish.kind];
    swimFish(fish,species,dt);
    if(Math.hypot(fish.x-g.x,fish.y-g.y)>=species.radius)continue;
    g.progress++;
    g.score+=species.points;
    const now=performance.now();
    g.fishEffects=(g.fishEffects||[]).filter(fx=>now-fx.time<1650).slice(-5);
    g.fishEffects.push({kind:fish.kind,x:fish.x,y:fish.y,time:now});
    const replacement=newSeaAnimal(fish.kind,i);
    replacement.x=g.x<W/2?W-45:45;
    g.entities[i]=replacement;
  }
  if(g.progress>=20&&Math.hypot(g.x-800,g.y-300)<55&&action)bossHit(dt*25);
}
function fishMark(effect,x,y,color,size){
  sprite(fishMarks[effect],{'#':color},x,y,size);
}
function fishingFishArt(fish){
  const species=fishSpecies[fish.kind];
  const [a,A,b]=species.colors;
  sprite(seaCreatures[species.creature]||(fish.kind===0?fishSprite:stripedFish),{o:ink,a,A,b,W:'#fff2d3',E:ink},
    fish.x,fish.y-12,3,(fish.vx??fish.direction)<0);
  if(species.effect)fishMark(species.effect,fish.x,fish.y-7,species.light,2);
}
function fishingEffect(foreground){
  const effects=g.fishEffects||[];
  if(!effects.length)return;
  if(foreground)effects.forEach((fx,i)=>drawFishEffect(fx,true,i===effects.length-1));
  else drawFishEffect(effects.at(-1),false,false);
}
function drawFishEffect(fx,foreground,showLabel){
  const age=(performance.now()-fx.time)/1000;
  if(age>=1.65)return;
  const species=fishSpecies[fx.kind];
  c.save();
  c.globalAlpha=Math.min(1,(1.65-age)*2.5);
  if(!foreground){
    if(species.tint)rect(0,65,W,H-65,species.tint);
  }else{
    const still=matchMedia('(prefers-reduced-motion: reduce)').matches;
    const radius=still?48:18+age*72;
    const count=species.effect?9:6;
    const light=species.light||'#b5f9e8';
    for(let i=0;i<count;i++){
      const angle=i*Math.PI*2/count;
      const x=clamp(fx.x+Math.cos(angle)*radius,15,W-15);
      const y=clamp(fx.y+Math.sin(angle)*radius*.65,79,H-18);
      fishMark(species.effect||'bubble',x,y,light,2+i%2);
    }
    if(showLabel){
      rect(W/2-103,76,206,32,'#26223ee8');
      c.textAlign='center';
      text('钓到'+species.name+'！  +'+species.points,W/2,98,16,light);
    }
    text('+'+species.points,clamp(fx.x,30,W-40),clamp(fx.y-32-(still?0:age*24),84,H-20),14,light);
  }
  c.restore();
}

</script>

<script>
const arenaMaps=[
  {name:'石柱庭院',color:'#695478',walls:[[228,105,94,150],[475,223,136,64],[680,107,65,143]]},
  {name:'仓库',color:'#805a62',walls:[[183,178,154,65],[420,85,74,155],[598,269,198,65]]},
  {name:'遗迹',color:'#557274',walls:[[280,75,64,175],[465,198,187,52],[730,258,64,115]]},
  {name:'夜间迷宫',color:'#716085',walls:[[185,108,169,57],[373,254,73,118],[549,105,67,146],[705,250,143,60]]}
];
function arenaMap(){
  return arenaMaps[(g.level-1)%arenaMaps.length];
}
function arenaWall(x,y,padding=0){
  return arenaMap().walls.some(([left,top,w,h])=>
    x>left-padding&&x<left+w+padding&&y>top-padding&&y<top+h+padding);
}
function arenaLine(ax,ay,bx,by,padding=0){
  const steps=Math.ceil(Math.hypot(bx-ax,by-ay)/4);
  for(let i=1;i<=steps;i++){
    const k=i/steps;
    if(arenaWall(ax+(bx-ax)*k,ay+(by-ay)*k,padding))return false;
  }
  return true;
}
function moveArenaCharacter(character,dx,dy,radius){
  const x=clamp(character.x+dx,radius,W-radius);
  const y=clamp(character.y+dy,radius,H-radius);
  if(!arenaWall(x,character.y,radius))character.x=x;
  if(!arenaWall(character.x,y,radius))character.y=y;
}
function updateArena(dt,speed){
  const dx=Number(!!keys.ArrowRight)-Number(!!keys.ArrowLeft);
  const dy=Number(!!keys.ArrowDown)-Number(!!keys.ArrowUp);
  const move=Math.hypot(dx,dy);
  if(move){
    moveArenaCharacter(g,dx/move*speed*dt,dy/move*speed*dt,15);
  }
  if(g.spawn<=0){
    g.entities.push({x:rnd(30,930),y:25,hp:1,heading:rnd(0,Math.PI*2)});
    g.spawn=.85;
  }
  for(const e of g.entities){
    const visible=arenaLine(e.x,e.y,g.x,g.y);
    if(visible){e.lastX=g.x;e.lastY=g.y}
    if(g.freeze<=0){
      const chasing=e.lastX!==undefined;
      if(chasing)e.heading=Math.atan2(e.lastY-e.y,e.lastX-e.x);
      const {x,y}=e,step=(chasing?67:40)*dt;
      moveArenaCharacter(e,Math.cos(e.heading)*step,Math.sin(e.heading)*step,14);
      if(!visible&&((x===e.x&&y===e.y)||(chasing&&Math.hypot(e.x-e.lastX,e.y-e.lastY)<17))){
        delete e.lastX;
        e.heading+=rnd(1,3);
      }
    }
    if(visible&&Math.hypot(e.x-g.x,e.y-g.y)<25)hurt();
  }
  for(const shot of g.shots){
    const x=shot.x+shot.vx*dt,y=shot.y+shot.vy*dt;
    if(!arenaLine(shot.x,shot.y,x,y,3)){shot.dead=true;continue}
    shot.x=x;shot.y=y;
    const enemy=g.entities.find(e=>e.hp&&Math.hypot(x-e.x,y-e.y)<22&&arenaLine(x,y,e.x,e.y));
    if(enemy){
      enemy.hp=0;shot.dead=true;g.progress++;g.score+=20;
      g.power.push({x:enemy.x,y:enemy.y});
    }else if(g.progress>=20&&Math.hypot(x-800,y-85)<42&&arenaLine(x,y,800,85)){
      shot.dead=true;
      const state=g;
      bossHit(5);
      if(g!==state||state.finished)return;
    }
  }
  g.entities=g.entities.filter(e=>e.hp).slice(-45);
  g.shots=g.shots.filter(s=>!s.dead&&s.x>0&&s.x<W&&s.y>0&&s.y<H);
}
function arenaArt(){
  const map=arenaMap();
  for(const [x,y,w,h] of map.walls){
    rect(x+5,y+7,w,h,'#18192865');
    block(x,y,w,h,map.color);
    for(let row=12;row<h-5;row+=15){
      rect(x+3,y+row,w-6,2,'#211d394d');
      for(let col=16+(row%2)*13;col<w-8;col+=32)
        rect(x+col,y+row+2,2,10,'#211d394d');
    }
  }
  const hidden=g.entities.length>0&&g.entities.every(e=>!arenaLine(e.x,e.y,g.x,g.y));
  rect(12,12,hidden?156:120,29,'#25223be5');
  text(map.name+(hidden?' · 隐蔽':''),23,32,14,'#fff1d6');
}

</script>

<script>
const gardenUnits=[
  {name:'豌豆苗',cost:1,rate:.48,damage:1,range:185,color:'#9ee381'},
  {name:'冰霜花',cost:2,rate:.8,damage:1,range:205,color:'#a4eaff',slow:1.8},
  {name:'石炮塔',cost:3,rate:1.2,damage:4,range:260,color:'#ffbe7d'}
];
const gardenDirections=[[1,0],[0,1],[-1,0],[0,-1]];
const gardenPlots=[[110,105],[110,215],[215,150],[270,104],[270,222],[360,270],[345,363],[460,267],[505,353],
  [540,225],[630,160],[635,72],[720,112],[763,220],[849,254],[838,388]];
const gardenPath=[[0,158],[190,158],[268,164],[329,290],[429,317],[504,304],[575,194],[634,118],[731,149],[788,278],[858,322],[924,322]];
const gardenRoute=(()=>{
  const points=[{x:gardenPath[0][0],y:gardenPath[0][1],distance:0}];
  for(let i=0;i<gardenPath.length-1;i++){
    const a=gardenPath[Math.max(0,i-1)],b=gardenPath[i],d=gardenPath[i+1],e=gardenPath[Math.min(i+2,gardenPath.length-1)];
    for(let j=1;j<=14;j++){
      const t=j/14;
      const coord=k=>(2*b[k]+(-a[k]+d[k])*t+(2*a[k]-5*b[k]+4*d[k]-e[k])*t*t+(-a[k]+3*b[k]-3*d[k]+e[k])*t*t*t)/2;
      const x=coord(0),y=coord(1),previous=points.at(-1);
      points.push({x,y,distance:previous.distance+Math.hypot(x-previous.x,y-previous.y)});
    }
  }
  return points;
})();
function gardenChoice(){
  return gardenUnits[g.unit];
}
function gardenPlot(){
  return gardenPlots.findIndex(([x,y])=>Math.hypot(x-g.x,y-g.y)<33);
}
function buildGarden(){
  const plot=gardenPlot(),unit=gardenChoice();
  if(plot<0||g.towers.some(t=>t.plot===plot)||g.coins<unit.cost)return;
  const [x,y]=gardenPlots[plot];
  g.towers.push({plot,x,y,unit:g.unit,dir:g.buildDir,cool:0});
  g.coins-=unit.cost;
}
function updateGarden(dt,dx,dy,speed){
  g.x=clamp(g.x+dx*speed*dt,22,W-22);
  g.y=clamp(g.y+dy*speed*dt,35,H-25);
  if(g.spawn<=0){
    const boss=g.progress>=20&&!g.gardenBoss;
    const armored=!boss&&++g.wave%5===0;
    g.entities.push({x:0,y:158,distance:0,node:0,hp:boss?40:armored?6:3,boss,slow:0,speed:boss?47:armored?64:90});
    if(boss)g.gardenBoss=true;
    g.spawn=.95;
  }
  const length=gardenRoute.at(-1).distance;
  for(const e of g.entities){
    e.slow-=dt;
    e.distance+=e.speed*(e.slow>0?.52:1)*dt;
    if(e.distance>=length){
      e.hp=0;
      if(e.boss){g.gardenBoss=false;g.boss=100}
      if(--g.hp<=0){
        const {level,score}=g;
        g=states[2]=fresh(2,level);
        g.score=score;remaining=0;
        return;
      }
      continue;
    }
    while(e.distance>gardenRoute[e.node+1].distance)e.node++;
    const a=gardenRoute[e.node],b=gardenRoute[e.node+1],fraction=(e.distance-a.distance)/(b.distance-a.distance);
    e.x=a.x+(b.x-a.x)*fraction;e.y=a.y+(b.y-a.y)*fraction;
  }
  for(const t of g.towers){
    t.cool-=dt;
    if(t.cool>0)continue;
    const unit=gardenUnits[t.unit],[x,y]=gardenDirections[t.dir];
    const target=g.entities.some(e=>{
      const dx=e.x-t.x,dy=e.y-t.y,along=dx*x+dy*y;
      return e.hp>0&&along>0&&along<=unit.range&&Math.abs(dx*y-dy*x)<21;
    });
    if(target){
      g.shots.push({x:t.x,y:t.y,dx:x,dy:y,life:unit.range,unit:t.unit});
      t.cool=unit.rate;
    }
  }
  for(const shot of g.shots){
    const step=Math.min(390*dt,shot.life);
    shot.x+=shot.dx*step;shot.y+=shot.dy*step;shot.life-=step;
    const target=g.entities.find(e=>e.hp>0&&Math.hypot(e.x-shot.x,e.y-shot.y)<(e.boss?30:22));
    if(!target)continue;
    const unit=gardenUnits[shot.unit];
    shot.life=0;target.hp-=unit.damage;
    if(unit.slow)target.slow=unit.slow;
    if(target.boss){
      const state=g;
      bossHit(unit.damage*2.5);
      if(g!==state||state.finished)return;
    }else if(target.hp<=0){g.progress++;g.score+=20}
  }
  g.entities=g.entities.filter(e=>e.hp>0);
  g.shots=g.shots.filter(shot=>shot.life>0);
}
function gardenArt(){
  c.save();c.beginPath();
  gardenRoute.forEach(({x,y},i)=>i?c.lineTo(x,y):c.moveTo(x,y));
  c.lineJoin='round';c.lineCap='round';
  c.strokeStyle='#876857';c.lineWidth=53;c.stroke();
  c.strokeStyle='#ceb58b';c.lineWidth=43;c.stroke();
  c.strokeStyle='#efd6a4';c.lineWidth=2;c.setLineDash([8,13]);c.stroke();c.restore();
  const selected=gardenPlot();
  gardenPlots.forEach(([x,y],i)=>{
    block(x-25,y-17,50,34,i===selected?'#d6b071':'#836553');
    for(let j=-12;j<=12;j+=12)rect(x+j,y-9,2,18,'#47384955');
  });
  towerArt(926,319);
  text('基地',899,370,15,'#fff1d6');
  for(const tower of g.towers){
    const unit=gardenUnits[tower.unit],[dx,dy]=gardenDirections[tower.dir];
    if(tower.unit===2)towerArt(tower.x,tower.y);
    else{
      rect(tower.x-2,tower.y-12,4,23,'#376f53');
      rect(tower.x-12,tower.y+1,11,5,'#79b775');rect(tower.x+2,tower.y-4,10,5,'#79b775');
      block(tower.x-11,tower.y-17,22,17,unit.color);
    }
    rect(tower.x+dx*24-4,tower.y+dy*24-4,8,8,unit.color);
  }
  if(selected>=0&&!g.towers.some(t=>t.plot===selected)){
    const [x,y]=gardenPlots[selected],[dx,dy]=gardenDirections[g.buildDir];
    c.save();c.strokeStyle=gardenChoice().color;c.lineWidth=2;c.setLineDash([7,5]);c.beginPath();
    c.moveTo(x,y);c.lineTo(x+dx*gardenChoice().range,y+dy*gardenChoice().range);c.stroke();c.restore();
  }
  for(const shot of g.shots)rect(shot.x-4,shot.y-4,8,8,gardenUnits[shot.unit].color);
}

</script>

<script>
'use strict';const $=x=>document.getElementById(x),cv=$('cv'),W=960,H=440;let c=cv.getContext('2d');const names=['Platform Adventure','Monster Arena','Tower Defense','Fishing Adventure'];
const menuOrder=[0,3,2,1];let states={},g=null,mode='home',keys={},q=null,attempt=0,picked=[],order=[],correct=0,remaining=0,last=performance.now(),stats={},miss={},done=0,first=0,learn=0,play=0,started=false,queue=[],reviewOnly=false,pausedFrom='quiz',audioOK=true;const clamp=(x,a,b)=>Math.max(a,Math.min(b,x));const rnd=(a,b)=>a+Math.random()*(b-a);function button(t,f,parent=$('panel')){let b=document.createElement('button');b.textContent=t;b.onclick=f;parent.append(b);return b}function beep(){if(!$('sound').checked)return;try{let a=new AudioContext(),o=a.createOscillator(),v=a.createGain();o.connect(v);v.connect(a.destination);o.frequency.value=620;v.gain.value=.04;o.start();o.stop(a.currentTime+.08);o.onended=()=>a.close()}catch{}}function speak(){if(!q?.audio)return;if(!window.speechSynthesis){$('feedback').textContent='Chinese audio unavailable. Use a device with Chinese speech support.';return}let u=new SpeechSynthesisUtterance(q.audio);u.lang='zh-CN';u.rate=.85;let voice=speechSynthesis.getVoices().find(v=>v.lang.toLowerCase().startsWith('zh'));if(voice)u.voice=voice;u.onerror=()=>{$('feedback').textContent='Audio failed. Check Chinese voice settings or use another device.'};speechSynthesis.cancel();speechSynthesis.speak(u)}function home(){mode='home';keys={};$('menu').hidden=false;$('settings').hidden=false;$('game').hidden=true;$('report').hidden=true;renderMenu()}function renderMenu(){$('menu').replaceChildren();menuOrder.forEach(i=>{const n=names[i];let b=button('',()=>start(i),$('menu'));b.className='tile';const title=document.createElement('strong'),level=document.createElement('small'),caption=document.createElement('span');title.textContent=n;level.textContent='Level '+(states[i]?.level||1);caption.className='tile-caption';caption.append(title,level);b.append(postcard(i),caption)})}function fresh(i,l=1){const state={i,level:l,x:100,y:340,aimX:0,aimY:-1,vy:0,jumps:0,hp:5,shield:false,energy:100,progress:0,boss:100,score:0,t:0,entities:[],shots:[],power:[],towers:[],cool:0,hit:0,spawn:0,finished:false,coins:0,unit:0,buildDir:0,wave:0,boost:0,freeze:0,adventureSpent:0,adventureGuard:false};if(i===3)resetFishing(state);return state}function start(i){g=states[i]||(states[i]=fresh(i));if(g.finished)g=states[i]=fresh(i);started=true;reviewOnly=false;correct=0;$('menu').hidden=true;$('settings').hidden=true;$('report').hidden=true;$('game').hidden=false;controls();nextQ()}function controls(){let p=$('controls');p.replaceChildren();const layout=g.i===0?[['◀','ArrowLeft'],['Jump',' '],['▶','ArrowRight']]:[['◀','ArrowLeft'],['▲','ArrowUp'],['▼','ArrowDown'],['▶','ArrowRight'],[g.i===1?'Shoot / Space':g.i===2?'Build / Space':'Lower hook',' '],...(g.i===1?[['Shield / Shift','Shift']]:g.i===2?[['Unit / T','t'],['Turn / R','r']]:[])];for(const [label,k] of layout){let b=button(label,()=>{},p);b.onpointerdown=e=>{e.preventDefault();press(k);b.setPointerCapture(e.pointerId)};b.onpointerup=b.onpointercancel=()=>delete keys[k]}if(g.i===0)button('Power-up Shop',openAdventureShop,p)}const gameHelp=[
  'Move right to reach the boss. Press ↑ or Space to jump. Press again in midair to double-jump over spikes. Use trail points in the Power-up Shop.',
  'Move with arrows or WASD. Aim with I/J/K/L or tap the map. Stop, then press Space to fire.',
  'Walk next to a plot. T selects a unit, R turns it, Space builds. Units fire only in the chosen direction.',
  'Move the hook with ← and →. Hold ↑ to reel in or Space to lower it. Catch fish, jellyfish, crabs, seahorses and octopuses.',
];
function playPrompt(){
  $('panel').textContent=gameHelp[g.i]+(g.i===1?' Shift toggles the shield.':'');
}
function nextQ(){mode='quiz';keys={};if(window.speechSynthesis)speechSynthesis.cancel();const listening=Math.random()<Number($('mix').value)/100;let pool=bank.filter(x=>!!x.audio===listening);if(reviewOnly)pool=bank.filter(x=>miss[x.word]);if(!pool.length)pool=bank;let due=pool.filter(x=>miss[x.word]&&x.id!==q?.id);let available=pool.filter(x=>!queue.includes(x.id));q=shuffle(due.length&&Math.random()<.3?due:available.length?available:pool)[0];queue.push(q.id);if(queue.length>bank.length*.8)queue=[];attempt=0;picked=[];order=q.parts?shuffle(q.parts.map((_,i)=>i)):q.options?shuffle(q.options):[];drawQ()}function drawQ(){let p=$('panel');p.replaceChildren();let h=document.createElement('h2');h.textContent=q.prompt;p.append(h);if(q.audio)button('🔊 Play / Replay',speak);if(q.pinyin){
  const form=document.createElement('form'), clue=document.createElement('span');
  clue.className='pinyin';clue.lang='zh-Latn';clue.textContent=q.pinyin;
  const hint=document.createElement('small');hint.textContent='词义提示 · '+q.meaning;
  const label=document.createElement('label');label.append(clue,hint,document.createElement('br'));
  const input=document.createElement('input');
  input.className='hanzi';input.placeholder='用中文输入法输入汉字';input.autocomplete='off';
  label.append(input);form.append(label);
  const submit=document.createElement('button');submit.textContent='Check';form.append(submit);
  input.addEventListener('compositionstart',()=>input.dataset.composing='true');
  input.addEventListener('compositionend',()=>delete input.dataset.composing);
  input.addEventListener('keydown',e=>{if(e.key==='Enter'&&(e.isComposing||e.keyCode===229||input.dataset.composing))e.preventDefault()});
  form.onsubmit=e=>{e.preventDefault();if(input.dataset.composing||!input.value.trim())return;answer(input.value.normalize('NFKC').replace(/\s/gu,''))};
  p.append(form);
}else if(q.parts){let a=document.createElement('div');a.textContent=picked.map(i=>q.parts[i]).join(' ')||'Choose words in order';p.append(a);for(let i of order)if(!picked.includes(i))button(q.parts[i],()=>{picked.push(i);drawQ()});button('Reset',()=>{picked=[];drawQ()});button('Check',()=>answer(picked.map(i=>q.parts[i]).join('')))}else for(let x of order)button(x,()=>answer(x));let f=document.createElement('p');f.id='feedback';f.textContent=attempt?'Try the same question again.':'Correct answers: '+correct+'/3';p.append(f)}function answer(a){if(mode!=='quiz')return;let s=stats[q.type]||(stats[q.type]={n:0,first:0,wrong:0});if(a!==q.a){attempt++;s.wrong++;miss[q.word]=2;$('feedback').textContent='Not yet — try this same question again.';return}done++;s.n++;if(!attempt){first++;s.first++;if(miss[q.word]){miss[q.word]--;if(!miss[q.word])delete miss[q.word]}}beep();correct++;if(reviewOnly){nextQ();return}if(correct>=3){correct=0;remaining=10;mode='play';playPrompt();if(g.i===2)g.coins+=3;if(window.speechSynthesis)speechSynthesis.cancel()}else nextQ()}function pause(){if(mode==='play'||mode==='quiz'){pausedFrom=mode;mode='paused';keys={};$('panel').textContent='Paused. Press Pause / Resume.'}else if(mode==='paused'){mode=pausedFrom;if(mode==='quiz')drawQ();else playPrompt()}}function report(){mode='report';keys={};$('game').hidden=true;$('menu').hidden=true;$('settings').hidden=true;let p=$('report');p.hidden=false;let fmt=t=>Math.floor(t/60)+'m '+Math.floor(t%60)+'s';p.innerHTML='<h2>My Learning Report</h2><p>IM1 · Unit 2 · Pet Care</p><h3>'+done+' completed · '+(done?Math.round(first/done*100)+'%':'—')+' first-attempt accuracy</h3><p>Learning: '+fmt(learn)+' | Gaming: '+fmt(play)+'</p><table><tr><th>Skill</th><th>Completed</th><th>First try</th><th>Wrong attempts</th></tr>'+Object.entries(stats).map(([k,s])=>`<tr><td>${k}</td><td>${s.n}</td><td>${s.n?Math.round(s.first/s.n*100)+'%':'—'}</td><td>${s.wrong}</td></tr>`).join('')+'</table><h3>Review targets</h3><p>'+ (Object.keys(miss).join(' · ')||'None yet')+'</p><h3>Game progress</h3>'+Object.values(states).map(s=>`<p>${names[s.i]}: Level ${s.level}/8 · Bosses defeated ${s.finished?8:s.level-1} · Score ${s.score}</p>`).join('')+'<p>Session data only. Screenshot or print before closing.</p>';button('Print / Save PDF',()=>window.print(),p);button('Review mistakes',()=>{if(!Object.keys(miss).length)return;g=g||fresh(0);reviewOnly=true;$('report').hidden=true;$('game').hidden=false;nextQ()},p)}function arenaMoving(){
  return (Number(!!keys.ArrowRight)-Number(!!keys.ArrowLeft))!==0||
    (Number(!!keys.ArrowDown)-Number(!!keys.ArrowUp))!==0;
}
cv.addEventListener('pointerdown',e=>{
  if(g?.i!==1||mode!=='play')return;
  const bounds=cv.getBoundingClientRect();
  const dx=(e.clientX-bounds.left)*W/bounds.width-g.x,dy=(e.clientY-bounds.top)*H/bounds.height-g.y;
  const length=Math.hypot(dx,dy);
  if(length){g.aimX=dx/length;g.aimY=dy/length}
});
function shootArena(){
  if(g.cool>0)return;
  g.shots.push({x:g.x,y:g.y,vx:g.aimX*500,vy:g.aimY*500});
  g.cool=.23;
}
function press(k){
  if(mode!=='play')return;
  if(k==='Shift'&&!keys[k]&&g.i===1)g.shield=!g.shield;
  keys[k]=true;
  if(g.i===1){
    const aim={i:[0,-1],j:[-1,0],k:[0,1],l:[1,0]}[k];
    if(aim)[g.aimX,g.aimY]=aim;
    if(k===' '&&!arenaMoving())shootArena();
  }
  if(g.i===2){
    if(k==='t')g.unit=(g.unit+1)%gardenUnits.length;
    if(k==='r')g.buildDir=(g.buildDir+1)%gardenDirections.length;
    if(k===' ')buildGarden();
  }
  if((k==='ArrowUp'||k===' ')&&g.i===0)jumpAdventure();
}window.addEventListener('keydown',e=>{let k=({a:'ArrowLeft',d:'ArrowRight',w:'ArrowUp',s:'ArrowDown'})[e.key]||e.key;if(mode==='play'&&['ArrowLeft','ArrowRight','ArrowUp','ArrowDown',' ','Shift','i','j','k','l','t','r'].includes(k)){e.preventDefault();if(!e.repeat)press(k)}});window.addEventListener('keyup',e=>delete keys[({a:'ArrowLeft',d:'ArrowRight',w:'ArrowUp',s:'ArrowDown'})[e.key]||e.key]);window.addEventListener('blur',()=>{if(mode==='play')pause()});function hurt(){if(g.hit>0)return;g.hit=1;if(g.i===0&&g.adventureGuard){g.adventureGuard=false;return}if(g.shield&&g.energy>0){g.energy=Math.max(0,g.energy-20);return}g.hp--;if(g.hp<=0){g.hp=5;g.x=100;g.y=340;remaining=0}}function win(){let i=g.i,l=g.level;g.score+=500;if(l===8){g.finished=true;report();return}const {score,adventureSpent,adventureGuard,boost}=g;g=states[i]=fresh(i,l+1);g.score=score;if(i===0)Object.assign(g,{adventureSpent,adventureGuard,boost});remaining=0}function bossHit(n){g.boss=Math.max(0,g.boss-n);if(!g.boss)win()}function rect(x,y,w,h,col){c.fillStyle=col;c.fillRect(x,y,w,h)}function circle(x,y,r,col){c.fillStyle=col;c.beginPath();c.arc(x,y,r,0,Math.PI*2);c.fill()}function text(t,x,y,size=20,col='#16345c'){c.fillStyle=col;c.font='bold '+size+'px system-ui';c.fillText(t,x,y)}function update(dt){let i=g.i,L=keys.ArrowLeft,R=keys.ArrowRight,U=keys.ArrowUp,D=keys.ArrowDown,A=keys[' '];g.t+=dt;g.cool-=dt;g.hit-=dt;g.boost-=dt;g.freeze-=dt;if(g.shield){g.energy=Math.max(0,g.energy-dt*5);if(!g.energy)g.shield=false}else g.energy=Math.min(100,g.energy+dt*3);let speed=g.boost>0?290:205;g.spawn-=dt;
if(i===0){updateAdventure(dt,Number(!!R)-Number(!!L),speed);return}
if(i===1)updateArena(dt,speed);
else if(i===2)updateGarden(dt,Number(!!R)-Number(!!L),Number(!!D)-Number(!!U),speed);
else if(i===3)updateFishing(dt,Number(!!R)-Number(!!L),Number(!!A)-Number(!!U),speed,A);
if(i===1&&g.power.length===0&&g.spawn<0&&Math.floor(g.t)%7===0)g.power.push({x:rnd(80,880),y:rnd(100,350)});for(let p of g.power)if(Math.hypot(p.x-g.x,p.y-g.y)<35){p.dead=true;g.energy=100;g.hp=Math.min(5,g.hp+1);g.boost=5;g.freeze=2;g.score+=15}g.power=g.power.filter(p=>!p.dead).slice(-8)}
function draw(){
  if(!g)return;
  const i=g.i;
  if(i===0){drawAdventure();return}
  scene(i,g.t);
  if(i===1)arenaArt();
  if(i===2)gardenArt();
  if(i===3){
    fishingEffect(false);
    rect(Math.round(g.x),0,2,g.y,'#fff5d08a');
  }
  for(const enemy of g.entities){if(i===2&&enemy.boss)boss(enemy.x,enemy.y);else enemyArt(enemy,i)}
  if(i===1)for(const shot of g.shots)rect(Math.round(shot.x)-3,Math.round(shot.y)-3,6,6,'#ffdc82');
  player(g.x,g.y);
  if(i===1)arenaAimArt();
  if(i!==2&&g.progress>=20)boss(800,i===3?300:85);
  for(const power of g.power)powerArt(power.x,power.y);
  if(i===3)fishingEffect(true);
  $('hud').textContent=names[i]+' · Level '+g.level+'/8 · ♥ '+g.hp+' · Shield '+Math.round(g.energy)+'% · Progress '+Math.min(100,Math.floor(g.progress*5))+'% · Boss '+Math.ceil(g.boss)+'% · '+(mode==='play'?remaining.toFixed(1)+'s':mode.toUpperCase())+' · Score '+g.score+(i===2?' · Credits '+g.coins+' · '+gardenChoice().name+' ('+gardenChoice().cost+') '+['→','↓','←','↑'][g.buildDir]:'');
}
function loop(now){let dt=Math.min(.05,(now-last)/1000);last=now;if(started&&(mode==='quiz'||mode==='play')){if(mode==='quiz')learn+=dt;else{play+=dt;remaining-=dt;update(dt);if(mode==='play'&&remaining<=0)nextQ()}if(learn+play>=Number($('limit').value)*60)report()}if(!$('game').hidden)draw();requestAnimationFrame(loop)}home();requestAnimationFrame(loop);

</script>
</html>
