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
