<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Arvind Choudhary — Risk & Compliance Analyst</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Syne:wght@400;600;700;800&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,700&display=swap" rel="stylesheet">

  <style>
  :root {
    --ink:    #0d0905;
    --ink2:   #171108;
    --ink3:   #221a0e;
    --orange: #ff5200;
    --amber:  #ffb000;
    --red:    #e8220a;
    --cream:  #fff5e6;
    --cream2: #f5e8d0;
    --muted:  rgba(255,245,230,0.42);
    --bdr:    rgba(255,82,0,0.16);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }

  body {
    background: var(--ink);
    color: var(--cream);
    font-family: 'DM Sans', sans-serif;
    overflow-x: hidden;
    cursor: none;
  }
  body:not(.loaded) #main { visibility: hidden; opacity: 0; }
  body.loaded #main        { visibility: visible; opacity: 1; transition: opacity .6s ease; }

  /* LOADER */
  #loader {
    position: fixed; inset: 0; z-index: 9999;
    background: var(--ink);
    display: flex; flex-direction: column;
    justify-content: flex-end; padding: 60px;
    transition: opacity .6s ease .2s, visibility .6s ease .2s;
  }
  #loader.done { opacity: 0; visibility: hidden; pointer-events: none; }
  .loader-label {
    font-size: 11px; letter-spacing: .22em; text-transform: uppercase;
    color: var(--muted); margin-bottom: 20px;
  }
  .loader-bar-wrap { width: 100%; height: 2px; background: rgba(255,245,230,.1); margin-bottom: 16px; }
  #loader-bar { height: 100%; width: 0%; background: linear-gradient(90deg, var(--red), var(--orange), var(--amber)); }
  .loader-bottom { display: flex; justify-content: space-between; align-items: flex-end; }
  .loader-name {
    font-family: 'Syne', sans-serif; font-weight: 800;
    font-size: clamp(40px, 8vw, 100px); line-height: .9;
    color: var(--cream); letter-spacing: -.02em;
    opacity: 0; transition: opacity .4s ease;
  }
  .loader-name.show { opacity: 1; }
  #loader-count {
    font-family: 'Syne', sans-serif; font-weight: 700;
    font-size: clamp(40px, 6vw, 72px); color: var(--orange); letter-spacing: -.02em;
  }

  /* CURSOR */
  #cur {
    position: fixed; z-index: 9998; width: 12px; height: 12px;
    background: var(--orange); border-radius: 50%;
    pointer-events: none; transform: translate(-50%,-50%);
    transition: width .2s, height .2s, background .2s;
  }
  #cur-ring {
    position: fixed; z-index: 9997; width: 40px; height: 40px;
    border: 1.5px solid rgba(255,82,0,.5); border-radius: 50%;
    pointer-events: none; transform: translate(-50%,-50%);
    transition: width .3s cubic-bezier(.25,.8,.25,1), height .3s cubic-bezier(.25,.8,.25,1);
  }
  .hov #cur        { width: 52px; height: 52px; background: var(--amber); opacity: .6; }
  .hov #cur-ring   { width: 60px; height: 60px; border-color: var(--amber); }

  /* NAV */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 800;
    display: flex; justify-content: space-between; align-items: center;
    padding: 24px 56px;
    background: linear-gradient(to bottom, rgba(13,9,5,.95) 60%, transparent);
  }
  .nav-logo {
    font-family: 'Syne', sans-serif; font-weight: 800;
    font-size: 16px; letter-spacing: .06em; color: var(--cream); text-decoration: none;
  }
  .nav-logo span { color: var(--orange); }
  .nav-links { display: flex; gap: 36px; list-style: none; }
  .nav-links a {
    position: relative; display: inline-block; overflow: hidden;
    font-size: 13px; font-weight: 500; letter-spacing: .06em;
    text-decoration: none; height: 1.3em; cursor: none;
  }
  .nav-links a .t1, .nav-links a .t2 {
    display: block; transition: transform .3s cubic-bezier(.65,0,.35,1);
  }
  .nav-links a .t1 { color: var(--muted); }
  .nav-links a .t2 { color: var(--orange); transform: translateY(0); position: absolute; top: 100%; left: 0; }
  .nav-links a:hover .t1 { transform: translateY(-100%); }
  .nav-links a:hover .t2 { transform: translateY(-100%); }

  /* HERO */
  #hero {
    min-height: 100vh; background: var(--ink);
    display: flex; flex-direction: column; justify-content: flex-end;
    padding: 0 56px; position: relative; overflow: hidden;
  }
  #hero::before {
    content: '';
    position: absolute; inset: 0; z-index: 0; opacity: .45;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.06'/%3E%3C/svg%3E");
    pointer-events: none;
  }
  #hero::after {
    content: '';
    position: absolute; right: -200px; bottom: -200px;
    width: 600px; height: 600px; border-radius: 50%;
    background: radial-gradient(circle, rgba(255,82,0,.14) 0%, transparent 70%);
    pointer-events: none; z-index: 0;
    animation: glowBreathe 6s ease-in-out infinite;
  }
  @keyframes glowBreathe { 0%,100%{opacity:.7} 50%{opacity:1} }

  .hero-top {
    position: relative; z-index: 2;
    display: flex; justify-content: space-between; align-items: flex-start;
    padding-top: 130px; margin-bottom: 40px;
  }
  .hero-top-label {
    font-size: 11px; letter-spacing: .22em; text-transform: uppercase;
    color: var(--muted); line-height: 1.6;
  }
  .hero-available {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(255,82,0,.12); border: 1px solid rgba(255,82,0,.4);
    color: var(--orange); font-size: 11px; font-weight: 600;
    letter-spacing: .18em; text-transform: uppercase; padding: 9px 18px;
  }
  .avail-dot { width: 7px; height: 7px; background: var(--orange); border-radius: 50%; animation: ap 1.8s ease infinite; }
  @keyframes ap { 0%,100%{box-shadow:0 0 0 0 rgba(255,82,0,.6)} 50%{box-shadow:0 0 0 8px rgba(255,82,0,0)} }

  .hero-headline { position: relative; z-index: 2; line-height: .88; }
  .hl-line { display: block; overflow: hidden; }
  .hl-inner {
    display: block; opacity: 0; transform: translateY(110%);
    animation: slideUp .9s cubic-bezier(.65,0,.35,1) forwards;
  }
  .hl-1 .hl-inner { animation-delay: .05s; }
  .hl-2 .hl-inner { animation-delay: .18s; }
  .hl-3 .hl-inner { animation-delay: .30s; }
  @keyframes slideUp { to { opacity:1; transform:translateY(0); } }

  .hl-sans {
    font-family: 'Syne', sans-serif; font-weight: 800;
    font-size: clamp(70px, 11.5vw, 158px);
    letter-spacing: -.025em; color: var(--cream); text-transform: uppercase;
  }
  .hl-serif {
    font-family: 'Instrument Serif', serif; font-style: italic;
    font-size: clamp(64px, 10.5vw, 148px);
    letter-spacing: -.01em; color: var(--orange);
  }
  .hl-outline {
    font-family: 'Syne', sans-serif; font-weight: 800;
    font-size: clamp(70px, 11.5vw, 158px);
    letter-spacing: -.025em; text-transform: uppercase;
    -webkit-text-stroke: 2px var(--cream); color: transparent;
  }

  .hero-bottom {
    position: relative; z-index: 2;
    border-top: 1px solid var(--bdr);
    display: grid; grid-template-columns: repeat(4,1fr);
    margin-top: 48px;
  }
  .hb-stat {
    padding: 28px 0 28px 28px; border-right: 1px solid var(--bdr);
    opacity: 0; animation: fadeUp .7s ease forwards;
  }
  .hb-stat:nth-child(1){animation-delay:.5s}
  .hb-stat:nth-child(2){animation-delay:.6s}
  .hb-stat:nth-child(3){animation-delay:.7s}
  .hb-stat:nth-child(4){animation-delay:.8s;border-right:none;}
  .hb-num {
    font-family: 'Syne', sans-serif; font-weight: 800;
    font-size: clamp(32px, 4vw, 52px); line-height: 1;
    background: linear-gradient(135deg, var(--amber), var(--orange));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
  }
  .hb-label { font-size: 11px; letter-spacing: .16em; text-transform: uppercase; color: var(--muted); margin-top: 6px; font-weight: 500; }
  @keyframes fadeUp { from{opacity:0;transform:translateY(20px)} to{opacity:1;transform:translateY(0)} }

  /* SKILLS — 2 scrolling rows of coloured cards */
  #skills {
    background: var(--ink2); padding: 80px 0;
    border-top: 1px solid var(--bdr); border-bottom: 1px solid var(--bdr);
    overflow: hidden;
  }
  .skills-eyebrow {
    font-size: 11px; letter-spacing: .24em; text-transform: uppercase;
    color: var(--muted); padding: 0 56px; margin-bottom: 40px; font-weight: 500;
  }
  .scroll-row { overflow: hidden; margin-bottom: 4px; }
  .scroll-row:last-child { margin-bottom: 0; }
  .scroll-track { display: flex; gap: 4px; width: max-content; }
  .scroll-track.go-left  { animation: goLeft  40s linear infinite; }
  .scroll-track.go-right { animation: goRight 40s linear infinite; }
  @keyframes goLeft  { from{transform:translateX(0)} to{transform:translateX(-50%)} }
  @keyframes goRight { from{transform:translateX(-50%)} to{transform:translateX(0)} }
  .scroll-row:hover .scroll-track { animation-play-state: paused; }

  .sk {
    flex-shrink: 0; width: 280px; padding: 28px 24px;
    display: flex; flex-direction: column; justify-content: space-between;
    min-height: 150px; cursor: none;
    transition: transform .25s ease, filter .25s ease;
  }
  .sk:hover { transform: scale(1.03) rotate(-1deg); filter: brightness(1.1); }

  .sk-dark  { background: var(--ink3); border: 1px solid var(--bdr); }
  .sk-org   { background: var(--orange); }
  .sk-amb   { background: var(--amber); }
  .sk-red   { background: var(--red); }
  .sk-dk2   { background: #2a1c0a; border: 1px solid rgba(255,176,0,.14); }

  .sk-tag { font-size: 9px; letter-spacing: .2em; text-transform: uppercase; font-weight: 700; }
  .sk-dark .sk-tag, .sk-dk2 .sk-tag { color: var(--orange); }
  .sk-org .sk-tag, .sk-red .sk-tag  { color: rgba(0,0,0,.5); }
  .sk-amb .sk-tag  { color: rgba(0,0,0,.45); }

  .sk-name { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 26px; line-height: 1.05; letter-spacing: -.01em; }
  .sk-dark .sk-name, .sk-dk2 .sk-name { color: var(--cream); }
  .sk-org .sk-name, .sk-red .sk-name  { color: #000; }
  .sk-amb .sk-name  { color: #0d0905; }

  .sk-desc { font-size: 12px; line-height: 1.55; font-weight: 300; margin-top: 10px; }
  .sk-dark .sk-desc, .sk-dk2 .sk-desc { color: var(--muted); }
  .sk-org .sk-desc, .sk-red .sk-desc  { color: rgba(0,0,0,.55); }
  .sk-amb .sk-desc  { color: rgba(13,9,5,.55); }

  /* ABOUT — cream/light section */
  #about { background: var(--cream); padding: 110px 56px; color: var(--ink); }
  .about-inner { max-width: 1160px; margin: 0 auto; }
  .about-grid  { display: grid; grid-template-columns: 1fr 1.2fr; gap: 80px; align-items: start; }

  .eyebrow-dark {
    font-size: 11px; letter-spacing: .24em; text-transform: uppercase;
    color: rgba(13,9,5,.4); margin-bottom: 16px; font-weight: 600;
    display: flex; align-items: center; gap: 10px;
  }
  .eyebrow-dark::before { content:''; width: 20px; height: 1px; background: var(--orange); }

  .about-heading {
    font-family: 'Syne', sans-serif; font-weight: 800;
    font-size: clamp(44px, 5.5vw, 72px); line-height: .95;
    letter-spacing: -.025em; color: var(--ink); margin-bottom: 36px;
  }
  .about-heading .acc { font-family: 'Instrument Serif', serif; font-style: italic; color: var(--orange); }

  .about-bio { font-size: 18px; line-height: 1.82; color: rgba(13,9,5,.65); font-weight: 300; }
  .about-bio strong { color: var(--ink); font-weight: 700; }
  .about-bio p + p { margin-top: 18px; }

  .about-chips { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 32px; }
  .chip-dark {
    font-size: 11px; font-weight: 600; letter-spacing: .1em; text-transform: uppercase;
    padding: 8px 16px; border: 1.5px solid rgba(13,9,5,.14); color: rgba(13,9,5,.6);
    transition: all .2s;
  }
  .chip-dark:hover { border-color: var(--orange); color: var(--orange); }

  .stat-2x2 { display: grid; grid-template-columns: 1fr 1fr; gap: 4px; margin-bottom: 4px; }
  .sbox { padding: 32px 28px; transition: transform .2s; }
  .sbox:hover { transform: translate(-2px,-2px); }
  .sbox-ink { background: var(--ink); }
  .sbox-org { background: var(--orange); }
  .sbox-amb { background: var(--amber); }
  .sbox-red { background: var(--red); }
  .sbox-num { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 56px; line-height: 1; }
  .sbox-ink .sbox-num { color: var(--orange); }
  .sbox-org .sbox-num, .sbox-red .sbox-num { color: var(--cream); }
  .sbox-amb .sbox-num { color: var(--ink); }
  .sbox-label { font-size: 10px; letter-spacing: .2em; text-transform: uppercase; margin-top: 6px; font-weight: 600; }
  .sbox-ink .sbox-label { color: var(--muted); }
  .sbox-org .sbox-label, .sbox-red .sbox-label { color: rgba(255,245,230,.6); }
  .sbox-amb .sbox-label { color: rgba(13,9,5,.5); }

  .sbox-wide {
    display: flex; align-items: center; justify-content: space-between;
    padding: 22px 28px; background: var(--ink3); border: 1px solid var(--bdr);
  }
  .sbox-wide-text { font-size: 14px; color: rgba(255,245,230,.5); line-height: 1.5; font-weight: 300; }
  .sbox-wide-text strong { color: var(--cream); font-weight: 700; }
  .sbox-wide-num { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 44px; color: var(--amber); line-height: 1; flex-shrink: 0; }

  /* EXPERIENCE */
  #experience { background: var(--ink); padding: 110px 56px; border-top: 1px solid var(--bdr); }
  .exp-inner { max-width: 1160px; margin: 0 auto; }
  .exp-top-row { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 72px; flex-wrap: wrap; gap: 24px; }
  .exp-heading { font-family: 'Syne', sans-serif; font-weight: 800; font-size: clamp(44px, 5.5vw, 72px); line-height: .95; letter-spacing: -.025em; }
  .exp-heading .acc { font-family: 'Instrument Serif', serif; font-style: italic; color: var(--amber); font-weight: 400; }
  .exp-intro { max-width: 360px; font-size: 16px; line-height: 1.75; color: var(--muted); font-weight: 300; text-align: right; }

  .timeline { position: relative; }
  .timeline::before {
    content: ''; position: absolute; left: 140px; top: 0; bottom: 0; width: 1px;
    background: linear-gradient(to bottom, var(--orange), rgba(255,82,0,0));
  }
  .tl-item {
    display: grid; grid-template-columns: 140px 1fr;
    padding: 48px 0; border-top: 1px solid var(--bdr); position: relative;
  }
  .tl-item:last-child { border-bottom: 1px solid var(--bdr); }
  .tl-item::before {
    content: ''; position: absolute; left: 135px; top: 52px;
    width: 10px; height: 10px; border-radius: 50%;
    background: var(--orange); box-shadow: 0 0 16px rgba(255,82,0,.5);
    transition: transform .2s;
  }
  .tl-item:hover::before { transform: scale(1.5); }

  .tl-left { padding-right: 40px; }
  .tl-date { font-family: 'Syne', sans-serif; font-weight: 700; font-size: 13px; color: var(--orange); letter-spacing: .05em; }
  .tl-co { font-size: 11px; letter-spacing: .12em; text-transform: uppercase; color: var(--muted); margin-top: 6px; font-weight: 500; line-height: 1.5; }

  .tl-right { padding-left: 48px; }
  .tl-role { font-family: 'Syne', sans-serif; font-weight: 800; font-size: clamp(24px, 3vw, 36px); line-height: 1.05; letter-spacing: -.01em; margin-bottom: 20px; }
  .tl-body { font-size: 16px; line-height: 1.8; color: var(--muted); font-weight: 300; max-width: 640px; }
  .tl-body strong { color: var(--cream); font-weight: 600; }
  .tl-body .hi { color: var(--orange); font-weight: 600; }

  .tl-metrics { display: flex; gap: 0; margin-top: 28px; border: 1px solid var(--bdr); width: fit-content; }
  .tm { padding: 14px 22px; border-right: 1px solid var(--bdr); transition: background .2s; }
  .tm:last-child { border-right: none; }
  .tm:hover { background: rgba(255,82,0,.06); }
  .tm-num {
    font-family: 'Syne', sans-serif; font-weight: 800; font-size: 26px; line-height: 1;
    background: linear-gradient(135deg, var(--amber), var(--orange));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
  }
  .tm-label { font-size: 10px; letter-spacing: .16em; text-transform: uppercase; color: var(--muted); margin-top: 4px; }

  .tl-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 20px; }
  .tl-tag {
    font-size: 10px; letter-spacing: .12em; text-transform: uppercase; font-weight: 600;
    padding: 5px 12px; border: 1px solid var(--bdr); color: rgba(255,245,230,.3); transition: all .2s;
  }
  .tl-tag:hover { border-color: var(--orange); color: var(--orange); }

  .certs { display: grid; grid-template-columns: repeat(3,1fr); gap: 4px; margin-top: 4px; }
  .cert-box { background: var(--ink2); border: 1px solid var(--bdr); padding: 24px 22px; transition: border-color .3s, transform .2s; }
  .cert-box:hover { border-color: var(--orange); transform: translateY(-3px); }
  .cert-ico { font-size: 22px; margin-bottom: 10px; }
  .cert-name { font-size: 14px; font-weight: 700; color: var(--cream); margin-bottom: 6px; line-height: 1.3; }
  .cert-sub { font-size: 12px; color: var(--muted); line-height: 1.55; font-weight: 300; }

  /* OPEN TO WORK — orange */
  #open { background: var(--orange); padding: 110px 56px; position: relative; overflow: hidden; }
  #open::before {
    content: 'HIRE';
    position: absolute; right: -20px; top: 50%; transform: translateY(-50%);
    font-family: 'Syne', sans-serif; font-weight: 800;
    font-size: 30vw; line-height: 1; color: rgba(0,0,0,.06);
    pointer-events: none; white-space: nowrap;
    animation: driftBg 10s ease-in-out infinite alternate;
  }
  @keyframes driftBg { from{transform:translateY(-50%) translateX(0)} to{transform:translateY(-50%) translateX(2vw)} }

  .open-inner { max-width: 1160px; margin: 0 auto; position: relative; z-index: 2; }
  .open-top { display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 40px; margin-bottom: 72px; }
  .open-badge {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(0,0,0,.12); color: var(--ink);
    font-size: 10px; font-weight: 700; letter-spacing: .22em; text-transform: uppercase;
    padding: 9px 18px; margin-bottom: 32px;
  }
  .open-pulse { width: 7px; height: 7px; background: var(--ink); border-radius: 50%; animation: ap 1.6s ease infinite; }
  .open-heading {
    font-family: 'Syne', sans-serif; font-weight: 800;
    font-size: clamp(52px, 8vw, 108px); line-height: .88;
    letter-spacing: -.025em; color: var(--ink); max-width: 700px;
  }
  .open-heading em { font-family: 'Instrument Serif', serif; font-style: italic; font-weight: 400; color: rgba(0,0,0,.55); }
  .open-right-col { max-width: 380px; padding-top: 12px; }
  .open-desc { font-size: 18px; line-height: 1.78; color: rgba(13,9,5,.7); font-weight: 300; }
  .open-desc strong { color: var(--ink); font-weight: 700; }
  .open-desc p + p { margin-top: 16px; }

  .open-contacts { margin-top: 56px; border-top: 1px solid rgba(0,0,0,.14); padding-top: 40px; }
  .contact-row { display: flex; justify-content: space-between; align-items: center; padding: 18px 0; border-bottom: 1px solid rgba(0,0,0,.1); }
  .contact-row:last-child { border-bottom: none; }
  .contact-label { font-size: 11px; letter-spacing: .2em; text-transform: uppercase; color: rgba(13,9,5,.45); font-weight: 600; }
  .contact-val { font-family: 'Syne', sans-serif; font-weight: 700; font-size: 18px; color: var(--ink); text-decoration: none; transition: letter-spacing .25s; cursor: none; }
  .contact-val:hover { letter-spacing: .04em; }
  .contact-sub { font-size: 11px; color: rgba(13,9,5,.45); text-align: right; }

  .open-roles { display: grid; grid-template-columns: 1fr 1fr; gap: 4px; margin-top: 40px; }
  .open-role {
    background: rgba(0,0,0,.1); padding: 18px 20px;
    font-family: 'Syne', sans-serif; font-weight: 700;
    font-size: 15px; letter-spacing: .02em; color: var(--ink);
    display: flex; justify-content: space-between; align-items: center; transition: background .2s;
  }
  .open-role:hover { background: rgba(0,0,0,.18); }

  /* FOOTER */
  footer {
    background: var(--ink); border-top: 1px solid var(--bdr);
    padding: 32px 56px; display: flex; justify-content: space-between; align-items: center;
  }
  .footer-logo { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 18px; color: var(--orange); letter-spacing: .04em; }
  .footer-right { font-size: 11px; letter-spacing: .1em; color: rgba(255,245,230,.2); }

  /* REVEAL */
  .reveal { opacity: 0; transform: translateY(44px); transition: opacity .85s cubic-bezier(.25,.8,.25,1), transform .85s cubic-bezier(.25,.8,.25,1); }
  .reveal.on { opacity: 1; transform: none; }
  .d1{transition-delay:.1s} .d2{transition-delay:.2s} .d3{transition-delay:.3s}

  /* RESPONSIVE */
  @media (max-width: 900px) {
    nav { padding: 18px 24px; }
    .nav-links { gap: 20px; }
    #hero, #about, #experience, #open { padding-left: 24px; padding-right: 24px; }
    .about-grid { grid-template-columns: 1fr; gap: 48px; }
    .exp-top-row { flex-direction: column; }
    .exp-intro { text-align: left; max-width: 100%; }
    .timeline::before { left: 80px; }
    .tl-item { grid-template-columns: 80px 1fr; }
    .tl-item::before { left: 74px; }
    .tl-right { padding-left: 24px; }
    .tl-metrics { flex-wrap: wrap; }
    .certs { grid-template-columns: 1fr; }
    #open::before { display: none; }
    .open-top { flex-direction: column; }
    .open-roles { grid-template-columns: 1fr; }
    footer { flex-direction: column; gap: 12px; }
    .hero-bottom { grid-template-columns: 1fr 1fr; }
    #loader { padding: 32px; }
  }
  </style>
</head>
<body>

  <div id="cur"></div>
  <div id="cur-ring"></div>

  <!-- LOADER -->
  <div id="loader">
    <div class="loader-label">Running background check on &nbsp;—&nbsp; Arvind Choudhary</div>
    <div class="loader-bar-wrap"><div id="loader-bar"></div></div>
    <div class="loader-bottom">
      <div class="loader-name" id="loader-name">ARVIND<br>CHOUDHARY</div>
      <div id="loader-count">00</div>
    </div>
  </div>

  <div id="main">

    <nav>
      <a href="#hero" class="nav-logo">AC<span>.</span></a>
      <ul class="nav-links">
        <li><a href="#about"><span class="t1">About</span><span class="t2">About</span></a></li>
        <li><a href="#skills"><span class="t1">Skills</span><span class="t2">Skills</span></a></li>
        <li><a href="#experience"><span class="t1">Work</span><span class="t2">Work</span></a></li>
        <li><a href="#open"><span class="t1">Hire Me</span><span class="t2">Hire Me</span></a></li>
      </ul>
    </nav>

    <!-- HERO -->
    <section id="hero">
      <div class="hero-top">
        <div class="hero-top-label">Risk &amp; Compliance Analyst<br>Bangalore, India — 2026</div>
        <div class="hero-available"><div class="avail-dot"></div>Open to Work</div>
      </div>
      <div class="hero-headline">
        <div class="hl-line hl-1"><span class="hl-inner hl-sans">STOPPING</span></div>
        <div class="hl-line hl-2"><span class="hl-inner hl-serif">Financial Crime</span></div>
        <div class="hl-line hl-3"><span class="hl-inner hl-outline">Since 2023.</span></div>
      </div>
      <div class="hero-bottom">
        <div class="hb-stat"><div class="hb-num">500+</div><div class="hb-label">Cases per month</div></div>
        <div class="hb-stat"><div class="hb-num">98%+</div><div class="hb-label">SLA adherence rate</div></div>
        <div class="hb-stat"><div class="hb-num">2+</div><div class="hb-label">Years experience</div></div>
        <div class="hb-stat"><div class="hb-num">0</div><div class="hb-label">Critical misses, ever</div></div>
      </div>
    </section>

    <!-- SKILLS — 2 scrolling coloured-card rows -->
    <section id="skills">
      <div class="skills-eyebrow">What I do — Core competencies</div>

      <div class="scroll-row">
        <div class="scroll-track go-left">
          <div class="sk sk-org"><span class="sk-tag">Core</span><div><div class="sk-name">AML</div><div class="sk-desc">I find the money before it disappears. Usually.</div></div></div>
          <div class="sk sk-dark"><span class="sk-tag">Daily</span><div><div class="sk-name">KYC / KYB</div><div class="sk-desc">I know who you are, even if you'd rather I didn't.</div></div></div>
          <div class="sk sk-amb"><span class="sk-tag">50+ /qtr</span><div><div class="sk-name">PEP Screening</div><div class="sk-desc">Politicians make me nervous. Professionally speaking.</div></div></div>
          <div class="sk sk-red"><span class="sk-tag">Global</span><div><div class="sk-name">Sanctions</div><div class="sk-desc">Some watchlists are worth checking twice. Or daily.</div></div></div>
          <div class="sk sk-dk2"><span class="sk-tag">High Risk</span><div><div class="sk-name">EDD / CDD</div><div class="sk-desc">I dig deeper than your doctor. And I take notes.</div></div></div>
          <div class="sk sk-org"><span class="sk-tag">Structure</span><div><div class="sk-name">UBO Analysis</div><div class="sk-desc">Following the ownership trail wherever it hides.</div></div></div>
          <div class="sk sk-dark"><span class="sk-tag">Intel</span><div><div class="sk-name">Tx Monitoring</div><div class="sk-desc">Spotting irregular patterns before they become incidents.</div></div></div>
          <div class="sk sk-amb"><span class="sk-tag">Output</span><div><div class="sk-name">Risk Reporting</div><div class="sk-desc">Making scary compliance data look like nice charts.</div></div></div>
          <!-- duplicated for seamless loop -->
          <div class="sk sk-org"><span class="sk-tag">Core</span><div><div class="sk-name">AML</div><div class="sk-desc">I find the money before it disappears. Usually.</div></div></div>
          <div class="sk sk-dark"><span class="sk-tag">Daily</span><div><div class="sk-name">KYC / KYB</div><div class="sk-desc">I know who you are, even if you'd rather I didn't.</div></div></div>
          <div class="sk sk-amb"><span class="sk-tag">50+ /qtr</span><div><div class="sk-name">PEP Screening</div><div class="sk-desc">Politicians make me nervous. Professionally speaking.</div></div></div>
          <div class="sk sk-red"><span class="sk-tag">Global</span><div><div class="sk-name">Sanctions</div><div class="sk-desc">Some watchlists are worth checking twice. Or daily.</div></div></div>
          <div class="sk sk-dk2"><span class="sk-tag">High Risk</span><div><div class="sk-name">EDD / CDD</div><div class="sk-desc">I dig deeper than your doctor. And I take notes.</div></div></div>
          <div class="sk sk-org"><span class="sk-tag">Structure</span><div><div class="sk-name">UBO Analysis</div><div class="sk-desc">Following the ownership trail wherever it hides.</div></div></div>
          <div class="sk sk-dark"><span class="sk-tag">Intel</span><div><div class="sk-name">Tx Monitoring</div><div class="sk-desc">Spotting irregular patterns before they become incidents.</div></div></div>
          <div class="sk sk-amb"><span class="sk-tag">Output</span><div><div class="sk-name">Risk Reporting</div><div class="sk-desc">Making scary compliance data look like nice charts.</div></div></div>
        </div>
      </div>

      <div class="scroll-row">
        <div class="scroll-track go-right">
          <div class="sk sk-amb"><span class="sk-tag">Certified</span><div><div class="sk-name">WorldCheck</div><div class="sk-desc">Thomson Reuters certified. My mum is very proud.</div></div></div>
          <div class="sk sk-dark"><span class="sk-tag">Practitioner</span><div><div class="sk-name">LexisNexis</div><div class="sk-desc">Adverse media, adverse situations — I check all three.</div></div></div>
          <div class="sk sk-red"><span class="sk-tag">Advanced</span><div><div class="sk-name">Excel</div><div class="sk-desc">VLOOKUP, pivots, KPI dashboards. The holy trinity.</div></div></div>
          <div class="sk sk-org"><span class="sk-tag">Growing</span><div><div class="sk-name">SQL</div><div class="sk-desc">Getting there. Slowly but surely. Course in progress.</div></div></div>
          <div class="sk sk-dk2"><span class="sk-tag">Regulatory</span><div><div class="sk-name">AML Policy</div><div class="sk-desc">Helped draft 2 internal policy updates. Both still live.</div></div></div>
          <div class="sk sk-amb"><span class="sk-tag">Soft</span><div><div class="sk-name">Stakeholder Comms</div><div class="sk-desc">Translating risk-speak into things people actually act on.</div></div></div>
          <div class="sk sk-dark"><span class="sk-tag">Process</span><div><div class="sk-name">Workflow Design</div><div class="sk-desc">Cut turnaround by 25% without touching headcount.</div></div></div>
          <div class="sk sk-red"><span class="sk-tag">Docs</span><div><div class="sk-name">Audit Trails</div><div class="sk-desc">Everything documented. Everything defensible. Always.</div></div></div>
          <!-- duplicate -->
          <div class="sk sk-amb"><span class="sk-tag">Certified</span><div><div class="sk-name">WorldCheck</div><div class="sk-desc">Thomson Reuters certified. My mum is very proud.</div></div></div>
          <div class="sk sk-dark"><span class="sk-tag">Practitioner</span><div><div class="sk-name">LexisNexis</div><div class="sk-desc">Adverse media, adverse situations — I check all three.</div></div></div>
          <div class="sk sk-red"><span class="sk-tag">Advanced</span><div><div class="sk-name">Excel</div><div class="sk-desc">VLOOKUP, pivots, KPI dashboards. The holy trinity.</div></div></div>
          <div class="sk sk-org"><span class="sk-tag">Growing</span><div><div class="sk-name">SQL</div><div class="sk-desc">Getting there. Slowly but surely. Course in progress.</div></div></div>
          <div class="sk sk-dk2"><span class="sk-tag">Regulatory</span><div><div class="sk-name">AML Policy</div><div class="sk-desc">Helped draft 2 internal policy updates. Both still live.</div></div></div>
          <div class="sk sk-amb"><span class="sk-tag">Soft</span><div><div class="sk-name">Stakeholder Comms</div><div class="sk-desc">Translating risk-speak into things people actually act on.</div></div></div>
          <div class="sk sk-dark"><span class="sk-tag">Process</span><div><div class="sk-name">Workflow Design</div><div class="sk-desc">Cut turnaround by 25% without touching headcount.</div></div></div>
          <div class="sk sk-red"><span class="sk-tag">Docs</span><div><div class="sk-name">Audit Trails</div><div class="sk-desc">Everything documented. Everything defensible. Always.</div></div></div>
        </div>
      </div>
    </section>

    <!-- ABOUT -->
    <section id="about">
      <div class="about-inner">
        <div class="about-grid">
          <div class="about-left reveal">
            <div class="eyebrow-dark">About me</div>
            <h2 class="about-heading">Precision<br>under <span class="acc">pressure.</span></h2>
            <div class="about-bio">
              <p>I'm <strong>Arvind Choudhary</strong> — a Risk &amp; Compliance Analyst with 2+ years of experience making sure financial crime doesn't get comfortable. Based in Bangalore, operating inside a regulated fintech environment where <strong>every case matters</strong> and missing one is not an option.</p>
              <p>I've processed <strong>500+ risk profiles every month</strong> — screening individuals and corporates for fraud signals, opaque ownership structures, and irregular transaction patterns — while holding a 98%+ SLA adherence rate and a zero miss-rate on critical escalations across 24 consecutive months.</p>
              <p>I'm not looking for any compliance job. I'm looking for a <strong>global MNC tech company</strong> where scale and consequence demand the most rigorous financial crime prevention. That's where I belong.</p>
            </div>
            <div class="about-chips">
              <span class="chip-dark">Bangalore, India</span>
              <span class="chip-dark">B.Com — Adarsh Group</span>
              <span class="chip-dark">Remote / Hybrid welcome</span>
            </div>
          </div>
          <div class="about-right reveal d2">
            <div class="stat-2x2">
              <div class="sbox sbox-org"><div class="sbox-num">500+</div><div class="sbox-label">Cases / Month</div></div>
              <div class="sbox sbox-ink"><div class="sbox-num">98%</div><div class="sbox-label">SLA Rate</div></div>
              <div class="sbox sbox-amb"><div class="sbox-num">50+</div><div class="sbox-label">PEP Matches / Qtr</div></div>
              <div class="sbox sbox-red"><div class="sbox-num">0</div><div class="sbox-label">Critical Misses</div></div>
            </div>
            <div class="sbox-wide">
              <div class="sbox-wide-text">Authored <strong>bi-weekly compliance decks</strong> that drove 2 internal policy changes</div>
              <div class="sbox-wide-num">2×</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- EXPERIENCE -->
    <section id="experience">
      <div class="exp-inner">
        <div class="exp-top-row reveal">
          <h2 class="exp-heading">The <span class="acc">Track</span><br>Record.</h2>
          <p class="exp-intro">Two years of precision in a live fintech compliance environment. Zero misses. Multiple process improvements that leadership noticed.</p>
        </div>
        <div class="timeline">
          <div class="tl-item reveal">
            <div class="tl-left">
              <div class="tl-date">2023 — 2025</div>
              <div class="tl-co">Virtuent Technologies<br>Bangalore, India</div>
            </div>
            <div class="tl-right">
              <div class="tl-role">Risk &amp; Compliance Analyst<br><span style="color:var(--orange);font-size:.65em;font-family:'DM Sans',sans-serif;font-weight:400">— Financial Crime Prevention</span></div>
              <div class="tl-body">
                <p>Screened <strong>500+ customer profiles monthly</strong> for financial crime indicators — fraud signals, opaque ownership, irregular transactions — holding <span class="hi">98%+ SLA adherence for 24 straight months</span>. Executed EDD using WorldCheck and LexisNexis, cutting escalation resolution time by <span class="hi">40%</span>. Identified and escalated <span class="hi">50+ confirmed PEP/sanctions matches per quarter</span> — zero miss-rate across the entire tenure.</p>
                <p style="margin-top:12px">Drove a <span class="hi">25% reduction in case turnaround time</span> and a <span class="hi">30% increase in team throughput</span> through process redesign. Authored bi-weekly leadership decks that directly influenced 2 internal policy updates.</p>
              </div>
              <div class="tl-metrics">
                <div class="tm"><div class="tm-num">25%</div><div class="tm-label">Faster Turnaround</div></div>
                <div class="tm"><div class="tm-num">30%</div><div class="tm-label">Team Throughput</div></div>
                <div class="tm"><div class="tm-num">40%</div><div class="tm-label">Faster Escalations</div></div>
              </div>
              <div class="tl-tags">
                <span class="tl-tag">AML / KYC</span><span class="tl-tag">PEP Screening</span><span class="tl-tag">EDD / CDD</span>
                <span class="tl-tag">Sanctions</span><span class="tl-tag">WorldCheck</span><span class="tl-tag">LexisNexis</span>
                <span class="tl-tag">Stakeholder Reporting</span><span class="tl-tag">UBO Analysis</span>
              </div>
            </div>
          </div>
        </div>
        <div class="certs reveal d1">
          <div class="cert-box"><div class="cert-ico">🛡️</div><div class="cert-name">WorldCheck (Thomson Reuters)</div><div class="cert-sub">Certified Practitioner — active across full 2-year tenure</div></div>
          <div class="cert-box"><div class="cert-ico">🔍</div><div class="cert-name">LexisNexis Risk Intelligence</div><div class="cert-sub">Practitioner-level — adverse media &amp; regulatory screening</div></div>
          <div class="cert-box"><div class="cert-ico">📊</div><div class="cert-name">SQL &amp; Advanced Excel</div><div class="cert-sub">Upskilling via Coursera · VLOOKUP, pivots, KPI dashboards</div></div>
        </div>
      </div>
    </section>

    <!-- OPEN TO WORK -->
    <section id="open">
      <div class="open-inner">
        <div class="open-top">
          <div>
            <div class="open-badge"><div class="open-pulse"></div>Available Now</div>
            <h2 class="open-heading">Ready to<br>protect <em>your</em><br>platform.</h2>
          </div>
          <div class="open-right-col reveal d2">
            <div class="open-desc">
              <p>Two years of building precision in fintech compliance. Now looking for the <strong>next level</strong> — a global MNC tech company where high-velocity transactions demand the most rigorous fraud prevention at scale.</p>
              <p>I bring deep expertise in <strong>AML, KYC/EDD, PEP &amp; sanctions screening</strong>, a zero critical-miss record, and the ability to communicate risk clearly at every level. Bangalore-based. Remote/relocation negotiable.</p>
            </div>
          </div>
        </div>
        <div class="open-roles reveal">
          <div class="open-role">Risk Analyst <span>↗</span></div>
          <div class="open-role">Compliance Analyst <span>↗</span></div>
          <div class="open-role">AML / KYC Analyst <span>↗</span></div>
          <div class="open-role">Financial Crime Analyst <span>↗</span></div>
        </div>
        <div class="open-contacts reveal d2">
          <div class="contact-row">
            <div class="contact-label">Email</div>
            <a href="mailto:arvindkumarsolanki001@gmail.com" class="contact-val">arvindkumarsolanki001@gmail.com</a>
            <div class="contact-sub">100% chance I read it</div>
          </div>
          <div class="contact-row">
            <div class="contact-label">LinkedIn</div>
            <a href="https://linkedin.com/in/arvind-choudhary-ad001" target="_blank" class="contact-val">linkedin.com/in/arvind-choudhary-ad001</a>
            <div class="contact-sub">Serious me</div>
          </div>
          <div class="contact-row">
            <div class="contact-label">Phone</div>
            <a href="tel:+917026384228" class="contact-val">+91 70 2638 4228</a>
            <div class="contact-sub">90% chance I pick up</div>
          </div>
        </div>
      </div>
    </section>

    <footer>
      <div class="footer-logo">ARVIND CHOUDHARY</div>
      <div class="footer-right">© 2026 — Bangalore, India</div>
    </footer>

  </div>

  <script>
  // LOADER
  (function() {
    const countEl = document.getElementById('loader-count');
    const barEl   = document.getElementById('loader-bar');
    const nameEl  = document.getElementById('loader-name');
    const loader  = document.getElementById('loader');
    let n = 0;
    const interval = setInterval(() => {
      n++;
      countEl.textContent = String(n).padStart(2, '0');
      barEl.style.width   = n + '%';
      if (n === 40) nameEl.classList.add('show');
      if (n >= 100) {
        clearInterval(interval);
        setTimeout(() => {
          loader.classList.add('done');
          document.body.classList.add('loaded');
        }, 300);
      }
    }, 18);
  })();

  // CURSOR
  const curDot  = document.getElementById('cur');
  const curRing = document.getElementById('cur-ring');
  let mx = 0, my = 0, rx = 0, ry = 0;
  document.addEventListener('mousemove', e => {
    mx = e.clientX; my = e.clientY;
    curDot.style.left = mx + 'px';
    curDot.style.top  = my + 'px';
  });
  (function lerpRing() {
    rx += (mx - rx) * 0.1;
    ry += (my - ry) * 0.1;
    curRing.style.left = rx + 'px';
    curRing.style.top  = ry + 'px';
    requestAnimationFrame(lerpRing);
  })();
  document.querySelectorAll('a, .sk, .sbox, .tl-item, .cert-box, .open-role, .contact-val').forEach(el => {
    el.addEventListener('mouseenter', () => document.body.classList.add('hov'));
    el.addEventListener('mouseleave', () => document.body.classList.remove('hov'));
  });

  // SCROLL REVEAL
  const io = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('on'); io.unobserve(e.target); } });
  }, { threshold: 0.1 });
  document.querySelectorAll('.reveal').forEach(el => io.observe(el));
  </script>
</body>
</html>
