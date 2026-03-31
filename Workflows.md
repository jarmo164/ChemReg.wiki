Töövood (Workflows)

Allpool on lahti kirjutatud süsteemi kriitilised töövood, mis selgitavad, kuidas andmed ja kasutajad süsteemis liiguvad.

1. Riskihinnangu töövoog 

* See voog kirjeldab, kuidas luuakse uus riskihinnang.

* Alustamine: Laborant logib sisse ja valib "Loo uus riskihinnang".

* Malli valik: Süsteem pakub eeldefineeritud malle (Tootmine või ladu ).

* Andmete sisestamine: Laborant täidab asukoha ja tööülesande kirjelduse.

* Kemikaalide sidumine: Laborant otsib inventuurist kemikaalid. Süsteem tõmbab automaatselt SDS-ist GHS piktogrammid ja H/P-laused.

* Meetmete valik: Valitakse tehnilised, administratiivsed ja isikukaitsevahendite (PPE) kontrollmeetmed.

* Riskireiting: Laborant hindab riski enne ja pärast meetmeid 5x5 maatriksil.

* Esitamine: Hinnang esitatakse kinnitamiseks (staatus muutub "Ülevaatusel").

2. SDS Üleslaadimise ja Töötluse töövoog (Taustaprotsess)

See voog näitab asünkroonset failitöötlust.

* Üleslaadimine: Töökeskkonnajuht laadib üles uue SDS PDF-faili.

* Salvestamine: Fail salvestatakse S3-hoidlasse ja andmebaasi luuakse kirje (staatus: Töötlemisel).

* Järjekord: Süsteem lisab töötlusülesande BullMQ järjekorda.

* Ekstraheerimine (Worker): Taustaprotsess loeb PDF-i, teeb vajadusel OCR-i ja eraldab CAS numbrid, ohuklassid ning H-laused.

* Indekseerimine: Eraldatud tekst saadetakse OpenSearchi kiireks otsinguks.

* Lõpetamine: Staatus muutub Aktiivne ja kasutajale saadetakse teavitus.

3. Mitmeastmeline Kinnitusvoog

Kuidas riskihinnangud või uued kemikaalid saavad heakskiidu.

* Käivitus: Dokument esitatakse kinnitamiseks.

* Esimene tase (EHS Juht): Süsteem saadab teavituse EHS juhile.

*    Tagasilükkamine: EHS juht lisab kommentaari, staatus muutub "Mustand" ja koostaja saab teavituse.

*    Kinnitamine: EHS juht kinnitab.

* Teine tase (Osakonnajuht): Kui ahel nõuab, läheb teavitus järgmisele juhile.

* Lõpetamine: Pärast viimast kinnitust genereeritakse automaatselt PDF-raport ja dokument lukustatakse.

4. Admini töövoog (Kasutajahaldus)

Kuidas uued kasutajad süsteemi pääsevad.

* Kutse loomine: Admin sisestab uue kasutaja e-maili ja määrab rolli (nt Site Manager).

* Süsteemi tegevus: Luuakse kirje staatusega Kutsutud ja saadetakse unikaalse lingiga e-mail.

* Aktiveerimine: Kasutaja klikib lingil, määrab parooli.

* Valmis: Konto staatus muutub Aktiivne ja kasutaja suunatakse töölauale.

