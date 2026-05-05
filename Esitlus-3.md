# Esitlus 3

See esitlusversioon on tehtud spetsiaalselt 15 minuti vahe-esitluse formaadi jaoks.

## Soovitatud ajajaotus

1. **1 min — projekti idee**
2. **2 min — live demo**
3. **3 min — tehniline ülevaade**
4. **5 min — tehniliselt kõige keerulisem funktsionaalsus**
5. **3 min — projektihaldus GitHubis**
6. **~1 min puhver küsimusteks või üleminekuteks**

---

## 1. Projekti idee — 1 min

### Ühe lausega

ChemReg aitab tuua kemikaaliohutuse info Excelitest, meilidest ja PDF-idest ühte süsteemi, kus kemikaaliregister, SDS-id, inventuur ja ohutusvaated töötavad ühe tervikuna.

### Mida öelda

- Paljudes ettevõtetes on kemikaalide info killustatud.
- See teeb ohutuse, vastutuse ja auditeerimise keeruliseks.
- ChemRegi eesmärk on teha sellest üks jälgitav töövoog, mitte lihtsalt failide kogum.

### Mida ekraanil näidata

- login või avaleht
- peamised moodulid menüüs: Chemical Register, SDS Management, Inventory, Risk Assessments

---

## 2. Live demo — 2 min

**See osa võiks päriselt live olla.**

### Soovitatud demo-järg

1. logi sisse
2. ava **Chemical Register**
3. liigu **SDS Managementi**
4. ava olemasolev SDS või loo uus
5. näita faili upload / preview / extraction voogu
6. näita mini-SDS eeltäitmist
7. näita **GPV chemical card preview**
8. ava lõpus korraks **Inventory Register**

### Miks just see rada

See rada tõestab kõige kiiremini, et:
- süsteem töötab päriselt
- backend ja frontend on ühendatud
- andmed liiguvad dokumendist struktureeritud kujule
- väljund ei jää ainult failihoidlaks

### Demo varuplaan

Kui extraction demo ajal venib, näita:
- juba üles laaditud SDS kirjet
- preview / download
- mini-SDS täidetud andmeid
- GPV preview'd

---

## 3. Tehniline ülevaade — 3 min

### Arhitektuur

ChemReg on klassikaline 3-kihiline veebirakendus:
- **Frontend:** React
- **Backend:** Spring Boot
- **Andmebaas:** PostgreSQL

### Stack

**Frontend**
- React 19
- React Router 7
- MUI 7
- styled-components

**Backend**
- Java 21
- Spring Boot 4.0.3
- Spring Security
- Spring Data JPA
- Flyway
- PDFBox

**Infra / runtime**
- Docker Compose
- GitHub Actions deploy

### Andmebaasi loogika

Olulised domeenisuunad, mida tasub välja tuua:
- users / auth
- chemical products
- sds documents + files
- sites + locations
- inventory items
- refresh tokens

Kui tahad skeemi näidata, ava migratsioonide loetelu või ERD/diagramm, kui see teil olemas on.

### Andmebaasimudelid, mida esitluses kirjeldada

Ära jää lihtsalt tabelite nimede ette lugemisse kinni. Parem on seletada mudelid äriloogika järgi:

#### 1. `users` ja `refresh_tokens`
- `users` hoiab kasutajakontosid, rolle ja ligipääsu alust
- `refresh_tokens` toetab sessiooni taastamist ja pikemat sisselogitud olekut
- need kaks mudelit katavad authi ja turvalise sessioonihalduse baasi

#### 2. `chemical_products`
- see on keskne kemikaalikaardi mudel
- siia koondub kemikaali põhikirjeldus ja metadata
- teised moodulid, nagu SDS ja inventuur, toetuvad sellele kirjele

#### 3. `sds_documents` ja nendega seotud failid
- SDS dokument ei ole ainult tekstivorm, vaid seotud ka päris originaalfailiga
- mudel eristab dokumenti ennast ja selle küljes olevat faili
- see võimaldab hoida alles originaalse PDF-i ning samal ajal salvestada struktureeritud mini-SDS andmeid

#### 4. `sites`, `locations`, `inventory_items`
- `sites` kirjeldavad suuremat üksust või objekti
- `locations` loovad hierarhia nende sees
- `inventory_items` seovad konkreetse kemikaali reaalse asukoha, koguse ja olekuga
- see on oluline, sest süsteem ei halda ainult dokumente, vaid päris füüsilist kasutuskonteksti

#### 5. Miks see mudel on mõistlik
- auth on eraldatud oma loogikasse
- kemikaal on keskne tuumobjekt
- SDS on seotud nii failihalduse kui struktureeritud andmetega
- inventuur lisab füüsilise maailma mõõtme

### Voodiagrammi mõte

