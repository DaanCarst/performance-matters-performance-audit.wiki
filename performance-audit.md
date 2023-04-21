# Performance Audit Lego

Voor deze deeltaak heb ik een performance audit gedaan op de website van Lego. Deze website heb ik gekozen omdat het mij leek dat hij het goed zou doen maar tot mijn verbazing valt dat nog wel mee.

## Resultaat
Desktop: https://pagespeed.web.dev/analysis/https-www-lego-com-nl-nl/k7h174qd98?form_factor=desktop
Mobile: https://pagespeed.web.dev/analysis/https-www-lego-com-nl-nl/k7h174qd98?form_factor=mobile

## Analyse

Deze website ga ik testen op de volgende punten.

* Largest Contentful Paint (LCP)
* First Contentful Paint (FCP)
* Cumulative Layout Shift (CLS)
* Speed Index (SI)
* Total Blocking Time (TBT)

### Largest Contentful Paint (LCP)

LCP geeft aan wat de tijd is om de meeste afbeeldingen en teksten te laden. Lego heeft een score van 5.2. Dit betekent dan dat het ongeveer 5 seconden duurt voor het is ingeladen.

### Hoe kan LCP beter?

* Minder ongebruikte javascript code te hebben op de website.

### First Contentful Paint (FCP)

FCP meet de tijd van het moment dat de pagina begint met laden tot het moment dat er een stuk van de inhoud te zien is. Lego heeft hier een score van 2.4s. Dit betekent dan dus dat het ongeveer 2 seconde duurt voordat het eerste stuk is ingeladen. Dit is niet veel te veel maar er zijn manieren waarmee het beter kan.

### Hoe kan FCP beter?

* gebruik ```html <link rel=preload> ``` dit zorgt ervoor dat er een prio word gezet op bepaalde dingen die nu later worden geladen.
* probeer de lengte van chains te verminderen, de downloadgrootte van bronnen te verkleinen of het downloaden van onnodige bronnen uit te stellen om het laden van pagina's te verbeteren.

### Cumulative Layout Shift (CLS)

CLS meet dat als je op de website zit sommige elementen bewegen. Lego scoort hier een 0.87. Dit is niet al te goed want dit betekent dat als je door de website scrolt er veel kan bewegen. 

### Hoe kan CLS beter? 

* Geef images een vaste breedte en groote.
* Ontwijk groote layout shifts.

### Speed Index (SI)

De SI meet hoelang het duurt voordat de gebruiker dingen te zien krijgt op de website. Bij lego duurt dit ongeveer 7.1 seconde. 

### Hoe kan SI beter?

* Zorg dat tekst zichtbaar blijft bij het inladen van fonts.
* Verminder de uitvoeringstijd van JavaScript.

### Total Blocking Time (TBT)

TBT meet de totalen tijd tussen First Contentful Paint en Time to Interactive. Als iets langer duurt dan 50ms dan word dit gezien als geblokkeerd. De score van Lego hier is 6790 ms. Dit is enorm hoog.

### Hoe kan TBT beter?

* Zorg dat er zo min mogelijk ongebruikte javascript is.
* Gebruik goede JS statements.
* Houd het aantal verzoeken laag en de overdrachtsgroottes klein.


