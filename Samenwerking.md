## Projectboard
Na een klassikaal gesprek met Joost over pull request zijn we er achter gekomen dat de taken in ons projectboard te groot waren voor het dagelijks afmaken van taken. We veranderen dit door concrete afspraken te maken over onder anderen wat betreft de tijd die poker punten innemen en een heroverweging van onze MoScoW taakverdeling. Zo kunnen we beter op een lijn zijn bij het maken van nieuwe, en het sluiten van bestaande issues. Ook maken we nu na elke opdrachtgever meeting samen de taken aan.

### Poker
> Hoeveel tijd vinden wij dat elk poker punt kost?

**1 pokerpunt** = 15 min werk

**3 pokerpunt** = 1 uur werk

**5 pokerpunt** = 2 uur werk

**8 pokerpunt** = 4 uur werk

**13 pokerpunt** = 8 uur werk

**21 pokerpunt** = 24 uur werk

### Moscow
> Wanneer vinden wij dat het een must have, should have of could have is?

**Must have** = Dit zijn de taken die absoluut noodzakelijk zijn. Zonder deze taken werkt de website niet zoals verwacht.

**Should have** = Dit zijn de taken die we van de opdrachtgever krijgen. Hij wil deze graag in zijn website hebben en dus zouden we deze erin moeten hebben.

**Could have** = Dit zijn de overige taken. Deze taken zijn niet noodzakelijk en er wordt niet specifiek om deze taken gevraagd maar we zouden we toe kunnen voegen indien er tijd voor vrijkomt.

## Code conventies
## Code conventies #1
> Om het samenwerken makkelijker te maken, gebruiken we code conventies. Zo komt onze code goed overeen.

- Custom properties gebruiken
- Goede code structuur aanhouden
- Progressive enhancement gebruiken
- De website toegankelijk maken
- Comments ter verduidelijking van de code
- Gitmoji gebruiken
- Mobile first werken
- CSS volgorde zelfde als de HTML
- ESLint
Om met javascript fouten snel te vinden, gebruiken we ESLint. Deze extentie geeft errors aan en highlight de code waar het misdreigd te gaan. Ook wijst die door naar ESLint's eigen documentatie voor verdere informatie.

## Code conventies #2
> Na een uitleg van Joost over het belang van code conventies hebben we besloten opnieuw te kijken naar onze code conventies. We hebben deze hierdoor kunnen veranderen en verbeteren.

### Algemeen
- Gebruik betekenisvolle namen voor classes, id's, variables en function namen.
- Gebruik altijd Engels in naamgeving!
### HTML
- Gebruik gestructureerde en semantische HTML
- Nest content niet onnodig diep. Voorkom te diepe nesting van section elementen en daarmee gepaarde heading levels. Link waar nodig liever naar een 
  andere url met meer informatie
