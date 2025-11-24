# Animatie met `sibling-index()` + Reduced Motion Support

In deze sectie wordt uitgelegd hoe de animatie op de lijst-items (`<li>`) is opgebouwd met behulp van **CSS `sibling-index()`** en hoe **`prefers-reduced-motion`** is toegepast voor toegankelijkheid.

---

## Animatie met `sibling-index()`

Voor de lijstanimatie wordt gebruikgemaakt van de CSS-functie `sibling-index()`.
Met hulp van MDN-documentatie is deze functie toegepast om automatisch een animatievertraging toe te kennen op basis van de positie van het element in de lijst. Hierdoor kan een reeks elementen eenvoudig en elegant na elkaar verschijnen zonder extra classes of JavaScript.

### Voorbeeldcode

```css
/* Animatie */
--delay: 0s;

@supports (animation-delay: calc(sibling-index() * 0.1s)) {
  --delay: calc(sibling-index() * 0.1s);
}

animation: slideIn 0.4s var(--delay) ease-out both;
```

### Wat dit doet

* Elk `<li>`-element krijgt zijn eigen `--delay` op basis van zijn index in de lijst.
* De items verschijnen daardoor **stapsgewijs** na elkaar.
* Wanneer `sibling-index()` niet wordt ondersteund, blijft de vertraging `0s`, waardoor de functionaliteit behouden blijft.

---

## Toegankelijkheid: Reduced Motion

Er is ondersteuning toegevoegd voor **`prefers-reduced-motion`**, zodat gebruikers die animaties hebben uitgeschakeld of verminderd een rustigere en toegankelijkere ervaring krijgen.

### Code

```css
@media (prefers-reduced-motion: reduce) {
  .survey-list li {
    animation: none;
    transform: none;
    opacity: 1;
  }
}
```

### Uitleg

* Alle animaties binnen de lijst worden volledig uitgeschakeld.
* `transform` en `opacity` worden direct op de eindtoestand gezet, zodat alle elementen onmiddellijk zichtbaar zijn.
* Dit verbetert de toegankelijkheid voor gebruikers die gevoelig zijn voor beweging of animatie.

---

## Samenvatting

* Met **`sibling-index()`** wordt automatisch een animatievertraging per lijstitem toegepast.
* De animatie zorgt voor een vloeiend ‘slide-in’ effect.
* Via **`prefers-re

https://github.com/user-attachments/assets/2c020d59-c9d9-4438-8127-ab03c483a0af

duced-motion`** worden animaties uitgeschakeld wanneer de gebruiker dit aangeeft.
* Deze combinatie maakt de component zowel visueel aantrekkelijk als toegankelijk.



