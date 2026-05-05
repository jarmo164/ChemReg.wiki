# ChemReg presentation video script (4 min)

See versioon on ajakohastatud vastavalt ChemRegi tänasele päris seisule `test` harus ja eeldab, et demo kestab umbes 4 minutit ning sisaldab kindlasti ühe SDS faili üleslaadimist.

## Põhiskript: 4 min

### 0:00–0:20 — Sissejuhatus

Räägi:
"ChemReg aitab organisatsioonidel hallata kemikaalidega seotud infot ühes süsteemis, et SDS-id, kemikaaliregister, inventuur ja ohutusega seotud töövood ei oleks enam Excelites, meilides ja eraldi PDF-ides laiali. Eesmärk ei ole lihtsalt uus kasutajaliides, vaid päris kasutatav ja jälgitav töövoog." 

Näita:
- login vaade või dashboard
- peamine navigeerimine

### 0:20–0:45 — Probleem ja väärtus

Räägi:
"Praktikas tekib kemikaaliohutuses tihti probleem sellest, et üks info on SDS-is, teine laoseisus, kolmas kuskil failikaustas. See teeb töö aeglaseks ja auditid ebamugavaks. ChemRegi mõte on koondada see info ühte süsteemi, kus andmed on leitavad, seotud ja edasi kasutatavad." 

Näita:
- dashboardi summary kaardid ja urgent alerts
- menüü mooduleid: Chemical Register, SDS Management, Inventory Register

### 0:45–2:15 — Keskne demo: SDS upload + extraction

Räägi:
"Selle demo kõige olulisem osa on SDS Management, sest siin on näha päris töövoog algusest lõpuni. Me loome või avame SDS kirje, laeme üles tarnija originaalse SDS PDF faili, käivitame extraction'i ning kasutame saadud drafti mini-SDS vormi eeltäitmiseks. See on oluline, sest süsteem ei asenda kasutajat pimesi, vaid aitab kiiremini kvaliteetse tulemuseni jõuda." 

Näita:
- SDS list või detailvaade
- uue või olemasoleva SDS kirje avamine
- ühe SDS PDF faili üleslaadimine
- extraction käivitamine
- extraction tulemus koos drafti või hoiatustega
- mini-SDS editor
- sama faili preview või download

Rõhuta demo ajal eraldi:
- originaal PDF jääb süsteemi alles
- extraction on assistive, mitte automaatselt usaldatud lõppvastus
- kasutaja kontrollib ja parandab vajadusel käsitsi

### 2:15–2:45 — Seos teiste moodulitega

Räägi:
"See voog ei lõpe ainult SDS kirje salvestamisega. Sama info toetab chemical producti andmeid, inventuuri ning GPV chemical card preview'd. Ehk süsteem ei ole lihtsalt failide hoidla, vaid seotud andmevoog, kus üks sisestus teenindab mitut järgmist kasutuskohta." 

Näita:
- Chemical Register
- Inventory Register
- GPV A4 chemical card preview

### 2:45–3:20 — Tehniline pilt

Räägi:
"Tehniliselt on ChemReg ehitatud klassikalise ja hooldatava stacki peale: React 19 frontend, Spring Boot 4 backend ja PostgreSQL 17 andmebaas. Lokaalne jooks käib Docker Compose'iga, API on nähtav Swaggeris ning deploy path on seotud GitHub Actionsiga." 

Näita:
- `docker-compose.yaml`
- Swagger UI
- GitHub Actions workflow või repo vaade

### 3:20–3:50 — Aus hetk: mis on valmis ja mis veel mitte

Räägi:
"Oluline on öelda ausalt ka piirid. Tekstipõhiste SDS PDF-ide assistive extraction töötab juba täna, aga scanned või OCR-only failid ei ole veel sama hästi toetatud. Samuti ei ole risk assessmenti approval lifecycle, ametlik backend-generated report flow ja täielik E2E testikate veel valmis. Ehk tegemist ei ole enam lihtsalt prototüübiga, kuid pilot-ready lati jaoks on mõned olulised sammud veel teha." 

Näita:
- wiki lehed `Workflows`, `MVP`, `Testing-status`, `API-and-auth-status`

## Soovitatud 4 minuti jaotus

1. 0:00–0:45 — probleem + väärtus
2. 0:45–2:15 — SDS upload + extraction + mini-SDS review
3. 2:15–2:45 — seos Chemical Registeri / Inventory / GPV-ga
4. 2:45–3:20 — tehniline stack
5. 3:20–3:50 — ausad piirid
6. 3:50–4:00 — lühike kokkuvõte

## Kiire kontrollnimekiri enne salvestust

- backend, frontend ja andmebaas peavad üleval olema
- logi sisse toimiva kasutajaga
- hoia valmis vähemalt üks tekstipõhine SDS PDF demo jaoks
- ava enne salvestust tabs: Dashboard, SDS Management, Chemical Register, Inventory Register, Swagger
- kontrolli, et extraction demo fail oleks tekstipõhine, mitte scanned PDF
- SDS upload peab seekord kindlasti live'is läbi tehtud saama
- kui extraction venib, siis tee upload ikkagi live'is ära ja pärast näita olemasolevat SDS kirjet koos mini-SDS + GPV preview tulemusega
