# ChemReg MVP

See leht koondab toote prioriteedid ja kasutab uhtset staatusemudelit.

## Uhtne staatusemudel

- `olemas` - funktsioon on praegu koodibaasis reaalselt kasutatav.
- `planeeritud` - funktsioon ei ole veel valmis; lisatud on etapi marke.
- Etapi margendid planeeritud funktsioonidele:
  - `MVP` - peab valmima esimeses tootavas versioonis.
  - `jargmine etapp` - lisandub parast MVP tuuma.
  - `visioon` - pikema perspektiivi suund.

## Prioriteetide maatriks (impact vs effort/risk)

|  | Madal effort/risk | Korge effort/risk |
| --- | --- | --- |
| Korge impact | MVP tuumad | Strateegilised jargmised etapid |
| Madal impact | Nice-to-have taiendused | Valdi varases faasis |

## Funktsionaalsused ja staatus

### Kasutajahaldus ja ligipaasud

- Rollid ja kasutajakontod (RBAC) - `planeeritud` (`MVP`)
- Taiustatud organisatsioonipohised oigused - `planeeritud` (`jargmine etapp`)

### SDS haldus

- SDS PDF manuaalne uleslaadimine - `planeeritud` (`MVP`)
- Metaandmete kasitsi sisestus ja parandamine - `planeeritud` (`MVP`)
- Automaatne SDS andmete eraldamine (OCR/AI) - `planeeritud` (`jargmine etapp`)
- Suuremahuline automaatne klassifitseerimine ja kvaliteedikontroll - `planeeritud` (`visioon`)

### Otsing

- Lihtne otsing andmebaasi tasemel - `planeeritud` (`MVP`)
- Taistekstiotsing eraldi otsinguplatvormiga - `planeeritud` (`jargmine etapp`)

### Inventuur

- Kemikaalide inventuuri CRUD - `planeeritud` (`MVP`)
- Laiendatud aruandlus inventuuri trendidest - `planeeritud` (`jargmine etapp`)

### Riskihinnang

- Riskihinnangu koostamine tuhjalt pohjalt - `planeeritud` (`MVP`)
- Riskihinnangu mallid (eeldefineeritud valjad) - `planeeritud` (`jargmine etapp`)
- Mitmeastmeline kinnitusahel - `planeeritud` (`jargmine etapp`)
- Taisautomaatne soovitusmootor kontrollmeetmetele - `planeeritud` (`visioon`)

### Valjundid

- Lihtne GHS sildi PDF genereerimine - `planeeritud` (`MVP`)
- Laiendatud regulatiivsed raportid - `planeeritud` (`jargmine etapp`)

## Joondus User stories lehega

- SDS metaandmed on `planeeritud` olekus (`MVP`); automaatne eraldus on `planeeritud` (`jargmine etapp`).
- Riskihinnang alustab `planeeritud` olekus (`MVP`) tuhjalt pohjalt; mallipohine eeltaitmine on `planeeritud` (`jargmine etapp`).
