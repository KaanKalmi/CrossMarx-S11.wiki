# Definitions of done

- [x] Je hebt je website samen ontworpen en gemaakt en de website is online gepubliceerd
- [x] Je hebt je proces bijgehouden van het iteratief (samen)werken in de Wiki
- [x] Je toont aan dat je in de bouw-, integratie- en testfase verschillende methoden en technieken hebt ingezet om samen te werken met code
- [x] Je hebt client-side scripting technieken gebruikt om een interface te ontwerpen en maken waar gebruikers blij van worden
***
# Analyseren
### De workflow
De workflow die we aanhouden is de feature branch workflow:

<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/15360c96-e2ab-4fe0-9c83-ddccd919e39c" height=450 width=550>

### Code conventies en principes
- CSS nestin zonder de & syntax
- MoSCoW methode
- semantisch HTML
- classnames met - erin
- Afgesproken partials
- pull requests moet min. 2 approvals
- mobile first werken
- PE werken

### [Issues](https://github.com/KaanKalmi/CrossMarx-S11/issues)
### [Projectboard](https://github.com/users/KaanKalmi/projects/8)

### Regels
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/727b4a71-d2f8-4cf0-803d-3f339e0cbbd1" height=550 width=450>

# Ontwerpen
### UML diagram
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/d1060d3b-2727-43d2-80b4-5f5cacd7f4ea" height=450 width=550>

### Inlog pagina schetsen
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/6baf27ec-c8c5-4b19-a682-3bd58adc6e65" height=450 width=550>

### Dashboard schetsen
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/d4762ce8-fcc1-4360-ac5e-e2699a9d127a" height=350 width=350 display=inline-block>
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/4e5cb080-0cda-471d-b859-03babd6b6a3e" height=350 width=350 display=inline-block>
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/672fe72e-2d43-45da-891c-697335604d91" height=350 width=350 display=inline-block>
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/d74a6c58-de2b-4210-a0e2-ca9a8b9685d1" height=350 width=350 display=inline-block>

### Ontworpen animatie
https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/b7760386-3175-4060-9713-48b8af6aab01

Ik heb een animatie ontworpen waarbij je op hover een leuk animatie krijgt waarbij een 'leeg' vakje gevuld word met 'water'
# Bouwen
Hier kan je de commits bekijken:
* [Main](https://github.com/KaanKalmi/CrossMarx-S11/commits/main/)
* [Login](https://github.com/KaanKalmi/CrossMarx-S11/commits/login-kaan/)
* [Serverside](https://github.com/KaanKalmi/CrossMarx-S11/commits/serverside/)
* [Dashboard](https://github.com/KaanKalmi/CrossMarx-S11/commits/dashboard-kaan/)

https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/b7760386-3175-4060-9713-48b8af6aab01

### HTML
De HTML-code definieert een lijstitem (`<li>`) dat een link (`<a>`) bevat met verschillende elementen erin:

```html
<li>
    <a href="/gegevens-form/<%= company.name %>">
        <h4><%= stakeholder.name %></h4>
        <i>info about client</i>
        <img src="blabla/<%= stakeholder.avatar %>" alt="">
    </a>
</li>
```

- Het `<li>` element vertegenwoordigt een item in een lijst.
- Het `<a>` element is een hyperlink die naar een specifieke URL navigeert.
- Het `<h4>` element toont de naam van de stakeholder.
- Het `<i>` element toont wat informatie over de klant.
- Het `<img>` element toont de avatar van de stakeholder.

### CSS
De CSS-code stijlt een element met de klasse `btn` en voegt een animatie-effect toe bij hover:

```css
.btn {
    cursor: pointer;
    background: #c7c7c7;
    background-image: url('./wave.svg');
    background-repeat: repeat-x;
    background-position: 0 -250%;
    transition: .3s ease-out;
}

.btn:hover {
    background-position: center;   
    color: var(--text-color);
}
```

- `.btn` is van toepassing op elementen met de klasse `btn`. Het stelt de cursor in op een pointer, wat aangeeft dat het klikbaar is.
- Het stelt een grijze achtergrondkleur in en past een afbeelding (`wave.svg`) toe die horizontaal herhaalt (`repeat-x`).
- De achtergrondafbeelding begint op een positie buiten beeld (`0 -250%`).
- De `transition` eigenschap zorgt ervoor dat veranderingen soepel plaatsvinden over 0,3 seconden met een `ease-out` timingfunctie.

Wanneer het `.btn` element wordt gehoverd (`.btn:hover`):
- Verandert de achtergrondpositie naar `center`, waardoor de `wave.svg` afbeelding in beeld komt.
- Verandert de tekstkleur naar een elders gedefinieerde aangepaste eigenschap (`var(--text-color)`).

### Uitleg van de Animatie
Wanneer je over een element met de klasse `btn` hovert, verschuift de achtergrondafbeelding van `0 -250%` naar `center`. Dit creëert een animatie-effect waarbij de achtergrondafbeelding lijkt te bewegen. De `transition` eigenschap zorgt ervoor dat dit soepel gebeurt.

### Video-analyse
Om te bevestigen dat de uitleg van de animatie overeenkomt met de video, hebben we de inhoud van de video geanalyseerd. De video is ongeveer 6,37 seconden lang met een framerate van 30 frames per seconde. We hebben frames geëxtraheerd op vier belangrijke punten: het begin, 1/4, 1/2, en 3/4 van de duur.

De video toont de animatievolgorde:

1. **Frame op 0,00s (Begin)**:
   - De achtergrondafbeelding (`wave.svg`) is niet zichtbaar omdat deze buiten beeld is gepositioneerd (`0 -250%`).

2. **Frame op 1,57s (1/4 van de duur)**:
   - De achtergrondafbeelding begint te verschijnen, wat aangeeft dat het hover-effect is begonnen. De overgang is merkbaar maar nog niet compleet.

3. **Frame op 3,17s (1/2 van de duur)**:
   - De achtergrondafbeelding is meer gecentreerd, wat verdere progressie van het hover-effect toont. De afbeelding beweegt naar het midden zoals gespecificeerd door de overgang.

4. **Frame op 4,77s (3/4 van de duur)**:
   - De achtergrondafbeelding is bijna volledig gecentreerd, wat aangeeft dat het hover-effect bijna voltooid is.

### Samenvatting
De animatie, geactiveerd door over een element met de klasse `btn` te hoveren, laat de achtergrondafbeelding (`wave.svg`) soepel verschuiven van buiten beeld naar gecentreerd. Dit visuele effect wordt bereikt door de `background-position` en `transition` eigenschappen gedefinieerd in de CSS. De videoframes bevestigen het beschreven animatiegedrag, waarbij de geleidelijke beweging van de achtergrondafbeelding in beeld wordt gebracht.


# Testen
Performance test:
### Desktop
![image](https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/b77c9f21-74e1-4cfb-9a6d-ace598f9be1e)

### Mobile
![image](https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/569ca50d-77eb-4412-a7a9-b7b86973d710)

# Integreren
### [Pull requests](https://github.com/KaanKalmi/CrossMarx-S11/pulls?q=is%3Apr)

De site staat live met gebruik van render