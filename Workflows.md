# Workflows

See leht kirjeldab ChemRegi peamisi päriselt töötavaid töövooge ning eristab need järgmistest arenduslõikudest.

## Staatusemudel

- `olemas` - voog on tänases koodibaasis reaalselt kasutatav
- `osaliselt olemas` - voog töötab, aga piirid või järgmine kiht on veel puudu
- `planeeritud` - voog ei ole veel valmis

## Praegu töötavad põhivood

### Login ja sessiooni taastamine

**Staatus:** `olemas`

- kasutaja logib sisse backend auth endpointi kaudu
- access/refresh token mudel on kasutuses
- frontend teeb enne päringuid vajadusel token refreshi
- autentimata või aegunud sessioon suunatakse uuesti login flow'sse

### Chemical Register

**Staatus:** `olemas`

- kemikaalitooteid saab luua, vaadata ja muuta
- register on süsteemi põhikirjete kiht, millele teised moodulid toetuvad

### SDS Management

**Staatus:** `olemas`

See on tänase demo kõige tugevam voog.

Voog sisaldab:
- SDS dokumendi loomine ja muutmine
- olemasoleva SDS kirje avamine detailvaates
- SDS faili üleslaadimine
- SDS faili preview ja download
- PDF extraction drafti käivitamine
- mini-SDS käsitsi ülevaatus ja parandamine

Tüüpiline kasutus:
1. loo SDS kirje
2. lae üles tarnija SDS PDF
3. käivita extraction
4. kontrolli eeltäidetud väljad üle
5. paranda vajadusel käsitsi
6. salvesta kasutatav mini-SDS

Miks see on tähtis:
- originaaldokument jääb süsteemi alles
- kasutaja ei pea kõike nullist ümber toksima
- süsteem aitab, aga ei teeskle, et extraction on eksimatu

### GPV chemical card preview

**Staatus:** `olemas`

- mini-SDS andmetest saab genereerida A4 GPV kaardi preview
- see aitab näidata, kuidas SDS andmed liiguvad kasutatavasse ohutusvaatesse
- praegu on see frontend-side print/export flow

### Sites, locations ja inventory

**Staatus:** `olemas`

- site CRUD
- hierarchical location CRUD
- inventory item CRUD
- inventory register vaade

See tähendab, et süsteem katab juba mitte ainult dokumendihoidla, vaid ka reaalse kasutuskoha ja varuinfo telje.

### Docker Compose lokaalne runtime

**Staatus:** `olemas`

- frontend, backend ja db tõusevad compose kaudu üles
- sobib demo, lokaalse arenduse ja smoke-check jaoks

### GitHub Actions deploy workflow

**Staatus:** `olemas`

- käivitub `push` peale harule `test`
- buildib backendi ja frontendi
- jooksutab frontend testid
- kontrollib, et backend jar päriselt olemas oleks
- kopeerib paketi serverisse ja teeb compose deploy

## Osaliselt olemas või järgmine latt

### SDS extraction scanned PDF-idele

**Staatus:** `osaliselt olemas`

- tekstipõhised PDF-id on toetatud
- OCR-only või scanned PDF-id ei ole veel MVP-s valmis

### Risk assessment workflow

**Staatus:** `planeeritud`

- risk assessment mooduli UI suund on olemas
- täielik loomine, läbivaatus, approval lifecycle ja ärireeglid ei ole veel valmis

### Ametlikud dokumendid ja raportid backendist

**Staatus:** `planeeritud`

- GPV preview on olemas
- kuid backendist genereeritav ametlik PDF/report flow on veel järgmine samm

### Testikate

**Staatus:** `osaliselt olemas`

- olemas on backend unit/integration suunalised testid valitud kohtades
- olemas on frontend testisamm CI-s
- puudu on tugevam happy-path integration + E2E kate
