Je technisch design bestaat uit beschrijvende teksten en ondersteunende images, schetsen of (UML)diagrammen waarmee je de verschillende technische oplossingen uitlegt. Denk aan hoe je bijvoorbeeld zorgt dat je online multiplayer kunt spelen. Of welke wiskundige oplossing of algoritmes je gaat gebruiken voor complexe mechanics. Denk ook aan een releaseplan voor de klant (Hoe moet de klant straks de game uitrollen?)

# Framework

## Player Input Systeem

Het Player Input systeem regelt hoe input van spelers vanaf hun telefoon wordt ontvangen, verwerkt en toegepast binnen de Unity game. Dit systeem maakt gebruik van een client-server architectuur waarbij input via een server wordt doorgestuurd naar de game.

Wanneer een speler een actie uitvoert op zijn telefoon (zoals bewegen of een knop indrukken), wordt deze input verstuurd naar de server in de vorm van een JSON-bericht. De server voegt hier een unieke playerId aan toe en stuurt het bericht door naar de Unity applicatie.

Binnen Unity wordt deze input ontvangen door de PhoneInputManager. Omdat netwerkverkeer op een andere thread binnenkomt, wordt de input eerst opgeslagen in een queue. In de Update() loop van Unity wordt deze queue uitgelezen, zodat de input veilig verwerkt kan worden op de main thread.

Na het uitlezen van de input wordt deze doorgestuurd naar de InputRouter. De InputRouter fungeert als een centraal punt dat bepaalt welk systeem de input moet verwerken. Dit is afhankelijk van de huidige staat van de game.

Wanneer de game zich in de lobby bevindt, wordt de input doorgestuurd naar de LobbyInputHandler. In deze situatie wordt de input gebruikt voor het besturen van een cursor en het interacten met UI-elementen, zoals het selecteren van een map of het klaarzetten van spelers.

Wanneer de game zich in de gameplay bevindt, wordt de input doorgestuurd naar de GameplayInputHandler. Deze handler vertaalt de input naar acties van de speler, zoals bewegen. De input wordt hierbij gekoppeld aan de juiste speler op basis van de playerId.

Door gebruik te maken van deze structuur wordt de input losgekoppeld van specifieke gameplay logica. Dit maakt het systeem flexibel en uitbreidbaar, omdat dezelfde input op verschillende manieren geïnterpreteerd kan worden afhankelijk van de context van de game.


# Mechanics

## Health System:

Het healthsysteem maakt gebruik van drie UI-images die de levens van de speler voorstellen in de vorm van hartjes (art wordt later toegevoegd).
De huidige hoeveelheid levens wordt bijgehouden in een variabele binnen het systeem. Wanneer de speler schade oploopt (momenteel getest via een input, zoals de spatiebalk), wordt deze waarde verminderd.
Bij elke verandering van het aantal levens wordt de UI bijgewerkt, zodat de speler direct visuele feedback krijgt over de resterende levens.
Daarnaast is er een basis opgezet voor een hit-effect met behulp van een particle system.

## Hook Drop Manager system:

Het Hook Drop Manager systeem is geïmplementeerd als een singleton die fungeert als centrale controller voor alle drop-aanvragen van haken. Dit systeem maakt gebruik van een queue om binnenkomende requests te beheren en een coroutine om deze requests in batches te verwerken.

Wanneer een haak wil droppen, roept deze een functie aan die zichzelf toevoegt aan de queue. Tegelijkertijd start of gebruikt het systeem een verwerkingsroutine die controleert hoeveel haken tegelijkertijd actief mogen zijn.

De manager houdt een lijst bij van haken die toestemming hebben gekregen om te droppen en een teller van het aantal actieve drops. Op basis van deze teller wordt bepaald wanneer nieuwe haken uit de queue mogen worden gehaald. Dit gebeurt in batches, waarbij maximaal een vooraf ingesteld aantal haken tegelijk wordt toegestaan.

Zodra een haak zijn drop heeft voltooid, roept deze een functie aan om dit te melden aan de manager. Hierdoor wordt de actieve teller verlaagd en kan de volgende groep haken worden verwerkt. Door gebruik te maken van een centrale queue en batch-verwerking wordt voorkomen dat meerdere haken tegelijk droppen en blijft de gameplay gecontroleerd en schaalbaar.

## Hook Touch Effect system:

