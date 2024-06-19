# Asset Management Systeem

Het registreren van archiefgegevens, funderingsonderzoeken en monitoringsresultaten op adresniveau kan snel leiden tot een situatie waarbij het overzicht verloren gaat. FunderMaps heeft daarom een ingebouwd Asset Management Systeem ontwikkeld, dat de informatie koppelt aan adressen en het bronbestand koppelt als bewijsvoering.

Binnen een organisatie werken verschillende gebruikers met verschillende rollen om deze informatie te verwerken. De data-intake is een belangrijk en secuur proces, want "Garbage in is garbage out" geldt hier zeker.

### Voordelen applicatie

- **Controle over rechten:** De hoofdgebruiker heeft de volledige controle over de rechten van alle accounts binnen de organisatie.
- **Onbeperkt aantal accounts:** Een onbeperkt aantal accounts voor medewerkers en/of betrokkenen kan door de hoofdgebruiker aangemaakt worden.
- **Handleiding beschikbaar:** Er is een duidelijke handleiding van de applicatie beschikbaar, die gebruikers helpt om het systeem optimaal te benutten.
- **Verwerkingstijd:** Als onderdeel van het abonnement wordt 100 uur verwerkingstijd door de verwerkingsstraat van FunderMaps beschikbaar gesteld. Dit kan bij het opstarten helpen de eerste voor de hand liggende informatie snel te verwerken.
- **Aanvullende verwerkingsopties:** Na deze 100 uur kan eventueel door de KCAF/FunderMaps verwerkingsstraat tegen gunstige lage tarieven op basis van regie en/of retainer aanvullende gegevens verwerkt worden.
- **Updates en uitbreidingen:** Toekomstige updates, verbeteringen en uitbreidingen aan het FunderMaps-platform zijn onderdeel van het abonnement.
- **Training:** Training voor medewerkers voor het invullen van gegevens.

# Map-app

De Map-app is de kaartviewer van het FunderMaps-platform. In deze kaartviewer wordt alle ingevoerde data uit het Asset Management Systeem, evenals kaartlagen die uit andere (openbare) bronnen worden opgehaald, gevisualiseerd. De verschillende modelresultaten worden tevens weergegeven.

### Beschikbare kaartlagen

* Funderingstype
* Herstelde funderingen op basis van het Nationaal Funderingsherstel Register
* Pandzakking 
* Rapportagtype
* Uit verwerkte onderzoeksgegevens
  * Kwaliteit
  * Handhavingstermijnen
  * Schadeoorzaken
* Eigendom
* Bouwjaar
* Bouwkundige eenheid
* Risico
  * Droogstand
  * Optrekkend vocht
  * Negatieve kleef
  * Bacteriële aantasting
  * Negatieve kleef
  * Verschilzakking
  * Vastgesteld uit onderzoek
* Herstelkosten
* FunderScan
  * Scheuren
  * Lintvoegmetingen
  * Loodmetingen
  * Absolute zakking
  * Pandzakking
  * Risico FunderScan
* Incidenten


### Overige kenmerken

- **Automatisch verversen:** Kaarten verversen zich automatisch 1x per 24 uur, waardoor alle nieuw ingevoerde data op de kaart zichtbaar wordt.
- **Downloadopties:** Kaarten zijn als Geopackage en Shapefile te downloaden, zodat deze kunnen worden opgenomen in de eigen GIS-viewer van de organisatie.

### Applicaties
- [AMS](https://app.fundermaps.com)
- [Map-app](https://maps.fundermaps.com)

# Duiding data-lagen

## Onderzoekstype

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

## Funderingskwaliteit

Op basis van beschikbare onderzoeksgegevens binnen het projectgebied is de funderingskwaliteit en de handhavingstermijnen van enkele funderingen bekend. Deze informatie wordt in de funderingsrisicoanalyses als vastgesteld uitgangspunt opgenomen.

## Handhavingstermijn fundering

De handhavingstermijnen worden grafisch uitgezet ten opzichte van de rapportdatum, het jaar waarin de beoordeling is afgegeven. Verlopen handhavingstermijnen met een afgegeven kwaliteit van "goed" of "voldoende" dienen niet direct als risicovol gezien te worden. Er is een grote kans dat die funderingen nog steeds goed functioneren. Verlopen handhavingstermijnen met een "matige" tot "slechte" kwaliteit zijn wel risicoverhogend. Reeds ontstane schade verdwijnt niet, en de situatie wordt nooit beter. Wel kan verdere schadeontwikkeling zijn vertraagd.