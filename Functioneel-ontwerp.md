# Functioneel ontwerp

# Framework

## Multiplayer / movement input

1. Overzicht van het systeem, de game bestaat uit drie onderdelen:

   Unity game (hoofdscherm)

   Webcontroller (telefoon)

   Server (verbindt alles)

   Spelers verbinden via een QR-code en gebruiken hun telefoon als controller.

2. Movement (Beweging van spelers)
2.1 Doel

   Spelers moeten hun character kunnen besturen via hun telefoon.

2.2 Functionaliteit
   Bewegen met joystick 
   Interacties via knoppen (bijv. springen)
   Realtime input verwerking

2.3 Werking
   Speler gebruikt joystick of knop op telefoon
   Telefoon stuurt input naar server
   Server stuurt input door naar Unity
   Unity verwerkt input en beweegt het juiste character

2.4 Randvoorwaarden
   Input moet realtime verwerkt worden
   Elke speler bestuurt alleen zijn eigen character
   Input mag niet vertragen of verloren gaan

3. Multiplayer Systeem
3.1 Doel

   Meerdere spelers (max 4) kunnen tegelijk deelnemen aan de game.

3.2 Functionaliteit
   Maximaal 4 spelers
   Verbinden via QR-code
   Automatisch player aanmaken
   Player verwijderen bij disconnect

3.3 Flow (Activity)
   Game start
   QR-code wordt getoond
   Speler scant QR-code
   Speler opent controller
   Speler wordt verbonden
   Player wordt gespawned in Unity

3.4 Disconnect gedrag
   Als speler disconnect:
   Server detecteert dit
   Unity verwijdert player uit de scene

4. Server Systeem
4.1 Doel

   De server regelt de communicatie tussen alle onderdelen.

4.2 Functionaliteit
   Verwerken van connecties
   Toekennen van playerId
   Doorsturen van input
   Beheren van spelers

4.3 Client types
   Unity (ontvangt data)
   Controller (stuurt input)

5. Activity Diagram (tekstueel)

```mermaid

flowchart TD
    A[📱 Player opent telefoon] --> B[🌐 Verbind met server]
    B --> C[🧠 Server registreert speler]
    C --> D[🎮 Unity ontvangt player_joined]
    D --> E[👤 Player wordt gespawned]
    E --> F[🎯 Player stuurt input]
    F --> G[⚙️ Unity verwerkt input]
```
## InputRouter Systeem

De InputRouter is een centraal systeem binnen de Unity applicatie dat verantwoordelijk is voor het verwerken en doorsturen van alle binnenkomende input van spelers.

Wanneer een speler een actie uitvoert op zijn telefoon, wordt deze input via de server doorgestuurd naar de Unity game. De PhoneInputManager ontvangt deze input en geeft deze door aan de InputRouter.

De InputRouter bepaalt vervolgens welk onderdeel van de game de input moet verwerken. Dit is afhankelijk van de huidige staat van de game, zoals de lobby of de gameplay.

In de lobby wordt de input gebruikt voor het bedienen van de gebruikersinterface, zoals het bewegen van een cursor en het selecteren van knoppen. Tijdens de gameplay wordt dezelfde input gebruikt om de characters van spelers aan te sturen.

Door gebruik te maken van de InputRouter kan dezelfde input op verschillende manieren worden geïnterpreteerd, afhankelijk van de context van de game. Dit zorgt voor een flexibele en schaalbare structuur.

```mermaid
flowchart TD
    A[📱 Telefoon Input] --> B[🌐 Server]
    B --> C[🎮 PhoneInputManager]
    C --> D[🧠 InputRouter]
    D --> E[🖥️ Lobby]
    D --> F[🎮 Gameplay]
```

## Save System
Het save system slaat belangrijke data op die we gebruiken te bepalen wie welk character is en hoeveel levels je hebt ontgrendeld. 

Eerst als je de Lobby bent ingegaan slaat die het automatisch op. Wat die precies opslaat per player is de ID op en de index. Vervolgens als iedereen is aangesloten en er klaar voor zijn gaan ze het level starten. Eerst gaat de PlayerLoader script checken hoeveel player er mee doen via het FileManager script. 

