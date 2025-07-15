# Indicatie van herstelkosten los van risiconiveau

FunderMaps berekent een indicatie van de funderingsherstelkosten, **ongeacht het risiconiveau** dat aan een pand is toegekend. Deze inschatting is bedoeld als praktisch hulpmiddel voor:

- Bewustwording bij woningeigenaren  
- Inzicht voor makelaars en taxateurs in mogelijke waardevermindering  
- Gemeenten bij het herzien van WOZ-waarden  
- Het Fonds voor Duurzaam Funderingsherstel als input voor afwegingen  

De herstelkosten worden getoond in het FunderMaps-platform ([maps.fundermaps.com](https://maps.fundermaps.com)) en meegeleverd via de webservice, **mits er sprake is van een vastgesteld risiconiveau B, C, D of E**. Voor panden met een A-label (laag risico) worden **geen herstelkosten weergegeven**.

> **Let op:** In het funderingsrisicorapport van het NWWI gelden andere voorwaarden. Daar worden herstelkosten alleen opgenomen als het risiconiveau **D of E** is én de **betrouwbaarheid van de analyse is vastgesteld of afgeleid**.

---

## Hoe worden de herstelkosten bepaald?

De berekening is gebaseerd op actuele marktinformatie, verzameld door FunderMaps in samenwerking met het KCAF en de erkenningsregeling. Jaarlijks worden meerdere prijspeilingen uitgevoerd, waarbij minimaal **10 gespecialiseerde funderingsbedrijven** worden betrokken. Elk bedrijf levert minstens vijf recente facturen of offertes aan.

Daarnaast wordt informatie verwerkt van pandeigenaren die hun gegevens vrijwillig beschikbaar stellen. Regionale prijsverschillen worden gecorrigeerd: zo liggen de herstelkosten in de Randstad gemiddeld **20% hoger** dan in andere regio’s.

De exacte eenheidsprijzen (€/m² en vaste bedragen) worden niet gedeeld om marktverstoring te voorkomen.

---

## Uitgangspunten bij de berekening

### Legacy-model voor herstelkosten (<2026)

De indicatie is gebaseerd op het funderingsoppervlak (*gelijk aan het beganegrondoppervlak*), vermenigvuldigd met een gemiddelde m²-prijs. Deze prijs is afhankelijk van het funderingstype en de toegepaste herstelmethode:

- **Houten palen**: herstel op basis van de *tafelmethode*  
- **Ondiepe fundering**: standaard via *injectietechniek*

#### Gemiddelde (locatie-onafhankelijke) richtprijzen:

| Herstelmethode         | Richtprijs per m² (2021) | Richtprijs per m² (2023) |
|------------------------|---------------------------|---------------------------|
| Injectietechniek       | € 350,-                   | € 350,-                   |
| Tafelmethode (palen)   | € 1.800,-                 | € 1.950,-                 |

Tot de nieuwe calculator volledig is geïmplementeerd in FunderMaps, blijft deze eenvoudige berekeningsmethode van kracht:  
**richtprijs per m² × funderingsoppervlak**.

### Model V4 (beta in 2025, release in 2026)

Het nieuwe rekenmodel (V4) is uitgebreider en specifieker opgebouwd uit zowel vaste als variabele componenten:

- Kernherstelkosten per m² (afhankelijk van funderingstype en herstelmethode)  
- Herinbouwkosten (afhankelijk van afwerkingsniveau)  
- Vaste kosten zoals engineering, sonderingen en verhuizing  
- Optionele kosten zoals opslag en tijdelijke huur  
- Schaalvoordeel bij blokherstel  
- Kostenverdeling bij meerdere eigenaren  
- Mogelijkheid tot uitbreiding met kelder

### Kernherstelkosten

De kernherstelkosten worden berekend op basis van het funderingsoppervlak, vermenigvuldigd met een **regioafhankelijke m²-prijs** voor de herstelmethode, afhankelijk van het funderingstype:

- **Houten palen**: herstel via *tafelmethode*  
- **Ondiepe fundering**: standaard via *injectietechniek*, of indien technisch noodzakelijk via de *tafelmethode*

> Andere technieken, zoals *paalkopverlaging*, worden **niet meer meegenomen** vanwege risico’s en vergunningseisen.

**Opmerkingen:**
- De benodigde **paallengte** verschilt per regio. In bijvoorbeeld Rotterdam zijn langere palen nodig dan in Friesland, waar de draagkrachtige zandlaag hoger ligt.  
- Herstel in binnenstedelijke gebieden is doorgaans complexer en duurder dan in landelijke gebieden.  
- In sommige regio’s zijn prijzen significant hoger vanwege lokale marktdynamiek.

### Herinbouwkosten (afhankelijk van afwerkingsniveau)

Voorbeelden van bijkomende kosten:
- Terugplaatsen of vervangen van de keuken: € 3.000 – € 10.000  
- Afwerking van binnenmuren: € 1.500 – € 5.000  

Afwerkingskosten zijn afhankelijk van materiaalkeuze en afwerkniveau. In de calculator zijn verschillende scenario’s opgenomen.

### Vaste kosten

Funderingsherstel is vergunningsplichtig. Dat betekent dat er kosten zijn voor:
- Constructieve berekeningen  
- Technische tekeningen  
- Engineering  
- Grondonderzoek (zoals sonderingen)

### Optionele kosten

Afhankelijk van de gekozen methode kan het nodig zijn om tijdelijk elders te wonen:
- In sommige gevallen kan onder de vloer worden gewerkt zonder te verhuizen  
- Bij ingrijpend herstel (bijv. vloer eruit) is vaak **tijdelijke huisvesting nodig voor ca. 6 maanden**  
- Mogelijke kosten: opslag van inboedel, tijdelijke huur, verplaatsing

### Verdeling van kosten bij meerdere eigenaren

Bij panden met meerdere eigenaren (zoals VvE’s of gestapelde bouw) geldt:
- **Gezamenlijk herstel** is verplicht binnen een constructieve eenheid  
- Herstelkosten worden naar rato verdeeld over de woningeigenaren  
- **Partieel herstel is niet toegestaan** vanwege technische risico’s

### Schaalvoordeel bij blokgewijs herstel

Als meerdere panden gezamenlijk worden aangepakt (bijvoorbeeld een heel blok), geldt gemiddeld **circa 20% kostenbesparing** door:
- Lagere mobilisatiekosten  
- Efficiëntere uitvoering  
- Minder overhead

### Kelderuitbouw (optioneel)

In sommige situaties kan tijdens het funderingsherstel een kelder worden toegevoegd.  
Deze uitbreiding is relatief kostenefficiënt omdat het werk al in uitvoering is.  
- Hogere kosten, maar wel een waardevermeerdering van de woning  
- Keldervergroting kan het woonoppervlak met tientallen vierkante meters uitbreiden  

## Herstelkostencalculator

Sinds 2025 is de online herstelkostencalculator (bèta) beschikbaar via het KCAF:

🔗 [Funderingsherstelcalculator (KCAF)](https://www.kcaf.nl/funderingsherstelcalculator/)

Deze calculator biedt een **betrouwbare inschatting** van funderingsherstelkosten op basis van een beperkt aantal kenmerken. De tool houdt onder andere rekening met:

- Funderingstype  
- Funderingsoppervlak  
- Bouwkundige eenheid  
- Afwerkingsniveau  
- Tijdelijke huisvesting  
- Aantal woningen per pand  
- Blokherstel  

De calculator wordt jaarlijks geactualiseerd op basis van marktdata, projectervaringen en statistische analyse van offertes.

## Toekomstige uitbreiding

Het V4-model is inmiddels geïmplementeerd in de online herstelkostencalculator en zal in 2026 ook volledig beschikbaar zijn binnen FunderMaps.

Zodra dit is gerealiseerd, worden gegevens zoals:
- Funderingstype  
- Bouwkundige eenheid  
- Aantal adressen  
- Herstelfase  

...automatisch meegenomen in de kostenraming binnen het platform en via de webservice.

Tot die tijd blijft het **legacy-model** actief binnen FunderMaps.
