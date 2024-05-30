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

### UML diagram
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/d1060d3b-2727-43d2-80b4-5f5cacd7f4ea" height=450 width=550>

De diagram toont de stroom van de site, beginnend bij de loginpagina en eindigend bij het bijwerken van SDG-scores. Hier is een gedetailleerde uitleg van de stroom in het Nederlands:

1. **Loginpagina**
   - **Route:** `/`
   - Gebruikers beginnen bij de loginpagina. Nadat ze succesvol zijn ingelogd, worden ze doorgestuurd naar het dashboard van het bedrijf.

2. **Dashboard**
   - **Route:** `/dashboard/:company_id`
   - **"ZERO" Dashboard:**
     - Wanneer een gebruiker voor het eerst inlogt, komt hij/zij op een leeg dashboard ("ZERO").
   - **"FILLED" Dashboard:**
     - Nadat de gebruiker bepaalde gegevens heeft ingevuld, wordt het dashboard bijgewerkt naar een gevulde staat ("FILLED").

3. **Stakeholders**
   - **Route:** `/gegevens-form/:stakeholder_type`
   - Gebruikers kunnen naar de stakeholderspagina navigeren om verschillende stakeholders te bekijken en beheren. Dit formulier wordt dynamisch geladen op basis van het type stakeholder dat wordt geselecteerd.

4. **SDG Pagina**
   - **Route:** `/sdg`
   - Hier kunnen gebruikers SDG's (Sustainable Development Goals) bekijken en selecteren. De geselecteerde SDG's kunnen vervolgens naar de Directus backend worden gepost zonder een score ("Post naar Directus zonder score").

5. **Scores Pagina**
   - **Route:** `/score-form`
   - Na het selecteren van SDG's kunnen gebruikers naar de scorespagina gaan waar ze scores kunnen toewijzen aan de geselecteerde SDG's.
   - **Route:** `/score-form/:sdg_id` (PUT)
   - Gebruikers kunnen de SDG-scores bijwerken via deze route. Dit zorgt ervoor dat de ingevoerde scores worden opgeslagen en bijgewerkt in de backend.

### Samenvatting van de Stroom
1. Gebruiker logt in op de hoofdpagina (`/`).
2. Gebruiker wordt doorgestuurd naar het dashboard van het bedrijf (`/dashboard/:company_id`), beginnend met een leeg dashboard en later een gevuld dashboard na het invullen van gegevens.
3. Gebruiker gaat naar de stakeholderspagina om specifieke stakeholders te beheren (`/gegevens-form/:stakeholder_type`).
4. Gebruiker selecteert SDG's op de SDG-pagina (`/sdg`) en post deze selectie naar de backend zonder scores.
5. Gebruiker wijst scores toe aan de geselecteerde SDG's op de scorespagina (`/score-form`) en kan de scores bijwerken via de PUT-route (`/score-form/:sdg_id`).

Deze diagram en de bijbehorende routes geven een duidelijk overzicht van de gebruikersstroom en hoe gegevens worden verwerkt en bijgewerkt op de site.
# Ontwerpen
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

## De server
Hier is een uitleg van de dynamische routes in de server.js in het Nederlands:

### Inleiding

De `server.js` file maakt gebruik van Express om een webserver op te zetten die meerdere routes ondersteunt. Deze routes zijn dynamisch omdat ze variabele onderdelen bevatten die gebaseerd zijn op de URL-parameters. Hier is een gedetailleerde uitleg van elke dynamische route in het bestand.

### Basisconfiguratie

Voordat we naar de routes gaan, is het belangrijk om te begrijpen dat de server enkele basiselementen instelt:

- De view engine is ingesteld op EJS (Embedded JavaScript), wat betekent dat de server EJS-bestanden zal gebruiken om HTML-pagina's te renderen.
- De map voor de views is ingesteld op `./views`.
- Statische bestanden worden bediend vanuit de map `public`.
- De server luistert op poort 8009 of een poort gespecificeerd in de omgevingsvariabelen.

#### 1. Hoofdpagina (Root Route)

```javascript
app.get('/', function (request, response) {
    response.render('index', {
        company: companiesData.data,
        sdgs: sdgData.data,
        stakeholder: stakeholdersData.data,
        score: scoresData.data,
    });
});
```

- **Route:** `/`
- **Beschrijving:** Deze route rendert de hoofdpagina (`index.ejs`). Het stuurt gegevens van bedrijven, SDG's, stakeholders en scores naar de view.

#### 2. Dashboard voor een Specifiek Bedrijf

```javascript
app.get('/dashboard/:company_id', function (request, response) {
    var companyId = request.params.company_id;
    var company = companiesData.data.find(company => company.id == companyId);
    if (!company) {
        response.status(404).send('Company not found');
        return;
    }
    response.render('dashboard', {
        company: company,
        stakeholder: stakeholdersData.data,
        sdgs: sdgData.data,
        score: scoresData.data,
    });
    console.log(companyId);
});
```

- **Route:** `/dashboard/:company_id`
- **Beschrijving:** Deze route rendert het dashboard voor een specifiek bedrijf. Het gebruikt de `company_id` parameter uit de URL om het betreffende bedrijf te vinden. Als het bedrijf niet wordt gevonden, stuurt het een 404-fout terug. Anders rendert het de `dashboard.ejs` view met de gegevens van het geselecteerde bedrijf, stakeholders, SDG's en scores.

