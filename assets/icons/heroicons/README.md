# Heroicons

De iconenset van het VIC-platform. Versie 2.2.0 van [Heroicons](https://heroicons.com),
gemaakt door Tailwind Labs, onder de MIT-licentie (zie `LICENSE` in deze map).
De bestanden zijn ongewijzigd overgenomen uit het npm-pakket `heroicons@2.2.0`.

## Welke set waarvoor

| Map | Formaat | Gebruik |
|---|---|---|
| `24/outline/` | 24 px, lijn van 1,5 | standaard: iconen in knoppen, koppen en lijsten |
| `24/solid/` | 24 px, gevuld | een gekozen of actieve toestand van hetzelfde icoon |
| `20/solid/` | 20 px, gevuld | kleine iconen naast tekst, in compacte rijen |
| `16/solid/` | 16 px, gevuld | heel klein: in labels en tellers |

Alle iconen gebruiken `currentColor`, dus ze krijgen de tekstkleur van waar ze in staan.

## Gebruik

Als bestand:

```html
<img src="assets/icons/heroicons/24/outline/microphone.svg" alt="" width="24" height="24">
```

Of de SVG-code rechtstreeks in de pagina plakken, zodat `currentColor` werkt.
Een icoon dat alleen versiert krijgt `alt=""` of `aria-hidden="true"`; een knop met
alleen een icoon krijgt een `aria-label` met wat de knop doet.

De namen zijn Engels en volgen Heroicons, bijvoorbeeld `microphone`, `paper-airplane`,
`x-mark`, `chevron-up`, `inbox`, `chat-bubble-left-right`.
