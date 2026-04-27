# API and auth status

See leht koondab ChemRegi API ja autentimise tegeliku hetkeseisu vastavalt `test` haru koodile.

## Scope

Kaetud on ainult see, mis on koodibaasis päriselt olemas:
- backend REST kontrollerid
- security ja CORS konfiguratsioon
- frontendi tegelik API integratsioon

## Backend endpointide pilt

### Auth

Olemas on:
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`

### Users

Olemas on kasutajate endpointide baasrada:
- `POST /api/users/register`
- lisaks kaitstud kasutajahaldus endpointid vastavalt backend kontrolleritele

### Chemical products

Olemas on CRUD perekond:
- `GET/POST/PUT/DELETE /api/chemical-products`

### SDS

Olemas on:
- `GET/POST/PUT /api/sds-documents`
- `POST /api/sds-documents/{id}/files`
- `POST /api/sds-documents/{documentId}/files/{fileId}/extract`
- `GET /api/sds-documents/{documentId}/files/{fileId}/preview`
- `GET /api/sds-documents/{documentId}/files/{fileId}/download`

### Sites, locations, inventory

Olemas on:
- `GET/POST/PUT /api/sites`
- `GET/POST/PUT /api/sites/{siteId}/locations`
- `GET/POST/PUT/DELETE /api/inventory-items`

## Security seis

### Praegu olemas

- Spring Security resource server on aktiivne
- Swagger ja auth entrypointid on avalikult lubatud
- muu API eeldab autentimist
- kasutusel on JWT-põhine auth kiht
- CORS on lubatud lokaalsele arendusele, sisevõrgu aadressidele ja `https://chemreg.zapto.org`

### Rollid ja ligipääs

MVP rollireeglid on tsentraliseeritud backendis. Olulised tööreeglid:
- read-õigused on laiemad kui manage-õigused
- SDS authoring flow on lubatud ka `USER` rollile
- see tähendab, et SDS create/update/upload/extract voog ei ole ainult admini või EHS rolli taga

## Frontendi integratsiooni seis

### Praegu olemas

- keskne `apiClient` kasutab `fetch` põhist wrapperit
- access token lisatakse Authorization päisesse
- refresh tokeni olemasolul tehakse enne või pärast 401 vastust tokeni uuenduskatse
- `credentials: include` on kasutusel
- API base URL tuleb `REACT_APP_API_URL` muutujast või fallbackib sama hosti `:8080` peale

### Mida see tähendab praktikas

- lokaalses keskkonnas saab frontend rääkida otse backendiga
- serveris peab reverse proxy või domeeni konfiguratsioon suunama `/api` liikluse backendile
- kui frontend töötab, aga `/api/...` annab `502`, siis probleem on enamasti proxy/upstream tasemel, mitte React buildis

## Swagger / OpenAPI

- Swagger UI on saadaval `/swagger-ui/index.html`
- API docs on saadaval `/v3/api-docs`

## Piirid ja järgmine latt

- scanned/OCR-only SDS extraction ei ole veel valmis
- auth flow on tugevam kui varases versioonis, aga vajab endiselt rohkem integration/E2E katet
- rolli- ja tenant-piiride sügavam testkate on järgmine mõistlik kvaliteedisamm
