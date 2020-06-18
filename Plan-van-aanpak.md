# Aanpak

## Tech-setup
**Server**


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

## Milestones
Door middel van milestones willen wij subdoelen van het project in kaart brengen en progressie bijhouden. Dit helpt ons om het grote project in stappen op te delen en belangrijke functionaliteiten apart uit te werken en later te verbinden.
Door key feutures op te delen in kleinere stappen (issues) kunnen gericht code schrijven en per issue een probleem oplossen.
Een voorbeeld van een milestone: [store formdata in localStorage](https://github.com/Mokerstier/Rijksmuseum-Ticketflow/milestone/5)
## Projects
[Link naar project board](https://github.com/Mokerstier/Rijksmuseum-Ticketflow/projects/1)
## Planning
Wij hebben ons complete project gepland via github projects zie bovenstaande link.
