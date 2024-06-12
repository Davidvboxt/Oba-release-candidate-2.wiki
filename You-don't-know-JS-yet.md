## Week 1
> 23/05

![image](https://github.com/Davidvboxt/Oba-release-candidate-2/assets/112856021/7bfbc4d5-e153-4e9f-a1f2-d85229d6b294)


Vandaag was onze eerste clubbijeenkomst! Samen met Marco nieuwe leden Badr, Rayan en Danique bespraken we het boek. Auteur Kyle Simpson legt in het boek uit wat Javascript precies is en behandelt de basisprincipes. We lazen gezamenlijk door de hoofdstukken en hebben veel geleerd.

### Waarom heet het Javascript?
De naam Javascript is eigenlijk een marketingtruc! Toen bedenker Brendan Eich de taal ontwikkelde, had het project de codenaam Mocha. Maar toen de tijd kwam om een echte naam te kiezen, werd gekozen voor Javascript. Waarom? Oorspronkelijk was de doelgroep voornamelijk Java-programmeurs, en in die tijd was "script" een populair woord om te verwijzen naar lichtgewicht programma's.

### Quotation marks vs `back-ticks
Het gebruik van enkele of dubbele aanhalingstekens maakt geen verschil voor de werking van je code. Back-ticks hebben echter een ander effect. Bijvoorbeeld, met back-ticks wordt de variabele firstName wel geëvalueerd naar de waarde "Kyle". Dit wordt interpolatie genoemd.

### Het verschil tussen var, let en const
Een voorbeeld uit het boek illustreert het verschil tussen var en let. In het voorbeeld is name gedeclareerd met var en age met let. Alleen name kan buiten de if-statement worden gelogd, terwijl er een fout optreedt als we age proberen te loggen. Dit komt door "block scoping", waarbij let beperkter is dan var. Een let is geblokkeerd binnen de if-statement, terwijl var dat niet is.

Natuurlijk mogen we const niet vergeten! Een const is vergelijkbaar met let, maar met extra beperkingen; je moet een const bij declaratie een waarde geven en deze waarde kan niet worden herschreven.

Een interessant kenmerk van const is dat je de waarde kunt wijzigen, maar deze niet opnieuw kunt toewijzen. Met andere woorden, je kunt dingen toevoegen aan een const, maar niet verwijderen of wijzigen.

### Hoisting
Hoewel we dit niet gezamenlijk hebben besproken, vroeg ik me af wat het betekende, dus heb ik het na de bijeenkomst nog even onderzocht. Hoisting is een JavaScript-mechanisme waarmee variabelen en functiedeclaraties naar de top van de scope worden verplaatst voordat de code wordt uitgevoerd. Dit betekent dat je functies kunt aanroepen voordat ze zijn gedeclareerd, omdat de functiedeclaratie wordt verplaatst naar de top van de scope.

## Week 2
> 30/05

![image](https://github.com/Davidvboxt/Oba-release-candidate-2/assets/112856021/f9d6757f-cadd-477b-bceb-8ecad9d376aa)

We kwamen vandaag weer samen voor de tweede bijeenkomst van de Javascript-club. Nieuwe leden Ivar, Trisjan en Duneya deden ook mee. We gingen verder waar we vorige week gebleven waren. Deze week was wat technischer dan de vorige en dus wat moeilijker te begrijpen, maar door elkaar te helpen en dingen uit te leggen tijdens het lezen, hebben we het toch voor elkaar gekregen.

Tijdens het maken van de notities voor week 2 ben ik erachter gekomen dat hoisting iets complexer is dan ik eerst dacht. Het werkt niet met let en const. Hoewel ze naar de top van de scope worden verplaatst, komen ze terecht in een "temporal dead zone". Hoisting is dus alleen van toepassing op var en functiedeclaraties. Maar het is belangrijk om te weten dat deze twee soorten hoisting net iets anders werken.

### Hoisting van Functies vs Variabelen

Hieronder heb ik het voorbeeld van hoisting part 1 gekopieerd. Hoisting met functies werkt gewoon zoals we al weten. De functiedeclaratie wordt naar de top van de scope verplaatst en kan dan gewoon worden aangeroepen:

``` js
testFunctie();
// text

function testFunctie() {
    console.log("text");
}
``` 

Maar voor het hoisten van variabelen werkt het iets anders. In het volgende voorbeeld probeer ik bijvoorbeeld de variabele x te console-loggen voordat deze is gedeclareerd, zoals ik eerder deed met functies. Dit werkt echter niet in dit geval. Dat komt doordat alleen de declaratie van de variabele wordt gehoist, niet de initialisatie.

``` js
console.log(x) // undefined

var x = 1;
``` 

Wat betekent dit? Declaratie is het aanmaken van de variabele, initialisatie is het geven van een waarde aan deze variabele. In het bovenstaande voorbeeld is alleen de declaratie gehoist en niet de initialisatie. Je moet er dus voor zorgen dat de initialisatie bovenaan staat, omdat die niet automatisch voor je wordt verplaatst.

In het bovenstaande voorbeeld worden de declaratie en de initialisatie in dezelfde regel gedaan. Omdat alleen de declaratie gehoist wordt, is er geen initialisatie op het moment dat de console.log wordt aangeroepen. De waarde van x is dus niet geïnitialiseerd en daarom is het undefined. In het volgende voorbeeld heeft x wel een waarde omdat de initialisatie bovenaan staat en de declaratie naar de top van de scope wordt gehoist:

``` js
x = 1; // initialisatie

console.log(x) // 1

var x; // declaratie
``` 

### Andere Vormen van Declaratie

Naast de bekende var, let en const zijn er nog andere manieren om variabelen te declareren, zoals function en catch.

In het volgende voorbeeld uit het boek zie je dat function de identifier 'hello' declareert met de parameter name. Een parameter is eigenlijk een lokale variabele in de functie. Deze parameter bestaat alleen in de functie waarin hij is gemaakt en zal dus alleen bruikbaar zijn in de functie hello. We hebben al eerder gehoord over block scoping bij de uitleg van let in week 1, maar nu gebeurt het bijna hetzelfde, alleen is het nu function scoping omdat het in een functie gebeurt. De identifier 'hello' zal zich echter gedragen alsof het met var is gedeclareerd en is dus overal bruikbaar.

``` js
function hello(name) {
     console.log(`Hello, ${ name }.`);
}
hello("Kyle");
// Hello, Kyle.
``` 

In nog een ander voorbeeld uit het boek hieronder zie je dat catch de variabele 'err' declareert. Deze variabele heeft block scope en bestaat alleen in de catch-clausule, net alsof het met let is gedeclareerd.

``` js
try {
    someError();
}

catch (err) {
    console.log(err);
}
``` 

### Identifiers vs Variabelen

In het 'Andere Vormen van Declaratie' gedeelte gebruik ik opeens het woord 'identifier', maar wat betekent dat eigenlijk? Het boek legt dit niet goed genoeg uit, maar na wat onderzoek ontdekte ik dat het verschil tussen identifiers en variabelen vergelijkbaar is met het verschil tussen namen en mensen. In het onderstaande voorbeeld is 'totaal' de identifier van de variabele die de totale waarde van x + y bevat. Het is eigenlijk hetzelfde, maar 'totaal' is de naam van de variabele die de waarde bevat. Het is alsof je een naam hebt en je identificeert jezelf ermee, maar je bent niet jouw naam, het is gewoon een manier om jou te vinden tussen anderen.

``` js
let x = 5;
let y = 10;
let totaal = x + y;
```

### Functions

We zijn al bekend met function declarations zoals het voorbeeld hieronder:

``` js
function add(a, b) {
  return a + b;
}

console.log(add(2, 3)); // Outputs: 5
``` 

Maar naast function declarations heb je ook iets genaamd function expressions. In het volgende voorbeeld zie je een function expression met de identifier 'function' die is toegewezen aan de constante add.

``` js
const add = function(a, b) {
  return a + b;
};

console.log(add(2, 3)); // Outputs: 5
``` 

Zoals je ziet werken ze allebei hetzelfde. Maar waarom zou ik ooit een function expression gebruiken?

Hier zijn een paar redenen:

Function expressions worden niet gehoist (function declarations wel). Dit kan handig zijn om je code overzichtelijk te houden in een specifiek gedeelte van je code.
Function expressions laten je functies toewijzen aan variabelen.
Function expressions zorgen ervoor dat je functies kunt maken voor eenmalig gebruik.
Ik ga je een voorbeeld laten zien van hoe je eenmalige functies zou kunnen gebruiken met een function expression, omdat dat een erg handig voordeel lijkt.

Normaal zou je een showMessage-functie moeten maken die je maar één keer gebruikt:

``` js
function showMessage() {
  console.log("Dit bericht verschijnt na 2 seconden");
}
``` 

setTimeout(showMessage, 2000);
Maar je kunt ook een function expression gebruiken en de functie geen naam geven, omdat je hem hierna nooit meer gebruikt:

``` js
setTimeout(function() {
  console.log
```