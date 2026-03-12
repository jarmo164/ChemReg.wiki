# USER STORIES

## US1 – Ohutuskaardi (SDS) üleslaadimine

**Kasutajana (Ostja)** soovin laadida süsteemi uue kemikaali ohutuskaardi PDF-failina, et kemikaali andmed jõuaksid süsteemi, oleksid hiljem leitavad ning toetaksid seadusnõuete täitmist.

### Aktsepteerimiskriteeriumid:

*   Süsteem lubab üles laadida ainult PDF-formaadis faile.
*   Pärast faili üleslaadimist proovib süsteem automaatselt tuvastada vähemalt järgmised andmed:
    *   toote nimi,
    *   tootja,
    *   CAS-number,
    *   H-laused,
    *   P-laused,
    *   piktogrammide koodid.
*   Üleslaaditud ohutuskaart salvestatakse süsteemi ja on kohe otsinguga leitav.
*   Kui kõiki andmeid ei õnnestu automaatselt tuvastada, saab kasutaja need käsitsi üle vaadata ja täiendada.

---

## US2 – Riskihinnangu koostamine malli alusel

**Kasutajana (Tehnoloogiajuht, Tooteinsener või Töökeskkonnaspetsialist)** soovin luua konkreetse tööülesande jaoks uue riskihinnangu eelnevalt defineeritud malli alusel, et võimalikud ohud oleksid enne tööprotsessi alustamist hinnatud ja dokumenteeritud.

### Aktsepteerimiskriteeriumid:

*   Saan valida süsteemis olemasolevate riskihinnangu mallide hulgast sobiva malli.
*   Valitud malli põhjal täidetakse automaatselt eelseadistatud väljad, näiteks:
    *   tüüpilised ohud,
    *   kontrollmeetmed,
    *   soovitatud isikukaitsevahendid.
*   Saan lisada riskihinnangusse kemikaale otse süsteemi inventuurist või kemikaalide registrist.
*   Saan enne esitamisest riskihinnangut muuta ja täiendada.
*   Valminud riskihinnangu saan esitada kinnitamiseks.

---

## US3 – Riskihinnangu kinnitamine või tagasilükkamine

**Kasutajana (Töökeskkonnajuht)** soovin vaadata üle, kinnitada või tagasi lükata esitatud riskihinnangu, et tagada hinnangute kvaliteet, täpsus ja piisavad kontrollmeetmed enne kemikaali kasutuselevõttu.

### Aktsepteerimiskriteeriumid:

*   Näen oma töölaual teavitust ootel olevatest riskihinnangutest.
*   Saan avada riskihinnangu detailvaate ja selle sisu üle vaadata.
*   Saan lisada kommentaari, kui riskihinnang tagasi lükatakse.
*   Kinnitamisel muutub riskihinnangu staatus väärtuseks „Kinnitatud“ ja dokument lukustatakse edasiste muudatuste eest.
*   Tagasilükkamisel muutub riskihinnangu staatus väärtuseks „Tagasi lükatud“ või „Mitte kinnitatud“ ja dokument lukustatakse edasiste muudatuste eest.
*   Tagasilükatud riskihinnang koos kommentaaridega suunatakse tagasi vastutavale kasutajale või ostja töölauale.
*   Ainult kinnitatud riskihinnanguga kemikaal loetakse tehases kasutamiseks lubatuks.

---

## US4 – Kemikaali ohutusinfo kiire leidmine

**Kasutajana (Tavakasutaja)** soovin otsida kemikaali nime või CAS-numbri järgi, et leida enne aine käsitsemist kiiresti vajalik ohutusinfo.

### Aktsepteerimiskriteeriumid:

*   Otsing annab tulemusi reaalajas juba kirjutamise ajal.
*   Otsingutulemustes kuvatakse vähemalt:
    *   kemikaali nimi,
    *   asukoht,
    *   riskitase.
*   Otsingutulemusele vajutades avaneb kemikaali detailvaade.
*   Detailvaates näen kemikaali ohutusinfot ning linki vastavale ohutuskaardile.
*   Süsteem võimaldab otsida nii kemikaali nime kui ka CAS-numbri alusel.

---

## US5 – Asukohapõhise inventuuri ülevaade

**Kasutajana** soovin näha oma asukohaga seotud kemikaalide inventuuri nimekirja, et saada selge ülevaade kohapeal hoitavatest ainetest ja nende seisust.

### Aktsepteerimiskriteeriumid:

*   Süsteem kuvab mulle automaatselt ainult minu asukohaga seotud inventuuri.
*   Nimekirjas näen vähemalt kemikaali nime, kogust, riskitaset ja asukohta.
*   Saan filtreerida inventuuri riskitaseme ja laoseisu alusel.
*   Saan inventuuri nimekirja eksportida Exceli-failina.
*   Eksporditud fail sisaldab sama infot, mida näen süsteemi vaates vastavalt valitud filtritele.
