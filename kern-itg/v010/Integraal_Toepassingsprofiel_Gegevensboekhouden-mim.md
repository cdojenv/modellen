# CIM Integraal Toepassingsprofiel Gegevensboekhouden

![](Integraal-Toepassingsprofiel-Gegevensboekhouden.svg "Conceptueel informatiemodel Integraal Toepassingsprofiel Gegevensboekhouden")

- [Afspraak](#TAfspraak)
- [Bedrijfsfunctie](#TBedrijfsfunctie)
- [Deelproces](#TDeelproces)
- [Gegevensverwerking](#TGegevensverwerking)
  - [Gegevensdeling](#TGegevensdeling)
  - [Gegevensgebruik](#TGegevensgebruik)
- [Motivatie](#TMotivatie)
  - [Externe motivatie](#TExterne-motivatie)
    - [Externe motivatie uit Afspraak](#TExterne-motivatie-uit-Afspraak)
    - [Externe motivatie uit wet- en regelgeving](#TExterne-motivatie-uit-wet-en-regelgeving)
  - [Interne motivatie](#TInterne-motivatie)
- [Organisatie](#TOrganisatie)
- [Organisatorische activiteit](#TOrganisatorische-activiteit)
- [Wet en regelgeving](#TWet-en-regelgeving)

## Afspraak {#TAfspraak}

|{: .def}||
|-|-|
|Begrip|[Afspraak](#afspraak)|
|Toelichting|[beschrijving](#TAfspraak.beschrijving) is een afspraak|
|Kenmerken|[beschrijving](#TAfspraak-beschrijving)|
|Relatie met|[[Externe motivatie uit Afspraak] volgt uit [Afspraak]](#TExterne-motivatie-uit-Afspraak-volgt-uit-Afspraak)|

### beschrijving {#TAfspraak-beschrijving}

|{: .def}||
|-|-|
|Eigenschap van|[Afspraak](#TAfspraak)|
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

## Externe motivatie {#TExterne-motivatie}

|{: .def}||
|-|-|
|Begrip|[Externe motivatie](#externe-motivatie)|
|Supertype|[Motivatie](#TMotivatie)|
|Subtype(s)|[Externe motivatie uit wet- en regelgeving](#TExterne-motivatie-uit-wet-en-regelgeving), [Externe motivatie uit Afspraak](#TExterne-motivatie-uit-Afspraak)|
|Toelichting|[Motivatie](#TMotivatie) is een externe motivatie|

## Externe motivatie uit Afspraak {#TExterne-motivatie-uit-Afspraak}

|{: .def}||
|-|-|
|Supertype|[Externe motivatie](#TExterne-motivatie)|
|Toelichting|Externe motivatie [Externe motivatie](#TExterne_motivatie) ontstaat uit een afspraak.|
|Rollen|[[Externe motivatie uit Afspraak] volgt uit [Afspraak]](#TExterne-motivatie-uit-Afspraak-volgt-uit-Afspraak)|

## Externe motivatie uit wet- en regelgeving {#TExterne-motivatie-uit-wet-en-regelgeving}

|{: .def}||
|-|-|
|Supertype|[Externe motivatie](#TExterne-motivatie)|
|Toelichting|Externe motivatie [Externe motivatie](#TExterne_motivatie) ontstaat uit wet- en regelgeving.|
|Relatie met|[De [Wet en regelgeving] verzorgt de wettelijke grondslag voor het [Externe motivatie uit wet- en regelgeving]](#TWettelijke-grondslag)|

## Gegevensdeling {#TGegevensdeling}

|{: .def}||
|-|-|
|Begrip|[Gegevensdeling](#gegevensdeling)|
|Supertype|[Gegevensverwerking](#TGegevensverwerking)|
|Toelichting|Gegevensverwerking [Gegevensverwerking](#TGegevensverwerking) .|

## Gegevensgebruik {#TGegevensgebruik}

|{: .def}||
|-|-|
|Begrip|[Gegevensgebruik](#gegevensgebruik)|
|Supertype|[Gegevensverwerking](#TGegevensverwerking)|
|Toelichting|Gegevensverwerking [Gegevensverwerking](#TGegevensverwerking) is gegevensgebruik.|

## Gegevensverwerking {#TGegevensverwerking}

|{: .def}||
|-|-|
|Begrip|[Gegevensverwerking](#gegevensverwerking)|
|Subtype(s)|[Gegevensdeling](#TGegevensdeling), [Gegevensgebruik](#TGegevensgebruik)|
|Toelichting|[gegevensverwerkingsnaam](#TGegevensverwerking.gegevensverwerkingsnaam) is een gegevensverwerking|
|Kenmerken|[gegevensverwerkingsnaam](#TGegevensverwerking-gegevensverwerkingsnaam)|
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
|Toelichting|[officiële naam](#TOrganisatie.offici_le_naam) bestaat.|
|Kenmerken|[officiële naam](#TOrganisatie-offici-le-naam)|
|Rollen|[De [Organisatie] voert de [Organisatorische activiteit] uit](#TOrganisatie-voert-Organisatorische-activiteit-uit), [Het werk van de [Organisatie] valt onder het juridisch regime van de [Wet en regelgeving]](#TJuridisch-regime), [[Organisatie] heeft een bedrijfsfunctie [Bedrijfsfunctie]](#TOrganisatie-heeft-Bedrijfsfunctie)|

### officiële naam {#TOrganisatie-offici-le-naam}

|{: .def}||
|-|-|
|Eigenschap van|[Organisatie](#TOrganisatie)|
|Type|CharacterString|

## Organisatorische activiteit {#TOrganisatorische-activiteit}

|{: .def}||
|-|-|
|Begrip|[Organisatorische activiteit](#organisatorische-activiteit)|
|Toelichting|Organisatorische activiteit [organisatorischeactiviteitnaam](#TOrganisatorische_activiteit.organisatorischeactiviteitnaam) bestaat|
|Kenmerken|[organisatorischeactiviteitnaam](#TOrganisatorische-activiteit-organisatorischeactiviteitnaam)|
|Rollen|[De grondslag voor de [Organisatorische activiteit] is dat [Motivatie]](#TGrondslag-voor-Organisatorische-activiteit-is-Motivatie), [[Organisatorische activiteit] valt aanvullend onder het juridisch regime van [Wet en regelgeving]](#TAanvullend-juridisch-regime)|
|Relatie met|[De [Organisatie] voert de [Organisatorische activiteit] uit](#TOrganisatie-voert-Organisatorische-activiteit-uit), [deelproces [Deelproces] is onderdeel van [Organisatorische activiteit]](#TDeelproces-is-onderdeel-van-Organisatorische-activiteit)|

### organisatorischeactiviteitnaam {#TOrganisatorische-activiteit-organisatorischeactiviteitnaam}

|{: .def}||
|-|-|
|Eigenschap van|[Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Type|CharacterString|

## Wet en regelgeving {#TWet-en-regelgeving}

|{: .def}||
|-|-|
|Toelichting|Wet en regelgeving [wetsverwijziging](#TWet_en_regelgeving.wetsverwijziging)|
|Kenmerken|[wetsverwijziging](#TWet-en-regelgeving-wetsverwijziging)|
|Rollen|[De [Wet en regelgeving] verzorgt de wettelijke grondslag voor het [Externe motivatie uit wet- en regelgeving]](#TWettelijke-grondslag)|
|Relatie met|[Het werk van de [Organisatie] valt onder het juridisch regime van de [Wet en regelgeving]](#TJuridisch-regime), [[Organisatorische activiteit] valt aanvullend onder het juridisch regime van [Wet en regelgeving]](#TAanvullend-juridisch-regime)|

### wetsverwijziging {#TWet-en-regelgeving-wetsverwijziging}

|{: .def}||
|-|-|
|Eigenschap van|[Wet en regelgeving](#TWet-en-regelgeving)|
|Type|CharacterString|

### De [Organisatie] voert de [Organisatorische activiteit] uit {#TOrganisatie-voert-Organisatorische-activiteit-uit}

|{: .def}||
|-|-|
|Toelichting|De [Organisatie](#TOrganisatie) voert de [Organisatorische activiteit](#TOrganisatorische_activiteit) uit|
|Rol van|0..* [Organisatie](#TOrganisatie)|
|Met|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|

### De [Wet en regelgeving] verzorgt de wettelijke grondslag voor het [Externe motivatie uit wet- en regelgeving] {#TWettelijke-grondslag}

|{: .def}||
|-|-|
|Toelichting|De [Wet en regelgeving](#TWet_en_regelgeving) verzorgt de wettelijke grondslag voor het [Externe motivatie uit wet- en regelgeving](#TExterne_motivatie_uit_wet-_en_regelgeving)|
|Rol van|0..1 [Wet en regelgeving](#TWet-en-regelgeving)|
|Met|0..* [Externe motivatie uit wet- en regelgeving](#TExterne-motivatie-uit-wet-en-regelgeving)|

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

### Het werk van de [Organisatie] valt onder het juridisch regime van de [Wet en regelgeving] {#TJuridisch-regime}

|{: .def}||
|-|-|
|Toelichting|Het werk van de [Organisatie](#TOrganisatie) valt onder het juridisch regime van de [Wet en regelgeving](#TWet_en_regelgeving)|
|Rol van|0..* [Organisatie](#TOrganisatie)|
|Met|0..* [Wet en regelgeving](#TWet-en-regelgeving)|

### [Deelproces] wordt uitgevoerd binnen [Bedrijfsfunctie] {#TDeelproces-wordt-uitgevoerd-binnen-Bedrijfsfunctie}

|{: .def}||
|-|-|
|Toelichting|[Deelproces](#TDeelproces) wordt uitgevoerd binnen [Bedrijfsfunctie](#TBedrijfsfunctie)|
|Rol van|0..* [Deelproces](#TDeelproces)|
|Met|0..* [Bedrijfsfunctie](#TBedrijfsfunctie)|

### [Externe motivatie uit Afspraak] volgt uit [Afspraak] {#TExterne-motivatie-uit-Afspraak-volgt-uit-Afspraak}

|{: .def}||
|-|-|
|Toelichting|[Externe motivatie uit Afspraak](#TExterne_motivatie_uit_Afspraak) volgt uit [Afspraak](#TAfspraak)|
|Rol van|0..* [Externe motivatie uit Afspraak](#TExterne-motivatie-uit-Afspraak)|
|Met|0..* [Afspraak](#TAfspraak)|

### [Organisatie] heeft een bedrijfsfunctie [Bedrijfsfunctie] {#TOrganisatie-heeft-Bedrijfsfunctie}

|{: .def}||
|-|-|
|Toelichting|[Organisatie](#TOrganisatie) heeft een bedrijfsfunctie [Bedrijfsfunctie](#TBedrijfsfunctie)|
|Rol van|0..* [Organisatie](#TOrganisatie)|
|Met|0..* [Bedrijfsfunctie](#TBedrijfsfunctie)|

### [Organisatorische activiteit] valt aanvullend onder het juridisch regime van [Wet en regelgeving] {#TAanvullend-juridisch-regime}

|{: .def}||
|-|-|
|Toelichting|[Organisatorische activiteit](#TOrganisatorische_activiteit) valt aanvullend onder het juridisch regime van [Wet en regelgeving](#TWet_en_regelgeving)|
|Rol van|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Met|0..* [Wet en regelgeving](#TWet-en-regelgeving)|

### deelproces [Deelproces] is onderdeel van [Organisatorische activiteit] {#TDeelproces-is-onderdeel-van-Organisatorische-activiteit}

|{: .def}||
|-|-|
|Toelichting|deelproces [Deelproces](#TDeelproces) is onderdeel van [Organisatorische activiteit](#TOrganisatorische_activiteit)|
|Rol van|0..* [Deelproces](#TDeelproces)|
|Met|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|

## Waardetypering en referentielijsten

