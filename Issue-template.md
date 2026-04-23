# Issue template for Koodikratt

See leht kirjeldab, milline GitHub issue annab Koodikratile kõige parema lähteülesande, et ta saaks töö iseseisvalt ära teha, verifitseerida ja pushida ilma tarbetu edasi-tagasi küsimiseta.

## Põhimõte

Hea issue peab vastama neljale küsimusele:
1. **Mida tuleb teha?**
2. **Miks seda vaja on?**
3. **Mis kuulub scope'i ja mis ei kuulu?**
4. **Kuidas me teame, et töö on valmis?**

Kui need on kirjas, saab Koodikratt tavaliselt töö kohe ette võtta.

---

## Soovitatud issue struktuur

```md
## Goal
Lühike üks-lauseline eesmärk.

## Context
Taust: miks see muudatus vajalik on, mis probleemi see lahendab, kuhu see sobitub.

## Scope
- mida teha
- mida teha
- mida teha

## Out of scope
- mida selles issue's teadlikult EI tee
- mis jääb järgmisse sammu

## Acceptance criteria
- [ ] kasutaja saab ...
- [ ] vaade näitab ...
- [ ] API tagastab ...
- [ ] build läheb läbi

## Assets / references
- Figma:
- PDF:
- screenshot:
- wiki link:
- seotud issue/PR:

## Technical notes
- branch / moodul / failid mida tasub vaadata
- piirangud või eelistatud lahendus
- andmemudel / endpoint / UX detailid
```

---

## Minimal template

Kui pole aega pikka issue't kirjutada, siis vähemalt see:

```md
## Goal

## Scope
- 
- 
- 

## Acceptance criteria
- [ ] 
- [ ] 

## References
- 
```

---

## Hea issue näide

```md
## Goal
Implement SDS list view using Material UI and align styling with the attached GPV chemical card PDF.

## Context
We already have a demo-level SDS area, but it does not yet match the intended visual direction. This task should bring the SDS list closer to the ChemReg design language used in the GPV-inspired materials.

## Scope
- build SDS list page UI with Material UI components
- show mock SDS rows with status badges
- add search input and top-level filters
- align colours, spacing and table feel with the attached PDF

## Out of scope
- backend integration
- PDF parsing
- SDS upload workflow
- replacing other unrelated pages

## Acceptance criteria
- [ ] SDS page renders a clear table/list layout
- [ ] status is visually distinguishable
- [ ] page uses MUI components instead of ad-hoc styling where practical
- [ ] visual style is recognisably aligned with the reference PDF
- [ ] frontend build succeeds

## Assets / references
- PDF: <attach PDF or link>
- related issue: #19

## Technical notes
- implement on current frontend structure
- keep mock data acceptable for now if backend integration is not part of scope
```

---

## Mis teeb issue nõrgaks

Halvad või poolikud issue'd näevad tavaliselt välja sellised:
- "tee see leht ära"
- "paranda UI"
- "auth katki"
- "pane tööle"

Need on liiga udused. Siis peab Koodikratt hakkama scope'i ise ära arvama, mis on halb mõte.

---

## Kui issue on disainitöö

Disaini või UI puhul lisa alati:
- screenshot või Figma link
- kas oluline on **täpne visuaalne match** või lihtsalt "samas suunas"
- kas eesmärk on demo-quality või production-quality
- millised detailid on olulised: värvid, spacing, typography, layout, responsiveness

---

## Kui issue on backend/API töö

Backend issue puhul lisa alati:
- endpoint või resource nimi
- request/response ootused
- validatsiooni reeglid
- error case'id
- kas vaja auth'i / rolle / tenant scope'i
- kas töö peab sisaldama teste

---

## Kui issue on full-stack töö

Full-stack issue puhul jaga töö kaheks:
- backend scope
- frontend scope

Muidu tekib klassikaline segapuder, kus kumbki pool pole lõpuni defineeritud.

---

## Soovitatud koostööreegel

Kui issue on piisavalt selge, siis Koodikratt:
1. loeb issue läbi
2. kontrollib repo hetkeseisu
3. teeb töö ära
4. verifitseerib nii palju kui võimalik
5. commitib arusaadava commit message'iga
6. pushib kokkulepitud harusse
7. annab lühikese kokkuvõtte tehtust, piiridest ja testimisest

Kui issue ei ole piisavalt selge, peaks tekkima maksimaalselt **üks konkreetne blokeeriv küsimus**, mitte lõputu intervjuu.

---

## Praktiline soovitus

Parim default töövoog:
- issue GitHubis
- töö eraldi feature branchis
- PR `dev` vastu

Kui on vaja maksimaalset kiirust ja risk on aktsepteeritud, võib töötada ka otse `dev` harusse — aga see ei ole ideaalne vaikimisi mudel.
