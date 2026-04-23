# ChemReg Wiki

ChemReg wiki koondab projekti tehnilise hetkeseisu, tooteprioriteedid ja töövood.

## Navigeerimine

- [Source assignment](Source-assignment.md) - algdokument kui lahteulesanne ja nouete kaardistus.
- [Technical overview](Technical-overview.md) - arhitektuur, stack ja implementatsiooni piirid.
- [Deployment](Deployment.md) - deploy protsess, secretid ja operatiivsed markused.
- [Server runbook](Server-runbook.md) - serveri runtime seis, logid, backup ja turvakontroll.
- [API and auth status](API-and-auth-status.md) - endpointid, autentimise tegelik seis ja piirangud.
- [Testing status](Testing-status.md) - testide hetkeseis, CI katvus ja lahiaja testibaas.
- [Workflows](Workflows.md) - reaalselt toimivad ja planeeritud toovood.
- [Issue template](Issue-template.md) - soovitatud GitHub issue kuju, et Koodikratt saaks töö kiiresti ja selgelt ette võtta.
- [MVP](MVP.md) - prioriteedid faaside loikes.
- [Presentation video script](Presentation-video-script.md) - 2-4 min esitlusskript koos demo-jarguga.
- [User stories](User-stories.md) - kasutuslood aktsepteerimiskriteeriumidega.

## Projekti hetkeseis

### Praegu olemas

- Frontend: React 19 + MUI 7 (`frontend/package.json`).
- Backend: Java 21 + Spring Boot 4.0.3 + Flyway (`backend/build.gradle.kts`).
- Andmebaas: PostgreSQL Docker Compose koosseisus (`docker-compose.yaml`).
- CI/CD: deploy workflow `push` peale harusse `dev` (`.github/workflows/deploy.yml`).

### Planeeritud / target state

- Sugavam API-integratsioon frontendis (auth on uhendatud, kuid sessiooni/tokeni terviklahendus vajab laiendamist).
- Laiem ariloogika katvus riskihinnangu ja SDS automaattootluse voogudes.
- Eraldi test-workflow'd, mis kaivitavad automaattestid enne deployd.

## Testide ja kvaliteedi markus

- Deploy pipeline jatab backendi testid vahele (`-x test`).
- Frontendis builditakse, kuid deploy workflow ei kaivita `npm test`.
- Tulemus: praegune pipeline valideerib peamiselt build + juurutus terviklikkust.

## Peamised toeallikad repos

- `.github/workflows/deploy.yml`
- `backend/build.gradle.kts`
- `backend/src/main/resources/db/migration`
- `frontend/src`
- `docker-compose.yaml`
