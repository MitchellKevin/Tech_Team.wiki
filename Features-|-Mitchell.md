# Week 3

## Conceptualiseren
* Reis matching site, dit bepaald welke reis perfect is voor jou

![image](https://github.com/user-attachments/assets/a4539212-0548-45d4-82ab-27fbbc9e7b64)

* Recepten app dat recepten matched met je ingrediënten thuis

## Formulieren koppelen aan de server
Dit is de functie die koppel codes maakt van de input uit de formulieren voor mijn ejs file. Met res.render geef ik de opdracht om het user.ejs file te 
openen in de browser.

![image](https://github.com/user-attachments/assets/bb891165-8ca2-42e1-b541-fcd11075a4ce)

Bij de afbeelding hierboven staat mijn code voor mijn user.ejs file.
![image](https://github.com/user-attachments/assets/cfc55e14-2a7e-4aba-a2fc-ede6688e6278)

## Formulieren doorsturen naar de database
Problemen:
1. IP moest aangepast worden
Afbeelding: 
![image](https://github.com/user-attachments/assets/d81103ad-9294-4356-b069-2a4409e970a7)

2. Password moest toegevoegd worden aan de uri link
![image](https://github.com/user-attachments/assets/171955ad-64e9-4db8-8300-531eaa38542c)


3. Data werd verstuurd naar een database. Er werd door de server één aangemaakt i.p.v. dat hij de Tech_Test veranderde
![image](https://github.com/user-attachments/assets/bf0fccd0-5b04-4a47-8626-0d93d1eeaecf)

### Stappen
De eerste stap was een formulier maken waarin de input kan worden opgeslagen.
![image](https://github.com/user-attachments/assets/74cd6f1a-db29-4493-9789-74b813e703e1)

Tweede stap is de server te laten connecten aan de mongodb database. 
![image](https://github.com/user-attachments/assets/fa7557b1-afb1-4d4c-becf-ccc7b5768ecc)

Derde stap was de code koppel codes versturen naar de database.
![image](https://github.com/user-attachments/assets/3a1ac2b4-6bf7-416f-8715-25b0dc75ab26)
![image](https://github.com/user-attachments/assets/3ba46696-de60-4d23-986b-d90b73f74647)


## Job Story's
1. Wanneer ik moeite heb met een reis zoeken, wil ik met de website een passende reis voor mij vinden, de uitkomst is dit zal gebeuren met de ingegeven data.
2. Wanneer ik weinig tijd heb om een reis te zoeken die bij mij past, wil ik graag een website die dit snel voor mijn kan doen, de uitkomst zal zijn dat ik met een paar simpele vragen precies vind wat ik nodig heb
3. Wanneer ik geen zin heb om alle informatie te zoeken over die plek, wil ik graag dat alle belangrijke data overzichtelijk te vinden is op de website, de uitkomst is dat de belangrijke informatie gebaseerd op de input van de gebruiker staan bij de gekozen stad.

# Week 5
Polaroid shake animation on hover:
![image](https://github.com/user-attachments/assets/e98eec84-eb83-43ab-8f0b-46e5e956cd80)

## Sorting

![image](https://github.com/user-attachments/assets/13f92838-dc9d-415b-b5ad-e084be8550bf)


## Security
Controleren of belangrijke pagina's beveiligd zijn zodat met de volgende command je niet zomaar naar andere mensen hun account zou kunnen:

![image](https://github.com/user-attachments/assets/044520a2-0d35-4ef9-afc3-e32455d06d05)

Verder over encryption. Options zijn bijvoorbeeld hashen, maar het leek me wel intressant om een eigen encryption te maken met bijv reverse binairy. Dus het wachtwoord wordt omgezet naar binary en dan simpelweg omgedraaid. Dit zal minder reken kracht kosten dan hashen.

Cursus volgen over cybersecurity:
![image](https://github.com/user-attachments/assets/8a5a34bb-d37c-4d30-97ac-d2befdfe2d0e)
![image](https://github.com/user-attachments/assets/1ea5adb6-8bac-4eb5-ba68-4dcd34c21a0e)
[TryHackMe Summary.pdf](https://github.com/user-attachments/files/19159583/TryHackMe.Summary.pdf)




# Week 5
## Encryption
In week 5 heb ik gewerkt aan een account aanmaken en encryptie van het wachtwoord. Ik begon met kijken naar de verschillende soorten encryption:

![image](https://github.com/user-attachments/assets/6617dc70-f8ca-49c1-9d59-140400149375)

Uit deze mogelijkheden ging ik aan de slag met AES(Advanced Encryption Standard), want dit is een van de meest gebruikte en mogelijk om te maken zonder jaren ervaring nodig te hebben.

![image](https://github.com/user-attachments/assets/e08b03c7-32cc-4d97-8a67-65b07d0e894e)

Het encryptie op een hoge niveau, maar het probleem was dat je een private IV nodig had. Om dit bij elke gebruiker te doen zou voor extra complexiteit zorgen dit niet nodig zou zijn. Dus als oplossing koos ik uiteindelijk voor het veelgebruikte alternatief hash. Ik koos voor de beveiliging van tien saltrounds. De overweging was dat als je meer doet, het langer duurt en hoe meer rondes je doet hoe beter het encrypted wordt.

![image](https://github.com/user-attachments/assets/e1f9fd70-4e83-4e5b-9a12-53bdb8103c50)

Na tien salt rounds zag het wachtwoord er zo uit:

![image](https://github.com/user-attachments/assets/de76e94e-7687-498f-a5b6-c824aada047f)
![image](https://github.com/user-attachments/assets/89ef9212-8017-43b0-b9e3-41047996bf0c)

## Log in
Het volgende punt waaraan ik had gewerkt was om te checken of het wachtwoord klopt:

![image](https://github.com/user-attachments/assets/d1168f14-8871-47e1-9abf-87a269eb8cfa)

## Multer
Multer had ik gemaakt, zodat gebruikers pfp krijgen voor meer personalisatie, de path van de pfp stuurt die naar de database:

![image](https://github.com/user-attachments/assets/90bda85f-5d61-44e7-830d-b42cceb560ac)
![image](https://github.com/user-attachments/assets/90890dca-6a6b-4bff-9c1b-3d9e2578f107)
![image](https://github.com/user-attachments/assets/b2f760a4-0d22-4e03-9b8f-d9dd73b567da)

![image](https://github.com/user-attachments/assets/22d12947-faa9-4cce-8aea-16fd5e0c3ecc)

##Security
Danny had gezegd tijdens zijn presentatie dat security de verantwoording is van de programmeurs, daarom besloot ik me om me een beetje te verdiepen ik had namelijk alleen nog ervaring in netwerk beveiliging met bijv wireshark, maar ik kon wel even een refresh krijgen van de stof en de rest van de basis. Ik besloot dus via tryhackme de pre-security cursus te volgen:

https://tryhackme-certificates.s3-eu-west-1.amazonaws.com/THM-F8G0OCWETW.pdf

Array van database gegevens:
Ik wilde een array maken van gebruikers, zodat ik de _id kon gebruiken voor een dynamische url. 

![image](https://github.com/user-attachments/assets/3367ed11-a130-48a6-aab7-ba10ddbc00a8)
![image](https://github.com/user-attachments/assets/17afd0dc-90c2-4dc3-9242-d5ddca312e5b)

Tijdens de feedback sessie zei Berry dat het niet nodig was en dat ik het beter kon oproepen via de database. Hier ging ik later mee verder.

Feedback:

* JSON file is niet nodig vraag met de gebruikersnaam als de inlog correct geeft hij de id mee om in de url te kunnen plaatsen om de account pagina te openen

* Opslaan dingen in de database te koppelen met de id van het reizen database

* Session/coockie opzetten als je inlogt

# Week 6
## Sessions vs JWT
In week 6 ben ik bezig geweest met de volgende punten:
* Sessions vs JWT
* ESLINT
* Minify
* Routing
* Begin van search

Laten we beginnen met dat de computer moest onthouden dat de gebruiker op de webpagina was ingelogd. De twee methodes hiervoor zijn Sessions en JWT. Sessions waren tijdens de les uitgelegd, maar JWT leek me ook wel intressant om te onderzoeken en testen voor ik een besluit maak.

De voordelen met JWT:
* Groot schaalbaar
* Complexer
* Server storage

De voordelen met sessions:
* In de les gehad
* Simpeler
* Minder schaalbaar
* Client storage

De uiteindelijke keuze die ik had gemaakt na beide geimplementeerd te hebben was Sessions, want we hadden die scalability momenteel niet nodig. Dus nadat ik een token van JWT werkend had om te laten genereren, ben ik verder gegaan met sessions/cookies om te checken of de gebruiker ingelogd was. 

![image](https://github.com/user-attachments/assets/9701a8b9-fdef-437a-898f-daaba5969cf3)
![image](https://github.com/user-attachments/assets/8f653735-808a-42ce-ad12-09a39582bdb4)
![image](https://github.com/user-attachments/assets/9c652e0f-9f2e-4b82-a033-aa3dadc17fdb)

Ben uiteindelijk gegaan voor sessions, want voor dit is het nog niet nodig om op client based te werken gezien we niet hoeven te scallen en dan maak ik het onnodig ingewikkelder.

## ESLINT Minify
Verder had ik die week nog gewerkt aan EsLint opzetten en Minify:

![image](https://github.com/user-attachments/assets/3a402b99-1743-4574-9ec1-ce66196b4cf1)
![image](https://github.com/user-attachments/assets/e84faaac-e9a4-46eb-bd62-c148024db623)

## Routing
Ik had deze week voor alle mogelijke pagina’s routes aangemaakt, zodat de front-end’ers daar niet op te hoefde wachten. 
![image](https://github.com/user-attachments/assets/68b165aa-cafc-4514-a520-5b070aa4aba4)

## Search
We hadden tijdens de les geleerd hoe we een zoekbalk moesten maken. Dit had ik dus geprobeerd en dan de zoek aanvraag in de query(url) zetten, zodat die dynamische aangepast wordt.

![image](https://github.com/user-attachments/assets/7e191172-fb03-47cd-b801-fd3e5026b226)
![image](https://github.com/user-attachments/assets/5524c5b9-d084-4655-a798-31a4fdef5cee)
![image](https://github.com/user-attachments/assets/bf674889-d412-44a8-904e-ec8a9eed4a0c)

# Week 7
## Save integration with db
De volgende stap voor mijn back-end avontuur was om de mogelijkheid te creëren om likes en integratie toe te voegen aan de database, zodat de gebruikers hun bestemmingen kunnen opslaan en later kunnen terug vragen.

![image](https://github.com/user-attachments/assets/a6fea7a8-8782-4ada-9c6f-9752ae883fba)
![image](https://github.com/user-attachments/assets/b0cfc978-ad71-4c99-8269-6ba411348f7f)
![image](https://github.com/user-attachments/assets/58556981-943a-45a2-b2e4-d3dde23778f2)
![image](https://github.com/user-attachments/assets/6ccd6428-e162-42a2-9592-c57b02fe4fc1)
![image](https://github.com/user-attachments/assets/fd843cf0-3006-46a3-830d-99f7a3c24839)


## Show matches
Dit werd één van de meest complexe onderdelen van mijn back-end avontuur. De gebruiker moet met mensen die dezelfde interesses hebben in de landen kunnen matchen met elkaar. Hiervoor had ik eerste wel een concept nodig om het overzichtelijk in mijn hoofd te kunnen verwerken. Kijk het concept:

![image](https://github.com/user-attachments/assets/0095242a-46ff-4778-a5d5-2e5cbcc3883d)
Mijn eerste succes was dat je ziet welke andere gebruikers een land intressant vonden, maar dit was voor maar één bestemming. Gebruikers kunnen natuurlijk meerdere bestemmingen liken.

![image](https://github.com/user-attachments/assets/aba3c910-0bb3-4be6-b4d6-2946dcf9b638)
![image](https://github.com/user-attachments/assets/67b42124-c5d0-4ac1-b83f-5a538b2d8e24)
Daarna ging ik werken aan dat de gebruiker dus meerdere dingen kon liken en dat de gebruiker zag wat de gebruikers dan hadden geliked. Ook moest ik ervoor zorgen dat de checkbox marked of unmarked waren op basis van of de bestemming al in de database zat.

![image](https://github.com/user-attachments/assets/f7c80d47-cdc3-47cf-9010-17a733c1220c)
De volgende stap was om echt te kunnen matchen met mensen. Dus bij /friendlist in de url dan kon je zien welke mensen dezelfde bestemming interesses hebben en dan kon de gebruiker deze mensen accepteren of weigeren op basis van het antwoord wat de gebruiker gaf moest de volgende dingen gebeuren. Als je accepteert dan wordt de data in de database array friends geplaatst en als ie wordt ge-reject dan wordt hij uit de database verwijderd. Verder konden deze gebruikers die geweigerd werden niet meer opnieuw in de friendlist komen. Deze gebruikers werden in de database opgeslagen met de _id van de gebruiker. Deze gebruiker kon dan opgeroepen worden in de pagina /friends met alle informatie die nodig was erbij, dus telefoonnummer, gebruikersnaam en profielfoto. 

Kan nu meerdere locatie matching zien
![image](https://github.com/user-attachments/assets/5f2c6f87-656b-476e-b1a0-8483ffe2ac6c)

Dit zijn de mogelijke matches kijkend naar gezamenlijke opgeslagen steden
![image](https://github.com/user-attachments/assets/8d145483-3fa7-4d4a-9033-f97b3610e248)
![image](https://github.com/user-attachments/assets/4faa0f5d-d69b-4529-a251-4c433b2fbd11)
![image](https://github.com/user-attachments/assets/7f4f1c0a-d5b2-46bc-b784-14b797e3f0e6)
![image](https://github.com/user-attachments/assets/505e89f7-b6db-4d6d-8c15-c42cc1120b77)

## Week 8
# shows img from db
Volgende punten waren:
Dynamic Paging
UD toevoegen aan account (CRUD)
Searchbar final
Citycards
API


Dynamic Paging
Voor dynamic paging moest ik op alle pagina's dynamische data halen uit de database. Dit waren de pagina’s:
* index (/)
* Dashboard (/dashboard)
* Dashboard settings (/dashboardSettings)
* Search Resultaat(regex)
* Quiz result (/quizResult)
* Friendlist (/friendlist)
* Friends (/friends)

## UD toevoegen aan account (CRUD)
Ik had Update toegevoegd in de zin van dat de gebruiker zijn wachtwoord kan wijzigen en delete wat van zichzelf sprekend is om hun account te kunnen verwijderen uit de database. 

![image](https://github.com/user-attachments/assets/247451d9-cf19-46f3-8a43-b90996a0446d)
![image](https://github.com/user-attachments/assets/d7d2030d-a7ba-4db4-8d2a-4c4d2d8bd3ff)
![image](https://github.com/user-attachments/assets/3ad0e923-20d0-475a-96c9-4bc0faa7c314)
![image](https://github.com/user-attachments/assets/4a353e47-fd4e-4682-b9ee-51df624f37cd)



![image](https://github.com/user-attachments/assets/e032d4a6-2be2-427b-bb5b-e035245d4ca0)
Als de gebruiker zijn wachtwoord wil verwijderen, krijgt de gebruiker eerst nog een melding of het zeker is en dat het niet ongedaan kan worden gemaakt.

## Final dynamic searchbar
Volgende punt op de agenda was de zoekbalk. Die werkt op de manier dat hij de zoek aanvraag net als de eerdere zoekbalk in de query zet. Deze query leest de server dan en controleert welke data uit de database hoort bij dit zoekresultaat.

![image](https://github.com/user-attachments/assets/3d6f8e30-4806-410d-a237-6fd8d70a2d7c)
![image](https://github.com/user-attachments/assets/c3826bc1-265c-4460-bf14-0f3977814539)
![image](https://github.com/user-attachments/assets/4d8ca9ec-2f03-4fc9-bdb8-2fe8b58e2b32)
![image](https://github.com/user-attachments/assets/6b137e17-9a42-4a49-a239-cf4b8d4ff9f2)


![image](https://github.com/user-attachments/assets/615d0886-f0b1-47ed-8929-50bbf3364039)

# Destination Tiles(citycards)
Een belangrijk onderdeel voor de website was dat de steden geliked kunnen worden, omdat dit de basis is voor de matching feature. Dit was nog best een uitdaging, want de cityCards waren eerst partials die elke keer gedulicated waren. Ik kon geen value mee sturen aan zo gezegd luch. Dus ik moest de cityCards eerst dynamic maken met een foreach loopt hij door alle bestemmingen in de database en vult de informatie in de cityCards, doordat elke cityCard nu allemaal uniek zijn kon ik mijn like-ing van eerder proberen te intergeren met de front-end. Dit werkte, maar de gebruiker krijgt alleen nog geen feedback, maar hier had ik helaas geen tijd meer voor.

![image](https://github.com/user-attachments/assets/34496115-6a59-4352-b84b-1f6194990a6a)

Gebruik gemaakt van een foreach om door alle plekken heen te gaan
![image](https://github.com/user-attachments/assets/faeb41e9-e9b6-492c-bc63-7565eebcec9c)

![image](https://github.com/user-attachments/assets/3f0225a8-e949-4988-96dd-3c66531f2b1c)
![image](https://github.com/user-attachments/assets/2e2426c6-d118-46b2-a709-95d43e3d0a40)

## API
De Api was eigenlijk niet mijn taak, maar die van Wesley. Het probleem was dat Wesley er na 4 weken niet uitkwam. Dit was erg vervelend, want we hadden hem wel nodig. Bij mijn vorige project werd ik door de docenten op mijn vingers getikt door(Aranea), dat ik niet alles op mezelf mocht nemen en anderen ook een kans moest geven. Dit heb ik nu (redelijk) opgevolgd, maar op de laatste dag was ik er klaar mee en had ik de api zelf werkend gemaakt, want we konden niet langer wachten. Ik voelde me niet prettig met de situatie, maar we hadden het echt nodig, we konden niet langer wachten met de API data. Dus ik ging er zelf afwerken. Het stelde me wel teleur dat Wesley er zo lang over deed, kijkend naar dat ik binnen een uur wel klaar was. Maar ja, teleurstelling koop je niks voor, dus ging aan de slag. Ik begon met de API oproepen, deze code stond gelukkig op rapidAPI code voor het integreren in je eigen project dus dat was snel klaar. Dit is tot waar Wesley uiteindelijk was gekomen. De volgende stap was dat de data wordt weergegeven op basis van de query(url). De stappen daarna waren dat ik de api data op de website kwam en dan alle data vormgeeft baar te maken, dus html attribute i.p.v een json.stringify. 

![image](https://github.com/user-attachments/assets/41975f5c-0e85-476a-a2f1-42fbd6d04341)
![image](https://github.com/user-attachments/assets/0b0deeb3-baad-4fae-a601-1baa13349c66)
![image](https://github.com/user-attachments/assets/2824582f-8924-4e78-ae43-f088102f5252)
![image](https://github.com/user-attachments/assets/106c7538-3f53-44e5-91e4-0207d9567346)
![image](https://github.com/user-attachments/assets/4a251743-49d7-4802-a571-8f8964aac88e)
![image](https://github.com/user-attachments/assets/f3187c5e-544c-4467-b57e-e70040fb8928)
![image](https://github.com/user-attachments/assets/eabe56f3-0d1b-4f09-a405-40189c338c45)
![image](https://github.com/user-attachments/assets/798f0175-c8cd-4716-bb43-5bf58a0cb312)

De volgende stap was filteren van deze data op basis van history, food en cultural.
![image](https://github.com/user-attachments/assets/46838c4a-c780-4581-98fc-12300d07ebae)

![image](https://github.com/user-attachments/assets/de921557-ba0a-4411-bd14-9651b5930b40)
