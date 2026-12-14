# CIM Integraal Toepassingsprofiel Gegevensboekhouden

![](Integraal-Toepassingsprofiel-Gegevensboekhouden.svg "Conceptueel informatiemodel Integraal Toepassingsprofiel Gegevensboekhouden")

- [Artikel](#TArtikel)
- [Bedrijfsfunctie](#TBedrijfsfunctie)
- [Begrip](#TBegrip)
- [Begrippenkader](#TBegrippenkader)
- [Deelproces](#TDeelproces)
- [Gegevensgebied](#TGegevensgebied)
- [Gegevensobjecttype](#TGegevensobjecttype)
- [Gegevensset](#TGegevensset)
- [Gegevenstype](#TGegevenstype)
- [Gegevensverwerking](#TGegevensverwerking)
  - [Elementaire gegevensverwerking](#TElementaire-gegevensverwerking)
  - [Gegevensdeling](#TGegevensdeling)
- [Lid](#TLid)
- [Logisch gegevensmodel](#TLogisch-gegevensmodel)
- [Motivatie](#TMotivatie)
  - [Externe motivatie](#TExterne-motivatie)
    - [Externe motivatie uit Overeenkomst](#TExterne-motivatie-uit-Overeenkomst)
    - [Externe motivatie uit wettelijke bron](#TExterne-motivatie-uit-wettelijke-bron)
  - [Interne motivatie](#TInterne-motivatie)
- [Organisatie](#TOrganisatie)
  - [Publieke organisatie](#TPublieke-organisatie)
- [Organisatieonderdeel](#TOrganisatieonderdeel)
- [Organisatorische activiteit](#TOrganisatorische-activiteit)
- [Overeenkomst](#TOvereenkomst)
- [Sub](#TSub)
- [Wet](#TWet)
- [Wettelijke bron](#TWettelijke-bron)
- [publieke dienst](#Tpublieke-dienst)

## Artikel {#TArtikel}

|{: .def}||
|-|-|
|Toelichting|artikel [artikelnummer](#TArtikel.artikelnummer) in [Wet](#TWet) bestaat|
|Kenmerken|[artikelnummer](#TArtikel-artikelnummer)|
|Rollen|[Artikel in relatie met Wet](#TArtikel-Wet)|
|Relatie met|[Lid in relatie met Artikel](#TLid-Artikel), [Wettelijke bron in relatie met Artikel](#TWettelijke-bron-Artikel)|

### artikelnummer {#TArtikel-artikelnummer}

|{: .def}||
|-|-|
|Eigenschap van|[Artikel](#TArtikel)|
|Type|CharacterString|

## Bedrijfsfunctie {#TBedrijfsfunctie}

|{: .def}||
|-|-|
|Begrip|[Bedrijfsfunctie](#bedrijfsfunctie)|
|Toelichting|[bedrijfsfunctienaam](#TBedrijfsfunctie.bedrijfsfunctienaam) is een bedrijfsfunctie|
|Kenmerken|[bedrijfsfunctienaam](#TBedrijfsfunctie-bedrijfsfunctienaam)|
|Relatie met|[[Deelproces] wordt uitgevoerd binnen [Bedrijfsfunctie]](#TDeelproces-wordt-uitgevoerd-binnen-Bedrijfsfunctie), [[Organisatie] heeft een bedrijfsfunctie [Bedrijfsfunctie]](#TOrganisatie-heeft-Bedrijfsfunctie)|

### bedrijfsfunctienaam {#TBedrijfsfunctie-bedrijfsfunctienaam}

|{: .def}||
|-|-|
|Eigenschap van|[Bedrijfsfunctie](#TBedrijfsfunctie)|
|Type|CharacterString|

## Begrip {#TBegrip}

|{: .def}||
|-|-|
|Begrip|[Begrip](#begrip)|
|Toelichting|begrippenkader [Begrippenkader](#TBegrippenkader) definieert Term [voorkeursterm](#TBegrip.voorkeursterm)|
|Kenmerken|[voorkeursterm](#TBegrip-voorkeursterm)|
|Rollen|[Begrip in relatie met Begrippenkader](#TBegrip-Begrippenkader)|
|Relatie met|[[Wettelijke bron] is de legitieme kennisbron voor begrip [Begrip]](#TLegitieme-kennisbron)|

### voorkeursterm {#TBegrip-voorkeursterm}

|{: .def}||
|-|-|
|Eigenschap van|[Begrip](#TBegrip)|
|Type|CharacterString|

## Begrippenkader {#TBegrippenkader}

|{: .def}||
|-|-|
|Begrip|[Begrippenkader](#begrippenkader)|
|Toelichting|Er is een begrippenkader met code [begrippenkadercode](#TBegrippenkader.begrippenkadercode)|
|Kenmerken|[begrippenkadercode](#TBegrippenkader-begrippenkadercode)|
|Relatie met|[Begrip in relatie met Begrippenkader](#TBegrip-Begrippenkader)|

### begrippenkadercode {#TBegrippenkader-begrippenkadercode}

|{: .def}||
|-|-|
|Eigenschap van|[Begrippenkader](#TBegrippenkader)|
|Type|CharacterString|

## Deelproces {#TDeelproces}

|{: .def}||
|-|-|
|Begrip|[Deelproces](#deelproces)|
|Toelichting|Deelproces [deelprocesnaam](#TDeelproces.deelprocesnaam) bestaat|
|Kenmerken|[deelprocesnaam](#TDeelproces-deelprocesnaam)|
|Rollen|[Deelproces [Deelproces] omvat gegevensverwerking [Gegevensverwerking]](#TDeelproces-omvat-Gegevensverwerking), [[Deelproces] wordt uitgevoerd binnen [Bedrijfsfunctie]](#TDeelproces-wordt-uitgevoerd-binnen-Bedrijfsfunctie), [deelproces [Deelproces] is onderdeel van [Organisatorische activiteit]](#TDeelproces-is-onderdeel-van-Organisatorische-activiteit)|

### deelprocesnaam {#TDeelproces-deelprocesnaam}

|{: .def}||
|-|-|
|Eigenschap van|[Deelproces](#TDeelproces)|
|Type|CharacterString|

## Elementaire gegevensverwerking {#TElementaire-gegevensverwerking}

|{: .def}||
|-|-|
|Begrip|[Elementaire gegevensverwerking](#elementaire-gegevensverwerking)|
|Supertype|[Gegevensverwerking](#TGegevensverwerking)|
|Toelichting|Gegevensverwerking [Gegevensverwerking](#TGegevensverwerking) is een elementaire gegevensverwerking.|
|Rollen|[[Elementaire gegevensverwerking] is onderdeel van [Gegevensdeling]](#TGegevensdeling-omvat-twee-elementaire-gegevensverwerkingen)|

## Externe motivatie {#TExterne-motivatie}

|{: .def}||
|-|-|
|Begrip|[Externe motivatie](#externe-motivatie)|
|Supertype|[Motivatie](#TMotivatie)|
|Subtype(s)|[Externe motivatie uit wettelijke bron](#TExterne-motivatie-uit-wettelijke-bron), [Externe motivatie uit Overeenkomst](#TExterne-motivatie-uit-Overeenkomst)|
|Toelichting|[Motivatie](#TMotivatie) is een externe motivatie|

## Externe motivatie uit Overeenkomst {#TExterne-motivatie-uit-Overeenkomst}

|{: .def}||
|-|-|
|Supertype|[Externe motivatie](#TExterne-motivatie)|
|Toelichting|Externe motivatie [Externe motivatie](#TExterne_motivatie) ontstaat uit een afspraak.|
|Rollen|[[Externe motivatie uit Overeenkomst] volgt uit [Overeenkomst]](#TExterne-motivatie-volgt-uit-Overeenkomst)|

## Externe motivatie uit wettelijke bron {#TExterne-motivatie-uit-wettelijke-bron}

|{: .def}||
|-|-|
|Supertype|[Externe motivatie](#TExterne-motivatie)|
|Toelichting|Externe motivatie [Externe motivatie](#TExterne_motivatie) ontstaat uit wettelijke bron|
|Relatie met|[De [Wettelijke bron] verzorgt de wettelijke grondslag voor de [Externe motivatie uit wettelijke bron]](#TWettelijke-grondslag)|

## Gegevensdeling {#TGegevensdeling}

|{: .def}||
|-|-|
|Begrip|[Gegevensdeling](#gegevensdeling)|
|Supertype|[Gegevensverwerking](#TGegevensverwerking)|
|Toelichting|Gegevensverwerking [Gegevensverwerking](#TGegevensverwerking) .|
|Relatie met|[[Elementaire gegevensverwerking] is onderdeel van [Gegevensdeling]](#TGegevensdeling-omvat-twee-elementaire-gegevensverwerkingen)|

## Gegevensgebied {#TGegevensgebied}

|{: .def}||
|-|-|
|Begrip|[Gegevensgebied](#gegevensgebied)|
|Toelichting|[gegevensgebiednaam](#TGegevensgebied.gegevensgebiednaam) is de naam van een logisch afgebakend deel van de verwerking van gegevens waarbinnen de verantwoordelijkheid voor de typering van gegevens is georganiseerd|
|Kenmerken|[gegevensgebiednaam](#TGegevensgebied-gegevensgebiednaam)|
|Rollen|[[Gegevensgebied] omvat [Gegevensobjecttype]](#TGegevensgebied-omvat-Gegevensobjecttype)|

### gegevensgebiednaam {#TGegevensgebied-gegevensgebiednaam}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevensgebied](#TGegevensgebied)|
|Type|CharacterString|

## Gegevensobjecttype {#TGegevensobjecttype}

|{: .def}||
|-|-|
|Begrip|[Gegevensobjecttype](#gegevensobjecttype)|
|Kenmerken|[gegevensobjecttypenaam](#TGegevensobjecttype-gegevensobjecttypenaam)|
|Relatie met|[[Gegevensgebied] omvat [Gegevensobjecttype]](#TGegevensgebied-omvat-Gegevensobjecttype), [[Gegevensset] bevat gegevens van gegevensobjecttype [Gegevensobjecttype]](#TGegevensset-bevat-gegevens-van-Gegevensobjecttype), [[Logisch gegevensmodel] omvat [Gegevensobjecttype]](#TLogisch-gegevensmodel-omvat-Gegevensobjecttype)|

### gegevensobjecttypenaam {#TGegevensobjecttype-gegevensobjecttypenaam}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevensobjecttype](#TGegevensobjecttype)|
|Type|CharacterString|

## Gegevensset {#TGegevensset}

|{: .def}||
|-|-|
|Begrip|[Gegevensset](#gegevensset)|
|Toelichting|Gegevensset [gegevenssetcode](#TGegevensset.gegevenssetcode) bestaat|
|Kenmerken|[gegevenssetcode](#TGegevensset-gegevenssetcode)|
|Rollen|[[Gegevensset] bevat gegevens van gegevensobjecttype [Gegevensobjecttype]](#TGegevensset-bevat-gegevens-van-Gegevensobjecttype)|
|Relatie met|[[Gegevensverwerking] verwerkt gegevensset [Gegevensset]](#TGegevensverwerking-verwerkt-Gegevensset)|

### gegevenssetcode {#TGegevensset-gegevenssetcode}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevensset](#TGegevensset)|
|Type|CharacterString|

## Gegevenstype {#TGegevenstype}

|{: .def}||
|-|-|
|Begrip|[Gegevenstype](#gegevenstype)|
|Toelichting|[Gegevenstypenaam](#TGegevenstype.Gegevenstypenaam) is een gegevenstype|
|Kenmerken|[Gegevenstypenaam](#TGegevenstype-Gegevenstypenaam)|

### Gegevenstypenaam {#TGegevenstype-Gegevenstypenaam}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevenstype](#TGegevenstype)|
|Type|CharacterString|

## Gegevensverwerking {#TGegevensverwerking}

|{: .def}||
|-|-|
|Begrip|[Gegevensverwerking](#gegevensverwerking)|
|Subtype(s)|[Gegevensdeling](#TGegevensdeling), [Elementaire gegevensverwerking](#TElementaire-gegevensverwerking)|
|Toelichting|[gegevensverwerkingsnaam](#TGegevensverwerking.gegevensverwerkingsnaam) is een gegevensverwerking|
|Kenmerken|[gegevensverwerkingsnaam](#TGegevensverwerking-gegevensverwerkingsnaam)|
|Rollen|[[Gegevensverwerking] verwerkt gegevensset [Gegevensset]](#TGegevensverwerking-verwerkt-Gegevensset)|
|Relatie met|[Deelproces [Deelproces] omvat gegevensverwerking [Gegevensverwerking]](#TDeelproces-omvat-Gegevensverwerking)|

### gegevensverwerkingsnaam {#TGegevensverwerking-gegevensverwerkingsnaam}

|{: .def}||
|-|-|
|Eigenschap van|[Gegevensverwerking](#TGegevensverwerking)|
|Type|CharacterString|

## Interne motivatie {#TInterne-motivatie}

|{: .def}||
|-|-|
|Begrip|[Interne motivatie](#interne-motivatie)|
|Supertype|[Motivatie](#TMotivatie)|
|Toelichting|[Motivatie](#TMotivatie) is een interne motivatie|

## Lid {#TLid}

|{: .def}||
|-|-|
|Toelichting|lid [lidnummer](#TLid.lidnummer) in [Artikel](#TArtikel) bestaat|
|Kenmerken|[lidnummer](#TLid-lidnummer)|
|Rollen|[Lid in relatie met Artikel](#TLid-Artikel)|
|Relatie met|[Sub in relatie met Lid](#TSub-Lid), [Wettelijke bron in relatie met Lid](#TWettelijke-bron-Lid)|

### lidnummer {#TLid-lidnummer}

|{: .def}||
|-|-|
|Eigenschap van|[Lid](#TLid)|
|Type|Integer|

## Logisch gegevensmodel {#TLogisch-gegevensmodel}

|{: .def}||
|-|-|
|Begrip|[Logisch gegevensmodel](#logisch-gegevensmodel)|
|Toelichting|Logisch gegevensmodel [logisch gegevensmodel code](#TLogisch_gegevensmodel.logisch_gegevensmodel_code) bestaat|
|Kenmerken|[logisch gegevensmodel code](#TLogisch-gegevensmodel-logisch-gegevensmodel-code)|
|Rollen|[[Logisch gegevensmodel] omvat [Gegevensobjecttype]](#TLogisch-gegevensmodel-omvat-Gegevensobjecttype)|

### logisch gegevensmodel code {#TLogisch-gegevensmodel-logisch-gegevensmodel-code}

|{: .def}||
|-|-|
|Eigenschap van|[Logisch gegevensmodel](#TLogisch-gegevensmodel)|
|Type|CharacterString|

## Motivatie {#TMotivatie}

|{: .def}||
|-|-|
|Begrip|[Motivatie](#motivatie)|
|Subtype(s)|[Interne motivatie](#TInterne-motivatie), [Externe motivatie](#TExterne-motivatie)|
|Toelichting|[motivatienaam](#TMotivatie.motivatienaam) is een motivatie|
|Kenmerken|[motivatienaam](#TMotivatie-motivatienaam)|
|Relatie met|[De grondslag voor de [Organisatorische activiteit] is dat [Motivatie]](#TGrondslag-voor-Organisatorische-activiteit-is-Motivatie)|

### motivatienaam {#TMotivatie-motivatienaam}

|{: .def}||
|-|-|
|Eigenschap van|[Motivatie](#TMotivatie)|
|Type|CharacterString|

## Organisatie {#TOrganisatie}

|{: .def}||
|-|-|
|Begrip|[Organisatie](#organisatie)|
|Subtype(s)|[Publieke organisatie](#TPublieke-organisatie)|
|Toelichting|[officiële naam](#TOrganisatie.offici_le_naam) bestaat.|
|Kenmerken|[officiële naam](#TOrganisatie-offici-le-naam)|
|Rollen|[De [Organisatie] voert de [Organisatorische activiteit] uit](#TOrganisatie-voert-Organisatorische-activiteit-uit), [Het werk van de [Organisatie] valt onder het juridisch regime van de [Wettelijke bron]](#TJuridisch-regime), [[Organisatie] heeft een afdeling [Organisatieonderdeel]](#TOrganisatie-heeft-Organisatieonderdeel), [[Organisatie] heeft een bedrijfsfunctie [Bedrijfsfunctie]](#TOrganisatie-heeft-Bedrijfsfunctie)|

### officiële naam {#TOrganisatie-offici-le-naam}

|{: .def}||
|-|-|
|Eigenschap van|[Organisatie](#TOrganisatie)|
|Type|CharacterString|

## Organisatieonderdeel {#TOrganisatieonderdeel}

|{: .def}||
|-|-|
|Begrip|[Organisatieonderdeel](#organisatieonderdeel)|
|Toelichting|Afdeling [organisatieonderdeelnaam](#TOrganisatieonderdeel.organisatieonderdeelnaam) is een organisatieonderdeel|
|Kenmerken|[organisatieonderdeelnaam](#TOrganisatieonderdeel-organisatieonderdeelnaam)|
|Relatie met|[[Organisatie] heeft een afdeling [Organisatieonderdeel]](#TOrganisatie-heeft-Organisatieonderdeel)|

### organisatieonderdeelnaam {#TOrganisatieonderdeel-organisatieonderdeelnaam}

|{: .def}||
|-|-|
|Eigenschap van|[Organisatieonderdeel](#TOrganisatieonderdeel)|
|Type|CharacterString|

## Organisatorische activiteit {#TOrganisatorische-activiteit}

|{: .def}||
|-|-|
|Begrip|[Organisatorische activiteit](#organisatorische-activiteit)|
|Toelichting|Organisatorische activiteit [organisatorischeactiviteitnaam](#TOrganisatorische_activiteit.organisatorischeactiviteitnaam) bestaat|
|Kenmerken|[organisatorischeactiviteitnaam](#TOrganisatorische-activiteit-organisatorischeactiviteitnaam)|
|Rollen|[De grondslag voor de [Organisatorische activiteit] is dat [Motivatie]](#TGrondslag-voor-Organisatorische-activiteit-is-Motivatie), [[Organisatorische activiteit] valt aanvullend onder het juridisch regime van [Wettelijke bron]](#TAanvullend-juridisch-regime)|
|Relatie met|[De [Organisatie] voert de [Organisatorische activiteit] uit](#TOrganisatie-voert-Organisatorische-activiteit-uit), [deelproces [Deelproces] is onderdeel van [Organisatorische activiteit]](#TDeelproces-is-onderdeel-van-Organisatorische-activiteit)|

### organisatorischeactiviteitnaam {#TOrganisatorische-activiteit-organisatorischeactiviteitnaam}

|{: .def}||
|-|-|
|Eigenschap van|[Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Type|CharacterString|

## Overeenkomst {#TOvereenkomst}

|{: .def}||
|-|-|
|Begrip|[Overeenkomst](#overeenkomst)|
|Toelichting|[beschrijving](#TOvereenkomst.beschrijving) is een afspraak|
|Kenmerken|[beschrijving](#TOvereenkomst-beschrijving)|
|Relatie met|[[Externe motivatie uit Overeenkomst] volgt uit [Overeenkomst]](#TExterne-motivatie-volgt-uit-Overeenkomst)|

### beschrijving {#TOvereenkomst-beschrijving}

|{: .def}||
|-|-|
|Eigenschap van|[Overeenkomst](#TOvereenkomst)|
|Type|CharacterString|

## Publieke organisatie {#TPublieke-organisatie}

|{: .def}||
|-|-|
|Begrip|[Publieke organisatie](#publieke-organisatie)|
|Supertype|[Organisatie](#TOrganisatie)|
|Toelichting|Organisatie [Organisatie](#TOrganisatie) . is gedefinieerd is als zijnde een onderdeel van de publieke sector door een juridisch kader.|
|Relatie met|[[publieke dienst] heeft als bevoegde instantie de [Publieke organisatie]](#Tbevoegde-instantie)|

## Sub {#TSub}

|{: .def}||
|-|-|
|Toelichting|sub [subcode](#TSub.subcode) van [Lid](#TLid) bestaat|
|Kenmerken|[subcode](#TSub-subcode)|
|Rollen|[Sub in relatie met Lid](#TSub-Lid)|
|Relatie met|[Wettelijke bron in relatie met Sub](#TWettelijke-bron-Sub)|

### subcode {#TSub-subcode}

|{: .def}||
|-|-|
|Eigenschap van|[Sub](#TSub)|
|Type|CharacterString|

## Wet {#TWet}

|{: .def}||
|-|-|
|Toelichting|Er is een wet genaamd [wetnaam](#TWet.wetnaam)|
|Kenmerken|[wetnaam](#TWet-wetnaam)|
|Relatie met|[Artikel in relatie met Wet](#TArtikel-Wet), [Wettelijke bron in relatie met Wet](#TWettelijke-bron-Wet)|

### wetnaam {#TWet-wetnaam}

|{: .def}||
|-|-|
|Eigenschap van|[Wet](#TWet)|
|Type|CharacterString|

## Wettelijke bron {#TWettelijke-bron}

|{: .def}||
|-|-|
|Begrip|[Wettelijke bron](#wettelijke-bron)|
|Rollen|[De [Wettelijke bron] verzorgt de wettelijke grondslag voor de [Externe motivatie uit wettelijke bron]](#TWettelijke-grondslag), [Wettelijke bron in relatie met Artikel](#TWettelijke-bron-Artikel), [Wettelijke bron in relatie met Lid](#TWettelijke-bron-Lid), [Wettelijke bron in relatie met Sub](#TWettelijke-bron-Sub), [Wettelijke bron in relatie met Wet](#TWettelijke-bron-Wet), [[Wettelijke bron] is de legitieme kennisbron voor begrip [Begrip]](#TLegitieme-kennisbron)|
|Relatie met|[Het werk van de [Organisatie] valt onder het juridisch regime van de [Wettelijke bron]](#TJuridisch-regime), [[Organisatorische activiteit] valt aanvullend onder het juridisch regime van [Wettelijke bron]](#TAanvullend-juridisch-regime)|

## publieke dienst {#Tpublieke-dienst}

|{: .def}||
|-|-|
|Begrip|[Publieke dienst](#publieke-dienst)|
|Toelichting|[publieke dienstnaam](#Tpublieke_dienst.publieke_dienstnaam) is een publieke dienst|
|Kenmerken|[publieke dienst identificatie](#TPublieke-dienst-identificatie), [publieke dienstbeschrijving](#TPublieke-dienst-wordt-omschreven), [publieke dienstnaam](#Tpublieke-dienst-publieke-dienstnaam)|
|Rollen|[[publieke dienst] heeft als bevoegde instantie de [Publieke organisatie]](#Tbevoegde-instantie)|

### publieke dienstbeschrijving {#TPublieke-dienst-wordt-omschreven}

|{: .def}||
|-|-|
|Toelichting|[publieke dienst](#Tpublieke_dienst) wordt omschreven als volgt: [publieke dienstbeschrijving]()|
|Eigenschap van|[publieke dienst](#Tpublieke-dienst)|
|Type|CharacterString|

### publieke dienstnaam {#Tpublieke-dienst-publieke-dienstnaam}

|{: .def}||
|-|-|
|Eigenschap van|[publieke dienst](#Tpublieke-dienst)|
|Type|CharacterString|

### publieke dienst identificatie {#TPublieke-dienst-identificatie}

|{: .def}||
|-|-|
|Toelichting|[publieke dienst](#Tpublieke_dienst) wordt geidentificeerd als [publieke dienst identificatie]()|
|Eigenschap van|[publieke dienst](#Tpublieke-dienst)|
|Type|CharacterString|

### Artikel in relatie met Wet {#TArtikel-Wet}

|{: .def}||
|-|-|
|Rol van|0..* [Artikel](#TArtikel)|
|Met|1..1 [Wet](#TWet)|

### Begrip in relatie met Begrippenkader {#TBegrip-Begrippenkader}

|{: .def}||
|-|-|
|Rol van|0..* [Begrip](#TBegrip)|
|Met|1..1 [Begrippenkader](#TBegrippenkader)|

### De [Organisatie] voert de [Organisatorische activiteit] uit {#TOrganisatie-voert-Organisatorische-activiteit-uit}

|{: .def}||
|-|-|
|Toelichting|De [Organisatie](#TOrganisatie) voert de [Organisatorische activiteit](#TOrganisatorische_activiteit) uit|
|Rol van|0..* [Organisatie](#TOrganisatie)|
|Met|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|

### De [Wettelijke bron] verzorgt de wettelijke grondslag voor de [Externe motivatie uit wettelijke bron] {#TWettelijke-grondslag}

|{: .def}||
|-|-|
|Toelichting|De [Wettelijke bron](#TWettelijke_bron) verzorgt de wettelijke grondslag voor de [Externe motivatie uit wettelijke bron](#TExterne_motivatie_uit_wettelijke_bron)|
|Rol van|0..1 [Wettelijke bron](#TWettelijke-bron)|
|Met|0..* [Externe motivatie uit wettelijke bron](#TExterne-motivatie-uit-wettelijke-bron)|

### De grondslag voor de [Organisatorische activiteit] is dat [Motivatie] {#TGrondslag-voor-Organisatorische-activiteit-is-Motivatie}

|{: .def}||
|-|-|
|Toelichting|De grondslag voor de [Organisatorische activiteit](#TOrganisatorische_activiteit) is dat [Motivatie](#TMotivatie)|
|Rol van|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Met|0..1 [Motivatie](#TMotivatie)|

### Deelproces [Deelproces] omvat gegevensverwerking [Gegevensverwerking] {#TDeelproces-omvat-Gegevensverwerking}

|{: .def}||
|-|-|
|Toelichting|Deelproces [Deelproces](#TDeelproces) omvat gegevensverwerking [Gegevensverwerking](#TGegevensverwerking)|
|Rol van|0..* [Deelproces](#TDeelproces)|
|Met|0..* [Gegevensverwerking](#TGegevensverwerking)|

### Gegevensobjecttype omvat Gegevenstype {#TGegevensobjecttype-omvat-Gegevenstype}

|{: .def}||
|-|-|
|Toelichting|[Gegevensobjecttype](#TGegevensobjecttype) heeft gegevenstype [Gegevenstype](#TGegevenstype)|
|Rol van|0..* [Gegevensobjecttype](#TGegevensobjecttype)|
|Met|1..* [Gegevenstype](#TGegevenstype)|

### Het werk van de [Organisatie] valt onder het juridisch regime van de [Wettelijke bron] {#TJuridisch-regime}

|{: .def}||
|-|-|
|Toelichting|Het werk van de [Organisatie](#TOrganisatie) valt onder het juridisch regime van de [Wettelijke bron](#TWettelijke_bron)|
|Rol van|0..* [Organisatie](#TOrganisatie)|
|Met|0..* [Wettelijke bron](#TWettelijke-bron)|

### Lid in relatie met Artikel {#TLid-Artikel}

|{: .def}||
|-|-|
|Rol van|0..* [Lid](#TLid)|
|Met|1..1 [Artikel](#TArtikel)|

### Sub in relatie met Lid {#TSub-Lid}

|{: .def}||
|-|-|
|Rol van|0..* [Sub](#TSub)|
|Met|1..1 [Lid](#TLid)|

### Wettelijke bron in relatie met Artikel {#TWettelijke-bron-Artikel}

|{: .def}||
|-|-|
|Rol van|1..1 [Wettelijke bron](#TWettelijke-bron)|
|Met|0..1 [Artikel](#TArtikel)|

### Wettelijke bron in relatie met Lid {#TWettelijke-bron-Lid}

|{: .def}||
|-|-|
|Rol van|1..1 [Wettelijke bron](#TWettelijke-bron)|
|Met|0..1 [Lid](#TLid)|

### Wettelijke bron in relatie met Sub {#TWettelijke-bron-Sub}

|{: .def}||
|-|-|
|Rol van|1..1 [Wettelijke bron](#TWettelijke-bron)|
|Met|0..1 [Sub](#TSub)|

### Wettelijke bron in relatie met Wet {#TWettelijke-bron-Wet}

|{: .def}||
|-|-|
|Rol van|1..1 [Wettelijke bron](#TWettelijke-bron)|
|Met|0..1 [Wet](#TWet)|

### [Deelproces] wordt uitgevoerd binnen [Bedrijfsfunctie] {#TDeelproces-wordt-uitgevoerd-binnen-Bedrijfsfunctie}

|{: .def}||
|-|-|
|Toelichting|[Deelproces](#TDeelproces) wordt uitgevoerd binnen [Bedrijfsfunctie](#TBedrijfsfunctie)|
|Rol van|0..* [Deelproces](#TDeelproces)|
|Met|0..* [Bedrijfsfunctie](#TBedrijfsfunctie)|

### [Elementaire gegevensverwerking] is onderdeel van [Gegevensdeling] {#TGegevensdeling-omvat-twee-elementaire-gegevensverwerkingen}

|{: .def}||
|-|-|
|Toelichting|[Elementaire gegevensverwerking](#TElementaire_gegevensverwerking) is onderdeel van [Gegevensdeling](#TGegevensdeling)|
|Rol van|0..* [Elementaire gegevensverwerking](#TElementaire-gegevensverwerking)|
|Met|0..* [Gegevensdeling](#TGegevensdeling)|

### [Externe motivatie uit Overeenkomst] volgt uit [Overeenkomst] {#TExterne-motivatie-volgt-uit-Overeenkomst}

|{: .def}||
|-|-|
|Toelichting|[Externe motivatie uit Overeenkomst](#TExterne_motivatie_uit_Overeenkomst) volgt uit [Overeenkomst](#TOvereenkomst)|
|Rol van|0..* [Externe motivatie uit Overeenkomst](#TExterne-motivatie-uit-Overeenkomst)|
|Met|0..* [Overeenkomst](#TOvereenkomst)|

### [Gegevensgebied] omvat [Gegevensobjecttype] {#TGegevensgebied-omvat-Gegevensobjecttype}

|{: .def}||
|-|-|
|Toelichting|[Gegevensgebied](#TGegevensgebied) omvat [Gegevensobjecttype](#TGegevensobjecttype)|
|Rol van|0..1 [Gegevensgebied](#TGegevensgebied)|
|Met|0..* [Gegevensobjecttype](#TGegevensobjecttype)|

### [Gegevensset] bevat gegevens van gegevensobjecttype [Gegevensobjecttype] {#TGegevensset-bevat-gegevens-van-Gegevensobjecttype}

|{: .def}||
|-|-|
|Toelichting|[Gegevensset](#TGegevensset) bevat gegevens van gegevensobjecttype [Gegevensobjecttype](#TGegevensobjecttype)|
|Rol van|0..* [Gegevensset](#TGegevensset)|
|Met|0..* [Gegevensobjecttype](#TGegevensobjecttype)|

### [Gegevensverwerking] verwerkt gegevensset [Gegevensset] {#TGegevensverwerking-verwerkt-Gegevensset}

|{: .def}||
|-|-|
|Toelichting|[Gegevensverwerking](#TGegevensverwerking) verwerkt gegevensset [Gegevensset](#TGegevensset)|
|Rol van|0..* [Gegevensverwerking](#TGegevensverwerking)|
|Met|0..* [Gegevensset](#TGegevensset)|

### [Logisch gegevensmodel] omvat [Gegevensobjecttype] {#TLogisch-gegevensmodel-omvat-Gegevensobjecttype}

|{: .def}||
|-|-|
|Toelichting|[Logisch gegevensmodel](#TLogisch_gegevensmodel) omvat [Gegevensobjecttype](#TGegevensobjecttype)|
|Rol van|0..* [Logisch gegevensmodel](#TLogisch-gegevensmodel)|
|Met|0..* [Gegevensobjecttype](#TGegevensobjecttype)|

### [Organisatie] heeft een afdeling [Organisatieonderdeel] {#TOrganisatie-heeft-Organisatieonderdeel}

|{: .def}||
|-|-|
|Toelichting|[Organisatie](#TOrganisatie) heeft een afdeling [Organisatieonderdeel](#TOrganisatieonderdeel)|
|Rol van|0..* [Organisatie](#TOrganisatie)|
|Met|0..* [Organisatieonderdeel](#TOrganisatieonderdeel)|

### [Organisatie] heeft een bedrijfsfunctie [Bedrijfsfunctie] {#TOrganisatie-heeft-Bedrijfsfunctie}

|{: .def}||
|-|-|
|Toelichting|[Organisatie](#TOrganisatie) heeft een bedrijfsfunctie [Bedrijfsfunctie](#TBedrijfsfunctie)|
|Rol van|0..* [Organisatie](#TOrganisatie)|
|Met|0..* [Bedrijfsfunctie](#TBedrijfsfunctie)|

### [Organisatorische activiteit] valt aanvullend onder het juridisch regime van [Wettelijke bron] {#TAanvullend-juridisch-regime}

|{: .def}||
|-|-|
|Toelichting|[Organisatorische activiteit](#TOrganisatorische_activiteit) valt aanvullend onder het juridisch regime van [Wettelijke bron](#TWettelijke_bron)|
|Rol van|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Met|0..* [Wettelijke bron](#TWettelijke-bron)|

### [Wettelijke bron] is de legitieme kennisbron voor begrip [Begrip] {#TLegitieme-kennisbron}

|{: .def}||
|-|-|
|Toelichting|[Wettelijke bron](#TWettelijke_bron) is de legitieme kennisbron voor begrip [Begrip](#TBegrip)|
|Rol van|0..* [Wettelijke bron](#TWettelijke-bron)|
|Met|0..* [Begrip](#TBegrip)|

### [publieke dienst] heeft als bevoegde instantie de [Publieke organisatie] {#Tbevoegde-instantie}

|{: .def}||
|-|-|
|Toelichting|[publieke dienst](#Tpublieke_dienst) heeft als bevoegde instantie de [Publieke organisatie](#TPublieke_organisatie)|
|Rol van|0..* [publieke dienst](#Tpublieke-dienst)|
|Met|0..1 [Publieke organisatie](#TPublieke-organisatie)|

### deelproces [Deelproces] is onderdeel van [Organisatorische activiteit] {#TDeelproces-is-onderdeel-van-Organisatorische-activiteit}

|{: .def}||
|-|-|
|Toelichting|deelproces [Deelproces](#TDeelproces) is onderdeel van [Organisatorische activiteit](#TOrganisatorische_activiteit)|
|Rol van|0..* [Deelproces](#TDeelproces)|
|Met|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|

## Waardetypering en referentielijsten

