<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>補助金・助成金 申請サポート｜無料診断</title>
  <meta name="description" content="最短60秒。選ぶだけの無料診断で、使える補助金・助成金候補と次の一手を提示します。" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;600;800&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg:#05060a;
      --card:rgba(255,255,255,.08);
      --card2:rgba(255,255,255,.06);
      --line:rgba(255,255,255,.12);
      --txt:rgba(255,255,255,.92);
      --muted:rgba(255,255,255,.70);
      --muted2:rgba(255,255,255,.55);
      --ok:#7CFFB2;
      --warn:#FFD27C;
      --bad:#FF7CAB;
      --shadow: 0 20px 60px rgba(0,0,0,.45);
      --radius: 22px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family:"Noto Sans JP", system-ui, -apple-system, Segoe UI, Roboto, "Helvetica Neue", Arial, "Apple Color Emoji","Segoe UI Emoji";
      background: radial-gradient(1200px 700px at 20% -10%, rgba(124,255,178,.18), transparent 60%),
                  radial-gradient(900px 600px at 90% 10%, rgba(255,124,171,.18), transparent 55%),
                  radial-gradient(900px 700px at 60% 110%, rgba(124,180,255,.14), transparent 60%),
                  var(--bg);
      color:var(--txt);
      overflow-x:hidden;
    }
    /* 3D Canvas */
    #bg3d{
      position:fixed; inset:0;
      z-index:-2;
    }
    /* subtle grain */
    .grain{
      position:fixed; inset:0;
      z-index:-1;
      pointer-events:none;
      background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='180' height='180'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.75' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='180' height='180' filter='url(%23n)' opacity='.12'/%3E%3C/svg%3E");
      mix-blend-mode:overlay;
      opacity:.45;
    }

    header{
      position:sticky; top:0;
      backdrop-filter: blur(16px);
      background: linear-gradient(to bottom, rgba(5,6,10,.85), rgba(5,6,10,.35));
      border-bottom:1px solid rgba(255,255,255,.07);
      z-index:10;
    }
    .nav{
      max-width:1100px;
      margin:0 auto;
      padding:14px 18px;
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:12px;
    }
    .brand{
      display:flex; align-items:center; gap:12px;
      font-weight:800;
      letter-spacing:.02em;
    }
    .logo{
      width:34px; height:34px;
      border-radius:12px;
      background:
        radial-gradient(16px 16px at 30% 30%, rgba(124,255,178,.9), transparent 55%),
        radial-gradient(18px 18px at 70% 70%, rgba(255,124,171,.85), transparent 55%),
        rgba(255,255,255,.08);
      border:1px solid rgba(255,255,255,.14);
      box-shadow: 0 10px 30px rgba(0,0,0,.25);
    }
    .nav a{
      color:var(--muted);
      text-decoration:none;
      font-weight:600;
      font-size:13px;
      padding:10px 12px;
      border-radius:12px;
      border:1px solid transparent;
    }
    .nav a:hover{
      color:var(--txt);
      border-color:rgba(255,255,255,.12);
      background:rgba(255,255,255,.06);
    }
    .cta{
      display:flex; align-items:center; gap:10px;
    }
    .btn{
      border:1px solid rgba(255,255,255,.14);
      background:rgba(255,255,255,.08);
      color:var(--txt);
      padding:10px 14px;
      border-radius:14px;
      font-weight:800;
      cursor:pointer;
      transition:.18s transform ease, .18s background ease, .18s border ease;
      user-select:none;
      text-decoration:none;
      display:inline-flex;
      align-items:center;
      gap:10px;
    }
    .btn:hover{transform: translateY(-1px); background:rgba(255,255,255,.11); border-color:rgba(255,255,255,.20)}
    .btn.primary{
      background: linear-gradient(120deg, rgba(124,255,178,.35), rgba(124,180,255,.22), rgba(255,124,171,.30));
      border-color: rgba(255,255,255,.22);
      box-shadow: 0 18px 45px rgba(0,0,0,.35);
    }
    .pill{
      font-size:12px;
      color:rgba(0,0,0,.8);
      background:rgba(124,255,178,.95);
      padding:5px 10px;
      border-radius:999px;
      font-weight:900;
    }

    main{max-width:1100px; margin:0 auto; padding:22px 18px 70px}
    .hero{
      display:grid;
      grid-template-columns: 1.12fr .88fr;
      gap:18px;
      align-items:stretch;
      margin-top:18px;
    }
    @media (max-width: 980px){
      .hero{grid-template-columns:1fr; }
    }
    .panel{
      border:1px solid rgba(255,255,255,.12);
      border-radius: var(--radius);
      background: linear-gradient(180deg, rgba(255,255,255,.09), rgba(255,255,255,.06));
      box-shadow: var(--shadow);
      overflow:hidden;
      position:relative;
    }
    .panel::before{
      content:"";
      position:absolute; inset:-2px;
      background:
        radial-gradient(600px 260px at 15% 0%, rgba(124,255,178,.20), transparent 60%),
        radial-gradient(560px 260px at 90% 10%, rgba(255,124,171,.18), transparent 55%),
        radial-gradient(640px 300px at 60% 120%, rgba(124,180,255,.16), transparent 60%);
      pointer-events:none;
      z-index:0;
    }
    .panel > *{position:relative; z-index:1}
    .heroLeft{padding:26px}
    .kicker{
      display:flex; align-items:center; gap:10px;
      color:var(--muted);
      font-weight:700;
      font-size:13px;
      letter-spacing:.12em;
      text-transform:uppercase;
    }
    h1{
      margin:10px 0 12px;
      font-size:44px;
      line-height:1.08;
      letter-spacing:-.02em;
    }
    @media (max-width: 520px){
      h1{font-size:36px}
    }
    .sub{
      color:var(--muted);
      font-size:15px;
      line-height:1.8;
      margin:0 0 18px;
      max-width:58ch;
    }
    .heroActions{
      display:flex; flex-wrap:wrap;
      gap:10px;
      align-items:center;
      margin-top:12px;
    }
    .mini{
      color:var(--muted2);
      font-size:12px;
      line-height:1.7;
      margin-top:10px;
    }
    .badges{
      display:flex; flex-wrap:wrap;
      gap:8px;
      margin-top:18px;
    }
    .badge{
      border:1px solid rgba(255,255,255,.12);
      background:rgba(255,255,255,.06);
      color:var(--muted);
      font-weight:700;
      font-size:12px;
      padding:8px 10px;
      border-radius: 999px;
    }

    .heroRight{padding:18px}
    .card{
      border:1px solid rgba(255,255,255,.10);
      background: linear-gradient(180deg, rgba(255,255,255,.08), rgba(255,255,255,.05));
      border-radius: 18px;
      padding:14px;
    }
    .card + .card{margin-top:12px}
    .card h3{margin:0 0 6px; font-size:14px; letter-spacing:.02em}
    .card p{margin:0; color:var(--muted); font-size:13px; line-height:1.7}
    .line{
      height:1px; background:rgba(255,255,255,.10);
      margin:14px 0;
    }

    /* Section */
    section{margin-top:18px}
    .grid3{
      display:grid;
      grid-template-columns: repeat(3, 1fr);
      gap:12px;
    }
    @media (max-width: 980px){ .grid3{grid-template-columns:1fr} }
    .feature{
      padding:16px;
      border-radius: 18px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.06);
      min-height:110px;
    }
    .feature strong{display:block; margin-bottom:6px}
    .feature span{color:var(--muted); font-size:13px; line-height:1.7}

    /* Diagnostic */
    .diagWrap{
      margin-top:16px;
      padding:18px;
    }
    .diagTop{
      display:flex; justify-content:space-between; align-items:center; gap:10px;
      margin-bottom:12px;
    }
    .progress{
      flex:1;
      height:10px;
      background:rgba(255,255,255,.08);
      border:1px solid rgba(255,255,255,.10);
      border-radius:999px;
      overflow:hidden;
    }
    .bar{
      height:100%;
      width:0%;
      background: linear-gradient(90deg, rgba(124,255,178,.95), rgba(124,180,255,.75), rgba(255,124,171,.85));
      border-radius:999px;
      transition: width .25s ease;
    }
    .stepMeta{
      font-size:12px;
      color:var(--muted);
      font-weight:800;
      letter-spacing:.06em;
      white-space:nowrap;
    }
    .qTitle{
      margin:6px 0 2px;
      font-size:18px;
      line-height:1.5;
      font-weight:900;
    }
    .qHint{
      margin:0 0 12px;
      color:var(--muted);
      font-size:13px;
      line-height:1.7;
    }
    .choices{
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap:10px;
    }
    @media (max-width: 640px){ .choices{grid-template-columns:1fr} }
    .choice{
      padding:14px;
      border-radius: 16px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.06);
      cursor:pointer;
      transition: .16s transform ease, .16s background ease, .16s border ease;
      min-height:64px;
      display:flex;
      gap:12px;
      align-items:flex-start;
    }
    .choice:hover{
      transform: translateY(-1px);
      background: rgba(255,255,255,.08);
      border-color: rgba(255,255,255,.20);
    }
    .dot{
      width:12px; height:12px; margin-top:3px;
      border-radius:999px;
      border:1px solid rgba(255,255,255,.22);
      background: rgba(255,255,255,.06);
      flex:0 0 12px;
    }
    .choice.selected .dot{
      background: rgba(124,255,178,.95);
      border-color: rgba(124,255,178,.85);
      box-shadow: 0 0 0 6px rgba(124,255,178,.12);
    }
    .choice b{display:block; font-size:14px}
    .choice small{display:block; color:var(--muted); font-size:12px; margin-top:3px; line-height:1.6}

    .diagActions{
      display:flex; justify-content:space-between; gap:10px;
      margin-top:12px;
      flex-wrap:wrap;
    }
    .btn.ghost{
      background: rgba(255,255,255,.05);
      border-color: rgba(255,255,255,.12);
    }

    /* Results */
    .resultGrid{
      display:grid;
      grid-template-columns: 1.1fr .9fr;
      gap:12px;
    }
    @media (max-width: 980px){ .resultGrid{grid-template-columns:1fr} }
    .resultCard{padding:16px}
    .tag{
      display:inline-flex;
      align-items:center;
      gap:8px;
      font-size:12px;
      font-weight:900;
      padding:6px 10px;
      border-radius:999px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.06);
      color: var(--muted);
    }
    .tag.ok{background: rgba(124,255,178,.14); border-color: rgba(124,255,178,.22); color: rgba(124,255,178,.95)}
    .tag.warn{background: rgba(255,210,124,.12); border-color: rgba(255,210,124,.22); color: rgba(255,210,124,.95)}
    .tag.bad{background: rgba(255,124,171,.12); border-color: rgba(255,124,171,.22); color: rgba(255,124,171,.95)}
    .resultTitle{
      margin:10px 0 6px;
      font-size:20px;
      font-weight:1000;
      letter-spacing:-.01em;
    }
    .resultDesc{
      margin:0;
      color:var(--muted);
      font-size:13px;
      line-height:1.8;
    }
    .bullets{
      margin:12px 0 0;
      padding:0 0 0 18px;
      color:var(--muted);
      font-size:13px;
      line-height:1.8;
    }
    .bullets li{margin:6px 0}
    .tiny{
      color:var(--muted2);
      font-size:12px;
      line-height:1.7;
    }

    footer{
      max-width:1100px;
      margin:18px auto 0;
      padding:20px 18px 60px;
      color:var(--muted2);
      font-size:12px;
      line-height:1.8;
    }
    .hide{display:none !important}
  </style>
