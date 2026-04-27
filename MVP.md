# ChemReg MVP

See leht koondab toote prioriteedid vastavalt tänasele tegelikule seisule, mitte soovnimekirjale.

## Staatusemudel

- `olemas` - funktsioon on reaalselt kasutatav
- `osaliselt olemas` - funktsioon töötab baasvoona, aga järgmine kiht on puudu
- `planeeritud` - funktsioon ei ole veel valmis

## Tänane MVP tuum

### Kasutajahaldus ja ligipääsud

- login + refresh token flow - `olemas`
- backend RBAC põhivoogudes - `olemas`
- täpsem organisatsiooniülene õiguste mudel - `osaliselt olemas`

### Chemical Register

- chemical product CRUD - `olemas`
- register kui keskne kemikaalikaardi baas - `olemas`

### SDS haldus

- SDS document create/list/update - `olemas`
- SDS faili upload / preview / download - `olemas`
- mini-SDS käsitsi toimetamine - `olemas`
- tekstipõhine PDF extraction draftiks - `olemas`
- scanned/OCR-only SDS ingest - `planeeritud`

### GPV / väljundid

- A4 GPV chemical card preview frontendis - `olemas`
- backendist genereeritav ametlik PDF/report flow - `planeeritud`

### Sites, locations, inventory

- site CRUD - `olemas`
- hierarchical location CRUD - `olemas`
- inventory item CRUD - `olemas`
- inventuuri trendi- ja juhtimisraportid - `planeeritud`

### Risk assessment

- mooduli suund ja koht süsteemis - `osaliselt olemas`
- täielik riskihinnangu loomise / review / approval voog - `planeeritud`

## Mida saab juba täna demo või piloodi moodi näidata

Kõige usutavam MVP rada on:
1. login
2. kemikaalikirje avamine või loomine
3. SDS kirje loomine
4. PDF üleslaadimine
5. extraction draft
6. mini-SDS käsitsi täpsustamine
7. GPV preview
8. inventuuri kirje sidumine asukoha konteksti

## Järgmine kõige väärtuslikum lõik

Kui vaadata mõju vs töömaht, siis järgmised kõrge väärtusega sammud on:
- scanned PDF / OCR tugi SDS ingestile
- vähemalt üks backendist genereeritav ametlik dokument
- tugevam integration + E2E kate põhi happy-pathidele
- risk assessment päris approval lifecycle
