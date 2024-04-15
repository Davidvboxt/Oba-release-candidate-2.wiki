## Het project opzetten

woensdag 4 uur en anders donderdag 4 uur.

woesndag 11 tot 12 

Api: https://zoeken.oba.nl/api/v1/search/?q=special:all%20boeken&facet=pubyear(2019)&authorization=dc0e2f073c03758140452044906bc818&refine=true&output=json

Om te beginnen met dit project moet ik eerst het project opzetten. Dit doe ik doormiddel van stappen.

### 1. Repository forken

Door het project te forken naar mijn eigen repo heb ik nu de mogelijkheid om mijn wiki en issues op te zetten. Er is een repo van fdnd-agency die speciaal voor ons is gemaakt. Ook werk ik in de projectboard van de fdnd-agency repo. 

### 2. Project opzetten volgens de DLC

Ook heb ik mijn wiki alvast opgezet. Hier komen de volgende onderwerpen aan bod:

* Analyseren

* Ontwerpen

* Testen

* Debriefing

* Principes & conventies

### 3. Project installeren

Door het project te forken heb ik ook het project kunnen clonen. Dit deed ik doormiddel van de GitHub desktop. Er is al een speciale branch voor me gemaakt. Hier ga ik in werken tot ik zeker weet dat de applicatie goed is. Dan push ik het naar de release-candidate branch.

### 4. Weekplanning maken 

Door een weekplanning te maken krijg ik een overzicht van alles wat ik moet doen en weet ik hoelang ik de tijd ervoor moet besteden. Dit doe ik in de projectboard.

> Link: https://github.com/orgs/fdnd-agency/projects/5/views/6

### 5. Website live zetten

Om de website live te zetten heb ik netlify gebruikt. Om de api keys werkend te maken heb ik environment variables toegevoegd aan de site.

<img width="1037" alt="image" src="https://github.com/Davidvboxt/Oba-release-candidate-2/assets/112856021/7e4a1e62-65dc-42ec-aef4-9c11cb63c788">

## Project analyseren 

Om de puntjes op de i te zetten check ik of de website bugs heeft en responsive is. Ik ging elke pagina langs en kwam aantal dingen tegen:

## Teamcanvas

