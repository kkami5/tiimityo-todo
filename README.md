# Tehtävien seuranta (ToDo-sovellus) 

Tiimi 1:n harjoitustyönä toteuttama verkkosovellus tehtävien hallintaan ja seurantaan. Sovelluksen käyttöliittymä pohjautuu valmiiseen HTML-rakenteeseen, ja toiminnallisuus on toteutettu modulaarisesti JavaScriptillä.

Julkaistu sovellus: https://kkami5.github.io/tiimityo-todo/

## Ominaisuudet

Tehtävien lisääminen: Uudelle tehtävälle tallentuu automaattisesti luontiaika minuutin tarkkuudella sekä alkutila Not started.

Tilan päivittäminen: Tehtävän tilaksi voi valita Not started, In progress tai Done. Tilan muuttuessa tallentuu muutosajankohta alkuperäisen luontiajan säilyessä.

Tiivistelmäraportti (Summary): Näyttää tehtävien määrän eri tiloissa sekä tilanteeseen perustuvan palautteen:

Yli 50 % Not started: "Sinulla on liikaa tekemättömiä tehtäviä"

Yli 80 % Done: "Olet ollut ahkera"

Muulloin: "Mukavasti menee"

## Tekninen toteutus

Teknologiat: HTML, CSS, JavaScript

Tietojen tallennus: Tehtävät säilytetään käytön ajan selaimen muistissa JavaScript-taulukossa.

Yhteensopivuus: Responsiivinen käyttöliittymä, joka toimii yleisimmissä selaimissa tietokoneella ja mobiililaitteilla.

Kehitys ja testaus: Toteutettu tiimityönä GitHubissa omia haaroja (branch) käyttäen ja testattu vaiheittain selaimen kehittäjätyökaluilla.

## Keskeiset JavaScript-tiedostot

addTask.js – uusien tehtävien luonti ja lisääminen
updateTask.js - tehtävien statuksen päivitys ja aika
refreshTaskList.js – tehtävälistan päivitys ja tilamuutokset
reports.js – Summary-raportin laskenta ja tulostaminen
