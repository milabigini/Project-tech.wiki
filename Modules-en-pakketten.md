## API

API staat voor Application Programming Interface. API's zorgen voor interacties tussen het apparaat, applicaties en gegevens. Ze maken het mogelijk om een overdracht van systeem naar systeem te brengen. Een API kan inhoud naar de voorziening sturen en van de voorziening kan ontvangen. Iemand noemde het ook wel een "stekkerdoos" omdat je een deel van andere apps/websites kunt halen en in jouw app kunt integreren.

Voor mijn matching applicatie heb ik onderzocht welke verschillende soorten API's beschikbaar waren, afhankelijk van de functionaliteiten die ik wilde implementeren. Hier zijn enkele voorbeelden van de API's die ik heb overwogen:

Social Media API's: Met deze API's had ik de mogelijkheid om verbinding te maken met sociale mediaplatforms zoals Facebook, Twitter, LinkedIn, enz. Dit zou me in staat stellen om gebruikersauthenticatie te implementeren, gebruikersprofielen op te halen en het delen van content tussen mijn applicatie en de sociale media platforms mogelijk te maken.

Geolocatie API's: dit is handig om de locatiegegevens van gebruikers te verzamelen. Dit was handig om potentiële matches(winkels) in de buurt van een gebruiker weer te geven.

Messaging API's: Om realtime communicatie tussen gebruikers mogelijk te maken zoals Firebase Cloud Messaging of Pusher. Hiermee kan je pushmeldingen verzenden, chatfunctionaliteit toevoegen en gebruikers op de hoogte stellen van nieuwe berichten.

Machine Learning API's: Voor het implementeren van mijn matching-algoritmen kan je machine learning API's gebruikt, zoals TensorFlow of scikit-learn. Deze API's bieden tools en functionaliteiten voor het trainen en implementeren van machine learning-modellen.

Hoewel ik niet alle genoemde API's daadwerkelijk in mijn matching applicatie heb geïmplementeerd, heb ik deze API's onderzocht om te begrijpen welke mogelijkheden ze bieden en hoe ze kunnen bijdragen aan de functionaliteit en gebruikerservaring van mijn applicatie. Met behulp van de API die ik uiteindelijk heb gekozen, kon ik de gewenste functionaliteiten toevoegen en een betere gebruikerservaring bieden in mijn matching applicatie. Ik heb gekozen om fetch te gebruiken en een weither api

Voor mijn matching applicatie wilde ik gebruikers de mogelijkheid geven om het actuele weer te bekijken voordat ze op stap gingen. Om deze functionaliteit te implementeren, heb ik gebruikgemaakt van een weer-API in combinatie met de Fetch API.

Om het weer op te halen en weer te geven in mijn matching applicatie, heb ik de Fetch API gebruikt. Met behulp van de Fetch API kon ik een HTTP-verzoek sturen naar het weer-API-eindpunt en de ontvangen respons verwerken. Ik heb de Fetch API gebruikt om een GET-verzoek naar de weer-API te sturen, waarbij ik de vereiste parameters heb meegegeven. Vervolgens kon ik de ontvangen JSON-respons verwerken en de relevante weerinformatie extraheren.


<img width="842" alt="Schermafbeelding 2023-05-25 om 11 04 46" src="https://github.com/milabigini/Project-tech/assets/92277795/d640c7af-86f9-4f19-8d84-37934c052538">
<img width="112" alt="Schermafbeelding 2023-06-26 om 15 15 19" src="https://github.com/milabigini/Project-tech/assets/92277795/4e6603fa-4a1f-4e59-82f8-b32e6e3080ea">

### Sources
* Wikipedia-bijdragers. (2023). Application programming interface. Wikipedia. https://nl.wikipedia.org/wiki/Application_programming_interface
* Frits. (2022). Wat is een API? DLogic Webdesign in Breda. https://dlogic.nl/wat-is-een-api/
***

## Templating

