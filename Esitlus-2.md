# Esitlus 2

See leht on värskem ja tugevam esitlusversioon ChemRegi tutvustamiseks.

## Ühe lausega

ChemReg aitab viia kemikaaliohutuse info Excelitest ja hajusatest failidest ühte süsteemi, kus SDS-id, kemikaaliregister, inventuur ja ohutusvaated töötavad ühe tervikuna.

## Mida tasub esitlusel rõhutada

### 1. See ei ole enam ainult prototüüp

Praeguses `test` harus on olemas päris töötavad vood:
- login
- chemical register
- SDS management
- SDS faili upload / preview / download
- SDS PDF extraction drafti jaoks
- mini-SDS editor
- GPV chemical card preview
- inventory register

See on oluline, sest süsteem ei näita ainult kujundust, vaid teeb päriselt sisend -> töötlus -> väljund rada läbi.

### 2. SDS Management on demo keskpunkt

SDS Management väärib pikemat seletust, sest seal tuleb ChemRegi väärtus kõige paremini välja.

#### Mis seal toimub

- kasutaja loob või avab SDS kirje
- laeb üles tarnijalt saadud originaalse SDS PDF-i
- süsteem salvestab faili ja võimaldab seda hiljem preview või download kaudu uuesti avada
- backend proovib tekstipõhisest PDF-ist võtta välja struktureeritava info
- frontend eeltäidab mini-SDS vormi
- inimene kontrollib tulemuse üle, parandab ja salvestab lõpliku variandi

#### Miks see on väärtuslik

- originaalallikas jääb alles
- kasutaja ei pea kõike nullist ümber sisestama
- süsteem aitab kiirendada, aga jätab inimese lõpliku kontrolli alles
- sama info liigub edasi GPV ja teiste ohutusvoogude suunas

#### Aus piirang

Praegune extraction töötab tekstipõhiste PDF-idega. Scanned/OCR-only SDS-id on järgmine arenduslõik, mitte valmis osa.

### 3. Ülejäänud moodulid toetavad sama lugu

#### Chemical Register
- hoiab kemikaalide põhikaarti
- toimib keskse registrina, millele SDS ja inventuur toetuvad

#### Inventory
- näitab, kus kemikaale hoitakse ja mis kogused on kasutuses
- seob registri reaalse kasutuskohaga

#### Sites ja locations
- loovad hierarhia, mille külge inventuuri ja kasutuskohti siduda
- annavad aluse hilisemaks auditeerimiseks ja vastutuspiirideks

#### GPV chemical card
- näitab, et SDS info ei jää andmebaasi kinni
- sama sisendit saab viia kasutatavasse A4 ohutusvaatesse

## Soovitatud demo-järg

1. login
2. chemical register
3. SDS Management
4. ava või loo SDS kirje
5. lae üles SDS PDF
6. käivita extraction
7. näita mini-SDS eeltäitmist
8. näita GPV preview'd
9. liigu inventory vaatesse

## Hea lõpusõnum

ChemRegi tänane tugevus ei ole ainult selles, et mooduleid on mitu. Tugevus on selles, et SDS, register ja inventuur hakkavad juba ühe andmevoona kokku jooksma. See on täpselt see koht, kus kemikaaliohutuse tarkvara muutub lihtsalt vormist päris töövahendiks.
