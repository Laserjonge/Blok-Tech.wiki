## Api
Een api (application programming interface) is een methode om tussen meerdere/verschillende websites/programma's/applicaties te communiceren. Vaak wordt api toegepast bij het overdragen van content/data of bij het implementeren daarvan. Veel gebruikte toepassingen zijn onder anderen: weerberichten, betaalverkeer, live sportuitslagen, producten op vergelijkingssites, social media berichten en fonts.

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

## Progressive enhancement
Progressive Enhancement (PE) is het principe dat je de gebruiker een zo goed mogelijke ervaring probeert te geven met de nadruk op toegankelijkheid. Voorbeelden hiervan zijn: data dat pas wordt ingeladen op het moment dat de gebruiker een bepaalde scrol hoogte bereikt heeft, afbeeldingen van een lagere resolutie voor gebruikers met kleinere schermen zodat de content sneller geladen kan worden, een extern font wordt pas gerenderd wanneer het is ingeladen, het kan gebeuren dat het fallback font een fractie van een seconde in beeld komt, dit is te voorkomen met een het `await` element binnen een async JavaScript functie.

Het progressive enhancement onderdeel dat ik heb uitgewerkt is het pop-up menu, deze werkt met behulp van "statische" JavaScript. Als de gebruiker (om wat voor reden dan ook) geen gebruik kan maken van-/of geen toegang heeft tot JavaScript dan werkt dit pop-up menu niet meer. Om ook deze gebruikers tegemoet te komen, heb ik het settings icoon buiten de viewport geplaatst en met een class (die ik met JavaScript toevoeg) weer op de juiste plaats gezet. Op het moment dat de gebruiker geen JavaScript aan heeft staan, verdwijnt deze settings button en wordt de onderliggende a href zichtbaar, voor de gebruiker is er (los van de animatie) geen verschil zichtbaar. Het filter formulier (mijn hoofd feature) is nog steeds werkend omdat het server-side app.js document nog wel werkt.