# Onderzoekstype

## Hiërarchie Rapportagetype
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

## Hiërarchie Samples

**Rapportdatum ouder dan bouwjaar**

Voor het rapporttype [report_type] “archive_research” geldt dat de rapportdatum [report_date] niet ouder mag zijn dan 5 jaar dan het bouwjaar [built_year] maar ook niet nieuwer dan het bouwjaar. Historische gegevens verkregen vanuit archiefonderzoek kunnen nooit nieuwer zijn dan het bouwjaar. Bouwtekeningen worden voorafgaand aan bouwwerkzaamheden gemaakt. Doorgaans zijn deze ook niet ouder dan 5 jaar dan het bouwjaar; ontwikkeling geschiedt doorgaans binnen 5 jaar voorafgaand aan de start van de bouw.

Indien niet aan voorwaarden wordt voldaan worden voor dat adres [samples] de gegevens niet meegenomen in de analyse. Daarmee zijn die waarden niet zichtbaar in de webservice of op kaartmateriaal.

**Enhancement:** Een waarschuwing tonen dat de in te vullen gegevens niet naar analyses komen omdat het bouwjaar nieuwer is.

Voor alle andere rapporttypes geldt dat de rapportdatum nieuwer moet zijn dan het bouwjaar. Uitzonderingen zijn “onbekend” [unknown] en notitie [note], voor deze rapporttypes gelden geen voorwaarden.

# Funderingskwaliteit

Op basis van beschikbare onderzoeksgegevens binnen het projectgebied is de funderingskwaliteit en de handhavingstermijnen van enkele funderingen bekend. Deze informatie wordt in de funderingsrisicoanalyses als vastgesteld uitgangspunt opgenomen.

# Handhavingstermijn Fundering

De handhavingstermijnen worden grafisch uitgezet ten opzichte van de rapportdatum, het jaar waarin de beoordeling is afgegeven. Verlopen handhavingstermijnen met een afgegeven kwaliteit van "goed" of "voldoende" dienen niet direct als risicovol gezien te worden. Er is een grote kans dat die funderingen nog steeds goed functioneren. Verlopen handhavingstermijnen met een "matige" tot "slechte" kwaliteit zijn wel risicoverhogend. Reeds ontstane schade verdwijnt niet, en de situatie wordt nooit beter. Wel kan verdere schadeontwikkeling zijn vertraagd.

# Pandzakking

Middels Remote Monitoring (satellietdata) is over de afgelopen 5 jaar (2015-2020) het zakkingsgedrag voor alle panden binnen het projectgebied inzichtelijk gemaakt. De zakkingssnelheid per pand wordt bepaald over het langlopende gemiddelde van de meetdata en in deze kaartlaag gepresenteerd.

De pandzakkingsmeetwaarden worden gebruikt in de funderingsrisicokaarten. Daar waar risico's en bewegingen zijn gemeten, ontstaat een HotSpot.

# Schadeoorzaak

Wanneer er (funderings-)onderzoek is uitgevoerd bij panden, kan de schadeoorzaak zijn vastgesteld. Deze kaartlaag presenteert die informatie. De vastgestelde schadeoorzaken worden in de funderingsrisicoanalyses als vastgesteld uitgangspunt opgenomen en als zodanig verwerkt. Deze kaartlaag geeft de vastgestelde schadeoorzaak weer.

# Bouwjaar
Op basis van de BAG (Basisregistratie Adressen en Gebouwen) wordt het bouwjaar vermeld. Hiermee wordt in een kaartlaag een overzicht verkregen van de verschillende (wijk)uitbreidingen en historische (stads)delen. Indien afwijkende bouwjaren ten opzichte van de BAG in FunderMaps zijn ingevoerd, zijn deze ingevoerde bouwjaren leidend en worden getoond.

# Bouwkundige Eenheden

## Bouwkundige Eenheden

Bouwkundige eenheden kenmerken zich door panden met dezelfde uitgangspunten:

- Bouwjaar
- Vergelijkbare vergunning
- Gevelaanzicht
- Pandhoogte
- Funderingsoppervlak

In FunderMaps worden aan elkaar grenzende panden met eenzelfde bouwjaar en oppervlak (binnen een bepaalde tolerantie) als cluster geclassificeerd. Dit staat in FunderMaps gelijk aan een bouwkundige eenheid.

## Bouwstromen

Bouwstromen zijn een groepering van bouwkundige eenheden en kenmerken zich door:

- Clusters met hetzelfde bouwjaar
- Gebouwd binnen 200 meter ten opzichte van het beschouwde cluster

In FunderMaps worden deze clusters als supercluster geclassificeerd. Dit staat in FunderMaps gelijk aan een bouwstroom.

Clusters en superclusters worden gebruikt om funderingstypes van in clusters voorkomende "established" waarden over te nemen.

# Eigendom
Het eigendom van panden wordt inzichtelijk gemaakt vanuit verschillende gebruikers. Hierbij worden AVG-gegevens van particuliere eigenaren of verhuurders niet opgeslagen, terwijl corporatiebezit wel wordt vastgelegd. Dit inzicht helpt om te bepalen waar specifieke funderingsrisico's voor bepaalde corporaties zich bevinden en biedt ook duidelijkheid over gespikkeld bezit.

Juridisch gezien heeft alleen een perceel een eigenaar, maar het eigendom rust op een kadastraal G- of A-perceel, wat betekent dat er een n:n-relatie bestaat met panden. Het formele eigendom is vastgelegd in de Basisregistratie Kadaster. Hierdoor worden de eigenaren van kadastrale percelen vastgelegd, in plaats van de percelen zelf.

Voor woningen is de WBOB (Woning Basisregistratie Ondersteuning Basisregistraties) een nuttige optie. Deze registratie combineert verschillende basisregistraties, waaronder de BRK (Basisregistratie Kadaster), BAG (Basisregistratie Adressen en Gebouwen), WOZ (Waardering Onroerende Zaken) en BRP (Basisregistratie Personen). 

Het inzicht in eigendom helpt niet alleen bij het identificeren van funderingsrisico's voor corporaties, maar biedt ook een overzicht van gebieden met gespikkeld bezit, wat essentieel is voor een gedegen funderingsrisicoanalyse en beheer.