Kõige parem tegevusvoog esitlusel on:

**SDS PDF -> backend extraction -> mini-SDS -> GPV preview -> inventory context**

See näitab hästi, kuidas üks sisend liigub läbi mitme mooduli.

### Testid, mida esitluses kirjeldada

Kui mentor küsib, kuidas kvaliteeti kontrollite, räägi testimisest kihtide kaupa:

#### 1. Backend testid
- backendis on olemas unit ja valitud integration-suunalised testid
- kaetud on vähemalt kasutajate, chemical producti ja SDS tenant-scope loogika
- olemas on ka sihitud test SDS PDF extraction parseri jaoks

#### 2. Frontend testid
- olemas on session handlingu ja API refresh flow testid
- lisaks kontrollime, et frontend production build läheks läbi

#### 3. Kuidas me teste käivitame
- backendis käivad testid Gradle kaudu
- frontendis käivad testid npm test kaudu
- lokaalselt ja CI-s kontrollime vähemalt buildi ning võtmevoogude testid

#### 4. Aus hetkeseis
- testikate ei ole veel täielik
- E2E suite puudub
- SDS upload -> extract -> review happy path vajab veel tugevamat automaattestimist
- inventory ja risk workflow testikate on järgmine laienduskoht

See on hea koht rõhutada, et te ei väida testimise kohta rohkem, kui päriselt olemas on.

---

## 4. Tehniliselt kõige keerulisem funktsionaalsus — 5 min

Soovitus: tee põhirõhk **SDS Management + PDF extraction** vool.

See on praegu kõige sisulisem koht, kus on korraga:
- failihaldus
- backend töötlus
- andmete mapping
- kasutaja ülevaatus/parandus
- edasi liikumine järgmisse ohutusvaatesse

### Kuidas seda seletada

#### 1. Sisend
Kasutaja laeb üles tarnija originaalse SDS PDF-i.

#### 2. Säilitamine
Backend salvestab originaalfaili, et seda saaks hiljem preview või download kaudu uuesti kasutada.

#### 3. Extraction
Kui PDF on tekstipõhine, proovib backend sealt olulise info välja võtta ja vormistada draftiks.

#### 4. Eeltäitmine
Frontend kasutab extraction tulemust mini-SDS vormi eeltäitmiseks.

#### 5. Inimese kontroll
Kasutaja kontrollib tulemuse üle, parandab vajadusel ja salvestab lõpliku variandi.

#### 6. Edasine kasutus
Sama info saab minna edasi GPV chemical card preview’sse ja toetada hiljem ka inventuuri või muid ohutusvaateid.

### Miks see on keeruline

- PDF-id ei ole struktuurilt ühesugused
- extraction ei tohi teeskleda 100% täpsust
- süsteem peab hoidma alles originaaldokumendi
- UI peab toetama nii automaatset abi kui käsitsi parandamist

### Aus piirang

Praegu töötab extraction **tekstipõhiste PDF-idega**.
Scanned/OCR-only failid ei ole veel sama vooga valmis.

### Kui tahad 2-3 keerulisemat asja näidata

Lisaks SDS voole võid lühidalt võtta juurde:

#### A. Auth + refresh token flow
- login
- access/refresh tokenid
- 401 korral taastumine
- kaitstud API päringud

#### B. Inventory + location hierarchy
- saidid
- asukohad
- inventuuri kirjed
- seos kemikaali ja reaalse kasutuskoha vahel

---

## 5. Projektihaldus GitHubis — 3 min

Mentorid vaatavad siin eriti seda, kas töökorraldus on päriselt olemas.

### Mida näidata

#### 1. Branching ja PR-d
Näita, et töö käib branchide ja PR-de kaudu, mitte ainult ühe suure otsepushina.

Head näited repo ajaloost:
- `Merge pull request #45 from jarmo164/feature/sds-form`
- `Merge pull request #41 from jarmo164/feature/chemreg-logo`
- `Merge pull request #40 from jarmo164/feature/jwt-auth-functionality`

Näita ka branchide struktuuri:
- `main`
- `test`
- feature branchid, nt `feature/42-create-sds-form`

#### 2. Ülesannete nimekiri / backlog
Näita, et backlog ei ole tühi jutt, vaid prioriseeritud töö:
- `backlog.md`
- `issues.md`
- GitHub issue’d / PR-id, kui need on avalikult korras

Rõhuta, et backlog on jagatud prioriteetideks nagu P0 / P1 / P2 ja seotud MVP readiness’iga.

#### 3. Tiimiliikmete panus
Näita panust kas:
- issue’de järgi
- PR-de järgi
- commit authorite järgi

Repo ajaloos on nähtavad näiteks sellised autorid:
- `jarmo164`
- `marleenkirsipuu`
- `Koodikratt`
- teised varasemad panustajad ajaloos

