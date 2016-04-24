# Testování aplikace

- **Uživatelské testy**:
  - monkey testing (ruční procházení aplikace, hledání nefunkčních prvků)
  - scénářové testy (jsem uživatel a chci si založit tuto konfigurci, zduplikuji... vypnu aplikaci a načtu data, ověřím je)
  - testy intuitivního GUI (posadíme před aplikaci nového člověka a dáme mu několik úkolů, sledujeme jeho postup)

- **Automatizované testy**:
  - JUnit testing (testování jednotlivých metod v aplikaci přímo z vývojového prostředí - není nutné sestavovat .apk)
  - UI testing - ESPRESSO od Googlu (testování uživatelského rozhraní -> nutný deploy .apk do simulátoru nebo telefonu spolu s .apk, která dělá automatické snénářové testy), tento způsob testování zatím není 

- **Testování kompatibility** (zkouška aplikace na více android zařízeních, specifikace počítá s Android 4.1.2 až Android N)
