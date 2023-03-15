# Mappenstructuur
Ik ben de bouwfase begonnen met het maken van een goede mappenstructuur. Hierbij was het van belang dat de folders goed ingedeeld zijn, zoals de public folder met de assets, styling en scripts.

<img src="https://user-images.githubusercontent.com/43402897/225416187-dc0ec083-6c1e-43c9-9bdb-bbcfc8ae48a0.png" height="500">

# Node
Vervolgens heb ik node geinstalleerd samen met de benodigde packages.

![image](https://user-images.githubusercontent.com/43402897/225416517-82c7872b-ba88-4270-bdfe-bf76a2a7969b.png)

# Code
Nu ik alles klaar heb gezet en alles heb geinstalleerd kan ik beginnen aan het maken van de app.

## Start
Ik begin met het maken van de partials voor de header en footer. In de header plaats ik links naar de stylesheet en stel ik de viewport in. Ook zet ik hier neer wat de title van de page wordt.

<img src="https://user-images.githubusercontent.com/43402897/225416821-67328185-8c1d-47c3-ae72-aec3b2eb7a8e.png"  width=500>

## Reset classes en variables
Vervolgens maak ik variabelen aan voor de kleuren die ik ga gebruiken op de website. Door de kleuren in een variabele te zetten kan ik deze makkelijk hergebruiken. Ook zet ik de margin en padding van alle elementen op 0, zodat ik met een page kan starten met geen enkele vorm van styling. Ten slotte zet ik de standaard font van de website op 'Open sans' met een lineheight van 1.4.

<img src="https://user-images.githubusercontent.com/43402897/225417201-cd41f9ec-009a-4bc7-8549-1492559f8b71.png" height=500>
<img src="https://user-images.githubusercontent.com/43402897/225417613-231bab0a-875b-4e7b-88e3-13978f776fea.png" height=500>

## Base HTML
Nu ik een nieuw canvas heb om op te werken begin ik met het maken van de basis html layout. Dit houdt in dat ik alle content in de code ga zetten zonder styling toe te voegen. Tijdens deze fase verzamel ik ook svg icons die ik wil gaan gebruiken, samen met andere assets die benodigd zijn.

<img src="https://user-images.githubusercontent.com/43402897/225418003-1bb678c2-5152-4692-af57-bfd3942c672f.png" height=500>

## Mobile CSS
Als alle elementen op hun plek staan begin ik met de styling van de website volgens de mobile first methode. Hier begin ik met het stylen van de website op het kleinste formaat om zo een basis styling te krijgen.

<img src="https://user-images.githubusercontent.com/43402897/225418218-1ecfc353-e4a8-46ff-8e72-f92842a5efe5.png" height=500>

## Api call
Vervolgens ben ik aan de slag gegaan met het ophalen van benodigde data met een API call. Als response krijg ik een JSON object terug die ik vervolgens in mijn EJS bestand kan gebruiken voor het displayen van specifieke data zoals teamnaam, actuele score, player data etc.

<img src="https://user-images.githubusercontent.com/43402897/225418699-f97e10ca-d058-406f-ad0a-665113f1bfd7.png" width=500>
<img src="https://user-images.githubusercontent.com/43402897/225418888-4bf71281-f312-487c-ab96-44902952dc70.png" height=500>

## HTML dynamisch maken
Nu ik de data in JSON format heb, kan ik mijn HTML vervangen met een dynamische elementen. Dit houdt in dat ik een loop gebruik om een element zo vaak als nodig te laten printen. Staan er 10 players in de JSON file, dan komen er 10 player cards bij. Staan er 6, dan komen er 6 player cards bij enz.

<img src="https://user-images.githubusercontent.com/43402897/225419635-3a3a352a-c90f-4adf-a9ee-9fdec09140d2.png" width=500>

## Allround Responsiveness
Ik heb op een aantal punten CSS aangepast om ervoor te zorgen dat de website er op alle schermformaten goed uit ziet, en goed te gebruiken is. Zo maak ik in de base versie van css gebruik van display flex om de layout te regelen, terwijl ik vanaf de tablet size layout gebruik maak van een grid.

<img src="https://user-images.githubusercontent.com/43402897/225420038-16aed1c9-bd0e-44c7-a376-1737d8df5e3d.png" width=500>

# Code refactoring
Nu ik het grootste deel van mijn code af heb, ga ik aan de slag met het refactoren van de code. Dit kan op een aantal manieren:

* Custom properties – DRY code.
* Commenting code – explain functions.
* Semantics – Do elements have meaning? 
* Consistency – Space between selector and {}, use of semicolon.
* Readability – Indenting code, white spacing between elements.
* Naming things – camelCase, English names.


