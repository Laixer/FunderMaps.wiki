# FunderMaps Platform: Twee Applicaties voor Gegevensinvoer en Visualisatie

Het FunderMaps-platform bestaat uit twee hoofdapplicaties: een kaartviewer (Map-app) voor visualisatie en een Asset Management Systeem (AMS-app) voor gegevensinvoer en verwerking. Deze structuur ondersteunt een efficiënte workflow van data-invoer naar gedetailleerde analyses en visualisaties.

## Maps-app: Kaartviewer en Data Visualisatie (2.A)

De **Map-app** ([maps.fundermaps.com](https://maps.fundermaps.com)) is de kaartviewer van FunderMaps. In deze applicatie worden alle ingevoerde data uit het Asset Management Systeem, evenals kaartlagen uit openbare bronnen, weergegeven. De kaartviewer biedt een uitgebreid overzicht van verschillende modelresultaten en maakt gebruik van geavanceerde analyses en machine learning.

### Beschikbare Kaartlagen

De Map-app visualiseert de volgende gegevenslagen:

- **Funderingstype:** Indicatief, afgeleid of vastgesteld funderingstype per pand
- **Herstelde Funderingen:** Data uit het Nationaal Herstel Register
- **Pandzakking:** Gegevens uit InSAR-satellietmetingen
- **Rapportagetype:** Type en status van onderzoeksrapporten
- **Schadeoorzaken:** Analyse van oorzaken zoals optrekkend vocht, negatieve kleef en bacteriële aantasting
- **Risicokaarten:** Analyse van risico’s zoals droogstand, verschilzakking en bio-infectie
- **Herstelkosten:** Schatting van kosten voor herstelmaatregelen op pandniveau
- **QuickScan-gegevens:** Resultaten van inspecties, waaronder lintvoegmetingen en loodmetingen
- **Incidenten:** Meldingen met betrekking tot funderingsproblemen

### Structuur van de Kaartlagen

De volgorde van kaartlagen in de Map-app:

1. Publieke data
2. Funderingstype en status
3. Risicoanalyse
4. QuickScan-resultaten
5. Incidentmeldingen

### Functionaliteiten van de Map-app

- **Automatische verversing:** De kaartviewer ververst automatisch elke 24 uur om de meest recente data weer te geven.
- **Downloadopties:** Gegevens zijn te exporteren als Geopackage en Shapefile voor integratie in eigen GIS-systemen.
- **Gebruiksvriendelijk ontwerp:** De Map-app biedt een intuïtieve interface met toegang tot gedetailleerde risicokaarten en analyse-informatie.

## AMS-app: Asset Management Systeem voor Gegevensinvoer en Verwerking (2.B)

Het **Asset Management Systeem (AMS)** ([app.fundermaps.com](https://app.fundermaps.com)) fungeert als centrale hub voor het registreren en verwerken van gegevens. Het systeem koppelt data aan adressen en biedt een compleet overzicht van funderingsgerelateerde informatie.

### Invoer van Gegevens

De AMS-app ondersteunt het toevoegen van diverse gegevensbronnen:

- **Funderingsrapporten:** Invoer van PDF-rapporten, inclusief bouwkundige opnames en inspectieresultaten (QuickScans)
- **Herstelde funderingen:** Invoer van gegevens uit het Nationaal Herstel Register
- **Ondergrond- en grondwaterdata:** Automatisch gekoppeld aan landelijke datasets, zoals de Basisregistratie Ondergrond
- **Historische data:** Invoer van historische funderingsgegevens en rapportages
- **Samples:** Op pandniveau ingevoerde gegevens worden aangeduid als "samples" en kunnen eenvoudig worden geüpdatet

### Analyse en Validatie

Op basis van de ingevoerde gegevens voert FunderMaps automatisch analyses uit, zoals:

- **Risicobeoordelingen:** Identificatie van faalmechanismen en categorisatie in vijf risicoklassen
- **Herstelkosteninschattingen:** Berekening van kosten voor herstelmaatregelen op basis van gedetailleerde panddata
- **Machine learning-voorspellingen:** Automatische voorspelling van funderingstype wanneer directe data ontbreken

### Voordelen van de AMS-app

- **Gebruiksvriendelijke interface:** Eenvoudig toevoegen en bewerken van data via de webapplicatie
- **Automatische updates:** De ingevoerde gegevens worden dagelijks verwerkt en geïntegreerd in de Map-app
- **Beheer van gebruikersrechten:** Hoofdgebruikers kunnen accounts beheren en rechten toewijzen
- **Automatische koppelngen met openbare bronnen.
- **Volledige controle over data:** Gebruikers hebben toegang tot alle ingevoerde en verwerkte gegevens op adresniveau
---

## Instelbaarheid per organisatie

Binnen het platform kunnen specifieke kaartlagen beschikbaar worden gesteld per organisatie. Hierdoor krijgen gebruikers alleen toegang tot de kaartinformatie waarvoor zij gemachtigd zijn.

Daarnaast vindt afbakening vindt plaats op basis van een zogenoemde **Geofence**: een digitale contour die bepaalt welke geografische gebieden voor een organisatie toegankelijk zijn.
