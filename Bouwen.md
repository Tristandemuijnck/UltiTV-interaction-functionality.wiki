# Mappenstructuur
Ik ben de bouwfase begonnen met het maken van een goede mappenstructuur. Hierbij was het van belang dat de folders goed ingedeeld zijn, zoals de public folder met de assets, styling en scripts. Onderdeel van dit proces was ook het clonen van de vorige versie van dit project. 

[UltiTV Versie 1](https://github.com/Tristandemuijnck/server-side-rendering-ultiTv)

<img src="https://user-images.githubusercontent.com/43402897/227734112-c4f7749a-8249-47f4-9493-d166804e39f4.png" height="500">

# Node
Vervolgens heb ik node geinstalleerd samen met de benodigde packages.

![image](https://user-images.githubusercontent.com/43402897/225416517-82c7872b-ba88-4270-bdfe-bf76a2a7969b.png)

# Code
Nu ik alles klaar heb gezet en alles heb geinstalleerd kan ik beginnen met het maken van versie 2 van dit project.

## Start

Ik ben begonnen met het maken van een navigatiebar. Deze komt op elke pagina om makkelijk door de site te kunnen navigeren.
Daarnaast heb ik alle content voor de teams site in mijn html gezet. Dit zorgt ervoor dat ik een overzicht heb van alle content die op de website komt te staan.

![image](https://user-images.githubusercontent.com/43402897/227745636-d0e4e6ac-0f1f-4930-88e3-2fc5f5f1a84e.png)

## Styling

Vervolgens ben ik aan de slag gegaan met het stylen van de nieuwe page. Ik heb hierbij gekozen voor het gebruik van een table om de data zo overzichtelijk mogelijk weer te geven. Daarnaast probeer ik niet te veel verschillende kleuren te gebruiken om ervoor te zorgen dat er geen onnodige afleiding is.

![image](https://user-images.githubusercontent.com/43402897/227745783-4f7995c4-0b0f-4a3d-aded-669eccb2f7f8.png)

Ook heb ik een mobile versie gemaakt van deze tabel. De uitdaging hierbij was het weergeven van een brede tabel vol met data op een smal scherm. Dit heb ik uiteindelijk gedaan door de originele table head weg te halen en een before te gebruiken voor de table cells met als attribute data-label.

```css
.team-table thead{
    border: none;
    clip: rect(0 0 0 0);
    height: 1px;
    margin: -1px;
    overflow: hidden;
    padding: 0;
    position: absolute;
    width: 1px;
}

.team-table td::before{
    content: attr(data-label);
    float: left;
    font-weight: bold;
    text-transform: uppercase;
}
```


![image](https://user-images.githubusercontent.com/43402897/227745838-36108578-4713-48dd-8c38-de3b64c615d5.png)

## Player list
Na het maken van de team list ben ik begonnen met het maken van de player list. Deze wordt verbonden met de team list door middel van een teamId/teamnaam. Ik doe vervolgens een fetch voor alle spelers uit het geselecteerde team en plaats de spelers in een list.

Ook maak ik een component voor alle team facts die beschikbaar zijn.

![image](https://user-images.githubusercontent.com/43402897/227748597-30231ca4-d9ce-4394-b882-afadb1f80821.png)

## Player info
De volgende pagina na de player list is de player info page. Hier wordt de basisinformatie over een speler weergegeven samen met een aantal feiten over de speler. 

Deze page is verbonden met de player list page door middel van een spelerId. Vervolgens doe ik een fetch om alle info op te halen. Ook is er een fetch voor de extra feiten.

![image](https://user-images.githubusercontent.com/43402897/229572495-9fef97a5-b256-4ee8-a5c3-5d60f3a5c98d.png)


## Add player
Voor het toevoegen van een speler zijn een aantal dingen nodig. Er moet een form komen om alle data in te vullen en er moet duidelijk zijn bij welk team deze speler hoort. Dit wordt gedaan door middel van een teamId in de URL. Deze wordt vervolgens met ```req.query.teamId``` uit de URL gehaald. 

Een speler kan toegevoegd worden met een knop op de players page.

Nadat een speler is toegevoegd wordt de gebruiker doorgestuurd naar de players page, waar de nieuwe speler te zien is.

![image](https://user-images.githubusercontent.com/43402897/229573344-ab086f2b-8fe3-4ccd-babd-c8e4baf442a3.png)

De questions in de form worden uit de API gehaald, zodat dit een dynamisch veld is. Mochten er meer vragen worden toegevoegd, hoeft er geen nieuwe code worden toegevoegd. Dit wordt als volgt gedaan:
```EJS
<% if (typeof questions !== "undefined") { %>
    <% questions.forEach(question => { %>
        <option value="<%= question.id %>"><%= question.title %></option>
    <% }) %>
<% } else { %>
    <p>No questions available.</p>
```

## Enhancement
Ik heb een enhancement toegepast op de players page. Als er geen javascript beschikbaar is gaat de add player knop naar een andere page. Is er wel javascript aanwezig dan komt er een modal op de player page met de add player form.

![image](https://user-images.githubusercontent.com/43402897/229608127-f191ceef-a6f1-4147-9819-cb1b727f0613.png)

Dit heb ik gedaan met behulp van de `event.preventDefault()` functie binnen javascript. Deze zorgt ervoor dat de default action van een element wordt tegen gehouden. In dit geval is het om te zorgen dat de anchor niet naar een andere page gaat. 
(https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault)

```javascript
openBtn.addEventListener('click', (event) => {
    // Prevent the anchor from going to another page
    event.preventDefault()

    // Open modal
    modal.classList.toggle('modal-show')
})
```


 

