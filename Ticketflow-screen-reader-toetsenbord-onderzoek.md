## Ticketflow screen reader/toetsenbord onderzoek

> De test is gedaan in safari met VoiceOver als screenreader. 

### Navigatie
- De navigatie is bereikbaar en duidelijk met de screenreader.
- Het is moeilijk om met de toetsenbord uit de navigatie te komen. 
- Skip navigatie knop verschijnt heel inconsistent. Het verschijnt pas als je al door de navigatie bent gegaan. Als de focus op de uitklapknop van de navigatie ligt kan je niet met je toetsenbord van die knop af, je moet erop drukken. 

### Tickets kiezen, groepssamenstelling, stap 1
- Je hoort met de screen reader niet dat er verschil is tussen de oude en nieuwe prijzen. 
- Subtotaal tabel is onduidelijk als je blind/slechtziend bent. 
- In de dropdown voor het aantal tickets hoor je niet op welk getal de focus ligt. 

### Rondleiding opties, stap 2
- De verticale lijn leest met de screen reader niet lekker. Het leidt af van de belangrijke informatie die erin staat. 

### Date picker, stap 2
- Je hoort eerst de pijltjes waarmee je kan navigeren door de maanden heen en dan pas de maand waar de date picker op staat. 
- De date picker is Engels. Als je op een dag staat hoor je de screen reader TUE, 9 juni 2020 00:00:00 GMT voorlezen. TUE kan voor mensen verwarrend zijn vooral als de rest van de website Nederlands is. Het is ook vervelend dat de screen reader dit ook helemaal voorleest: 00:00:00 GMT.
- Om naar de volgende maand te gaan moet je gebruik maken van tab. Met pijltjes toetsen kom je niet uit de date picker. Ook is het vervelend dat als je 1 tab terug gaat je helemaal terug bent bij het kiezen van de rondleidingen. 
- Als je een dag hebt gekozen moet je door de rest van de dagen heen navigeren om uit het component te komen. Je kan dus niet snel door als je een dag hebt gekozen.
- Niet beschikbare dagen worden overgeslagen door de screen reader. Dit kan handig zijn of niet. Dat zouden we moeten testen.
- Over het algemeen is het best lastig om door de date picker te navigeren.

### De bestelling, stap 1 en 2
- De bestelling-zin met alle producten en tickets erin is erg lang en met de screen reader vergeet je al snel wat erin staat. 

### Wat werkt wel al goed?
- De informatie buttons bij de tickets werkt fijn voor zowel screen reader als toetsenbord. Kan gemist worden als je met de pijltjes navigeert, dit moeten we beter testen om het vast te stellen. 
- De componenten waarin je een keuze kan maken met radio buttons werken goed. Dit zijn bijvoorbeeld het kiezen van je rondleiding, het selecteren van een tijd op een dag en het doneren.

### To do 

- [ ] Skip button beter bij de navigatie knop
- [ ] Verschil laten horen in oude en nieuwe prijzen bij de groepssamenstelling
- [ ] in de dropdown horen wat de focus is, groepssamenstelling
- [ ] Subtotaal anders, het is onduidelijk als je blind/slechtziend bent, groepssamenstelling
- [ ] Verticale lijnen weg, leid af van de content die belangrijk is, rondleiding keuzes
- [ ] de hele data picker moet helemaal anders