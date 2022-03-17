Bij grote projecten is het verstandig om bij grote update steeds een versie te maken en per functionaliteit een branche aan te maken. Aangezien ik bij het individuele gedeelte nog niet samen heb gewerkt met andere studenten, heb ik nog niet met meerdere versies gewerkt. Van te voren was ik van plan om een tweede branch aan te maken zodat ik steeds alle updates eerst in mijn secondaire branch inlaad voordat ik ze commit op de main branch. Ook deze mogelijkheid heb ik voor nu overgeslagen omdat ik eerst lokaal had gecontroleerd of mijn nieuwe functionalisten werken, wel heb ik uitgezocht hoe je een update naar een andere branch dan pusht, standaard is dit de main branch (voorheen master).

Met `git add .` voeg je alle wijzigingen in één keer toe, je kunt er ook voor kiezen om alleen bepaalde wijzingen door te voeren.

voeg vervolgens een logische comment toe `git commit -m "Het liefst in het Engels zodat ook buitenlandse programmeurs kunnen begrijpen wat je hebt gewijzigd"`

Met `git push` voer je alle wijzingen door naar Github, en met `git push branch` kun je kiezen uit een branch die je hebt aangemaakt.