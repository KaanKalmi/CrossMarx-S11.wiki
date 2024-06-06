# Analyseren
## Team canvas
![image](https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/732443e5-5cb0-41f7-b6af-bcaa14895378)

## De workflow
De workflow die we aanhouden is de feature branch workflow:

<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/15360c96-e2ab-4fe0-9c83-ddccd919e39c" height=450 width=550>

## Code conventies en principes
Hier is een uitleg van de gevraagde concepten aan de hand van de links die je hebt gedeeld:

### CSS Nesting zonder de '&' Syntax
CSS nesting is een manier om de structuur van HTML-elementen weer te geven in de CSS-code door geneste selectors te gebruiken. Zonder de '&'-syntax, kun je simpelweg de selectors achter elkaar plaatsen binnen een selectorblok. Hier is een voorbeeld uit je CSS-code:

```css
.menu {
    display: flex;
    flex-direction: column;
    align-items: center;

     li {
        list-style: none;
        margin: 10px 0;

        a {
           text-decoration: none;
           color: #000;
        }
     }
}
```
In dit voorbeeld zijn de stijlen voor `.menu`, `li`, en `a` genest zonder de '&'-syntax.

### MoSCoW Methode
De MoSCoW-methode is een techniek voor het prioriteren van eisen in softwareontwikkeling en projectmanagement. Het staat voor:
- **Must Have**: Essentiële eisen die absoluut moeten worden voldaan.
- **Should Have**: Belangrijke eisen, maar niet cruciaal.
- **Could Have**: Gewenste, maar niet noodzakelijke eisen.
- **Won't Have (this time)**: Minder belangrijke eisen die in de toekomst kunnen worden overwogen.

### Pull Requests
Pull requests zijn een manier om veranderingen die je in een feature branch hebt aangebracht samen te voegen met de main branch. Het is een proces waarbij je om feedback vraagt en je wijzigingen worden beoordeeld voordat ze worden opgenomen.

### Feature Branches
Een feature branch is een aparte tak in je versiebeheersysteem (zoals Git) waar je werkt aan nieuwe functionaliteiten. Dit voorkomt dat onvoltooide of gebrekkige code de main branch beïnvloedt.

### Merge Conflicts Oplossen via VSCode en Web Editor
Wanneer twee of meer ontwikkelaars tegelijkertijd aan dezelfde bestanden werken, kunnen merge conflicts ontstaan. In VSCode kun je conflicts oplossen door gebruik te maken van de ingebouwde merge tools die conflicterende wijzigingen naast elkaar tonen. In de web editor van GitHub kun je conflicts oplossen door de conflicterende lijnen in een pull request handmatig te bewerken en op te lossen.

### Daily Standups
Daily standups zijn korte dagelijkse meetings, meestal rond 15 minuten, waarin teamleden elkaar op de hoogte brengen van hun voortgang, obstakels bespreken en hun plannen voor de dag delen. Dit bevordert communicatie en samenwerking binnen het team.

### Pleasureable UI Laag
Een aangename UI-laag is een gebruikersinterface die intuïtief, esthetisch aantrekkelijk en gebruiksvriendelijk is. Het omvat het ontwerpen van interactieve elementen die gebruikers gemakkelijk kunnen begrijpen en gebruiken, met een focus op een positieve gebruikerservaring.

Deze principes zijn belangrijk voor effectieve softwareontwikkeling en samenwerking binnen teams.

## [Issues](https://github.com/KaanKalmi/CrossMarx-S11/issues)
## [Projectboard](https://github.com/users/KaanKalmi/projects/8)

## Regels
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/727b4a71-d2f8-4cf0-803d-3f339e0cbbd1" height=550 width=450>

## UML diagram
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