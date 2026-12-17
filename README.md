<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Nehimi Gulufa | Software Engineer</title>
<meta name="claude:search" content="Personal portfolio for Nehimi Gulufa, a full-stack and mobile software engineer from Ethiopia. Shows a hero with links, an about section, three projects and a skills grid. Dark navy design with indigo accents; works like a developer portfolio or resume page.">
<style>
:root{--bg:#0b1020;--panel:#111833;--line:#232c52;--text:#f1f4ff;--mute:#aab3d6;--accent:#6366f1;--accent2:#8b5cf6;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
:root[data-theme="light"]{--bg:#f5f7ff;--panel:#fff;--line:#d9def5;--text:#10173a;--mute:#4b5578}
@media (prefers-color-scheme:light){:root:not([data-theme="dark"]){--bg:#f5f7ff;--panel:#fff;--line:#d9def5;--text:#10173a;--mute:#4b5578}}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:70px}
body{margin:0;background:var(--bg);color:var(--text);font-family:Inter,system-ui,-apple-system,"Segoe UI",sans-serif;line-height:1.5}
a{color:inherit;text-decoration:none}
.wrap{max-width:1200px;margin:0 auto;padding:0 24px}
nav{position:sticky;top:0;z-index:5;background:var(--bg);border-bottom:1px solid var(--line)}
nav .wrap{display:flex;align-items:center;gap:28px;height:60px}
nav .links{display:flex;gap:26px;flex:1;margin-left:24px}
nav .links a{color:var(--mute);padding:6px 0}
nav .links a:hover{color:var(--text)}
.btn{background:linear-gradient(90deg,var(--accent),var(--accent2));color:#fff;padding:9px 18px;border-radius:999px;font-weight:600;font-size:14px}
.theme{background:none;border:1px solid var(--line);color:var(--text);border-radius:8px;padding:6px 10px;cursor:pointer;font-size:14px}
.hero{padding:48px 0;background:radial-gradient(900px 300px at 80% 20%,rgba(99,102,241,.25),transparent)}
.hero .wrap{display:flex;gap:40px;align-items:center;flex-wrap:wrap}
.avatar{width:200px;height:200px;border-radius:50%;border:5px solid var(--accent);display:grid;place-items:center;font-size:64px;font-weight:700;background:var(--panel);flex:none}
h1{font-size:clamp(34px,6vw,56px);margin:0;line-height:1.1}
.role{font-size:clamp(18px,2.6vw,26px);margin:8px 0}
.meta{color:var(--mute);margin:0 0 16px}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chips a{border:1px solid var(--line);background:var(--panel);padding:7px 14px;border-radius:999px;font-size:14px}
.chips a:hover{border-color:var(--accent)}
.slogan{font-style:italic;font-size:22px;color:var(--mute);margin-left:auto;max-width:220px}
main{padding:36px 0}
.grid{display:grid;grid-template-columns:1fr 2.4fr;gap:40px}
h2{font-size:26px;margin:0 0 14px}
.about p{color:var(--mute)}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:12px;overflow:hidden}
.card .top{height:90px;display:grid;place-items:center;font-size:38px}
.card:nth-child(1) .top{background:linear-gradient(135deg,#1e6fd9,#7cc4ff)}
.card:nth-child(2) .top{background:linear-gradient(135deg,#4a2f1c,#c08a55)}
.card:nth-child(3) .top{background:linear-gradient(135deg,#0b1d4a,#1d4ed8)}
.card .body{padding:14px 16px}
.card h3{margin:0 0 6px;font-size:18px}
.card p{margin:0 0 12px;color:var(--mute);font-size:14px}
.tags{display:flex;flex-wrap:wrap;gap:6px}
.tags span{font-size:12px;padding:3px 10px;border-radius:999px;background:rgba(99,102,241,.2);border:1px solid var(--accent)}
.skills{margin-top:36px}
.skillgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px}
.skill{border-radius:12px;padding:16px;border:1px solid;background:var(--panel)}
.skill h3{margin:0 0 6px;font-size:16px}
.skill p{margin:0;font-size:14px;color:var(--mute)}
.skill:nth-child(1){border-color:#3b82f6}.skill:nth-child(2){border-color:#14b8a6}.skill:nth-child(3){border-color:#f59e0b}.skill:nth-child(4){border-color:#8b5cf6}.skill:nth-child(5){border-color:#22c55e}
footer{border-top:1px solid var(--line);padding:28px 0}
footer .wrap{display:flex;flex-wrap:wrap;gap:16px;align-items:center;justify-content:space-between}
footer h2{margin:0}
@media(max-width:800px){.grid{grid-template-columns:1fr}.slogan{margin-left:0}nav .links{gap:14px;margin-left:0;overflow-x:auto}.btn{display:none}}
</style>
</head>
<body>
<nav><div class="wrap">
<strong>NG</strong>
<div class="links"><a href="#home">Home</a><a href="#projects">Projects</a><a href="#skills">Skills</a><a href="#about">About</a><a href="#contact">Contact</a></div>
<a class="btn" href="mailto:nehimigulufa@gmail.com">Let’s Connect</a>
<button class="theme" id="theme" aria-label="Toggle light or dark theme">Theme</button>
</div></nav>

<header class="hero" id="home"><div class="wrap">
<div class="avatar" aria-label="Profile photo placeholder">NG</div>
<div>
<h1>Nehimi Gulufa</h1>
<p class="role">Software Engineer | Full-Stack &amp; Mobile Developer</p>
<p class="meta">Ethiopia &nbsp;|&nbsp; BSc Software Engineering, Wachemo University (2022–2026)</p>
<div class="chips">
<a href="https://kelegebeya.vercel.app" target="_blank" rel="noopener">Kelegebeya App</a>
<a href="https://www.upwork.com/freelancers/~0157b07d5184f94d7a?p=2131724682086322176" target="_blank" rel="noopener">Upwork</a>
<a href="https://www.linkedin.com/in/nehimi-gulufa-68294b344" target="_blank" rel="noopener">LinkedIn</a>
<a href="https://twitter.com/DevNehimi" target="_blank" rel="noopener">Twitter</a>
<a href="mailto:nehimigulufa@gmail.com">Email</a>
</div></div>
<div class="slogan">Build. Innovate.<br>Make an Impact.</div>
</div></header>

<main><div class="wrap">
<div class="grid">
<section class="about" id="about">
<h2>About</h2>
<p>I build web apps and cross-platform mobile apps with AI features. I like combining solid backends, smart automation, and clean user interfaces.</p>
<p><strong style="color:var(--text)">Languages:</strong><br>Amharic (native), English (fluent)</p>
</section>
<section id="projects">
<h2>Projects</h2>
<div class="cards">
<article class="card"><div class="top">🎓</div><div class="body"><h3>Remedial Class</h3><p>A study app for university entrance exams, with course modules, quizzes, an AI tutor, and Telegram receipt verification.</p><div class="tags"><span>Flutter</span><span>Dart</span><span>Firebase</span><span>Telegram Bot API</span></div></div></article>
<article class="card"><div class="top">☕</div><div class="body"><h3>Dunamis Lounge</h3><p>A campus ordering app with real-time tracking, student wallet top-ups, and an AI barista assistant.</p><div class="tags"><span>Flutter</span><span>Dart</span><span>Riverpod</span></div></div></article>
<article class="card"><div class="top">🔒</div><div class="body"><h3>Free Auth API</h3><p>A production authentication API with email verification, Google OAuth, JWT sessions, and rate limiting.</p><div class="tags"><span>Node.js</span><span>Express</span><span>MongoDB</span><span>Vercel</span></div></div></article>
</div></section>
</div>

<section class="skills" id="skills">
<h2>Skills</h2>
<div class="skillgrid">
<div class="skill"><h3>Mobile</h3><p>Flutter, Dart, Riverpod, Provider</p></div>
<div class="skill"><h3>Frontend</h3><p>React, TypeScript, JavaScript, Tailwind CSS, HTML, CSS</p></div>
<div class="skill"><h3>Backend</h3><p>Node.js, Express, PostgreSQL, MongoDB, Firebase, REST APIs</p></div>
<div class="skill"><h3>AI</h3><p>Prompt engineering, LLM integration, automation</p></div>
<div class="skill"><h3>Tools</h3><p>Git, GitHub, GitLab, VS Code, Postman, Figma</p></div>
</div></section>
</div></main>

<footer id="contact"><div class="wrap">
<div><h2>Contact</h2><a href="mailto:nehimigulufa@gmail.com">nehimigulufa@gmail.com</a></div>
<em style="color:var(--mute)">Let’s build something amazing together!</em>
</div></footer>

<script>
(function(){var r=document.documentElement,b=document.getElementById('theme');
b.addEventListener('click',function(){var dark=r.getAttribute('data-theme')?r.getAttribute('data-theme')==='dark':!matchMedia('(prefers-color-scheme: light)').matches;r.setAttribute('data-theme',dark?'light':'dark')});})();
</script>
</body>
</html>
