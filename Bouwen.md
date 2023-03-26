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

 

