## Week 3

### Conceptualiseren
We zijn gaan brainstormen over ideeën voor een matching-app. Uiteindelijk zijn we uitgekomen op een reismatching-app voor studenten. Daarnaast hadden we ook nog een paar andere ideeën, zoals een Netflix film/serie-matcher of een voedselmatching-app.

### job stories

* Wanneer ik met mijn werk naar het buitenland ga en ik heb een dag vrij,ik wil graag snel zien wat er leuk is in de buurt, de uitkomst is met behulp van de locatie dichtbijzijnde locatie's vinden.
* Wanneer ik toch iets anders daar wil doen dan ik had ingeplanned, wil ik graag snel zien wat er in daar te doen is, de uitkomst is met behulp van de data meerdere plekken in de stad laten zien.
* wanneer ik geen idee heb waar ik naartoe wil gaan, wil ik graag locaties voor me krijgen, de uitkomst is dat met behulp van de algoritme een leuke locatie vinden om naartoe te gaan.

## Week 4

### required api's
for de api hebben we gekozen voor de Travel Guide API

### concept

We zijn bezig geweest met een kleurenpalet voor de website. Hier zijn we nog mee aan het experimenteren om te bepalen wat ideaal is voor onze doelgroep en stijl.

![image](https://github.com/user-attachments/assets/9bfd4d3c-0241-400e-a307-c06fc731ae5b)



me fi scherm

![image](https://github.com/user-attachments/assets/1eef22cf-9566-43e3-9e80-86a997bfb844)


## Week 5

### API

Voor week 5 ben ik bezig geweest met het ophalen van de API. Daarvoor maakten we gebruik van de npm package node-fetch. Hiermee probeerde ik de API op te halen naar de website, maar wat bleek, is dat de node-fetch package niet werkte met deze RapidAPI, waardoor er de hele tijd een error terugkwam dat fetch geen functie was.

![image](https://github.com/user-attachments/assets/2bd70e81-37b3-42a2-8ba1-e1c338beaf62)
![image](https://github.com/user-attachments/assets/ca6b60e2-8056-48d6-aada-8becc9043e1b)


Uiteindelijk, toen ik erachter kwam dat het de node-fetch was die niet werkte, ben ik overgestapt naar Axios. Na alles veranderd te hebben, lukte dit wel en kwam alle nodige data naar de website.

![image](https://github.com/user-attachments/assets/fdffd6af-d6ab-4766-92c9-39a86979184b)


Uiteindelijk ben ik nog bezig geweest met experimenteren met de API, waaruit bleek dat we maar een limiet van 10 API-requests kunnen doen voor deze API en dat is voor ons veel te weinig.


![image](https://github.com/user-attachments/assets/ca5ff6eb-310b-4f28-9466-2268cd45c8a3)

## week 6

### api converten van data naar json frontend

Voor de API wilden we deze informatie op de frontend tonen, dus ben ik bezig geweest met de API aan te roepen en dan over te zetten naar JSON en dat door te sturen naar de frontend. Dit deed ik door middel van JSON.stringify() en dan request ik de response.data dat de API al ophaalde in de console van vorige week.

![image](https://github.com/user-attachments/assets/63939a02-f4e0-4955-bcee-0ebf15cfeab8)

Daarna wilden we de JSON-data doorsturen naar de frontend en de locatiepagina. Dat doen we bij de app.get van de locatie. Daar maken we een const-variabele aan dat we dataString noemen (vanwege dat het de data naar een string verandert) en die haalt de API-functie op. Daarna roepen we de dataString-variabele op in de res.render van de pagina.

![image](https://github.com/user-attachments/assets/b70c43f2-457b-43f7-803f-885d5166a1e0)


Deze moet ook nog aangeroepen worden op de frontend-pagina zelf. Dat doen we door de dataString-variabele aan te roepen. Dat deed ik door middel van <%- dataString -%>.
Hiermee roepen we de dataString aan, maar dat moet dan wel in een tekstelement zoals de <p> of <h1> element. Deze data gebruikt dus een unescaped text, maar vanwege dat het de API-data aanroept, zal de gebruiker zelf geen code in onze website kunnen zetten. Maar al zouden we een JSON-bestand hebben en dat overzetten in de database, dan is het handig om het te verwisselen naar een escaped text door de <%- te veranderen naar <%= .

![image](https://github.com/user-attachments/assets/d63a9ceb-f38e-4ad0-97aa-fd6cd406cbad)
 

### api overzetten naar json

Vanwege dat onze API maar 10 pull-requests geeft, hebben we als groep besloten om deze API-data te converteren naar JSON, zodat we de data altijd kunnen pullen zonder limiet. Maar om dit te doen, heb ik gezocht naar manieren om via een tool de API-data te converteren naar JSON. Helaas is er geen manier om het op die manier te converteren.
![image](https://github.com/user-attachments/assets/6336914d-3b55-4a6a-98fc-8563d41a08dd)

Daarom heb ik uiteindelijk de data dat ik ophaal van de API overgezet in een JSON-bestand. Helaas werd de data niet volledig in JSON vertoond, dus moest ik handmatig het JSON-bestand veranderen naar correct JSON.
![image](https://github.com/user-attachments/assets/586aaf08-d790-4cda-9007-616895ff1a3e)

## Week 7

### merge conflicts
In week 7 zijn we bezig geweest met alle merge conflicts die we hadden. We hadden allemaal in onze eigen branch gewerkt, dus er moest heel veel gemerged worden in Git. Daar zijn we een tijd mee bezig geweest.

![image](https://github.com/user-attachments/assets/6699a7db-e3db-4094-bed6-e169dbb46dc6)
Voorbeeld van merge conflict(had helaas niet veel screenshots van merge conflicts)

### technische tekeningen
Daarnaast ben ik die week bezig geweest met een technische tekening van het algoritme die we willen bouwen. Dit proberen we volledig in kaart te brengen, zodat het makkelijk voor mij is met hoe de structuur is, waardoor ik makkelijker de structuur kan coderen.

![image](https://github.com/user-attachments/assets/77e91a1e-332d-45bc-b8c6-6c6c3461cc8c)

## week 8

### api data naar dynamic page via database (en ophalen via city)

Voor de dynamic pages wilde ik eerst de stadsnaam uit de database halen om die aan te roepen samen met de API, zodat het niet 1 stad is de hele tijd. Dat heb ik gedaan met een nieuwe functie genaamd fetchdbdata(). Deze functie zorgt ervoor dat de destinations collections wordt aangeroepen (collection waar de stad data in zit), waar ik vervolgens specifieker de city uit wil halen. Dat deed ik met .findOne en dan (city: cityname), waarna ik die return door de const aan te roepen van de .findOne.

![image](https://github.com/user-attachments/assets/a1db57a3-cd9a-42c8-a278-6d03e56caaf6)

Daarnaast zet ik in de app.get waar ik de API en location in wil aanroepen dezelfde constant als de return en wat ik daarbij doe is ik roep de functie fetchdbdata aan en ik verander de variabele naar wat ik wil veranderen zoals fetchdbdata("amsterdam"). Deze zou ik later ook nog kunnen veranderen naar de correcte destination page en dan roep ik hem aan via de travelguideapi(cityData) dat ik uiteindelijk dataString hebt genoemd.

![image](https://github.com/user-attachments/assets/4cf656fc-2edc-4302-ac97-831054ede4e3)

Maar ik moet deze cityData ook nog oproepen via de API zelf. Daarbij heb ik de travelguideapi van eerder verkleind en compacter gemaakt, waardoor ik ook makkelijker in de code kan zeggen dat ik de region van de API wil ophalen met de data van cityData. Daarbij moet er ook nog specifiek aangegeven worden dat je zoekt voor de city naam van de database, dat doe je door cityData.city, want cityData zelf haalt de volledige lijst van destinations op.

![image](https://github.com/user-attachments/assets/ba20cfbc-9941-4bb0-af51-3ba41a4126d6)


Nu wilden we in de search ook de API data krijgen via de search als je naar een specifieke stad zoekt dat je de API info van die specifieke stad. Dat had ik eerder al klaargemaakt daarvoor en het enige wat we daarvoor moeten veranderen is de results die we krijgen van de search in de fetchdbdata() te zetten. Dat doen we door fetchdbdata(results.city). Hierbij zoekt hij de eerste beste city, want de computer telt op vanaf 0.

![image](https://github.com/user-attachments/assets/8c43e797-b478-45bb-b93c-3a2d2325d594)



### haal database destinations op en zet het in de quizresults page

Hiervoor heb ik de database opgehaald zodat ik die kan veranderen naar een array, waardoor ik daarna de Math.random 1 set van de destinations collection kan pakken en die kan ik dan doorsturen naar de result page van de destination.

![image](https://github.com/user-attachments/assets/da9b0c62-102f-461f-9882-4794441934f6)


### maken van dynamic pages

Ik ben zelf ook nog bezig geweest met dynamic pages of meer rerouting van de database destinations. Oftewel, je haalt de database op en dan haal je de naam op en dan gebruik je die om de 1ste city naam op te halen en die laat je dan zien via res.render en hierbij krijg je ook nog een nette routing door boven bij de app.get de city/cityName aan te roepen.

![image](https://github.com/user-attachments/assets/cce1b390-c5ee-4faf-b9f9-13ce35dfa606)
 

### haal de volledige destination op en zet het neer op de frontend

Voor de quizresult page heb ik ook nog alle destination data op moeten halen. Dit heb ik gedaan door de const aan te roepen van de server.js en dat te zetten op de frontend met <%- destinations -%>. Dan roep je alles aan van de database, maar voor de frontend willen we meer de specifieke dingen aanroepen. Dat doen we door een punt te gebruiken. Dus al zou ik de city naam willen weergeven, doen we destinations.city en dat kan je gebruiken voor alles dat in de database staat.

![image](https://github.com/user-attachments/assets/268c327c-4a6e-40f4-97c7-0d9f8bbf4316)

![image](https://github.com/user-attachments/assets/c327081b-316a-43d5-8949-fbb2ecd06562)

Daarnaast heb ik ook de verwijzing van de quiz naar quizresultaat gedaan. Dat kon je doen door in de form action te veranderen naar .quizzResultaat, maar dan zou hij het niet gelijk doen, want je moet de pagina nog de method GET geven, want voor deze pagina gebruiken we app.get inplaats van post.

![image](https://github.com/user-attachments/assets/d475cedf-d61b-4eea-956c-ac6300133f4c)






