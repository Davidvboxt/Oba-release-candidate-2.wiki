## Week 1
> 23/05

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

We kwamen vandaag weer samen voor de tweede bijeenkomst van de Javascript-club. Nieuwe leden Ivar, Trisjan en Duneya deden ook mee. We gingen verder waar we vorige week gebleven waren. Deze week was wat technischer dan de vorige en dus wat moeilijker te begrijpen, maar door elkaar te helpen en dingen uit te leggen tijdens het lezen, hebben we het toch voor elkaar gekregen.

### Hoisting part 2
Ik ontdekte tijdens het schrijven van de notities voor week 2 dat hoisting iets ingewikkelder is dan ik aanvankelijk dacht. Hoisting werkt niet met let en const. Ze worden wel naar de top van de scope verplaatst, maar komen in een "temporal dead zone" terecht. Hoisting is dus alleen van toepassing op var- en functiedeclaraties. Wel moeten we letten op het feit dat deze twee soorten hoisting elk net iets anders werken.