Het Hook Touch Effect is geïmplementeerd door middel van een koppeling tussen de haak (hook), de speler en het health systeem.
Wanneer de speler in contact komt met een haak, wordt er via een collision-detectie een script aangeroepen. Dit script zorgt ervoor dat het particle effect wordt afgespeeld en dat het health systeem wordt geüpdatet.
Het particle effect wordt aangeroepen vanuit een apart script dat verantwoordelijk is voor het afspelen van visuele feedback bij schade. Hierdoor is het effect losgekoppeld van de gameplay logica en kan het later eenvoudig aangepast of vervangen worden.
De detectie van de hit gebeurt via de collider van de haak of speler. Zodra deze een interactie detecteert, wordt de damage logica uitgevoerd en het effect gestart.

## Hook Randomizer system:

Het Hook Randomizer systeem is geïmplementeerd door middel van een script dat direct gekoppeld is aan elke individuele haak in de scene. Dit script maakt gebruik van Unity’s Update loop en coroutines om zowel de continue beweging als de drop-logica te beheren.

De verticale en horizontale beweging worden berekend op basis van random gegenereerde snelheden en richtingen. Deze waarden worden bij de start van het object ingesteld en periodiek opnieuw bepaald. De positie van de haak wordt per frame geüpdatet en gecontroleerd om te zorgen dat deze binnen de vastgestelde grenzen blijft.

Wanneer de haak de bovenste positie bereikt, wordt er via een coroutine een drop-sequentie gestart. In deze sequentie wordt eerst een aanvraag gedaan bij het Hook Drop Manager systeem. Pas wanneer dit systeem toestemming geeft, gaat de haak verder met het uitvoeren van de drop.

Na de drop wordt de haak weer naar boven gestuurd en wordt een nieuwe cooldown ingesteld. Deze cooldown wordt willekeurig bepaald binnen een vooraf ingestelde range, zodat de timing van meerdere haken niet synchroon loopt. De combinatie van Update-gebaseerde beweging en coroutine-gebaseerde acties zorgt voor een duidelijke scheiding tussen continue logica en sequentiële events. 


(er is een refinement geweest kijk Hook fix)

## Snoekbaars Systeem

De Snoekbaars werkt via een spawner die gebruikmaakt van een timer. Deze timer bepaalt wanneer er een snoekbaars gespawned wordt.
De snoekbaars spawnt aan de linker- of rechterkant van het scherm, met een willekeurige hoogte (Y-positie) binnen de camera view. Hierdoor blijft de snoekbaars altijd zichtbaar voor de speler.
Zodra de snoekbaars gespawned is, wordt er een particle system afgespeeld van kleine vissen die wegzwemmen. Dit dient als visuele waarschuwing dat de snoekbaars eraan komt.
Na een korte delay beweegt de snoekbaars met hoge snelheid over het scherm. Spelers moeten deze ontwijken. Wanneer een speler geraakt wordt, verliest het team een leven via het health systeem.

## Bubbel Stream Systeem

Het bubbel stream systeem zorgt voor een obstakel dat de speler omhoog duwt wanneer deze zich in de stream bevindt. In tegenstelling tot andere obstakels veroorzaakt de bubbel stream geen damage, maar beïnvloedt het de beweging van de speler.
Het systeem is opgebouwd uit meerdere scripts die samenwerken om het spawnen en gedrag van de bubbel stream te regelen.

### Scripts:

BubbelStreamTimer

Dit script bepaalt wanneer er een bubbel stream gespawned wordt. Het gebruikt een coroutine met een willekeurige tijd tussen een minimum- en maximumwaarde. Na deze delay wordt de spawner aangeroepen.

BubbelStreamSpawner

Dit script is verantwoordelijk voor het spawnen van de bubbel stream:
* Berekent een willekeurige X-positie binnen de camera view
* Spawnt de bubbel stream onderaan het scherm
* Instantiate het bubbel stream prefab op de juiste positie

BubbelStream

Dit script regelt het gedrag van de bubbel stream:
* Detecteert of de speler zich in de stream bevindt via een trigger collider
* Past een opwaartse kracht toe op de speler via de Rigidbody2D
* Verwijdert zichzelf na een bepaalde tijd

## Hook Fix

De Hook Fix is gemaakt om de hooks minder voorspelbaar en uitdagender te maken. Op basis van feedback uit de playtest zijn de hooks aangepast zodat ze meer variatie hebben in snelheid, timing en het aantal hooks dat tegelijk kan vallen.
Het systeem is opgesplitst in meerdere scripts zodat elk script een duidelijke taak heeft.

