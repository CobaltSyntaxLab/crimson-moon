# Projektlogg – Crimson Moon

Kurs: DT200G – Grafisk teknik för webb
Projektstart: 2026-12-15
Kamratgranskning: 2027-01-10
Slutinlämning: 2027-01-17

## Arbetslogg

| Datum | Arbetsmoment | Tid (min) |
|---|---|---|
| 2026-12-15 | Genomgång av projektuppgift | |
| 2026-12-15 | Val av projektidé | |
| 2026-12-17 | Inventering av bild- och videomaterial | |
| 2026-12-17 | Export av produktinformation från Etsy | |
| 2026-12-17 | Automatiserad nedladdning av 103 produktbilder | |
| 2026-12-17 | Insamling av ytterligare 36 produktbilder | |
| 2026-12-18 | Val av företagsnamn, slogan och språk | |
| 2026-12-18 | Skapade GitHub-repository och branches | |
| 2026-12-18 | Klonade repository och förberedde utvecklingsmiljön | |
| 2026-12-20 | Anpassade rapportmallen och skrev introduktionskapitlet | |
| 2026-12-20 | Fastställde projektets avgränsningar och mål | |
| 2026-12-20 | Fastställde målgrupp, produkturval och sidstruktur | |
| 2026-12-26 | Urval av produktbilder till mockups | |
| 2026-12-26 | Anpassning och redigering i photoshop av hero-bild till liggande format | |
| 2026-12-26 | Framtagning av två mockups för desktop | |
| 2026-12-26 | Framtagning av två mockups för mobil | |
| 2026-12-26 | Export av mockups till projektmappen | |
| 2026-12-28 | Skapade webbplatsens filstruktur | |
| 2026-12-28 | Byggde startsidans HTML-struktur | |
| 2026-12-28 | Utformade startsidan med CSS | |
| 2026-12-28 | Anpassade layouten för mobil | |
| 2026-12-28 | Kontrollerade layout och marginaler i webbläsaren | |
| 2026-12-28 | Valde ut fotografier till resterande produkter | |
| 2026-12-28 | Byggde produktkatalogen med sex produkter | |
| 2026-12-28 | Återanvände och kompletterade befintlig CSS | |
| 2026-12-28 | Testade produktkatalogens layout och navigation | |
| 2026-12-28 | Byggde produktsidan för Fluffy Soft Bordeaux | |
| 2026-12-28 | Utformade responsiv produktlayout med CSS Grid | |
| 2026-12-28 | Förberedde avsnitt för produktvideo | |
| 2026-12-28 | Testade produktsidans layout och navigation | |
| 2026-12-28 | Skapade resterande fem produktsidor med PowerShell | |
| 2026-12-28 | Anpassade produktbeskrivningar och produktegenskaper | |
| 2026-12-28 | Testade produktsidor och navigation | |
| 2026-12-28 | Byggde och mobilanpassade About Us | |
| 2026-12-28 | Anpassade företagets historia utifrån tidigare Etsy-verksamhet | |
| 2026-12-28 | Kontrollerade webbplatsens navigation | |


### Visuell design

- Fastställde en färgpalett med sex färger.
- Kontrollerade kontrastförhållanden för olika kombinationer av text- och bakgrundsfärger enligt WCAG 2.2.
- Jämförde fyra olika typografiska alternativ och valde en kombination av Cinzel, Cormorant Garamond och Lato.
- Jämförde två olika placeringar av logotypens symbol och valde den centrerade varianten.
- Skapade en egen månskära i Figma med två ellipser och boolesk subtraktion.
- Experimenterade med stjärnornas storlek, antal uddar och placering.
- Justerade sloganens textstorlek från 28 till 34 px.
- Justerade stjärnornas placering för att minska associationen till nationsflaggor.
- Skapade en favicon baserad på logotypens månskära och två stjärnor.
- Testade faviconens utseende i 64, 32 och 16 px.
- Exporterade logotypen i SVG-format och faviconen i både SVG- och PNG-format.
- Skapade en separat mapp för varumärkets grafiska material.

