Altijd eerst de virusdefinities updaten
```ps
cd "C:\Program Files\ClamAV"
.\freshclam.exe
```

Gebruik volgende command om een bestand recursief te scannen
`.\clamscan.exe -r --infected --bell "C:\pad\naar\directory" --log="C:\pad\naar\testbestand.txt"`