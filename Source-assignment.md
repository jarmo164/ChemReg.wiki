# Source assignment (lahteulesanne)

See leht defineerib, kuidas `KEMIKAALIHALDUS_ARENDUSDOKUMENTATSIOON.md` toimib ChemReg wiki lahteulesandena.

## Eesmark

- Hoida algdokument nouete peamise toeeallikana.
- Muuta wiki roll selgeks: wiki kirjeldab kontrollitud hetkeseisu ning eristab selle planeeritud target state'ist.
- Vahendada nouete kaardistus nii, et iga peamise teema juures on konkreetne wiki leht.

## Tooteulene tolgendusreegel

- Kui wiki vaide erineb algdokumendist, siis:
  - algdokument kirjeldab soovitud sihtseisu;
  - wiki kirjeldab "praegu olemas" tehnilist ja protsessilist seisu.
- Lahknevused markitakse wiki lehtedel eraldi plokkides "Praegu olemas" ja "Planeeritud / target state".

## Peatukkide kaardistus

| Alldokumendi peatukk | Fookus | Wiki kanooniline leht |
| --- | --- | --- |
| 1. Sissejuhatus ja toote eesmark | Toote kontekst, ulatus, peamised mojurid | `Home.md`, `MVP.md` |
| 2. Kasutajarollid ja paasuoigused (RBAC) | Rollid, vastutused, paasuoiguste loogika | `User-stories.md`, `API-and-auth-status.md` |
| 3. Funktsionaalsed moodulid (3.1-3.7) | SDS, kemikaalid, risk, margistamine, raportid | `Workflows.md`, `User-stories.md`, `MVP.md` |
| 4. Kasutajaliidese struktuur (IA/UX) | Navigatsioon ja vaadete ootusmudel | `Workflows.md`, `User-stories.md` |
| 5. Mittefunktsionaalsed nouded | Turvalisus, andmekaitse, joudlus, katteesaadavus | `Technical-overview.md`, `API-and-auth-status.md`, `Deployment.md` |
| 6. Tehniline arhitektuur | Arhitektuuri valikud ja stacki suund | `Technical-overview.md` |
| 7. Andmemudel | Domeeni entiteedid ja seosed | `Technical-overview.md`, `API-and-auth-status.md` |
| 8. API spetsifikatsioon | Endpoint'ide ootus, autentimine, lepingud | `API-and-auth-status.md` |
| 9. Kinnituste ja toovoogude loogika | Protsessireeglid, kinnitused, audit | `Workflows.md`, `User-stories.md` |
| 10. MVP arendusplaan | Faasid, prioriteedid, valmiduse ajastamine | `MVP.md` |
| 11. Testimis- ja kvaliteedikriteeriumid | Testistrateegia ja kriitilised testid | `Testing-status.md`, `Deployment.md` |
| 12. Glossaar | Terminid ja definitsioonid | `Technical-overview.md` (terminite viited) |

## Wiki kasutusreeglid selle kaardistuse alusel

- Iga wiki leht peab viitama, millise algdokumendi peatuki(te)ga see seotud on.
- Tehniliste vaidete puhul eelistada kontrollitavaid repoviiteid (nt `backend/build.gradle.kts`, `frontend/src`, `.github/workflows/deploy.yml`).
- Kui kaardistatud wiki leht puudub, tuleb see lisada enne vastava teema sisulist laiendamist.

## Seotud lehed

- `Home.md` - wiki navigeeriv avaleht ja staatuse koond.
- `Technical-overview.md` - arhitektuur ja tehniline ulatus.
- `Deployment.md` - deploy ning operatiivne toimitus.
- `Workflows.md` - arilised toovood ja valmidus.
- `MVP.md` - prioriteedid ning faasid.
- `User-stories.md` - kasutuslood ja aktsepteerimiskriteeriumid.
- `API-and-auth-status.md` - API ning autentimise tegelik seis (kui leht on loodud).
- `Testing-status.md` - testimise hetkeseis ja luhiaja plaan (kui leht on loodud).
