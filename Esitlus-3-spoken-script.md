# Esitlus 3 — räägitav skript

See on peaaegu otse ette loetav versioon 15 minuti vahe-esitluseks.

## 1. Projekti idee — ~1 min

"Meie projekti nimi on ChemReg. Selle eesmärk on tuua kemikaaliohutuse info Excelitest, meilidest ja PDF-idest ühte süsteemi, kus kemikaaliregister, SDS-id, inventuur ja ohutusvaated töötavad ühe tervikuna.

Praktikas tähendab see seda, et oluline info ei ole enam eri kohtades laiali. Selle asemel tekib üks jälgitav töövoog, kus kasutaja saab hallata kemikaale, nendega seotud SDS dokumente ja inventuuri ühest keskkonnast. Meie jaoks ei olnud eesmärk teha lihtsalt ilus UI, vaid päriselt töötav tehniline baas, mille peal neid vooge ehitada ja näidata."

---

## 2. Live demo — ~2 min

"Alustuseks näitame lühidalt live-demot, et oleks näha, et süsteem päriselt töötab.

Kõigepealt logime sisse. Seejärel avame Chemical Registeri, kus on näha kemikaalide põhiandmed. Sealt liigume edasi SDS Managementi, mis on praegu üks meie tugevamaid mooduleid.

Siin saab kasutaja avada olemasoleva SDS kirje või luua uue. SDS kirjele saab lisada originaalse PDF faili, seda hiljem preview või download kaudu uuesti avada ning käivitada extraction voolu. Extractionu tulemus läheb edasi mini-SDS vormi eeltäitmiseks, mida kasutaja saab üle kontrollida ja parandada.

Lõpus näitame GPV chemical card preview’d ning korraks ka inventory register vaadet, et oleks näha, kuidas info liigub edasi järgmisse kasutuskihti." 

Kui demo ajal midagi venib, siis ütle:

"Kui extraction hetkel kohe ei lõpeta, siis näitame juba olemasolevat SDS kirjet ja selle põhjal mini-SDS ning GPV preview’d, sest see demonstreerib sama töövoo tulemust." 

---

## 3. Tehniline ülevaade — ~3 min

"Tehniliselt on ChemReg klassikaline 3-kihiline veebirakendus. Frontendis kasutame Reacti, backendis Spring Booti ja andmebaasina PostgreSQL-i.

Frontendis on meil React 19, React Router 7, MUI 7 ja styled-components. See valik sobib hästi admin-tüüpi kasutajaliidese jaoks, kus on palju vorme, tabeleid ja töövooge.

Backendis kasutame Java 21 ja Spring Boot 4.0.3. Seal on peal Spring Security, Spring Data JPA ja Flyway migratsioonid. SDS extractionu jaoks kasutame PDFBoxi, et tekstipõhistest PDF-idest vajalikku sisu kätte saada.

Runtime poolel kasutame Docker Compose’i, mis tõstab üles frontendi, backendi ja andmebaasi. Deploy on automatiseeritud GitHub Actionsi kaudu.

Andmebaasi mõttes on meie jaoks olulised domeenid kasutajad ja autentimine, chemical products, sds documents ja failid, sites ja locations, inventory items ning refresh tokenid. Ehk süsteem ei ole lihtsalt failide hoidla, vaid seotud domeenimudeliga rakendus.

Kui tahame andmebaasimudeleid lühidalt lahti seletada, siis `users` ja `refresh_tokens` katavad autentimise ja sessiooni taastamise. `chemical_products` on meie keskne kemikaalikaardi mudel, millele teised vood toetuvad. `sds_documents` koos failidega seob ühelt poolt originaalse PDF dokumendi ja teiselt poolt struktureeritud SDS info. Ning `sites`, `locations` ja `inventory_items` viivad selle sama andmestiku päris füüsilise kasutuskoha konteksti.

Kui seda hästi ühe voona kokku võtta, siis meie kõige olulisem tehniline tee on: SDS PDF tuleb süsteemi sisse, backend teeb extractionu, frontend eeltäidab mini-SDS vormi, sealt saab kasutaja liikuda edasi GPV preview’sse ja inventuuri konteksti.

Kui rääkida testimisest, siis me vaatame seda samuti kihtide kaupa. Backendis on meil olemas unit testid ja valitud integration-suunalised testid näiteks kasutajate, chemical producti ja SDS tenant-scope loogika jaoks. Lisaks on olemas sihitud SDS PDF extraction test parseri draft-mappingu jaoks.

Frontendis on olemas session handlingu ja API refresh flow testid ning lisaks kontrollime, et production build läheks läbi. Teste käivitame backendis Gradle kaudu ja frontendis npm test kaudu ning CI-s kontrollime vähemalt buildi ja olulisemaid võtmeteste.

Ausalt tuleb öelda ka see, et testikate ei ole veel täielik. Meil puudub veel korralik E2E suite ning SDS upload -> extract -> review voog vajab veel tugevamat automaattestimist. Sama kehtib inventory ja risk workflow laiema katte kohta." 

---

## 4. Tehniliselt kõige keerulisem funktsionaalsus — ~5 min

