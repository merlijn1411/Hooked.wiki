Je technisch design bestaat uit beschrijvende teksten en ondersteunende images, schetsen of (UML)diagrammen waarmee je de verschillende technische oplossingen uitlegt. Denk aan hoe je bijvoorbeeld zorgt dat je online multiplayer kunt spelen. Of welke wiskundige oplossing of algoritmes je gaat gebruiken voor complexe mechanics. Denk ook aan een releaseplan voor de klant (Hoe moet de klant straks de game uitrollen?)

Day Night Cycle System:

De Day and Night Cycle maakt gebruik van een scrollbar waarvan de waarde geleidelijk verandert op basis van tijd. Hierdoor kan de duur van een level visueel worden weergegeven. De totale tijdsduur van de cyclus is eenvoudig aan te passen via een variabele in het script.
Naast de voortgang van de scrollbar verandert ook de kleur van de balk gedurende de cyclus. Aan het begin van de dag heeft de balk een gele kleur, die langzaam overgaat naar blauw naarmate de tijd verstrijkt. Dit gebeurt met behulp van een kleurtransitie.
Op dit moment wordt hiervoor een eenvoudige placeholder-weergave gebruikt. In een latere fase kan deze visuele weergave worden vervangen door definitieve art, zonder dat de basisfunctionaliteit van het systeem aangepast hoeft te worden.

Health System:

Het healthsysteem maakt gebruik van drie UI-images die de levens van de speler voorstellen in de vorm van hartjes (art wordt later toegevoegd).
De huidige hoeveelheid levens wordt bijgehouden in een variabele binnen het systeem. Wanneer de speler schade oploopt (momenteel getest via een input, zoals de spatiebalk), wordt deze waarde verminderd.
Bij elke verandering van het aantal levens wordt de UI bijgewerkt, zodat de speler direct visuele feedback krijgt over de resterende levens.
Daarnaast is er een basis opgezet voor een hit-effect met behulp van een particle system.

Win and Lose Condition System:

De Win en Lose Condition bepaalt wanneer een level succesvol is afgerond of wanneer het opnieuw moet worden gestart.
De winconditie wordt geactiveerd wanneer de spelers het einde van het level bereiken, bijvoorbeeld doordat de dagtimer volledig is afgelopen. Hiervoor wordt gebruikgemaakt van een event-systeem.
De loseconditie wordt geactiveerd wanneer de spelers geen levens meer over hebben. Op dit moment wordt hiervoor een functie gebruikt die het level opnieuw start. Deze aanpak is bewust eenvoudig gehouden, zodat de basisfunctionaliteit eerst werkt. Later kan deze functie worden uitgebreid met bijvoorbeeld een lose-scherm.
Zowel de win- als loseconditie zijn zo opgezet dat ze in een later stadium eenvoudig aangepast of uitgebreid kunnen worden.

Hook Touch Effect system:

Het Hook Touch Effect is geïmplementeerd door middel van een koppeling tussen de haak (hook), de speler en het health systeem.
Wanneer de speler in contact komt met een haak, wordt er via een collision-detectie een script aangeroepen. Dit script zorgt ervoor dat het particle effect wordt afgespeeld en dat het health systeem wordt geüpdatet.
Het particle effect wordt aangeroepen vanuit een apart script dat verantwoordelijk is voor het afspelen van visuele feedback bij schade. Hierdoor is het effect losgekoppeld van de gameplay logica en kan het later eenvoudig aangepast of vervangen worden.
De detectie van de hit gebeurt via de collider van de haak of speler. Zodra deze een interactie detecteert, wordt de damage logica uitgevoerd en het effect gestart.
