# Funderingsproblematiek Nederland

De funderingsproblematiek in Nederland varieert op basis van funderingstype, bouwjaar en regio:
<<afbeelding Nederland en problemen>>

Er zijn verschillende oorzaken van funderingsproblemen, waaronder:
- Droogstand houten palen (Paalrot)
- Optrekkend vocht in panden met ondiepe funderingen
- Bacteriële aantasting houten palen (Palenpest)
- Negatieve kleef aan palen (extra belasting door historische ophogingen)

Voor een accurate risicoanalyse is het funderingstype cruciaal. Tot voor kort ontbrak er een landelijke database voor funderingstypes. In 2020 startte FunderMaps met het vastleggen van funderingstypes voor panden in Nederland. Hierbij worden archief- en onderzoeksgegevens verzameld in samenwerking met gemeenten, corporaties, onderzoeksbureaus, makelaars, taxateurs en banken.

Anno 2024 is ongeveer 35% van de 6.424.561 panden met een woon- of commerciële functie geïnventariseerd op funderingstype. Voor panden met onbekende funderingstypes wordt een inschatting gemaakt op basis van een getraind model. Dit model classificeert funderingstypes met verschillende betrouwbaarheidsniveaus, van indicatief tot vastgesteld. Zie de documentatie voor meer details over het funderingstypemodel.

De risicoanalyses van FunderMaps zijn gebaseerd op:
1. Vastgestelde kwaliteitsinformatie van panden of afgeleide gegevens voor naastgelegen panden, gebaseerd op historische beoordelingen van funderingskwaliteit. Panden binnen een bouwkundige eenheid met aangetoonde funderingsschade impliceren dat andere panden in dezelfde eenheid mogelijk ook schade hebben of zullen ontwikkelen. Dit geldt ook voor panden met herstelde funderingen in een bouwkundige eenheid of bouwstroom. De betrouwbaarheid van deze analyse neemt toe met de hoeveelheid beschikbare vastgestelde informatie.

2. Modellen voor risicobepaling, gebaseerd op een mix van vastgestelde en aangenomen funderingstypes. Deze modellen gebruiken verschillende soorten en varianten van datasets, zoals van de ondergrond, grondwaterstanden en pandeigenschappen. Allen uit diverse bronnen met variërende nauwkeurigheid en resolutie. Het unieke aspect van deze risicomodellen is dat ze zoveel mogelijk uitgaan van pand- en regionaalspecifieke meet- en onderzoeksresultaten in plaats van generieke aannames zoals classificatie van funderingstype op basis van bouwjaar. Zo kunnen bijvoorbeeld metingen van de aanleghoogte van funderingen dienen als uitgangspunt voor vergelijkbare panden in een wijk. Bij datalacunes worden regionale gemiddelden en kengetallen van ervaringsdeskundigen gebruikt. De modelresultaten worden gevalideerd met vastgestelde kwaliteitsinformatie. Zie de documentatie voor meer details over het funderingsrisicomodel.

Op deze manier kan voor elk pand in Nederland een funderingsspecifiek risicoprofiel worden bepaald, gebaseerd op een combinatie van onderzoeksresultaten en gevalideerde modelberekeningen.

In aanvulling hierop worden enkele cumulatieve risicokaarten toegevoegd voor een groter gebied en wordt een indicatie per pand gegeven voor eventuele kosten voor funderingsherstel:

