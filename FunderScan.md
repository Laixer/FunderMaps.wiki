Tot juni 2024 was de werktitel van dit product "GevelScan", maar vanaf heden heet het "FunderScan".

De FunderScan is een nieuw product dat speciaal is ontworpen om een snelle en effectieve indicatie van de funderingstoestand mogelijk te maken aan de hand van de gevelconditie van een gebouw. Deze aanpak erkent dat de gevel van een gebouw een cruciale indicator kan zijn van de onderliggende funderingsproblemen. Het systeem maakt gebruik van verschillende essentiële metingen die snel buiten bij een pand uitgevoerd kunnen worden. 

In aanvulling op de FunderScan kunnen gegevens uit de FunderMaps-database, archiefgegevens en pandzakkingsnelheden uit satellietdata worden gebruikt, indien beschikbaar, om de databeschikbaarheid te vergroten.

# Metingen

De verzamelde metingen worden beoordeeld volgens de beoordelingscriteria die zijn vastgesteld door de KCAF/F3o-richtlijn. Dit zorgt ervoor dat de analyse van de gegevens gebeurt volgens de formele richtlijn.

## Scheuranalyse
Scheuren in de gevel kunnen een indicatie zijn van funderingsproblemen. Door het analyseren van de scheuren kunnen we de ernst van mogelijke funderingsproblemen inschatten. Voor de vijf varianten van de scheuren wordt de grootste meegenomen in de beoordeling.

### Beoordeling scheuren:
| Scheuren       | Benaming         | Kleurcode Fundermaps | Database waarde in Fundermaps |
|----------------|------------------|----------------------|-------------------------------|
| 0              | Geen             |                      | none (BE=0)                   |
| Haarscheuren   | zeer klein       | #D1FF33              | nil (BE=1)                    |
| 0,5-1          | Klein            | #FFEC33              | small (BE=2)                  |
| 1-3            | Matig            | #FFAC33              | mediocre (BE=3)               |
| > 3            | Groot            | #FF5533              | big (BE=4)                    |

`Naam FM: crack_ (numerieke waarden) indien niet bekend crack_type (type)`

Deze indeling helpt bij het uniform beoordelen en interpreteren van scheuren in de gevels van gebouwen, wat essentieel is voor het vaststellen van de funderingsconditie.

## Loodmeting
Deze meting beoordeelt de verticaliteit van de gevel en kan aangeven of er beweging in de fundering is opgetreden die tot scheuren of kanteling van de gevel heeft geleid. Loodmetingen worden bij voorkeur uitgevoerd met een waterpas van 2 meter, een theodoliet of een tachymeter (meetnauwkeurigheid ± 10 mm). Hiermee wordt de scheefstand, of deze nu naar voren of naar achteren is, gemeten en eventuele bolling in de gevel gedetecteerd. De afwijking van het lood wordt gemeten in millimeters en vervolgens gedeeld door de hoogte van de gevel om de mate van scheefstand in millimeters per meter (mm/m) te bepalen.

### Beoordeling loodmeting:
| Rotatie         | Schadetypering  | Benaming        | Kleurcode Fundermaps | Database waarde in Fundermaps |
|-----------------|-----------------|-----------------|-----------------------|------------------------------|
| < 1:300         | Geen            | Nihil           | #42FF33               | nil (BE=0)                   |
| 1:300 tot 1:200 | Architectonisch | Klein           | #D1FF33               | small (BE=1)                 |
| 1:200 tot 1:100 | Architectonisch | Matig           | #FFEC33               | mediocre (BE=2)              |
| 1:100 tot 1:75  | Constructief    | Groot           | #FFAC33               | big (BE=3)                   |
| > 1:75          | Constructief    | Zeer groot      | #FF5533               | very_big (BE=4)              |

`Naam FM: skewed_perpendicular (numerieke waarden) indien niet bekend facade_skewed_perpendicular (type)`

## Lintvoegwaterpassing
Door het meten van de hoogteverschillen in de lintvoegen kunnen eventuele zettingen in de fundering worden opgemerkt. Bij een lintvoegwaterpassing, die uitgevoerd wordt met een baak of een slangenwaterpas (meetnauwkeurigheid ± 2,5 mm), wordt het verschil in zetting tussen bouwmuren of andere relevante meetpunten gemeten. Het totale verschil in zetting (mm) wordt vervolgens gedeeld door de afstand tussen de meetpunten (m) om de mate van scheefstand in millimeters per meter (mm/m) te bepalen.

