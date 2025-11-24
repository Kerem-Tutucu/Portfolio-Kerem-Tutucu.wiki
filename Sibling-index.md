ik wou graag animatie toevoegen op de tabellen. Hierbij vroeg ik hulp bij de beste docent qua animatie Syd. Zij zei tegen ken je sibling-index en ik zei van niet ze gaf me de bron. Ze heeft me geholpen animaties toe te voegen.

https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/sibling-index

  li {
        --delay: 0s;
        @supports (animation-delay: calc(sibling-index() * 0.1s)) {
            --delay: calc(sibling-index() * 0.1s);
        }

      background: #eef6ff;
      width: 100%;
      padding: 1.25rem 1rem;
      border-radius: 12px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.04);
      animation: slideIn 0.8s var(--delay) ease-out both;

@keyframes slideIn {
    from {
        opacity: 0;
        transform: translateX(-100px);
    }
    to {
        opacity: 1;
        transform: translate(0);
    }
}

Ook heb ik een reduced motion toegvoegd advieseerde dyland

dat heb ik gedaan met 

  @media (prefers-reduced-motion: reduce) {
    .survey-list li {
      animation: none;
      transform: none;
      opacity: 1;
    }
  }
}
