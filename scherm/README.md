# Scherm

Het thema van de VIC-huisstijl voor applicaties op een groot aanraakscherm in een ruimte, zoals de
Conceptbuilder en later de Sessionrecorder. Het bestand is `scherm.css`.

## Wat het doet

- **Achtergrond en vlakken:** heel donker grijs, met de kolommen als lichte vlakken erop. Wit is alleen voor inhoud
  die je leest: een kaart, een bericht, een document.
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

In de balk staat alleen het beeldmerk, in de versie voor donker: `assets/logo/VIC_Beeldmerk-op-donker.svg`.
De V en de punt houden hun eigen groen en rood, het blauwe "ic" is wit. Het handboek schrijft op donker een
helemaal wit logo voor (`VIC_Beeldmerk-wit.svg`); Tim koos op 15 december 2026 bewust voor deze versie, omdat het
scherm zwart is en geen donkerblauw, en het witte logo daarop vlak oogt.
