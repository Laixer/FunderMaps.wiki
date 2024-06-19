# Asset Management Systeem (AMS)

Het registreren van archiefgegevens, funderingsonderzoeken en monitoringsresultaten op adresniveau kan snel leiden tot een situatie waarbij het overzicht verloren gaat. FunderMaps heeft daarom een ingebouwd Asset Management Systeem ontwikkeld, dat de informatie koppelt aan adressen en het bronbestand koppelt als bewijsvoering.

### Verwerking Samples

Bestaande lokale gegevens en data, zoals beschikbaar bij/via de Gemeente, kunnen worden verwerkt en toegevoegd in FunderMaps. Gegevens op pandniveau heten in de applicatie "samples". Bestaande en beschikbare gegevens kunnen eenvoudig worden verwerkt in de FunderMaps applicatie. Verschillende rapportages met informatie over funderingen kunnen aan een adres worden gekoppeld. Gegevens over de ondergrond, grondwater en uitgangspunten over het pand (BAG) zijn gekoppeld aan landelijke bronnen en worden automatisch verwerkt en geüpdatet.

In de applicatie wordt onderscheid gemaakt tussen actieve en niet-actieve adressen (gesloopt). De historische informatie geeft ook relevante inzichten in bijvoorbeeld naastgelegen niet-gesloopte panden.

Op basis van de beschikbare data worden een serie analyses op pandniveau uitgevoerd. Alle gebruikte panddata zijn binnen FunderMaps door de eindgebruiker aanpasbaar en aanvulbaar. Met het eenvoudig toevoegen van nieuwe gegevens in de webapplicatie FunderMaps worden de benoemde data- en analysekaarten automatisch geüpdatet. Zo kan informatie van herstelde panden, (op)nieuw onderzochte panden of subjectieve beoordelingen worden toegevoegd en verwerkt. Door verschillende redenen kan het voorkomen dat bepaalde samples niet terug te zien zijn in de producten.

Binnen een organisatie werken verschillende gebruikers met verschillende rollen om deze informatie te verwerken. De data-intake is een belangrijk en secuur proces, want "Garbage in is garbage out" geldt hier zeker.

### Voordelen Applicatie

- **Controle over rechten:** De hoofdgebruiker heeft de volledige controle over de rechten van alle accounts binnen de organisatie.
- **Onbeperkt aantal accounts:** Een onbeperkt aantal accounts voor medewerkers en/of betrokkenen kan door de hoofdgebruiker aangemaakt worden.
- **Handleiding beschikbaar:** Er is een duidelijke handleiding van de applicatie beschikbaar, die gebruikers helpt om het systeem optimaal te benutten.
- **Verwerkingstijd:** Als onderdeel van het abonnement wordt 100 uur verwerkingstijd door de verwerkingsstraat van FunderMaps beschikbaar gesteld. Dit kan bij het opstarten helpen de eerste voor de hand liggende informatie snel te verwerken.
- **Aanvullende verwerkingsopties:** Na deze 100 uur kan eventueel door de KCAF/FunderMaps verwerkingsstraat tegen gunstige lage tarieven op basis van regie en/of retainer aanvullende gegevens verwerkt worden.
- **Updates en uitbreidingen:** Toekomstige updates, verbeteringen en uitbreidingen aan het FunderMaps-platform zijn onderdeel van het abonnement.
- **Training:** Training voor medewerkers voor het invullen van gegevens.

# Map-app

De Map-app is de kaartviewer van het FunderMaps-platform. In deze kaartviewer wordt alle ingevoerde data uit het Asset Management Systeem, evenals kaartlagen die uit andere (openbare) bronnen worden opgehaald, gevisualiseerd. De verschillende modelresultaten worden tevens weergegeven.

### Beschikbare Kaartlagen

- Funderingstype
- Herstelde funderingen op basis van het Nationaal Funderingsherstel Register
- Pandzakking
- Rapportagetype
- Uit verwerkte onderzoeksgegevens
  - Kwaliteit
  - Handhavingstermijnen
  - Schadeoorzaken
- Eigendom
- Bouwjaar
- Bouwkundige eenheid
- Risico
  - Droogstand
  - Optrekkend vocht
  - Negatieve kleef
  - Bacteriële aantasting
  - Verschilzakking
  - Vastgesteld uit onderzoek
- Herstelkosten
- FunderScan
  - Scheuren
  - Lintvoegmetingen
  - Loodmetingen
  - Absolute zakking
  - Pandzakking
  - Risico FunderScan
- Incidenten

### Overige Kenmerken

