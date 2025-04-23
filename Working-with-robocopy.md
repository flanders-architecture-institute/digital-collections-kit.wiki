Robocopy docs: https://learn.microsoft.com/nl-nl/windows-server/administration/windows-commands/robocopy

Met robocopy kun je robuust grote hoeveelheden bestanden kopiëren met behoud van zoveel mogelijk metagegevens. Nadeel is dat je zonder extra scripting geen log kunt maken volgens het formaat van je behoefte.

Standaard commando:
`robocopy C:\Bronmap C:\Doelmap /E /COPY:DAT`

De doelmap kan zich zonder problemen op een andere schijf bevinden, bv. `D:\Doelmap`
`/E` wil zeggen dat alle submappen meekomen, ook lege. Wil je niet de lege submappen? Kies dan voor `/S`
`/COPY:DAT` wil zeggen dat bestandsmetadata meekomen:
* D- - Gegevens
* A- - Kenmerken
* T- - Tijdstempels

Er zijn nog meer bestandseigenschappen die kunnen worden gecapteerd, zie hiervoor de robocopy docs. Die kun je krijgen via `/COPYALL`. Uit ervaring blijkt dit vaak te blokkeren op machtigingen.

Je kunt met robocopy ook enkele files kopiëren. Uit ervaring blijkt robocopy hier te blokkeren op te lange pathnamen. Dit probleem heb je niet als je het bestand kopieert als onderdeel van een submap via de `/E`-optie.
