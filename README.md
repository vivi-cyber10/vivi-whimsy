[index.html](https://github.com/user-attachments/files/36612417/index.html)# vivi-whimsy[Uploading in<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Vivi Whimsy</title>
<meta name="claude:search" content="Vivi Whimsy is a personal fashion, literature and lifestyle magazine written in English with a Turkish translation. It has a cover story, a contents page, eleven full essays, a winter reading list and an editor's letter. The look is black and white with large Didot-style headlines and tiny burgundy details, like Vogue or Elle. Her yazı İngilizce ve Türkçe okunabilir.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:ital,opsz,wght@0,6..96,400;0,6..96,600;1,6..96,400;1,6..96,500&family=Newsreader:ital,opsz,wght@0,6..72,400;0,6..72,500;1,6..72,400&family=Jost:wght@400;500&display=swap" rel="stylesheet">
<style>
/* Layout idea: a magazine masthead, then an asymmetric 12-column editorial grid.
   Colour: black and white; burgundy only in tiny details (numbers, hairlines, drop caps, links).
   LANGUAGE: every text is written twice: <span lang="en">...</span><span lang="tr">...</span>
   The <html lang="..."> value decides which one is shown. English is the main language. */
:root{
  --ink:#0a0a0a;
  --paper:#ffffff;
  --mute:#6a6a6a;
  --rule:#d8d8d8;
  --wine:#5a0f20;
  --wine-lit:#a32a45;
  --display:"Bodoni Moda","Didot","Bodoni 72","Times New Roman",serif;
  --text:"Newsreader","Georgia","Times New Roman",serif;
  --label:"Jost","Helvetica Neue",Arial,sans-serif;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth;color-scheme:light}
html[lang="en"] [lang="tr"],html[lang="tr"] [lang="en"]{display:none!important}
[hidden]{display:none!important}
body{margin:0;background:var(--paper);color:var(--ink);font-family:var(--text);font-size:19px;line-height:1.65;-webkit-font-smoothing:antialiased}
a{color:inherit}
a:focus-visible,summary:focus-visible,button:focus-visible{outline:2px solid var(--wine);outline-offset:3px}
h1,h2,h3{font-family:var(--display);font-weight:400;margin:0;text-wrap:balance}
p{margin:0}
.wrap{max-width:1240px;margin:0 auto;padding:0 24px}
.label{font-family:var(--label);font-size:11.5px;letter-spacing:.22em;text-transform:uppercase;font-weight:500}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}html{scroll-behavior:auto}}
</style>
</head>
<body>

