## Carrousel

![image](https://github.com/Davidvboxt/Oba-release-candidate-2/assets/112856021/304189a6-5758-4b32-831b-8e72abbbd325)

### Javascript

Hier maak ik van de aantal carrousels die ik wil maken een Array. in de array geef ik de carrousels een id en classes. 

``` js
	// Hier maak ik carrousels dat ik vervolgens loop uit een array
	onMount(() => {
		const sliders = [
			{ id: 1, selector: '#voorbeeld-1 .carrousel-a' },
			{ id: 2, selector: '#voorbeeld-2 .carrousel-a' },
			{ id: 3, selector: '#voorbeeld-3 .carrousel-a' },
			{ id: 4, selector: '#voorbeeld-4 .carrousel-a' }
		];
```

De carrousels stop ik vervolgens in een forEach. in de forEach geef ik de pijltjes die je naar de volgende foto stuurt de id van de carrousels mee. Dit zorgt ervoor dat als je op een pijltje klikt niet een andere carrousel activeer. 

``` js
		// Loop through each slider
		sliders.forEach((slider) => {
			const prevButton = document.getElementById(`button-prev-${slider.id}`);
			const nextButton = document.getElementById(`button-next-${slider.id}`);
			const el = document.querySelector(slider.selector);

```

Hierin zeg ik dat wanneer je op het pijltje klikt dat de carrousel door de functie "scrollBy" naar links of naar rechts wordt geschoven.

``` js

			// Add event listeners to prev and next buttons
			prevButton.addEventListener('click', () => {
				el.scrollBy({ left: -1 * 200 });
			});

			nextButton.addEventListener('click', () => {
				el.scrollBy({ left: 200 });
			});
		});

```

### CSS

Dit zorgt ervoor dat de foto's naast elkaar gaan staan.

``` css

	.carrousel-a {
		display: flex;
		gap: 15px;
	}

```

Dit zorgt ervoor dat je kan scrollen door de foto's met je muis. Dit is de core van dit component.

``` css
	.carrousel-a {
		overflow: auto;
		scroll-behavior: smooth;
	}
```

Dit voegt de scroll snap functie toe. Dit zorgt ervoor dat het altijd naar een foto snapt als je er doorheen scrollt.

``` css
	.carrousel-a {
		scroll-snap-type: x mandatory;
	}
```

Dit zorgt ervoor dat je de scrollbar niet ziet. Dit maakt het wat cleaner qua uiterlijk.

``` css
	.carrousel-a {
		scrollbar-width: none;
	}
```

## Progressive enhancement

Hierin vertel ik doormiddel van javascript dat als de onMout (javascript) niet werkt dat je een class moet toevoegen een een bepaalde component. Deze componenten zijn dus javascript gerichten componenten. De class zegt vervolgens dat het display none krijgt. Dit zorgt er dus voor dat als de javascript uit staat of niet werk al mijn componenten dat javascript gericht is onderwater gaat en niet gezien kan worden door de bezoeker. 

Ik gebruik dit bij de zoekbalk, de pijltjes van de carrousels en de thema switcher.

``` js

		// PE Zet iets uit wanner Javascript niet werkt
		// Define array of class names
		const classNames = ['.disable-js', '.disable-js-2', '.disable-js-3', '.disable-js-4'];

		// Iterate over each class name
		classNames.forEach((className) => {
			const icon = document.querySelector(className);
			icon?.classList.toggle(className.slice(1)); // Toggle class removing the dot
		});
	});
```

## Thema switch

![image](https://github.com/Davidvboxt/Oba-release-candidate-2/assets/112856021/22a6903d-33ec-4f84-a779-7501575f6b4e)

### Javascript



``` js
		// Thema switch
		const body = document.querySelector('body'),
			toggle = document.querySelector('.toggle');
```

Hier wordt geprobeerd de huidige modus ("mode") uit de lokale opslag (localStorage) te halen en opgeslagen in de variabele getMode.

``` js
		let getMode = localStorage.getItem('mode');
```

Als er een modus is gevonden in de lokale opslag en deze gelijk is aan "dark", dan wordt de klasse "dark" toegevoegd aan het body-element en wordt de klasse "active" toegevoegd aan het toggle-element.

``` js
		if (getMode && getMode === 'dark') {
			body?.classList.add('dark');
			toggle?.classList.add('active');
		}
```

Er wordt een click event listener toegevoegd aan het toggle-element. Wanneer erop wordt geklikt, wordt de klasse "dark" aan het body-element toegevoegd of verwijderd, afhankelijk van de huidige staat. Ook wordt de modus ('mode') in de lokale opslag bijgewerkt naar "dark" of "light", afhankelijk van de huidige staat van het thema.

``` js
		toggle.addEventListener('click', () => {
			body.classList.toggle('dark');

			localStorage.setItem('mode', 'dark');
			if (!body.classList.contains('dark')) {
				return localStorage.setItem('mode', 'light');
			}
		});

```

Een tweede click event listener wordt toegevoegd aan het toggle-element. Wanneer erop wordt geklikt, wordt de klasse "active" aan het toggle-element toegevoegd of verwijderd, afhankelijk van de huidige staat.

``` js

		toggle.addEventListener('click', () => toggle.classList.toggle('active'));

```

### CSS

Hier vertel ik dat de class "dark" die kleuren in de thema van de website veranderd. De thema kleur wordt rood, de thema achtergrondslkeur wordt licht grijs en de thema kleur van de buttons worden zwart.

``` CSS
.dark{
	--primary-accent-color: #ff0000;
	--primary-background-color: #F0F0F0;
	--primary-accent-color-btn: #000000;
}
```

## View Transision API

Deze code zorgt ervoor dat wanneer iemand een formulier indient, de ingevulde gegevens (zoals obaId, tijd, verdieping en werkplek) worden verzameld en via een GraphQL mutatie naar de Hygraph API worden gestuurd om een nieuwe werkplekreservering aan te maken, waarbij de juiste API-endpoint en autorisatie headers worden ingesteld, en uiteindelijk wordt een succesmelding met de ontvangen data teruggegeven.

``` js
	onNavigate((navigation) => {
		if (!document.startViewTransition) return;

		return new Promise((resolve) => {
			document.startViewTransition(async () => {
				resolve();
				await navigation.complete;
			});
		});
	});
```

## Loading animatie 
![image](https://github.com/Davidvboxt/Oba-release-candidate-2/assets/112856021/7423a0ad-4e62-442b-9943-7b211555d14b)

Ik zorg ervoor dat de SVG-afbeelding altijd 100% van de hoogte en breedte van de container inneemt. Het definieert twee animaties: spin, die de SVG volledig rond laat draaien, en spin2, die het streepjespatroon van de cirkel in de SVG verandert terwijl het draait. De spin animatie roteert de SVG 360 graden, terwijl spin2 het patroon en de offset van de streepjes op de cirkel aanpast, waardoor een loading animatie ontstaat. 

## Popover attribute
![image](https://github.com/Davidvboxt/Oba-release-candidate-2/assets/112856021/7cd4459c-5642-4f94-bc76-f943111b9793)

Het popovertarget attribuut in de <button> tag verwijst naar het element met het id my-popover, en zorgt ervoor dat wanneer op de knop wordt geklikt, de inhoud van het element my-popover verschijnt als een popover (een klein venster dat over de huidige pagina zweeft en informatie toont).

## Werkplek reserveren formulier

![image](https://github.com/Davidvboxt/Oba-release-candidate-2/assets/112856021/8e1919eb-10a7-49d8-91a4-42f3651b600c)


``` js
const formData = await request.formData();
```

De functie wacht (await) totdat de formData is opgehaald uit de request. Dit bevat alle gegevens die de gebruiker heeft ingevuld in het formulier.

``` js
let obaId = formData.get("obaId");
let tijd = formData.get("tijd");
let verdieping = formData.get("verdieping");
let werkplek = formData.get("werkplek");
console.log(tijd)
``` 

De individuele formuliergegevens worden opgehaald en toegewezen aan variabelen (obaId, tijd, verdieping, werkplek). De tijd waarde wordt ook naar de console gelogd voor controle.
Definiëren van de GraphQL mutatie:

``` js
const mutation = `
mutation {
    createWerkplekReservering(data: { obaId: "${obaId}", tijd: "${tijd}", verdieping: "${verdieping}", werkplek: "${werkplek}" }) {
        obaId
        tijd
        verdieping
        werkplek
    }
}
`;
``` 

Een GraphQL mutatie query wordt als een string gedefinieerd. Deze query stuurt de formuliergegevens naar Hygraph om een nieuwe werkplekreservering aan te maken.
Instellen van het API endpoint en de headers:

``` js
const endpoint =
    "https://api-eu-central-1-shared-euc1-02.hygraph.com/v2/clfcmwhh50b3j01t9gzgndaea/master";

const HYGRAPH_TOKEN = import.meta.env.VITE_HYGRAPH_KEY;
const headers = {
    Authorization: `Bearer ${HYGRAPH_TOKEN}`,
};
``` 

Het endpoint voor de Hygraph API wordt ingesteld.
Autorisatie token: Het autorisatietoken wordt opgehaald uit de omgevingsvariabelen (import.meta.env.VITE_HYGRAPH_KEY).
Headers: De headers voor de HTTP-aanvraag worden ingesteld, waarbij de autorisatie wordt toegevoegd via het verkregen token.
Uitvoeren van de GraphQL mutatie:

``` js
const postData = await graphqlRequest(
    endpoint,
    mutation,
    undefined,
    headers
);
```

De functie graphqlRequest voert de GraphQL mutatie uit naar het ingestelde endpoint met de meegegeven headers. De respons van deze aanvraag wordt opgeslagen in de variabele postData.
Retourneren van het resultaat:

``` js
return { success: true, postData };
``` 

De functie retourneert een object dat aangeeft dat de operatie succesvol was (success: true) en voegt de ontvangen data van de mutatie (postData) toe aan het resultaat.

## Vestigingen overzicht

![image](https://github.com/Davidvboxt/Oba-release-candidate-2/assets/112856021/980e0f21-9c24-4f33-83ec-5b96c097585e)

vormgeven dat de overzichtspagina is ook belangerijk om te doen. Dit zorgt er namelijk voor dat de website voor de gebruiker prettiger is om naar te kijken. 

Mijn plan was om de vestingen in een rij van 2 naast elkaar te tonen. Dit deed ik doormiddel van display flex. Flex zorgt ervoor dat het naast elkaar ligt, om er ook voor te zorgen dat het onder elkaar komt moest ik flex-wrap wrap gebruiken. Ook wou ik dat het in het midden  getoond zou worden. 

![image](https://user-images.githubusercontent.com/112856021/236804026-1a21d1d3-8d23-4a6a-8c77-731e8ee3c822.png)

Links zou de gegevens van de vestiging komen te staan (de naam en adres) en recht de image. De image en gegevens wou ik onderscheiden door bepaalde vormgeving. Ik kwam uiteindelijk op het idee om het te onderscheiden met een schuine uitlijning. Dit creeér ik doormiddel van een before. De before defineer ik als het voorwerp dat schuin moet gaan liggen. Dit deed ik door de before een width, height en een transform te geven. In de transform zeg ik dat het moet gaan rotate doormiddel van een translateY en rotate. Dit zorgt ervoor dat het schuin gaat vallen waardoor het een mooie uitlijning maakt tussen de gegevens en image van de vestiging. 

![image](https://user-images.githubusercontent.com/112856021/236803718-ed699889-58ae-4b74-a35e-f10c558c2723.png)

