<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<title>یحیی طاهری | برنامه‌نویسی اکسل و طراحی سایت</title>
<meta name="claude:search" content="سایت شخصی و نمونه‌کار فارسی برای یک برنامه‌نویس اکسل و طراح وب. صفحه‌ای تک‌صفحه‌ای با جدول اکسل سه‌بعدی تعاملی، خدمات و راه‌های تماس. شبیه رزومه آنلاین یا پورتفولیو فریلنسر.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;600;800&display=swap">
<style>
:root{--bg:#f2f6f3;--surface:#ffffff;--ink:#10202f;--muted:#53636f;--green:#1f8a4c;--green2:#0f5c32;--amber:#e8a33d;--line:#d4ded7;--cell:#e7f1ea;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0c1722;--surface:#13222f;--ink:#eaf2ee;--muted:#9fb1ba;--green:#3fbf78;--green2:#2a9459;--line:#243745;--cell:#173326}}
:root[data-theme="dark"]{--bg:#0c1722;--surface:#13222f;--ink:#eaf2ee;--muted:#9fb1ba;--green:#3fbf78;--green2:#2a9459;--line:#243745;--cell:#173326}
*,*::before,*::after{box-sizing:inherit}
html{scroll-behavior:smooth;scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Vazirmatn",Tahoma,sans-serif;line-height:1.9;overflow-x:hidden}
a{color:inherit}
:focus-visible{outline:3px solid var(--amber);outline-offset:3px}
.wrap{max-width:1100px;margin:0 auto;padding:0 20px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:color-mix(in srgb,var(--bg) 88%,transparent);backdrop-filter:blur(8px);border-bottom:1px solid var(--line)}
nav{display:flex;align-items:center;justify-content:space-between;gap:12px;height:60px}
nav b{font-weight:800}
nav .links{display:flex;gap:18px;font-size:.95rem}
nav .links a{text-decoration:none;color:var(--muted)}
nav .links a:hover{color:var(--green)}
.btn{display:inline-block;padding:10px 22px;border-radius:10px;background:var(--green);color:#fff;text-decoration:none;font-weight:600;border:0;cursor:pointer;font:inherit;font-weight:600;transition:transform .15s,background .15s}
.btn:hover{background:var(--green2);transform:translateY(-2px)}
.btn.ghost{background:transparent;color:var(--ink);border:1.5px solid var(--line)}
.btn.ghost:hover{background:var(--cell)}
.hero{display:grid;grid-template-columns:1.05fr 1fr;gap:30px;align-items:center;padding:56px 0 40px}
h1{font-size:clamp(2rem,5vw,3.4rem);line-height:1.35;margin:0 0 14px;font-weight:800}
.hero p{color:var(--muted);font-size:1.1rem;max-width:34em;margin:0 0 24px}
.row{display:flex;gap:12px;flex-wrap:wrap}
.me{width:112px;height:112px;border-radius:50%;object-fit:cover;border:3px solid var(--green);box-shadow:0 14px 26px rgba(16,32,47,.28);display:block;margin-bottom:18px}
.stage{perspective:1100px;display:grid;place-items:center;min-height:380px}
.sheet{width:min(440px,100%);transform-style:preserve-3d;transform:rotateX(52deg) rotateZ(-18deg);transition:transform .15s ease-out;background:var(--surface);border:1px solid var(--line);border-radius:12px;box-shadow:30px 40px 50px rgba(16,32,47,.22),inset 0 0 0 1px rgba(255,255,255,.05);direction:ltr;position:relative}
.sheet .bar{background:var(--green);color:#fff;font-size:.8rem;padding:6px 12px;border-radius:11px 11px 0 0;display:flex;gap:6px;align-items:center}
.sheet .bar i{width:9px;height:9px;border-radius:50%;background:#ffffff88}
.grid{display:grid;grid-template-columns:34px repeat(4,1fr)}
.grid span{border:1px solid var(--line);padding:7px 8px;font-size:.8rem;font-family:Consolas,monospace;min-height:34px;color:var(--muted)}
.grid .h{background:var(--cell);text-align:center;color:var(--green2);font-weight:700}
.grid .f{color:var(--ink);background:color-mix(in srgb,var(--amber) 22%,transparent);transform:translateZ(30px);box-shadow:0 14px 18px rgba(0,0,0,.22);font-weight:700}
.grid .g{transform:translateZ(60px);background:var(--green);color:#fff;box-shadow:0 22px 26px rgba(0,0,0,.3);font-weight:700}
.grid span{transform-style:preserve-3d}
section{padding:54px 0}
h2{font-size:1.9rem;margin:0 0 8px}
.sub{color:var(--muted);margin:0 0 30px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:22px;perspective:900px}
.card{background:var(--surface);border:1px solid var(--line);border-radius:16px;padding:26px;transform-style:preserve-3d;transition:transform .2s ease-out,box-shadow .2s;will-change:transform}
.card:hover{box-shadow:0 24px 40px rgba(16,32,47,.18)}
.card .ic{width:54px;height:54px;border-radius:14px;background:var(--cell);display:grid;place-items:center;font-size:1.6rem;margin-bottom:14px;transform:translateZ(40px)}
.card h3{margin:0 0 8px;transform:translateZ(25px)}
.card p{margin:0;color:var(--muted);font-size:.97rem}
.card ul{margin:12px 0 0;padding:0 18px 0 0;color:var(--muted);font-size:.93rem}
.work{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:22px}
.tile{border-radius:16px;padding:26px;color:#fff;min-height:170px;display:flex;flex-direction:column;justify-content:flex-end}
.tile h3{margin:0 0 4px}
.tile span{font-size:.9rem;opacity:.9}
.t1{background:linear-gradient(135deg,#1f8a4c,#0f5c32)}
.t2{background:linear-gradient(135deg,#1c3d5a,#10202f)}
.t3{background:linear-gradient(135deg,#c98a25,#7a4f0c)}
.contact{background:var(--ink);color:var(--bg);border-radius:22px;padding:44px 30px;text-align:center}
:root:not([data-theme="light"]) .contact{}
.contact h2{margin-bottom:6px}
.contact p{opacity:.8;margin:0 0 22px}
.contact .btn.ghost{color:var(--bg);border-color:#ffffff55}
.contact .btn.ghost:hover{background:#ffffff1c}
.info{display:flex;flex-wrap:wrap;gap:14px;justify-content:center;margin-top:24px;direction:ltr;font-family:Consolas,monospace;opacity:.9}
footer{text-align:center;color:var(--muted);padding:28px 0 40px;font-size:.9rem}
#theme{background:none;border:1.5px solid var(--line);color:var(--ink);border-radius:10px;padding:4px 10px;cursor:pointer;font:inherit}
@media (max-width:820px){.hero{grid-template-columns:1fr}.stage{min-height:300px}nav .links{display:none}.sheet{transform:rotateX(48deg) rotateZ(-14deg) scale(.9)}}
@media (prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<header><div class="wrap"><nav>
<b>یحیی طاهری</b>
<div class="links"><a href="#services">خدمات</a><a href="#work">نمونه‌کار</a><a href="#contact">تماس</a></div>
<button id="theme" type="button" aria-label="تغییر حالت روشن و تیره">🌓</button>
</nav></div></header>

<main class="wrap">
<div class="hero">
<div>
<img class="me" alt="یحیی طاهری" src="data:image/jpeg;base64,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">
<h1>اکسل را به ابزار کار تبدیل می‌کنم، سایتت را به ویترین.</h1>
<p>برنامه‌نویسی اکسل (فرمول‌نویسی، ماکرو و VBA، داشبورد) و طراحی سایت ریسپانسیو برای کسب‌وکارها و افراد. سفارشی، تمیز و قابل استفاده.</p>
<div class="row"><a class="btn" href="#contact">درخواست پروژه</a><a class="btn ghost" href="#services">دیدن خدمات</a></div>
</div>
<div class="stage" id="stage" aria-hidden="true">
<div class="sheet" id="sheet">
<div class="bar"><i></i><i></i><i></i>&nbsp;Report.xlsx</div>
<div class="grid">
<span class="h"></span><span class="h">A</span><span class="h">B</span><span class="h">C</span><span class="h">D</span>
<span class="h">1</span><span>Item</span><span>Qty</span><span>Price</span><span>Total</span>
<span class="h">2</span><span>Pen</span><span>40</span><span>12</span><span class="f">480</span>
<span class="h">3</span><span>Book</span><span>15</span><span>90</span><span class="f">1350</span>
<span class="h">4</span><span>Bag</span><span>8</span><span>240</span><span class="f">1920</span>
<span class="h">5</span><span></span><span></span><span>Sum</span><span class="g">3750</span>
<span class="h">6</span><span class="f" style="grid-column:2/5">=SUM(D2:D4)</span><span></span>
</div></div></div>
</div>

<section id="services">
<h2>خدمات</h2>
<p class="sub">هر پروژه با یک گفتگوی کوتاه شروع می‌شود تا دقیق بدانم چه می‌خواهید.</p>
<div class="cards">
<article class="card"><div class="ic">📊</div><h3>برنامه‌نویسی اکسل</h3><p>فایل‌هایی که کار تکراری را خودکار می‌کنند.</p><ul><li>فرمول‌های پیشرفته و Power Query</li><li>ماکرو و VBA</li><li>داشبورد و گزارش‌های مدیریتی</li></ul></article>
<article class="card"><div class="ic">🌐</div><h3>طراحی سایت</h3><p>سایت سریع و زیبا که روی موبایل هم خوب دیده می‌شود.</p><ul><li>سایت شخصی و شرکتی</li><li>صفحه فرود و نمونه‌کار</li><li>HTML، CSS و جاوااسکریپت</li></ul></article>
<article class="card"><div class="ic">🧩</div><h3>ابزار سفارشی</h3><p>از فرم و حسابداری ساده تا ابزار اختصاصی برای کسب‌وکار شما.</p><ul><li>فرم‌های ورود اطلاعات</li><li>محاسبه‌گر و فاکتور</li><li>آموزش استفاده از فایل</li></ul></article>
</div>
</section>

<section id="work">
<h2>نمونه‌کار</h2>
<p class="sub">نمونه‌های زیر را با پروژه‌های واقعی خود جایگزین کنید.</p>
<div class="work">
<div class="tile t1"><h3>داشبورد فروش ماهانه</h3><span>اکسل، نمودار و فیلتر زنده</span></div>
<div class="tile t2"><h3>سایت معرفی شرکت</h3><span>ریسپانسیو و سریع</span></div>
<div class="tile t3"><h3>فاکتور و انبارداری</h3><span>ماکرو VBA</span></div>
</div>
</section>

<section id="contact">
<div class="contact">
<h2>بیایید پروژه شما را شروع کنیم</h2>
<p>برای مشاوره و برآورد هزینه پیام بدهید یا تماس بگیرید.</p>
<div class="row" style="justify-content:center">
<a class="btn" href="tel:09901556094">تماس تلفنی</a>
<a class="btn ghost" href="https://wa.me/989901556094">واتساپ</a>
<a class="btn ghost" href="mailto:yahyataheri1365@gmail.com">ایمیل</a>
</div>
<div class="info"><span>09901556094</span><span>yahyataheri1365@gmail.com</span></div>
</div>
</section>
</main>
<footer>© یحیی طاهری</footer>

<script>
(function(){
var sheet=document.getElementById('sheet'),stage=document.getElementById('stage');
var reduce=window.matchMedia('(prefers-reduced-motion: reduce)').matches;
var base=function(){return innerWidth<=820?[48,-14]:[52,-18]};
if(!reduce){
stage.addEventListener('pointermove',function(e){var r=stage.getBoundingClientRect(),x=(e.clientX-r.left)/r.width-.5,y=(e.clientY-r.top)/r.height-.5,b=base();
sheet.style.transform='rotateX('+(b[0]-y*18)+'deg) rotateZ('+(b[1]+x*22)+'deg)'});
stage.addEventListener('pointerleave',function(){var b=base();sheet.style.transform='rotateX('+b[0]+'deg) rotateZ('+b[1]+'deg)'});
document.querySelectorAll('.card').forEach(function(c){
c.addEventListener('pointermove',function(e){var r=c.getBoundingClientRect(),x=(e.clientX-r.left)/r.width-.5,y=(e.clientY-r.top)/r.height-.5;
c.style.transform='rotateY('+(x*14)+'deg) rotateX('+(-y*14)+'deg)'});
c.addEventListener('pointerleave',function(){c.style.transform=''})})}
document.getElementById('theme').addEventListener('click',function(){
var d=document.documentElement,dark=matchMedia('(prefers-color-scheme: dark)').matches;
var cur=d.getAttribute('data-theme')||(dark?'dark':'light');
d.setAttribute('data-theme',cur==='dark'?'light':'dark')});
})();
</script>
</body>
</html>
