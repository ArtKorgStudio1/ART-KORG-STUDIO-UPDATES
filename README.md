# ART KORG STUDIO – Update Repository

Official update repository for ART KORG STUDIO.

## Trenutna stabilna verzija

- Verzija: **0.20.8**
- Stabilni manifest: `manifest.json`
- Manifest URL: https://raw.githubusercontent.com/ArtKorgStudio1/ART-KORG-STUDIO-UPDATES/main/manifest.json

## Pravila za buduća ažuriranja

### 1. Priprema paketa
1. Napraviti ZIP paket programa iz proverene verzije.
2. Ne menjati naziv ZIP fajla nakon izračunavanja SHA256.
3. Izračunati kontrolni zbir u PowerShell-u:

```powershell
Get-FileHash .\ART_KORG_STUDIO_vX.Y.Z.zip -Algorithm SHA256
```

4. Sačuvati vrednost iz polja `Hash`.

### 2. Testno izdanje
1. Napraviti zaseban GitHub Release sa oznakom kao `vX.Y.Z-TEST`.
2. Označiti izdanje kao **Pre-release**.
3. Dodati ZIP testnog paketa.
4. Ne menjati glavni `manifest.json` zbog testnog izdanja. Glavni manifest je namenjen stabilnoj verziji za sve korisnike.

### 3. Zvanično stabilno izdanje
1. Tek nakon završetka testiranja napraviti GitHub Release sa oznakom `vX.Y.Z`.
2. Ostaviti **Pre-release** isključen.
3. Dodati ZIP stabilnog paketa.
4. Proveriti da je ZIP dodat i da GitHub prikazuje odgovarajući SHA256 digest.
5. Tek tada ažurirati `manifest.json` sa novom verzijom, tačnim URL-om ZIP paketa i SHA256 vrednošću.
6. Proveriti javni manifest na raw URL-u i zatim testirati Launcher.

## Važna pravila

- Ne brisati prethodna stabilna izdanja; potrebna su za povratak na stariju verziju.
- Ne prepisivati postojeće Release pakete.
- Ne postavljati testnu verziju u glavni manifest.
- Manifest menjati tek kada je novo stabilno izdanje objavljeno i provereno.
- Uvek sačuvati kopiju ZIP paketa i podatke o izdanju.
