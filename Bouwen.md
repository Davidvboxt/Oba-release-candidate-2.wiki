## Carrousel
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
``` js
		// Loop through each slider
		sliders.forEach((slider) => {
			const prevButton = document.getElementById(`button-prev-${slider.id}`);
			const nextButton = document.getElementById(`button-next-${slider.id}`);
			const el = document.querySelector(slider.selector);

```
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
``` js
## Thema switch