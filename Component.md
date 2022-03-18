Hier zijn de JavaScript componenten die ik in mijn matching applicatie ga gebruiken:
* Templates zodat ik bijvoorbeeld één profiel met HTML hoef aan te maken -en te stylen.
* DOM manipulatie, dit kan zowel client-side als server-side (server-side als het informatie van de database nodig heeft).

Om het slagingspercentage van de rijinstructeurs op te kunnen halen ga ik geen API's gebruiken, misschien lukt het mij om SVG files van het CBR te halen zodat deze percentage automatisch opgehaald kunnen worden en er door de instructeurs geen misbruik van gemaakt kan worden. De SVG methode kan zowel client-side als server-side, in dit geval zou ik voor client-side kiezen omdat de bestanden al op het internet staan en er geen database-connectie gemaakt hoeft te worden.

Als de gebruiker geen gebruik van JavaScript kan maken dan is de applicatie onbruikbaar omdat de profielen door middel van JavaScript worden ingeladen, de hoofd interactie valt dus weg. Ook kunnen de filterinstellingen niet meer gewijzigd worden aangezien deze van Javascript gebruik maken.