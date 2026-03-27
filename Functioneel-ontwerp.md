# Functioneel ontwerp
In je functional design beschrijf je hoe jullie product functioneel gaat werken. Naast beschrijvende teksten maak je bijvoorbeeld ook Activity Diagram(s), 1 page designs en eventueel sheets waarin duidelijk wordt hoe dingen moeten functioneren. Zorg dat je alles zodanig omschrijft dat iedereen die het lees kan begrijpen hoe de game werkt.

Multiplayer / movement inpute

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
[Player opent telefoon]
        ↓

[Verbind met server]
        ↓
[Server registreert speler]
        ↓
[Unity ontvangt player_joined]
        ↓
[Player wordt gespawned]
        ↓
[Player stuurt input]
        ↓
[Unity verwerkt input]