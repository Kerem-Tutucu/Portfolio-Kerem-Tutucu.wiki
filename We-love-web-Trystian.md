# Gastcollege – Decathlon

### Introductie

Onze gastspreker is een oud-CMD-student die inmiddels werkt als **Staff Engineer bij Decathlon**. Tijdens het college vertelde hij over zijn loopbaan in e-commerce engineering en het feit dat de opleiding destijds nog “Interactieve Media” heette.

![WhatsApp Image 2025-11-21 at 13 37 48\_876d4111](https://github.com/user-attachments/assets/e72dce94-8bf3-4d64-815e-4df8f6b5d466)

---

## Over Decathlon

Decathlon is een **internationaal Frans retailbedrijf** gespecialiseerd in sportartikelen. Het bedrijf is actief in **79 landen**, waaronder Nederland. In Nederland staat Decathlon bekend om de combinatie van grote fysieke winkels en een sterk groeiende online omgeving.

De afgelopen jaren richt Decathlon zich op het verbinden van fysieke winkels met digitale platformen. Online vormt daarbij een steeds belangrijker onderdeel van de totale klantreis.

![WhatsApp Image 2025-11-21 at 13 37 48\_6f938bb2](https://github.com/user-attachments/assets/cd6f61e0-a2ca-4025-9dd1-043b50db175a)

Decathlon opent daarnaast een nieuw kantoor in Amsterdam. Dit kantoor focust op:

* **E-commerce**
* **Data**
* **AI-toepassingen**
* De internationale digitale infrastructuur van Decathlon

![WhatsApp Image 2025-11-21 at 13 37 48\_57e465fb](https://github.com/user-attachments/assets/17f2f68a-ffe2-49c4-be7e-06ac9fb9f06c)
![WhatsApp Image 2025-11-21 at 13 37 48\_3a404773](https://github.com/user-attachments/assets/11f70b99-248e-4e0a-9e56-b7c3f53e9c16)

---

## Organisatie van E-commerce

Binnen Decathlon zijn er verschillende gespecialiseerde teams die elk verantwoordelijk zijn voor een specifiek onderdeel van de online klantreis. Enkele voorbeelden:

* **Navigatie Team**
  Werkt aan zoekfunctionaliteit en navigatiestructuren om klanten sneller bij het juiste product te brengen.

* **Product Page Team**
  Beheert en ontwikkelt de volledige productpagina’s.

* **Overige funnelteams**
  Meerdere teams werken samen aan de bovenste lagen van de funnel, zoals inspiratie, categorie-ervaring en landingspagina’s.

Deze modulaire organisatie zorgt ervoor dat elk team diep kan focussen op één domein, terwijl ze samen een wereldwijd e-commerce platform onderhouden.

---

# The Stack

De frontend-stack van Decathlon bestaat uit:

* **Next.js**
* **TypeScript**
* **React**
* **Node**
* **Java**

**Next.js** is een React-framework voor het bouwen van full-stack webapplicaties. Het combineert client-side functionaliteit met:

* Server-side rendering
* Statische generatie
* API-routes

Hierdoor is het zeer geschikt voor grote, schaalbare e-commerce platformen.

Decathlon werkt vanuit één grote **monorepository** waarin dagelijks wereldwijd updates worden uitgerold.

---

# Design Systeem – *Vitamin Play*

Decathlon gebruikt een uitgebreid design systeem als centrale bron voor:

* designrichtlijnen
* code-standaarden
* merkidentiteit
* componentbibliotheken

Dit design systeem heet **Vitamin Play**.

![WhatsApp Image 2025-11-21 at 13 37 48\_4f0a90bd](https://github.com/user-attachments/assets/17e2a842-77df-49cf-8f34-49ad8870205e)

## Inhoud van het Design Systeem

Het design systeem bevat:

* **Guidelines**
* **Herbruikbare componenten**
* **Foundations** (typografie, spacing, kleur, iconografie)
* **Design tokens** (centrale waardes voor styling in JSON-formaat)

De foundations worden door designers in Figma beheerd en automatisch geëxporteerd naar JSON. Developers en designers delen dezelfde naamconventies en werken vanuit dezelfde bron van waarheid.

---

## Waarom een Design Systeem?

Hoewel een design systeem opzetten een grote investering is, levert het veel voordelen op:

* Consistente user experience over alle kanalen
* Minder risico op “eigen varianten” door teams
* Hogere efficiëntie door hergebruik van componenten
* Extreem schaalbaar — updates worden centraal doorgezet
* Betere samenwerking tussen design en engineering
* Hogere kwaliteit van implementaties
* Verbeterde toegankelijkheid (accessibility)

![WhatsApp Image 2025-11-21 at 13 37 48\_fb7ace6a](https://github.com/user-attachments/assets/379d2bd5-508d-4b5d-a340-cdcea80fef24)
![WhatsApp Image 2025-11-21 at 13 37 48\_c2302345](https://github.com/user-attachments/assets/576b0882-5a0b-4399-9e9b-fef39869518a)

De code van het systeem staat op GitHub onder **Vitamin Play Web** en ondersteunt:

* **React**
* **Svelte**
* **Vue**

---

# Componenten binnen een Design Systeem

Een goed design systeem begint bij **low-level componenten**, omdat dit de bouwstenen zijn voor alle grotere UI-elementen.

### Voorbeelden van low-level componenten:

* Button
* Toggle / Switch
* Dropdown
* Popover

Vanaf deze basis kunnen complexere componenten worden opgebouwd.

---

## Richtlijnen voor het bouwen van componenten

Componenten moeten voldoen aan de volgende principes:

* **Composable** – flexibel combineerbaar
* **Uitbreidbare properties** – varianten, states, configuratie
* **Accessible** – toetsenbordvriendelijk, semantisch, correcte ARIA
* **Themeable** – ondersteunt light/dark mode
* **Consistent** – zelfde gedrag in alle contexten
* **Stabiel** – API-breekpunten worden voorkomen
* **Uitstekende documentatie** – voorbeelden, richtlijnen, code snippets


