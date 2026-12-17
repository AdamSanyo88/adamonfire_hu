---
layout: post
title: "Magyar FIRE-körkép a 2024-es jövedelmi adatok alapján"
date: 2026-12-16
permalink: blog-18
---

<style>
/* ==========================================
   ADAM ON FIRE - INDIVIDUAL BLOG POST STYLE
   Copy this block into any individual blog post.
   ========================================== */

.post-shell {
  margin: 42px auto 56px;
}

.post-hero {
  position: relative;
  overflow: hidden;
  padding: 44px 46px 38px;
  border-radius: 18px 18px 0 0;
  background: linear-gradient(135deg, #0d47a1 0%, #2962ff 100%);
  color: #fff;
  box-shadow: 0 14px 34px rgba(13, 71, 161, .16);
}

.post-hero::after {
  content: "FIRE";
  position: absolute;
  right: -12px;
  bottom: -54px;
  font-size: 150px;
  line-height: 1;
  font-weight: 900;
  letter-spacing: -10px;
  color: rgba(255,255,255,.06);
  pointer-events: none;
}

.post-kicker {
  margin-bottom: 10px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: rgba(255,255,255,.78);
}

.post-title {
  position: relative;
  z-index: 1;
  max-width: 820px;
  margin: 0;
  font-size: 42px;
  line-height: 1.15;
  font-weight: 700;
  letter-spacing: -1px;
  color: #fff;
}

.post-date {
  position: relative;
  z-index: 1;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin-top: 18px;
  padding: 6px 11px;
  border: 1px solid rgba(255,255,255,.28);
  border-radius: 999px;
  background: rgba(255,255,255,.10);
  color: rgba(255,255,255,.92);
  font-size: 12px;
  font-weight: 600;
  letter-spacing: .2px;
}

.post-body {
  padding: 44px 48px 50px;
  border-left: 1px solid #dce8ff;
  border-right: 1px solid #dce8ff;
  background: #eef4ff;
  color: #17345f;
  font-size: 17px;
  line-height: 1.82;
}

.post-body p {
  margin: 0 0 24px;
  color: #17345f;
}

.post-body p:last-child {
  margin-bottom: 0;
}

.post-body a {
  color: #0d47a1;
  font-weight: 600;
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-underline-offset: 3px;
}

.post-body strong {
  color: #0b2f67;
}

.post-body h2,
.post-body h3,
.post-body h4,
.post-body h5,
.post-body h6 {
  margin-top: 38px;
  margin-bottom: 16px;
  color: #0d47a1;
  font-weight: 700;
}

.post-body ul,
.post-body ol {
  margin: 10px 0 28px 24px;
  padding-left: 12px;
}

.post-body li {
  margin-bottom: 14px;
  padding-left: 4px;
}

.post-body blockquote {
  margin: 32px 0;
  padding: 22px 24px;
  border-left: 5px solid #2962ff;
  border-radius: 0 10px 10px 0;
  background: #dfeaff;
  color: #17345f;
  font-style: normal;
}

.post-back {
  border-radius: 0 0 18px 18px;
  background: #164fa8;
  box-shadow: 0 14px 34px rgba(13, 71, 161, .14);
}

.post-back a {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 22px 30px;
  color: #fff !important;
  text-decoration: none;
  font-weight: 700;
  letter-spacing: .1px;
  transition: background .2s ease, padding-left .2s ease;
}

.post-back a:hover {
  background: rgba(255,255,255,.08);
  padding-left: 36px;
}

.post-back-arrow {
  font-size: 22px;
  line-height: 1;
  transition: transform .2s ease;
}

.post-back a:hover .post-back-arrow {
  transform: translateX(-5px);
}

@media only screen and (max-width: 600px) {
  .post-shell {
    margin: 26px auto 38px;
  }

  .post-hero {
    padding: 30px 24px 28px;
    border-radius: 14px 14px 0 0;
  }

  .post-hero::after {
    font-size: 95px;
    bottom: -34px;
  }

  .post-title {
    font-size: 31px;
    letter-spacing: -.5px;
  }

  .post-body {
    padding: 30px 24px 34px;
    font-size: 16px;
    line-height: 1.75;
  }

  .post-back {
    border-radius: 0 0 14px 14px;
  }

  .post-back a {
    padding: 20px 22px;
  }
}

/* Research article tables and figures */
.post-body h2 { font-size: 28px; line-height: 1.3; }
.post-body h3 { font-size: 22px; line-height: 1.4; }
.post-body img { display: block; max-width: 100%; height: auto; margin: 30px auto; object-fit: contain; }
.post-body figure { margin: 30px 0; }
.post-body figure iframe { display: block; max-width: 100%; margin: 0 auto 12px; }
.post-body figcaption { color: #46658e; font-size: 13px; text-align: center; line-height: 1.5; }
.post-body .post-table-wrap { overflow-x: auto; margin: 26px 0; border: 1px solid #d0def5; border-radius: 10px; }
.post-body table { width: 100%; border-collapse: collapse; background: #fff; font-size: 14px; line-height: 1.5; }
.post-body th { background: #164fa8; color: #fff; font-weight: 700; }
.post-body th, .post-body td { padding: 12px 14px; border-bottom: 1px solid #dce8ff; text-align: left; vertical-align: top; }
.post-body tbody tr:nth-child(even) { background: #e5eeff; }
.post-body tbody tr:hover { background: #dce8ff; }
.post-body hr { border: 0; border-top: 1px solid #c9d9f3; margin: 32px 0; }
@media only screen and (max-width: 600px) {
  .post-body h2 { font-size: 23px; }
  .post-body h3 { font-size: 19px; }
  .post-body table { min-width: 480px; font-size: 13px; }
  .post-body th, .post-body td { padding: 9px 10px; }
  .post-body img { margin: 22px auto; }
}

</style>

<div class="post-shell">
<header class="post-hero">
<div class="post-kicker">Adam on FIRE · Blog</div>
<h1 class="post-title">{{ page.title | escape }}</h1>
<div class="post-date">{{ page.date | date: "%Y. %m. %d." }}</div>
</header>
<article class="post-body">
<script>
window.addEventListener("message", function(event) {
  if (event.origin !== "https://datawrapper.dwcdn.net" || !event.data || !event.data["datawrapper-height"]) return;
  var heights = event.data["datawrapper-height"];
  document.querySelectorAll('iframe[data-external="1"]').forEach(function(frame) {
    if (frame.contentWindow !== event.source) return;
    Object.keys(heights).forEach(function(key) {
      if (frame.id === "datawrapper-chart-" + key) {
        frame.style.height = heights[key] + "px";
      }
    });
  });
});
</script>

<p>A pénzügyi függetlenség és a korai nyugdíjba vonulás (röviden FIRE) egy viszonylag új, de egyre több ember számára reális életcél lett Magyarországon. Arról azonban viszonylag keveset tudunk, hogy a magyar társadalom mekkora része rendelkezik olyan jövedelemmel, amelyből reálisan felépíthető a pénzügyi függetlenséghez szükséges vagyon. Mennyire koncentrálódnak a magas jövedelmek földrajzilag? Milyen gazdasági ágazatokban érdemes dolgozni? Ilyen és ehhez hasonló kérdésekre kerestem választ, amikor feldogoztam a Nemzeti Adó- és Vámhivatal (NAV) Területfejlesztési és Területrendezési Információs Rendszeren (TeIR) keresztül hozzáférhető, 2024-es személyijövedelemadó-adatai, valamint a 2022-es népszámlálás foglalkoztatási adatok felhasználásával. A kutatás Magyarország valamennyi településére, illetve Budapest 23 kerületére kiterjed.</p>
<h2>1. Hány ember számára lehet reális cél a FIRE Magyarországon?</h2>
<p>A pénzügyi függetlenség elérésének egyik legfontosabb előfeltétele, hogy az egyén tartósan képes legyen jövedelmének jelentős részét megtakarítani és befektetni. Ehhez pedig lehetőleg minél magasabb keresettel kell rendelkeznie, hiszen abból könnyebben tud megtakarítani. 2024-ben az alábbi három éves jövedelmi szintet azonosítottam, amiből reálisan lehet </p>
<div class="post-table-wrap"><table><thead><tr><th>Kategória</th><th>Éves bruttó jövedelem</th><th>Havi nettó kereset (közelítő)</th><th>Létszám</th><th>Arány</th></tr></thead><tbody><tr><td>Lean-FIRE</td><td>10-15 M Ft</td><td>550-800 ezer Ft</td><td>447 ezer</td><td>8,94%</td></tr><tr><td>FIRE</td><td>15-20 M Ft</td><td>800 ezer-1,1 M Ft</td><td>136 ezer</td><td>2,72%</td></tr><tr><td>Fat-FIRE</td><td>20+ M Ft</td><td>1,1 M Ft felett</td><td>137 ezer</td><td>2,75%</td></tr><tr><td>Összesen</td><td>10+ M Ft</td><td>550 ezer Ft felett</td><td>720 ezer</td><td>14,40%</td></tr></tbody></table></div>
<p>A NAV adatai szerint 2024-ben Magyarországon nagyjából ötmillió adófizető volt. Közülük valamivel több mint 720 ezren rendelkeztek évi tízmillió forintot meghaladó adóköteles jövedelemmel, és mindössze 137 ezren lépték át az évi húszmillió forintos határt. Ez utóbbi jövedelmi szint az adókedvezmények nélküli munkabér esetében havi nettó 1,1 millió forintnak felel meg, ami a 2024-es országos nettó átlagbér hozzávetőleg két és félszerese. A korábbi FIRE kalkulációk alapján, ami szintén a 2024-es jövedelmi adatokkal dolgozik, a felső 15%-ot kereső, teljes állású dolgozóknál kb. bruttó 1 millió Ft volt szükség a FIRE eléréshez való felhalmozásra. Ez egy kicsit magasabb összeg az itt számolt bruttó 830 ezres határral. De kijelenthetjük, hogy nagyjából minden hetedik magyar adófizető rendelkezik a FIRE eléréshez szükséges jövedelemmel, míg a Fat-FIRE kategóriába csak minden harminchatodik adófizető tartozik. Természetesen ez nem jelenti azt, hogy ennyien ténylegesen pénzügyileg függetlenek, vagy akár törekednek is erre. A jövedelem csupán a lehetőséget teremti meg, amelyet megfelelő megtakarítási és befektetési magatartással lehet vagyonná alakítani.</p>
<figure><img src="../images/fire-kutatas-1.png" alt="1. ábra. Potenciális FIRE eléréshez szükséges jövedelmi szintek 2024-es NAV adatok alapján" loading="lazy"><figcaption>1. ábra. Potenciális FIRE eléréshez szükséges jövedelmi szintek 2024-es NAV adatok alapján</figcaption></figure>
<h2>2. A FIRE földrajza: hol élnek a magas jövedelmű magyarok?</h2>
<p>A települési adatok egyik legszembetűnőbb tanulsága a magas jövedelmek rendkívül egyenlőtlen földrajzi eloszlása. Az évi 10-20 millió forintos jövedelmi kategória térképén jól kirajzolódik egy viszonylag összefüggő, gazdaságilag fejlett övezet Budapest, Győr, Tatabánya és Székesfehérvár között. Ebben a térségben számos településen meghaladja a 15%-ot az ilyen jövedelemmel rendelkezők aránya.</p>
<p>A vidéki nagyvárosok közül Debrecen, Szeged, Kecskemét, Veszprém és Pécs környezetében is megfigyelhető a magasabb jövedelmek koncentrációja. Ezek a városok azonban sok esetben szigetszerűen emelkednek ki az őket körülvevő, alacsonyabb jövedelmű térségekből.</p>
<figure><iframe title="2. ábra. Lean- és alap FIRE eléréshez szükséges jövedelemmel rendelkezők aránya településenként" aria-label="Interaktív térkép" id="datawrapper-chart-LV6eW" src="https://datawrapper.dwcdn.net/LV6eW/4/" loading="lazy" scrolling="no" frameborder="0" style="width: 100%; border: none;" height="600" data-external="1"></iframe><figcaption>2. ábra. Lean- és alap FIRE eléréshez szükséges jövedelemmel rendelkezők aránya településenként</figcaption></figure>
<p>A Fat-FIRE kategóriát vizsgálva még markánsabb különbségeket találunk. A húszmillió forint feletti éves jövedelmek elsősorban az agglomerációs térségekbe vannak, mind Budapest, mind Győr környékén, illetve pontszerűen a Balaton északi partja és Paks is olyan munkavállalók csoportját mutatja, akik az átlagot jóval meghaladó jövedelemmel rendelkeznek. A Fat-FIRE esetében már kevésbé látszik a nagyvárosi hatás, szinte csak az előbb említett agglomerációk és Budapest egyes kerületeiben laknak az igazán gazdagok.</p>
<figure><iframe title="3. ábra. Fat-FIRE eléréshez szükséges jövedelemmel rendelkezők aránya településenként." aria-label="Interaktív térkép" id="datawrapper-chart-W3ir3" src="https://datawrapper.dwcdn.net/W3ir3/4/" loading="lazy" scrolling="no" frameborder="0" style="width: 100%; border: none;" height="600" data-external="1"></iframe><figcaption>3. ábra. Fat-FIRE eléréshez szükséges jövedelemmel rendelkezők aránya településenként.</figcaption></figure>
<h2>3. Mekkora különbségek vannak a magyar települések között?</h2>
<p>A kistelepülésekből adódó statisztikai ingadozások mérséklése érdekében külön megvizsgáltam azt a 236 települést, ahol legalább háromezer adófizető él. Ezt az interkvartilis terjedelem (IQR) vizsgálatával végeztem, ami megmutatja, hogy a 25. és 75. percentilis között, illetve a két szélső értéken hány %-a az adófizetőknek tartozik bele egyik vagy másik csoportba.</p>
<div class="post-table-wrap"><table><thead><tr><th>Mutató</th><th>Alap FIRE</th><th>Fat-FIRE</th></tr></thead><tbody><tr><td>Minimum</td><td>3,85%</td><td>0,19%</td></tr><tr><td>25. percentilis</td><td>8,14%</td><td>0,93%</td></tr><tr><td>Medián</td><td>10,55%</td><td>1,55%</td></tr><tr><td>75. percentilis</td><td>14,36%</td><td>3,07%</td></tr><tr><td>Maximum</td><td>22,46%</td><td>11,07%</td></tr></tbody></table></div>
<p>Egy tipikus, nagyobb magyar településen tehát körülbelül minden tizedik adófizető rendelkezik alap FIRE-jövedelemmel, és mindössze minden hatvanötödik Fat-FIRE jövedelemmel. A vizsgált települések középső felében az alap FIRE-jövedelműek aránya 8,14 és 14,36% között mozog, míg a Fat-FIRE kategóriában ugyanez a tartomány 0,93 és 3,07%. A magasabb jövedelmi kategóriában tehát relatív értelemben jóval nagyobbak a területi különbségek.</p>
<figure><img src="../images/fire-kutatas-2.png" alt="4. ábra. Települési jövedelemeloszlás a 10-20 milliós és a 20 millió Ft feletti jövedelmi csoportban." loading="lazy"><figcaption>4. ábra. Települési jövedelemeloszlás a 10-20 milliós és a 20 millió Ft feletti jövedelmi csoportban.</figcaption></figure>
<h2>4. Budapest és agglomerációja: a magyar FIRE központja</h2>
<p>Budapest kiemelkedő szerepet játszik a magas jövedelmű magyar adófizetők koncentrációjában. Miközben az ország adófizetőinek 17,6%-a tartozik a fővároshoz, az alap FIRE-jövedelműek 25,9%-a, a Fat-FIRE jövedelműeknek pedig 38,5%-a él itt. Budapesten mintegy 151 ezer adófizető rendelkezik évi 10-20 millió forintos jövedelemmel, további közel 53 ezer pedig a húszmillió forint feletti kategóriába tartozik.</p>
<p>A fővároson belül azonban jelentős különbségeket találunk. Az alap FIRE-jövedelmek tekintetében a XIII. és XI. kerület emelkedik ki, de a XIV. kerület és Buda több része is kedvező értékeket mutat. A Fat-FIRE kategóriában ezzel szemben egyértelműen a hagyományosan magasabb státuszú budai kerületek dominálnak.</p>
<div class="post-table-wrap"><table><thead><tr><th>Kerület</th><th>Fat-FIRE arány</th></tr></thead><tbody><tr><td>II.</td><td>12,26%</td></tr><tr><td>XII.</td><td>11,66%</td></tr><tr><td>I.</td><td>9,34%</td></tr><tr><td>XI.</td><td>8,57%</td></tr><tr><td>V.</td><td>8,39%</td></tr><tr><td>XIII.</td><td>8,06%</td></tr><tr><td>Budapest</td><td>6,00%</td></tr><tr><td>Országos átlag</td><td>2,75%</td></tr></tbody></table></div>
<p>A dél-pesti és egyes külső pesti kerületekben ezzel szemben lényegesen kisebb a legmagasabb jövedelmű adófizetők aránya, de így is minden kerület meghaladja az országos átlagot.</p>
<figure><iframe title="5. ábra. Lean- és alap FIRE eléréshez szükséges jövedelemi szintek Budapest kerületeiben" aria-label="Interaktív térkép" id="datawrapper-chart-CISKb" src="https://datawrapper.dwcdn.net/CISKb/3/" loading="lazy" scrolling="no" frameborder="0" style="width: 100%; border: none;" height="600" data-external="1"></iframe><figcaption>5. ábra. Lean- és alap FIRE eléréshez szükséges jövedelemi szintek Budapest kerületeiben</figcaption></figure>
<figure><iframe title="6. ábra. Fat FIRE eléréshez szükséges jövedelemi szintek Budapest kerületeiben" aria-label="Interaktív térkép" id="datawrapper-chart-bkG5x" src="https://datawrapper.dwcdn.net/bkG5x/3/" loading="lazy" scrolling="no" frameborder="0" style="width: 100%; border: none;" height="600" data-external="1"></iframe><figcaption>6. ábra. Fat FIRE eléréshez szükséges jövedelemi szintek Budapest kerületeiben</figcaption></figure>
<p>Az országos rangsor élén ugyanakkor nem valamelyik budapesti kerület, hanem Telki áll, ahol az adófizetők 14,05%-a tartozik a Fat-FIRE kategóriába. Budajenő, Üröm, Herceghalom és Nagykovácsi szintén meghaladja a 10%-os arányt. A legalább ezer adófizetővel rendelkező települések és kerületek TOP 25-ös rangsorában húsz területi egység Budapesthez vagy annak agglomerációjához kapcsolódik. Négy Győr környékén található, a fennmaradó egy pedig Paks. Ez jól mutatja, hogy Magyarországon a legmagasabb jövedelmek földrajzi koncentrációja néhány gazdasági térséghez köthető.</p>
<figure><img src="../images/fire-kutatas-3.png" alt="7. ábra. Fat-FIRE országos TOP 25 települése, legalább 1000 adófizetővel rendelkező településeken" loading="lazy"><figcaption>7. ábra. Fat-FIRE országos TOP 25 települése, legalább 1000 adófizetővel rendelkező településeken</figcaption></figure>
<h2>5. Milyen ágazatokban érdemes dolgozni a FIRE eléréséhez?</h2>
<p>A földrajzi különbségek egyik lehetséges magyarázata a települések eltérő foglalkoztatási szerkezete. Ennek vizsgálatához összekapcsoltam a 2022-es népszámlálás során felvett foglalkoztatási adatokat a 2024-es jövedelmi adatokkal. Mivel csak két év van a két adatsor között, ezért viszonylag megbízható kombinált adatokat kapunk. A legalább háromezer adófizetővel rendelkező települések esetében három gazdasági ágazat mutatott kiemelkedően erős pozitív összefüggést a Fat-FIRE jövedelmekkel.</p>
<div class="post-table-wrap"><table><thead><tr><th>Ágazat</th><th>Korreláció</th><th>R²</th></tr></thead><tbody><tr><td>Szakmai, tudományos, műszaki</td><td>+0,932</td><td>86,8%</td></tr><tr><td>Információ és kommunikáció</td><td>+0,897</td><td>80,4%</td></tr><tr><td>Pénzügy és biztosítás</td><td>+0,814</td><td>66,2%</td></tr></tbody></table></div>
<p>A legerősebb kapcsolatot a szakmai, tudományos és műszaki tevékenységek mutatják. Ebbe a kategóriába többek között mérnöki, jogi, számviteli, üzleti tanácsadási és kutatási tevékenységek tartoznak. A második helyen az információs és kommunikációs ágazat található, amelybe a szoftverfejlesztés és az informatikai szolgáltatások tartoznak bele. A harmadik legerősebb összefüggést a pénzügyi és biztosítási szektor mutatja.</p>
<figure><img src="../images/fire-kutatas-4.png" alt="8. ábra. Adott területen foglalkoztatottak aránya és a Fat-FIRE-hez szükséges jövedelmek (legalább 3000 adófizető)" loading="lazy"><figcaption>8. ábra. Adott területen foglalkoztatottak aránya és a Fat-FIRE-hez szükséges jövedelmek (legalább 3000 adófizető)</figcaption></figure>
<p>A regressziós eredmények alapján az említett ágazatokban dolgozók aránya együtt mozog Fat-FIRE eléréséhez szükséges jövedelemmel rendelkezők arányával. A szakmai, tudományos és műszaki ágazat foglalkoztatási részaránya önmagában a Fat-FIRE arány települések közötti varianciájának közel 87%-ával mutat lineáris összefüggést. A másik oldalon a mezőgazdaság, a közigazgatás, az építőipar és az egészségügyi-szociális ágazat magasabb helyi foglalkoztatási részaránya negatív korrelációt mutat a Fat-FIRE jövedelmekkel.</p>
<p>Az eredmények arra utalnak, hogy a magyarországi magas jövedelmek szorosan kapcsolódnak a tudásintenzív, magas hozzáadott értékű szolgáltatásokhoz. Ez tehát azt mutatja, hogy ezekben a szektorokban dolgozva lehet legkönnyebben FIRE-höz szükséges jövedelmi szinteket elérni.</p>
<h2>6. A vállalkozói lét szerepe a FIRE elérésében</h2>
<p>A munkavállalói jövedelmek mellett érdemes megvizsgálni a vállalkozók szerepét is. Magyarországon 2024-ben közel 160 ezer egyéni vállalkozó és 156 ezer társas vállalkozó adófizető szerepelt a vizsgált NAV-kategóriákban. Az egyéni és társas vállalkozók között jelentős különbségek figyelhetők meg.</p>
<p>A legalább ötven megfelelő típusú vállalkozóval rendelkező településeken az egyéni vállalkozók havi adóköteles átlagjövedelmének mediánja 104 ezer forint, míg a társas vállalkozóké 449 ezer forint volt. Ezek az összegek természetesen nem azonosak a vállalkozók teljes tényleges jövedelmével. Az eltérő adózási formák, az osztalékfizetés és a vállalkozásban hagyott nyereség miatt a bevallott SZJA-köteles jövedelmek csak részleges képet mutatnak. Ennél érdekesebb azonban a vállalkozók helyi arányának és a magas jövedelmű adófizetők arányának kapcsolata.</p>
<div class="post-table-wrap"><table><thead><tr><th>Vállalkozói mutató</th><th>Alap FIRE korreláció</th><th>Fat-FIRE korreláció</th></tr></thead><tbody><tr><td>Egyéni vállalkozók aránya</td><td>+0,182</td><td>+0,403</td></tr><tr><td>Társas vállalkozók aránya</td><td>+0,652</td><td>+0,782</td></tr></tbody></table></div>
<p>A társas vállalkozók jelenléte tehát kifejezetten erős indikátora a magas jövedelmű településeknek. A 389 vizsgált település és kerület esetében a társas vállalkozók helyi arányának egy százalékpontos különbségéhez átlagosan 1,76 százalékponttal magasabb Fat-FIRE arány társul.</p>
<figure><img src="../images/fire-kutatas-5.png" alt="9. ábra. Társas vállalkozók és Fat-FIRE jövedelmek összefüggése, legalább 50 társas vállalkozó az adott településen" loading="lazy"><figcaption>9. ábra. Társas vállalkozók és Fat-FIRE jövedelmek összefüggése, legalább 50 társas vállalkozó az adott településen</figcaption></figure>
<h2>7. Mit jelent mindez a magyar FIRE-re törekvők számára?</h2>
<p>A magyarországi FIRE-lehetőségek vizsgálata alapján három fontos következtetés fogalmazható meg.</p>
<p>Az első, hogy a FIRE-hez kedvező jövedelmi helyzet a magyar társadalom viszonylag szűk rétegére jellemző. Az évi tízmillió forint feletti jövedelem az adófizetők felső 14,4%-ának, a húszmillió forint feletti jövedelem pedig a felső 2,75%-ának sajátja.</p>
<p>A második, hogy a földrajzi és gazdasági környezet meghatározó. Budapest, annak agglomerációja és az észak-dunántúli gazdasági központok kiemelkednek, miközben az ország jelentős részében jóval ritkábbak a magas jövedelmek. A lakóhely megválasztása ugyanakkor nemcsak a jövedelmekre, hanem a megélhetési költségekre is hatással van, ezért a magasabb kereset nem automatikusan jelent magasabb megtakarítási képességet, ez utóbbit sajnos az adatokból nem lehet vizsgálni.</p>
<p>A harmadik, hogy a tudásintenzív ágazatok és a társas vállalkozói lét erősen együtt járnak a magasabb jövedelmekkel. A szakmai és műszaki szolgáltatások, az informatika, a pénzügy és a vállalkozói tevékenység olyan gazdasági területek, amelyek jelenléte különösen erős összefüggést mutat a Fat-FIRE jövedelmi kategóriával.</p>
<p>A FIRE elérése természetesen nem kizárólag jövedelmi kérdés. A megtakarítási ráta, a befektetési stratégia, az életvitel, a családi körülmények és a már meglévő vagyon legalább ilyen fontos tényezők. A kutatás azonban rámutat arra, hogy a pénzügyi függetlenséghez vezető út elég jól mérhető; keresni kell egy jól fizető ágazatot, majd olyan helyen lakni, ahol a gazdasági központ lehetővé teszi a magasabb keresetet. Ez jelenleg Magyarországon főleg Budapesten, Győr környékén, Pakson, és még néhány nagyobb megyeszékhelyen lehetséges.</p>
<h2>Módszertani megjegyzések</h2>
<p>Az elemzés a NAV-TeIR 2024-es SZJA-köteles jövedelmi adatain és a 2022-es ágazati foglalkoztatási adatokon alapul.. A 10-15 és 15-20 millió forintos jövedelmi sávok létszámai Pareto-jellegű interpoláción alapuló becslések, a havi nettó jövedelmi határok kerekített értékek. Az SZJA-köteles jövedelmek nem fedik le a teljes jövedelmet és vagyont, továbbá az esetleges statisztikai adatvédelmi korlátozások befolyásolhatják a kisebb települések adatait.</p>
</article>
<div class="post-back"><a href="/blog"><span><span class="post-back-arrow">←</span>&nbsp;&nbsp; Vissza az összes bejegyzéshez</span><span>Blog</span></a></div></div>
