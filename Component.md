Hier zijn de JavaScript componenten die ik in mijn matching applicatie ga gebruiken:
* Templates zodat ik bijvoorbeeld één profiel met HTML hoef aan te maken -en te stylen.
* DOM manipulatie, dit kan zowel client-side als server-side (server-side als het informatie van de database nodig heeft).

Om het slagingspercentage van de rijinstructeurs op te kunnen halen ga ik geen API's gebruiken, misschien lukt het mij om SVG files van het CBR te halen zodat deze percentage automatisch opgehaald kunnen worden en er door de instructeurs geen misbruik van gemaakt kan worden. De SVG methode kan zowel client-side als server-side, in dit geval zou ik voor client-side kiezen omdat de bestanden al op het internet staan en er geen database-connectie gemaakt hoeft te worden.

Als de gebruiker geen gebruik van JavaScript kan maken dan is de applicatie onbruikbaar omdat de profielen door middel van JavaScript worden ingeladen, de hoofd interactie valt dus weg. Ook kunnen de filterinstellingen niet meer gewijzigd worden aangezien deze van Javascript gebruik maken.

## Progressive enhancement
Progressive Enhancement (PE) is het principe dat je de gebruiker een zo goed mogelijke ervaring probeert te geven met de nadruk op toegankelijkheid. Voorbeelden hiervan zijn: data dat pas wordt ingeladen op het moment dat de gebruiker een bepaalde scrol hoogte bereikt heeft, afbeeldingen met een lagere resolutie voor gebruikers met kleine schermen zodat de content sneller geladen kan worden, een extern font wordt pas gerenderd wanneer het is ingeladen, het kan gebeuren dat het fallback font een fractie van een seconde in beeld komt, dit is te voorkomen met een het `await` element binnen een async JavaScript functie.

Het progressive enhancement onderdeel dat ik heb uitgewerkt is het pop-up menu, deze wordt werkt met behulp van "statische" JavaScript. Als de gebruiker (om wat voor reden dan ook) geen gebruik kan maken van-/of geen toegang heeft tot JavaScript dan werkt dit pop-up menu niet meer. Om ook deze gebruikers tegemoet te komen, heb ik de settings icon buiten de viewport geplaatst en met een class (die ik met JavaScript toevoeg) weer op de juiste plaats gezet. Op het moment dat de gebruiker geen JavaScript aan heeft staan, verdwijnt de settings button en wordt de onderliggende a href zichtbaar, voor de gebruiker is er (los van de animatie) geen verschil zichtbaar. Het filter formulier (mijn hoofd feature) is nog steeds werkend om dat het server-side app.js document nog wel werkt.

## Api