# API and auth status

## Auth/session model
Frontend kasutab päris sessioonimudelit:
- `accessToken`
- `refreshToken`
- `tokenType`
- `accessTokenExpiresAt`
- `user`

`frontend/src/api/apiClient.ts` teeb:
- bearer headeri lisamise
- access tokeni refreshi enne päringut, kui token on aegunud
- ühe 401 retry pärast refreshi
- sessiooni puhastamise, kui refresh ebaõnnestub

## Backend authorization
MVP rollireeglid on tsentraliseeritud `AuthorizationRules` klassi:
- `MVP_READ_ROLES`: Org Admin, EHS Manager, Site Manager, User, Auditor, Supplier
- `MVP_MANAGE_ROLES`: Org Admin, EHS Manager, Site Manager
- `SDS_AUTHOR_ROLES`: Org Admin, EHS Manager, Site Manager, User

Lisaks tagastab backend nüüd method-security access denied vead 403-na, mitte eksitava 500-na.

## SDS storage contract
Praegune MVP storage contract on local filesystem-based:
- binaar kirjutatakse serveri lokaalsesse storage root kausta
- `sds_files.s3_key` sisaldab storage key'd, mitte garantiid AWS S3 kasutusest
- uus upload märgib eelmise faili mitte-current versiooniks
- see jätab hilisema MinIO/S3 adapteri vahetuse avatuks ilma SDS API kuju murdmata

## SDS PDF ingestion / extraction
Praegune backend slice katab:
- `POST /api/sds-documents/{id}/files`
- `GET /api/sds-documents/{documentId}/files/{fileId}/preview`
- `GET /api/sds-documents/{documentId}/files/{fileId}/download`
- extraction endpoint sama SDS faili pealt
- extraction response statused: `success`, `partial`, `unsupported`, `failed`
- warnings list + editable `draft` payload frontendile

Praegune parser:
- kasutab Apache PDFBoxi
- töötab tekstipõhiste PDF-idega
- üritab tuvastada SDS sektsioonid 1–16
- tõmbab välja product name, supplier, revision date, hazards, composition/CAS, first aid, firefighting, accidental release, handling/storage, exposure controls/PPE, disposal jms best-effort põhimõttel
- degradeerub hoiatuste ja partial state'i peale, mitte ei eelda täielikku kindlust

MVP piir teadlikult:
- scanned/OCR-only PDF-id ei ole veel päriselt toetatud
- extraction tulemus on assistive draft, mitte automaatselt usaldatud lõppdokument

## Chemical product downstream metadata
MVP chemical product API kannab minimaalselt kaasa:
- identifikaatorid: `name`, `productCode`, `casNumber`, `ecNumber`
- SDS/label context: `supplierName`, `signalWord`, `physicalState`, `sdsDocumentId`
- inventory/risk defaults: `defaultUnit`, `storageClass`, `useDescription`, `restricted`

## Site and hierarchical location API
Praegune backend slice katab:
- site list/create/update tenant scope'is
- location list/create/update konkreetse site all
- parent location võib olla ainult sama tenant'i sama site'i sees

## Inventory item API
Praegune backend slice katab:
- inventory item list/detail/create/update/delete tenant scope'is
- item seotakse alati tenant-scoped producti ja location'iga
- payload sisaldab `quantity`, `unit`, `status`, `containerType`, `barcode`, `qrCode`, `lotNumber`, `openedAt`, `expiryDate`, `minStock`
- response tagastab lisaks `productName` ja `locationName`, et UI saaks kohe register-vaate ehitada

## Inventory frontend status
Praegune frontend slice katab:
- eraldi `Inventory Register` route: `/inventory`
- live laadimine `chemical-products`, `sites`, `locations`, `inventory-items` API-de pealt
- inventory item create/update/delete dialog päris backendiga
- otsing, status-filter ja basic low-stock summary chipid

## Current live API surface
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`
- `POST /api/users`
- `GET/POST/PUT/DELETE /api/chemical-products`
- `GET/POST/PUT /api/sds-documents`
- `POST /api/sds-documents/{id}/files`
- `POST /api/sds-documents/{documentId}/files/{fileId}/extract`
- `GET /api/sds-documents/{documentId}/files/{fileId}/download`
- `GET /api/sds-documents/{documentId}/files/{fileId}/preview`
- `GET/POST/PUT /api/sites`
- `GET/POST/PUT /api/sites/{siteId}/locations`
- `GET/POST/PUT/DELETE /api/inventory-items`
