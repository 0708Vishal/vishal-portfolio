<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="theme-color" content="#091017" />
    <meta name="description" content="Portfolio of Vishal Yadav, a B.Tech CSE student focused on cybersecurity, ethical hacking, network security, programming, and practical technology projects." />
    <meta property="og:title" content="Vishal Yadav | Cybersecurity Engineer Portfolio" />
    <meta property="og:description" content="B.Tech CSE student building toward a future in cybersecurity engineering." />
    <meta property="og:type" content="website" />
    <title>Vishal Yadav | Cybersecurity Engineer Portfolio</title>
    <link rel="icon" href="favicon.svg" type="image/svg+xml" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
    <link rel="stylesheet" href="styles.css" />
    <style>
      .security-panel { isolation: isolate; background: #0b151e; }
      .portrait-backdrop { position: absolute; inset: -28px; z-index: 0; overflow: hidden; }
      .portrait-backdrop::after { content: ""; position: absolute; inset: 0; background: linear-gradient(180deg, rgba(7,16,23,.42), rgba(7,16,23,.8)); }
      .portrait-backdrop img { width: 100%; height: 100%; object-fit: cover; object-position: 50% 22%; filter: blur(20px) saturate(.52) brightness(.58); transform: scale(1.13); }
      .portrait-photo-frame { position: absolute; z-index: 1; left: 12%; bottom: 24px; width: 76%; height: calc(100% - 48px); overflow: hidden; border: 1px solid rgba(163,215,250,.5); border-radius: 24px; background: #0c151d; box-shadow: 0 0 0 7px rgba(8,18,26,.32), 0 18px 45px rgba(0,0,0,.26); }
      .portrait-photo-frame::after { content: ""; position: absolute; inset: 0; background: linear-gradient(180deg, transparent 60%, rgba(7,15,21,.33)); }
      .portrait-photo-frame img { width: 100%; height: 100%; object-fit: cover; object-position: 50% 27%; transform: scale(1.24); transform-origin: 50% 27%; }
      .panel-top, .network, .system-cards, .scan-line { display: none; }
      @media (max-width: 850px) { .portrait-photo-frame { left: 16%; width: 68%; } }
      @media (max-width: 640px) { .portrait-photo-frame { left: 15%; width: 70%; bottom: 18px; height: calc(100% - 36px); border-radius: 18px; } }

      /* Security-engineering visual refinement */
      body { background: radial-gradient(900px 520px at 78% -12%, rgba(52, 125, 185, .16), transparent 62%), radial-gradient(620px 480px at -8% 38%, rgba(69, 172, 177, .07), transparent 70%), var(--background); }
      ::selection { background: rgba(117, 191, 255, .3); color: #fff; }
      .site-header { background: rgba(7, 14, 20, .82); border-bottom-color: rgba(118, 181, 218, .16); }
      .brand span { border-color: #548eae; box-shadow: inset 0 0 18px rgba(87, 170, 222, .1); }
      .nav-github { background: rgba(70, 132, 168, .08); }
      .nav-github:hover { border-color: #639fc1; background: rgba(87, 162, 206, .16); }
      .hero { position: relative; }
      .hero-copy { position: relative; }
      .hero-copy::before { content: "SECURITY / ENGINEERING / GROWTH"; display: block; margin-bottom: 1.15rem; font: 500 .54rem var(--mono); color: #5f92ad; letter-spacing: .17em; }
      h1 em, h2 em { text-shadow: 0 0 30px rgba(112, 187, 255, .15); }
      .button.primary { box-shadow: 0 8px 24px rgba(80, 165, 220, .2); }
      .button.primary:hover { box-shadow: 0 12px 30px rgba(80, 165, 220, .34); }
      .button.quiet { background: rgba(18, 35, 46, .44); }
      .quick-facts span { background: rgba(17, 37, 50, .56); border-color: rgba(97, 151, 181, .32); }
      .security-panel { border-color: rgba(98, 158, 193, .56); box-shadow: 0 28px 80px rgba(0, 0, 0, .34), 0 0 60px rgba(57, 143, 186, .09); }
      .security-panel::after { content: ""; position: absolute; z-index: 0; inset: 0; pointer-events: none; background: linear-gradient(90deg, rgba(111, 199, 255, .18) 1px, transparent 1px), linear-gradient(rgba(111, 199, 255, .12) 1px, transparent 1px); background-size: 44px 44px; opacity: .12; mask-image: linear-gradient(to bottom, rgba(0,0,0,.5), transparent 70%); }
      .portrait-photo-frame { box-shadow: 0 0 0 7px rgba(8,18,26,.46), 0 18px 45px rgba(0,0,0,.32), 0 0 34px rgba(75, 171, 218, .1); }
      .section-label { color: #7fa2b6; }
      .section-label::after { content: ""; display: inline-block; width: 42px; height: 1px; background: linear-gradient(90deg, #6fbfff, transparent); }
      .about, .learning, .projects, .work, .github, .ambition { position: relative; }
      .info-grid { background: rgba(15, 29, 39, .42); border-radius: 8px; overflow: hidden; }
      .info-grid div { transition: background .25s ease; }
      .info-grid div:hover { background: rgba(82, 154, 193, .09); }
      .skills-wrap { background-image: linear-gradient(rgba(100, 168, 203, .035) 1px, transparent 1px), linear-gradient(90deg, rgba(100, 168, 203, .035) 1px, transparent 1px); background-size: 38px 38px; }
      .skills-grid { border-radius: 10px; overflow: hidden; box-shadow: 0 18px 45px rgba(0, 0, 0, .16); }
      .skill-group { position: relative; }
      .skill-group::before { content: ""; position: absolute; top: 0; left: 0; width: 0; height: 2px; background: linear-gradient(90deg, var(--primary), var(--secondary)); transition: width .3s ease; }
      .skill-group:hover::before { width: 100%; }
      .skill-group:hover { box-shadow: inset 0 0 36px rgba(68, 156, 206, .07); }
      .tracks article { background: linear-gradient(145deg, rgba(16, 33, 44, .72), transparent); transition: background .25s ease, transform .25s ease; }
      .tracks article:hover { background: rgba(43, 92, 119, .21); transform: translateY(-4px); }
      .learning-path span { padding: .37rem .45rem; border: 1px solid rgba(78, 133, 162, .28); border-radius: 3px; background: rgba(14, 29, 39, .62); }
      .project-card { border-color: rgba(70, 125, 153, .62); background: linear-gradient(135deg, #0e1d27, #0b151d 62%); }
      .project-card:hover { border-color: rgba(103, 184, 220, .7); }
      .project-diagram { border: 1px solid rgba(86, 152, 182, .25); border-radius: 12px; background-color: #0b1821; background-image: radial-gradient(circle at center, rgba(55, 147, 163, .25), transparent 58%), linear-gradient(rgba(102, 177, 213, .06) 1px, transparent 1px), linear-gradient(90deg, rgba(102, 177, 213, .06) 1px, transparent 1px); background-size: auto, 22px 22px, 22px 22px; }
      .experience-card { background: linear-gradient(90deg, rgba(23, 48, 62, .34), transparent); padding: 1.25rem 1.25rem 1.25rem 2rem; border-radius: 0 9px 9px 0; }
      .principles article { background: linear-gradient(145deg, rgba(18, 36, 47, .45), rgba(10, 20, 27, .25)); border-radius: 8px; }
      .principles article:hover { box-shadow: 0 14px 30px rgba(0, 0, 0, .22), 0 0 22px rgba(87, 167, 207, .08); }
      .vision-wrap { background-image: radial-gradient(circle at 15% 15%, rgba(54, 132, 177, .12), transparent 32%), linear-gradient(rgba(105, 173, 207, .03) 1px, transparent 1px); background-size: auto, 36px 36px; }
      .vision-journey li { transition: transform .25s ease, border-color .25s ease; }
      .vision-journey li:hover { transform: translateY(-3px); border-color: #5d9dc3; }
      .ambition-card { box-shadow: 0 24px 65px rgba(0,0,0,.22); }
      .github-card { background: linear-gradient(120deg, #0d1b25, #0a151c); box-shadow: 0 18px 45px rgba(0,0,0,.16); }
      .contact { background: radial-gradient(600px 380px at 50% 110%, rgba(66, 147, 188, .17), transparent 70%), #0f1b24; }
      .contact-links a { padding: .85rem; border: 1px solid rgba(70, 108, 129, .4); border-radius: 7px; background: rgba(8, 18, 25, .22); }
      .contact-links a:hover { background: rgba(35, 75, 96, .2); }
      @media (max-width: 640px) { .hero-copy::before { margin-bottom: .8rem; } .security-panel::after { background-size: 30px 30px; } .section-label::after { width: 26px; } }

      /* Premium midnight security theme */
      :root { --background: #060b10; --surface: #0a131b; --surface-elevated: #0f1d28; --border: #1c3444; --text: #eff7fb; --text-muted: #91a7b5; --primary: #69bfff; --secondary: #76e2cf; --accent: #9d96ff; --shadow: 0 28px 85px rgba(0, 0, 0, .38); }
      body { background: radial-gradient(900px 560px at 77% -10%, rgba(41, 124, 196, .21), transparent 60%), radial-gradient(600px 600px at 4% 44%, rgba(74, 211, 192, .08), transparent 70%), radial-gradient(720px 420px at 50% 105%, rgba(102, 92, 205, .09), transparent 73%), #060b10; }
      .site-header { position: sticky; top: 0; box-shadow: 0 12px 38px rgba(0, 0, 0, .13); }
      .nav { position: relative; }
      .nav::after { content: ""; position: absolute; left: 0; right: 0; bottom: 0; height: 1px; background: linear-gradient(90deg, transparent, rgba(107, 198, 255, .38), transparent); opacity: .55; }
      .brand span { position: relative; overflow: hidden; border-radius: 10px; color: #e9f8ff; background: linear-gradient(135deg, rgba(67, 148, 205, .25), rgba(14, 35, 49, .35)); }
      .brand span::before { content: ""; position: absolute; width: 26px; height: 26px; border: 1px solid rgba(119, 224, 208, .33); border-radius: 50%; }
      .hero { padding-top: clamp(4rem, 10vh, 7rem); }
      .hero-copy { padding-left: clamp(.4rem, 1.5vw, 1.2rem); border-left: 1px solid rgba(104, 191, 255, .24); }
      .eyebrow { color: #9cc3d8; }
      h1 { max-width: 700px; }
      h1 em { background: linear-gradient(100deg, #f0f9ff 8%, #79c8ff 48%, #80e7d3 100%); -webkit-background-clip: text; background-clip: text; color: transparent; text-shadow: none; }
      h1 span { color: #b5c7d2; }
      h2 { max-width: 750px; }
      h2 em { color: #82c9ff; }
      .hero-text { max-width: 555px; font-size: clamp(.98rem, 1.3vw, 1.1rem); }
      .button { border-radius: 8px; padding: .82rem 1.08rem; letter-spacing: .01em; }
      .button.primary { position: relative; overflow: hidden; background: linear-gradient(115deg, #77c8ff, #6fdae0); color: #06121a; }
      .button.primary::after { content: ""; position: absolute; inset: 0; transform: translateX(-105%); background: linear-gradient(90deg, transparent, rgba(255,255,255,.48), transparent); transition: transform .45s ease; }
      .button.primary:hover::after { transform: translateX(105%); }
      .button.quiet { border-color: rgba(102, 179, 219, .36); }
      .quick-facts { margin-top: .25rem; }
      .quick-facts span { border-radius: 999px; padding: .4rem .68rem; }
      .security-panel { border-radius: 18px; }
      .security-panel::before { content: "PROFILE / 01"; display: block; position: absolute; z-index: 3; bottom: 13px; left: 16px; color: rgba(207, 237, 251, .74); font: 500 .54rem var(--mono); letter-spacing: .12em; }
      .portrait-photo-frame { border-color: rgba(141, 211, 246, .72); }
      .section { padding-block: clamp(5.5rem, 11vw, 10rem); }
      .section-heading h2, .learning-head h2 { margin-top: .95rem; }
      .section-heading p { margin-top: 1.25rem; }
      .about-copy { padding: 1.25rem 0 1.25rem 1.5rem; border-left: 1px solid rgba(103, 174, 207, .2); }
      .about-copy p:first-child { color: #c8d9e3; }
      .info-grid { border: 1px solid rgba(72, 126, 154, .46); }
      .info-grid div { padding: 1.35rem; }
      .info-grid strong { font-size: .92rem; }
      .skills-wrap, .experience-wrap, .vision-wrap { border-color: rgba(66, 119, 148, .34); }
      .skills-grid { background: rgba(73, 142, 176, .34); }
      .skill-group { background: linear-gradient(145deg, rgba(14, 29, 39, .92), rgba(8, 18, 25, .88)); }
      .skill-group h3 { font-size: 1.06rem; }
      .tags span { background: rgba(23, 49, 64, .54); border-color: rgba(89, 156, 191, .32); }
      .tracks { border-top-color: rgba(83, 149, 181, .44); }
      .tracks article { padding: 1.45rem; }
      .tracks h3 { font-size: .92rem; }
      .learning-path { padding: 1.2rem; border: 1px solid rgba(67, 130, 160, .28); border-radius: 9px; background: rgba(9, 20, 28, .46); }
      .project-card { border-radius: 15px; }
      .project-meta { background: rgba(8, 19, 27, .48); }
      .project-body h3 { color: #eff9ff; }
      .project-tags span { background: rgba(22, 51, 66, .58); }
      .experience-card { border-left-width: 2px; }
      .principles { gap: 12px; }
      .principles article { border-radius: 11px; padding: 1.45rem; }
      .vision-journey li { border-radius: 7px; background: linear-gradient(145deg, rgba(17, 37, 49, .96), rgba(9, 19, 27, .96)); }
      .vision-journey .future { background: linear-gradient(110deg, #19374b, #162331); box-shadow: 0 10px 28px rgba(49, 129, 173, .13); }
      .ambition-card { border-radius: 17px; border-color: rgba(81, 149, 183, .64); }
      .github-card { border-radius: 15px; border-color: rgba(75, 140, 173, .55); }
      .github-mark { background: linear-gradient(145deg, rgba(46, 109, 143, .22), rgba(11, 25, 34, .55)); border-color: rgba(108, 189, 224, .6); }
      .contact { border-top-color: rgba(91, 169, 204, .36); }
      .contact-links a { padding: 1rem; border-color: rgba(79, 145, 177, .46); }
      footer { background: #050a0e; }
      @media (max-width: 640px) { .hero-copy { padding-left: .9rem; } .security-panel::before { bottom: 10px; left: 12px; } .about-copy { padding-left: 1rem; } .learning-path { padding: 1rem; } }
    </style>
  </head>
  <body>
    <a class="skip-link" href="#main">Skip to content</a>
    <div class="noise" aria-hidden="true"></div>
    <header class="site-header" id="home">
      <nav class="nav shell" aria-label="Primary navigation">
        <a href="#home" class="brand" aria-label="Vishal Yadav, home"><span>VY</span><i></i></a>
        <button class="menu-toggle" aria-expanded="false" aria-controls="nav-links"><span></span><span></span><span></span><span class="sr-only">Open menu</span></button>
        <div class="nav-links" id="nav-links">
          <a href="#about">About</a><a href="#skills">Skills</a><a href="#projects">Projects</a><a href="#experience">Experience</a><a href="#vision">Vision</a><a href="#contact">Contact</a>
          <a href="https://github.com/0708Vishal" class="nav-github" target="_blank" rel="noopener noreferrer">GitHub <span aria-hidden="true">↗</span></a>
        </div>
      </nav>
    </header>

    <main id="main">
      <section class="hero shell">
        <div class="hero-copy reveal">
          <p class="eyebrow"><span class="live-dot"></span> Open to learning · building · collaborating</p>
          <h1>Hi, I’m <em>Vishal Yadav.</em><span>Building toward Cybersecurity Engineering.</span></h1>
          <p class="hero-text">B.Tech CSE student at Lovely Professional University focused on programming, problem solving, ethical hacking, network security, and practical technology solutions.</p>
          <div class="hero-actions"><a class="button primary" href="#projects">View my work <span>↓</span></a><a class="button quiet" href="mailto:vishal.py0708@gmail.com">Connect with me <span>↗</span></a></div>
          <div class="quick-facts" aria-label="Profile highlights"><span>B.Tech CSE</span><span>LPU</span><span>Cybersecurity</span><span>Ethical Hacking</span></div>
        </div>
        <div class="security-panel reveal" aria-label="Cybersecurity learning visualization">
          <div class="panel-top"><span class="mono">VY / SECURITY WORKSPACE</span><span class="panel-status"><i></i> Learning mode</span></div>
          <div class="portrait-backdrop" aria-hidden="true"><img src="portrait.jpg" alt="" /></div>
          <div class="portrait-photo-frame"><img src="portrait.jpg" alt="Vishal Yadav in formal attire" /></div>
          <svg class="network" viewBox="0 0 580 440" fill="none" aria-hidden="true">
            <defs><linearGradient id="wire" x1="60" y1="80" x2="510" y2="360" gradientUnits="userSpaceOnUse"><stop stop-color="#69AEFF" stop-opacity=".2"/><stop offset=".5" stop-color="#69AEFF"/><stop offset="1" stop-color="#7FE2D5" stop-opacity=".2"/></linearGradient></defs>
            <path class="wire w1" d="M52 104L178 175L286 104L424 158L532 64"/><path class="wire w2" d="M64 326L177 254L286 330L425 275L517 365"/><path class="wire w3" d="M178 175L177 254M286 104V330M424 158L425 275"/>
            <circle class="node" cx="52" cy="104" r="5"/><circle class="node" cx="178" cy="175" r="7"/><circle class="node" cx="286" cy="104" r="5"/><circle class="node" cx="424" cy="158" r="7"/><circle class="node" cx="532" cy="64" r="5"/><circle class="node" cx="64" cy="326" r="5"/><circle class="node" cx="177" cy="254" r="7"/><circle class="node" cx="286" cy="330" r="5"/><circle class="node" cx="425" cy="275" r="7"/><circle class="node" cx="517" cy="365" r="5"/>
            <g class="shield"><path d="M286 148l58 21v48c0 37-24 65-58 79-34-14-58-42-58-79v-48l58-21z" fill="#0e1c29" stroke="#80c7ff" stroke-width="2"/><path d="M263 215l16 16 31-35" stroke="#80e2d5" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/></g>
          </svg>
          <div class="system-cards"><div><small>System</small><strong>Security learning</strong></div><div><small>Network</small><strong>Exploring</strong></div><div><small>DSA</small><strong>In progress<span class="cursor">_</span></strong></div></div>
          <div class="scan-line" aria-hidden="true"></div>
        </div>
      </section>

      <section id="about" class="section about shell">
        <div class="section-label reveal"><span>01</span> Profile</div>
        <div class="about-grid"><div class="reveal"><h2>A growing foundation<br />in <em>security &amp; systems.</em></h2></div><div class="about-copy reveal"><p>I’m a B.Tech CSE student at Lovely Professional University with a growing focus on cybersecurity. I enjoy building practical projects, solving programming problems, and exploring technologies through hands-on experimentation.</p><p>My approach is simple: understand the fundamentals, build something real, test it, improve it, and learn from the process.</p><p>My long-term goal is to become a cybersecurity engineer with strong foundations in ethical hacking, network security, programming, systems, and problem solving.</p></div></div>
        <div class="info-grid reveal"><div><small>Education</small><strong>B.Tech CSE</strong><span>Lovely Professional University</span></div><div><small>Focus</small><strong>Cybersecurity</strong><span>Learning through practice</span></div><div><small>Currently learning</small><strong>DSA + Security</strong><span>Foundations first</span></div><div><small>Goal</small><strong>Security Engineer</strong><span>Long-term direction</span></div></div>
      </section>

      <section id="skills" class="section skills-wrap"><div class="shell"><div class="section-heading reveal"><div class="section-label"><span>02</span> Capabilities</div><h2>Technical <em>stack.</em></h2><p>The tools and foundations I’m actively building with.</p></div><div class="skills-grid">
        <article class="skill-group reveal"><div class="skill-number">01</div><h3>Programming</h3><div class="tags"><span>C <b>Practicing</b></span><span>C++ <b>Building</b></span><span>Python <b>Learning</b></span><span>JavaScript <b>Exploring</b></span></div></article>
        <article class="skill-group reveal"><div class="skill-number">02</div><h3>Web</h3><div class="tags"><span>HTML <b>Building</b></span><span>CSS <b>Building</b></span></div></article>
        <article class="skill-group reveal"><div class="skill-number">03</div><h3>Core CS</h3><div class="tags"><span>DSA <b>Practicing</b></span><span>DBMS <b>Learning</b></span></div></article>
        <article class="skill-group reveal"><div class="skill-number">04</div><h3>Tools</h3><div class="tags"><span>VS Code</span><span>Cursor</span><span>Git</span><span>GitHub</span></div></article>
        <article class="skill-group security-skill reveal"><div class="skill-number">05</div><h3>Cybersecurity</h3><div class="tags"><span>Ethical Hacking <b>Learning</b></span><span>Network Security <b>Exploring</b></span><span>Security Fundamentals <b>Learning</b></span></div></article>
      </div></div></section>

      <section class="section shell learning"><div class="section-label reveal"><span>03</span> Current focus</div><div class="learning-head reveal"><h2>Learning with <em>intention.</em></h2><p>Developing the technical depth needed to build and secure useful systems.</p></div><div class="tracks reveal"><article><b>01</b><h3>DSA with C++</h3><span>Problem-solving foundation</span></article><article><b>02</b><h3>Cybersecurity Fundamentals</h3><span>Security concepts &amp; practices</span></article><article><b>03</b><h3>Ethical Hacking</h3><span>Learning responsibly</span></article><article><b>04</b><h3>Network Security</h3><span>Systems &amp; protection</span></article></div><div class="learning-path reveal" aria-label="Learning pathway"><span>Programming foundation</span><i></i><span>DSA</span><i></i><span>Computer Networks</span><i></i><span>Operating Systems</span><i></i><span>Cybersecurity</span><i></i><span>Security projects</span></div></section>

      <section id="projects" class="section projects shell"><div class="section-heading reveal"><div class="section-label"><span>04</span> Build log</div><h2>Selected <em>project.</em></h2></div><article class="project-card reveal"><div class="project-meta"><span>Project 01</span><span>Real-world problem solving</span></div><div class="project-body"><div><p class="project-type">Accident detection &amp; emergency assistance</p><h3>Smart Safety<br />Helmet</h3><p>Built a smart safety helmet prototype and developed a working mobile application around the concept to help detect accidents and trigger emergency assistance.</p><div class="project-tags"><span>Hardware</span><span>Mobile App</span><span>Accident Detection</span><span>Emergency Assistance</span></div></div><div class="project-diagram" aria-label="Helmet detection mobile application emergency assistance workflow"><div class="diagram-node helmet"><span>⌂</span><b>Helmet</b></div><i></i><div class="diagram-node"><span>⌁</span><b>Detection</b></div><i></i><div class="diagram-node"><span>◫</span><b>Mobile app</b></div><i></i><div class="diagram-node emergency"><span>+</span><b>Assistance</b></div></div></div><div class="project-notes"><div><small>Problem</small><p>Supporting a timely response after an accident.</p></div><div><small>Solution</small><p>Connected a helmet concept with a mobile application workflow.</p></div><div><small>What I learned</small><p>How practical ideas can be shaped into a working solution.</p></div></div></article></section>

      <section id="experience" class="section experience-wrap"><div class="shell"><div class="section-label reveal"><span>05</span> Experience 01</div><div class="experience-grid"><div class="reveal"><h2>Learning beyond<br /><em>the classroom.</em></h2></div><article class="experience-card reveal"><div class="timeline-dot"></div><div class="experience-top"><span>1 month</span><span>Mechanical / Hydropower plant</span></div><h3>Kaiser Power</h3><p class="role">Assistant Supervisor</p><p>Worked in a real industrial hydropower environment as an Assistant Supervisor, gaining exposure to professional teamwork, coordination, practical problem solving, workplace discipline, and industrial systems.</p><div class="experience-line" aria-hidden="true"></div></article></div></div></section>

      <section class="section shell work"><div class="section-label reveal"><span>06</span> Operating principles</div><div class="section-heading reveal"><h2>How I <em>work.</em></h2></div><div class="principles"><article class="reveal"><b>01</b><h3>Build practical solutions</h3><span>Turning ideas into useful outcomes.</span></article><article class="reveal"><b>02</b><h3>Learn through projects</h3><span>Understanding by making.</span></article><article class="reveal"><b>03</b><h3>Solve DSA problems</h3><span>Strengthening problem-solving skills.</span></article><article class="reveal"><b>04</b><h3>Experiment with technology</h3><span>Exploring tools with curiosity.</span></article><article class="reveal"><b>05</b><h3>Work independently &amp; in teams</h3><span>Contributing with ownership.</span></article><article class="reveal"><b>06</b><h3>Write clean, efficient code</h3><span>Improving with every iteration.</span></article></div></section>

      <section id="vision" class="section vision-wrap"><div class="shell"><div class="vision-intro reveal"><div class="section-label"><span>07</span> Vision 2029</div><h2>A deliberate path to<br /><em>security engineering.</em></h2></div><div class="vision-journey reveal"><div class="vision-start"><small>2026</small><strong>CSE + Programming Foundation</strong></div><ol><li>DSA + Computer Science Fundamentals</li><li>Computer Networks + Operating Systems</li><li>Cybersecurity Fundamentals</li><li>Ethical Hacking</li><li>Network Security</li><li>Real-World Security Projects</li><li class="future">Cybersecurity Engineer</li></ol></div></div></section>

      <section class="section shell ambition"><article class="ambition-card reveal"><div><span class="eyebrow">Long-term direction</span><h2>Building toward<br /><em>large-scale engineering.</em></h2></div><div><p>My long-term ambition is to work on challenging technology and security problems at organizations such as Google or Amazon.</p><p>I’m inspired by Google’s engineering culture and Amazon’s scale and large projects.</p></div><div class="orb" aria-hidden="true"></div></article></section>

      <section id="github" class="section shell github"><div class="github-card reveal"><div class="github-mark" aria-hidden="true">⌘</div><div><div class="section-label"><span>08</span> Open source trail</div><h2>Explore my <em>code.</em></h2><p>Follow my project work, DSA practice, and future cybersecurity projects as I continue learning and building.</p></div><div class="github-actions"><a class="button primary" href="https://github.com/0708Vishal" target="_blank" rel="noopener noreferrer">View GitHub <span>↗</span></a><a class="button quiet" href="#projects">Explore projects <span>↓</span></a></div></div></section>

      <section id="contact" class="contact section"><div class="shell contact-inner reveal"><div class="section-label"><span>09</span> Get in touch</div><h2>Let’s build something<br /><em>meaningful.</em></h2><p>I’m always interested in learning, collaborating, building useful projects, and connecting with people working in technology and cybersecurity.</p><div class="contact-links"><a href="mailto:vishal.py0708@gmail.com"><small>Email</small><span>vishal.py0708@gmail.com <b>↗</b></span></a><a href="https://github.com/0708Vishal" target="_blank" rel="noopener noreferrer"><small>GitHub</small><span>github.com/0708Vishal <b>↗</b></span></a><a href="https://linkedin.com/in/vishal-py0708/" target="_blank" rel="noopener noreferrer"><small>LinkedIn</small><span>linkedin.com/in/vishal-py0708 <b>↗</b></span></a></div></div></section>
    </main>
    <footer><div class="shell footer-inner"><a href="#home" class="brand"><span>VY</span><i></i></a><div><strong>Vishal Yadav</strong><p>Learn. Build. Secure. Improve.</p></div><p class="footer-meta">B.Tech CSE · Cybersecurity · Ethical Hacking · Network Security</p><small>© <span id="year"></span> Vishal Yadav</small></div></footer>
    <script src="script.js"></script>
  </body>
</html>
