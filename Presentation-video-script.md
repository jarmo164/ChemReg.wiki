# ChemReg presentation video script (2-3 min)

Siin on kohene, ette loetav skript. Vorming on ajastatud plokkides: mida raagid ja mida samal ajal ekraanil naitad.

## Pohiotsing: 2-3 min

### 0:00-0:20 - Sissejuhatus

Raagi:
"ChemReg on kemikaaliohutuse ja vastavuse halduse rakendus. Selle eesmarg on tuua kemikaaliinfo, SDS haldus ja riskihinnangud uhte keskkonda, et meeskond saaks teha kiiremaid ja kindlamaid otsuseid."

Naita:
- Rakenduse avaleht voi login vaade.
- Luhike peatus projekti nimel ja peamisel navigeerimisel.

### 0:20-0:45 - Probleem ja vaartus

Raagi:
"Tanases toos on andmed tihti killustatud: failid, tabelid, meilivahetus. ChemReg aitab selle killustatuse asendada uhtse vooga, kus kriitiline info on leitav ja auditeeritav."

Naita:
- Dashboard vaade.
- Korgtaseme moodulid menyy peal: Dashboard, Chemical Register, SDS Management, Risk Assessments.

### 0:45-1:25 - Hetkeseisu demo (mis on tana reaalselt olemas)

Raagi:
"Praegu on olemas frontendi route-karkass koos kaitstud vaadetega, dashboard ning peamiste moodulite UX alus. Backendis on olemas autentimise, kasutajahaldduse ja keemiatoodete CRUD endpointid."

Naita:
- Login -> Dashboard liikumine.
- Liigu lehtedele `Chemical Register`, `SDS Management`, `Risk Assessments`.
- Naidata backend API olemasolu Swaggeris: `/swagger-ui.html`.

### 1:25-1:55 - Tehniline ausus (mis on pooleli)

Raagi:
"Oluline aus markus: frontend login kasutab veel arendusreziimi demo-tokenit ega kutsu veel reaalset `/api/auth/login` endpointi. Samuti on testikate veel minimaalne ja deploy pipeline keskendub buildile ning juurutusele."

Naita:
- Login lehel luhike viide arendusvoole.
- Wiki lehed: `API-and-auth-status` ja `Testing-status`.

### 1:55-2:20 - Arhitektuur ja kaivitus

Raagi:
"Arhitektuur on klassikaline 3-kihiline setup: React frontend, Spring Boot backend, PostgreSQL andmebaas. Koik teenused kaivad Docker Compose'iga ning CI/CD deploy toimub GitHub Actionsi kaudu harule `dev`."

Naita:
- `docker-compose.yaml` kiire avamine.
- `.github/workflows/deploy.yml` trigger `push` harule `dev`.

### 2:20-2:45 - Jargmised sammud ja lopp

Raagi:
"Jargmised konkreetsed sammud on frontendi ja backendi auth-integreerimine, test-workflow lisamine enne deployd ning MVP tuumavoogude samm-sammuline valmimine. Eesmarg on liikuda kiiresti, aga tehniliselt ausalt."

Naita:
- README wiki navigeerimise plokk.
- Wiki lehed `Workflows` ja `MVP`.

## Valikuline pikendus (+30-60 s)

### 2:45-3:30 - Tehniline lisaplokk

Raagi:
"Kui vaadata pikemat plaani, siis fookus on kolmel liinil: esiteks autentimise uhtlustamine kogu API pinnal, teiseks testiautomaatika tostmine PR tasemele, ja kolmandaks SDS/riski voogude toomine placeholder-staatusest reaalseks tooprotsessiks."

Naita:
- `API-and-auth-status` lehe planeeritud jaotised.
- `Testing-status` minimaalse testibaasi soovitused.
- `MVP` prioriteetide maatriks.

## Esitluse kontrollnimekiri

- Ava eelnevalt jooksma frontend ja backend voi valmis demoekraanid.
- Hoia Swagger tab avatuna kiireks API toenduseks.
- Rauta koik "pooleli" punktid ausalt valja (auth integratsioon, testikate, MVP vood).
- Loppeta alati konkreetsete jargmiste sammudega.