Kõige parem on, kui iga tiimiliige näitab 1-2 konkreetset asja:
- mis issue/PR tema tegi
- mis funktsionaalsus sealt tuli

#### 4. Tiimi töökorraldus
Lisa slaidile või räägi GitHubi vaate kõrval ka lühidalt tiimi protsessist:

- repo ja koodihaldus käisid GitHubis
- töövoos kasutasime eraldi `main`, `dev` ja `test` branche
- `test` branch oli ühendatud live serveriga, et saaks GitHub Actionsi kaudu värsked muudatused kiiresti deployda
- ülesanded koostasime issue'dena ja jagasime need tiimi vahel laiali
- automatiseerimise/deploy poolel kasutasime GitHub Actionsit
- teisipäeviti olid retro-tüüpi kohtumised koos mentoriga
- neljapäeviti tegime tiimi sees sprindi planeerimist
- lisaks olime tihti ühises kõnes ja lahendasime jooksvalt projektiga seotud tehnilisi või korralduslikke küsimusi

Hea lühiformulatsioon esitlusel:
"Kasutasime GitHubi nii koodi kui ülesannete haldamiseks. Meil olid eraldi `main`, `dev` ja `test` branchid ning `test` branch oli seotud live serveriga, et saaksime GitHub Actionsi kaudu värsked muudatused kiiresti üles. Issue'd panime kirja, jagasime tiimis laiali ja jooksva automatiseerimise poole hoidsime GitHub Actionsis. Rütm oli selline, et teisipäeviti tegime mentoriga retro-formaadis ülevaate ja neljapäeviti planeerisime tiimi sees järgmise sprindi. Lisaks lahendasime jooksvaid teemasid väga tihti ühises kõnes."

### 30–45 sek valmis jutublokk

"Tiimi töökorralduses kasutasime GitHubi keskse tööriistana. Meil olid eraldi main, dev ja test branchid ning test branch oli ühendatud live serveriga, et saaksime GitHub Actionsi kaudu värsked muudatused kiiresti deployda ja kontrollida. Tööülesanded panime kirja issue'dena, jagasime need tiimi vahel laiali ja jälgisime edenemist GitHubis. Töö rütm oli selline, et teisipäeviti tegime mentoriga retro-tüüpi ülevaate ja neljapäeviti oma tiimi sprindi planeerimise. Lisaks olime tihti ühises kõnes, et jooksvaid tehnilisi ja projektiga seotud küsimusi kiiresti lahendada."
#### 5. Mentori jaoks oluline kontrollpunkt
Kui küsitakse protsessi kohta, too välja:
- kasutate feature branche
- merge history on nähtav
- deploy käib eraldi vooluga
- aktiivne töö ei käi ainult `main` peal
- issue'd olid jagatud tiimiliikmete vahel, mitte ei olnud ainult üks ühine tegemata tööde nimekiri
- töökorraldusel oli regulaarne rütm: mentoriga retro + tiimi sisene sprint planning

---

## Slideless esitlus-flow

Kui te ei tee klassikalisi slaide, siis see järjekord töötab hästi ka wiki/tabide pealt:

1. `Esitlus 3`
2. live app
3. `Technical-overview.md`
4. `Workflows.md`
5. `MVP.md`
6. repo branch/PR vaade
7. backlog / issues
8. tiimi töökorralduse slaid või GitHub Projects / issue vaade

---

## Mida mentorid tõenäoliselt hindavad

### 1. Kas projekt töötab?
Näita päris live-demot, mitte ainult pilte.

### 2. Kas arhitektuur ja tech stack on põhjendatud?
Ütle lihtsalt ja otse, miks see stack sobib:
- React annab kiire admin/UI arenduse
- Spring Boot sobib hästi rollide, API ja äriloogika jaoks
- PostgreSQL sobib relatsioonilise ohutus- ja registriandmestiku jaoks

### 3. Kas projektihaldus on korras?
Näita branche, PR-e, backlogi, issue'sid, commit history't ja võimalusel ka GitHub Projecti vaadet.

### 4. Kas tiimi töökorraldus on usutav?
Too välja kindel töötsükkel:
- teisipäevane mentoriga retro
- neljapäevane tiimisisene sprindi planeerimine
- jooksvad ühiskõned probleemide lahendamiseks

### 5. Kas iga liikme panus on nähtav?
Valmistage ette enne esitlust konkreetsed näited inimese kaupa.

---

## Hea lõpusõnum

ChemRegi väärtus ei ole ainult selles, et mooduleid on mitu. Väärtus on selles, et kemikaaliregister, SDS-id ja inventuur hakkavad töötama ühe andmevoona, mida saab päriselt kasutada nii igapäevatöös kui hiljem ka auditite ja ohutusprotsesside jaoks.
