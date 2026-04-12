# ChemReg presentation video script (2-4 min)

Siin on ette loetav skript ajastatud plokkides. Iga plokk hoiab sama loogikat: mida raagid ja mida samal ajal naitad, et jutt oleks arusaadav nii tehnilisele kui mitte-tehnilisele kuulajale.

## Pohiskript: 2-3 min

### 0:00-0:20 - Sissejuhatus

Raagi:
"ChemReg aitab organisatsioonidel hoida kemikaaliohutuse infot uhes kohas, et inimeste toopaev oleks turvalisem ja otsused kindlamad. Meie eesmarg ei ole lihtsalt uus tarkvara, vaid selgem tooprotsess: kes mida kasutab, millised riskid on teada ja kus on alati viimane usaldusvaarne info."

Naita:
- Rakenduse avaleht voi login vaade.
- Luhike peatus projekti nimel ja peamisel navigeerimisel.

### 0:20-0:45 - Probleem ja vaartus

Raagi:
"Praegu on paljudes meeskondades kemikaalidega seotud info killustatud eri failidesse, meilidesse ja tabelitesse. See teeb nii igapaevase too aeglasemaks kui ka auditi- ja vastutuskoha segasemaks. ChemReg koondab selle koik uhte voogu, nii et juhtkond naeb tervikpilti, ohutusspetsialist saab usaldada andmete ajakohasust ja tavakasutaja leiab vajaliku info kiiresti."

Naita:
- Dashboard vaade.
- Korgtaseme moodulid menyy peal: Dashboard, Chemical Register, SDS Management, Risk Assessments.

### 0:45-1:25 - Hetkeseisu demo (mis on tana reaalselt olemas)

Raagi:
"Tanaseks on meil olemas toimiv rakenduse pohistruktuur: sisse logimine, avaleht ja peamiste moodulite liikumistee. See tahendab, et kasutaja saab juba aru, kuidas register, SDS haldus ja riskihinnangud hakkavad tervikuna koos tootama. Taustal on backendis olemas peamised teenused kasutajate ja kemikaaliandmete haldamiseks, ehk andmete salvestamine ja muutmine toimib juba kontrollitult."

Naita:
- Login -> Dashboard liikumine.
- Liigu lehtedele `Chemical Register`, `SDS Management`, `Risk Assessments`.
- Naidata backend API olemasolu Swaggeris: `/swagger-ui.html`.

### 1:25-1:55 - Tehniline ausus (mis on pooleli)

Raagi:
"Oluline on ausalt valja oelda, mis on veel teel. Login on juba backendi `/api/auth/login` endpointiga uhendatud, aga sessiooni/tokeni mudel on veel lihtsustatud ja vajab tugevamat terviklahendust. Samuti on automaattestide maht veel algtasemel, mis tahendab, et enne iga suuremat juurutust teeme sihikindla parandusringi, et kvaliteet oleks stabiilne ja prognoositav."

Naita:
- Login vaade + wiki viide auth kitsaskohtadele.
- Wiki lehed: `API-and-auth-status` ja `Testing-status`.

### 1:55-2:20 - Arhitektuur ja kaivitus

Raagi:
"Tehniline arhitektuur on tahtlikult lihtne ja hooldatav: eraldi kasutajaliides, eraldi serveriloogika ja eraldi andmebaas. Praktikas annab see meile paindlikkuse uuendusi teha ilma, et kogu systeem korraga katki laheks. Kaivitamine on automatiseeritud Docker Compose'i ja GitHub Actionsi kaudu, mis teeb keskkondade halduse meeskonnale oluliselt selgemaks."

Naita:
- `docker-compose.yaml` kiire avamine.
- `.github/workflows/deploy.yml` trigger `push` harule `dev`.

### 2:20-2:45 - Jargmised sammud ja lopp

Raagi:
"Jargmises etapis viime kokku kasutaja sisselogimise lopliku taustaloogikaga, laiendame testide ulatust ja viime MVP peamised toovoogud tootmisvalmis tasemele. Kui need sammud on tehtud, muutub kemikaaliohutuse haldus organisatsioonis oluliselt selgemaks: vaiksem otsingukulu, parem jalgitavus ja kindlam tooprotsess igale rollile."

Naita:
- README wiki navigeerimise plokk.
- Wiki lehed `Workflows` ja `MVP`.

## Valikuline pikendus (+45-75 s)

### 2:45-3:30 - Tehniline lisaplokk

Raagi:
"Kui on aega natuke pikemalt avada, siis meie fookus pikeneb kolmele liinile. Esiteks viime autentimise koigis API kohtades samale tasemele, et ligipaas oleks uhtne ja turvaline. Teiseks tostame testiautomaatika PR tasemele, et probleemid tuleksid valja enne juurutust. Kolmandaks viime SDS ja riskihinnangute moodulid prototyybi staatusest reaalseks igapaevaseks toovahendiks."

Naita:
- `API-and-auth-status` lehe planeeritud jaotised.
- `Testing-status` minimaalse testibaasi soovitused.
- `MVP` prioriteetide maatriks.

## Esitluse kontrollnimekiri

- Ava enne salvestust frontend ja backend voi valmista ette stabiilsed demoekraanitabid.
- Harjuta iga `Raagi` ploki teksti taislausetena, et kogu voog kestaks 2-4 minutit rahulikus tempos.
- Hoia Swagger tab avatuna, et toestada lihtsalt "mis on juba toos" osa.
- Utle pooleli punktid ausalt valja lihtsas keeles: autentimise loplik uhendus, testide laiendamine, MVP voogude valmimine.
- Loppeta alati sama mustriga: mida teeme jargmisena, kellele see vaartust loob ja mis parast seda organisatsioonis paremaks muutub.
