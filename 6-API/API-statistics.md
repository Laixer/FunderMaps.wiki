# REST API endpoints
De volgende API endpoints kunnen bevraagd worden na authenticatie. In alle calls moet de eerdergenoemde JWT token meegegeven worden.

* Product 'statistics': `https://ws.fundermaps.com/api/v3/product/statistics/{id}`

De {id} parameter in een endpoint wordt gebruikt voor het aavragen van een object. De volgende waarde worden geaccepteerd als object:
* BAG pand 1.0 (Voorbeeld: `0505100000043060`)
* BAG pand 2.0 (Voorbeeld: `NL.IMBAG.PAND.0344100000090032`)
* BAG nummeraanduiding 1.0 (Voorbeeld: `0758200000100363`)
* BAG nummeraanduiding 2.0 (Voorbeeld: `NL.IMBAG.NUMMERAANDUIDING.0758200000100520`)

Voor het product 'statistiek' kan enkel een buurtcode worden opgevraagd via `{id}`. Deze buurtcode (`neighborhoodId`) wordt terug geleverd via het product 'analyse'.

# Staging
Voor het testen van de webservice is een staging omgeving ingericht. Deze omgeving verschilt alleen op domein. Aanvragen verlopen exact hetzelfde op de staging omgeving als op de productie omgeving, inclusief dezelfde authenticatiegegevens en product data. Dezelfde API key zal dus werken op zowel de staging omgeving als op de productie omgeving.
* Product 'statestiek': `https://ws-staging.fundermaps.com/api/v3/product/statistics/{id}`

Na het gebruik van de staging omgeving kan naadloos en zonder extra gegevens gebruik worden gemaakt van de productie omgeving.

# Catalogus
## Attributen en vertalingen
Download hier de tabel: 
[taxanomie_03072025.xlsx](https://github.com/user-attachments/files/21035307/taxanomie_03072025.xlsx)


## Toelichting catalogus

### Statistiek per Wijk
Naast uitgangspunten voor het pand en de risicoschattingen op pandniveau, wordt ook de statistiek op wijkniveau meegegeven. Op deze wijze kan het afgegeven risico in de context van de wijk worden geplaatst. Indien er op wijkniveau niet voldoende gegevens bekend zijn, wordt de statistiek bepaald op gemeentelijk niveau.