<style>
.strip{background:var(--ink);color:#fff}
.strip .wrap{display:flex;justify-content:space-between;align-items:center;gap:16px;padding-top:9px;padding-bottom:9px}
.strip .label{color:#e9e9e9}
.strip i{font-style:normal;color:var(--wine-lit)}
.strip .right{display:flex;align-items:center;gap:22px}
.lang{display:flex;gap:2px}
.lang button{font-family:var(--label);font-size:11.5px;letter-spacing:.2em;font-weight:500;background:none;border:1px solid transparent;color:#bdbdbd;padding:3px 9px;cursor:pointer;transition:color .2s,border-color .2s}
.lang button:hover{color:#fff}
.lang button[aria-pressed="true"]{color:#fff;border-color:var(--wine-lit)}
@media (max-width:560px){.strip .date{display:none}}
.mast{text-align:center;padding:34px 0 0}
.mast h1{font-size:clamp(3.4rem,13.5vw,10.5rem);line-height:.9;letter-spacing:-.035em;font-weight:400}
.mast h1 a{text-decoration:none}
.mast h1 em{font-style:italic;font-weight:400;letter-spacing:-.045em}
.mast .tag{margin-top:18px;color:var(--mute);display:flex;justify-content:center;gap:14px;flex-wrap:wrap}
.mast .tag b{color:var(--wine);font-weight:500}
.dbl{border-top:3px solid var(--ink);margin-top:26px;position:relative;height:6px}
.dbl::after{content:"";position:absolute;left:0;right:0;top:3px;border-top:1px solid var(--ink)}
nav.main{position:sticky;top:0;z-index:5;background:var(--paper);border-bottom:1px solid var(--rule)}
nav.main ul{list-style:none;margin:0;padding:14px 0;display:flex;justify-content:center;gap:clamp(14px,3.2vw,40px);flex-wrap:wrap}
nav.main a{text-decoration:none;padding-bottom:3px;border-bottom:1px solid transparent;transition:border-color .2s,color .2s}
nav.main a:hover{border-color:var(--wine);color:var(--wine)}
</style>
<header>
  <div class="strip"><div class="wrap">
    <span class="label"><span lang="en">Winter Issue</span><span lang="tr">Kış Sayısı</span> <i>·</i> No. 12</span>
    <div class="right">
      <span class="label date"><span lang="en">December 20, 2026</span><span lang="tr">20 Aralık 2026</span></span>
      <div class="lang" role="group" aria-label="Language / Dil">
        <button type="button" data-l="en" aria-pressed="true">EN</button>
        <button type="button" data-l="tr" aria-pressed="false">TR</button>
      </div>
    </div>
  </div></div>
  <div class="wrap mast">
    <h1><a href="#cover">Vivi <em>Whimsy</em></a></h1>
    <p class="tag label">
      <span lang="en">Fashion</span><span lang="tr">Moda</span><b>/</b>
      <span lang="en">Literature</span><span lang="tr">Edebiyat</span><b>/</b>
      <span lang="en">Lifestyle</span><span lang="tr">Yaşam Tarzı</span>
    </p>
    <div class="dbl"></div>
  </div>
  <nav class="main" aria-label="Menu"><div class="wrap"><ul class="label">
    <li><a href="#cover"><span lang="en">Cover</span><span lang="tr">Kapak</span></a></li>
    <li><a href="#fashion"><span lang="en">Fashion</span><span lang="tr">Moda</span></a></li>
    <li><a href="#literature"><span lang="en">Literature</span><span lang="tr">Edebiyat</span></a></li>
    <li><a href="#lifestyle"><span lang="en">Lifestyle</span><span lang="tr">Yaşam Tarzı</span></a></li>
    <li><a href="#letter"><span lang="en">Editor's Letter</span><span lang="tr">Editörden</span></a></li>
  </ul></div></nav>
</header>

<style>
.hero{padding:44px 0 36px;display:grid;grid-template-columns:repeat(12,1fr);gap:40px 32px;align-items:start}
.cover{grid-column:1 / span 6;background:var(--ink);color:#fff;aspect-ratio:4/5;position:relative;display:flex;flex-direction:column;justify-content:space-between;padding:30px;overflow:hidden}
.cover::before{content:"";position:absolute;inset:14px;border:1px solid rgba(255,255,255,.3);pointer-events:none}
.cover .c-top{display:flex;justify-content:space-between;color:#d9d9d9}
.cover .c-no{font-family:var(--display);font-style:italic;font-size:clamp(7rem,20vw,17rem);line-height:.8;letter-spacing:-.05em;margin-left:-.04em}
.cover .c-word{font-family:var(--display);font-size:clamp(2.4rem,6vw,4.8rem);line-height:1;letter-spacing:-.02em}
.cover .c-word::after{content:"";display:block;width:56px;height:2px;background:var(--wine-lit);margin-top:18px}
.cover .c-foot{color:#bdbdbd}
.story{grid-column:7 / span 6;padding-top:6px}
.kicker{color:var(--wine);margin-bottom:16px}
.story h2{font-size:clamp(2.4rem,4.6vw,4.1rem);line-height:1.03;letter-spacing:-.02em}
.story h2 a{text-decoration:none}
.story .dek{font-style:italic;font-size:1.3rem;line-height:1.45;margin:22px 0;color:#222}
.byline{display:flex;gap:12px;flex-wrap:wrap;color:var(--mute);padding:14px 0;border-top:1px solid var(--rule);border-bottom:1px solid var(--rule);margin-bottom:26px}
.story p+p{margin-top:1.05em}
.story p.first::first-letter{font-family:var(--display);float:left;font-size:4.6rem;line-height:.78;padding:6px 12px 0 0;color:var(--wine)}
.more{display:inline-block;margin-top:22px;color:var(--wine);text-decoration:none;border-bottom:1px solid var(--wine);padding-bottom:2px}
.sample{grid-column:1 / -1;color:var(--mute);text-align:center;border-top:1px solid var(--rule);padding-top:14px}
@media (max-width:860px){.cover,.story{grid-column:1 / -1}}
</style>
<div id="home">
<main>
<section class="wrap hero" id="cover">
  <div class="cover" aria-hidden="true">
    <div class="c-top label"><span>Vivi Whimsy</span><span><span lang="en">Winter 2026</span><span lang="tr">Kış 2026</span></span></div>
    <div class="c-no">12</div>
    <div>
      <div class="c-word">
        <span lang="en">Black's<br><i>quiet luxury</i></span>
        <span lang="tr">Siyahın<br><i>sessiz lüksü</i></span>
      </div>
    </div>
    <div class="c-foot label"><span lang="en">Cover story · p. 04</span><span lang="tr">Kapak hikâyesi · s. 04</span></div>
  </div>
  <article class="story">
    <p class="kicker label"><span lang="en">Cover story · Fashion</span><span lang="tr">Kapak hikâyesi · Moda</span></p>
    <h2><a href="#post-black"><span lang="en">Black's Quiet Luxury</span><span lang="tr">Siyahın Sessiz Lüksü</span></a></h2>
    <p class="dek">
      <span lang="en">This winter, the quietest color in the wardrobe speaks the loudest. An essay on fewer pieces, better cuts and the right textures.</span>
      <span lang="tr">Bu kış gardırobun en sakin rengi en yüksek sesle konuşuyor. Az parça, iyi kesim ve doğru doku üzerine bir deneme.</span>
    </p>
    <div class="byline label">
      <span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span>
      <span lang="en">8 min read</span><span lang="tr">8 dk okuma</span><span>·</span>
      <span lang="en">December 20</span><span lang="tr">20 Aralık</span>
    </div>
    <p class="first">
      <span lang="en">Black is the most talked about and least explained color in fashion history. To some it is a shelter, to others a signature. I love it as a form of silence: a color with no extra words on it, which is why every detail gets heard.</span>
      <span lang="tr">Siyah, moda tarihinin en çok konuşulan ve en az açıklanan rengi. Kimine göre bir sığınak, kimine göre bir imza. Ben ise onu bir sessizlik biçimi olarak seviyorum: üzerinde fazladan söz olmayan, bu yüzden her ayrıntısı duyulan bir renk.</span>
    </p>
    <p>
      <span lang="en">Each morning in front of the mirror I check three things: the shoulder line, the way the fabric falls, and whether something is missing before I leave.</span>
      <span lang="tr">Sabah aynanın önünde üç şeye bakıyorum: omuz çizgisi, kumaşın düşüşü ve çıkarken bir şey eksik mi diye.</span>
    </p>
    <a class="more label" href="#post-black"><span lang="en">Read the full story</span><span lang="tr">Yazının tamamını oku</span></a>
  </article>
  <p class="sample label"><span lang="en">The articles on this page are sample text. Replace them with your own writing.</span><span lang="tr">Bu sayfadaki yazılar örnek metindir. Kendi yazılarınla değiştirebilirsin.</span></p>
</section>
</main>

<style>
.toc{background:var(--ink);color:#fff;padding:34px 0}
.toc .wrap{display:grid;grid-template-columns:200px 1fr;gap:28px 48px;align-items:start}
.toc h2{font-size:2rem;font-style:italic;letter-spacing:-.01em}
.toc ol{list-style:none;margin:0;padding:0;display:grid;grid-template-columns:repeat(2,1fr);gap:0 48px}
.toc li{display:flex;align-items:baseline;gap:10px;padding:10px 0;border-bottom:1px solid rgba(255,255,255,.18)}
.toc li span.t{flex:0 1 auto}
.toc li span.d{flex:1;border-bottom:1px dotted rgba(255,255,255,.35);transform:translateY(-4px)}
.toc li span.n{font-family:var(--display);font-style:italic;color:#e8e8e8}
.toc a{text-decoration:none}
.toc a:hover span.t{color:#fff;text-decoration:underline;text-decoration-color:var(--wine-lit);text-underline-offset:5px}
@media (max-width:760px){.toc .wrap{grid-template-columns:1fr}.toc ol{grid-template-columns:1fr}}
</style>
<section class="toc" aria-labelledby="ic">
  <div class="wrap">
    <h2 id="ic"><span lang="en">Contents</span><span lang="tr">İçindekiler</span></h2>
    <ol>
      <li><a href="#post-black" style="display:contents"><span class="t"><span lang="en">Black's Quiet Luxury</span><span lang="tr">Siyahın Sessiz Lüksü</span></span><span class="d"></span><span class="n">04</span></a></li>
      <li><a href="#post-coat" style="display:contents"><span class="t"><span lang="en">One Coat, Seven Days</span><span lang="tr">Tek Bir Palto, Yedi Gün</span></span><span class="d"></span><span class="n">12</span></a></li>
      <li><a href="#post-accessories" style="display:contents"><span class="t"><span lang="en">The Small Math of Accessories</span><span lang="tr">Aksesuarın Küçük Hesabı</span></span><span class="d"></span><span class="n">16</span></a></li>
      <li><a href="#post-bookshop" style="display:contents"><span class="t"><span lang="en">A Sunday in a Bookshop</span><span lang="tr">Bir Kitapçıda Geçen Pazar</span></span><span class="d"></span><span class="n">20</span></a></li>
      <li><a href="#post-woolf" style="display:contents"><span class="t"><span lang="en">Why I Keep Rereading Woolf</span><span lang="tr">Woolf'u Neden Yeniden Okurum</span></span><span class="d"></span><span class="n">24</span></a></li>
      <li><a href="#post-sunday" style="display:contents"><span class="t"><span lang="en">The Sunday Morning Ritual</span><span lang="tr">Pazar Sabahı Ritüeli</span></span><span class="d"></span><span class="n">28</span></a></li>
      <li><a href="#reading" style="display:contents"><span class="t"><span lang="en">Winter Reading List</span><span lang="tr">Kış Okuma Listesi</span></span><span class="d"></span><span class="n">34</span></a></li>
      <li><a href="#letter" style="display:contents"><span class="t"><span lang="en">Letter from the Editor</span><span lang="tr">Editörden Mektup</span></span><span class="d"></span><span class="n">40</span></a></li>
    </ol>
  </div>
</section>

<style>
.sec{padding:72px 0 24px}
.sec-head{display:flex;align-items:baseline;gap:20px;border-bottom:1px solid var(--ink);padding-bottom:14px;margin-bottom:34px}
.sec-head h2{font-size:clamp(2.2rem,5vw,3.6rem);font-style:italic;letter-spacing:-.02em;line-height:1}
.sec-head .no{color:var(--wine);margin-left:auto}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:40px 32px}
.card .thumb{aspect-ratio:4/5;background:var(--ink);margin-bottom:18px;position:relative;overflow:hidden}
.card .thumb::after{content:"";position:absolute;left:16px;bottom:16px;width:34px;height:2px;background:var(--wine-lit)}
.t-a{background:repeating-linear-gradient(90deg,#0a0a0a 0 14px,#fff 14px 15px)!important}
.t-b{background:radial-gradient(circle at 50% 42%,#fff 0 22%,#0a0a0a 22.5% 100%)!important}
.t-c{background:linear-gradient(160deg,#0a0a0a 0 58%,#fff 58% 59%,#0a0a0a 59%)!important}
.card .kicker{margin-bottom:10px}
.card h3{font-size:1.9rem;line-height:1.1;letter-spacing:-.015em;margin-bottom:10px}
.card p.d{color:#333;font-size:1.02rem;line-height:1.55}
.card .meta{color:var(--mute);margin-top:14px}
.card a{text-decoration:none}
.card a:hover h3{text-decoration:underline;text-decoration-color:var(--wine);text-underline-offset:6px;text-decoration-thickness:1px}
@media (max-width:900px){.cards{grid-template-columns:1fr 1fr}}
@media (max-width:600px){.cards{grid-template-columns:1fr}}
</style>
<section class="wrap sec" id="fashion">
  <div class="sec-head"><h2><span lang="en">Fashion</span><span lang="tr">Moda</span></h2><span class="no label"><span lang="en">Section 01</span><span lang="tr">Bölüm 01</span></span></div>
  <div class="cards">
    <article class="card"><a href="#post-coat"><div class="thumb t-a" aria-hidden="true"></div>
      <p class="kicker label"><span lang="en">Capsule wardrobe</span><span lang="tr">Kapsül gardırop</span></p>
      <h3><span lang="en">One Coat, Seven Days</span><span lang="tr">Tek Bir Palto, Yedi Gün</span></h3>
      <p class="d"><span lang="en">The same black coat can be worn seven different ways in one week. Which pieces should go with it?</span><span lang="tr">Aynı siyah paltoyu bir hafta boyunca yedi farklı şekilde giymek mümkün. Hangi parçalar ona eşlik etmeli?</span></p>
      <p class="meta label"><span lang="en">6 min read</span><span lang="tr">6 dk okuma</span></p></a></article>
    <article class="card"><a href="#post-accessories"><div class="thumb t-b" aria-hidden="true"></div>
      <p class="kicker label"><span lang="en">Accessories</span><span lang="tr">Aksesuar</span></p>
      <h3><span lang="en">The Small Math of Accessories</span><span lang="tr">Aksesuarın Küçük Hesabı</span></h3>
      <p class="d"><span lang="en">A pair of earrings, a leather glove, a slim watch. On the effect of a few details chosen well.</span><span lang="tr">Bir çift küpe, deri bir eldiven, ince bir saat. Az ama yerinde seçilen detayların etkisi üzerine.</span></p>
      <p class="meta label"><span lang="en">5 min read</span><span lang="tr">5 dk okuma</span></p></a></article>
    <article class="card"><a href="#post-vintage"><div class="thumb t-c" aria-hidden="true"></div>
      <p class="kicker label"><span lang="en">Secondhand</span><span lang="tr">İkinci el</span></p>
      <h3><span lang="en">The Elegant Face of Vintage</span><span lang="tr">Vintage'ın Zarif Yüzü</span></h3>
      <p class="d"><span lang="en">An old blazer carries a new story. Small rules for finding the right piece at the market.</span><span lang="tr">Eski bir blazer yeni bir hikâye taşır. Pazarda doğru parçayı bulmanın küçük kuralları.</span></p>
      <p class="meta label"><span lang="en">7 min read</span><span lang="tr">7 dk okuma</span></p></a></article>
  </div>
</section>

<style>
.lit{background:var(--ink);color:#fff;margin-top:72px;padding:72px 0}
.lit .sec-head{border-color:rgba(255,255,255,.5)}
.lit .sec-head .no{color:#bdbdbd}
.lit .grid{display:grid;grid-template-columns:7fr 5fr;gap:48px 64px}
.lit .kicker{color:#cfcfcf}
.lit h3{font-size:clamp(2rem,3.8vw,3.1rem);line-height:1.08;letter-spacing:-.015em;margin-bottom:18px}
.lit h3 a{text-decoration:none}
.lit .big{font-style:italic;font-size:1.28rem;line-height:1.5;color:#ececec;margin-bottom:18px}
.lit p.body{color:#d6d6d6}
.lit p.body+p.body{margin-top:1em}
.lit .more{display:inline-block;margin-top:26px;color:#fff;text-decoration:none;border-bottom:1px solid var(--wine-lit);padding-bottom:3px}
.lit .also{margin-top:40px;border-top:1px solid rgba(255,255,255,.25)}
.lit .also a{display:block;text-decoration:none;padding:20px 0;border-bottom:1px solid rgba(255,255,255,.18)}
.lit .also h4{font-family:var(--display);font-weight:400;font-size:1.6rem;line-height:1.15;margin:6px 0 6px}
.lit .also p{color:#c9c9c9;font-size:1rem;line-height:1.5}
.lit .also a:hover h4{text-decoration:underline;text-decoration-color:var(--wine-lit);text-underline-offset:5px;text-decoration-thickness:1px}
.lit aside{border-left:1px solid rgba(255,255,255,.25);padding-left:36px}
.lit aside h4{font-family:var(--display);font-style:italic;font-weight:400;font-size:1.7rem;margin:0 0 6px}
.lit ol{list-style:none;margin:20px 0 0;padding:0}
.lit ol li{display:grid;grid-template-columns:44px 1fr;gap:8px;padding:15px 0;border-top:1px solid rgba(255,255,255,.18)}
.lit ol li:last-child{border-bottom:1px solid rgba(255,255,255,.18)}
.lit .num{font-family:var(--display);font-style:italic;font-size:1.5rem;line-height:1.2;color:#bdbdbd}
.lit .bk{font-family:var(--display);font-size:1.22rem;line-height:1.25}
.lit .au{color:#b5b5b5;margin-top:4px}
@media (max-width:860px){.lit .grid{grid-template-columns:1fr}.lit aside{border-left:0;padding-left:0;border-top:1px solid rgba(255,255,255,.25);padding-top:32px}}
</style>
<section class="lit" id="literature">
  <div class="wrap">
    <div class="sec-head"><h2><span lang="en">Literature</span><span lang="tr">Edebiyat</span></h2><span class="no label"><span lang="en">Section 02</span><span lang="tr">Bölüm 02</span></span></div>
    <div class="grid">
      <article>
        <p class="kicker label"><span lang="en">Essay</span><span lang="tr">Deneme</span></p>
        <h3><a href="#post-bookshop"><span lang="en">A Sunday in a Bookshop</span><span lang="tr">Bir Kitapçıda Geçen Pazar</span></a></h3>
        <p class="big"><span lang="en">Wandering between shelves is like getting to know a city on foot for the first time. You don't know what you are looking for, but you know it when you find it.</span><span lang="tr">Raflar arasında dolaşmak, bir şehri ilk kez yürüyerek tanımak gibi. Neyi aradığını bilmiyorsun, ama bulduğunda biliyorsun.</span></p>
        <p class="body"><span lang="en">I have made it a habit to visit a small bookshop on Sunday afternoons. I leave my phone at the bottom of my bag, the bell on the door rings, and time slows a little.</span><span lang="tr">Pazar öğleden sonraları küçük bir kitapçıya gitmeyi âdet edindim. Telefonu çantanın dibine bırakıyorum, kapıdaki zil çalıyor ve zaman biraz yavaşlıyor.</span></p>
        <a class="more label" href="#post-bookshop"><span lang="en">Read the full essay</span><span lang="tr">Yazının tamamı</span></a>
        <div class="also">
          <a href="#post-woolf"><span class="label" style="color:#bdbdbd"><span lang="en">Rereading</span><span lang="tr">Yeniden okuma</span></span><h4><span lang="en">Why I Keep Rereading Woolf</span><span lang="tr">Woolf'u Neden Yeniden Okurum</span></h4><p><span lang="en">The book stays the same. The reader does not.</span><span lang="tr">Kitap aynı kalır. Okur kalmaz.</span></p></a>
          <a href="#post-nights"><span class="label" style="color:#bdbdbd"><span lang="en">Recommendations</span><span lang="tr">Öneriler</span></span><h4><span lang="en">Four Books for Long Winter Nights</span><span lang="tr">Uzun Kış Geceleri İçin Dört Kitap</span></h4><p><span lang="en">One for each mood, from melancholy to mischief.</span><span lang="tr">Her ruh haline bir kitap, hüzünden muziplığa.</span></p></a>
        </div>
      </article>
      <aside id="reading">
        <h4><span lang="en">Vivi's Winter Reading List</span><span lang="tr">Vivi'nin Kış Okuma Listesi</span></h4>
        <p class="label" style="color:#bdbdbd"><span lang="en">Five books, one winter</span><span lang="tr">Beş kitap, bir kış</span></p>
        <ol>
          <li><span class="num">I</span><div><div class="bk">Orlando</div><div class="au label">Virginia Woolf</div></div></li>
          <li><span class="num">II</span><div><div class="bk"><span lang="en">Madonna in a Fur Coat</span><span lang="tr">Kürk Mantolu Madonna</span></div><div class="au label">Sabahattin Ali</div></div></li>
          <li><span class="num">III</span><div><div class="bk">Bonjour Tristesse</div><div class="au label">Françoise Sagan</div></div></li>
          <li><span class="num">IV</span><div><div class="bk"><span lang="en">The Time Regulation Institute</span><span lang="tr">Saatleri Ayarlama Enstitüsü</span></div><div class="au label">Ahmet Hamdi Tanpınar</div></div></li>
          <li><span class="num">V</span><div><div class="bk">Mrs Dalloway</div><div class="au label">Virginia Woolf</div></div></li>
        </ol>
      </aside>
    </div>
  </div>
</section>

<style>
.life-list{display:grid;grid-template-columns:5fr 7fr;gap:48px 64px;align-items:start}
.life-feature{border-top:3px solid var(--ink);padding-top:22px;position:sticky;top:80px}
.life-feature h3{font-size:clamp(2.2rem,4vw,3.3rem);line-height:1.05;letter-spacing:-.02em;margin:10px 0 18px}
.life-feature h3 a{text-decoration:none}
.life-feature p.d{font-style:italic;font-size:1.2rem;line-height:1.5}
.life-items{display:flex;flex-direction:column}
.li{display:grid;grid-template-columns:64px 1fr;gap:20px;padding:28px 0;border-bottom:1px solid var(--rule);text-decoration:none}
.li:first-child{padding-top:0}
.li .n{font-family:var(--display);font-style:italic;font-size:2.6rem;line-height:1;color:var(--wine)}
.li h3{font-size:1.8rem;line-height:1.12;margin-bottom:8px;letter-spacing:-.01em}
.li p{color:#333;font-size:1.02rem;line-height:1.55}
.li:hover h3{text-decoration:underline;text-decoration-color:var(--wine);text-underline-offset:6px;text-decoration-thickness:1px}
@media (max-width:860px){.life-list{grid-template-columns:1fr}.life-feature{position:static}}
</style>
<section class="wrap sec" id="lifestyle">
  <div class="sec-head"><h2><span lang="en">Lifestyle</span><span lang="tr">Yaşam Tarzı</span></h2><span class="no label"><span lang="en">Section 03</span><span lang="tr">Bölüm 03</span></span></div>
  <div class="life-list">
    <article class="life-feature">
      <p class="kicker label"><span lang="en">Ritual</span><span lang="tr">Ritüel</span></p>
      <h3><a href="#post-sunday"><span lang="en">The Sunday Morning Ritual</span><span lang="tr">Pazar Sabahı Ritüeli</span></a></h3>
      <p class="d"><span lang="en">Phone in the drawer, tea brewing, window ajar. How to build the two slowest hours of the week.</span><span lang="tr">Telefon çekmecede, çay demde, pencere aralık. Haftanın en yavaş iki saati nasıl kurulur?</span></p>
      <p class="meta label" style="color:var(--mute);margin-top:18px"><span lang="en">4 min read</span><span lang="tr">4 dk okuma</span></p>
    </article>
    <div class="life-items">
      <a class="li" href="#post-home"><span class="n">01</span><div><p class="kicker label" style="margin-bottom:6px"><span lang="en">Home</span><span lang="tr">Ev</span></p><h3><span lang="en">Small Luxuries at Home</span><span lang="tr">Evde Küçük Lüksler</span></h3><p><span lang="en">A candle, a linen cloth, a thin porcelain cup. Three simple secrets of a home that looks cared for without being expensive.</span><span lang="tr">Bir mum, keten bir örtü, ince porselen bir fincan. Pahalı olmadan özenli görünen bir evin üç basit sırrı.</span></p></div></a>
      <a class="li" href="#post-slowcity"><span class="n">02</span><div><p class="kicker label" style="margin-bottom:6px"><span lang="en">Travel</span><span lang="tr">Seyahat</span></p><h3><span lang="en">A Slow City Weekend</span><span lang="tr">Yavaş Bir Şehir Haftasonu</span></h3><p><span lang="en">No route, no list. A coffee, an exhibition, a dinner. A way to get to know a city without rushing it.</span><span lang="tr">Rota yok, liste yok. Bir kahve, bir sergi, bir akşam yemeği. Bir şehri aceleye getirmeden tanımanın yolu.</span></p></div></a>
      <a class="li" href="#post-burgundy"><span class="n">03</span><div><p class="kicker label" style="margin-bottom:6px"><span lang="en">Beauty</span><span lang="tr">Güzellik</span></p><h3><span lang="en">Burgundy Lips, Bare Skin</span><span lang="tr">Bordo Dudak, Sade Cilt</span></h3><p><span lang="en">One dark lipstick and simplicity everywhere else. The most elegant form of a beauty routine for the winter months.</span><span lang="tr">Tek bir koyu renk ruj ve geri kalanında sadelik. Kış ayları için güzellik rutininin en şık hâli.</span></p></div></a>
    </div>
  </div>
</section>

<style>
.letter{margin-top:80px;padding:84px 0;border-top:3px solid var(--ink);border-bottom:1px solid var(--ink);text-align:center}
.letter .wrap{max-width:780px}
.letter .kicker{margin-bottom:22px}
.letter blockquote{margin:0;font-family:var(--display);font-style:italic;font-size:clamp(1.8rem,4vw,2.9rem);line-height:1.22;letter-spacing:-.015em;text-wrap:balance}
.letter blockquote::before{content:"";display:block;width:44px;height:2px;background:var(--wine);margin:0 auto 28px}
.letter p.b{margin-top:32px;text-align:left;color:#222}
.letter p.b+p.b{margin-top:1em}
.sig{margin-top:34px;font-family:var(--display);font-style:italic;font-size:2.2rem;letter-spacing:-.02em}
.sig small{display:block;font-family:var(--label);font-style:normal;font-size:11.5px;letter-spacing:.22em;text-transform:uppercase;color:var(--mute);margin-top:6px}
</style>
<section class="letter" id="letter">
  <div class="wrap">
    <p class="kicker label"><span lang="en">Letter from the editor</span><span lang="tr">Editörden mektup</span></p>
    <blockquote><span lang="en">A good page is like a good coat: understated, yet every detail in its place.</span><span lang="tr">İyi bir sayfa, iyi bir palto gibidir: gösterişsiz, ama her ayrıntısı yerli yerinde.</span></blockquote>
    <p class="b"><span lang="en">Vivi Whimsy was born to gather everything I am curious about in one place: what I wear, what I read, the small things I add to my home and my days. There is no rush here. Every issue brings a little fashion, a little literature and a little excuse to slow down.</span><span lang="tr">Vivi Whimsy, merak ettiğim her şeyi tek bir yerde toplamak için doğdu: giydiklerim, okuduklarım, evime ve günlerime kattığım küçük şeyler. Burada acele yok. Her sayıda biraz moda, biraz edebiyat ve biraz da yavaşlamak için bahane bulacaksın.</span></p>
    <p class="b"><span lang="en">The writing will grow over time. For now I am leaving the door ajar. Come in and make yourself comfortable.</span><span lang="tr">Yazılar zamanla çoğalacak. Şimdilik kapıyı aralık bırakıyorum. İçeri girip rahatına bak.</span></p>
    <div class="sig">Vivi<small><span lang="en">Founder and editor</span><span lang="tr">Kurucu ve editör</span></small></div>
  </div>
</section>
</div>

<style>
.post{padding:44px 0 80px}
.narrow{max-width:780px}
.back{display:inline-block;margin-bottom:30px;color:var(--wine);text-decoration:none;border-bottom:1px solid var(--wine);padding-bottom:2px}
.post h1{font-size:clamp(2.6rem,6vw,4.6rem);line-height:1.02;letter-spacing:-.025em;margin-bottom:22px}
.post .dek{font-style:italic;font-size:1.35rem;line-height:1.45;color:#222;margin-bottom:22px}
.post .byline{margin-bottom:0}
.art{aspect-ratio:16/9;background:var(--ink);margin:32px 0 42px;position:relative;overflow:hidden}
.art::before{content:"";position:absolute;inset:12px;border:1px solid rgba(255,255,255,.3);pointer-events:none}
.art::after{content:"";position:absolute;left:28px;bottom:28px;width:48px;height:2px;background:var(--wine-lit)}
.a1{background:repeating-linear-gradient(90deg,#0a0a0a 0 18px,#fff 18px 19px)}
.a2{background:radial-gradient(circle at 50% 50%,#fff 0 24%,#0a0a0a 24.4% 100%)}
.a3{background:linear-gradient(165deg,#0a0a0a 0 60%,#fff 60% 60.6%,#0a0a0a 60.6%)}
.a4{background:linear-gradient(#fff 0 1px,transparent 1px) 0 0/100% 38px,linear-gradient(90deg,#fff 0 1px,transparent 1px) 0 0/38px 100%,#0a0a0a}
.a5{background:radial-gradient(ellipse 30% 70% at 50% 100%,#fff 0 99%,transparent 100%),#0a0a0a}
.post .body p{margin-top:1.1em}
.post .body p.first{margin-top:0}
.post .body p.first::first-letter{font-family:var(--display);float:left;font-size:4.8rem;line-height:.78;padding:6px 12px 0 0;color:var(--wine)}
.post .body h2{font-size:1.9rem;font-style:italic;letter-spacing:-.01em;margin:1.6em 0 0}
.post blockquote.pq{margin:1.6em 0;padding:0;font-family:var(--display);font-style:italic;font-size:clamp(1.6rem,3.2vw,2.2rem);line-height:1.25;letter-spacing:-.01em;text-wrap:balance}
.post blockquote.pq::before{content:"";display:block;width:44px;height:2px;background:var(--wine);margin-bottom:20px}
.end{margin-top:56px;padding-top:26px;border-top:3px solid var(--ink);display:flex;justify-content:space-between;flex-wrap:wrap;gap:16px}
.end a{color:var(--wine);text-decoration:none;border-bottom:1px solid var(--wine);padding-bottom:2px}
</style>
<div id="posts">

<article class="post" id="post-black" hidden><div class="wrap narrow">
  <a class="back label" href="#fashion">← <span lang="en">Fashion</span><span lang="tr">Moda</span></a>
  <p class="kicker label"><span lang="en">Cover story · Fashion</span><span lang="tr">Kapak hikâyesi · Moda</span></p>
  <h1><span lang="en">Black's Quiet Luxury</span><span lang="tr">Siyahın Sessiz Lüksü</span></h1>
  <p class="dek"><span lang="en">This winter, the quietest color in the wardrobe speaks the loudest. An essay on fewer pieces, better cuts and the right textures.</span><span lang="tr">Bu kış gardırobun en sakin rengi en yüksek sesle konuşuyor. Az parça, iyi kesim ve doğru doku üzerine bir deneme.</span></p>
  <div class="byline label"><span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span><span lang="en">8 min read</span><span lang="tr">8 dk okuma</span><span>·</span><span lang="en">December 20</span><span lang="tr">20 Aralık</span></div>
  <div class="art a1" aria-hidden="true"></div>
  <div class="body">
    <p class="first"><span lang="en">Black is the most talked about and least explained color in fashion history. To some it is a shelter, to others a signature. I love it as a form of silence: a color with no extra words on it, which is why every detail gets heard.</span><span lang="tr">Siyah, moda tarihinin en çok konuşulan ve en az açıklanan rengi. Kimine göre bir sığınak, kimine göre bir imza. Ben ise onu bir sessizlik biçimi olarak seviyorum: üzerinde fazladan söz olmayan, bu yüzden her ayrıntısı duyulan bir renk.</span></p>
    <p><span lang="en">Each morning in front of the mirror I check three things: the shoulder line, the way the fabric falls, and whether something is missing before I leave. Black brings these three questions forward without mercy. It hides a bad cut, and it lets a good fabric shine on its own.</span><span lang="tr">Sabah aynanın önünde üç şeye bakıyorum: omuz çizgisi, kumaşın düşüşü ve çıkarken bir şey eksik mi diye. Siyah bu üç soruyu acımasızca öne çıkarır. Kötü bir kesimi saklamaz, iyi bir kumaşı ise tek başına parlatır.</span></p>
    <p><span lang="en">That is why, when I invest in a black piece, I look at the texture first. Wool crepe, heavy satin, fine knit or matte leather: each holds the light differently. The same black behaves like five different shades on different surfaces.</span><span lang="tr">Bu yüzden siyah bir parçaya yatırım yaparken önce dokuya bakıyorum. Yün krep, ağır saten, ince bir triko ya da mat bir deri; her biri ışığı başka türlü tutuyor. Aynı siyah, farklı yüzeylerde beş farklı ton gibi davranıyor.</span></p>
    <blockquote class="pq"><span lang="en">Luxury often hides not in quantity but in one small move made in the right place.</span><span lang="tr">Lüks çoğu zaman miktarda değil, doğru yerde yapılan küçük bir hamlede saklı.</span></blockquote>
    <p><span lang="en">The second rule is proportion. A long coat with slim trousers, a loose shirt with a sharp skirt. If one piece speaks, the other stays quiet. One statement is enough; the rest is there to carry it.</span><span lang="tr">İkinci kural oranlar. Uzun bir palto ile dar bir pantolon, bol bir gömlekle keskin bir etek. Bir parça konuşuyorsa diğeri susuyor. Tek bir iddia yeterli; geri kalanı o iddiayı taşımak için orada.</span></p>
    <p><span lang="en">Finally, I add a small gleam: a pair of pearl earrings, a fine gold chain or a deep burgundy lipstick. Next to black, that much is enough.</span><span lang="tr">Son olarak küçük bir parıltı ekliyorum: bir çift inci küpe, ince bir altın zincir ya da koyu bordo bir ruj. Siyahın yanında bu kadarı yetiyor.</span></p>
    <p><span lang="en">So here is my winter rule: buy one black piece a season, wear it until it knows you, and let the rest of the wardrobe learn to keep quiet around it.</span><span lang="tr">Kış kuralım şu: her sezon tek bir siyah parça al, seni tanıyana kadar giy ve gardırobun geri kalanına onun yanında susmayı öğret.</span></p>
  </div>
  <div class="end label"><a href="#fashion">← <span lang="en">More fashion</span><span lang="tr">Daha fazla moda</span></a><a href="#post-coat"><span lang="en">Next: One Coat, Seven Days</span><span lang="tr">Sıradaki: Tek Bir Palto, Yedi Gün</span> →</a></div>
</div></article>

<article class="post" id="post-coat" hidden><div class="wrap narrow">
  <a class="back label" href="#fashion">← <span lang="en">Fashion</span><span lang="tr">Moda</span></a>
  <p class="kicker label"><span lang="en">Capsule wardrobe</span><span lang="tr">Kapsül gardırop</span></p>
  <h1><span lang="en">One Coat, Seven Days</span><span lang="tr">Tek Bir Palto, Yedi Gün</span></h1>
  <p class="dek"><span lang="en">The same black coat can be worn seven different ways in one week. Which pieces should go with it?</span><span lang="tr">Aynı siyah paltoyu bir hafta boyunca yedi farklı şekilde giymek mümkün. Hangi parçalar ona eşlik etmeli?</span></p>
  <div class="byline label"><span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span><span lang="en">6 min read</span><span lang="tr">6 dk okuma</span><span>·</span><span lang="en">December 14</span><span lang="tr">14 Aralık</span></div>
  <div class="art a3" aria-hidden="true"></div>
  <div class="body">
    <p class="first"><span lang="en">I own one coat I would save from a fire: long, single-breasted, black, cut from a wool and cashmere blend. It fits through the shoulders, which is the only part a tailor cannot truly fix. Everything I wear in winter is quietly negotiated around it.</span><span lang="tr">Yangında kurtaracağım tek bir paltom var: uzun, tek sıra düğmeli, siyah, yün ve kaşmir karışımı. Omuzlarda tam oturuyor ve bir terzinin gerçekten düzeltemeyeceği tek yer de orası. Kışın giydiğim her şey sessizce onun etrafında şekilleniyor.</span></p>
    <h2><span lang="en">Monday to Wednesday</span><span lang="tr">Pazartesi'den Çarşamba'ya</span></h2>
    <p><span lang="en">Monday is for work: tailored trousers, a crisp white shirt, flat loafers, the coat buttoned to the top. Tuesday softens it with a knit dress and low boots, coat worn open so the line of the dress shows. On Wednesday I go for jeans and a ribbed black tee, and the coat does all the dressing up.</span><span lang="tr">Pazartesi iş günü: ütülü pantolon, ak bir gömlek, düz mokasen ve sonuna kadar iliklenmiş palto. Salı, örgü bir elbise ve alçak botlarla yumuşuyor; palto açık, elbisenin çizgisi görünüyor. Çarşamba kot ve ince çizgili siyah bir tişört; bütün şıklığı palto üstleniyor.</span></p>
    <h2><span lang="en">Thursday to Friday</span><span lang="tr">Perşembe'den Cuma'ya</span></h2>
    <p><span lang="en">Thursday is a slip skirt under a chunky sweater, the one day the coat meets texture instead of tailoring. Friday evening is the reward: a satin dress, the coat belted at the waist, a bold earring and nothing else.</span><span lang="tr">Perşembe, kalın bir kazağın altında saten bir etek; palto o gün kesimle değil dokuyla buluşuyor. Cuma akşamı ödül günü: saten bir elbise, belden kemerli palto, iddialı bir küpe ve başka hiçbir şey.</span></p>
    <blockquote class="pq"><span lang="en">The coat does not repeat itself. The woman inside it simply changes the question.</span><span lang="tr">Palto kendini tekrar etmiyor. İçindeki kadın yalnızca soruyu değiştiriyor.</span></blockquote>
    <h2><span lang="en">The weekend</span><span lang="tr">Hafta sonu</span></h2>
    <p><span lang="en">Saturday is soft grey sweatpants and white sneakers, but because the coat is sharp, the whole look reads as intentional. Sunday is a silk shirt, a scarf and a walk to the bakery. Seven days, one coat, no repeats anyone would notice.</span><span lang="tr">Cumartesi yumuşak gri bir eşofman ve beyaz spor ayakkabı; ama palto keskin olduğu için bütün görünüm bilinçli duruyor. Pazar, ipek bir gömlek, bir fular ve fırına yürüyüş. Yedi gün, tek palto ve kimsenin fark etmeyeceği tekrarlar.</span></p>
    <p><span lang="en">If you are building your own, start here: choose the coat first, spend more on it than feels reasonable, and let cheaper pieces orbit around it.</span><span lang="tr">Kendi gardırobunu kuruyorsan buradan başla: önce paltoyu seç, makul görünenden biraz fazla harca ve ucuz parçaların onun etrafında dönmesine izin ver.</span></p>
  </div>
  <div class="end label"><a href="#fashion">← <span lang="en">More fashion</span><span lang="tr">Daha fazla moda</span></a><a href="#post-accessories"><span lang="en">Next: The Small Math of Accessories</span><span lang="tr">Sıradaki: Aksesuarın Küçük Hesabı</span> →</a></div>
</div></article>

<article class="post" id="post-accessories" hidden><div class="wrap narrow">
  <a class="back label" href="#fashion">← <span lang="en">Fashion</span><span lang="tr">Moda</span></a>
  <p class="kicker label"><span lang="en">Accessories</span><span lang="tr">Aksesuar</span></p>
  <h1><span lang="en">The Small Math of Accessories</span><span lang="tr">Aksesuarın Küçük Hesabı</span></h1>
  <p class="dek"><span lang="en">A pair of earrings, a leather glove, a slim watch. On the effect of a few details chosen well.</span><span lang="tr">Bir çift küpe, deri bir eldiven, ince bir saat. Az ama yerinde seçilen detayların etkisi üzerine.</span></p>
  <div class="byline label"><span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span><span lang="en">5 min read</span><span lang="tr">5 dk okuma</span><span>·</span><span lang="en">December 9</span><span lang="tr">9 Aralık</span></div>
  <div class="art a2" aria-hidden="true"></div>
  <div class="body">
    <p class="first"><span lang="en">I count my accessories before I leave the house, the way some people count their keys. My rule is three: one thing that catches light, one thing that is touched, and one thing that stays quiet. Less than three feels unfinished. More than three starts to sound like a sales pitch.</span><span lang="tr">Evden çıkmadan önce aksesuarlarımı sayarım, kimilerinin anahtarlarını saydığı gibi. Kuralım üç: ışığı yakalayan bir şey, dokunulan bir şey ve sessiz kalan bir şey. Üçten azı eksik hissettirir. Üçten fazlası satış konuşmasına benzemeye başlar.</span></p>
    <p><span lang="en">The thing that catches light is usually earrings: small pearls, a plain gold hoop, one crisp drop. They frame the face, and they do it without asking for attention. The thing that is touched is leather gloves or a soft scarf, something your hands reach for all day and that quietly shows how well you chose.</span><span lang="tr">Işığı yakalayan şey genellikle küpedir: küçük inciler, sade bir altın halka, tek bir damla. Yüzü çerçeveler ve bunu dikkat istemeden yapar. Dokunulan şey deri eldiven ya da yumuşak bir fulardır; ellerin gün boyu ona uzanır ve ne kadar iyi seçildiğini sessizce gösterir.</span></p>
    <blockquote class="pq"><span lang="en">The quiet one is the one people remember: a slim watch, a plain leather bag.</span><span lang="tr">İnsanların hatırladığı hep sessiz olandır: ince bir saat, sade bir deri çanta.</span></blockquote>
    <p><span lang="en">Before I close the door I do the old subtraction: I look in the mirror once more and remove one thing. If the outfit still holds, it was extra. If it collapses, I put it back and leave with a clear conscience.</span><span lang="tr">Kapıyı kapatmadan önce eski çıkarma işlemini yaparım: aynaya bir kez daha bakıp bir şeyi çıkarırım. Görünüm hâlâ ayaktaysa o fazlaymış. Çöküyorsa geri takarım ve içim rahat çıkarım.</span></p>
    <p><span lang="en">Good accessories are bought slowly. I would rather wait a season for the right pair of earrings than own five that are almost right. The math is simple: fewer, better, worn often.</span><span lang="tr">İyi aksesuar yavaş alınır. Neredeyse doğru olan beş çift yerine, doğru çifti bir sezon beklemeyi tercih ederim. Hesap basit: daha az, daha iyi, sık giyilen.</span></p>
  </div>
  <div class="end label"><a href="#fashion">← <span lang="en">More fashion</span><span lang="tr">Daha fazla moda</span></a><a href="#post-vintage"><span lang="en">Next: The Elegant Face of Vintage</span><span lang="tr">Sıradaki: Vintage'ın Zarif Yüzü</span> →</a></div>
</div></article>

<article class="post" id="post-vintage" hidden><div class="wrap narrow">
  <a class="back label" href="#fashion">← <span lang="en">Fashion</span><span lang="tr">Moda</span></a>
  <p class="kicker label"><span lang="en">Secondhand</span><span lang="tr">İkinci el</span></p>
  <h1><span lang="en">The Elegant Face of Vintage</span><span lang="tr">Vintage'ın Zarif Yüzü</span></h1>
  <p class="dek"><span lang="en">An old blazer carries a new story. Small rules for finding the right piece at the market.</span><span lang="tr">Eski bir blazer yeni bir hikâye taşır. Pazarda doğru parçayı bulmanın küçük kuralları.</span></p>
  <div class="byline label"><span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span><span lang="en">7 min read</span><span lang="tr">7 dk okuma</span><span>·</span><span lang="en">December 2</span><span lang="tr">2 Aralık</span></div>
  <div class="art a4" aria-hidden="true"></div>
  <div class="body">
    <p class="first"><span lang="en">The best blazer I own cost me less than a lunch. It was hanging between a floral dress and a pile of belts, and it had a lining the color of old wine. I tried it on and the room went a little quieter. That is how I know a piece is right.</span><span lang="tr">Sahip olduğum en iyi blazer bana bir öğle yemeğinden az tuttu. Çiçekli bir elbise ile bir yığın kemerin arasında asılıydı ve astarı eski şarap rengindeydi. Üzerime geçirdim ve oda biraz sessizleşti. Bir parçanın doğru olduğunu böyle anlarım.</span></p>
    <p><span lang="en">Here is how I shop. First I turn the garment inside out. Seams that are neat on the inside tell you how it was made. A real lining, generous hems and sturdy buttons are signs of care. I look for natural fibers: wool, silk, linen, cotton. They age well, and they forgive.</span><span lang="tr">Ben şöyle alışveriş yaparım. Önce parçayı ters çeviririm. İçten düzgün dikişler nasıl yapıldığını anlatır. Gerçek bir astar, cömert etek ucu payları ve sağlam düğmeler özenin işaretidir. Doğal liflere bakarım: yün, ipek, keten, pamuk. İyi eskirler ve bağışlayıcıdırlar.</span></p>
    <p><span lang="en">Then I try it on and raise my arms. If the sleeves lock and the back pulls, it is not for me, no matter how pretty. I also smell it. A little mustiness airs out. A strong chemical or mold smell does not.</span><span lang="tr">Sonra giyip kollarımı kaldırırım. Kollar kilitleniyor ve sırt geriliyorsa, ne kadar güzel olursa olsun bana göre değil. Bir de koklarım. Hafif küf kokusu havalanınca geçer. Keskin kimyasal ya da küf kokusu geçmez.</span></p>
    <blockquote class="pq"><span lang="en">Buy the fit and tailor the rest.</span><span lang="tr">Oturuşu satın al, gerisini terzi halleder.</span></blockquote>
    <p><span lang="en">A good tailor can shorten a hem or take in a waist for a fair price. Shoulders are harder. So I choose pieces that fit through the shoulders and budget a small amount for the rest.</span><span lang="tr">İyi bir terzi etek boyunu kısaltabilir ya da beli daraltabilir, hem de makul bir fiyata. Omuzlar daha zordur. Bu yüzden omuzlarda oturan parçaları seçip geri kalanı için küçük bir bütçe ayırırım.</span></p>
    <p><span lang="en">And I keep to simple cuts. A plain black blazer, a silk blouse, a wool skirt: they look timeless because they were never trying to be of their moment. The loud pieces belong in a museum. The quiet ones belong in your closet.</span><span lang="tr">Sade kesimlere bağlı kalırım. Düz siyah bir blazer, ipek bir bluz, yün bir etek: zamansız görünürler çünkü hiçbir zaman döneme ait olmaya çalışmadılar. Gürültülü parçalar müzeye ait. Sessiz olanlar gardırobuna.</span></p>
  </div>
  <div class="end label"><a href="#fashion">← <span lang="en">More fashion</span><span lang="tr">Daha fazla moda</span></a><a href="#post-bookshop"><span lang="en">Next: A Sunday in a Bookshop</span><span lang="tr">Sıradaki: Bir Kitapçıda Geçen Pazar</span> →</a></div>
</div></article>

<article class="post" id="post-bookshop" hidden><div class="wrap narrow">
  <a class="back label" href="#literature">← <span lang="en">Literature</span><span lang="tr">Edebiyat</span></a>
  <p class="kicker label"><span lang="en">Essay</span><span lang="tr">Deneme</span></p>
  <h1><span lang="en">A Sunday in a Bookshop</span><span lang="tr">Bir Kitapçıda Geçen Pazar</span></h1>
  <p class="dek"><span lang="en">Wandering between shelves is like getting to know a city on foot for the first time. You don't know what you are looking for, but you know it when you find it.</span><span lang="tr">Raflar arasında dolaşmak, bir şehri ilk kez yürüyerek tanımak gibi. Neyi aradığını bilmiyorsun, ama bulduğunda biliyorsun.</span></p>
  <div class="byline label"><span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span><span lang="en">6 min read</span><span lang="tr">6 dk okuma</span><span>·</span><span lang="en">November 29</span><span lang="tr">29 Kasım</span></div>
  <div class="art a5" aria-hidden="true"></div>
  <div class="body">
    <p class="first"><span lang="en">I have made it a habit to visit a small bookshop on Sunday afternoons. I leave my phone at the bottom of my bag, the bell on the door rings, and time slows a little. The shelves seem arranged not by author but by the mood of the bookseller.</span><span lang="tr">Pazar öğleden sonraları küçük bir kitapçıya gitmeyi âdet edindim. Telefonu çantanın dibine bırakıyorum, kapıdaki zil çalıyor ve zaman biraz yavaşlıyor. Raflar yazar adına göre değil, kitapçının ruh haline göre dizilmiş gibi.</span></p>
    <p><span lang="en">Most of the time I arrive with a list and go home with a different book. One whose cover feels close to the skin, whose first sentence is waiting to be read aloud. To me the loveliest part of reading is this share of chance.</span><span lang="tr">Çoğu zaman elimde bir liste var ama eve başka bir kitapla dönüyorum. Kapağı tenime yakın gelen, ilk cümlesi sesli okunmayı bekleyen bir kitapla. Okumanın bence en güzel yanı bu rastlantı payı.</span></p>
    <p><span lang="en">I have rules for these afternoons. I read the first page standing up. If I want to keep going, I sit. If I look up and find ten minutes gone, I buy it. I do not read reviews, I do not check the price of the same book online, and I never leave without at least one used copy with someone else's pencil marks in the margin.</span><span lang="tr">Bu öğleden sonraların kuralları var. İlk sayfayı ayakta okurum. Devam etmek istersem otururum. Başımı kaldırdığımda on dakikanın geçtiğini görürsem kitabı alırım. Eleştiri okumam, aynı kitabın internetteki fiyatına bakmam ve kenarında başkasının kurşun kalem notları olan en az bir ikinci el kitap almadan çıkmam.</span></p>
    <blockquote class="pq"><span lang="en">A used book is a conversation that started before you arrived.</span><span lang="tr">İkinci el bir kitap, sen gelmeden önce başlamış bir sohbettir.</span></blockquote>
    <p><span lang="en">Those pencil marks are my favorite part. Someone underlined a sentence that I would have underlined too, and for a second the shop feels very large and very warm. We are all reading the same few lines, just in different decades.</span><span lang="tr">O kurşun kalem izleri en sevdiğim kısım. Biri benim de çizeceğim bir cümlenin altını çizmiş ve bir an için dükkân çok büyük ve çok sıcak geliyor. Hepimiz aynı birkaç satırı okuyoruz, sadece farklı on yıllarda.</span></p>
    <p><span lang="en">I walk home with the new book under my arm and the light already going. The city looks different when you carry a story through it. Try it this Sunday. Leave the list at home.</span><span lang="tr">Yeni kitabı koltuğumun altında, ışık çekilirken eve yürüyorum. Bir hikâyeyi taşıdığında şehir başka görünür. Bu pazar dene. Listeyi evde bırak.</span></p>
  </div>
  <div class="end label"><a href="#literature">← <span lang="en">More literature</span><span lang="tr">Daha fazla edebiyat</span></a><a href="#post-woolf"><span lang="en">Next: Why I Keep Rereading Woolf</span><span lang="tr">Sıradaki: Woolf'u Neden Yeniden Okurum</span> →</a></div>
</div></article>

<article class="post" id="post-woolf" hidden><div class="wrap narrow">
  <a class="back label" href="#literature">← <span lang="en">Literature</span><span lang="tr">Edebiyat</span></a>
  <p class="kicker label"><span lang="en">Rereading</span><span lang="tr">Yeniden okuma</span></p>
  <h1><span lang="en">Why I Keep Rereading Woolf</span><span lang="tr">Woolf'u Neden Yeniden Okurum</span></h1>
  <p class="dek"><span lang="en">The book stays the same. The reader does not.</span><span lang="tr">Kitap aynı kalır. Okur kalmaz.</span></p>
  <div class="byline label"><span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span><span lang="en">6 min read</span><span lang="tr">6 dk okuma</span><span>·</span><span lang="en">November 22</span><span lang="tr">22 Kasım</span></div>
  <div class="art a3" aria-hidden="true"></div>
  <div class="body">
    <p class="first"><span lang="en">I first read Virginia Woolf as a student who wanted to be impressed. I finished Mrs Dalloway and felt nothing, which embarrassed me for years. Then, a decade later, I picked it up again on a gray afternoon and found that the book had been waiting for me to grow into it.</span><span lang="tr">Virginia Woolf'u ilk kez etkilenmek isteyen bir öğrenci olarak okudum. Mrs Dalloway'i bitirdim ve hiçbir şey hissetmedim; bu beni yıllarca utandırdı. On yıl sonra gri bir öğleden sonra yeniden elime aldım ve kitabın benim büyümemi beklediğini gördüm.</span></p>
    <p><span lang="en">Mrs Dalloway takes place over a single June day in London. A woman buys flowers and prepares for a party, and that is almost all that happens. Yet the day is full to the edge, because Woolf lets thought run alongside action, so every errand carries a lifetime in it.</span><span lang="tr">Mrs Dalloway Londra'da tek bir haziran gününde geçer. Bir kadın çiçek alır ve bir davete hazırlanır; neredeyse olan bitenin hepsi bu. Yine de gün ağzına kadar doludur, çünkü Woolf düşünceyi eylemin yanında akıtır ve her ufak iş içinde bir ömür taşır.</span></p>
    <p><span lang="en">Orlando is the opposite: a character who lives across centuries and changes sex along the way, and who treats time like a coat to be tried on. It is playful, a little mischievous, and utterly serious about what it means to become yourself.</span><span lang="tr">Orlando bunun tersidir: yüzyıllar boyunca yaşayan ve yol boyunca cinsiyet değiştiren, zamanı denenecek bir palto gibi gören bir karakter. Oyunbaz, biraz yaramaz ve kendin olmanın ne demek olduğu konusunda son derece ciddidir.</span></p>
    <blockquote class="pq"><span lang="en">I read her slowly, and often aloud. Her sentences behave like weather.</span><span lang="tr">Onu yavaş, çoğu zaman da sesli okurum. Cümleleri hava durumu gibi davranır.</span></blockquote>
    <p><span lang="en">They gather, they break, they clear. If I rush, I miss the light. If I read them aloud I find the rhythm, and the pages that confused me at twenty suddenly make a quiet kind of sense.</span><span lang="tr">Toplanır, kırılır, açılırlar. Acele edersem ışığı kaçırırım. Sesli okursam ritmi bulurum ve yirmi yaşımda kafamı karıştıran sayfalar birdenbire sessiz bir anlam kazanır.</span></p>
    <p><span lang="en">That is what rereading gives you. The book does not change, but you do, and the distance between those two selves is the most honest measure of time I know. Pick a book you gave up on and give it one more winter.</span><span lang="tr">Yeniden okumanın verdiği şey bu. Kitap değişmez ama sen değişirsin ve o iki benlik arasındaki mesafe, bildiğim en dürüst zaman ölçüsüdür. Yarım bıraktığın bir kitabı seç ve ona bir kış daha ver.</span></p>
  </div>
  <div class="end label"><a href="#literature">← <span lang="en">More literature</span><span lang="tr">Daha fazla edebiyat</span></a><a href="#post-nights"><span lang="en">Next: Four Books for Long Winter Nights</span><span lang="tr">Sıradaki: Uzun Kış Geceleri İçin Dört Kitap</span> →</a></div>
</div></article>

<article class="post" id="post-nights" hidden><div class="wrap narrow">
  <a class="back label" href="#literature">← <span lang="en">Literature</span><span lang="tr">Edebiyat</span></a>
  <p class="kicker label"><span lang="en">Recommendations</span><span lang="tr">Öneriler</span></p>
  <h1><span lang="en">Four Books for Long Winter Nights</span><span lang="tr">Uzun Kış Geceleri İçin Dört Kitap</span></h1>
  <p class="dek"><span lang="en">One for each mood, from melancholy to mischief.</span><span lang="tr">Her ruh haline bir kitap, hüzünden muziplığa.</span></p>
  <div class="byline label"><span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span><span lang="en">5 min read</span><span lang="tr">5 dk okuma</span><span>·</span><span lang="en">November 15</span><span lang="tr">15 Kasım</span></div>
  <div class="art a4" aria-hidden="true"></div>
  <div class="body">
    <p class="first"><span lang="en">A winter night asks for a particular kind of company. I do not choose books by genre in December. I choose them by mood, the way you choose a candle. Here are four that have kept me company, each for a different evening.</span><span lang="tr">Kış gecesi özel bir tür arkadaşlık ister. Aralık'ta kitapları türüne göre seçmem. Bir mum seçer gibi ruh haline göre seçerim. İşte bana eşlik eden dört kitap, her biri farklı bir akşam için.</span></p>
    <h2><span lang="en">For melancholy: Bonjour Tristesse</span><span lang="tr">Hüzün için: Bonjour Tristesse</span></h2>
    <p><span lang="en">Françoise Sagan's novel is a summer story read best in a cold season. It is sunlit, sharp and a little cruel, and it shows how a young narrator's careless games can turn into something she cannot take back.</span><span lang="tr">Françoise Sagan'ın romanı, en iyi soğuk mevsimde okunan bir yaz hikâyesi. Güneşli, keskin ve biraz acımasız; genç bir anlatıcının umursamaz oyunlarının nasıl geri alamayacağı bir şeye dönüşebildiğini gösteriyor.</span></p>
    <h2><span lang="en">For a quiet ache: Madonna in a Fur Coat</span><span lang="tr">İçten bir sızı için: Kürk Mantolu Madonna</span></h2>
    <p><span lang="en">Sabahattin Ali tells the story of a shy man and a painter he once met in Berlin. It is gentle and heartbreaking, and the sort of book that makes you look at the quiet people in your life differently.</span><span lang="tr">Sabahattin Ali, çekingen bir adamın ve Berlin'de bir zamanlar tanıdığı bir ressamın hikâyesini anlatır. Yumuşak ve yürek burkucudur; hayatındaki sessiz insanlara başka gözle bakmanı sağlayan türden bir kitaptır.</span></p>
    <h2><span lang="en">For mischief: The Time Regulation Institute</span><span lang="tr">Muzipliği için: Saatleri Ayarlama Enstitüsü</span></h2>
    <p><span lang="en">Ahmet Hamdi Tanpınar's satire of bureaucracy and modernization is funny in a way that stays with you. Read it when you need to laugh at institutions and at yourself.</span><span lang="tr">Ahmet Hamdi Tanpınar'ın bürokrasi ve modernleşme taşlaması, insanın aklında kalan türden komiktir. Kurumlara ve kendine gülmeye ihtiyaç duyduğunda oku.</span></p>
    <h2><span lang="en">For crowds and loneliness: Mrs Dalloway</span><span lang="tr">Kalabalık ve yalnızlık için: Mrs Dalloway</span></h2>
    <p><span lang="en">Woolf again, because there is no better book for the feeling of being surrounded and alone at once. Read it with a pot of tea and no plans.</span><span lang="tr">Yine Woolf, çünkü aynı anda hem kalabalıkta hem yalnız olma hissi için bundan iyi bir kitap yok. Bir demlik çay ve hiçbir planla oku.</span></p>
    <blockquote class="pq"><span lang="en">Choose the book the way you choose a candle: for the room it makes.</span><span lang="tr">Kitabı bir mum seçer gibi seç: yarattığı oda için.</span></blockquote>
  </div>
  <div class="end label"><a href="#literature">← <span lang="en">More literature</span><span lang="tr">Daha fazla edebiyat</span></a><a href="#post-sunday"><span lang="en">Next: The Sunday Morning Ritual</span><span lang="tr">Sıradaki: Pazar Sabahı Ritüeli</span> →</a></div>
</div></article>

<article class="post" id="post-sunday" hidden><div class="wrap narrow">
  <a class="back label" href="#lifestyle">← <span lang="en">Lifestyle</span><span lang="tr">Yaşam Tarzı</span></a>
  <p class="kicker label"><span lang="en">Ritual</span><span lang="tr">Ritüel</span></p>
  <h1><span lang="en">The Sunday Morning Ritual</span><span lang="tr">Pazar Sabahı Ritüeli</span></h1>
  <p class="dek"><span lang="en">Phone in the drawer, tea brewing, window ajar. How to build the two slowest hours of the week.</span><span lang="tr">Telefon çekmecede, çay demde, pencere aralık. Haftanın en yavaş iki saati nasıl kurulur?</span></p>
  <div class="byline label"><span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span><span lang="en">4 min read</span><span lang="tr">4 dk okuma</span><span>·</span><span lang="en">November 8</span><span lang="tr">8 Kasım</span></div>
  <div class="art a2" aria-hidden="true"></div>
  <div class="body">
    <p class="first"><span lang="en">There is a ritual I protect more fiercely than any meeting: two hours on Sunday morning with nothing planned. I did not invent it. I simply noticed that the week stopped feeling like a blur once I gave it a quiet edge to land on.</span><span lang="tr">Hiçbir toplantıdan daha sıkı koruduğum bir ritüel var: pazar sabahı, hiçbir planın olmadığı iki saat. Onu ben icat etmedim. Haftanın, ona inebileceği sessiz bir kenar verdiğimde bulanık olmaktan çıktığını fark ettim.</span></p>
    <p><span lang="en">It begins the night before. I put the phone in a drawer in another room, set out a cup, and fill the kettle. In the morning there is nothing to decide, which is the whole point. Decisions are what make weekdays loud.</span><span lang="tr">Bir gece önceden başlıyor. Telefonu başka bir odadaki çekmeceye koyuyor, bir fincan hazırlıyor ve su ısıtıcısını dolduruyorum. Sabah karar verilecek hiçbir şey yok; asıl mesele de bu. Hafta içini gürültülü yapan şey kararlar.</span></p>
    <p><span lang="en">Then comes the tea, brewed in a pot, not a bag in a mug. I open the window a few centimeters, even in winter, and let the cold air meet the steam. I read three pages of whatever is on the nightstand. Sometimes that turns into thirty. Sometimes I just watch the light move across the floor.</span><span lang="tr">Sonra çay geliyor; kupada poşet değil, demlikte. Kışın bile pencereyi birkaç santim açıyor ve soğuk havanın buharla buluşmasına izin veriyorum. Komodinin üstündeki kitaptan üç sayfa okuyorum. Bazen bu otuza çıkıyor. Bazen sadece ışığın yerde ilerleyişini izliyorum.</span></p>
    <blockquote class="pq"><span lang="en">A ritual is just a decision you only have to make once.</span><span lang="tr">Ritüel, yalnızca bir kez vermen gereken bir karardır.</span></blockquote>
    <p><span lang="en">Around the second hour I do something small with my hands: water the plants, iron a shirt, write a short list for the week. Then I stop. The ritual ends before it turns into a chore, and I leave with the sense that the week has a floor under it.</span><span lang="tr">İkinci saatin civarında ellerimle küçük bir şey yapıyorum: çiçekleri suluyor, bir gömlek ütülüyor, hafta için kısa bir liste yazıyorum. Sonra bırakıyorum. Ritüel angaryaya dönüşmeden bitiyor ve haftanın altında bir zemin olduğu duygusuyla ayrılıyorum.</span></p>
  </div>
  <div class="end label"><a href="#lifestyle">← <span lang="en">More lifestyle</span><span lang="tr">Daha fazla yaşam tarzı</span></a><a href="#post-home"><span lang="en">Next: Small Luxuries at Home</span><span lang="tr">Sıradaki: Evde Küçük Lüksler</span> →</a></div>
</div></article>

<article class="post" id="post-home" hidden><div class="wrap narrow">
  <a class="back label" href="#lifestyle">← <span lang="en">Lifestyle</span><span lang="tr">Yaşam Tarzı</span></a>
  <p class="kicker label"><span lang="en">Home</span><span lang="tr">Ev</span></p>
  <h1><span lang="en">Small Luxuries at Home</span><span lang="tr">Evde Küçük Lüksler</span></h1>
  <p class="dek"><span lang="en">A candle, a linen cloth, a thin porcelain cup. Three simple secrets of a home that looks cared for without being expensive.</span><span lang="tr">Bir mum, keten bir örtü, ince porselen bir fincan. Pahalı olmadan özenli görünen bir evin üç basit sırrı.</span></p>
  <div class="byline label"><span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span><span lang="en">5 min read</span><span lang="tr">5 dk okuma</span><span>·</span><span lang="en">November 1</span><span lang="tr">1 Kasım</span></div>
  <div class="art a1" aria-hidden="true"></div>
  <div class="body">
    <p class="first"><span lang="en">The homes I admire most are rarely the most expensive. They are the ones where someone clearly paid attention. A fresh candle, a pressed cloth, a cup that is a pleasure to hold: small signs that the person living there likes their own life.</span><span lang="tr">En çok hayran olduğum evler nadiren en pahalı olanlar. Birinin açıkça dikkat verdiği evler onlar. Yeni bir mum, ütülü bir örtü, tutması keyifli bir fincan: orada yaşayan kişinin kendi hayatını sevdiğinin küçük işaretleri.</span></p>
    <h2><span lang="en">1. Light a candle at dusk</span><span lang="tr">1. Alacakaranlıkta bir mum yak</span></h2>
    <p><span lang="en">Light changes a room faster than furniture. I keep one plain, unscented candle on the table and light it as the day fades. It costs very little and turns an ordinary dinner into an occasion.</span><span lang="tr">Işık bir odayı mobilyadan daha hızlı değiştirir. Masada kokusuz, sade bir mum tutuyor ve gün kararırken yakıyorum. Çok az tutuyor ve sıradan bir akşam yemeğini özel bir ana çeviriyor.</span></p>
    <h2><span lang="en">2. Use linen, and let it wrinkle</span><span lang="tr">2. Keten kullan, buruşsun</span></h2>
    <p><span lang="en">A linen tablecloth or napkin looks better a little rumpled. It signals ease, not effort. Wash it often, and it softens into something you will not want to part with.</span><span lang="tr">Keten bir masa örtüsü ya da peçete biraz buruşukken daha güzel görünür. Çabayı değil rahatlığı anlatır. Sık yıka; vazgeçmek istemeyeceğin bir yumuşaklığa dönüşür.</span></p>
    <h2><span lang="en">3. Drink from something beautiful</span><span lang="tr">3. Güzel bir şeyden iç</span></h2>
    <p><span lang="en">I retired my mugs for a thin porcelain cup, and my morning tea tastes different. Everyday objects are the ones you touch most, so they are the best place to spend a little more.</span><span lang="tr">Kupalarımı ince bir porselen fincan için emekli ettim ve sabah çayım başka bir tat aldı. Gündelik nesneler en çok dokunduklarındır; biraz daha fazla harcamak için en iyi yer onlar.</span></p>
    <blockquote class="pq"><span lang="en">Luxury at home is not what you own. It is what you notice.</span><span lang="tr">Evdeki lüks sahip olduğun şey değil, fark ettiğin şeydir.</span></blockquote>
  </div>
  <div class="end label"><a href="#lifestyle">← <span lang="en">More lifestyle</span><span lang="tr">Daha fazla yaşam tarzı</span></a><a href="#post-slowcity"><span lang="en">Next: A Slow City Weekend</span><span lang="tr">Sıradaki: Yavaş Bir Şehir Haftasonu</span> →</a></div>
</div></article>

<article class="post" id="post-slowcity" hidden><div class="wrap narrow">
  <a class="back label" href="#lifestyle">← <span lang="en">Lifestyle</span><span lang="tr">Yaşam Tarzı</span></a>
  <p class="kicker label"><span lang="en">Travel</span><span lang="tr">Seyahat</span></p>
  <h1><span lang="en">A Slow City Weekend</span><span lang="tr">Yavaş Bir Şehir Haftasonu</span></h1>
  <p class="dek"><span lang="en">No route, no list. A coffee, an exhibition, a dinner. A way to get to know a city without rushing it.</span><span lang="tr">Rota yok, liste yok. Bir kahve, bir sergi, bir akşam yemeği. Bir şehri aceleye getirmeden tanımanın yolu.</span></p>
  <div class="byline label"><span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span><span lang="en">6 min read</span><span lang="tr">6 dk okuma</span><span>·</span><span lang="en">October 25</span><span lang="tr">25 Ekim</span></div>
  <div class="art a3" aria-hidden="true"></div>
  <div class="body">
    <p class="first"><span lang="en">I used to travel like a collector, ticking off monuments until I came home tired and unable to remember any of them. Now I plan a weekend around three things only, and leave everything else to the city.</span><span lang="tr">Eskiden bir koleksiyoncu gibi seyahat eder, anıtları tek tek işaretler, yorgun dönüp hiçbirini hatırlayamazdım. Şimdi bir hafta sonunu yalnızca üç şeyin etrafında planlıyor, gerisini şehre bırakıyorum.</span></p>
    <p><span lang="en">The first is one good coffee, drunk slowly at a window. I choose a café away from the main square, sit for an hour and watch the neighborhood go about its day. You learn more about a place from its Saturday morning than from its famous monument.</span><span lang="tr">Birincisi, bir pencere kenarında yavaş yavaş içilen iyi bir kahve. Ana meydandan uzak bir kafe seçiyor, bir saat oturuyor ve mahallenin gününe başlamasını izliyorum. Bir yeri, ünlü anıtından çok cumartesi sabahından tanırsın.</span></p>
    <p><span lang="en">The second is one exhibition, small and local. A gallery with six rooms, a photographer's retrospective, a ceramics show. I give it my full attention and leave before I am tired, so it stays a pleasure.</span><span lang="tr">İkincisi, küçük ve yerel bir sergi. Altı odalı bir galeri, bir fotoğrafçının retrospektifi, bir seramik sergisi. Tüm dikkatimi veriyor ve yorulmadan çıkıyorum; böylece keyif olarak kalıyor.</span></p>
    <p><span lang="en">The third is one dinner, booked in advance and dressed up for. A weekend deserves a moment of ceremony. I put on the black dress, a dab of burgundy lipstick, and walk there rather than taking a taxi.</span><span lang="tr">Üçüncüsü, önceden ayırtılmış ve süslenip gidilen bir akşam yemeği. Bir hafta sonu bir tören anını hak eder. Siyah elbisemi, biraz bordo ruju takıyor ve taksiye binmek yerine yürüyerek gidiyorum.</span></p>
    <blockquote class="pq"><span lang="en">Between those three things, I wander. That is where the city tells you its secrets.</span><span lang="tr">Bu üç şeyin arasında dolaşıyorum. Şehir sırlarını işte orada anlatıyor.</span></blockquote>
    <p><span lang="en">I come home with fewer photographs and many more memories. If you try only one thing from this article, try leaving the list behind.</span><span lang="tr">Daha az fotoğrafla ama çok daha fazla anıyla eve dönüyorum. Bu yazıdan yalnızca bir şey deneyeceksen, listeyi geride bırakmayı dene.</span></p>
  </div>
  <div class="end label"><a href="#lifestyle">← <span lang="en">More lifestyle</span><span lang="tr">Daha fazla yaşam tarzı</span></a><a href="#post-burgundy"><span lang="en">Next: Burgundy Lips, Bare Skin</span><span lang="tr">Sıradaki: Bordo Dudak, Sade Cilt</span> →</a></div>
</div></article>

<article class="post" id="post-burgundy" hidden><div class="wrap narrow">
  <a class="back label" href="#lifestyle">← <span lang="en">Lifestyle</span><span lang="tr">Yaşam Tarzı</span></a>
  <p class="kicker label"><span lang="en">Beauty</span><span lang="tr">Güzellik</span></p>
  <h1><span lang="en">Burgundy Lips, Bare Skin</span><span lang="tr">Bordo Dudak, Sade Cilt</span></h1>
  <p class="dek"><span lang="en">One dark lipstick and simplicity everywhere else. The most elegant form of a beauty routine for the winter months.</span><span lang="tr">Tek bir koyu renk ruj ve geri kalanında sadelik. Kış ayları için güzellik rutininin en şık hâli.</span></p>
  <div class="byline label"><span lang="en">By Vivi Whimsy</span><span lang="tr">Yazan Vivi Whimsy</span><span>·</span><span lang="en">4 min read</span><span lang="tr">4 dk okuma</span><span>·</span><span lang="en">October 18</span><span lang="tr">18 Ekim</span></div>
  <div class="art a5" aria-hidden="true"></div>
  <div class="body">
    <p class="first"><span lang="en">In winter my beauty routine shrinks to a single decision: one dark lipstick, worn with almost nothing else. It is the fastest way I know to look deliberate. When the lips speak, the rest of the face can rest.</span><span lang="tr">Kışın güzellik rutinim tek bir karara iniyor: tek bir koyu ruj ve neredeyse başka hiçbir şey. Bildiğim en hızlı kararlı görünme yolu bu. Dudaklar konuştuğunda yüzün geri kalanı dinlenebilir.</span></p>
    <p><span lang="en">The skin comes first. I wash gently, apply a rich moisturizer and let it sink in while I make tea. Cold air dries the skin quickly, so I spend more on hydration and less on color. A glow that comes from care looks more expensive than any highlighter.</span><span lang="tr">Önce cilt geliyor. Nazikçe yıkıyor, doyurucu bir nemlendirici sürüyor ve çay demlerken emilmesini bekliyorum. Soğuk hava cildi çabuk kurutur; bu yüzden rengi azaltıp nemlendirmeye daha fazla harcıyorum. Bakımdan gelen bir parlaklık, hiçbir aydınlatıcıdan daha pahalı görünür.</span></p>
    <p><span lang="en">For the lips, I choose a burgundy that leans toward wine rather than purple. I press it on with a fingertip for a soft stain, or apply it with a brush for something sharper. A little balm underneath keeps it comfortable through a long evening.</span><span lang="tr">Dudaklar için mora değil şaraba yakın bir bordo seçiyorum. Yumuşak bir leke için parmak ucuyla bastırıyor, daha keskin bir görünüm için fırçayla sürüyorum. Altına biraz balm sürmek uzun bir akşam boyunca rahat ettiriyor.</span></p>
    <blockquote class="pq"><span lang="en">One strong note, everything else quiet. That is the whole recipe.</span><span lang="tr">Tek güçlü nota, gerisi sessiz. Bütün tarif bu.</span></blockquote>
    <p><span lang="en">I leave the eyes almost bare, with a little mascara and well-groomed brows. Against black wool and a pale face, the lipstick becomes the only accent, like a signature at the bottom of a page.</span><span lang="tr">Gözleri neredeyse çıplak bırakıyorum; biraz maskara ve bakımlı kaşlar yeterli. Siyah yün ve soluk bir yüzün karşısında ruj, sayfanın altındaki bir imza gibi tek vurgu oluyor.</span></p>
  </div>
  <div class="end label"><a href="#lifestyle">← <span lang="en">More lifestyle</span><span lang="tr">Daha fazla yaşam tarzı</span></a><a href="#cover"><span lang="en">Back to the cover</span><span lang="tr">Kapağa dön</span> →</a></div>
</div></article>

</div>

<style>
footer{background:var(--ink);color:#fff;margin-top:0;padding:56px 0 28px;text-align:center}
footer .logo{font-family:var(--display);font-size:clamp(2.4rem,7vw,5rem);letter-spacing:-.03em;line-height:1}
footer .logo em{font-style:italic}
footer ul{list-style:none;margin:28px 0;padding:0;display:flex;justify-content:center;gap:clamp(14px,3vw,36px);flex-wrap:wrap}
footer a{text-decoration:none;color:#e6e6e6;border-bottom:1px solid transparent;padding-bottom:2px}
footer a:hover{border-color:var(--wine-lit)}
footer .orn{width:44px;height:2px;background:var(--wine-lit);margin:0 auto 22px}
footer .c{color:#a9a9a9}
</style>
<footer>
  <div class="wrap">
    <div class="orn"></div>
    <div class="logo">Vivi <em>Whimsy</em></div>
    <ul class="label">
      <li><a href="#fashion"><span lang="en">Fashion</span><span lang="tr">Moda</span></a></li>
      <li><a href="#literature"><span lang="en">Literature</span><span lang="tr">Edebiyat</span></a></li>
      <li><a href="#lifestyle"><span lang="en">Lifestyle</span><span lang="tr">Yaşam Tarzı</span></a></li>
      <li><a href="#letter"><span lang="en">Editor's Letter</span><span lang="tr">Editörden</span></a></li>
    </ul>
    <p class="c label"><span lang="en">© 2026 Vivi Whimsy · All rights reserved</span><span lang="tr">© 2026 Vivi Whimsy · Tüm hakları saklıdır</span></p>
  </div>
</footer>

<script>
(function(){
  var root=document.documentElement;
  var buttons=document.querySelectorAll('.lang button');
  function setLang(l){
    root.lang=l;
    buttons.forEach(function(b){b.setAttribute('aria-pressed',b.getAttribute('data-l')===l?'true':'false');});
    try{localStorage.setItem('vw-lang',l);}catch(e){}
  }
  buttons.forEach(function(b){b.addEventListener('click',function(){setLang(b.getAttribute('data-l'));});});
  var saved=null;
  try{saved=localStorage.getItem('vw-lang');}catch(e){}
  if(saved==='en'||saved==='tr'){setLang(saved);}

  // Page routing: #post-... shows one article; any other hash shows the magazine front page.
  var home=document.getElementById('home');
  var posts=document.querySelectorAll('.post');
  function route(){
    var id=location.hash.slice(1);
    var el=id?document.getElementById(id):null;
    var isPost=!!(el&&el.classList.contains('post'));
    posts.forEach(function(p){p.hidden=!(isPost&&p===el);});
    home.hidden=isPost;
    if(isPost){window.scrollTo(0,0);}
    else if(el){el.scrollIntoView();}
    else if(id===''){window.scrollTo(0,0);}
  }
  window.addEventListener('hashchange',route);
  route();
})();
</script>
</body>
</html>
dex.html…]()