#### 3. Gegevensformulier voor een Specifiek Stakeholder Type

```javascript
app.get('/gegevens-form/:stakeholder_type', function (request, response) {
    var stakeholderType = request.params.stakeholder_type;
    response.render('gegevens-form', {
        stakeholder: stakeholdersData.data,
        company: companiesData.data,
    });
});
```

- **Route:** `/gegevens-form/:stakeholder_type`
- **Beschrijving:** Deze route rendert het gegevensformulier voor een specifiek type stakeholder. De `stakeholder_type` parameter uit de URL wordt gebruikt, hoewel deze niet direct in de view wordt gebruikt in de gegeven code. De `gegevens-form.ejs` view wordt gerenderd met gegevens van alle stakeholders en bedrijven.

#### 4. SDG-pagina

```javascript
app.get('/sdg', function (request, response) {
    response.render('sdg', {
        sdgs: sdgData.data,
        stakeholder: stakeholdersData.data,
        score: scoresData.data,
        company: companiesData.data,
    });
});
```

- **Route:** `/sdg`
- **Beschrijving:** Deze route rendert de SDG-pagina (`sdg.ejs`). Het stuurt gegevens van alle SDG's, stakeholders, scores en bedrijven naar de view.

#### 5. Scoreformulier (POST)

```javascript
app.post('/score-form', function (request, response) {
    const selectedSdgs = request.body['sdg-selection'];
    if (!selectedSdgs) {
        return response.redirect('/sdg');
    }
    const selectedSdgsArray = Array.isArray(selectedSdgs) ? selectedSdgs : [selectedSdgs];
    const selectedSdgObjects = selectedSdgsArray.map(sdgId => sdgData.data.find(sdg => sdg.id == sdgId));
    response.render('score-form', {
        selectedSdgs: selectedSdgObjects,
        sdgs: sdgData.data,
        stakeholder: stakeholdersData.data,
        score: scoresData.data,
        company: companiesData.data,
    });
});
```

- **Route:** `/score-form` (POST)
- **Beschrijving:** Deze route verwerkt het indienen van het scoreformulier. Het haalt de geselecteerde SDG's op uit het aanvraaglichaam, zoekt de bijbehorende SDG-objecten en rendert vervolgens de `score-form.ejs` view met de geselecteerde SDG's en andere benodigde gegevens.

#### 6. Gegevensformulier (POST)

```javascript
app.post('/gegevens-form/:stakeholder_type', function (request, response) {
    // Verwerking van gegevens voor het formulier, momenteel niet geïmplementeerd
});
```

- **Route:** `/gegevens-form/:stakeholder_type` (POST)
- **Beschrijving:** Deze route is bedoeld voor het verwerken van het indienen van het gegevensformulier voor een specifiek type stakeholder. De implementatie ontbreekt momenteel.

#### 7. SDG (POST)

```javascript
app.post('/sdg', function (request, response) {
    // Verwerking van gegevens voor SDG, momenteel niet geïmplementeerd
});
```

- **Route:** `/sdg` (POST)
- **Beschrijving:** Deze route is bedoeld voor het verwerken van het indienen van de SDG-pagina. De implementatie ontbreekt momenteel.

#### 8. Scoreformulier Bijwerken (PUT)

```javascript
app.put('/score-form/:sdg_id', function (request, response) {
    // Bijwerken van een scoreformulier, momenteel niet geïmplementeerd
});
```

- **Route:** `/score-form/:sdg_id` (PUT)
- **Beschrijving:** Deze route is bedoeld voor het bijwerken van een scoreformulier voor een specifieke SDG. De implementatie ontbreekt momenteel.

#### 9. Afrondingsformulier (POST)

```javascript
app.post('/done-form', function (req, res) {
    const selectSdgs = req.body;
    const selectedSdgObjects = Object.keys(selectSdgs).map(key => {
        const sdgNumber = key.replace('selectSdg_', '');
        return sdgData.data.find(sdg => sdg.number == parseInt(sdgNumber));
    }).filter(sdg => sdg);
    res.render('done-form', {
        selectSdgs: selectSdgs,
        selectedSdgs: selectedSdgObjects
    });
});
```

- **Route:** `/done-form` (POST)
- **Beschrijving:** Deze route verwerkt het indienen van het afrondingsformulier. Het haalt de geselecteerde SDG's op uit het aanvraaglichaam, vindt de bijbehorende SDG-objecten en rendert vervolgens de `done-form.ejs` view met de geselecteerde SDG's.

### Samenvatting

De server.js file definieert verschillende dynamische routes die interactie hebben met gegevens van bedrijven, SDG's, stakeholders en scores. Elke route rendert specifieke views en maakt gebruik van URL-parameters om dynamisch de juiste gegevens op te halen en weer te geven.
# Testen
Performance test:
### Desktop
![image](https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/b77c9f21-74e1-4cfb-9a6d-ace598f9be1e)

### Mobile
![image](https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/569ca50d-77eb-4412-a7a9-b7b86973d710)

# Integreren
### [Pull requests](https://github.com/KaanKalmi/CrossMarx-S11/pulls?q=is%3Apr)

De site staat live met gebruik van render