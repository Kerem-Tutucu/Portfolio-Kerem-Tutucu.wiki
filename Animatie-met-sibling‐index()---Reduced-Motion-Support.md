# Animatie met `sibling-index()` + Reduced Motion Support

In deze sectie wordt uitgelegd hoe de animatie op de lijst‐items (`<li>`) is opgebouwd met behulp van **CSS sibling-index** en hoe **prefers-reduced-motion** is toegepast voor toegankelijkheid.

---

## Animatie met `sibling-index()`

Voor de lijstanimatie wordt gebruikgemaakt van de CSS-functie [`[sibling-index()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/sibling-index)`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/sibling-index).
Deze functie geeft de positie van een element binnen zijn siblings terug, waardoor je eenvoudig **geïndexeerde animatievertragingen** kunt creëren zonder extra classes of JavaScript.

### Voorbeeldcode

```css
li {
  --delay: 0s;

  /* Check of sibling-index wordt ondersteund */
  @supports (animation-delay: calc(sibling-index() * 0.1s)) {
    --delay: calc(sibling-index() * 0.1s);
  }

  background: #eef6ff;
  width: 100%;
  padding: 1.25rem 1rem;
  border-radius: 12px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);

  /* Toegepaste animatie */
  animation: slideIn 0.8s var(--delay) ease-out both;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateX(-100px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}
```

### Wat dit doet

* Elk `<li>`-element krijgt zijn eigen `--delay` op basis van zijn index in de lijst.
* Daardoor verschijnen de items **stapsgewijs** na elkaar.
* Als de browser `sibling-index()` niet ondersteunt, wordt een standaardvertraging van `0s` gebruikt zodat alles nog steeds werkt.

---

## Toegankelijkheid: Reduced Motion

Op advies is ook ondersteuning voor **`prefers-reduced-motion`** toegevoegd.
Gebruikers die in hun systeeminstellingen animaties hebben uitgeschakeld of verminderd, krijgen nu een rustiger weergave zonder beweging.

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

* Alle animaties van de lijst worden volledig uitgeschakeld.
* `transform` en `opacity` worden naar de eindsituatie gezet zodat alles direct zichtbaar is.
* Dit zorgt voor een **toegankelijke en gebruiksvriendelijke ervaring** voor gebruikers die gevoelig zijn voor bewegende elementen.

---

## Samenvatting

* **`sibling-index()`** maakt het eenvoudig om animaties automatisch te vertragen per lijstitem.
* De animatie zorgt voor een vloeiend *slide-in* effect.
* Met **`prefers-reduced-motion`** worden animaties netjes uitgeschakeld wanneer de gebruiker dat wenst.
* Dit maakt de component zowel visueel aantrekkelijk als toegankelijk.

