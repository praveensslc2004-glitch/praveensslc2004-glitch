<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<meta name="color-scheme" content="light dark" />
<link rel="icon" href="data:," />
<title>Praveen S — Data Analyst and Digital Marketing</title>
<meta name="description" content="Portfolio of Praveen S — Data Analyst and Digital Marketing, based in Salem, Tamil Nadu. Python, SQL, Power BI, Machine Learning and AI/ML-driven campaign optimization." />
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@500;600;700;800;900&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#eef2f4;
    --bg-2:#e3ebee;
    --surface:#ffffff;
    --surface-2:#f7fafb;
    --ink:#0d1b24;
    --ink-2:#3d5563;
    --muted:#637b88;
    --line:#cfdde3;
    --teal:#0b7a6e;
    --teal-bright:#0ea58f;
    --teal-soft:#d9f0eb;
    --amber:#e8a317;
    --amber-soft:#fdf0d2;
    --navy:#0d2b3a;
    --on-dark:#eef7f5;
    --shadow:0 24px 60px rgba(13,43,58,.14);
    --radius:20px;
  }
  @media (prefers-color-scheme: dark){
    :root{
      --bg:#08141d;
      --bg-2:#0b1e2a;
      --surface:#0f2433;
      --surface-2:#122b3d;
      --ink:#eaf4f2;
      --ink-2:#b9cfd6;
      --muted:#8aa6b2;
      --line:#214052;
      --teal:#2dd4bf;
      --teal-bright:#5eead4;
      --teal-soft:#123a3a;
      --amber:#fbbf24;
      --amber-soft:#3a2f10;
      --navy:#0a1f2c;
      --on-dark:#eef7f5;
      --shadow:0 24px 60px rgba(0,0,0,.45);
    }
  }
  *{box-sizing:border-box}
  html{scroll-behavior:smooth}
  @media (prefers-reduced-motion: reduce){
    html{scroll-behavior:auto}
    *,*::before,*::after{animation-duration:.01ms !important;animation-iteration-count:1 !important;transition-duration:.01ms !important}
  }
  body{
    margin:0;
    background:
      radial-gradient(900px 520px at 92% -80px, var(--teal-soft), transparent 62%),
      radial-gradient(700px 480px at -120px 32%, var(--amber-soft), transparent 60%),
      var(--bg);
    color:var(--ink);
    font-family:"Archivo", system-ui, -apple-system, "Segoe UI", sans-serif;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
    padding-bottom:max(env(safe-area-inset-bottom,0px), var(--bottom-padding,0px));
  }
  a{color:inherit}
  button{font:inherit;cursor:pointer}
  ::selection{background:var(--teal);color:#fff}
  .wrap{width:min(1160px,100% - 40px);margin-inline:auto}
  @media (max-width:560px){.wrap{width:calc(100% - 32px)}}

  /* ---------- Nav ---------- */
  .nav{
    position:sticky;top:0;z-index:50;
    backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
    background:color-mix(in srgb, var(--bg) 82%, transparent);
    border-bottom:1px solid var(--line);
  }
  .nav-in{display:flex;align-items:center;gap:20px;min-height:64px}
  .brand{display:flex;align-items:center;gap:12px;text-decoration:none;font-weight:900;letter-spacing:.02em}
  .monogram{
    width:42px;height:42px;border-radius:11px;flex:none;
    display:flex;align-items:center;justify-content:center;
    background:var(--navy);color:var(--on-dark);
    font-size:15px;font-weight:900;letter-spacing:.04em;line-height:1;
    box-shadow:inset 0 0 0 1px rgba(255,255,255,.14);
  }
  .monogram b{color:var(--amber)}
  .brand small{display:block;font-family:"IBM Plex Mono",monospace;font-weight:500;font-size:10.5px;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);line-height:1.2}
  .nav-links{display:flex;gap:4px;margin-left:auto}
  .nav-links a{
    text-decoration:none;font-size:14.5px;font-weight:600;color:var(--ink-2);
    padding:10px 12px;border-radius:10px;min-height:40px;display:inline-flex;align-items:center;
  }
  .nav-links a:hover{color:var(--ink);background:var(--surface)}
  .nav-cta{
    margin-left:8px;text-decoration:none;font-weight:700;font-size:14.5px;
    background:var(--teal);color:#fff;padding:10px 18px;border-radius:999px;
    min-height:42px;display:inline-flex;align-items:center;flex:none;
  }
  @media (prefers-color-scheme: dark){.nav-cta{color:#06231f}}
  .nav-cta:hover{background:var(--teal-bright)}
  @media (max-width:860px){.nav-links{display:none}.nav-cta{margin-left:auto}}

  /* ---------- Hero ---------- */
  .hero{padding:64px 0 30px}
  .hero-grid{display:grid;grid-template-columns:1.08fr .92fr;gap:52px;align-items:center}
  @media (max-width:900px){.hero{padding-top:40px}.hero-grid{grid-template-columns:1fr;gap:38px}}
  .status{
    display:inline-flex;align-items:center;gap:9px;
    font-family:"IBM Plex Mono",monospace;font-size:12px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;
    background:var(--surface);border:1px solid var(--line);border-radius:999px;padding:8px 14px;color:var(--ink-2);
  }
  .status .dot{width:9px;height:9px;border-radius:50%;background:var(--teal-bright);box-shadow:0 0 0 4px var(--teal-soft)}
  h1{
    margin:22px 0 0;font-size:clamp(52px,8.5vw,96px);line-height:.95;font-weight:900;letter-spacing:-.025em;text-transform:uppercase;
  }
  h1 .surname{color:var(--teal)}
  .role{margin:18px 0 0;font-size:clamp(20px,3vw,27px);font-weight:700;line-height:1.3;letter-spacing:-.01em}
  .role .amp{color:var(--amber)}
  .lede{margin:16px 0 0;font-size:17.5px;color:var(--ink-2);max-width:56ch}
  .lede strong{color:var(--ink)}
  .hero-actions{display:flex;flex-wrap:wrap;gap:12px;margin-top:30px}
  .btn{
    display:inline-flex;align-items:center;gap:9px;text-decoration:none;font-weight:700;font-size:15.5px;
    padding:13px 24px;border-radius:999px;min-height:50px;border:1.5px solid transparent;
    transition:transform .18s ease, background .18s ease, border-color .18s ease;
  }
  .btn:active{transform:scale(.98)}
  .btn-primary{background:var(--navy);color:var(--on-dark)}
  .btn-primary:hover{background:var(--teal);color:#fff}
  @media (prefers-color-scheme: dark){.btn-primary{background:var(--teal);color:#06231f}.btn-primary:hover{background:var(--teal-bright)}}
  .btn-ghost{background:transparent;border-color:var(--line);color:var(--ink)}
  .btn-ghost:hover{border-color:var(--teal);color:var(--teal)}
  .hero-meta{display:flex;flex-wrap:wrap;gap:8px 26px;margin-top:30px;font-family:"IBM Plex Mono",monospace;font-size:13px;color:var(--muted)}
  .hero-meta span{display:inline-flex;align-items:center;gap:7px}
  .hero-meta svg{flex:none;color:var(--teal)}

  /* Dashboard visual */
  .dash{
    position:relative;background:var(--surface);border:1px solid var(--line);
    border-radius:26px;box-shadow:var(--shadow);padding:24px;overflow:hidden;
  }
  .dash::before{content:"";position:absolute;inset:0 0 auto 0;height:5px;background:linear-gradient(90deg,var(--teal),var(--amber))}
  .dash-head{display:flex;align-items:center;justify-content:space-between;gap:14px;margin-bottom:6px}
  .dash-title{font-family:"IBM Plex Mono",monospace;font-size:12px;font-weight:600;letter-spacing:.13em;text-transform:uppercase;color:var(--muted)}
  .dash-badge{font-family:"IBM Plex Mono",monospace;font-size:11.5px;font-weight:600;color:var(--teal);background:var(--teal-soft);padding:5px 11px;border-radius:999px;white-space:nowrap}
  .dash-big{font-size:25px;font-weight:800;letter-spacing:-.015em;line-height:1.25;margin:6px 0 2px}
  .dash-sub{color:var(--muted);font-size:14.5px;margin:0}
  .chart{margin-top:20px;background:var(--surface-2);border:1px solid var(--line);border-radius:16px;padding:16px 16px 10px}
  .bars{display:flex;align-items:flex-end;gap:9px;height:118px}
  .bars i{flex:1;border-radius:7px 7px 3px 3px;background:linear-gradient(180deg,var(--teal-bright),var(--teal));min-height:14px;animation:grow .55s cubic-bezier(.2,.8,.25,1) both;transform-origin:bottom}
  .bars i:nth-child(2n){background:linear-gradient(180deg,var(--amber),#d98f06)}
  .bars i:nth-child(1){height:34%}.bars i:nth-child(2){height:52%;animation-delay:.04s}
  .bars i:nth-child(3){height:44%;animation-delay:.08s}.bars i:nth-child(4){height:66%;animation-delay:.12s}
  .bars i:nth-child(5){height:58%;animation-delay:.16s}.bars i:nth-child(6){height:80%;animation-delay:.2s}
  .bars i:nth-child(7){height:72%;animation-delay:.24s}.bars i:nth-child(8){height:96%;animation-delay:.28s}
  @keyframes grow{from{transform:scaleY(0)}to{transform:scaleY(1)}}
  .chart-line{margin-top:12px}
  .chart-line svg{display:block;width:100%;height:auto}
  .dash-chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:18px}
  .chip{
    font-family:"IBM Plex Mono",monospace;font-size:12.5px;font-weight:600;
    border:1px solid var(--line);background:var(--surface-2);color:var(--ink-2);
    padding:7px 13px;border-radius:999px;
  }
  .chip.hot{background:var(--navy);border-color:var(--navy);color:var(--on-dark)}

  /* ---------- Ticker ---------- */
  .ticker{margin-top:52px;background:var(--navy);color:var(--on-dark);overflow:hidden;border-block:1px solid var(--navy)}
  .ticker-track{display:flex;width:max-content;animation:tick 30s linear infinite;padding:13px 0}
  .ticker:hover .ticker-track{animation-play-state:paused}
  .ticker span{font-family:"IBM Plex Mono",monospace;font-size:13.5px;font-weight:600;letter-spacing:.14em;text-transform:uppercase;padding:0 14px;white-space:nowrap}
  .ticker em{font-style:normal;color:var(--amber);padding:0 2px}
  @keyframes tick{to{transform:translateX(-50%)}}

  /* ---------- Sections ---------- */
  section{padding:78px 0 6px}
  @media (max-width:640px){section{padding-top:56px}}
  .sec-head{display:flex;align-items:baseline;gap:18px;margin-bottom:34px;flex-wrap:wrap}
  .sec-no{font-family:"IBM Plex Mono",monospace;font-size:13px;font-weight:600;color:var(--teal);letter-spacing:.1em}
  h2{margin:0;font-size:clamp(30px,4.6vw,44px);font-weight:900;letter-spacing:-.02em;line-height:1.08}
  .sec-head p{margin:0;color:var(--muted);font-size:16px;max-width:52ch}
  /* Sections are always visible — no scroll-gated hiding. */
  .reveal{opacity:1;transform:none}

  /* About */
  .about-grid{display:grid;grid-template-columns:1.25fr .75fr;gap:44px;align-items:start}
  @media (max-width:860px){.about-grid{grid-template-columns:1fr}}
  .about-text p{margin:0 0 18px;font-size:18px;color:var(--ink-2)}
  .about-text p strong{color:var(--ink)}
  .about-text .big{font-size:clamp(21px,2.8vw,26px);line-height:1.45;font-weight:700;color:var(--ink);letter-spacing:-.01em}
  .fact-card{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);padding:8px 24px}
  .fact{display:flex;justify-content:space-between;gap:18px;padding:17px 0;border-bottom:1px dashed var(--line)}
  .fact:last-child{border-bottom:0}
  .fact dt{font-family:"IBM Plex Mono",monospace;font-size:11.5px;font-weight:600;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);padding-top:3px;flex:none}
  .fact dd{margin:0;font-weight:700;text-align:right;font-size:15.5px}
  dl{margin:0}

  /* Skills */
  .skills-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
  @media (max-width:900px){.skills-grid{grid-template-columns:1fr}}
  .skill-card{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);padding:26px;transition:border-color .2s ease,transform .2s ease}
  .skill-card:hover{border-color:var(--teal);transform:translateY(-3px)}
  .skill-ico{width:48px;height:48px;border-radius:14px;display:grid;place-items:center;background:var(--teal-soft);color:var(--teal);margin-bottom:18px}
  .skill-card:nth-child(2) .skill-ico{background:var(--amber-soft);color:#b97a06}
  @media (prefers-color-scheme: dark){.skill-card:nth-child(2) .skill-ico{color:var(--amber)}}
  .skill-card h3{margin:0 0 6px;font-size:20px;font-weight:800;letter-spacing:-.01em}
  .skill-card p{margin:0 0 18px;color:var(--muted);font-size:15px}
  .tag-list{display:flex;flex-wrap:wrap;gap:8px;list-style:none;margin:0;padding:0}
  .tag{font-weight:600;font-size:14px;background:var(--surface-2);border:1px solid var(--line);padding:7px 13px;border-radius:999px}
  .also{margin-top:18px;display:flex;flex-wrap:wrap;align-items:center;gap:10px;color:var(--muted);font-size:15px}
  .also .tag{background:transparent;border-style:dashed}

  /* Projects */
  .project{
    display:grid;grid-template-columns:88px 1fr auto;gap:26px;align-items:start;
    background:var(--surface);border:1px solid var(--line);border-radius:24px;
    padding:32px;margin-bottom:18px;transition:border-color .2s ease,transform .2s ease;
  }
  .project:hover{border-color:var(--teal);transform:translateY(-3px)}
  @media (max-width:680px){.project{grid-template-columns:1fr;gap:14px;padding:24px}}
  .proj-no{font-family:"IBM Plex Mono",monospace;font-size:15px;font-weight:600;color:var(--teal);background:var(--teal-soft);border-radius:12px;padding:10px 0;text-align:center;width:64px}
  .project h3{margin:2px 0 10px;font-size:clamp(21px,3vw,27px);font-weight:800;letter-spacing:-.015em;line-height:1.25}
  .project p{margin:0 0 18px;color:var(--ink-2);font-size:16.5px;max-width:62ch}
  .proj-tag{font-family:"IBM Plex Mono",monospace;font-size:11.5px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;color:#b97a06;background:var(--amber-soft);padding:7px 12px;border-radius:999px;white-space:nowrap}
  @media (prefers-color-scheme: dark){.proj-tag{color:var(--amber)}}

  /* Education */
  .edu-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}
  @media (max-width:800px){.edu-grid{grid-template-columns:1fr}}
  .edu{background:var(--navy);color:var(--on-dark);border-radius:24px;padding:32px;position:relative;overflow:hidden}
  .edu.alt{background:var(--surface);color:var(--ink);border:1px solid var(--line)}
  .edu .years{font-family:"IBM Plex Mono",monospace;font-size:13px;font-weight:600;letter-spacing:.12em;color:var(--amber)}
  .edu.alt .years{color:var(--teal)}
  .edu h3{margin:14px 0 6px;font-size:24px;font-weight:800;letter-spacing:-.015em;line-height:1.3}
  .edu .school{margin:0;font-size:16.5px;opacity:.85}
  .edu .score{margin-top:26px;display:flex;align-items:baseline;gap:10px}
  .edu .score b{font-size:42px;font-weight:900;letter-spacing:-.02em;line-height:1}
  .edu .score span{font-family:"IBM Plex Mono",monospace;font-size:12px;letter-spacing:.12em;text-transform:uppercase;opacity:.75}

  /* Certificates */
  .cert-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}
  @media (max-width:800px){.cert-grid{grid-template-columns:1fr}}
  .cert-group{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);padding:26px}
  .cert-group h3{margin:0 0 4px;font-size:18.5px;font-weight:800;display:flex;align-items:center;gap:11px}
  .cert-group h3 .n{margin-left:auto;font-family:"IBM Plex Mono",monospace;font-size:12px;font-weight:600;color:var(--teal);background:var(--teal-soft);border-radius:999px;padding:4px 11px}
  .cert-group ul{list-style:none;margin:14px 0 0;padding:0}
  .cert-group li{display:flex;gap:11px;align-items:flex-start;padding:11px 0;border-top:1px dashed var(--line);font-size:15.5px;font-weight:600;color:var(--ink-2)}
  .cert-group li svg{flex:none;margin-top:3px;color:var(--teal)}

  /* Contact */
  .contact{padding-bottom:84px}
  .contact-card{
    background:var(--navy);color:var(--on-dark);border-radius:30px;
    padding:clamp(32px,6vw,64px);position:relative;overflow:hidden;
  }
  .contact-card::after{
    content:"";position:absolute;width:520px;height:520px;border-radius:50%;
    background:radial-gradient(circle,rgba(14,165,143,.4),transparent 65%);
    right:-180px;top:-220px;pointer-events:none;
  }
  .contact-card h2{color:var(--on-dark);max-width:16ch;position:relative;z-index:1}
  .contact-card h2 em{font-style:normal;color:var(--amber)}
  .contact-card>p{position:relative;z-index:1;color:#c4d8de;font-size:17.5px;max-width:54ch;margin:18px 0 0}
  .contact-rows{position:relative;z-index:1;display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:38px}
  @media (max-width:860px){.contact-rows{grid-template-columns:1fr}}
  .contact-row{
    display:block;text-decoration:none;background:rgba(255,255,255,.06);
    border:1px solid rgba(255,255,255,.16);border-radius:18px;padding:20px 22px;min-height:44px;
    transition:background .2s ease,border-color .2s ease;text-align:left;width:100%;color:var(--on-dark);
  }
  a.contact-row:hover,button.contact-row:hover{background:rgba(255,255,255,.11);border-color:rgba(255,255,255,.35)}
  .contact-row .k{font-family:"IBM Plex Mono",monospace;font-size:11px;font-weight:600;letter-spacing:.14em;text-transform:uppercase;color:var(--amber);display:flex;align-items:center;gap:8px}
  .contact-row .v{display:block;margin-top:8px;font-size:16.5px;font-weight:700;word-break:break-all;line-height:1.4}
  .contact-row .hint{display:block;margin-top:4px;font-size:13px;color:#9db8c1;font-weight:500}
  footer{border-top:1px solid var(--line);padding:26px 0 calc(26px + max(env(safe-area-inset-bottom,0px),var(--bottom-padding,0px)))}
  .foot{display:flex;flex-wrap:wrap;gap:10px 28px;justify-content:space-between;color:var(--muted);font-size:14px}
  .foot a{font-weight:600;text-decoration:none;padding:6px 0}
  .foot a:hover{color:var(--teal)}
</style>
</head>
<body>

<header class="nav">
  <div class="wrap nav-in">
    <a class="brand" href="#top" aria-label="Praveen S — back to top">
      <span class="monogram">P<b>S</b></span>
      <span>Praveen S<small>Data · Marketing · AI/ML</small></span>
    </a>
    <nav class="nav-links" aria-label="Sections">
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#education">Education</a>
      <a href="#certificates">Certificates</a>
    </nav>
    <a class="nav-cta" href="#contact">Contact</a>
  </div>
</header>

<main id="top">
  <!-- HERO -->
  <div class="hero">
    <div class="wrap hero-grid">
      <div>
        <span class="status"><span class="dot" aria-hidden="true"></span> Salem, Tamil Nadu</span>
        <h1>Praveen <span class="surname">S</span></h1>
        <p class="role">Data Analyst and Digital Marketing</p>
        <p class="lede">I bridge <strong>data science and marketing</strong> — using Python, SQL and statistical modelling to spot market trends, predict customer behaviour, and turn AI/ML-driven campaigns into measurable ROI.</p>
        <div class="hero-actions">
          <a class="btn btn-primary" href="mailto:praveensslc2004@gmail.com">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="m22 7-10 6L2 7"/></svg>
            Email me
          </a>
          <a class="btn btn-ghost" href="#projects">View projects
            <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 5v14M5 12l7 7 7-7"/></svg>
          </a>
        </div>
        <div class="hero-meta">
          <span><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22 10 12 5 2 10l10 5 10-5z"/><path d="M6 12.5V16c0 1.7 2.7 3 6 3s6-1.3 6-3v-3.5"/></svg> B.E. CSE (AI &amp; ML)</span>
          <span><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 10c0 6-8 12-8 12S4 16 4 10a8 8 0 1 1 16 0z"/><circle cx="12" cy="10" r="3"/></svg> Sona College of Technology</span>
        </div>
      </div>

      <div class="dash" aria-label="What Praveen works with">
        <div class="dash-head">
          <span class="dash-title">Data → Decisions</span>
          <span class="dash-badge">AI/ML-driven</span>
        </div>
        <p class="dash-big">Campaigns guided by data,<br>not guesswork.</p>
        <p class="dash-sub">Consumer engagement, trend analysis and automation — in one workflow.</p>
        <div class="chart" aria-hidden="true">
          <div class="bars"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
          <div class="chart-line">
            <svg viewBox="0 0 400 54" preserveAspectRatio="none" role="presentation">
              <polyline points="0,44 57,36 114,40 171,26 228,30 285,16 342,20 400,6" fill="none" stroke="var(--amber)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
              <circle cx="400" cy="6" r="4.5" fill="var(--amber)"/>
            </svg>
          </div>
        </div>
        <div class="dash-chips">
          <span class="chip hot">Python</span>
          <span class="chip">SQL</span>
          <span class="chip">Power BI</span>
          <span class="chip">Machine Learning</span>
          <span class="chip">Statistical Modelling</span>
        </div>
      </div>
    </div>
  </div>

  <div class="ticker" aria-hidden="true">
    <div class="ticker-track" id="tickerTrack">
      <span>Data Analytics</span><em>◆</em><span>Digital Marketing</span><em>◆</em><span>Python</span><em>◆</em><span>SQL</span><em>◆</em><span>Power BI</span><em>◆</em><span>Machine Learning</span><em>◆</em><span>Cloud Computing</span><em>◆</em><span>Statistical Modelling</span><em>◆</em>
    </div>
  </div>

  <!-- ABOUT -->
  <section id="about">
    <div class="wrap">
      <div class="sec-head reveal">
        <span class="sec-no">01</span>
        <h2>About</h2>
      </div>
      <div class="about-grid">
        <div class="about-text reveal">
          <p class="big">Results-oriented Data Analyst and Digital Marketing Specialist, specialising in AI/ML-driven campaign optimisation and consumer engagement.</p>
          <p>Skilled in <strong>Python, SQL and advanced statistical modelling</strong> to identify market trends and predict customer behaviour. My focus is bridging data science and marketing to drive measurable ROI through automation and intelligent solutions.</p>
          <p>I'm currently completing a <strong>B.E. in Computer Science &amp; Engineering (Artificial Intelligence &amp; Machine Learning)</strong> at Sona College of Technology, Salem — building on a diploma in Textile Technology from Thiagarajar Polytechnic College.</p>
        </div>
        <div class="fact-card reveal">
          <dl>
            <div class="fact"><dt>Based in</dt><dd>Salem, Tamil Nadu</dd></div>
            <div class="fact"><dt>Focus</dt><dd>Data Analytics · Digital Marketing</dd></div>
            <div class="fact"><dt>Studying</dt><dd>B.E. CSE (AI &amp; ML), 2023–2026</dd></div>
            <div class="fact"><dt>Interests</dt><dd>Digital Marketing · Cloud Computing<br>Data Analytics · Power BI</dd></div>
          </dl>
        </div>
      </div>
    </div>
  </section>

  <!-- SKILLS -->
  <section id="skills">
    <div class="wrap">
      <div class="sec-head reveal">
        <span class="sec-no">02</span>
        <h2>Skills</h2>
        <p>The toolkit behind the analysis — from raw data to campaign decisions.</p>
      </div>
      <div class="skills-grid">
        <article class="skill-card reveal">
          <div class="skill-ico" aria-hidden="true">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M4 20V10M10 20V4M16 20v-8M22 20H2"/></svg>
          </div>
          <h3>Data &amp; Analytics</h3>
          <p>Finding the signal in the numbers — trends, behaviour, and what to do next.</p>
          <ul class="tag-list">
            <li class="tag">Data Analytics</li>
            <li class="tag">Python</li>
            <li class="tag">SQL</li>
            <li class="tag">Power BI</li>
            <li class="tag">Statistical Modelling</li>
          </ul>
        </article>
        <article class="skill-card reveal">
          <div class="skill-ico" aria-hidden="true">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m3 17 6-6 4 4 8-8"/><path d="M14 7h7v7"/></svg>
          </div>
          <h3>Digital Marketing</h3>
          <p>AI/ML-driven campaign optimisation built around consumer engagement.</p>
          <ul class="tag-list">
            <li class="tag">Digital Marketing</li>
            <li class="tag">Campaign Optimisation</li>
            <li class="tag">Consumer Engagement</li>
            <li class="tag">Market Trend Analysis</li>
          </ul>
        </article>
        <article class="skill-card reveal">
          <div class="skill-ico" aria-hidden="true">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="7" y="7" width="10" height="10" rx="2"/><path d="M12 2v3M12 19v3M2 12h3M19 12h3M5 5l2 2M17 17l2 2M19 5l-2 2M7 17l-2 2"/></svg>
          </div>
          <h3>AI &amp; Cloud</h3>
          <p>Machine learning and cloud tools that automate the intelligent parts.</p>
          <ul class="tag-list">
            <li class="tag">Machine Learning</li>
            <li class="tag">Cloud Computing</li>
            <li class="tag">Automation</li>
          </ul>
        </article>
      </div>
      <p class="also reveal">Also on the resume: <span class="tag">Trading (Forex)</span></p>
    </div>
  </section>

  <!-- PROJECTS -->
  <section id="projects">
    <div class="wrap">
      <div class="sec-head reveal">
        <span class="sec-no">03</span>
        <h2>Projects</h2>
        <p>Systems built, models optimised, and a national hackathon build.</p>
      </div>

      <article class="project reveal">
        <div class="proj-no">01</div>
        <div>
          <h3>Smart India Hackathon 2024 — Women Safety Analytics</h3>
          <p>Hardware and application for Women Safety Analytics — a safety control tracking system built for Smart India Hackathon 2024.</p>
          <ul class="tag-list">
            <li class="tag">Hardware + Application</li>
            <li class="tag">Safety Tracking</li>
            <li class="tag">Analytics</li>
          </ul>
        </div>
        <span class="proj-tag">Hackathon</span>
      </article>

      <article class="project reveal">
        <div class="proj-no">02</div>
        <div>
          <h3>Optimizing Deep Learning Inference with TensorRT on NVIDIA GPUs</h3>
          <p>A project focused on optimising deep learning inference using TensorRT on NVIDIA GPUs.</p>
          <ul class="tag-list">
            <li class="tag">Deep Learning</li>
            <li class="tag">TensorRT</li>
            <li class="tag">NVIDIA GPUs</li>
          </ul>
        </div>
        <span class="proj-tag">AI / ML</span>
      </article>

      <article class="project reveal">
        <div class="proj-no">03</div>
        <div>
          <h3>Library Management System</h3>
          <p>Helps manage books, journals and digital media — automating cataloging, issuing, returning and record-keeping.</p>
          <ul class="tag-list">
            <li class="tag">Cataloging</li>
            <li class="tag">Issuing &amp; Returns</li>
            <li class="tag">Record-Keeping</li>
          </ul>
        </div>
        <span class="proj-tag">Software</span>
      </article>
    </div>
  </section>

  <!-- EDUCATION -->
  <section id="education">
    <div class="wrap">
      <div class="sec-head reveal">
        <span class="sec-no">04</span>
        <h2>Education</h2>
      </div>
      <div class="edu-grid">
        <article class="edu reveal">
          <span class="years">2023 — 2026</span>
          <h3>B.E. Computer Science &amp; Engineering<br>(Artificial Intelligence &amp; Machine Learning)</h3>
          <p class="school">Sona College of Technology, Salem</p>
          <div class="score"><b>7.2</b><span>CGPA</span></div>
        </article>
        <article class="edu alt reveal">
          <span class="years">2020 — 2023</span>
          <h3>Diploma in Textile Technology</h3>
          <p class="school">Thiagarajar Polytechnic College, Salem</p>
          <div class="score"><b>90.2%</b><span>Score</span></div>
        </article>
      </div>
    </div>
  </section>

  <!-- CERTIFICATES -->
  <section id="certificates">
    <div class="wrap">
      <div class="sec-head reveal">
        <span class="sec-no">05</span>
        <h2>Certificates</h2>
        <p>Coursework across AI, cloud, security and design.</p>
      </div>
      <div class="cert-grid">
        <article class="cert-group reveal">
          <h3>Infosys Springboard <span class="n">4 courses</span></h3>
          <ul>
            <li><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>AI-first Software Engineering</li>
            <li><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>Prompt Engineering</li>
            <li><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>Machine Learning API on Google Cloud</li>
            <li><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>Full Stack (React, Node.js)</li>
          </ul>
        </article>
        <article class="cert-group reveal">
          <h3>VOIS — Vodafone Intelligent Solutions <span class="n">2 courses</span></h3>
          <ul>
            <li><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>Phishing Attacks</li>
            <li><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>ML for Text Mining</li>
          </ul>
        </article>
        <article class="cert-group reveal">
          <h3>NPTEL <span class="n">1 course</span></h3>
          <ul>
            <li><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>Design and Implementation of Human-Computer Interfaces</li>
          </ul>
        </article>
        <article class="cert-group reveal">
          <h3>Adobe <span class="n">1 course</span></h3>
          <ul>
            <li><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>Adobe Photoshop</li>
          </ul>
        </article>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact" class="contact">
    <div class="wrap">
      <div class="contact-card reveal">
        <h2>Let's turn data into <em>decisions.</em></h2>
        <p>Open to conversations about data analytics, digital marketing, and AI/ML-driven growth. The fastest way to reach me is email.</p>
        <div class="contact-rows">
          <a class="contact-row" href="mailto:praveensslc2004@gmail.com">
            <span class="k"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="m22 7-10 6L2 7"/></svg>Email</span>
            <span class="v">praveensslc2004@gmail.com</span>
            <span class="hint">Tap to write to me</span>
          </a>
          <a class="contact-row" href="tel:+919025885509">
            <span class="k"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22 16.9v3a2 2 0 0 1-2.2 2 19.8 19.8 0 0 1-8.6-3.1 19.5 19.5 0 0 1-6-6A19.8 19.8 0 0 1 2.1 4.2 2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7c.13.96.36 1.9.7 2.8a2 2 0 0 1-.45 2.1L8.1 9.9a16 16 0 0 0 6 6l1.3-1.3a2 2 0 0 1 2.1-.45c.9.34 1.84.57 2.8.7A2 2 0 0 1 22 16.9z"/></svg>Phone</span>
            <span class="v">+91 90258 85509</span>
            <span class="hint">Tap to call</span>
          </a>
          <div class="contact-row">
            <span class="k"><svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M20.45 20.45h-3.55v-5.57c0-1.33-.03-3.04-1.85-3.04-1.86 0-2.14 1.45-2.14 2.94v5.67H9.35V9h3.41v1.56h.05c.47-.9 1.63-1.85 3.36-1.85 3.6 0 4.27 2.37 4.27 5.46v6.28zM5.34 7.43a2.06 2.06 0 1 1 0-4.12 2.06 2.06 0 0 1 0 4.12zM7.12 20.45H3.56V9h3.56v11.45z"/></svg>LinkedIn</span>
            <span class="v">praveen-s-senthil</span>
            <span class="hint">Search this handle on LinkedIn</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</main>

<footer>
  <div class="wrap foot">
    <span><strong style="color:var(--ink)">Praveen S</strong> · Data Analyst and Digital Marketing · Salem, Tamil Nadu</span>
    <a href="#top">Back to top ↑</a>
  </div>
</footer>

<script>
  // Duplicate ticker content once so the loop is seamless.
  var track = document.getElementById('tickerTrack');
  track.innerHTML += track.innerHTML;

  // Sections render visible immediately; no scroll-gated reveal.
</script>
</body>
</html>