### Beoordeling lintvoegwaterpassing:
| Rotatie         | Schadetypering  | Benaming        | Kleurcode Fundermaps | Database waarde in Fundermaps |
|-----------------|-----------------|-----------------|-----------------------|------------------------------|
| < 1:300         | Geen            | Nihil           | #42FF33               | nil                          |
| 1:300 tot 1:200 | Architectonisch | Klein           | #D1FF33               | small                        |
| 1:200 tot 1:100 | Architectonisch | Matig           | #FFEC33               | mediocre                     |
| 1:100 tot 1:75  | Constructief    | Groot           | #FFAC33               | big                          |
| > 1:75          | Constructief    | Zeer groot      | #FF5533               | very_big                     |

`Naam FM: skewed_parallel (numerieke waarde) indien niet bekend facade_skewed_parallel (type)`

**Beoordeling scheefstand**
Als er een scheefstand gemeten is in millimeters per meter (mm/m), moet deze worden omgezet naar de verhouding zoals vastgelegd in de richtlijn voor funderingsonderzoek. Deze omzetting zorgt ervoor dat de resultaten in lijn zijn met de gevestigde normen en op de correcte manier geïnterpreteerd kunnen worden.

De formule zou als volgt kunnen worden geschreven:
- 1 op zoveel = 1000 mm / scheefstand in mm per meter

Dit betekent bijvoorbeeld bij een scheefstand van 14 mm:
1. 14:1000
2. Beiden delen door 14
3. 14/14 = 1
4. 1000/14 = 71
5. Dus een verhouding 1:71

Voor het voorbeeld betekent dit:
- 1 op zoveel = 1000 mm / 14 mm = 1:71

Voor dit voorbeeld betekent dit een beoordeling van:
- Zeer groot

## Pandzakkingsnelheid

Middels Remote Monitoring (satellietdata) kan het zakkingsgedrag van panden over meerdere jaren worden gemeten. Deze zakkingsmetingen worden uitgevoerd met behulp van InSAR-technologie (Interferometric Synthetic Aperture Radar), die de bewegingen van het aardoppervlak nauwkeurig in kaart brengt. De zakkingssnelheid per pand wordt bepaald over het langlopend gemiddelde van de meetdata.

### Beoordeling pandzakkingsnelheid:
| Zakking [mm/jaar] | Benaming       | Kleurcode Fundermaps | Database waarde in Fundermaps |
|-------------------|----------------|----------------------|-------------------------------|
| 0,0-0,5           | Nihil          | #42FF33              | nil                           |
| 0,5-2             | Klein          | #D1FF33              | small                         |
| 2-3               | Matig          | #FFEC33              | mediocre                      |
| 3-4               | Groot          | #FFAC33              | big                           |
| > 4               | Zeer groot     | #FF5533              | very_big                      |

## Absolute zakking
Deze wordt verkregen uit de lintvoegwaterpassing. Een pand kan rechtstandig zakken maar daardoor binnen een bouweenheid wel problemen ondervinden. Deze meting helpt bij het vaststellen van de absolute zakking van een pand, zelfs als het pand zelf geen scheefstand vertoont.

De verzamelde metingen worden beoordeeld volgens de beoordelingscriteria die zijn vastgesteld door de KCAF/F3o-richtlijn. Dit zorgt ervoor dat de analyse van de gegevens gebeurt volgens de formele richtlijn.

### Beoordeling absolute zakking:
| Zakking [mm] | Benaming       | Kleurcode Fundermaps | Database waarde in Fundermaps |
|---------------|----------------|----------------------|-------------------------------|
| <10           | Nihil          | #42FF33              | nil                           |
| 10-30         | Klein          | #D1FF33              | small                         |
| 30-50         | Matig          | #FFEC33              | mediocre                      |
| 50-70         | Groot          | #FFAC33              | big                           |
| > 70          | Zeer groot     | #FF5533              | very_big                      |

Naam FM: absolute_settlement (numerieke waarden) indien niet bekend settlement_type (type)

# Beoordeling en Interpretatie

