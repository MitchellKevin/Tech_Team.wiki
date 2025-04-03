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
Ik had opgezocht welke de beste encryption manieren waren. Dit waren de volgende die op kwamen:

![image](https://github.com/user-attachments/assets/6617dc70-f8ca-49c1-9d59-140400149375)

Ik koos voor AES(Advanced Encryption Standard) word ook wel gebruikt door de amerikaanse overheid, dus mijn gedachte was (oh) dit zal wel goed genoeg zijn als beveiliging. ->

![image](https://github.com/user-attachments/assets/e08b03c7-32cc-4d97-8a67-65b07d0e894e)

Wat goed werkte voor encryption, maar het probleem was dat hij elke keer anders was. Dit kwam doordat ik een random IV gebruikte. Toen ging ik verder zoeken en de enige manier om AES te gebruiken was door elke gebruiker dan een private IV mee tegeven. Het bleek dus dat AES dus niet bedoeld was voor password encryption. Ik koos dus uiteindelijk om voor het alternatief Hash mapping te gaan.

![image](https://github.com/user-attachments/assets/e1f9fd70-4e83-4e5b-9a12-53bdb8103c50)
![image](https://github.com/user-attachments/assets/de76e94e-7687-498f-a5b6-c824aada047f)
![image](https://github.com/user-attachments/assets/89ef9212-8017-43b0-b9e3-41047996bf0c)

## Log in
Het volgende punt op de agenda was om in te loggen en te checken of het wachtwoord kloppen:

![image](https://github.com/user-attachments/assets/d1168f14-8871-47e1-9abf-87a269eb8cfa)

## Multer
Multer wilde we toepassen voor de pfp van de gebruiker

![image](https://github.com/user-attachments/assets/90bda85f-5d61-44e7-830d-b42cceb560ac)
![image](https://github.com/user-attachments/assets/90890dca-6a6b-4bff-9c1b-3d9e2578f107)
![image](https://github.com/user-attachments/assets/b2f760a4-0d22-4e03-9b8f-d9dd73b567da)



![image](https://github.com/user-attachments/assets/22d12947-faa9-4cce-8aea-16fd5e0c3ecc)

https://tryhackme-certificates.s3-eu-west-1.amazonaws.com/THM-F8G0OCWETW.pdf

Array van database gegevens:
Ik wilde de data van de database in een array zetten, zodat we dit later konden aanroepen voor bij :id in de url

![image](https://github.com/user-attachments/assets/3367ed11-a130-48a6-aab7-ba10ddbc00a8)
![image](https://github.com/user-attachments/assets/17afd0dc-90c2-4dc3-9242-d5ddca312e5b)

Feedback:

* JSON file is niet nodig vraag met de gebruikersnaam als de inlog correct geeft hij de id mee om in de url te kunnen plaatsen om de account pagina te openen

* Opslaan dingen in de database te koppelen met de id van het reizen database

* Session/coockie opzetten als je inlogt

# Week 6
## Sessions vs JWT
![image](https://github.com/user-attachments/assets/9701a8b9-fdef-437a-898f-daaba5969cf3)
![image](https://github.com/user-attachments/assets/8f653735-808a-42ce-ad12-09a39582bdb4)
![image](https://github.com/user-attachments/assets/9c652e0f-9f2e-4b82-a033-aa3dadc17fdb)

Ben uiteindelijk gegaan voor sessions, want voor dit is het nog niet nodig om op client based te werken gezien we niet hoeven te scallen en dan maak ik het onnodig ingewikkelder.

## ESLINT
![image](https://github.com/user-attachments/assets/3a402b99-1743-4574-9ec1-ce66196b4cf1)

## Minify
![image](https://github.com/user-attachments/assets/e84faaac-e9a4-46eb-bd62-c148024db623)

## Routing
![image](https://github.com/user-attachments/assets/68b165aa-cafc-4514-a520-5b070aa4aba4)

## Search
![image](https://github.com/user-attachments/assets/7e191172-fb03-47cd-b801-fd3e5026b226)
![image](https://github.com/user-attachments/assets/5524c5b9-d084-4655-a798-31a4fdef5cee)
![image](https://github.com/user-attachments/assets/bf674889-d412-44a8-904e-ec8a9eed4a0c)

# Week 7
## Save integration with db
![image](https://github.com/user-attachments/assets/a6fea7a8-8782-4ada-9c6f-9752ae883fba)
![image](https://github.com/user-attachments/assets/b0cfc978-ad71-4c99-8269-6ba411348f7f)
![image](https://github.com/user-attachments/assets/58556981-943a-45a2-b2e4-d3dde23778f2)
![image](https://github.com/user-attachments/assets/6ccd6428-e162-42a2-9592-c57b02fe4fc1)
![image](https://github.com/user-attachments/assets/fd843cf0-3006-46a3-830d-99f7a3c24839)


## Show matches
![image](https://github.com/user-attachments/assets/0095242a-46ff-4778-a5d5-2e5cbcc3883d)
![image](https://github.com/user-attachments/assets/aba3c910-0bb3-4be6-b4d6-2946dcf9b638)
![image](https://github.com/user-attachments/assets/67b42124-c5d0-4ac1-b83f-5a538b2d8e24)
![image](https://github.com/user-attachments/assets/f7c80d47-cdc3-47cf-9010-17a733c1220c)

Kan nu meerdere locatie matching zien
![image](https://github.com/user-attachments/assets/5f2c6f87-656b-476e-b1a0-8483ffe2ac6c)

Dit zijn de mogelijke matches kijkend naar gezamenlijke opgeslagen steden
![image](https://github.com/user-attachments/assets/8d145483-3fa7-4d4a-9033-f97b3610e248)
![image](https://github.com/user-attachments/assets/4faa0f5d-d69b-4529-a251-4c433b2fbd11)
![image](https://github.com/user-attachments/assets/7f4f1c0a-d5b2-46bc-b784-14b797e3f0e6)
![image](https://github.com/user-attachments/assets/505e89f7-b6db-4d6d-8c15-c42cc1120b77)

## Week 8
# shows img from db
![image](https://github.com/user-attachments/assets/e032d4a6-2be2-427b-bb5b-e035245d4ca0)

![image](https://github.com/user-attachments/assets/615d0886-f0b1-47ed-8929-50bbf3364039)

# UD added to account (CRUD)
![image](https://github.com/user-attachments/assets/247451d9-cf19-46f3-8a43-b90996a0446d)
![image](https://github.com/user-attachments/assets/d7d2030d-a7ba-4db4-8d2a-4c4d2d8bd3ff)
![image](https://github.com/user-attachments/assets/3ad0e923-20d0-475a-96c9-4bc0faa7c314)
![image](https://github.com/user-attachments/assets/4a353e47-fd4e-4682-b9ee-51df624f37cd)

# Search Bar Regex
![image](https://github.com/user-attachments/assets/3d6f8e30-4806-410d-a237-6fd8d70a2d7c)
![image](https://github.com/user-attachments/assets/c3826bc1-265c-4460-bf14-0f3977814539)
![image](https://github.com/user-attachments/assets/4d8ca9ec-2f03-4fc9-bdb8-2fe8b58e2b32)
![image](https://github.com/user-attachments/assets/6b137e17-9a42-4a49-a239-cf4b8d4ff9f2)

# Destination Tiles(citycards)
![image](https://github.com/user-attachments/assets/34496115-6a59-4352-b84b-1f6194990a6a)

Gebruik gemaakt van een foreach om door alle plekken heen te gaan
![image](https://github.com/user-attachments/assets/faeb41e9-e9b6-492c-bc63-7565eebcec9c)

![image](https://github.com/user-attachments/assets/3f0225a8-e949-4988-96dd-3c66531f2b1c)
![image](https://github.com/user-attachments/assets/2e2426c6-d118-46b2-a709-95d43e3d0a40)

#API
![image](https://github.com/user-attachments/assets/41975f5c-0e85-476a-a2f1-42fbd6d04341)
![image](https://github.com/user-attachments/assets/0b0deeb3-baad-4fae-a601-1baa13349c66)
![image](https://github.com/user-attachments/assets/2824582f-8924-4e78-ae43-f088102f5252)
![image](https://github.com/user-attachments/assets/106c7538-3f53-44e5-91e4-0207d9567346)
![image](https://github.com/user-attachments/assets/4a251743-49d7-4802-a571-8f8964aac88e)
![image](https://github.com/user-attachments/assets/f3187c5e-544c-4467-b57e-e70040fb8928)
![image](https://github.com/user-attachments/assets/eabe56f3-0d1b-4f09-a405-40189c338c45)
![image](https://github.com/user-attachments/assets/798f0175-c8cd-4716-bb43-5bf58a0cb312)
![image](https://github.com/user-attachments/assets/46838c4a-c780-4581-98fc-12300d07ebae)


![image](https://github.com/user-attachments/assets/de921557-ba0a-4411-bd14-9651b5930b40)


## To-Do
1. Like/save integration
2. Account CRUD
