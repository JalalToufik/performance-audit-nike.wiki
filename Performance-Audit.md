Voor deze opdracht maak ik een analyse op een bestaande website om een Performance Audit voor te doen. Het is interessant om een website te analyseren die niet goed performed. Eerst doe ik een audit en daarna ben ik gaan bekijken hoe de performance zou kunnen worden verbeterd. Na de analyse documenteer ik mijn bevindingen.

***


**Gekozen website voor de audit is:** https://www.nike.com/nl/ 

<img width="1650" alt="Scherm­afbeelding 2023-04-25 om 15 15 09" src="https://user-images.githubusercontent.com/112856590/234288069-9888d13b-e41d-4fab-8899-46f616b85bc3.png">


***


# PageSpeed Insights

Hier ben ik mijn gekozen website gaan testen in PageSpeed Insights (https://pagespeed.web.dev/)

## Mobile test

Na de analyse gaf PageSpeed aan dat de website **niet** is geslaagd en krijgt daarbij een lage score van **25**.

<img width="966" alt="Scherm­afbeelding 2023-04-25 om 15 28 15" src="https://user-images.githubusercontent.com/112856590/234291978-600afd37-b1b0-4064-ba4b-1be0cca93ee7.png">

## Desktop test

Hier gaf PageSpeed aan dat de website een score van **41** heeft behaald, ietsjes beter dan de mobile versie.

<img width="966" alt="Scherm­afbeelding 2023-04-25 om 15 30 28" src="https://user-images.githubusercontent.com/112856590/234292622-a18f2fb1-062e-4fd2-b2e0-0eda818abd0b.png">

# Metrics

Per metrics ben ik gaan informeren wat het is, wat het meet en hoe je het zou kunnen verbeteren dit heb ik gedaan door te klikken op (Learn more) in de PageSpeed Insights rapport bij de Metrics

Daarbij ben ik gaan bekijken welke Opportunities en Diagnostics zijn gevonden en ben ik dit gaan documenteren per Metrics en hoe dit kan worden verbeterd.

## 1. Largest Contentful Paint (LCP)

### Wat is het?
Largest Contentful Paint (LCP) is een belangrijke, gebruikersgerichte maatstaf voor het meten van de waargenomen laadsnelheid, omdat het het punt in de tijdlijn voor het laden van de pagina markeert wanneer de hoofdinhoud van de pagina waarschijnlijk is geladen. Een snel LCP helpt de gebruiker gerust te stellen dat de pagina nuttig is.

### Wat zegt PageSpeed

Hier laat Pagespeed een filmrol zien van het proces bij het opstarten van de website.

<img width="952" alt="Scherm­afbeelding 2023-04-25 om 16 47 08" src="https://user-images.githubusercontent.com/112856590/234314887-01714c50-0a26-4c83-89e1-e0e04b978260.png">

LCP staat echter nog in het rood dus er is zeker nog ruimte voor verbetering.

<img width="469" alt="Scherm­afbeelding 2023-04-25 om 15 52 15" src="https://user-images.githubusercontent.com/112856590/234298613-20c21412-aa22-4162-b023-2dac481cfdb7.png">

### Oplossing

1. Om de performance te verbeteren is het aanbevolen om ongebruikte Javascript te beperken, dit stelt het laden van scripts uit totdat ze nodig zijn zodat er minder bytes worden verbruikt door netwerkactiviteit.

2. Het verwijderen van bronnen die de weergaven blokkeren (Hier wordt er bedoeld dat de ontwikkelaar vaak scripts van third-party gebruikt om functionaliteit toe te voegen, zoals analyses, advertenties, widgets voor klantenondersteuning en toestemmingsbeheer. Dit kan echter problemen veroorzaken die van invloed zijn op zowel de gebruikerservaring.

3. Afbeelding van grote weergaven vooraf laten laden. Als het LCP-element dynamisch wordt toegevoegd aan de pagina, moet je de afbeelding vooraf laden om LCP te optimaliseren. Om een afbeelding vooraf te laden gebruik je in de HTML-opmaak <rel="preload">.

<img width="952" alt="Scherm­afbeelding 2023-04-25 om 16 53 20" src="https://user-images.githubusercontent.com/112856590/234320562-e1df410c-1bd6-4fea-9eb1-47ebd36e268f.png">

## 2. Cumulative Layout Shift (CLS)

### Wat is het?

Cumulatieve lay-outverschuiving (CLS) is een belangrijke, gebruikersgerichte maatstaf voor het meten van visuele stabiliteit, omdat het helpt te kwantificeren hoe vaak gebruikers onverwachte lay-outverschuivingen ervaren. Een lage CLS helpt ervoor te zorgen dat de pagina er goed uitziet.

### Wat zegt PageSpeed

Tijdens de test heeft NIKE geen last van CLS en heeft betreft deze metric goed gepresenteerd.

<img width="472" alt="Scherm­afbeelding 2023-04-25 om 17 18 27" src="https://user-images.githubusercontent.com/112856590/234324202-8883b1df-468e-4105-9e29-3da006b80dc0.png">

### Oplossing

1. Wat nog wel beter kan is het toevoegen van een expliciete breedte en hoogte in voor afbeeldingselementen om opmaakverschuivingen te voorkomen en CLS meer te verbeteren.

2. Niet-samengestelde animaties vermijden. Animaties die niet samengesteld zijn, kunnen langzaam zijn en ertoe leiden dat de CLS toeneemt.

Hier 3 tips 

* Stick to transform and opacity changes for your animations.
* Promote moving elements with will-change or translateZ.
* Avoid overusing promotion rules; layers require memory and management.

<img width="957" alt="Scherm­afbeelding 2023-04-25 om 17 29 28" src="https://user-images.githubusercontent.com/112856590/234327224-19125669-61d7-414b-9091-56a6d7eabd73.png">

## 3. First Contentful Paint (FCP)

### Wat is het?

First Contentful Paint (FCP) is een belangrijke, gebruikersgerichte maatstaf voor het meten van de waargenomen laadsnelheid, omdat het het eerste punt in de laadtijdlijn van de pagina markeert waar de gebruiker iets op het scherm kan zien. Een snelle FCP helpt de gebruiker gerust te stellen dat er iets is gebeurt.

### Wat zegt PageSpeed

Nike presteert betreft deze metric niet heel slecht, maar nog wel ruimte voor verbetering.

<img width="460" alt="Scherm­afbeelding 2023-04-25 om 17 32 46" src="https://user-images.githubusercontent.com/112856590/234328120-6b1ea894-d972-464e-bc7a-4df7cb0d5c95.png">

### Oplossing

1. Bronnen blokkeren de eerste weergave (FP) voor je pagina. Overweeg kritieke JS/css inline te leveren en alle niet-kritieke JS/stijlen uit te stellen. Het doel is om de impact van deze render-blocking URL's te verminderen door kritieke bronnen inline te plaatsen, niet-kritieke bronnen uit te stellen en alles wat ongebruikt is te verwijderen.

<img width="956" alt="Scherm­afbeelding 2023-04-25 om 17 34 16" src="https://user-images.githubusercontent.com/112856590/234328683-c19cd5d3-aeef-4f11-9027-feba0cb71164.png">

## 4. Speed Index (SI)

### Wat is het

Snelheidsindex (SI) is een prestatiemaatstaf voor het laden van pagina's die meet hoe snel de inhoud van een pagina zichtbaar wordt gevuld. Speed ​​Index is afhankelijk van de grootte van de viewport en wordt uitgedrukt in milliseconden: hoe minder tijd, hoe beter de score.

### Wat zegt PageSpeed

Betreft SI heeft Nike nog zeker wel wat verbeteringen nodig aangezien ze op deze metric een onvoldoende halen.

<img width="460" alt="Scherm­afbeelding 2023-04-25 om 17 44 08" src="https://user-images.githubusercontent.com/112856590/234331307-00c2d29a-4c55-41f4-82ae-f6e3c667b31a.png">

### Oplossing

1. Dit is op te lossen door alle andere Metrics te enhancen.

## 5. Total Blocking Time (TBT)

### Wat is het?

Total Blocking Time (TBT) is een belangrijke meetwaarde in het laboratorium voor het meten van de load-responsiveness. Het helpt bij het kwantificeren van de ernst van hoe niet-interactief een pagina is, voordat deze betrouwbaar interactief wordt. Een lage TBT zorgt ervoor dat de pagina bruikbaar is.

### Wat zegt PageSpeed

Betreft deze metric haalt Nike ook een zware onvoldoende voor performance.

<img width="465" alt="Scherm­afbeelding 2023-04-25 om 17 52 58" src="https://user-images.githubusercontent.com/112856590/234333625-3e479736-4c7b-486c-875c-4b1349890e14.png">

### Oplossing

1. Vermijd een overmatig grote DOM. Een grote DOM vergroot het geheugengebruik, en veroorzaakt langere stijlberekeningen.

* Tip: DOM-knooppunten alleen maken wanneer dat nodig is, en vernietig knooppunten wanneer ze niet langer nodig zijn. Als u momenteel een grote DOM-structuur verzendt, probeer dan uw pagina te laden en handmatig te noteren welke knooppunten worden weergegeven. Misschien kunt u de niet-weergegeven knooppunten uit het oorspronkelijk geladen document verwijderen en ze alleen maken na een relevante gebruikersinteractie, zoals scrollen of klikken op een knop.

2. Primaire threadbewerkingen minimaliseren. Overweeg de tijd te verminderen die aan het parseren, compileren en uitvoeren van JS wordt besteed. Het leveren van kleinere JS-payloads kan hierbij helpen.

3. Verkort de JavaScript-uitvoeringstijd. Overweeg de tijd te verminderen die aan parseren, compileren en uitvoeren van JS wordt besteed. Het leveren van kleinere JS-payloads kan hierbij helpen.

<img width="955" alt="Scherm­afbeelding 2023-04-25 om 17 54 34" src="https://user-images.githubusercontent.com/112856590/234334038-86258acd-e0f5-4821-83b6-351bee0ce693.png">


