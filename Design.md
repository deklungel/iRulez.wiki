Even een overzicht van hoe ver we met de Python Code staan. 

Er zijn momenteel 3 services

-	button.py
-	relative_convertor.py
-	timer.py

Al deze services moeten runnen voor een correcte werking.
relatieve acties: hier zeggen we welke pin hoog of laag moeten zijn volgens de acties. Dit houd geen rekening met de huidige toestand van de pins.
Absolute acties: hier zeggen we hoe het volledig register van een arduino er moet uitzien.

De button.py heeft 2 taken. 
* Het subscriben  van output statussen van de arduino’s, dit is nodig voor de condities

* Het subscriben  van button statussen van de adruino’s. Als er aan een button getriggerd wordt gaat de button.py alle acties berekenen die uitgevoerd moeten worden. Hij checkt ook als de condities voldaan zijn.
De button.py gaat een lijst opstellen per arduino met relatieve acties in JSON  dit ziet er zo uit: {on": [8, 9, 10], "off": [], "delay": 0}
Als de delay 0 is gaat het gepubliceerd worden naar de relative_convertor.py met topic: iRulezIO16/DEMO/action/relative

Op deze moment zijn er 2 manieren waarop de button.py een timer actie kan sturen.
o	Een delay op een actie ->  Wordt het gepubliceerd naar de timer.py met topic: iRulezIO16/DEMO/action/relative/timer
o	Een Timer op een ON/OFF actie  Bij een ON actie met timer 10 wordt en dan direct een actie gestuurd iRulezIO16/DEMO/action/relative met lijst van pins die ON moeten gaan. Er wordt dan ook een iRulezIO16/DEMO/action/relative/timer acties gestuurd met timer 10 en met de zelfde lijst van pins maar die dan OFF moeten gaan.


De relative_convertor.py heeft ook 2 taken
* -	Het subscriben  van output statussen van de arduino’s dit is nodig voor een relative update naar absolute kunnen om te vormen. 

* -	Het subscriben  van /action/relative topics. Als deze binnen komen gaat de service kijken wat de huidige pin toestand is van de arduino. En een nieuwe action opbouwen die het volledige register van de arduino gaat updaten. Deze ziet er zo uit: iRulezIO16/DEMO/action met payload 8E2 (binair:  0000 1000 1110 0010) Deze outputs moet de arduino dan hoog brengen.


De timer.py heeft ook 2 taken
* -	Het subscriben  van /action/relative/timer topics. Als deze topics binnen komen gaat hij een timer starten voor X sec. Als deze timer afloopt gaat hij een iRulezIO16/DEMO/action/relative publish doen naar de relative_convertor.py 
* -	Het subscriben  /action/relative tropics. Wanneer hier een bericht van binnen komt gaat de service checken als de pins die geïmpacteerd zijn voorkomen in een timer. Als dit het geval is wordt deze pin uit de timer(s) gehaald. Als de timer hierdoor leeg is wordt de timer gestopt en verwijdert. 


Er is ook nog een test_action.py. 
Hier kan je een button mee simuleren. Dit gebruik je als volgt:
Arduino name? <DEMO|virtual_IO_Board> DEMO
Numver of pins? <16|20>16
Pin 10
B: Button , A: action B
Nu is button 10 ingedrukt
Arduino name? <DEMO|virtual_IO_Board> DEMO
Numver of pins? <16|20>16
Pin 
B: Button , A: action B