Als eerste checkt die hoeveel ermee doen geeft die het door aan de PlayerManager. Als tweede gaat die iedere speler zijn eigen character geven dat die aanroept in het CharacterDataBase. tegelijkertijd geeft die iedere instantiated player een eigen id mee van de FileManager zodat de als je beweegt die precies weet wie welke character is. Dan start het spel en kan iedereen spelen. 

Als laatste als je het level hebt gewonnen dan ga je terug naar het hoofdmenu tegelijkertijd geeft die een seintje dat die het volgende level moet gaan unlocken en oplsaan. Dan kom je terug in het menu en kan je het volgende level starten. 

```mermaid

classDiagram

class GameFile{
   + int UnlockedLevel;
   + List<ExternalFiles> PlayerInfo
   - Dictionary<string, ExternalVariabels> dict 
   
   + BuildDictionary()
   + AddPlayer(string id, ExternalVariables playerCharacter)
   + DeleteAllPlayers()
   + AddUnlockedLevels(int unlockedLevels)
}

class FileManager{
   - GmaeFIle saveGameFile
   - bool isLobby

   + WritePlayer(int key, ExternalVariables playerCharacter)
   + RemoveAllPlayer()
   + WriteUnlockedLevels(int level)
   + static SaveToJson(GameFile gameFile)
}

class CharacterDatabase{
   - private List<Gameobject> characters

   + Gameobject GetByIndex(int index)
}

class PlayerLoader{
   - PlayerManager playerManager
   - GameFile _saveGameFile
   
   - Start()
   - LoadPlayers()
}

GameFile--> FileManager: Opslaan naar data.json.
FileManager--> PlayerLoader : Geeft aan hoeveel players die moet spawne.
PlayerLoader--> PlayerManager : Geeft door om players in te laden.
PlayerManager--> CharacterDatabase : pakt de index van iedere speler en pakt de juist character ervoor.
WinEvenet--> FileManager: update hoeveel levels je hebt unlocked. 
```

## Player & Team Movement

Player Movement. Na dat je de Input hebt gegeven vanaf je telefoon met de joystick geeft die het door aan de PlayerMovement.cs. Dan kan je bewegen door de hele scene. Omdat je in een plastic zak zit moet je je kunnen navigeren daarin. 

Team Movement. Het is mogelijk om in je eentje 1 kant op te bewegen maar, het is dan niet mogelijk om alle obstakels op tijd te vermijden. Hoe je dat wel doet is dat samen. Door samen dezelfde kant op te bewegen ga je veel sneller en dan is het wel mogelijk om de obstakels te ontwijken. 

Om zoveel mogelijk ruimte te gebruiken in de zak heb ik een Shape Edge Collider 2D script gemaakt dat dat doet. ik maak gebruik van een Edge Collider 2D en dat als je twee verschillende object dat gebruiken triggeren ze niet daarom, heb ik het later converten naar een Polygon collider. Dat werkt wel. 

Dit werkt ook voor op de camera's als borders. 

```mermaid
classDiagram
direction LR

class GameplayInputHandler{
    + PlayerManager playerManager
    + HandleInput(string playerId, string action, float x = 0f, float y = 0f)
}

class PlayerManager{
    + HandlePlayerInput(string playerId, string action, float x = 0f, float y = 0f)
    + SpawnPlayer(string playerId)
    + RemovePlayer(string playerId)
}

class PlayerMovement{
    - float speed
    - float stepSize = 1f

    + MoveWithJoystick(float x, float y)
    
}

GameplayInputHandler --> PlayerManager : Geeft input van telefoon naar unity
PlayerManager --> PlayerMovement: Geeft Input naar de player
```

```mermaid
classDiagram
direction LR

class ShapeEdgeCollider2D {
    - SpriteRenderer charRenderer
    - float daius = 0.05f 
    - bool needsConvert
    - EdgeCollider2D _edgeCollider2D
    - Camera _camera   

    - CreateShape()
    - CreateShape(Camera)
    - ConvertCollider()
}

class ConvertCollider {
    + Convert(EdgeCollider2D edge)

    - ScaleInwards(Vector2[] points, float scale)
}

ShapeEdgeCollider2D --> ConvertCollider : zorgt ervoor om te converte naar polygon collider

```

## Lobby Systeem

