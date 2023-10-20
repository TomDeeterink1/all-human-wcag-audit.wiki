## Site die getest is
https://ewdr.com/

## Lighthouse test
<img width="627" alt="Schermafbeelding 2023-10-20 om 11 09 39" src="https://github.com/TomDeeterink1/all-human-wcag-audit/assets/144009665/1a653bbf-d043-4554-993c-65ff193d72b1">

De test heeft een uiteindelijke score van 87% gehaald. Dit is in de meeste gevallen zeker niet genoeg voor de meeste gebruikers.
* Sommige elementen hebben niet de juiste naam, waardoor deze niet opgenomen worden door bijvoorbeeld screenreaders
  **Oplossing:** Zorg ervoor dat een <div> altijd afgesloten wordt met een </div>, dit geld voor alle elementen.
* Heading elementen staan niet in chronologische volgorde, dit is meestal geen groot probleem. Maar kan zeker verbeterd worden.
   **Oplossing:** Zorg ervoor dat je H1, H2, H3 ,H4 zoveel mogelijk in chronologische volgorde staan. dus niet: H4,h2,h3,h1.
* Links hebben in sommige gevallen geen ALT text bij zich, hierdoor kunnen screenreaders niet goed uitleggen waar de link heengaat.
    **Oplossing:** Zorg ervoor dat je <a> elementen altijd een ALT text hebben.
## Handmatige test
### Keyboard test
Site scoort erg slecht op het onderdeel van keyboard tests, vooral de links werken wel. Maar de rest van de site is eigenlijk bijna niet bereikbaar met een keyboard. Wel zijn de buttons met ::focus ge-highlight, dit is een pluspunt.
### screenreader test
De site scoort goed in de screenreader test. Natuurlijk zijn er enkele verbeteringen, zoals het goed benoemen van alt texten. Maar over het algemeen scoort de website goed. De site is goed door te klikken en "tabben" met een screenreader.
### interactive elements test
De meeste interactieve elementen op deze site zijn minder goed geoptimaliseerd voor screenreaders, deze werken tevens ook minder goed met de tab functie. Wel zijn de buttons en carousel buttons zeer duidelijk uitgebeeld. Waardoor mensen met een lichte beperking dit ook makkelijk begrijpen.

### headings and landmarks
Headings zijn goed gebruikt, soms in de volgorde iets minder. Maar dit moet geen groot probleem vormen voor screenreaders etc. Voorderest zijn de gebruikte elementen (nav, div etc) goed en logisch gebruikt.