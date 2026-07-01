# GageGuage <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GageGuage — Hero</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Archivo+Black&family=Space+Grotesk:wght@400;500;600;700&family=Roboto+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#14181F;
    --cream:#FAF7F0;
    --ember:#E8542E;
    --teal:#3FA796;
    --muted:#9CA3AF;
    --line: rgba(250,247,240,0.14);
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    background:var(--ink);
    color:var(--cream);
    font-family:'Space Grotesk', sans-serif;
    -webkit-font-smoothing:antialiased;
  }
  .nav{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:28px 56px;
    border-bottom:1px solid var(--line);
  }
  .logo{
    font-family:'Archivo Black', sans-serif;
    font-size:20px;
    letter-spacing:0.5px;
  }
  .logo span{color:var(--ember);}
  .navlinks{display:flex; gap:36px; font-size:14px; color:var(--muted);}
  .navlinks a{color:var(--muted); text-decoration:none;}
  .navcta{
    background:var(--ember);
    color:var(--ink);
    padding:10px 20px;
    border-radius:4px;
    font-size:14px;
    font-weight:600;
    text-decoration:none;
  }

  .hero{
    display:grid;
    grid-template-columns: 1.1fr 0.9fr;
    align-items:center;
    gap:40px;
    padding:90px 56px 70px;
    max-width:1280px;
    margin:0 auto;
  }
  .eyebrow{
    font-family:'Roboto Mono', monospace;
    font-size:13px;
    letter-spacing:2.5px;
    text-transform:uppercase;
    color:var(--teal);
    margin-bottom:22px;
  }
  .eyebrow::before{content:"● "; color:var(--ember);}
  h1{
    font-family:'Archivo Black', sans-serif;
    font-size:58px;
    line-height:1.04;
    margin:0 0 26px;
    letter-spacing:-0.5px;
  }
  h1 .accent{color:var(--ember);}
  .sub{
    font-size:18px;
    line-height:1.55;
    color:#CBD0D8;
    max-width:480px;
    margin-bottom:38px;
  }
  .ctas{display:flex; gap:16px; margin-bottom:46px;}
  .btn-primary{
    background:var(--ember);
    color:var(--ink);
    padding:16px 28px;
    border-radius:4px;
    font-weight:600;
    font-size:15px;
    text-decoration:none;
    border:none;
  }
  .btn-secondary{
    background:transparent;
    color:var(--cream);
    padding:16px 28px;
    border-radius:4px;
    font-weight:600;
    font-size:15px;
    text-decoration:none;
    border:1px solid var(--line);
  }
  .trustline{
    display:flex;
    gap:32px;
    font-family:'Roboto Mono', monospace;
    font-size:12px;
    color:var(--muted);
    border-top:1px solid var(--line);
    padding-top:22px;
    max-width:480px;
  }
  .trustline b{color:var(--cream); display:block; font-size:18px; font-family:'Space Grotesk',sans-serif; font-weight:700;}

  /* GAUGE — signature element */
  .gaugewrap{
    position:relative;
    display:flex;
    flex-direction:column;
    align-items:center;
  }
  .gauge{
    width:380px;
    height:380px;
  }
  .gauge-card{
    background:#1B212C;
    border:1px solid var(--line);
    border-radius:16px;
    padding:32px 28px 28px;
    width:380px;
  }
  .gauge-label{
    font-family:'Roboto Mono', monospace;
    font-size:12px;
    letter-spacing:1.5px;
    text-transform:uppercase;
    color:var(--muted);
    text-align:center;
    margin-bottom:6px;
  }
  .gauge-figure{
    text-align:center;
    margin-top:-18px;
  }
  .gauge-figure .num{
    font-family:'Archivo Black', sans-serif;
    font-size:44px;
    color:var(--teal);
  }
  .gauge-figure .perweek{
    font-family:'Roboto Mono', monospace;
    font-size:12px;
    color:var(--muted);
    margin-top:2px;
  }
  .legend{
    display:flex;
    justify-content:space-between;
    margin-top:18px;
    padding-top:18px;
    border-top:1px solid var(--line);
  }
  .legend-item{text-align:center; flex:1;}
  .legend-item .dot{
    width:8px; height:8px; border-radius:50%; display:inline-block; margin-right:6px;
  }
  .legend-item .dot.gas{background:var(--ember);}
  .legend-item .dot.grocery{background:var(--teal);}
  .legend-item .val{font-family:'Roboto Mono', monospace; font-size:13px; color:var(--cream); font-weight:500;}
  .legend-item .lbl{font-size:11px; color:var(--muted); margin-top:2px;}

  @media (max-width: 900px){
    .nav{padding:20px 24px;}
    .navlinks{display:none;}
    .hero{grid-template-columns:1fr; padding:50px 24px;}
    h1{font-size:38px;}
    .gauge-card{width:100%;}
    .trustline{gap:18px;}
  }
</style>
</head>
<body>

  <div class="nav">
    <div class="logo">GAGE<span>GUAGE</span></div>
    <div class="navlinks">
      <a href="#">Savings Tips</a>
      <a href="#">Rewards</a>
      <a href="#">Cards</a>
      <a href="#">App</a>
    </div>
    <a href="#" class="navcta">Apply Now</a>
  </div>

  <div class="hero">
    <div>
      <div class="eyebrow">Gas + Groceries, Tracked Daily</div>
      <h1>Watch your spending<br>drop <span class="accent">in real time.</span></h1>
      <p class="sub">GageGuage gauges what you spend on gas and groceries, then hands you the points, price alerts, and a rewards card to spend less on both — starting this week.</p>
      <div class="ctas">
        <a href="#" class="btn-primary">Get the GageGuage Card</a>
        <a href="#" class="btn-secondary">See Today's Savings Tips</a>
      </div>
      <div class="trustline">
        <div><b>4x</b>points / $ on gas</div>
        <div><b>3x</b>points / $ on groceries</div>
        <div><b>$0</b>annual fee (Bronze)</div>
      </div>
    </div>

    <div class="gaugewrap">
      <div class="gauge-card">
        <div class="gauge-label">This Month's Gauge</div>
        <svg class="gauge" viewBox="0 0 200 130" xmlns="http://www.w3.org/2000/svg">
          <!-- track -->
          <path d="M 20 110 A 80 80 0 0 1 180 110" fill="none" stroke="#2A323F" stroke-width="14" stroke-linecap="round"/>
          <!-- progress (savings) -->
          <path d="M 20 110 A 80 80 0 0 1 140 32" fill="none" stroke="#3FA796" stroke-width="14" stroke-linecap="round"/>
          <!-- needle -->
          <line x1="100" y1="110" x2="135" y2="48" stroke="#E8542E" stroke-width="4" stroke-linecap="round"/>
          <circle cx="100" cy="110" r="7" fill="#E8542E"/>
          <!-- ticks labels -->
          <text x="14" y="125" fill="#9CA3AF" font-size="9" font-family="Roboto Mono">$0</text>
          <text x="172" y="125" fill="#9CA3AF" font-size="9" font-family="Roboto Mono">$400</text>
        </svg>
        <div class="gauge-figure">
          <div class="num">$214</div>
          <div class="perweek">saved this month vs. last</div>
        </div>
        <div class="legend">
          <div class="legend-item">
            <div class="val"><span class="dot gas"></span>$118</div>
            <div class="lbl">Gas savings</div>
          </div>
          <div class="legend-item">
            <div class="val"><span class="dot grocery"></span>$96</div>
            <div class="lbl">Grocery savings</div>
          </div>
        </div>
      </div>
    </div>
  </div>

</body>
</html>