De lobby is de wachtruimte waarin spelers samenkomen voordat de game start. Wanneer spelers verbinding maken met de game via de QR-code, worden zij toegevoegd aan de lobby.

De eerste speler die de lobby betreedt, wordt automatisch aangewezen als host. De host heeft extra functionaliteiten, zoals het bedienen van een cursor om menu-opties te selecteren, bijvoorbeeld het kiezen van een map of het starten van de game.

Elke speler in de lobby heeft een ‘ready’ status. Spelers kunnen zichzelf op ‘ready’ zetten via hun telefoon. Deze status wordt visueel weergegeven in de lobby, zodat alle spelers kunnen zien wie klaar is.

De game kan alleen gestart worden wanneer alle spelers de status ‘ready’ hebben. Indien één of meerdere spelers nog niet klaar zijn, kan de host de game niet starten.

Wanneer een speler de lobby verlaat, wordt deze automatisch verwijderd uit de spelerslijst en wordt de lobby opnieuw geüpdatet.


# Mechanics

## Health System:

Het Health Systeem regelt het aantal levens dat de spelers tijdens een level hebben. Aan het begin van het level start het team met drie levens.
Wanneer een speler geraakt wordt door een obstakel, verliest het team één leven. Het huidige aantal levens wordt visueel weergegeven in de UI, zodat spelers kunnen zien hoeveel levens er nog over zijn.
Naast het verminderen van levens geeft het systeem ook directe feedback wanneer schade wordt ontvangen. Dit gebeurt met behulp van een visueel hit-effect, zodat duidelijk is dat er damage is genomen.
```mermaid
classDiagram
class PlayersHealth {
    - Image[] heartsAliveImages
    - Image[] heartsDeadImages
    - int damage
    - int hearts

    - Start()
    + TakingDamage()
    - UpdateUI()
    - PlayerHaveDied()
}
```

## Hook Drop Manager:

De Hook Drop Manager regelt hoeveel haken tegelijkertijd mogen droppen. Wanneer een hook een drop aanvraagt, wordt deze niet direct uitgevoerd, maar gecontroleerd op basis van een limiet.

Het systeem houdt bij hoeveel haken momenteel actief aan het droppen zijn (_currentDrops). Dit aantal mag nooit hoger zijn dan een random gekozen maximum (_currentMaxDrops), dat telkens opnieuw wordt bepaald binnen een bereik (minDrops tot maxDrops).

Wanneer het maximale aantal actieve drops bereikt is, worden nieuwe aanvragen tijdelijk uitgesteld totdat er ruimte vrijkomt. Zodra een hook klaar is met droppen, wordt de teller verlaagd en kan een nieuwe drop worden toegestaan.

Dit systeem zorgt voor:

gecontroleerde pacing van gameplay
voorkomen van te veel gelijktijdige acties
variatie in moeilijkheid door random max per batch
betere speelbaarheid en leesbaarheid van de game
```mermaid

classDiagram
class HookDropManager {
    + static HookDropManager Instance

    - int _currentDrops
    - int minDrops
    - int maxDrops
    - int _currentMaxDrops

    - void Awake()
    - void Start()

    + IEnumerator RequestDrop()
    + void DropFinished()
}
```

## Hook Touch Effect:

Het Hook Touch Effect regelt wat er gebeurt wanneer een speler een haak raakt tijdens het level.
Wanneer een speler contact maakt met een haak, verliest het team één leven. Tegelijkertijd wordt er een particle effect afgespeeld, zodat spelers direct visuele feedback krijgen dat er schade is ontvangen.
Dit systeem zorgt ervoor dat aanraking met een haak negatieve gevolgen heeft en maakt voor spelers duidelijk dat obstakels vermeden moeten worden. Het effect ondersteunt daarmee zowel de gameplay als de feedback naar de speler.
```mermaid
classDiagram
class HookTouchEffect {
    - PlayersHealth playersHealth
    - ParticleSystem hitEffect

    - OnTriggerEnter2D(Collider2D collision)
}

class PlayersHealth {
    + TakingDamage()
}

class ParticleSystem

HookTouchEffect --> PlayersHealth : deals damage
HookTouchEffect --> ParticleSystem : spawns effect
```

