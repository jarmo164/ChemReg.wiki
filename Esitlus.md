# ChemReg – eelesitluse plaan

See leht on mõeldud 15 minuti eelesitluse jaoks. Eesmärk ei ole näidata kõike, vaid jätta mentoritele mulje, et:
- projekt päriselt töötab,
- tehnilised valikud on põhjendatud,
- keerulisem funktsionaalsus on päriselt ehitatud, mitte ainult joonistatud,
- projektihaldus on korras,
- iga tiimiliikme panus on nähtav.

---

## 1. Soovitatud fookus

Kui peate valima ühe läbiva loo, siis võtke selleks:

**"Kuidas muuta tootja pikk SDS PDF reaalseks operatiivseks kemikaalikirjeks väiksema käsitööga."**

See on praegu ChemRegi kõige tugevam demo, sest seal saavad korraga kokku:
- päris failiupload,
- backend parsing,
- andmete eeltäitmine,
- kasutaja kontroll,
- dokumentide preview/download,
- edasi kasutatav väljund (GPV chemical card).

See on palju tugevam lugu kui lihtsalt "siin on CRUD tabel".

---

## 2. Soovitatud ajajaotus (15 min)

### 0:00–1:00 — projekti idee
Öelge lühidalt:

> ChemReg on kemikaaliohutuse ja vastavuse halduse rakendus, mis koondab SDS-id, kemikaaliregistri ja inventuuri ühte süsteemi. Meie praegune fookus on vähendada käsitsi andmesisestust ja muuta SDS-ist päris töövahend, mitte lihtsalt üleslaetud PDF.

Ärge jääge siia pikalt filosofeerima.

---

### 1:00–3:00 — live demo

## Demo ideaalne järjekord

### Variant A — parim demo
1. logige sisse
2. avage **SDS Management**
3. näidake olemasolevat SDS kirjet või looge uus
4. attachige **päris SDS PDF**
5. käivitage extraction
6. näidake, et vorm täitub automaatselt osaliselt ära
7. näidake warning/partial-state loogikat, kui see tekib
8. avage sama faili **preview** või **download**
9. näidake **GPV A4 chemical card** preview’d

See demo tõestab mentoritele kohe mitu asja korraga:
- süsteem töötab live’is
- failid liiguvad päriselt backendini
- parser teeb päris tööd
- kasutaja jääb kontrolli alla
- väljund pole ainult andmebaasirida, vaid praktiline artefakt

### Kui SDS extraction peaks laval jukerdama
Varuplaan:
- näita juba olemasolevat SDS kirjet, millel fail on küljes
- ava preview
- ava eeltäidetud mini-SDS
- näita GPV kaarti
- ütle ausalt, et parser toetab hetkel tekstipõhiseid PDF-e ja scanned/OCR failid on teadlikult MVP-st väljas

**Ärge bluffige.** Aus piiride nimetamine mõjub paremini kui katki demo peitmine.

---

### 3:00–6:00 — tehniline ülevaade

## Mida kindlasti näidata

### Arhitektuur
Näidake väga lihtsat 3-kihilist pilti:
- React frontend
- Spring Boot backend
- PostgreSQL

Ja SDS voo kohta lisage kõrvale:
- PDF upload frontendist backendi
- backend salvestab faili
- PDFBox extraction
- draft payload tagasi frontendile
- kasutaja review + save

### Tech stack
Praegune stack:
- Frontend: React 19, React Router 7, MUI 7
- Backend: Java 21, Spring Boot 4
- Auth: Spring Security + JWT access/refresh tokenid
- DB: PostgreSQL 17
- Migratsioonid: Flyway
- PDF parsing: Apache PDFBox
- Runtime: Docker Compose

### Andmebaas / domeen
Ärge näidake kümmet tabelit korraga.
Näidake ainult need, mis toetavad lugu:
- `sds_documents`
- `sds_files`
- chemical products
- inventory items
- tenant scope

Rõhutage:
- originaalne SDS PDF säilib süsteemis eraldi failina
- extracted mini-SDS on **derived working data**, mitte ainus tõde
- see oli teadlik arhitektuuriotsus auditijälje ja parandatavuse pärast

### Tegevusdiagramm / voodiagramm
Kui teete ühe flow diagrammi, tehke see just sellest:

`Upload PDF -> Store file -> Extract text -> Map to SDS draft -> User review -> Save SDS -> Generate GPV card`

