javascript:(function(e,a,g,h,f,c,b,d)%7Bif(!(f=e.jQuery)%7C%7Cg%3Ef.fn.jquery%7C%7Ch(f))%7Bc=a.createElement(%22script%22);c.type=%22text/javascript%22;c.src=%22http://ajax.googleapis.com/ajax/libs/jquery/%22+g+%22/jquery.min.js%22;c.onload=c.onreadystatechange=function()%7Bif(!b&&(!(d=this.readyState)%7C%7Cd==%22loaded%22%7C%7Cd==%22complete%22))%7Bh((f=e.jQuery).noConflict(1),b=1);f(c).remove()%7D%7D;a.documentElement.childNodes%5B0%5D.appendChild(c)%7D%7D)(window,document,%221.3.2%22,function($,L)%7B$('%23header,%20.pagehead,%20.breadcrumb,%20.commit,%20.meta,%20%23footer,%20%23footer-push,%20.wiki-actions,%20%23last-edit,%20.actions,%20.header,.site-footer,.repository-sidebar,.file-navigation,.gh-header-meta,.gh-header-actions,#wiki-rightbar,#wiki-footer,.commit-tease').remove();%20$('%23files,%20.file').css(%7B%22background%22:%22none%22,%20%22border%22:%22none%22%7D);%20$('link').removeAttr('media');%7D); var removeMe = document.getElementsByClassName("file-header")[0]; removeMe.parentNode.removeChild(removeMe);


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