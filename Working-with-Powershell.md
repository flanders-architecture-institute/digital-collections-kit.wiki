# Vind bestanden van dezelfde extensie en verwijder ze

Open Powershell in correcte folder en geef in:
`Get-ChildItem -Path *.ewcmfzc -Recurse -Force | foreach { Remove-Item -Path $_.FullName -Force }`

Dit script zoekt alle bestanden met extensie `.ewcmfzc` en verwijdert ze. Dit produceert geen log.