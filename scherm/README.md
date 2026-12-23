# Scherm

Het thema van de VIC-huisstijl voor applicaties op een groot aanraakscherm in een ruimte, zoals de
Conceptbuilder en later de Sessionrecorder. Het bestand is `scherm.css`.

## Wat het doet

- **Achtergrond en vlakken:** wit, met de kolommen in de lichtste tint groen (`--vic-green-pale`) en het tweede vlak
  in zachtgroen (`--vic-green-soft`). Kaarten en documenten zijn wit met een dunne lijn. Tussen de balk en de kolommen
  zit dezelfde ruimte als tussen de kolommen, zodat geen ronde hoek wordt afgesneden. Tim koos op 23 december 2026
  voor wit, ook op het grote scherm: "een veel, veel rustiger beeld". Het donkere thema vervalt.
- **Vier niveaus van tekst:** 1 wat je ziet als je even kijkt (groot, blauw), 2 waar je bent (koppen), 3 wat je leest,
  4 wat erbij hoort (klein, grijs). De maten staan als `--n1` tot en met `--n4`.
- **Eén afronding** (`--r`) voor alles binnen een vlak.
- **Knop tegenover veld:** een knop is een gevuld vlak met een lichte schaduw, een invulveld is wit met een
  binnenschaduw en het icoon rechts erin.
- **Kolommen die in- en uitklappen:** een dichte kolom is een strook met de naam staand en een getal in de hoek.
- **De stem:** een blauw blok met de naam en een smalle lijn die luistert, spreekt of wacht.
- **Iconen:** Heroicons, 24 outline, uit `assets/icons/heroicons`.

## Gebruik

Laad `tokens/colors.css` en `tokens/fonts.css`, dan de eigen stijl van de applicatie, en `scherm/scherm.css` als
laatste. Wat maar voor één applicatie geldt, zet de applicatie in een eigen bestand erna.

Alle maten zijn pixels van een vlak van 2560 bij 1440 dat als geheel naar het scherm schaalt. Ontworpen voor een
scherm van 1,90 meter breed op een meter afstand.

De klassen waar het thema op werkt staan onderaan `scherm.css`. Verander ze niet in een applicatie zonder het
thema mee te nemen.

## Het logo

In de balk staat alleen het beeldmerk, de gewone versie voor een lichte ondergrond: `assets/logo/VIC_Beeldmerk.svg` (of de png)
(sinds 23 december 2026, toen het thema wit werd). De versie voor donker wordt in dit thema niet meer gebruikt.
