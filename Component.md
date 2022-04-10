## Api
Een api (application programming interface) is een methode om tussen meerdere/verschillende websites/programma's/applicaties te communiceren. Vaak wordt api toegepast bij het overdragen van content/data of bij het implementeren daarvan. Veel gebruikte toepassingen zijn onder anderen: weerberichten, betaalverkeer, live sportuitslagen, producten op vergelijkingssites, social media berichten en fonts.

### Fonts
```js
// Eerst API poging

// Van de laatst genoemde heb ik zelf gebruikgemaakt. Fonts worden vaak 
// middels een api opgehaald omdat het font dan niet op de eigen server
// hoeft te staan, dit scheelt data en maakt de website dus sneller. De
// populairste fonts host is Google Fonts, je kunt op dit platform
// projecten aanmaken en daar fonts aan toevoegen. Nadien is het mogelijk
// om een HTML- of CSS link (naar keuze) op te halen. Persoonlijk heb 
// ik de keuze gemaakt om dit in de head van mijn main HTML template op
// te nemen omdat dit minder code bevat dan een CSS font-face en dit is 
// ook het document waar het reguliere stylesheet en de scripts gelinkt
// worden.
```

### Maps
Omdat bovenstaande methode bij mij niet gelukt is, ben ik opzoek gegaan naar een ander API. Al snel kwam ik bij de API van Google Maps, hiervoor is het nodig om een betaalaccount aan te maken door je Paypal-rekening of creditcard te koppelen, beide gaven mij een onbekende error. Hierdoor was het voor bij onmogelijk om er een API key uit te halen. Gelukkig heb ik een goed Google Maps API alternatief gevonden genaamd [Mapbox](https://www.mapbox.com/).

Met behulp van een tutorial op [YouTube](https://youtu.be/OySigNMXOZU) heb ik de API kunnen aanmaken en kunnen implementeren. Het fijne aan Mapbox is dat je deze tool kosteloos kunt gebruiken voor testing doeleinden. Alle informatie wordt door middel van <script> tags op de desbetreffende HTML pagina ingeladen. Vervolgens levert Mapbox stylesheets die ook hier ingeladen worden. Vanuit je persoonlijke account kun je een API key aan maken, deze gebruik je in het client-side JavaScript document, dit is ook de locatie waar je noteert wat de browser met de API moet doen en hoe het overkoepelende <div> element eruit moet komen te zien.

Zo heb ik hier progressive enhancement toegepast door de kaart standaard op de exacte locatie van de gebruiker in te zoomen, hiervoor is wel toestemming van de gebruiker nodig. Krijgt de applicatie geen toestemming of blokkeert de gebruiker zijn locatie sowieso dan zoomt de kaart automatisch in op het midden van Nederland.

Verder heb ik nog [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/guides/) toegevoegd, een extensie van Mapbox zodat de gebruiker routes kan plannen van A naar B. Hiervoor heb ik in de HTML pagina een apart script en een apart stylesheet ingeladen zodat de juiste informatie met de juist vormgeving wordt weergegeven.

#### Script en stylesheets
```html
<script src='https://api.mapbox.com/mapbox-gl-js/v2.3.1/mapbox-gl.js'></script>
<link href='https://api.mapbox.com/mapbox-gl-js/v2.3.1/mapbox-gl.css' rel='stylesheet' />

<script src="https://api.mapbox.com/mapbox-gl-js/plugins/mapbox-gl-directions/v4.1.0/mapbox-gl-directions.js"></script>
<link rel="stylesheet" href="https://api.mapbox.com/mapbox-gl-js/plugins/mapbox-gl-directions/v4.1.0/mapbox-gl-directions.css" type="text/css">

<div id="map"></div>
```

#### Functions en API
```js
mapboxgl.accessToken =
  "pk.eyJ1IjoibGFzZXJib3kiLCJhIjoiY2wxY3NnbHE0MGF3YTNkanB1ZzE4ZHB3dCJ9.SCPhw2B83qUYoIwjEa5kzw";

navigator.geolocation.getCurrentPosition(successLocation, errorLocation, {
  enableHighAccuracy: true,
});

function successLocation(position) {
  setupMap([position.coords.longitude, position.coords.latitude]);
}

function errorLocation() {
  setupMap([5.2793703, 52.2129919]);
}

function setupMap(center) {
  const map = new mapboxgl.Map({
    container: "map",
    style: "mapbox://styles/mapbox/streets-v11",
    center: center,
    zoom: 14,
  });

  const nav = new mapboxgl.NavigationControl();
  map.addControl(nav);

  var directions = new MapboxDirections({
	  accessToken: mapboxgl.accessToken
  })

  map.addControl(directions, "top-left")
}
```

## Progressive enhancement
Progressive Enhancement (PE) is het principe dat je de gebruiker een zo goed mogelijke ervaring probeert te geven met de nadruk op toegankelijkheid. Voorbeelden hiervan zijn: data dat pas wordt ingeladen op het moment dat de gebruiker een bepaalde scrol hoogte bereikt heeft, afbeeldingen van een lagere resolutie voor gebruikers met kleinere schermen zodat de content sneller geladen kan worden, een extern font wordt pas gerenderd wanneer het is ingeladen, het kan gebeuren dat het fallback font een fractie van een seconde in beeld komt, dit is te voorkomen met een het `await` element binnen een async JavaScript functie.

Het progressive enhancement onderdeel dat ik heb uitgewerkt is het pop-up menu, deze werkt met behulp van "statische" JavaScript. Als de gebruiker (om wat voor reden dan ook) geen gebruik kan maken van-/of geen toegang heeft tot JavaScript dan werkt dit pop-up menu niet meer. Om ook deze gebruikers tegemoet te komen, heb ik het settings icoon buiten de viewport geplaatst en met een class (die ik met JavaScript toevoeg) weer op de juiste plaats gezet. Op het moment dat de gebruiker geen JavaScript aan heeft staan, verdwijnt deze settings button en wordt de onderliggende a href zichtbaar, voor de gebruiker is er (los van de animatie) geen verschil zichtbaar. Het filter formulier (mijn hoofd feature) is nog steeds werkend omdat het server-side app.js document nog wel werkt.