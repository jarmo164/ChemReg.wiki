# ChemReg MVP — Risk & Impact/Effort Maatriks

See dokument jaotab ChemVault platvormi funktsionaalsused 2x2 maatriksisse, mis aitab prioritiseerida MVP (Minimum Viable Product) arendust. Maatriks põhineb kahel teljel:

- **Y-telg (Impact):** Kui suurt väärtust funktsioon loob kliendile ja ärile.
- **X-telg (Effort/Risk):** Kui suur on arenduse keerukus, ajakulu ja tehniline risk.

---

## 2x2 Prioritiseerimise Maatriks

| | **Madal Effort / Risk** | **Kõrge Effort / Risk** |
| :--- | :--- | :--- |
| **Kõrge Impact** | **1. Quick Wins (TEE KOHE)**<br>Kõrge väärtus, madal kulu. Need on MVP tuum. | **2. Major Projects (PLANEERI)**<br>Kõrge väärtus, kõrge kulu. Strateegilised investeeringud pärast MVP-d. |
| **Madal Impact** | **3. Fill-ins (TEE HILJEM)**<br>Madal väärtus, madal kulu. "Nice-to-have" funktsioonid, kui aega jääb üle. | **4. Money Pit (VÄLDI)**<br>Madal väärtus, kõrge kulu. Need funktsioonid ei ole MVP skoobis. |

---

## Funktsionaalsuste Jaotus

### 1. Quick Wins (Kõrge Impact, Madal Effort) — MVP Fookus

Need funktsioonid pakuvad kõige rohkem väärtust minimaalse pingutusega ja moodustavad MVP selgroo.

- **Kasutajahaldus ja rollid (RBAC):**
  - *Kirjeldus:* Sisselogimine, kasutajate lisamine, rollide (Admin, Töökeskkonnajuht, Laborant) määramine.
  - *Miks siin:* Absoluutselt vältimatu. Raamistike (nt Spring Security, Passport.js) abil on see standardne ja madala riskiga ülesanne.

- **SDS-dokumentide manuaalne üleslaadimine:**
  - *Kirjeldus:* Võimalus laadida üles PDF-faile ja lisada neile põhilised metaandmed (tootenimi, kehtivusaeg).
  - *Miks siin:* Platvormi põhiväärtus. Lihtne failihoidla funktsionaalsus on madala keerukusega.

- **Lihtne otsing (PostgreSQL):**
  - *Kirjeldus:* Otsing SDS-ide ja kemikaalide nimekirjas, kasutades andmebaasi `LIKE` päringuid.
  - *Miks siin:* Kasutajad peavad saama andmeid leida. Lihtne otsing on triviaalne implementeerida.

- **Inventuuri haldus (CRUD):**
  - *Kirjeldus:* Kemikaalide lisamine, muutmine ja kustutamine asukohtade põhiselt.
  - *Miks siin:* Põhifunktsionaalsus, mis on tehniliselt standardne CRUD-operatsioon.

- **Riskihinnangu koostamine (tühjalt põhjalt):**
  - *Kirjeldus:* Vorm, mis võimaldab luua riskihinnangu, lisada kemikaale ja kirjeldada meetmeid.
  - *Miks siin:* Üks olulisemaid kasutajavoogusid. Vormi loomine on standardne arendustöö.

- **Lihtne GHS sildi genereerimine (PDF):**
  - *Kirjeldus:* Nupp, mis genereerib valitud kemikaali andmetega lihtsa PDF-sildi.
  - *Miks siin:* Suur väärtus vastavuse tagamisel. PDF-teekide abil on see madala keerukusega.

### 2. Major Projects (Kõrge Impact, Kõrge Effort) — Planeeri pärast MVP-d

Need on strateegilised funktsioonid, mis muudavad platvormi konkurentsivõimeliseks, kuid nõuavad märkimisväärset investeeringut.

- **Automaatne SDS-andmete eraldamine (OCR/AI):**
  - *Kirjeldus:* PDF-ist andmete (CAS, H-laused jne) automaatne lugemine.
  - *Miks siin:* Vähendab manuaalset tööd 90%, kuid on tehniliselt keeruline, kallis ja riskantne (andmete täpsus).

- **Mitmeastmeline kinnitusvoog:**
  - *Kirjeldus:* Konfigureeritav kinnitusahel riskihinnangutele (nt Laborant → EHS Juht → Osakonnajuht).
  - *Miks siin:* Kriitiline suurettevõtetele, kuid nõuab keerulist olekuhaldust ja teavituste süsteemi.

- **Täistekstiotsing (OpenSearch):**
  - *Kirjeldus:* Kiire ja täpne otsing PDF-failide sisust.
  - *Miks siin:* Parandab oluliselt kasutatavust suurte andmemahtude korral, kuid nõuab uue tehnoloogia (OpenSearch) seadistamist ja haldamist.

- **Aruandlus ja analüütika:**
  - *Kirjeldus:* Graafikud ja koondvaated kemikaalide kasutuse, riskitasemete ja aeguvate SDS-ide kohta.
  - *Miks siin:* Annab juhtidele olulist infot, kuid nõuab andmete agregreerimist ja visualiseerimisteekide integreerimist.

### 3. Fill-ins (Madal Impact, Madal Effort) — Lisa, kui aega jääb

Need on "nice-to-have" funktsioonid, mis parandavad kasutuskogemust, kuid ei ole MVP jaoks kriitilised.

- **Teavitused (In-app & Email):**
  - *Kirjeldus:* Teavitused aeguvate SDS-ide või ootel kinnituste kohta.
  - *Miks siin:* Kasulik, kuid kasutajad saavad info kätte ka manuaalselt süsteemi vaadates. Lihtne teostada.

- **Riskihindamise mallid:**
  - *Kirjeldus:* Võimalus luua riskihinnanguid eeldefineeritud mallide põhjal.
  - *Miks siin:* Kiirendab tööd, kuid MVP-s saavad kasutajad alustada ka tühjalt põhjalt.

- **QR-koodide genereerimine:**
  - *Kirjeldus:* Iga inventuuriühiku jaoks unikaalse QR-koodi loomine kiireks identifitseerimiseks.
  - *Miks siin:* Innovaatiline, kuid mitte hädavajalik. QR-koodi genereerimine on tehniliselt lihtne.

### 4. Money Pit (Madal Impact, Kõrge Effort) — Väldi esialgu

Need funktsioonid pakuvad vähe väärtust võrreldes nende arendamiseks kuluva aja ja rahaga.

- **Tarnijate halduse moodul:**
  - *Kirjeldus:* Eraldi moodul tarnijate kontaktandmete ja lepingute haldamiseks.
  - *Miks siin:* MVP-s piisab, kui tarnija nimi on SDS-dokumendil tekstiväljana. Täisväärtuslik moodul on suur töö.

- **Intsidentide raporteerimise täpne geolokatsioon:**
  - *Kirjeldus:* Intsidendi asukoha märkimine täpsele siseplaani koordinaadile.
  - *Miks siin:* Asukoha kirjeldamine tekstina on piisav. Siseplaanide integreerimine ja koordinaatide haldus on väga keeruline.

- **Kolmandate osapoolte regulatsioonide andmebaaside reaalajas sünkroniseerimine:**
  - *Kirjeldus:* Süsteem kontrollib automaatselt kemikaalide vastavust reaalajas uuenevatele REACH/CLP nimekirjadele.
  - *Miks siin:* Äärmiselt keeruline ja kallis integratsioon, mille väärtus on MVP faasis küsitav. Vastavuse mooduli puudumisel piiratud.