See on kõige tugevam tehniline narratiiv.

---

### 6:00–11:00 — tehniliselt kõige keerulisem osa

## Soovitus: võtke peamiseks keeruliseks osaks SDS PDF ingestion

See on praegu kõige kaitstavam valik.

### Mida siin rääkida

#### 1. Miks see on raske
- SDS failid on eri formaatides
- tootjate layoutid on ebaühtlased
- PDF tekst võib olla katkine või imelikult reastatud
- full automation oleks riskantne

#### 2. Mis arhitektuuriotsuse te tegite
- ei tee blind auto-importi
- teeme **assistive extraction** mudeli
- kasutaja kontrollib enne salvestamist üle
- scanned/OCR-only failid jäid teadlikult MVP-st välja

#### 3. Kuidas see tehniliselt töötab
- backend loeb PDF-i PDFBoxiga
- normaliseerib teksti
- tuvastab SDS sektsioonid heuristikatega
- kaardistab tulemuse `SaveSdsDocumentRequest` kujule
- tagastab staatuse `success | partial | unsupported | failed`
- frontend merge’ib drafti vormi ja kuvab warningud

#### 4. Mida te tegite töökindluse nimel
- extraction ei kuku täielikult läbi, kui mõni väli puudub
- warningud kuvatakse kasutajale
- USER roll sai SDS authoring flow’s vajalikud õigused
- authorization vead tagastatakse nüüd 403-na, mitte eksitava 500-na

#### 5. Mida te teadlikult ei lubanud
- OCR ei ole veel MVP-s
- parser ei tee "maagilist 100% tõde"
- inimene jääb loopi sisse

## Varuvariant: teine keeruline teema
Kui tahate võtta 2 teemat, siis lisage lühidalt:
- **tenant-scoped RBAC**
- või **inventory + site/location hierarchy**

Aga ärge hajutage liiga laiali. Üks tugev süvitsiminek on parem kui kolm poolikut.

---

### 11:00–14:00 — projektihaldus GitHubis

Mentorid vaatavad seda päriselt, nii et siin peab olema korras jutt.

## Mida näidata

### 1. Branching
Näidake, et töö ei käi otse `main` peal.
Praegu saab rõhutada:
- aktiivne töö käib eraldi harus (`test` / muud tööharud)
- muudatused on commitides eristatavad
- wiki on viidud eraldi GitHub wiki reposse

### 2. Issue’d / ülesanded / sprindiloogika
Kui teil on issue’d olemas, näidake:
- backlog
- mida te võtsite sprinti
- mis on tehtud
- mis on veel lahti
- kuidas issue'd jagunesid tiimiliikmete vahel

Kui kasutate OpenSpeci või backlog-faile, näidake ka seda kui tehnilist planeerimiskihi osa.

### 2.1 Tiimi töökorraldus
See tasub eraldi slaidina või vähemalt ühe selge jutupunktina välja tuua:
- repo ja koodihaldus käisid GitHubis
- töövoos kasutasite eraldi `main`, `dev` ja `test` branche
- `test` branch oli ühendatud live serveriga, et saaksite GitHub Actionsi kaudu värskemad muudatused kiiresti deployda
- ülesanded koostasite issue'dena ja jagasite need tiimi vahel laiali
- automatiseerimise ja deploy poolel kasutasite GitHub Actionsit
- teisipäeviti toimusid mentoriga retro-tüüpi kohtumised
- neljapäeviti oli tiimi sisene sprindi planeerimine
- lisaks olite tihti ühises kõnes ja lahendasite jooksvalt projektiga seotud küsimusi

Hea lühike esitlusversioon:
"Kasutasime GitHubi nii koodi kui tööde haldamiseks. Meil olid eraldi `main`, `dev` ja `test` branchid ning `test` branch oli ühendatud live serveriga, et saaksime GitHub Actionsi kaudu värsked muudatused kiiresti üles. Issue'd panime kirja, jagasime tiimis laiali ja automatiseerimise poole hoidsime GitHub Actionsis. Töö rütm oli selline, et teisipäeviti tegime mentoriga retro-formaadis ülevaate ja neljapäeviti oma tiimi sprindi planeerimise. Lisaks lahendasime jooksvaid teemasid väga tihti ühises kõnes."

### 30–45 sek valmis jutublokk

