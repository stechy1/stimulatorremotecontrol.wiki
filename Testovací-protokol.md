# Testovací protokol 
- Monkey testing:
  - Ddhalil desítky bugů, které jsou všechny popsány v oficiálním repozitáři naší aplikace.
  - V prvotní části vývoje to byl jediný způsob testování aplikace, který jsme prováděli.
  - Při nedostatečné znalosti programování pro Android se bohužel bez těchto testů neobejdeme.
- Scénářové testy:
  - Toto jsou prakticky monkey testing, které má svůj "příběh".
  - Zavedením scénářových testů se objevilo značné množství chyb, převážně v modelové části aplikace, seznam Bugů je k dispozici opět na oficiálním repozitáři naší aplikace.
  - Tento způsob se spolu s zvětšující se aplikací ukázal jako velice neefektivní a to hlavně kvůli časové náročnosti.


**Obr.1: náhled reportovaných bugů z monkey a scénářových testů (Label:Bug)**
<p align="center">
  <img src="http://i.imgur.com/CbiT8G9.png" width="600"/>
</p>

- Test intuitivního GUI:
  - Důležitý druh testování, který slouží k vylepšení uživatelského rozhraní a zlepšení uživatelského komfortu při používání aplikace.
  - Výsledkem tohoto testování je sada několika doporučení označených labelem "Design"


**Obr.2: náhled doporučení inicializované intuitivním testováním GUI (Label:Design)**
<p align="center">
  <img src="http://i.imgur.com/tT5NKMY.png" width="600"/>
</p>

- Testování kompatibility:
  - Aplikace byla úspěšně otestována na těchto zařízeních:
    - LG Google Nexus 5, **Android 6.0** - CyanogenMod 13,latest Nightly
    - Xiaomi Redmi 2 (2GB), **Android 5.1.1** MIUI7.3 6.4.21 OFFICIAL CZ
    - LG Optimus F6 D505, **Android 4.1.2**

**Obr.3: Rozložení verze Androidu**
<p align="center">
  <img src="http://i.imgur.com/3quWSOo.png" width="350"/>
</p>

- Unit testování:
  - Bylo napsáno **165** testů z čehož **13** se po spuštění ukázalo jako chybných, jednalo se většinou o nedotažené návrhy tříd a chyba byla způsobena neopatrnou manipulací s ní např. vynucením privátního konstruktoru, aplikace samotná by takové chyby vyvolat neměla. Problémy jsou opraveny v další verzi aplikace. 
  - report z testování lze nalézt v repozitáři aplikace `http://stechy1.github.io/Test%20Results%20-%20Test.html`
  - Zaměření Unit testů:
    - Správce konfigurací
    - Konfigurace jednotlivých experimentů
    - Pomocné metody
    - Packetové operace