Voor de beoordeling en interpretatie van de FunderScan wordt een beoordelingsschema gebruikt. Dit schema beoordeelt de beschikbare meetgegevens om een uniforme risicobeoordeling te genereren. Het eindresultaat is een snelle en efficiënte manier om funderingsproblemen op te sporen en te beoordelen. Naast deze geautomatiseerde beoordeling is er ook ruimte voor deskundig oordeel om een risico te duiden en te bepalen. Dit betekent dat er, indien onderbouwd, van de beoordeling kan worden afgeweken. De uitkomst van een FunderScan is conform het stoplichtmodel A-E, maar dient te worden samengevat naar een Laag, Midden of Hoog risico.

Het uitgangspunt daarbij is:

| Risico | Omschrijving                              | Kleurcode Fundermaps |
|--------|-------------------------------------------|----------------------|
| A      | Geen risico                               | #42FF33              |
| B      | Laag risico                               | #D1FF33              |
| C      | Midden risico                             | #FFEC33              |
| D      | Hoog risico                               | #FFAC33              |
| E      | Hoog risico met acute signalen            | #FF5533              |

## Beoordelingsschema 

De FunderScan omvat verschillende meetmethoden die essentieel zijn voor een uitgebreide beoordeling van de funderingsconditie van een gebouw. De metingen die altijd worden uitgevoerd zijn de loodmeting, lintvoegwaterpassing en scheuranalyse. Van deze drie is de lintvoegwaterpassing de belangrijkste meting, gevolgd door absolute zakking, scheuranalyse en loodmeting in volgorde van belangrijkheid. De pandzakkingsnelheid wordt optioneel uitgevoerd, maar is net zo belangrijk als de loodmeting als deze beschikbaar is. Deze systematische aanpak zorgt voor een uitgebreide en betrouwbare beoordeling van de funderingstoestand van het gebouw.

### Beoordelingstabel

Deze multicriteria analyse helpt bij het beoordelen van de funderingstoestand van een gebouw door verschillende metingen te combineren en te prioriteren. Elk criterium krijgt een score op basis van de meetresultaten, waarbij de laagste beoordeling 1 punt is en de hoogste beoordeling 5 punten. De prioriteit van elke meting wordt meegenomen in de uiteindelijke beoordeling.


| Meetmethode            | Prioriteit       | Prioriteitsfactor | Beoordeling | Punten |
|------------------------|------------------|-------------------|-------------|--------|
| Lintvoegwaterpassing   | Hoogste          | 4                 | Nihil       | 1      |
|                        |                  |                   | Klein       | 2      |
|                        |                  |                   | Matig       | 3      |
|                        |                  |                   | Groot       | 4      |
|                        |                  |                   | Zeer groot  | 5      |
| Absolute zakking       | Hoog             | 2                 | Nihil       | 1      |
|                        |                  |                   | Klein       | 2      |
|                        |                  |                   | Matig       | 3      |
|                        |                  |                   | Groot       | 4      |
|                        |                  |                   | Zeer groot  | 5      |
| Scheuranalyse          | Middel           | 2                 | Geen        | 1      |
|                        |                  |                   | Nihil       | 2      |
|                        |                  |                   | Klein       | 3      |
|                        |                  |                   | Matig       | 4      |
|                        |                  |                   | Groot       | 5      |
| Loodmeting             | Laag             | 1                 | Nihil       | 1      |
|                        |                  |                   | Klein       | 2      |
|                        |                  |                   | Matig       | 3      |
|                        |                  |                   | Groot       | 4      |
|                        |                  |                   | Zeer groot  | 5      |
| Pandzakkingsnelheid    | Middel           | 3                 | Nihil       | 1      |
|                        |                  |                   | Klein       | 2      |
|                        |                  |                   | Matig       | 3      |
|                        |                  |                   | Groot       | 4      |
|                        |                  |                   | Zeer groot  | 5      |

### Berekening Eindscore

1. **Lintvoegwaterpassing**: Vermenigvuldig de score met een prioriteitsfactor van 4.
2. **Absolute zakking**: Vermenigvuldig de score met een prioriteitsfactor van 2.
3. **Scheuranalyse**: Vermenigvuldig de score met een prioriteitsfactor van 2.
4. **Loodmeting**: Vermenigvuldig de score met een prioriteitsfactor van 1.
5. **Pandzakkingsnelheid** (indien beschikbaar): Vermenigvuldig de score met een prioriteitsfactor van 3.

