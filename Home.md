# ChemReg Wiki

ChemReg wiki koondab projekti tootevaate, tehnilise hetkeseisu ja demo jaoks olulised töövood.

## Navigeerimine

- [Esitlus 3](Esitlus-3.md) - 15 minuti vahe-esitluse jaoks kohandatud struktuur demo, tehnilise osa ja GitHubi projektihaldusega.
- [Esitlus 3 — räägitav skript](Esitlus-3-spoken-script.md) - peaaegu otse ette loetav versioon sama esitlusstruktuuri jaoks.
- [Esitlus 2](Esitlus-2.md) - varasem esitlusleht demo-järje ja põhisõnumitega.
- [Technical overview](Technical-overview.md) - arhitektuur, stack, moodulid ja süsteemi piirid.
- [Workflows](Workflows.md) - peamised päriselt töötavad kasutajavood ning järgmised sammud.
- [API and auth status](API-and-auth-status.md) - endpointide, authi ja ligipääsukihtide tegelik seis.
- [MVP](MVP.md) - mis on juba olemas, mis on MVP-latt ja mis on järgmine etapp.
- [Deployment](Deployment.md) - deploy protsess, keskkonnad ja operatiivsed märkused.
- [Server runbook](Server-runbook.md) - smoke-check, rollback ja runtime kontrollnimekiri.
- [Testing status](Testing-status.md) - testide hetkeseis ja kvaliteedivärava pilt.
- [Presentation video script](Presentation-video-script.md) - varasem 2-4 min esitlusskript.
- [User stories](User-stories.md) - kasutuslood aktsepteerimiskriteeriumidega.
- [Source assignment](Source-assignment.md) - lähteülesande ja nõuete taust.
- [Issue template](Issue-template.md) - soovitatud issue kuju tööde lahtikirjutamiseks.

## ChemReg lühikokkuvõte

ChemReg on kemikaaliohutuse ja vastavuse halduse veebirakendus, mille eesmärk on tuua SDS-id, kemikaaliregister, inventuur ja seotud operatiivsed töövood ühte süsteemi. Tänane `test` haru ei ole enam ainult karkass — seal on juba mitu kasutatavat MVP voogu live API peal.

## Mis on täna päriselt olemas

- login + access/refresh token sessioonimudel
- backend RBAC ja tenant-scoped ligipääs põhivoodudes
- chemical product CRUD koos downstream-metaandmetega
- SDS document list/detail/create/update
- SDS failide upload / preview / download
- SDS PDF assistive extraction tekstipõhiste PDF-ide jaoks
- mini-SDS editor extraction drafti ülevaatamiseks ja parandamiseks
- GPV A4 chemical card preview/generation frontendis
- site + hierarchical location CRUD
- inventory item CRUD ja live inventory register
- Docker Compose lokaalne jooksutamine
- GitHub Actions deploy pipeline `test` harule

## Mis ei ole veel pilot-ready

- risk assessment täielik approval lifecycle
- vähemalt üks backendist genereeritav ametlik PDF/report flow
- tugevam integration + E2E kate
- scanned PDF / OCR-only SDS ingest
- manifest/export reporting baasvoog

## Kiire soovitus demo või tutvustuse jaoks

Kui tahad kiiresti näidata, mida ChemReg juba teeb, siis parim rada on:
1. login
2. chemical register
3. SDS Management
4. SDS faili upload + extract
5. mini-SDS ülevaatus
6. GPV chemical card preview
7. inventory register

See rada näitab kõige paremini, et süsteem ei ole ainult UI karkass, vaid päris sisend-väljundiga tööriist.

## Peamised toeallikad repos

- `README.md`
- `.github/workflows/deploy.yml`
- `backend/src/main/java`
- `backend/src/main/resources/db/migration`
- `frontend/src`
- `docker-compose.yaml`
