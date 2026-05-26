# CIM gegevensgebruiksbeleid

![](gegevensgebruiksbeleid.svg "Conceptueel informatiemodel gegevensgebruiksbeleid")

- [Aanvullend kader](#TAanvullend-kader)
- [Actortype](#TActortype)
- [Afspraak](#TAfspraak)
- [Bedrijfsfunctie](#TBedrijfsfunctie)
- [Begrip](#TBegrip)
- [Begrippenkader](#TBegrippenkader)
- [Betrokkene](#TBetrokkene)
- [Classificatie](#TClassificatie)
  - [Classificatie AKI-gegevens](#TClassificatie-AKI-gegevens)
  - [Classificatie BIV Beschikbaarheid](#TClassificatie-BIV-Beschikbaarheid)
  - [Classificatie BIV Integriteit](#TClassificatie-BIV-Integriteit)
  - [Classificatie BIV Vertrouwelijkheid](#TClassificatie-BIV-Vertrouwelijkheid)
  - [Classificatie Basisbeveiligingsniveau (BBN)](#TClassificatie-Basisbeveiligingsniveau-BBN)
  - [Classificatie Continuïteitsbelang](#TClassificatie-Continu-teitsbelang)
  - [Classificatie Gerechtelijke Strafgegevens](#TClassificatie-Gerechtelijke-Strafgegevens)
  - [Classificatie Justitiële Gegevens](#TClassificatie-Justiti-le-Gegevens)
  - [Classificatie Persoonsgegevens](#TClassificatie-Persoonsgegevens)
    - [Classificatie Type Persoonsgegevens](#TClassificatie-Type-Persoonsgegevens)
      - [Classificatie Type Bijzondere Persoonsgegevens](#TClassificatie-Type-Bijzondere-Persoonsgegevens)
  - [Classificatie Politiegegevens](#TClassificatie-Politiegegevens)
  - [Classificatie Rubriceringsniveau](#TClassificatie-Rubriceringsniveau)
  - [Classificatie Strafvorderlijke Gegevens](#TClassificatie-Strafvorderlijke-Gegevens)
  - [Classificatie Tenuitvoerleggingsgegevens](#TClassificatie-Tenuitvoerleggingsgegevens)
  - [Classificatie Verantwoordingsbelang](#TClassificatie-Verantwoordingsbelang)
  - [Classificatie Vitaal Belang](#TClassificatie-Vitaal-Belang)
- [Classificatietype](#TClassificatietype)
- [DPIA](#TDPIA)
  - [DPIA met geautomatiseerde besluitvorming](#TDPIA-met-geautomatiseerde-besluitvorming)
- [Deelprocestype](#TDeelprocestype)
- [Gebruiksbeperking](#TGebruiksbeperking)
- [Gebruiksbeperkingssoort](#TGebruiksbeperkingssoort)
- [Gegeven](#TGegeven)
  - [Elementair gegeven](#TElementair-gegeven)
- [Gegevensbron](#TGegevensbron)
- [Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)
- [Gegevensset](#TGegevensset)
- [Gegevensset heeft Classificatie](#TGegevensset-heeft-Classificatie)
- [Gegevenssetspecificatie](#TGegevenssetspecificatie)
- [Gegevenstype](#TGegevenstype)
  - [Gegevenstype categorisch](#TGegevenstype-categorisch)
- [Gegevensveld](#TGegevensveld)
- [Gegevensverwerking](#TGegevensverwerking)
  - [Gegevensdeling](#TGegevensdeling)
  - [Gegevensverwerking persoonsgegevens](#TGegevensverwerking-persoonsgegevens)
- [Geregistreerd Algoritme](#TGeregistreerd-Algoritme)
- [Grondslag van Organisatorische Activiteit](#TGrondslag-van-Organisatorische-Activiteit)
- [Informatieobject](#TInformatieobject)
  - [Gegevensobject](#TGegevensobject)
- [Informatieobjectsoort](#TInformatieobjectsoort)
- [Informatieobjectsoort in Organisatorische Activiteit](#TInformatieobjectsoort-in-Organisatorische-Activiteit)
- [Juridisch regime](#TJuridisch-regime)
  - [Gebruiksregime](#TGebruiksregime)
- [Logisch Gegevensmodel](#TLogisch-Gegevensmodel)
- [Motivatie](#TMotivatie)
- [Openbaarmakingsbeperking](#TOpenbaarmakingsbeperking)
- [Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)
- [Organisatorische Doelstelling](#TOrganisatorische-Doelstelling)
  - [Organisatorische doelstelling o.b.v. motivatie](#TOrganisatorische-doelstelling-o-b-v-motivatie)
  - [Organisatorische doelstelling o.b.v. wet- en regelgeving](#TOrganisatorische-doelstelling-o-b-v-wet-en-regelgeving)
- [Organisatorische activiteit](#TOrganisatorische-activiteit)
  - [Bedrijfsprocestype](#TBedrijfsprocestype)
  - [Organisatorische activiteit persoonsgegevens](#TOrganisatorische-activiteit-persoonsgegevens)
  - [Zaaktype](#TZaaktype)
- [Partij](#TPartij)
- [Persoon](#TPersoon)
- [Processtaptype](#TProcesstaptype)
- [Selectielijst](#TSelectielijst)
- [Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit](#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit)
- [Technisch Gegevensmodel](#TTechnisch-Gegevensmodel)
- [Wet- en Regelgeving](#TWet-en-Regelgeving)

## Aanvullend kader {#TAanvullend-kader}

|{: .def}||
|-|-|
|Begrip|[Aanvullend kader](#aanvullend-kader)|
|Kenmerken|[kadernaam](#TAanvullend-kader-kadernaam)|
|Relatie met|[[Aanvullend kader]  is van toepassing op  [Gegevensverwerking]](#TAanvullend-Kader-is-van-toepassing-op-Gegevensverwerking)|

### kadernaam {#TAanvullend-kader-kadernaam}

|{: .def}||
|-|-|
|Eigenschap van|[Aanvullend kader](#TAanvullend-kader)|
|Type|[kadernaam](#Tkadernaam)|

## Actortype {#TActortype}

|{: .def}||
|-|-|
|Kenmerken|[actortypename](#TActortype-actortypename)|
|Rollen|[[Actortype]  voert  [Processtaptype]  uit](#TActortype-voert-Processtaptype-uit)|

### actortypename {#TActortype-actortypename}

|{: .def}||
|-|-|
|Eigenschap van|[Actortype](#TActortype)|
|Type|[actortypename](#Tactortypename)|

## Afspraak {#TAfspraak}

|{: .def}||
|-|-|
|Kenmerken|[Afspraak Beschrijving](#TAfspraak-Beschrijving), [afspraaknaam](#TAfspraak-afspraaknaam)|
|Relatie met|[[Gegevensverwerking]  volgt  [Afspraak]](#TGebruiksafspraak)|

### Afspraak Beschrijving {#TAfspraak-Beschrijving}

|{: .def}||
|-|-|
|Toelichting|[Afspraak](#TAfspraak)  is:  [afsparakbeschrijving](#Tafsparakbeschrijving)|
|Eigenschap van|[Afspraak](#TAfspraak)|
|Type|[afsparakbeschrijving](#Tafsparakbeschrijving)|

### afspraaknaam {#TAfspraak-afspraaknaam}

|{: .def}||
|-|-|
|Eigenschap van|[Afspraak](#TAfspraak)|
|Type|[afspraaknaam](#Tafspraaknaam)|

## Bedrijfsfunctie {#TBedrijfsfunctie}

|{: .def}||
|-|-|
|Begrip|[Bedrijfsfunctie](#bedrijfsfunctie)|
|Kenmerken|[bedrijfsfunctienaam](#TBedrijfsfunctie-bedrijfsfunctienaam)|
|Rollen|[[Bedrijfsfunctie]  is verantwoordelijk voor  [Deelprocestype]](#TBedrijfsfunctie-is-verantwoordelijk-voor-deelprocestype)|

### bedrijfsfunctienaam {#TBedrijfsfunctie-bedrijfsfunctienaam}

|{: .def}||
|-|-|
|Eigenschap van|[Bedrijfsfunctie](#TBedrijfsfunctie)|
|Type|[bedrijfsfunctienaam](#Tbedrijfsfunctienaam)|

## Bedrijfsprocestype {#TBedrijfsprocestype}

|{: .def}||
|-|-|
|Supertype|[Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Toelichting|Bedrijfsprocestype  [Organisatorische activiteit](#TOrganisatorische_activiteit)|

## Begrip {#TBegrip}

|{: .def}||
|-|-|
|Begrip|[Begrip](#begrip)|
|Toelichting|begrippenkader  [Begrippenkader](#TBegrippenkader)  definieert Term  [voorkeursterm](#TBegrip.voorkeursterm)|
|Kenmerken|[Begripsdefinitie](#TBegripsdefinitie), [voorkeursterm](#TBegrip-voorkeursterm)|
|Rollen|[Begrip in relatie met Begrippenkader](#TBegrip-Begrippenkader)|
|Relatie met|[ [Begrip]  definieert normatieve betekenis van  [Gegevenstype]](#TNormatieve-betekenis-van-gegevenstype)|

### voorkeursterm {#TBegrip-voorkeursterm}

|{: .def}||
|-|-|
|Begrip|[Voorkeursterm](#voorkeursterm)|
|Eigenschap van|[Begrip](#TBegrip)|
|Type|CharacterString|

### Begripsdefinitie {#TBegripsdefinitie}

|{: .def}||
|-|-|
|Toelichting|[Begrip](#TBegrip)  met verwoording van de betekenis van het begrip als volgt:  [definitie](#Tdefinitie)|
|Eigenschap van|[Begrip](#TBegrip)|
|Type|[definitie](#Tdefinitie)|

## Begrippenkader {#TBegrippenkader}

|{: .def}||
|-|-|
|Begrip|[Begrippenkader](#begrippenkader)|
|Toelichting|Er is een begrippenkader met code  [begrippenkadercode](#TBegrippenkader.begrippenkadercode)|
|Kenmerken|[Begrippenkader naam](#TBegrippenkader-naam), [Begrippenkader toelichting](#TBegrippenkader-toelichting), [Begrippenkader versie](#TBegrippenkader-versie), [Begrippenkader versiedatum](#TBegrippenkader-versiedatum), [begrippenkadercode](#TBegrippenkader-begrippenkadercode)|
|Relatie met|[Begrip in relatie met Begrippenkader](#TBegrip-Begrippenkader)|

### begrippenkadercode {#TBegrippenkader-begrippenkadercode}

|{: .def}||
|-|-|
|Eigenschap van|[Begrippenkader](#TBegrippenkader)|
|Type|CharacterString|

### Begrippenkader versiedatum {#TBegrippenkader-versiedatum}

|{: .def}||
|-|-|
|Toelichting|begrippenkader  [Begrippenkader](#TBegrippenkader)  heeft versiedatum  [begrippenkaderversiedatum](#Tbegrippenkaderversiedatum)|
|Eigenschap van|[Begrippenkader](#TBegrippenkader)|
|Type|[begrippenkaderversiedatum](#Tbegrippenkaderversiedatum)|

### Begrippenkader versie {#TBegrippenkader-versie}

|{: .def}||
|-|-|
|Toelichting|begrippenkader  [Begrippenkader](#TBegrippenkader)  heeft versienummer  [begrippenkaderversienummer](#Tbegrippenkaderversienummer)|
|Eigenschap van|[Begrippenkader](#TBegrippenkader)|
|Type|[begrippenkaderversienummer](#Tbegrippenkaderversienummer)|

### Begrippenkader toelichting {#TBegrippenkader-toelichting}

|{: .def}||
|-|-|
|Toelichting|begrippenkader  [Begrippenkader](#TBegrippenkader)  heeft de volgende toelichting:  [begrippenkadertoelichting](#Tbegrippenkadertoelichting)|
|Eigenschap van|[Begrippenkader](#TBegrippenkader)|
|Type|[begrippenkadertoelichting](#Tbegrippenkadertoelichting)|

### Begrippenkader naam {#TBegrippenkader-naam}

|{: .def}||
|-|-|
|Toelichting|begrippenkader  [Begrippenkader](#TBegrippenkader)  heet  [begrippenkadernaam](#Tbegrippenkadernaam)|
|Eigenschap van|[Begrippenkader](#TBegrippenkader)|
|Type|[begrippenkadernaam](#Tbegrippenkadernaam)|

## Betrokkene {#TBetrokkene}

|{: .def}||
|-|-|
|Begrip|[Betrokkene](#betrokkene)|
|Kenmerken|[betrokkene naam](#TBetrokkene-betrokkene-naam)|
|Relatie met|[[Betrokkene]  bij  [Gegevensverwerking]](#TBetrokkene-bij-Gegevensverwerking)|

### betrokkene naam {#TBetrokkene-betrokkene-naam}

|{: .def}||
|-|-|
|Eigenschap van|[Betrokkene](#TBetrokkene)|
|Type|CharacterString|

## Classificatie {#TClassificatie}

|{: .def}||
|-|-|
|Begrip|[Classificatie](#classificatie)|
|Subtype(s)|[Classificatie Strafvorderlijke Gegevens](#TClassificatie-Strafvorderlijke-Gegevens), [Classificatie Vitaal Belang](#TClassificatie-Vitaal-Belang), [Classificatie Rubriceringsniveau](#TClassificatie-Rubriceringsniveau), [Classificatie Verantwoordingsbelang](#TClassificatie-Verantwoordingsbelang), [Classificatie Gerechtelijke Strafgegevens](#TClassificatie-Gerechtelijke-Strafgegevens), [Classificatie Tenuitvoerleggingsgegevens](#TClassificatie-Tenuitvoerleggingsgegevens), [Classificatie BIV Beschikbaarheid](#TClassificatie-BIV-Beschikbaarheid), [Classificatie Politiegegevens](#TClassificatie-Politiegegevens), [Classificatie BIV Integriteit](#TClassificatie-BIV-Integriteit), [Classificatie Persoonsgegevens](#TClassificatie-Persoonsgegevens), [Classificatie Basisbeveiligingsniveau (BBN)](#TClassificatie-Basisbeveiligingsniveau-BBN), [Classificatie Justitiële Gegevens](#TClassificatie-Justiti-le-Gegevens), [Classificatie BIV Vertrouwelijkheid](#TClassificatie-BIV-Vertrouwelijkheid), [Classificatie AKI-gegevens](#TClassificatie-AKI-gegevens), [Classificatie Continuïteitsbelang](#TClassificatie-Continu-teitsbelang)|
|Toelichting|Classificatie  [classificatie id](#TClassificatie.classificatie_id)  bestaat|
|Kenmerken|[classificatie id](#TClassificatie-classificatie-id)|
|Rollen|[[Classificatie]  is een  [Classificatietype]](#TClassificatie-heeft-classificatietype)|
|Relatie met|[Gegevensset heeft Classificatie in relatie met Classificatie](#TGegevensset-heeft-Classificatie-Classificatie), [[Gegevenstype]  heeft classificatie  [Classificatie]](#TGegevenstype-heeft-Classificatie), [[Gegevensverwerking]  heeft  [Classificatie]](#TGegevensverwerking-heeft-Classificatie), [[Organisatorische activiteit]  heeft  [Classificatie]](#TProcesclassificatie)|

### classificatie id {#TClassificatie-classificatie-id}

|{: .def}||
|-|-|
|Eigenschap van|[Classificatie](#TClassificatie)|
|Type|CharacterString|

## Classificatie AKI-gegevens {#TClassificatie-AKI-gegevens}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|classificatie AKI-gegevens  [Classificatie](#TClassificatie)|
|Kenmerken|[Classificatie AKI-gegevens waarde](#TClassificatie-AKI-gegevens-waarde)|
|Rollen|[[Classificatie AKI-gegevens]  en heeft een geregistreerd algoritme  [Geregistreerd Algoritme]](#TBij-AKI-Classificatie-hoort-Geregistreerd-Algoritme)|

### Classificatie AKI-gegevens waarde {#TClassificatie-AKI-gegevens-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie AKI-gegevens](#TClassificatie_AKI-gegevens)  heeft waarde  [classificatie_akigegevens_waarde](#Tclassificatie_akigegevens_waarde)|
|Eigenschap van|[Classificatie AKI-gegevens](#TClassificatie-AKI-gegevens)|
|Type|[classificatie_akigegevens_waarde](#Tclassificatie-akigegevens-waarde)|
|Mogelijke waarden|ja, onaanvaardbaar risico; ja, specifiek risico; ja, hoog risico; bevat geen AKI-gegevens; ja, minimaal of geen risico|

## Classificatie BIV Beschikbaarheid {#TClassificatie-BIV-Beschikbaarheid}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|Classificatie BIV Beschikbaarheid  [Classificatie](#TClassificatie)|
|Kenmerken|[Classificatie BIV Beschikbaarheid waarde](#TClassificatie-BIV-Beschikbaarheid-waarde)|

### Classificatie BIV Beschikbaarheid waarde {#TClassificatie-BIV-Beschikbaarheid-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie BIV Beschikbaarheid](#TClassificatie_BIV_Beschikbaarheid)  heeft waarde  [classificatie_biv_beschikbaarheid_waarde](#Tclassificatie_biv_beschikbaarheid_waarde)|
|Eigenschap van|[Classificatie BIV Beschikbaarheid](#TClassificatie-BIV-Beschikbaarheid)|
|Type|[classificatie_biv_beschikbaarheid_waarde](#Tclassificatie-biv-beschikbaarheid-waarde)|
|Mogelijke waarden|hoog-3; laag-1; midden-2|

## Classificatie BIV Integriteit {#TClassificatie-BIV-Integriteit}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|Classificatie BIV Integriteit  [Classificatie](#TClassificatie)|
|Kenmerken|[Classificatie BIV Integriteit waarde](#TClassificatie-BIV-Integriteit-waarde)|

### Classificatie BIV Integriteit waarde {#TClassificatie-BIV-Integriteit-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie BIV Integriteit](#TClassificatie_BIV_Integriteit)  heeft waarde  [classificatie_biv_integriteit_waarde](#Tclassificatie_biv_integriteit_waarde)|
|Eigenschap van|[Classificatie BIV Integriteit](#TClassificatie-BIV-Integriteit)|
|Type|[classificatie_biv_integriteit_waarde](#Tclassificatie-biv-integriteit-waarde)|
|Mogelijke waarden|hoog-3; laag-1; midden-2|

## Classificatie BIV Vertrouwelijkheid {#TClassificatie-BIV-Vertrouwelijkheid}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|Classificatie BIV Vertrouwelijkheid  [Classificatie](#TClassificatie)|
|Kenmerken|[Classificatie BIV Vertrouwelijkheid waarde](#TClassificatie-BIV-Vertrouwelijkheid-waarde)|

### Classificatie BIV Vertrouwelijkheid waarde {#TClassificatie-BIV-Vertrouwelijkheid-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie BIV Vertrouwelijkheid](#TClassificatie_BIV_Vertrouwelijkheid)  heeft waarde  [classificatie_biv_vertrouwelijkheid_waarde](#Tclassificatie_biv_vertrouwelijkheid_waarde)|
|Eigenschap van|[Classificatie BIV Vertrouwelijkheid](#TClassificatie-BIV-Vertrouwelijkheid)|
|Type|[classificatie_biv_vertrouwelijkheid_waarde](#Tclassificatie-biv-vertrouwelijkheid-waarde)|
|Mogelijke waarden|hoog-3; midden-2; laag-1|

## Classificatie Basisbeveiligingsniveau (BBN) {#TClassificatie-Basisbeveiligingsniveau-BBN}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|Classificatie Vastgesteld Basisbeveiligingsniveau (BBN)  [Classificatie](#TClassificatie)|
|Kenmerken|[Classificatie Basisbeveiligingsniveau (BBN) waarde](#TClassificatie-Basisbeveiligingsniveau-BBN-waarde)|

### Classificatie Basisbeveiligingsniveau (BBN) waarde {#TClassificatie-Basisbeveiligingsniveau-BBN-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Basisbeveiligingsniveau (BBN)](#TClassificatie_Basisbeveiligingsniveau__BBN_)  heeft waarde  [classificatie_bbn_waarde](#Tclassificatie_bbn_waarde)|
|Eigenschap van|[Classificatie Basisbeveiligingsniveau (BBN)](#TClassificatie-Basisbeveiligingsniveau-BBN)|
|Type|[classificatie_bbn_waarde](#Tclassificatie-bbn-waarde)|
|Mogelijke waarden|BBN2; BBN3; BBN1|

## Classificatie Continuïteitsbelang {#TClassificatie-Continu-teitsbelang}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Kenmerken|[Classificatie Continuïteitsbelang waarde](#TClassificatie-Continu-teitsbelang-waarde)|

### Classificatie Continuïteitsbelang waarde {#TClassificatie-Continu-teitsbelang-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Continuïteitsbelang](#TClassificatie_Continu_teitsbelang)  heeft waarde  [classificatie_continuiteitsbelang_waarde](#Tclassificatie_continuiteitsbelang_waarde)|
|Eigenschap van|[Classificatie Continuïteitsbelang](#TClassificatie-Continu-teitsbelang)|
|Type|[classificatie_continuiteitsbelang_waarde](#Tclassificatie-continuiteitsbelang-waarde)|
|Mogelijke waarden|Essentieel; Kritiek; Niet kritiek; Ondersteunend|

## Classificatie Gerechtelijke Strafgegevens {#TClassificatie-Gerechtelijke-Strafgegevens}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|Classificatie Gerechtelijke Strafgegevens  [Classificatie](#TClassificatie)|
|Kenmerken|[Classificatie Gerechtelijke Strafgegevens Waarde](#TClassificatie-Gerechtelijke-Strafgegevens-Waarde)|

### Classificatie Gerechtelijke Strafgegevens Waarde {#TClassificatie-Gerechtelijke-Strafgegevens-Waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Gerechtelijke Strafgegevens](#TClassificatie_Gerechtelijke_Strafgegevens)  [classificatie_gerechtelijkestrafgegevens_waarde](#Tclassificatie_gerechtelijkestrafgegevens_waarde)|
|Eigenschap van|[Classificatie Gerechtelijke Strafgegevens](#TClassificatie-Gerechtelijke-Strafgegevens)|
|Type|[classificatie_gerechtelijkestrafgegevens_waarde](#Tclassificatie-gerechtelijkestrafgegevens-waarde)|
|Mogelijke waarden|bevat gerechtelijke strafgegevens; bevat geen gerechtelijke strafgegevens|

## Classificatie Justitiële Gegevens {#TClassificatie-Justiti-le-Gegevens}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|Classificatie Justitie- en Strafvordelijke gegevens  [Classificatie](#TClassificatie)|
|Kenmerken|[Betrokkenen bij Justitiële Gegevens](#TBetrokkenen-bij-Justiti-le-Gegevens), [Classificatie Justitiële Gegevens waarde](#TClassificatie-Justiti-le-Gegevens-waarde)|

### Betrokkenen bij Justitiële Gegevens {#TBetrokkenen-bij-Justiti-le-Gegevens}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Justitiële Gegevens](#TClassificatie_Justiti_le_Gegevens)  heeft categorie betrokkenen  [categorie_betrokkenen_justitiegegevens](#Tcategorie_betrokkenen_justitiegegevens)|
|Eigenschap van|[Classificatie Justitiële Gegevens](#TClassificatie-Justiti-le-Gegevens)|
|Type|[categorie_betrokkenen_justitiegegevens](#Tcategorie-betrokkenen-justitiegegevens)|
|Mogelijke waarden|veroordeelde personen; van rechtsvervolging ontslagen personen; vrijgesproken personen|

### Classificatie Justitiële Gegevens waarde {#TClassificatie-Justiti-le-Gegevens-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Justitiële Gegevens](#TClassificatie_Justiti_le_Gegevens)  [classificatie_justitiegegevens_waarde](#Tclassificatie_justitiegegevens_waarde)|
|Eigenschap van|[Classificatie Justitiële Gegevens](#TClassificatie-Justiti-le-Gegevens)|
|Type|[classificatie_justitiegegevens_waarde](#Tclassificatie-justitiegegevens-waarde)|
|Mogelijke waarden|bevat justitiële gegevens; bevat geen justitiële gegevens|

## Classificatie Persoonsgegevens {#TClassificatie-Persoonsgegevens}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Subtype(s)|[Classificatie Type Persoonsgegevens](#TClassificatie-Type-Persoonsgegevens)|
|Kenmerken|[Classificatie Persoonsgegevens Aanwezig](#TClassificatie-Persoonsgegevens-Aanwezig)|

### Classificatie Persoonsgegevens Aanwezig {#TClassificatie-Persoonsgegevens-Aanwezig}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Persoonsgegevens](#TClassificatie_Persoonsgegevens)  [classificatie_persoonsgegevens_aanwezig](#Tclassificatie_persoonsgegevens_aanwezig)|
|Eigenschap van|[Classificatie Persoonsgegevens](#TClassificatie-Persoonsgegevens)|
|Type|[classificatie_persoonsgegevens_aanwezig](#Tclassificatie-persoonsgegevens-aanwezig)|
|Mogelijke waarden|bevat geen persoonsgegevens; bevat persoonsgegevens|

## Classificatie Politiegegevens {#TClassificatie-Politiegegevens}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|Classificatie Politiegegevens  [Classificatie](#TClassificatie)|
|Kenmerken|[Betrokkenen bij Politiegegevens](#TBetrokkenen-bij-Politiegegevens), [Classificatie Politiegegevens Waarde](#TClassificatie-Politiegegevens-Waarde)|

### Betrokkenen bij Politiegegevens {#TBetrokkenen-bij-Politiegegevens}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Politiegegevens](#TClassificatie_Politiegegevens)  heeft categorie betrokkenen  [categorie_betrokkenen_strafvorderlijkegegevens](#Tcategorie_betrokkenen_strafvorderlijkegegevens)|
|Eigenschap van|[Classificatie Politiegegevens](#TClassificatie-Politiegegevens)|
|Type|[categorie_betrokkenen_strafvorderlijkegegevens](#Tcategorie-betrokkenen-strafvorderlijkegegevens)|
|Mogelijke waarden|getuigen, informanten of contacten verdachten/daders; mogelijke of huidige slachtoffers; veroordeelde daders; verdachte personen|

### Classificatie Politiegegevens Waarde {#TClassificatie-Politiegegevens-Waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Politiegegevens](#TClassificatie_Politiegegevens)  heeft waarde  [classificatie_politiegegevens_waarde](#Tclassificatie_politiegegevens_waarde)|
|Eigenschap van|[Classificatie Politiegegevens](#TClassificatie-Politiegegevens)|
|Type|[classificatie_politiegegevens_waarde](#Tclassificatie-politiegegevens-waarde)|
|Mogelijke waarden|bevat bijzondere politiegegevens; bevat gewone politiegegevens; bevat geen politiegegevens|

## Classificatie Rubriceringsniveau {#TClassificatie-Rubriceringsniveau}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|Classificatie Te Beschermen Belang  [Classificatie](#TClassificatie)|
|Kenmerken|[Classificatie Rubriceringsniveau waarde](#TClassificatie-Rubriceringsniveau-waarde)|

### Classificatie Rubriceringsniveau waarde {#TClassificatie-Rubriceringsniveau-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Rubriceringsniveau](#TClassificatie_Rubriceringsniveau)  heeft waarde  [classificatie_rubriceringsniveau_waarde](#Tclassificatie_rubriceringsniveau_waarde)|
|Eigenschap van|[Classificatie Rubriceringsniveau](#TClassificatie-Rubriceringsniveau)|
|Type|[classificatie_rubriceringsniveau_waarde](#Tclassificatie-rubriceringsniveau-waarde)|
|Mogelijke waarden|staatsgeheim CONFIDENTIEEL; staatsgeheim GEHEIM; ongerubriceerd; departementaal VERTROUWELIJK; staatsgeheim ZEER GEHEIM|

## Classificatie Strafvorderlijke Gegevens {#TClassificatie-Strafvorderlijke-Gegevens}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|Classificatie Strafvorderlijke Gegevens  [Classificatie](#TClassificatie)|
|Kenmerken|[Betrokkenen bij Strafvorderlijke Gegevens](#TBetrokkenen-bij-Strafvorderlijke-Gegevens), [Classificatie Strafvorderlijke Gegevens waarde](#TClassificatie-Strafvorderlijke-Gegevens-waarde)|

### Betrokkenen bij Strafvorderlijke Gegevens {#TBetrokkenen-bij-Strafvorderlijke-Gegevens}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Strafvorderlijke Gegevens](#TClassificatie_Strafvorderlijke_Gegevens)  heeft categorie betrokkenen  [categorie_betrokkenen_strafvorderlijkegegevens](#Tcategorie_betrokkenen_strafvorderlijkegegevens)|
|Eigenschap van|[Classificatie Strafvorderlijke Gegevens](#TClassificatie-Strafvorderlijke-Gegevens)|
|Type|[categorie_betrokkenen_strafvorderlijkegegevens](#Tcategorie-betrokkenen-strafvorderlijkegegevens)|
|Mogelijke waarden|getuigen, informanten of contacten verdachten/daders; mogelijke of huidige slachtoffers; veroordeelde daders; verdachte personen|

### Classificatie Strafvorderlijke Gegevens waarde {#TClassificatie-Strafvorderlijke-Gegevens-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Strafvorderlijke Gegevens](#TClassificatie_Strafvorderlijke_Gegevens)  [classificatie_strafvorderlijkegegevens_waarde](#Tclassificatie_strafvorderlijkegegevens_waarde)|
|Eigenschap van|[Classificatie Strafvorderlijke Gegevens](#TClassificatie-Strafvorderlijke-Gegevens)|
|Type|[classificatie_strafvorderlijkegegevens_waarde](#Tclassificatie-strafvorderlijkegegevens-waarde)|
|Mogelijke waarden|bevat strafvorderlijke gegevens; bevat geen strafvorderlijke gegevens|

## Classificatie Tenuitvoerleggingsgegevens {#TClassificatie-Tenuitvoerleggingsgegevens}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|Classificatie Tenuitvoerleggingsgegevens  [Classificatie](#TClassificatie)|
|Kenmerken|[Classificatie Tenuitvoerleggingsgegevens Waarde](#TClassificatie-Tenuitvoerleggingsgegevens-Waarde)|

### Classificatie Tenuitvoerleggingsgegevens Waarde {#TClassificatie-Tenuitvoerleggingsgegevens-Waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Tenuitvoerleggingsgegevens](#TClassificatie_Tenuitvoerleggingsgegevens)  [classificatie_tenuitvoerleggingsgegevens_waarde](#Tclassificatie_tenuitvoerleggingsgegevens_waarde)|
|Eigenschap van|[Classificatie Tenuitvoerleggingsgegevens](#TClassificatie-Tenuitvoerleggingsgegevens)|
|Type|[classificatie_tenuitvoerleggingsgegevens_waarde](#Tclassificatie-tenuitvoerleggingsgegevens-waarde)|
|Mogelijke waarden|bevat tenuitvoerleggingsgegevens; bevat geen tenuitvoerleggingsgegevens|

## Classificatie Type Bijzondere Persoonsgegevens {#TClassificatie-Type-Bijzondere-Persoonsgegevens}

|{: .def}||
|-|-|
|Supertype|[Classificatie Type Persoonsgegevens](#TClassificatie-Type-Persoonsgegevens)|
|Toelichting|classificatie Bijzondere Persoonsgegevens als onderdeel van  [Classificatie Type Persoonsgegevens](#TClassificatie_Type_Persoonsgegevens)|
|Kenmerken|[Classificatie Type Bijzondere Persoonsgegevens waarde](#TClassificatie-Type-Bijzondere-Persoonsgegevens-waarde)|

### Classificatie Type Bijzondere Persoonsgegevens waarde {#TClassificatie-Type-Bijzondere-Persoonsgegevens-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Type Bijzondere Persoonsgegevens](#TClassificatie_Type_Bijzondere_Persoonsgegevens)  bevat  [classificatie_type_bpg_waarde](#Tclassificatie_type_bpg_waarde)|
|Eigenschap van|[Classificatie Type Bijzondere Persoonsgegevens](#TClassificatie-Type-Bijzondere-Persoonsgegevens)|
|Type|[classificatie_type_bpg_waarde](#Tclassificatie-type-bpg-waarde)|
|Mogelijke waarden|biometrische gegevens met het oog op de unieke identificatie van een persoon; genetische gegevens; gegevens over politieke opvattingen; gegevens over ras of etnische afkomst; gegevens over religieuze of levensbeschouwelijke overtuigingen; gegevens over lidmaatschap van een vakbond; gegevens over iemands seksueel gedrag of seksuele gerichtheid; gegevens over gezondheid|

## Classificatie Type Persoonsgegevens {#TClassificatie-Type-Persoonsgegevens}

|{: .def}||
|-|-|
|Supertype|[Classificatie Persoonsgegevens](#TClassificatie-Persoonsgegevens)|
|Subtype(s)|[Classificatie Type Bijzondere Persoonsgegevens](#TClassificatie-Type-Bijzondere-Persoonsgegevens)|
|Toelichting|classificatie Persoonsgegevens  [Classificatie Persoonsgegevens](#TClassificatie_Persoonsgegevens)|
|Kenmerken|[Classificatie Type Persoonsgegevens Waarde](#TClassificatie-Type-Persoonsgegevens-Waarde)|

### Classificatie Type Persoonsgegevens Waarde {#TClassificatie-Type-Persoonsgegevens-Waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Type Persoonsgegevens](#TClassificatie_Type_Persoonsgegevens)  heeft waarde  [classificatie_type_pg_waarde](#Tclassificatie_type_pg_waarde)|
|Eigenschap van|[Classificatie Type Persoonsgegevens](#TClassificatie-Type-Persoonsgegevens)|
|Type|[classificatie_type_pg_waarde](#Tclassificatie-type-pg-waarde)|
|Mogelijke waarden|bevat nationale identificatienummers; bevat gewone persoonsgegevens; bevat strafrechtelijke persoonsgegevens; bevat gevoelige persoonsgegevens; bevat bijzondere persoonsgegevens|

## Classificatie Verantwoordingsbelang {#TClassificatie-Verantwoordingsbelang}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|classificatie Verantwoordingsbelang  [Classificatie](#TClassificatie)|
|Kenmerken|[Classificatie Verantwoordingsbelang heeft context](#TClassificatie-Verantwoordingsbelang-heeft-context), [Classificatie Verantwoordingsbelang waarde](#TClassificatie-Verantwoordingsbelang-waarde)|

### Classificatie Verantwoordingsbelang waarde {#TClassificatie-Verantwoordingsbelang-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Verantwoordingsbelang](#TClassificatie_Verantwoordingsbelang)  [classificatie_verantwbelang_waarde](#Tclassificatie_verantwbelang_waarde)|
|Eigenschap van|[Classificatie Verantwoordingsbelang](#TClassificatie-Verantwoordingsbelang)|
|Type|[classificatie_verantwbelang_waarde](#Tclassificatie-verantwbelang-waarde)|
|Mogelijke waarden|ja, moet tijdelijk worden bewaard; ja, moet blijvend worden bewaard; geen verantwoordingsbelang; ja, de termijn is afhankelijk van de context|

### Classificatie Verantwoordingsbelang heeft context {#TClassificatie-Verantwoordingsbelang-heeft-context}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Verantwoordingsbelang](#TClassificatie_Verantwoordingsbelang)  heeft  [classificatie_verantwoordingsbelang_context](#Tclassificatie_verantwoordingsbelang_context)|
|Eigenschap van|[Classificatie Verantwoordingsbelang](#TClassificatie-Verantwoordingsbelang)|
|Type|[classificatie_verantwoordingsbelang_context](#Tclassificatie-verantwoordingsbelang-context)|

## Classificatie Vitaal Belang {#TClassificatie-Vitaal-Belang}

|{: .def}||
|-|-|
|Supertype|[Classificatie](#TClassificatie)|
|Toelichting|Classificatie Vitaal Belang  [Classificatie](#TClassificatie)|
|Kenmerken|[Classificatie Vitaal Belang waarde](#TClassificatie-Vitaal-Belang-waarde)|

### Classificatie Vitaal Belang waarde {#TClassificatie-Vitaal-Belang-waarde}

|{: .def}||
|-|-|
|Toelichting|[Classificatie Vitaal Belang](#TClassificatie_Vitaal_Belang)  heeft waarde  [classificatie_vitaalbelang_waarde](#Tclassificatie_vitaalbelang_waarde)|
|Eigenschap van|[Classificatie Vitaal Belang](#TClassificatie-Vitaal-Belang)|
|Type|[classificatie_vitaalbelang_waarde](#Tclassificatie-vitaalbelang-waarde)|
|Mogelijke waarden|een vitaal belang; geen vitaal belang|

## Classificatietype {#TClassificatietype}

|{: .def}||
|-|-|
|Toelichting|Er is een classificatietype genaamd  [classificatietypenaam](#Tclassificatietypenaam)|
|Kenmerken|[Classificatietype van Classificatiesoort](#TClassificatietype-van-Classificatiesoort), [classificatietypenaam](#TClassificatietype-classificatietypenaam)|
|Relatie met|[[Classificatie]  is een  [Classificatietype]](#TClassificatie-heeft-classificatietype)|

### Classificatietype van Classificatiesoort {#TClassificatietype-van-Classificatiesoort}

|{: .def}||
|-|-|
|Toelichting|[Classificatietype](#TClassificatietype)  hoort bij  [classificatiesoortnaam](#Tclassificatiesoortnaam)|
|Eigenschap van|[Classificatietype](#TClassificatietype)|
|Type|[classificatiesoortnaam](#Tclassificatiesoortnaam)|
|Mogelijke waarden|Verwerkingsbelang; Gegevensclassificatie; Gegevenskenmerk|

### classificatietypenaam {#TClassificatietype-classificatietypenaam}

|{: .def}||
|-|-|
|Eigenschap van|[Classificatietype](#TClassificatietype)|
|Type|[classificatietypenaam](#Tclassificatietypenaam)|
|Mogelijke waarden|Classificatie BIV Integriteit; Classificatie BIV Beschikbaarheid; Classificatie Politiegegevens; Classificatie BIV Vertrouwelijkheid; Classificatie Gerechtelijke Strafgegevens; Classificatie Vitaal Belang; Classificatie Rubriceringsniveau; Classificatie Tenuitvoerleggingsgegevens; Classificatie Continuïteitsbelang; Classificatie Verantwoordingsbelang; Classificatie Strafvorderlijke Gegevens; Classificatie Justitiële Gegevens; Classificatie Basisbeveiligingsniveau (BBN); Classificatie Persoonsgegevens; Classificatie AKI-gegevens|

## DPIA {#TDPIA}

|{: .def}||
|-|-|
|Subtype(s)|[DPIA met geautomatiseerde besluitvorming](#TDPIA-met-geautomatiseerde-besluitvorming)|
|Kenmerken|[dpia code](#TDPIA-dpia-code)|
|Rollen|[[DPIA]  heeft betrekking op  [Gegevensverwerking persoonsgegevens]](#TDPIA-heeft-betrekking-op-Gegevensverwerking), [[DPIA]  voor  [Organisatorische activiteit persoonsgegevens]](#TDPIA-voor-organisatorische-activiteit)|

### dpia code {#TDPIA-dpia-code}

|{: .def}||
|-|-|
|Eigenschap van|[DPIA](#TDPIA)|
|Type|CharacterString|

## DPIA met geautomatiseerde besluitvorming {#TDPIA-met-geautomatiseerde-besluitvorming}

|{: .def}||
|-|-|
|Supertype|[DPIA](#TDPIA)|
|Toelichting|t.b.v.  [DPIA](#TDPIA)  is er sprake van (semi-)geautomatiseerde besluitvorming|

## Deelprocestype {#TDeelprocestype}

|{: .def}||
|-|-|
|Begrip|[Deelprocestype](#deelprocestype)|
|Kenmerken|[deelprocestypenaam](#TDeelprocestype-deelprocestypenaam)|
|Rollen|[[Deelprocestype]  bestaat uit  [Processtaptype]](#TDeelprocestype-bestaat-uit-Processtaptype)|
|Relatie met|[[Bedrijfsfunctie]  is verantwoordelijk voor  [Deelprocestype]](#TBedrijfsfunctie-is-verantwoordelijk-voor-deelprocestype), [[Organisatorische activiteit]  bestaat uit  [Deelprocestype]](#TOrganisatorische-Activiteit-bestaat-uit-Deelprocestype)|

### deelprocestypenaam {#TDeelprocestype-deelprocestypenaam}

|{: .def}||
|-|-|
|Eigenschap van|[Deelprocestype](#TDeelprocestype)|
|Type|[deelprocestypenaam](#Tdeelprocestypenaam)|

## Elementair gegeven {#TElementair-gegeven}

|{: .def}||
|-|-|
|Supertype|[Gegeven](#TGegeven)|
|Relatie met|[[Gegevensobject]  omvat  [Elementair gegeven]](#TGegevensobject-is-geheel-van-Elementaire-gegevens), [[Gegevenstype]  typeert gelijksoortig gegeven  [Elementair gegeven]](#TGegevenstype-typeert-Elementair-gegeven)|

## Gebruiksbeperking {#TGebruiksbeperking}

|{: .def}||
|-|-|
|Begrip|[Gebruiksbeperking](#gebruiksbeperking)|
|Kenmerken|[gebruiksbeperking beschrijving](#TGebruiksbeperking-gebruiksbeperking-beschrijving)|
|Rollen|[[Gebruiksbeperking]  van  [Gebruiksbeperkingssoort]](#TGebruiksbeperking-van-Gebruiksbeperkingssoort), [[Informatieobject]  heeft  [Gebruiksbeperking]](#TInformatieobject-heeft-Gebruiksbeperking)|

### gebruiksbeperking beschrijving {#TGebruiksbeperking-gebruiksbeperking-beschrijving}

|{: .def}||
|-|-|
|Eigenschap van|[Gebruiksbeperking](#TGebruiksbeperking)|
|Type|[gebruiksbeperking beschrijving](#Tgebruiksbeperking-beschrijving)|

## Gebruiksbeperkingssoort {#TGebruiksbeperkingssoort}

|{: .def}||
|-|-|
|Begrip|[Gebruiksbeperkingssoort](#gebruiksbeperkingssoort)|
|Kenmerken|[Gebruiksbeperkingssoort ID](#TGebruiksbeperkingssoort-Gebruiksbeperkingssoort-ID)|
|Relatie met|[[Gebruiksbeperking]  van  [Gebruiksbeperkingssoort]](#TGebruiksbeperking-van-Gebruiksbeperkingssoort)|

### Gebruiksbeperkingssoort ID {#TGebruiksbeperkingssoort-Gebruiksbeperkingssoort-ID}

|{: .def}||
|-|-|
|Eigenschap van|[Gebruiksbeperkingssoort](#TGebruiksbeperkingssoort)|
|Type|[Gebruiksbeperkingssoort ID](#TGebruiksbeperkingssoort-ID)|

## Gebruiksregime {#TGebruiksregime}

|{: .def}||
|-|-|
|Begrip|[Gebruiksregime](#gebruiksregime)|
|Supertype|[Juridisch regime](#TJuridisch-regime)|

## Gegeven {#TGegeven}

|{: .def}||
|-|-|
|Begrip|[Gegeven](#gegeven)|
|Subtype(s)|[Elementair gegeven](#TElementair-gegeven)|
|Toelichting|[vastgelegde uitspraak](#TGegeven.vastgelegde_uitspraak)  is een gegeven|
|Kenmerken|[vastgelegde uitspraak](#TGegeven-vastgelegde-uitspraak)|
|Relatie met|[[Informatieobject]  bevat  [Gegeven]](#TInformatieobject-is-een-geheel-van-Gegevens)|

### vastgelegde uitspraak {#TGegeven-vastgelegde-uitspraak}

|{: .def}||
|-|-|
|Eigenschap van|[Gegeven](#TGegeven)|
|Type|CharacterString|

## Gegevensbron {#TGegevensbron}

|{: .def}||
|-|-|
|Begrip|[Gegevensbron](#gegevensbron)|
|Kenmerken|[gegevensbronnaam](#TGegevensbron-gegevensbronnaam)|
|Rollen|[[Gegevensmiddelspecificatie]  bevind zich in  [Gegevensbron]](#TGegevensbron-voor-gegevensmiddel)|

### gegevensbronnaam {#TGegevensbron-gegevensbronnaam}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevensbron](#TGegevensbron)|
|Type|CharacterString|

## Gegevensdeling {#TGegevensdeling}

|{: .def}||
|-|-|
|Supertype|[Gegevensverwerking](#TGegevensverwerking)|
|Toelichting|bij gegevensdeling  [Gegevensverwerking](#TGegevensverwerking)  worden gegevens gedeeld tussen twee partijen|

## Gegevensmiddelspecificatie {#TGegevensmiddelspecificatie}

|{: .def}||
|-|-|
|Begrip|[Gegevensmiddelspecificatie](#gegevensmiddelspecificatie)|
|Toelichting|er is een gegevensmiddelspecificatie met code  [gegevensmiddelspecificatiecode](#TGegevensmiddelspecificatie.gegevensmiddelspecificatiecode)|
|Kenmerken|[Gegevensmiddelspecificatie beschrijving](#TGegevensmiddelspecificatie-beschrijving), [Gegevensmiddelspecificatie voor gegevensmiddeltype](#TGegevensmiddelspecificatie-voor-gegevensmiddeltype), [gegevensmiddelspecificatiecode](#TGegevensmiddelspecificatie-gegevensmiddelspecificatiecode)|
|Rollen|[gegevensmiddelspecificatie  [Gegevensmiddelspecificatie]  heeft technisch gegevensmodel  [Technisch Gegevensmodel]](#TGegevensmiddelspecificatie-omvat-Technisch-Gegevensmodel)|
|Relatie met|[[Gegevensmiddelspecificatie]  bevind zich in  [Gegevensbron]](#TGegevensbron-voor-gegevensmiddel), [[Gegevenssetspecificatie]  heeft  [Gegevensmiddelspecificatie]](#TGegevensmiddelspecificatie-omvat-Gegevenssetspecificatie)|

### Gegevensmiddelspecificatie beschrijving {#TGegevensmiddelspecificatie-beschrijving}

|{: .def}||
|-|-|
|Toelichting|Gegevensmiddelspecificatie  [Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)  beschrijft  [gegevensmiddelspecificatiebeschrijving](#Tgegevensmiddelspecificatiebeschrijving)|
|Eigenschap van|[Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)|
|Type|[gegevensmiddelspecificatiebeschrijving](#Tgegevensmiddelspecificatiebeschrijving)|

### gegevensmiddelspecificatiecode {#TGegevensmiddelspecificatie-gegevensmiddelspecificatiecode}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)|
|Type|CharacterString|

### Gegevensmiddelspecificatie voor gegevensmiddeltype {#TGegevensmiddelspecificatie-voor-gegevensmiddeltype}

|{: .def}||
|-|-|
|Toelichting|gegevensmiddel voor  [Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)  wordt geleverd in de vorm van een  [gegevensmiddeltype](#Tgegevensmiddeltype)|
|Eigenschap van|[Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)|
|Type|[gegevensmiddeltype](#Tgegevensmiddeltype)|

## Gegevensobject {#TGegevensobject}

|{: .def}||
|-|-|
|Supertype|[Informatieobject](#TInformatieobject)|
|Rollen|[[Gegevensobject]  omvat  [Elementair gegeven]](#TGegevensobject-is-geheel-van-Elementaire-gegevens)|

## Gegevensset {#TGegevensset}

|{: .def}||
|-|-|
|Begrip|[Gegevensset](#gegevensset)|
|Toelichting|er is een gegevensset met code  [gegevenssetcode](#Tgegevenssetcode)|
|Kenmerken|[gegevenssetcode](#TGegevensset-gegevenssetcode)|
|Rollen|[[Gegevensset]  bevat  [Gegevenstype]](#TGegevensset-bevat-gegevens-van-Gegevenstype), [gegevensset  [Gegevensset]  overlapt met gegevensset  [Gegevensset]](#TGerelateerde-gegevensset)|
|Relatie met|[Gegevensset heeft Classificatie in relatie met Gegevensset](#TGegevensset-heeft-Classificatie-Gegevensset), [[Gegevenssetspecificatie]  specificeert de inhoud van  [Gegevensset]](#TGegevenssetspecificatie-specificeert-Gegevensset), [[Informatieobject]  bevat  [Gegevensset]](#TInformatieobject-bevat-Gegevensset), [gegevensset  [Gegevensset]  overlapt met gegevensset  [Gegevensset]](#TGerelateerde-gegevensset)|

### gegevenssetcode {#TGegevensset-gegevenssetcode}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevensset](#TGegevensset)|
|Type|[gegevenssetcode](#Tgegevenssetcode)|

## Gegevensset heeft Classificatie {#TGegevensset-heeft-Classificatie}

|{: .def}||
|-|-|
|Toelichting|gegevensset  [Gegevensset](#TGegevensset)  heeft classificatie  [Classificatie](#TClassificatie)|
|Kenmerken|[Gegevensset heeft verantwoording voor gekozen Classificatie](#TGegevensset-heeft-verantwoording-voor-gekozen-Classificatie)|
|Rollen|[Gegevensset heeft Classificatie in relatie met Classificatie](#TGegevensset-heeft-Classificatie-Classificatie), [Gegevensset heeft Classificatie in relatie met Gegevensset](#TGegevensset-heeft-Classificatie-Gegevensset)|

### Gegevensset heeft verantwoording voor gekozen Classificatie {#TGegevensset-heeft-verantwoording-voor-gekozen-Classificatie}

|{: .def}||
|-|-|
|Toelichting|[Gegevensset heeft Classificatie](#TGegevensset_heeft_Classificatie) [verantwoording](#Tverantwoording)|
|Eigenschap van|[Gegevensset heeft Classificatie](#TGegevensset-heeft-Classificatie)|
|Type|[verantwoording](#Tverantwoording)|

## Gegevenssetspecificatie {#TGegevenssetspecificatie}

|{: .def}||
|-|-|
|Kenmerken|[gegevenssetspecificatienaam](#TGegevenssetspecificatie-gegevenssetspecificatienaam)|
|Rollen|[[Gegevenssetspecificatie]  heeft  [Gegevensmiddelspecificatie]](#TGegevensmiddelspecificatie-omvat-Gegevenssetspecificatie), [[Gegevenssetspecificatie]  heeft  [Logisch Gegevensmodel]](#TGegevenssetspecificatie-heeft-Logisch-Gegevensmodel), [[Gegevenssetspecificatie]  specificeert de inhoud van  [Gegevensset]](#TGegevenssetspecificatie-specificeert-Gegevensset), [[Gegevenssetspecificatie]  specificeert een deel van  [Informatieobjectsoort]](#TGegevenssetspecificatie-definieert-inhoud-van-Informatieobjectsoort)|
|Relatie met|[[Gegevensverwerking]  verwerkt gegevensset met  [Gegevenssetspecificatie]](#TGegevensverwerking-verwerkt-gespecificeerde-Gegevensset)|

### gegevenssetspecificatienaam {#TGegevenssetspecificatie-gegevenssetspecificatienaam}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevenssetspecificatie](#TGegevenssetspecificatie)|
|Type|[gegevenssetspecificatienaam](#Tgegevenssetspecificatienaam)|

## Gegevenstype {#TGegevenstype}

|{: .def}||
|-|-|
|Begrip|[Gegevenstype](#gegevenstype)|
|Subtype(s)|[Gegevenstype categorisch](#TGegevenstype-categorisch)|
|Toelichting|er is een Gegevenstype  [gegevenstype code](#TGegevenstype.gegevenstype_code);<br/>gegevenstype  [gegevenstype code](#TGegevenstype.gegevenstype_code)  bestaat|
|Kenmerken|[Waardetype gegevenstype](#TWaardetype-gegevenstype), [gegevenstype code](#TGegevenstype-gegevenstype-code)|
|Rollen|[ [Begrip]  definieert normatieve betekenis van  [Gegevenstype]](#TNormatieve-betekenis-van-gegevenstype), [[Gegevenstype]  heeft classificatie  [Classificatie]](#TGegevenstype-heeft-Classificatie), [[Gegevenstype]  typeert gelijksoortig gegeven  [Elementair gegeven]](#TGegevenstype-typeert-Elementair-gegeven), [[Gegevenstype]  wordt fysiek gerepresenteerd door  [Gegevensveld]](#TGegevenstypemapping)|
|Relatie met|[[Gegevensset]  bevat  [Gegevenstype]](#TGegevensset-bevat-gegevens-van-Gegevenstype), [logisch gegevensmodel  [Logisch Gegevensmodel]  bevat gegevenstype  [Gegevenstype]](#TLGM-bevat-Gegevenstype)|

### Waardetype gegevenstype {#TWaardetype-gegevenstype}

|{: .def}||
|-|-|
|Toelichting|het type van  [Gegevenstype](#TGegevenstype)  is  [waarde waardetype gegevenstype](#Twaarde_waardetype_gegevenstype)|
|Eigenschap van|[Gegevenstype](#TGegevenstype)|
|Type|[waarde waardetype gegevenstype](#Twaarde-waardetype-gegevenstype)|
|Mogelijke waarden|Decimal; Duration; List; Float; Byte; Boolean; Date; Blob; Integer; DateTime; Time; Double; Categorical; String|

### gegevenstype code {#TGegevenstype-gegevenstype-code}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevenstype](#TGegevenstype)|
|Type|CharacterString|

## Gegevenstype categorisch {#TGegevenstype-categorisch}

|{: .def}||
|-|-|
|Supertype|[Gegevenstype](#TGegevenstype)|
|Toelichting|Categorisch  [Gegevenstype](#TGegevenstype)|
|Kenmerken|[Waardebereik gegevenstype](#TWaardebereik-gegevenstype)|

### Waardebereik gegevenstype {#TWaardebereik-gegevenstype}

|{: .def}||
|-|-|
|Toelichting|de mogelijke waardes van  [Gegevenstype categorisch](#TGegevenstype_categorisch)  zijn  [waardes gegevenstype](#Twaardes_gegevenstype)|
|Eigenschap van|[Gegevenstype categorisch](#TGegevenstype-categorisch)|
|Type|[waardes gegevenstype](#Twaardes-gegevenstype)|

## Gegevensveld {#TGegevensveld}

|{: .def}||
|-|-|
|Begrip|[Gegevensveld](#gegevensveld)|
|Toelichting|Gegevensveld met ID  [gegevensveld id](#TGegevensveld.gegevensveld_id)  bestaat|
|Kenmerken|[gegevensveld id](#TGegevensveld-gegevensveld-id)|
|Relatie met|[[Gegevenstype]  wordt fysiek gerepresenteerd door  [Gegevensveld]](#TGegevenstypemapping), [technisch gegevensmodel  [Technisch Gegevensmodel]  bevat gegevensveld  [Gegevensveld]](#TGegevensveld-in-Technisch-Gegevensmodel)|

### gegevensveld id {#TGegevensveld-gegevensveld-id}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevensveld](#TGegevensveld)|
|Type|CharacterString|

## Gegevensverwerking {#TGegevensverwerking}

|{: .def}||
|-|-|
|Begrip|[Gegevensverwerking](#gegevensverwerking)|
|Subtype(s)|[Gegevensdeling](#TGegevensdeling), [Gegevensverwerking persoonsgegevens](#TGegevensverwerking-persoonsgegevens)|
|Kenmerken|[Gegevensverwerking heeft beschrijving](#TGegevensverwerking-heeft-beschrijving), [Gegevensverwerking heeft gegevensgebruikstype](#TGegevensverwerking-heeft-gegevensgebruikstype), [Gegevensverwerking heeft naam](#TGegevensverwerking-heeft-naam), [Gegevensverwerkingstype](#TGegevensverwerkingstype), [Verwerkingsdoeleinde gegevensverwerking](#TVerwerkingsdoeleinde-gegevensverwerking), [geautomatiseerde besluitvorming](#Tgeautomatiseerde-besluitvorming), [gegevensverwerking code](#TGegevensverwerking-gegevensverwerking-code)|
|Rollen|[[Aanvullend kader]  is van toepassing op  [Gegevensverwerking]](#TAanvullend-Kader-is-van-toepassing-op-Gegevensverwerking), [[Betrokkene]  bij  [Gegevensverwerking]](#TBetrokkene-bij-Gegevensverwerking), [[Gegevensverwerking]  heeft  [Classificatie]](#TGegevensverwerking-heeft-Classificatie), [[Gegevensverwerking]  verwerkt gegevens in organisatorische activiteit  [Organisatorische activiteit]](#TGegevensverwerking-bij-Organisatorische-Activiteit), [[Gegevensverwerking]  verwerkt gegevensset met  [Gegevenssetspecificatie]](#TGegevensverwerking-verwerkt-gespecificeerde-Gegevensset), [[Gegevensverwerking]  volgt  [Afspraak]](#TGebruiksafspraak)|
|Relatie met|[Juridisch regime in relatie met Gegevensverwerking](#TJuridisch-regime-Gegevensverwerking)|

### Verwerkingsdoeleinde gegevensverwerking {#TVerwerkingsdoeleinde-gegevensverwerking}

|{: .def}||
|-|-|
|Toelichting|[Gegevensverwerking](#TGegevensverwerking)  heeft als verwerkingsdoeleinde  [verwerkingsdoeleinde](#Tverwerkingsdoeleinde)|
|Eigenschap van|[Gegevensverwerking](#TGegevensverwerking)|
|Type|[verwerkingsdoeleinde](#Tverwerkingsdoeleinde)|

### gegevensverwerking code {#TGegevensverwerking-gegevensverwerking-code}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevensverwerking](#TGegevensverwerking)|
|Type|CharacterString|

### Gegevensverwerking heeft naam {#TGegevensverwerking-heeft-naam}

|{: .def}||
|-|-|
|Toelichting|[Gegevensverwerking](#TGegevensverwerking)  heet  [gegevensverwerking naam](#Tgegevensverwerking_naam)|
|Eigenschap van|[Gegevensverwerking](#TGegevensverwerking)|
|Type|[gegevensverwerking naam](#Tgegevensverwerking-naam)|

### Gegevensverwerking heeft gegevensgebruikstype {#TGegevensverwerking-heeft-gegevensgebruikstype}

|{: .def}||
|-|-|
|Toelichting|[Gegevensverwerking](#TGegevensverwerking) [gegevensgebruikstype](#Tgegevensgebruikstype)|
|Eigenschap van|[Gegevensverwerking](#TGegevensverwerking)|
|Type|[gegevensgebruikstype](#Tgegevensgebruikstype)|
|Mogelijke waarden|externe verantwoording; wetenschappelijk, statistisch en/of innovatief; intern gebruik|

### geautomatiseerde besluitvorming {#Tgeautomatiseerde-besluitvorming}

|{: .def}||
|-|-|
|Begrip|[Geautomatiseerde besluitvorming](#geautomatiseerde-besluitvorming)|
|Toelichting|t.b.v.  [Gegevensverwerking](#TGegevensverwerking)  is er  [wel/geen sprake van geautomatiseerde besluitvorming](#Twel_geen_sprake_van_geautomatiseerde_besluitvorming)|
|Eigenschap van|[Gegevensverwerking](#TGegevensverwerking)|
|Type|[wel/geen sprake van geautomatiseerde besluitvorming](#Twel-geen-sprake-van-geautomatiseerde-besluitvorming)|
|Mogelijke waarden|geen sprake van geautomatiseerde besluitvorming; sprake van geautomatiseerde besluitvorming|

### Gegevensverwerking heeft beschrijving {#TGegevensverwerking-heeft-beschrijving}

|{: .def}||
|-|-|
|Toelichting|[Gegevensverwerking](#TGegevensverwerking)  gaat over  [gegevensverwerking beschrijving](#Tgegevensverwerking_beschrijving)|
|Eigenschap van|[Gegevensverwerking](#TGegevensverwerking)|
|Type|[gegevensverwerking beschrijving](#Tgegevensverwerking-beschrijving)|

### Gegevensverwerkingstype {#TGegevensverwerkingstype}

|{: .def}||
|-|-|
|Begrip|[Gegevensverwerkingstype](#gegevensverwerkingstype)|
|Toelichting|gegevensverwerking  [Gegevensverwerking](#TGegevensverwerking)  heeft gegevensverwerkingstype  [gegevensverwerkingstypenaam](#Tgegevensverwerkingstypenaam)|
|Eigenschap van|[Gegevensverwerking](#TGegevensverwerking)|
|Type|[gegevensverwerkingstypenaam](#Tgegevensverwerkingstypenaam)|
|Mogelijke waarden|verwijderen; verstrekken; publiceren; transformeren; anonimiseren; archiveren; toegangsverlening; vernietigen; beëindigen; pseudonimiseren; creëren; raadplegen; verkrijgen; ontvangen; muteren; verzamelen; bewerken; beschikbaar stellen|

## Gegevensverwerking persoonsgegevens {#TGegevensverwerking-persoonsgegevens}

|{: .def}||
|-|-|
|Supertype|[Gegevensverwerking](#TGegevensverwerking)|
|Relatie met|[[DPIA]  heeft betrekking op  [Gegevensverwerking persoonsgegevens]](#TDPIA-heeft-betrekking-op-Gegevensverwerking)|

## Geregistreerd Algoritme {#TGeregistreerd-Algoritme}

|{: .def}||
|-|-|
|Toelichting|Er is een geregistreerd algoritme genaamd  [geregistreerdalgoritmenaam](#TGeregistreerd_Algoritme.geregistreerdalgoritmenaam)|
|Kenmerken|[Geregistreerd Algoritme heeft URL](#TGeregistreerd-Algoritme-heeft-URL), [geregistreerdalgoritmenaam](#TGeregistreerd-Algoritme-geregistreerdalgoritmenaam)|
|Relatie met|[[Classificatie AKI-gegevens]  en heeft een geregistreerd algoritme  [Geregistreerd Algoritme]](#TBij-AKI-Classificatie-hoort-Geregistreerd-Algoritme)|

### geregistreerdalgoritmenaam {#TGeregistreerd-Algoritme-geregistreerdalgoritmenaam}

|{: .def}||
|-|-|
|Eigenschap van|[Geregistreerd Algoritme](#TGeregistreerd-Algoritme)|
|Type|CharacterString|

### Geregistreerd Algoritme heeft URL {#TGeregistreerd-Algoritme-heeft-URL}

|{: .def}||
|-|-|
|Toelichting|[Geregistreerd Algoritme](#TGeregistreerd_Algoritme)  heeft registerURL  [geregistreerdalgoritmeurl](#Tgeregistreerdalgoritmeurl)|
|Eigenschap van|[Geregistreerd Algoritme](#TGeregistreerd-Algoritme)|
|Type|[geregistreerdalgoritmeurl](#Tgeregistreerdalgoritmeurl)|

## Grondslag van Organisatorische Activiteit {#TGrondslag-van-Organisatorische-Activiteit}

|{: .def}||
|-|-|
|Begrip|[Grondslag van Organisatorische Activiteit](#grondslag-van-organisatorische-activiteit)|
|Toelichting|[Organisatorische Doelstelling](#TOrganisatorische_Doelstelling)  van  [Organisatorische activiteit](#TOrganisatorische_activiteit)|
|Kenmerken|[Verantwoording voor Grondslag van Organische Activiteit](#TVerantwoording-voor-Grondslag-van-Organische-Activiteit)|
|Rollen|[Grondslag van Organisatorische Activiteit in relatie met Organisatorische Doelstelling](#TGrondslag-van-Organisatorische-Activiteit-Organisatorische-Doelstelling), [Grondslag van Organisatorische Activiteit in relatie met Organisatorische activiteit](#TGrondslag-van-Organisatorische-Activiteit-Organisatorische-activiteit)|

### Verantwoording voor Grondslag van Organische Activiteit {#TVerantwoording-voor-Grondslag-van-Organische-Activiteit}

|{: .def}||
|-|-|
|Toelichting|de motivatie voor  [Grondslag van Organisatorische Activiteit](#TGrondslag_van_Organisatorische_Activiteit)  is  [grondslagverantwoording](#Tgrondslagverantwoording)|
|Eigenschap van|[Grondslag van Organisatorische Activiteit](#TGrondslag-van-Organisatorische-Activiteit)|
|Type|[grondslagverantwoording](#Tgrondslagverantwoording)|

## Informatieobject {#TInformatieobject}

|{: .def}||
|-|-|
|Subtype(s)|[Gegevensobject](#TGegevensobject)|
|Toelichting|[Informatieobject identiteit](#TInformatieobject.Informatieobject_identiteit)  is een informatieobject;<br/>er is een informatieobject met naam  [Informatieobject identiteit](#TInformatieobject.Informatieobject_identiteit)|
|Kenmerken|[Informatieobject identiteit](#TInformatieobject-Informatieobject-identiteit)|
|Rollen|[[Informatieobject]  bevat  [Gegeven]](#TInformatieobject-is-een-geheel-van-Gegevens), [[Informatieobject]  bevat  [Gegevensset]](#TInformatieobject-bevat-Gegevensset), [[Informatieobject]  valt onder het openbaarheidsregime gedefinieerd in  [Wet- en Regelgeving]](#TOpenbaarheidsregime)|
|Relatie met|[[Informatieobject]  heeft  [Gebruiksbeperking]](#TInformatieobject-heeft-Gebruiksbeperking), [[Informatieobject]  is een soort  [Informatieobjectsoort]](#TInformatieobject-heeft-Informatieobjectsoort), [[Openbaarmakingsbeperkingbesluit]  voor  [Informatieobject]](#TOpenbaarmakingsbeperkingbesluit-voor-Informatieobject)|

### Informatieobject identiteit {#TInformatieobject-Informatieobject-identiteit}

|{: .def}||
|-|-|
|Eigenschap van|[Informatieobject](#TInformatieobject)|
|Type|CharacterString|

## Informatieobjectsoort {#TInformatieobjectsoort}

|{: .def}||
|-|-|
|Begrip|[Informatieobjectsoort](#informatieobjectsoort)|
|Kenmerken|[informatieobjectsoortnaam](#TInformatieobjectsoort-informatieobjectsoortnaam)|
|Rollen|[[Informatieobject]  is een soort  [Informatieobjectsoort]](#TInformatieobject-heeft-Informatieobjectsoort)|
|Relatie met|[Informatieobjectsoort in Organisatorische Activiteit in relatie met Informatieobjectsoort](#TInformatieobjectsoort-in-Organisatorische-Activiteit-Informatieobjectsoort), [[Gegevenssetspecificatie]  specificeert een deel van  [Informatieobjectsoort]](#TGegevenssetspecificatie-definieert-inhoud-van-Informatieobjectsoort)|

### informatieobjectsoortnaam {#TInformatieobjectsoort-informatieobjectsoortnaam}

|{: .def}||
|-|-|
|Eigenschap van|[Informatieobjectsoort](#TInformatieobjectsoort)|
|Type|[informatieobjectsoortnaam](#Tinformatieobjectsoortnaam)|

## Informatieobjectsoort in Organisatorische Activiteit {#TInformatieobjectsoort-in-Organisatorische-Activiteit}

|{: .def}||
|-|-|
|Toelichting|[Organisatorische activiteit](#TOrganisatorische_activiteit)  genereert  [Informatieobjectsoort](#TInformatieobjectsoort)|
|Rollen|[Informatieobjectsoort in Organisatorische Activiteit in relatie met Informatieobjectsoort](#TInformatieobjectsoort-in-Organisatorische-Activiteit-Informatieobjectsoort), [Informatieobjectsoort in Organisatorische Activiteit in relatie met Organisatorische activiteit](#TInformatieobjectsoort-in-Organisatorische-Activiteit-Organisatorische-activiteit)|
|Relatie met|[Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit in relatie met Informatieobjectsoort in Organisatorische Activiteit](#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit-Informatieobjectsoort-in-Organisatorische-Activiteit)|

## Juridisch regime {#TJuridisch-regime}

|{: .def}||
|-|-|
|Begrip|[Juridisch regime](#juridisch-regime)|
|Subtype(s)|[Gebruiksregime](#TGebruiksregime)|
|Toelichting|[Wet- en Regelgeving](#TWet-_en_Regelgeving)  is juridisch regime voor  [Gegevensverwerking](#TGegevensverwerking)|
|Rollen|[Juridisch regime in relatie met Gegevensverwerking](#TJuridisch-regime-Gegevensverwerking), [Juridisch regime in relatie met Wet- en Regelgeving](#TJuridisch-regime-Wet-en-Regelgeving)|

## Logisch Gegevensmodel {#TLogisch-Gegevensmodel}

|{: .def}||
|-|-|
|Begrip|[Logisch gegevensmodel](#logisch-gegevensmodel)|
|Toelichting|Logisch Gegevensmodel  [logisch gegevensmodel code](#TLogisch_Gegevensmodel.logisch_gegevensmodel_code)  bestaat|
|Kenmerken|[logisch gegevensmodel code](#TLogisch-Gegevensmodel-logisch-gegevensmodel-code)|
|Rollen|[logisch gegevensmodel  [Logisch Gegevensmodel]  bevat gegevenstype  [Gegevenstype]](#TLGM-bevat-Gegevenstype)|
|Relatie met|[[Gegevenssetspecificatie]  heeft  [Logisch Gegevensmodel]](#TGegevenssetspecificatie-heeft-Logisch-Gegevensmodel)|

### logisch gegevensmodel code {#TLogisch-Gegevensmodel-logisch-gegevensmodel-code}

|{: .def}||
|-|-|
|Eigenschap van|[Logisch Gegevensmodel](#TLogisch-Gegevensmodel)|
|Type|CharacterString|

## Motivatie {#TMotivatie}

|{: .def}||
|-|-|
|Kenmerken|[motivatienaam](#TMotivatie-motivatienaam)|
|Rollen|[[Motivatie]  voor  [Organisatorische doelstelling o.b.v. motivatie]](#TMotivatie-voor-Organisatorische-Doelstelling)|

### motivatienaam {#TMotivatie-motivatienaam}

|{: .def}||
|-|-|
|Eigenschap van|[Motivatie](#TMotivatie)|
|Type|[motivatienaam](#Tmotivatienaam)|

## Openbaarmakingsbeperking {#TOpenbaarmakingsbeperking}

|{: .def}||
|-|-|
|Begrip|[Openbaarmakingsbeperking](#openbaarmakingsbeperking)|
|Kenmerken|[openbaarmakingsbeperkingnaam](#TOpenbaarmakingsbeperking-openbaarmakingsbeperkingnaam)|
|Rollen|[[Openbaarmakingsbeperking]  is opgelegd op grond van  [Wet- en Regelgeving]](#TOpenbaarmakingsbeperkingsgrond)|
|Relatie met|[[Openbaarmakingsbeperkingbesluit]  legt  [Openbaarmakingsbeperking]  op](#TOpenbaarmakingsbeperkingbesluit-legt-Openbaarmakingsbeperking-op)|

### openbaarmakingsbeperkingnaam {#TOpenbaarmakingsbeperking-openbaarmakingsbeperkingnaam}

|{: .def}||
|-|-|
|Eigenschap van|[Openbaarmakingsbeperking](#TOpenbaarmakingsbeperking)|
|Type|[openbaarmakingsbeperkingnaam](#Topenbaarmakingsbeperkingnaam)|

## Openbaarmakingsbeperkingbesluit {#TOpenbaarmakingsbeperkingbesluit}

|{: .def}||
|-|-|
|Toelichting|openbaarmakingsbeperkingbesluit  [openbaarmakingsbesluitnummer](#Topenbaarmakingsbesluitnummer)|
|Kenmerken|[Beperkingsgrondmotivatie](#TBeperkingsgrondmotivatie), [Beperkingsherkomst](#TBeperkingsherkomst), [Beperkingsomvang](#TBeperkingsomvang), [Beperkingsstatus](#TBeperkingsstatus), [Openbaarmakingsbeperkingsgeldigheid](#TOpenbaarmakingsbeperkingsgeldigheid), [openbaarmakingsbesluitnummer](#TOpenbaarmakingsbeperkingbesluit-openbaarmakingsbesluitnummer)|
|Rollen|[[Openbaarmakingsbeperkingbesluit]  legt  [Openbaarmakingsbeperking]  op](#TOpenbaarmakingsbeperkingbesluit-legt-Openbaarmakingsbeperking-op), [[Openbaarmakingsbeperkingbesluit]  voor  [Informatieobject]](#TOpenbaarmakingsbeperkingbesluit-voor-Informatieobject)|

### Beperkingsherkomst {#TBeperkingsherkomst}

|{: .def}||
|-|-|
|Toelichting|de beperking  [Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)  is afkomstig van een  [beperkingsherkomstnaam](#Tbeperkingsherkomstnaam)|
|Eigenschap van|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)|
|Type|[beperkingsherkomstnaam](#Tbeperkingsherkomstnaam)|
|Mogelijke waarden|derde-belanghebbende; contractuele vertrouwelijkheid; classificatie/rubricering; wettelijke beperking; opgelegde geheimhouding; een rechterlijk bevel|

### Beperkingsomvang {#TBeperkingsomvang}

|{: .def}||
|-|-|
|Toelichting|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit) . De informatie is  [beperkingsomvangbeschrijving](#Tbeperkingsomvangbeschrijving)|
|Eigenschap van|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)|
|Type|[beperkingsomvangbeschrijving](#Tbeperkingsomvangbeschrijving)|
|Mogelijke waarden|embargo; gedeeltelijk openbaar; geanonimiseerd; tijdelijke beperking; alleen intern; volledig niet openbaar; alleen voor specifieke rollen|

### openbaarmakingsbesluitnummer {#TOpenbaarmakingsbeperkingbesluit-openbaarmakingsbesluitnummer}

|{: .def}||
|-|-|
|Eigenschap van|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)|
|Type|[openbaarmakingsbesluitnummer](#Topenbaarmakingsbesluitnummer)|

### Beperkingsstatus {#TBeperkingsstatus}

|{: .def}||
|-|-|
|Toelichting|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit) heeft status  [beperkingsstatusnaam](#Tbeperkingsstatusnaam)|
|Eigenschap van|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)|
|Type|[beperkingsstatusnaam](#Tbeperkingsstatusnaam)|
|Mogelijke waarden|definitief; vernietigd; vervallen; in bezwaar; concept; in beroep; herzien|

### Beperkingsgrondmotivatie {#TBeperkingsgrondmotivatie}

|{: .def}||
|-|-|
|Toelichting|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)  omdat  [motivatiebeschrijving](#Tmotivatiebeschrijving)|
|Eigenschap van|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)|
|Type|[motivatiebeschrijving](#Tmotivatiebeschrijving)|

### Openbaarmakingsbeperkingsgeldigheid {#TOpenbaarmakingsbeperkingsgeldigheid}

|{: .def}||
|-|-|
|Toelichting|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)  is geldig van  [geldigheidstijdslijn](#Tgeldigheidstijdslijn)|
|Eigenschap van|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)|
|Type|[geldigheidstijdslijn](#Tgeldigheidstijdslijn)|

## Organisatorische Doelstelling {#TOrganisatorische-Doelstelling}

|{: .def}||
|-|-|
|Begrip|[Organisatorische doelstelling](#organisatorische-doelstelling)|
|Subtype(s)|[Organisatorische doelstelling o.b.v. wet- en regelgeving](#TOrganisatorische-doelstelling-o-b-v-wet-en-regelgeving), [Organisatorische doelstelling o.b.v. motivatie](#TOrganisatorische-doelstelling-o-b-v-motivatie)|
|Kenmerken|[organisatorischedoelstelling](#TOrganisatorische-Doelstelling-organisatorischedoelstelling)|
|Relatie met|[Grondslag van Organisatorische Activiteit in relatie met Organisatorische Doelstelling](#TGrondslag-van-Organisatorische-Activiteit-Organisatorische-Doelstelling)|

### organisatorischedoelstelling {#TOrganisatorische-Doelstelling-organisatorischedoelstelling}

|{: .def}||
|-|-|
|Eigenschap van|[Organisatorische Doelstelling](#TOrganisatorische-Doelstelling)|
|Type|[organisatorischedoelstelling](#Torganisatorischedoelstelling)|

## Organisatorische activiteit {#TOrganisatorische-activiteit}

|{: .def}||
|-|-|
|Begrip|[Organisatorische activiteit](#organisatorische-activiteit)|
|Subtype(s)|[Bedrijfsprocestype](#TBedrijfsprocestype), [Zaaktype](#TZaaktype), [Organisatorische activiteit persoonsgegevens](#TOrganisatorische-activiteit-persoonsgegevens)|
|Toelichting|organisatorische activiteit  [organisatorische activiteitcode](#TOrganisatorische_activiteit.organisatorische_activiteitcode)  bestaat|
|Kenmerken|[Naam organisatorische activiteit](#TNaam-organisatorische-activiteit), [organisatorische activiteitcode](#TOrganisatorische-activiteit-organisatorische-activiteitcode)|
|Rollen|[[Organisatorische activiteit]  bestaat uit  [Deelprocestype]](#TOrganisatorische-Activiteit-bestaat-uit-Deelprocestype), [[Organisatorische activiteit]  heeft  [Classificatie]](#TProcesclassificatie), [[Organisatorische activiteit]  is onderhevig aan  [Wet- en Regelgeving]](#TOrganisatorische-Activiteit-is-onderhevig-aan-Wet-en-Regelgeving), [[Organisatorische activiteit] [Partij]](#TPartij-verantwoordelijk-voor-Organisatorische-activiteit), [organisatorische activiteit  [Organisatorische activiteit]  is gerelateerd aan organisatorische activiteit  [Organisatorische activiteit]](#TGerelateerde-organisatorische-activiteit)|
|Relatie met|[Grondslag van Organisatorische Activiteit in relatie met Organisatorische activiteit](#TGrondslag-van-Organisatorische-Activiteit-Organisatorische-activiteit), [Informatieobjectsoort in Organisatorische Activiteit in relatie met Organisatorische activiteit](#TInformatieobjectsoort-in-Organisatorische-Activiteit-Organisatorische-activiteit), [[Gegevensverwerking]  verwerkt gegevens in organisatorische activiteit  [Organisatorische activiteit]](#TGegevensverwerking-bij-Organisatorische-Activiteit), [[Partij]  is betrokken bij  [Organisatorische activiteit]](#TBetrokken-partij-bij-Organisatorische-activiteit), [organisatorische activiteit  [Organisatorische activiteit]  is gerelateerd aan organisatorische activiteit  [Organisatorische activiteit]](#TGerelateerde-organisatorische-activiteit)|

### organisatorische activiteitcode {#TOrganisatorische-activiteit-organisatorische-activiteitcode}

|{: .def}||
|-|-|
|Eigenschap van|[Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Type|CharacterString|

### Naam organisatorische activiteit {#TNaam-organisatorische-activiteit}

|{: .def}||
|-|-|
|Toelichting|[Organisatorische activiteit](#TOrganisatorische_activiteit)  heet  [organisatorische activiteit naam](#Torganisatorische_activiteit_naam)|
|Eigenschap van|[Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Type|[organisatorische activiteit naam](#Torganisatorische-activiteit-naam)|

## Organisatorische activiteit persoonsgegevens {#TOrganisatorische-activiteit-persoonsgegevens}

|{: .def}||
|-|-|
|Supertype|[Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Relatie met|[[DPIA]  voor  [Organisatorische activiteit persoonsgegevens]](#TDPIA-voor-organisatorische-activiteit)|

## Organisatorische doelstelling o.b.v. motivatie {#TOrganisatorische-doelstelling-o-b-v-motivatie}

|{: .def}||
|-|-|
|Supertype|[Organisatorische Doelstelling](#TOrganisatorische-Doelstelling)|
|Relatie met|[[Motivatie]  voor  [Organisatorische doelstelling o.b.v. motivatie]](#TMotivatie-voor-Organisatorische-Doelstelling)|

## Organisatorische doelstelling o.b.v. wet- en regelgeving {#TOrganisatorische-doelstelling-o-b-v-wet-en-regelgeving}

|{: .def}||
|-|-|
|Supertype|[Organisatorische Doelstelling](#TOrganisatorische-Doelstelling)|
|Rollen|[[Organisatorische doelstelling o.b.v. wet- en regelgeving]  is gebaseerd op  [Wet- en Regelgeving]](#TWettelijke-grondslag-voor-Organisatorische-Doelstelling-o-b-v-Wet-en-regelgeving)|

## Partij {#TPartij}

|{: .def}||
|-|-|
|Toelichting|Partij  [partij id](#TPartij.partij_id)  bestaat|
|Kenmerken|[partij id](#TPartij-partij-id)|
|Rollen|[[Partij]  is betrokken bij  [Organisatorische activiteit]](#TBetrokken-partij-bij-Organisatorische-activiteit)|
|Relatie met|[[Organisatorische activiteit] [Partij]](#TPartij-verantwoordelijk-voor-Organisatorische-activiteit)|

### partij id {#TPartij-partij-id}

|{: .def}||
|-|-|
|Eigenschap van|[Partij](#TPartij)|
|Type|CharacterString|

## Persoon {#TPersoon}

|{: .def}||
|-|-|
|Kenmerken|[persoon id](#TPersoon-persoon-id)|

### persoon id {#TPersoon-persoon-id}

|{: .def}||
|-|-|
|Eigenschap van|[Persoon](#TPersoon)|
|Type|CharacterString|

## Processtaptype {#TProcesstaptype}

|{: .def}||
|-|-|
|Kenmerken|[processtaptypenaam](#TProcesstaptype-processtaptypenaam)|
|Relatie met|[[Actortype]  voert  [Processtaptype]  uit](#TActortype-voert-Processtaptype-uit), [[Deelprocestype]  bestaat uit  [Processtaptype]](#TDeelprocestype-bestaat-uit-Processtaptype)|

### processtaptypenaam {#TProcesstaptype-processtaptypenaam}

|{: .def}||
|-|-|
|Eigenschap van|[Processtaptype](#TProcesstaptype)|
|Type|[processtaptypenaam](#Tprocesstaptypenaam)|

## Selectielijst {#TSelectielijst}

|{: .def}||
|-|-|
|Begrip|[Selectielijst](#selectielijst)|
|Kenmerken|[selectielijsttitel](#TSelectielijst-selectielijsttitel)|
|Relatie met|[Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit in relatie met Selectielijst](#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit-Selectielijst)|

### selectielijsttitel {#TSelectielijst-selectielijsttitel}

|{: .def}||
|-|-|
|Eigenschap van|[Selectielijst](#TSelectielijst)|
|Type|[selectielijsttitel](#Tselectielijsttitel)|

## Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit {#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit}

|{: .def}||
|-|-|
|Toelichting|[Selectielijst](#TSelectielijst)  omvat  [Informatieobjectsoort in Organisatorische Activiteit](#TInformatieobjectsoort_in_Organisatorische_Activiteit)|
|Kenmerken|[Informatieobjectsoort In Organisatorische Activiteit in Selectielijst heeft Waardering](#TInformatieobjectsoort-In-Organisatorische-Activiteit-in-Selectielijst-heeft-Waardering), [Selectielijst Omvat Informatieobjectsoort In Organisatorische Activiteit heeft Toelichting](#TSelectielijst-Omvat-Informatieobjectsoort-In-Organisatorische-Activiteit-heeft-Toelichting)|
|Rollen|[Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit in relatie met Informatieobjectsoort in Organisatorische Activiteit](#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit-Informatieobjectsoort-in-Organisatorische-Activiteit), [Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit in relatie met Selectielijst](#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit-Selectielijst)|

### Selectielijst Omvat Informatieobjectsoort In Organisatorische Activiteit heeft Toelichting {#TSelectielijst-Omvat-Informatieobjectsoort-In-Organisatorische-Activiteit-heeft-Toelichting}

|{: .def}||
|-|-|
|Toelichting|[Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit](#TSelectielijst_omvat_Informatieobjectsoort_In_Organisatorische_Activiteit)  heeft  [toelichting](#Ttoelichting)|
|Eigenschap van|[Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit](#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit)|
|Type|[toelichting](#Ttoelichting)|

### Informatieobjectsoort In Organisatorische Activiteit in Selectielijst heeft Waardering {#TInformatieobjectsoort-In-Organisatorische-Activiteit-in-Selectielijst-heeft-Waardering}

|{: .def}||
|-|-|
|Toelichting|[Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit](#TSelectielijst_omvat_Informatieobjectsoort_In_Organisatorische_Activiteit)  heeft  [waardering](#Twaardering)|
|Eigenschap van|[Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit](#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit)|
|Type|[waardering](#Twaardering)|

## Technisch Gegevensmodel {#TTechnisch-Gegevensmodel}

|{: .def}||
|-|-|
|Begrip|[Technisch gegevensmodel](#technisch-gegevensmodel)|
|Toelichting|Een technisch gegevensmodel met code  [technisch gegevensmodel code](#TTechnisch_Gegevensmodel.technisch_gegevensmodel_code)  bestaat|
|Kenmerken|[technisch gegevensmodel code](#TTechnisch-Gegevensmodel-technisch-gegevensmodel-code)|
|Rollen|[technisch gegevensmodel  [Technisch Gegevensmodel]  bevat gegevensveld  [Gegevensveld]](#TGegevensveld-in-Technisch-Gegevensmodel)|
|Relatie met|[gegevensmiddelspecificatie  [Gegevensmiddelspecificatie]  heeft technisch gegevensmodel  [Technisch Gegevensmodel]](#TGegevensmiddelspecificatie-omvat-Technisch-Gegevensmodel)|

### technisch gegevensmodel code {#TTechnisch-Gegevensmodel-technisch-gegevensmodel-code}

|{: .def}||
|-|-|
|Eigenschap van|[Technisch Gegevensmodel](#TTechnisch-Gegevensmodel)|
|Type|CharacterString|

## Wet- en Regelgeving {#TWet-en-Regelgeving}

|{: .def}||
|-|-|
|Kenmerken|[artikel](#TWet-en-Regelgeving-artikel), [lid](#TWet-en-Regelgeving-lid), [sub](#TWet-en-Regelgeving-sub), [wet- en regelgeving naam](#TWet-en-Regelgeving-wet-en-regelgeving-naam)|
|Relatie met|[Juridisch regime in relatie met Wet- en Regelgeving](#TJuridisch-regime-Wet-en-Regelgeving), [[Informatieobject]  valt onder het openbaarheidsregime gedefinieerd in  [Wet- en Regelgeving]](#TOpenbaarheidsregime), [[Openbaarmakingsbeperking]  is opgelegd op grond van  [Wet- en Regelgeving]](#TOpenbaarmakingsbeperkingsgrond), [[Organisatorische activiteit]  is onderhevig aan  [Wet- en Regelgeving]](#TOrganisatorische-Activiteit-is-onderhevig-aan-Wet-en-Regelgeving), [[Organisatorische doelstelling o.b.v. wet- en regelgeving]  is gebaseerd op  [Wet- en Regelgeving]](#TWettelijke-grondslag-voor-Organisatorische-Doelstelling-o-b-v-Wet-en-regelgeving)|

### artikel {#TWet-en-Regelgeving-artikel}

|{: .def}||
|-|-|
|Eigenschap van|[Wet- en Regelgeving](#TWet-en-Regelgeving)|
|Type|Integer|

### sub {#TWet-en-Regelgeving-sub}

|{: .def}||
|-|-|
|Eigenschap van|[Wet- en Regelgeving](#TWet-en-Regelgeving)|
|Type|CharacterString|

### lid {#TWet-en-Regelgeving-lid}

|{: .def}||
|-|-|
|Eigenschap van|[Wet- en Regelgeving](#TWet-en-Regelgeving)|
|Type|Integer|

### wet- en regelgeving naam {#TWet-en-Regelgeving-wet-en-regelgeving-naam}

|{: .def}||
|-|-|
|Eigenschap van|[Wet- en Regelgeving](#TWet-en-Regelgeving)|
|Type|CharacterString|

## Zaaktype {#TZaaktype}

|{: .def}||
|-|-|
|Supertype|[Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Toelichting|Zaaktype  [Organisatorische activiteit](#TOrganisatorische_activiteit)|

###  [Begrip]  definieert normatieve betekenis van  [Gegevenstype] {#TNormatieve-betekenis-van-gegevenstype}

|{: .def}||
|-|-|
|Toelichting| [Begrip](#TBegrip)  definieert normatieve betekenis van  [Gegevenstype](#TGegevenstype)|
|Rol van|0..* [Gegevenstype](#TGegevenstype)|
|Met|0..* [Begrip](#TBegrip)|

### Begrip in relatie met Begrippenkader {#TBegrip-Begrippenkader}

|{: .def}||
|-|-|
|Rol van|1..* [Begrip](#TBegrip)|
|Met|1..1 [Begrippenkader](#TBegrippenkader)|

### Gegevensset heeft Classificatie in relatie met Classificatie {#TGegevensset-heeft-Classificatie-Classificatie}

|{: .def}||
|-|-|
|Rol van|0..* [Gegevensset heeft Classificatie](#TGegevensset-heeft-Classificatie)|
|Met|1..1 [Classificatie](#TClassificatie)|

### Gegevensset heeft Classificatie in relatie met Gegevensset {#TGegevensset-heeft-Classificatie-Gegevensset}

|{: .def}||
|-|-|
|Rol van|0..* [Gegevensset heeft Classificatie](#TGegevensset-heeft-Classificatie)|
|Met|1..1 [Gegevensset](#TGegevensset)|

### Grondslag van Organisatorische Activiteit in relatie met Organisatorische Doelstelling {#TGrondslag-van-Organisatorische-Activiteit-Organisatorische-Doelstelling}

|{: .def}||
|-|-|
|Rol van|0..* [Grondslag van Organisatorische Activiteit](#TGrondslag-van-Organisatorische-Activiteit)|
|Met|1..1 [Organisatorische Doelstelling](#TOrganisatorische-Doelstelling)|

### Grondslag van Organisatorische Activiteit in relatie met Organisatorische activiteit {#TGrondslag-van-Organisatorische-Activiteit-Organisatorische-activiteit}

|{: .def}||
|-|-|
|Rol van|1..* [Grondslag van Organisatorische Activiteit](#TGrondslag-van-Organisatorische-Activiteit)|
|Met|1..1 [Organisatorische activiteit](#TOrganisatorische-activiteit)|

### Informatieobjectsoort in Organisatorische Activiteit in relatie met Informatieobjectsoort {#TInformatieobjectsoort-in-Organisatorische-Activiteit-Informatieobjectsoort}

|{: .def}||
|-|-|
|Rol van|0..* [Informatieobjectsoort in Organisatorische Activiteit](#TInformatieobjectsoort-in-Organisatorische-Activiteit)|
|Met|1..1 [Informatieobjectsoort](#TInformatieobjectsoort)|

### Informatieobjectsoort in Organisatorische Activiteit in relatie met Organisatorische activiteit {#TInformatieobjectsoort-in-Organisatorische-Activiteit-Organisatorische-activiteit}

|{: .def}||
|-|-|
|Rol van|0..* [Informatieobjectsoort in Organisatorische Activiteit](#TInformatieobjectsoort-in-Organisatorische-Activiteit)|
|Met|1..1 [Organisatorische activiteit](#TOrganisatorische-activiteit)|

### Juridisch regime in relatie met Gegevensverwerking {#TJuridisch-regime-Gegevensverwerking}

|{: .def}||
|-|-|
|Rol van|0..* [Juridisch regime](#TJuridisch-regime)|
|Met|1..1 [Gegevensverwerking](#TGegevensverwerking)|

### Juridisch regime in relatie met Wet- en Regelgeving {#TJuridisch-regime-Wet-en-Regelgeving}

|{: .def}||
|-|-|
|Rol van|0..* [Juridisch regime](#TJuridisch-regime)|
|Met|1..1 [Wet- en Regelgeving](#TWet-en-Regelgeving)|

### Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit in relatie met Informatieobjectsoort in Organisatorische Activiteit {#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit-Informatieobjectsoort-in-Organisatorische-Activiteit}

|{: .def}||
|-|-|
|Rol van|0..* [Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit](#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit)|
|Met|1..1 [Informatieobjectsoort in Organisatorische Activiteit](#TInformatieobjectsoort-in-Organisatorische-Activiteit)|

### Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit in relatie met Selectielijst {#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit-Selectielijst}

|{: .def}||
|-|-|
|Rol van|0..* [Selectielijst omvat Informatieobjectsoort In Organisatorische Activiteit](#TSelectielijst-omvat-Informatieobjectsoort-In-Organisatorische-Activiteit)|
|Met|1..1 [Selectielijst](#TSelectielijst)|

### [Aanvullend kader]  is van toepassing op  [Gegevensverwerking] {#TAanvullend-Kader-is-van-toepassing-op-Gegevensverwerking}

|{: .def}||
|-|-|
|Toelichting|[Aanvullend kader](#TAanvullend_kader)  is van toepassing op  [Gegevensverwerking](#TGegevensverwerking)|
|Rol van|0..* [Gegevensverwerking](#TGegevensverwerking)|
|Met|0..* [Aanvullend kader](#TAanvullend-kader)|

### [Actortype]  voert  [Processtaptype]  uit {#TActortype-voert-Processtaptype-uit}

|{: .def}||
|-|-|
|Toelichting|[Actortype](#TActortype)  voert  [Processtaptype](#TProcesstaptype)  uit|
|Rol van|0..* [Actortype](#TActortype)|
|Met|0..* [Processtaptype](#TProcesstaptype)|

### [Bedrijfsfunctie]  is verantwoordelijk voor  [Deelprocestype] {#TBedrijfsfunctie-is-verantwoordelijk-voor-deelprocestype}

|{: .def}||
|-|-|
|Toelichting|[Bedrijfsfunctie](#TBedrijfsfunctie)  is verantwoordelijk voor  [Deelprocestype](#TDeelprocestype)|
|Rol van|0..1 [Bedrijfsfunctie](#TBedrijfsfunctie)|
|Met|0..* [Deelprocestype](#TDeelprocestype)|

### [Betrokkene]  bij  [Gegevensverwerking] {#TBetrokkene-bij-Gegevensverwerking}

|{: .def}||
|-|-|
|Toelichting|[Betrokkene](#TBetrokkene)  bij  [Gegevensverwerking](#TGegevensverwerking)|
|Rol van|0..* [Gegevensverwerking](#TGegevensverwerking)|
|Met|0..* [Betrokkene](#TBetrokkene)|

### [Classificatie AKI-gegevens]  en heeft een geregistreerd algoritme  [Geregistreerd Algoritme] {#TBij-AKI-Classificatie-hoort-Geregistreerd-Algoritme}

|{: .def}||
|-|-|
|Toelichting|[Classificatie AKI-gegevens](#TClassificatie_AKI-gegevens)  en heeft een geregistreerd algoritme  [Geregistreerd Algoritme](#TGeregistreerd_Algoritme)|
|Rol van|0..* [Classificatie AKI-gegevens](#TClassificatie-AKI-gegevens)|
|Met|0..1 [Geregistreerd Algoritme](#TGeregistreerd-Algoritme)|

### [Classificatie]  is een  [Classificatietype] {#TClassificatie-heeft-classificatietype}

|{: .def}||
|-|-|
|Toelichting|[Classificatie](#TClassificatie)  is een  [Classificatietype](#TClassificatietype)|
|Rol van|0..* [Classificatie](#TClassificatie)|
|Met|0..1 [Classificatietype](#TClassificatietype)|

### [DPIA]  heeft betrekking op  [Gegevensverwerking persoonsgegevens] {#TDPIA-heeft-betrekking-op-Gegevensverwerking}

|{: .def}||
|-|-|
|Toelichting|[DPIA](#TDPIA)  heeft betrekking op  [Gegevensverwerking persoonsgegevens](#TGegevensverwerking_persoonsgegevens)|
|Rol van|0..* [DPIA](#TDPIA)|
|Met|0..* [Gegevensverwerking persoonsgegevens](#TGegevensverwerking-persoonsgegevens)|

### [DPIA]  voor  [Organisatorische activiteit persoonsgegevens] {#TDPIA-voor-organisatorische-activiteit}

|{: .def}||
|-|-|
|Toelichting|[DPIA](#TDPIA)  voor  [Organisatorische activiteit persoonsgegevens](#TOrganisatorische_activiteit_persoonsgegevens)|
|Rol van|0..1 [DPIA](#TDPIA)|
|Met|0..1 [Organisatorische activiteit persoonsgegevens](#TOrganisatorische-activiteit-persoonsgegevens)|

### [Deelprocestype]  bestaat uit  [Processtaptype] {#TDeelprocestype-bestaat-uit-Processtaptype}

|{: .def}||
|-|-|
|Toelichting|[Deelprocestype](#TDeelprocestype)  bestaat uit  [Processtaptype](#TProcesstaptype)|
|Rol van|0..* [Deelprocestype](#TDeelprocestype)|
|Met|0..* [Processtaptype](#TProcesstaptype)|

### [Gebruiksbeperking]  van  [Gebruiksbeperkingssoort] {#TGebruiksbeperking-van-Gebruiksbeperkingssoort}

|{: .def}||
|-|-|
|Toelichting|[Gebruiksbeperking](#TGebruiksbeperking)  van  [Gebruiksbeperkingssoort](#TGebruiksbeperkingssoort)|
|Rol van|0..* [Gebruiksbeperking](#TGebruiksbeperking)|
|Met|0..1 [Gebruiksbeperkingssoort](#TGebruiksbeperkingssoort)|

### [Gegevensmiddelspecificatie]  bevind zich in  [Gegevensbron] {#TGegevensbron-voor-gegevensmiddel}

|{: .def}||
|-|-|
|Toelichting|[Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)  bevind zich in  [Gegevensbron](#TGegevensbron)|
|Rol van|0..1 [Gegevensbron](#TGegevensbron)|
|Met|0..* [Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)|

### [Gegevensobject]  omvat  [Elementair gegeven] {#TGegevensobject-is-geheel-van-Elementaire-gegevens}

|{: .def}||
|-|-|
|Toelichting|[Gegevensobject](#TGegevensobject)  omvat  [Elementair gegeven](#TElementair_gegeven)|
|Rol van|0..* [Gegevensobject](#TGegevensobject)|
|Met|0..* [Elementair gegeven](#TElementair-gegeven)|

### [Gegevensset]  bevat  [Gegevenstype] {#TGegevensset-bevat-gegevens-van-Gegevenstype}

|{: .def}||
|-|-|
|Toelichting|[Gegevensset](#TGegevensset)  bevat  [Gegevenstype](#TGegevenstype)|
|Rol van|0..* [Gegevensset](#TGegevensset)|
|Met|0..* [Gegevenstype](#TGegevenstype)|

### [Gegevenssetspecificatie]  heeft  [Gegevensmiddelspecificatie] {#TGegevensmiddelspecificatie-omvat-Gegevenssetspecificatie}

|{: .def}||
|-|-|
|Toelichting|[Gegevenssetspecificatie](#TGegevenssetspecificatie)  heeft  [Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)|
|Rol van|0..1 [Gegevenssetspecificatie](#TGegevenssetspecificatie)|
|Met|0..* [Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)|

### [Gegevenssetspecificatie]  heeft  [Logisch Gegevensmodel] {#TGegevenssetspecificatie-heeft-Logisch-Gegevensmodel}

|{: .def}||
|-|-|
|Toelichting|[Gegevenssetspecificatie](#TGegevenssetspecificatie)  heeft  [Logisch Gegevensmodel](#TLogisch_Gegevensmodel)|
|Rol van|0..* [Gegevenssetspecificatie](#TGegevenssetspecificatie)|
|Met|0..1 [Logisch Gegevensmodel](#TLogisch-Gegevensmodel)|

### [Gegevenssetspecificatie]  specificeert de inhoud van  [Gegevensset] {#TGegevenssetspecificatie-specificeert-Gegevensset}

|{: .def}||
|-|-|
|Toelichting|[Gegevenssetspecificatie](#TGegevenssetspecificatie)  specificeert de inhoud van  [Gegevensset](#TGegevensset)|
|Rol van|0..1 [Gegevenssetspecificatie](#TGegevenssetspecificatie)|
|Met|0..* [Gegevensset](#TGegevensset)|

### [Gegevenssetspecificatie]  specificeert een deel van  [Informatieobjectsoort] {#TGegevenssetspecificatie-definieert-inhoud-van-Informatieobjectsoort}

|{: .def}||
|-|-|
|Toelichting|[Gegevenssetspecificatie](#TGegevenssetspecificatie)  specificeert een deel van  [Informatieobjectsoort](#TInformatieobjectsoort)|
|Rol van|0..* [Gegevenssetspecificatie](#TGegevenssetspecificatie)|
|Met|0..* [Informatieobjectsoort](#TInformatieobjectsoort)|

### [Gegevenstype]  heeft classificatie  [Classificatie] {#TGegevenstype-heeft-Classificatie}

|{: .def}||
|-|-|
|Toelichting|[Gegevenstype](#TGegevenstype)  heeft classificatie  [Classificatie](#TClassificatie)|
|Rol van|0..* [Gegevenstype](#TGegevenstype)|
|Met|0..* [Classificatie](#TClassificatie)|

### [Gegevenstype]  typeert gelijksoortig gegeven  [Elementair gegeven] {#TGegevenstype-typeert-Elementair-gegeven}

|{: .def}||
|-|-|
|Toelichting|[Gegevenstype](#TGegevenstype)  typeert gelijksoortig gegeven  [Elementair gegeven](#TElementair_gegeven)|
|Rol van|0..1 [Gegevenstype](#TGegevenstype)|
|Met|0..* [Elementair gegeven](#TElementair-gegeven)|

### [Gegevenstype]  wordt fysiek gerepresenteerd door  [Gegevensveld] {#TGegevenstypemapping}

|{: .def}||
|-|-|
|Toelichting|[Gegevenstype](#TGegevenstype)  wordt fysiek gerepresenteerd door  [Gegevensveld](#TGegevensveld);<br/>[Gegevensveld](#TGegevensveld)  is een fysieke representatie van  [Gegevenstype](#TGegevenstype)|
|Rol van|0..1 0..1 [Gegevenstype](#TGegevenstype)|
|Met|0..* 0..* [Gegevensveld](#TGegevensveld)|

### [Gegevensverwerking]  heeft  [Classificatie] {#TGegevensverwerking-heeft-Classificatie}

|{: .def}||
|-|-|
|Toelichting|[Gegevensverwerking](#TGegevensverwerking)  heeft  [Classificatie](#TClassificatie)|
|Rol van|0..* [Gegevensverwerking](#TGegevensverwerking)|
|Met|0..* [Classificatie](#TClassificatie)|

### [Gegevensverwerking]  verwerkt gegevens in organisatorische activiteit  [Organisatorische activiteit] {#TGegevensverwerking-bij-Organisatorische-Activiteit}

|{: .def}||
|-|-|
|Toelichting|[Gegevensverwerking](#TGegevensverwerking)  verwerkt gegevens in organisatorische activiteit  [Organisatorische activiteit](#TOrganisatorische_activiteit)|
|Rol van|0..* [Gegevensverwerking](#TGegevensverwerking)|
|Met|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|

### [Gegevensverwerking]  verwerkt gegevensset met  [Gegevenssetspecificatie] {#TGegevensverwerking-verwerkt-gespecificeerde-Gegevensset}

|{: .def}||
|-|-|
|Toelichting|[Gegevensverwerking](#TGegevensverwerking)  verwerkt gegevensset met  [Gegevenssetspecificatie](#TGegevenssetspecificatie)|
|Rol van|0..* [Gegevensverwerking](#TGegevensverwerking)|
|Met|0..* [Gegevenssetspecificatie](#TGegevenssetspecificatie)|

### [Gegevensverwerking]  volgt  [Afspraak] {#TGebruiksafspraak}

|{: .def}||
|-|-|
|Toelichting|[Gegevensverwerking](#TGegevensverwerking)  volgt  [Afspraak](#TAfspraak)|
|Rol van|0..* [Gegevensverwerking](#TGegevensverwerking)|
|Met|0..* [Afspraak](#TAfspraak)|

### [Informatieobject]  bevat  [Gegeven] {#TInformatieobject-is-een-geheel-van-Gegevens}

|{: .def}||
|-|-|
|Toelichting|[Informatieobject](#TInformatieobject)  bevat  [Gegeven](#TGegeven)|
|Rol van|0..* [Informatieobject](#TInformatieobject)|
|Met|0..* [Gegeven](#TGegeven)|

### [Informatieobject]  bevat  [Gegevensset] {#TInformatieobject-bevat-Gegevensset}

|{: .def}||
|-|-|
|Toelichting|[Informatieobject](#TInformatieobject)  bevat  [Gegevensset](#TGegevensset)|
|Rol van|0..* [Informatieobject](#TInformatieobject)|
|Met|0..* [Gegevensset](#TGegevensset)|

### [Informatieobject]  heeft  [Gebruiksbeperking] {#TInformatieobject-heeft-Gebruiksbeperking}

|{: .def}||
|-|-|
|Toelichting|[Informatieobject](#TInformatieobject)  heeft  [Gebruiksbeperking](#TGebruiksbeperking)|
|Rol van|0..* [Gebruiksbeperking](#TGebruiksbeperking)|
|Met|0..* [Informatieobject](#TInformatieobject)|

### [Informatieobject]  is een soort  [Informatieobjectsoort] {#TInformatieobject-heeft-Informatieobjectsoort}

|{: .def}||
|-|-|
|Toelichting|[Informatieobject](#TInformatieobject)  is een soort  [Informatieobjectsoort](#TInformatieobjectsoort)|
|Rol van|0..1 [Informatieobjectsoort](#TInformatieobjectsoort)|
|Met|0..* [Informatieobject](#TInformatieobject)|

### [Informatieobject]  valt onder het openbaarheidsregime gedefinieerd in  [Wet- en Regelgeving] {#TOpenbaarheidsregime}

|{: .def}||
|-|-|
|Toelichting|[Informatieobject](#TInformatieobject)  valt onder het openbaarheidsregime gedefinieerd in  [Wet- en Regelgeving](#TWet-_en_Regelgeving)|
|Rol van|0..* [Informatieobject](#TInformatieobject)|
|Met|0..* [Wet- en Regelgeving](#TWet-en-Regelgeving)|

### [Motivatie]  voor  [Organisatorische doelstelling o.b.v. motivatie] {#TMotivatie-voor-Organisatorische-Doelstelling}

|{: .def}||
|-|-|
|Toelichting|[Motivatie](#TMotivatie)  voor  [Organisatorische doelstelling o.b.v. motivatie](#TOrganisatorische_doelstelling_o_b_v__motivatie)|
|Rol van|0..* [Motivatie](#TMotivatie)|
|Met|0..* [Organisatorische doelstelling o.b.v. motivatie](#TOrganisatorische-doelstelling-o-b-v-motivatie)|

### [Openbaarmakingsbeperking]  is opgelegd op grond van  [Wet- en Regelgeving] {#TOpenbaarmakingsbeperkingsgrond}

|{: .def}||
|-|-|
|Toelichting|[Openbaarmakingsbeperking](#TOpenbaarmakingsbeperking)  is opgelegd op grond van  [Wet- en Regelgeving](#TWet-_en_Regelgeving)|
|Rol van|0..* [Openbaarmakingsbeperking](#TOpenbaarmakingsbeperking)|
|Met|0..1 [Wet- en Regelgeving](#TWet-en-Regelgeving)|

### [Openbaarmakingsbeperkingbesluit]  legt  [Openbaarmakingsbeperking]  op {#TOpenbaarmakingsbeperkingbesluit-legt-Openbaarmakingsbeperking-op}

|{: .def}||
|-|-|
|Toelichting|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)  legt  [Openbaarmakingsbeperking](#TOpenbaarmakingsbeperking)  op|
|Rol van|0..* [Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)|
|Met|0..* [Openbaarmakingsbeperking](#TOpenbaarmakingsbeperking)|

### [Openbaarmakingsbeperkingbesluit]  voor  [Informatieobject] {#TOpenbaarmakingsbeperkingbesluit-voor-Informatieobject}

|{: .def}||
|-|-|
|Toelichting|[Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)  voor  [Informatieobject](#TInformatieobject)|
|Rol van|0..1 [Openbaarmakingsbeperkingbesluit](#TOpenbaarmakingsbeperkingbesluit)|
|Met|0..1 [Informatieobject](#TInformatieobject)|

### [Organisatorische activiteit]  bestaat uit  [Deelprocestype] {#TOrganisatorische-Activiteit-bestaat-uit-Deelprocestype}

|{: .def}||
|-|-|
|Toelichting|[Organisatorische activiteit](#TOrganisatorische_activiteit)  bestaat uit  [Deelprocestype](#TDeelprocestype)|
|Rol van|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Met|0..* [Deelprocestype](#TDeelprocestype)|

### [Organisatorische activiteit]  heeft  [Classificatie] {#TProcesclassificatie}

|{: .def}||
|-|-|
|Toelichting|[Organisatorische activiteit](#TOrganisatorische_activiteit)  heeft  [Classificatie](#TClassificatie)|
|Rol van|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Met|0..* [Classificatie](#TClassificatie)|

### [Organisatorische activiteit]  is onderhevig aan  [Wet- en Regelgeving] {#TOrganisatorische-Activiteit-is-onderhevig-aan-Wet-en-Regelgeving}

|{: .def}||
|-|-|
|Toelichting|[Organisatorische activiteit](#TOrganisatorische_activiteit)  is onderhevig aan  [Wet- en Regelgeving](#TWet-_en_Regelgeving)|
|Rol van|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Met|0..* [Wet- en Regelgeving](#TWet-en-Regelgeving)|

### [Organisatorische activiteit] [Partij] {#TPartij-verantwoordelijk-voor-Organisatorische-activiteit}

|{: .def}||
|-|-|
|Toelichting|[Organisatorische activiteit](#TOrganisatorische_activiteit) [Partij](#TPartij)|
|Rol van|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Met|0..1 [Partij](#TPartij)|

### [Organisatorische doelstelling o.b.v. wet- en regelgeving]  is gebaseerd op  [Wet- en Regelgeving] {#TWettelijke-grondslag-voor-Organisatorische-Doelstelling-o-b-v-Wet-en-regelgeving}

|{: .def}||
|-|-|
|Toelichting|[Organisatorische doelstelling o.b.v. wet- en regelgeving](#TOrganisatorische_doelstelling_o_b_v__wet-_en_regelgeving)  is gebaseerd op  [Wet- en Regelgeving](#TWet-_en_Regelgeving)|
|Rol van|0..* [Organisatorische doelstelling o.b.v. wet- en regelgeving](#TOrganisatorische-doelstelling-o-b-v-wet-en-regelgeving)|
|Met|0..* [Wet- en Regelgeving](#TWet-en-Regelgeving)|

### [Partij]  is betrokken bij  [Organisatorische activiteit] {#TBetrokken-partij-bij-Organisatorische-activiteit}

|{: .def}||
|-|-|
|Toelichting|[Partij](#TPartij)  is betrokken bij  [Organisatorische activiteit](#TOrganisatorische_activiteit)|
|Rol van|0..* [Partij](#TPartij)|
|Met|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|

### gegevensmiddelspecificatie  [Gegevensmiddelspecificatie]  heeft technisch gegevensmodel  [Technisch Gegevensmodel] {#TGegevensmiddelspecificatie-omvat-Technisch-Gegevensmodel}

|{: .def}||
|-|-|
|Toelichting|gegevensmiddelspecificatie  [Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)  heeft technisch gegevensmodel  [Technisch Gegevensmodel](#TTechnisch_Gegevensmodel)|
|Rol van|0..1 [Gegevensmiddelspecificatie](#TGegevensmiddelspecificatie)|
|Met|0..1 [Technisch Gegevensmodel](#TTechnisch-Gegevensmodel)|

### gegevensset  [Gegevensset]  overlapt met gegevensset  [Gegevensset] {#TGerelateerde-gegevensset}

|{: .def}||
|-|-|
|Toelichting|gegevensset  [Gegevensset](#TGegevensset)  overlapt met gegevensset  [Gegevensset](#TGegevensset)|
|Rol van|0..* [Gegevensset](#TGegevensset)|
|Met|0..* [Gegevensset](#TGegevensset)|

### logisch gegevensmodel  [Logisch Gegevensmodel]  bevat gegevenstype  [Gegevenstype] {#TLGM-bevat-Gegevenstype}

|{: .def}||
|-|-|
|Toelichting|logisch gegevensmodel  [Logisch Gegevensmodel](#TLogisch_Gegevensmodel)  bevat gegevenstype  [Gegevenstype](#TGegevenstype)|
|Rol van|0..* [Logisch Gegevensmodel](#TLogisch-Gegevensmodel)|
|Met|0..* [Gegevenstype](#TGegevenstype)|

### organisatorische activiteit  [Organisatorische activiteit]  is gerelateerd aan organisatorische activiteit  [Organisatorische activiteit] {#TGerelateerde-organisatorische-activiteit}

|{: .def}||
|-|-|
|Toelichting|organisatorische activiteit  [Organisatorische activiteit](#TOrganisatorische_activiteit)  is gerelateerd aan organisatorische activiteit  [Organisatorische activiteit](#TOrganisatorische_activiteit)|
|Rol van|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Met|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|

### technisch gegevensmodel  [Technisch Gegevensmodel]  bevat gegevensveld  [Gegevensveld] {#TGegevensveld-in-Technisch-Gegevensmodel}

|{: .def}||
|-|-|
|Toelichting|technisch gegevensmodel  [Technisch Gegevensmodel](#TTechnisch_Gegevensmodel)  bevat gegevensveld  [Gegevensveld](#TGegevensveld)|
|Rol van|0..1 [Technisch Gegevensmodel](#TTechnisch-Gegevensmodel)|
|Met|0..* [Gegevensveld](#TGegevensveld)|

## Waardetypering en referentielijsten

### Gebruiksbeperkingssoort ID {#TGebruiksbeperkingssoort-ID}

|{: .def}||
|-|-|

### actortypename {#Tactortypename}

|{: .def}||
|-|-|

### afsparakbeschrijving {#Tafsparakbeschrijving}

|{: .def}||
|-|-|

### afspraaknaam {#Tafspraaknaam}

|{: .def}||
|-|-|

### bedrijfsfunctienaam {#Tbedrijfsfunctienaam}

|{: .def}||
|-|-|

### begrippenkadernaam {#Tbegrippenkadernaam}

|{: .def}||
|-|-|
|Gebaseerd op|CharacterString|

### begrippenkadertoelichting {#Tbegrippenkadertoelichting}

|{: .def}||
|-|-|
|Gebaseerd op|CharacterString|

### begrippenkaderversiedatum {#Tbegrippenkaderversiedatum}

|{: .def}||
|-|-|

### begrippenkaderversienummer {#Tbegrippenkaderversienummer}

|{: .def}||
|-|-|
|Gebaseerd op|CharacterString|

### classificatie_verantwoordingsbelang_context {#Tclassificatie-verantwoordingsbelang-context}

|{: .def}||
|-|-|
|Gebaseerd op|CharacterString|

### deelprocestypenaam {#Tdeelprocestypenaam}

|{: .def}||
|-|-|

### definitie {#Tdefinitie}

|{: .def}||
|-|-|
|Gebaseerd op|CharacterString|

### gebruiksbeperking beschrijving {#Tgebruiksbeperking-beschrijving}

|{: .def}||
|-|-|

### gegevensmiddelspecificatiebeschrijving {#Tgegevensmiddelspecificatiebeschrijving}

|{: .def}||
|-|-|
|Gebaseerd op|CharacterString|

### gegevensmiddeltype {#Tgegevensmiddeltype}

|{: .def}||
|-|-|
|Gebaseerd op|CharacterString|

### gegevenssetcode {#Tgegevenssetcode}

|{: .def}||
|-|-|

### gegevenssetspecificatienaam {#Tgegevenssetspecificatienaam}

|{: .def}||
|-|-|

### gegevensverwerking beschrijving {#Tgegevensverwerking-beschrijving}

|{: .def}||
|-|-|
|Gebaseerd op|, CharacterString|

### gegevensverwerking naam {#Tgegevensverwerking-naam}

|{: .def}||
|-|-|

### geldigheidstijdslijn {#Tgeldigheidstijdslijn}

|{: .def}||
|-|-|

### geregistreerdalgoritmeurl {#Tgeregistreerdalgoritmeurl}

|{: .def}||
|-|-|
|Gebaseerd op|CharacterString|

### grondslagverantwoording {#Tgrondslagverantwoording}

|{: .def}||
|-|-|

### informatieobjectsoortnaam {#Tinformatieobjectsoortnaam}

|{: .def}||
|-|-|

### kadernaam {#Tkadernaam}

|{: .def}||
|-|-|

### motivatiebeschrijving {#Tmotivatiebeschrijving}

|{: .def}||
|-|-|

### motivatienaam {#Tmotivatienaam}

|{: .def}||
|-|-|

### openbaarmakingsbeperkingnaam {#Topenbaarmakingsbeperkingnaam}

|{: .def}||
|-|-|

### openbaarmakingsbesluitnummer {#Topenbaarmakingsbesluitnummer}

|{: .def}||
|-|-|

### organisatorische activiteit naam {#Torganisatorische-activiteit-naam}

|{: .def}||
|-|-|

### organisatorischedoelstelling {#Torganisatorischedoelstelling}

|{: .def}||
|-|-|

### processtaptypenaam {#Tprocesstaptypenaam}

|{: .def}||
|-|-|

### selectielijsttitel {#Tselectielijsttitel}

|{: .def}||
|-|-|

### toelichting {#Ttoelichting}

|{: .def}||
|-|-|

### verantwoording {#Tverantwoording}

|{: .def}||
|-|-|
|Gebaseerd op|CharacterString|

### verwerkingsdoeleinde {#Tverwerkingsdoeleinde}

|{: .def}||
|-|-|
|Begrip|[Verwerkingsdoeleinde](#verwerkingsdoeleinde)|

### waardering {#Twaardering}

|{: .def}||
|-|-|
|Begrip|[Waardering](#waardering)|

### waardes gegevenstype {#Twaardes-gegevenstype}

|{: .def}||
|-|-|
|Gebaseerd op|CharacterString|

### beperkingsherkomstnaam {#Tbeperkingsherkomstnaam}

De volgende waarden zijn mogelijk:
- classificatie/rubricering
- contractuele vertrouwelijkheid
- derde-belanghebbende
- een rechterlijk bevel
- opgelegde geheimhouding
- wettelijke beperking

### beperkingsomvangbeschrijving {#Tbeperkingsomvangbeschrijving}

De volgende waarden zijn mogelijk:
- alleen intern
- alleen voor specifieke rollen
- embargo
- geanonimiseerd
- gedeeltelijk openbaar
- tijdelijke beperking
- volledig niet openbaar

### beperkingsstatusnaam {#Tbeperkingsstatusnaam}

De volgende waarden zijn mogelijk:
- concept
- definitief
- herzien
- in beroep
- in bezwaar
- vernietigd
- vervallen

### categorie_betrokkenen_justitiegegevens {#Tcategorie-betrokkenen-justitiegegevens}

De volgende waarden zijn mogelijk:
- van rechtsvervolging ontslagen personen
- veroordeelde personen
- vrijgesproken personen

### categorie_betrokkenen_politiegegevens {#Tcategorie-betrokkenen-politiegegevens}

De volgende waarden zijn mogelijk:
- getuigen, informanten of contacten verdachten/daders
- mogelijke of huidige slachtoffers
- verdachte personen
- veroordeelde daders

### categorie_betrokkenen_strafvorderlijkegegevens {#Tcategorie-betrokkenen-strafvorderlijkegegevens}

De volgende waarden zijn mogelijk:
- getuigen, informanten of contacten verdachten/daders
- mogelijke of huidige slachtoffers
- verdachte personen
- veroordeelde daders

### classificatie_akigegevens_waarde {#Tclassificatie-akigegevens-waarde}

De volgende waarden zijn mogelijk:
- bevat geen AKI-gegevens
- ja, hoog risico
- ja, minimaal of geen risico
- ja, onaanvaardbaar risico
- ja, specifiek risico

### classificatie_bbn_waarde {#Tclassificatie-bbn-waarde}

De volgende waarden zijn mogelijk:
- BBN1
- BBN2
- BBN3

### classificatie_biv_beschikbaarheid_waarde {#Tclassificatie-biv-beschikbaarheid-waarde}

De volgende waarden zijn mogelijk:
- hoog-3
- laag-1
- midden-2

### classificatie_biv_integriteit_waarde {#Tclassificatie-biv-integriteit-waarde}

De volgende waarden zijn mogelijk:
- hoog-3
- laag-1
- midden-2

### classificatie_biv_vertrouwelijkheid_waarde {#Tclassificatie-biv-vertrouwelijkheid-waarde}

De volgende waarden zijn mogelijk:
- hoog-3
- laag-1
- midden-2

### classificatie_continuiteitsbelang_waarde {#Tclassificatie-continuiteitsbelang-waarde}

De volgende waarden zijn mogelijk:
- Essentieel
- Kritiek
- Niet kritiek
- Ondersteunend

### classificatie_gerechtelijkestrafgegevens_waarde {#Tclassificatie-gerechtelijkestrafgegevens-waarde}

De volgende waarden zijn mogelijk:
- bevat geen gerechtelijke strafgegevens
- bevat gerechtelijke strafgegevens

### classificatie_justitiegegevens_waarde {#Tclassificatie-justitiegegevens-waarde}

De volgende waarden zijn mogelijk:
- bevat geen justitiële gegevens
- bevat justitiële gegevens

### classificatie_persoonsgegevens_aanwezig {#Tclassificatie-persoonsgegevens-aanwezig}

De volgende waarden zijn mogelijk:
- bevat geen persoonsgegevens
- bevat persoonsgegevens

### classificatie_politiegegevens_waarde {#Tclassificatie-politiegegevens-waarde}

De volgende waarden zijn mogelijk:
- bevat bijzondere politiegegevens
- bevat geen politiegegevens
- bevat gewone politiegegevens

### classificatie_rubriceringsniveau_waarde {#Tclassificatie-rubriceringsniveau-waarde}

De volgende waarden zijn mogelijk:
- departementaal VERTROUWELIJK
- ongerubriceerd
- staatsgeheim CONFIDENTIEEL
- staatsgeheim GEHEIM
- staatsgeheim ZEER GEHEIM

### classificatie_strafvorderlijkegegevens_waarde {#Tclassificatie-strafvorderlijkegegevens-waarde}

De volgende waarden zijn mogelijk:
- bevat geen strafvorderlijke gegevens
- bevat strafvorderlijke gegevens

### classificatie_tenuitvoerleggingsgegevens_waarde {#Tclassificatie-tenuitvoerleggingsgegevens-waarde}

De volgende waarden zijn mogelijk:
- bevat geen tenuitvoerleggingsgegevens
- bevat tenuitvoerleggingsgegevens

### classificatie_type_bpg_waarde {#Tclassificatie-type-bpg-waarde}

De volgende waarden zijn mogelijk:
- biometrische gegevens met het oog op de unieke identificatie van een persoon
- gegevens over gezondheid
- gegevens over iemands seksueel gedrag of seksuele gerichtheid
- gegevens over lidmaatschap van een vakbond
- gegevens over politieke opvattingen
- gegevens over ras of etnische afkomst
- gegevens over religieuze of levensbeschouwelijke overtuigingen
- genetische gegevens

### classificatie_type_pg_waarde {#Tclassificatie-type-pg-waarde}

De volgende waarden zijn mogelijk:
- bevat bijzondere persoonsgegevens
- bevat gevoelige persoonsgegevens
- bevat gewone persoonsgegevens
- bevat nationale identificatienummers
- bevat strafrechtelijke persoonsgegevens

### classificatie_verantwbelang_waarde {#Tclassificatie-verantwbelang-waarde}

De volgende waarden zijn mogelijk:
- geen verantwoordingsbelang
- ja, de termijn is afhankelijk van de context
- ja, moet blijvend worden bewaard
- ja, moet tijdelijk worden bewaard

### classificatie_vitaalbelang_waarde {#Tclassificatie-vitaalbelang-waarde}

De volgende waarden zijn mogelijk:
- een vitaal belang
- geen vitaal belang

### classificatiesoortnaam {#Tclassificatiesoortnaam}

De volgende waarden zijn mogelijk:
- Gegevensclassificatie
- Gegevenskenmerk
- Verwerkingsbelang

### classificatietypenaam {#Tclassificatietypenaam}

De volgende waarden zijn mogelijk:
- Classificatie AKI-gegevens
- Classificatie BIV Beschikbaarheid
- Classificatie BIV Integriteit
- Classificatie BIV Vertrouwelijkheid
- Classificatie Basisbeveiligingsniveau (BBN)
- Classificatie Continuïteitsbelang
- Classificatie Gerechtelijke Strafgegevens
- Classificatie Justitiële Gegevens
- Classificatie Persoonsgegevens
- Classificatie Politiegegevens
- Classificatie Rubriceringsniveau
- Classificatie Strafvorderlijke Gegevens
- Classificatie Tenuitvoerleggingsgegevens
- Classificatie Verantwoordingsbelang
- Classificatie Vitaal Belang

### gegevensgebruikstype {#Tgegevensgebruikstype}

De volgende waarden zijn mogelijk:
- externe verantwoording
- intern gebruik
- wetenschappelijk, statistisch en/of innovatief

### gegevensverwerkingstypenaam {#Tgegevensverwerkingstypenaam}

De volgende waarden zijn mogelijk:
- [anonimiseren](#gegevensverwerkingstype-anonimiseren)
- [archiveren](#gegevensverwerkingstype-archiveren)
- [beschikbaar stellen](#gegevensverwerkingstype-beschikbaar-stellen)
- [bewerken](#gegevensverwerkingstype-bewerken)
- [beëindigen](#gegevensverwerkingstype-beeindigen)
- [creëren](#gegevensverwerkingstype-creeren)
- [muteren](#gegevensverwerkingstype-muteren)
- [ontvangen](#gegevensverwerkingstype-ontvangen)
- [pseudonimiseren](#gegevensverwerkingstype-pseudonimiseren)
- [publiceren](#gegevensverwerkingstype-publiceren)
- [raadplegen](#gegevensverwerkingstype-raadplegen)
- [toegangsverlening](#gegevensverwerkingstype-toegangsverlening)
- [transformeren](#gegevensverwerkingstype-transformeren)
- [verkrijgen](#gegevensverwerkingstype-verkrijgen)
- [vernietigen](#gegevensverwerkingstype-vernietigen)
- [verstrekken](#gegevensverwerkingstype-verstrekken)
- [verwijderen](#gegevensverwerkingstype-verwijderen)
- [verzamelen](#gegevensverwerkingstype-verzamelen)

### waarde waardetype gegevenstype {#Twaarde-waardetype-gegevenstype}

De volgende waarden zijn mogelijk:
- Blob
- Boolean
- Byte
- Categorical
- Date
- DateTime
- Decimal
- Double
- Duration
- Float
- Integer
- List
- String
- Time

### wel/geen sprake van geautomatiseerde besluitvorming {#Twel-geen-sprake-van-geautomatiseerde-besluitvorming}

De volgende waarden zijn mogelijk:
- geen sprake van geautomatiseerde besluitvorming
- sprake van geautomatiseerde besluitvorming

