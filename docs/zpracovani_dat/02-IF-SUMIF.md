# Funkce IF a SUMIF


Při správě nějakého podniku se nám může hodit, pokud bychom byli schopni vytáhnout informace ohledně jednoho prvku. 

Představme si že vlastníme firmu zajišťující nákladní dopravu. Váš podnik má dohromady 3 nákladní atomobily a podrobně si vedete tabulku ujetých kilometrů a nákladů na udřzbu každý měsíc. Vytvořme tedy nyní nástroj, pomocí kterého budeme schopni zjistit celkové náklady za jeden měsíc. 

| SPZ | Měsíc | Ujeté Km | Spotřeba nafty | Náklady na naftu | Oprava a údržba | Náklady na 1 km |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 1A2 3456 | Leden | 11 450 | 3 435 l | | 12 500 Kč | |
| 1A2 3456 | Únor | 10 200 | 3 162 l | | 0 Kč | |
| 1A2 3456 | Březen | 12 100 | 3 630 l | | 4 200 Kč | |
| 2B3 7890 | Leden | 12 800 | 3 776 l | | 0 Kč | |
| 2B3 7890 | Únor | 9 850 | 3 054 l | | 18 900 Kč | |
| 2B3 7890 | Březen | 11 600 | 3 480 l | | 0 Kč | |
| 3C4 5678 | Leden | 10 500 | 3 255 l | | 3 500 Kč | |
| 3C4 5678 | Únor | 11 100 | 3 330 l | | 0 Kč | |
| 3C4 5678 | Březen | 12 400 | 3 844 l | | 24 000 Kč | |


Nad tabulku tak nastavte 3 buňky, "Zadej SPZ" a "Období" tak aby šlo vybírat z předem definovaného seznamu a "Cena nafty" aby uživatel mohl zadávat hodnotu mezi 20 až 60 kč. 
Následně dopočítejte náklady na naftu a náklady na 1 km. 
Jako poslední doplňte opět mimo tabulku 3 buňky s názvy "Náklady na údržbu vybrané SPZ" která sečte náklady na údržbu za celé období pro vybranou SPZ, "Suma km všech SPZ za měsíc", která ukazuje součet najetých kilometrů za vybraný měsíc a jako poslední "Náklady na spotřebu dané SPZ", která ukáže celkové náklady na naftu za celé období pro vybranou SPZ.
