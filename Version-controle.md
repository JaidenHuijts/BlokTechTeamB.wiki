🚶🏼‍♀️ ****Version Controle****
----

**Version controle.**
<br>Version controle kan je zien als een soort database, die voor jou elke wijziging die er is gemaakt bijhoudt. Je kan oudere versies terug halen, als een fout wordt gemaakt is dit geen probleem want dan kunnen de eerder gemaakte bestanden terug gehaald worden en hiermee ben je ook niet tot last bij eventuele andere teamleden.


**Git.**
<br>Om de version controle te kunnen laten werken maken wij gebruik van **Git**. Hiermee kunnen wij documenten 'opsturen' naar GitHub, je kan het zien als een soort open source version controle system. Door binnen GitHub Desktop een combinatie te maken van ```add``` (toevoegen van nieuwe updates), ```commit``` en ```push```, zorgen wij ervoor dat er nieuwe code op onze gezamenlijke GitHub te vinden is.

----

**Git strategies.**
<br>Het maken van commits is geheel persoonlijk. Het is daarbij wel handig om bepaalde afspraken binnen het groepje te maken en deze vooral echt na te komen. 

**Commit message.**
<br>Zoals ik net al beschreef is het goed om met jezelf afspraken te maken over wanneer je een commit doet. Zelf vind ik het handig om dit te doen als ik een hele dag aan mijn code heb gezeten, om dit dan te committen naar mijn GitHub. Zo zorg ik ervoor dat ik altijd mijn oudere versies terug kan halen als ik de dag erna een fout heb gemaakt die ik dan niet meer terug kan draaien.

Bij het schrijven van een commit message komen wel wat standaard regels kijken.
* Niet meer dan 50-75 tekens gebruiken (bij meer krijg je hier zelf een melding van ter herinnering).
* Onderwerp regel nooit afsluiten met een punt achter de zin.
* Gebruik een hoofdletter bij elke nieuwe regel, opsomming etc.
* Gebruik de gebiedende wijs in de onderwerpregel. 
* Gebruik het lichaam van je commit-bericht om uit te leggen wat en waarom vs. hoe?


**Cli**
<br>Om mijn werk te kunnen committen naar GitHub heb ik ervoor gekozen om mijn terminal te gebruiken. Waarom? Dit is de manier hoe ik hem heb aangeleerd en tot op heden nog steeds goed voor mij werkt, never change a winning team right?
Het stappenplan wat ik altijd gebruik binnen mijn terminal gaat als volgt:
1. Ga naar de juiste map met ```ls``` en ```cd```
1. Git add . (de punt om de gehele map mee te nemen, mocht je 1 document willen doen vervang je de . door de bestandsnaam)
1. Git commit -m 'hier komt de commit message, je aanpassing'
1. Git push