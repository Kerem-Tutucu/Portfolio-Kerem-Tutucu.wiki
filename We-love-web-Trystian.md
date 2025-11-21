Hier is een opgeschoonde, goed lopende versie van jouw tekst — zelfde inhoud, maar duidelijk geordend, grammaticaal verbeterd en geschikt voor een CMD-college issue.

---

### Gastspreker – Decathlon (voor CMD-college)

Onze gastspreker is een oud-CMD-student die momenteel werkt als **Staff Engineer bij Decathlon**. Tijdens het college vertelde hij hoe de opleiding destijds nog “Interactieve Media” heette en hoe zijn carrière zich heeft ontwikkeld richting e-commerce en engineering.

Decathlon is een **internationaal Frans retailbedrijf** dat sportartikelen verkoopt. Het bedrijf is actief in **79 landen**, waaronder Nederland. Hier staat Decathlon bekend om de combinatie van fysieke winkels en een sterke focus op de groei van online verkoop. De afgelopen jaren probeert Decathlon steeds meer de traditionele winkelervaring te verbinden met online kanalen.

In Nederland opent Decathlon een nieuw kantoor in Amsterdam, vooral gericht op **e-commerce, data en het gebruik van AI**. Vanuit dit kantoor wordt gebouwd aan de internationale e-commerce infrastructuur.

De gastspreker gaf inzicht in hoe e-commerce bij Decathlon is georganiseerd. Er bestaan verschillende gespecialiseerde teams die elk werken aan een specifiek onderdeel van de customer journey, zoals:

* **Navigatie Team** – verantwoordelijk voor zoekfunctionaliteit en navigatie, zodat klanten snel de juiste producten vinden.
* **Product Page Team** – beheert en ontwikkelt alle productpagina’s.
* Daarnaast zijn er diverse andere teams die samen de bovenste lagen van de funnel vormgeven.

Deze structuur zorgt ervoor dat elk team zich kan verdiepen in één specifiek domein van de gebruikerservaring, terwijl ze samenwerken aan één wereldwijd e-commerce platform.

---

## The Stack

De frontend-stack van Decathlon bestaat uit **Next.js, TypeScript, React, Node en Java**.
**Next.js** is een React-framework waarmee je full-stack applicaties kunt bouwen. Het combineert client-side functionaliteit met features zoals server-side rendering en API-routes, waardoor het geschikt is voor snelle, schaalbare e-commerce omgevingen.

Decathlon werkt vanuit één grote repository: een centrale codebase waar dagelijks nieuwe updates in landen over de hele wereld worden uitgerold.

---

## Design Systeem

Decathlon gebruikt een uitgebreid design systeem als centrale bron voor alle **design-, code- en merkstandaarden**. Dit systeem heet **Vitamin Play**.

### Wat staat er in het design systeem?

* **Guidelines** voor ontwerp en gebruik
* **Herbruikbare componenten**
* **Foundations** zoals typografie, spacing, kleurgebruik
* **Design tokens** (centraal gedefinieerde waarden voor kleuren, spacing, typografie, etc.)

Designers beheren de foundations in Figma en exporteren deze naar JSON-bestanden. Developers en designers bepalen samen de namen en structuur van deze tokens—waardoor beide disciplines dezelfde “taal” spreken.

### Waarom een design systeem?

Het opzetten van een design systeem is een grote investering, maar het levert veel voordelen op:

* Consistentie in de user experience over alle kanalen
* Minder risico dat teams eigen varianten gaan bouwen
* Veel hogere efficiëntie doordat componenten herbruikbaar zijn
* Schaalbaarheid: één update in het design systeem wordt automatisch doorgevoerd naar alle kanalen
* Betere samenwerking tussen design en development
* Hogere kwaliteit van implementaties
* Belangrijke bijdrage aan accessibility

De code van het design systeem staat op GitHub onder de naam **Vitamin Play Web**.
Het systeem ondersteunt o.a. **React, Svelte en Vue**.