- **Automatisch verversen:** Kaarten verversen zich automatisch 1x per 24 uur, waardoor alle nieuw ingevoerde data op de kaart zichtbaar wordt.
- **Downloadopties:** Kaarten zijn als Geopackage en Shapefile te downloaden, zodat deze kunnen worden opgenomen in de eigen GIS-viewer van de organisatie.

### Applicaties
- [AMS](https://app.fundermaps.com)
- [Map-app](https://maps.fundermaps.com)

# Duiding Data-lagen

## Onderzoekstype

### Hiërarchie Rapportagetype
In FunderMaps kunnen verschillende soorten gegevens worden verwerkt, variërend van gedetailleerd funderingsonderzoek tot grove inventarisaties (QuickScans) en archiefonderzoek. Hiervoor hanteert de applicatie een bepaalde hiërarchie voor de verwerking van de data, van meest betrouwbaar naar minst betrouwbaar.

1. Funderingsonderzoek `foundation_research`
1. Inspectieput `inspectionpit`
1. Second opinion `second_opinion`
1. Notitie `note`
1. Aanvullend onderzoek `additional_research`
1. Sloopgrens onderzoek `demolition_research`
1. Funderingsadvies `architectural_research`
1. Archiefgegevens `archive_research`
1. QuickScan `quickscan`

De FunderScan wordt hierin niet meegenomen, dat is een aparte registratie.

### Hiërarchie Samples

**Rapportdatum ouder dan bouwjaar**

Voor het rapporttype [report_type] “archive_research” geldt dat de rapportdatum [report_date] niet ouder mag zijn dan 5 jaar dan het bouwjaar [built_year] maar ook niet nieuwer dan het bouwjaar. Historische gegevens verkregen vanuit archiefonderzoek kunnen nooit nieuwer zijn dan het bouwjaar. Bouwtekeningen worden voorafgaand aan bouwwerkzaamheden gemaakt. Doorgaans zijn deze ook niet ouder dan 5 jaar dan het bouwjaar; ontwikkeling geschiedt doorgaans binnen 5 jaar voorafgaand aan de start van de bouw.

Indien niet aan voorwaarden wordt voldaan worden voor dat adres [samples] de gegevens niet meegenomen in de analyse. Daarmee zijn die waarden niet zichtbaar in de webservice of op kaartmateriaal.

**Enhancement:** Een waarschuwing tonen dat de in te vullen gegevens niet naar analyses komen omdat het bouwjaar nieuwer is.

Voor alle andere rapporttypes geldt dat de rapportdatum nieuwer moet zijn dan het bouwjaar. Uitzonderingen zijn “onbekend” [unknown] en notitie [note], voor deze rapporttypes gelden geen voorwaarden.

## Funderingskwaliteit

Op basis van beschikbare onderzoeksgegevens binnen het projectgebied is de funderingskwaliteit en de handhavingstermijnen van enkele funderingen bekend. Deze informatie wordt in de funderingsrisicoanalyses als vastgesteld uitgangspunt opgenomen.

## Handhavingstermijn Fundering

De handhavingstermijnen worden grafisch uitgezet ten opzichte van de rapportdatum, het jaar waarin de beoordeling is afgegeven. Verlopen handhavingstermijnen met een afgegeven kwaliteit van "goed" of "voldoende" dienen niet direct als risicovol gezien te worden. Er is een grote kans dat die funderingen nog steeds goed functioneren. Verlopen handhavingstermijnen met een "matige" tot "slechte" kwaliteit zijn wel risicoverhogend. Reeds ontstane schade verdwijnt niet, en de situatie wordt nooit beter. Wel kan verdere schadeontwikkeling zijn vertraagd.

## Pandzakking

Middels Remote Monitoring (satellietdata) is over de afgelopen 5 jaar (2015-2020) het zakkingsgedrag voor alle panden binnen het projectgebied inzichtelijk gemaakt. De zakkingssnelheid per pand wordt bepaald over het langlopende gemiddelde van de meetdata en in deze kaartlaag gepresenteerd.

De pandzakkingsmeetwaarden worden gebruikt in de funderingsrisicokaarten. Daar waar risico's en bewegingen zijn gemeten, ontstaat een HotSpot.

## Schadeoorzaak

Wanneer er (funderings-)onderzoek is uitgevoerd bij panden, kan de schadeoorzaak zijn vastgesteld. Deze kaartlaag presenteert die informatie. De vastgestelde schadeoorzaken worden in de funderingsrisicoanalyses als vastgesteld uitgangspunt opgenomen en als zodanig verwerkt. Deze kaartlaag geeft de vastgestelde schadeoorzaak weer.