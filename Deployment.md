# Deployment

See leht kirjeldab praegu kasutuses olevat deploy protsessi vastavalt failile `.github/workflows/deploy.yml`.

## Millal deploy kaivitub

- Workflow nimi: `Build and Deploy`
- Trigger: `push`
- Haru: `dev`
- Runner: `ubuntu-latest`

## Vajalikud GitHub secretid

Deploy workflow kasutab vajalikke CI/CD secret'e, mida hallatakse ainult repository seadetes.
Avalikus dokumentatsioonis ei avaldata secretite taielikku nimekirja ega vaartuste formaate.

Serveri keskkonnaseaded hoitakse eraldi turvalises konfiguratsioonis.

## CI etapid enne serverisse deployd

1. Repo checkout.
2. JDK 21 seadistamine.
3. Backendi build (`./gradlew --no-daemon clean build -x test`).
4. Node 20 seadistamine.
5. Frontendi soltuvuste paigaldus (`npm install`).
6. Frontendi build (`npm run build`).
7. Turvalise deploy uhenduse ettevalmistus.
8. Keskkonnakonfiguratsiooni rakendamine.
9. Deploy artefakti koostamine.

## Serveris tehtavad sammud

1. Valmistatakse ette uus deploy versioon serveris.
2. Rakendatakse uuendatud artefaktid kontrollitud kaivitusvooga.
3. Taaskaivitatakse teenused, et uus versioon joustuks.
4. Tehakse jarelkontroll, et teenused oleksid toos.

## CI piirangud ja moju

- Backendi testid jaetakse deploy buildis vahele (`-x test`).
- Frontendi teste deploy workflow ei kaivita (`npm test` puudub).
- Seega on workflow peamine eesmark edukas build + juurutus, mitte taielik automaatne testivaliidatsioon.

## Operatiivne markus

Agressiivne keskkonna puhastus voib vahendada vana cache moju, kuid voib deploy aega pikendada.

Serveri jooksva seisundi, logide, backup/restore ja turvakontrolli detailid on koondatud eraldi runbooki, et deploy protsess ja operatiivne haldus oleksid lahutatud.

## Seotud lehed

- [Server runbook](Server-runbook.md)
- [Technical overview](Technical-overview.md)
- [API and auth status](API-and-auth-status.md)
- [Testing status](Testing-status.md)
- [Workflows](Workflows.md)
