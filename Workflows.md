# Workflows

See leht eristab, mis on praegu repo pohjal reaalselt kasutuses ja mis on planeeritud jargmisteks etappideks.

## Uhtne staatusemudel

- `olemas` - toovoog tootab tanases koodibaasis.
- `planeeritud` - toovoog ei ole veel valmis; lisatud on etapi marke.
- Etapi margendid planeeritud toovoogudele:
  - `MVP` - peab valmima esimeses tootavas versioonis.
  - `jargmine etapp` - lisandub parast MVP tuuma.
  - `visioon` - pikema perspektiivi siht.

## Praegu implementeeritud toovood

### CI/CD deploy workflow

**Staatus:** `olemas`

- Kaivitub `push` sundmusel harule `dev`.
- Teeb backendi buildi kasuga `./gradlew --no-daemon clean build -x test`.
- Teeb frontendi buildi kasukudega `npm install` ja `npm run build`.
- Loob deploy paketi, kopeerib selle SSH kaudu serverisse ja kaivitab serveris compose deploy sammud.

Allikas: `.github/workflows/deploy.yml`.

### Rakenduse kaivitus Docker Compose'iga

**Staatus:** `olemas`

- Teenused: `frontend`, `backend`, `db`.
- `backend` soltub `db` teenusest.
- `frontend` soltub `backend` teenusest.
- Keskkonnamuutujad maaravad pordid, andmebaasi kasutaja/parooli ja konteinerite nimed.

Allikas: `docker-compose.yaml`.

## Planeeritud toovood

### Riskihinnangu taielik toovoog

**Staatus:** `planeeritud` (`jargmine etapp`)

- Riskihinnangu loomine, labivaatus ja kinnitusring on tootesihis, kuid mitte praeguses koodibaasis valmis voog.

### SDS andmete automaatne tootlemine

**Staatus:** `planeeritud` (`visioon`)

- OCR/AI andmete eraldus, taustatootlusjarjekorrad ja taistekstiindekseerimine on planeeritud arengusuund.

### Mitmeastmeline kinnitusahel ja teavitused

**Staatus:** `planeeritud` (`jargmine etapp`)

- Mitme rolli kinnitusprotsess, sundmuspohised teavitused ja raportite automaatne lukustamine on planeeritud, mitte valmis.

## Markus tehnoloogiavaidete kohta

Selles repos ei ole hetkel eraldi implementeeritud S3, BullMQ ega OpenSearch tootmiskasutust. Kui need lisanduvad, tuleb see leht uuendada "Praegu implementeeritud toovood" sektsiooni.
