# REST API endpoints
De volgende API endpoints kunnen bevraagd worden na authenticatie. In alle calls moet de eerdergenoemde JWT token meegegeven worden.

* Product 'statistiek': `https://ws.fundermaps.com/api/v3/product/statistics/{id}`

De {id} parameter in een endpoint wordt gebruikt voor het aavragen van een object. De volgende waarde worden geaccepteerd als object:
* BAG pand 1.0 (Voorbeeld: `0505100000043060`)
* BAG pand 2.0 (Voorbeeld: `NL.IMBAG.PAND.0344100000090032`)
* BAG nummeraanduiding 1.0 (Voorbeeld: `0758200000100363`)
* BAG nummeraanduiding 2.0 (Voorbeeld: `NL.IMBAG.NUMMERAANDUIDING.0758200000100520`)

Voor het product 'statestiek' kan enkel een buurtcode worden opgevraagd via `{id}`. Deze buurtcode (`neighborhoodId`) wordt terug geleverd via het product 'analyse'.