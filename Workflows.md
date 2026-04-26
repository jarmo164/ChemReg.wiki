# Workflows

## MVP critical workflow order
1. Login and session refresh
2. SDS create / upload / extract / review / save
3. Chemical product register management
4. Inventory and location handling
5. Risk assessment and approval

ChemReg ei ole ready, kui ainult ekraanid eksisteerivad ilma persisted ja authorized end-to-end voota.

## SDS source-document-first workflow
1. Ava SDS management.
2. Loo uus SDS kirje või vali olemasolev.
3. Attachi originaalne SDS PDF.
4. Käivita extraction.
5. Vaata üle auto-prefillitud mini-SDS väljad.
6. Paranda käsitsi kõik kahtlased kohad.
7. Salvesta lõplik SDS.
8. Vajadusel ava sama kirje pealt PDF preview/download.
9. Soovi korral genereeri GPV A4 chemical card preview.

## Failure handling expectation
- `success`: draft tuli ilma hoiatusteta
- `partial`: draft tuli, aga hoiatused vajavad käsitsi kontrolli
- `unsupported`: failist ei saadud tekstilist extractionit; jätka käsitsi
- `failed`: extraction jooksis tehniliselt läbi; jätka käsitsi ja kontrolli logisid
