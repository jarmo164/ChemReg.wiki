# Server runbook

See leht kirjeldab ChemReg tootmisserveri operatiivset minimuumprotsessi avaliku wiki jaoks.
Detailne infrastruktuur (hostid, IP-d, teenusekasud, taastamiskaesud) peab asuma ainult sisemises runbookis.

## Viimane kontroll

- Kogumise kuupaev: `2026-04-12`
- Kogumise allikas: `<REMOTE_ACCESS_TEMPLATE>` (Command Prompt kaesud)
- Sanitiseeritud allikas: `wiki/Server-facts-raw.md`

## 1) Hosti baasinfo (avalik tase)

- Host on Linux-pohine tootmisserver.
- Ajavooend ja uptime kontrollitakse regulaarselt.
- OS ja kerneli tapsed vaartused hoitakse sisemises dokumentatsioonis.

## 2) Teenuste runtime seis

- Rakendus koosneb frontend-, backend- ja andmebaasi teenusest.
- Tervisekontrolli eesmark on kinnitada, et teenused on `Up` ja omavahel suhtlevad.
- Tapsed pordikaardistused ning konteineri identifikaatorid ei ole avalikus wikis.

## 3) Voork ja endpointid

- Avalikus dokumentatsioonis kirjeldatakse ainult, et teenus on internetist kattesaaadav HTTPS kaudu.
- Sisevorgu aadressid, DNS->IP kaardistus, kuulavad pordid ja teenusepinna detailid on sisemise halduse teema.
- API dokumentatsiooni kattesaaadavust kirjeldatakse poliitika tasemel, mitte taielike URL-idega.

## 4) Logid ja veadiagnostika

- Operatiivkontrollis vaadatakse frontend, backend ja andmebaasi viimaseid logisid.
- Eesmark on tuvastada kaivitusvead, migratsioonivead ja teenuste katkestused.
- Tapsed logiteed, konteineri ID-d ja failisusteemi asukohad hoitakse sisemises runbookis.

## 5) Backup ja taastamise pohimotted

- Backup poliitika peab sisaldama regulaarset varundamist ja taastetestide ajakava.
- Avalikus dokumentatsioonis ei avaldata andmebaasi kasutajaid, baaside nimesid ega taastamiskaskude detaile.
- Tehniline taastamisprotseduur ning failiteed kuuluvad ainult sisejuhendisse.

## 6) Turvakontrolli miinimum

- SSH juurdepaaas peab olema piiratud ja auditeeritav.
- Tulemuuris tohib olla avatud ainult tootmiseks vajalik minimaalkomplekt.
- Turvauuendused tuleb teha regulaarses hooldusaknas.
- TLS peab olema aktiivne ning sertifikaatide uuendusprotsess jalgitav.

## Seotud lehed

- `Home.md`
- `Deployment.md`
- `Technical-overview.md`
