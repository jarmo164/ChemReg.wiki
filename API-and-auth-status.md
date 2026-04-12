# API and auth status

See leht koondab kontrollitud API ja autentimise hetkeseisu ning eristab selle planeeritud sihtseisust.

## Scope

Kaetud on ainult koodibaasis reaalselt olemasolev:
- backend REST kontrollerid
- auth teenuse kaivituv loogika
- frontendi tegelik integratsioonitase backendiga

## Backend endpointid (praegu olemas)

### Auth

- `POST /api/auth/login`
- Request: `tenantId`, `email`, `password`
- Response: `authenticated`, `message`, `loggedInAt`, `user`

### User

- `POST /api/users`
- Loob uue kasutaja

### Chemical products

- `GET /api/chemical-products`
- `GET /api/chemical-products/{id}`
- `POST /api/chemical-products`
- `PUT /api/chemical-products/{id}`
- `DELETE /api/chemical-products/{id}`

## Auth tehniline seis

### Praegu olemas

- Paroolide hashimine/verify toimub `PasswordEncoder` (BCrypt) kaudu
- Loginis on account lockout:
  - max `5` ebaonnestunud katset
  - lock kestus `15` minutit
- Inaktiivne kasutaja blokeeritakse loginis

### Praegu puudub

- Spring Security HTTP kaitsekiht (`SecurityFilterChain` vms)
- Tokeni valjastus (JWT/access token) login vastuses
- Endpointide rollipohine ligipaasu kontroll API servas

## Frontend ja API integratsiooni seis

### Praegu olemas

- Route-level kaitse kasutab localStorage-pohist `RequireAuth` kontrolli
- Login ekraan salvestab demo-tokeni kujul `demo:<email>`

### Praegu puudub

- Reaalne login-kutse backendi `/api/auth/login`
- Uldine API klient (`fetch`/`axios`) backendiga suhtluseks
- Pidev sessiooni haldus backend response'i pohjal

## OpenAPI/Swagger

- Swagger UI: `/swagger-ui.html`
- Swagger UI (valisvork): `https://chemreg.zapto.org/swagger-ui.html`
- OpenAPI JSON: `/v3/api-docs`

Lokaalsed teed on konfigureeritud `application-local.yaml` failis; valisvorgu URL on kasutatav internetist.

## Planeeritud / target state

- Rakendada API servas HTTP turve (auth + authorization)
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
