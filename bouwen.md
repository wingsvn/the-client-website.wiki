Hier vindt je de bouwfase van de development lifecycle.

## bouwen

28.09.2023

Vanuit mijn breakdownschets heb ik geprobeerd een opzet te maken met HTML.

<img width="876" alt="image" src="https://github.com/wingsvn/the-client-website/assets/144009709/cc34cb82-4bb3-4e6a-945f-6680f7e3db1c">

<img width="1064" alt="Scherm­afbeelding 2023-09-27 om 22 46 53" src="https://github.com/wingsvn/the-client-website/assets/144009709/046c6911-b8df-4d1c-8c7f-270ccd3e6d43">


Ik heb de code van Amber (2e jaarsstudent) overgenomen in Github en vervolgens hier in verder gewerkt en een nieuwe pagina aangemaakt voor "mijn reserveringen".

04.10.2023

Vanuit de feedback van de opdrachtgever: "mobile first" wilde ik beginnen met het bouwen van de layout van de mobiele versie van de "in te leveren boeken" pagina. Maar ik wist niet zo goed hoe en ik kon beginnen met de opmaak. Ik heb Dorien om hulp gevraagd en met een aantal tips, kon ik zelf aan de slag. Ik heb ook nog een "verlengen" knop toegevoegd, deze was ik vergeten in mijn ontwerp te schetsen.


05.10.2023

Vanuit de mobiele versie ben ik met behulp van mediaquery langzamerhand gaan werken naar een full-size desktop versie. Voor de mid-size versies, moest ik de lay-out wel weer veranderen. Om "elementen" binnen het "artikel" juist in te delen heb ik CSS grid toegepast. Het was wel even puzzelen iedere keer met de waardes en de grid-areas indeling, maar uiteindelijk is het wel gelukt. Om mijn steeds 2 artikelen naast elkaar te krijgen, heb ik nth-of-type en float gebruikt, ook hier moest ik steeds de waardes aanpassen en testen, omdat er niet genoeg ruimte was om de artikelen allemaal horizontaal naast elkaar te plaatsen. Ook feedback gekregen van een medestudent, dat mijn afbeelding heel groot is. En ik realiseerde me toen inderdaad dat het kleiner kon en te veel opviel. Dit heb ik toen aangepast. 

```CSS
@media screen and (min-width:38em) {
    article {
       width: 90%;
       margin: 0 auto;
       margin-top: 2rem;
       margin-bottom: 4rem;
       font-size: 0.9rem;
       display: grid;
       grid-template-areas:
        "image image title title"
        "image image description description"
        "image image date date"
        "image image blank button"
        "image image days button";
        grid-template-columns: 1fr 0.8fr 1.2fr 7rem;
        grid-template-rows: 0.1fr 1fr 3rem 1rem 2rem;
    }
```


08.10.2023

Gewerkt aan de full-size desktop versie met mediaquery. Ook hier heb ik eerst nth-of-type en type: float gebruikt om 3 artikelen naast elkaar te krijgen, maar dat paste ook niet. Met flex is het gelukt om 3 artikelen naast elkaar te krijgen, dat ging allemaal een stuk makkelijker. Verder nog een terug button toegevoegd, alleen veranderde dit de lay-out van mijn andere buttton's. Nog eens naar mijn html code gekeken en met wat error en trial ben ik erachter gekomen dat de code voor mijn "verlengen" button en "terug" button, soort van dezelfde naam hadden. Ik heb de "terug" button een class gegeven, zodat ik hem individueel kon stijlen.


``` css
/*article:nth-of-type(1n) {
        float:left;
        margin: 1rem;
    }

    article:nth-of-type(2n) {
        float: right;
    }*/

    .articles {
        display: flex;
        flex-flow: row wrap;
    }
```

## cleancode conventies
09.10.2023

Ik heb gekozen om de volgende conventies aan te houden in mijn code.

* rule separation: 1 tab voor inspringen & 1 regel voor ademruimte.

```HTML
  <div class="text"><img src="./images/oba.png" alt="OBA logo"></div>

            <div class="uitleningen">
                <button class="account"><img src="https://i.ibb.co/4PmHHJc/user-icon.png" style="width: 3rem"></button>
                <h1>Mijn Uitleningen</h1>
                <h6>in te leveren boeken: 6</h6>
            </div>
```

* multimedia fall back: indien mogelijk alt gebruiken om images te beschrijven.

```HTML  
<img src="https://i.ibb.co/V35Kzg2/cover-born-a-crime.jpg" alt="Born A Crime"> 
```

* avoid using unnecessary ancestor selectors.

```CSS 
.uitleningen { 
'''

* single space between property and value

```CSS
margin-left: 1rem; 
```

* declaration block separation

```CSS
.terug:active {
    background-color: white;
    color: black;
} 
```

* use only lower case for code



 




