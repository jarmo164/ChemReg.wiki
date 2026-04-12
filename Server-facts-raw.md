# Server facts (sanitized public extract)

See leht on avaliku wiki sanitiseeritud versioon kontrollandmetest.
Koik infra-identifikaatorid (hostid, IP-d, pordid, failiteed, DB identifikaatorid, tapsed kaesud) on asendatud.

## Kogumise meta

- Kogumise kuupaev: `2026-04-12`
- Kogumise allikas: `<REMOTE_ACCESS_TEMPLATE>`
- Kogumise kontekst: Command Prompt

## 1) Hosti baasinfo

### Kasutatud kaesud (mall)

```bat
<REMOTE_ACCESS_COMMAND_TEMPLATE> <HOST_INFO_COMMAND>
```

### Tulemus (avalik kokkuvote)

- Server on Linux-pohine ja tootmisse sobivas seisus.
- Ajaseaded ja uptime kontrolliti.
- Tapsed OS/kerneli vaartused on sisemises dokumentatsioonis.

## 2) Konteinerite runtime seis

### Kasutatud kaesud (mall)

```bat
<REMOTE_ACCESS_COMMAND_TEMPLATE> <CONTAINER_STATUS_COMMAND>
```

### Tulemus (avalik kokkuvote)

- Rakenduse teenused on toos.
- Teenuste omavaheline side on toimiv.
- Tapsed pordikaardistused ja konteineri identifikaatorid on eemaldatud.

## 3) Voorgu- ja endpointi andmed

### Kasutatud kaesud (mall)

```bat
<REMOTE_ACCESS_COMMAND_TEMPLATE> <NETWORK_AUDIT_COMMAND>
```

### Tulemus (avalik kokkuvote)

- Teenus on kattesaaadav vastavalt keskkonna poliitikale.
- Endpointide seisukontroll tehti koondtasemel.
- Sisevoork, DNS->IP seosed ja kuulavad pordid on eemaldatud avalikust lehest.

## 4) Logide kontroll

### Kasutatud kaesud (mall)

```bat
<REMOTE_ACCESS_COMMAND_TEMPLATE> <LOG_CHECK_COMMAND>
```

### Tulemus (avalik kokkuvote)

- Frontend, backend ja andmebaasi teenustel ei tuvastatud kriitilisi kaivitusvigu.
- Logikontroll kinnitas teenuste kaivitusvoo terviklikkuse.
- Logifailide tapsed asukohad on sisemises runbookis.

## 5) Varunduse kontroll

### Kasutatud kaesud (mall)

```bat
<REMOTE_ACCESS_COMMAND_TEMPLATE> <BACKUP_CHECK_COMMAND>
```

### Tulemus (avalik kokkuvote)

- Varundusmehhanismi toovoime kontrolliti.
- Taastatavuse test viiakse labi ainult sisemistes protseduurides.
- Andmebaasi kasutajate, baaside nimede ja failiteede detailid ei kuulu avalikku wiki-sse.

## Kokkuvote

Avalikus versioonis on alles ainult teenuse toimimise ja operatiivse valmisoleku koondinfo.
Taismahus toorandmed asuvad sisemises dokumentatsioonis piiratud juurdepaaasuga.
