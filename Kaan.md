# Definitions of done

- [ ] Je hebt je website samen ontworpen en gemaakt en de website is online gepubliceerd
- [ ] Je hebt je proces bijgehouden van het iteratief (samen)werken in de Wiki
- [ ] Je toont aan dat je in de bouw-, integratie- en testfase verschillende methoden en technieken hebt ingezet om samen te werken met code
- [ ] Je hebt client-side scripting technieken gebruikt om een interface te ontwerpen en maken waar gebruikers blij van worden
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
# Ontwerpen
### UML diagram
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/d1060d3b-2727-43d2-80b4-5f5cacd7f4ea" height=450 width=550>

### Inlog pagina schetsen
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/6baf27ec-c8c5-4b19-a682-3bd58adc6e65" height=450 width=550>

### Dashboard schetsen
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/d4762ce8-fcc1-4360-ac5e-e2699a9d127a" height=450 width=550>
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/4e5cb080-0cda-471d-b859-03babd6b6a3e" height=450 width=550>
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/672fe72e-2d43-45da-891c-697335604d91" height=450 width=550>
<img src="https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/d74a6c58-de2b-4210-a0e2-ca9a8b9685d1" height=450 width=550>

### Ontworpen animatie
https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/b7760386-3175-4060-9713-48b8af6aab01

Ik heb een animatie ontworpen waarbij je op hover een leuk animatie krijgt waarbij een 'leeg' vakje gevuld word met 'water'
# Bouwen
https://github.com/KaanKalmi/CrossMarx-S11/assets/144000125/b7760386-3175-4060-9713-48b8af6aab01
```css
    .btn{
        cursor: pointer;
        background: #c7c7c7;
        background-image: url('./wave.svg');
        background-repeat: repeat-x;
        background-position: 0 -250%;
        transition: .3s ease-out;
    }
    .btn:hover{
        background-position: center;   
        color: var(--text-color);
    }
```

Dit is de CSS Hier heb ik gewoon op een hover state de background image omhoog gezet waardoor je een soort effect krijgt dat het vakje gevuld word met water
# Testen

# Integreren