Ik heb onderzoek gedaan naar handlebars, datatables en IHP. Ik heb vergelijking gedaan van deze 3. In het algemeen stond IHP erg hoog maar omdat handlebars een templating engine was die de leraar voorstelde heb ik ervoor gekozen om die te gebruiken. Veel uit de klas kozen die ook, er werd gezegd dat handlebars makkelijk te gebruiken was. Ik vond het persoonlijk verstandig om een engine te gebruiken die andere om mij heen ook gebruiken zodat ik ook mensen om mij heen kan vragen voor hulp.
<img width="1218" alt="Schermafbeelding 2023-05-25 om 11 20 35" src="https://github.com/milabigini/Project-tech/assets/92277795/6a86170a-42bd-4881-abe7-b3a212115eb5">

ahmed g. had een kort stukje geschreven over handlebars: almost standard template library, handlebars made it easier for me build vanillaJS app the right way, It was easy to convert most of my components from the standard html/js+jquery templates into handlebars with mustache templates.

Doordat ik meerdere mensen zo over handlebars hoorde praten was mijn keuze duidelijk.

### Sources
* Handlebars. (z.d.). https://handlebarsjs.com/
* Learn Handlebars: Templating With Handlebars Cheatsheet | Codecademy. (z.d.). Codecademy. https://www.codecademy.com/learn/learn-handlebars/modules/templating-with-handlebars/cheatsheet
* Tate, D. (2018, 13 maart). JavaScript Templating: What is Templating? - Darlene Tate - Medium. Medium. https://medium.com/@BuildMySite1/javascript-templating-what-is-templating-7ff49d97db6b
* DataTables example - Custom form layout / templates (tags). (z.d.). https://editor.datatables.net/examples/simple/template.html

***

## Database

Als database gebruik ik mongoDB.
Voor mijn database gebruik ik in mijn app.js een schema hierin staan verschillende categorieën die in mijn database staan beschreven. Ik heb een map in mijn database met verschillende submappen, elk submap heeft een eigen winkel met eigen informatie. De informatie is geconnect met de checkboxen en de winkel die erbij hoort.
<img width="745" alt="Schermafbeelding 2023-05-25 om 13 06 51" src="https://github.com/milabigini/Project-tech/assets/92277795/8ae04a04-bd83-40e6-a535-c99979127845">

### Sources
* Wikipedia contributors. (2023). MongoDB. Wikipedia. https://en.wikipedia.org/wiki/MongoDB
* Gillis, A. S., & Botelho, B. (2023). MongoDB. Data Management. https://www.techtarget.com/searchdatamanagement/definition/MongoDB

***

## Linter

Eslint is een code analyse tool om problemen te identificeren in javascript code. Eslint is gemaakt door Nicholas Zakas in 2013. ESLint kunnen regels identificeren en laden en het is makkelijk aanpasbaar. ESLint behandelt zowel codekwaliteit als codeerstijlproblemen. Je kon aangeven hoe jij nette code schrijft en met welke onderdelen je werkt. Via je terminal kun je "npx eslint .." intypen en dan zal je de errors in je codes zien, vanuit hier kun je nette code schrijven.

Het fijne aan ESLint is dat je het kan aanpassen aan je eigen voorkeuren. Ik kan mijn eigen regels en regelsets definiëren, zodat ik kan bepalen welke codekwaliteits- en codeerstijlproblemen relevant zijn voor mijn project. Dit maakt ESLint zeer flexibel en geschikt voor verschillende ontwikkelingsstijlen en teamvoorkeuren.

Door ESLint te gebruiken, kan je consistente codekwaliteit handhaven en bugs voorkomen. Het detecteert potentiële problemen zoals ongebruikte variabelen, ontbrekende semicolons, inconsistent gebruik van witruimte en verkeerd gebruik van variabelen. Hierdoor kan ik deze problemen vroegtijdig identificeren en corrigeren voordat ze tot moeilijk bugs leiden.

ESLint is een waardevolle tool voor mij. Het helpt me om mijn code netjes en foutvrij te houden, waardoor ik efficiënter kan werken en betere code kan produceren.

### Sources
* Find and fix problems in your JavaScript code - ESLint - Pluggable JavaScript Linter. (2023, 16 juni). https://eslint.org/