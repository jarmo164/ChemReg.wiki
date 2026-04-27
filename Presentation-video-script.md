# ChemReg presentation video script (2-4 min)

Siin on värskendatud esitlusskript, mis peegeldab tänast tegelikku `test` haru seisu.

## Põhiskript: 2-3 min

### 0:00-0:20 — Sissejuhatus

Räägi:
"ChemReg aitab organisatsioonidel hallata kemikaaliohutuse infot ühes süsteemis, et SDS-id, kemikaaliregister, inventuur ja ohutusvaated ei oleks enam eri failides laiali. Eesmärk ei ole lihtsalt uus tarkvara, vaid selgem ja usaldusväärsem töövoog."

Näita:
- login või avaleht
- peamist navigeerimist

### 0:20-0:45 — Probleem ja väärtus

Räägi:
"Paljudes organisatsioonides on kemikaalidega seotud info killustatud tabelitesse, meilidesse ja PDF-idesse. See teeb igapäevase töö aeglasemaks ja vastutuse hägusamaks. ChemReg koondab need andmed ühte kohta, et oluline info oleks leitav, jälgitav ja päriselt kasutatav."

Näita:
- Dashboard
- menüü mooduleid: Chemical Register, SDS Management, Inventory

### 0:45-1:35 — SDS Management kui keskne demo

Räägi:
"Täna on üks tugevamaid vooge SDS Management. Kasutaja saab luua SDS kirje, laadida üles originaalse tarnija PDF-i, lasta süsteemil tekstipõhisest failist vajalik info välja võtta ning seejärel kontrollida ja parandada mini-SDS vormi. See tähendab, et süsteem aitab sisestust kiirendada, aga jätab lõpliku kontrolli inimesele."

Näita:
- SDS list
- SDS detail / dialoog
- faili upload
- extraction tulemus
- mini-SDS väljad

### 1:35-1:55 — Seos teiste moodulitega

Räägi:
"Sama andmevoog ei jää ainult SDS vaatesse. Kemikaalikaardid, inventuur ja GPV preview toetuvad samale põhiloogikale. Nii liigub info ühest kohast edasi kasutatavasse ohutusvaatesse, mitte ei jää lihtsalt failihoidlasse kinni."

Näita:
- chemical register
- GPV chemical card preview
- inventory register

### 1:55-2:20 — Tehniline pilt

Räägi:
"Tehniliselt on lahendus hoitud sihilikult lihtsa ja hooldatavana: React frontend, Spring Boot backend ja PostgreSQL. Lokaalne jooks käib Docker Compose'iga ning deploy toimub GitHub Actionsi kaudu `test` harule."

Näita:
- `docker-compose.yaml`
- `.github/workflows/deploy.yml`
- Swagger UI

### 2:20-2:45 — Ausus ja järgmised sammud

Räägi:
"Oluline on ka ausus. Tekstipõhiste PDF-ide extraction töötab juba täna, kuid scanned/OCR-only failid on järgmine samm. Samuti vajab süsteem veel tugevamat integration- ja E2E testikatet ning risk assessment moodul ootab oma täielikku approval lifecycle'i."

Näita:
- wiki lehed `Workflows`, `MVP`, `API-and-auth-status`

## Kiire kontrollnimekiri enne demo salvestust

- backend ja frontend peavad üleval olema
- logi sisse toimiva kasutajaga
- hoia valmis vähemalt üks SDS PDF demo jaoks
- ava enne esitlust tabs: SDS Management, GPV preview, Inventory, Swagger
- kui tahad lühemat versiooni, keskendu SDS flow + GPV preview + üks lause inventuuri kohta