"Tiimi töökorralduses kasutasime GitHubi keskse tööriistana. Meil olid eraldi main, dev ja test branchid ning test branch oli ühendatud live serveriga, et saaksime GitHub Actionsi kaudu värsked muudatused kiiresti deployda ja kontrollida. Tööülesanded panime kirja issue'dena, jagasime need tiimi vahel laiali ja jälgisime edenemist GitHubis. Töö rütm oli selline, et teisipäeviti tegime mentoriga retro-tüüpi ülevaate ja neljapäeviti oma tiimi sprindi planeerimise. Lisaks olime tihti ühises kõnes, et jooksvaid tehnilisi ja projektiga seotud küsimusi kiiresti lahendada."
### 3. PR / commit kvaliteet
Näidake 2–4 head commitit, näiteks:
- `feat: add mini sds pdf generation flow`
- `feat: auto-prefill mini sds from uploaded pdf`
- `Improve SDS PDF extraction and authoring access`
- `Refine SDS import flow and GPV card export`

Nende pealt saab hästi näidata, et töö on liikunud loogiliste sammudena, mitte ühe hiigelcommitina.

### 4. Tiimiliikmete panus
Siin peab teil olema konkreetne tõendus:
- commit history autorite järgi
- issue’d assignee’de järgi
- PR-id või review’d
- vajadusel projektitahvel

Kui kellelgi on panus vähem nähtav, ärge jätke seda saatuse hooleks — valmistage enne ette, kuidas te seda näitate.

---

### 14:00–15:00 — lõpp / küsimused
Lõpetage umbes nii:

> Meie praegune tugevus on see, et ChemReg ei ole enam ainult UI-prototüüp. SDS-i põhivoog töötab päris backendi, failihoidla ja parseriga. Järgmine suurem samm on riskihinnangu workflow, tugevam testkate ja ametlikud backendist genereeritavad dokumendiväljundid.

See jätab ausa ja küpse mulje.

---

## 3. Mida mina soovitan kindlasti näidata

Kui tahate kõige paremat muljet, siis **ärge tehke esitlust ümber terve toote**. Keskenduge sellele jadale:

1. **SDS PDF upload + extraction**
2. **mini-SDS review/save**
3. **GPV chemical card preview**
4. **lühike pilk inventory registrile**, et näidata suuremat süsteemi

See näitab korraga:
- päris kasutusjuhtu
- mitme kihi integratsiooni
- tehnilist keerukust
- praktilist väärtust

---

## 4. Mida esitlusel pigem mitte teha

- Ärge alustage väga pika probleemikirjeldusega.
- Ärge näidake kümmet poolikut moodulit järjest.
- Ärge uppuge liiga detailsetesse klassidiagrammidesse.
- Ärge väitke, et OCR või full automation on valmis, kui see ei ole.
- Ärge jätke projektihaldust viimaseks 30 sekundiks — mentorid panevad seda tähele.

---

## 5. Soovitatud slaidid / ekraanid

Kui teete slaide, piisab umbes sellisest komplektist:

1. **Mis probleem + mis on ChemReg**
2. **Live demo**
3. **Arhitektuuriskeem**
4. **SDS ingestion flow diagramm**
5. **Deep dive: parser + review-first UX + authz**
6. **GitHub/project management**
7. **Tiimi töökorraldus ja sprint rhythm**
8. **Mis valmis / mis järgmine**

---

## 6. Enne esitlust kontrollnimekiri

### Demo readiness
- kas login töötab
- kas backend ja frontend jooksevad
- kas teil on üks hea näidis-PDF valmis
- kas pop-up blocker ei tapa GPV preview’d
- kas vähemalt üks olemasolev SDS kirje on fallbackiks valmis

### Tehniline readiness
- kas teil on üks lihtne arhitektuurijoonis
- kas oskate 30 sekundiga seletada, miks PDF parsing on keeruline
- kas oskate põhjendada, miks valisite assistive extraction, mitte full auto-importi

### GitHub readiness
- kas saate kiiresti näidata branch’e
- kas issue’d / ülesanded on nähtavad
- kas tiimiliikmete panus on tõendatav
- kas commitid on loogiliselt loetavad
- kas oskate 20–30 sekundiga selgitada oma töökorralduse rütmi

---

## 7. Lühike soovitus ühe lausega

**Kui tahate tugevat eelesitlust, siis ehitage kogu lugu ümber SDS PDF ingestion demo — see on praegu ChemRegi kõige tehnilisem, kõige nähtavam ja kõige paremini kaitstav tugevus.**