![image](https://github.com/Davidvboxt/Oba-release-candidate-2/assets/112856021/fb4871ff-ccb0-444f-86e0-1fc70ba13401)


## A11Y project testen

### Inhoud

- [x] Gebruik duidelijke taal en vermijd stijlfiguren, idiomen en ingewikkelde metaforen.

- [x] Zorg ervoor dat de inhoud van het button, a, en labelelement uniek en beschrijvend is.

- [x] Gebruik links uitgelijnde tekst voor talen van links naar rechts ( LTR ) en rechts uitgelijnde tekst voor talen van rechts naar links ( RTL ).

### Globale code

- [x] Valideer uw HTML.

- [x] Gebruik een langattribuut voor het htmlelement.

- [x] Geef een unieke waarde op titlevoor elke pagina of weergave.

- [x] Zorg ervoor dat de viewport-zoom niet is uitgeschakeld.

- [x] Gebruik oriëntatiepuntelementen om belangrijke inhoudsregio's aan te duiden.

- [x] Zorg voor een lineaire contentstroom.

- [x] Vermijd het gebruik van het autofocuskenmerk.

- [x] Sta verlenging van sessietime-outs toe.

- [x] Tooltips voor attributen verwijderen title.

### Toetsenbord

- [x] Zorg ervoor dat er een zichtbare focusstijl is voor interactieve elementen waarnaar wordt genavigeerd via toetsenbordinvoer.

- [x] Controleer of de focusvolgorde van het toetsenbord overeenkomt met de visuele lay-out.

- [x] Verwijder onzichtbare focusseerbare elementen.

### Afbeeldingen

- [x] Zorg ervoor dat alle imgelementen een attribuut hebben alt.

- [x] Zorg ervoor dat decoratieve afbeeldingen null alt(lege) attribuutwaarden gebruiken.

- [x] Bied een tekstalternatief voor complexe afbeeldingen zoals diagrammen, grafieken en kaarten.

- [x] Voor afbeeldingen die tekst bevatten, zorg ervoor dat de alt-beschrijving de tekst van de afbeelding bevat.

### Koppen

- [x] Gebruik kopelementen om inhoud te introduceren.

- [x] Gebruik slechts één h1element per pagina of weergave.

- [x] Kopelementen moeten in een logische volgorde worden geschreven.

- [x] Sla kopniveaus niet over.

### Lijsten

- [x] Gebruik lijstelementen ( ol, ul, en dlelementen) voor lijstinhoud.

### Controles

- [x] Gebruik het aelement voor links.

- [x] Zorg ervoor dat links herkenbaar zijn als links.

- [x] Zorg ervoor dat de controles statussen hebben :focus.

- [x] Gebruik het buttonelement voor knoppen.

- [x] Zorg voor een skip-link en zorg ervoor dat deze zichtbaar is wanneer de focus ligt.

- [x] Identificeer links die in een nieuw tabblad of venster worden geopend.

### Tafels

- [x] Gebruik het tableelement om tabelgegevens te beschrijven.

- [x] Gebruik het thelement voor tabelkoppen (met de juiste scopeattributen).

- [x] Gebruik het captionelement om een ​​titel voor de tabel op te geven.

### Forms

- [x] Alle invoer in een formulier is gekoppeld aan een overeenkomstig labelelement.

- [x] Gebruik fieldseten legendelementen waar nodig.

- [x] Ingangen gebruiken autocompletewaar nodig.

- [ ] Zorg ervoor dat formulierinvoerfouten na indiening in de lijst boven het formulier worden weergegeven.

- [ ] Koppel invoerfoutmeldingen aan de invoer waarmee deze correspondeert.

- [ ] Zorg ervoor dat fout-, waarschuwings- en successtatussen niet visueel worden gecommuniceerd door alleen maar kleur.

### Media

- [x] Zorg ervoor dat media niet automatisch worden afgespeeld.

- [x] Zorg ervoor dat mediabedieningen de juiste opmaak gebruiken.

- [x] Controleer of alle media kunnen worden gepauzeerd.

### Video

- [x] Bevestig de aanwezigheid van bijschriften.

- [x] Verwijder epileptische triggers.

### Audio

- [x] Bevestig dat transcripties beschikbaar zijn.

### Appearance

- [x] Controleer uw inhoud in gespecialiseerde browsermodi.

- [x] Vergroot de tekstgrootte naar 200%.

- [x] Controleer nogmaals of de inhoud goed op elkaar aansluit.
 
- [x] Zorg ervoor dat kleur niet de enige manier is waarop informatie wordt overgebracht.

- [x] Zorg ervoor dat instructies niet alleen visueel of alleen audio zijn.

- [x] Gebruik een eenvoudige, duidelijke en consistente lay-out.

### Animation

- [x] Zorg ervoor dat animaties subtiel zijn en niet te veel flitsen.

- [x] Zorg voor een mechanisme om achtergrondvideo te pauzeren.

- [x] Zorg ervoor dat alle animaties voldoen aan de prefers-reduced-motionmediaquery.

### Color contrast

- [x] Controleer het contrast voor alle tekst van normaal formaat.

- [x] Controleer het contrast voor alle grote tekst.
 
- [x] Controleer het contrast voor alle pictogrammen.

- [x] Controleer het contrast van de randen van invoerelementen (tekstinvoer, keuzerondjes, selectievakjes, enz.).

- [x] Controleer tekst die afbeeldingen of video overlapt.

- [x] Controleer aangepaste ::selectionkleuren.

### Mobile and touch

- [x] Controleer of de site in elke richting kan worden gedraaid.

- [x] Horizontaal scrollen verwijderen.

- [x] Zorg ervoor dat knop- en linkpictogrammen gemakkelijk kunnen worden geactiveerd.

- [x] Zorg voor voldoende ruimte tussen interactieve items om een ​​scrollgebied te creëren.
