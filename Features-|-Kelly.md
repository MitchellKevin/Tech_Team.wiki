# Features Kelly
## Week 3
### Oefenopdrachten 
Tijdens het maken van de oefenopdracht lukte het mij niet om de database te verbinden, maar na heel veel uitproberen was ik erachter gekomen dat ik nog geen ip adres had verbonden. Toen ik dat deed was het mij eindelijk gelukt.

![week-3-error](https://github.com/user-attachments/assets/64830125-338c-4e91-9d46-c64168d8f37a)


### Moodboard
Deze week heb ik voor het conceptualiseren een moodboard gemaakt. Voor dit moodboard heb ik gekozen voor designs die een clean en betrouwbaar gevoel uitstralen.

![moodboard](https://github.com/user-attachments/assets/8076d3f1-2042-49cf-9f8c-19bf9edb4d6c)


### Lofi schermen
![lofi-4](https://github.com/user-attachments/assets/f11c4c2b-75ab-4051-acfd-f805f732f6dd)


## Week 4
Deze week had ik gekeken naar listJS, omdat het voor ons project echt heel handig is. Vooral omdat het we willen dat gebruikers de mogelijkheid hebben om te kunnen sorteren en filteren voor hun beste stad op basis van hun interesses en budget. Zo hebben gebruikers de mogelijkheid om zelf te zoeken als ze dat willen.

Verder ben ik deze week verder gegaan met de wireframes en heb ik de wireframe voor de resultatenpagina uitgewerkt en heb ik de programma van eisen samengesteld.

![lofi-5](https://github.com/user-attachments/assets/e906669e-b2a9-4f76-a867-7f0757ae6553)


### Resultaten scherm desktop 
![mefi-1](https://github.com/user-attachments/assets/800f04a1-19e7-4330-8810-7410d9a31954)


Wij zijn nog bezig met het kiezen van de kleuren, maar ik wilde dat het thema blauw was met rode accenten. Ik vond toch dat blauw overeenkomt met reizen en betrouwbaarheid. Rood komt dan overeen met goedkoop en pakt snel de aandacht van de gebruiker. 

### Home scherm mobile
![mefi-2](https://github.com/user-attachments/assets/1c945f1b-6e97-4913-b94e-ffd46e035e7a)


wat is beter nav bar beneden of het boven houden maar dan een hamburgermenu?


## Week 5
**Wireframes**

![image](https://github.com/user-attachments/assets/6e71c7f7-976f-4141-8e1c-72ea42b3081b)

Deze week heb ik de wireframes afgemaakt. We hebben uiteindelijk niet gekozen voor rode accenten, omdat we op dit moment besloten hebben om niet toe te voegen dat je op onze site ook tickets kan kopen. Ook heb ik gekozen om rode accenten toch niet te doen, omdat dat te veel clasht met blauw en als accent straalt het niet goedkoop uit, maar als een noodgeval/belangrijk ding. Om een meer consistente look te geven hebben we nu lichte en donkere kleuren blauw. 

Ik heb **alle** schermen gemaakt voor de prototype. Deze reden dat ik dit heb gedaan is zodat ik tijdens het programmeren niet hoef te priegelen met groottes.
https://www.figma.com/design/9XZ5JShhz0e9HEBxcK3cho/tech-project?node-id=128-2&t=zCmW3Rqbj9o1SMEr-1 

Ik zat heel erg met het idee dat we een unieke site moesten hebben, maar na het overleggen met het groepje hebben we toch een meer basic design gekozen. Want dat oogt ook fijn en is makkelijker te navigeren voor gebruikers.
![tech-w5-5](https://github.com/user-attachments/assets/7ec9861f-36a0-4563-957b-916ab1e4ac11)


**Coderen**

Tijdens het coderen was ik tegen een paar proberen gekomen zoals de javascript was niet goed gelinked aan mijn ejs, maar met hulp is het gelukt door ../ toe te voegen ervoor <script src="../static/script.js"></script>

![tech-w5-4](https://github.com/user-attachments/assets/b2e61792-4334-4815-93f6-267a528c4920)

Daarna ben ik deze week bezig geweest met de homepage van onze site en ik heb vooral wel moeite gehad met het grid, omdat ik er nooit eerder mee heb gewerkt. Het probleem zat dat het mij niet lukte om de images te kunnen aanroepen in mijn css waardoor de foto's niet goed in de div konden scalen. Ik heb dit kunnen fixen door deze [class^="cityCard"] img selector te gebruiken. 
. 

![tech-w5-6](https://github.com/user-attachments/assets/26b41db1-b1dc-4cfb-94a3-be31acd9c8a2)

**feedback**
* webkit of overflow x voor de scrollbar
* een witte img div achter de button en dan position bottom right

## Week 6

**button van card**

Deze week heb ik de button kunnen fixen en nu is het ook responsive. Dit heb ik gedaan door een svg van de witte shape erachter te maken en deze achter de button te plaatsen. Eerst was de hiërarchie van mijn html denk ik niet goed want de button nam steeds de hele container als de parent en niet alleen de div van de image, maar ik heb de html opnieuw geschreven en toen hij wel de image div als de parent.

![tech-wk6-2](https://github.com/user-attachments/assets/0734c1d8-ec45-4992-85be-8fb765f97adb)
![tech-wk6-1](https://github.com/user-attachments/assets/85b12371-68d3-4136-a651-f1bab5e199c3)

**navigatie van mobile**

Ik had eerst een hamburger menu gemaakt, maar ik was vergeten dat van het feedback dat we hadden gekregen was dat de meeste een voorkeur hadden voor een nav aan de onderkant. 

![tech-wk6-3](https://github.com/user-attachments/assets/66ec47a3-a8a1-4436-81aa-0717d251c3f7)

het lukte mij eerst niet en eerlijk gezegd kan ik niet meer herinneren wat ik heb gedaan om het te fixen.

Na een tijdje uitproberen was het mij eindelijk gelukt en ik heb een media query gezet zodat als het kleiner is dan 425px is dan verplaatst de nav naar beneden en worden log in en sign in verandert naar profile en gids wordt ook weggehaald en er is een search balk toegevoegd in het midden.

![tech-wk6-4](https://github.com/user-attachments/assets/1d2f10ce-1f90-4b73-8b7a-6e23788d6002)

**animatie**

Ik heb ook button en scroll animations toegevoegd & hart klikbaar

![image](https://github.com/user-attachments/assets/64ca25a4-50b8-4a88-8972-4408ffa80994)
![image](https://github.com/user-attachments/assets/97ca73b1-fadd-402d-a1f7-f9d2752be571)


**quiz resultaat pagina**

Omdat ik een witte svg had gebruikt voor de achtergrond van de button, was het op deze pagina wel te zien omdat de background hier blauw was. Dit was ook niet een svg die in in de html nog kon aanpassen. Na een tijdje zoeken online zag ik een css filter generator en heb ik in de css de foto van de witte achtergrond kunnen veranderen naar de juiste kleur blauw. 

![tech-wk6-5](https://github.com/user-attachments/assets/809cb1c3-c28a-4ac4-b605-36cb8189efcc)
![tech-wk6-6](https://github.com/user-attachments/assets/5a47316e-02fe-483d-b284-afd19fb7dca6)

**feedback**

* cursor bij hover veranderen
* kleur van button aanpassen

## week 7

![tech-wk7-1](https://github.com/user-attachments/assets/d8c81793-cae8-4390-ac71-cf0c35209578)

Ik heb de button verandert naar wit en de achtergrond wilden we ook eerst naar een donker blauw veranderd, maar we hebben uiteindelijk gekozen om dit toch niet te doen na feedback van onze klasgenoten aangezien zij vonden dat een lichte blauw meer het gevoel geeft van reizen en vriendelijker oogt. Ook ben ik begonnen met de zoekresultatenpagina en heb ik de zoekbalk en card veranderd naar een partial.

**zoekpagina**

![tech-wk7-5](https://github.com/user-attachments/assets/e1549986-1dcf-461c-ba2c-6072d093639a)
![tech-wk7-7](https://github.com/user-attachments/assets/4e9e5cf4-d96c-4d16-9736-58f05bff4bbd)


**log in & sign in form**

Voor de log in form lukte het mij niet om de button beneden te krijgen. Eerst had ik geprobeerd om de button met position absolute te verplaatsen maar dan zou de width van de button niet hetzelfde zijn als de input. Verder lukte het mij niet om te positioneren met flex, maar ik heb dit uiteindelijk kunnen fixen door de div van het formulier 100vh te geven en de input & de button allebei een margin-top auto te geven.

![tech-wk7-3](https://github.com/user-attachments/assets/84ea5470-490c-4c35-8af0-7ee0a979285e)
![tech-wk7-4](https://github.com/user-attachments/assets/38e664ce-aa74-4933-ac16-51b5f90e62d5)

Voor de laptopscherm heb ik een image geplaatst aan de linkerkant en de form aan de rechterkant. 

![tech-wk7-6](https://github.com/user-attachments/assets/32dc5bf7-12af-4903-bbaa-e5ad6e642c09)


Verder heb ik de account page gemaakt

![tech-wk7-8](https://github.com/user-attachments/assets/644f0e9a-4976-4472-b5ed-7deabbb181c8)

## Week 8

**Account**

Deze week heb ik de account page responsive gemaakt. Het idee was eerst om bij de favorieten te laten zien welke steden je laatst hebt bezocht en dat je kan sorteren op basis van stad of attractie. Deze heb ik hiervoor gekozen om weg te halen, omdat we niet kunnen tracken welke gebruikers laatst hebben bekeken en ook de api voor de attracties werkt niet helemaal als gepland. Dus heb ik hiervoor gekozen om de favorieten hier te plaatsen, hierdoor is het ook makkelijker te bereiken voor gebruikers. 

![tech-wk8-1](https://github.com/user-attachments/assets/483dabdf-d5fb-40ea-8aa2-9f45056db977)

en heb ik de settings gemaakt van het account

![tech-wk8-2](https://github.com/user-attachments/assets/27b348c1-1bed-4042-b4e4-83af3a4fc196)

**Zoekresultaten**

Bij het opmaken van de kaarten van de zoekresultaten kwam ik erachter dat als er maar 1 resultaat was dat de kaart vreemd ging gedragen en dit heb ik uiteindelijk kunnen fixen door een max-width te geven.

![tech-wk8-7](https://github.com/user-attachments/assets/81959ae6-3d84-4eef-9535-63e4bba321e9)
 
**Vriendenlijst**

We misten ook nog een pagina voor de vriendenlijst, dus die heb ik ook nog gemaakt. Je kan hier alleen je vrienden zien, omdat het niet een mogelijkheid is om hier nog iets mee te doen zoals verwijderen. Je kan wel hun naam en nummer zien. Daarom is deze pagina vrij simpel. 

![tech-wk8-3](https://github.com/user-attachments/assets/4a5edff4-9ae4-4e71-b7ea-0f509f1f715f)

**Sorteren**

Bij de zoekresultaten heb ik een knop toegevoegd zodat het ook sorteerbaar is van a tot z en andersom. Dit heb ik met behulp van de codepen kunnen doen. Ook ben ik begonnen met een filterfunctie voor de types: food, cultural and historical. Deze heb ik nu weggehaald, omdat we alleen de api gaan oproepen in de detailpagina. 

![image](https://github.com/user-attachments/assets/04e4ebb3-4b73-46a5-8d24-6db266e87bb3)


