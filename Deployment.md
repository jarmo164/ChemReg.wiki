# Deployment

See leht kirjeldab praegu kasutuses olevat deploy protsessi vastavalt failile `.github/workflows/deploy.yml`.

## Millal deploy kaivitub

- Workflow nimi: `Build and Deploy`
- Trigger: `push`
- Haru: `dev`
- Runner: `ubuntu-latest`

## Vajalikud GitHub secretid

Deploy workflow eeldab jargmisi vaartusi:

- `SSH_USER`
- `SSH_PRIVATE_KEY`
- `SERVER_IP`
- `ENV_FILE`

Lisaks kasutab workflow serveris deploy kataloogi `~/chemreg`.

## CI etapid enne serverisse deployd

1. Repo checkout.
2. JDK 21 seadistamine.
3. Backendi build (`./gradlew --no-daemon clean build -x test`).
4. Node 20 seadistamine.
5. Frontendi soltuvuste paigaldus (`npm install`).
6. Frontendi build (`npm run build`).
7. SSH votme seadistus ja uhenduse kontroll.
8. `.env` faili loomine secretist `ENV_FILE`.
9. `deployment.tar.gz` loomine (`backend`, `frontend`, `docker-compose.yaml`, `.env`).

## Serveris tehtavad sammud

1. Loob (vajadusel) deploy kausta `~/chemreg`.
2. Toob ule uue `deployment.tar.gz`.
3. Peatab olemasolevad konteinerid (`docker compose down` voi `docker-compose down`).
4. Eemaldab vanad `backend` ja `frontend` kaustad.
5. Puhastab Docker cache (`docker builder prune -af`, `docker system prune -af`).
6. Pakib uue arhiivi lahti.
7. Buildib `frontend` ja `backend` pildid `--no-cache` valikuga.
8. Kaivitab teenused `up -d --force-recreate`.

## CI piirangud ja moju

- Backendi testid jaetakse deploy buildis vahele (`-x test`).
- Frontendi teste deploy workflow ei kaivita (`npm test` puudub).
- Seega on workflow peamine eesmark edukas build + juurutus, mitte taielik automaatne testivaliidatsioon.

## Operatiivne markus

Agressiivne Docker puhastus vahendab vanade cache'de pohjustatud ebastabiilsust, kuid voib deploy aega pikendada.

Serveri jooksva seisundi, logide, backup/restore ja turvakontrolli detailid on koondatud eraldi runbooki, et deploy protsess ja operatiivne haldus oleksid lahutatud.

## Seotud lehed

- [Server runbook](Server-runbook.md)
- [Technical overview](Technical-overview.md)
- [API and auth status](API-and-auth-status.md)
- [Testing status](Testing-status.md)
- [Workflows](Workflows.md)
