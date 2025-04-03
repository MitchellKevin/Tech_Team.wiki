## Week 3

### Conceptualiseren
we zijn gaan brainstormen over Ideen voor een matching app uiteindelijk zijn we uitgekomen op een reis matching app voor studenten.
Daarnaast hadden we ook nog een paar andere ideen zoals een netflix film/serie matcher of de voedsel matching app.
 
### Oefenopdrachten

### job stories

* Wanneer ik met mijn werk naar het buitenland ga en ik heb een dag vrij,ik wil graag snel zien wat er leuk is in de buurt, de uitkomst is met behulp van de locatie dichtbijzijnde locatie's vinden.
* Wanneer ik toch iets anders daar wil doen dan ik had ingeplanned, wil ik graag snel zien wat er in daar te doen is, de uitkomst is met behulp van de data meerdere plekken in de stad laten zien.
* wanneer ik geen idee heb waar ik naartoe wil gaan, wil ik graag locaties voor me krijgen, de uitkomst is dat met behulp van de algoritme een leuke locatie vinden om naartoe te gaan.

### Oriënteren

## Week 4

### required api's
for de api hebben we gekozen voor de Travel Guide API

### concept

we zijn bezig geweest met een color pallet voor de website hier zijn we nog mee aan het experimenteren wat er idiaal is voor onze doelgroep en stijl.

![image](https://github.com/user-attachments/assets/9bfd4d3c-0241-400e-a307-c06fc731ae5b)



me fi scherm

![image](https://github.com/user-attachments/assets/1eef22cf-9566-43e3-9e80-86a997bfb844)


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
voor de dynamic pages wilde ik eerst de stad's naam uit de database halen om die aan te roepen samen met de api zodat het niet 1 stad is de hele tijd.
Dat heb ik gedaan met een nieuwe functie genaamd fetchdbdata() deze functie zorgt ervoor dat de destinations collections wordt aangeroepen (collection waar de stad data in zit) waar ik vervolgens specifieker de city uit wil halen dat deed ik met .findOne en dan (city: cityname) waarna ik die return door de const aan te roepen van de .findOne.

![image](https://github.com/user-attachments/assets/a1db57a3-cd9a-42c8-a278-6d03e56caaf6)

Daarnaast zet ik in de app.get waar ik de api en location in wil aanroepen dezelfde constant als de return en wat ik daarbij doe is ik roep de functie fetchdbdata aan en ik verander de variable naar wat ik wil veranderen zoals fetchdbdata("amsterdam")deze zou ik later ook nog kunnen veranderen naar de correcte destination page en dan roep ik hem aan via de travelguideapi(cityData) dat ik uiteindelijk dataString hebt genoemd.

![image](https://github.com/user-attachments/assets/4cf656fc-2edc-4302-ac97-831054ede4e3)

maar ik moet deze cityData ook nog oproepen via de api zelf daarbij heb ik de travelguideapi van eerder verkleined en compacter gemaakt waardoor ik ook makkelijker in de code kan zeggen dat ik de region van de api wil ophalen met de data van cityData daarbij moet er ook nog specifiek aangegeven worden dat je zoekt voor de city naam van de database dat doe je door cityData.city want cityData zelf haalt de volledige lijst van destinations op.

![image](https://github.com/user-attachments/assets/ba20cfbc-9941-4bb0-af51-3ba41a4126d6)


nou nu wilden we in de search ook de api data krijgen via de search als je naar een specifieke stad zoekt dat je de api info van die specifieke stad dat had ik eerder all klaar gemaakt daarvoor en het enige wat we daarvoor moeten veranderen is de results die we krijgen van de search in de fetchdbdata() te zetten dat doen we door fetchdbdata(results[0].city) hierbij zoekt hij de eerste beste city want de computer telt op vanaf 0.

![image](https://github.com/user-attachments/assets/8c43e797-b478-45bb-b93c-3a2d2325d594)



### haal database destinations op en zet het in de quizresults page

hiervoor heb ik de database opgehaald zodat ik die kan veranderen naar een array waardoor ik daarna de math.random 1 set van de destinations collection kan pakken en die kan ik dan doorsturen naar de result page van de destination.

![image](https://github.com/user-attachments/assets/da9b0c62-102f-461f-9882-4794441934f6)


### maken van dynamic pages

ik ben zelf ook nog bezig geweest met dynamic pages of meer rerouting van de database destinations
oftewell je haald de database op en dan haal je naam op en dan gebruik je die om de 1ste city naam op te halen en die laat je dan zien via res.render en hierbij krijg je ook nog een nette routing door boven bij de app.get de city/cityName aan te roepen.

![image](https://github.com/user-attachments/assets/cce1b390-c5ee-4faf-b9f9-13ce35dfa606)
 

### haal de volledige destination op en zet het neer op de frontend

voor de quizresult page heb ik ook nog alle destination data op moeten halen dit heb ik gedaan door de const aan te roepen van de server.js en dat te zetten op de frontend met <%- destinations -%> dan roep je alles aan van de database maar voor de frontend willen we meer de specifieke dingen aanroepen dat doen we door punt te gebruiken dus al zou ik de city naam willen weergeven doen we destinations.city en dat kan je gebruiken voor alles dat in de database staat.

![image](https://github.com/user-attachments/assets/268c327c-4a6e-40f4-97c7-0d9f8bbf4316)

![image](https://github.com/user-attachments/assets/c327081b-316a-43d5-8949-fbb2ecd06562)

Daarnaast heb ik ook de verwijzing van de quiz naar quizresultaat gedaan dat kon je doen door in de form action te veranderen naar .quizzResultaat maar dan zou hij het niet gelijk doen want je moet de pagina nog de method GET geven want voor deze pagina gebruiken we app.get inplaats van post.

![image](https://github.com/user-attachments/assets/d475cedf-d61b-4eea-956c-ac6300133f4c)






