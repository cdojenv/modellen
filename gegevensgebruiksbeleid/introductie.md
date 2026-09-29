# Introductie {#Intro}

In deze introductie worden de gemodelleerde begrippen in het Gegevensgebruiksbeleid van het Ministerie van Justitie en Veiligheid verbonden in een verhaal, waardoor het model begrijpelijker wordt.

Elke paragraaf vertelt het verhaal van één onderwerp uit het model: welke vraag we willen kunnen beantwoorden, welke gegevens we daarvoor vastleggen, en hoe die gegevens samenhangen met de rest van het model. Waar een begrip in het [begrippenkader](#begrippen) is gedefinieerd, verwijzen we naar die definitie. Waar het om een element uit het model gaat waarvoor (nog) geen begrip is gedefinieerd, verwijzen we naar het [conceptuele informatiemodel](#cim-gegevensgebruiksbeleid).

Als doorlopend voorbeeld gebruiken we, net als in het [[Gegevenskwaliteitsbeleid]], de organisatorische activiteit *monitoren van en rapporteren over jeugdcriminaliteit*.

## Gegevensgebruiksbeleid {#IntroGegevensgebruik}

Het gebruik van gegevens binnen het Ministerie van Justitie en Veiligheid is onderhevig aan het [gegevensgebruiksbeleid](#gegevensgebruiksbeleid) zoals beschreven in het [[Gegevensgebruiksbeleid]]. Onder [gegevensgebruik](#gegevensgebruik) verstaan we daarbij iedere vorm van [gegevensverwerking](#gegevensverwerking).

Het [gegevensgebruiksbeleid](#gegevensgebruiksbeleid) schrijft voor dat we systematisch vastleggen welke [gegevensverwerking](#gegevensverwerking)en plaatsvinden en wat daarbij gebeurt.

Hiervoor leggen we de volgende zaken vast:

* De [organisatorische activiteit](#organisatorische-activiteit) waarvoor gegevens worden verwerkt, en de reden waarom die activiteit bestaat (zie [Organisatorische activiteit](#IntroOrganisatorischeActiviteit) en [Motivatie](#IntroMotivatie));
* De details over de [gegevensverwerking](#gegevensverwerking) waar het om gaat (zie [Gegevensverwerking](#IntroGegevensverwerking));
* Het [juridisch regime](#juridisch-regime) waar de verwerking onder valt (zie [Juridisch regime](#IntroJuridischRegime));
* De [gebruiksafspraken](#gebruiksafspraak) die gelden rondom het gebruik van de gegevens (zie [Afspraken](#IntroAfspraken));
* De specificatie van de gegevens die worden verwerkt in de [gegevenssetspecificatie](#TGegevenssetspecificatie), inclusief de onderliggende specificaties en de typering van de gegevens (zie [Gegevensspecificatie](#IntroGegevensspecificatie) en [Gegevenstypering](#IntroGegevenstypering));
* De semantiek van de gegevens in de vorm van een [begrippenkader](#begrippenkader) (zie [Begrippenkader](#IntroBegrippenkader));
* De opgelegde beperkingen, zoals een eventuele [gebruiksbeperking](#gebruiksbeperking) of een eventuele [openbaarmakingsbeperking](#openbaarmakingsbeperking) (zie [Gebruiksbeperking](#IntroGebruiksbeperking) en [Openbaarmakingsbeperking](#IntroOpenbaarmakingsbeperking));
* De [classificatie](#classificatie)s van de organisatorische activiteit, de gegevensverwerking en de gegevens (zie [Classificaties](#IntroClassificaties));
* De manier waarop duurzame toegankelijkheid wordt geborgd, door de relatie met de [selectielijst](#selectielijst) (zie [Duurzame toegankelijkheid](#IntroDuurzameToegankelijkheid)).

Als de gegevensverwerking een [gegevensverwerking persoonsgegevens](#TGegevensverwerking-persoonsgegevens) is, dan leggen we ook de categorieën betrokkenen en een [DPIA](#dpia) of [pre-scan DPIA](#TPre-scan-DPIA) vast (zie [Persoonsgegevens en DPIA](#IntroPersoonsgegevensEnDPIA)).

## Organisatorische activiteit {#IntroOrganisatorischeActiviteit}

Gegevens worden nooit zomaar verwerkt. Een gegevensverwerking vindt altijd plaats binnen een [organisatorische activiteit](#organisatorische-activiteit): een typering van een activiteit die de organisatie uitvoert of uit moet voeren. Het gaat daarbij om het soort activiteit, zoals een [zaaktype](#TZaaktype) of een [bedrijfsprocestype](#TBedrijfsprocestype), en niet om de individuele zaken of procesinstanties.

Een [organisatorische activiteit](#organisatorische-activiteit) wordt uniek gekenmerkt door een code en heeft altijd een naam. Verder leggen we vast:

* De [partij](#TPartij) die verantwoordelijk is voor de organisatorische activiteit. Er is altijd precies één verantwoordelijke partij. Andere partijen kunnen bij de activiteit betrokken zijn.
* De [functionaris](#TFunctionaris) die eindverantwoordelijk (*accountable*) is voor de organisatorische activiteit en het juist en volledig registreren en onderhouden ervan. Iedere organisatorische activiteit heeft precies één accountable functionaris. Deze kan een uitvoeringsverantwoordelijke (*responsible*) aanstellen; deze tweede rol is optioneel.
* De [grondslag van de organisatorische activiteit](#grondslag-van-organisatorische-activiteit): de reden waarom de activiteit bestaat. Elke organisatorische activiteit heeft minimaal één grondslag. Dit wordt verder uitgewerkt in de paragraaf [Motivatie](#IntroMotivatie).
* De [wet- en regelgeving](#TWet-en-Regelgeving) waaraan de organisatorische activiteit onderhevig is. Dat kan meer dan één wet zijn, bijvoorbeeld de [[AVG]] én de [[Archiefwet]].
* De [gegevensverwerking](#gegevensverwerking)en die binnen de organisatorische activiteit plaatsvinden. Een organisatorische activiteit kan niet worden uitgevoerd zonder gegevens te verwerken, dus er is altijd minimaal één gegevensverwerking.
* De [afsluitende gegevensverwerking](#TAfsluitende-gegevensverwerking) waarmee de organisatorische activiteit wordt afgesloten: een gegevensverwerking van het type overbrengen of vernietigen. Elke organisatorische activiteit heeft er minimaal één (zie [Duurzame toegankelijkheid](#IntroDuurzameToegankelijkheid)).
* De [procesclassificatie](#procesclassificatie), die aangeeft hoe kritiek de activiteit is voor het functioneren van de organisatie (zie [Classificaties](#IntroClassificaties)).
* De [selectielijst](#selectielijst) waarin de activiteit voorkomt (zie [Duurzame toegankelijkheid](#IntroDuurzameToegankelijkheid)).

### Inrichting {#IntroInrichting}

Om te begrijpen waar in de organisatie de gegevens worden verwerkt, leggen we ook vast hoe de organisatorische activiteit is ingericht.

Een organisatorische activiteit kan bestaan uit [deelprocestypen](#deelprocestype). Elk deelprocestype wordt uitgevoerd onder verantwoordelijkheid van hooguit één [bedrijfsfunctie](#bedrijfsfunctie), zoals de salarisadministratie of het gebouwbeheer. Een deelprocestype kan op zijn beurt worden opgedeeld in [processtaptypen](#TProcesstaptype), die worden uitgevoerd door [actoren](#TActor), zoals een persoon in een bepaalde rol, een systeem of een dienst. Op de overgang van de ene actor naar de volgende vindt overdracht van informatie plaats, en daarmee dus gegevensverwerking.

Als in een organisatorische activiteit persoonsgegevens worden verwerkt, dan is het een [organisatorische activiteit persoonsgegevens](#TOrganisatorische-activiteit-persoonsgegevens). Daarvoor gelden aanvullende eisen, zie [Persoonsgegevens en DPIA](#IntroPersoonsgegevensEnDPIA).

*Voorbeeld: de organisatorische activiteit "monitoren van en rapporteren over jeugdcriminaliteit" is een bedrijfsprocestype, waarvoor een directie verantwoordelijk is. De activiteit bestaat uit de deelprocestypen "verzamelen van registratiegegevens", "analyseren" en "rapporteren", die elk onder een eigen bedrijfsfunctie vallen.*

## Gegevensverwerking {#IntroGegevensverwerking}

Het goed in kaart brengen van de risico's en maatregelen rond een [gegevensverwerking](#gegevensverwerking) begint bij het correct vastleggen van de gegevensverwerking zelf. Een gegevensverwerking is een handeling, bewerking of een geheel van handelingen of bewerkingen met betrekking tot gegevens. Een gegevensverwerking wordt uniek gekenmerkt door een code.

Daarnaast leggen we de volgende zaken vast:

* De naam van de gegevensverwerking (verplicht);
* De beschrijving van de gegevensverwerking (verplicht);
* De [organisatorische activiteit](#organisatorische-activiteit)en waarin de gegevensverwerking gegevens verwerkt. Elke gegevensverwerking hoort bij minimaal één organisatorische activiteit;
* Het [gegevensverwerkingstype](#gegevensverwerkingstype). Voor iedere soort gegevensverwerking leggen we precies één type vast. Het gaat om de volgende typen:
  * [creëren](#gegevensverwerkingstype-creeren);
  * [ontvangen](#gegevensverwerkingstype-ontvangen);
  * [verzamelen](#gegevensverwerkingstype-verzamelen);
  * [raadplegen](#gegevensverwerkingstype-raadplegen);
  * [toegangsverlening](#gegevensverwerkingstype-toegangsverlening);
  * [verstrekken](#gegevensverwerkingstype-verstrekken);
  * [publiceren](#gegevensverwerkingstype-publiceren);
  * [overbrengen](#gegevensverwerkingstype-overbrengen);
  * [vernietigen](#gegevensverwerkingstype-vernietigen).
* Het [verwerkingsdoeleinde](#verwerkingsdoeleinde) van de gegevensverwerking: het doel waarvoor de organisatie de gegevens gebruikt. Daarmee kan eenvoudiger worden bepaald of een gegevensverwerking nog relevant, wenselijk en rechtmatig is als de omstandigheden veranderen;
* Of er wel of geen sprake is van [geautomatiseerde besluitvorming](#geautomatiseerde-besluitvorming) in de gegevensverwerking;
* Het [juridisch regime](#juridisch-regime), oftewel de wettelijke kaders waaronder de gegevensverwerking valt (zie [Juridisch regime](#IntroJuridischRegime));
* De [gebruiksafspraken](#gebruiksafspraak) die de gegevensverwerking volgt. Dit zijn de concrete uitvoeringsregels; zodra zij formeel zijn vastgelegd, bijvoorbeeld in een convenant, gelden zij als [aanvullend kader](#aanvullend-kader) (zie [Afspraken](#IntroAfspraken));
* De [classificatie](#classificatie)s van de gegevensverwerking (zie [Classificaties](#IntroClassificaties));
* De [gegevenssetspecificatie](#TGegevenssetspecificatie)s van de gegevenssets die in de gegevensverwerking worden verwerkt (zie [Gegevensspecificatie](#IntroGegevensspecificatie)).

Een gegevensverwerking waarbij gegevens worden gedeeld tussen twee partijen, is een [gegevensdeling](#TGegevensdeling). Of een gegevensdeling daarnaast ook onder het [[Gegevensdelingsbeleid]] valt, wordt door dat beleid zelf bepaald.

Een gegevensverwerking van het type overbrengen of vernietigen is een [afsluitende gegevensverwerking](#TAfsluitende-gegevensverwerking). Dit volgt rechtstreeks uit het gegevensverwerkingstype en hoeft dus niet apart te worden vastgelegd. Met een afsluitende gegevensverwerking wordt een organisatorische activiteit afgesloten, en worden de gegevensmiddelen overgebracht of vernietigd (zie [Duurzame toegankelijkheid](#IntroDuurzameToegankelijkheid)).

*Voorbeeld: binnen "monitoren van en rapporteren over jeugdcriminaliteit" vindt de gegevensverwerking "ontvangen registratiegegevens jeugdcriminaliteit" plaats, van het type ontvangen, met als verwerkingsdoeleinde het verkrijgen van inzicht in de ontwikkeling van jeugdcriminaliteit per regio.*

### Juridisch regime {#IntroJuridischRegime}

Welke regels gelden er voor een gegevensverwerking? Dat hangt af van het soort gegevens en de context van de verwerking. Het [juridisch regime](#juridisch-regime) is het geheel aan wet- en regelgeving dat van toepassing is op een gegevensverwerking. Denk bijvoorbeeld aan de vraag of de [[AVG]], de WPG, de Wjsg of het VIRBI van toepassing is.

We leggen dit vast door aan te geven welke [wet- en regelgeving](#TWet-en-Regelgeving) het juridisch regime vormt voor een gegevensverwerking. Op één gegevensverwerking kan meer dan één juridisch regime van toepassing zijn, en hetzelfde juridisch regime geldt meestal voor veel gegevensverwerkingen.

Wet- en regelgeving wordt aangeduid met de naam van de regeling, en waar nodig het artikel, het lid en het subonderdeel. Op die manier kunnen we zowel naar een wet als geheel verwijzen als naar een specifieke bepaling.

Een bijzondere vorm van juridisch regime is het [gebruiksregime](#gebruiksregime): de regels voor het gebruik van informatie nadat toegang tot die informatie is verkregen. Het gebruiksregime komt terug in de paragraaf [Gebruiksbeperking](#IntroGebruiksbeperking).

### Persoonsgegevens en DPIA {#IntroPersoonsgegevensEnDPIA}

Als in een gegevensverwerking persoonsgegevens worden verwerkt, dan is die gegevensverwerking een [gegevensverwerking persoonsgegevens](#TGegevensverwerking-persoonsgegevens). Of er persoonsgegevens worden verwerkt, stellen we vast aan de hand van de [classificatie persoonsgegevens](#TClassificatie-Persoonsgegevens) van de gegevensverwerking en van de verwerkte gegevens (zie [Classificaties](#IntroClassificaties)).

Bij een gegevensverwerking persoonsgegevens leggen we vast welke [categorieën betrokkenen](#TCategorie-betrokkenen) bij de gegevensverwerking zijn, bijvoorbeeld medewerkers, slachtoffers of verdachten. Een [betrokkene](#betrokkene) is een natuurlijk persoon over wie de gegevens gaan. Voor elke categorie betrokkenen leggen we vast of die categorie kwetsbaar is of niet. Kwetsbaarheid van de betrokkenen is een van de criteria die bepalen of een DPIA nodig is.

Een organisatorische activiteit met een gegevensverwerking persoonsgegevens is een [organisatorische activiteit persoonsgegevens](#TOrganisatorische-activiteit-persoonsgegevens). Voor zo'n activiteit leggen we een [DPIA](#dpia) of een [pre-scan DPIA](#TPre-scan-DPIA) vast. Een pre-scan DPIA bepaalt of een DPIA nodig is; is al een DPIA uitgevoerd, dan is geen pre-scan nodig. Beide kunnen wel naast elkaar voorkomen. Voor zo'n activiteit is er hooguit één DPIA, en elke DPIA hoort bij precies één organisatorische activiteit persoonsgegevens. Een DPIA wordt uniek gekenmerkt door een DPIA-code. De pre-scan DPIA wordt uniek gekenmerkt door een pre-scan-DPIA-code. Bij de DPIA leggen we vast op welke gegevensverwerkingen persoonsgegevens de DPIA betrekking heeft.

De inhoud van de DPIA en de uitkomst en opvolging van de pre-scan DPIA vallen buiten dit model. Die worden beschreven in de [[DPIA]].

## Afspraken {#IntroAfspraken}

Wie gegevens gebruikt, moet zich aan afspraken houden. Op een gegevensverwerking zijn daarom [gebruiksafspraken](#gebruiksafspraak) van toepassing: afspraken over het gebruik van de gegevens in de gegevensverwerking. Denk aan afspraken waaraan derde partijen of verwerkers zich moeten houden tijdens het gebruik van de gegevens.

Zo'n [afspraak](#TAfspraak) wordt uniek gekenmerkt door een afspraaknaam, en kan worden voorzien van een afspraakbeschrijving die uitlegt wat de afspraak inhoudt.

Dezelfde afspraak kan voor veel gegevensverwerkingen gelden, en op één gegevensverwerking kunnen meerdere afspraken van toepassing zijn. Daardoor kan een organisatie standaardafspraken eenmalig vastleggen en vervolgens aan alle relevante gegevensverwerkingen verbinden.

*Voorbeeld: een mogelijke gebruiksafspraak is een [afspraak over bewaartermijnen](https://modellen.jenvgegevens.nl/gegevensdelingsbeleid/#afspraak-over-bewaartermijnen), zoals die ook in het [[Gegevensdelingsbeleid]] wordt gebruikt.*

## Motivatie {#IntroMotivatie}

Waarom bestaat een organisatorische activiteit eigenlijk? Het antwoord op die vraag is belangrijk, omdat het de context bepaalt waarin gegevens worden verwerkt, en daarmee ook welk gebruik van gegevens gerechtvaardigd is.

Een organisatorische activiteit wordt ondernomen om een [organisatorische doelstelling](#organisatorische-doelstelling) te bereiken. Een organisatorische doelstelling beschrijft het resultaat dat de organisatie met de activiteit wil of moet bereiken. Er zijn twee soorten:

* Een [organisatorische doelstelling op basis van wet- en regelgeving](#TOrganisatorische-doelstelling-o-b-v-wet-en-regelgeving) is gebaseerd op [wet- en regelgeving](#TWet-en-Regelgeving). De organisatie *moet* dit resultaat bereiken, bijvoorbeeld om te voldoen aan de [[Archiefwet]] of de [[AVG]].
* Een [organisatorische doelstelling op basis van motivatie](#TOrganisatorische-doelstelling-o-b-v-motivatie) is gebaseerd op een [motivatie](#TMotivatie): een eis die de omgeving of de eigen organisatie oplegt, zonder dat die uit wet- en regelgeving voortkomt. De organisatie *wil* dit resultaat bereiken, bijvoorbeeld het verhogen van de naamsbekendheid of het terugdringen van criminaliteit onder jongeren. Zo'n doelstelling heet ook wel een gebruikersdoel.

De koppeling tussen een organisatorische doelstelling en een organisatorische activiteit is de [grondslag van de organisatorische activiteit](#grondslag-van-organisatorische-activiteit). Elke organisatorische activiteit heeft minimaal één grondslag, en dezelfde doelstelling kan de grondslag vormen voor meerdere activiteiten. Bij een grondslag kan een verantwoording worden vastgelegd, die uitlegt waarom deze doelstelling de activiteit rechtvaardigt.

*Voorbeeld: de organisatorische activiteit "monitoren van en rapporteren over jeugdcriminaliteit" heeft als grondslag de organisatorische doelstelling "inzicht verkrijgen in jeugdcriminaliteit". Dat is een doelstelling op basis van de motivatie "terugdringen van criminaliteit onder jongeren".*

## Gegevensspecificatie {#IntroGegevensspecificatie}

Om te weten wat er in een gegevensverwerking gebeurt, moeten we weten welke gegevens er worden verwerkt. Een gegevensverwerking verwerkt daarom een of meer [gegevenssets](#gegevensset) die zijn beschreven in een [gegevenssetspecificatie](#TGegevenssetspecificatie). Omgekeerd wordt elke gegevenssetspecificatie in minimaal één gegevensverwerking gebruikt. De uitwerking daarvan volgt het [[Gegevenstyperingsbeleid]].

Een gegevenssetspecificatie wordt gekenmerkt door een naam, en is altijd opgesteld door een [partij](#TPartij). Een gegevenssetspecificatie omvat:

* Een [logisch gegevensmodel](#logisch-gegevensmodel), dat de structuur van de gegevens beschrijft (verplicht, zie [Gegevenstypering](#IntroGegevenstypering));
* Minimaal één [gegevensmiddelspecificatie](#gegevensmiddelspecificatie), die de technische vorm van de gegevens beschrijft;
* De [gegevenssets](#gegevensset) waarvan de gegevenssetspecificatie de inhoud specificeert. Een gegevensset heeft hooguit één gegevenssetspecificatie;
* Eventueel de [informatieobjectsoort](#informatieobjectsoort)en waarvan de gegevenssetspecificatie een deel specificeert (zie [Duurzame toegankelijkheid](#IntroDuurzameToegankelijkheid)).

### Gegevensmiddelspecificatie en technisch gegevensmodel {#IntroGegevensmiddelen}

De technische vorm waarin een gegevensset wordt opgeslagen of gedistribueerd, noemen we een [gegevensmiddel](#gegevensmiddel): een bestand, API, database of fysiek medium. Eenzelfde gegevenssetspecificatie kan in meerdere gegevensmiddelen tot uiting komen, bijvoorbeeld als CSV-bestand én als API.

Elk gegevensmiddel wordt beschreven in een eigen [gegevensmiddelspecificatie](#gegevensmiddelspecificatie). Een gegevensmiddelspecificatie hoort bij precies één gegevenssetspecificatie en wordt uniek gekenmerkt door een code. Verder leggen we vast:

* Het gegevensmiddeltype, zoals CSV-bestand, Excel of REST API (verplicht);
* Een beschrijving van de gegevensmiddelspecificatie;
* De [gegevensbron](#gegevensbron) waarin het gegevensmiddel zich bevindt;
* Het [technisch gegevensmodel](#technisch-gegevensmodel) (verplicht). Elke gegevensmiddelspecificatie heeft een eigen technisch gegevensmodel;
* De [afsluitende gegevensverwerking](#TAfsluitende-gegevensverwerking) waarmee het gegevensmiddel aan het einde van de levenscyclus wordt overgebracht of vernietigd. Elke gegevensmiddelspecificatie heeft er precies één (zie [Duurzame toegankelijkheid](#IntroDuurzameToegankelijkheid)).

Een technisch gegevensmodel bevat minimaal één [gegevensveld](#gegevensveld). Elk gegevensveld hoort bij precies één technisch gegevensmodel, en is de fysieke representatie van precies één gegevenstype (zie [Gegevenstypering](#IntroGegevenstypering)). Zo blijft de verbinding tussen de technische vorm en de betekenis van de gegevens behouden.

### Gegevenssets {#IntroGegevenssets}

Een [gegevensset](#gegevensset) is een verzameling samenhangende gegevens die beheerd wordt door één organisatie. Een gegevensset wordt uniek gekenmerkt door een code en bevat gegevens van minimaal één gegevenstype. Gegevenssets kunnen elkaar overlappen. Die overlap leggen we vast, zodat we weten welke gegevenssets gerelateerd zijn.

Ook een gegevensset kan [classificatie](#classificatie)s hebben. Bij elke classificatie van een gegevensset kan een verantwoording worden vastgelegd waarom voor die classificatie is gekozen.

Gegevenssets en losse gegevens maken deel uit van [informatieobject](#informatieobject)en. Via het informatieobject komen de beperkingen op het gebruik en de openbaarheid van de gegevens in beeld (zie [Gebruiksbeperking](#IntroGebruiksbeperking) en [Openbaarmakingsbeperking](#IntroOpenbaarmakingsbeperking)).

## Gegevenstypering {#IntroGegevenstypering}

Een gegevenssetspecificatie beschrijft welke gegevens worden verwerkt. Om die gegevens eenduidig te kunnen beschrijven, typeren we ze volgens het [[Gegevenstyperingsbeleid]].

Een [gegeven](#TGegeven) is een vastgelegde uitspraak met een beoogde, menselijke betekenis. Een [elementair gegeven](#elementair-gegeven) is een vastgelegde uitspraak over één kenmerk van een domeinobject, zoals "de geboortedatum van Jan is 1 januari 2021".

Gegevens komen voor in [informatieobject](#informatieobject)en. Een informatieobject wordt uniek gekenmerkt door zijn identiteit, bevat gegevens en gegevenssets, en is van hooguit één [informatieobjectsoort](#informatieobjectsoort). Een [gegevensobject](#TGegevensobject) is een bijzonder soort informatieobject: een groep elementaire gegevens die als eenheid wordt verwerkt.

Gelijksoortige elementaire gegevens worden getypeerd door een [gegevenstype](#gegevenstype). Elementaire gegevens met de geboortedatum van personen leiden bijvoorbeeld tot het gegevenstype "geboortedatum". Een elementair gegeven wordt getypeerd door hooguit één gegevenstype. Van een gegevenstype leggen we vast:

* Een unieke code;
* Het waardetype, dat aangeeft aan welke structuur de waarden moeten voldoen, zoals tekst, getal, datum of een categorie (verplicht);
* Het waardebereik, als het gegevenstype een [categorisch gegevenstype](#TGegevenstype-categorisch) is (verplicht);
* De [classificatie](#classificatie)s van het gegevenstype (zie [Classificaties](#IntroClassificaties));
* De [begrippen](#begrip) die de normatieve betekenis van het gegevenstype definiëren (zie [Begrippenkader](#IntroBegrippenkader)).

Gegevenstypen worden gebundeld in een [logisch gegevensmodel](#logisch-gegevensmodel). Een logisch gegevensmodel wordt uniek gekenmerkt door een code en bevat minimaal één gegevenstype.

In de technische werkelijkheid wordt een gegevenstype fysiek gerepresenteerd door een of meer [gegevensveld](#gegevensveld)en in een [technisch gegevensmodel](#technisch-gegevensmodel). Elk gegevensveld representeert precies één gegevenstype. Daarmee is voor elk gegevensveld in een gegevensmiddel terug te vinden wat het betekent.

*Voorbeeld: het gegevenstype "leeftijdsgroep" in de gegevensset over jeugdcriminaliteit is een categorisch gegevenstype, met als waardebereik "12 tot en met 15 jaar" en "16 tot en met 17 jaar". In het CSV-bestand dat de gegevensset bevat, wordt het gerepresenteerd door het gegevensveld "lft_groep".*

## Begrippenkader {#IntroBegrippenkader}

Gegevens hebben pas betekenis als duidelijk is waar ze over gaan. Die betekenis leggen we vast in een [begrippenkader](#begrippenkader): een verzameling [begrippen](#begrip) die in een bepaalde context relevant zijn. Waar mogelijk volgen we daarbij de standaard [[NL-SBB]]. Het begrippenkader in dit document is daar zelf een voorbeeld van.

Een begrippenkader wordt uniek gekenmerkt door een code. Verder heeft een begrippenkader altijd een naam, een versienummer en een versiedatum, en eventueel een toelichting die beschrijft waar het begrippenkader over gaat. Een begrippenkader is altijd opgesteld door precies één [partij](#TPartij).

Een [begrip](#begrip) wordt binnen een begrippenkader gekenmerkt door een [voorkeursterm](#voorkeursterm), en heeft altijd een definitie. Een begrip hoort bij precies één begrippenkader. Dezelfde term kan in verschillende begrippenkaders dus een verschillende betekenis hebben. Daarom verwijzen we altijd naar een begrip binnen zijn begrippenkader, dus ingebed in zijn context.

Het begrippenkader verbindt de semantiek met de gegevensspecificatie: een begrip definieert de normatieve betekenis van een of meer [gegevenstypen](#gegevenstype). Omgekeerd kan de betekenis van één gegevenstype door meerdere begrippen worden bepaald.

*Voorbeeld: het gegevenstype "leeftijdsgroep" in de gegevensset over jeugdcriminaliteit krijgt zijn betekenis van het begrip "jeugdige" uit een begrippenkader over het jeugdstrafrecht.*

## Kritieke gegevenselementen {#IntroKritiekeGegevenselementen}

Sommige [gegevenselementen](#TGegevenselement) zijn kritiek omdat zij nodig zijn om te voldoen aan wet- en regelgeving of essentieel zijn voor het beoogde gebruik binnen een organisatorische activiteit. Als dat het geval is, leggen we bij de betreffende [gegevensverwerking met KGE-vastleggingsplicht](#TGegevensverwerking-met-KGE-vastleggingsplicht) vast welk gegevenselement wordt gebruikt. Ieder gegevenselement wordt door een [gegevenstype](#gegevenstype) gespecificeerd. Daarmee blijft inzichtelijk welk gegevenstype in welke gebruikscontext een kritiek gegevenselement is.

## Gebruiksbeperking {#IntroGebruiksbeperking}

Toegang tot informatie betekent nog niet dat je er alles mee mag doen. Een [gebruiksbeperking](#gebruiksbeperking) is een juridische, contractuele of beleidsmatige beperking op de handelingen die met een [informatieobject](#informatieobject) mogen worden verricht nadat toegang is verkregen. Gebruiksbeperkingen zijn onderdeel van het [gebruiksregime](#gebruiksregime) van de informatie.

Een gebruiksbeperking wordt gekenmerkt door een beschrijving van de beperking. Daarnaast kan worden vastgelegd van welke [gebruiksbeperkingssoort](#gebruiksbeperkingssoort) de beperking is. Die geeft aan wat voor beperking er op het gebruik rust, zoals:

* exploitatiebeperking (auteursrecht);
* verwerkingsbeperking ([[AVG]]);
* geheimhoudingsverplichting (NDA);
* hergebruiksvoorwaarden (DGA);
* gebruiksvoorwaarden (Woo, contracten);
* licentiebeperking (licentie).

Op één informatieobject kunnen meerdere gebruiksbeperkingen rusten, en dezelfde gebruiksbeperking kan op meerdere informatieobjecten van toepassing zijn.

*Voorbeeld: op het informatieobject met de registratiegegevens over jeugdcriminaliteit rust de gebruiksbeperking "hergebruik alleen toegestaan na anonimisering", van de soort verwerkingsbeperking.*

## Openbaarmakingsbeperking {#IntroOpenbaarmakingsbeperking}

Overheidsinformatie is in principe openbaar. Een [informatieobject](#informatieobject) valt onder een [openbaarheidsregime](#openbaarheidsregime): de [wet- en regelgeving](#TWet-en-Regelgeving) die de openbaarmaking van [overheidsinformatie](#overheidsinformatie) regelt. Meestal gaat het om de Woo of de [[Archiefwet]]. Op één informatieobject kunnen meerdere openbaarheidsregimes van toepassing zijn.

De openbaarheid van een informatieobject kan worden beperkt met een [Besluit Beperking Openbaarheid (BBO)](#besluit-beperking-openbaarheid-bbo). Zo'n besluit wordt uniek gekenmerkt door een besluitnummer en heeft betrekking op één informatieobject. Voor elk informatieobject is er hooguit één besluit. Het besluit legt [openbaarmakingsbeperkingen](#openbaarmakingsbeperking) op. Een openbaarmakingsbeperking wordt gekenmerkt door een naam en wordt opgelegd op grond van een [beperkingsgrond](#beperkingsgrond) in wet- en regelgeving.

Bij het besluit leggen we verder vast:

* De motivatie: welk belang beschermd wordt, waarom openbaarmaking schade veroorzaakt en waarom beperking noodzakelijk is;
* De herkomst van de beperking: een wettelijke beperking, contractuele vertrouwelijkheid, opgelegde geheimhouding, classificatie/rubricering, een rechterlijk bevel of een derde-belanghebbende;
* De omvang van de beperking: volledig niet openbaar, gedeeltelijk openbaar, geanonimiseerd, alleen intern, alleen voor specifieke rollen, embargo of tijdelijke beperking;
* De status van de beperking: concept, definitief, in bezwaar, in beroep, vernietigd, vervallen of herzien;
* De geldigheid van de beperking: de periode waarin de beperking van kracht is.

*Voorbeeld: een beperkingsgrond is artikel 7.2.1.c van de Archiefwet, bescherming van vertrouwelijke bedrijfs- en fabricagegegevens.*

## Classificaties {#IntroClassificaties}

Veel eigenschappen van gegevens en verwerkingen zijn objectief vast te stellen en in te delen in vooraf afgesproken categorieën. Die indeling noemen we een [classificatie](#classificatie). Classificaties maken het mogelijk om snel te zien welke regels, risico's en maatregelen van toepassing zijn.

Een classificatie wordt uniek gekenmerkt door een classificatie-ID en is altijd van een bepaald [classificatietype](#TClassificatietype). Elk classificatietype hoort bij een classificatiesoort: een verwerkingsbelang, een gegevensclassificatie of een gegevenskenmerk.

We kunnen classificaties vastleggen op vier niveaus:

* Een [organisatorische activiteit](#organisatorische-activiteit), in de vorm van de [procesclassificatie](#procesclassificatie);
* Een [gegevensverwerking](#gegevensverwerking);
* Een [gegevensset](#gegevensset), met een verantwoording van de gekozen classificatie;
* Een [gegevenstype](#gegevenstype).

Elk classificatietype heeft een verplichte waarde uit een vaste waardelijst. Het model kent de volgende classificatietypen:

* [Classificatie Persoonsgegevens](#TClassificatie-Persoonsgegevens): bevat wel of geen persoonsgegevens. Als er persoonsgegevens aanwezig zijn, wordt dit verder getypeerd met de [Classificatie Type Persoonsgegevens](#TClassificatie-Type-Persoonsgegevens): gewone, gevoelige, bijzondere of strafrechtelijke persoonsgegevens, of nationale identificatienummers. Gaat het om bijzondere persoonsgegevens, dan legt de [Classificatie Type Bijzondere Persoonsgegevens](#TClassificatie-Type-Bijzondere-Persoonsgegevens) vast om welke categorie het gaat, zoals gegevens over gezondheid of genetische gegevens.
* [Classificatie Politiegegevens](#TClassificatie-Politiegegevens), [Classificatie Strafvorderlijke Gegevens](#TClassificatie-Strafvorderlijke-Gegevens) en [Classificatie Justitiële Gegevens](#TClassificatie-Justiti-le-Gegevens): of de gegevens onder deze regimes vallen, en zo ja, over welke categorieën betrokkenen het gaat (zoals verdachte personen, slachtoffers of veroordeelden).
* [Classificatie Tenuitvoerleggingsgegevens](#TClassificatie-Tenuitvoerleggingsgegevens) en [Classificatie Gerechtelijke Strafgegevens](#TClassificatie-Gerechtelijke-Strafgegevens): of de gegevens deze soorten gegevens bevatten.
* [Classificatie AKI-gegevens](#TClassificatie-AKI-gegevens): of er sprake is van AKI-gegevens, en zo ja, met welk risiconiveau (minimaal of geen risico, specifiek risico, hoog risico of onaanvaardbaar risico). Bij een AKI-classificatie kan een [geregistreerd algoritme](#TGeregistreerd-Algoritme) horen, met de URL waaronder het in het algoritmeregister is te vinden.
* [Classificatie Rubriceringsniveau](#TClassificatie-Rubriceringsniveau): van ongerubriceerd en departementaal VERTROUWELIJK tot staatsgeheim ZEER GEHEIM.
* [Classificatie BIV Beschikbaarheid](#TClassificatie-BIV-Beschikbaarheid), [Classificatie BIV Integriteit](#TClassificatie-BIV-Integriteit) en [Classificatie BIV Vertrouwelijkheid](#TClassificatie-BIV-Vertrouwelijkheid): telkens laag, midden of hoog.
* [Classificatie Basisbeveiligingsniveau (BBN)](#TClassificatie-Basisbeveiligingsniveau-BBN): BBN1, BBN2 of BBN3.
* [Classificatie Vitaal Belang](#TClassificatie-Vitaal-Belang): wel of geen vitaal belang.
* [Classificatie Continuïteitsbelang](#TClassificatie-Continu-teitsbelang): kritisch strategisch, strategisch, bijdragend of ondersteunend. Deze classificatie wordt met name gebruikt als procesclassificatie van een organisatorische activiteit.
* [Classificatie Verantwoordingsbelang](#TClassificatie-Verantwoordingsbelang): of de gegevens tijdelijk of blijvend moeten worden bewaard voor verantwoording, of dat de termijn afhangt van de context. Die context kan in een toelichting worden beschreven.

*Voorbeeld: het gegevenstype "delict" in de gegevensset over jeugdcriminaliteit heeft een classificatie persoonsgegevens met de waarde "bevat persoonsgegevens", en een classificatie type persoonsgegevens met de waarde "bevat strafrechtelijke persoonsgegevens".*

## Duurzame toegankelijkheid {#IntroDuurzameToegankelijkheid}

Gegevens moeten zo lang als nodig toegankelijk blijven, maar ook niet langer dan nodig worden bewaard. Hoe lang dat is, volgt uit de [selectielijst](#selectielijst): een lijst van [informatieobjectsoort](#informatieobjectsoort)en die in organisatorische activiteiten ontstaan, en die voor blijvende bewaring dan wel voor vernietiging in aanmerking komen.

Een selectielijst wordt gekenmerkt door een titel. De verbinding met het gegevensgebruik loopt langs twee wegen:

* Een [organisatorische activiteit](#organisatorische-activiteit) komt voor in een selectielijst, onder een bepaald volgnummer. Dit volgnummer verwijst naar het werkproces in de selectielijst waaronder de activiteit valt.
* Een organisatorische activiteit genereert [informatieobjectsoort](#informatieobjectsoort)en. De selectielijst kent aan een informatieobjectsoort binnen een organisatorische activiteit een [waardering](#waardering) toe: tijdelijk of blijvend bewaren, en de termijn waarop eventueel wordt vernietigd. Daarbij kan een toelichting worden vastgelegd.

Elk [informatieobject](#informatieobject) is van een bepaalde informatieobjectsoort, en een [gegevenssetspecificatie](#TGegevenssetspecificatie) kan een deel van een informatieobjectsoort specificeren. Zo krijgen ook de gegevens in een gegevensverwerking, via hun informatieobjectsoort, een waardering.

De [classificatie verantwoordingsbelang](#TClassificatie-Verantwoordingsbelang) geeft daarbij aan of gegevens met het oog op verantwoording tijdelijk of blijvend moeten worden bewaard.

*Voorbeeld: een bekende waardering voor administraties is "vernietigen, 7 jaar na einde boekjaar".*

### Afsluitende gegevensverwerking {#IntroAfsluitendeGegevensverwerking}

Een waardering zegt wat er met de gegevens moet gebeuren, maar niet dat het ook gebeurt. Het [gegevensgebruiksbeleid](#gegevensgebruiksbeleid) schrijft daarom voor dat het einde van de levenscyclus van de gegevens bij elke organisatorische activiteit is geregeld.

Iedere organisatorische activiteit wordt daarom afgesloten door minimaal één [afsluitende gegevensverwerking](#TAfsluitende-gegevensverwerking): een gegevensverwerking van het type [overbrengen](#gegevensverwerkingstype-overbrengen) of [vernietigen](#gegevensverwerkingstype-vernietigen). Een afsluitende gegevensverwerking is altijd een van de gegevensverwerkingen van die organisatorische activiteit zelf. Dit geldt ook voor inactieve organisatorische activiteiten waarvan nog gegevens bewaard moeten blijven: daarvoor wordt de afsluitende gegevensverwerking met terugwerkende kracht geregistreerd, met de bijbehorende gegevenstypering.

Gegevens worden vaak in meer dan één gegevensmiddel bewaard, bijvoorbeeld in een database en in een export daarvan. Voor elk gegevensmiddel moet duidelijk zijn wat er aan het einde van de levenscyclus mee gebeurt. Daarom leggen we bij elke [gegevensmiddelspecificatie](#gegevensmiddelspecificatie) vast door welke afsluitende gegevensverwerking het gegevensmiddel wordt overgebracht of vernietigd. Dat is er per gegevensmiddelspecificatie precies één.

Daarbij maakt het uit of het om een kopie gaat of om een afwijkende vorm van de gegevens. Gegevensmiddelen bij dezelfde gegevenssetspecificatie bevatten dezelfde gegevens, want een gegevensmiddel voegt geen eigen gegevens of betekenis toe. Een afgeleide of afwijkende vorm van de gegevens, zoals een bewerkte, verrijkte of geaggregeerde versie, heeft een eigen gegevenssetspecificatie. Die heeft daarmee ook een eigen waardering en een eigen afsluitende gegevensverwerking.

*Voorbeeld: de registratiegegevens over jeugdcriminaliteit staan in een database, en maandelijks wordt er een CSV-export van gemaakt. De database wordt overgebracht met de afsluitende gegevensverwerking "overbrengen registratiegegevens jeugdcriminaliteit". Voor de CSV-export wordt een aparte afsluitende gegevensverwerking van het type vernietigen geregistreerd. Het jaarlijkse rapport met cijfers per regio is een afgeleide vorm met een eigen gegevenssetspecificatie, en wordt afzonderlijk gewaardeerd en afgesloten.*
