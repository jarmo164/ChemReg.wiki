# Testing status

## Current minimum quality bar
- backend unit/integration tests auth, authz, SDS, inventory, risk voogudele
- frontend testid session handlingule ja core happy pathidele
- vähemalt üks E2E flow: login -> SDS/product -> inventory -> risk
- CI peab enne deployd läbi kukkuma, kui required check kukub

## What is covered now
- backend unit testid olemas user, chemical product ja SDS tenant-scope loogikale
- backendis on SDS PDF extraction test olemas assistive parseri draft-mappingule
- frontend session helper ja API refresh handling testid olemas
- frontend production build läheb läbi
- backend targeted test `SdsPdfExtractionServiceTest` läheb läbi

## Known gaps
- backend integration testid on endiselt hõredad
- SDS upload/extract flowl puudub korralik full integration kate
- frontendil puudub SDS upload -> extract -> review automaattest
- E2E suite puudub
- inventory/risk workflow testid vajavad laiendamist