### Användning av AI

ChatGPT användes som stöd vid framtagning av färgpalett, kontrastberäkningar, typografiska kombinationer och jämförande layoutskisser i Figma samt för teknisk vägledning och återkoppling. Den slutliga logotypen och faviconen skapade jag själv i Figma.
## Tekniska beslut

- All kod utvecklas från grunden.
- Webbplatsen byggs med HTML, CSS och JavaScript.
- Versionshantering sker med Git och GitHub.
- Utvecklingen sker i dev och färdig kod mergas till main.
- Befintligt egenproducerat bild- och videomaterial används.

### Mockups

- Tog fram fyra detaljerade mockups i Figma.
- Anpassade layouten för desktop och mobil.
- Valde att hoppa över wireframes på grund av tidsbegränsningen.
- Byggde upp mockupsen i Figma utifrån mina tidigare designval, egna fotografier och egenproducerade logotyp.
- Exporterade mockupsen i PNG-format.

## Avvikelser från mockups

## Fastställda projektbeslut

### Varumärke
- Företagsnamn: Crimson Moon
- Slogan: Magic in every stitch
- Språk: Engelska
- Stil: Mystisk, exklusiv och mörkt romantisk

### Målgrupp
- Primär: Kvinnor i åldern 18–65 år som uppskattar handgjorda håraccessoarer, kvalitet och individuella uttryck.
- Sekundär: Presentköpare och personer som föredrar handgjorda produkter.
- Geografisk målgrupp: Internationell.

### Produkturval
- Fluffy Soft Bordeaux
- Gold Satin
- Dark Blue Satin
- Turquoise Satin
- Metallic XL
- Velvet Starry Sky

Fluffy Soft Bordeaux används som huvudprodukt vid framtagandet av mockups och för presentation av tillverkningsvideon.

### Sidstruktur
- Home
- Shop
- Sex enskilda produktsidor
- About Us


### Avgränsningar
- Ingen backend eller databas.
- Ingen betallösning eller faktisk orderhantering.
- Sex produkter i grundsortimentet.
- En produktvideo prioriteras.
- Obligatoriska kurskrav prioriteras framför extrafunktioner.
- Valde bort varukorg, sökfunktion och produktfiltrering för att prioritera de obligatoriska kurskraven.

## Problem och lösningar

Dokumenteras löpande.

## Kamratgranskning

Dokumenteras efter publicering i kursforumet.

### Implementering av startsidan

- Använde CSS-variabler för färger och typsnitt.
- Använde Flexbox och CSS Grid för layouten.
- Valde 768 px som brytpunkt för mobilanpassningen.
- Använde Google Fonts för webbplatsens typsnitt.
- Kontrollerade mobilanpassningen vid 390 px.
- Kontrollerade horisontell överflödning och bildmarginaler med webbläsarens utvecklarverktyg.
- Förstorade logotypen i desktopversionen eftersom den upplevdes som för liten vid implementeringen.

### Implementering av produktsidor

- Använde produktsidan för Fluffy Soft Bordeaux som mall för övriga produktsidor.
- Återanvände befintlig CSS för att få en enhetlig och responsiv layout.
- Anpassade produktbeskrivningar, produktegenskaper, alt-texter och metadata för respektive produkt.
- Förberedde ett separat videoavsnitt på produktsidan för Fluffy Soft Bordeaux.
- Kontrollerade produktsidorna och navigationen i webbläsaren.

### Implementering av About Us

- Återanvände befintlig CSS och kompletterade med en responsiv layout.
- Beskrev hur projektidén bygger vidare på min Etsy-verksamhet.
- Presenterade min bakgrund som webbutvecklingsstudent utan att publicera mitt namn.
- Förtydligade att webbplatsen är ett utbildningsprojekt utan faktisk försäljning.