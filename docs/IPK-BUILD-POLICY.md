## Ochrana pred zostavením IPK pri dátových zmenách

Dátová alebo manažérska zmena **nesmie vytvoriť ani publikovať žiadny IPK**. Platí pre SAT Picon Manager, Intelligent Scan Engine, adaptéry a monitorovanie, grafiky a MASTER V9, picony, ZIPy, katalógy, recent_black, registre, checkpointy, dokumentáciu, dátové publikovanie aj konfiguráciu automatizácií. Platí aj pre vývojové, testovacie, súkromné a dočasné balíky. Dátové, zdrojové a bezpečnostné kontroly pokračujú bez zostavenia.

Zostavenie smie spustiť iba výslovne schválené vydanie so zmenou inštalovaného softvéru. Obyčajný push, PR, zmena workflowu, verzia sama osebe a označenie dátovej vetvy nie sú súhlas. U zmiešaných zmien identifikuj a schváľ samostatne presný zoznam softvérových ciest zviazaný so základným a cieľovým SHA. Plán vytvor cez `warder_ipk_policy.py --plan BASE HEAD --product PRODUKT` bez build-u. V existujúcom vydávacom behu vlastník odovzdá JSON `warder_software_approval` s kľúčmi `base`, `head` a `software_sha256`. Bez zhody sa build zablokuje ešte pred zostavením. Rovnakú politiku a negatívne testy prenes pri založení nového projektu pred povolením vydávacej cesty.

