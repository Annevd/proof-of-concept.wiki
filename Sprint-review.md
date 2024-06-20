# ✅ 20 juni 2024:
## Sprint review

Vandaag zijn ik en mijn groepje naar De Voorhoede geweest voor de sprint review. Hier hebben wij ons werk gepresenteerd en hebben wij feedback gekregen op wat we gemaakt hebben.

### Algemene feedback

- **Code:**
  - Een goede methode om te gebruiken is om voor alles classnames te gebruiken voor een specificity van 1. Hiermee ontkoppel je de CSS van HTML semantiek. **Bijvoorbeeld:** `<h2 class="title"></h2>`. Hiermee kan je dezelfde styling op meerdere elementen zetten die een titel zijn, ongeacht van het HTML element.
  - Probeer alvast na te denken in componenten, en hou alles waar je mee bezig bent bij elkaar. Denk aan je CSS, media queries (genest in je css) en HTML in hetzelfde component. Dit scheelt je op lange termijn heel veel scrollen.
  - Zorg voor compactere CSS door `@import`'s, preprocessors en geneste media queries te gebruiken.
  - Werk in blokken.

### Persoonlijke feedback

- **Header:**
  - Op hele brede schermen heeft de header geen maximale breedte, de rest van de content wel
  - Ook staan er veel links in de navigatie. Zijn deze wel allemaal belangrijk? Kijk of je dingen kan samenvoegen, of dat 'contact' wel nodig is aangezien dit ook in de footer staat. Lid worden en de vacatures zijn het belangrijkst op deze site.
- **Intro:**
  - Probeer rekening te houden met het gedrag van de achtergrondfoto op bijvoorbeeld hele brede schermen. Misschien dat je deze wel/niet een maximale breedte wil geven.
- **Nieuws:**
  - Denk na over horizontale scroll containers, is dit optimaal? ook voor desktop? Dit breekt namelijk het normale scroll/browser gedrag. Als je 6 items hebt, kun je ook 3 naast elkaar en 2 onder elkaar doen zodat het normale scroll gedrag blijft. 
Ook wordt je scrollpositie niet onthouden wanneer je naar een andere pagina en weer terug gaat. Of dit erg is in dit geval moet je zelf beoordelen.
- **Vacatures:**
  - Er is niet genoeg feedback dat je binnen de vacatures kan scrollen.


## Wat ging er goed?

- Het toevoegen van scroll driven animations
- Grid layouts
- Het gebruik van subgrid

## Wat kon beter?

- Het organiseren en compact houden van mijn CSS
- Responsiveness en logische media queries
- Het designen, ik blijf dit enorm lastig vinden
- Meer gebruik maken van partials