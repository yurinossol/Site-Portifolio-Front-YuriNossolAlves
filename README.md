<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Yuri Nossol Alves — Frontend Developer</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=JetBrains+Mono:wght@300;400;500&display=swap" rel="stylesheet"/>
<style>
*{margin:0;padding:0;box-sizing:border-box}
:root{
  --bg:#07090f;
  --surface:#0d1017;
  --surface2:#111722;
  --accent:#00d4ff;
  --accent2:#0077bb;
  --text:#dde6f5;
  --muted:#5a6f90;
  --border:#182030;
  --green:#00ffaa;
  --purple:#a78bfa;
}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:'Syne',sans-serif;overflow-x:hidden}
::selection{background:var(--accent);color:#000}
::-webkit-scrollbar{width:3px}
::-webkit-scrollbar-track{background:var(--bg)}
::-webkit-scrollbar-thumb{background:var(--accent2);border-radius:2px}
nav{position:fixed;top:0;width:100%;z-index:100;padding:1.1rem 6%;display:flex;justify-content:space-between;align-items:center;backdrop-filter:blur(20px);background:rgba(7,9,15,0.88);border-bottom:1px solid var(--border)}
.logo{font-family:'JetBrains Mono',monospace;font-size:.9rem;color:var(--accent);letter-spacing:2px}
.logo span{color:var(--muted)}
.nav-links{display:flex;gap:2.5rem;list-style:none}
.nav-links a{color:var(--muted);text-decoration:none;font-size:.78rem;letter-spacing:2px;text-transform:uppercase;transition:color .3s}
.nav-links a:hover{color:var(--accent)}
#hero{min-height:100vh;display:flex;align-items:center;padding:0 6%;position:relative;overflow:hidden}
.bg-grid{position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,.025) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,.025) 1px,transparent 1px);background-size:70px 70px;pointer-events:none}
.glow-orb{position:absolute;width:600px;height:600px;border-radius:50%;background:radial-gradient(circle,rgba(0,212,255,.05),transparent 65%);pointer-events:none;right:-150px;top:50%;transform:translateY(-50%)}
.glow-orb2{position:absolute;width:300px;height:300px;border-radius:50%;background:radial-gradient(circle,rgba(167,139,250,.04),transparent 65%);pointer-events:none;left:5%;bottom:10%}
.hero-grid{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:center;width:100%;max-width:1200px;margin:0 auto}
.htag{font-family:'JetBrains Mono',monospace;font-size:.72rem;color:var(--accent);letter-spacing:3px;text-transform:uppercase;margin-bottom:1.4rem;display:flex;align-items:center;gap:.7rem}
.htag::before{content:'';width:28px;height:1px;background:var(--accent)}
h1{font-size:clamp(3rem,6.5vw,5.8rem);font-weight:800;line-height:1.0;letter-spacing:-3px;margin-bottom:1.6rem}
h1 .line{display:block}
h1 .accent{color:var(--accent)}
.hero-desc{color:var(--muted);font-size:.88rem;line-height:2;max-width:440px;margin-bottom:2.8rem;font-family:'JetBrains Mono',monospace;font-weight:300}
.hero-desc .hl{color:var(--text)}
.btn-group{display:flex;gap:1rem;flex-wrap:wrap}
.btn{display:inline-flex;align-items:center;gap:.5rem;padding:.9rem 2rem;border-radius:3px;text-decoration:none;font-family:'Syne',sans-serif;font-size:.8rem;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;transition:all .25s;cursor:pointer;border:none}
.btn-primary{background:var(--accent);color:#000}
.btn-primary:hover{background:#1ae0ff;transform:translateY(-2px);box-shadow:0 8px 30px rgba(0,212,255,.2)}
.btn-outline{background:transparent;color:var(--accent);border:1px solid rgba(0,212,255,.4)}
.btn-outline:hover{background:rgba(0,212,255,.06);transform:translateY(-2px)}
.ai-badge{display:inline-flex;align-items:center;gap:.5rem;background:rgba(167,139,250,.06);border:1px solid rgba(167,139,250,.15);border-radius:4px;padding:.35rem .85rem;font-family:'JetBrains Mono',monospace;font-size:.68rem;color:var(--purple);letter-spacing:1px;margin-top:1rem}
.ai-dot{width:5px;height:5px;border-radius:50%;background:var(--purple);animation:pulse 2s ease-in-out infinite}
.hero-visual{display:flex;justify-content:center;align-items:center;position:relative}
.orbit-wrapper{width:360px;height:360px;position:relative;display:flex;align-items:center;justify-content:center}
.orbit{position:absolute;border-radius:50%;border:1px solid}
.orbit-1{inset:0;border-color:rgba(0,212,255,.1);animation:spin 25s linear infinite}
.orbit-2{inset:-18px;border-color:rgba(0,212,255,.05);animation:spin 40s linear infinite reverse}
.orbit-3{inset:-38px;border-color:rgba(167,139,250,.04);animation:spin 60s linear infinite}
.orbit-dot{position:absolute;top:50%;left:-5px;width:9px;height:9px;border-radius:50%;background:var(--accent);margin-top:-4.5px;box-shadow:0 0 12px var(--accent)}
.orbit-dot2{position:absolute;bottom:-4px;right:30%;width:6px;height:6px;border-radius:50%;background:var(--purple)}
.avatar-box{width:240px;height:240px;border-radius:50%;background:var(--surface2);border:1px solid var(--border);display:flex;align-items:center;justify-content:center;font-size:4.2rem;font-weight:800;color:var(--accent);letter-spacing:-2px;position:relative;z-index:1}
.status{position:absolute;bottom:-8px;right:30px;background:var(--surface2);border:1px solid var(--border);padding:.45rem 1rem;border-radius:20px;font-family:'JetBrains Mono',monospace;font-size:.68rem;color:var(--muted);display:flex;align-items:center;gap:.5rem;z-index:2}
.dot-pulse{width:6px;height:6px;border-radius:50%;background:var(--green);animation:pulse 2s ease-in-out infinite}
.float-tag{position:absolute;background:var(--surface2);border:1px solid var(--border);padding:.4rem .9rem;border-radius:4px;font-family:'JetBrains Mono',monospace;font-size:.68rem;color:var(--accent);letter-spacing:1px}
.float-1{top:30px;right:-20px;animation:float1 4s ease-in-out infinite}
.float-2{bottom:70px;left:-30px;animation:float2 5s ease-in-out infinite;color:var(--purple)}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.25}}
@keyframes float1{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
@keyframes float2{0%,100%{transform:translateY(0)}50%{transform:translateY(8px)}}
@keyframes fadeUp{from{opacity:0;transform:translateY(28px)}to{opacity:1;transform:translateY(0)}}
.hero-content>*{animation:fadeUp .9s ease both}
.hero-content .htag{animation-delay:.1s}
.hero-content h1{animation-delay:.2s}
.hero-content .hero-desc{animation-delay:.35s}
.hero-content .btn-group{animation-delay:.5s}
.hero-content .ai-badge{animation-delay:.6s}
section{padding:7rem 6%}
.section-inner{max-width:1200px;margin:0 auto}
.section-label{font-family:'JetBrains Mono',monospace;font-size:.68rem;color:var(--accent);letter-spacing:3px;text-transform:uppercase;margin-bottom:.8rem;display:flex;align-items:center;gap:.6rem}
.section-label::before{content:'';width:18px;height:1px;background:var(--accent)}
h2{font-size:clamp(2rem,4vw,3rem);font-weight:800;letter-spacing:-1.5px;margin-bottom:3.5rem;line-height:1.1}
.sep{width:100%;height:1px;background:var(--border);margin-bottom:3.5rem}
#about{background:var(--surface)}
.about-grid{display:grid;grid-template-columns:1.2fr 1fr;gap:5rem;align-items:start}
.about-text p{color:var(--muted);line-height:2;font-family:'JetBrains Mono',monospace;font-size:.86rem;margin-bottom:1.2rem}
.about-text p strong{color:var(--text);font-weight:500}
.stats-row{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-top:2.5rem}
.stat-box{background:var(--bg);border:1px solid var(--border);border-radius:6px;padding:1.2rem 1rem;text-align:center}
.stat-num{font-size:2rem;font-weight:800;color:var(--accent);letter-spacing:-1px}
.stat-label{font-family:'JetBrains Mono',monospace;font-size:.65rem;color:var(--muted);letter-spacing:1.5px;text-transform:uppercase;margin-top:.3rem}
.tags-cloud{display:flex;flex-wrap:wrap;gap:.5rem;margin-top:2rem}
.tag-pill{font-family:'JetBrains Mono',monospace;font-size:.68rem;padding:.3rem .8rem;border:1px solid var(--border);border-radius:3px;color:var(--muted);letter-spacing:1px;transition:all .3s;cursor:default}
.tag-pill:hover{border-color:var(--accent);color:var(--accent)}
.tag-pill.ai-pill{border-color:rgba(167,139,250,.2);color:var(--purple)}
.tag-pill.ai-pill:hover{border-color:var(--purple);color:var(--purple)}
.skills-right{display:flex;flex-direction:column;gap:1.2rem}
.skill-item{display:flex;flex-direction:column;gap:.6rem}
.skill-top{display:flex;justify-content:space-between;align-items:center}
.skill-name{font-size:.82rem;font-weight:600;letter-spacing:.3px;display:flex;align-items:center;gap:.5rem}
.skill-icon{font-size:.68rem;padding:.15rem .5rem;border-radius:3px;background:rgba(0,212,255,.06);border:1px solid rgba(0,212,255,.1);color:var(--accent)}
.skill-pct{font-family:'JetBrains Mono',monospace;font-size:.7rem;color:var(--accent)}
.bar-bg{height:2px;background:var(--border);border-radius:1px}
.bar-fill{height:100%;border-radius:1px;background:linear-gradient(90deg,var(--accent2),var(--accent));width:0;transition:width 1.4s ease}
.bar-fill.purple{background:linear-gradient(90deg,#6d28d9,var(--purple))}
.projects-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(330px,1fr));gap:1.5rem}
.proj-card{background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:2rem;position:relative;overflow:hidden;transition:border-color .3s,transform .3s}
.proj-card:hover{border-color:rgba(0,212,255,.3);transform:translateY(-5px)}
.proj-card::after{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg,transparent,var(--accent),transparent);opacity:0;transition:opacity .3s}
.proj-card:hover::after{opacity:1}
.proj-num{font-family:'JetBrains Mono',monospace;font-size:.65rem;color:var(--accent);letter-spacing:2px;margin-bottom:1.2rem;opacity:.6}
.proj-icon{font-size:1.6rem;margin-bottom:.8rem}
.proj-title{font-size:1.15rem;font-weight:700;margin-bottom:.6rem;letter-spacing:-.5px}
.proj-desc{color:var(--muted);font-size:.82rem;line-height:1.8;margin-bottom:1.5rem;font-family:'JetBrains Mono',monospace;font-weight:300}
.proj-stack{display:flex;gap:.4rem;flex-wrap:wrap;margin-bottom:1.5rem}
.pill{font-family:'JetBrains Mono',monospace;font-size:.65rem;padding:.22rem .65rem;border-radius:2px;background:rgba(0,212,255,.05);border:1px solid rgba(0,212,255,.12);color:rgba(0,212,255,.8)}
.pill.ai{background:rgba(167,139,250,.05);border-color:rgba(167,139,250,.15);color:rgba(167,139,250,.9)}
.proj-links{display:flex;gap:1.5rem}
.plink{font-family:'JetBrains Mono',monospace;font-size:.7rem;color:var(--muted);text-decoration:none;letter-spacing:1px;transition:color .3s}
.plink:hover{color:var(--accent)}
#blog{background:var(--surface)}
.blog-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.5rem}
.blog-card{background:var(--bg);border:1px solid var(--border);border-radius:8px;padding:1.8rem;transition:border-color .3s,transform .3s}
.blog-card:hover{border-color:rgba(0,212,255,.2);transform:translateY(-3px)}
.blog-meta{display:flex;justify-content:space-between;align-items:center;margin-bottom:1rem}
.blog-date{font-family:'JetBrains Mono',monospace;font-size:.65rem;color:var(--muted);letter-spacing:1.5px}
.blog-cat{font-family:'JetBrains Mono',monospace;font-size:.62rem;padding:.2rem .6rem;border-radius:2px;letter-spacing:1px}
.cat-css{background:rgba(0,212,255,.06);border:1px solid rgba(0,212,255,.12);color:rgba(0,212,255,.8)}
.cat-js{background:rgba(250,204,21,.06);border:1px solid rgba(250,204,21,.12);color:rgba(250,204,21,.8)}
.cat-ai{background:rgba(167,139,250,.06);border:1px solid rgba(167,139,250,.15);color:rgba(167,139,250,.9)}
.cat-py{background:rgba(0,255,170,.06);border:1px solid rgba(0,255,170,.12);color:rgba(0,255,170,.8)}
.blog-title{font-size:1rem;font-weight:700;letter-spacing:-.3px;margin-bottom:.7rem;line-height:1.4}
.blog-excerpt{color:var(--muted);font-size:.8rem;line-height:1.8;font-family:'JetBrains Mono',monospace;font-weight:300}
.blog-read{display:inline-flex;align-items:center;gap:.4rem;font-family:'JetBrains Mono',monospace;font-size:.68rem;color:var(--accent);margin-top:1.2rem;letter-spacing:1px;text-decoration:none;transition:gap .3s}
.blog-read:hover{gap:.7rem}
.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:5rem;align-items:start}
.contact-info h3{font-size:1.5rem;font-weight:700;letter-spacing:-.5px;margin-bottom:1rem}
.contact-info p{color:var(--muted);font-family:'JetBrains Mono',monospace;font-size:.82rem;line-height:1.9;margin-bottom:2rem}
.socials{display:flex;flex-direction:column;gap:.2rem}
.social-item{display:flex;align-items:center;gap:1rem;padding:.85rem 0;border-bottom:1px solid var(--border);text-decoration:none;color:var(--muted);font-family:'JetBrains Mono',monospace;font-size:.78rem;letter-spacing:.5px;transition:color .3s}
.social-item:hover{color:var(--accent)}
.social-item:hover .s-arrow{transform:translateX(3px)}
.s-label{flex:1}
.s-arrow{transition:transform .3s;font-size:.7rem}
.cf{display:flex;flex-direction:column;gap:1rem}
.fg{display:flex;flex-direction:column;gap:.4rem}
.fg label{font-family:'JetBrains Mono',monospace;font-size:.65rem;color:var(--muted);letter-spacing:2px;text-transform:uppercase}
.fg input,.fg textarea{background:var(--surface);border:1px solid var(--border);border-radius:4px;padding:.85rem 1rem;color:var(--text);font-family:'JetBrains Mono',monospace;font-size:.82rem;outline:none;transition:border-color .3s;resize:none;width:100%}
.fg input:focus,.fg textarea:focus{border-color:rgba(0,212,255,.4)}
.fg textarea{min-height:130px}
.fg-row{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.submit-btn{width:100%;background:var(--accent);color:#000;border:none;padding:1rem;border-radius:4px;font-family:'Syne',sans-serif;font-size:.8rem;font-weight:800;letter-spacing:2px;text-transform:uppercase;cursor:pointer;transition:all .25s;margin-top:.4rem}
.submit-btn:hover{background:#1ae0ff;transform:translateY(-2px);box-shadow:0 8px 30px rgba(0,212,255,.2)}
footer{background:var(--surface);border-top:1px solid var(--border);padding:2.5rem 6%}
.footer-inner{max-width:1200px;margin:0 auto;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:1rem}
footer p{font-family:'JetBrains Mono',monospace;font-size:.7rem;color:var(--muted);letter-spacing:1px}
.footer-logo{font-family:'JetBrains Mono',monospace;font-size:.85rem;color:var(--accent)}
.footer-logo span{color:var(--muted)}
@media(max-width:768px){
  .hero-grid,.about-grid,.contact-grid{grid-template-columns:1fr}
  .hero-visual{display:none}
  .fg-row{grid-template-columns:1fr}
  section{padding:4.5rem 5%}
  nav{padding:.9rem 5%}
  .nav-links{gap:1.2rem}
  .nav-links a{font-size:.68rem;letter-spacing:1px}
  h1{font-size:clamp(2.8rem,12vw,5rem);letter-spacing:-2px}
  h2{font-size:clamp(1.6rem,7vw,2.5rem);margin-bottom:2rem}
  .btn{padding:.8rem 1.4rem;font-size:.75rem}
  .btn-group{flex-direction:column;gap:.8rem}
  .btn-group .btn{text-align:center;justify-content:center}
  .ai-badge{font-size:.62rem}
  .stats-row{grid-template-columns:repeat(3,1fr);gap:.6rem}
  .stat-num{font-size:1.6rem}
  .stat-label{font-size:.58rem}
  .about-text p{font-size:.8rem}
  .tags-cloud{gap:.4rem}
  .tag-pill{font-size:.62rem;padding:.25rem .65rem}
  .skills-right{margin-top:2rem}
  .projects-grid{grid-template-columns:1fr}
  .proj-card{padding:1.5rem}
  .contact-grid{gap:2.5rem}
  .social-item{font-size:.72rem}
  .footer-inner{flex-direction:column;text-align:center;gap:.8rem}
  .sep{margin-bottom:2rem}
}
@media(max-width:480px){
  nav{padding:.8rem 4%}
  .nav-links{gap:.8rem}
  .nav-links a{font-size:.62rem;letter-spacing:.5px}
  .logo{font-size:.8rem}
  section{padding:3.5rem 4%}
  h1{font-size:clamp(2.4rem,14vw,4rem);letter-spacing:-1.5px}
  .stats-row{gap:.5rem}
  .stat-box{padding:.9rem .6rem}
}
</style>
</head>
<body>

<nav>
  <div class="logo"><span>// </span>yuri.dev</div>
  <ul class="nav-links">
    <li><a href="#about">Sobre</a></li>
    <li><a href="#projects">Projetos</a></li>
    <li><a href="#contact">Contato</a></li>
  </ul>
</nav>

<section id="hero">
  <div class="bg-grid"></div>
  <div class="glow-orb"></div>
  <div class="glow-orb2"></div>
  <div class="hero-grid">
    <div class="hero-content">
      <div class="htag">Frontend Developer</div>
      <h1>
        <span class="line">Yuri</span>
        <span class="line">Nossol</span>
        <span class="line accent">Alves.</span>
      </h1>
      <p class="hero-desc">
        Criando interfaces que unem<br/>
        <span class="hl">estética, performance</span> e inteligência.<br/>
        HTML · CSS · JS · Python · IA
      </p>
      <div class="btn-group">
        <a href="#projects" class="btn btn-primary">Ver Projetos →</a>
        <a href="#contact" class="btn btn-outline">Fale Comigo</a>
      </div>
      <div class="ai-badge">
        <div class="ai-dot"></div>
        IA integrada nos projetos
      </div>
    </div>
    <div class="hero-visual">
      <div class="orbit-wrapper">
        <div class="orbit orbit-1"><div class="orbit-dot"></div></div>
        <div class="orbit orbit-2"><div class="orbit-dot2"></div></div>
        <div class="orbit orbit-3"></div>
        <div class="avatar-box">YNA</div>
        <div class="float-tag float-1">&lt;frontend/&gt;</div>
        <div class="float-tag float-2">AI_enabled ✦</div>
      </div>
      <div class="status">
        <div class="dot-pulse"></div>
        Disponível para projetos
      </div>
    </div>
  </div>
</section>

<section id="about">
  <div class="section-inner">
    <div class="section-label">Sobre</div>
    <h2>Quem sou eu</h2>
    <div class="sep"></div>
    <div class="about-grid">
      <div class="about-text">
        <p>Sou um desenvolvedor <strong>frontend</strong> apaixonado por criar experiências digitais que combinam código limpo com design intencional. Minha jornada começou com HTML e CSS, e evoluiu para incluir JavaScript, Python e, mais recentemente, <strong>Inteligência Artificial</strong>.</p>
        <p>Acredito que a tecnologia deve ser ao mesmo tempo <strong>funcional e bela</strong>. Cada projeto é uma oportunidade de resolver problemas reais enquanto cria algo que as pessoas realmente querem usar.</p>
        <p>Atualmente explorando como a <strong>IA pode turbinar o desenvolvimento frontend</strong> — desde geração de código até interfaces inteligentes e automações que economizam horas de trabalho.</p>
        <div class="stats-row">
          <div class="stat-box">
            <div class="stat-num">3</div>
            <div class="stat-label">Projetos</div>
          </div>
          <div class="stat-box">
            <div class="stat-num">5</div>
            <div class="stat-label">Tecnologias</div>
          </div>
          <div class="stat-box">
            <div class="stat-num">∞</div>
            <div class="stat-label">Curiosidade</div>
          </div>
        </div>
        <div class="tags-cloud">
          <span class="tag-pill">HTML5</span>
          <span class="tag-pill">CSS3</span>
          <span class="tag-pill">JavaScript</span>
          <span class="tag-pill">Python</span>
          <span class="tag-pill ai-pill">IA / LLMs</span>
          <span class="tag-pill ai-pill">Prompt Engineering</span>
          <span class="tag-pill">Responsive Design</span>
          <span class="tag-pill">Git</span>
          <span class="tag-pill">Figma</span>
          <span class="tag-pill">REST APIs</span>
        </div>
      </div>
      <div class="skills-right">
        <div class="skill-item">
          <div class="skill-top">
            <span class="skill-name"><span class="skill-icon">HTML</span>HTML5</span>
            <span class="skill-pct">95%</span>
          </div>
          <div class="bar-bg"><div class="bar-fill" data-w="95"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-top">
            <span class="skill-name"><span class="skill-icon">CSS</span>CSS3</span>
            <span class="skill-pct">90%</span>
          </div>
          <div class="bar-bg"><div class="bar-fill" data-w="90"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-top">
            <span class="skill-name"><span class="skill-icon">JS</span>JavaScript</span>
            <span class="skill-pct">82%</span>
          </div>
          <div class="bar-bg"><div class="bar-fill" data-w="82"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-top">
            <span class="skill-name"><span class="skill-icon">PY</span>Python</span>
            <span class="skill-pct">78%</span>
          </div>
          <div class="bar-bg"><div class="bar-fill" data-w="78"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-top">
            <span class="skill-name"><span class="skill-icon" style="color:var(--purple);border-color:rgba(167,139,250,.15);background:rgba(167,139,250,.05)">AI</span>Inteligência Artificial</span>
            <span class="skill-pct" style="color:var(--purple)">75%</span>
          </div>
          <div class="bar-bg"><div class="bar-fill purple" data-w="75"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-top">
            <span class="skill-name"><span class="skill-icon">UX</span>UI / UX Design</span>
            <span class="skill-pct">68%</span>
          </div>
          <div class="bar-bg"><div class="bar-fill" data-w="68"></div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="projects">
  <div class="section-inner">
    <div class="section-label">Portfólio</div>
    <h2>Projetos em Destaque</h2>
    <div class="sep"></div>
    <div class="projects-grid">
      <div class="proj-card">
        <div class="proj-num">01 — PROJETO</div>
        <div class="proj-icon">🪵</div>
        <div class="proj-title">Madeireira Rossi</div>
        <p class="proj-desc">Site institucional para madeireira em Joinville/SC. Apresenta produtos (Cambará e Eucalipto), serviços, localização e integração direta com WhatsApp para orçamentos rápidos.</p>
        <div class="proj-stack">
          <span class="pill">HTML</span>
          <span class="pill">CSS</span>
          <span class="pill">JavaScript</span>
        </div>
        <div class="proj-links">
          <a href="https://madeireirarossi.netlify.app" target="_blank" class="plink">↗ Ver site</a>
        </div>
      </div>
      <div class="proj-card">
        <div class="proj-num">02 — PROJETO</div>
        <div class="proj-icon">📣</div>
        <div class="proj-title">YN Digital</div>
        <p class="proj-desc">Site profissional de marketing digital com foco em geração de leads, tráfego pago e criação de sites. Apresenta serviços, portfólio, certificados e formulário de contato.</p>
        <div class="proj-stack">
          <span class="pill">HTML</span>
          <span class="pill">CSS</span>
          <span class="pill">JavaScript</span>
        </div>
        <div class="proj-links">
          <a href="https://yndigital.netlify.app" target="_blank" class="plink">↗ Ver site</a>
        </div>
      </div>
      <div class="proj-card">
        <div class="proj-num">03 — PROJETO</div>
        <div class="proj-icon">📊</div>
        <div class="proj-title">Metron</div>
        <p class="proj-desc">Dashboard completo para gestão de Meta Ads (Facebook/Instagram). Exibe métricas em tempo real, gráficos de desempenho, tabela de campanhas e integração com a API do Meta.</p>
        <div class="proj-stack">
          <span class="pill">HTML</span>
          <span class="pill">CSS</span>
          <span class="pill">JavaScript</span>
          <span class="pill ai">Meta Ads API</span>
        </div>
      </div>
    </div>
  </div>
</section>


<section id="contact">
  <div class="section-inner">
    <div class="section-label">Contato</div>
    <h2>Vamos trabalhar juntos?</h2>
    <div class="sep"></div>
    <div class="contact-grid">
      <div class="contact-info">
        <h3>Manda uma mensagem.</h3>
        <p>Estou sempre aberto para novos projetos, colaborações ou simplesmente um bom papo sobre tecnologia e IA. Respondo em até 24h.</p>
        <div class="socials">
          <a href="mailto:yurinossol@gmail.com" class="social-item">
            <span>✉</span><span class="s-label">yurinossol@gmail.com</span><span class="s-arrow">→</span>
          </a>
          <a href="tel:+5547991699755" class="social-item">
            <span>☎</span><span class="s-label">(47) 991699755</span><span class="s-arrow">→</span>
          </a>
          <a href="https://wa.me/5547991699755?text=Olá%20Yuri!%20Gostaria%20de%20um%20orçamento" target="_blank" class="social-item">
            <span>WA</span><span class="s-label">WhatsApp — Solicitar orçamento</span><span class="s-arrow">→</span>
          </a>
          <a href="https://www.linkedin.com/in/yuri-nossol-alves-a51888316" target="_blank" class="social-item">
            <span>in</span><span class="s-label">linkedin.com/in/yuri-nossol-alves</span><span class="s-arrow">→</span>
          </a>
        </div>
      </div>

    </div>
  </div>
</section>

<footer>
  <div class="footer-inner">
    <div class="footer-logo"><span>// </span>yuri.dev</div>
    <p>Feito com <span style="color:var(--accent)">HTML, CSS, JS</span> & muito ☕ — Yuri Nossol Alves © 2025</p>
    <p style="color:var(--purple);font-family:'JetBrains Mono',monospace;font-size:.65rem;letter-spacing:1px">AI_powered ✦</p>
  </div>
</footer>

<script data-cfasync="false" src="/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js"></script><script>
const bars = document.querySelectorAll('.bar-fill');
const skillObs = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if(e.isIntersecting){
      bars.forEach(b => { b.style.width = b.dataset.w + '%'; });
      skillObs.disconnect();
    }
  });
},{threshold:0.3});
const aboutSec = document.querySelector('#about');
if(aboutSec) skillObs.observe(aboutSec);

const sections = document.querySelectorAll('section[id]');
const navLinks = document.querySelectorAll('.nav-links a');
window.addEventListener('scroll',()=>{
  let cur='';
  sections.forEach(s=>{ if(window.scrollY>=s.offsetTop-200) cur=s.id; });
  navLinks.forEach(a=>{ a.style.color=a.getAttribute('href')==='#'+cur?'var(--accent)':''; });
});

document.getElementById('sbtn').addEventLis
