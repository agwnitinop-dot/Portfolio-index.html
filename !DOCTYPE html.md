<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Anime Namaste – Social Media Portfolio</title>  
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@300;400;500;600&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">  
<style>  
  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }  
  
  :root {  
    --bg: #080810;  
    --surface: #0f0f1a;  
    --card: #13131f;  
    --border: rgba(120,80,255,0.15);  
    --purple: #7c3aed;  
    --violet: #a855f7;  
    --blue: #3b82f6;  
    --cyan: #06b6d4;  
    --gold: #f59e0b;  
    --text: #f0eeff;  
    --muted: #7c7a9a;  
  }  
  
  html { scroll-behavior: smooth; }  
  
  body {  
    background: var(--bg);  
    color: var(--text);  
    font-family: 'DM Sans', sans-serif;  
    min-height: 100vh;  
    overflow-x: hidden;  
  }  
  
  /* ── Noise texture overlay ── */  
  body::before {  
    content: '';  
    position: fixed;  
    inset: 0;  
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");  
    pointer-events: none;  
    z-index: 0;  
  }  
  
  /* ── Glowing orbs ── */  
  .orb {  
    position: fixed;  
    border-radius: 50%;  
    filter: blur(120px);  
    pointer-events: none;  
    z-index: 0;  
  }  
  .orb-1 { width: 600px; height: 600px; background: rgba(124,58,237,0.12); top: -200px; right: -100px; }  
  .orb-2 { width: 500px; height: 500px; background: rgba(59,130,246,0.08); bottom: 10%; left: -150px; }  
  .orb-3 { width: 300px; height: 300px; background: rgba(6,182,212,0.06); top: 40%; right: 20%; }  
  
  /* ── Layout ── */  
  .container { max-width: 960px; margin: 0 auto; padding: 0 24px; position: relative; z-index: 1; }  
  
  /* ── Hero ── */  
  .hero {  
    padding: 80px 0 60px;  
    display: grid;  
    grid-template-columns: 1fr auto;  
    gap: 40px;  
    align-items: center;  
    border-bottom: 1px solid var(--border);  
  }  
  
  .hero-badge {  
    display: inline-flex;  
    align-items: center;  
    gap: 8px;  
    background: rgba(124,58,237,0.12);  
    border: 1px solid rgba(124,58,237,0.3);  
    border-radius: 100px;  
    padding: 6px 14px;  
    font-family: 'Space Mono', monospace;  
    font-size: 11px;  
    color: var(--violet);  
    letter-spacing: 0.08em;  
    text-transform: uppercase;  
    margin-bottom: 20px;  
  }  
  .hero-badge .dot { width: 6px; height: 6px; background: var(--violet); border-radius: 50%; animation: pulse 2s infinite; }  
  
  .hero-name {  
    font-family: 'Bebas Neue', sans-serif;  
    font-size: clamp(52px, 8vw, 88px);  
    line-height: 0.95;  
    letter-spacing: 0.02em;  
    background: linear-gradient(135deg, #fff 30%, var(--violet) 70%, var(--cyan) 100%);  
    -webkit-background-clip: text;  
    -webkit-text-fill-color: transparent;  
    background-clip: text;  
    margin-bottom: 16px;  
  }  
  
  .hero-title {  
    font-size: 15px;  
    color: var(--muted);  
    font-weight: 400;  
    letter-spacing: 0.03em;  
    margin-bottom: 28px;  
    line-height: 1.6;  
  }  
  .hero-title strong { color: var(--text); font-weight: 500; }  
  
  .hero-tags { display: flex; flex-wrap: wrap; gap: 8px; }  
  .tag {  
    padding: 5px 12px;  
    border-radius: 6px;  
    font-size: 12px;  
    font-weight: 500;  
    font-family: 'Space Mono', monospace;  
  }  
  .tag-purple { background: rgba(168,85,247,0.12); color: var(--violet); border: 1px solid rgba(168,85,247,0.2); }  
  .tag-blue   { background: rgba(59,130,246,0.1);  color: #93c5fd;        border: 1px solid rgba(59,130,246,0.2); }  
  .tag-cyan   { background: rgba(6,182,212,0.1);   color: #67e8f9;        border: 1px solid rgba(6,182,212,0.2); }  
  .tag-gold   { background: rgba(245,158,11,0.1);  color: #fcd34d;        border: 1px solid rgba(245,158,11,0.2); }  
  
  .hero-visual {  
    display: flex;  
    flex-direction: column;  
    align-items: center;  
    gap: 10px;  
  }  
  
  .avatar-ring {  
    width: 120px;  
    height: 120px;  
    border-radius: 50%;  
    background: linear-gradient(135deg, var(--purple), var(--cyan));  
    padding: 3px;  
    position: relative;  
  }  
  .avatar-inner {  
    width: 100%;  
    height: 100%;  
    border-radius: 50%;  
    background: var(--bg);  
    display: flex;  
    align-items: center;  
    justify-content: center;  
    font-size: 42px;  
  }  
  .exp-badge {  
    background: linear-gradient(135deg, var(--purple), var(--violet));  
    border-radius: 8px;  
    padding: 8px 16px;  
    text-align: center;  
    font-family: 'Space Mono', monospace;  
  }  
  .exp-badge .num { font-size: 22px; font-weight: 700; color: #fff; }  
  .exp-badge .lbl { font-size: 9px; color: rgba(255,255,255,0.6); text-transform: uppercase; letter-spacing: 0.1em; }  
  
  /* ── Section ── */  
  section { padding: 64px 0; border-bottom: 1px solid var(--border); }  
  .section-label {  
    font-family: 'Space Mono', monospace;  
    font-size: 11px;  
    color: var(--violet);  
    text-transform: uppercase;  
    letter-spacing: 0.15em;  
    margin-bottom: 8px;  
  }  
  .section-title {  
    font-family: 'Bebas Neue', sans-serif;  
    font-size: clamp(32px, 5vw, 48px);  
    letter-spacing: 0.03em;  
    margin-bottom: 40px;  
    color: var(--text);  
  }  
  
  /* ── Stats grid ── */  
  .stats-grid {  
    display: grid;  
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));  
    gap: 16px;  
    margin-bottom: 40px;  
  }  
  
  .stat-card {  
    background: var(--card);  
    border: 1px solid var(--border);  
    border-radius: 16px;  
    padding: 28px 24px;  
    position: relative;  
    overflow: hidden;  
    transition: transform 0.2s, border-color 0.2s;  
  }  
  .stat-card:hover { transform: translateY(-3px); border-color: rgba(168,85,247,0.4); }  
  
  .stat-card::before {  
    content: '';  
    position: absolute;  
    top: 0; left: 0; right: 0;  
    height: 2px;  
    border-radius: 2px 2px 0 0;  
  }  
  .stat-card.purple::before { background: linear-gradient(90deg, var(--purple), var(--violet)); }  
  .stat-card.blue::before   { background: linear-gradient(90deg, var(--blue), var(--cyan)); }  
  .stat-card.gold::before   { background: linear-gradient(90deg, var(--gold), #fb923c); }  
  .stat-card.cyan::before   { background: linear-gradient(90deg, var(--cyan), var(--blue)); }  
  
  .stat-platform {  
    font-size: 11px;  
    font-family: 'Space Mono', monospace;  
    color: var(--muted);  
    text-transform: uppercase;  
    letter-spacing: 0.1em;  
    margin-bottom: 10px;  
    display: flex;  
    align-items: center;  
    gap: 6px;  
  }  
  .stat-platform .icon { font-size: 14px; }  
  
  .stat-number {  
    font-family: 'Bebas Neue', sans-serif;  
    font-size: 44px;  
    line-height: 1;  
    margin-bottom: 4px;  
    letter-spacing: 0.02em;  
  }  
  .stat-card.purple .stat-number { color: var(--violet); }  
  .stat-card.blue   .stat-number { color: #93c5fd; }  
  .stat-card.gold   .stat-number { color: var(--gold); }  
  .stat-card.cyan   .stat-number { color: #67e8f9; }  
  
  .stat-label { font-size: 13px; color: var(--muted); font-weight: 400; }  
  .stat-note  { font-size: 11px; color: rgba(124,122,154,0.7); margin-top: 6px; font-style: italic; }  
  
  /* ── Platform cards ── */  
  .platform-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }  
  
  .platform-card {  
    background: var(--card);  
    border: 1px solid var(--border);  
    border-radius: 20px;  
    padding: 32px;  
    transition: transform 0.2s, border-color 0.2s;  
  }  
  .platform-card:hover { transform: translateY(-4px); border-color: rgba(168,85,247,0.35); }  
  
  .platform-header { display: flex; align-items: center; gap: 14px; margin-bottom: 24px; }  
  .platform-logo {  
    width: 48px; height: 48px; border-radius: 12px;  
    display: flex; align-items: center; justify-content: center;  
    font-size: 22px;  
  }  
  .ig-logo { background: linear-gradient(135deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888); }  
  .yt-logo { background: #ff0000; }  
  
  .platform-name { font-family: 'Bebas Neue', sans-serif; font-size: 26px; letter-spacing: 0.05em; }  
  .platform-handle { font-size: 12px; color: var(--muted); font-family: 'Space Mono', monospace; }  
  
  .platform-stats { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }  
  .pstat { background: var(--surface); border-radius: 10px; padding: 12px 14px; }  
  .pstat-num { font-family: 'Bebas Neue', sans-serif; font-size: 24px; color: var(--text); }  
  .pstat-lbl { font-size: 11px; color: var(--muted); margin-top: 2px; }  
  
  /* ── Skills ── */  
  .skills-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 16px; }  
  
  .skill-card {  
    background: var(--card);  
    border: 1px solid var(--border);  
    border-radius: 16px;  
    padding: 24px;  
    transition: transform 0.2s;  
  }  
  .skill-card:hover { transform: translateY(-3px); }  
  
  .skill-icon { font-size: 28px; margin-bottom: 12px; }  
  .skill-name { font-weight: 600; font-size: 15px; margin-bottom: 6px; color: var(--text); }  
  .skill-desc { font-size: 13px; color: var(--muted); line-height: 1.6; }  
  
  .skill-bar { height: 3px; background: rgba(255,255,255,0.06); border-radius: 3px; margin-top: 14px; overflow: hidden; }  
  .skill-fill { height: 100%; border-radius: 3px; background: linear-gradient(90deg, var(--purple), var(--cyan)); }  
  
  /* ── Highlight box ── */  
  .highlight-box {  
    background: linear-gradient(135deg, rgba(124,58,237,0.08), rgba(6,182,212,0.05));  
    border: 1px solid rgba(124,58,237,0.25);  
    border-radius: 20px;  
    padding: 40px;  
    text-align: center;  
    position: relative;  
    overflow: hidden;  
  }  
  .highlight-box::before {  
    content: '';  
    position: absolute;  
    top: -50%; left: -50%;  
    width: 200%; height: 200%;  
    background: radial-gradient(circle, rgba(124,58,237,0.04) 0%, transparent 60%);  
  }  
  .highlight-num {  
    font-family: 'Bebas Neue', sans-serif;  
    font-size: 80px;  
    line-height: 1;  
    background: linear-gradient(135deg, var(--violet), var(--cyan));  
    -webkit-background-clip: text;  
    -webkit-text-fill-color: transparent;  
    background-clip: text;  
  }  
  .highlight-label { font-size: 16px; color: var(--muted); margin-top: 8px; }  
  .highlight-sub { font-size: 13px; color: rgba(124,122,154,0.6); margin-top: 6px; }  
  
  /* ── Why hire ── */  
  .why-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 16px; }  
  .why-card {  
    background: var(--card);  
    border: 1px solid var(--border);  
    border-radius: 16px;  
    padding: 24px;  
    display: flex;  
    flex-direction: column;  
    gap: 10px;  
  }  
  .why-icon { font-size: 24px; }  
  .why-title { font-weight: 600; font-size: 14px; color: var(--text); }  
  .why-text { font-size: 13px; color: var(--muted); line-height: 1.6; }  
  
  /* ── CTA ── */  
  .cta-section { padding: 80px 0; text-align: center; border-bottom: none; }  
  .cta-title {  
    font-family: 'Bebas Neue', sans-serif;  
    font-size: clamp(40px, 6vw, 64px);  
    letter-spacing: 0.03em;  
    margin-bottom: 16px;  
    background: linear-gradient(135deg, #fff, var(--violet));  
    -webkit-background-clip: text;  
    -webkit-text-fill-color: transparent;  
    background-clip: text;  
  }  
  .cta-sub { font-size: 15px; color: var(--muted); margin-bottom: 36px; }  
  
  .cta-buttons { display: flex; gap: 14px; justify-content: center; flex-wrap: wrap; }  
  .btn-primary {  
    background: linear-gradient(135deg, var(--purple), var(--violet));  
    color: #fff;  
    border: none;  
    padding: 14px 32px;  
    border-radius: 10px;  
    font-size: 14px;  
    font-weight: 600;  
    cursor: pointer;  
    font-family: 'DM Sans', sans-serif;  
    text-decoration: none;  
    display: inline-block;  
    transition: opacity 0.2s, transform 0.2s;  
  }  
  .btn-primary:hover { opacity: 0.85; transform: translateY(-2px); }  
  
  .btn-secondary {  
    background: transparent;  
    color: var(--text);  
    border: 1px solid var(--border);  
    padding: 14px 32px;  
    border-radius: 10px;  
    font-size: 14px;  
    font-weight: 500;  
    cursor: pointer;  
    font-family: 'DM Sans', sans-serif;  
    text-decoration: none;  
    display: inline-block;  
    transition: border-color 0.2s, transform 0.2s;  
  }  
  .btn-secondary:hover { border-color: rgba(168,85,247,0.5); transform: translateY(-2px); }  
  
  /* ── Divider ── */  
  .divider { display: flex; align-items: center; gap: 16px; margin: 40px 0; }  
  .divider-line { flex: 1; height: 1px; background: var(--border); }  
  .divider-text { font-family: 'Space Mono', monospace; font-size: 11px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.1em; }  
  
  /* ── Footer ── */  
  footer {  
    border-top: 1px solid var(--border);  
    padding: 32px 0;  
    text-align: center;  
    font-size: 12px;  
    color: var(--muted);  
    position: relative;  
    z-index: 1;  
  }  
  
  /* ── Animations ── */  
  @keyframes pulse { 0%,100%{ opacity:1; } 50%{ opacity:0.4; } }  
  @keyframes fadeUp { from{ opacity:0; transform:translateY(20px); } to{ opacity:1; transform:translateY(0); } }  
  .hero { animation: fadeUp 0.8s ease both; }  
  
  /* ── Responsive ── */  
  @media(max-width: 640px) {  
    .hero { grid-template-columns: 1fr; }  
    .hero-visual { flex-direction: row; justify-content: flex-start; }  
    .platform-grid { grid-template-columns: 1fr; }  
    .stats-grid { grid-template-columns: 1fr 1fr; }  
  }  
</style>  
</head>  
<body>  
  
<div class="orb orb-1"></div>  
<div class="orb orb-2"></div>  
<div class="orb orb-3"></div>  
  
<div class="container">  
  
  <!-- ── HERO ── -->  
  <div class="hero">  
    <div>  
      <div class="hero-badge"><span class="dot"></span> Available for Freelance Work</div>  
      <h1 class="hero-name">Nitin<br>Kumar</h1>  
      <p class="hero-title">  
        <strong>Short-Form Content Creator & Video Editor</strong><br>  
        Specializing in anime edits, viral reels, and scroll-stopping short-form content.<br>  
        2–3 years building audiences from zero across Instagram & YouTube. Based in <strong>Delhi, India</strong>.  
      </p>  
      <div class="hero-tags">  
        <span class="tag tag-purple">Reels Editing</span>  
        <span class="tag tag-blue">Content Strategy</span>  
        <span class="tag tag-cyan">YouTube Shorts</span>  
        <span class="tag tag-gold">Viral Growth</span>  
      </div>  
    </div>  
    <div class="hero-visual">  
      <div class="avatar-ring">  
        <div class="avatar-inner">⚡</div>  
      </div>  
      <div class="exp-badge">  
        <div class="num">2–3</div>  
        <div class="lbl">Yrs Experience</div>  
      </div>  
    </div>  
  </div>  
  
  <!-- ── KEY STATS ── -->  
  <section>  
    <div class="section-label">By The Numbers</div>  
    <div class="section-title">Results That Speak</div>  
  
    <div class="stats-grid">  
      <div class="stat-card purple">  
        <div class="stat-platform"><span class="icon">📸</span> Instagram</div>  
        <div class="stat-number">24.7K</div>  
        <div class="stat-label">Followers Grown Organically</div>  
      </div>  
      <div class="stat-card gold">  
        <div class="stat-platform"><span class="icon">👁️</span> Instagram</div>  
        <div class="stat-number">1.8M</div>  
        <div class="stat-label">Accounts Reached / Month</div>  
        <div class="stat-note">Peak 30-day period</div>  
      </div>  
      <div class="stat-card blue">  
        <div class="stat-platform"><span class="icon">🎬</span> Single Reel</div>  
        <div class="stat-number">2.2M</div>  
        <div class="stat-label">Views on One Video</div>  
        <div class="stat-note">Organic, no paid promotion</div>  
      </div>  
      <div class="stat-card cyan">  
        <div class="stat-platform"><span class="icon">▶️</span> YouTube</div>  
        <div class="stat-number">1.69K</div>  
        <div class="stat-label">Subscribers • 96 Videos</div>  
        <div class="stat-note">Shorts up to 15K views each</div>  
      </div>  
    </div>  
  
    <div class="highlight-box">  
      <div class="highlight-num">850+</div>  
      <div class="highlight-label">Total Posts & Videos Published</div>  
      <div class="highlight-sub">755 Instagram posts · 96 YouTube videos · Multiple viral hits across both platforms</div>  
    </div>  
  </section>  
  
  <!-- ── PLATFORMS ── -->  
  <section>  
    <div class="section-label">Track Record</div>  
    <div class="section-title">Platform Experience</div>  
    <div class="platform-grid">  
  
      <div class="platform-card">  
        <div class="platform-header">  
          <div class="platform-logo ig-logo">📸</div>  
          <div>  
            <div class="platform-name">Instagram</div>  
            <div class="platform-handle">@chaudharynitin02</div>  
          </div>  
        </div>  
        <div class="platform-stats">  
          <div class="pstat"><div class="pstat-num">24.7K</div><div class="pstat-lbl">Followers</div></div>  
          <div class="pstat"><div class="pstat-num">755</div><div class="pstat-lbl">Posts</div></div>  
          <div class="pstat"><div class="pstat-num">1.8M</div><div class="pstat-lbl">Monthly Reach</div></div>  
          <div class="pstat"><div class="pstat-num">2.2M</div><div class="pstat-lbl">Top Reel Views</div></div>  
        </div>  
      </div>  
  
      <div class="platform-card">  
        <div class="platform-header">  
          <div class="platform-logo yt-logo">▶️</div>  
          <div>  
            <div class="platform-name">YouTube</div>  
            <div class="platform-handle">@Anime_namaste_10a</div>  
          </div>  
        </div>  
        <div class="platform-stats">  
          <div class="pstat"><div class="pstat-num">1.69K</div><div class="pstat-lbl">Subscribers</div></div>  
          <div class="pstat"><div class="pstat-num">96</div><div class="pstat-lbl">Videos</div></div>  
          <div class="pstat"><div class="pstat-num">15K</div><div class="pstat-lbl">Top Short Views</div></div>  
          <div class="pstat"><div class="pstat-num">12K+</div><div class="pstat-lbl">Avg Top Shorts</div></div>  
        </div>  
      </div>  
  
    </div>  
  </section>  
  
  <!-- ── SKILLS ── -->  
  <section>  
    <div class="section-label">What I Bring</div>  
    <div class="section-title">Core Skills</div>  
    <div class="skills-grid">  
  
      <div class="skill-card">  
        <div class="skill-icon">✂️</div>  
        <div class="skill-name">Short-Form Video Editing</div>  
        <div class="skill-desc">Crafting fast-paced, high-retention reels and shorts with smooth cuts, synced music, and motion effects.</div>  
        <div class="skill-bar"><div class="skill-fill" style="width:95%"></div></div>  
      </div>  
  
      <div class="skill-card">  
        <div class="skill-icon">📈</div>  
        <div class="skill-name">Organic Growth Strategy</div>  
        <div class="skill-desc">Grew 0 → 24.7K followers without paid ads using trending audio, hook optimization, and consistent posting.</div>  
        <div class="skill-bar"><div class="skill-fill" style="width:90%"></div></div>  
      </div>  
  
      <div class="skill-card">  
        <div class="skill-icon">🎯</div>  
        <div class="skill-name">Hook & Engagement Design</div>  
        <div class="skill-desc">Designing content openers and text overlays that stop the scroll and drive saves, shares, and comments.</div>  
        <div class="skill-bar"><div class="skill-fill" style="width:88%"></div></div>  
      </div>  
  
      <div class="skill-card">  
        <div class="skill-icon">📅</div>  
        <div class="skill-name">Content Scheduling & Consistency</div>  
        <div class="skill-desc">Proven ability to maintain regular posting cadence across multiple platforms simultaneously.</div>  
        <div class="skill-bar"><div class="skill-fill" style="width:85%"></div></div>  
      </div>  
  
      <div class="skill-card">  
        <div class="skill-icon">🎨</div>  
        <div class="skill-name">Visual Style & Branding</div>  
        <div class="skill-desc">Maintaining a consistent aesthetic — color grading, text fonts, transitions — that makes a brand recognizable.</div>  
        <div class="skill-bar"><div class="skill-fill" style="width:82%"></div></div>  
      </div>  
  
      <div class="skill-card">  
        <div class="skill-icon">💬</div>  
        <div class="skill-name">Community Management</div>  
        <div class="skill-desc">Responding to comments, managing DMs, and building a loyal audience that keeps returning for more.</div>  
        <div class="skill-bar"><div class="skill-fill" style="width:80%"></div></div>  
      </div>  
  
    </div>  
  </section>  
  
  <!-- ── WHY HIRE ── -->  
  <section>  
    <div class="section-label">Why Choose Me</div>  
    <div class="section-title">What Sets Me Apart</div>  
    <div class="why-grid">  
      <div class="why-card">  
        <div class="why-icon">🚀</div>  
        <div class="why-title">Proven Viral Track Record</div>  
        <div class="why-text">Not theory — actual reels crossing 1M+ and 2M+ views with zero paid spend.</div>  
      </div>  
      <div class="why-card">  
        <div class="why-icon">⚡</div>  
        <div class="why-title">Fast Turnaround</div>  
        <div class="why-text">Consistent output of 755 posts and 96 videos proves I deliver on schedule, every time.</div>  
      </div>  
      <div class="why-card">  
        <div class="why-icon">🎯</div>  
        <div class="why-title">Audience-First Mindset</div>  
        <div class="why-text">Every piece of content is designed to serve the audience first — that's what drives real organic growth.</div>  
      </div>  
      <div class="why-card">  
        <div class="why-icon">📊</div>  
        <div class="why-title">Data-Aware Creator</div>  
        <div class="why-text">I track reach, engagement, and retention to continuously improve content performance.</div>  
      </div>  
    </div>  
  </section>  
  
  <!-- ── SK WEB DEVELOPER ── -->  
  <section>  
    <div class="section-label">Also Available For</div>  
    <div class="section-title">SK Web Developer</div>  
  
    <div class="highlight-box" style="margin-bottom:32px; text-align:left;">  
      <div style="display:flex; align-items:center; gap:16px; margin-bottom:20px; position:relative; z-index:1;">  
        <div style="width:56px;height:56px;border-radius:14px;background:linear-gradient(135deg,#7c3aed,#06b6d4);display:flex;align-items:center;justify-content:center;font-size:26px;flex-shrink:0;">🌐</div>  
        <div>  
          <div style="font-family:'Bebas Neue',sans-serif;font-size:28px;letter-spacing:0.05em;">SK Web Developer</div>  
          <div style="font-size:13px;color:var(--muted);font-family:'Space Mono',monospace;">Delhi NCR / Noida · Remote &amp; On-site</div>  
        </div>  
      </div>  
      <p style="font-size:14px;color:var(--muted);line-height:1.7;position:relative;z-index:1;">Building smart digital solutions for businesses — from modern websites and mobile apps to AI-powered chatbots and digital marketing support. Helping local and global businesses grow their online presence.</p>  
    </div>  
  
    <div class="skills-grid">  
      <div class="skill-card">  
        <div class="skill-icon">💻</div>  
        <div class="skill-name">Website Development</div>  
        <div class="skill-desc">Clean, fast, mobile-friendly websites for businesses, portfolios, clinics, agencies, and more.</div>  
        <div class="skill-bar"><div class="skill-fill" style="width:95%"></div></div>  
      </div>  
      <div class="skill-card">  
        <div class="skill-icon">📱</div>  
        <div class="skill-name">App Development</div>  
        <div class="skill-desc">Cross-platform mobile apps tailored to your business workflow and customer needs.</div>  
        <div class="skill-bar"><div class="skill-fill" style="width:88%"></div></div>  
      </div>  
      <div class="skill-card">  
        <div class="skill-icon">🤖</div>  
        <div class="skill-name">AI Agent &amp; Chatbot Development</div>  
        <div class="skill-desc">Custom AI assistants for WhatsApp, websites, and more — trained on your business data to handle leads 24/7.</div>  
        <div class="skill-bar"><div class="skill-fill" style="width:90%"></div></div>  
      </div>  
      <div class="skill-card">  
        <div class="skill-icon">📣</div>  
        <div class="skill-name">Digital Marketing Support</div>  
        <div class="skill-desc">Social media content, strategy, and campaigns to grow your brand's online reach and generate leads.</div>  
        <div class="skill-bar"><div class="skill-fill" style="width:85%"></div></div>  
      </div>  
    </div>  
  
    <div style="display:flex;flex-wrap:wrap;gap:12px;margin-top:32px;">  
      <a class="btn-primary" href="https://wa.me/919315124537" target="_blank">💬 WhatsApp SK Web Developer</a>  
      <a class="btn-secondary" href="mailto:agwnitinop@gmail.com">📧 agwnitinop@gmail.com</a>  
      <a class="btn-secondary" href="https://www.linkedin.com/in/nitin-kumar-a08ab1319" target="_blank">🔗 LinkedIn Profile</a>  
    </div>  
  </section>  
  
  <!-- ── CTA ── -->  
  <div class="cta-section">  
    <div class="section-label" style="text-align:center">Let's Work Together</div>  
    <div class="cta-title">Ready to Grow<br>Your Brand?</div>  
    <p class="cta-sub">2–3 years of proven growth. Millions of views. Let's bring that energy to your business.</p>  
    <div class="cta-buttons">  
      <a class="btn-primary" href="mailto:agwnitinop@gmail.com">Email Me</a>  
      <a class="btn-primary" style="background:linear-gradient(135deg,#25d366,#128c7e);" href="https://wa.me/919315124537" target="_blank">WhatsApp</a>  
      <a class="btn-secondary" href="https://www.linkedin.com/in/nitin-kumar-a08ab1319" target="_blank">LinkedIn</a>  
    </div>  
  </div>  
  
</div>  
  
<footer>  
  <div class="container">  
    Nitin Kumar · Delhi, India · agwnitinop@gmail.com · +91 93151 24537 · Social Media Content Creator © 2026  
  </div>  
</footer>  
  
</body>  
</html>  