## Hook Randomizer:
De Hook Randomizer regelt het gedrag en de beweging van de haken in het level. Elke haak beweegt zowel verticaal als horizontaal binnen ingestelde grenzen, waarbij snelheid en richting willekeurig worden bepaald. Hierdoor ontstaat er variatie in het patroon van de haken en blijft de gameplay onvoorspelbaar.

Wanneer een haak de bovenkant bereikt, wacht deze eerst een korte periode voordat hij naar beneden beweegt. Tijdens deze wachttijd wordt een warning indicator getoond, zodat spelers kunnen anticiperen op het gevaar. Na het tonen van deze indicator beweegt de haak naar beneden en vormt zo een obstakel dat spelers moeten ontwijken.

Daarnaast zorgt het systeem ervoor dat haken voldoende afstand van elkaar houden, zodat overlapping wordt voorkomen. Ook wordt er een cooldown toegepast tussen de bewegingen, waardoor haken niet constant op en neer bewegen. Dit draagt bij aan een gebalanceerde en eerlijke gameplay-ervaring.

```mermaid

flowchart TD
    A[🎬 Start Hook] --> B[🎲 Random Speed & Direction]
    B --> C[⬆️ Beweeg omhoog]
    C --> D{🔝 Boven bereikt?}
    
    D -- ❌ Nee --> C
    D -- ✅ Ja --> E[⏳ Start DropRoutine]

    E --> F[📋 Wacht op Drop Manager]
    F --> G[⚠️ Toon Warning Indicator]
    G --> H[⏱️ Wacht tot indicator klaar is]
    H --> I[⬇️ Start naar beneden bewegen]

    I --> J{📍 Onder bereikt?}
    J -- ❌ Nee --> I
    J -- ✅ Ja --> K[📢 Notify Drop Manager]

    K --> L[🔄 Reset cooldown]
    L --> M[🎯 Kies nieuwe richting]
    M --> C
```



## Hook Fix

De Hook Fix is gemaakt op basis van feedback die is ontvangen tijdens de playtest. Uit de feedback bleek dat de hooks voorspelbaar aanvoelden. Daarom zijn de hooks aangepast zodat ze meer variatie hebben in snelheid, timing en het aantal hooks dat tegelijk kan verschijnen.
Door deze aanpassingen wordt de gameplay minder voorspelbaar en uitdagender voor de spelers. Spelers moeten beter opletten en sneller reageren op de hooks die verschijnen.

Daarnaast is het systeem voor developers overzichtelijker gemaakt door de functionaliteit op te splitsen in meerdere scripts. Hierdoor is het systeem makkelijker te onderhouden en later uit te breiden.

```mermaid

classDiagram
class SpawnHook {
    - GameObject[] startingPoints
    - GameObject hook
    - Start()
}

class HookLine {
    - GameObject linePrefab
    - Transform hookTop
    - Transform lineStart
    - GameObject _lineInstance
    - Transform _lineTransform
    - SpriteRenderer _lineRenderer
    - float _lineWidth

    - Start()
    - Update()
    + SetLineStart(Transform startPoint)
    - UpdateLine()
}

class HookRandomizer {
    - float minSpeed
    - float maxSpeed
    - float minY
    - float maxY
    - float warningDuration
    - float horizontalRange
    - float horizontalSpeedMin
    - float horizontalSpeedMax
    - float minRandomDropDelay
    - float maxRandomDropDelay

    - float _verticalSpeed
    - float _verticalDirection
    - Vector3 _startPos
    - Vector3 _horizontalTarget
    - float _horizontalSpeed
    - bool _isWaiting
    - bool _isDropping
    - HookWarningIndecator _warning

    - Start()
    - Update()
    - HookRandomFacing()
    - Move()
    - DropRoutine()
    - ChooseNewHorizontalTarget()
}

class HookDropManager {
    + Instance
    + RequestDrop()
    + DropFinished()
}

class HookWarningIndecator {
    + RefreshIndicatorAt(float x)
    + ShowWarning(float duration)
}

SpawnHook --> HookLine : sets line start
SpawnHook --> HookRandomizer : instantiates hook
HookLine --> SpriteRenderer : updates line
HookRandomizer --> HookDropManager : requests drop
HookRandomizer --> HookWarningIndecator : controls warning

```