- Maak gebruik van ingebouwde features van HTML (bijvoorbeeld de krachtige form validation van formulier elementen)
### CSS
- Zorg voor logische secties in je stylesheet
- Werk van generiek naar specifiek
- Maak zoveel mogelijk gebruik van de [cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade) en [inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/Inheritance), en gebruik utility classes om onnodig herhaling van code te voorkomen (DRY)
- Maak slim gebruik van [custom properties](https://techhub.iodigital.com/articles/going-beyond-constants-with-custom-properties) voor nettere code
- Gebruik kebab-case voor de naamgeving van classes en id's

### JavaScript
Gebruik een vaste indeling van code per [scope](https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/scope-closures/README.md) en maak daarbij gebruik van het JavaScript principe [hoisting](https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/scope-closures/ch5.md#when-can-i-use-a-variable):
```
// 1. declare all variables for the specific scope



// 2. all code logic



// 3. function declarations 
```

gebruik camelCase voor de naamgeving van bindings (variables & function declarations)

## Verwachtingen
> Verwachtingen voor een product presentatie

**Marco**
1. Dat we in staat zijn duidelijk en overtuigend onze ontwerpkeuzes over te brengen aan de opdrachtgever.
2. Dat we aandachtig luisteren naar de opdrachtgever en indien nodig ook doorvragen. Deze feedback noteren we dan ook.
3. Dat we duidelijk kunnen overbrengen wat we hebben gedaan, waar we mee bezig zijn, en waar we tegen aan lopen.
4. Dat we niet bang zijn content te vragen van de opdrachtgever indien nodig.

**David**
1. Wat ik gedaan heb, waarom en waar ik tegen aan liep
2. De mening van de opdrachtgever voor de ontwerpkeuzes die ik heb ontworpen om zo goedkeurig te krijgen
3. Hoelang ik met iets bezig ben / wanneer iets klaar is
4. Knelpunten verwoorden en welke probleem ik daarvoor bedacht heb

## Kampvuur sessies
> Hierin gaven we elkaar tips en tops en reflecteerde we op onszelf en de samenwerking

### Sessie 1
 
![image](https://github.com/Davidvboxt/Oba-release-candidate-2/assets/112856021/ae518598-cf54-4553-a548-83504e63d84f)

### Reflectie Marco:
De samenwerking gaat tot nu toe best goed. Ik vind David een goed teamlid en hij helpt altijd als ik hem om hulp vraag. Zelfs met niet OBA gerelateerde dingen.

Aan het begin van deze opdracht was ik nog niet echt heel gemotiveerd om aan de OBA website te werken omdat ik veel liever iets wou maken van scratch en de OBA website al best ver is. Ik kijk er nu anders naar en heb de motivatie gevonden om hard te werken aan de OBA taken.

Ik wil verder ontwikkelen door meer te gaan focussen op het volgen van best-practices. Ik heb gemerkt dat ik dingen maak op manieren die ik zelf niet kan beredeneren met de mentaliteit van "oh het werkt dus het is goed genoeg". Dit moet ik afleren en dit wil ik bereiken door veel strenger te letten op progressive enhancements, performance en responsive design, de best-practices.

### Sessie 2

![image](https://github.com/Davidvboxt/Oba-release-candidate-2/assets/61830362/bcfa3330-6628-4d79-a669-1778d5029a9c)

### Reflectie Marco:
De samenwerking gaat steeds beter. Het begon al erg goed maar ik voel me steeds meer thuis in dit team. David is ook een erg goed teamlid.

Voorheen gaf ik aan motivatie problemen te ervaren maar ik ben nu veel meer betrokken met de OBA opdracht.

Ook gaf ik vorige keer aan meer te willen focussen op best-practices als progressive enhancements, performance en responsive design en ik heb hier dus ook veel meer mee gedaan. Eerst merkte ik dat ik dingen maakte met de mentaliteit van "oh het werkt dus het is goed genoeg". Nu let ik meer op de details.

Link: https://miro.com/app/board/uXjVPEcxoJ8=/

## Stand-ups

## Stand-up 24-4
> Voorbereiding voor de stand-up met de opdrachtgever

### David

1. Ik heb een design ontworpen voor de familie component layout. Hierin wil ik laten zien wat mijn idee is voor een layout en wil ik goedkeuring vragen aan de opdrachtgever zodat ik weet wat hij allemaal precies wilt in dit component. De design laat de volgende kenmerken zien: profiel foto, aantal gereserveerde boeken, aantal boeken te laat, aantal openstaande boetes en altijd geplande activiteiten.

### Marco

1. Ik ben nieuw bij deze opdrachtgever omdat ik net van CMD kom dus ik ga dit laten weten aan de opdrachtgever zodat hij weet wat hij misschien wat minder van me kan verwachten deze eerste week.

2. Ik heb een error pagina toegevoegd voor domeinen die niet bestaan.

3. Op de homepagina heb ik een tekst toegevoegd voor als er geen resultaten gevonden kunnen worden bij het zoekveld.

## Stand-up 8-5
> Voorbereiding voor de stand-up met de opdrachtgever

### David

1. Ik heb ervoor gezorgd dat de navigatie menu en de zoekveld niet met elkaar overlapt op mobile form. Ik vertel de funties die hierbij horen, zoals bijvoorbeeld: de zoek resultaten zijn 100% width en als je op de zoek hamburg klikt sluit de navigatie menu.

2. Ook heb ik een nieuwe component gemaakt voor de famillie overzicht. Hierin kan je de aantal leden van de famillie gebruikers zien en de gegevens van elke gebruiker aanpassen. 

### Marco

1. Ik heb de  vormgeving van de error pagina verbeterd. Nu staat er niet meer error 404 maar een wat natuurlijkere tekst voor de gebruiker met wat navigatie om eventueel terug te gaan naar de vorige pagina, een contactpagina of de homepage.

2. Ik heb breadcrumbs gemaakt en deze in een component gezet die ik op alle pagina's heb gedaan. Zo kan de gebruiker makkelijk navigeren van pagina naar pagina en weten ze altijd waar ze vandaan kwamen.

3. Ik heb een chatbot gemaakt die op de gebruiker reageert op basis van een script.

## Stand-up 21-5
> Voorbereiding voor de stand-up met de opdrachtgever

### David

1. Ik heb een animatie gemaakt in de familie component die een formulier uiklapt waar al de gegevens van de gebruiker in staat. Nu heb je de mogelijkheid om de gegevens van de gebruiker aan te passen. De animatie heb ik gemaakt via een popover wat super PE is.

### Marco

1. Ik heb ervoor gezorgd dat de breadcrumbs ook laten zien van welke pagina je komt als je bijvoorbeeld vanuit leeslijst naar uitleningen gaat. Voorheen zag je het alleen als je vanuit home naar een andere pagina ging.

2. De breadcrumbs geven nu een max van de laatste drie pagina's weer zodat het niet de hele pagina inneemt. Dit is aangegeven met punten zodat de gebruiker weet dat er eigenlijk meer zijn.

3. Ik heb nog niet kunnen werken aan de leeslijst ik ga dit later oppakken.

## Stand-up 28-5
> Voorbereiding voor de stand-up met de opdrachtgever

### David

1. Ik heb een morpological cart gemaakt voor de component waar je een werkplek kan reserveren. Hiermee ga ik laten zien wat voor ideeen ik allemaal heb voor dit component en wat de opdrachtgever hier allemaal over vindt. Ook heb ik al de component gebouwd waarin je een overzicht ziet van alle oba vestigingen.

### Marco

1. Ik heb een uitgebreide morphological chart gemaakt waarin ik verschillende ontwerpen laat zien voor de leeslijst. Ik ga deze aan de opdrachtgever presenteren.

## Stand-up 06-05
> Voorbereiding voor de stand-up met de opdrachtgever

### David

1. Vandaag ga ik de component laten zien waarin je een werkplek kan reserveren. In dit overzicht zie je de gegevens van de vestiging, een plattegrond en een formulier waarin je de werkplek kan reserveren. Het formulier is PE en heeft een leuke loading animatie. Ook krijg je een bevestigings medling als het gelukt is met reserveren.

### Marco

1. Ik heb een herdesign gemaakt van de boeken kaartjes. Ik heb hiervoor gebruik gemaakt van het gekozen ontwerp uit de morphological chart van vorige week. Ik heb hier een mooie animatie aan toegevoegd om het gebruiksvriendelijk te maken. Ook heb ik progressive disclosure hieraan toegevoegd door de titels alleen volledig te laten zien on hover indien ze niet passen.


