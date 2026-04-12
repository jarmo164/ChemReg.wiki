# Testing status

See leht kirjeldab testimise hetkeseisu ja koige vahemat soovituslikku jargmist sammu.

## Praegu olemas

### Backend

- `build.gradle.kts` sisaldab testisoltuvusi (`spring-boot-starter-test`, JUnit platform launcher)
- `backend/src/test` all ei ole hetkel teste
- Varasem baas-test (`ChemRegApplicationTests.java`) on reposeisus kustutatud

### Frontend

- Olemas on vaikimisi CRA testifail `frontend/src/App.test.js`
- Test eeldab teksti `learn react`, mida rakenduses ei kasutata, seega test ei peegelda tegelikku UI kaitumist
- `frontend/src/setupTests.js` on olemas

## CI/CD testi kaivitus (deploy workflow)

- Backend build kaivitatakse käsuga `./gradlew --no-daemon clean build -x test`
- Frontendis kaivitatakse `npm install` ja `npm run build`
- Deploy workflow ei sisalda `npm test` sammu

Jareldus: deploy pipeline valideerib peamiselt build + package + deploy terviklikkust, mitte automaatsete testide laipaasu.

## Riskid

- API regressioonid voivad sattuda deploysse ilma automaattestide varajase avastamiseta
- Frontendi route/auth muudatused voivad rikkuda vooge ilma CI alarmita
- Andmemudeli lai ulatus (Flyway migratsioonid) ei ole kaetud integraatsioonitestidega

## Minimaalne lahiaja testibaas (soovitus)

1. Backend smoke testid:
   - `POST /api/auth/login` (edu + vale parool + lockout)
   - `POST /api/users` (happy path + valideerimine)
   - `GET /api/chemical-products` (basic list)
2. Frontend:
   - asendada `App.test.js` tegelike route/auth smoke testidega (`/login`, kaitstud route redirect)
3. CI:
   - lisada eraldi test-workflow (voi deploy eelne job), mis kaivitab:
     - backend: `./gradlew test`
     - frontend: `npm test -- --watch=false`

## Planeeritud / target state

- PR tasemel automaattestid enne deployd
- Kriitiliste arivoogude integraatsioonitestid (auth, user, chemical products)
- E2E smoke testid peamiste kasutajavoogudele

## Allikad

- `backend/build.gradle.kts`
- `backend/src/test`
- `.github/workflows/deploy.yml`
- `frontend/src/App.test.js`
- `frontend/src/setupTests.js`