## Snoekbaars (Obstacle)

De Snoekbaars is een nieuw obstakel dat wordt geïntroduceerd in level 2. In tegenstelling tot de haken, die van boven naar beneden bewegen, komt de snoekbaars vanaf de linker- of rechterkant van het scherm.
Voordat de snoekbaars verschijnt, wordt er een visuele indicator getoond. Deze bestaat uit kleine vissen die snel wegzwemmen vanaf de kant waar de snoekbaars vandaan zal komen. Hierdoor krijgen spelers een korte waarschuwing en tijd om te reageren.
Na deze indicator beweegt de snoekbaars met hoge snelheid over het scherm. Spelers moeten deze ontwijken. Wanneer een speler geraakt wordt door de snoekbaars, verliest het team een leven.
Dit systeem voegt extra variatie en uitdaging toe aan de gameplay, doordat spelers rekening moeten houden met meerdere richtingen van gevaar.

```mermaid
classDiagram
class SnoekbaarTimer {
    - float maxTime
    - float minTime
    - SpawnSnoekbaar _spawnSnoekBaarScript
    - Start()
    - RandomStartRoutine()
}

class SpawnSnoekbaar {
    + bool SpawnLeft
    - GameObject snoekbaar
    - PlayersHealth hookTouchEffect
    + SpawningSnoekbaar()
}

class Snoekbaar {
    - ParticleSystem scaredFishesEffectLeft
    - ParticleSystem scaredFishesEffectRight
    - float ShootSnoekbaarTime
    - float snoekbaarSpeed
    - float destroySnoekbaar
    - SpawnSnoekbaar _snoekbaarScript
    - bool _isMoving
    - float _moveDirection
    + SetSnoek(SpawnSnoekbaar snoekbaar)
    - Start()
    - Update()
    - ShootSnoekbaarRoutine()
    - MoveSnoekbaar()
}

class HookTouchEffect {
    + SetHealth(PlayersHealth playersHealth)
}

class PlayersHealth

SnoekbaarTimer --> SpawnSnoekbaar : calls spawn
SpawnSnoekbaar --> Snoekbaar : instantiates
SpawnSnoekbaar --> HookTouchEffect : sets health
SpawnSnoekbaar --> PlayersHealth : uses
Snoekbaar --> SpawnSnoekbaar : reads SpawnLeft
```


## Bubbel Stream 

De Bubbel Stream is een obstakel dat de zak met spelers omhoog duwt wanneer deze in contact komt met de stream.
Wanneer de speler zich in de bubbel stream bevindt, wordt deze continu omhoog bewogen. Hierdoor kunnen spelers de controle over hun positie verliezen en moeten zij actief tegen de stroming in bewegen om eruit te komen.
De bubbel stream verschijnt op willekeurige momenten in het level. Deze spawnt altijd onderaan het scherm, maar de horizontale positie (X-as) wordt willekeurig bepaald binnen de zichtbare camera.
De sterkte van de bubbel stream is instelbaar via een force-waarde, waardoor de moeilijkheid van de mechanic aangepast kan worden. Daarnaast kan ook de spawnfrequentie aangepast worden via een timer.

```mermaid
classDiagram
class BubbelStreamTimer {
    - float maxTime
    - float minTime
    - BubbelStreamSpawner _bubbelStreamSpawnerScript
    + Start()
    - RandomStartRoutine()
}

class BubbelStreamSpawner {
    - GameObject bubbelStream
    + SpawnBubbelStream()
}

class BubbelStream {
    - float bubbleForce
    - float DestroyStreamTime
    - OnTriggerStay2D(Collider2D other)
}

class Rigidbody2D

BubbelStreamTimer --> BubbelStreamSpawner : calls spawn
BubbelStreamSpawner --> BubbelStream : instantiates
BubbelStream --> Rigidbody2D : applies upward force
```

## Spear Randomizer:


De Spear Randomizer beheert het willekeurig spawnen en bewegen van speren binnen de game. Het systeem kiest telkens willekeurig tussen een linker-naar-rechts of rechter-naar-links aanvalspatroon.

Elke speer doorloopt een vaste sequence van bewegingen:

