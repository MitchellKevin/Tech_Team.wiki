## Week 3

### Conceptualiseren
we zijn gaan brainstormen over Ideen voor een matching app uiteindelijk zijn we uitgekomen op een reis matching app voor studenten.
Daarnaast hadden we ook nog een paar andere ideen zoals een netflix film/serie matcher of de voedsel matching app.
 
### Oefenopdrachten

### Oriënteren

## Week 4

### required api's
for de api hebben we gekozen voor de Travel Guide API

### concept

we zijn bexzig geweest met een color pallet voor de website hier zijn we nog mee aan het experimenteren wat er idiaal is voor onze doelgroep en stijl.

![image](https://github.com/user-attachments/assets/e03a254f-b285-45d5-bfae-3479ea1e7c31)


me fi scherm

![image](https://github.com/user-attachments/assets/07533314-3e00-4d6b-a6e5-0ee9d3ce589d)

## Week 5

### API

voor week 5 ben ik bezig geweest met de api ophalen daarvoor maakte we gebruik van de npm package node-fetch hiermee probeerde ik de api op te halen naar de website, maar wat bleek is dat de node-fetch package niet werkte met deze rapidapi waardoor er de hele tijd een error terug kwam dat fetch geen function was.

![image](https://github.com/user-attachments/assets/2bd70e81-37b3-42a2-8ba1-e1c338beaf62)
![image](https://github.com/user-attachments/assets/ca6b60e2-8056-48d6-aada-8becc9043e1b)


uiteindelijk toen ik erachter kwam dat het de node-fetch was die niet werkte ben ik over gestapt naar axios na alles veranderen lukte dit wel en kwam al het nodige data naar de website.

![image](https://github.com/user-attachments/assets/fdffd6af-d6ab-4766-92c9-39a86979184b)


uiteindelijk ben ik nog bezig geweest met experimenteren met de api waaruit bleek dat we maar een limiet van 10 api requests kunnen doen voor deze api en dat is voor ons veelste weinig.


![image](https://github.com/user-attachments/assets/ca5ff6eb-310b-4f28-9466-2268cd45c8a3)

## week 6

### api converten van data naar json frontend

voor de api wilden we deze informatie op de frontend tonen dus ben ik bezig geweest met de api callen en dan overzetten naar json en dat doorsturen naar de frontend dit deed ik doormiddel van json.stringify() en dan request ik de response.data dat de api all ophaalde in de console van vorige week.

![image](https://github.com/user-attachments/assets/63939a02-f4e0-4955-bcee-0ebf15cfeab8)

daarna wilden we de json data doorsturen naar de frontend en de locatie page dat doen we bij de app.get van de locatie daarmaken we een const variable aan dat noemen we dataString (vanwege dat het de data naar een string veranderd) en die haalt de api function op en daarna roepen we de datastring variable op in de res.render van de pagina.

![image](https://github.com/user-attachments/assets/b70c43f2-457b-43f7-803f-885d5166a1e0)

deze moet ook nog aangeroepen worden op de frontend pagina zelf dat doen we door de dataString variable aan te roepen dat deed ik doormiddel van <%- dataString -%> hiermee roepen we de dataString aan maar dat moet dan wel in een text element zoals de p of h1 element deze data gebruikt dus een unescaped text maar vanwege dat het de api data aanroepen zal de gebruiker zelf geen code in onze website kunnen zetten, maar al zouden we een json bestand hebben in en dat overzetten in de database dan is het handig om het te verwisselen naar een escaped text door de <%- te veranderen naar <%= .

![image](https://github.com/user-attachments/assets/d63a9ceb-f38e-4ad0-97aa-fd6cd406cbad)
 

### api overzetten naar json

vanwege dat onze api maar 10 pull request geeft hebben we als groep besloten om deze api data to converten naar json zodat we de data altijd kunnen pullen zonder limiet.
maar om dit te doen heb ik gezocht naar manieren om via een tool de api data te converten naar json helaas is er geen manier om het op die manier te converten.
![image](https://github.com/user-attachments/assets/6336914d-3b55-4a6a-98fc-8563d41a08dd)

daarom heb ik uiteindelijk de data dat ik ophaal van de api overgezet in een json bestand helaas werd de data niet volledig in json vertoond dus moest ik handmatig de json bestand veranderen naar correct json.
![image](https://github.com/user-attachments/assets/586aaf08-d790-4cda-9007-616895ff1a3e)

## Week 7

### merge conflicts
In week 7 zijn we bezig geweest met alle merch conflicts die we hadden we hadden allemaal in onze eigen branch gewerkt dus er moest heel veel gemerged worden in git daar zijn we voor een tijd mee bezig geweest

![image](https://github.com/user-attachments/assets/6699a7db-e3db-4094-bed6-e169dbb46dc6)
Voorbeeld van merge conflict(had helaas niet veel screenshots van merge conflicts)

### technische tekeningen
daarnaast ben ik die week bezig geweest met een technische tekening van het algoritme die we willen bouwen dit proberen we volledig in kaart te brengen zodat het makkelijk voor mij is met hoe de structuur is waardoor ik makkelijker het structuur kan coderen.

![image](https://github.com/user-attachments/assets/77e91a1e-332d-45bc-b8c6-6c6c3461cc8c)

## week 8

### api data naar dynamic page via database (en ophalen via city)

### 


