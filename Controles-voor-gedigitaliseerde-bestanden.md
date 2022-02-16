# Controleer de integriteit

Opleveringen van digitaliseringsbedrijven bevatten steeds de bestanden in folders conform bagit.
Controleer deze met dit Pythonscript: https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/preprocess-for-vai/use_bagit.py

# Controleer of het aantal tiffs overeenkomt met het aantal jpegs

Gebruik bv. een tool als Treesize hiervoor https://www.jam-software.com/treesize

# Controleer de conformiteit van de tiffs 

Met DPF Manager http://dpfmanager.org/

# Controleer de correctheid van de bestandsnamen

Maak een filelist van de bestandsnamen en voer controles uit in Excel
Gebruik Treesize om een export van files te creëren (kies voor xlsx-export, zorg bij 'customize' ervoor dat kolom 'type' mee wordt geëxporteerd, zodat je folders eruit kunt filteren)

# Controleer de volledigheid

Ga na of het aantal bestanden overeenkomst met het aantal geregistreerde pagina's. 
Gebruik Treesize om een export van folders te creëren (kies voor xlsx-export, zorg bij 'customize' ervoor dat bestanden niet mee worden geëxporteerd)

# Controleer de ingebedde metadata

Zijn deze homogeen? Indien niet, dan is er mogelijk tussenin het proces een andere scanflow gebruikt.

Gebruik Exiftool: https://github.com/flanders-architecture-institute/digital-collections-kit/wiki/Working-with-Exiftool

# Controleer of er voor ieder moederbestand een target is gemaakt

Haal eveneens de targetscans door exiftool en controleer of de created dates overeenkomen met de created dates van de tiffs.

# Beeldkwaliteit: Controleren volgens Metamorfoze
Metamorfoze gaat uit van enkele criteria. Sommige criteria zijn belangrijker dan andere. Sommige (zoals color accuracy) kunnen enkel worden gemeten als gain modulation en witbalans gecontroleerd zijn. Het is als instelling mogelijk een pragmatische benadering uit te werken op Metamorfoze, waarbij men zoveel als mogelijk de gewenste waarden probeert te bereiken en controleren. Controleren zal echter niet altijd mogelijk zijn voor alle soorten materiaal, bv. door de afwezigheid van targets.

Basis:
* Er moet met testkaarten worden gewerkt voor iedere dagproductie. Resultaten moeten minstens gemeten kunnen worden. Alle scans kunnen aan een testkaart worden gelinkt.
* Kleurruimte eciRGBv2 of als het niet anders kan Adobe RGB
* Bitdiepte 8 bit per kanaal of 16 bit per kanaal bij foto's of dia's

Artefacten en geometrische distortie:
* Artefacten mogen niet aanwezig zijn. (Goed beeldscherm nodig)
* geometric distortion: kun je bekijken aan de target. Een rechthoekige target moet er ook rechthoekig uitzien.

Witbalans, exposure, Gain modulation in de hoge lichten:
* Witbalans is het neutraal stellen op het 'witste' wit dat wij mensen moeten zien. Dat kan een gewoon wit blad zijn, een specifiek vakje op een testkaart of de lichtbak in geval van dia's. De maximale afwijking van dit licht wordt gemeten in deltaC*. Dat kan via Photoshop.
* Exposure: Met exposure onderzoeken wij of het geheel niet over- of onderbelicht is. We kunnen ons hierbij focussen op de donkerste en hoogste lichten. Hoge lichten zijn belangrijker omdat daar meer kleurverlies dreigt. We vertrekken opnieuw vanuit het 'witste' wit. Het witste wit mag geen densiteit hebben die minder is dan een specifieke waarde, omdat het daarmee buiten een bereik ligt waarin wij als mensen nog nuances kunnen zien. Anders is er sprake van overbelichting. Het omgekeerde geldt voor zwart en onderbelichting.

![image](https://user-images.githubusercontent.com/47601554/154293870-b78372f3-4f1f-4582-b8d9-469756a4b1e9.png)
Via het pipet met Gimp is de CIELAB waarde berekend van Patch 1 van een UTT grayscale. 97,8 wijst op een kleine overbelichting. Ook de gain modulation werd berekend via de L* waardes en de theoretische waardes van de UTT. Deze lag op 1.

* Gain modulation in de hoge lichten: Opnieuw in de eerste plaats hoge lichten omdat daar de risico's op informatieverlies het grootst zijn. Met de gain modulation wordt een berekening bedoeld waarmee we kunnen nameten of dekkingsverschillen over de grijstrap goed worden weergegeven. Is dat niet zo, dan is er wellicht weer overbelichting. Nadat dit is gecontroleerd, kan eventueel de gain modulation over de hele grijstrap worden nagemeten.

Sampling rate, claimed vs. obtained sampling rate, MTF50/sampling efficiency.
* sampling rate (resolutie): 300 ppi > A5 / 600 ppi < A5 / hogere resolutie bij dia's. Deze resolutiewaarden gaan uit van info die doorgaans max. aanwezig is op een origineel. Hogere resoluties hebben geen zin, omdat je er niet meer informatie uit zult halen.
* claimed vs. obtained sampling rate: Hier wordt gecontroleerd dat de resolutie die het bestand zegt te hebben ook daadwerkelijk de resolutie is op ware grootte. Dit doe je door photoshop de werkelijke afstand te laten berekenen.

In Gimp kan dit door te werken met rechthoekige selectie en vervolgens de afmetingen op mm. te zetten.

![image](https://user-images.githubusercontent.com/47601554/154282903-0c15bc27-be3e-42f9-865c-12fcf95d5ae8.png)

* MTF50/sampling efficiency: (goed beeldscherm nodig) Hier wordt de scherpte beoordeeld van de opname. Dit doen we aan de hand van lijnenparen of de USAF target. Sampling efficiency is de verhouding tussen het aantal lijnenparen dat je ziet / het aantal lijnenparen dat je in theorie zou moeten zien gebaseerd op de sampling rate

![image](https://user-images.githubusercontent.com/47601554/154284451-0914d861-e6a6-4124-b3b3-f0d9ace9e0d5.png)
(Op deze afbeelding wordt het lijnenpaar 5.6 zeker herkend, eventueel 6.6. Dit is een png als voorbeeld, dus lijnenparen zijn slechter hier)

Noise.
* Noise kan softwarematig worden berekend. Het gaat om pixels die niet thuishoren binnen het grotere geheel. Dit kan via Photoshop op een target (bv.'niet-zwarte' pixels in een zwart vak) en wordt berekend aan de hand van een standaarddeviatie.
