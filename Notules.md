# Notulen

Hier kan je alle notulen zien
| [Sprint Planningen](#Sprint-Planningen) | [Sprint Refinements](#Sprint-Refinements) | [Daily Scrums](#Daily-Scrums) | [Sprint Reviews](#Sprint-Reviews) | [Sprint Retrospectives](#Sprint-Retrospectives) |
 | --- | --- | --- | --- | ---|


## Sprint Planningen
Link naar docs: https://docs.google.com/document/d/11Jkr8nM1YOdEjRh4feJLx4eJZQhh1ggrjcvD0dh-QZM/edit?tab=t.0#heading=h.eck2foanpn2v

### Sprint 1
We willen bij de eerste sprint tenminste zien dat je er je een vis kan besturen, dat de mogelijkheid er is voor mutliplayer connection, verschillende haken gaan omhoog en omlaag op willekeurige tijden, voordat de haak naar beneden gaat zie je een circle of triangle als waarschuwing dat die naar beneden gaat van ongeveer twee seconden van te voren ,als je de haak aanraakt dan zie je voor nu een klein effect, we gebruiken eerdere schetsen als mockups en ziet een daily cycle systeem. 

Mechanics:
- Multiplayer system 
- Player Movement
- Day cycle system 
- Haak willekeurig omhoog en omlaag
- Haak effect als je het aanraakt
- Hakk warning indicator 2 seconden van tevoren

### Sprint 2
Deze sprint willen we de feedback die we hebben gekregen van de vorige sprint review erin verwerken.Dus we gaan aan het eind een demo laten zien met geluid van alle testers, de haken gaan sneller, een duidelijk idee over de bait, bubbel stream implementeren, mass van zak aan de hand van aantal vissen en Game kunnen spelen zonder wifi. We willen ook level 2 afronden, de twee overgebleven vissen afronden, de server werkent maken met hotspot, virtual machine implementatie en nieuwe obstakels verzinnen. 

Feedback:
- de haken gaan sneller
- bubbel stream implementeren
- mass van zak aan de hand van aantal vissen
- Game kunnen spelen zonder wifi

New Features:
- We willen ook level 2 afronden
- de twee overgebleven vissen afronden
- de server werkent maken met hotspot
- virtual machine implementatie 
- nieuwe obstakels verzinnen. 

### Sprint 3
Het doel van deze sprint is, is om een level af te hebben. We gaan voornamelijk werken aan meer controle geven aan de spelers, zak physics animatie gaan eruit, aan de hand van hoeveel spelers er zijn wordt zo de massa van de zak bepaald, dat de vis niet meer uit de zak kan komen, visuele verbeteringen in lobby over wanneer je ready bent of niet, visuele verbetering over de haak van wanneer je gepakt word en wanneer niet, visueel verbetering wanneer je een level over heen hovert en kijken naar sounds. 

porberen om, om de dag user/play tests doen om te kijken naar bugs en mogelijke verbeteringen. 

Feedback:
* Vissen moet visueler zijn wanneer iemand ready gaat en wanneer niet.
* Visueel verbetering van wanneer je een level selecteert en wanneer niet. 
* Zak massa verandering aan de hand van hoeveel mensen mee doen en wanneer niet. 
* Hover visualizer wanneer je over een level heen hover.. 
* Niet meer uit de zak kunnen zwemmen. 
* Hooks beter visualiseren wanneer je gepakt wordt. 
* geen zak physics animatie meer.

Features:
* level hover highlight
* save system
* max zak massa 
* Scene Transition
* Speer.
* Geluid toevoegen. 


## Sprint Refinements
Link naar docs: https://docs.google.com/document/d/11Jkr8nM1YOdEjRh4feJLx4eJZQhh1ggrjcvD0dh-QZM/edit?tab=t.t0djoyiuy90j#heading=h.9la1gdh3p20d


## Daily Scrums

Link naar docs: https://docs.google.com/document/d/11Jkr8nM1YOdEjRh4feJLx4eJZQhh1ggrjcvD0dh-QZM/edit?tab=t.rcs93hwgd401#heading=h.5h4rcvkfzsym

<details>
 <summary>Klik hier om context te lezen</summary>
 20-03-2026 Stand up

Artists: 
- Jaden:
- Vincent:
- Tirza:
- Minoe:

Developer:
- Merlijn: Ik ga vandaag werken aan de player movement en aan de qr code.
- Davey: Ik ga werken aan de Player input voor op telefoon en aan de multiplayer. 
- Delysha:afwezig
- Luuk: ik werken aan de cycle system, health voor de players en aan de win,loose condition

20-03-2026 Stand Down

Artists: 
- Jaden: Style exploration, onderzoek en schetsen. 
- Vincent: Gewerkt aan de achtergrond concepten, thumbnails en aan kleur gewerkt. Meer style variaties voor achtergrond
- Tirza: Placeholders gemaakt voor de game, de assetlist gemaakt, bezig met de mock-up/block-out van de lobby
- Minoe: Kleur exploration en veel variaties daarvan gemaakt. Bezig met concept voor UI

Developer:
- Merlijn: Ik werkte aan de player movement die is nu af en heb een begin gemaakt aan de cr code. 
- Davey: ik heb gewerkt aan de player controller voor phone en aan de multiplayer en beide zijn af.
- Delysha: afwezig 
- Luuk: Ik heb vandaag gewerkt aan de day night cycle, de players health system en aan de win lose condition eerste twee zijn af. 

23-3-2026 Stand Up

Artists: 
- Jaden: Vrijdag style exploratie gedaan, vandaag verschillende vis designs
- Vincent: afwezig
- Tirza: Bezig geweest met de lobby + level scherm en de layout ervan, vandaag ga ik uit werken.
- Minoe: vorige keer bezig met UI exploration, en verder met UI exploration

Developer:
- Merlijn: vrijdag bezig met player movement en qr code, vandaag verder met qr code 
- Davey: vrijdag alle input in de server gekregen en server naar unity player movement en multiplayer werkt ook  , player leave condition laten werken joystick ui laten werken en server automatisch laten starten als unity op start
- Delysha: vandaag bezig met hook randomizer
- Luuk: vrijdag gewerkt aan de day en night timer en de health, bezig met win and lose system en main menu 


23-3-2026 Stand Down

Artists: 
- Jaden: Vandaag heb ik veel vissen gedesigned, en we hebben de uiteindelijke 4 vissen
- Vincent: Ik heb vandaag verder gegaan met de finalized achtergrond
- Tirza: Level + lobby achtergrond gemaakt met startte van icoontjes en buttons
- Minoe: Verder UI en Start menu design.

Developer:
- Merlijn: aan qr code gewerkt probeerde het zelf maar lukte niet dus nu een package gebruikt en die is nu gemershed 
- Davey: bezig geweest met de server de lobby gemaakt dus nu kan je in de lobby quen en daar kunnen maar 4 mensen in
- Delysha: hook randomizer afgemaakt en ga dat woensdag laten mershen in de game daarbij ook beginnen aan de signals voor in de game
- Luuk: Vandaag gewerkt aan win and lose condition die is af en gemershed en daarvoor documentatie gemaakt ook voor de main menu documentatie gemaakt en begonnen.


25-3-2026 stand Up 

Artists: 
- Jaden: ziek
- Vincent: bijles
- Tirza: Achtergrond gemaakt, mockup gemaakt en afmaken
- Minoe: vorige keer UI schetsen. verder UI mockups maken, start scherm, 

Developer:
- Merlijn: vorige keer aan qr code gewerkt, vandaag kijken naar de font en werken aan documentatie
- Davey: tandarts
- Delysha:vorige hook randomizer gemaakt, vandaag pull request aanmaken en documentatie schrijven er voor.
- Luuk: vorige keer win lose codition en de main menu, vandaag met de artist werken en verder aan de main menu


25-03-2026 Stand Down

Artists: 
- Jaden: ziek
- Vincent: Vandaag gekeken naar de achtergrond en afgerond. Vis haak designs gemaakt, een plastic zak gemaakt voor het level scherm.
- Tirza: vandaag Fonts opgezocht en een keuze gemaakt, Clam design voor de level.
- Minoe: vandaag de tijdbalk gemaakt en de knoppen gedesigned, Fonts opgezocht, particle bubble gemaakt, dingen in unity gezet.

Developer:
- Merlijn:vandaag gewerkt aan de documentatie voor de github en davey geholpen met de multiplayer system en aan het ip adres gewerkt
- Davey:gewerkt aan de player movement 
- Delysha: haak pull request aangemaakt en er voor gezorgt dat de haaklijn mee gaat met de haak
- Luuk: vandaag pull request nagekeken main menu system en de documentatie en artist geholpen met github

26-03-2026 Stand Up
Artists: 
- Jaden: ziek
- Vincent: Gister achtergrond afgerond, vishaak gemaakt en plastic zakje.mock up maken met de rest van de groep
- Tirza: Level/ lobby design, vandaag afronden naast meekijken mockup. 
- Minoe: Gister vooral UI\ knoppen gemaakt, timer gedaan, particle design en fonts zoeken. Mock up maken.

Developer:
- Merlijn: Vorige keer werkte ik aan de github documentatie en dat de server automatisch opstart als je de build opstart en of play klikt in de editor samen dat die de ip adress pakt. Nu moet dat de 
- Davey: gisteren heb ik aan de joystick input geïmplementeerd en de server netjes gemaakt. Vandaag de input sneller naar unity krijgen en documentatie op order krijgen.
- Delysha: te laat
- Luuk: niet op school 

26-03-2026 Stand Down

Artists: 
- Jaden: ziek
- Vincent: heel veel vishaken gemaakt en afgerond, uitroepteken gemaakt en veel documentatie.
- Tirza: documentatie geschreven aan de level icoon gemaakt en afgrond.
- Minoe: vandaag assets zoals de timer, Fail scherm concepten en thumbnails en veel besproken en documentatie geschreven.

Developer:
- Merlijn:hele dag geholpen met player input werken en er voor gezorgd dat de server opstart en sluit 
- Davey: vandaag aan de server gezeten (de history log) en documentatie geschreven
- Delysha: vandaag aan pull request gewerkt en laten mershen
- Luuk: thuis werken

27-03-2026 Stand Up 

Artists: 
- Jaden: afwezig
- Vincent: afwezig
- Tirza: Gister aan de level scherm, vandaag aan het level scherm en kijken naar de vissen.
- Minoe: Mockups gemaakt, fail scherm thumbnails, in game timer. Vandaag vissen afronden en kijken naar rings, en failed scherm

Developer:
- Merlijn: vandaag kijken naar de playermovement en dan werken aan de teammovement.
- Davey: vandaag werken aan de lobby en documentatie over schrijven
- Delysha: pull request na kijken en beginnen met de warning indecator
- Luuk: ziek


27-03-2026 Stand Down

Artists: 
- Jaden: ziek
- Vincent: Vandaag heb ik failed screen illustratie, feedback en variates van de failed screen en gewerkt aan de stijlguide
- Tirza: lobby/level scherm AFGEROND JAJA.
- Minoe: 3 playable vissen finalized, gewerkt aan de stijlguide, failed screen assets.

Developer:
- Merlijn: vandaag heb ik de player input afgerond samen met davey en ben begonnen aan de team movement.
- Davey: Vandaag werkte ik aan de player input gewerkt en afgerond. de switch van UI zit erin, je word nu eerst in een lobby gezet waar je kan joine en heb de qr code samen werkt met de adress link. 
- Delysha: Ziek naar huis
- Luuk: Ziek





30-03-2026 Stand Up 

Artists: 
- Jaden: afwezig
- Vincent: momenteel bezig met winning screen thumbnails en zal daarna uitwerken.
- Tirza: 
- Minoe: vandaag werken aan de vis rigs en bones, helpen met de bubbles en layout start assets.

Developer:
- Merlijn: Vorige keer werkte ik aan de team movement, Vandaag wil daar aan veder werken ervoor zorgen dat je niet meer door de zak heen kan lopen en ik heb niet echt hulp nodig. 
- Davey: Ziek
- Delysha: Ziek
- Luuk:Ik heb vorige keer gewerkt dat de main menu en aan de hook touch effect. Vandaag wil ik veder aan de hook touch effect en aan de warning indicator. Ik heb hulp nodig van de artists. 


30-03-2026 Stand Down

Artists: 
- Jaden: afwezig
- Vincent: vanochtend achtergrondkleur afgerond, win screen thumbnails gemaakt en afgerond.
- Tirza: blurry image probleem opgelost, Kan in unity en Vissen gerigged.
- Minoe: Vissen gerigged, bubbel SFX in unity gezet. 

Developer:
- Merlijn: Vandaag heb ik de playermovement werkent gemaakt en dat het makkelijker is als je met meerdere mensen dezelfde kant op duwd
- Davey: Ziek
- Delysha: Ziek
- Luuk: Vandaag heb ik de hook touch effect is klaar en nu als je ze aanraakt zie je een bubbel particle effect en ben aan het werk geweest aan de warning indicator alleen omdat er veel aan de hand gaat in de hook system gaat deze op pauzen en ga straks wel een nieuwe vinden. 

Vandaag moesten wij thuis werken en hebben dus alleen een Stand Down 
1-4-2026
- Artists: 
- Jaden: ik heb vandaag de thumbnail schetsen van de app icon afgerond na helpful feedback van mijn team en ben daarna verder gegaan met het testen van verschillende kleuren combinaties, ik heb mijn dag afgerond met de final kleuren kiezen. morgen ga ik verder met het renderen van de icon self
Vincent: Ik heb verschillende schetsen en thumbnails gemaakt voor de lvl 2 achtergrond, en nog meer versies daarvan gemaakt. en morgen ga ik beginnen met het maken van de echte achtergrond, als we ook eruit zijn gekomen welke het word
- Tirza: Ik heb vandaag animaties gemaakt voor zowel de magenta als de groene vis, een idle en Swim animatie. Morgen zal ik de animaties verder afronden.
- Minoe: Ik heb in unity gezeten aan zowel de idle en zwem animaties voor twee vissen.

Developer:
- Merlijn:
- Davey:
- Delysha:
- Luuk:

8-04-2026 Stand up 

Artists: 
- Jaden: Ik heb Donderdag de Icon afgerond en vandaag ga ik documentatie doen van mijzelf en de styleguide en iets van UI overnemen van Minoe
- Vincent: Ik heb vorige keer gewerkt aan de lever twee achtergrond, die is bijna klaar en zal ik vandaag afronden
- Minoe: Donderdag was ik ziek, Vandaag final zwem animaties en aan de andere animaties 
- Tirza: Ik zal vandaag ook verder gaan aan de animaties, zal de idle en swim animatie afronden en beginnen aan de ‘flinch’ animaties

Developer:
- Merlijn: Vorige keer heb ik ervoor zorgt dat de team movement erin is dat je dus samen dezelfde kant op moet duwen om vooruit te komen. Vandaag wil ik we voor zorgen dat je geen force krijgt als je spawned. Straks ga ik kijken wat er nog aan elkaar moet gekoppeld worden voor de deadline. ik heb geen hulp ermee nodig. 
- Davey: Vorige ben ik bezig geweest aan lobby, heb een cursor gemaakt voor player 1, die kan ook als enige doen. Vandaag ga ik met wat interact knoppen maken 
- Delysha: afwezig deze ochtend 
- Luuk: ziek

8-04-2026 Stand Down

Artists: 
- Jaden: Vandaag heb ik de cursor gemaakt en de enemy vis design gemaakt en gestuurd. ook veel notulen gedaan
- Vincent: Ik heb vandaag de achtergrond voor het tweede level afgerond, bait design gemaakt, de worm afgerond en gewerkt aan de fail en win screen.
- Minoe: Vandaag ben ik verder gegaan aan de vis animaties en de ‘hit’ ‘swim’ en ‘idle’ af.
- Tirza: Vandaag ben ik OOK verder gegaan aan de vis animaties en de ‘hit’ ‘swim’ en ‘idle’ af.

Developer:
- Merlijn: player movement afgemaakt nu wachten op Davey voor pull request en in de tussentijd alles samen proberen te voegen wat we hebben en in github diagram gemaakt.
- Davey:  lobby afgemaakt 
- Delysha: pull request aan gemaakt voor de warning indicator en bezig geweest om max 2 hooks tegelijk te laten droppen
- Luuk: ziek


9-04-2026 Stand up

Artists: 
- Jaden: Gister de cursor en vis gemaakt. De enemy vis en cursor staat in unity, vandaag de enemy vis riggen en animeren
- Vincent: afwezig
- Minoe: Gister ben ik verder gegaan aan de animaties, de hit animaties af en zwem animaties ook, en de rest van de animaties afronden vandaag.
- Tirza: Gister gewerkt aan de player animaties. Vandaag zal ik werk in unity zetten in de passende branches en werken aan de indeling en presentatie vullen met art en de debriefing.

Developer:
- Merlijn: vorige keer playermovment afgemaakt en naar features gekeken met davey en proberen alles toe tevoegen en class diagram vandaag alle features bijelkaar en art
- Davey: niet aanwezig
- Delysha: vorige keer gewerkt aan de warning indecator en vandaag er verder aan
- Luuk: vorige keer aan de main menu en de hook warning indecator gewerkt dat del heeft overgenomen en vandaag aan de git readme werken 



09-04-2026 Stand Down

Artists: 
- Jaden: ik heb vandaag de snoekbaars in unity gezet en ben begonnen aan de animatie.
- Vincent:
- Minoe: Ik heb vandaag alle animaties afgemaakt voor de rode en oranje vis en alles is gemerged in unity!
- Tirza: Ik heb vandaag vooral gewerkt aan de presentatie voor morgen, die is als goed is af, morgen er samen naar kijken en aanpassen waar nodig. Hetis mij niet gelukt om alles in unity te zetten omdat ik een probleempje ben opgelopen met de vis-rig animaties, die doen het namelijk niet meer. 

Developer:
- Merlijn: Vandaag heb ik alle features samen gekoppeld in dezelfde scene, Artist geholpen met github en al hun werk en geïmplementeerd in de scene. 
- Davey: 
- Delysha: er voor gezorgd dat de hook warning indicator werkend is en er max 2 hooks naar beneden gaan tegelijk. daarbij ook begonnen aan documentatie over de hook randomizer en hook drop
- Luuk:

10-04-2026 Stand up

Artists: 
- Jaden: vorige keer heb ik aan de snoekbaars animatie gewerkt, vandaag ga ik catch up spelen met mn documentatie en alles bijwerken zodat het up to date is.
- Vincent: werken aan de presentatie en documentatie.
- Minoe: Ik ben vooral van plan mijn documentatie op orde te maken.
- Tirza: Door de sprint review ga ik vandaag verder van het maken van de presentatie en de feedback bespreken, bewerken en noteren.

Developer:
- Merlijn: Vorige keer heb alle features samen gekoppeld in dezelfde scene, Artist geholpen met github en al hun werk en geïmplementeerd in de scene. vandaag gaan we de sprint review presentatie geven, ik ga de docs bijwerken met mijn functionaliteiten samen met diagrams en een release maken op de repo. 
- Davey: Ik ga documentatie schrijven en werken aan de readme en voorbereiden voor de srpint review
- Delysha: werken aan de readme voorbereiden voor de sprintreview en de documentatie werken.
- Luuk: Voorbreiden voor de sprint review werken aan de documentatie en de readme

10-04-2026 Stand Down 

Artists: 
- Jaden: vandaag aan de documentatie bijgewerkt. Begonnen aan de zak asset.
- Vincent: Gewerkt aan de presentatie, documentatie en veel overlegd.
- Minoe: Vooral aan mijn eigen documentatie gezeten ivm de sprint review en veel met de groep overlegd. Ook met iedereen gepresenteerd!
- Tirza: Door de sprint review heb ik vandaag vooral mijn eigen notulen op een rijtje gezet. Het maken van de presentatie afgerond en de feedback van de artists opgeschreven en gewerkt aan eigen documentatie.

Developer:
- Merlijn: Vandaag hebben ik en de rest van mijn team een sprint review presentatie gedaan, ik heb de docs bijwerken met mijn functionaliteiten samen met diagrams en een release gemaakt op de repo. 
- Davey: Ik heb gewerkt aan de voorbereiding aan de sprint review, docs geschreven en de readme bijgewerkt.
- Delysha: afwezig
- Luuk: Ik heb aan de docs gewerkt en de readme geupdate, ik heb de release nagekeken en ik heb genotuleerd bij de sprint review.

Stand up 13-4-2026

Artists: 
- Jaden: Zak gemaken, kijke naar het riggen ervan en in unity zetten. 
- Vincent: aan de haak werken en haak varianten maken en beginnen aan level 3 achtergrond.
- Minoe: Speer concepten maken, snoek indicators in vorm van een particle system.
- Tirza: Zak aangepast, en in unity gezet, animaties terug gevonden.

Developer:
- Merlijn: Vandaag ga ik aan de .exe werken. zodat mensen geen extra software hoeven te downloaden. 
- Davey: Vandaag ga ik ervoor zorgen dat je kan reconnecten met de game en dat die laat zien of je geconnect bent of niet. 
- Delysha: 
- Luuk: Vandaag wil ik de snoekbaars indicator maken. Als je dan de game start komt er een witvierkant om te bepalen waar de snoek vandaan komt samen met particles. 

Stand Down 13-4-2026
Artists: 
* Jaden: Zak g1. emaakt, in unity gezet en gerigged. 
* Vincent: aan de haak en haak varianten en gewerkt aan de level drie achtergronden, bezig met compositie schetsen en kleuren concepten.
* Minoe: Speer concepten gemaakt, snoek indicators in vorm van een particle system.
* Tirza: Zak aangepast, en in unity gezet, animaties terug gevonden.

Developer:
* Merlijn: Vandaag heb ik ervoor gezorgd dat je niet meer [node.js](http://node.js/) hoeft te downloaden het enige wat je hoeft te doen misschien is dat je node.exe file moet gaan toestaan om de server optestarten. 
* Davey: Vandaag heb ik ervoor gezorgd dat je kan reconnecten met de game en dat die laat zien of je geconnect bent of niet. Morgen wil ik dat hotspot ook werkt. 
* Delysha: Afwezig
* Luuk: Vandaag heb ik de snoekbaars indicator. Als je nu de game start komt er een witvierkant om te bepalen waar de snoek vandaan komt samen met particles. 

Stand up 15-4-2026

Artists: 

* Jaden: Finalizen van de enemy snoek in unity.
* Vincent: Ik ga verder werken aan de level 3 achtergrond.
* Minoe: Verder met de Vis particles, verder aan speer design.
* Tirza: Verder aan 2 main vis animaties, idle, hit en Swim polishen en een victory animatie maken. Ook level icon design maken voor level 2 en 4.

Developer:
* Merlijn: skin shape collision op de zake en aan de rotation van de hook werken en een save system
* Davey: vandaag aan de server werken zodat die met hotspot werkt
* Delysha: playertest en aan de hook snap zitten 
* Luuk: snoekbaars proberen af te maken en als tijd over ui 

Stand Down 15-4-2026

Artists: 

* Jaden: Vandaag heb ik alle art in unity gezet van de groep, baars geholpen in unity en Minoe geholpen met kleur.
* Vincent: Vandaag heb ik gewerkt aan de achtergrond voor level.
* Minoe: vandaag gewerkt aan de speer van level 3 en meer concepting gedaan
* Tirza: De main vissen animaties afgerond en victory animatie toegevoegd. Verder gewerkt aan de level iconen voor level 2 en 3

Developer:
* Merlijn:gefixt de haak link en rechts gaat en werken aan de UI en een bug zitten fixen
* Davey: reconnect zat er bijna in en de hotspot werkt dus al en ook aan de bug gezeten
* Delysha: nieuwe haak proberen te implementeren wat lukt alleen nog niet kunnen fixen dat het goed samen werkt met de hook randomizer
* Luuk: aan de snoekbaars gewerkt en die is bijna af maar zit een bug in dus wilt graag met merlijn daar naar kijken 

Stand up 16-4-2026

Artists: 

* Jaden: Gister alle art in unity gezet, vandaag documentatie recht trekken.
* Vincent: afwezig
* Minoe: Gister aan de speer gezeten, assets overpakken en documentatie schrijven.
* Tirza: Gister animaties gemaakt en afgerond voor de main vissen. Ook was ik begonnen aan de level iconen, daar ga ik vandaag verder mee en zal ook documentatie doen.

Developer:
* Merlijn: gisteren met davey de bug te fixen en bezig zijn met de zak fysic en ook aan de hook rotation. en de ui laten werken sinds vanochtend en daar een pull request voor maken en werken aan de safe system 
* Davey: gisteren reconnect gemaakt met behulp van merlijn bug gefixt en vandaag bezig met select lobby en aan de players werken 
* Delysha: gisteren bezig gegaan met de line bug en vandaag aan verder en als dat afgerond is werken aan de snap mechanic van de hook en de snoekbaars
* Luuk: gisteren gewerkt aan de snoekbaars en vandaag aan verder met behulp van artists en merlijn en werken aan de bubbels 


Stand Down 16-04-2026

Artists: 

* Jaden: Vandaag documentatie gedaan, win and lose screens afgerond, alleen nog kijken naar buttons zoals ‘play again’ buttons.
* Vincent: Vandaag heb ik gewerkt aan de level 3 thumbnails, minoe had geholpen, hebben nu het begin design besloten en documentatie gedaan.
* Minoe: Win and lose assets meegewerkt, Vincent geholpen met thumbnails en documentatie.
* Tirza: Level iconen en animatie documentatie bijgewerkt.

Developer:

* Merlijn: vandaag gewerkt aan de zak fisics en de hook randomizer kan nu ook gepulled worden en luuk geholpen 
* Davey: bezig geweest in de server en daar een index voor gemaakt en bezig geweest aan me nl examen
* Delysha: haak randomizer afgemaakt en voor gezorgt dat die goed werkt
* Luuk: bezig geweest met pull requests en de snoekbaars en daarvan 3 bugs van geprobeerd te fixen waar nu 2 van gefixt zijn

Stand up 17-04-2026

Artists: 

* Jaden: Gister win and lose screen afgerond en documentatie. Vandaag ga ik naar de tekst op de buttons kijken.
* Vincent: afwezig
* Minoe: Gister documentatie. Vandaag vooral kijken wat wij gaan doen vanaf, kijken naar geluid. 
* Tirza: Gister vooral documentatie en level iconen gemaakt. Vandaag kijken naar de scene transition animatie. 
Developer:

* Merlijn: gisteren bezig geweest met de zak fysics en luuk geholpen met de snoekbaars en de hook randomizer. vandaag aan een pull request werken en zak fysics afmaken en beginnen aan een safe system
* Davey: gisteren bezig geweest aan de server index en vandaag bezig aan de lobby select
* Delysha: gisteren bezig geweest aan de haak bug en die afgerond en vandaag bezig met de snap mechanic
* Luuk:Ziek

Stand Down 17-04-2026

Artists: 

* Jaden: Vandaag heb ik gewerkt aan tekst op knoppen gezeten, en meer bones toegevoegd aan de zak in game.
* Vincent: ziek
* Minoe: Vandaag een knop gemaakt en begonnen aan het transitie scherm
* Tirza: Ik heb vandaag 1 asset gezet in unity. 

Developer:
* Merlijn: Ik heb aan de Sack physics gewerkt door wat kleine probleempjes zoals dat de sack ook naar binnen ging krimpen had ik geen tijd om te beginnen aan de save system. 
* Davey: Vandaag heb ik aan de lobby, nu als je in joined spawned een vis in (dat ben jij). Als je op een knop klikt en ready gaat word je highlighted.  
* Delysha: gewerkt aan hook snap ga er in het weekend verder op in
* Luuk:Ziek

Stand up 20–04-2026

Artists: 
* Jaden: Vandaag ga ik muziek opzoeken voor de game, Muziekjes en sounds.
* Vincent: Vandaag ga ik verder aan de achtergrond en afronden
* Minoe: Vandaag de transistion screen maken.
* Tirza: Vandaag ga ik mogelijke animaties voor de achtergrond in de levels.

Developer:
* Merlijn: Vorige keer heb ik aan de physiccs zak gewerkt die is nu af en merged met develop. Vandaag ga ik delysha helpen met de snap mechanic en de save system. ik heb daveys hulp nodig van wat we moeten save. 
* Davey: Vorige keer heb aan de lobby select alleen heb ik niet alles gesaved dus moet dat opnieuw derin zetten. Dat ga ik dus nu doen en nog kijken of ik aan de pauze scherm zitten en connecten met draad.  
* Delysha: studenten raad (afwezig)
* Luuk: vorig keer heb ik geprobeerd de snoekbaars bugs te fixen bijna iedere zijn gefixed alleen nog de particle flip werkt nog niet daar wil ik vandaag aan de slag mee en dan is het klaar. en miss iets zoals de bubble stream doen ofzo. 

Stand Down20–04-2026

Artists: 
* Jaden:Vandaag heb ik lobby muziek, button sound effect.
* Vincent:Achtergrond gefinalized van level 3 en documentatie gedaan
* Minoe: bubble scene transistion animatie gemaakt afgerond
* Tirza: Vandaag heb ik een begin gemaakt aan de animaties voor achtergrond van het eerste level, een documentatie rechtgetrokken en gewerkt aan de level iconen van level 2 en 3. 

Developer:
* Merlijn:  Vandaag heb ik de snap mechanic afgemaakt en gemerged met develop die ook nog eens reusable is voor andere opstakels. ik heb een bug gefixed van dat je niet meer uit de zak kan ontsnappen en heb een begin gemaakt aan de save system. 
* Davey:  Vandaag heb ik de lobby select afgemaakt inplaats van blokjes join je als jou vis. Als je op b klikt dan wordt gehighlight en dat betekent dat je ready bent. 
* Delysha: 
* Luuk: Vandaag heb ik de snoekbaars afgemaakt, ik ben bezig geweest met de bubble stream die is bijna af. heb veel pull request nagekeken en stuk of 4 en levels klaarzetten. 

Stand up 22-04-2026

Artists: 
* Jaden: afwezig
* Vincent: afwezig
* Minoe: vandaag werken aan de scene transitie animatie.
* Tirza: Vandaag ga ik werken aan de level iconen en de animatie voor de level achtergronden.

Developer:
* Merlijn:vorige keer aan de snap mechanic gewerkt en aan de obstakels en een paar bugs gefixt en verder gegaan aan de save system waar ik vandaag verder mee ga en waarschijnlijk davey’s hulp bij nodig heb
* Davey: ik ga aan het pauze scherm werken
* Delysha: begin maken aan de speer
* Luuk: build stream en bezig met de levels klaar zetten voor de presentatie en meer player tests doen

Stand Down 22-04-2026

Artists: 
* Jaden: Afwezig
* Vincent: Vandaag heb ik twee mockups gemaakt, werk in de presentatie gezet, de haken aangepast voor unity. 
* Minoe: De lose en win screen afgerond, transition screen aan gewerkt en assets in unity gezet.
* Tirza: Vandaag gewerkt aan de level iconen en in unity gezet. Gewerkt aan de animatie voor de level 1 achtergrond en gewerkt aan een clip maken voor met alle main geanimeerde vissen naast elkaar.

Developer:
* Merlijn: aan de save system gewerkt alleen werkt die nog niet goed morgen daar weer aan verder
* Davey: pull request nagekeken en aan de ui pauze scherm gewerkt
* Delysha: er voor gezorgt dat de speers zijn geïmplementeerd en werken in de game morgen merch request aan maken
* Luuk: bezig geweest met de bubble stream die werkt en verder aan level 1 2 3 gezeten en veel documentatie

Stand up 23-04-2026

Artists: 
* Jaden: Buttons zijn in unity gezet vandaag helpen polishen van presentatie en assets. 
* Vincent: Gister ben ik begonnen aan de presentatie, mockups gemaakt voor de presentatie en de haak ge seperate voor in unity. Vandaag 
* Minoe: Gister ben ik bezig geweest met de transistion, vandaag de transition screen afronden en helpen met de user test en presentatie.
* Tirza: Gister gewerkt aan level icoon  

Developer: 
* Merlijn: Vorige keer heb ik aan de save system gewerkt. Vandaag wil ik daar aan veder zodat iedere player zn eigen opgeslagen ID, character model, index en levels kunnen unlocken. en ik wil bezig zijn aan de scenetransition. 
* Davey: Vorige keer heb ik aan de lobby (als het goed is) en het pauze scherm. Vandaag ga ik aan de zak werken physic shader maken. 
* Delysha: naar walibi met heel SD
* Luuk: vorige keer heb ik gewerkt aan de bubbke stream en twee levels klaarmaken. vandaag wil ik dat die levels zijn gemerged, helpen aan voorbereiden presentatie plus usertest doen.

Stand down 23-04-2026

Artists: 
* Jaden: Vandaag heb ik schetsen gemaakt voor eventuele posters, geholpen met de presentatie, forward en backward button voor win en lose screen. 
* Vincent: vandaag gewerkt aan de presentatie, mockups erin gezet, play test en feedback besproken met elkaar
* Minoe: Vandaag bijna het transition screen af gemaakt, helpen met de play test.
* Tirza: 

Developer:
* Merlijn: Vandaag ben ik veder gegaan aan de save system, alles werkt bijna het saved nu de data die gesaved moet worden. 
* Davey: Ik heb aan de pauze scherm dus, nu hebben we dat we op ‘y’ kunnen klikken en dan een pauze scherm krijgen alleen nog dat je terug in de game kan komen, heb pull request nagekken. 
* Delysha: naar walibi met heel SD
* Luuk: Gewerkt aan de level setups branch gemaakt, heb me voorbereid de user test en dat gelijk ook gedaan, ik heb aan de presentaties gewerkt en aan de demo. 

Stand up 24-4-2026

Artists: 
* Jaden: aan de presentatie gezeten, Sprint review gehad, gezamenlijk gepland, met de klant overlegd over gameplay en visuals
* Vincent: aan de presentatie gezeten, Sprint review gehad, gezamenlijk gepland, met de klant overlegd over gameplay en visual
* Minoe: aan de presentatie gezeten, Sprint review gehad, gezamenlijk gepland, met de klant overlegd over gameplay en visual
* Tirza: aan de presentatie gezeten, Sprint review gehad, gezamenlijk gepland, met de klant overlegd over gameplay en visual, documentatie gedaan

Developer:
* Merlijn: aan de presentatie gezeten, Sprint review gehad, gezamenlijk gepland, met de klant overlegd over gameplay en visual, documentatie gedaan 
* Davey: aan de presentatie gezeten, Sprint review gehad, gezamenlijk gepland, met de klant overlegd over gameplay en visual, documentatie gedaan
* Delysha: aan de presentatie gezeten, Sprint review gehad, gezamenlijk gepland, met de klant overlegd over gameplay en visual, documentatie gedaan
* Luuk: aan de presentatie gezeten, Sprint review gehad, gezamenlijk gepland, met de klant overlegd over gameplay en visual, documentatie gedaan



Stand Down 24-4-2026

Artists: 
* Jaden: aan de presentatie gezeten, Sprint review gehad, gezamenlijk gepland, met de klant overlegd over gameplay en visuals
* Vincent: 
* Minoe: 
* Tirza: documentatie 

Developer:
* Merlijn: Documentatie en usertest gedaan met klant
* Davey: documentatie gedaan
* Delysha: Documentatie en usertest gedaan met klant
* Luuk: Documentatie en usertest gedaan met klant

Stand Up 6-5-2026
Artists:
* Jaden: Vandaag werken aan de personalia, vooral bespreken wat gedaan moet worden aankomende sprint. 
* Vincent: Vandaag al gewerkt aan personalia en documentatie, en ga vandaag beginnen aan de achtergrond
* Minoe: Vandaag ga ik aan documentatie, personalia en achtergrond animatie
* Tirza: vandaag aan de debriefing en personalia, aan animatie van de achtergrond en de vissen in de lobby/menu aanpassen naar een grijzere kleur.

Developer:
* Merlijn: Vorige keer heb ik aan documentatie gezeten en een usertest gedaan met de klant. Vandaag gaan we een nieuwe sprint starten en werken aan de zak massa werken en de scene transition.  
* Davey: vorige keer met de klant geten en presentatie vandaag documentatie schrijven en user stories 
* Delysha: vorige keer ziek en deze keer aan de documentatie werken en met de speer afronden daarnaast ook werken aan nederlands want heb nederlands examen
* Luuk: vorige keer gedocumenteert en presentatie en aan de read me gewerkt deze keer bezig met de sprint en user stories schrijven

Stand down 6-5-2026

Artists:
* Jaden: Vandaag heb ik de lobby/menu guide buttons gemaakt.
* Vincent: Vandaag aan de haak begonnen.
* Minoe: Vandaag achtergrond animatie voor level 3 begonnen en gewerkt aan de persona
* Tirza: Vandaag persona gemaakt, de vissen voor de menu/lobby aangepast naar een grijzere kleur en veel besproken over de planning en over hoe de ‘bait’ asset gaat werken.

Developer:
* Merlijn: vandaag in unity gewerkt met de zak massa alleen gaat het er nogsteeds doorheen en alles in git hub gefixt
* Davey: aan user stories gewerkt en punten gegeven
* Delysha: nederlands examen gehad
* Luuk: aan de user stories gezet en documentatie

Stand Up 7-5-2026

Artists:
* Jaden: Gister heb ik die guide tekst gemaakt voor menu/lobby en vandaag ga ik kijken naar het startscherm, zien wat ik daar kan animeren.
* Vincent: afwezig
* Minoe: afwezig (bij lars)
* Tirza: Gister hebben wij gezamenlijk de persona gemaakt, veel besproken over wat wij gaan doen de aankomende sprint en heb IK de greyed out vissen gemaakt voor de menu/lobby, vandaag ga ik die vissen pushen, de debriefing schrijven en een begin maken aan de animatie van de achtergrond. 

Developer:
* Merlijn: vorige keer heb ik aan de documentatie gezeten in de wiki (niet opgeslagen.) en aan de zak massa. vandaag ga ik dus veder aan de docs van de wiki (al bijna weer klaar) en dan aan de zak massa en aan de scenetransition. 
* Davey: vorige keer gewerkt aan de userstories, Vandaag ga ik eerst het pauze scherm afmaken, dan ga ik daarna aan de hover highlight dan de de nieuwe ready knoppen derin zetten en dan ga ik werken aan de kabel derin doen. 
* Delysha: Gister heb ik aan de speer gewerkt. Vandaag ga ik een pull request er van maken en dan ga ik de sounds werken.  
* Luuk: Ziek

Stand down 7-5-2026

Artists:
* Jaden: Vandaag ben ik gestart aan de start scherm animatie en heb daarna een animatie gemaakt voor de plastic zak in unity.
* Vincent: vandaag heb ik de level 2 achtergrond gemaakt en afgerond en documentatie gedaan.
* Minoe: Vandaag ben ik begonnen aan de level 3 achtergrond animatie en afgerond en gewerkt aan de speer asset.
* Tirza: vandaag ben ik begonnen met het maken van de debriefing, heb ik de ‘unready’ vissen gepushed en heb ik de achtergrond animatie van level 1 gemaakt en afgerond, morgen zal ik hem editen en in unity zetten.

Developer:
* Merlijn: vandaag aan de docs gewerkt en daar berichten over gestuurd en in de middag aan de zak animatie zitten werken maar werkt nog niet goed hij gat de verkeerde kant op 
* Davey: vandaag om er voor te zorgen dat de game met draad werkt maar dat kan niet alleen als je een website er van maakt maar dan werkt het alleen via android en niet via apple dus dat is een probleem ga daart morgen verder 
* Delysha: een begin gemaakt aan de sounds en aan de speer gezeten waar ik morgen mee verder ga.
* Luuk:

Stand Up 08-05-2026

Artists:
* Jaden: gister de plastic zak animatie gemaakt en vandaag ga ik er aan verder.
* Vincent: afwezig
* Minoe: Vandaag heb ik de achtergrond animatie gestuurd en de speer, laptop doet het niet maar zal tekenen op de ipad. 
* Tirza: Vandaag ga ik alle achtergronden in unity zetten en werken aan documentatie.
Developer:
* Merlijn: Vorige keer heb ik aan de docs gewerkt en daar berichten over gestuurd in de middag  en aan de zak animatie. Vandaag ga ik de animatie afronden en dan beginnen aan de zak massa en als er tijd over is aan de scenetransition. geen hulp nodig.
* Davey: ziek
* Delysha: afwezig
* Luuk: vacinatie afspraak

Stand down 08-05-2026
Artists:
* Jaden: Vandaag heb ik de zak animaties afgerond.
* Vincent: vandaag heb ik gewerkt aan de haken en samen met minoe uitgekomen op de nieuwe design van de haak
* Minoe: Vandaag heb ik geholpen met de haken en een design gemaakt.
* Tirza: Vandaag heb ik de achtergronden in unity gezet, alle haken in unity gezet en gewerkt aan documentatie

Developer:
* Merlijn:Vandaag heb ik aan de zak animatie gewerkt, aan de zak mass gewerkt. het  is praktisch gezien af alleen nog worden getest, ook aan de docs weer gewerkt en een release gemaakt.  
* Davey: ziek
* Delysha: afwezig
* Luuk: vacinatie afspraak

Stand Up 11-5-2026
Artists:
* Jaden: ziek
* Vincent: afwezig
* Minoe: Speer er in zetten, en kijken wat nog meer moeten, documentatie doen
* Tirza: Alle achtergronden frame by frame erin zetten, achtergrond animatie maken in unity met behulp van Merlijn. Aan documentatie en zoeken wat nog meer toegevoegd kan worden aan de game, art wise

Developer:
* Merlijn: vorige keer aan de zak animatie gewerkt en de zak mass moet dat testen alleen nog aan de save system werken zodat ik dat kan testen en aan de scene transitions werken  
* Davey: vorige keer ziek maar wel aan de ui en keuzescherm gewerkt en vandaag naar lobby kijken wat we ervan willen maken
* Delysha: vorige keer aan de speer en vandaag daar aan verder en de sound system werken 
* Luuk: vorige keer aan documentatie en de visual sheets en vandaag aan de haken werken 

Stand down 11-5-2026

Artists:
* Jaden:ziek
* Vincent:ziek
* Minoe: Vandaag heb ik de speer aangepast door hem langer te maken, haken ook aangepast,  de tip van de haak apart ge exporteert. Nu bezig met de menu achtergrond.
* Tirza: vandaag heb ik de achtergronden frame by frame in unity gezet, de animaties daar in gemaakt, de menu/lobby aangepast door een start knop toe te voegen en de guide tekst. Ben vandaag ook begonnen aan het maken voor een potentiele animatie voor het startscherm samen met Minoe en gewerkt aan documentatie.

Developer:
* Merlijn: werken aan de safe system en de nieuwe hooks geimplementeerd ook aan de background animaties gewerkt
* Davey: pull requests gefixt met pauze scherm die zit er in .daarna bezig geweest met de lobby
* Delysha: sounds gedaan bezig geweest met de speer dat die sneller gaat en meer schuin o
* Luuk:bezig geweest met de haken dat ze meer random gaan 

Stand Up 13-05-2026

Artists:
* Jaden: vandaag een art sheet template maken, stijl guide van de vissen. 
* Vincent: Vandaag ga ik samen met Tirza met geluid en documenteren
* Minoe: vandaag ga ik samen met Jaden de stijl guide documenteren, een animatie proberen te maken voor het start scherm en documentatie.
* Tirza: Vandaag ga ik vooral aan documentatie en ook aan het opzoeken van geluid.

Developer:
* Merlijn: gister bezig met de file save system die werkt nu goed en dat je een andere vis kan zijn en vandaag fixen dat je levels moet unlocken.
* Davey: vandaag aan de lobby en daarna engels examen en nog kijken of ik wat kan doen
* Delysha: gisteren spear afgemaakt en vandaag verder met sounds en bait.
* Luuk:vandaag bezig met de haken en ga om 1 uur naar de tandarts en werken in het weekend


Stand down  13-05-2026

Artists:
* Jaden: Ik heb vandaag de template voor de artsheets gemaakt en de artsheets van de vissen gemaakt.
* Vincent: Ik heb geluid opgezocht, level 1, level 3 en lobby muziek. 
* Minoe: IK heb vandaag aan de styleguide gewerkt en eigen documentatie geschreven.
* Tirza: Ik heb vandaag vooral aan het geluid gewerkt, heb een klik sound gevonden en een lijst gemaakt welk geluid allemaal in de game moet. Ook gewerkt aan persoonlijke documentatie.

Developer:
* Merlijn: vandaag aan de save system en aan de scene transistion en heel veel pull requests nagekeken
* Davey: engels presentatie gedaan lobby afgemaakt en die doet het de issue met de server gevonden
* Delysha: pull requests nagekeken spear afgerond en geimplementeerd in level 3 playertests gedaan
* Luuk: tandarts

Stand Up 18-5-2026

Artists:
* Jaden: Vandaag ga ik aan documentatie en vandaag afronden
* Vincent: Ik ga vandaag werken aan artsheets maken voor mezelf. 
* Minoe: Documentatie van mezelf, scene transition helpen en bait toevoegen in unity.
* Tirza: Vandaag ga ik ook art sheets maken voor mijzelf en helpen met geluid, de juiste stukken knippen bijvoorbeeld.

Developer:
* Merlijn: vorige keer aan de scene transistion en savesystem dat beide werkt alleen de bubbles wilt die naarvore en de savesytem fixen
* Davey: eerst aan de server voor de lagg en daarna kijken wat er nog open
* Delysha: zorgen dat de spear damage doet tegenover de player en zorgen voor bait
* Luuk: sounds implementeren in de game en een playtest doen 

18-05-2026 Stand down 

Artists:
* Jaden: Vandaag heb ik aan documentatie gewerkt.
* Vincent: Vandaag verder aan vooral mijn art sheets.
* Minoe: Vandaag heb ik art sheets gemaakt.
* Tirza: Vandaag heb ik een paar extra geluidjes opgezocht en voor de rest alleen gewerkt aan art sheets.

Developer:
* Merlijn: vandaag gefixt dat de save system werkt alleen de bug is nog niet gefixt en pull request
* Davey: aan de server bezig geweest met de lag fixen en een hotfix aan de lobby met de knoppen fixen.
* Delysha: Vandaag aan de speer gewerkt dat die health eraf haalt en bezig geweest aan de bait.
* Luuk: vandaag bezig geweest aan de sounds en zorgen dat het woensdag klaar is

Stand Up 20-05-2026

Artists:
* Jaden: Vandaag verder aan documentatie en art sheets.
* Vincent: (reken les)
* Minoe:  vandaag aan documentatie en art sheets.
* Tirza: Vandaag aan documentatie en art sheets.

Developer:
* Merlijn:  vorige keer aan de save system en besluit gemaakt om alles opnieuw te maken waardoor het nu werkt en wat je nu moet fixen is dat die de data van iedere speler verwijderd
* Davey:  ik vandaag eerst de server lag fixen daarna ga ik aan de zak dat die de cooldown heeft en de mesh aan kan passen zodat de game iets sneller voelt
* Delysha: vandaag de bait afmaken en 3 playtests doen.
* Luuk: vandaag de sounds in de game afmaken 

Stand down 20-05-2026

Artists:
* Jaden: Vandaag al eigen documentatie gedaan
* Vincent: Vandaag alle artsheets afgerond en documentatie.
* Minoe: Vandaag heb ik gewerkt aan documentatie en artsheets.
* Tirza: Vandaag heb ik gewerkt aan artsheets en documentatie.

Developer:
* Merlijn: de save system werkt je bent nu een aparte vis je kan nu ook levels unlocken en je kan inspawnenen en daarvoor een pull request aangemaakt
* Davey: server lag proberen te fixen en daarna aan de buffer dat je een cooldown hit hebt op de zak en zo verder aan de zak mass
* Delysha: ik heb vandaag 3 playtests gedaan en de bait afgemaakt en die toegevoegd in de game daarnaast ook sound pull request nagekeken
* Luuk: vandaag de sounds afgemaakt en een playtest gedaan en daarnaast delysha haar pull request nagekeken


</details>



## Sprint Reviews

Link naar docs: https://docs.google.com/document/d/11Jkr8nM1YOdEjRh4feJLx4eJZQhh1ggrjcvD0dh-QZM/edit?tab=t.di16um50tevc#heading=h.j8v2wtmmonwp

### Sprint 1
<details>
 <summary>Klik hier om context te lezen van de eerste sprint</summary>
 Nou goedemorgen allemaal laat ik het komen. Dit is onze presentatie. Team 7 zijn wij voor links en wij presteren Samsoms a game.
Is een kleine inhoud. Wij doen een kop introductie. Ik laat horen over de brief brief. De doelgroep laat dan een prototype zien, onze artist werk en de hond station pagina.
Introductie onze lead developer is Merlijn Ik ben de lead artist en product owner en slim master is communicatie.
Brief platform wordt op een tip clips game voor TV gameplay is dat samenwerken vooral centraal staat. Aantal spelers wordt twee tot 4 spelers.
En dan een coop samenwerken speelsessies zijn kort en herhaalbaar. Besturing wordt gedaan met een smartphone controller per smartphone, één smartphone per speler.
En toegankelijk is een laagdrempelig laagdrempelig game en geschikt voor een brede doelgroep en techniek wordt een geloofwaardige simulatie van Netflix.
Cake TV.
Onze doelgroep, onze doelgroep wordt vooral vrienden en families, Mensen die Samen zitten op een bank dus die Samen film kijken en daarna dus een spelletje zouden willen starten van Netflix. Spelers met uiteen oplopende lijf leeftijden, spelers met uiteenlopende game ervaring en Mensen die Samen willen spelen In de woonkamer en spelers die korte gamer spelen zijn na net tussen hè naast de K.
Dit is niet goed.
Bij Hoek.
Ik had graag steeds fout rustig aan.
Dank je, luister, ja, We hebben een lobby gemaakt hierzo zodat Iedereen makkelijk kan connecten aan de aan de server. We hebben hieronder een QR code gemaakt die je brengt naar de website voor de controller. Iedereen kan hierzo Als je weg Connect onder elkaar staan. Dat is hier precies wie geconnect staat, dus hebben we de speler één speler, twee spelen, 3 speler 4.
Ze kunnen tot en met 4 spelers kunnen er In de game.
Hier hebben we de MAP, dus We kunnen zometeen map, één map twee en ga zo maar door.
Wanneer spelers ready zijn, kan je op de controller klikken wanneer je ready bent, dus dan hebben we een a en d knop. Die kan ik zometeen ook even Laten zien en een ja, een knop zodat de host game kan starten. De nummer één dus de eerste speler. Die heeft altijd een cursor, dus dat kan je er ook zien bovenin die kan bewegen worden Alleen door speler één.
En dan kan je redelijk gaan en de game starten.
Nou Als je de game start, kom je Natuurlijk gewoon in het level en de bedoeling is eigenlijk gewoon. Je moet alle haken moet je gaan ontwijken totdat de tijd over is. Je hebt 3 levens en je ziet precies ook waar de haken van toegekomen zodat je weet gewoon waar ik gewoon moet uitkijken en de bedoeling meestal is eigenlijk van, je bent gewoon niet in staat om je eentje gewoon vooruit te kun.
Komen, Je moet Samen moet je dus de juiste kant op gaan duwen om juist de haak te kunnen opvermijden.
En Als je het lukt, dan tot de tijd over is, dan heb je gewonnen en dan zal de 3 levensver.
Weg zijn dan heb je verloren.
Ja, Dit is onze mocup. Dit is wat wij als idee hadden hoe het eruit wouden Laten zien. We hebben heel erg veel naar verschillende kleuren gekeken, zoals bijvoorbeeld de Achtergrond wouden wij een mooie donkere oceaan dat ervoor zorgt dat de vissen mooi naar boven springen die heel erg lekker fel zijn. Heb je ook de haken Natuurlijk, die zien er heel roestig en gevaarlijk uit met scherpe punten en 1 grote ketting.
Ja Natuurlijk ook speech bubbeltje met een uitroepteken. Oh, Je moet oppassen, want daar komt een haak aan. Hieronder heb je een onderschat, een leuke schat.
Een timer.
Hier zie je, Het is schattig in een bubbeltje en hierin zie je van hoeveel tijd je nog over je hebt en daar aan de andere kant heb je je hartjes ook heel leuk In de vulp van Van dubbeltjes.
Hier is de level één Achtergrond.
We hebben, We hebben, We zijn er heel veel verschillende thumbnails heen gegaan met heel veel verschillende kleuropties aan kleurversies.
Eerst vonden we een hele lichte versie, heel mooi, maar toen zijn we toch maar voor de donkere gaan om, dus zorg ervoor dat de felle vissen mooi naar voren springen 

dat het makkelijk te zien is.
Dit zijn de de mogelijke assets, dus je hebt de haken Natuurlijk.
De uitroepteken komt ook weer. Hier komt ook weer hiervoor en dan heb je ook nog beet. We hebben gekozen voor een leuke worm, want die is gewoon lekker klassiek. Je weet gelijk al van oh vis worm vis eetworm, dus Het is een beetje. Het is een beetje 1 plus 1 is 2.
Door We hebben. We zijn ook door verschillende concepten heengegaan met wateten vissen nou precies op wat voor peet vallen, vallen ze aan. We zijn toch uitgekomen voor de leuke woorden?
Dan ga ik nu met je praten over de verschillende schermen waar je langskomt in het spel gaat spelen, dus jullie hebben al een beetje gezien het startscherm. We houden het lekker kort maar krachtig houden.
Als je oma meedoet was Natuurlijk ook even zien wah, heb je het over, dus Het is gewoon lekker makkelijk.
De knoppen kan klikken. Ja, het volgende.
Durven de lobby, Dit is eigenlijk gewoon meteen ons leuk dat je meteen die zak hebt. Dus Als je dan binnen komt spannen met de QR code, er komt je visje eraan leek ons leuk om de lempels te symboliseren met een klem, dus zeg maar Als je dan de eerste hebt gehaald, dan gaan ze allemaal eigenlijk open. Naarmate je verder komt in het level of In de game vonden we een beetje leu.
Creatieve spin eraan te geven ja graag door en nu ga ik met je Achtergrond praten. Wat een beetje simpel, maar klassiek houden, dan zeg ik gewoon, de assets moeten gewoon.
Voorsprong hebben dus de Achtergrond hebben met je één kleur gehouden.
Wel in thema De oceaan, dus Het was wel passend hier een beetje de lay out dat je makkelijk kon zien, waar komt alles en nog een beetje leuke concepten van met de clam, want Hij is wel dicht, maar Misschien denk ik leuk ik nog met zee hier, Maar we hebben het een beetje zo simpel mogelijk gehouden en gewoon lekker visueel fijn.
Dan de assets, we wonen eigenlijk een heel heftig waterthema erin houden, want het zijn Natuurlijk vissen en oceaan we wouden de rondingen erin houden, beetje speels. We houden heel fel blauw, dus dat valt meteen op nu op een knop moet klikken. We houden met jecohisses alles bij elkaar houden, dus alles is een beetje dezelfde kleur, dezelfde vorm maar komen terug en Het is lekker fel, dus het valt goed.
En ook nog andere dingen Als je wint, je hebt je Natuurlijk heel vrolijk. De vissen die eruit springen met een winning screen, maar steeds ook niet te blij, want ze zijn nog in een zakje, want anders kan je de volgende level niet meer spelen. En Als je verliest dan zit je helaas in een andere pot puree, want je wordt wel gepakt door de Mensen.
En nog wat leuk een beetje mock up idee die We hadden eerst dat er wel vrij zouden zijn, Maar we besloten dat niet te doen, want dan kom je niet verder in het spel en we vonden de barbecue een beetje te grof, dus hebben we een heel stuk aan de kant en zo maar gewoon een beetje visie bij ons wat we leuk leek om te doen voor de winnende en verliezende sch.
Nou, dit waren, dit zijn onze vissen. Er zijn zoals Vincent net zei voor iets vels en leuks en spulsen gegaan, want we Het was eerst een beetje aan het denken van wat welke vissen, welke Achtergrond waar gaan we nou voor? Nou, We zijn uiteindelijk gegaan voor echt tropische vissen die echt leek exotisch eruit zien, zodat ze meer gewild zijn. Dus de reden dat ze gevangen worden is Omdat ze zo gewild z.
Dit zijn de eerste leek animaties.
We wouden echt voor een een soort paper likeviool gaan om het echt wat meer family frenchley wat wat meer quotumco kinderlijk te doen, dus alles is inuiting met bones gedaan en daar vanuit zijn alle animaties gemaakt.
Heel levenrijk, heel speels, net zoals ja de designs eigenlijk.
Als concept We hebben eerst eigenlijk ja, heel veel vissen getekend om echt eruit te komen. Met welke vissen willen we welke viol willen we? Hoe willen we dat ze eruitzien Zonder witte Uitlijn met hele drastische witte Uitlijn of niet een kat uit de Midden Stickerviel? Nou ja, We zijn dus uiteindelijk inderdaad voor de de meer drastische uitlijn gegaan, waar alle aparte assets en uitlijn hebben.
Hier hebben we wat meer fisc concepten die we.
Ja niet hebben gekozen, want die waren ook niet animeerbaar of gewoon gaf niet teveel over van wat wij nou wouden dat het spel uitbracht.
Nou ja, toen hebben we het ghanero down naar deze concepten. We zijn uiteindelijk toch voor de de pennen magenta en en groene concepten gegaan, want ja, die waren gewoon die paste gewoon goed in het rijtje en het het het zag gewoon zo gezellig uit en Dat is eigenlijk het coll van de game om het gezellig te hebben en er leuk uit te zien, dus ja.
Oh en, Dit is een beetje de sneek peak, want Misschien een level twee dat er dat waarover erna zaten te denken.
Dus toen moesten we terug naar begin af aan van welk environment willen we nou hebben, want We hebben Deep Ocean al gedaan, dus hier past een beetje een sebeatview, een cake met een skelet of scoreiër of biodumeson cave met lekelite al 

gian staff.
Ja, en Dat is een beetje, dus niet voor volgende keer lekker Amsterdam Natuurlijk.
Dank jullie wel. Ten eerste, ik word gewoon super vrolijk. Ik wil me ook dat ook de bedoeling van het besluit aan bij een heel brede doelgroep. Ik weet niet of jullie de Netflix game met die met die andere RIS al kennen. Het is superverslavend je schiet dan bubbels ook ook.
Ja, hoe heet die, weet niet hoe die heet.
Nee, Dat is hetzelfde. Ik kom ook bekend voor. Ja, Het is ook heel erg blij en ook met veel water en zo, Maar dat hoeft elkaar niet te vrij toe.
Maar ja, Ik ben Natuurlijk super benieuwd, waar staan we met een demo? Wat is daar te spelen? Want Ik denk dat alles verder klopt we niet veel vragen Alleen maar wat detail dingen, maar heel onbelangrijk, Omdat mijn Maine question is Natuurlijk, hoe voelt het om te gaan in die zak te gaan bewegen?
En wat voor soort emotie komt er vrij? Want ik in mijn hoofd zit ik al helemaal van, oh nee, oh nee haak, We moeten niks moeten naar links of Maar het kan ook zijn dat dat de game op dit moment dat helemaal niet zo uitloopt dat je gewoon oh nou ik ik, We zijn allemaal stil en je ziet gewoon die questionmarks. Oh, en Ik ga naar links, nou, Ik hoop naar lin.
En we hoeven helemaal niet te praten met elkaar, dus Ik denk ook wel dat het het for shadowen van waar het gevaar komt.
Kan ook belemmerend zijn voor de interactie die je Samen hebt.
Dus ben benieuwd, want mijn vraag is, is er een demo en hebben jullie hem al Laten spelen en wat dat feedback en wat ga je met feedback doen?
We hebben een demo. We hebben hem niet Laten spelen dat de reden Waarom we ook niet konden Laten zien is vanwege internet. We kunnen het niet op deze internet doen en We hebben hier geen inverbanding met het internet dat het welkom.
Dat is dat ja, dan zou ik wel zeggen. Maak een recording van een situatie waar waar je wel internet hebt en neem ook de stemmen op en zo dus, want Het gaat om de koop en de sociale interactie. Dus wat ik graag wil zien is precies wat ik net vroeg van.
Oké, ik zie je scherm, maar volgens mij moet deze game best wel een beetje chaotisch zijn, toch? Want.
En als dat er niet in komt Als ik Als ik gewoon stel dat dat je 4 spelers hebt en je filmt die ook, want je kan Natuurlijk zelf ook Als je een sessie een PlayStation gaat recorden kan je Natuurlijk het schermcapetje, maar je kan ook even een een foontje Laten meelopen met een blik op de bank waar Mensen zitten. Ja en dan ben ik super zitten ze zo.
Oh, We zijn dood.
Al, We hebben het gehaald of is het ho? Nee ho nee, er komt haak. Oh, nee, nee, jij jij en Ik denk ook dat het belangrijk is dat dat.
Ja, dus het het concept in mijn hoofd werkt en volgens mij jullie hoofd ook. Maar ik heb er nu geen bewijs voor.
Want Toen ik het filmpje zag waar die haak kwam, dat kwam soms. Die haar kwam ook gewoon er achter langs. Is dat maar ben je dan af of zo of niet, of want in het begin dat je een YouTube filmpje toch? Ja en dan en dan Dat was Mock up. Of was dat echt een PlayStation? Dat was een PlayStation.
Van onszelf of van, de ja dat weet ik niet. Ja van onszelf, We hebben nog tijd, kan je nog heel wat terugvoeren naar naar het filmpje.
Dank u wel hoor. Twee seconden. Ik weet niet, ik wens je heel leuk trouwens in één keer. Leuk, dankjewel.
Ja precies dit ja dus Dit is echt Dit is de game nu zeg maar of niet OK, Dit is een recording van. Wat was één naar rechts? Ga jij naar links? Blijf die zak dan staan of wie heeft dan? Hoe moet je dan porren? Of Dat is dus een beetje de paniek erin dus.
Je moet samenwerken, ja?
Nou dit gevoel, ik zou hem heel graag willen spelen, ik, want Ik wil het gevoel snappen van wat is nou precies mijn invloed? Weet je als wij Als ik naar links ga, raak ik dan wel een beetje links. En Als de ander het ook naar links gaat, gaat het dan sneller. En als er 4 vindt, dan gaat het dan nog sneller, dan heb je ook Misschien een balancing issue, want dan is.
De game heel anders Als je met twee spelers dan met 3 met 4, want dan heb je gewoon eigenlijk 4 keer de speed met 4 spelers.
In plaats van twee spelers?
Nou, kijk dus bijvoorbeeld, hier gaan die haken er langs.
Dat moment vond ik wat minder, Omdat het Ik had het idee van, oh, dan ben je af zodra die haak ook maar een Pixel raakt van jouw zak ben je af. Maar ja, in het filmpje gaan ze gewoon er doorheen en Ik vind de haak kijk. Op zich is het of iets jij zei Van ja, ik moet gewoon roest en gemeen zijn. Check maar door de vorm is het ook een be.
Lastig om te als speler te snappen van, in hoeverre mag dat ding mij wel of niet raken?

Kijk, als elke Pixel raakt is gewoon af, dan snap ik het maar dan. Dan is de asymmetrie van die haakje Natuurlijk een heel groot groot issue van. Oh, maar Als ik aan de rechterkant van de haak blijft, dan dan zit er niet In de haak en aan de linkerkant heb veel meer risico, weet je, Misschien werkt het wel. Maar ja, dat zijn dus vragen die allemaal bij mij opkomen hoe, hoe Wer?
Dit of of gaat er gaat er helft vanaf elke keer Als we dan haak vanuit, maar dan dan zie ik er niet genoeg feedback, want je haakt, die gaat er gewoon achter langs.
Ik zie aan niks dat mijn kijk Als ik Als ik Als ik de zak.
Heftig zo zien knipperen, terwijl de haak er achter langs gaan. En ik zie een help waar naar beneden gaan. OK dan snap ik. Ha oké, ik word nu geraakt en ik en ik mag er een aantal keer geraakt worden ten opzichte van plof OK oh **** OK, dan is de game ineens super univering en dan moet dan hangt er dus veel meer aan de controle die je hebt als.
Speler van oké, Als de game zo een vergifing is, dan moeten we echt wel heel goed kunnen sturen met z'n allen, dus dus de.
Zeg maar over al die dingen die jullie verteld hebben, heb ik eigenlijk zero issues.
Dat wissen de kleuren de Achtergrond no problem. Ik kan volgens mij nog 10 letters maken en ik geloof de kelp achterom in Amsterdam. Alles is goed, komt helemaal goed, Maar het gaat nu echt om.
Echt echte gameplay de core loop, de second to second van. Wat maakt dat wel mee? Hoe gaat de emotie van de spelers beïnvloed door wat er op het scherm gebeurt en is alles duidelijk en heb je echt het gevoel van controle of?
Ja, nou ja, ik geef het op. Ik heb deze game voelt gewoon de slugage of of whatever.
Dus als er internetproblemen zijn hier op school, dan zou dus betekenen dat en ze nooit het spel kan spelen. Nou, Het is eigenlijk Alleen vanwege. Het is gewoon vanwege dit internet wat hier waar we nu mee verbonden zijn.
Want We hebben dit.
Nou hier op stop locatie hoor dus het maakt niet uit. Als ik vandaag bijvoorbeeld, Ik heb een ander team. Ook hier staan straks we wachten als jullie nog wel een demo kunnen geven vandaag, wherever in dit gebouw dan ik loop nog wel een tijdje rond, dus ik zou heel graag het spelen en ook nog wat extra feedback geven als jullie daar als jullie dat willen ja.
Één vraag die niet genoemd is, wat is de toevoegende waarde van de beet? Jullie hebben verder niks meer gezegd over de beet.
Dat was een veel te gaan headset voor gepast door eigenlijk de tweede. Letterlijk was het probleem bij vertellen. In de eerste level komt de baby nog niet voor. Ik bedoel eigenlijk vooral de boel slecht op de haak van de boek en dat weet.
Het was nog niet helemaal concert van of het Misschien een powerlust zou worden. Of dat Als het iets is dat uit de zeg, Maar de hele kant in het water dat je de vissen dan soort van soort terug moet, lekker Als ik willen dat weet, maar Je moet die andere kant op, zeg maar.
Daar hadden wij nog niet een mechanic bij zich houden. Nog niet een ervoor, want.
OK.
Maar je zet in een plastic zak. Ja, ja.
Nou ja, nou, je hebt Misschien eet je maar niet op mijn dag. Dat wil toch wel een slotklareplant, OK?
Samen nog even over nadenken.
Jullie hebben het ook over?
Nou de roze en environment.
O k.
Is goed op het moment dat ik moet gaan vooral afkomen. Ja, heb je een voordeel op mijn naam.
Zitten.
Een beetje omhoog.

</details>

### Sprint 2
<details>
 <summary>Klik hier om context te lezen van de tweede sprint</summary>
 Goedemorgen, Wij zijn team 7 en Wij zijn hier weer volgens het tweede sprint review om meer uit nou te vertellen over hoekt.
Onze inhoud, We gaan de politiek Laten zien. We hebben een filmpje over onze usertest, dus We hebben Mensen ons spelletje Laten spelen, het werk van onze artist, wat wij allemaal hebben toegevoegd en tijd voor feedback hebben we dan.
Kan je even kijken of het gelijk doet? Yes, oh, hij zit wel op mijn audio.
Ik vind dat een beetje jammer, Maar we Laten als dat nu wel zo.
Ja, ik zit er lekker gewoon uit. Dit is even een verbetering voor. Dit gebeurt altijd. Dit is dus nu een verbetering eigenlijk van level één. Zoals je ziet zijn, dat heb je nu een zak met physix. De haven kunnen neuroteren, daar links naar rechts de. We hebben nu ook een beetje oh, dat gaat iets te snel, Misschien Ik ga over een stukje terug.
Zoals je ziet, zijn de haken en roteren ze nu hoe we het nu hebben uitgelegd is dat Alleen de punt tot aan het midden van de bocht. Dat wordt Als je dat aanraakt.
Dan wordt je dan aangeraakt. Zoals je ziet komen er soms nog wel wat bubbel streams op en Dat is eigenlijk de mogelijkheid dat ze je omhoog gaan duwen, zodat je eigenlijk gewoon het veel lastiger is om ook de havo te ontwijken van onder zoals je ziet hebben we ook de yorah gepast zoals de hartjes en een nieuwe timer ingestuurd.
En, Als ik dan even een stukje?
Hier hebben we de de lobby, meneer met alle bepalende levels in schelpjes, zodat je het leuk ziet. Welke levels open zijn één, twee en 3, dus dan heb je er de host. De host zou dan met de cursor de levels kunnen aanklikken en zo kunnen we dan makkelijk kiezen welk level je wilt spelen.
Als je Iedereen Connect met de QR code, dan kom je In de lobby. Dan word je een vis als er Niemand in in het level zit, dan is er de. Nou zit er Niemand In de zak.
Als er iemand gejoint is, dan komt hij In de vis. Dan komt hij In de zakdoek en als ze dan ready ben en niet ready, dan is de vis dus een Alpha van 50, dus dan is hij soort van onzichtbaar, een klein beetje, maar dan zie je wel dat hij erin zit In de zaak.
Dat kan je dan hier ook nu veel zien wat nu is een britta er wel rally.
Nou, Dat is het ook. Ik dacht eigenlijk dat nog eens voor de ja hier. Dit is dus nu level twee in plaats van een soort van bubbel streams hebben we iets anders hebben we toegevoegd.
Dit is de snoekbaars. Praktisch gezien zie je een paar particals van rechts en dan komt het foodbaas en dan zet hij eigenlijk mee. Dat gebeurt eigenlijk Alleen pas Als je soort van maar één level hebt altijd als jij soort van.
Laten we even wat duidelijker zijn Als je één leven hebt en je wordt geraakt door een haak of een snoepbar, dan word je meegesned en dan ga je ben je eigenlijk.
Dit is dan nog level Oh oeps Dit is nog het laatste level.
Volgens mij was er niet echt bubbels Rings. Ja, Alleen bubbelstrings ook hier speerstrument nee, de speerst komt het niet.
Eigenlijk zou hier nog een speer in zitten, Maar dat was nog niet gelukt.
Dat was eigenlijk.
Ook.
Zo heb ik dit ook niet.
Escape Misschien ja ja en nu zeker ja dit was dus een beetje wat feedback wat We hadden gekregen van de testspelers alle dus twee teams. De ééntje vond het echt superleuk en had heel veel erg plezier. De vijfde had wat wat kritiek en vond het heel veel potentieel.
Één van de dingen die werd eigenlijk het meeste blij mee waren, was eigenlijk gewoon deze. Het is Misschien heel lastig te zien, Maar de rode betekent eigenlijk chaos. Er was heel veel chaos te zien.
Ze vonden ieder stukje echt gewoon van de gameplay vonden ze echt gewoon intensief de tweede.
Even kijken, wat vond je niet zo leuk aan de game?
Ja, er was nog bijvoorbeeld een peuk erin dat je per ongeluk uit de zak vloog. Dat is nog wel een dingetje.
En.
Eentje zegt Alleen maar heel veel bugs en de laatste was eigenlijk.
Wat was het favoriete?
En, Dat was eentje, vond de roze vis met de neus en de Achtergrond van de UI en team twee vond de teamwork element heel goed.
Nou hier, hier staan ze dat je dat beter kan, Merlijn.
Dank je hier zie je de moccup voor level twee. Hier zie je nog wat dingen die nog niet helemaal geïmplementeerd waren In de user test, maar bijvoorbeeld level twee waren we echt.

Bouwden we alle levels een verschillend ervaring met hebben, dus alles heeft echt een andere viool Als je speelt. Level twee was gebaseerd op de Amsterdamse grachten.
Dus We hebben wat meer geroeste haken en wat meer ze zijn wat wat wat niet zo heel professioneel meer Als je bijvoorbeeld een haken In de In de gracht zou gooien om iets op te vissen en dat kan whatever zijn bijvoorbeeld een fiets In de Achtergrond of de snoekbaars of het zakje vissen.
Zo waren we eigenlijk in elk level een ander eemy systeem of een een gimmick implementeren. In level twee is het de snoepbaars die komt getimed langs, zoals Merlijn net zei. En Als je nog maar één level hebt.
Dan wordt je eigenlijk meteen meegesleurd.
Dit is level 3 level 3 is dan weer gebaseerd op een meer tropisch rivier.
We wouden wat meer een meer show environment hebben dat Als je de speer hebt dat het wat meer logisch lijkt als iemand bijvoorbeeld heel snel in het water steekt dat je Niemand moet ontwijken. Deze krijgt ook verschillende haken, maar die zijn ook niet geïmplementeerd hier. Maar ja, ze waren eigenlijk elk level, een ander veel geven en een ander leek.
Beken ik.
Ja, Dit is level twee Achtergrond. Zoals je ziet hebben we ook heel veel schetsen en toneel en ideeën. Vorige keer hadden jullie al wat centen gezien. Dit is uiteindelijk een uitgewerkte Achtergrond geworden. We zaten heel veel te spelen met OK, wat, wat voor, wat voor, wat voor Achtergrond willen we voor level twee, wat voor environment willen we en ook wat voor compositie willen we voor de Achtergrond dat ook weer niet?
Te erg afleidt van de gameplay.
Maar ook gewoon meer lekker subtiel op de Achtergrond blijft, dus We hebben hiervoor gekozen gezellig voor de Amsterdamse grachten.
Dit is de level 3 Achtergrond.
Hadden ook weer gekeken naar nog wat andere soorten environments.
En schetsen en we bouwden voor level 3 sowieso wat meer wat meer groener in vergeleken met level één en twee wat meer Natuurlijk groen meer gezond groen In de oceaan, dus We hebben gekozen voor een leuke, tropische en veiligheid.
The winland blokscreen en We hadden vorige keer al een beetje een schets Laten zien. Dit is hoe ze af zijn. Ik vond het heel leuk om een beetje die kwam ik echt heel mooi bij staan. Het levert ons heel erg. Ja ja, oh ja, ik slaap heel netjes bij het leven. Ons heel leuk om een beetje de assets heel, heel veel terug te Laten komen. Dus de watersplash komt terug in New.
Yorkse In de knoppen komt het terug. Er worden eigenlijk gewoon heel veel met je dynamiek erin hebben en beetje speelsheid. Want Dat is Natuurlijk wat het spel is.
En hier met je ****** hoe het eerst was en Natuurlijk met een leuke illustraties op de Achtergrond om te Laten zien of je heel blij bent en wint of dat je.
Helaas niet zo blij ben en verliest.
En, dit zijn een beetje de concepten voor de haken die We hadden, want niet denken van elk level willen we verschillende gimmick, maar ook voor elk haakje die je gaat krijgen. Dus voor de tweede wat eigenlijk heel mooi is gezegd is. Je krijgt dan In de gracht. Het is heel roestig dat koperen. Het is heel gebruikt. Dat vonden we leuk om dat echt heel erg te Laten te shinen. Eigenlijk in dit.
Ook met de kleuren, dus Het is een beetje wel contrast met elkaar met groen en dat beetje gebruikte koper. En voordat ik vond het ook heel erg leuk om zeg maar dan In de derde en even iets heel anders te doen. Dus We hebben nu echt een speer gebruikt om een beetje tropische sfeer.
Na te creëren en dat konden we ook gewoon heel leuk in het verschil met design, dus dat vonden we erg fijn en ook dynamiek, zeg maar. In de derde game is in plaats dat het omlaag gaat, wordt het echt gestoken, dus dat je echt een beetje gevoel hebt van angst daarin, want je hebt altijd wel een beetje verschil. Dat vonden we heel leuk om dat na te bootsen.
En onze yes en onze visserszak in het begin hadden we eigenlijk best wel een hele lange, beetje puntige vorm gekozen en We zijn al een beetje snel uitgekomen dat het niet echt heel lekker werkte, dus We zijn voor meer rondere compactere vorm gegaan. Je hebt veel meer eigenlijk zicht op de vis en waar je bent zelf als speler, want Het was in het begin best wel irritant, dus nu kun je het.
Veel makkelijker zien. Je hebt veel meer ruimte ook nu om te zwemmen, want Het is super irritant om hele tijd tegen elkaar te moeten roepen in een hele kleine beetje tube vorm.
Dus nu kan je toch nog een beetje? Heb je meer eigen vrije keuze? We hebben ook gekozen voor eigenlijk een witte Achtergrond, want in het begin wouden we blauw doen. Dat vonden we mooi eigenlijk.
Het spatte er wel mooi uit, maar elke Achtergrond is een andere kleur, dus blauw past er nooit heel mooi bij en wit was eigenlijk een hele mooie vervanging daarvoor en het geeft toch eigenlijk net een beetje het extra poesje, want het geeft toch dat extra mooie sparkje eraan.

Yes.
Dit zijn de dozijns voor beide, de snoek en de particuls die zullen spelen voordat de snoek.
OK, Ik vind het heel belangrijk is ja ik Maar de tweede laatste twee laatste. 2000 dit zijn de particuls die We hebben gedesign in klein visje die dan normaal weg zou zwemmen van een snoek. De indicator dat de snoek dan langskomt. En hier hebben wij wat designs over van hoe de NM eruit zou kunnen zien.
Dus daarboven.
De snoek is wat meer Nederlands traditioneel Omdat we een gracht level hadden gehaald, gingen we voor de snoek.
En hier zijn de animaties die We hebben voor elke vis beneden is de idool animatie voor elke vis. De tweede rij is de hit animatie In de bovenste soort Victory animatie. Elke vis zijn eigen animatie een beetje zo een eigen persoonlijkheid Laten zien en.
En, dit zijn de zwemanimaties, dus als ze zullen we zullen bewegen, dan wordt dit geïmplementeerd om nou te Laten zien met ze echt zijn aan het zwemmen zijn daarvoor.
En, Dat was hem dankuwel.
Ja nou vorige keer was het al gewoon hartstikke leuk, leuke, stijl, leuk, zeer prima niet Misschien. Ik vind het wel interessant dat jullie uiteindelijk toch voor een nieuw leven zijn gegaan.
Want ja ik voor mij is dat niet perse nodig ik Ik vind het heel belangrijk dat de core gameplay play gewoon super leuk is en daar heb ik wel veel vragen over, want kan je nog eens heel even naar het filmpje gaan? Hoe denkt dat?
Yes.
Zit er iets? Ik zet eraf.
Op basis hiervan vind ik het al heel intern eigenlijk dat je door die haken opgehaald wordt, want Ik had het idee van ja wat, wat is nu precies die hitcript tekening criteria?
Want ja, hij snapt er echt heen en de game komt op mij. Super univer van Van, je hebt ongeveer een idee waar je wel of niet moet zijn, maar.
En met die snoep was het helemaal van OK nou I Guess dat onze game is voorbij, want daar hadden we niks aan kunnen doen, dus Ik heb niet zoveel vragen over al die andere dingen die haakjes en zo en en dergelijke. Maar ik heb heel veel vragen over de gameplay ik. Ik wil dit namelijk echt heel graag spelen. Ik wil het heel graag leuk vinden Omdat het zoveel promise heeft net.
Zoals wat je uit de user peedback deed, maar.
Ik voel ook dat het potentieel dat potentieel.
Nu waarschijnlijk, ik bedoel, Ik kan, Ik kan ik het spelen? Nee, hè, toch wel, jawel, Het is nu speelbaar.
Oh, dan hadden we daarmee, moeten we beginnen eigenlijk? Ja, we dachten juist Omdat we al niet zoveel tijd hadden dat het Misschien handig was om de optie te geven om daarna te spelen, Omdat we nog wel door de presentatie heen wouden. Want we merkten wel met de user test dat als iemand begon met spelen, dat ze echt ze bleven gewoon spelen.
Ja, ik blijf nog heel even hangen, dus dan kun je nog even spelen Als het goed is.
Nou, dan zal ik daar mijn voornaamste feedback over de de beeld zelf, dus Ik vind Ik vind het heel goed dat jullie hebben gefusest.
Ik vind de uitslagen van news test een beetje discutabel. Eerlijk gezegd dat zijn twee dingen en die zijn allebei niet echt heel erg gereteerd. Ik denk niet dat dat representatief is voor, zeg Maar de Target orience. Ik ziet er heel erg uit als studenten die elkaar beoordelen. En ja, daar doe je het ook mee. Maar ja, een team geven en dan zeg je van, ik vond het leukste game ever daar heb.
Je niks aan als team, weet je, daar wordt je niet beter van.
Duidelijk dat bij Mensen moeten zeggen, van OK, nou nu gaan we jullie games spelen, ook ook een team.
Jullie hebben ook het heel goed gedaan.
Die andere feedback was iets gedetailleerder, maar ja, Ik denk dat het de vraagstelling niet perse heel goed was In de zin van ja.
Weet je wel waar de hypotheek naar frustratie dingen, of weet ik het wat?
Hoe ik het nu zie is wat ik net precies zei, dat moet ik eens op play zetten.
Ja, dus dit voelde voor mij heel onrechtvaardig, want.
Hoe kan je dit?
Hoek is nog steeds gigantisch groot op het scherm en je hebt ook een gigantisch grote hitrange met je met je zak. Maar hoe die twee? Zeg maar zichtbaar houden of je wel of niet opgepikt wordt dat.
Dat weet ik nog steeds.
Dat was mijn voornaamste feedback van de vorige keer van is het als één Pixel van de haak de de Pixel van de zak raakt blijkbaar niet, maar wat wat is precies? 

Kunnen jullie? Kan iemand het uitleggen wat wat de hittecartier is? Dat is het allerbelangrijkste element, zo een beetje van deze gamebale.
Ik heb het al waarschijnlijk verkeerd gezien. Ik dacht eigenlijk dat het Pixel per Pixel was.
Bedoel dat als dan haakje ergens raakt en je zak dan ben je nou. Het is eigenlijk meer soort van, zoals ik net zei, Het was eigenlijk meer dit stuk om zo te zeggen, dit hele stuk tot ergens aan hier. Het stond ergens aan daar, ja, OK.
Ja, Dat is een goeie.
Of uberhaupt dat hele ding raakt, dan ben je af, OK, dus Dat is één ding wat heel belangrijk is voor deze game. Het andere is of jeüberhaupt, dan dus de snelheid genoeg kan maken om die dingen te ontwijken, want Ik heb het gevoel dat in deze situatie dat.
We die haak kijk, als jij niet sneller kan gaan.
Dan de snelheid waarmee de haak naar beneden komt, dan ben je altijd **** en zeker als er dan ook nog eens bellen erbij zijn die je omhoog drijven, dan denkt van ja, waar?
Hoe kunnen we hè als Kim en ik dit zouden spelen? Hoe kunnen wij anticiperen beter worden? OK, je hebt Natuurlijk die indicators van, er komt iets aan.
Ja, ik zou dat moeten spelen, Maar ik moet het Als ik het ga spelen dat al die dingen waar blijkt te zijn. Mijn ervaring is, Maar dat ik waarschijnlijk gelijk heb en dat het dus heel dodgy is om te blijven spelen. Oh ja, dit hebben we gehad. En oh, dus in deze is nog steeds super cool en Ik ben blij dat er een beeld is en dat er een uitvoering is dus.
Nu de laatste 3 weken is de allerbelangrijkste twee weken. I don't know.
Allerbelangrijkste dat die koor die al die levels die nieuwe levels en zo dat maakt me niet uit.
Maar Alleen maar. Het gaat Alleen maar om de coronacamming van Van die vissen in die zak. De snelheid die je.
Zeg maar Vermeer het door hetzelfde kant op te zwemmen dat dat idee is nog steeds hartstikke goed. Ik ben nog steeds wel benieuwd of het dus als als Als je het hier met spierspelen In de zak zitten, of je dan nog veel harder gaat? Want dan is de game Natuurlijk unbalans in principe.
Voor de snelheid van de zak, de samenwerking en de haken. En of je gewoon echt goed er van weg kan zwemmen en of je het precies weet wanneer je opgetakeld wordt dat dat spelletje van ontwijken constant ontwijken en verplaatsen. Dat is de kern van de mechanic. En als die slugager is of Als je als er onduidelijkheid in is van oh, ik dacht dat wij geraakt zou worden. Oh ja, volgens mij is.
De hit ongeveer dit stukje, dat wil je allemaal niet bij wijze van spreken maak je dan.
Beter gewoon de pijl van die haak helemaal rood.
Zodat je weet OK als dat de pixels van mijn zak raakt, dan dan is het voorbij of zo.
Zoiets.
Ja.
Dankjewel.
Dan gaan we afronden, dan zitten jullie elkaar spannend opzoeken.
Ja, zitten jullie weer daar achter ja, hetzelfde op dezelfde plek. Ja, nou, dank jullie wel hartstikke bedankt, dankjewel.
Ik zou graag dat internet.
Maar die video wat veel beter uit kunnen worden, want Ik weet zeker dat dat niet het begin van de video is.
Van hun spelen in ieder geval.
Ja, Ik denk dat het echt Alleen maar funmie moet. Iques was idioy laat een beetje een unfair representatie, ja.
En, die vraagt antwoorden die we kregen, we konden beter die van delf dan pakken, want die waren wel iets meer details.
Ik snap wat hij bedoelt met de personen die We hebben Laten spelen.

</details>

### Sprint 3
<details>
 <summary>Klik hier om context te lezen van de Derde sprint</summary>
Nou hierbij Hallo welkom, dankjewel voor het komen. Dit is onze eind presentatie.
Van Team 7.
Ja.
Next.
We zullen eerst beginnen om binnenkort een samenvatting over wat nou Als ik in een klein beetje inhieldspel spelen, zullen we meteen een telefoonnummer van de en een beetje van Artis werk en dan ga je het doen naar fase.
Het is wel ja, nou, dat zeg ik.
Begin een klein beetje met doelgroep. Onze doelgroep was een brede familie. Vrienden setting, veel verschillende leeftijden, laagdrempelig. Iedereen van verschillende game ervaringen, zeg maar in spellen die kunnen zullen het spel kunnen spelen, dus cowabase dus geen cognitieve gameplays allemaal echt samenwerken.
Het zijn haalbare korte levels die We hebben in onze game, zodat hieronder staat Netflix simulatie het bijvoorbeeld lekker is om tussen je Netflix series een potje van onze game bijvoorbeeld te spelen en nu naar het spel spelen.
Nee Ik was AZC als AZC Ik heb de a Ik heb het klaar staan. Ik heb het klaar staan, OK?
Ik ben, Ik ben nu netflixrap hè? Die daar zitten. Ik wil jullie zo graag 1/2 miljoen geven. Maar ja, Ik wil wel iets zien.
Wij hebben gelukkig speelde naar het OK, zitten we allemaal op de hotspot van ja, yes.
Ja, We willen graag Mensen hebben die spelers spelen, dus Dat is Natuurlijk je kijkt eenmaal. Het heeft alvast muizen Zonder dat ik zometeen ben. Ik vind ik verstaan.
Is er nog iemand anders die het spel wil spelen.
Meedoen.
We hebben namelijk allemaal op dezelfde hotspot, want anders.
Geef me jezelf, wie gaat dit vanochtend echt heel doe ik ook mee, hoor.
Ben je er eens heer wil er nog één ding mee van kijken, nee, leuk om die hostel.
Nee, We hebben het al gemeen hè? Ja ja, Ik heb meerdere Mensen gespeeld. Ik mag daar mee thuis tot één korting. Ja, Dit is wel, Het is.
Je voelt de Energy anticipatie.
Welke ben ik Ik wil? Ik wil, oh, ben ik al aangemeld.
Trouwens, heeft u wel de creditcard? Nu gaat boven een paar opties.
Ja oh.
Yes, dat kan je ook heel mooi bij de meertjes. Ja, de mislukte studie is gelukt.
Wie is precies eigenlijk bij één keer met je in toast stukken?
Hoe kan ik het geluid van switchen? Dat doe je met.
Kan Iedereen wat Ik ben gebonden joystick.
Staat niet oké, Het is ook een zie je wat je hier kan je kijken, dan wil ik nog duiken, ademt en bezig om als meer één om één van de Mensen. OK, dus even wat moet ik nu drukken?
Nou, je staat al op level één, dus ik vraag altijd even op addrukt. Ja en dan kan jij naar Yes, Oh ja.
Nou, het doel is dus dat je de haken heel mooi heel mooi moet vermijden. Ja, ja, Dat is nog best een trucje ding, Maar de Energy.
Volgens mij ook niet.
Dat wil ik niet meer.
Hè?
Oh ja, nou wat ik al zeg, ik doe is om zorgen dat je dus de haken van mij per lef wordt het steeds lastiger zoals je de bubbels daar zag. Het is de bedoeling dat je naar boven wordt geduwd. Die moet je bij mij er anders raak je wel haak en We hebben ook bijvoorbeeld de level 3 hebben speren die neer kunnen ja steken, weet je dat ik het zo zeggen?
En ja het aas, Dat is echt de bedoeling, dus Als je bijvoorbeeld een hartje verliest dat je naar hun naar die toe gaat om een hartje erbij te krijgen.
En zo maak je dus dat je met elkaar Samen moet werken en Het is heel groot en Dat is heel fijn om te zien. Dat is ook de bedoeling van ons verhaal. Dat is een beetje het beeld opzij bouwen creëren.
Ja, zoals je industrie dit zijn de achtergronden die We hebben gemaakt.
We wouden voor elk level wouden we heel graag voor voor andere omgeving met een andere level kleur pallets voor andere sier en zoals je ziet zijn er nog achter me ook wel een beetje donker hebben we Express plaan zodat de vis weer echt uitspanten.
Ook hebben we dat vind ik heel leuk geanimeerd om het meer tot leven te Laten brengen.
Daarnaast heb je ook de Scen Transition en die krijg ik te zien Als je van scène veranderd. Het is een hele mooiequeed en de kandidaat zit van de loppeltjes.
Het vonden ook heel belangrijk om aan te kaarten, want volgend jaar de feedback gekregen, bijvoorbeeld met de haak. Dit was het eerste concept eigenlijk en je kon niet echt heel makkelijk zien wat ik bidbox Point was, Maar ik wil graag even opnieuw doen, dus nu zie je heel heftig rood aan de haak, dus Ik kan denk ik wel een beetje bevatten. Dat wil je niet aanraken specifiek, We hebben de zak ook.
Aangepast in het begin was het nog wel een beetje vierkant. Het was best wel handig voor van In de gameplay. Er vist nu rond gedaan.
Is veel compacter deze manier, je kan het veel beter nu gewoon de omgeving zien en Het is veel duidelijker om in te bewegen en we vonden het belangrijk In de lobby om een beetje absentie weer te geven van Als je nog niet wat met je net gemerkt werd Als je niet nog erin zat. In het begin was het een beetje onhandig om dat te zien. Op deze manier zie je het g.
Dus Het is veel duidelijker voor de speler. Ik weet niet of je oma meedoet of je kind of iemand die niet echt begrijpt. Dit is veel makkelijker om te zien of je er wel of niet bent inge joint.
Nou zoals je hier kan zien, dit zijn post vissen onze spelers zoals net al verteld is, zijn de achtergronden wat donkerder, zodat de kleuren van de vissen er juist beter uitspat, zodat je beter jezelf kan identificeren en je speler je medespelers zoals je hier kan zien, heeft elke vis ook een unieke animatie zodat we ze allemaal lekker een unieke persoonlijkheid konden geven.
Het viel Misschien een beetje weg in ander enthousiasme en kale chaotische sfeer.
Maar ze hebben inderdaad wel allemaal een een Victory animatie, een flynch animatie dus Als je geraakt wordt, dan zie je het wel aan de test en in idlle. Dus Als je even je hand vrij controller ophaalt, dan beweegt je vis nog wel om een beetje levendig te lijken. En dan in level twee hebben we de mechanic dat je mee nou kan worden door de snoek. De snoek is ook een vis m.
Zoals je kan zien, is hij veel grijzer en veel trouwer, Omdat we echt wouden Laten zien dat het een anonie is. Het is niet één van je medespelers.
Daaruit waren we ook de animaties meer Laten zien. Het is veel chopper hier, veel happender en veel meer intimiderend om over te komen. Dus Als je hem ziet dat je echt denkt, OK, ik moet hier weg. Ik moet niet gepakt worden en zo wouden we juist een beetje leven In de game en In de In de In de vissen brengen.
Nou ja sowieso, want dit een van de meest pakkende concepten die erbij was. Het is een simpele voor met heel veel ruimte voor expansion en college, enzovoorts.
Vorige keer heb ik Natuurlijk gehad van OK, maak die core dan ook echt heel erg sterk en goed.
Ik heb in ieder geval plezier gehad en volgens mij heb ik het ook voelbaar hier In de ruimte.
Ja, We zijn er allemaal dingetjes die je nu met met nog meer prettestingen er makkelijker uit kan halen wij, wij snapte allebei. De lobby vloog niet helemaal AB. Een beetje topverwarmd en zo, Maar dat zijn allemaal dingen die relatief makkelijk en snel te fixen zijn. Wat Misschien iets minder relatief en makkelijk te snel fixen is, is dat ik nog steeds niet helemaal het gevoel van controle heb, dus Het was wel.
Heel tof dat we aan het samenwerken waren.
Maar het was te het voelde te out of my hands dat we af waren. Ik had niet van. Oh, ja, we waren echt zo goed bezig dat we vorige keer hadden we het gehad over maakt dan echt dat dat dat de Controls echt significant sneller of soepeler gaan Als je Als je het juiste doet met zijn allen. En u was nog steeds een beetje van ja, We kunnen eigenlijk net niet SN.
Genoeg maar ja, de score tools ook weer right. Sorry de team Controls. Ja exact waar mijn eigen controller had juist wel een soort van controller, want ze lijkt Maar dat is niet aan jullie teamcontrollers. Ja, het doel van het Van het team van hè om te ontwijken, punten scoren en het aas teeten. Dat was te moeilijk te behalen, waardoor je op een gegeven moment voor mij al vrij snel In de g.
Denkt, Ik heb niet genoeg controles. Ik ga deze game niet verder spelen, dus als als Als het geweldige was dan, dan was de Energy nog veel hoger voor in deze ruimte. Dat Er is weer.
Maar ik vind boodschap, thema decor.
Atie Ik heb ook gevraagd en die heb ik een ander team ook gesteld.
Na onze laatste bijeenkomst hebben jullie toen dingen veranderd in jullie proces?
Wat hebben jullie allemaal geleerd?
Hebben jullie hebben anders aangepakt dan de eerste twee spray's of ben je nu niet meer op hetzelfde manier doorgegaan? Wat was de waarde van de play test?
Als jullie het meer gaan zeggen, play test is wat. Wat hebben jullie geleerd in dat laatste traject?
De PlayStation door de we gingen steeds meer PlayStation toen vorige keer hadden besproken. En daar hebben we steeds alle kleine bugs een beetje proberen te grijpen en meteen kunnen fixen. We zijn echt gaan polishen. Dat is echt onze mening geweest. En Natuurlijk hebben we wel wat kleine dingetjes toegevoegd, Maar we zijn echt bezig geweest Zonder game één stilte maken, dus dat heeft ons heel erg geholpen.
Ja, Het was ook met deze springt meer op de vorige sprint waren we echt heel erg gefocust op. Oh, wat kunnen we nog meer adem om het nog leuker te maken? En nu was het echt oké, We hebben een goede basis. We hebben een leuke basis.
Dus Laten we dit echt?
Tot het poosje waar we eigenlijk kunnen komen en Dat is echt waar we op Het is.
Jullie ook een keer Mensen over een langere tijd Laten pletesten en zagen jullie toen iets In de leercurve, bijvoorbeeld tijdens een half uur waren ze Toen ik weet dus dan baby samenwerken. Ja, Ik had wel bijvoorbeeld dat we 3 levels tegelijkertijd lieten spelen. Een paar dagen terug. Toen zag je steeds dat we steeds beter gingen samenwerken en dat wel was altijd nog chaotisch, maar je zag wel gewoon steeds meer het het.
Familiegevoel en vriendengevoel.
Ja, geen soepeler.
Ja, Ik denk ook Als je met zijn familie bent dat je helemaal ook nog comfortabeler met elkaar bent. Wat een beetje. Nu was het ook van oh, weet je, we kennen elkaar nu even en dan gaan we kijken, het communiceren Misschien net niet, maar van je moeder je hebt.
Een familie hebt dat je die juist helemaal comfortabel bent om echt uit te roepen. We gaan die kant op en dit weet je wel.
Je bent ook thuis getest met familie. Ik wil ieder geval tegen jou geschreeuwd.
Mijn schoonbroer en mijn vriend gingen Samen spelen. Nou, die hebben tegen elkaar zitten schreeuwen.
Super tof ja leuk Dat is hoe. Ja dus ja, ik Ik heb wel toegekomen, Misschien geen ja ik, Ik vind het echt super kort. Ook de eerste keer dat ik het spel zie, Maar ik denk dat het ook precies is wat wat jij zoekt en Ik ben achter zo'n game, want al die andere games waarmee je van.
Soort van Call op, Maar het was van elkaar een beetje met al die andere multiplayer games en jullie hebben echt een chaos gecreëerd.
Leuke chaos mes Maar dat communiceer, ik moet ook mee. Dat is de strenk, maar op de Witness. Ik denk dat één van dingen wat heel belangrijk is. Je kan Alleen communiceren Als je identiteit hebt. Ik wist niet wie wie was, ik wist niet wie Ik was. Ik denk dat het handig is dat het minstens op het mobiel staat welke vis Ik heb, zodat Iedereen een beetje omhoog kan houden van IP.
D is.
Maar Iedereen beweegt, dus Ik weet ook niet. Ja zeker. En Ik denk ook dat met de met het zakje. Jullie hebben een heel gaaf concept bedacht. Want keep it simple, what the mechanica jullie hebben physics geïntroduceerd en ik viel uit de zak.
Ik denk gewoon een doos met 4 zones dat Iedereen naar een zonen moet gaan en dat je ziet al Iedereen effect nu dat we naar links gaan.
Al diegene is uit de zonen dus daardoor gaan we niet naar links.
Zorgt ervoor dat je ook de problemen oplost dat je weet hoe je Samen kan werken, want ik wist ook niet echt hoe we de zak naar links en rechts kregen naast gewoon hopen dat de Facebook.
Juist werd dat het zak is en Dat is vieringsfaces. Is het juist leuk dat het beetje chaos is? Het juist punt van dynamiek? Ja, dat dozen leuker gaat maken. Ik had niet. Ik vind het juist dat het gewoon plastic SOK is en weinig plusjes BAS.
Als het goed werkt.
Als Maaike werk nu in het begin neem ik mee. Ja, de Mensen zijn kwaliteiten meegeven door het zij tegen hedwig. We wilden graag de laatste halve minuut, ja.
Willen, We kunnen we de beeld op de Achtergrond.
Gespeeld worden.
Ja gewoon de Achtergrond van de kerk, OK?
U kunt de de.
Ur open je wil geven, tenzij niks.
En, Dit is het doel, OK, dan doen we het prima, OK?
Goed, wat jij wilt?
Ja, 1 2 3.
Heel veel succes.

</details>

## Sprint Retrospectives

Link naar docs: https://docs.google.com/document/d/11Jkr8nM1YOdEjRh4feJLx4eJZQhh1ggrjcvD0dh-QZM/edit?tab=t.97cave9yzcn#heading=h.32mk364dldem

### Sprint 1
<details>
 <summary>Klik hier om context te lezen van de eerste sprint</summary>

## ✅ Wat ging er goed?

### Presentatie en voorbereiding
- De presentatie was veel beter voorbereid dan bij het vorige examen.
- Er waren minder stiltes en het verhaal liep vloeiender door.
- Het team kwam enthousiast en professioneel over.
- De opdrachtgever reageerde positief en begreep de visie van de game goed.
- Het feit dat er een werkende demo was, werd gezien als een grote vooruitgang ten opzichte van vorige projecten.
- De presentatie zag er visueel sterker uit dan eerdere keren.

### Samenwerking binnen het team
- De samenwerking tussen artists en developers verliep erg goed.
- Developers hielpen snel met technische problemen zoals GitHub en implementatie.
- Er was veel betere communicatie over de gamevisie dan bij het vorige project.
- Het team zat sneller op één lijn qua concept en gameplay.
- Artists konden nu meer zelf in Unity werken, wat tijd bespaarde voor developers.
- De verdeling van werk rondom animaties verliep veel efficiënter dan voorheen.
- Er was een positieve teamsfeer en enthousiasme binnen het project.

### Product en ontwikkeling
- Het team had in relatief korte tijd een werkende game neergezet.
- Er werd actief nagedacht over user testing en doelgroepvalidatie.
- Er was al interesse vanuit de doelgroep om de game te testen.
- De feedback van eerdere presentaties werd goed meegenomen in deze versie.

## ❌ Wat ging er minder goed?

### Demo en testing
- De demo was pas erg laat klaar.
- Door technische problemen zoals wifi werkte niet alles optimaal tijdens de presentatie.
- Sommige feedback uit de presentatie ging over onderdelen die nog niet volledig geïmplementeerd waren.
- De gameplayvideo was te chaotisch omdat ervaren spelers speelden die de game al kenden.
- De video liet onvoldoende duidelijk zien hoe nieuwe spelers de game ervaren.
- De gameplay in de demo mocht sneller en dynamischer aanvoelen.

### Communicatie en afstemming
- Niet iedereen wist altijd precies wat de laatste concepten of mechanics waren.
- Sommige ideeën, zoals de functie van de worm, waren niet duidelijk genoeg gedeeld binnen het team.
- Artists hadden soms weinig zicht op hoe de game er daadwerkelijk in-engine uitzag.
- Developers deelden de voortgang van de game onvoldoende tussendoor.
- Het team had vooraf de presentatie beter gezamenlijk kunnen doornemen.

### User testing
- Er werd nog te weinig getest met externe spelers.
- Andere groepen werden nauwelijks gevraagd om de game te playtesten.
- Usertests werden nog te weinig ingepland tijdens de sprint.
- De playtests waren soms te informeel of niet goed opgenomen voor analyse.

### Technische en gameplaypunten
- Sommige gameplay-elementen, zoals de haakrichting, waren nog niet duidelijk genoeg voor spelers.
- Er werd benoemd dat bepaalde effecten of feedback in gameplay nog sterker konden.
- De demo miste soms duidelijke visuele feedback of polish.


## 🔧 Wat kunnen we verbeteren?

### Betere voorbereiding van demo’s en presentaties
- Minimaal twee dagen vóór een sprint review een speelbare demo klaar hebben.
- Eerder builds maken zodat er meer tijd is voor polish en testing.
- Presentaties vooraf gezamenlijk oefenen zodat iedereen weet wat verteld wordt.
- Gameplayvideo’s opnemen met nieuwe spelers in plaats van ervaren teamleden.
- Video’s voorzien van geluid, reacties en duidelijkere gameplaymomenten.

### Meer en betere usertests
- Minimaal twee usertests per sprint plannen:
  - Eén vroeg in de sprint
  - Eén vlak voor de deadline
- Meer externe testers inzetten, zoals andere studenten, familie of vrienden.
- Testsessies opnemen met camera en audio om reacties beter te analyseren.
- Dezelfde testers opnieuw laten spelen om verbeteringen te vergelijken.

### Betere communicatie binnen het team
- Dagelijks of aan het einde van de dag kort laten zien waar iedereen aan werkt.
- Meer inzicht geven in de voortgang binnen Unity.
- Developers vaker tussentijds gameplay laten zien aan artists.
- Nieuwe ideeën en mechanics direct documenteren zodat iedereen dezelfde informatie heeft.
- Gezamenlijk blijven afstemmen over visie, gameplay en polish.

### Meer focus op polish en gameplaygevoel
- Gameplay sneller en dynamischer maken waar nodig.
- Meer visuele feedback toevoegen aan mechanics zoals haken en bubbels.
- Meer aandacht geven aan duidelijkheid voor nieuwe spelers.
- Meer testen op hoe intuïtief de game aanvoelt zonder uitleg.

</details>

### Sprint 2
<details>
 <summary>Klik hier om context te lezen van de tweede sprint</summary>

## ✅ Wat ging er goed?

### Samenwerking binnen het team
- De samenwerking binnen het team werd als erg prettig ervaren.
- Teamleden voelden zich comfortabel om vragen te stellen, feedback te geven en problemen te bespreken.
- De communicatie tussen artists en developers verliep over het algemeen snel en soepel.
- Het team werkte vaak samen op school, wat zorgde voor snelle communicatie en samenwerking.
- Er was veel enthousiasme en betrokkenheid bij het project.

### Feedback en communicatie
- Feedback werd snel opgepakt en verwerkt.
- Wanneer verbeterpunten werden besproken, werden deze vaak direct aangepast.
- Er was een open sfeer waarin iedereen actief meedacht over verbeteringen.
- Teamleden hielpen elkaar actief wanneer iemand vastliep, zowel technisch als artistiek.
- Developers waren goed bereikbaar en namen tijd om problemen samen op te lossen.

### Workflow en stijl
- De stijl van de game bleef consistent ondanks dat iedereen aan verschillende onderdelen werkte.
- Iedereen werkte grotendeels binnen zijn eigen specialisatie, waardoor er weinig overlap en conflicten ontstonden.
- Wanneer iemand tijdelijk werk van een ander overnam, werd de bestaande stijl goed aangehouden.
- GitHub-ondersteuning en technische uitleg werden gewaardeerd.
- De planning en sprintstructuur verliepen beter dan bij eerdere projecten.

### Leiderschap en ondersteuning
- De art lead kreeg complimenten voor duidelijke communicatie, rust en leidinggeven.
- Er was waardering voor het geduld binnen het team bij technische uitleg en ondersteuning.
- Teamleden stonden open voor feedback vanuit andere disciplines.

---

## ❌ Wat ging er minder goed?

### User testing en builds
- Usertests gebeurden te laat of te last-minute.
- Er waren niet altijd speelbare builds beschikbaar voor testing.
- Opname- en testsystemen waren niet altijd vooraf gecontroleerd.
- De vragenlijsten van usertests leverden te weinig concrete feedback op.
- De gameplayvideo liet vooral negatieve momenten zien en gaf geen goede balans van positieve reacties.

### Planning en workflow
- Storypoints en tijdsinschattingen bleven lastig, vooral voor art-taken.
- Artists vonden het moeilijk om tijd goed in te schatten omdat werk vaak verandert tijdens het proces.
- Niet iedereen wist altijd wat al in Unity stond of wat al af was.
- Er werd soms onvoldoende gedeeld welke onderdelen afgerond waren.

### Communicatie en samenwerking
- Sommige afspraken werden niet consequent nagekomen.
- Feedback of verzoeken bleven soms te lang liggen.
- De communicatie rondom aanwezigheid en afwezigheid was niet altijd duidelijk.
- Het team had moeite om directe feedback te geven wanneer werk niet goed liep.
- Sommige technische taken moesten meerdere keren uitgelegd worden voordat ze goed werden uitgevoerd.

### Technische en productieproblemen
- Sommige assets kwamen verkeerd geschaald of onscherp in Unity terecht.
- Er was onduidelijkheid tussen Photoshop-, Procreate- en Unity-formaten.
- De UI en bepaalde visuele elementen konden duidelijker of gebruiksvriendelijker.
- Er werd te veel focus gelegd op nieuwe content in plaats van polish van bestaande levels.

---

## 🔧 Wat kunnen we verbeteren?

### User testing verbeteren
- Vaker usertests uitvoeren, bij voorkeur dagelijks of meerdere keren per week.
- Meer verschillende testers gebruiken, zoals:
  - Studenten van andere opleidingen
  - Tweedejaars studenten
  - Familie en vrienden
- Altijd een speelbare build beschikbaar hebben vóór een testmoment.
- Usertests eerder in het proces starten in plaats van op het laatste moment.
- Betere vragen stellen tijdens usertests:
  - Wat vond je het leukst?
  - Wat vond je het minst leuk?
  - Waar raakte je gefrustreerd?
  - Wat zou je als eerste verbeteren?
- Testresultaten concreter laten toelichten door testers.

### Workflow en communicatie verbeteren
- Dagelijkse stand-ups invoeren rond `09:30`.
- Duidelijker communiceren wanneer iemand afwezig is of thuis werkt.
- Strakker opvolgen wanneer taken niet op tijd af zijn.
- Eerder hulp vragen wanneer iemand vastloopt.
- Regelmatiger delen wat al af is en wat nog niet.
- Een aparte Unity-chat maken voor updates over implementaties en assets.

### Meer focus op polish
- Minder tijd steken in nieuwe levels en meer in het verbeteren van bestaande gameplay.
- Bestaande levels uitgebreider testen en afwerken.
- Meer aandacht geven aan UI-duidelijkheid en gebruikersfeedback.
- Assets vaker controleren in Unity om schaal- en kwaliteitsproblemen te voorkomen.

### Teamproces verbeteren
- Problemen sneller en directer bespreken wanneer samenwerking niet goed loopt.
- Technische feedback duidelijker opvolgen.
- Taken beter verdelen op basis van sterktes binnen het team.
- Meer gezamenlijke controles doen op gameplay, visuals en implementatie.

---

## 📌 Algemene conclusie

Het team werkte goed samen en de sfeer was positief, behulpzaam en betrokken. Vooral de snelle hulp, open communicatie en gezamenlijke inzet werden gewaardeerd.

De grootste verbeterpunten liggen bij:
- Strakkere communicatie
- Regelmatiger testen
- Betere planning
- Eerder polishen van bestaande onderdelen in plaats van steeds nieuwe content toevoegen

</details>

### Sprint 3
<details>
 <summary>Klik hier om context te lezen van de Derde sprint</summary>

## Wat ging goed?

### 1. Duidelijke taakverdeling en planning
- De sprint was goed ingedeeld en het was duidelijk wie wat ging doen.
- De meeste geplande taken zijn afgerond.
- De gewenste features voor deze sprint zijn grotendeels gerealiseerd.

### 2. Goede samenwerking binnen het team
- Over het algemeen werd de samenwerking als prettig ervaren.
- Teamleden voelden zich op hun gemak in de groep.
- De sfeer was goed en er was ruimte voor gezelligheid zonder dat het werk eronder leed.

### 3. Goede samenwerking tussen developers en artists
- Op sommige momenten werd goed samengewerkt tussen disciplines, bijvoorbeeld samen aan één computer werken om direct feedback te geven.
- Dit zorgde voor efficiënte communicatie en betere afstemming.

### 4. Prioriteiten stellen werkte goed
- Er zijn goede keuzes gemaakt in prioriteiten, bijvoorbeeld eerst belangrijke animaties afronden voordat minder belangrijke onderdelen werden toegevoegd.
- Belangrijke onderdelen konden uiteindelijk toch worden gepresenteerd.

### 5. Structuur van documentatie/notulen
- De notulen en sprintdocumentatie werden als overzichtelijk ervaren.
- Informatie was logisch gestructureerd per sprint, discipline en feedbackcategorie.

---

## Wat ging minder goed?

### 1. Presentatie en voorbereiding
- Tijdens de presentatie was niet altijd duidelijk wie wanneer iets moest zeggen.
- Sommige teamleden waren niet goed voorbereid op hun spreekmoment.
- De presentatie had beter gezamenlijk voorbereid kunnen worden.

### 2. Playtesting gebeurde te laat
- Playtests werden te laat ingepland en uitgevoerd.
- Er was afgesproken dat bepaalde teamleden dit zouden overnemen, maar die afspraak werd niet nagekomen.
- Dit leidde tot frustratie en onduidelijkheid binnen het team.

### 3. Demo en technische problemen
- De demo werd laat voorbereid.
- Tijdens de demo werkten sommige onderdelen niet goed (zoals QR-code/serverproblemen).
- Niet alle features konden worden laten zien.

### 4. Communicatie tussen developers en artists
- Hoewel de communicatie beter werd, was er nog te weinig onderlinge afstemming.
- Artists zagen soms pas laat hoe de game eruitzag.
- Nieuwe features werden niet regelmatig tussendoor gedeeld.

### 5. Gebruik van Jira/Mira onvoldoende
- Teamleden werkten onvoldoende actief met Jira/Mira.
- Taken werden niet altijd bijgewerkt of afgerond in het systeem.
- Sommigen vonden de tools onoverzichtelijk of vergaten ze te gebruiken.

### 6. Features niet tussentijds laten zien
- Nieuwe functionaliteiten of voortgang werden onvoldoende gedeeld tijdens de sprint.
- Hierdoor hadden sommige teamleden weinig zicht op de actuele stand van het project.

### 7. Stress aan het einde van de sprint
- Richting de deadline liep de stress op.
- Sommige taken moesten op het laatste moment nog afgerond worden.

---

## Wat kunnen we verbeteren in de volgende sprint?

### 1. Vaker en eerder playtesten
**Actiepunten:**
- Playtests eerder inplannen, bijvoorbeeld halverwege de sprint.
- Een vast moment opnemen voor playtesting.
- Eventueel externe testers (vrienden/familie) inzetten.

### 2. Betere voorbereiding van presentaties
**Actiepunten:**
- De presentatie samen voorbereiden.
- Vooraf afspreken wie wat vertelt.
- Kort oefenen of afstemmen.

### 3. Meer communicatie tussen developers en artists
**Actiepunten:**
- Dagelijks of regelmatig korte updates geven.
- Nieuwe builds of features aan elkaar laten zien.
- Artists vaker meenemen in de actuele game-build.

### 4. Nieuwe features standaard tonen
**Actiepunten:**
- Aan het einde van de dag of stand-up een kort moment inbouwen:
  - Wat is gebouwd?
  - Welke feature is nieuw?
  - Wat werkt al?

### 5. Jira/Mira consequenter gebruiken
**Actiepunten:**
- Taken direct updaten zodra ze klaar zijn.
- Jira/Mira opnemen in de dagelijkse routine.
- Eventueel een simpelere workflow afspreken.

### 6. Demo eerder voorbereiden
**Actiepunten:**
- Niet wachten tot het einde van de sprint.
- Eerder een stabiele demo-build maken voor testen en presentatie.

### 7. Meer gezamenlijke verantwoordelijkheid nemen
**Actiepunten:**
- Duidelijkere afspraken maken over eigenaarschap.
- Elkaar aanspreken op gemaakte afspraken zonder verwijten.
- Verwachtingen explicieter uitspreken.

---

## Algemene conclusie

De sprint verliep inhoudelijk goed: veel werk is afgerond, de samenwerking was prettig en de sfeer binnen het team was sterk.

De grootste verbeterpunten liggen in:

- **Communicatie**
- **Eerdere playtesting**
- **Betere presentatievoorbereiding**
- **Consequenter gebruik van Jira/Mira**
- **Regelmatig voortgang delen**

Door processen eerder in de sprint vast te zetten en vaker onderling voortgang te delen, kan de volgende sprint soepeler verlopen en met minder stress eindigen.
</details>