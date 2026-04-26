# Deployment

## CI gate expectation
Deploy peaks jooksma alles pärast:
- backend build + vajalikud testid
- frontend testid
- frontend production build

## Current delivery shape
GitHub Actions workflow pakib backendi + frontendi ja deployb need SSH kaudu target hosti.

## Backend image caveat
Praegune backendi Docker image kopeerib sisse hostis eelnevalt builditud jar'i (`build/libs/*.jar`).
See tähendab, et enne `docker compose up --build` või deploy image buildi peab backendis olema tehtud:

```bash
cd backend
./gradlew bootJar
```

See on ajutine praktiline lahendus, et deploy ei sõltuks iga kord container-buildi sees Gradle võrgujooksust.

## Required environment/secrets
- database credentials
- JWT issuer/secret/expiry settings
- frontend API base URL
- SSH deploy credentials

## Clean-environment rehearsal
Before calling ChemReg ready, rehearse on a clean environment:
1. fresh database
2. run migrations
3. run backend/frontend build
4. build backend jar before compose/image build
5. log in with seeded or created user
6. verify SDS upload -> extract -> review happy path
