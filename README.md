<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>Mini GTA v7</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; touch-action:none;
      -webkit-user-select:none; user-select:none; -webkit-tap-highlight-color:transparent; }
  html, body { width:100%; height:100%; overflow:hidden; background:#000;
               font-family:'Segoe UI',system-ui,sans-serif; }
  canvas { display:block; width:100%; height:100%; }

  #hud { position:fixed; top:calc(8px + env(safe-area-inset-top)); left:8px; right:8px;
         color:#0f0; font-size:12px; pointer-events:none; display:flex;
         justify-content:space-between; gap:6px; z-index:10; }
  #hud .box { background:rgba(0,0,0,0.6); padding:5px 10px; border-radius:8px;
              border:1px solid rgba(0,255,0,0.3); backdrop-filter:blur(4px);
              text-shadow:0 0 6px currentColor; }
  #weaponName { color:#ff0; }

  /* ---- РУЛЬ слева ---- */
  #steer { position:fixed; left:14px; bottom:calc(20px + env(safe-area-inset-bottom));
           width:130px; height:130px; border-radius:50%;
           background:rgba(0,200,255,0.1); border:2px solid rgba(0,200,255,0.4);
           pointer-events:auto; z-index:20; box-shadow:0 0 20px rgba(0,200,255,0.25); }
  #steer .knob { position:absolute; width:58px; height:58px; border-radius:50%;
                 background:radial-gradient(circle, rgba(0,220,255,0.7), rgba(0,150,255,0.3));
                 border:2px solid #0cf; left:36px; top:36px;
                 box-shadow:0 0 16px rgba(0,220,255,0.8); }

  /* ---- ГАЗ/ТОРМОЗ справа ---- */
  #pedals { position:fixed; right:14px; bottom:calc(20px + env(safe-area-inset-bottom));
            display:flex; flex-direction:column; gap:10px; pointer-events:auto; z-index:20; }
  .pedal { width:70px; height:70px; border-radius:50%;
           display:flex; align-items:center; justify-content:center;
           font-size:24px; font-weight:bold; border:3px solid;
           backdrop-filter:blur(6px); transition:transform 0.05s, background 0.1s; }
  #gas { background:rgba(0,255,100,0.2); border-color:#0f8; color:#0f8;
         box-shadow:0 0 18px rgba(0,255,100,0.35); }
  #gas:active { background:rgba(0,255,100,0.6); transform:scale(0.92); }
  #brake { background:rgba(255,50,50,0.2); border-color:#f55; color:#f55;
           box-shadow:0 0 18px rgba(255,50,50,0.35); }
  #brake:active { background:rgba(255,50,50,0.6); transform:scale(0.92); }

  /* ---- Огонь ---- */
  #fire { position:fixed; right:14px; bottom:calc(170px + env(safe-area-inset-bottom));
          width:78px; height:78px; border-radius:50%;
          background:radial-gradient(circle, rgba(255,80,0,0.55), rgba(255,0,0,0.25));
          border:3px solid #f60; color:#fff; font-size:28px;
          display:flex; align-items:center; justify-content:center;
          pointer-events:auto; box-shadow:0 0 22px rgba(255,100,0,0.55); z-index:20; }
  #fire:active { transform:scale(0.9); }

  /* ---- Верхние кнопки ---- */
  #exitBtn { position:fixed; right:14px; top:calc(50px + env(safe-area-inset-top));
             width:60px; height:60px; border-radius:50%;
             background:rgba(255,200,0,0.25); border:3px solid #fc0; color:#fc0;
             font-size:26px; display:flex; align-items:center; justify-content:center;
             pointer-events:auto; box-shadow:0 0 16px rgba(255,200,0,0.5); z-index:20; }
  #exitBtn:active { transform:scale(0.9); }

  #shopBtn { position:fixed; right:14px; top:calc(120px + env(safe-area-inset-top));
             width:60px; height:60px; border-radius:50%;
             background:rgba(200,100,255,0.3); border:3px solid #c6f; color:#e9f;
             font-size:24px; display:flex; align-items:center; justify-content:center;
             pointer-events:auto; box-shadow:0 0 16px rgba(200,100,255,0.5); z-index:20; }
  #shopBtn:active { transform:scale(0.9); }

  #weapons { position:fixed; left:14px; top:calc(50px + env(safe-area-inset-top));
             display:flex; flex-direction:column; gap:5px; pointer-events:auto; z-index:20; }
  .wbtn { width:40px; height:40px; border-radius:9px; font-size:18px;
          background:rgba(0,0,0,0.6); border:2px solid rgba(255,255,255,0.2);
          color:#777; display:flex; align-items:center; justify-content:center;
          backdrop-filter:blur(4px); }
  .wbtn.active { border-color:#ff0; color:#ff0; box-shadow:0 0 12px rgba(255,255,0,0.7); }

  /* ---- Миссия ---- */
  #mission { position:fixed; top:calc(50px + env(safe-area-inset-top)); left:50%;
             transform:translateX(-50%);
             background:rgba(0,0,0,0.8); border-left:4px solid #fc0;
             padding:6px 12px; border-radius:8px; color:#fc0; font-size:11px;
             pointer-events:none; z-index:10; max-width:180px; display:none; text-align:center; }
  #mission.active { display:block; }
  #mission .title { color:#fff; font-weight:bold; margin-bottom:2px; font-size:12px; }

  /* ---- Тост ---- */
  #toast { position:fixed; top:45%; left:50%; transform:translate(-50%,-50%);
           background:rgba(0,0,0,0.9); color:#fc0; padding:12px 20px;
           border:2px solid #fc0; border-radius:10px; font-size:14px;
           text-align:center; pointer-events:none; opacity:0;
           transition:opacity 0.3s; z-index:100; box-shadow:0 0 30px rgba(255,200,0,0.6);
           max-width:80vw; }
  #toast.show { opacity:1; }

  /* ---- Магазин ---- */
  #shop { position:fixed; inset:0; background:rgba(10,5,20,0.95);
          display:none; z-index:200; padding:16px; overflow-y:auto;
          backdrop-filter:blur(8px); }
  #shop.open { display:block; }
  #shop h1 { color:#c6f; text-align:center; font-size:18px; margin-bottom:10px;
             text-shadow:0 0 15px #c6f; }
  #shop .money { color:#0f0; text-align:center; margin-bottom:12px; font-size:14px; }
  #shop .grid { display:grid; grid-template-columns:repeat(2, 1fr); gap:10px; max-width:500px; margin:0 auto; }
  .item { background:rgba(40,20,60,0.85); border:2px solid #555;
          border-radius:10px; padding:10px; text-align:center; }
  .item .swatch { width:48px; height:48px; border-radius:50%; margin:0 auto 6px; border:2px solid #fff; }
  .item .name { color:#fff; font-size:12px; margin-bottom:4px; }
  .item .price { color:#0f0; font-size:12px; margin-bottom:6px; }
  .item button { width:100%; padding:7px; background:rgba(200,100,255,0.35);
                 border:2px solid #c6f; color:#fff; border-radius:6px;
                 font-size:12px; }
  .item button:active { background:rgba(200,100,255,0.75); }
  .item button:disabled { opacity:0.4; border-color:#555; background:rgba(50,50,50,0.5); }
  .item.equipped { border-color:#0f0; box-shadow:0 0 12px rgba(0,255,0,0.5); }
  #closeShop { display:block; margin:16px auto 0; padding:10px 36px;
               background:rgba(255,50,50,0.35); border:2px solid #f55;
               color:#fff; border-radius:10px; font-size:15px; }
</style>
</head>
<body>

<div id="hud">
  <div class="box">❤️<span id="hp">100</span> 💀<span id="kills">0</span> 💰<span id="money">0</span></div>
  <div class="box"><span id="weaponName">Пистолет</span></div>
</div>

<div id="mission">
  <div class="title" id="mTitle">—</div>
  <div id="mObj">—</div>
</div>

<div id="toast"></div>

<div id="weapons">
  <div class="wbtn active" data-w="0">🔫</div>
  <div class="wbtn" data-w="1">💥</div>
  <div class="wbtn" data-w="2">🎯</div>
</div>

<div id="steer"><div class="knob"></div></div>
<div id="pedals">
  <div class="pedal" id="brake">▼</div>
  <div class="pedal" id="gas">▲</div>
</div>
<div id="fire">🔥</div>
<div id="exitBtn">🚪</div>
<div id="shopBtn">👕</div>

<div id="shop">
  <h1>👕 Магазин одежды</h1>
  <div class="money">💰 Баланс: <span id="shopMoney">0</span>$</div>
  <div class="grid" id="shopGrid"></div>
  <button id="closeShop">Закрыть</button>
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>
<script>
/* =========================================================
   MINI GTA v7 — ВЕРТИКАЛЬНЫЙ + рабочая машина
   ========================================================= */
const scene = new THREE.Scene();
scene.fog = new THREE.Fog(0x87ceeb, 100, 380);

const camera = new THREE.PerspectiveCamera(65, innerWidth/innerHeight, 0.1, 800);
const renderer = new THREE.WebGLRenderer({ antialias: false, powerPreference:'high-performance' });
renderer.setSize(innerWidth, innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio, 1.5));
renderer.shadowMap.enabled = false;
document.body.appendChild(renderer.domElement);

addEventListener('resize', ()=>{
  camera.aspect = innerWidth/innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});
// поворот экрана
addEventListener('orientationchange', ()=>{
  setTimeout(()=>{
    camera.aspect = innerWidth/innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(innerWidth, innerHeight);
  }, 200);
});

/* ================= НЕБО ================= */
const sky = new THREE.Mesh(
  new THREE.SphereGeometry(500, 16, 16),
  new THREE.ShaderMaterial({
    uniforms: {
      topColor:    { value: new THREE.Color(0x2a6eff) },
      bottomColor: { value: new THREE.Color(0xffc08a) },
      offset: { value: 30 }, exponent: { value: 0.5 }
    },
    vertexShader: `
      varying vec3 vWorldPosition;
      void main() {
        vWorldPosition = (modelMatrix * vec4(position,1.0)).xyz;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position,1.0);
      }`,
    fragmentShader: `
      uniform vec3 topColor; uniform vec3 bottomColor;
      uniform float offset; uniform float exponent;
      varying vec3 vWorldPosition;
      void main() {
        float h = normalize(vWorldPosition + offset).y;
        gl_FragColor = vec4(mix(bottomColor, topColor, max(pow(max(h,0.0),exponent),0.0)), 1.0);
      }`,
    side: THREE.BackSide, depthWrite: false
  })
);
scene.add(sky);

/* ================= СВЕТ ================= */
scene.add(new THREE.AmbientLight(0xffffff, 0.7));
const sun = new THREE.DirectionalLight(0xfff2cc, 1.1);
sun.position.set(80, 120, 40);
scene.add(sun);
const fill = new THREE.DirectionalLight(0x88aaff, 0.3);
fill.position.set(-60, 60, -60);
scene.add(fill);

/* ================= ЗЕМЛЯ ================= */
const GROUND_SIZE = 800;
const ground = new THREE.Mesh(
  new THREE.PlaneGeometry(GROUND_SIZE, GROUND_SIZE),
  new THREE.MeshLambertMaterial({ color: 0x3f7a3f })
);
ground.rotation.x = -Math.PI/2;
scene.add(ground);

/* ================= ДОРОГИ ================= */
const ROAD_W = 12;
const BLOCK = 64;
const roadCount = Math.floor(GROUND_SIZE / BLOCK);
const roadMat = new THREE.MeshLambertMaterial({ color: 0x3a3a44 });
const swMat = new THREE.MeshLambertMaterial({ color: 0x8a8a95 });
const lineMat = new THREE.MeshBasicMaterial({ color: 0xffdd33 });

const roadGeos = [];
for(let i=-Math.floor(roadCount/2); i<Math.floor(roadCount/2); i++){
  // вертикальные
  const r1 = new THREE.Mesh(new THREE.PlaneGeometry(ROAD_W, GROUND_SIZE), roadMat);
  r1.rotation.x = -Math.PI/2; r1.position.set(i*BLOCK, 0.02, 0); scene.add(r1);
  const sw1 = new THREE.Mesh(new THREE.PlaneGeometry(3, GROUND_SIZE), swMat);
  sw1.rotation.x = -Math.PI/2; sw1.position.set(i*BLOCK + ROAD_W/2 + 1.5, 0.03, 0); scene.add(sw1);
  const sw1b = sw1.clone(); sw1b.position.x = i*BLOCK - ROAD_W/2 - 1.5; scene.add(sw1b);
  const l1 = new THREE.Mesh(new THREE.PlaneGeometry(0.5, GROUND_SIZE), lineMat);
  l1.rotation.x = -Math.PI/2; l1.position.set(i*BLOCK, 0.04, 0); scene.add(l1);

  // горизонтальные
  const r2 = new THREE.Mesh(new THREE.PlaneGeometry(GROUND_SIZE, ROAD_W), roadMat);
  r2.rotation.x = -Math.PI/2; r2.position.set(0, 0.02, i*BLOCK); scene.add(r2);
  const sw2 = new THREE.Mesh(new THREE.PlaneGeometry(GROUND_SIZE, 3), swMat);
  sw2.rotation.x = -Math.PI/2; sw2.position.set(0, 0.03, i*BLOCK + ROAD_W/2 + 1.5); scene.add(sw2);
  const sw2b = sw2.clone(); sw2b.position.z = i*BLOCK - ROAD_W/2 - 1.5; scene.add(sw2b);
  const l2 = new THREE.Mesh(new THREE.PlaneGeometry(GROUND_SIZE, 0.5), lineMat);
  l2.rotation.x = -Math.PI/2; l2.position.set(0, 0.04, i*BLOCK); scene.add(l2);
}

/* ================= ЗДАНИЯ ================= */
const buildingData = [];
const palette = [0xe8a87c,0xd97b5f,0xc76b7a,0xa87cd9,0x7c9ee8,0x7ce8c7,0xe8d87c,
                 0xe87ca8,0x8ee87c,0xbc8f5a,0x6fa8dc,0xc27ba0,0x86c67c,0xd4a373,0x9b8ec4];
const TYPES = 5;
const bMatrices = Array.from({length: TYPES}, ()=> []);
const bCounts = Array(TYPES).fill(0);

for(let gx=-Math.floor(roadCount/2); gx<Math.floor(roadCount/2); gx++){
  for(let gz=-Math.floor(roadCount/2); gz<Math.floor(roadCount/2); gz++){
    if(Math.random() < 0.2) continue;
    const w = 16 + Math.random()*14;
    const d = 16 + Math.random()*14;
    const h = 12 + Math.random()*32;
    const cx = gx*BLOCK + (Math.random()-0.5)*6;
    const cz = gz*BLOCK + (Math.random()-0.5)*6;
    const t = Math.floor(Math.random()*TYPES);
    const m = new THREE.Matrix4();
    m.compose(new THREE.Vector3(cx, h/2, cz), new THREE.Quaternion(), new THREE.Vector3(w,h,d));
    bMatrices[t].push(m); bCounts[t]++;
    buildingData.push({ x:cx, z:cz, w, d, h });
  }
}
const boxGeo = new THREE.BoxGeometry(1,1,1);
for(let t=0; t<TYPES; t++){
  if(bCounts[t]===0) continue;
  const mat = new THREE.MeshLambertMaterial({ color: palette[t] });
  const inst = new THREE.InstancedMesh(boxGeo, mat, bCounts[t]);
  bMatrices[t].forEach((m,i)=> inst.setMatrixAt(i, m));
  inst.instanceMatrix.needsUpdate = true;
  scene.add(inst);
}

/* окна */
const winPos = [];
buildingData.forEach(b=>{
  const floors = Math.floor(b.h/4);
  const cols = Math.floor(b.w/3);
  for(let f=1; f<floors; f++){
    for(let c=0; c<cols; c++){
      if(Math.random() < 0.4) continue;
      const y = f*4, off = (c - (cols-1)/2)*3;
      const side = Math.floor(Math.random()*4);
      let px, pz;
      if(side===0){ px=b.x+off; pz=b.z+b.d/2+0.1; }
      else if(side===1){ px=b.x+off; pz=b.z-b.d/2-0.1; }
      else if(side===2){ px=b.x+b.w/2+0.1; pz=b.z+off; }
      else { px=b.x-b.w/2-0.1; pz=b.z+off; }
      winPos.push(px, y, pz);
    }
  }
});
const winGeo = new THREE.BufferGeometry();
winGeo.setAttribute('position', new THREE.Float32BufferAttribute(winPos, 3));
scene.add(new THREE.Points(winGeo, new THREE.PointsMaterial({
  color:0xfff5cc, size:1.3, sizeAttenuation:true
})));

/* ================= ДЕРЕВЬЯ ================= */
const treeTrunk = [];
const treeTop = [];
for(let i=0; i<180; i++){
  const angle = Math.random()*Math.PI*2;
  const dist = 30 + Math.random()*350;
  const x = Math.cos(angle)*dist;
  const z = Math.sin(angle)*dist;
  let skip = false;
  for(let j=-Math.floor(roadCount/2); j<Math.floor(roadCount/2); j++){
    if(Math.abs(x-j*BLOCK)<12 || Math.abs(z-j*BLOCK)<12){ skip=true; break; }
  }
  if(skip) continue;
  for(const b of buildingData){
    if(Math.abs(x-b.x)<b.w/2+2 && Math.abs(z-b.z)<b.d/2+2){ skip=true; break; }
  }
  if(skip) continue;
  const h = 3+Math.random()*2;
  treeTrunk.push({x,z,h});
  treeTop.push({x,z,h,r:2+Math.random()*1.5});
}
const trunkInst = new THREE.InstancedMesh(
  new THREE.CylinderGeometry(0.25,0.35,1,6),
  new THREE.MeshLambertMaterial({color:0x6b4f2a}),
  treeTrunk.length
);
treeTrunk.forEach((t,i)=>{
  const m = new THREE.Matrix4();
  m.compose(new THREE.Vector3(t.x,t.h/2,t.z), new THREE.Quaternion(), new THREE.Vector3(1,t.h,1));
  trunkInst.setMatrixAt(i,m);
});
trunkInst.instanceMatrix.needsUpdate = true;
scene.add(trunkInst);

const topInst = new THREE.InstancedMesh(
  new THREE.ConeGeometry(1,1,8),
  new THREE.MeshLambertMaterial({color:0x2d8a3a}),
  treeTop.length
);
treeTop.forEach((t,i)=>{
  const m = new THREE.Matrix4();
  m.compose(new THREE.Vector3(t.x, t.h+1.5, t.z), new THREE.Quaternion(), new THREE.Vector3(t.r, 3, t.r));
  topInst.setMatrixAt(i,m);
});
topInst.instanceMatrix.needsUpdate = true;
scene.add(topInst);

/* ================= МАШИНА ================= */
function makeCar(color){
  const g = new THREE.Group();
  const body = new THREE.Mesh(
    new THREE.BoxGeometry(2.2,1,4.2),
    new THREE.MeshLambertMaterial({color})
  );
  body.position.y = 0.7;
  g.add(body);
  const roof = new THREE.Mesh(
    new THREE.BoxGeometry(1.8,0.7,2),
    new THREE.MeshLambertMaterial({color:0x111122})
  );
  roof.position.set(0,1.4,-0.2); g.add(roof);

  const hl = new THREE.MeshBasicMaterial({color:0xffffaa});
  const hl1 = new THREE.Mesh(new THREE.BoxGeometry(0.4,0.3,0.2), hl);
  hl1.position.set(0.7,0.7,2.1); g.add(hl1);
  const hl2 = hl1.clone(); hl2.position.x=-0.7; g.add(hl2);
  const tl = new THREE.MeshBasicMaterial({color:0xff2222});
  const tl1 = new THREE.Mesh(new THREE.BoxGeometry(0.4,0.3,0.2), tl);
  tl1.position.set(0.7,0.7,-2.1); g.add(tl1);
  const tl2 = tl1.clone(); tl2.position.x=-0.7; g.add(tl2);

  const wg = new THREE.CylinderGeometry(0.45,0.45,0.3,8);
  const wm = new THREE.MeshLambertMaterial({color:0x111111});
  [[0.9,-1.3],[-0.9,-1.3],[0.9,1.3],[-0.9,1.3]].forEach(([x,z])=>{
    const w = new THREE.Mesh(wg,wm);
    w.rotation.z = Math.PI/2; w.position.set(x,0.45,z);
    g.add(w);
  });
  g.userData.body = body;
  return g;
}

const playerCar = makeCar(0x22cc44);
scene.add(playerCar);

/* ================= ИГРОК ================= */
const player = {
  x: 0, z: 0, a: 0,
  speed: 0,
  maxSpeed: 20,     // единиц/сек
  accel: 14,        // единиц/сек²
  friction: 0.92,   // за секунду при торможении
  turnRate: 1.8,
  hp: 100, money: 0, kills: 0,
  inCar: true,
  radius: 1.5,
  cooldown: 0, weapon: 0,
  skinColor: 0x22cc44,
  ownedSkins: [0x22cc44]
};

/* пешеход */
const ped = new THREE.Group();
ped.add(Object.assign(
  new THREE.Mesh(new THREE.CylinderGeometry(0.35,0.35,1.2,8),
    new THREE.MeshLambertMaterial({color:0x3399ff})),
  {position: new THREE.Vector3(0,1,0)}
));
ped.add(Object.assign(
  new THREE.Mesh(new THREE.SphereGeometry(0.3,8,8),
    new THREE.MeshLambertMaterial({color:0xffcc99})),
  {position: new THREE.Vector3(0,1.85,0)}
));
ped.visible = false;
scene.add(ped);

/* ================= ТРАФИК ================= */
const trafficCars = [];
const TRAFFIC_COUNT = 18;
const carColors = [0xcc3333,0x3333cc,0xcccc33,0xaa33cc,0x33ccaa,0xffffff,0x222222,0xff7722];

for(let i=0; i<TRAFFIC_COUNT; i++){
  const car = makeCar(carColors[Math.floor(Math.random()*carColors.length)]);
  const horizontal = Math.random() < 0.5;
  const lane = (Math.random()<0.5?1:-1)*3;
  let x, z;
  if(horizontal){
    z = Math.floor((Math.random()-0.5)*roadCount)*BLOCK + lane;
    x = (Math.random()-0.5)*GROUND_SIZE*0.85;
  } else {
    x = Math.floor((Math.random()-0.5)*roadCount)*BLOCK + lane;
    z = (Math.random()-0.5)*GROUND_SIZE*0.85;
  }
  const dir = Math.random()<0.5?1:-1;
  car.position.set(x,0,z);
  car.rotation.y = horizontal ? (dir>0?Math.PI/2:-Math.PI/2) : (dir>0?0:Math.PI);
  scene.add(car);
  trafficCars.push({mesh:car, x, z, horizontal, dir, speed:8+Math.random()*5});
}

/* ================= NPC ================= */
const npcs = [];
const NPC_COUNT = 24;
const npcColors = [0x3366cc,0xcc4444,0xccaa33,0x33cc66,0x9933cc,0xcc6633,0x33cccc];
const npcSkinMat = new THREE.MeshLambertMaterial({color:0xffcc99});

for(let i=0; i<NPC_COUNT; i++){
  const g = new THREE.Group();
  const bMat = new THREE.MeshLambertMaterial({
    color: npcColors[Math.floor(Math.random()*npcColors.length)]
  });
  const b = new THREE.Mesh(new THREE.CylinderGeometry(0.3,0.3,1.1,6), bMat);
  b.position.y = 0.9; g.add(b);
  const h = new THREE.Mesh(new THREE.SphereGeometry(0.28,6,6), npcSkinMat);
  h.position.y = 1.65; g.add(h);

  let x = (Math.random()-0.5)*GROUND_SIZE*0.8;
  let z = (Math.random()-0.5)*GROUND_SIZE*0.8;
  g.position.set(x,0,z);
  scene.add(g);
  npcs.push({
    mesh: g, x, z,
    dir: Math.random()*Math.PI*2,
    speed: 2+Math.random()*2,
    changeTimer: Math.random()*3
  });
}

/* ================= ВРАГИ ================= */
const enemies = [];
const enemyGeo = new THREE.SphereGeometry(1.2,10,10);
const enemyMat = new THREE.MeshLambertMaterial({color:0xff3333});

function spawnEnemy(){
  const ang = Math.random()*Math.PI*2;
  const dist = 60 + Math.random()*30;
  const x = player.x + Math.cos(ang)*dist;
  const z = player.z + Math.sin(ang)*dist;
  const mesh = new THREE.Mesh(enemyGeo, enemyMat.clone());
  mesh.position.set(x,1.2,z);
  scene.add(mesh);
  enemies.push({mesh, x, z, hp:2, speed:4.5+Math.random()*2, hitFlash:0});
}
setInterval(()=>{ if(enemies.length<6) spawnEnemy(); }, 3000);

/* ================= ПУЛИ ================= */
const bullets = [];
const bulletGeo = new THREE.SphereGeometry(0.22,6,6);
const bulletMat = new THREE.MeshBasicMaterial({color:0xffff00});

function shoot(offset=0){
  const a = player.a + offset;
  const s = 50;
  const sx = player.x + Math.cos(a)*3;
  const sz = player.z + Math.sin(a)*3;
  const m = new THREE.Mesh(bulletGeo, bulletMat);
  m.position.set(sx,1.2,sz);
  scene.add(m);
  bullets.push({mesh:m, x:sx, z:sz, vx:Math.cos(a)*s, vz:Math.sin(a)*s, life:1.5});
}

/* ================= МИССИИ ================= */
const missionDefs = [
  {title:'Первая кровь', goal:3, reward:500},
  {title:'Зачистка', goal:5, reward:1200},
  {title:'Большая охота', goal:8, reward:2000}
];
let currentMission = null;
let missionIndex = 0;

function startMission(idx){
  if(idx >= missionDefs.length){ showToast('🏆 Все миссии!'); return; }
  const d = missionDefs[idx];
  currentMission = { ...d, progress:0 };
  document.getElementById('mTitle').textContent = currentMission.title;
  document.getElementById('mission').classList.add('active');
  updateMissionHUD();
  showToast('📋 ' + currentMission.title);
}
function updateMissionHUD(){
  if(!currentMission) return;
  document.getElementById('mObj').textContent =
    `${currentMission.progress}/${currentMission.goal}`;
}
function completeMission(){
  if(!currentMission) return;
  player.money += currentMission.reward;
  showToast(`✅ +$${currentMission.reward}`);
  currentMission = null;
  document.getElementById('mission').classList.remove('active');
  missionIndex++;
  setTimeout(()=> startMission(missionIndex), 2000);
}

let toastT = null;
function showToast(txt){
  const el = document.getElementById('toast');
  el.textContent = txt;
  el.classList.add('show');
  clearTimeout(toastT);
  toastT = setTimeout(()=> el.classList.remove('show'), 1800);
}

/* ================= МАГАЗИН ================= */
const skins = [
  {name:'Зелёный', color:0x22cc44, price:0},
  {name:'Красный', color:0xdd2222, price:300},
  {name:'Синий неон', color:0x2266ff, price:500},
  {name:'Фиолетовый', color:0xaa33ff, price:800},
  {name:'Золотой', color:0xffaa00, price:1500},
  {name:'Белый', color:0xffffff, price:700},
  {name:'Розовый', color:0xff44aa, price:600},
  {name:'Матрица', color:0x00ff88, price:1000}
];
function openShop(){
  document.getElementById('shop').classList.add('open');
  renderShop();
}
function renderShop(){
  document.getElementById('shopMoney').textContent = player.money;
  const grid = document.getElementById('shopGrid');
  grid.innerHTML = '';
  skins.forEach(s=>{
    const owned = player.ownedSkins.includes(s.color);
    const eq = player.skinColor === s.color;
    const hex = s.color.toString(16).padStart(6,'0');
    const div = document.createElement('div');
    div.className = 'item' + (eq?' equipped':'');
    div.innerHTML = `
      <div class="swatch" style="background:#${hex};box-shadow:0 0 12px #${hex}"></div>
      <div class="name">${s.name}</div>
      <div class="price">${owned?'✓':s.price+'$'}</div>
      <button ${owned?(eq?'disabled':''):(player.money<s.price?'disabled':'')}>
        ${eq?'Надето':(owned?'Надеть':'Купить')}
      </button>`;
    div.querySelector('button').addEventListener('click', ()=>{
      if(owned){
        player.skinColor = s.color;
        playerCar.userData.body.material.color.setHex(s.color);
        showToast(`✅ ${s.name}`);
      } else if(player.money >= s.price){
        player.money -= s.price;
        player.ownedSkins.push(s.color);
        player.skinColor = s.color;
        playerCar.userData.body.material.color.setHex(s.color);
        showToast(`🛒 ${s.name}`);
      }
      renderShop();
    });
    grid.appendChild(div);
  });
}
document.getElementById('shopBtn').addEventListener('click', openShop);
document.getElementById('closeShop').addEventListener('click', ()=>{
  document.getElementById('shop').classList.remove('open');
});

/* ================= УПРАВЛЕНИЕ ================= */
const input = {gas:0, brake:0, steer:0, fire:false};
const keys = {};

const steerEl = document.getElementById('steer');
const steerKnob = steerEl.querySelector('.knob');

(function(){
  let active = false, id = null;
  const rect = ()=> steerEl.getBoundingClientRect();
  function move(tx){
    const r = rect();
    const cx = r.left + r.width/2;
    const maxR = r.width/2 * 0.9;
    let dx = tx - cx;
    if(Math.abs(dx)>maxR) dx = Math.sign(dx)*maxR;
    input.steer = dx/maxR;
    steerKnob.style.transform = `translateX(${dx}px)`;
  }
  steerEl.addEventListener('touchstart', e=>{
    e.preventDefault(); active=true;
    id = e.changedTouches[0].identifier;
    move(e.changedTouches[0].clientX);
  }, {passive:false});
  steerEl.addEventListener('touchmove', e=>{
    e.preventDefault();
    if(!active) return;
    for(const t of e.changedTouches) if(t.identifier===id) move(t.clientX);
  }, {passive:false});
  steerEl.addEventListener('touchend', e=>{
    e.preventDefault();
    for(const t of e.changedTouches){
      if(t.identifier===id){
        active=false; id=null; input.steer=0;
        steerKnob.style.transform='translateX(0)';
      }
    }
  }, {passive:false});
  steerEl.addEventListener('mousedown', e=>{ active=true; move(e.clientX); });
  addEventListener('mousemove', e=>{ if(active) move(e.clientX); });
  addEventListener('mouseup', ()=>{ if(active){ active=false; input.steer=0;
    steerKnob.style.transform='translateX(0)'; }});
})();

function bindHold(el, key){
  el.addEventListener('touchstart', e=>{ e.preventDefault(); input[key]=1; }, {passive:false});
  el.addEventListener('touchend', e=>{ e.preventDefault(); input[key]=0; }, {passive:false});
  el.addEventListener('touchcancel', e=>{ e.preventDefault(); input[key]=0; }, {passive:false});
  el.addEventListener('mousedown', ()=> input[key]=1);
  el.addEventListener('mouseup', ()=> input[key]=0);
  el.addEventListener('mouseleave', ()=> input[key]=0);
}
bindHold(document.getElementById('gas'), 'gas');
bindHold(document.getElementById('brake'), 'brake');
document.getElementById('fire').addEventListener('touchstart', e=>{ e.preventDefault(); input.fire=true; }, {passive:false});
document.getElementById('fire').addEventListener('touchend', e=>{ e.preventDefault(); input.fire=false; }, {passive:false});
document.getElementById('fire').addEventListener('mousedown', ()=> input.fire=true);
document.getElementById('fire').addEventListener('mouseup', ()=> input.fire=false);

function toggleCar(){
  if(player.inCar){
    player.inCar = false;
    player.speed = 0;
    const side = player.a + Math.PI/2;
    player.x = playerCar.position.x + Math.cos(side)*3.5;
    player.z = playerCar.position.z + Math.sin(side)*3.5;
    ped.visible = true;
    showToast('🚶 Пешком');
  } else {
    const d = Math.hypot(player.x - playerCar.position.x, player.z - playerCar.position.z);
    if(d < 7){
      player.inCar = true;
      player.x = playerCar.position.x;
      player.z = playerCar.position.z;
      ped.visible = false;
      showToast('🚗 В машине');
    } else showToast('Далеко от машины!');
  }
}
document.getElementById('exitBtn').addEventListener('click', toggleCar);

document.querySelectorAll('.wbtn').forEach(b=>{
  b.addEventListener('click', ()=> selectWeapon(+b.dataset.w));
});
function selectWeapon(i){
  player.weapon = i;
  document.querySelectorAll('.wbtn').forEach(b=>
    b.classList.toggle('active', +b.dataset.w===i));
  document.getElementById('weaponName').textContent =
    ['Пистолет','Дробовик','Автомат'][i];
}

addEventListener('keydown', e=>{
  keys[e.key.toLowerCase()] = 1;
  if(e.key===' ') e.preventDefault();
  if(['1','2','3'].includes(e.key)) selectWeapon(+e.key-1);
  if(e.key.toLowerCase()==='e') toggleCar();
});
addEventListener('keyup', e=>{ keys[e.key.toLowerCase()] = 0; });

/* ================= КОЛЛИЗИИ ================= */
function collides(x, z, r){
  for(const b of buildingData){
    if(x+r > b.x-b.w/2 && x-r < b.x+b.w/2 &&
       z+r > b.z-b.d/2 && z-r < b.z+b.d/2) return true;
  }
  return false;
}

/* ================= ОБНОВЛЕНИЕ ================= */
function update(dt){
  // ---------- ВВОД ----------
  let throttle = input.gas - input.brake*0.7;
  let steer = input.steer;

  if(keys['w'] || keys['arrowup'])    throttle = 1;
  if(keys['s'] || keys['arrowdown'])  throttle = -0.7;
  if(keys['a'] || keys['arrowleft'])  steer = -1;
  if(keys['d'] || keys['arrowright']) steer = 1;
  const wantFire = input.fire || keys[' '];

  // ---------- МАШИНА / ПЕШЕХОД ----------
  if(player.inCar){
    // ГЛАВНЫЙ ФИКС: accel в единицах/сек² умножается на dt
    if(throttle > 0){
      player.speed += player.accel * throttle * dt;
    } else if(throttle < 0){
      player.speed += player.accel * 1.5 * throttle * dt;
    } else {
      // торможение двигателем — экспоненциальное, стабильное
      const damp = Math.pow(0.25, dt); // за 1 сек гасит до 25%
      player.speed *= damp;
    }

    // ограничение скорости
    if(player.speed > player.maxSpeed) player.speed = player.maxSpeed;
    if(player.speed < -player.maxSpeed*0.4) player.speed = -player.maxSpeed*0.4;
    if(Math.abs(player.speed) < 0.15) player.speed = 0;

    // поворот — только когда едем
    const sf = Math.min(Math.abs(player.speed)/player.maxSpeed, 1);
    if(Math.abs(player.speed) > 0.3){
      const dir = player.speed > 0 ? 1 : -1;
      player.a += steer * player.turnRate * (0.35 + sf) * dir * dt;
    }

    // перемещение
    const nx = player.x + Math.cos(player.a) * player.speed * dt;
    const nz = player.z + Math.sin(player.a) * player.speed * dt;
    if(!collides(nx, player.z, player.radius)) player.x = nx;
    else player.speed *= 0.3;
    if(!collides(player.x, nz, player.radius)) player.z = nz;
    else player.speed *= 0.3;

    player.x = Math.max(-GROUND_SIZE/2+20, Math.min(GROUND_SIZE/2-20, player.x));
    player.z = Math.max(-GROUND_SIZE/2+20, Math.min(GROUND_SIZE/2-20, player.z));

    playerCar.position.set(player.x, 0, player.z);
    // модели машины: перед по +Z, у игрока угол a — поворот на -a + π/2
    playerCar.rotation.y = -player.a + Math.PI/2;
  } else {
    // пешком
    let wx=0, wz=0;
    if(keys['w']||keys['arrowup'])   wz-=1;
    if(keys['s']||keys['arrowdown']) wz+=1;
    if(keys['a']||keys['arrowleft']) wx-=1;
    if(keys['d']||keys['arrowright'])wx+=1;
    if(wx===0 && wz===0){ wz=-throttle; wx=steer; }
    const len = Math.hypot(wx,wz);
    if(len > 0.1){
      wx/=len; wz/=len;
      const sp = 8;
      const nx = player.x + wx*sp*dt;
      const nz = player.z + wz*sp*dt;
      if(!collides(nx, player.z, 0.6)) player.x = nx;
      if(!collides(player.x, nz, 0.6)) player.z = nz;
      player.a = Math.atan2(wz, wx);
    }
    ped.position.set(player.x, 0, player.z);
    ped.rotation.y = -player.a + Math.PI/2;
  }

  // ---------- СТРЕЛЬБА ----------
  player.cooldown -= dt;
  if(wantFire && player.cooldown <= 0){
    const cds = [0.25, 0.65, 0.09];
    player.cooldown = cds[player.weapon];
    if(player.weapon === 1){
      for(let i=0;i<5;i++) shoot((Math.random()-0.5)*0.35);
    } else if(player.weapon === 2){
      shoot((Math.random()-0.5)*0.1);
    } else shoot();
  }

  // ---------- ПУЛИ ----------
  for(let i=bullets.length-1; i>=0; i--){
    const b = bullets[i];
    b.x += b.vx*dt; b.z += b.vz*dt; b.life -= dt;
    b.mesh.position.set(b.x, 1.2, b.z);
    if(collides(b.x, b.z, 0.3)) b.life = 0;
    if(b.life <= 0){ scene.remove(b.mesh); bullets.splice(i,1); }
  }

  // ---------- ВРАГИ ----------
  enemies.forEach(e=>{
    const dx = player.x-e.x, dz = player.z-e.z;
    const d = Math.hypot(dx,dz) || 1;
    if(d > 3){
      const nx = e.x + dx/d*e.speed*dt;
      const nz = e.z + dz/d*e.speed*dt;
      if(!collides(nx, e.z, 1)) e.x = nx;
      if(!collides(e.x, nz, 1)) e.z = nz;
    } else player.hp -= 20*dt;
    e.mesh.position.set(e.x, 1.2, e.z);
    if(e.hitFlash > 0){
      e.hitFlash -= dt*4;
      e.mesh.material.color.setHex(0xffffff);
    } else e.mesh.material.color.setHex(0xff3333);
  });

  // попадания
  bullets.forEach(b=>{
    enemies.forEach(e=>{
      if(Math.hypot(b.x-e.x, b.z-e.z) < 1.5){
        e.hp -= 1; e.hitFlash = 1; b.life = 0;
        if(e.hp <= 0){
          e.dead = true;
          player.kills++;
          if(currentMission){
            currentMission.progress++;
            updateMissionHUD();
            if(currentMission.progress >= currentMission.goal) completeMission();
          }
        }
      }
    });
  });
  for(let i=enemies.length-1; i>=0; i--){
    if(enemies[i].dead){ scene.remove(enemies[i].mesh); enemies.splice(i,1); }
  }

  // ---------- ТРАФИК ----------
  trafficCars.forEach(t=>{
    const delta = t.dir*t.speed*dt;
    if(t.horizontal){
      t.x += delta;
      if(t.x > GROUND_SIZE/2) t.x = -GROUND_SIZE/2;
      if(t.x < -GROUND_SIZE/2) t.x = GROUND_SIZE/2;
    } else {
      t.z += delta;
      if(t.z > GROUND_SIZE/2) t.z = -GROUND_SIZE/2;
      if(t.z < -GROUND_SIZE/2) t.z = GROUND_SIZE/2;
    }
    t.mesh.position.set(t.x, 0, t.z);
  });

  // ---------- NPC ----------
  npcs.forEach(n=>{
    n.changeTimer -= dt;
    if(n.changeTimer <= 0){
      n.changeTimer = 2+Math.random()*4;
      n.dir += (Math.random()-0.5)*Math.PI;
    }
    const nx = n.x + Math.cos(n.dir)*n.speed*dt;
    const nz = n.z + Math.sin(n.dir)*n.speed*dt;
    if(!collides(nx, n.z, 0.5) && Math.abs(nx)<GROUND_SIZE/2) n.x = nx;
    else n.dir += Math.PI;
    if(!collides(n.x, nz, 0.5) && Math.abs(nz)<GROUND_SIZE/2) n.z = nz;
    else n.dir += Math.PI;
    n.mesh.position.set(n.x, 0, n.z);
    n.mesh.rotation.y = -n.dir + Math.PI/2;
  });

  // ---------- КАМЕРА (вертикальная, чуть сверху) ----------
  const camDist = player.inCar ? 11 : 8;
  const camHeight = player.inCar ? 7 : 6;
  const tx = player.x - Math.cos(player.a)*camDist;
  const tz = player.z - Math.sin(player.a)*camDist;
  camera.position.x += (tx - camera.position.x) * 0.12;
  camera.position.y += (camHeight - camera.position.y) * 0.12;
  camera.position.z += (tz - camera.position.z) * 0.12;
  camera.lookAt(player.x, 1.5, player.z);

  // ---------- HUD ----------
  document.getElementById('hp').textContent = Math.max(0, Math.floor(player.hp));
  document.getElementById('kills').textContent = player.kills;
  document.getElementById('money').textContent = player.money;

  if(player.hp <= 0){
    player.hp = 100;
    player.x = 0; player.z = 0;
    player.speed = 0;
    player.inCar = true;
    ped.visible = false;
    showToast('💀 Респавн');
  }
}

/* ================= ЦИКЛ ================= */
let last = performance.now();
function loop(t){
  const dt = Math.min((t-last)/1000, 0.05);
  last = t;
  update(dt);
  renderer.render(scene, camera);
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);

startMission(0);
</script>
</body>
</html>