Spawn bovenaan
Langzaam “peek” moment richting speler
Terug omhoog
Korte wachttijd
Snelle aanval naar beneden
Terug omhoog en verwijderen

Door deze aanpak krijgt de speler eerst een waarschuwing voordat de echte aanval plaatsvindt. Dit verhoogt de leesbaarheid van de gameplay en voorkomt onverwachte of oneerlijke aanvallen.

Het systeem gebruikt physics-based movement via een Rigidbody2D om soepele bewegingen te creëren.



```mermaid
classDiagram

class SpearRandomizer {
    - SpearData leftToRight
    - SpearData rightToLeft

    - float downSpeed
    - float upSpeed

    - float peekTime
    - float waitTime
    - float delayBetweenSpawns
    - float startDelay

    - AudioClip SpearSound

    - float _speed
    - GameObject _currentSpear
    - Rigidbody2D _rigidbody

    - void Start()

    - IEnumerator RunLoop()
    - IEnumerator HandleSpear(SpearData spearData)
    - IEnumerator MoveTo(Vector2 targetPosition)

    - void StopMovement()
}

class SpearData {
    + GameObject Prefab
    + Transform Top
    + Transform BottomTarget
    + float RotationZ
}

```
```mermaid
flowchart TD

A[⏳ Start Delay] --> B[🎲 Kies random spear direction]

B --> C[🗡️ Spawn Spear]

C --> D[⬇️ Move naar Peek Position]

D --> E[⏸️ Wacht Peek Time]

E --> F[⬆️ Move terug omhoog]

F --> G[⏸️ Wacht]

G --> H[🔊 Play Attack Sound]

H --> I[⚡ Fast Attack naar beneden]

I --> J[⏸️ Wacht]

J --> K[⬆️ Return omhoog]

K --> L[🗑️ Destroy Spear]

L --> M[🔁 Herhaal Loop]

```

## BaitSpawner: 

De BaitSpawner is verantwoordelijk voor het periodiek spawnen van bait pickups in de gamewereld. Het systeem gebruikt een continue loop om op vaste tijdsintervallen nieuwe bait te genereren.

Elke spawn krijgt een willekeurige X-positie binnen een vooraf bepaalde range. De Y-positie blijft vast. Na het spawnen wordt een referentie naar PlayersHealth doorgegeven zodat de bait de speler kan genezen bij interactie.

```mermaid
classDiagram

class BaitSpawner {
    - GameObject baitPrefab
    - PlayersHealth playersHealth

    - float spawnDelay
    - float minX
    - float maxX
    - float spawnY

    + void Start()
    - IEnumerator SpawnRoutine()
    - void SpawnBait()
}

class Bait {
    - float fallSpeed
    - float destroyY
    - PlayersHealth _playersHealth

    + void SetHealth(PlayersHealth health)
    - void Update()
    - void OnTriggerEnter2D(Collider2D other)
}

class PlayersHealth {
    + void AddHeart()
}

BaitSpawner --> Bait : spawns
BaitSpawner --> PlayersHealth : passes reference
Bait --> PlayersHealth : heals player

````

## bait: 
De Bait is een vallend pickup object dat de speler kan verzamelen om health te herstellen. Het object beweegt automatisch naar beneden en wordt verwijderd wanneer het buiten het speelveld valt of wanneer de speler het oppakt.

Bij collision met de speler wordt de PlayersHealth geüpdatet en krijgt de speler een extra hart.

```mermaid
flowchart TD

A[Spawned Bait] --> B[Move Down]

B --> C{Below destroyY?}

C -- Yes --> D[Destroy Bait]

C -- No --> E{Hit Player?}

E -- Yes --> F[AddHeart]
F --> G[Destroy Bait]

E -- No --> B

```

# UI

## Timer system:

De timer word gebruikt die aangeeft hoeveel tijd je overhebt. Wanneer deze timer is afgelopen, eindigt de dag en wordt het level voltooid.
De timer wordt visueel weergegeven in de vorm van een balk in de UI. Deze balk loopt geleidelijk leeg, zodat de speler kan zien hoeveel tijd er nog over is.
Het doel van dit systeem is om de speler inzicht te geven in de resterende speeltijd en een duidelijk eindpunt van het level te creëren.
```mermaid
classDiagram
class DayNightCycle {
    - float cycleDuration
    - Color startColor
    - Color endColor

