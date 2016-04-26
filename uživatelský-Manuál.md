# uživatelksý Manuál

   - verze 0.5
   - '->' znamená kliknutí na položku

### Základní elementy aplikace
- Do levého zobrazení se dostaneme při každém spuštění aplikace (12.)
<p align="center">
  <img src="http://i.imgur.com/7hY0sIW.png" width="300"/>
  <img src="http://i.imgur.com/DGYyzfV.png" width="300"/>
</p>

1. Tlačítko pro vyvolání menu aplikace -> 6.
2. Tlačítko pro připojení BT zařízení -> 5. vyvolá pravý screen s výběrem spárovaných zařízení. Tato aplikace neumožňuje spárování, jelikož je tato funkce řešena v každém Android zařízení a je tedy potřeba nové zařízení přidat v nastavení Androidu.
3. Status připojení - připojeno / nepřipojeno
4. Aktuální verze aplikace znázorněná společně s historií všech verzí - aktuální v0.5
5. Zobrazení listu spárovaných zařízeních, po kliknutí dojde k pokusu o připojení
<p align="center">
  <img src="http://i.imgur.com/sSEFrAq.png" width="300"/>
  <img src="http://i.imgur.com/vqKyDd0.png" width="300"/>
</p>
6. Menu aplikace je možné vertikálně posouvat
7. ERP experiment
8. BCI experimenty
9. Reakční experimenty
10. Nastavení aplikace slouží zatím pro manuální posílání dat po BT
11. Nápověda aplikace viz 13.
12. O aplikaci - již známe jako úvodní screen aplikace
<p align="center">
  <img src="http://i.imgur.com/qEoApQ0.png" width="300"/>
  <img src="http://i.imgur.com/PPLARJ4.png" width="300"/>
</p>
13. Nápověda aplikace je soupis všech experimentů a parametrů, vysvětluje jejich význam.
14. Pokud za běhu dojde k vypnutí BT z jiné strany, aplikace zareaguje a nutí uživatele BT znovu zapnout.

### Správce konfigurací 

- Každý experiment disponuje svým správcem konfigurací.

<p align="center">
  <img src="http://i.imgur.com/R7DOgp3.png" width="300"/>
  <img src="http://i.imgur.com/0kdRRwF.png" width="300"/>
</p>

1. Nová konfigurace -> vyvolá nabídku pro zadání názvu viz 9.
2. Uložení všech konfigurací -> pokud u sebe má konfigurace značku (8.) je každá takto označená položka uložena do souboru
3. Spustit stimulaci s vybranou konfigurací
4. zastavit stimulaci
5. List konfigurací - může být posouván při větším počtu, pokud je text konfigurace šedý, tak není načetlá v paměti ze souboru, po kliknutí se tento stav změní
6. Zaškrtnutí konfigurace - takto vybranou konfiguraci je možné parametry upravovat a tím je vyvolána ikonka (8.)
7. Count - zobrazuje počet výstupů, které jsou nastavené v konfiguraci
8. Označení změny stavu konfigurace a je tedy nutné tuto konfiguraci uložit tlačítkem (2.)
9. Zadávání názvu nové konfigurace
<p align="center">
  <img src="http://i.imgur.com/iCYGLTn.png" width="300"/>
</p> 
10. Po dlouhém podržení nad konkrétní konfigurací -> zobrazí se kontextová nabídka
11. Duplikování -> pro rychlejší nastavení několika podobných konfigurací 
12. Smazání konfigurace -> smaže konfiguraci i s jejím případným souborem
13. Přejmenování konfigurace -> přejmenuje konfiguraci