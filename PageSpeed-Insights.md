# PageSpeed Insights 

Ik heb als eerste een PageSpeed Insights test uitgevoerd! Deze kan je [hier](https://pagespeed.web.dev/analysis/https-www-freelancersunited-nl/10pbsg6xwh?form_factor=desktop) bekijken. 🌷

<img width="1792" alt="Screenshot 2023-05-14 at 7 57 39 PM" src="https://github.com/moonlightlizaa/performance-matters-performance-audit/assets/106411511/a0be137e-a48a-41d4-93b6-babafb2e08e8">

<img width="1792" alt="Screenshot 2023-05-14 at 7 54 26 PM" src="https://github.com/moonlightlizaa/performance-matters-performance-audit/assets/106411511/5660c0db-24f4-44f6-8e9d-41fa372ecbaa">


***

## First Contentful Paint (FCP)

### Wat is First Contentful Paint en waarom is het belangrijk?

* First Contentful Paint (FCP) is een metrische statistiek die meet hoe lang het duurt voordat het eerste visuele element op een webpagina wordt geladen en weergegeven aan de gebruiker.
* FCP is belangrijk omdat het een belangrijk onderdeel is van de algehele laadsnelheid van de pagina en een grote impact kan hebben op de gebruikerservaring.
* Het doel is om een zo kort mogelijke FCP-tijd te hebben om de gebruikerservaring te verbeteren en de kans te vergroten dat de bezoeker langer op de website blijft.
* Over het algemeen wordt een FCP-tijd van minder dan 2 seconden als goed beschouwd.

### Conclusie FCP Freelancers United:

De FCP van Freelancers United duurt **0.8s** - Dat is op dit moment nog goed en onder 2 seconden. 


***

##  Cumulative Layout Shift (CLS)

### Wat is Cumulative Layout Shift en waarom is het belangrijk?

* CLS meet de visuele stabiliteit van een webpagina door de cumulatieve verspringing van de inhoud te meten.
* CLS-problemen kunnen worden veroorzaakt door ongeoptimaliseerde afbeeldingen, video's, advertenties of andere dynamische inhoud.
* Webontwikkelaars kunnen CLS-problemen oplossen door vaste afmetingen in te stellen en ruimte voor dynamische inhoud te reserveren.

### Conclusie CLS Freelancers United:

Deze is perfect!

***

## Largest Contentful Paint (LCP)

### Wat is Largest Contentful Paint en waarom is het belangrijk?

* Largest Contentful Paint (LCP) meet hoe lang het duurt voordat het grootste visuele element op een webpagina wordt geladen en weergegeven aan de gebruiker.
* LCP is belangrijk omdat het de perceptie van de laadtijd van de pagina door de gebruiker beïnvloedt en een belangrijke rol speelt in de algehele laadtijd van de pagina.
* Het doel is om een zo kort mogelijke LCP-tijd te hebben om de gebruikerservaring te verbeteren.
* Om de LCP-tijd te verbeteren, moeten webontwikkelaars de grootste visuele elementen (afbeeldingen) optimaliseren en de serverreactietijd verminderen.

### Conclusie LCP Freelancers United:

Zoals je kan zien is de LCP van Freelancers United **2.6s** - Dat is te lang! Je zou dit kunnen verbeteren door:

* De afbeeldingen te optimaliseren:
Op de website zijn er veel afbeeldingen te zien. Op dit moment is een groot deel hiervan jpg of png. Je zou dit kunnen oplossen door de afbeeldingen om te zetten naar WEBP. Toen ik pas was begonnen bij Freelancers United had ik deze test al uitgevoerd en een groot deel van de afbeeldingen al veranderd naar WEBP.

<img width="1792" alt="Screenshot 2023-05-14 at 8 18 10 PM" src="https://github.com/moonlightlizaa/performance-matters-performance-audit/assets/106411511/67b93acc-271a-4682-a68e-40c127bedeff">
<img width="1792" alt="Screenshot 2023-05-14 at 8 18 32 PM" src="https://github.com/moonlightlizaa/performance-matters-performance-audit/assets/106411511/ed53533a-22de-4e41-a14d-4299dc21359c">


***

## Total Blocking Time (TBT)

### Wat is Total Blocking Time en waarom is het belangrijk?

* Total Blocking Time (TBT) meet hoe lang het duurt voordat de browser van een gebruiker kan reageren op interacties met een webpagina. Dit betekent dat het de tijd meet die nodig is om te reageren op gebruikersacties, zoals het klikken op een knop of het invullen van een formulier.
* TBT is belangrijk omdat het de gebruikerservaring direct beïnvloedt. Als de TBT te lang is, kan dit resulteren in een trage, wat de gebruiker kan frustreren en leiden tot een vervelende ervaring op de website. 
* Om de TBT te verbeteren, kunnen webontwikkelaars verschillende tactieken toepassen, zoals het minimaliseren van de hoeveelheid JavaScript op de pagina, het optimaliseren van de serverresponstijd en het verminderen van de tijd die nodig is om scripts uit te voeren.

### Conclusie TBT Freelancers United:

De TBT van Freelancers United is **160ms** - Het is niet heel slecht maar ook niet goed. Er is ruimte voor verbetering. 

De website van Freelancers United is gemaakt met Wordpress. Je zou dit kunnen oplossen door ongebruikte plug-ins op wordpress uit te zetten. Er stond ook iets over Delay JavaScript Execution bij. Dit zorgt ervoor dat de JavaScript uit te stellen tot de gebruiker er gebruik van wilt maken. 

<img width="1792" alt="Screenshot 2023-05-14 at 8 29 59 PM" src="https://github.com/moonlightlizaa/performance-matters-performance-audit/assets/106411511/9ac3de1e-e33f-44ca-a0fd-566c855568af">

<img width="1792" alt="Screenshot 2023-05-14 at 8 32 19 PM" src="https://github.com/moonlightlizaa/performance-matters-performance-audit/assets/106411511/32e20287-8fd1-44fb-9f28-1ea39e7f0f06">


