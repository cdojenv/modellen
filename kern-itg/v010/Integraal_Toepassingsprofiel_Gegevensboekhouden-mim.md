# CIM Integraal Toepassingsprofiel Gegevensboekhouden

![](Integraal-Toepassingsprofiel-Gegevensboekhouden.svg "Conceptueel informatiemodel Integraal Toepassingsprofiel Gegevensboekhouden")

- [Afspraak](#TAfspraak)
- [Artikel](#TArtikel)
- [Bedrijfsfunctie](#TBedrijfsfunctie)
- [Deelproces](#TDeelproces)
- [Gegevensverwerking](#TGegevensverwerking)
  - [Gegevensgebruik](#TGegevensgebruik)
- [Lid](#TLid)
- [Motivatie](#TMotivatie)
  - [Externe motivatie](#TExterne-motivatie)
    - [Externe motivatie uit Afspraak](#TExterne-motivatie-uit-Afspraak)
    - [Externe motivatie uit wet- en regelgeving](#TExterne-motivatie-uit-wet-en-regelgeving)
  - [Interne motivatie](#TInterne-motivatie)
- [Organisatie](#TOrganisatie)
- [Organisatorische activiteit](#TOrganisatorische-activiteit)
- [Sub](#TSub)
- [Wet](#TWet)
- [Wet- en Regelgeving](#TWet-en-Regelgeving)

## Afspraak {#TAfspraak}

|{: .def}||
|-|-|
|Begrip|[Afspraak](#afspraak)|
|Toelichting|[beschrijving](#TAfspraak.beschrijving)|
|Kenmerken|[beschrijving](#TAfspraak-beschrijving)|
|Relatie met|[](#TExterne-motivatie-uit-Afspraak-volgt-uit-Afspraak)|

### beschrijving {#TAfspraak-beschrijving}

|{: .def}||
|-|-|
|Eigenschap van|[Afspraak](#TAfspraak)|
|Type|CharacterString|

## Artikel {#TArtikel}

|{: .def}||
|-|-|
|Toelichting|artikel [artikelnummer](#TArtikel.artikelnummer) in [Wet](#TWet)|
|Kenmerken|[artikelnummer](#TArtikel-artikelnummer)|
|Rollen|[Artikel in relatie met Wet](#TArtikel-Wet)|
|Relatie met|[Lid in relatie met Artikel](#TLid-Artikel), [Wet- en Regelgeving in relatie met Artikel](#TWet-en-Regelgeving-Artikel)|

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
|Relatie met|[](#TOrganisatie-heeft-Bedrijfsfunctie), [](#TDeelproces-wordt-uitgevoerd-binnen-Bedrijfsfunctie)|

### bedrijfsfunctienaam {#TBedrijfsfunctie-bedrijfsfunctienaam}

|{: .def}||
|-|-|
|Eigenschap van|[Bedrijfsfunctie](#TBedrijfsfunctie)|
|Type|CharacterString|

## Deelproces {#TDeelproces}

|{: .def}||
|-|-|
|Begrip|[Deelproces](#deelproces)|
|Toelichting|[deelprocesnaam](#TDeelproces.deelprocesnaam)|
|Kenmerken|[deelprocesnaam](#TDeelproces-deelprocesnaam)|
|Rollen|[](#TDeelproces-omvat-Gegevensverwerking), [](#TDeelproces-wordt-uitgevoerd-binnen-Bedrijfsfunctie), [](#TDeelproces-is-onderdeel-van-Organisatorische-activiteit)|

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
|Toelichting|[Motivatie](#TMotivatie) is een externe motivatie.|

## Externe motivatie uit Afspraak {#TExterne-motivatie-uit-Afspraak}

|{: .def}||
|-|-|
|Supertype|[Externe motivatie](#TExterne-motivatie)|
|Toelichting|[Externe motivatie](#TExterne_motivatie) uit afspraak.|
|Rollen|[](#TExterne-motivatie-uit-Afspraak-volgt-uit-Afspraak)|

## Externe motivatie uit wet- en regelgeving {#TExterne-motivatie-uit-wet-en-regelgeving}

|{: .def}||
|-|-|
|Supertype|[Externe motivatie](#TExterne-motivatie)|
|Toelichting|[Externe motivatie](#TExterne_motivatie) uit wet- en regelgeving.|
|Relatie met|[](#TWettelijke-grondslag)|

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
|Subtype(s)|[Gegevensgebruik](#TGegevensgebruik)|
|Toelichting|[gegevensverwerkingsnaam](#TGegevensverwerking.gegevensverwerkingsnaam) is een gegevensverwerking|
|Kenmerken|[gegevensverwerkingsnaam](#TGegevensverwerking-gegevensverwerkingsnaam)|
|Relatie met|[](#TDeelproces-omvat-Gegevensverwerking)|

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
|Toelichting|[Motivatie](#TMotivatie) is een interne motivatie.|

## Lid {#TLid}

|{: .def}||
|-|-|
|Toelichting|lid [lidnummer](#TLid.lidnummer) in [Artikel](#TArtikel)|
|Kenmerken|[lidnummer](#TLid-lidnummer)|
|Rollen|[Lid in relatie met Artikel](#TLid-Artikel)|
|Relatie met|[Sub in relatie met Lid](#TSub-Lid), [Wet- en Regelgeving in relatie met Lid](#TWet-en-Regelgeving-Lid)|

### lidnummer {#TLid-lidnummer}

|{: .def}||
|-|-|
|Eigenschap van|[Lid](#TLid)|
|Type|Integer|

## Motivatie {#TMotivatie}

|{: .def}||
|-|-|
|Begrip|[Motivatie](#motivatie)|
|Subtype(s)|[Interne motivatie](#TInterne-motivatie), [Externe motivatie](#TExterne-motivatie)|
|Toelichting|[motivatienaam](#TMotivatie.motivatienaam) is een motivatie|
|Kenmerken|[motivatienaam](#TMotivatie-motivatienaam)|
|Relatie met|[](#TGrondslag-voor-Organisatorische-activiteit-is-Motivatie)|

### motivatienaam {#TMotivatie-motivatienaam}

|{: .def}||
|-|-|
|Eigenschap van|[Motivatie](#TMotivatie)|
|Type|CharacterString|

## Organisatie {#TOrganisatie}

|{: .def}||
|-|-|
|Begrip|[Organisatie](#organisatie)|
|Toelichting|[organisatienaam](#TOrganisatie.organisatienaam)|
|Kenmerken|[organisatienaam](#TOrganisatie-organisatienaam)|
|Rollen|[](#TJuridisch-regime), [](#TOrganisatie-voert-Organisatorische-activiteit-uit), [](#TOrganisatie-heeft-Bedrijfsfunctie)|

### organisatienaam {#TOrganisatie-organisatienaam}

|{: .def}||
|-|-|
|Eigenschap van|[Organisatie](#TOrganisatie)|
|Type|CharacterString|

## Organisatorische activiteit {#TOrganisatorische-activiteit}

|{: .def}||
|-|-|
|Begrip|[Organisatorische activiteit](#organisatorische-activiteit)|
|Toelichting|Organisatorische activiteit [organisatorischeactiviteitnaam](#TOrganisatorische_activiteit.organisatorischeactiviteitnaam)|
|Kenmerken|[organisatorischeactiviteitnaam](#TOrganisatorische-activiteit-organisatorischeactiviteitnaam)|
|Rollen|[](#TGrondslag-voor-Organisatorische-activiteit-is-Motivatie), [](#TAanvullend-juridisch-regime)|
|Relatie met|[](#TOrganisatie-voert-Organisatorische-activiteit-uit), [](#TDeelproces-is-onderdeel-van-Organisatorische-activiteit)|

### organisatorischeactiviteitnaam {#TOrganisatorische-activiteit-organisatorischeactiviteitnaam}

|{: .def}||
|-|-|
|Eigenschap van|[Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Type|CharacterString|

## Sub {#TSub}

|{: .def}||
|-|-|
|Toelichting|Er is een sub [subcode](#TSub.subcode) van [Lid](#TLid)|
|Kenmerken|[subcode](#TSub-subcode)|
|Rollen|[Sub in relatie met Lid](#TSub-Lid)|
|Relatie met|[Wet- en Regelgeving in relatie met Sub](#TWet-en-Regelgeving-Sub)|

### subcode {#TSub-subcode}

|{: .def}||
|-|-|
|Eigenschap van|[Sub](#TSub)|
|Type|CharacterString|

## Wet {#TWet}

|{: .def}||
|-|-|
|Begrip|[Wet](#wet)|
|Toelichting|Er is een wet genaamd [wetnaam](#TWet.wetnaam)|
|Kenmerken|[wetnaam](#TWet-wetnaam)|
|Relatie met|[Artikel in relatie met Wet](#TArtikel-Wet), [Wet- en Regelgeving in relatie met Wet](#TWet-en-Regelgeving-Wet)|

### wetnaam {#TWet-wetnaam}

|{: .def}||
|-|-|
|Eigenschap van|[Wet](#TWet)|
|Type|CharacterString|

## Wet- en Regelgeving {#TWet-en-Regelgeving}

|{: .def}||
|-|-|
|Begrip|[Wet- en regelgeving](#wet-en-regelgeving)|
|Rollen|[](#TWettelijke-grondslag), [Wet- en Regelgeving in relatie met Artikel](#TWet-en-Regelgeving-Artikel), [Wet- en Regelgeving in relatie met Lid](#TWet-en-Regelgeving-Lid), [Wet- en Regelgeving in relatie met Sub](#TWet-en-Regelgeving-Sub), [Wet- en Regelgeving in relatie met Wet](#TWet-en-Regelgeving-Wet)|
|Relatie met|[](#TJuridisch-regime), [](#TAanvullend-juridisch-regime)|

###  {#TExterne-motivatie-uit-Afspraak-volgt-uit-Afspraak}

|{: .def}||
|-|-|
|Toelichting|[Externe motivatie uit Afspraak](#TExterne_motivatie_uit_Afspraak) volgt uit [Afspraak](#TAfspraak)|
|Rol van|0..* [Externe motivatie uit Afspraak](#TExterne-motivatie-uit-Afspraak)|
|Met|0..* [Afspraak](#TAfspraak)|

###  {#TJuridisch-regime}

|{: .def}||
|-|-|
|Toelichting|Het werk van de [Organisatie](#TOrganisatie) valt onder het juridisch regime van de [Wet- en Regelgeving](#TWet-_en_Regelgeving)|
|Rol van|0..* [Organisatie](#TOrganisatie)|
|Met|0..* [Wet- en Regelgeving](#TWet-en-Regelgeving)|

###  {#TDeelproces-omvat-Gegevensverwerking}

|{: .def}||
|-|-|
|Toelichting|Deelproces [Deelproces](#TDeelproces) omvat gegevensverwerking [Gegevensverwerking](#TGegevensverwerking)|
|Rol van|0..* [Deelproces](#TDeelproces)|
|Met|0..* [Gegevensverwerking](#TGegevensverwerking)|

###  {#TOrganisatie-voert-Organisatorische-activiteit-uit}

|{: .def}||
|-|-|
|Toelichting|De [Organisatie](#TOrganisatie) voert de [Organisatorische activiteit](#TOrganisatorische_activiteit) uit|
|Rol van|0..* [Organisatie](#TOrganisatie)|
|Met|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|

###  {#TOrganisatie-heeft-Bedrijfsfunctie}

|{: .def}||
|-|-|
|Toelichting|[Organisatie](#TOrganisatie) heeft een bedrijfsfunctie [Bedrijfsfunctie](#TBedrijfsfunctie)|
|Rol van|0..* [Organisatie](#TOrganisatie)|
|Met|0..* [Bedrijfsfunctie](#TBedrijfsfunctie)|

###  {#TGrondslag-voor-Organisatorische-activiteit-is-Motivatie}

|{: .def}||
|-|-|
|Toelichting|De grondslag voor de [Organisatorische activiteit](#TOrganisatorische_activiteit) is dat [Motivatie](#TMotivatie)|
|Rol van|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Met|0..1 [Motivatie](#TMotivatie)|

###  {#TWettelijke-grondslag}

|{: .def}||
|-|-|
|Toelichting|De [Wet- en Regelgeving](#TWet-_en_Regelgeving) verzorgt de wettelijke grondslag voor het [Externe motivatie uit wet- en regelgeving](#TExterne_motivatie_uit_wet-_en_regelgeving)|
|Rol van|0..1 [Wet- en Regelgeving](#TWet-en-Regelgeving)|
|Met|0..* [Externe motivatie uit wet- en regelgeving](#TExterne-motivatie-uit-wet-en-regelgeving)|

###  {#TDeelproces-wordt-uitgevoerd-binnen-Bedrijfsfunctie}

|{: .def}||
|-|-|
|Toelichting|[Deelproces](#TDeelproces) wordt uitgevoerd binnen [Bedrijfsfunctie](#TBedrijfsfunctie)|
|Rol van|0..* [Deelproces](#TDeelproces)|
|Met|0..* [Bedrijfsfunctie](#TBedrijfsfunctie)|

###  {#TDeelproces-is-onderdeel-van-Organisatorische-activiteit}

|{: .def}||
|-|-|
|Toelichting|deelproces [Deelproces](#TDeelproces) is onderdeel van [Organisatorische activiteit](#TOrganisatorische_activiteit)|
|Rol van|0..* [Deelproces](#TDeelproces)|
|Met|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|

###  {#TAanvullend-juridisch-regime}

|{: .def}||
|-|-|
|Toelichting|[Organisatorische activiteit](#TOrganisatorische_activiteit) valt aanvullend onder het juridisch regime van [Wet- en Regelgeving](#TWet-_en_Regelgeving)|
|Rol van|0..* [Organisatorische activiteit](#TOrganisatorische-activiteit)|
|Met|0..* [Wet- en Regelgeving](#TWet-en-Regelgeving)|

### Artikel in relatie met Wet {#TArtikel-Wet}

|{: .def}||
|-|-|
|Rol van|0..* [Artikel](#TArtikel)|
|Met|1..1 [Wet](#TWet)|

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

### Wet- en Regelgeving in relatie met Artikel {#TWet-en-Regelgeving-Artikel}

|{: .def}||
|-|-|
|Rol van|1..1 [Wet- en Regelgeving](#TWet-en-Regelgeving)|
|Met|0..1 [Artikel](#TArtikel)|

### Wet- en Regelgeving in relatie met Lid {#TWet-en-Regelgeving-Lid}

|{: .def}||
|-|-|
|Rol van|1..1 [Wet- en Regelgeving](#TWet-en-Regelgeving)|
|Met|0..1 [Lid](#TLid)|

### Wet- en Regelgeving in relatie met Sub {#TWet-en-Regelgeving-Sub}

|{: .def}||
|-|-|
|Rol van|1..1 [Wet- en Regelgeving](#TWet-en-Regelgeving)|
|Met|0..1 [Sub](#TSub)|

### Wet- en Regelgeving in relatie met Wet {#TWet-en-Regelgeving-Wet}

|{: .def}||
|-|-|
|Rol van|1..1 [Wet- en Regelgeving](#TWet-en-Regelgeving)|
|Met|0..1 [Wet](#TWet)|

## Waardetypering en referentielijsten

