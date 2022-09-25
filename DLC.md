## 🔬 Analyseren 

Omdat ik deze sprint met een nieuwe technologie ga werken heb ik de docs van svelte.kit en prismic.io doorgelezen. Daarna ben ik deze blog gaan volgen over hoe je een website maakte met svelte.kit en prismic.io [Tutorial](https://prismic.io/blog/svelte-sveltekit-tutorial). Ik heb hiervoor gekozen om bekend te worden met deze nieuwe taal en om dit vervolgens toe te passen bij het bouwen van mijn eigen visite kaart. Ook heb ik de documentatie van Sveltekit en Prismic.io doorgelezen om dit beter te kunnen begrijpen.

Vervolgens ben ik gaan kijken wat ik nodig heb om een complete visite kaart te maken. ik kwam hierop uit:
- Ontwerp 
Ik heb gekozen voor een pokemoncard een bekende bestaand ontwerp. Ik heb hiervoor gekozen omdat ik al vanaf kinds aan hier naar kijk en het mij een leuk idee leek en uitdagend om dit na te gaan bouwen met data vanuit prismic.io.

- Data model

Om precies te weten welke data ik nodig heb is het van belang om een data model te maken. Ik heb ervoor gekozen om een data model te maken omdat dit ook overzichtelijk werk en ik niet zonder na te denken maar data erin gooi met de kans dat er geen structuur in zit.



## ✏️ Ontwerpen

Omdat het een bestaand ontwerp is heb ik de layout geschetst en hiervan een breakdown schets gemaakt. Ik heb hiervoor het data model gebruikt en hierbij de html erbij gezet die ik nodig hebt om het visitekaartje te maken.

### Schets & breakdown schets:

<img width="500" alt="Schermafbeelding 2022-09-22 om 23 28 40" src="https://user-images.githubusercontent.com/90189750/191854410-4d1d65c7-1827-42fc-a2b7-8a184eebe7c6.png">

### Data Model:

Data model v1: Ik ben gelijk begonnen met een data model. Ik merkte na een tijdje dat deze nog niet compleet was dus heb ik een 2e versie erna gemaakt.

<img width="500" alt="Schermafbeelding 2022-07-06 om 01 27 49" src="https://raw.githubusercontent.com/SCNMC/your-tribe-for-life-profile-card/main/docs/data_model_v1.jpg">


Data model v2:

<img width="500" alt="Schermafbeelding 2022-07-06 om 01 27 49" src="https://raw.githubusercontent.com/SCNMC/your-tribe-for-life-profile-card/main/docs/data_model_2.jpg">







## ⚒️ Bouwen

Ik heb eerst een prismic.io repo aangemaakt en die met data opgevuld aan de hand van het datamodel die ik gemaakt hebt. Ik ondervond niet veel problemen met het vullen van data doordat ik eerst een tutorial had gevolgd over hoe je een website maakt met sveltekit en prismic.io. Verder was het gewoon een kwestie van stylen met css.

Ik heb de volgende 3 bestanden in een routes mapje gezet +layout.svelte +page.js en +page.svelte. In de +page.svelte heb ik de HTML en de css geschreven. In het .js bestand fetch ik de prismic api en de +layout.svelte gebruik ik voor de layout van de pagina. 

Data ophalen heb ik gedaan doormiddel van dit voorbeeld:

<img width="483" alt="Schermafbeelding 2022-09-22 om 23 03 46" src="https://user-images.githubusercontent.com/90189750/191850635-d80e8ef6-c1bf-46a7-9c0c-948e3a1a45d1.png">



 

## 🖥️ Integreren 

Om het visitekaartje live te zetten heb ik gebruik gemaakt van Vercel.



## ✅ Testen  

Alles werkt naar behoren, is alleen beetje buggy op sommige browsers.