### Eindscore Normalisatie (bij ontbrekende metingen)

- Als een meting ontbreekt, tel dan alleen de beschikbare prioriteitsfactoren op.
- Bereken de gewogen totaalscore en deel deze door de som van de beschikbare prioriteitsfactoren.

### Voorbeeldberekening

| **Beoordeling zonder pandzakkingsnelheid**                   | **Beoordeling met pandzakkingsnelheid**                  |
|-------------------------------------------------------------|----------------------------------------------------------|
| Lintvoegwaterpassing: Groot (4 punten)                      | Lintvoegwaterpassing: Groot (4 punten)                   |
| Absolute zakking: Matig (3 punten)                          | Absolute zakking: Matig (3 punten)                       |
| Scheuranalyse: Klein (2 punten)                             | Scheuranalyse: Klein (2 punten)                          |
| Loodmeting: Zeer groot (5 punten)                           | Loodmeting: Zeer groot (5 punten)                        |
| Pandzakkingsnelheid: niet beschikbaar                       | Pandzakkingsnelheid: Matig (3 punten)                    |
|                                                             |                                                          |
| **Berekening:**                                             | **Berekening:**                                          |
| Lintvoegwaterpassing: 4 * 4 = 16                            | Lintvoegwaterpassing: 4 * 4 = 16                         |
| Absolute zakking: 3 * 2 = 6                                 | Absolute zakking: 3 * 2 = 6                              |
| Scheuranalyse: 2 * 2 = 4                                    | Scheuranalyse: 2 * 2 = 4                                 |
| Loodmeting: 5 * 1 = 5                                       | Loodmeting: 5 * 1 = 5                                    |
|                                                             | Pandzakkingsnelheid: 3 * 3 = 9                           |
| **Som van prioriteitsfactoren:** 4 + 2 + 2 + 1 = 9          | **Som van prioriteitsfactoren:** 4 + 2 + 2 + 1 + 3 = 12  |
| **Gewogen totaalscore:** 16 + 6 + 4 + 5 = 31                | **Gewogen totaalscore:** 16 + 6 + 4 + 5 + 9 = 40         |
| **Genormaliseerde eindscore:** 31 / 9 = 3.44                | **Genormaliseerde eindscore:** 40 / 12 = 3.33            |

### Risicoklassen op basis van genormaliseerde eindscore
De verdeling van de risicoklassen op basis van de S-curve:

| Risico                     | Eindscore bereik | Kleurcode Fundermaps |
|----------------------------|------------------|----------------------|
| A (Geen risico)            | 0 - 1.16         | #42FF33              |
| B (Laag risico)            | 1.16 - 2.52      | #D1FF33              |
| C (Midden risico)          | 2.52 - 3.28      | #FFEC33              |
| D (Verhoogd risico)        | 3.28 - 4.64      | #FFAC33              |
| E (Verhoogd risico met acute signalen) | 4.64 - 5         | #FF5533              |

De S-curve gebruikt om een vloeiende overgang te creëren tussen de risicoklassen, waarbij het merendeel van de eindscore zich concentreert rond het midden van het bereik. Dit zorgt voor een realistische verdeling die rekening houdt met de natuurlijke variabiliteit van de eindscore.

# Conclusie en advies

Op basis van de uitkomst van de FunderScan kunnen verschillende risiconiveaus en bijbehorende handelingsperspectieven worden geïdentificeerd. Hier is een overzicht van de risicoklassen en de aanbevolen acties:

## Risico