"Meie kõige keerulisem ja samal ajal kõige sisulisem funktsionaalsus on praegu SDS Management koos PDF extraction vooga.

See on hea näide, sest seal saavad kokku failihaldus, backendi töötlus, andmete struktureerimine, kasutaja ülevaatus ja järgmisse moodulisse edasi liikumine.

Kõigepealt laeb kasutaja üles tarnija originaalse SDS PDF faili. Backend salvestab selle faili alles, et kasutaja saaks seda hiljem preview või download kaudu uuesti kasutada. See on oluline, sest originaaldokument peab jääma süsteemi alles, mitte kaduma pärast töötlemist.

Seejärel proovib backend tekstipõhisest PDF-ist vajalikud andmed välja võtta. See ei ole päris triviaalne, sest SDS dokumendid ei ole alati sama struktuuriga. Layout, pealkirjad ja sektsioonide järjekord võivad varieeruda. Me ei saa eeldada, et iga fail tuleb sisse ühes formaadis.

Kui extraction õnnestub, saadab backend selle tulemuse draftina frontendile. Frontend kasutab seda mini-SDS vormi eeltäitmiseks. See vähendab käsitsi sisestamise mahtu ja teeb kasutaja töö kiiremaks.

Aga siin on oluline koht: me ei teeskle, et extraction oleks 100 protsenti täpne. Kasutaja peab tulemuse üle kontrollima, vajadusel parandama ja alles siis salvestama lõpliku variandi. See oli meie jaoks teadlik disainiotsus, sest ohutuse kontekstis ei saa automaatset tulemust pimesi usaldada.

Sealt edasi saab sama andmestik minna GPV chemical card preview’sse. See on hea näide sellest, et sisestatud või ekstraheeritud info ei jää ainult andmebaasi kinni, vaid muutub kasutatavaks väljundiks.

Selle funktsionaalsuse keerukus tuleb peamiselt neljast kohast. Esiteks, PDF-id ei ole ühesugused. Teiseks, originaalfail peab säilima. Kolmandaks, extraction peab andma piisavalt head abi, aga mitte looma valet kindlustunnet. Ja neljandaks, kasutajaliides peab toetama nii automaatset eeltäitmist kui ka käsitsi parandamist.

Ausalt tuleb öelda ka piirang: praegu töötab see voog tekstipõhiste PDF-idega. Scanned või OCR-only failid ei ole meil selles etapis veel sama hästi toetatud. See on meie järgmine loogiline edasiarendus, mitte midagi, mida me tahaks valmis asjana maha müüa."

### Kui tahad lisaks puudutada authi

"Teine tehniliselt oluline osa on autentimine. Meil on login koos access ja refresh token mudeliga. Frontend teeb kaitstud API päringuid ja vajadusel proovib sessiooni taastada. See on oluline, sest me ei tahtnud jääda demo-taseme fake-auth lahenduse peale." 

### Kui tahad lisaks puudutada inventuuri

"Kolmas oluline tehniline lõik on inventuuri ja asukohtade hierarhia. Ehk me ei halda ainult kemikaali kirjet, vaid ka seda, kus see päriselt asub ja kuidas see seostub reaalse kasutuskohaga." 

---

## 5. Projektihaldus GitHubis — ~3 min

"Viimase osana näitame lühidalt projektihaldust GitHubis, sest meie jaoks oli oluline, et töökorraldus ei oleks kaootiline.

Esiteks on näha, et arendus ei käi ainult otse main harul. Meil on eraldi harud nagu main ja test ning feature branchid konkreetsete tööde jaoks. Ajaloo põhjal on näha ka merge pull requeste, näiteks feature harudest tehtud PR-id.

Teiseks on meil olemas backlog ja issue’de struktuur. Me ei hoidnud töid lihtsalt peas, vaid panime kirja prioriteedid ja järgmised sammud. See on oluline eriti selleks, et eristada, mis on MVP tuum ja mis on järgmine etapp.

Kolmandaks on Git ajaloost näha ka erinevate tiimiliikmete panus. Seal on eristatavad autorid ja konkreetsete töödega seotud commitid. Esitlusel on mõistlik näidata iga liikme kohta 1 või 2 konkreetset näidet, et oleks näha, mida keegi sisuliselt tegi.

Mentorite vaates on siin oluline see, et protsess oleks jälgitav: töö käib branchide kaudu, merge history on nähtav, backlog on olemas ja panus ei ole peidetud ühe inimese taha." 

---

## Lõpusõnum — ~20–30 s

"Kokkuvõttes on ChemRegi väärtus meie jaoks selles, et kemikaaliregister, SDS-id ja inventuur hakkavad juba töötama ühe andmevoona. See tähendab, et süsteem ei ole lihtsalt vorm või failide kogu, vaid tööriist, mida saab päriselt kasutada nii igapäevases halduses kui hiljem ka ohutus- ja auditiprotsessides." 

---

## Kiire meelespea esinejale

- räägi rahulikult, mitte liiga kiiresti
- ära jää igasse UI detaili kinni
- demo ajal rõhuta, et see on päris live voog
- tehnilises osas keskendu SDS extractionule kui tugevaimale näitele
- GitHubi osas näita kindlasti branch/PR/backlog/panus
