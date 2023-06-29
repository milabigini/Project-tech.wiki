Ik heb verschillende sites opgezocht om te zien of ik inspiratie krijg voor mijn eigen onderdeel, hieronder zal ik alleen onderdelen opnoemen die voor mij van belang zijn:

# Wat is Progressive enhancement
Progressive enhancement is een manier om websites te bouwen die ervoor zorgt dat ze werken, zelfs als geavanceerde technologieën zoals JavaScript niet beschikbaar zijn. Het betekent dat de basisfuncties van de website nog steeds werken, zelfs als mensen JavaScript hebben uitgeschakeld of oudere browsers gebruiken.

***

# Reddit
Bijvoorbeeld, op Reddit kun je nog steeds berichten bekijken zonder JavaScript, maar je kunt geen berichten plaatsen omdat de knoppen uitgeschakeld zijn. Ook is het filteren op Reddit beperkt zonder JavaScript. Je kunt niet interactief filteren, wat betekent dat je niet persoonlijk kunt kiezen wat je wilt filteren.

1. Als gebruiker kan je geen berichten meer posten, de buttons worden disabled.

<img width="195" alt="Schermafbeelding 2023-06-01 om 16 14 50" src="https://github.com/milabigini/Project-tech/assets/92277795/cba1bf79-2ca5-4621-80b2-9298509500e1">

2.Filteren wordt beperkt. Als de gebruiker wil gaan filteren zal dit niet in realtime worden gedaan, de gebruiker zal niet persoonlijk kunnen filteren en interactie hebben.

# Pinterest

1. Gebruikersinteractie: JavaScript maakt interactieve elementen mogelijk, zoals het tonen/verbergen van secties, het uitvoeren van validaties van formulieren, het reageren op gebruikersacties zoals klikken en slepen, en het verzenden van gegevens zonder de pagina te vernieuwen. Zonder JavaScript kunnen deze interactieve functies beperkt zijn of helemaal niet werken. Filteren is daarom ook niet mogelijk.

2.Knoppen: Het is mogelijk om op knoppen te klikken maar de functionaliteiten zijn er niet aan gekoppeld.

Kortom, progressive enhancement zorgt ervoor dat websites werken, zelfs als geavanceerde technologieën ontbreken. Het helpt om een goede gebruikerservaring te bieden aan alle gebruikers, ongeacht hun technologische mogelijkheden of browserversies.

***

# Mijn eigen code

Ik heb mijn javascript uitgezet en heb ik heb gekeken welke onderdelen van mijn website het niet meer deden. Dit was de next knop en de gefilterde afbeeldingen. 

1. De Knop: De knop deed het niet zonder javascript omdat ik mijn knop in mijn javascript heb gelinkt met de volgende pagina. Dit moest omdat de gefilterde onderdelen in een sessie opslag gaan via de knop, en haal die later weer op. Ik heb de knop met deze code Eruit gezet en een nieuwe knop in mijn html gezet, zonder dat er iets gefilterd zou worden.

## html

<img width="445" alt="Schermafbeelding 2023-06-01 om 16 42 11" src="https://github.com/milabigini/Project-tech/assets/92277795/8c7057f6-3ee9-450d-921b-49214b3b416e">

## js

<img width="608" alt="Schermafbeelding 2023-06-01 om 16 41 51" src="https://github.com/milabigini/Project-tech/assets/92277795/c9394214-61d7-41cc-9273-e522846af9d5">

## versie zonder javascript

<img width="379" alt="Schermafbeelding 2023-06-01 om 16 46 34" src="https://github.com/milabigini/Project-tech/assets/92277795/5a34e2f1-7f1f-4675-bff4-967821912d63">

2. Filtert afbeeldingen: De afbeeldingen worden via javascript opgehaald. Ik heb ervoor gekozen om een tekst erin te zetten zodat de gebruiker weet wat er aan de hand is. Ook heb ik ervoor gekozen om alle winkels te laten zien, zodat de functie ongeveer nog werkt.

## html

<img width="725" alt="Schermafbeelding 2023-06-01 om 16 47 04" src="https://github.com/milabigini/Project-tech/assets/92277795/8b1ee312-cc68-432c-acb9-e21a0b1a80ef">

## JS

<img width="621" alt="Schermafbeelding 2023-06-01 om 16 47 43" src="https://github.com/milabigini/Project-tech/assets/92277795/4c0a6024-e716-4802-8b6f-3fb44ceda764">

## versie zonder javascript

<img width="377" alt="Schermafbeelding 2023-06-01 om 16 48 17" src="https://github.com/milabigini/Project-tech/assets/92277795/01f9287d-bbf2-4bfe-92db-1836441565fd">

### Sources
* Progressive Enhancement - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2023, 8 juni). https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement
* Progressive Enhancement: What It Is, And How To Use It? — Smashing Magazine. (2009, 22 april). Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/
* Wikipedia contributors. (2023a). Progressive enhancement. Wikipedia. https://en.wikipedia.org/wiki/Progressive_enhancement