De CSV-bestanden zijn bedoeld om grote hoeveelheden panden in FunderMaps te laden, zodat de webservice deze lijst kan aanvullen. Volg onderstaande richtlijnen om ervoor te zorgen dat de gegevens correct worden geïmporteerd en verwerkt.

- **Strings trimmen:** Alle strings moeten worden getrimd om spaties te verwijderen. TRIM is niet voldoende. Alle spaties moeten worden verwijderd, met uitzondering van opmerkingen en straatnamen. Een postcode moet bijvoorbeeld als 1234AB worden ingevoerd.
- **Gehele getallen trimmen:** Alle gehele getallen moeten worden getrimd om spaties te verwijderen. TRIM is hiervoor voldoende.
- **Huisnummers en toevoegingen:** Huisnummers en hun toevoeging moeten in kleine letters worden ingevoerd. Voorbeeld: 106a.
- **BAG-id's als strings:** BAG-id's zijn geen gehele getallen, maar strings.
- **Lengte van BAG-id's:** Elke BAG-id moet 16 tekens lang zijn. Als een BAG-id 15 tekens heeft, ontbreekt er een voorloopnul.
- **Prefixes voor BAG-id's:** 
  - Voorzie BAG pand-id van de prefix `NL.IMBAG.PAND.` 
  - Voorzie BAG nummeraanduiding-id van de prefix `NL.IMBAG.NUMMERAANDUIDING.`

Door deze richtlijnen te volgen, zorgt u ervoor dat de gegevens consistent en correct zijn voor verdere verwerking door de FunderMaps webservice.
## Inhoud

Deze pagina bevat momenteel beperkte inhoud.
