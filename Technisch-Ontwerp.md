Je technisch design bestaat uit beschrijvende teksten en ondersteunende images, schetsen of (UML)diagrammen waarmee je de verschillende technische oplossingen uitlegt. Denk aan hoe je bijvoorbeeld zorgt dat je online multiplayer kunt spelen. Of welke wiskundige oplossing of algoritmes je gaat gebruiken voor complexe mechanics. Denk ook aan een releaseplan voor de klant (Hoe moet de klant straks de game uitrollen?)

## Day Night Cycle System:

De Day and Night Cycle maakt gebruik van een scrollbar waarvan de waarde geleidelijk verandert op basis van tijd. Hierdoor kan de duur van een level visueel worden weergegeven. De totale tijdsduur van de cyclus is eenvoudig aan te passen via een variabele in het script.
Naast de voortgang van de scrollbar verandert ook de kleur van de balk gedurende de cyclus. Aan het begin van de dag heeft de balk een gele kleur, die langzaam overgaat naar blauw naarmate de tijd verstrijkt. Dit gebeurt met behulp van een kleurtransitie.
Op dit moment wordt hiervoor een eenvoudige placeholder-weergave gebruikt. In een latere fase kan deze visuele weergave worden vervangen door definitieve art, zonder dat de basisfunctionaliteit van het systeem aangepast hoeft te worden.

## Health System:

Het healthsysteem maakt gebruik van drie UI-images die de levens van de speler voorstellen in de vorm van hartjes (art wordt later toegevoegd).
De huidige hoeveelheid levens wordt bijgehouden in een variabele binnen het systeem. Wanneer de speler schade oploopt (momenteel getest via een input, zoals de spatiebalk), wordt deze waarde verminderd.
Bij elke verandering van het aantal levens wordt de UI bijgewerkt, zodat de speler direct visuele feedback krijgt over de resterende levens.
Daarnaast is er een basis opgezet voor een hit-effect met behulp van een particle system.

## Win and Lose Condition System:

De Win en Lose Condition bepaalt wanneer een level succesvol is afgerond of wanneer het opnieuw moet worden gestart.
De winconditie wordt geactiveerd wanneer de spelers het einde van het level bereiken, bijvoorbeeld doordat de dagtimer volledig is afgelopen. Hiervoor wordt gebruikgemaakt van een event-systeem.
De loseconditie wordt geactiveerd wanneer de spelers geen levens meer over hebben. Op dit moment wordt hiervoor een functie gebruikt die het level opnieuw start. Deze aanpak is bewust eenvoudig gehouden, zodat de basisfunctionaliteit eerst werkt. Later kan deze functie worden uitgebreid met bijvoorbeeld een lose-scherm.
Zowel de win- als loseconditie zijn zo opgezet dat ze in een later stadium eenvoudig aangepast of uitgebreid kunnen worden.

## Hook Touch Effect system:

Het Hook Touch Effect is geïmplementeerd door middel van een koppeling tussen de haak (hook), de speler en het health systeem.
Wanneer de speler in contact komt met een haak, wordt er via een collision-detectie een script aangeroepen. Dit script zorgt ervoor dat het particle effect wordt afgespeeld en dat het health systeem wordt geüpdatet.
Het particle effect wordt aangeroepen vanuit een apart script dat verantwoordelijk is voor het afspelen van visuele feedback bij schade. Hierdoor is het effect losgekoppeld van de gameplay logica en kan het later eenvoudig aangepast of vervangen worden.
De detectie van de hit gebeurt via de collider van de haak of speler. Zodra deze een interactie detecteert, wordt de damage logica uitgevoerd en het effect gestart.

## Player Input Systeem

Het Player Input systeem regelt hoe input van spelers vanaf hun telefoon wordt ontvangen, verwerkt en toegepast binnen de Unity game. Dit systeem maakt gebruik van een client-server architectuur waarbij input via een server wordt doorgestuurd naar de game.

Wanneer een speler een actie uitvoert op zijn telefoon (zoals bewegen of een knop indrukken), wordt deze input verstuurd naar de server in de vorm van een JSON-bericht. De server voegt hier een unieke playerId aan toe en stuurt het bericht door naar de Unity applicatie.

Binnen Unity wordt deze input ontvangen door de PhoneInputManager. Omdat netwerkverkeer op een andere thread binnenkomt, wordt de input eerst opgeslagen in een queue. In de Update() loop van Unity wordt deze queue uitgelezen, zodat de input veilig verwerkt kan worden op de main thread.

Na het uitlezen van de input wordt deze doorgestuurd naar de InputRouter. De InputRouter fungeert als een centraal punt dat bepaalt welk systeem de input moet verwerken. Dit is afhankelijk van de huidige staat van de game.

Wanneer de game zich in de lobby bevindt, wordt de input doorgestuurd naar de LobbyInputHandler. In deze situatie wordt de input gebruikt voor het besturen van een cursor en het interacten met UI-elementen, zoals het selecteren van een map of het klaarzetten van spelers.

Wanneer de game zich in de gameplay bevindt, wordt de input doorgestuurd naar de GameplayInputHandler. Deze handler vertaalt de input naar acties van de speler, zoals bewegen. De input wordt hierbij gekoppeld aan de juiste speler op basis van de playerId.

Door gebruik te maken van deze structuur wordt de input losgekoppeld van specifieke gameplay logica. Dit maakt het systeem flexibel en uitbreidbaar, omdat dezelfde input op verschillende manieren geïnterpreteerd kan worden afhankelijk van de context van de game.

## Main Menu System
Het main menu en lobby menu zijn opgezet als basis voor de uiteindelijke UI, waarbij de functionaliteit al werkt.
Het systeem bestaat uit twee hoofdonderdelen: het main menu en het lobby menu.

1. ## Main Menu
Het main menu bevat de volgende functionaliteiten:
2. ## Start Game knop
 * Opent het lobby menu waar spelers een level kunnen selecteren en een sessie kunnen starten.
3. ## Settings knop
*  Deze knop is momenteel nog niet geïmplementeerd en heeft nog geen functionaliteit.
4. ## Quit Game knop
*  Sluit de game af.
5. ## Lobby Menu
* In het lobbymenu kunnen spelers een level selecteren en deelnemen aan een speelsessie.
* Spelers kunnen kiezen uit 12 verschillende levels.
* Een speler kan via een QR-code deelnemen aan de lobby.
* Spelers die zijn aangesloten kunnen op een Ready knop drukken.
* Wanneer alle spelers klaar zijn en er een level is geselecteerd, kan de game starten.
6. ## Navigatie
* Er is een Back knop aanwezig waarmee de speler terug kan keren naar het main menu.