SpawnHook
* Het SpawnHook script maakt de hooks aan op de verschillende starting points. Wanneer een hook gespawned wordt, krijgt het bijbehorende HookLine script direct het juiste startpunt mee.

HookLine
* Het HookLine script beheert de visuele lijn van de hook. De lijn beweegt mee met de hook en past zichzelf automatisch aan op basis van de afstand tussen de hook en het startpunt.

HookRandomizer
* Het HookRandomizer script regelt de beweging van de hooks. Dit script bepaalt:
* De verticale snelheid
* De horizontale beweging
* De random delay voor een drop
* Wanneer een hook naar beneden valt

Hierdoor voelen de hooks minder voorspelbaar aan.

HookDropManager
* Het HookDropManager script bepaalt hoeveel hooks tegelijk mogen vallen. Hierdoor kan de moeilijkheid van de gameplay beter gecontroleerd worden.

HookWarningIndecator
* Het HookWarningIndecator script toont een waarschuwing voordat een hook naar beneden valt, zodat spelers tijd hebben om te reageren.

Flexibiliteit
* De snelheid, timing en hoeveelheid hooks kunnen eenvoudig aangepast worden via variabelen in de Inspector. Daarnaast is het systeem opgesplitst in meerdere scripts zodat het makkelijker te onderhouden en uit te breiden is.

## Spear Systeem

Het spear systeem zorgt voor willekeurige speeraanvallen vanuit verschillende richtingen. De speren bewegen volgens een vaste aanvalscyclus waarbij ze eerst kort zichtbaar worden, vervolgens aanvallen en daarna weer verdwijnen.
Het systeem is opgebouwd uit meerdere onderdelen die samenwerken om het spawnen, bewegen en verwijderen van de speren te regelen.

Scripts:
SpearRandomizer

Dit script bepaalt welke speer gespawned wordt en beheert de volledige aanvalscyclus:

* Kiest willekeurig tussen een links→rechts of rechts→links speer
* Wacht eerst op een ingestelde startvertraging
* Spawnt de speer op de ingestelde toppositie
* Laat de speer eerst kort naar beneden bewegen (“peek”)
* Laat de speer daarna terug omhoog bewegen
* Speelt een geluid af voordat de aanval start
* Laat de speer volledig naar beneden bewegen richting het doel
* Laat de speer terug omhoog bewegen na de aanval
* Verwijdert de speer nadat de aanval voltooid is
* Herhaalt dit proces continu met een vertraging tussen aanvallen

## Bait Systeem


Het bait systeem zorgt voor een vallend object dat de speler kan verzamelen om extra health te krijgen. In tegenstelling tot gevaarlijke obstakels is de bait een positieve pickup die de speler beloont bij contact.

Het systeem bestaat uit twee scripts die samenwerken om de bait te spawnen en het gedrag ervan te regelen.

Scripts:
* BaitSpawner

Dit script is verantwoordelijk voor het periodiek spawnen van bait objecten:

* Start automatisch een spawn routine bij het begin van de game
* Spawnt continu bait met een vaste tijdsinterval (spawnDelay)
* Berekent een willekeurige X-positie binnen een minimum en maximum waarde
* Plaatst de bait op een vaste Y-spawn hoogte (spawnY)
* Instantiate het bait prefab in de scene
* Geeft een referentie van de PlayersHealth door aan de bait

* Bait

Dit script regelt het gedrag van de bait nadat deze gespawned is:

* Laat de bait constant naar beneden vallen met een vaste snelheid
* Verwijdert de bait wanneer deze onder een bepaalde Y-positie komt
* Detecteert collision met de speler via een trigger collider
* Controleert of het object de tag “Player” heeft
* Geeft de speler een extra hart via PlayersHealth
* Verwijdert zichzelf na interactie met de speler
* Gameplay gedrag
* Bait valt continu naar beneden
* Speler kan de bait oppakken door erdoorheen te bewegen
* Bij pickup krijgt de speler extra health
* Niet opgepakte bait verdwijnt automatisch buiten het scherm

# UI

## Main Menu System
Het main menu en lobby menu zijn opgezet als basis voor de uiteindelijke UI, waarbij de functionaliteit al werkt.
Het systeem bestaat uit twee hoofdonderdelen: het main menu en het lobby menu.
In het Main menu heb je de titel van de game, een startknop die je brengt naar het lobby menu, een settingsknop (Doet nog niks in deze versie), een Quit-gameknop om de game mee af te sluiten.

