# Aanpak

## Data Management
Vanuit de opdrachtgever hebben wij toegang gekregen tot `.csv` bestanden met daarin alle ticket en ticket-straat informatie. Wij hebben geprobeerd om met deze `.csv` bestanden te werken maar kregen onbetrouwbare resultaten na het parsen.
We hebben er daarom voor gekozen om het bestand om te schrijven naar een `.json` bestand.
***
### Het ticket-model
Het ticket model is opgebouwd uit de volgende onderdelen:

```
    "Code": "R1030007", // Het unieke ID van deze optie
    "PriceCent": 1900, // De prijsopbouw van dit artikel in centen
    "Name": "Entree Actie volwassene", // De naam van het Artikel
    "Mandatory": 1, // Of het artikel valt onder verplichte te kiezen opties ; [0 = niet verplicht, 1 = wel verplicht]
    "Language": "NL", // De taal waarin dit artikel in is geschreven
    "Description": "" // De beschrijving van dit artikel (indien aanwezig)
```

***

### Ticket-shop configuration
In de ticketshop-configuration staat alle informatie over de componenten (denk aan content zoals: page titles, headers etc. ook welke producten er zijn aan de hand van de unieke ID's)  die beschikbaar moeten zijn per formulier (stap in het bestelproces), en de taal waarin de pagina staat. Bij Nederlandse pagina's pakt hij de configuratie voor "NL", en bij Eng de configuratie van "EN".
Omdat er veel configuratie opties zijn zijn hier de belangrijkste uitgelegd:
```
"variantContent": [
  {
  "Nederlandse content" // Enkele onderdelen zijn: articleName, stepTitle, pageTitle,
  },
  {
  "Engelstalige content" // Enkele onderdelen zijn: articleName, stepTitle, pageTitle,
  }
],
"articleConfiguration": [ 
  {
    "articleWhitelist": [ // Dit zijn de unieke ID's van de tickets
        "R1020048",       // Zo is er dus ook een lijstje met, "additionalArticlesWhitelist", 
        "R2020001",       // "donationArticlesWhitelist", "additionalPickupArticlesWhitelist"
        "R10031",
        "R1020038",
        "R4020010",
        "R1020001"
      ],
     "maxAmountOfArticles": 15
  }
],
"expositionConfiguration": [
]


```

***

## Issues
Wij maken veel gebruik van de issues in github. Dit is voor ons de makkelijkste manier om bij te houden wie wat gaat doen en wat er nog moet gebeuren. Dit is voor ons een belangrijke vorm van communicatie. 

Per issue maken wij gebruik van de labels en wijzen wij onszelf of elkaar aan issues. Zo voorkomen wij dubbele code en verspilling van tijd. Dankzij de labels krijgen wij een goede indruk van wat er nog moet gebeuren in het project en waar het allemaal onder valt. 

Dit zijn de labels waar we fanatiek veel gebruik van hebben gemaakt:
- High prio
- Low prio
- Documentation
- Enhancement
- ARIA
- Bug

Anderhalve week voor de meesterproef hebben wij met elkaar gezeten en kritisch gekeken naar alle open issues. Deze hebben wij gecategoriseerd op “high prio” en “low prio”. Zo kregen wij een beter beeld van wat wij nog moesten doen voor de deadline en zorgde wij er niet voor dat we op kleine details gingen zitten die minder belangrijk waren. 

## Milestones
Door middel van milestones willen wij subdoelen van het project in kaart brengen en progressie bijhouden. Dit helpt ons om het grote project in stappen op te delen en belangrijke functionaliteiten apart uit te werken en later te verbinden.
Door key feutures op te delen in kleinere stappen (issues) kunnen gericht code schrijven en per issue een probleem oplossen.
Een voorbeeld van een milestone: [store formdata in localStorage](https://github.com/Mokerstier/Rijksmuseum-Ticketflow/milestone/5)
## Projects
[Link naar project board](https://github.com/Mokerstier/Rijksmuseum-Ticketflow/projects/1)
## Planning
Wij hebben ons complete project gepland via github projects zie bovenstaande link.
