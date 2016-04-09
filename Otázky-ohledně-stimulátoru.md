1. Musí být každý packet o délce 64B (vypnit zbylé datové bajty 0x00)?
2. Nastavení jasu LED56, LED78 je sdružené nebo je to chyba protokolu, (LED8 přeci neexistuje)?
3. Jak se bude stimulátor chovat pokud budou připojené 4 LEDky a my jim nastavíme DISTRIBUTION na 10,20,20,10 (součet přes aktivný LED nebude 100) tedy tato kontrola probíhá na zařízení které posílá data?
4. Jaký kód protokolu umí nastavit DELAY parametr u konkrétních LEDek (součást DISTRIBUTION na lcd dipleji)?
5. Proč povolení náhodnosti 0x04 nemá v protkolu žádný parametr, když má 4 možnosti vypnuto/kratší/delší/kratší-delší?
6. Jaký typ zprávy v protokolu reprezentuje "Duty Cycle" který je součástí t-VEP?
7. Potřebovali bychom doplnění protokolu pro t-VEP, c-VEP (nevíme jak posílat patterny atp.)
8. Jaké parametry nastavují reakční experimenty a jaké hodnoty se vracejí ze stimulátoru?
9. Response Experiment - co přesně znamenají hodntoy M F A W H a dvě pohyblivé hodnoty dole v nastavení?
 

###dosavadní získané informace:

ad 1) ano, delka je pevna. na zbytku dat nezalezi

ad 2) chyba v indexaci. nova verze stimulatoru ma 8 LED, 0-3 ma kazda nastavitelny jas, 4-5 a 6-7 maji jas sdileny ve 
dvojici

ad 3) distribution parametr musi hlidat ten kdo ji nastavuje. pri vami zvolenem prikladu pujde zbytek na LED4, ktera neni pripojena -> nebude blikat nic

ad 4) delay pouziva pouze erp

ad 5) chyba v dokumentaci, parametr 1B, povolena hodnota 0-3, 0 = vypnuto, 1 = kratsi, 2 = delsi, 3 = na obe strany

ad 6) duty cycle je hodonta v procentech (1-99), urcuje delku pulzu pri nastaveni frekvence

ad 7) doplnim

ad 8) doplnim