1. ## Lobby Menu
* In het lobbymenu kunnen spelers een level selecteren en deelnemen aan een speelsessie.
* Spelers kunnen kiezen uit 12 verschillende levels.
* Een speler kan via een QR-code deelnemen aan de lobby.
* Spelers die zijn aangesloten kunnen op een Ready knop drukken.
* Wanneer alle spelers klaar zijn en er een level is geselecteerd, kan de game starten.
* Er is een Back knop aanwezig waarmee de speler terug kan keren naar het main menu.

## Hook Warning Indicator system:

Het Hook Warning Indicator systeem is geïmplementeerd als een losstaand component dat via een referentie wordt aangeroepen door de Hook Randomizer. Dit script maakt gebruik van coroutines om de timing van de visuele feedback te beheren.

Wanneer de warning wordt gestart, instantieert het script een indicator prefab boven het scherm die overeenkomt met de X-positie van de haak. Deze indicator wordt opgeslagen in een referentie zodat deze tijdens runtime aangepast en verwijderd kan worden.

Tijdens de actieve fase van de warning wordt de positie van de indicator continu geüpdatet om synchroon te blijven met de horizontale beweging van de haak. Na een vooraf ingestelde tijd wordt de indicator automatisch verwijderd via de coroutine.

De duur van deze coroutine bepaalt direct wanneer de haak zal vallen, waardoor de visuele feedback en de gameplay timing aan elkaar gekoppeld zijn. Doordat het systeem volledig losstaat van de movement en drop logica, kan het eenvoudig aangepast worden zonder andere systemen te beïnvloeden.

## Day Night Cycle System:

De Day and Night Cycle maakt gebruik van een scrollbar waarvan de waarde geleidelijk verandert op basis van tijd. Hierdoor kan de duur van een level visueel worden weergegeven. De totale tijdsduur van de cyclus is eenvoudig aan te passen via een variabele in het script.
Naast de voortgang van de scrollbar verandert ook de kleur van de balk gedurende de cyclus. Aan het begin van de dag heeft de balk een gele kleur, die langzaam overgaat naar blauw naarmate de tijd verstrijkt. Dit gebeurt met behulp van een kleurtransitie.
Op dit moment wordt hiervoor een eenvoudige placeholder-weergave gebruikt. In een latere fase kan deze visuele weergave worden vervangen door definitieve art, zonder dat de basisfunctionaliteit van het systeem aangepast hoeft te worden.

# Audio

## Sound Manager

De Sound Manager is verantwoordelijk voor het afspelen van geluidseffecten in de game. Het systeem maakt gebruik van een centrale manager, zodat andere scripts makkelijk geluiden kunnen afspelen wanneer er een bepaalde gameplay actie gebeurt.
De Sound Manager gebruikt een AudioSource prefab als basis voor geluidseffecten. Wanneer er een geluid afgespeeld moet worden, wordt deze AudioSource geïnstantieerd op de positie van het object dat het geluid veroorzaakt.
Daarna wordt de juiste AudioClip ingesteld, het volume aangepast en het geluid afgespeeld. Wanneer de clip klaar is, wordt het tijdelijke audio-object automatisch verwijderd.

Werking
* Een script roept PlaySoundFXClip() aan.
* De Sound Manager maakt een tijdelijke AudioSource aan.
* De juiste AudioClip en volume worden ingesteld.
* Het geluid wordt afgespeeld.
* Na afloop van de clip wordt het audio-object verwijderd.

Flexibiliteit

Door dit systeem kunnen geluiden makkelijk worden toegevoegd aan verschillende objecten en events, zonder dat elk object een eigen volledige audio-opzet nodig heeft.

# Event triggers 
## Win and Lose Condition System:

De Win en Lose Condition bepaalt wanneer een level succesvol is afgerond of wanneer het opnieuw moet worden gestart.
De winconditie wordt geactiveerd wanneer de spelers het einde van het level bereiken, bijvoorbeeld doordat de dagtimer volledig is afgelopen. Hiervoor wordt gebruikgemaakt van een event-systeem.
De loseconditie wordt geactiveerd wanneer de spelers geen levens meer over hebben. Op dit moment wordt hiervoor een functie gebruikt die het level opnieuw start. Deze aanpak is bewust eenvoudig gehouden, zodat de basisfunctionaliteit eerst werkt. Later kan deze functie worden uitgebreid met bijvoorbeeld een lose-scherm.
Zowel de win- als loseconditie zijn zo opgezet dat ze in een later stadium eenvoudig aangepast of uitgebreid kunnen worden.




