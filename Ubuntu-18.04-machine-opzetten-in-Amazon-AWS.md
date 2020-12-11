# Basisopzet
1. Gebruik EC2. Je kunt de free tier (d.w.z. gratis) gebruiken om een instantie op te zetten. Dit gaat quasi vanzelf. Volg de procdure en gebruik de default waarden.
1. Controleer of de security group goed is afgesteld. Voor inbound verkeer moet er verkeer mogelijk zijn via SSH, poort 22. Tijdens opzet en experimenteerfase kan dit van overal komen: `(0.0.0.0/0)`. Eenmaal in productie kun je best IP-range instellen voor SSH-verkeer, zodat enkel computers van een bepaald IP eraan kunnen. Om een webserver te gebruiken moet je ook HTTP-verkeer toelaten, via poort 80, die van overal kan komen. Dit moet zo blijven, ook in een production environment. Zie referentie-instellingen voor websites op: https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/security-group-rules-reference.html#sg-rules-web-server.
1. Om connectie te maken met je instantie, heb je een command line venster nodig (dat SSH wordt genoemd).
1. Voor Ubuntu lukt connecteren via de EC2 SSH (het eenvoudigste) vreemd genoeg niet. Er zijn veel posts op het internet hiervoor, tot op heden onopgelost.
1. Je moet een SSH-client op je computer gebruiken. Degene die het meest wordt gebruikt is Putty. Putty moet het wachtwoord hebben zodat de Linux instantie Putty toelaat. Dit doe je op basis van het key-pair dat je hebt ingegeven tijdens het opzetten van de instantie. De manier waarop je het AWS key-pair omzet naar een Putty-key-pair en vervolgens via Putty kunt connecteren met de instantie staat beschreven op https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html

Deze pagina geeft vervolgens aan hoe je een webserver kunt installeren op je EC2 Ubuntu: https://www.youtube.com/watch?v=JY9nyXWDZ8Q

# Beheer
Op 2020-12-11 werd gemerkt dat de server niet meer bereikbaar was. In dat geval volstond het om:
* Een systeem upgrade uit te voeren via `sudo apt-get upgrade`
* Het systeem te rebooten via de beheersconsole (Het is mogelijk om via de beheersconsole een automatisch reboot interval in te stellen. Niet gedaan. Het is goed om handmatig naar de server te gaan van tijd tot tijd om updates uit te voeren).