- Cumulatieve risicokaart op buurtniveau (niet beschikbaar).
- Cumulatieve risicokaart op wijkniveau (niet beschikbaar).
- Kaart voor [herstelkosten](https://wiki.laixer.com/herstelkosten) (niet beschikbaar).

# Risicoanalyse

## Risico bacteriële aantasting (palenpest)

Naast schimmels kunnen ook bacteriën houten funderingspalen verzwakken. Bacteriën gebruiken net als schimmels hout als voedingsstof. Een belangrijk verschil is dat sommige bacteriesoorten geen zuurstof nodig hebben om te overleven. Grenenhout is gevoelig voor bacteriële aantasting, ook wel palenpest genoemd. Dit betreft een consortium van ongeveer 10 gespecialiseerde bacteriesoorten. Anders dan vaak wordt gedacht, gaat het niet om de anaerobe Pseudomonas. Deze bacteriesoorten kunnen elkaar in leven houden, ook zonder zuurstof. Grenenhout, afkomstig van de grove den (Pinus sylvestris), heeft een open celstructuur waardoor water en bacteriën gemakkelijk doorheen kunnen stromen. Dit maakt grenenhout kwetsbaarder dan vurenhout (Picea abies), dat een dichtere structuur heeft.

Bacteriële aantasting treft ongeveer 33% van de houten paalfunderingen in Nederland en komt voornamelijk voor in gebieden waar de draagkrachtige zandlaag hoger ligt, zoals rond de Zaanstreek, Amsterdam en Gouda. In Rotterdam, waar de draagkrachtige zandlaag dieper ligt, komen bacteriële aantastingen minder vaak voor, omdat daar langere en duurdere vurenhouten heipalen werden gebruikt. Grenenhout werd tot de jaren ’60 veel gebruikt voor heipalen, daarna werd het verboden en vervangen door betonnen heipalen.

### Uitgangspunten

In FunderMaps wordt het risico op bacteriële aantasting bepaald op basis van:

1. De diepteligging van de draagkrachtige zandlaag (GeoTOP).
2. De maximale paallengte voor grenenhout.
3. Het bouwjaar van het pand.

### Risicoclassificatie

- **Risico A:** Fundering van het pand is hersteld of heeft een betonpaalfundering.
- **Risico B:** De maximale paallengte is voldoende lang.
- **Risico C:** De maximale paallengte bevindt zich in de marge.
- **Risico D:** De maximale paallengte is te kort.
- **Risico E:** De maximale paallengte is te kort en voldoet aan één van de volgende criteria:
  - Er is een vastgestelde schadeoorzaak van bacteriële aantasting.
  - De pandzakkingssnelheid is groter dan normaal voor de omgeving.

### Betrouwbaarheid

- **Indicatief:** Geen vastgestelde gegevens beschikbaar.
- **Afgeleid:** Vastgesteld gegeven afkomstig van een ander pand binnen de bouweenheid.
- **Vastgesteld:** Vastgesteld gegeven voortkomend uit onderzoek.

## Risico op droogstand (paalrot)

Schimmels kunnen houten funderingspalen aantasten wanneer deze aan zuurstof worden blootgesteld door een daling van de grondwaterstand. Dit proces, bekend als paalrot, leidt tot instabiliteit en uiteindelijk het bezwijken van de fundering. Schimmels groeien en eten de paal letterlijk op wanneer de bovenzijde van de paal droog komt te staan.

### Uitgangspunten

Het risico op schimmelaantasting wordt in FunderMaps berekend op basis van drie uitgangspunten voor de grondwaterstand:

1. Lokale grondwaterstand vastgesteld op pandniveau.
2. Basisregistratie Ondergrond voor de Gemiddeld Laagste Grondwaterstand (GLG).
3. Nationaal Water Model voor de Gemiddeld Laagste Grondwaterstand (GLG).

### Risicoclassificatie

- **Risico A:** Fundering van het pand is hersteld of heeft een betonpaalfundering.
- **Risico B:** Het funderingshout staat doorgaans onder water.
- **Risico C:** Het funderingshout bevindt zich in een marge.
- **Risico D:** Het funderingshout staat doorgaans boven water.
- **Risico E:** Het funderingshout staat doorgaans boven water en voldoet aan één van de volgende criteria:
  - Vastgestelde schadeoorzaak van droogstand.
  - De pandzakkingssnelheid is groter dan normaal voor de omgeving.

### Betrouwbaarheid

- **Indicatief:** Geen vastgestelde gegevens beschikbaar.
- **Afgeleid:** Vastgesteld gegeven afkomstig van een ander pand binnen de bouweenheid.
- **Vastgesteld:** Vastgesteld gegeven voortkomend uit onderzoek.

## Risico op negatieve kleef

Negatieve kleef treedt op wanneer zakkende grondlagen harder zakken dan de funderingspalen van een gebouw, wat extra belasting op de palen veroorzaakt. Dit komt voornamelijk voor bij houten funderingspalen.

### Uitgangspunten en Risicoclassificatie

Volgen nog.

### Betrouwbaarheid

- **Indicatief:** Geen vastgestelde gegevens beschikbaar.
- **Afgeleid:** Vastgesteld gegeven afkomstig van een ander pand binnen de bouweenheid.
- **Vastgesteld:** Vastgesteld gegeven voortkomend uit onderzoek.

## Risico op te kort aan ontwateringsdiepte

Bij panden die op staal gefundeerd zijn, mag de grondwaterstand niet te hoog staan om optrekkend vocht en schimmelvorming te voorkomen.

### Uitgangspunten

Het risico wordt berekend op basis van de grondwaterstand volgens drie uitgangspunten:

1. Lokale grondwaterstand vastgesteld op pandniveau.
2. Basisregistratie Ondergrond voor de Gemiddeld Laagste Grondwaterstand (GLG).
3. Nationaal Water Model voor de Gemiddeld Hoogste Grondwaterstand (GHG).

### Risicoclassificatie

- **Risico A:** Fundering van het pand is hersteld of heeft een betonpaalfundering.
- **Risico B:** De grondwaterstand staat doorgaans onder de ontwateringsdiepte.
- **Risico C:** De grondwaterstand bevindt zich in een marge.
- **Risico D:** De grondwaterstand staat doorgaans in de ontwateringsdiepte.
- **Risico E:** De grondwaterstand staat doorgaans in de ontwateringsdiepte en voldoet aan één van de volgende criteria:
  - Vastgestelde schadeoorzaak van optrekkend vocht.
  - De pandzakkingssnelheid is groter dan normaal voor de omgeving.

### Betrouwbaarheid

- **Indicatief:** Geen vastgestelde gegevens beschikbaar.
- **Afgeleid:** Vastgesteld gegeven afkomstig van een ander pand binnen de bouweenheid.
- **Vastgesteld:** Vastgesteld gegeven voortkomend uit onderzoek.

# Risico vastgesteld

In FunderMaps kunnen alle soorten funderingsproblematiek worden vastgelegd als “vastgestelde gegevens” volgens onderzoek.

### Risicoclassificatie

- **Risico A:** Pand is hersteld.
- **Risico B:** Funderingskwaliteit is goed of matig, handhavingstermijn >25 jaar.
- **Risico C:** Wordt bewust vermeden.
- **Risico D:** Funderingskwaliteit is matig, handhavingstermijn >10 jaar.
- **Risico E:** Funderingskwaliteit is slecht, handhavingstermijn <10 jaar.

### Betrouwbaarheid

- **Indicatief:** Geen vastgestelde gegevens beschikbaar.
- **Afgeleid:** Vastgesteld gegeven afkomstig van een ander pand binnen de bouweenheid.
- **Vastgesteld:** Vastgesteld gegeven voortkomend uit onderzoek.

### Verschilzakking

Bij panden die niet onderheid zijn, zogenaamd op staal gefundeerd, kan ophoging van straten zorgen voor verschilzakking. Deze panden kunnen als gevolg van de belastingtoename aan de gevel grenzend aan de straat naar de straatzijde gaan zakken of als geheel anders zakken dan naastgelegen panden. Binnen een bouwblok kan dit per pand verschillen, waardoor deze verschillende zakkingsnelheden op termijn tot spanningen in het casco leiden die scheuren en scheefstanden tot gevolg hebben.

#### Uitgangspunten

Op basis van funderingsoppervlak, bouwjaar en pandhoogte worden aaneengesloten panden geclusterd in een indicatieve bouwkundige eenheid. Wanneer in de afzonderlijke panden die de bouwkundige eenheid vormen het onderling verschil in zakkingsnelheid groter is dan de standaarddeviatie van het statistisch gemiddelde van de zakkingssnelheid en de zakkingsnelheid groter is dan die van de lokale bodemdalingssnelheid, wordt het pand geclassificeerd als verhoogd risico (D). Bij zakkingssnelheden significant groter dan de standaarddeviatie wordt het als risico E geclassificeerd.

#### Risicoclassificatie

- **Risico D:** Verschilzakking gedetecteerd
- **Risico E:** Verschilzakking groot

#### Betrouwbaarheid

De betrouwbaarheid geldt per beoordeling en wordt alleen afgegeven op basis van vastgestelde meetgegevens.

- **Vastgesteld:** Er is een vastgesteld meetgegeven gebruikt voor de pandzakking.



# Schadeontwikkeling en Kansen

## Overzicht Funderingsproblematiek in Nederland

De funderingsproblematiek in Nederland varieert op basis van funderingstype, bouwjaar en regio. Er zijn verschillende oorzaken van funderingsproblemen, waaronder:

- Droogstand houten palen (paalrot)
- Optrekkend vocht in panden met ondiepe funderingen
- Bacteriële aantasting houten palen (palenpest)
- Negatieve kleef aan palen (extra belasting door historische ophogingen)

Voor een accurate risicoanalyse is het funderingstype cruciaal. Tot voor kort ontbrak er een landelijke database voor funderingstypes. In 2020 startte FunderMaps met het vastleggen van funderingstypes voor panden in Nederland. Hierbij worden archief- en onderzoeksgegevens verzameld in samenwerking met gemeenten, corporaties, onderzoeksbureaus, makelaars, taxateurs en banken. 

Anno 2024 is ongeveer **35% van de 6.424.561 panden** met een woon- of commerciële functie geïnventariseerd op funderingstype. Voor panden met onbekende funderingstypes wordt een inschatting gemaakt op basis van een getraind model. Dit model classificeert funderingstypes met verschillende betrouwbaarheidsniveaus, van *indicatief* tot *vastgesteld*. Zie de documentatie voor meer details over het funderingstypemodel.

---

## Risicoanalyse

De risicoanalyses van FunderMaps zijn gebaseerd op:

1. **Vastgestelde Kwaliteitsinformatie**  
   Deze gegevens komen van panden of afgeleide gegevens voor naastgelegen panden, gebaseerd op historische beoordelingen van funderingskwaliteit. Panden binnen een bouwkundige eenheid met aangetoonde funderingsschade impliceren dat andere panden in dezelfde eenheid mogelijk ook schade hebben of zullen ontwikkelen. Dit geldt ook voor panden met herstelde funderingen. De betrouwbaarheid van deze analyse neemt toe met de hoeveelheid beschikbare vastgestelde informatie.

2. **Modellen voor Risicobepaling**  
   Deze modellen gebruiken een mix van vastgestelde en aangenomen funderingstypes, gecombineerd met datasets zoals ondergrond, grondwaterstanden en pandeigenschappen. De modellen zijn uniek doordat ze uitgaan van pand- en regio-specifieke meet- en onderzoeksresultaten. Bij datalacunes worden regionale gemiddelden en ervaringskengetallen gebruikt. De modelresultaten worden gevalideerd met vastgestelde kwaliteitsinformatie.

> Op deze manier kan voor elk pand in Nederland een funderingsspecifiek risicoprofiel worden bepaald, gebaseerd op een combinatie van onderzoeksresultaten en gevalideerde modelberekeningen.

---

## Kans op Schade door Droogstand Houten Paalfundering

Voor de woningvoorraad in Rotterdam is een onderverdeling gemaakt naar drie categorieën, met te verwachten schade door droogstand tot 2040. Negatieve kleef, overbelasting en paalpest zijn hier niet in opgenomen.

| Categorie | Aantal panden | Max. aantal panden met schade | Min. aantal panden met schade |
|-----------|----------------|-------------------------------|-------------------------------|
| Cat. 1 (kans < 1%) | 38.579        | 386                           | 386                           |
| Cat. 2 (kans 1%–5%) | 18.911        | 946                           | 189                           |
| Cat. 3 (kans 5%–30%) | 12.375        | 3.713                         | 619                           |

> Totaal aantal panden op houten fundering in Rotterdam: **69.865**  
> *Schadeverwachting binnen 0–20 jaar (2020–2040).*

---

## Kansen

In funderingsrisicocategorie **D** is aanvullend onderscheid te maken tussen:

- Panden met **verhoogde kans op schade**  
- Panden met **aangetoonde schade of meetresultaten** → **categorie E**

Wanneer panden in categorie E worden uitgefilterd, daalt de schadekans in categorie D.

Om het verschil tussen categorie D en E te duiden, worden *vastgestelde waarden* vergeleken met *indicatieve waarden*. Deze vergelijking is echter **biased**: in probleemgebieden is meer onderzoek gedaan, wat leidt tot betere datadekking. In gebieden met minder onderzoek is de kans voor categorie D mogelijk overschat. Dit was in 2021 aanleiding voor FunderMaps om ook buiten probleemgebieden meer vastgestelde data te verzamelen.

---

## Roadmap voor Verdere Inzichten
FunderMaps werkt aan een gedetailleerdere analyse en voorspellingen over de funderingsrisico's. Hieronder volgen de geplande stappen:
1.	Analyse van Historische Data: Het verzamelen van historische gegevens van gebouwen met bekende schadegevallen en hun respectieve risicoclassificaties.
2.	Statistische Analyse: Door een statistische analyse uit te voeren, kan de frequentie van schade binnen elke risicoklasse worden bepaald.
3.	Voorspellend Model: Het uitbreiden van het model met een voorspellend model dat de waarschijnlijkheid van schade binnen een bepaalde tijdsperiode voorspelt op basis van risicoclassificatie en andere variabelen.
4.	Integratie in Fundermaps Platform: Deze bevindingen worden geïntegreerd in het Fundermaps-platform, zodat de risicoklassen kunnen worden vertaald naar schaderisicovoorspellingen.

## Conclusie
De huidige methodologie van Fundermaps biedt een goede basis voor het inschatten van funderingsrisico's, maar er zijn nog verdere stappen nodig om de schadeontwikkeling in de tijd nauwkeuriger te kunnen voorspellen. De geplande stappen zullen bijdragen aan een beter begrip van de risico's en de mogelijkheid om preventieve maatregelen te nemen.

---

## Verdieping:

- [Rekenmethode en databronnen](Funderingsrisico-methode)
- [Interpretatie van risicolabels](Funderingsrisico-interpretatie)
- [Toekomstige uitbreidingen](Funderingsrisico-uitbreiding)


---

## Aanvullende toelichting risicocategorie C

**Categorie C: Licht verhoogd risico**

Panden in risicocategorie C vertonen een licht verhoogd risico op funderingsproblemen. Dit komt doordat bepaalde factoren in de ondergrond of in de funderingsconstructie gevoelig zijn voor verzakkingen of andere funderingsschade. Daarom geldt het volgende advies:

- **Beperk structurele wijzigingen:** Vermijd ingrijpende aanpassingen aan het gebouw die kunnen leiden tot verzwaring van de constructie, zoals het plaatsen van zware installaties of het toevoegen van extra verdiepingen.
- **Risico bij investeringen:** Wees voorzichtig met investeringen in deze panden. De kwaliteit van de fundering kan mogelijk onvoldoende zijn om de afschrijving van nieuwe investeringen te rechtvaardigen. Er bestaat een kans dat de fundering verder achteruitgaat, waardoor de levensduur van investeringen wordt beperkt.
- **Advies voor exploitatie:** Wij adviseren doorgaans een exploitatieperiode van circa 20 jaar, onder de aanname van stabiele omstandigheden.
- **Actieve monitoring:** Houd het effect van grondwaterstand en bodemomstandigheden nauwlettend in de gaten. Wanneer er afwijkingen of veranderingen worden waargenomen, zoals verzakkingen of scheuren, is aanvullend funderingsonderzoek noodzakelijk. Dit kan met elke 3-5 jaar een evaluatie op basis van de FunderMaps analyses met niet-grondwaterstandsuitgangspunten en satellietdata of eventueel andere monitoringtools om veranderingen (vroegtijdig) te signaleren.
- **Waakzaamheid bij omgevingsveranderingen:** Let extra goed op bij bodemdaling, fluctuaties in de grondwaterstand en werkzaamheden in de directe omgeving, zoals rioolvervanging of ophoging van de straat. Dit soort veranderingen kunnen de stabiliteit van de fundering beïnvloeden. Periodieke controles en alertheid bij klachten van bewoners zijn daarom sterk aan te raden. Er is hier een relatie / goed contact met de Gemeente noodzakelijk inzake haar onderhoudsplanning.

# Toekomstige uitbreidingen
Risico-indeling
De huidige verdeling toont een relatief groot aandeel in categorie D. Dit komt deels door de simulatie van toekomstige grondwaterstandsaanpassingen (o.a. scenario 2050), maar ook doordat in 2021 extra schaderisico’s zijn geïnventariseerd die kunnen leiden tot verlaging van de risicocategorie.

# Interpretatie van risicolabels

## Risicotabel

| RisicoLabel | Risico op droogstand | Kans op schade | Toelichting |
|-------------|----------------------|----------------|-------------|
| A           | Geen verhoogd risico | < 0,1%         | N.v.t.      |
| B           | Geen verhoogd risico (mogelijk gevoelig bij veranderende omstandigheden) | < 1% | Denk aan grondwaterstandsveranderingen, ouderdom fundering of omgevingsinvloeden |
| C           | Licht verhoogd risico | < 10%          | Gevoelige onderdelen in fundering of ondergrond aanwezig |
| D           | Verhoogd risico       | < 30%          | Meerdere toetsingscriteria overschreden; funderingsproblematiek ontwikkelt zich mogelijk |






# Relatie tussen FunderMaps-risicoklassen (A–E), Burland-schadeklassen (D0–D5) en NEN-normen

De beoordeling van funderingsproblematiek vindt binnen FunderMaps plaats via een combinatie van waargenomen schade, gemeten vervorming en voorspelde risico's. Hierbij hanteren we drie samenhangende systemen:

1. **FunderMaps-risicoklassen (A t/m E)** → inschatting van funderingsrisico op basis van funderingstype, bodemopbouw, grondwaterstand en modeldata.
2. **Burland-schadeklassen (D0 t/m D5)** → classificatie van zichtbare schade (vooral scheuren) aan gebouwen.
3. **NEN-normen (zoals NEN-EN 1090-2 en NEN 2747)** → objectieve maatstaven voor scheefstand en vloervlakheid.

---

### Doelstellingen per systeem

| Systeem              | Doel                                               | Toepassing binnen FunderMaps                              |
|----------------------|----------------------------------------------------|------------------------------------------------------------|
| **FunderMaps A–E**   | Inschatten kans op funderingsproblemen             | Preventie, gebiedsdekkende risicomodellen                  |
| **Burland D0–D5**    | Beoordelen van zichtbare schade aan metselwerk     | QuickScan, schadebeoordeling, herstelkosteninschatting     |
| **NEN-normen**       | Objectieve beoordeling van scheefstand/vloervlakheid | Lintvoegmetingen, loodmetingen, bouwkundige opname         |

---

### FunderMaps-risicomodellen (A–E)

Deze modellen combineren vastgesteld funderingstype, bouwjaar, ondergrond, grondwaterstanden en erfelijke schade in bouwkundige eenheden. Resultaat is een classificatie per pand in:

- **A**: Geen verhoogd risico (< 0,1%)
- **B**: Geen verhoogd risico, maar mogelijk gevoelig in de toekomst (< 1%)
- **C**: Licht verhoogd risico (< 10%)
- **D**: Verhoogd risico (< 30%)
- **E**: Zeer hoog risico / aangetoonde schade (> 30%)

---

### Burland-schadeklassen (D0–D5)

Voor QuickScans en herstelkostencalculaties wordt de schade aan een gebouw geclassificeerd op basis van de visuele beoordeling van scheuren, op basis van Burland (zoals overgenomen in o.a. COB-publicaties en geaccepteerd in de praktijk):

| Klasse | Beschrijving                                    | Scheurwijdte | Indicatie herstelmaatregelen                             |
|--------|--------------------------------------------------|--------------|-----------------------------------------------------------|
| D0     | Verwaarloosbaar, haarscheurtjes                 | < 0,1 mm     | Geen actie                                                 |
| D1     | Zeer lichte schade                              | 0,1–1 mm     | Cosmetisch (schilderwerk/stucwerk)                        |
| D2     | Lichte schade                                   | 1–5 mm       | Repointing, lichte herstelmaatregelen                     |
| D3     | Matige schade                                   | 5–15 mm      | Metselwerkherstel, mogelijk funderingsonderzoek           |
| D4     | Ernstige schade                                 | 15–25 mm     | Herstel fundering vereist                                 |
| D5     | Zeer ernstige schade                            | > 25 mm      | Volledig funderingsherstel, mogelijk herbouw              |

---

### Herstelkosten per Burland-klasse (woning van ca. 200 m³)

| Categorie | Schadebeschrijving         | 2014–2016 min € | 2014–2016 max € | 2019 min € | 2019 max € |
|-----------|-----------------------------|------------------|------------------|------------|------------|
| D1        | Zeer lichte schade          | € 500            | € 1.000          |            |            |
| D2        | Lichte schade               | € 500            | € 2.500          |            |            |
| D3        | Gemiddelde schade           | € 2.000          | € 5.000          |            |            |
| D4        | Ernstige schade             | € 15.000         | € 35.000         |            |            |
| D5        | Zeer ernstige schade        | € 35.000         | € 60.000         | € 42.000   | € 72.000   |

---

### NEN-normen voor scheefstand en vlakheid

Voor metingen zoals lintvoegmetingen en loodmetingen gelden de volgende normen:

- **NEN-EN 1090-2**: Tolerantie voor scheefstand van kolommen: maximaal `h/300`  
  _Voorbeeld_: 10 mm bij een kolom van 3 meter.
- **NEN 2747**: Vloervlakheid.  
  _Klasse 1_: max. 2 mm verschil per meter, _Klasse 7_: max. 12 mm per meter.
- **ROK (Richtlijnen Ontwerp Kunstwerken)**:  
  Aanbevolen blijvende scheefstand: max. 1% van de hoogte.

---

### Samenvattend gebruik in FunderMaps

- **Burland D0–D5**: Wordt toegepast voor het classificeren van zichtbare schade. Cruciaal voor QuickScan-rapportages, herstelkostentools, en communicatie met bewoners.
- **NEN-normen**: Worden gehanteerd bij objectieve metingen zoals lintvoegmetingen, scheefstandmetingen en afweging in hersteladviezen.
- **FunderMaps A–E**: Wordt gebruikt in het voorspellende risicomodel voor heel Nederland, onafhankelijk van of er al schade zichtbaar is.

> **Let op**: Zichtbare schade (bijvoorbeeld klasse D3 of D4) impliceert een verhoogd risico, maar een pand in risicocategorie D hoeft nog geen zichtbare schade te hebben. De systemen vullen elkaar dus aan.





# Artikel: Interpretatie van Fundermaps Data en Roadmap voor Toekomstige Inzichten

## Inleiding
Funderingsproblematiek is een groeiend zorgpunt in Nederland, vooral door variërende grondwaterstanden en bodemdaling. Het begrijpen en interpreteren van data over funderingsrisico's is cruciaal voor banken, verzekeraars en andere belanghebbenden. Dit artikel biedt een overzicht van de interpretatie van de data van Fundermaps en de geplande stappen om verdere inzichten te verschaffen.

## Huidige Data-Interpretatie
De huidige dataset van Fundermaps biedt inzicht in verschillende risico's die funderingen kunnen lopen, zoals droogstand en ontwateringsdiepte. Deze risico's zijn ingedeeld in risicoklassen (A-E) die aangeven hoe groot de kans op schade is.

## Risico- en Schadeclassificatie
1.	Droogstandsrisico: Dit risico verwijst naar de kans dat de fundering schade oploopt door een dalende grondwaterstand. Blootstelling van houten funderingspalen aan lucht kan leiden tot schimmelvorming en paalrot.
2.	Ontwateringsrisico: Dit risico betreft panden met ondiepe funderingen die kwetsbaar zijn voor veranderingen in de ontwateringsdiepte.
De classificatie in de risicocategorieën A-E is gebaseerd op de huidige situatie en de bijbehorende risicofactoren, zoals het type fundering, bodemtype, grondwaterstand, aanwezigheid van bomen en vegetatie, en lokale infrastructuurveranderingen.
Enkele specifieke vragen gesteld over de data-interpretatie:
1.	Tijdskader van Schade: De vraag of een indicatie van het tijdskader voor schade kan worden gegeven, werd gesteld. Fundermaps gaf aan dat voor houten palen een periode van 20-40 jaar is aangegeven voordat de palen niet meer voldoende houtdoorsnede hebben.
2.	Combinatie van Risico’s: De vraag over hoe de totale kans op schade kan worden bepaald door droogstand en ontwateringsrisico te combineren, werd beantwoord met de uitleg dat deze risico’s niet samen voorkomen in classificatie A.


