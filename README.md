<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Professional Portfolio – eCommerce Websites</title>
<style>
:root{--bg:#faf8f5;--card:#fff;--ink:#1c1b1a;--mute:#6b6862;--line:#e6e2db;--acc:#c2410c;--accbg:#fdeee4;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#161514;--card:#201f1d;--ink:#f3f0ea;--mute:#a5a098;--line:#34322f;--acc:#fb923c;--accbg:#3a2415}}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font-family:Georgia,'Times New Roman',serif;line-height:1.6}
.w{max-width:1060px;margin:0 auto;padding:0 22px}
nav{display:flex;justify-content:space-between;align-items:center;padding:22px 0;font-family:system-ui,sans-serif;font-size:.9rem}
nav a{color:var(--mute);text-decoration:none;margin-left:20px}
nav a:hover{color:var(--acc)}
.logo{font-weight:700;color:var(--ink);letter-spacing:.02em}
header.hero{padding:70px 0 50px}
.eyebrow{font-family:system-ui,sans-serif;text-transform:uppercase;letter-spacing:.14em;font-size:.75rem;color:var(--acc);font-weight:600}
h1{font-size:clamp(2.2rem,6vw,4rem);line-height:1.08;margin:.3em 0;font-weight:700;max-width:16ch}
.lead{font-size:1.15rem;color:var(--mute);max-width:56ch}
.stats{display:flex;gap:36px;margin-top:34px;flex-wrap:wrap;font-family:system-ui,sans-serif}
.stats b{display:block;font-size:1.9rem;font-family:Georgia,serif}
.stats span{color:var(--mute);font-size:.85rem}
h2{font-size:1.8rem;margin:60px 0 10px}
.filters{display:flex;gap:8px;flex-wrap:wrap;margin:18px 0 26px;font-family:system-ui,sans-serif}
.filters button{border:1px solid var(--line);background:var(--card);color:var(--ink);padding:7px 15px;border-radius:99px;font-size:.85rem;cursor:pointer}
.filters button.on{background:var(--acc);border-color:var(--acc);color:#fff}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(290px,1fr));gap:20px}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;overflow:hidden;display:flex;flex-direction:column;transition:transform .2s,box-shadow .2s}
.card:hover{transform:translateY(-3px);box-shadow:0 10px 28px rgba(0,0,0,.1)}
.thumb{height:130px;display:flex;align-items:center;justify-content:center;font-size:3rem;color:#fff}
.body{padding:18px 20px 20px;display:flex;flex-direction:column;gap:8px;flex:1;font-family:system-ui,sans-serif}
.tag{align-self:flex-start;background:var(--accbg);color:var(--acc);font-size:.7rem;font-weight:600;padding:3px 10px;border-radius:99px;text-transform:uppercase;letter-spacing:.06em}
.card h3{font-family:Georgia,serif;margin:2px 0 0;font-size:1.25rem}
.card p{margin:0;color:var(--mute);font-size:.92rem;flex:1}
.card a{color:var(--acc);font-weight:600;text-decoration:none;font-size:.9rem}
.card a:hover{text-decoration:underline}
.svc{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px;font-family:system-ui,sans-serif}
.svc div{border-top:2px solid var(--acc);padding-top:12px}
.svc h4{margin:0 0 4px;font-size:1rem}.svc p{margin:0;color:var(--mute);font-size:.9rem}
.contact{margin:70px 0 40px;background:var(--card);border:1px solid var(--line);border-radius:18px;padding:40px;text-align:center}
.contact a.btn{display:inline-block;margin-top:14px;background:var(--acc);color:#fff;padding:12px 26px;border-radius:99px;text-decoration:none;font-family:system-ui,sans-serif;font-weight:600}
footer{text-align:center;color:var(--mute);font-family:system-ui,sans-serif;font-size:.8rem;padding:10px 0 40px}
</style>
</head>
<body>
<div class="w">
<nav><span class="logo">YOUR NAME</span><div><a href="#work">Work</a><a href="#services">Services</a><a href="#contact">Contact</a></div></nav>

<header class="hero">
  <div class="eyebrow">Professional Portfolio</div>
  <h1>Websites that help brands sell online.</h1>
  <p class="lead">A selection of live eCommerce stores across food, bakery, fashion, jewellery and lifestyle, built for businesses in Australia, Canada, the UK and the US.</p>
  <div class="stats"><div><b>15</b><span>Live websites</span></div><div><b>5</b><span>Industries</span></div><div><b>4</b><span>Countries</span></div></div>
</header>

<section id="work">
  <h2>Selected Work</h2>
  <div class="filters" id="f"></div>
  <div class="grid" id="g"></div>
</section>

<section id="services">
  <h2>What I Do</h2>
  <div class="svc">
    <div><h4>Store Design &amp; Build</h4><p>Clean, conversion-focused storefronts that match each brand.</p></div>
    <div><h4>Product &amp; Catalogue Setup</h4><p>Collections, variants, subscriptions and bundles organised for easy shopping.</p></div>
    <div><h4>Mobile-First UX</h4><p>Fast, responsive layouts that work smoothly on every screen.</p></div>
    <div><h4>Ongoing Support</h4><p>Updates, optimisation and improvements as the business grows.</p></div>
  </div>
</section>

<section id="contact" class="contact">
  <h2 style="margin-top:0">Let’s build your next store</h2>
  <p class="lead" style="margin:0 auto">Have a project in mind? I’d love to hear about it.</p>
  <a class="btn" href="mailto:rohit45.tawar@gmail.com">rohit45.tawar@gmail.com</a>
</section>
<footer>© 2026 Your Name. All rights reserved.</footer>
</div>

<script>
const P=[
["THR1VE Meals","Food & Beverage","Australian healthy meal delivery with subscriptions, diet filters (keto, low carb, high protein) and bundles.","https://thrivemeals.com.au/","🥗","#2f8f3a"],
["Residence Supply","Home & Lifestyle","Online store for home and lifestyle products.","https://residencesupply.com/","🏠","#475569"],
["Reitmans","Fashion","Canadian women’s fashion retailer storefront.","https://www.reitmans.com/","👗","#be123c"],
["Penningtons","Fashion","Plus-size women’s fashion for the Canadian market.","https://www.penningtons.com","🛍️","#7c3aed"],
["RW&CO.","Fashion","Contemporary men’s and women’s fashion.","https://www.rw-co.com","🧥","#1f2937"],
["BelBear Bakes","Bakery & Cakes","Australian custom bakery with online ordering.","https://www.belbearbakes.com.au/","🧁","#db2777"],
["Ruwi’s Cakes","Bakery & Cakes","Australian cake studio for celebrations and custom orders.","https://ruwiscakes.com.au/","🎂","#e11d48"],
["Make My Cakes","Bakery & Cakes","UK cake business with online ordering.","https://makemycakes.co.uk/","🍰","#c2410c"],
["The Green Bakery","Bakery & Cakes","Australian bakery storefront for baked goods.","https://thegreenbakery.com.au/","🥐","#15803d"],
["Oramune","Health & Wellness","Online store for health and wellness products.","https://www.oramune.com/","🌿","#0d9488"],
["BNKR26","Lifestyle","Brand website and online storefront.","https://bnkr26.com/","⚡","#0f172a"],
["Legacy Monograms","Personalised Gifts","Personalised and monogrammed products.","https://www.legacymonograms.com/","✒️","#92400e"],
["Moss Fusion","Lifestyle","Brand storefront.","https://mossfusion.com/password","🌱","#166534"],
["Apparel Candy","Fashion","Apparel brand online store.","https://www.apparelcandy.com/","🍬","#c026d3"],
["Dreamland Jewelry","Jewellery","Online jewellery store showcasing curated collections.","https://www.dreamlandjewelry.com/","💎","#4f46e5"]
];
const cats=["All",...new Set(P.map(p=>p[1]))];
const f=document.getElementById('f'),g=document.getElementById('g');
function show(c){
  [...f.children].forEach(b=>b.classList.toggle('on',b.textContent===c));
  g.innerHTML=P.filter(p=>c==='All'||p[1]===c).map(p=>`<article class="card"><div class="thumb" style="background:${p[5]}">${p[4]}</div><div class="body"><span class="tag">${p[1]}</span><h3>${p[0]}</h3><p>${p[2]}</p><a href="${p[3]}" target="_blank" rel="noopener">Visit site →</a></div></article>`).join('');
}
cats.forEach(c=>{const b=document.createElement('button');b.textContent=c;b.onclick=()=>show(c);f.appendChild(b)});
show('All');
</script>
</body>
</html>