| Risicoklasse                             | Omschrijving                                                                                                                                       |
|------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| **A (Geen risico)**                      | Stabiele funderingsstatus zonder waargenomen risico's. Het pand toont geen indicaties van schade gerelateerd aan de fundering en er zijn geen aanwijzingen voor een verhoogd risico op funderingsproblematiek in de nabije toekomst. |
| **B (Laag risico)**                      | Waakzaamheid vereist door potentiële externe factoren. Hoewel het pand op dit moment geen tekenen van funderingsschade vertoont, kunnen externe veranderingen, zoals fluctuaties in de grondwaterstand, het risico op toekomstige funderingsproblemen verhogen. Het is raadzaam alert te blijven op dergelijke veranderingen. |
| **C (Midden risico)**                    | Geobserveerde schade wijst op verhoogd funderingsrisico. Het pand toont duidelijke schade-indicaties, wat duidt op een verhoogd risico voor funderingsproblemen. Het is noodzakelijk om de situatie nauwlettend te monitoren en verdere evaluatie te overwegen. |
| **D (Verhoogd risico)**                  | Significante structurele schade signaleert hoog funderingsrisico. Het pand laat duidelijke tekenen van structurele schade zien, wat wijst op een acuut en hoog risico voor funderingsproblemen. Onmiddellijke evaluatie en interventie zijn sterk aanbevolen. |
| **E (Verhoogd risico met acute signalen)** | Hoog funderingsrisico met interventie noodzakelijk. Het pand toont aanzienlijke structurele schade, wat duidt op een extreem hoog risico voor funderingsproblemen. Directe maatregelen zijn essentieel om verdere schade en mogelijke veiligheidsrisico's te voorkomen. |

### Handelingsperspectieven 

| Type                             | Omschrijving                                                                                                                                                                                                                                                                                | Komt voor bij Risicoklasse                                   |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| **Geen maatregelen**               | Waakzaamheid geboden zonder directe interventie. Op dit moment is er geen directe interventie vereist, aangezien er geen significante schade aan de fundering van het pand is geconstateerd. Echter, gezien de kans op veranderlijke omstandigheden in de ondergrond, is het belangrijk om waakzaam te blijven. Eventuele veranderingen in de omstandigheden kunnen in de toekomst tot schade leiden. Het wordt daarom aanbevolen om regelmatig controles uit te voeren en alert te zijn op eventuele veranderingen. | A, B                                              |
| **Monitoring door herhaling GevelScan** | Advies voor periodieke controle en evaluatie. Gezien de huidige funderingsconditie adviseren wij om na een periode van 3 jaar een nieuwe GevelScan te laten uitvoeren. Door deze resultaten te vergelijken met de meest recente metingen, kan een duidelijk beeld worden verkregen van eventuele progressie of stabiliteit in de funderingsstatus. Het is noodzakelijk om deze ontwikkelingen nauwlettend in de gaten te houden voor een tijdige interventie indien nodig. We adviseren de woning niet te verzwaren. | B, C                                              |
| **Funderingsonderzoek**            | Nader onderzoek noodzakelijk voor gedetailleerde diagnose en interventie. De waargenomen schade-indicaties aan het pand wijzen op potentiële funderingsproblematiek. Echter, de huidige bevindingen zijn onvoldoende om een sluitende diagnose te stellen. Een grondig funderingsonderzoek is essentieel om de exacte aard en omvang van het probleem te bepalen, waarna gerichte maatregelen kunnen worden aanbevolen. | C, D                                         |
| **Infiltratie toepassen**          | Grondinfiltratie geadviseerd ter stabilisatie. De waargenomen schade aan het pand wijst op funderingsproblemen veroorzaakt door bodemdeformatie door uitdroging, wat consistent is met het type fundering van het pand. Hoewel volledig funderingsherstel als te ingrijpend wordt gezien, is het implementeren van grondinfiltratie (middels een infiltratievoorziening) sterk aanbevolen. Deze maatregel kan helpen om verdere bodemvervorming te minimaliseren en een stabiele situatie te waarborgen. | C, D, E i.c.m. ondiepe fundering                                              |

# FunderMaps

FunderMaps biedt de mogelijkheid om meetwaarden in te vullen en eventueel aan te vullen met bekende gegevens zoals pandzakkingsdata. De beoordeling wordt geautomatiseerd uitgevoerd, maar het is ook mogelijk om de uitkomst te overrule, mits onderbouwd. Alle metingen en interpretaties worden op een kaart weergegeven en er kan een rapport worden gegenereerd. Er is een applicatie in ontwikkeling die helpt om buiten de meetwaarden in te voeren.

# Aandachtspunten:

* Bouwbolok booerdeling
* Handleingperspectieven ook o pkaart
* Plaatsjes opneen vN KAART E INVOER
* laten lezen doorFrank en Ben
* Gemaakte scans vergelijken (gevoeligheid)
