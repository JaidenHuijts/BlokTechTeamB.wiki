👩🏼‍💻****Application structure****
----

Binnen mijn applicatie heb je natuurlijk te maken met de client/server flow, wat gebeurt er voor en achter de 'schermen'. Ook wel met backend en frontend. Binnen mijn concept werk ik met de feature liken. Dit is dan ook het voornamelijkste doel wat behaald moet worden binnen mijn applicatie. Om dit doel te kunnen bereiken zal de gebruiker wat gaan doen, waar de server op zal gaan reageren.

Binnen onze webapplicatie zullen er behoorlijk wat interacties zijn met de server vanaf de clientside. Onze app heeft behoorlijk veel features dus ook veel interactie, ik zal hier per interactie aangeven wat de stappen zouden zijn


***


**Registreren**

De client-side stappen zouden kunnen zijn:

1. De gebruiker start de applicatie op.
2. De gebruiker vult zijn informatie in op een formulier
3. De gebruiker submit zijn formulier

De server-side stappen op deze acties zouden dan kunnen zijn:

1. De server opent de registreer pagina
2. De server slaat de formulierdata op in een database
3. De server rendered de profielpagina met deze informatie


***


**Liken**

De client-side stappen zouden kunnen zijn:

1. De gebruiker heeft zich geregistreerd
2. De gebruiker liked een (of meerdere) festivals
3. De gebruiker submit zijn keuzes

De server-side stappen op deze acties zouden dan kunnen zijn:

1. De server opent het overzicht met alle mogenlijke festivals
2. De server slaat de gelikte festivals op in de database
3. De server rendered de gelikete festivals op de profielpagina


***


**Filteren**

De client-side stappen zouden kunnen zijn:

1. De gebruiker gaat vanaf het profiel naar de filter pagina
2. De gebruiker vult zijn preferenties in
3. De gebruiker submit zijn preferenties

De server-side stappen op deze acties zouden dan kunnen zijn:

1. De server opent de filterpagina
2. De server slaat zijn preferenties op in de database
3. De server rendered de matching pagina met de filters toegepast op de content


***


**Matchen**

De client-side stappen zouden kunnen zijn:

1. De gebruiker gaat vanaf de filterpagina direct naar de matching pagina
2. De gebruiker klikt op het hartje wanneer hij/zij een goede match heeft gevonden
3. De gebruiker wordt terug gestuurd naar zijn profiel waar zijn/haar nieuwe match staat

De server-side stappen op deze acties zouden dan kunnen zijn:

1. De server opent de matchpagina 
2. De server geeft de gebruiker een aantal gefilterde profielen van andere gebruikers te zien
3. De server slaat de gematchete data op in de database en stuurd deze door naar de profiel pagina