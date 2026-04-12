# User stories

## Uhtne staatusemudel

- `olemas` - kasutuslugu on praegu koodibaasis reaalselt kaetud.
- `planeeritud` - kasutuslugu ei ole veel taismahuliselt valmis; lisatud on etapi marke.
- Etapi margendid planeeritud kasutuslugudele:
  - `MVP` - peab valmima esimeses tootavas versioonis.
  - `jargmine etapp` - lisandub parast MVP tuuma.
  - `visioon` - pikema perspektiivi suund.

---

## US1 - SDS uleslaadimine ja andmete talletamine

**Staatus:** `planeeritud` (`MVP`)
**Alamfunktsioon:** automaatne eraldus - `planeeritud` (`jargmine etapp`)

**Kasutajana (ostja voi tookeskkonnaspetsialist)** soovin laadida susteemi uue SDS PDF-faili, et kemikaali ohutusinfo oleks talletatud ja leitav.

### Aktsepteerimiskriteeriumid

- Susteem lubab ules laadida ainult PDF faile.
- Uleslaaditud SDS salvestatakse susteemi ja on leitav.
- Kasutaja saab sisestada voi parandada pohiandmed kasitsi (toote nimi, tootja, CAS, H/P laused).
- Kui automaatne eraldus on lisatud, jaab kasitsi parandamine alles.

---

## US2 - Riskihinnangu koostamine

**Staatus:** `planeeritud` (`MVP`)
**Alamfunktsioon:** mallipohine voog - `planeeritud` (`jargmine etapp`)

**Kasutajana (tehnoloogiajuht, tooteinsener voi tookeskkonnaspetsialist)** soovin koostada riskihinnangu, et tooulesande riskid oleks hinnatud ja dokumenteeritud.

### Aktsepteerimiskriteeriumid

- MVP etapis saab kasutaja luua riskihinnangu tuhjalt pohjalt.
- Kasutaja saab lisada kemikaale inventuurist voi registrist.
- Kasutaja saab enne esitamist riskihinnangut muuta.
- Mallipohine eeltaitmine on eraldi funktsioon jargmises etapis.

---

## US3 - Riskihinnangu labivaatus ja otsus

**Staatus:** `planeeritud` (`jargmine etapp`)

**Kasutajana (tookeskkonnajuht)** soovin vaadata ule ja otsustada esitatud riskihinnangu saatuse, et tagada kvaliteet enne kasutuselevottu.

### Aktsepteerimiskriteeriumid

- Ootel riskihinnangud on labivaatamise vaates nahtavad.
- Labivaataja saab kinnitada voi tagasi lukata koos kommentaariga.
- Otsusega uuendatakse riskihinnangu staatust.
- Mitmeastmeline kinnitusahel on tulevikus laiendatav.

---

## US4 - Kemikaali ohutusinfo kiire leidmine

**Staatus:** `planeeritud` (`MVP`)

**Kasutajana (tavakasutaja)** soovin otsida kemikaali nime voi CAS numbri jargi, et leida enne kasitsemist vajalik info.

### Aktsepteerimiskriteeriumid

- Otsing toetab vahemalt nime ja CAS numbri alusel paringuid.
- Tulemustes kuvatakse minimaalselt kemikaali nimi ja asukoha/riski pohiinfo.
- Tulemusest saab avada detailvaate koos SDS viitega.

---

## US5 - Asukohapohise inventuuri ulevaade

**Staatus:** `planeeritud` (`MVP`)

**Kasutajana** soovin naha oma asukohaga seotud inventuuri nimekirja, et omada ulevaadet kohapeal hoitavatest ainetest.

### Aktsepteerimiskriteeriumid

- Kasutajale kuvatakse tema asukohaga seotud inventuur.
- Nimekirjas on vahemalt kemikaali nimi, kogus, riskitase ja asukoht.
- Pohifiltrid (nt riskitase) on kasutatavad.
- Laiendatud eksport (nt Excel) on jargmise etapi funktsioon.
