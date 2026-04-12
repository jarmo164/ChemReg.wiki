# API and auth status

See leht koondab kontrollitud API ja autentimise hetkeseisu ning eristab selle planeeritud sihtseisust.

## Scope

Kaetud on ainult koodibaasis reaalselt olemasolev:
- backend REST kontrollerid
- auth teenuse kaivituv loogika
- frontendi tegelik integratsioonitase backendiga

## Backend endpointid (praegu olemas)

### Auth

- Autentimise endpoint on olemas (`/api/auth/*`).
- Sisend-väljund skeemid on dokumenteeritud koodis ja OpenAPI vaates.

### User

- Kasutajahaldus on osaliselt rakendatud (`/api/users` perekond).

### Chemical products

- Keemiatoodete moodulil on CRUD endpointid (`/api/chemical-products`).

## Auth tehniline seis

### Praegu olemas

- Paroolide hashimine/verify toimub `PasswordEncoder` (BCrypt) kaudu
- Login sisaldab baas-kaitseid (nt ebaonnestunud katsete piiramine)
- Inaktiivne kasutaja blokeeritakse loginis

### Praegu puudub

- API turbekiht vajab laiendamist, et katta autentimine ja autoriseerimine uhtselt kogu HTTP pinnal
- Sessiooni/tokeni haldus vajab yhtset rakendamist frontend-backend vahel
- Ligipaasupoliitikad endpointidel vajavad laiendamist

## Frontend ja API integratsiooni seis

### Praegu olemas

- Route-level kaitse kasutab localStorage-pohist `RequireAuth` kontrolli
- Login ekraan kasutab ajutist arenduslogikat

### Praegu puudub

- Reaalne login-kutse backendi `/api/auth/login`
- Uldine API klient (`fetch`/`axios`) backendiga suhtluseks
- Pidev sessiooni haldus backend response'i pohjal

## OpenAPI/Swagger

- OpenAPI dokumentatsioon on arenduskeskkonnas saadaval.
- Avaliku keskkonna dokumentatsiooni avaldamine toimub vastavalt juurdepaaasu poliitikale.

## Planeeritud / target state

- Rakendada API servas yhtlane HTTP turve (auth + authorization)
- Lisada token/session valjastus loginisse ning frontendi vastav tarbimine
- Laiendada endpointide katvus andmemudeli ulatusse (SDS, riskihinnang, inventuur, kinnitused, raportid)

## Allikad

- `backend/src/main/java/com/chemreg/chemreg/auth/controller/AuthController.java`
- `backend/src/main/java/com/chemreg/chemreg/auth/service/AuthService.java`
- `backend/src/main/java/com/chemreg/chemreg/user/controller/UserController.java`
- `backend/src/main/java/com/chemreg/chemreg/chemical/controller/ChemicalProductController.java`
- `backend/src/main/resources/application-local.yaml`
- `frontend/src/pages/Login.tsx`
- `frontend/src/auth/RequireAuth.tsx`
