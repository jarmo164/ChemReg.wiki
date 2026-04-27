# Technical overview

See leht kirjeldab ChemReg süsteemi tänast tehnilist tervikpilti vastavalt `test` haru tegelikule seisule.

## Arhitektuur

```mermaid
flowchart LR
  FE[Frontend React]
  BE[Backend Spring Boot]
  DB[(PostgreSQL)]
  GHA[GitHub Actions]
  SRV[Deploy server]

  FE --> BE
  BE --> DB
  GHA --> SRV
```

## Stack ja versioonid

### Frontend

- React 19
- React Router 7
- MUI 7
- styled-components
- `react-scripts` build chain
- deploy workflow kasutab Node 20

### Backend

- Java 21
- Spring Boot 4.0.3
- Spring Security
- Spring Data JPA
- Flyway
- PostgreSQL driver
- Apache PDFBox 3 SDS PDF teksti eraldamiseks
- Springdoc OpenAPI / Swagger UI

### Andmebaas ja orkestreerimine

- PostgreSQL 17 compose keskkonnas
- teenused: `db`, `backend`, `frontend`
- backend kasutab `SPRING_DATASOURCE_*` keskkonnamuutujaid
- frontend build saab `REACT_APP_API_URL` build-argina

## Rakenduse põhimoodulid

### 1. Auth ja ligipääs

- login + refresh token flow on olemas
- backendis on RBAC rollid põhivoogudele
- security kiht lubab avalikult ainult auth endpointid ja Swaggeri
- frontend teeb API päringud keskse `apiClient` kihi kaudu

### 2. Chemical Register

- tenant-scoped chemical product CRUD
- register on mõeldud kemikaalide põhikaardi hoidmiseks
- sama andmestik toetab SDS, inventuuri ja GPV vaateid

### 3. SDS Management

See on praegu üks küpsemaid mooduleid süsteemis.

Olemas on:
- SDS document list/detail/create/update
- faili upload ühe SDS kirje külge
- faili preview ja download
- PDF tekstipõhine extraction draftiks
- mini-SDS editor, kus kasutaja saab extraction tulemuse üle kontrollida ja parandada

Töövoog:
1. kasutaja avab või loob SDS kirje
2. laeb üles originaalse SDS PDF-i
3. backend salvestab faili
4. extraction endpoint proovib PDF-ist teksti kätte saada
5. parser eeltäidab mini-SDS vormi nii palju kui võimalik
6. kasutaja kontrollib tulemuse üle ja salvestab lõpliku info

Oluline piir:
- toetatud on tekstipõhised PDF-id
- scanned/OCR-only failid ei ole praeguses MVP-s veel toetatud

### 4. GPV chemical card

- SDS vaatest saab genereerida A4 GPV kemikaalikaardi preview
- tegu on praegu frontend-side print/export vooga
- see ei ole veel backendist genereeritud ametlik dokument

### 5. Sites, locations ja inventory

- olemas on site CRUD
- olemas on hierarchical location CRUD
- olemas on inventory item CRUD
- olemas on live inventory register vaade

See annab juba praktilise tee: kemikaal -> SDS -> asukoht -> inventuuri kirje.

## API ja runtime pilt

- backend jookseb pordil 8080
- frontend jookseb pordil 3000
- compose keskkonnas räägib backend PostgreSQL-iga üle sisemise võrgu
- Swagger UI on saadaval `/swagger-ui/index.html`

## Deploy kuju

Praegune deploy workflow:
- trigger: `push` harule `test`
- backend: `./gradlew --no-daemon clean build`
- frontend: `npm ci`, `npm test -- --watchAll=false`, `npm run build`
- artefakt pakitakse kokku ja viiakse SSH kaudu serverisse
- serveris tehakse compose rebuild + recreate

Oluline caveat:
- backendi Docker image eeldab, et `build/libs/*.jar` on enne olemas
- see tähendab, et jar peab olema enne image buildi hostis või CI-s valmis builditud

## Piirid ja järgmine tehniline latt

Kõige olulisemad järgmised sammud:
- tugevam integration + E2E kate
- OCR/scanned PDF tugi SDS ingestile
- vähemalt üks backendist genereeritav ametlik PDF/report
- risk assessment mooduli päris approval lifecycle