    - Image _image
    - Scrollbar _scrollBar
    - float _timer
    - bool _hasTriggered

    + Start()
    + Update()
    - UpdateScroller()
}
```


## Hook Warning Indicator:

De Hook Warning Indicator toont visuele waarschuwingen op de grond voordat een hook naar beneden valt. Dit systeem helpt de speler om te anticiperen op gevaar en maakt de gameplay leesbaarder en eerlijker.

Wanneer een hook een drop voorbereidt, wordt een indicator prefab gespawned op de X-positie van de hook, op een vaste Y-positie (de grondlijn). Deze indicator blijft zichtbaar voor een bepaalde duur, waarna hij automatisch verdwijnt.

Tijdens de voorbereiding kan de indicator worden verplaatst als de hook van positie verandert, zodat de waarschuwing altijd correct blijft.

 Doel van het systeem
Speler visuele feedback geven vóór een drop
Reactietijd creëren voor gameplay fairness
Duidelijke telegraphing van gevaarlijke acties
Dynamische positionering ondersteunen

Werking in het kort
Hook triggert warning
Indicator prefab wordt gespawned op ground Y
Indicator blijft zichtbaar voor een bepaalde duur
Indicator kan tussentijds worden verplaatst (X update)
Na afloop wordt indicator verwijderd

```mermaid
classDiagram
class HookWarningIndecator {
    - GameObject indicatorPrefab
    - float groundY
    - GameObject _indicatorInstance

    + IEnumerator ShowWarning(float duration)
    + void RefreshIndicatorAt(float xPos)
    + void HideIndicator()
}
```

## Main Menu Systeem:

Het Main Menu geeft spelers de mogelijkheid om de game te starten, samen te spelen met vrienden en de game af te sluiten.
Wanneer een speler op de Start knop drukt, verschijnt er een QR-code die door andere spelers gescand kan worden om deel te nemen aan de sessie. Zodra er vier spelers verbonden zijn, start de game automatisch.
Daarnaast bevat het main menu een optie om de game af te sluiten.

# Audio

## Sound Design

Het Adding Sounds-systeem voegt verschillende geluiden toe aan de game om meer feedback te geven aan de speler. Het systeem maakt gebruik van een sound manager die ervoor zorgt dat geluiden eenvoudig afgespeeld kunnen worden op de juiste momenten.
Daarnaast is er achtergrondmuziek toegevoegd aan de levels zodat de game levendiger en sfeervoller aanvoelt tijdens het spelen.
Verschillende gameplay elementen hebben nu hun eigen geluiden, zoals:
* Buttons
* Hooks
* Bubbelstream
* Speer
* Snoekbaars
* Win en lose momenten
Door deze geluiden krijgt de speler meer feedback tijdens gameplay en voelt de game duidelijker en dynamischer aan.

```mermaid

classDiagram
class SoundManager {
    + Instance
    - AudioSource soundFXObject

    - Awake()
    + PlaySoundFXClip(AudioClip audioClip, Transform spawnTransform, float volume)
}

class AudioSource {
    + clip
    + volume
    + Play()
}

class AudioClip
class Transform

SoundManager --> AudioSource : instantiates
SoundManager --> AudioClip : plays clip
SoundManager --> Transform : uses position

```

# Event Triggers 

## Win en Lose Condition System:

De Win en Lose Condition bepaalt of de spelers een level hebben gewonnen of verloren.
De spelers winnen het level wanneer de dag volledig is afgelopen en de timer van de Day/Night Cycle is voltooid. De spelers verliezen wanneer alle levens op zijn en het team geen hartjes meer over heeft.
Dit systeem zorgt ervoor dat er een duidelijk eindpunt aan elk level zit. Spelers moeten de dag zien te overleven zonder al hun levens te verliezen. Op basis van deze voorwaarden wordt bepaald of het level succesvol is afgerond of opnieuw gespeeld moet worden.
```mermaid
classDiagram
class WinEvent {
    + Action OnPlayersWon
    + TriggerWin()
}

class WinListener {
    - ParticleSystem confettiEffect

    - OnEnable()
    - OnDisable()
    - OnWin()
}
```
