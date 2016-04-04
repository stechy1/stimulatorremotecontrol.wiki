1. Musí být každý packet o délce 64B (vypnit zbylé datové bajty 0x00)?
2. Nastavení jasu LED56, LED78 je sdružené nebo je to chyba protokolu, (LED8 přeci neexistuje)?
3. Jak se bude stimulátor chovat pokud budou připojené 4 LEDky a my jim nastavíme DISTRIBUTION na 10,20,20,10 (součet přes aktivný LED nebude 100) tedy tato kontrola probíhá na zařízení které posílá data?
4. Jaký kód protokolu umí nastavit DELAY parametr u konkrétních LEDek (součást DISTRIBUTION na lcd dipleji)?
5. Proč povolení náhodnosti 0x04 nemá v protkolu žádný parametr, když má 4 možnosti vypnuto/kratší/delší/kratší-delší?
6. Jaký typ zprávy v protokolu reprezentuje "Duty Cycle" který je součástí t-VEP?
7. Potřebovali bychom doplnění protokolu pro t-VEP, c-VEP (nevíme jak posílat patterny atp.)
8. Jaké parametry nastavují reakční experimenty a jaké hodnoty se vracejí ze stimulátoru?
9. Response Experiment - co přesně znamenají hodntoy M F A W H a dvě pohyblivé hodnoty dole v nastavení?
 