</head>

<body>
  <canvas id="bg3d"></canvas>
  <div class="grain"></div>

  <header>
    <div class="nav">
      <div class="brand">
        <div class="logo" aria-hidden="true"></div>
        <div>
          <div style="font-size:14px; line-height:1;">補助金・助成金コンシェルジュ</div>
          <div style="font-size:11px; color:var(--muted2); font-weight:700; margin-top:2px;">Playful 3D × 超実務</div>
        </div>
      </div>
      <div class="cta">
        <a class="btn ghost" href="#how">流れ</a>
        <a class="btn primary" href="#diagnosis">無料診断をはじめる <span class="pill">60秒</span></a>
      </div>
    </div>
  </header>

  <main>
    <div class="hero">
      <div class="panel heroLeft">
        <div class="kicker">
          <span class="pill">無料</span>
          <span>選ぶだけ診断 → 使える制度候補 → 申請設計まで</span>
        </div>

        <h1>
          補助金・助成金は、<br/>
          取りにいくゲームにできる。
        </h1>

        <p class="sub">
          最短60秒の診断で、あなたの事業に合う補助金・助成金候補を可視化。<br/>
          そのまま『申請に通る形』へ落とし込むサポートまで繋げます。
        </p>

        <div class="heroActions">
          <a class="btn primary" href="#diagnosis">無料で診断する（60秒）</a>
          <a class="btn" href="#contact" id="scrollContact">相談の予約をする</a>
        </div>

        <div class="badges">
          <div class="badge">対象制度の整理</div>
          <div class="badge">事業計画の型</div>
          <div class="badge">加点・要件チェック</div>
          <div class="badge">提出書類の地雷回避</div>
        </div>

        <div class="mini">
          ※診断結果は制度の要件・公募状況により変動します。最終確認は必ず公式要領で行います。
        </div>
      </div>

      <div class="panel heroRight">
        <div class="card">
          <h3>なぜ3Dなのか</h3>
          <p>
            補助金は難しそうに見えるほど、申請者が減ります。<br/>
            だから、入口はセンセーショナルに。中身はガチで。
          </p>
        </div>

        <div class="card">
          <h3>あなたに返すもの</h3>
          <p>
            診断結果（候補制度）＋理由＋次の一手。<br/>
            さらに希望者には、申請用の骨格（計画テンプレ）まで整えます。
          </p>
        </div>

        <div class="line"></div>

        <div class="card">
          <h3>よくある不安</h3>
          <p>
            『うちが対象か分からない』<br/>
            『書類が苦手』<br/>
            『採択されやすい形が分からない』<br/>
            → ここを診断から逆算します。
          </p>
        </div>
      </div>
    </div>

    <section id="how">
      <div class="grid3">
        <div class="feature">
          <strong>1. 無料診断（選ぶだけ）</strong>
          <span>業種・投資内容・規模感を入力。対象の方向性を一気に絞ります。</span>
        </div>
        <div class="feature">
          <strong>2. 候補制度と理由を提示</strong>
          <span>『なぜ当てはまるか』まで可視化。迷いを削ります。</span>
        </div>
        <div class="feature">
          <strong>3. 申請設計（必要なら伴走）</strong>
          <span>事業計画・要件・加点・見積の組み方まで、通る型に寄せます。</span>
        </div>
      </div>
    </section>

    <section id="diagnosis" class="panel diagWrap">
      <div class="diagTop">
        <div class="stepMeta" id="stepMeta">STEP 1 / 5</div>
        <div class="progress" aria-label="進捗">
          <div class="bar" id="bar"></div>
        </div>
      </div>

      <div id="diag">
        <!-- Question area injected -->
      </div>

      <div class="diagActions">
        <button class="btn ghost" id="backBtn" type="button">戻る</button>
        <div style="display:flex; gap:10px; flex-wrap:wrap;">
          <button class="btn" id="resetBtn" type="button">やり直す</button>
          <button class="btn primary" id="nextBtn" type="button">次へ</button>
        </div>
      </div>
    </section>

    <section id="results" class="panel diagWrap hide" aria-live="polite">
      <div class="resultGrid">
        <div class="card resultCard">
          <div class="tag ok">診断結果</div>
          <div class="resultTitle" id="resultHeadline">あなたに合いそうな制度候補</div>
          <p class="resultDesc" id="resultSummary">
            回答内容から、該当可能性が高い候補を上位から提示します。
          </p>

          <div id="resultList" style="margin-top:12px;"></div>

          <div class="line"></div>
          <p class="tiny">
            注意：ここでの表示は『候補』です。募集回・要件・提出物は随時更新されます。最終判断は必ず公式公募要領で確認してください。
          </p>
        </div>

        <div class="card resultCard">
          <div class="tag warn">次の一手</div>
          <div class="resultTitle">採択に寄せるためのアクション</div>
          <ul class="bullets" id="nextActions"></ul>
          <div class="line"></div>
          <div id="contact">
            <div class="tag">無料相談</div>
            <div class="resultTitle">ここから先は、最短で勝ち筋へ</div>
            <p class="resultDesc">
              『どれを狙うべきか』『計画の見せ方』『要件の地雷』を整理して、申請設計します。
            </p>
            <div style="margin-top:12px; display:flex; gap:10px; flex-wrap:wrap;">
              <a class="btn primary" href="#" onclick="alert('ここに予約フォーム（Googleフォーム / Calendly等）を接続してください'); return false;">無料相談を予約する</a>
              <a class="btn" href="#" onclick="copyResult(); return false;">診断結果をコピー</a>
            </div>
            <p class="tiny" style="margin-top:10px;">
              実装メモ：予約導線は Calendly / Googleフォーム / LINE公式 / Notionフォーム などに差し替えOK。
            </p>
          </div>
        </div>
      </div>
    </section>

  </main>

  <footer>
    <div style="opacity:.9; font-weight:800; color:var(--muted); margin-bottom:8px;">運営上の注意</div>
    <div>
      ・本ページの診断は一般的な候補提示です。制度の採択や交付を保証するものではありません。<br/>
      ・制度の最新情報は必ず公式サイト・公募要領をご確認ください。<br/>
      ・個別要件（従業員数・資本金・加点・見積・実施場所など）は案件ごとに精査が必要です。
    </div>
  </footer>

  <!-- Three.js -->
  <script src="https://unpkg.com/three@0.160.0/build/three.min.js"></script>

  <script>
    /***********************
     * 3D BACKGROUND
     ***********************/
    (function(){
      const canvas = document.getElementById("bg3d");
      const renderer = new THREE.WebGLRenderer({ canvas, antialias:true, alpha:true });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
      renderer.setSize(window.innerWidth, window.innerHeight);

      const scene = new THREE.Scene();
      const camera = new THREE.PerspectiveCamera(55, window.innerWidth/window.innerHeight, 0.1, 100);
      camera.position.set(0, 0, 7);

      const group = new THREE.Group();
      scene.add(group);

      const light1 = new THREE.PointLight(0xffffff, 1.2, 50);
      light1.position.set(4, 3, 6);
      scene.add(light1);

      const light2 = new THREE.PointLight(0xffffff, 0.8, 50);
      light2.position.set(-5, -2, 6);
      scene.add(light2);

      const ambient = new THREE.AmbientLight(0xffffff, 0.35);
      scene.add(ambient);

      // materials
      const matA = new THREE.MeshStandardMaterial({
        color: 0xffffff,
        metalness: 0.65,
        roughness: 0.22,
        transparent:true,
        opacity: 0.55,
        emissive: new THREE.Color(0x111111)
      });

      function makeMesh(geo, x, y, z, s){
        const m = matA.clone();
        const mesh = new THREE.Mesh(geo, m);
        mesh.position.set(x,y,z);
        mesh.scale.setScalar(s);
        mesh.rotation.set(Math.random()*Math.PI, Math.random()*Math.PI, Math.random()*Math.PI);
        mesh.userData = {
          rs: (Math.random()*0.9 + 0.3) * 0.01,
          bob: (Math.random()*0.7 + 0.3),
          phase: Math.random()*Math.PI*2
        };
        group.add(mesh);
        return mesh;
      }

      const geometries = [
        new THREE.IcosahedronGeometry(1, 0),
        new THREE.TorusKnotGeometry(0.72, 0.22, 120, 16),
        new THREE.OctahedronGeometry(1, 0),
        new THREE.SphereGeometry(0.95, 32, 32),
        new THREE.TorusGeometry(0.88, 0.18, 14, 50),
      ];

      const meshes = [];
      const spread = 4.1;
      for(let i=0;i<18;i++){
        const geo = geometries[i % geometries.length];
        const x = (Math.random()-0.5)*spread;
        const y = (Math.random()-0.5)*spread*0.7;
        const z = (Math.random()-0.5)*2.2;
        const s = (Math.random()*0.55 + 0.35);
        meshes.push(makeMesh(geo, x,y,z, s));
      }

      // color accents by emissive-ish trick via lights and per-mesh tint
      const tints = [0x7cffb2, 0x7cb4ff, 0xff7cab, 0xffd27c];
      meshes.forEach((m, idx)=>{
        const tint = tints[idx % tints.length];
        m.material.color = new THREE.Color(tint);
      });

      let mx=0, my=0;
      window.addEventListener("pointermove", (e)=>{
        mx = (e.clientX / window.innerWidth) * 2 - 1;
        my = (e.clientY / window.innerHeight) * 2 - 1;
      }, {passive:true});

      function resize(){
        renderer.setSize(window.innerWidth, window.innerHeight);
        camera.aspect = window.innerWidth/window.innerHeight;
        camera.updateProjectionMatrix();
      }
      window.addEventListener("resize", resize);

      const clock = new THREE.Clock();
      function animate(){
        const t = clock.getElapsedTime();

        // camera parallax
        camera.position.x = mx * 0.35;
        camera.position.y = -my * 0.22;
        camera.lookAt(0,0,0);

        group.rotation.y = t * 0.12;
        group.rotation.x = t * 0.06;

        meshes.forEach((m)=>{
          m.rotation.x += m.userData.rs * 0.9;
          m.rotation.y += m.userData.rs * 1.2;
          m.position.y += Math.sin(t*m.userData.bob + m.userData.phase) * 0.0018;
        });

        renderer.render(scene, camera);
        requestAnimationFrame(animate);
      }
      animate();
    })();

    /***********************
     * DIAGNOSIS LOGIC
     ***********************/
    // ここを増やせば制度候補を拡張できます（文言とリンクの差し替え前提）
    const PROGRAMS = [
      {
        id:"it",
        name:"IT導入補助金（業務デジタル化）",
        tag:"ok",
        blurb:"会計・受発注・予約・CRMなどのITツール導入を支援。登録されたIT導入支援事業者と進めるのが基本。",
        urlLabel:"公式・IT導入補助金",
        url:"https://it-shien.smrj.go.jp/",
        rules:(a)=> {
          // IT投資系に強く反応
          let s=0;
          if(a.invest === "it") s += 4;
          if(a.goal === "productivity") s += 2;
          if(a.company === "small" || a.company === "micro") s += 1;
          return s;
        },
        reasons:(a)=>[
          (a.invest==="it") ? "ITツール導入が投資テーマに含まれています" : null,
          (a.goal==="productivity") ? "生産性向上の目的と相性が良いです" : null,
          "申請は要件と登録ツールの整合が重要です（導入前に設計が勝ち）"
        ].filter(Boolean),
      },
      {
        id:"mono",
        name:"ものづくり補助金（設備投資・高付加価値化）",
        tag:"ok",
        blurb:"設備投資で新製品・新サービスの高付加価値化や省力化を狙う枠。事業計画の説得力が肝。",
        urlLabel:"公式・ものづくり補助金ポータル",
        url:"https://portal.monodukuri-hojo.jp/",
        rules:(a)=> {
          let s=0;
          if(a.invest === "equipment") s += 4;
          if(a.goal === "newbiz") s += 2;
          if(a.industry === "manufacturing") s += 2;
          if(a.company === "mid") s += 1;
          return s;
        },
        reasons:(a)=>[
          (a.invest==="equipment") ? "設備投資が中心の計画に合いやすいです" : null,
          (a.industry==="manufacturing") ? "製造系は特に適合しやすい傾向です" : null,
          (a.goal==="newbiz") ? "新製品・新サービスの打ち出しと相性があります" : null,
          "審査は『投資→変化→成果』の因果が明確なほど強いです"
        ].filter(Boolean),
      },
      {
        id:"jizokuka",
        name:"小規模事業者持続化補助金（販路開拓）",
        tag:"warn",
        blurb:"販促・広報・店舗改装・EC整備などの販路開拓。商工会・商工会議所との連携（様式4等）が重要。",
        urlLabel:"公式・持続化補助金（申請案内）",
        url:"https://www.jizokukanb.com/",
        rules:(a)=> {
          let s=0;
          if(a.company === "micro") s += 3;
          if(a.company === "small") s += 2;
          if(a.invest === "marketing") s += 3;
          if(a.goal === "sales") s += 2;
          return s;
        },
        reasons:(a)=>[
          (a.invest==="marketing") ? "販路開拓（広告・EC・販促）の投資に寄せられます" : null,
          (a.company==="micro"||a.company==="small") ? "小規模の強みが活きます" : null,
          "申請前に支援機関の段取りが必要になりがちです（早めの着手が勝ち）"
        ].filter(Boolean),
      },
      {
        id:"gyomukaizen",
        name:"業務改善助成金（賃上げ＋設備投資）",
        tag:"warn",
        blurb:"事業場内最低賃金の引上げとセットで、生産性向上の投資費用の一部を助成する制度。",
        urlLabel:"参考（厚労省等の公式を確認）",
        url:"#",
        rules:(a)=> {
          let s=0;
          if(a.goal === "productivity") s += 1;
          if(a.invest === "equipment" || a.invest === "it") s += 1;
          if(a.hasEmployees === "yes") s += 2;
          return s;
        },
        reasons:(a)=>[
          (a.hasEmployees==="yes") ? "雇用がある場合、賃上げ設計と相性が出る可能性があります" : null,
          "制度は要件・募集が年度で変動しやすいので、必ず公式で最新確認が必要です"
        ].filter(Boolean),
      }
    ];

    // 質問セット（ここを増やせば診断を拡張できます）
    const QUESTIONS = [
      {
        key:"industry",
        title:"あなたの事業はどのタイプに近いですか？",
        hint:"最も近いものを選んでください。",
        choices:[
          {value:"service", label:"サービス業", desc:"美容・医療・介護・飲食・教育・士業など"},
          {value:"retail", label:"小売・EC", desc:"物販、D2C、店舗販売、ネットショップ"},
          {value:"manufacturing", label:"製造・加工", desc:"工場、加工、OEM、ものづくり系"},
          {value:"construction", label:"建設・設備", desc:"工事、設備、施工、保守"},
        ]
      },
      {
        key:"company",
        title:"事業規模のイメージを選んでください。",
        hint:"ざっくりでOKです。制度の入口を切るための情報です。",
        choices:[
          {value:"micro", label:"個人事業〜超小規模", desc:"1〜5名程度 / 少人数で運営"},
          {value:"small", label:"小規模", desc:"〜20名程度 / 現場と管理が両立"},
          {value:"mid", label:"中小（やや大きめ）", desc:"20名〜 / 投資インパクトが出る"},
          {value:"unsure", label:"分からない", desc:"後で精査します（診断は進められます）"},
        ]
      },
      {
        key:"invest",
        title:"次にやりたい投資・強化はどれですか？",
        hint:"一番近いものを選んでください。",
        choices:[
          {value:"it", label:"IT導入・DX", desc:"会計/予約/受発注/CRM/セキュリティ等"},
          {value:"equipment", label:"設備投資", desc:"機械・装置・内装・生産/省力化"},
          {value:"marketing", label:"販路開拓", desc:"広告/HP/EC/チラシ/展示会等"},
          {value:"other", label:"その他", desc:"まず状況整理から"},
        ]
      },
      {
        key:"goal",
        title:"狙いたい成果はどれに近いですか？",
        hint:"審査に刺さる『目的の言語』を揃えるための質問です。",
        choices:[
          {value:"productivity", label:"生産性向上", desc:"工数削減・自動化・ミス削減"},
          {value:"sales", label:"売上向上", desc:"新規獲得・リピート・客単価UP"},
          {value:"newbiz", label:"新事業・新商品", desc:"新サービス/新市場/新ライン"},
          {value:"stability", label:"安定化", desc:"運営の型化・体制強化"},
        ]
      },
      {
        key:"hasEmployees",
        title:"従業員（雇用）はありますか？",
        hint:"助成金系の可能性を拾うための質問です。",
        choices:[
          {value:"yes", label:"ある", desc:"パート・アルバイト含む"},
          {value:"no", label:"ない", desc:"自分のみ or 業務委託中心"},
        ]
      },
    ];

    const state = {
      step:0,
      answers:{},
      selected:null
    };

    const diag = document.getElementById("diag");
    const stepMeta = document.getElementById("stepMeta");
    const bar = document.getElementById("bar");
    const backBtn = document.getElementById("backBtn");
    const nextBtn = document.getElementById("nextBtn");
    const resetBtn = document.getElementById("resetBtn");
    const results = document.getElementById("results");
    const diagnosis = document.getElementById("diagnosis");

    function render(){
      const total = QUESTIONS.length;
      const q = QUESTIONS[state.step];
      stepMeta.textContent = `STEP ${state.step+1} / ${total}`;
      bar.style.width = `${((state.step)/ (total))*100}%`;

      const answeredValue = state.answers[q.key];
      state.selected = answeredValue ?? null;

      diag.innerHTML = `
        <div class="qTitle">${escapeHtml(q.title)}</div>
        <p class="qHint">${escapeHtml(q.hint)}</p>
        <div class="choices">
          ${q.choices.map(c=>{
            const sel = (state.selected === c.value) ? "selected" : "";
            return `
              <div class="choice ${sel}" role="button" tabindex="0" data-value="${c.value}">
                <div class="dot" aria-hidden="true"></div>
                <div>
                  <b>${escapeHtml(c.label)}</b>
                  <small>${escapeHtml(c.desc)}</small>
                </div>
              </div>
            `;
          }).join("")}
        </div>
      `;

      diag.querySelectorAll(".choice").forEach(el=>{
        const choose = ()=>{
          const v = el.getAttribute("data-value");
          state.selected = v;
          state.answers[q.key] = v;
          render();
        };
        el.addEventListener("click", choose);
        el.addEventListener("keydown", (e)=>{
          if(e.key==="Enter" || e.key===" "){ e.preventDefault(); choose(); }
        });
      });

      // buttons state
      backBtn.disabled = state.step === 0;
      backBtn.style.opacity = backBtn.disabled ? .5 : 1;

      // Next label
      nextBtn.textContent = (state.step === total-1) ? "結果を見る" : "次へ";

      // Require selection
      nextBtn.disabled = !state.selected;
      nextBtn.style.opacity = nextBtn.disabled ? .5 : 1;
    }

    function scorePrograms(answers){
      // スコア計算
      const scored = PROGRAMS.map(p=>{
        const score = (typeof p.rules === "function") ? p.rules(answers) : 0;
        return { program:p, score };
      }).sort((a,b)=> b.score - a.score);

      // 低すぎる候補は落とす（最低1は残す）
      const filtered = scored.filter(x=> x.score >= 2);
      return (filtered.length ? filtered : scored.slice(0,2));
    }

    function buildNextActions(answers){
      const list = [];
      list.push("投資内容を『何に、いくら、いつ、どう変わるか』の1枚にする");
      if(answers.invest === "marketing") list.push("販路開拓は『ターゲット→導線→KPI→実行物』を固定する");
      if(answers.invest === "it") list.push("ITは『現状工数→改善後工数→削減効果』を数値化する");
      if(answers.invest === "equipment") list.push("設備は『投資→品質/量/納期→売上/利益』の因果を明確にする");
      if(answers.company === "micro" || answers.company === "small") list.push("支援機関（商工会/商工会議所等）の段取りが必要な制度は早めに動く");
      list.push("公募要領の『対象外』と『加点』を先に潰す（ここで落ちるのが最速で多い）");
      return list;
    }

    function showResults(){
      const answers = state.answers;
      const ranked = scorePrograms(answers);

      const resultList = document.getElementById("resultList");
      const nextActions = document.getElementById("nextActions");

      const html = ranked.map((x, idx)=>{
        const p = x.program;
        const tagClass = p.tag || "warn";
        const conf =
          (x.score >= 6) ? {cls:"ok", label:"相性かなり高い"} :
          (x.score >= 4) ? {cls:"warn", label:"相性あり"} :
                           {cls:"bad", label:"要件次第"};

        const reasonHtml = p.reasons(answers).slice(0,4).map(r=> `<li>${escapeHtml(r)}</li>`).join("");

        return `
          <div class="card" style="margin-top:12px;">
            <div style="display:flex; justify-content:space-between; gap:10px; flex-wrap:wrap; align-items:center;">
              <div class="tag ${conf.cls}">${conf.label}</div>
              <div class="tiny">スコア: ${x.score} / 8</div>
            </div>
            <div class="resultTitle">${idx+1}. ${escapeHtml(p.name)}</div>
            <p class="resultDesc">${escapeHtml(p.blurb)}</p>
            <ul class="bullets">${reasonHtml}</ul>
            <div style="margin-top:10px; display:flex; gap:10px; flex-wrap:wrap;">
              <a class="btn" href="${p.url}" target="_blank" rel="noopener">${escapeHtml(p.urlLabel)}へ</a>
              <a class="btn ghost" href="#" onclick="alert('ここにLP/問い合わせ導線（LINE/フォーム）を接続してください'); return false;">この制度で相談する</a>
            </div>
          </div>
        `;
      }).join("");

      resultList.innerHTML = html;

      const actions = buildNextActions(answers);
      nextActions.innerHTML = actions.map(a=>`<li>${escapeHtml(a)}</li>`).join("");

      // show/hide sections
      diagnosis.classList.add("hide");
      results.classList.remove("hide");
      results.scrollIntoView({behavior:"smooth", block:"start"});

      // progress 100
      bar.style.width = "100%";
      stepMeta.textContent = `DONE / ${QUESTIONS.length}`;
    }

    function next(){
      const total = QUESTIONS.length;
      if(!state.selected) return;
      if(state.step === total-1){
        showResults();
      }else{
        state.step++;
        render();
        window.location.hash = "#diagnosis";
      }
    }

    function back(){
      if(state.step > 0){
        state.step--;
        render();
      }
    }

    function resetAll(){
      state.step = 0;
      state.answers = {};
      state.selected = null;
      results.classList.add("hide");
      diagnosis.classList.remove("hide");
      render();
      diagnosis.scrollIntoView({behavior:"smooth", block:"start"});
    }

    function escapeHtml(str){
      return String(str).replace(/[&<>"']/g, s => ({
        "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
      }[s]));
    }

    // Copy result
    window.copyResult = function(){
      const ranked = scorePrograms(state.answers);
      const text = [
        "【補助金・助成金 無料診断結果】",
        "",
        "回答：",
        ...Object.entries(state.answers).map(([k,v])=> `- ${k}: ${v}`),
        "",
        "候補：",
        ...ranked.map((x,i)=> `${i+1}. ${x.program.name}（スコア ${x.score}）`),
        "",
        "※最終確認は必ず公式公募要領で行ってください。"
      ].join("\n");

      navigator.clipboard.writeText(text)
        .then(()=> alert("診断結果をコピーしました"))
        .catch(()=> alert("コピーに失敗しました（ブラウザ権限をご確認ください）"));
    }

    // wire buttons
    nextBtn.addEventListener("click", next);
    backBtn.addEventListener("click", back);
    resetBtn.addEventListener("click", resetAll);

    // Smooth scroll contact
    document.getElementById("scrollContact").addEventListener("click", (e)=>{
      e.preventDefault();
      const el = document.getElementById("diagnosis");
      el.scrollIntoView({behavior:"smooth", block:"start"});
    });

    render();
  </script>
</body>
</html>
