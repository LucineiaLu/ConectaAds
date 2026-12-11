# ConectaAds
<!DOCTYPE html>
<html lang="pt-BR" data-theme="light">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#142b50">
<meta name="description" content="Guia digital de boas-vindas aos novos alunos de Análise e Desenvolvimento de Sistemas da Faculdade Senac Contagem.">
<title>CONECTA ADS 2027 | Guia do Calouro</title>
<style>
:root{--navy:#102747;--blue:#2457a6;--cyan:#38c5d9;--purple:#7656bd;--ink:#17243a;--muted:#596b83;--paper:#f5f7fb;--white:#fff;--line:#e3e9f2;--shadow:0 14px 40px rgba(20,43,80,.09);--font-scale:1}
*{box-sizing:border-box}html{font-size:100%;scroll-behavior:smooth}body{margin:0;font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif;color:var(--ink);background:var(--paper);line-height:1.6}button,a{font:inherit}.wrap{width:min(1120px,calc(100% - 40px));margin:auto}
.skip-link{position:fixed;top:8px;left:8px;z-index:30;padding:10px 14px;border-radius:8px;background:#fff;color:var(--navy);font-weight:800;transform:translateY(-160%)}.skip-link:focus{transform:translateY(0)}:focus-visible{outline:3px solid var(--blue);outline-offset:3px;box-shadow:0 0 0 6px #ffbf47}section[id]{scroll-margin-top:88px}.section-head h2,.hero h1{scroll-margin-top:96px}
.accessibility-toolbar{background:#fff;border-bottom:1px solid var(--line);color:var(--ink)}.accessibility-controls{display:flex;align-items:center;justify-content:flex-end;gap:12px;min-height:52px;flex-wrap:wrap}.accessibility-group{display:flex;align-items:center;gap:6px}.accessibility-group strong{font-size:.75rem;white-space:nowrap}.accessibility-group button{min-width:44px;min-height:44px;padding:6px 10px;border:1px solid var(--line);border-radius:8px;background:#fff;color:var(--ink);font-weight:750;cursor:pointer}.accessibility-group button[aria-pressed="true"]{background:var(--blue);border-color:var(--blue);color:#fff}.accessibility-group button:hover:not(:disabled){background:#edf3ff;color:var(--blue)}.accessibility-group button:disabled{opacity:.55;cursor:not-allowed}.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}
header{position:sticky;top:0;z-index:10;background:rgba(255,255,255,.94);backdrop-filter:blur(12px);border-bottom:1px solid var(--line)}.top{height:76px;display:flex;align-items:center;justify-content:space-between;gap:24px}.brand{display:flex;align-items:center;gap:12px;text-decoration:none;color:var(--ink)}.brandmark{width:43px;height:43px;border-radius:13px;background:linear-gradient(135deg,var(--blue),var(--purple));display:grid;place-items:center;color:white;font-weight:900;font-size:22px}.brand strong{display:block;letter-spacing:.06em;font-size:.9375rem}.brand small{display:block;color:var(--muted);font-size:.625rem;letter-spacing:.12em}.nav{display:flex;gap:5px;align-items:center}.nav a{padding:9px 11px;border-radius:9px;text-decoration:none;color:#43516a;font-size:.8125rem;font-weight:650}.nav a:hover,.nav a.active{background:#edf3ff;color:var(--blue)}.menu{display:none;min-height:44px;min-width:44px;border:1px solid var(--line);background:white;border-radius:9px;padding:8px 12px}
.hero{padding:82px 0 72px;background:radial-gradient(circle at 82% 22%,rgba(56,197,217,.28),transparent 25%),radial-gradient(circle at 75% 90%,rgba(118,86,189,.35),transparent 28%),linear-gradient(120deg,#102747,#1c4278 62%,#443d83);color:white;overflow:hidden;position:relative}.hero:after{content:"</>";position:absolute;right:8%;top:16%;font-size:clamp(100px,20vw,230px);font-weight:900;color:rgba(255,255,255,.055);letter-spacing:-.12em}.hero-content{position:relative;z-index:1;max-width:730px}.eyebrow{font-size:.75rem;font-weight:800;letter-spacing:.17em;text-transform:uppercase;color:#8ee9f1}.hero h1{font-size:clamp(2.625rem,calc(7vw * var(--font-scale)),4.75rem);line-height:1.02;letter-spacing:-.055em;margin:17px 0}.hero h1 span{color:#8ee9f1}.hero p{font-size:1.125rem;color:#e0e9f8;max-width:620px}.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:28px}.btn{display:inline-flex;align-items:center;justify-content:center;border:0;border-radius:11px;padding:13px 18px;font-weight:750;text-decoration:none;cursor:pointer;transition:.2s}.btn.primary{background:#fff;color:#16345f}.btn.ghost{border:1px solid rgba(255,255,255,.5);color:white;background:transparent}.btn:hover{transform:translateY(-2px)}.hero-note{margin-top:34px;color:#c5d7ef;font-size:.75rem}
.boot-terminal{width:min(620px,100%);margin-top:30px;padding:20px 22px;border:1px solid rgba(142,233,241,.28);border-radius:14px;background:rgba(7,24,48,.72);box-shadow:0 18px 42px rgba(5,18,38,.24);font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,"Liberation Mono",monospace;font-size:.8125rem;line-height:1.7;color:#d8e5f5;backdrop-filter:blur(8px)}.boot-terminal pre{margin:0;white-space:pre-wrap}.boot-terminal .command{color:#fff}.boot-terminal .loading{color:#8ee9f1}.boot-terminal .ok{color:#72d7b6}.boot-terminal .welcome{color:#fff;font-weight:700}.boot-cursor{display:inline-block;width:.58em;height:1.05em;margin-left:.18em;vertical-align:-.16em;background:#8ee9f1;animation:blink .9s steps(1,end) infinite}@keyframes blink{50%{opacity:0}}
section{padding:76px 0}.section-head{max-width:700px;margin-bottom:30px}.kicker{color:var(--blue);font-size:.6875rem;letter-spacing:.16em;font-weight:850;text-transform:uppercase}.section-head h2{font-size:clamp(1.8125rem,calc(4vw * var(--font-scale)),2.6875rem);letter-spacing:-.04em;line-height:1.12;margin:9px 0 12px}.section-head p{color:var(--muted);margin:0}.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:17px}.card{background:white;border:1px solid var(--line);border-radius:17px;padding:23px;box-shadow:0 5px 20px rgba(20,43,80,.035)}.icon{width:48px;height:48px;border-radius:14px;background:#edf4ff;display:grid;place-items:center;font-size:24px;margin-bottom:16px}.card h3{margin:0 0 8px;font-size:1.125rem}.card p{margin:0;color:var(--muted);font-size:.875rem}.intro-band{background:#eaf2ff;border:1px solid #dbe8fc;border-radius:20px;padding:28px;display:flex;align-items:center;justify-content:space-between;gap:24px}.intro-band h3{font-size:1.4375rem;margin:0 0 7px}.intro-band p{margin:0;color:#536783;max-width:690px}
.units{display:grid;grid-template-columns:repeat(2,1fr);gap:13px}.unit{background:white;border:1px solid var(--line);border-radius:15px;overflow:hidden}.unit button{width:100%;padding:18px;text-align:left;background:none;border:0;cursor:pointer;display:flex;align-items:center;gap:14px;color:var(--ink)}.unit button:hover{background:#f9fbff}.unit .num{width:40px;height:40px;border-radius:12px;background:#edf4ff;color:var(--blue);display:grid;place-items:center;font-weight:850;flex:none}.unit b{display:block}.unit small{color:var(--muted)}.unit .arrow{margin-left:auto;color:var(--blue);font-size:1.25rem}.unit-detail{display:none;padding:0 18px 18px 72px;color:var(--muted);font-size:.875rem}.unit.open .unit-detail{display:block}.unit-detail strong{color:var(--ink)}.unit-image{display:block;width:100%;height:auto;max-height:210px;object-fit:cover;border-radius:10px;margin-bottom:14px}
.unit-detail h3{margin:0 0 10px;color:var(--ink);font-size:1.125rem}.unit-detail h4{margin:16px 0 6px;color:var(--ink);font-size:1rem}.unit-detail p{margin:0 0 10px}.unit-detail ul,.unit-detail ol{margin:6px 0 12px;padding-left:22px}.example-table{width:100%;margin:12px 0;border-collapse:collapse;text-align:center;color:var(--ink)}.example-table caption{margin-bottom:6px;text-align:left;font-weight:700;color:var(--ink)}.example-table th,.example-table td{padding:8px;border:1px solid var(--line)}.example-table th[scope="row"]{text-align:left;background:#edf4ff}.code-example{max-width:100%;overflow-x:auto;margin:10px 0;padding:12px;border-radius:9px;background:#edf4ff;color:var(--ink);font: .85rem/1.5 Consolas,monospace;white-space:pre}
.steps{counter-reset:step;display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.step{background:white;border:1px solid var(--line);border-radius:16px;padding:21px}.step:before{counter-increment:step;content:"0" counter(step);font-size:.75rem;font-weight:900;color:var(--blue);letter-spacing:.1em}.step h3{margin:9px 0 5px}.step p{font-size:.875rem;color:var(--muted);margin:0}
.guide{display:grid;grid-template-columns:repeat(2,1fr);gap:14px}.tip{display:flex;gap:14px;background:white;border:1px solid var(--line);border-radius:14px;padding:18px}.tip .icon{margin:0;flex:none}.tip h3{margin:0 0 4px;font-size:1rem}.tip p{margin:0;color:var(--muted);font-size:.875rem}
.dictionary{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}.term{background:white;border:1px solid var(--line);border-radius:16px;padding:20px;box-shadow:0 5px 20px rgba(20,43,80,.035)}.term h3{margin:0 0 7px;font-size:1.0625rem;color:var(--blue)}.term p{margin:0;color:var(--muted);font-size:.875rem}
.veterans-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:16px}.veteran-advice{background:white;border:1px solid var(--line);border-radius:17px;padding:22px;box-shadow:0 5px 20px rgba(20,43,80,.035)}.veteran-advice h3{margin:0 0 10px;font-size:1.125rem}.veteran-advice p{margin:0 0 10px;color:var(--muted);font-size:.875rem}.veteran-advice p:last-child{margin-bottom:0}.veteran-advice strong{color:var(--ink)}.veteran-advice ul{margin:8px 0 12px;padding-left:20px;color:var(--muted);font-size:.875rem}.veteran-advice blockquote{margin:14px 0 0;padding:12px 14px;border-left:4px solid var(--cyan);border-radius:0 10px 10px 0;background:#edf7fb;color:#43516a;font-size:.875rem}.veteran-advice blockquote footer{margin-top:6px;padding:0;background:none;color:var(--muted);font-size:.75rem}.final-advice{margin-top:18px;padding:24px;border-radius:18px;background:linear-gradient(130deg,#142e55,#284d87);color:white}.final-advice h3{margin:0 0 12px}.final-advice blockquote{margin:0;font-size:1.0625rem;line-height:1.7}
.dictionary{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}.term{background:white;border:1px solid var(--line);border-radius:16px;padding:20px;box-shadow:0 5px 20px rgba(20,43,80,.035)}.term h3{margin:0 0 7px;font-size:1.0625rem;color:var(--blue)}.term p{margin:0;color:var(--muted);font-size:.875rem}
.quizbox{background:linear-gradient(130deg,#142e55,#284d87);border-radius:20px;padding:30px;color:white;max-width:760px}.quizmeta{display:flex;justify-content:space-between;color:#c8d8ee;font-size:.75rem;font-weight:750}.progress{height:7px;background:rgba(255,255,255,.2);border-radius:9px;margin:12px 0 24px;overflow:hidden}.progress span{display:block;height:100%;background:var(--cyan);width:20%;transition:.2s}.quizbox h3{font-size:1.375rem;margin:0 0 18px}.answers{display:grid;gap:9px}.answers button{border:1px solid rgba(255,255,255,.35);background:rgba(255,255,255,.08);color:white;padding:12px 14px;border-radius:10px;text-align:left;cursor:pointer}.answers button:hover:not(:disabled){background:rgba(255,255,255,.18)}.answers button:disabled{cursor:default}.answers button.correct{background:#176b57;border-color:#54d6ad}.answers button.wrong{background:#803d50;border-color:#f49aaa}.feedback{min-height:27px;margin:13px 0 0;color:#ccecf1;font-size:.875rem}.quiz-next{margin-top:12px;background:#fff;color:#17345e;display:none}
.quiz-tabs{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:16px}.quiz-tab{min-height:44px;border:1px solid var(--line);background:white;color:#43516a;border-radius:10px;padding:10px 8px;font-size:.75rem;font-weight:800;cursor:pointer}.quiz-tab.active{background:var(--blue);border-color:var(--blue);color:white}.quiz-tab:hover{transform:translateY(-1px)}
.faq{max-width:820px}.faq details{background:white;border:1px solid var(--line);border-radius:12px;padding:16px 18px;margin-bottom:10px}.faq summary{font-weight:750;cursor:pointer}.faq details p,.faq details li{color:var(--muted);font-size:.875rem}.faq details p{margin-bottom:0}
footer{background:#102747;color:white;padding:38px 0}.foot{display:flex;justify-content:space-between;align-items:center;gap:20px}.foot p{color:#b9c9df;font-size:.8125rem;margin:5px 0 0}.foot strong{letter-spacing:.08em}
@media(max-width:850px){.nav{display:none;position:absolute;top:100%;left:0;right:0;background:white;padding:12px 20px 18px;border-bottom:1px solid var(--line);flex-wrap:wrap}.nav.show{display:flex}.menu{display:block}.grid{grid-template-columns:repeat(2,1fr)}.steps{grid-template-columns:repeat(2,1fr)}.dictionary,.veterans-grid{grid-template-columns:repeat(2,1fr)}}
@media(max-width:600px){.wrap{width:min(100% - 28px,1120px)}.top{height:68px}.hero{padding:62px 0 55px}.hero p{font-size:1rem}.hero:after{right:0;top:40%}section{padding:55px 0}.grid,.units,.steps,.guide,.dictionary,.veterans-grid{grid-template-columns:1fr}.intro-band,.foot{align-items:flex-start;flex-direction:column}.card{padding:19px}.quizbox{padding:22px}.unit-detail{padding-left:72px}.quiz-tabs{grid-template-columns:repeat(2,1fr)}}
@media(max-width:600px){section[id]{scroll-margin-top:78px}}
@media print{header,.actions,.quiz-next{display:none!important}.hero{print-color-adjust:exact}.card,.unit,.tip{break-inside:avoid}}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}*,*::before,*::after{animation-duration:.01ms!important;animation-iteration-count:1!important;scroll-behavior:auto!important;transition-duration:.01ms!important}}

.photo-strip{padding:30px 0 12px;background:#fff}.photo-grid{display:grid;grid-template-columns:1.25fr 1fr 1fr;gap:16px}.photo-card{margin:0;overflow:hidden;border-radius:17px;background:#eef3fa;border:1px solid var(--line);box-shadow:var(--shadow)}.photo-card img{display:block;width:100%;height:220px;object-fit:cover;transition:transform .35s}.photo-card:hover img{transform:scale(1.035)}.photo-card figcaption{padding:12px 15px;color:#43516a;font-size:.8125rem;font-weight:700}.photo-card figcaption a{display:block;margin-top:3px;font-size:.75rem;font-weight:500;color:var(--muted);text-decoration:none}.photo-card figcaption a:hover{text-decoration:underline}.photo-intro{display:flex;align-items:end;justify-content:space-between;gap:20px;margin-bottom:16px}.photo-intro h2{margin:0;font-size:1.0625rem;color:var(--navy)}.photo-intro span{font-size:.75rem;color:var(--muted)}
@media(max-width:700px){.photo-grid{grid-template-columns:1fr}.photo-card img{height:210px}.photo-intro{align-items:flex-start;flex-direction:column;gap:4px}}

.senac-links{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.senac-link{display:flex;flex-direction:column;align-items:flex-start;gap:10px;padding:22px;background:#fff;border:1px solid var(--line);border-radius:16px;text-decoration:none;color:var(--ink);box-shadow:0 5px 20px rgba(20,43,80,.035);transition:.2s}.senac-link:hover{transform:translateY(-3px);border-color:#b8cbed;box-shadow:var(--shadow)}.senac-link .icon{margin:0}.senac-link h3{margin:0;font-size:1.0625rem}.senac-link p{margin:0;color:var(--muted);font-size:.8125rem}.senac-link .go{margin-top:auto;color:var(--blue);font-size:.8125rem;font-weight:800}.senac-note{margin-top:17px;color:var(--muted);font-size:.75rem}
.senac-location{display:grid;grid-template-columns:minmax(0,.8fr) minmax(0,1.2fr);gap:20px;align-items:stretch;margin:0 0 24px;padding:20px;background:#fff;border:1px solid var(--line);border-radius:16px;box-shadow:var(--shadow)}.senac-location h3{margin:0 0 12px;font-size:1.125rem}.senac-location address{margin:0 0 14px;color:var(--muted);font-size:.9375rem;font-style:normal;line-height:1.6}.senac-location a{color:var(--blue);font-weight:750}.senac-map{display:block;width:100%;min-height:300px;height:100%;border:0;border-radius:11px}
.ads-promo{display:grid;grid-template-columns:minmax(0,1fr) minmax(280px,.8fr);gap:24px;align-items:center;margin:0 0 26px;padding:24px;border-radius:16px;background:linear-gradient(120deg,#0757b8,#12a8e8);color:#fff}.ads-promo h3{margin:0 0 10px;font-size:1.375rem}.ads-promo p{margin:8px 0;line-height:1.5}.ads-promo .promo-institution{font-size:.8125rem;font-weight:800;letter-spacing:.04em;text-transform:uppercase;color:#d9f3ff}.ads-promo .promo-price{font-size:clamp(1.75rem,4vw,2.5rem);font-weight:900;line-height:1.1}.ads-promo .promo-note{font-size:.8125rem;color:#e2f4ff}.ads-promo .promo-contact{font-size:.875rem}.ads-promo a{color:inherit}.ads-promo .promo-cta{display:inline-flex;min-height:44px;align-items:center;justify-content:center;margin-top:8px;padding:10px 15px;border-radius:9px;background:#fff;color:#12366d;font-weight:800;text-decoration:none}.ads-promo .promo-cta:hover{background:#e8f4ff}
.senac-contacts{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px;margin:0 0 24px}.senac-contact{min-width:0;padding:18px;background:#fff;border:1px solid var(--line);border-radius:14px}.senac-contact h4{margin:0 0 10px;font-size:1rem}.senac-contact p{margin:7px 0;color:var(--muted);font-size:.875rem;line-height:1.5}.senac-contact a{color:var(--blue);font-weight:700;overflow-wrap:anywhere}.senac-contact ul{margin:5px 0 0;padding-left:20px;color:var(--muted);font-size:.875rem;line-height:1.7}
.campus-photo{margin:0 0 24px;overflow:hidden;border:1px solid var(--line);border-radius:17px;background:#fff;box-shadow:var(--shadow)}.campus-photo img{display:block;width:100%;height:clamp(220px,38vw,380px);object-fit:cover;object-position:center 55%}.campus-photo figcaption{padding:10px 15px;color:#43516a;font-size:.875rem;font-weight:700}
@media(max-width:700px){.senac-links,.senac-location,.ads-promo{grid-template-columns:1fr}.senac-contacts{grid-template-columns:repeat(2,minmax(0,1fr))}.senac-map{height:320px}}
@media(max-width:480px){.senac-contacts{grid-template-columns:1fr}}
:root[data-theme="dark"]{color-scheme:dark;--navy:#e2eaf5;--blue:#8ab4f8;--cyan:#69d7e8;--purple:#b19bea;--ink:#eef3fa;--muted:#c0cada;--paper:#101722;--white:#1b293b;--line:#39495e;--shadow:0 14px 40px rgba(0,0,0,.24)}
:root[data-theme="dark"] body,:root[data-theme="dark"] .accessibility-toolbar{background:var(--paper);color:var(--ink)}
:root[data-theme="dark"] header,:root[data-theme="dark"] .nav,:root[data-theme="dark"] .menu{background:#1b293b}
:root[data-theme="dark"] .accessibility-group button,:root[data-theme="dark"] .quiz-tab{background:#1b293b;color:var(--ink);border-color:var(--line)}
:root[data-theme="dark"] .accessibility-group button[aria-pressed="true"],:root[data-theme="dark"] .quiz-tab.active{background:var(--blue);border-color:var(--blue);color:#102747}
:root[data-theme="dark"] .accessibility-group button:hover:not(:disabled),:root[data-theme="dark"] .quiz-tab:hover{background:#2a3a50;color:var(--ink)}
:root[data-theme="dark"] .nav a{color:var(--ink)}
:root[data-theme="dark"] .nav a:hover,:root[data-theme="dark"] .nav a.active{background:#2a3a50;color:#fff}
:root[data-theme="dark"] .card,:root[data-theme="dark"] .step,:root[data-theme="dark"] .unit,:root[data-theme="dark"] .term,:root[data-theme="dark"] .tip,:root[data-theme="dark"] .veteran-advice,:root[data-theme="dark"] .faq details,:root[data-theme="dark"] .senac-link,:root[data-theme="dark"] .photo-card{background:#1b293b;color:var(--ink);border-color:var(--line)}
:root[data-theme="dark"] #disciplinas,:root[data-theme="dark"] #guia,:root[data-theme="dark"] #veteranos,:root[data-theme="dark"] #duvidas{background:#141f2e!important}
:root[data-theme="dark"] #senac,:root[data-theme="dark"] .photo-strip{background:var(--paper)!important}
:root[data-theme="dark"] .intro-band{background:#1b2b40;border-color:#39495e}
:root[data-theme="dark"] .intro-band p,:root[data-theme="dark"] .photo-card figcaption{color:var(--muted)}
:root[data-theme="dark"] .icon,:root[data-theme="dark"] .unit .num{background:#293b52;color:#a9c9ff}
:root[data-theme="dark"] .unit button:hover{background:#243449}
:root[data-theme="dark"] .example-table th[scope="row"]{background:#293b52}
:root[data-theme="dark"] .code-example{background:#293b52}
:root[data-theme="dark"] .veteran-advice blockquote{background:#24364b;color:#e4ebf5}
:root[data-theme="dark"] .senac-link .go{color:#a9c9ff}
:root[data-theme="dark"] .senac-location{background:#1b293b;border-color:var(--line)}
:root[data-theme="dark"] .senac-contact{background:#1b293b;border-color:var(--line)}
:root[data-theme="dark"] .campus-photo{background:#1b293b;border-color:var(--line)}
:root[data-theme="dark"] .campus-photo figcaption{color:var(--muted)}
:root[data-theme="dark"] .skip-link{background:#1b293b;color:#fff}
</style>
</head>
<body>
<a class="skip-link" href="#conteudo-principal">Pular para o conteúdo principal</a>
<header><div class="wrap top">
<a class="brand" href="#inicio"><span class="brandmark" aria-hidden="true">C</span><span><strong>CONECTA ADS</strong><small>FACULDADE SENAC CONTAGEM</small></span></a>
<nav class="nav" id="nav" aria-label="Navegação principal"><a href="#inicio" class="active">Início</a><a href="#curso">O curso</a><a href="#disciplinas">Disciplinas</a><a href="#missao">Missão Conecta</a><a href="#guia">Guia do calouro</a><a href="#dicionario">Dicionário TI</a><a href="#veteranos">Veteranos</a><a href="#desafio">Desafio</a><a href="#senac">Links Senac</a><a href="#duvidas">Dúvidas</a></nav>
<button class="menu" id="menu" type="button" aria-controls="nav" aria-expanded="false"><span aria-hidden="true">☰</span> Menu</button>
</div>
<div class="accessibility-toolbar"><div class="wrap accessibility-controls">
<div class="accessibility-group" role="group" aria-label="Tema de cores"><strong>Tema:</strong><button type="button" data-theme-choice="light" aria-pressed="true">Claro</button><button type="button" data-theme-choice="dark" aria-pressed="false">Escuro</button></div>
<div class="accessibility-group" role="group" aria-label="Tamanho do texto"><strong>Texto:</strong><button type="button" id="decreaseText" aria-label="Diminuir tamanho do texto">A−</button><button type="button" id="resetText" aria-label="Restaurar tamanho padrão do texto">Padrão</button><button type="button" id="increaseText" aria-label="Aumentar tamanho do texto">A+</button><span id="textScale" aria-hidden="true">100%</span></div>
<span class="sr-only" id="accessibilityStatus" role="status" aria-live="polite" aria-atomic="true"></span>
</div></div></header>
<main id="conteudo-principal" tabindex="-1">
<section class="hero" id="inicio"><div class="wrap hero-content">
<div class="eyebrow">Sua jornada começa aqui · 2027</div>
<h1 id="inicio-titulo" tabindex="-1">O futuro da tecnologia <span>começa com você.</span></h1>
<p>Seja bem-vindo(a) ao curso de Análise e Desenvolvimento de Sistemas. Explore, experimente e descubra quantas possibilidades existem no universo da tecnologia.</p>
<div class="actions"><a class="btn primary" href="#curso">Conhecer o curso <span aria-hidden="true">→</span></a><a class="btn ghost" href="#desafio">Experimentar um desafio</a></div>
<div class="boot-terminal" role="region" aria-label="Inicialização da turma 2027">
<pre><span class="command">$ conecta --iniciar turma=2027</span>
<span class="loading">› carregando 1º período...</span>
  <span class="ok">✔ UC1 Computação</span>
  <span class="ok">✔ UC2 Banco de dados</span>
  <span class="ok">✔ UC3 Redes</span>
  <span class="ok">✔ UC4 Design</span>
  <span class="ok">✔ UC5 Algoritmos</span>
  <span class="ok">✔ UC6 No-code</span>
<span class="loading">› 6 estações prontas</span>
<span class="welcome">Bem-vindo(a) à ADS!</span>
<span class="command">$ </span><span class="boot-cursor" aria-hidden="true"></span></pre>
</div>
<div class="hero-note">UM GUIA DE BOAS-VINDAS CRIADO POR ALUNOS VETERANOS PARA QUEM ESTÁ COMEÇANDO.</div>
</div></section>
<section class="photo-strip" aria-labelledby="photo-title"><div class="wrap">
<div class="photo-intro"><h2 id="photo-title">Aprender, experimentar e criar juntos.</h2><span>Um pouco do universo que espera por você em ADS.</span></div>
<div class="photo-grid">
<figure class="photo-card"><img src="https://media.www.kent.ac.uk/se/23824/Cybersecurity_1500w.jpg" alt="Estudantes colaborando em uma atividade prática de tecnologia em laboratório" loading="lazy"><figcaption>Aprendizado na prática<a href="https://www.kent.ac.uk/courses/undergraduate/6513/computer-science-artificial-intelligence" target="_blank" rel="noopener">Fonte da imagem: University of Kent (abre em nova aba)</a></figcaption></figure>
<figure class="photo-card"><img src="https://www.haec.gr/images/BSIT.JPG" alt="Estudantes conectando equipamentos em uma aula de redes de computadores" loading="lazy"><figcaption>Redes e conectividade<a href="https://www.haec.gr/en/studies-in-informatics" target="_blank" rel="noopener">Fonte da imagem: HAEC (abre em nova aba)</a></figcaption></figure>
<figure class="photo-card"><img src="https://assets.st-note.com/production/uploads/images/171297496/878c1b0a3f6d627b0e5b42f86c9bc6ff.png" alt="Monitor exibindo código em um ambiente de programação" loading="lazy"><figcaption>Programação e criação<a href="https://note.com/ai__worker/n/n098ca6f0537" target="_blank" rel="noopener">Fonte da imagem: AIworker (abre em nova aba)</a></figcaption></figure>
</div></div></section>
<section id="curso"><div class="wrap">
<div class="section-head"><div class="kicker">Primeiros passos</div><h2>O que é ADS?</h2><p>Análise e Desenvolvimento de Sistemas é uma área da tecnologia voltada a compreender necessidades, planejar soluções e desenvolver sistemas e aplicações que ajudam a resolver problemas do cotidiano.</p></div>
<div class="grid">
<article class="card"><div class="icon" aria-hidden="true">💻</div><h3>Entender a tecnologia</h3><p>Conhecer computadores, programas, equipamentos e os recursos que fazem os sistemas funcionarem.</p></article>
<article class="card"><div class="icon" aria-hidden="true">🧠</div><h3>Resolver problemas</h3><p>Organizar ideias, pensar em etapas e encontrar caminhos para transformar desafios em soluções.</p></article>
<article class="card"><div class="icon" aria-hidden="true">🚀</div><h3>Criar soluções</h3><p>Planejar e construir sistemas, aplicativos e experiências digitais para diferentes necessidades.</p></article>
</div>
</div></section>
<section id="disciplinas" style="background:#eef3fa"><div class="wrap">
<div class="section-head"><div class="kicker">Seu primeiro período</div><h2>Seis portas para o universo da TI</h2><p>Conheça as Unidades Curriculares estudadas pelos veteranos. Selecione cada uma para ver uma explicação simples e uma pequena experiência.</p></div>
<div class="units">
<div class="unit"><button aria-expanded="false" aria-controls="uc-computacao"><span class="num" aria-hidden="true">01</span><span><b>Fundamentos da computação</b><small>Conhecendo os computadores</small></span><span class="arrow" aria-hidden="true">＋</span></button><div class="unit-detail" id="uc-computacao">
<img class="unit-image" src="imagens/uc1-computacao.png" alt="Imagem de aula sobre fundamentos da computação" loading="lazy">
<h3>UC1, Fundamentos da computação: como o computador funciona por dentro</h3>
<p>Pense nesta UC como o "por baixo do capô". Antes de criar aplicativos ou sites, você precisa entender com o que o computador trabalha e como guarda e processa informações.</p>
<h4>A ideia central: tudo vira 0 e 1</h4>
<p>O computador trabalha com dois estados, como um interruptor de luz: ligado (1) ou desligado (0). Textos, fotos, músicas e vídeos são representados por sequências enormes de zeros e uns.</p>
<ul><li>Cada 0 ou 1 é um <strong>bit</strong>.</li><li>Um grupo de 8 bits forma um <strong>byte</strong>, que pode guardar, por exemplo, uma letra.</li></ul>
<h4>Exemplo para quem nunca viu</h4>
<p>No sistema binário, cada posição vale o dobro da anterior. Para escrever o número 10, ligamos as posições 8 e 2 e deixamos as outras desligadas:</p>
<table class="example-table"><caption>Representação do número 10 em binário</caption><tbody>
<tr><th scope="row">Valor da posição</th><td>8</td><td>4</td><td>2</td><td>1</td></tr>
<tr><th scope="row">Bit</th><td>1</td><td>0</td><td>1</td><td>0</td></tr>
</tbody></table>
<p>Assim, <strong>10 = <code>1010</code></strong> em binário, porque 8 + 2 = 10.</p>
<h4>O que mais você aprende na UC1</h4>
<ul><li><strong>Hardware e software:</strong> hardware é a parte física — processador, memória, disco, teclado e tela. Software são os programas que orientam o hardware.</li>
<li><strong>Como as peças se encaixam:</strong> o processador executa instruções; a memória RAM mantém temporariamente os dados em uso; o HD ou SSD guarda arquivos; e os dispositivos de entrada e saída permitem a interação com o computador.</li>
<li><strong>História da computação:</strong> das primeiras máquinas de calcular até os smartphones, para entender como a tecnologia evoluiu.</li>
<li><strong>Sistemas de numeração:</strong> como converter entre decimal, que usamos no cotidiano, e binário.</li></ul>
<h4>Por que isso importa para o curso inteiro</h4>
<p>Esta UC é a base de todo o mapa: qualquer aplicativo, banco de dados ou rede, no fim das contas, funciona sobre bits e hardware. Entender esses fundamentos ajuda a perder o medo da máquina e facilita o aprendizado das outras matérias.</p>
<p><strong>Experimente:</strong> identifique o processador, a memória RAM, o armazenamento e os dispositivos de entrada e saída de um computador.</p>
</div></div>
<div class="unit"><button aria-expanded="false" aria-controls="uc-banco"><span class="num" aria-hidden="true">02</span><span><b>Fundamentos de bancos de dados</b><small>Organizando informações</small></span><span class="arrow" aria-hidden="true">＋</span></button><div class="unit-detail" id="uc-banco">
<img class="unit-image" src="imagens/uc2-banco-de-dados.png" alt="Imagem ilustrativa de banco de dados" loading="lazy">
<h3>UC2, Fundamentos de bancos de dados: como a informação é guardada e organizada</h3>
<p>Pense nesta UC como a "arquitetura do arquivo" de um sistema. Todo aplicativo que lembra de você — seu login, seus pedidos ou suas músicas — precisa guardar essas informações em algum lugar organizado. Esse lugar é o <strong>banco de dados</strong>.</p>
<h4>A ideia central: dados organizados em tabelas</h4>
<p>Imagine uma planilha do Excel. Um banco de dados funciona de forma parecida, mas é feito para organizar e consultar dados com regras, relacionamentos e ferramentas próprias:</p>
<table class="example-table"><caption>Exemplo de uma tabela de alunos</caption>
<thead><tr><th scope="col">ID</th><th scope="col">Nome</th><th scope="col">Telefone</th></tr></thead>
<tbody><tr><th scope="row">1</th><td>Ana</td><td>3199999-1111</td></tr><tr><th scope="row">2</th><td>Bruno</td><td>3198888-2222</td></tr></tbody></table>
<ul><li>Cada <strong>tabela</strong> guarda um assunto, como alunos, produtos ou pedidos.</li>
<li>Cada <strong>coluna</strong> (ou campo) representa um tipo de informação, como nome ou telefone.</li>
<li>Cada <strong>linha</strong> (ou registro) reúne os dados de um item, como os dados da Ana.</li></ul>
<h4>Por que não usar só uma planilha?</h4>
<p>Quando os dados crescem, fica mais fácil encontrar informação repetida, erros ou versões diferentes. Também pode ser difícil controlar o acesso de várias pessoas ao mesmo tempo. Um banco de dados ajuda a organizar isso com regras, permissões e conexões entre tabelas.</p>
<h4>Exemplo de conexão entre tabelas</h4>
<p>Em uma loja, em vez de repetir o nome e o endereço do cliente em cada pedido, a tabela de clientes guarda esses dados uma vez. Cada pedido aponta para o cliente por um número de identificação. Assim, os dados ficam conectados com menos repetição.</p>
<h4>Conceitos que você aprende na UC2</h4>
<ul><li><strong>Modelagem (DER):</strong> planejar o banco com um diagrama entidade-relacionamento, mostrando entidades — como cliente, pedido e produto — e como elas se relacionam.</li>
<li><strong>Chave primária e chave estrangeira:</strong> a chave primária identifica cada registro de forma única; a chave estrangeira conecta um registro a outra tabela.</li>
<li><strong>SQL:</strong> linguagem usada para criar tabelas e inserir, consultar, alterar ou apagar dados. Por exemplo, <code>SELECT nome FROM alunos;</code> pede os nomes registrados na tabela alunos.</li>
<li><strong>Ferramentas:</strong> programas como o DBeaver ajudam a criar, visualizar e consultar bancos de dados na prática.</li></ul>
<h4>Por que isso importa para o curso inteiro</h4>
<p>Quase todo sistema que você vai criar — um cadastro, uma loja ou um aplicativo — precisa guardar dados. A lógica da UC5 decide o que fazer com as informações; o banco de dados ajuda a organizá-las e recuperá-las. Entender dados também é útil em áreas como análise de dados e BI.</p>
<p><strong>Experimente:</strong> pense nos dados que uma biblioteca precisaria guardar sobre livros e empréstimos e imagine como organizá-los em tabelas.</p>
</div></div>
<div class="unit"><button aria-expanded="false" aria-controls="uc-redes"><span class="num" aria-hidden="true">03</span><span><b>Fundamentos em redes de computadores</b><small>Conectando dispositivos</small></span><span class="arrow" aria-hidden="true">＋</span></button><div class="unit-detail" id="uc-redes">
<img class="unit-image" src="imagens/uc3-redes.png" alt="Estudantes em um ambiente de aprendizagem com computadores em rede" loading="lazy">
<h3>UC3, Redes de computadores: como os dispositivos conversam entre si</h3>
<p>Pense nesta UC como o "sistema de correios" da tecnologia. Ela explica como um celular, um computador ou uma TV conseguem trocar informações com outros aparelhos e com a internet.</p>
<h4>A ideia central: dados viajam em pacotes</h4>
<p>Quando você manda uma foto no WhatsApp, ela não viaja inteira de uma vez. Os dados são divididos em pedacinhos chamados <strong>pacotes</strong>. Eles podem seguir caminhos diferentes pela rede e são reunidos novamente quando chegam ao destino — como uma mensagem dividida em várias partes que precisam ser colocadas na ordem certa.</p>
<h4>O caminho de uma mensagem</h4>
<ol><li>Seu <strong>celular</strong> envia a mensagem pelo Wi-Fi.</li>
<li>O <strong>roteador</strong> da sua casa recebe os dados e os encaminha para fora da rede local.</li>
<li>O <strong>provedor de internet</strong> leva os dados até os servidores do WhatsApp.</li>
<li>A resposta faz o caminho até a rede da outra pessoa e chega ao celular dela.</li></ol>
<h4>Conceitos que você aprende na UC3</h4>
<ul><li><strong>Endereço IP:</strong> identifica um dispositivo ou uma interface em uma rede e ajuda a encaminhar os dados ao destino certo, como um endereço ajuda a localizar uma casa.</li>
<li><strong>Roteador e switch:</strong> o roteador encaminha dados entre redes diferentes, como a rede de casa e a internet; o switch conecta aparelhos dentro da mesma rede local.</li>
<li><strong>Internet e Wi-Fi:</strong> Wi-Fi é uma forma sem fio de conectar aparelhos ao roteador. A internet é a rede mundial que interliga muitas redes.</li>
<li><strong>Protocolos:</strong> são regras de comunicação que os dispositivos seguem para trocar dados de forma compreensível.</li>
<li><strong>Tipos de rede:</strong> uma rede local (LAN) conecta dispositivos em lugares como uma casa, escola ou empresa; uma rede ampla (WAN) interliga redes em grandes distâncias. A internet é a maior rede mundial.</li></ul>
<p>Na prática, você também pode usar o <strong>Packet Tracer</strong>, um programa para montar redes virtuais com computadores, roteadores e cabos e observar como os dados circulam.</p>
<h4>Por que isso importa para o curso inteiro</h4>
<p>Quase todo sistema atual depende de redes: aplicativos de delivery, sites de banco e jogos on-line. Entender redes ajuda a investigar por que algo está lento ou não conecta e a compreender como proteger a comunicação.</p>
<p><strong>Experimente:</strong> desenhe o caminho que uma mensagem percorre do seu celular até o de outra pessoa, identificando o roteador e a internet.</p>
</div></div>
<div class="unit"><button aria-expanded="false" aria-controls="uc-design"><span class="num" aria-hidden="true">04</span><span><b>Design de interação</b><small>Criando experiências digitais</small></span><span class="arrow" aria-hidden="true">＋</span></button><div class="unit-detail" id="uc-design">
<img class="unit-image" src="imagens/uc4-design.png" alt="Pessoa trabalhando no design de uma interface em um notebook" loading="lazy">
<h3>UC4, Design de interação: fazer a tecnologia ser fácil de usar</h3>
<p>Pense nesta UC como a "arquitetura e decoração" de um sistema. Um aplicativo pode ter uma ótima lógica e um banco de dados bem organizado, mas, se as pessoas não entendem como usá-lo, podem desistir. O design de interação cuida da <strong>conversa entre a pessoa e a tela</strong>.</p>
<h4>A ideia central: o sistema deve se adaptar às pessoas, não o contrário</h4>
<p>Já aconteceu de você abrir um site e não encontrar o botão de comprar? Ou de um formulário apagar tudo por causa de um erro simples? Esses podem ser sinais de um design de interação ruim. Na UC4, você aprende a pensar em quem vai usar o sistema antes de construí-lo.</p>
<h4>Dois termos que você vai ouvir muito</h4>
<ul><li><strong>UX (experiência do usuário):</strong> como a pessoa percebe o produto durante o uso. É fácil? É rápido? Causa frustração?</li>
<li><strong>UI (interface do usuário):</strong> os elementos com que a pessoa interage e sua apresentação visual, como botões, cores, textos, ícones e menus.</li></ul>
<h4>O caminho de um projeto de design</h4>
<ol><li><strong>Pesquisar:</strong> conversar com quem vai usar o sistema para entender suas necessidades.</li>
<li><strong>Rascunhar (wireframe):</strong> desenhar a estrutura da tela, muitas vezes em preto e branco, para experimentar a organização.</li>
<li><strong>Prototipar:</strong> montar uma versão clicável que simula o aplicativo, sem precisar programá-lo. Na UC, você pode usar o <strong>Figma</strong>.</li>
<li><strong>Testar:</strong> pedir para pessoas usarem o protótipo e observar onde têm dúvidas ou encontram dificuldades.</li>
<li><strong>Ajustar:</strong> corrigir os problemas encontrados antes de investir tempo na programação.</li></ol>
<h4>Outros conceitos da UC4</h4>
<ul><li><strong>Usabilidade:</strong> o quanto um sistema é fácil, eficiente e agradável de usar.</li>
<li><strong>Acessibilidade:</strong> projetar para que pessoas com diferentes habilidades — incluindo pessoas com deficiência visual, auditiva ou motora e pessoas idosas — também consigam usar. As diretrizes WCAG oferecem recomendações para conteúdo acessível na web.</li>
<li><strong>Mapeamento de processos (BPMN):</strong> representar visualmente as etapas de uma atividade para entender como o trabalho acontece antes de criar ou melhorar um sistema.</li></ul>
<h4>Exemplo para quem nunca viu</h4>
<p>Imagine o aplicativo de uma pizzaria. Antes de programá-lo, você desenha as telas: onde fica o cardápio, como escolher o tamanho e onde confirmar o pedido. Depois, monta um protótipo clicável e pede a um amigo para fazer um pedido. Você observa onde ele fica perdido e ajusta o projeto antes de começar a programação.</p>
<h4>Por que isso importa para o curso inteiro</h4>
<p>O design de interação cuida da camada que as pessoas veem e usam. O que você aprende nas outras UCs só tem valor se chegar ao usuário de um jeito claro e acessível. Essa área também abre caminhos profissionais como UX/UI designer, que combina criatividade e raciocínio técnico.</p>
<p><strong>Experimente:</strong> desenhe a tela de um site que ajude um calouro a encontrar informações e peça a alguém para tentar usá-la. Observe o que ficou fácil ou confuso.</p>
</div></div>
<div class="unit"><button aria-expanded="false" aria-controls="uc-algoritmos"><span class="num" aria-hidden="true">05</span><span><b>Algoritmos e estrutura de dados</b><small>Pensando como um programador</small></span><span class="arrow" aria-hidden="true">＋</span></button><div class="unit-detail" id="uc-algoritmos">
<img class="unit-image" src="imagens/uc5-algoritmos.png" alt="Pessoa estudando algoritmos e programação em um computador" loading="lazy">
<h3>UC5, Algoritmos e estrutura de dados: ensinar o computador a resolver problemas</h3>
<p>Pense nesta UC como a "escola de raciocínio" da tecnologia. O computador é rápido, mas não sabe o que fazer sozinho: ele segue instruções <strong>passo a passo e sem ambiguidade</strong>. Aprender a organizar essas instruções é aprender a programar.</p>
<h4>A ideia central: algoritmo é uma receita</h4>
<p>Um algoritmo é uma sequência de instruções para resolver um problema. Você já usa algoritmos no dia a dia, como uma receita de bolo ou o caminho para trocar uma lâmpada. Veja um exemplo para preparar café:</p>
<ol><li>Ferver a água.</li><li>Colocar o pó no filtro.</li><li>Despejar a água quente.</li><li><strong>Se</strong> quiser açúcar, adicionar açúcar.</li><li>Servir.</li></ol>
<p>O passo 4 tem uma <strong>decisão</strong>: dependendo da condição, você faz ou não uma ação. Isso torna o algoritmo mais flexível do que uma lista de tarefas simples.</p>
<h4>Os três blocos básicos de qualquer programa</h4>
<ul><li><strong>Sequência:</strong> executar os passos em uma ordem definida.</li>
<li><strong>Decisão (condição):</strong> fazer algo se uma condição for verdadeira — por exemplo, se a nota for maior ou igual a 7, mostrar "Aprovado".</li>
<li><strong>Repetição (laço):</strong> repetir uma ação sem reescrevê-la — por exemplo, mostrar o nome de cada aluno da turma.</li></ul>
<h4>Exemplo em Python</h4>
<pre class="code-example"><code>nota = 8
if nota &gt;= 7:
    print("Aprovado")
else:
    print("Reprovado")</code></pre>
<p>O programa guarda um valor, compara a nota com 7 e escolhe o que mostrar. Na UC5, você aprende a lógica e escreve códigos simples como esse em Python.</p>
<h4>E a estrutura de dados?</h4>
<p>É uma forma de organizar informações dentro do programa para usá-las com facilidade. Uma das estruturas mais simples é a <strong>lista</strong>:</p>
<pre class="code-example"><code>alunos = ["Ana", "Bruno", "Carla"]</code></pre>
<p>Em vez de criar uma variável para cada aluno, você guarda os nomes juntos e pode percorrer a lista com uma repetição. Mais adiante aparecem outras estruturas, como tabelas e pilhas, adequadas a diferentes problemas.</p>
<h4>Conceitos que você aprende na UC5</h4>
<ul><li><strong>Variáveis:</strong> nomes associados a valores, como nota, idade ou nome.</li>
<li><strong>Fluxograma e pseudocódigo:</strong> maneiras de desenhar ou escrever a lógica antes de programar.</li>
<li><strong>Testar e corrigir erros:</strong> descobrir o que não funcionou como esperado e ajustar o programa — uma habilidade essencial na profissão.</li></ul>
<h4>Por que isso importa para o curso inteiro</h4>
<p>Algoritmos são o coração do desenvolvimento de sistemas. A tela criada na UC4 e os dados organizados na UC2 só funcionam como esperado porque existe uma lógica que decide o que fazer. Entender a lógica também facilita aprender outras linguagens de programação.</p>
<p><strong>Experimente:</strong> escreva os passos de um algoritmo para encontrar uma sala na faculdade; pense no que fazer se a sala estiver vazia ou ocupada.</p>
</div></div>
<div class="unit"><button aria-expanded="false" aria-controls="uc-nocode"><span class="num" aria-hidden="true">06</span><span><b>Desenvolvimento no-code e low-code</b><small>Construindo aplicações visualmente</small></span><span class="arrow" aria-hidden="true">＋</span></button><div class="unit-detail" id="uc-nocode">
<img class="unit-image" src="imagens/uc6-no-code.png" alt="Pessoa criando uma aplicação com ferramentas no-code" loading="lazy">
<h3>UC6, Desenvolvimento no-code e low-code: criar sistemas sem escrever (quase) nenhum código</h3>
<p>Pense nesta UC como a "montagem com blocos de LEGO" da tecnologia. Em vez de escrever código linha por linha, você arrasta, encaixa e configura peças prontas para construir formulários, aplicativos, automações e painéis.</p>
<h4>A ideia central: dois níveis de pouco código</h4>
<ul><li><strong>No-code (sem código):</strong> em geral, você monta a solução visualmente, arrastando e configurando componentes, sem precisar escrever código de programação. É uma forma acessível de criar ferramentas para diferentes necessidades.</li>
<li><strong>Low-code (pouco código):</strong> a maior parte da construção também é visual, mas é possível adicionar um pouco de código ou fórmulas para personalizar o que os componentes prontos não fazem.</li></ul>
<h4>Exemplo para quem nunca viu</h4>
<p>Imagine que uma escola precisa de um sistema para registrar pedidos de empréstimo de notebooks. No desenvolvimento tradicional, seria preciso programar as telas, o banco de dados e a lógica. Com uma ferramenta no-code, você pode:</p>
<ol><li>Montar um <strong>formulário</strong> com nome, turma e data — essa é a tela que a pessoa vai preencher.</li>
<li>Configurar as respostas para serem guardadas automaticamente em uma <strong>tabela</strong>, que funciona como o banco de dados.</li>
<li>Criar uma <strong>automação</strong> que envia um e-mail ao responsável sempre que chegar um pedido — essa é uma regra do sistema.</li></ol>
<p>Com as ferramentas adequadas, é possível montar um protótipo funcional rapidamente, sem escrever código de programação.</p>
<h4>Conceitos que você aprende na UC6</h4>
<ul><li><strong>Formulários, telas e painéis visuais:</strong> montados a partir de componentes prontos.</li>
<li><strong>Automação de fluxos:</strong> regras do tipo "quando acontecer X, faça Y"; por exemplo, ao receber uma resposta, enviar uma mensagem.</li>
<li><strong>Dados, informação e conhecimento:</strong> como organizar dados e transformá-los em informações úteis, inclusive em painéis de BI.</li>
<li><strong>Quando usar e quando não usar:</strong> no-code e low-code podem ser ótimos para protótipos e processos internos. Sistemas muito complexos ou que precisam atender a milhões de usuários podem exigir programação tradicional ou uma combinação de abordagens.</li></ul>
<h4>Por que isso importa para o curso inteiro</h4>
<p>Nesta UC, você combina em pequena escala o que viu nas outras matérias: uma tela pensada para quem vai usar o sistema (UC4), dados organizados em tabelas (UC2) e regras que definem o funcionamento (UC5). Essas ferramentas também ajudam empresas a resolver certos problemas com agilidade e menos custo.</p>
<p><strong>Experimente:</strong> desenhe um formulário simples para pedir o empréstimo de um notebook e pense em qual automação ajudaria a equipe responsável.</p>
</div></div>
</div>
</div></section>
<section id="missao"><div class="wrap">
<div class="section-head"><div class="kicker">Da curiosidade à criação</div><h2>Missão Conecta: do problema à solução</h2><p>Imagine este desafio: como a tecnologia poderia facilitar a vida dos novos alunos da Faculdade Senac Contagem?</p></div>
<div class="intro-band"><div><h3>Uma ideia pode virar um projeto.</h3><p>Pense em um guia digital que reúna informações úteis para quem está chegando. Para criá-lo, podemos combinar computadores, dados, redes, design, lógica e ferramentas de desenvolvimento.</p></div><span aria-hidden="true" style="font-size:54px">💡</span></div>
<div class="steps" style="margin-top:18px">
<article class="step"><h3>Entenda a necessidade</h3><p>Descubra quais informações e dificuldades os novos alunos têm no início do curso.</p></article>
<article class="step"><h3>Organize as informações</h3><p>Defina quais conteúdos o guia precisa apresentar e como serão organizados.</p></article>
<article class="step"><h3>Planeje a experiência</h3><p>Desenhe telas e caminhos simples para encontrar cada informação.</p></article>
<article class="step"><h3>Estruture a lógica</h3><p>Organize as etapas e o comportamento das funcionalidades.</p></article>
<article class="step"><h3>Construa um protótipo</h3><p>Use uma ferramenta visual para transformar a ideia em uma demonstração.</p></article>
<article class="step"><h3>Teste e melhore</h3><p>Peça a alguém para utilizar o protótipo e observe o que pode ficar mais claro.</p></article>
</div>
</div></section>
<section id="guia" style="background:#eef3fa"><div class="wrap">
<div class="section-head"><div class="kicker">Um começo mais tranquilo</div><h2>Guia de sobrevivência do calouro</h2><p>Você não precisa chegar sabendo tudo. Algumas atitudes simples ajudam bastante nessa nova etapa.</p></div>
<div class="guide">
<article class="tip"><div class="icon" aria-hidden="true">📅</div><div><h3>Organize sua rotina</h3><p>Anote horários, prazos e atividades. Reserve momentos para estudar e revisar o conteúdo.</p></div></article>
<article class="tip"><div class="icon" aria-hidden="true">🙋</div><div><h3>Pergunte sem medo</h3><p>Dúvidas fazem parte do aprendizado. Converse com professores e colegas sempre que precisar.</p></div></article>
<article class="tip"><div class="icon" aria-hidden="true">⌨️</div><div><h3>Pratique aos poucos</h3><p>Experimente as ferramentas apresentadas nas aulas e faça pequenos exercícios com frequência.</p></div></article>
<article class="tip"><div class="icon" aria-hidden="true">🤝</div><div><h3>Faça conexões</h3><p>Conheça seus colegas, compartilhe descobertas e participe das atividades da turma.</p></div></article>
<article class="tip"><div class="icon" aria-hidden="true">🌱</div><div><h3>Respeite seu ritmo</h3><p>Você não precisa aprender tudo de uma vez. A evolução acontece passo a passo.</p></div></article>
<article class="tip"><div class="icon" aria-hidden="true">🔐</div><div><h3>Cuide da segurança digital</h3><p>Proteja suas senhas, seus dados pessoais e tenha atenção a links e arquivos desconhecidos.</p></div></article>
</div>
</div></section>
<section id="veteranos" style="background:#eef3fa"><div class="wrap">
<div class="section-head"><div class="kicker">Experiências que deixam caminho</div><h2><span aria-hidden="true">🎓 </span>Conselhos dos Veteranos</h2><p><em>"Se a gente pudesse voltar para o primeiro dia de aula, estes são os conselhos que daríamos para nós mesmos."</em></p></div>
<div class="veterans-grid">
<article class="veteran-advice"><h3><span aria-hidden="true">💡 </span>Conselho #1: Não tenha medo de dizer que não sabe</h3><p>Muitos alunos chegam achando que todos os colegas já programam ou entendem de tecnologia.</p><p>A verdade é que grande parte da turma começa do zero.</p><p><strong>Quanto antes você perguntar, mais rápido aprende.</strong></p><blockquote>"Eu fiquei semanas com vergonha de fazer perguntas e descobri depois que metade da sala tinha a mesma dúvida." <footer>— Veterano de ADS</footer></blockquote></article>
<article class="veteran-advice"><h3><span aria-hidden="true">📚 </span>Conselho #2: Não acumule conteúdo</h3><p>Em ADS, os assuntos se conectam. Se você deixar lógica, banco de dados ou redes para estudar apenas antes da prova, terá mais dificuldade.</p><p><strong>Estude um pouco toda semana.</strong></p></article>
<article class="veteran-advice"><h3><span aria-hidden="true">💻 </span>Conselho #3: Pratique mais do que assiste</h3><p>Assistir videoaulas é importante, mas o aprendizado acontece quando você coloca a mão na massa.</p><ul><li>Faça exercícios;</li><li>Crie pequenos projetos;</li><li>Teste novas ferramentas;</li><li>Experimente errar.</li></ul><blockquote>"Aprendi mais desenvolvendo um projeto simples do que apenas vendo aulas."</blockquote></article>
<article class="veteran-advice"><h3><span aria-hidden="true">🤝 </span>Conselho #4: Faça amizades na turma</h3><p>Um dos maiores recursos da faculdade são os próprios colegas.</p><p>Vocês irão:</p><ul><li>Trocar ideias;</li><li>Resolver exercícios juntos;</li><li>Compartilhar materiais;</li><li>Trabalhar em grupo.</li></ul><p>No mercado de TI, trabalho em equipe é fundamental.</p></article>
<article class="veteran-advice"><h3><span aria-hidden="true">⏰ </span>Conselho #5: Não deixe trabalhos para a última hora</h3><p>Em TI, um pequeno erro pode consumir várias horas. O trabalho que parece simples hoje pode virar um desafio no dia da entrega.</p><p><strong>Comece cedo.</strong></p></article>
<article class="veteran-advice"><h3><span aria-hidden="true">🔍 </span>Conselho #6: Aprenda a pesquisar</h3><p>Nenhum profissional sabe tudo. O diferencial é saber:</p><ul><li>Pesquisar;</li><li>Ler documentação;</li><li>Procurar soluções;</li><li>Testar alternativas.</li></ul><p>Aprender a pesquisar é uma habilidade essencial na tecnologia.</p></article>
<article class="veteran-advice"><h3><span aria-hidden="true">🛠️ </span>Conselho #7: Aproveite os laboratórios</h3><p>Use os equipamentos da faculdade.</p><p>Explore:</p><ul><li>Linguagens;</li><li>Sistemas operacionais;</li><li>Ferramentas;</li><li>Softwares apresentados nas aulas.</li></ul><p>Quanto mais contato prático você tiver, melhor.</p></article>
<article class="veteran-advice"><h3><span aria-hidden="true">🚀 </span>Conselho #8: Crie projetos próprios</h3><p>Não espere apenas os trabalhos da faculdade. Tente criar algo seu:</p><ul><li>Site pessoal;</li><li>Aplicativo simples;</li><li>Sistema de cadastro;</li><li>Jogo básico;</li><li>Portfólio.</li></ul><p>Projetos próprios aceleram muito o aprendizado.</p></article>
<article class="veteran-advice"><h3><span aria-hidden="true">📖 </span>Conselho #9: Não decore, entenda</h3><p>Muitos iniciantes tentam decorar códigos. Na prática, o mais importante é compreender:</p><ul><li>A lógica;</li><li>O raciocínio;</li><li>O funcionamento das ferramentas.</li></ul><p>O código pode ser consultado. O entendimento precisa ser construído.</p></article>
<article class="veteran-advice"><h3><span aria-hidden="true">🎯 </span>Conselho #10: Compare-se apenas com você mesmo</h3><p>Sempre haverá alguém que já programa há anos. Não transforme isso em desmotivação.</p><p>Compare seu desempenho atual com o do mês passado. A evolução acontece aos poucos.</p></article>
<article class="veteran-advice"><h3><span aria-hidden="true">💬 </span>Conselho #11: Participe das aulas</h3><p>Quanto mais você interage:</p><ul><li>Mais aprende;</li><li>Mais é lembrado pelos professores;</li><li>Mais confiança ganha.</li></ul><p>Mesmo uma simples pergunta pode ajudar toda a turma.</p></article>
<article class="veteran-advice"><h3><span aria-hidden="true">🧩 </span>Conselho #12: Erros fazem parte da profissão</h3><p>Você verá mensagens de erro. Muitas. Centenas delas. E isso é normal.</p><blockquote>"O erro não é um sinal de fracasso. É uma pista para encontrar a solução."</blockquote></article>
<article class="veteran-advice"><h3><span aria-hidden="true">📱 </span>Conselho #13: Organize seus arquivos desde o início</h3><p>Crie pastas para:</p><ul><li>Disciplinas;</li><li>Trabalhos;</li><li>Exercícios;</li><li>Projetos.</li></ul><p>Esse hábito evita muita dor de cabeça ao longo do semestre.</p></article>
<article class="veteran-advice"><h3><span aria-hidden="true">🌐 </span>Conselho #14: Comece a construir seu portfólio cedo</h3><p>Guarde os trabalhos que você mais gostar. No futuro eles podem servir para:</p><ul><li>Estágios;</li><li>Entrevistas;</li><li>Processos seletivos;</li><li>Networking.</li></ul></article>
<article class="veteran-advice"><h3><span aria-hidden="true">☕ </span>Conselho #15: Cuide de você também</h3><p>A tecnologia é importante, mas:</p><ul><li>Durma bem;</li><li>Faça pausas;</li><li>Organize seu tempo;</li><li>Evite sobrecarga.</li></ul><p>Uma mente descansada aprende muito melhor.</p></article>
</div>
<div class="final-advice"><h3><span aria-hidden="true">⭐ </span>Mensagem Final dos Veteranos</h3><blockquote>"Você não precisa chegar sabendo tudo. Precisa apenas estar disposto a aprender. Todos que hoje dominam tecnologia começaram exatamente onde você está agora. Aproveite a jornada, faça perguntas, participe dos projetos e não tenha medo dos desafios. Bem-vindo ao ADS da Faculdade Senac Contagem!"</blockquote></div>
</div></section>
<section id="dicionario"><div class="wrap">
<div class="section-head"><div class="kicker">Dicionário do calouro</div><h2>Fale a língua da TI</h2><p>Palavras que você vai encontrar nas aulas e no mercado de tecnologia, explicadas de forma simples.</p></div>
<div class="dictionary">
<article class="term"><h3>Algoritmo</h3><p>Sequência organizada de passos usada para resolver um problema ou executar uma tarefa.</p></article>
<article class="term"><h3>API</h3><p>Conjunto de regras que permite que sistemas diferentes se comuniquem e troquem informações.</p></article>
<article class="term"><h3>Back-end</h3><p>Parte do sistema responsável pelos dados, regras de negócio e funcionamento interno que o usuário não vê.</p></article>
<article class="term"><h3>Banco de dados</h3><p>Estrutura utilizada para armazenar, organizar e consultar grandes volumes de informações.</p></article>
<article class="term"><h3>Código-fonte</h3><p>Texto escrito em uma linguagem de programação que define como um software funciona.</p></article>
<article class="term"><h3>Deploy</h3><p>Processo de disponibilizar uma aplicação em um servidor ou ambiente para que outras pessoas possam usá-la.</p></article>
<article class="term"><h3>Framework</h3><p>Conjunto de ferramentas e estruturas que oferece bases prontas para acelerar o desenvolvimento de projetos.</p></article>
<article class="term"><h3>Front-end</h3><p>Parte visual e interativa de um site ou aplicativo com a qual o usuário tem contato diretamente.</p></article>
<article class="term"><h3>Git</h3><p>Sistema que registra alterações em arquivos e ajuda equipes a controlar versões de um projeto.</p></article>
<article class="term"><h3>IDE</h3><p>Ambiente completo usado para escrever, executar e testar códigos de programação.</p></article>
<article class="term"><h3>Repositório</h3><p>Local onde os arquivos de um projeto e seu histórico de alterações são armazenados.</p></article>
<article class="term"><h3>Sistema operacional</h3><p>Software principal que gerencia hardware e recursos do computador, como Windows, Linux e macOS.</p></article>
</div>
</div></section>
<section id="desafio"><div class="wrap">
<div class="section-head"><div class="kicker">Aprender também é experimentar</div><h2>Seu primeiro desafio tecnológico</h2><p>Responda às perguntas e descubra alguns conceitos básicos. Não precisa ter experiência: este quiz é para aprender!</p></div>
<div class="quiz-tabs" id="quizTabs" role="group" aria-label="Selecione um quiz por Unidade Curricular">
<button class="quiz-tab active" type="button" data-quiz="computacao" aria-pressed="true">UC1 Computação</button>
<button class="quiz-tab" type="button" data-quiz="banco" aria-pressed="false">UC2 Banco de dados</button>
<button class="quiz-tab" type="button" data-quiz="redes" aria-pressed="false">UC3 Redes</button>
<button class="quiz-tab" type="button" data-quiz="design" aria-pressed="false">UC4 Design</button>
<button class="quiz-tab" type="button" data-quiz="algoritmos" aria-pressed="false">UC5 Algoritmos</button>
<button class="quiz-tab" type="button" data-quiz="nocode" aria-pressed="false">UC6 No-code</button>
</div>
<div class="quizbox">
<div class="quizmeta"><span id="qcount" aria-live="polite" aria-atomic="true">PERGUNTA 1 DE 4</span><span id="score">Acertos: 0</span></div><div class="progress" role="progressbar" aria-label="Progresso do quiz" aria-valuemin="0" aria-valuemax="100" aria-valuenow="25" aria-valuetext="Pergunta 1 de 4"><span id="bar"></span></div>
<h3 id="question" tabindex="-1" aria-live="polite" aria-atomic="true">Qual componente é conhecido como o cérebro do computador?</h3><div class="answers" id="answers" role="group" aria-labelledby="question"></div><p class="feedback" id="feedback" role="status" aria-live="polite" aria-atomic="true" tabindex="-1"></p><button class="btn quiz-next" id="next" type="button">Próxima pergunta →</button>
</div>
</div></section>

<section id="senac" style="background:#fff"><div class="wrap">
<div class="section-head"><div class="kicker">Acesse quando precisar</div><h2>Seus canais Senac</h2><p>Deixe estes endereços salvos para consultar informações da faculdade, sua vida acadêmica e as atividades de aprendizagem.</p></div>
<figure class="campus-photo"><img src="imagens/faculdade-senac-contagem.jpg" alt="Fachada da Faculdade Senac Contagem, com detalhes azuis e laranjas e a identificação Senac." loading="lazy"><figcaption>Faculdade Senac Contagem</figcaption></figure>
<div class="senac-location">
<div><h3>Onde fica o Senac Contagem</h3><address>Rua das Paineiras, 1300<br>Jardim Eldorado, Contagem – MG</address><p><a href="https://www.google.com/maps/search/?api=1&amp;query=Senac+em+Contagem%2C+Rua+das+Paineiras%2C+1300%2C+Jardim+Eldorado%2C+Contagem%2C+MG" target="_blank" rel="noopener noreferrer">Ver rota no Google Maps ↗</a></p><p><a href="https://mg.senac.br/web/guest/w/contagem?unidade=26" target="_blank" rel="noopener noreferrer">Conferir endereço no site oficial do Senac Minas ↗</a></p></div>
<iframe class="senac-map" title="Mapa da unidade Senac em Contagem, na Rua das Paineiras, 1300, Jardim Eldorado" src="https://www.google.com/maps?q=Senac+em+Contagem,+Rua+das+Paineiras,+1300,+Jardim+Eldorado,+Contagem+-+MG&amp;output=embed" loading="lazy" referrerpolicy="no-referrer-when-downgrade" allowfullscreen></iframe>
</div>
<article class="ads-promo" aria-labelledby="ads-promo-title">
<div><p class="promo-institution">Faculdade Senac de Tecnologia e Inovação</p><h3 id="ads-promo-title">Graduação em Análise e Desenvolvimento de Sistemas</h3><p>Formação em 2 anos e meio, com infraestrutura de ponta e laboratórios modernos para impulsionar seu futuro profissional.</p></div>
<div><p class="promo-price">6x de R$ 400*</p><p class="promo-note">*Valor referente ao semestre, conforme o material de divulgação recebido. Consulte o Senac para confirmar valores, condições e vigência da oferta.</p><a class="promo-cta" href="https://mg.senac.br/web/guest/vestibular-continuo" target="_blank" rel="noopener noreferrer">Matricule-se agora ↗</a><p class="promo-contact">Informações: <a href="tel:+553130578600">(31) 3057-8600</a> · <a href="tel:+558007244440">0800 724 4440</a></p></div>
</article>
<h3>Contatos da unidade Senac Contagem</h3>
<div class="senac-contacts">
<article class="senac-contact"><h4>Dúvidas sobre cursos, matrículas e atendimento geral</h4><p><strong>E-mail:</strong> <a href="mailto:_centralcontagem@mg.senac.br">_centralcontagem@mg.senac.br</a></p><p><strong>Telefone:</strong></p><ul><li><a href="tel:+553130489800">(31) 3048-9800</a></li><li><a href="tel:+553130489801">(31) 3048-9801</a></li></ul></article>
<article class="senac-contact"><h4>Assuntos financeiros</h4><p><strong>E-mail:</strong> <a href="mailto:financeiro.faculdade@mg.senac.br">financeiro.faculdade@mg.senac.br</a></p><p><strong>Telefone:</strong> <a href="tel:+553130489808">(31) 3048-9808</a></p></article>
<article class="senac-contact"><h4>Relacionamento comercial</h4><p><strong>E-mail:</strong> <a href="mailto:ana.pereira@mg.senac.br">ana.pereira@mg.senac.br</a></p><p><strong>Telefone:</strong> <a href="tel:+553130489817">(31) 3048-9817</a></p></article>
<article class="senac-contact"><h4>Secretaria acadêmica e Aprendizagem Comercial</h4><p><strong>E-mail:</strong> <a href="mailto:faculdade.secretariaacademica@mg.senac.br">faculdade.secretariaacademica@mg.senac.br</a></p><p><strong>Telefones:</strong></p><ul><li><a href="tel:+553130489805">(31) 3048-9805</a></li><li><a href="tel:+553130489822">(31) 3048-9822</a></li><li><a href="tel:+553130489832">(31) 3048-9832</a></li><li><a href="tel:+553130489807">(31) 3048-9807</a></li><li><a href="tel:+553130489827">(31) 3048-9827</a></li></ul></article>
<article class="senac-contact"><h4>Apoio técnico: AVA e ambiente virtual</h4><p>Navegabilidade e dúvidas sobre o Ambiente Virtual de Aprendizagem.</p><p><strong>E-mail:</strong> <a href="mailto:rodrigo.santos@mg.senac.br">rodrigo.santos@mg.senac.br</a></p><p><strong>Telefones:</strong></p><ul><li><a href="tel:+553130489837">(31) 3048-9837</a></li><li><a href="tel:+553130489813">(31) 3048-9813</a></li></ul></article>
<article class="senac-contact"><h4>Curso de Análise e Desenvolvimento de Sistemas</h4><p><strong>E-mail:</strong> <a href="mailto:joao.carlos@mg.senac.br">joao.carlos@mg.senac.br</a></p></article>
<article class="senac-contact"><h4>Supervisão pedagógica</h4><p><strong>E-mail:</strong> <a href="mailto:supervisao.faculdadecontagem@mg.senac.br">supervisao.faculdadecontagem@mg.senac.br</a></p><p><strong>Telefones:</strong></p><ul><li><a href="tel:+553130489826">(31) 3048-9826</a></li><li><a href="tel:+553130489834">(31) 3048-9834</a></li></ul></article>
<article class="senac-contact"><h4>Suporte técnico</h4><p><strong>E-mail:</strong> <a href="mailto:suporte.faccontagem@mg.senac.br">suporte.faccontagem@mg.senac.br</a></p></article>
</div>
<div class="senac-links">
<a class="senac-link" href="https://mg.senac.br/" target="_blank" rel="noopener noreferrer"><div class="icon" aria-hidden="true">🏫</div><h3>Site oficial Senac Minas</h3><p>Conheça a instituição, os cursos, as unidades e as informações institucionais.</p><span class="go">Acessar o site oficial ↗</span></a>
<a class="senac-link" href="https://ambienteacademico.mg.senac.br/Login" target="_blank" rel="noopener noreferrer"><div class="icon" aria-hidden="true">👤</div><h3>Área do aluno</h3><p>Acesse seus dados pessoais, notas e informações dos cursos. Faça login com suas credenciais.</p><span class="go">Entrar na Área do aluno ↗</span></a>
<a class="senac-link" href="https://ava.mg.senac.br/edu/" target="_blank" rel="noopener noreferrer"><div class="icon" aria-hidden="true">📚</div><h3>Ambiente Virtual – AVA</h3><p>Acesse o ambiente virtual de aprendizagem e acompanhe os conteúdos e atividades disponibilizados.</p><span class="go">Acessar o AVA ↗</span></a>
<a class="senac-link" href="https://play.google.com/store/apps/details?id=com.moodle.moodlemobile" target="_blank" rel="noopener noreferrer"><div class="icon" aria-hidden="true">📱</div><h3>Aplicativo Moodle Android</h3><p>Instale o aplicativo Moodle no seu celular Android para acessar o Ambiente Virtual de Aprendizagem (AVA). Para entrar, utilize o endereço do AVA do Senac e suas credenciais institucionais.</p><span class="go">Baixar na Google Play ↗</span></a>
<a class="senac-link" href="https://apps.apple.com/us/app/moodle/id633359593" target="_blank" rel="noopener noreferrer"><div class="icon" aria-hidden="true">📱</div><h3>Aplicativo Moodle App Store</h3><p>Instale o aplicativo Moodle no seu celular app store para acessar o Ambiente Virtual de Aprendizagem (AVA). Para entrar, utilize o endereço do AVA do Senac e suas credenciais institucionais.</p><span class="go">Baixar na Play Store↗</span></a>
<a class="senac-link" href="https://api.whatsapp.com/send/?phone=553130578600" target="_blank" rel="noopener noreferrer"><div class="icon" aria-hidden="true">📱</div><h3>Canais de Contato</h3><p>Todas as formas de atendimento que o Senac te oferece. Central de Atendimento 0800 724 4440 e (31) 3057-8600
Atendimento de segunda à sexta-feira das 8h às 20h</p><span class="go">Whatsapp↗</span></a>


</div>


<p class="senac-note">Atenção: os links abrem em uma nova aba. O acesso à Área do aluno e ao AVA pode exigir usuário e senha institucionais.</p>
</div></section>
<section id="duvidas" style="background:#eef3fa"><div class="wrap">
<div class="section-head"><div class="kicker">Pode perguntar</div><h2>Dúvidas frequentes</h2><p>Algumas respostas para quem está começando a conhecer a área.</p></div>
<div class="faq">
<details><summary>Preciso saber programar antes de começar?</summary><p>Não. A graduação é uma oportunidade para desenvolver conhecimentos progressivamente. Ter curiosidade e disposição para praticar já é um ótimo começo.</p></details>
<details><summary>Preciso conhecer muito de informática?</summary><p>Não é necessário dominar todos os assuntos antes de ingressar. Você terá contato com conceitos e ferramentas durante sua formação.</p></details>
<details><summary>O que significa ADS?</summary><p>ADS é a sigla para Análise e Desenvolvimento de Sistemas.</p></details>
<details><summary>O que vou estudar no primeiro período?</summary><p>Este guia apresenta as seis Unidades Curriculares estudadas pelos veteranos: fundamentos da computação, bancos de dados, redes, design de interação, algoritmos e estrutura de dados e desenvolvimento no-code e low-code.</p></details>
<details><summary>Posso pedir ajuda aos veteranos?</summary><p>Claro! A troca de experiências entre estudantes é uma das propostas do CONECTA ADS.</p></details>
<details><summary>O que fazer quando eu não entender um conteúdo?</summary><p>Revise as anotações, pratique com exemplos, converse com colegas e peça orientação ao professor. Aprender envolve tentativa, dúvida e descoberta.</p></details>
<details><summary>O curso é muito difícil?</summary><p>O curso exige dedicação e prática, mas qualquer pessoa interessada em tecnologia pode aprender. O mais importante é ter disciplina e curiosidade para estudar.</p></details>

<details><summary>O que devo fazer para me destacar no curso?</summary><ul>
<li>Participar das aulas;</li>
<li>Fazer projetos pessoais;</li>
<li>Praticar programação;</li>
<li>Trabalhar em equipe;</li>
<li>Buscar cursos complementares;</li>
<li>Criar um portfólio.</li>
</ul></details>

<details><summary>Posso fazer o curso mesmo trabalhando?</summary><p>Sim. Muitos alunos conciliam estudos e trabalho. Organização e planejamento são fundamentais.</p></details>

<details><summary>Qual foi o maior erro que veteranos cometeram no primeiro período?</summary><p>Deixar os trabalhos para a última hora e praticar pouco os conceitos ensinados em aula.</p></details>

<details><summary>Qual o conselho mais importante para um calouro de ADS?</summary><p>Não tenha medo de errar. Todo profissional de tecnologia começou sem saber programar. A evolução acontece com prática, curiosidade e persistência.</p></details>

<details><summary>Vou usar o laboratório desde o primeiro período?</summary><p>Sim. Dependendo da disciplina, os laboratórios podem ser utilizados desde as primeiras semanas para atividades práticas e projetos.</p></details>

<details><summary>Os professores passam muitos trabalhos?</summary><p>Ao longo do semestre são propostas atividades individuais e em grupo. Os trabalhos costumam ajudar os alunos a aplicar na prática os conteúdos estudados.</p></details>

<details><summary>O que acontece se eu faltar a uma aula?</summary><p>Você perde explicações importantes e atividades que podem ter continuidade nas aulas seguintes. Por isso, é importante acompanhar o conteúdo perdido com colegas e professores.</p></details>

<details><summary>As aulas exigem apresentações e falar em público?</summary><p>Em algumas disciplinas, sim. Os alunos podem apresentar projetos, pesquisas ou soluções desenvolvidas durante o semestre. Em determinados momentos, principalmente durante apresentações de trabalhos. Essas experiências ajudam a desenvolver habilidades valorizadas pelo mercado.</p></details>


<details><summary>As avaliações são apenas provas?</summary><p>Não. Dependendo da disciplina, a avaliação pode incluir projetos, exercícios práticos, pesquisas, apresentações e participação nas atividades.</p></details>

<details><summary>O que fazer quando um exercício parece impossível?</summary><p>Divida o problema em partes menores, peça ajuda aos colegas, consulte materiais de apoio e converse com o professor. Resolver problemas faz parte do aprendizado em tecnologia.</p></details>

<details><summary>É normal não entender tudo na primeira explicação?</summary><p>Sim. Em tecnologia, muitos conceitos são assimilados aos poucos, conforme o aluno pratica e revisa os conteúdos.</p></details>

<details><summary>A convivência entre os alunos é importante?</summary><p>Muito. Trocar conhecimento com colegas ajuda a resolver dúvidas, criar networking e desenvolver habilidades de trabalho em equipe.</p></details>

<details><summary>O primeiro período é muito puxado?</summary><p>O primeiro período costuma ser uma fase de adaptação. O importante é criar uma rotina de estudos e não deixar conteúdos acumularem.</p></details>

<details><summary>Qual é a maior surpresa para quem entra em ADS?</summary><p>Perceber que a área de tecnologia não envolve apenas programação. O curso também aborda design, bancos de dados, redes, análise de sistemas, inovação e resolução de problemas.</p></details>

<details><summary>Como é um dia típico de um estudante de ADS?</summary><p>Um dia comum pode incluir:</p><ul>
<li>Assistir às aulas;</li>
<li>Participar de atividades práticas;</li>
<li>Fazer exercícios ou trabalhos;</li>
<li>Pesquisar conteúdos complementares;</li>
<li>Desenvolver projetos pessoais ou acadêmicos.</li>
</ul></details>

<details><summary>Os veteranos têm algum conselho sobre a rotina das aulas?</summary><p>Sim: não deixe atividades acumularem, pratique um pouco toda semana e participe das aulas. Em ADS, a prática constante faz mais diferença do que estudar tudo de última hora.</p></details>

<details><summary>É verdade que vou passar horas tentando resolver erros?</summary><p>Sim! 😄 E isso faz parte da rotina de qualquer profissional de tecnologia. Muitas vezes o aprendizado acontece justamente ao investigar e corrigir erros.</p></details>

<details><summary>Qual hábito costuma fazer mais diferença para o sucesso no curso?</summary><p>Reservar um tempo semanal para praticar, revisar conteúdos e tirar dúvidas antes que elas se acumulem.</p></details>


</div>
</div></section>
</main>
<footer><div class="wrap foot"><div><strong>CONECTA ADS 2027</strong><p>Da curiosidade à criação: descubra o universo da tecnologia.</p></div><div><p>Faculdade Senac Contagem</p><p>Guia digital de boas-vindas · Projeto demonstrativo</p></div><a class="btn primary" href="#inicio-titulo"><span aria-hidden="true">↑</span> Voltar ao início</a></div></footer>
<script>
const menu=document.getElementById('menu'),nav=document.getElementById('nav');
function setMenuOpen(open){nav.classList.toggle('show',open);menu.setAttribute('aria-expanded',String(open))}
menu.addEventListener('click',()=>setMenuOpen(!nav.classList.contains('show')));
nav.querySelectorAll('a').forEach(a=>a.addEventListener('click',event=>{const href=a.getAttribute('href'),target=document.querySelector(href),heading=target&&target.querySelector('h1,h2');if(!heading)return;event.preventDefault();if(nav.classList.contains('show'))setMenuOpen(false);history.pushState(null,'',href);heading.setAttribute('tabindex','-1');heading.focus({preventScroll:true});heading.scrollIntoView({behavior:matchMedia('(prefers-reduced-motion: reduce)').matches?'auto':'smooth',block:'start'})}));
document.addEventListener('keydown',event=>{if(event.key==='Escape'&&nav.classList.contains('show')){setMenuOpen(false);menu.focus()}});
document.querySelectorAll('.unit button').forEach(btn=>btn.addEventListener('click',()=>{const box=btn.parentElement,open=box.classList.toggle('open');btn.setAttribute('aria-expanded',String(open));btn.querySelector('.arrow').textContent=open?'−':'＋'}));
const quizzes={
computacao:[
{q:'Qual componente é conhecido como o cérebro do computador?',a:['Monitor','Processador','Teclado'],c:1,e:'O processador executa instruções e realiza operações.'},
{q:'O que é software?',a:['Programas e dados do computador','Apenas fios e placas','Somente a tela'],c:0,e:'Software é o conjunto de programas e dados usados pelo sistema.'},
{q:'Qual unidade representa um armazenamento de dados?',a:['HD ou SSD','Mouse','Monitor'],c:0,e:'HD e SSD são dispositivos usados para guardar dados.'},
{q:'Para que serve a memória RAM?',a:['Guardar arquivos permanentemente','Executar dados temporariamente','Imprimir documentos'],c:1,e:'A RAM mantém temporariamente dados usados enquanto o computador trabalha.'}],
banco:[
{q:'Para que serve um banco de dados?',a:['Criar interfaces','Armazenar e consultar informações','Conectar cabos'],c:1,e:'Bancos de dados organizam informações para armazenamento e consulta.'},
{q:'Como se chama uma categoria de dados em uma tabela?',a:['Coluna','Atalho','Roteador'],c:0,e:'Cada coluna representa um tipo ou atributo de dado.'},
{q:'O que é um registro em uma tabela?',a:['Uma linha com dados relacionados','Um modelo de tela','Um cabo de rede'],c:0,e:'Um registro é uma linha que reúne dados relacionados.'},
{q:'Qual linguagem é muito usada para consultar bancos de dados?',a:['SQL','HTML','CSS'],c:0,e:'SQL é usada para criar consultas e manipular dados em bancos relacionais.'}],
redes:[
{q:'Qual equipamento distribui o acesso à internet em uma rede?',a:['Roteador','Processador','Scanner'],c:0,e:'O roteador encaminha dados entre redes e dispositivos.'},
{q:'O que é um endereço IP?',a:['A identificação de um dispositivo na rede','Um nome de arquivo','Uma senha do sistema'],c:0,e:'O endereço IP identifica um dispositivo em uma rede.'},
{q:'Qual tecnologia permite conexão sem cabos?',a:['Wi-Fi','USB','HDMI'],c:0,e:'Wi-Fi permite comunicação entre dispositivos por ondas de rádio.'},
{q:'O que define uma rede local?',a:['Dispositivos conectados em uma área limitada','Apenas um impressora','Somente sites públicos'],c:0,e:'Uma rede local conecta dispositivos próximos, como em uma sala ou escola.'}],
design:[
{q:'O que significa usabilidade?',a:['Facilidade de usar um sistema','Velocidade do processador','Quantidade de dados'],c:0,e:'Usabilidade mede o quanto uma interface é fácil e eficiente de usar.'},
{q:'Qual elemento ajuda o usuário a iniciar uma ação?',a:['Botão','Banco de dados','Roteador'],c:0,e:'Botões representam ações claras que o usuário pode executar.'},
{q:'Para que serve um protótipo?',a:['Testar uma ideia antes da versão final','Substituir o sistema operacional','Instalar um cabo'],c:0,e:'Protótipos permitem validar telas e fluxos com baixo custo.'},
{q:'Qual prática melhora uma interface?',a:['Usar hierarquia visual clara','Esconder todos os rótulos','Misturar todas as cores'],c:0,e:'Hierarquia visual ajuda o usuário a identificar o que é mais importante.'}],
algoritmos:[
{q:'O que é um algoritmo?',a:['Uma sequência organizada de passos','Uma peça física','Um modelo visual'],c:0,e:'Algoritmos são instruções organizadas para resolver problemas.'},
{q:'Para que serve uma estrutura de dados?',a:['Organizar dados para serem usados','Colorir uma tela','Conectar impressoras'],c:0,e:'Estruturas de dados organizam informações conforme o problema.'},
{q:'O que é uma variável?',a:['Espaço identificado que guarda um valor','Uma rede sem fio','Uma imagem'],c:0,e:'Variáveis armazenam valores que podem ser usados ou alterados.'},
{q:'Qual estrutura repete instruções enquanto uma condição existir?',a:['Laço de repetição','Banco físico','Menu'],c:0,e:'Laços executam repetidamente um bloco enquanto a condição é atendida.'}],
nocode:[
{q:'O que caracteriza uma ferramenta no-code?',a:['Permite criar usando recursos visuais','Exige montar componentes físicos','Serve apenas para navegar'],c:0,e:'No-code permite construir soluções com interfaces visuais e pouca ou nenhuma programação.'},
{q:'O que é low-code?',a:['Desenvolvimento com menos código e componentes visuais','Código sem qualquer ferramenta','Um sistema operacional'],c:0,e:'Low-code combina ferramentas visuais com possibilidades de código personalizado.'},
{q:'Qual exemplo é comum no desenvolvimento no-code?',a:['Montar formulários e fluxos visuais','Soldar placas','Configurar cabos'],c:0,e:'Plataformas no-code oferecem componentes visuais para formular regras e interfaces.'},
{q:'Qual vantagem das ferramentas no-code?',a:['Acelerar a criação de protótipos','Eliminar a necessidade de planejar','Tornar os dados invisíveis'],c:0,e:'No-code acelera experimentos e protótipos para validar ideias rapidamente.'}]
};
let quizName='computacao',index=0,score=0,answered=false,finished=false;
const qcount=document.getElementById('qcount'),scoreEl=document.getElementById('score'),bar=document.getElementById('bar'),progress=bar.parentElement,question=document.getElementById('question'),answers=document.getElementById('answers'),feedback=document.getElementById('feedback'),next=document.getElementById('next');
function render(focusQuestion){const questions=quizzes[quizName],q=questions[index],percent=Math.round((index+1)/questions.length*100);answered=false;finished=false;qcount.textContent=`PERGUNTA ${index+1} DE ${questions.length}`;scoreEl.textContent=`Acertos: ${score}`;bar.style.width=`${percent}%`;progress.setAttribute('aria-valuenow',String(percent));progress.setAttribute('aria-valuetext',`Pergunta ${index+1} de ${questions.length}`);question.textContent=q.q;feedback.textContent='';next.style.display='none';answers.innerHTML='';q.a.forEach((answer,i)=>{const b=document.createElement('button');b.type='button';b.textContent=answer;b.addEventListener('click',()=>choose(i));answers.appendChild(b)});if(focusQuestion)question.focus()}
function choose(i){if(answered)return;answered=true;const q=quizzes[quizName][index],correct=i===q.c;if(correct)score++;scoreEl.textContent=`Acertos: ${score}`;[...answers.children].forEach((b,j)=>{b.disabled=true;if(j===q.c)b.classList.add('correct');else if(j===i)b.classList.add('wrong')});feedback.textContent=(correct?'Muito bem! ':'Vamos aprender: ')+`Acertos: ${score}. `+q.e;next.style.display='inline-flex';next.textContent=index===quizzes[quizName].length-1?'Ver resultado':'Próxima pergunta →';feedback.focus()}
next.addEventListener('click',()=>{const questions=quizzes[quizName];if(finished){index=0;score=0;render(true);return}if(index<questions.length-1){index++;render(true)}else{finished=true;question.textContent='Missão concluída!';answers.innerHTML='';feedback.textContent=`Você acertou ${score} de ${questions.length} perguntas nesta UC. Continue explorando o universo da tecnologia!`;next.textContent='Refazer quiz';feedback.focus()}});
document.querySelectorAll('.quiz-tab').forEach(tab=>tab.addEventListener('click',()=>{document.querySelectorAll('.quiz-tab').forEach(item=>{item.classList.remove('active');item.setAttribute('aria-pressed','false')});tab.classList.add('active');tab.setAttribute('aria-pressed','true');quizName=tab.dataset.quiz;index=0;score=0;render()}));
const accessibilityStatus=document.getElementById('accessibilityStatus');
document.querySelectorAll('[data-theme-choice]').forEach(button=>button.addEventListener('click',()=>{const theme=button.dataset.themeChoice;document.documentElement.dataset.theme=theme;document.querySelectorAll('[data-theme-choice]').forEach(option=>option.setAttribute('aria-pressed',String(option===button)));accessibilityStatus.textContent=theme==='dark'?'Tema escuro ativado.':'Tema claro ativado.'}));
const textScaleLabel=document.getElementById('textScale'),decreaseText=document.getElementById('decreaseText'),increaseText=document.getElementById('increaseText'),resetText=document.getElementById('resetText');
let fontScale=1;
function setFontScale(value,announce){fontScale=Math.max(.8,Math.min(1.3,Math.round(value*10)/10));document.documentElement.style.fontSize=`${fontScale*100}%`;document.documentElement.style.setProperty('--font-scale',String(fontScale));textScaleLabel.textContent=`${Math.round(fontScale*100)}%`;decreaseText.disabled=fontScale<=.8;increaseText.disabled=fontScale>=1.3;resetText.disabled=fontScale===1;if(announce)accessibilityStatus.textContent=`Tamanho do texto: ${Math.round(fontScale*100)}%.`}
decreaseText.addEventListener('click',()=>setFontScale(fontScale-.1,true));
increaseText.addEventListener('click',()=>setFontScale(fontScale+.1,true));
resetText.addEventListener('click',()=>setFontScale(1,true));
setFontScale(1,false);
render();
</script>
</body>
</html>
