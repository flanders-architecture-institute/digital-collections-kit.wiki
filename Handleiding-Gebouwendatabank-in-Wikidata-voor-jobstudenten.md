# Voorbereiding
* Wikidata-account aanmaken (Gebruik Vai mailadres)
* Ga naar wikidata.org

# Stap 1: Architecten aanvullen in Wikidata
* Controleer welke architecten nog niet in Wikidata zitten
  * Zie channel architecten op https://www.vai.be/admin/entries/architects
  * Bij elke achitect staat een veld ‘Wikidata ID (Q-nummer)’. Als dit veld niet is ingevuld, dan staat de architect niet in Wikidata (of we weten niet dat iemand die in Wikidata heeft gezet)
  * Exporteer alle architecten naar Excel
  * In de Excel kun je snel zien welke architecten nog geen Q-nummer hebben
* Maak een Wikidata record aan voor elke architect
  * Algemene uitleg over hoe Wikidata gebruiken: https://be.wikimedia.org/wiki/Wikidata#Documentation
  * Doe altijd eerst een grondige dubbelcheck of iemand het architectenbureau al heeft aangemaakt. Bestaat het architectenbureau, dan neem je het Q-nummer en plak je dit in het veld bij het channel ‘architecten’
    * Opgelet! Een architect is niet hetzelfde als een architectenbureau. (Xaveer De Geyter is niet hetzelfde als XDGA)
  * Bestaat het architectenbureau niet? Dan maak je een nieuw Wikidata-item aan. Dit mag heel kort
    * Geef een Engels, Nederlands en Frans label. 
    * ‘architectural firm’ in Engels, ‘architectuurbureau’ in Nederlands
    * Statement ‘instance of’ = ‘architectural firm’
    * Voorbeelden:
      * https://www.wikidata.org/wiki/Q99761764
      * (uitgebreider) https://www.wikidata.org/wiki/Q4378642

# Stap 2: Gebouwen aanvullen in Wikidata

* Elk gebouw dat online staat,  maar nog niet bestaat in Wikidata vullen we aan in Wikidata.
  * Controleer grondig of een gebouw al niet in Wikidata zit. 
    * Een lijst met gebouwen van het VAi die al in Wikidata zitten vind je hier: https://w.wiki/7Mnj. Ze geven ook voorbeelden over hoe een gebouw eruit ziet
    * (Deze lijst is gelijkaardig aan een smartGroup in CRM. Het is een query (= geavanceerde zoekopdracht) en het resultaat update zichzelf naarmate je gebouwen toevoegt.
    * Je kunt de lijst downloaden in CSV als je dit gemakkelijker vindt.
    * LET OP: Een gebouw als ‘Stadhuis Antwerpen’ zit sowieso al in Wikidata. (Bv. https://www.wikidata.org/wiki/Q2005868) Dan moet je het bestaande record aanvullen.
* Voeg bij elk statement altijd de perma-URL van onze gebouwendatabank toe. Die vind je onderaan de pagina van elk gebouw.
* Voeg ALTIJD volgende zaken toe:
  * VAI Building ID. De waarde is hier de unieke code in onze website. Die vind je in de URL van onze website. Bv. https://www.vai.be/admin/entries/buildings/766853-stadhuis-antwerpen?site=default#tab-algemeen
  * ‘Is instance of’ (Dit bepaalt wat voor gebouw het is)
    * Dit bepaal je aan de hand van de categorieën die we toevoegen aan de gebouwen in onze gebouwendatabank
    * Een lijst met instanties die al zijn gebruikt voor VAi-gebouwen in Wikidata vind je hier: https://w.wiki/7Mnh
* Voeg OPTIONEEL volgende zaken toe indien gegevens gekend:
  * country
  * located in the administrative territorial entity
  * coordinate location
  * architect (Die zitten al in Wikidata door vorige oefening)

# Bijlage: Nuttige Queries
* Alle gebouwen met VAI Building ID in Wikidata: https://w.wiki/7Pne
* Alle gebouwen met instantie (dubbels mogelijk): https://w.wiki/7Mnj
* Alle gebouwen op de kaart: https://w.wiki/7Pni
* Alle instanties in gebruik voor gebouwen met VAI Building ID: https://w.wiki/7Mnh
* Alle architecten gekoppeld aan gebouwen met VAI Building ID in Wikidata: https://w.wiki/7Naz
