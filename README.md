<!doctype html>
<html lang="hr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Balkan PvP Tier List — MC Tiers Style</title>
  <style>
    :root{--bg:#0b0b0b;--card:#0f1720;--text:#f8fafc}
    html,body{height:100%;margin:0;font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial}
    body{background:linear-gradient(180deg,#071024,#021018);color:var(--text);display:flex;align-items:flex-start;justify-content:center;padding:24px}
    .container{width:100%;max-width:900px;background:linear-gradient(180deg,#0b1220 0%, #071323 100%);border-radius:14px;box-shadow:0 10px 30px rgba(2,6,23,0.6);overflow:hidden}
    header{padding:28px 32px;background:#070707;color:white;text-align:center}
    header h1{margin:0;font-size:28px;letter-spacing:1px}
    header p{margin:8px 0 0;font-size:13px;opacity:0.85}

    .tiers{display:flex;flex-direction:column}
    .tier{display:flex;align-items:center;padding:18px 20px;border-bottom:1px solid rgba(255,255,255,0.03)}
    .tier .left{flex:0 0 80px;font-weight:800;font-size:40px;padding-right:16px}
    .tier .content{flex:1;display:flex;align-items:center;gap:12px}
    .title{font-size:20px;font-weight:700}
    .desc{font-size:13px;opacity:0.95;max-width:700px}

    /* colors */
    .S{background:linear-gradient(90deg,#ff6b6b,#ff8a6b)}
    .A{background:linear-gradient(90deg,#ffb56b,#ffd36b)}
    .B{background:linear-gradient(90deg,#ffe86b,#f6ff95)}
    .C{background:linear-gradient(90deg,#bff58b,#9ff5c7)}
    .D{background:linear-gradient(90deg,#9fe2c9,#7fdedc)}

    .tier .panel{background:rgba(255,255,255,0.02);padding:14px;border-radius:10px;display:flex;gap:12px;align-items:center}
    .badge{font-size:26px}
    .right{flex:0 0 160px;text-align:center}
    .sharebar{display:flex;gap:10px;padding:12px;border-top:1px solid rgba(255,255,255,0.03);align-items:center}
    .btn{background:#0b1220;border:1px solid rgba(255,255,255,0.06);padding:10px 12px;border-radius:8px;color:var(--text);cursor:pointer}
    .muted{opacity:0.75;font-size:13px}

    footer{padding:12px 16px;text-align:center;font-size:13px;color:#cbd5e1}

    @media (max-width:700px){
      .tier{flex-direction:column;align-items:flex-start}
      .right{width:100%;text-align:left;margin-top:8px}
    }
  </style>
</head>
<body>
  <div class="container" id="tierCard">
    <header>
      <h1>Balkan PvP Tier List — MC Tiers Edition</h1>
      <p>Jednostavna shareable stranica. Klikni “Export PNG” da preuzmeš sliku.</p>
    </header>

    <div class="tiers">

      <div class="tier S">
        <div class="left">S</div>
        <div class="content">
          <div class="panel">
            <div class="badge">⚔️</div>
            <div>
              <div class="title">Combo Masters & Bow/Rod Gods</div>
              <div class="desc">Savršen movement, W/S-tap, blockhit, lančani komboi, jak rod timing.</div>
            </div>
          </div>
        </div>
        <div class="right muted">Najjači</div>
      </div>

      <div class="tier A">
        <div class="left">A</div>
        <div class="content">
          <div class="panel">
            <div class="badge">🔥</div>
            <div>
              <div class="title">High CPS Butterflieri</div>
              <div class="desc">14–20 CPS, jaki u tradeovima, stabilni u 1v1 ali manje eksplozivni.</div>
            </div>
          </div>
        </div>
        <div class="right muted">Iznad prosjeka</div>
      </div>

      <div class="tier B">
        <div class="left">B</div>
        <div class="content">
          <div class="panel">
            <div class="badge">👍</div>
            <div>
              <div class="title">Solid Casual Players</div>
              <div class="desc">Osnovni aim, povremeni komboi, ok movement ali bez konstante.</div>
            </div>
          </div>
        </div>
        <div class="right muted">Prosjek</div>
      </div>

      <div class="tier C">
        <div class="left">C</div>
        <div class="content">
          <div class="panel">
            <div class="badge">😅</div>
            <div>
              <div class="title">Low CPS Clickeri</div>
              <div class="desc">4–6 CPS, lošije tradeanje, slabi strafe, previše skakanja.</div>
            </div>
          </div>
        </div>
        <div class="right muted">Ispod prosjeka</div>
      </div>

      <div class="tier D">
        <div class="left">D</div>
        <div class="content">
          <div class="panel">
            <div class="badge">🌀</div>
            <div>
              <div class="title">Random Swingers</div>
              <div class="desc">Bez aim-a i movementa, besmislen blockhit, gube većinu tradeova.</div>
            </div>
          </div>
        </div>
        <div class="right muted">Slabi</div>
      </div>

    </div>

    <div class="sharebar">
      <button class="btn" id="exportBtn">Export PNG</button>
      <button class="btn" id="copyHtml">Kopiraj HTML</button>
      <div class="muted">Upload na GitHub Pages / Netlify / Vercel za javni link.</div>
    </div>

    <footer>© 2025 — Balkan PvP Tier List</footer>
  </div>

  <script>
    async function loadHtml2Canvas(){
      if(window.html2canvas) return window.html2canvas
      return new Promise((res,rej)=>{
        const s=document.createElement('script');
        s.src='https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js';
        s.onload=()=>res(window.html2canvas);
        s.onerror=rej;document.head.appendChild(s);
      })
    }

    document.getElementById('exportBtn').addEventListener('click', async ()=>{
      try{
        await loadHtml2Canvas();
        const el = document.getElementById('tierCard');
        const canvas = await html2canvas(el, {scale:2, allowTaint:true, useCORS:true});
        const data = canvas.toDataURL('image/png');
        const a = document.createElement('a');
        a.href = data;
        a.download = 'balkan-pvp-tierlist.png';
        a.click();
      }catch(e){
        alert('Nije moguće kreirati PNG (stranica mora biti hostana).');
        console.error(e);
      }
    });

    document.getElementById('copyHtml').addEventListener('click', async ()=>{
      const text = document.documentElement.outerHTML;
      try{
        await navigator.clipboard.writeText(text);
        alert('HTML kopiran! Zalijepi u index.html.');
      }catch(e){
        alert('Ručno kopiraj sadržaj.');
      }
    });
  </script>

</body>
</html>
# Balkan-tierlist
