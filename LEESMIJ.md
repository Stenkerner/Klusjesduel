# Klusjesduel

Huishoud-app met puntensysteem voor Sten (blauw) en Mats (groen). Werkt offline op je telefoon. Synchroniseren gaat met de Sync-knop.

De app staat online op **https://stenkerner.github.io/Klusjesduel/**

## Wat zit erin

- **Vandaag**: taken waarvan de deadline is bereikt.
  - Tik op S of M om af te vinken: de taak wordt doorgestreept en half doorzichtig, en die persoon krijgt de punten. Tik nog een keer om het afvinken ongedaan te maken.
  - Zijn beide vakjes aangevinkt, dan hebben jullie de taak samen gedaan en krijgen jullie allebei de punten.
  - Was een taak deze keer echt niet nodig? Tik op **niet nodig**. Hij is dan klaar tot de volgende deadline, zonder punten en zonder rode kleur. Met **Terug** maak je dat ongedaan.
- **Eenmalige klussen**: klussen die maar één keer hoeven. Ze hebben geen deadline en geen kleur. Ze blijven staan tot iemand ze doet en zijn daarna weg.
- **Kan al eerder** (uitklapblok): taken waarbij dat aan staat, mag je 1 dag, 2 dagen of 1 week voor de deadline al doen, voor 50% van de punten.
- **Als het nodig is** (uitklapblok): taken zonder deadline, zoals boodschappen en de was. Ze staan altijd klaar en geven punten elke keer dat je ze doet, maximaal één keer per dag per persoon. Je ziet erbij wie het de laatste keer deed.
- **Scores**: de stand per maand, per jaar (met maandwinnaars) en sinds het begin. Plus wie wat deed, de laatste klusjes en weetjes.
- **Prijzen**:
  - Een prijzenkast: de winnaar van elke maand krijgt een medaille, de jaarwinnaar een beker.
  - Het jaaroverzicht: gaat elk jaar open op 31 december.
  - 18 badges per persoon.
- **Taken**: alle taken, gegroepeerd per soort (vast ritme, als het nodig is, eenmalig). Hier kun je taken toevoegen, wijzigen of verwijderen: icoon, naam, soort, punten, hoe vaak, of hij eerder mag en de eerste deadline.
- **Sync**: gegevens delen en importeren. Bij importeren wordt alles samengevoegd. Als jullie dezelfde taak allebei op je eigen telefoon afvinken, telt die toch maar één keer.

## Onze takenlijst

De takenlijst die Sten en Mats samen hebben gemaakt (41 taken) zit in de app.

1. Tik op **één** telefoon op **Start met onze taken**.
2. Stuur de gegevens daarna via **Sync** naar de andere telefoon.

Doe dit niet op allebei de telefoons apart. De eerste deadlines worden gerekend vanaf de dag dat je op de knop drukt, en ze worden over de komende weken verspreid, zodat niet alles op dag één tegelijk moet. Balkons opruimen komt pas in het voorjaar.

De lijst staat in `index.html` bij `STARTER`. Wil je later iets veranderen, doe dat dan gewoon in de app onder **Taken**.

## Deadlines en kleuren

Een taak met een vast ritme komt terug volgens dat ritme, gerekend vanaf de eerste deadline. Dat gaat van "elke dag" tot "elk half jaar". Op de dag van de deadline komt de taak op het Vandaag-scherm. Hij blijft staan tot iemand hem afvinkt en verkleurt naarmate hij langer blijft liggen:

| Hoe lang over tijd | Kleur |
|---|---|
| Dag van de deadline en de dag erna | Oranje |
| 2 tot en met 7 dagen te laat | Rood |
| Meer dan een week te laat | Donkerrood |

Na het afvinken verdwijnt de taak tot de volgende deadline in het ritme. Een gemiste ronde levert geen extra werk op: je doet de taak één keer en krijgt één keer de punten. Door het vaste ritme rekenen beide telefoons precies hetzelfde. Daardoor gaat synchroniseren altijd goed.

De grenzen van de kleuren staan in `index.html` bij `ORANGE_TOT` en `ROOD_TOT`.

## App op je telefoon zetten (gratis, via GitHub Pages)

1. Maak een gratis account op github.com.
2. Klik op **New repository**, noem hem `klusjesduel`, kies **Public** en klik op **Create repository**.
3. Klik op **uploading an existing file** en sleep alles uit deze map erin: `index.html`, `manifest.webmanifest`, `sw.js` en de map `icons`. Klik op **Commit changes**.
4. Ga naar **Settings > Pages**. Kies bij "Branch" voor `main` en `/ (root)` en klik op **Save**. Na een minuutje staat de app op `https://JOUWNAAM.github.io/klusjesduel/`.
5. Open die link op je telefoon:
   - iPhone: open hem in Safari, tik op Deel en kies **Zet op beginscherm**.
   - Android: open hem in Chrome en tik bovenaan in de app op de gele knop **Zet Klusjesduel op je startscherm**. Zie je die knop niet, tik dan op het menu (drie puntjes) en kies **App installeren** of **Toevoegen aan startscherm**. Dit werkt niet in een incognitotabblad, en ook niet als de link binnen een andere app opent (kies dan eerst **Openen in Chrome**).
6. Open de app één keer met internet. Daarna werkt hij ook offline.

Let op: de code van de app is openbaar op GitHub, maar jullie gegevens (taken, scores) staan alleen op jullie eigen telefoons.

## Belangrijk om te weten

- Alle gegevens staan alleen op de telefoon zelf. Verwijder je de app of wis je je browsergegevens, dan zijn ze weg. Gebruik **Deel mijn gegevens** dus af en toe als back-up.
- Maak nieuwe taken op één telefoon en synchroniseer daarna. Maken jullie allebei dezelfde taak los van elkaar, dan staat hij er na het synchroniseren twee keer in.
- Vink een taak het liefst op dezelfde dag op beide telefoons af. Wacht je daar langer dan één ronde mee, dan kan een klusje dubbel tellen. Voor taken zonder deadline (boodschappen, de was) is één ronde één dag. Vink die dus echt op dezelfde dag af, of vink ze op één telefoon af en synchroniseer.
- Een nieuwe versie van de app? Upload de nieuwe bestanden naar GitHub. De app werkt zichzelf bij zodra je hem opent met internet.
