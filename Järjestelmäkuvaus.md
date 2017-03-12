
## Järjestelmä

Käytimme projektin toteutukseen valmista CMS –järjestelmää Drupalia ja sen versiota 7. Projektin alustana toimii 2 kpl Amazon Web Servicen EC2 Ubuntu Server 16.04 instanssia. Varsinainen sivusto löytyy 'Drupal' nimiseltä serveriltä ja kopio varsinaisesta sivustosta sekä Jenkins löytyvät 'Jenkins' nimiseltä serveriltä toimien testiympäristönä. Cassandra on asennettu molemmille servereille, joista 'Drupal' serverillä toimii ensisijainen node, jonka tiedot replikoituvat 'Jenkins' serverillä olevaan nodeen.

## Moduulit

Drupalin sisäänrakennetuista moduuleista käytimme kielen kääntämiseen ”Locale” –moduulia, sekä ”Content translation” –moduulia. Näiden avulla saimme käännettyä Drupalin oman sisällön venäjän ja suomen kielille. Drupalin ”Menu –itemien” kääntäminen ei onnistunut kuin käyttämällä valmista ”Internationalization” –moduulia, josta myös tarvitsimme ”Menu translation” –moduulin.

## Omat moduulit

Toteutimme kolme eri moduulia itse: 

### cassie.module

Cassie –moduuli vastaa rajapinnasta Cassandra –tietokannan kanssa. Se käyttää Cassie.class.php:n funktioita tiedon hakemiseen kannasta. Moduuli vastaa pääasiassa kaikista näkyvimmistä toiminnoista sivustolla. Esimerkiksi tuotteiden hakeminen tietokannasta ja niiden esittäminen käyttäjälle. 

### cassieregister.module

Cassieregister vastaa käyttäjän rekisteröimisestä Cassandra –tietokantaan sekä autentikoi käyttäjän kirjautumisen. 

### shoppingcart.module

Shoppingcart –moduuli toteuttaa yksinkertaisen ostoskorin sivustollamme, johon käyttäjä voi lisätä tuotteita ja ostaa niitä, hän myös voi nähdä historian ostamistaan tuotteista. 

## Luokat:

Toteutimme kolme eri luokkaa:

### Cassie.class.php

Tämä luokka toimii rajapintana Cassandra –tietokannan ja Drupalin välillä. Tässä luokassa on kaikki tarvittavat tietokantakyselyt ja funktiot tiedon molemminpuolisen liikkumisen varmistamiseksi. 





### RuleEngine.class.php

Tämä luokka on sääntökone, joka vastaa erilaisten sääntöjen toteutumisesta sovelluksessamme. Se esimerkiksi päättää eri tilanteissa, että minkälainen mainos näytetään sivustoa käyttävälle käyttäjälle. Kohdensimme mainontaa sääntökoneen avulla myös perustuen käyttäjän maantieteelliseen sijaintiin perustuen. 

### Product.class.php


Tämä luokka on tuoteluokka, jonka avulla luodaan tietokannasta tuote –olioita. Olioiden avulla esimerkiksi tuotteiden järjestäminen oli paljon helpompaa. 

## Flow chart

[Flow chart](http://i.imgur.com/1NCj9gw.png)

![Flow chart](http://i.imgur.com/1NCj9gw.png)

## Luokkakaavio

[Luokkakaavio](http://i.imgur.com/6pJXre9.png)

![Luokkakaavio](http://i.imgur.com/6pJXre9.png)

## Verkkokuvaus

[Verkkokuvaus](http://i.imgur.com/waoeuPE.png)

![Verkkokuvaus](http://i.imgur.com/waoeuPE.png)


## Funktiokuvaus

[Funktiokuvaus](Funktiokuvaus)

## Tietokantakaavio

[Tietokannasta tarkemmin](Database model)

[Tietokantakaavio](http://i.imgur.com/setQLhh.png)

![Tietokantakaavio](http://i.imgur.com/setQLhh.png)


## Testisuunnitelma 

[Testisuunnitelma](Testisuunnitelma)

## Testiympäristön järjestelmäkuvaus

### Amazon AWS, Ubuntu 16.04
Käytimme projektiin timon AWS tiliä. Testikoneena pyöri Ubuntun 16.04 järjestelmä, joka on tehokas tämän projektin tarvittavaan testikäyttöön. 

### Jenkins
Tarvitsimme projektiin jonkinnäköisen järjestelmän jolla voisimme automatisoida esimerkiksi testauksen toimimaan automaattisesti. Tähän tarkoitukseen mielestämme jenkins oli loistava, koska jenkinsiin oli tarjolla valtavasti tarvittavia lisäosia, muunmuassa robot framework plugin. Lisäosalla voitiin automatisoida raporttien luonti testituloksista selvästi luettavaan muotoon. Lisäksi käytimme jenkinsiä automatisoimaan testiympäristön päivityksen viimeisimpään versioon.

### Robot framework
Automatisointityökalu, jolla testit on toteutettu. Tarvittavia lisäkirjastoja joita testauksessa tarvittiin oli Selenium2Library ja FakerLibrary. Selenium2Library oli etevä työkalu sovelluksen UI testaukseen. FakerLibrary toimi testauksessa random datan syöttöön. Muunmuassa sisäänkirjautumis ja rekisteröimistestauksessa käytettiin FakerLibraryä.

### Geckodriver
Koska sovellusta testattiin selaimella, tarvittiin järjestelmään jokin jonka avulla selain voidaan "virtualisoida". Geckodriver luo järjestelmään palvelimen, joka kommunikoi selauspyyntöjen kanssa. Todellisuudessa testit siis keskustelevat geckodriverin kanssa, joka luo sisältöä verkosta.


## Testit

Testeissä on käytetty kirjastojen valmiita avainsanoja, joiden avulla sovellusta pystyttiin testaamaan. Linkit robot frameworkin avainsanoihin, sekä ulkoisiin kirjastoihin löytyy alta:

Robot framework: http://robotframework.org/robotframework/latest/libraries/BuiltIn.html
Selenium2Library: http://robotframework.org/Selenium2Library/Selenium2Library.html
FakerLibrary: https://guykisel.github.io/robotframework-faker/


## Automatisoitu testiympäristön päivitys

Testiympäristön päivitys automatisoitiin käyttämällä hyväksi githubia, jenkinsiä ja robot frameworkia. Jenkins automatisoitiin tarkistamaan githubin repositorio muutoksien varalta. Kun repositorioon tulee muutoksia, jenkins käynnistää Test Enviroment Build jobin. 

Jobiin sisältyy kolme vaihetta:

 1. Robot framework siirtyy osoitteeseen 54.89.144.228 jossa testiympäristö sijaitsee. Tämän jälkeen kirjautuu admin käyttäjäksi ja siirtyy moduulit valikkoon, jossa ottaa tarvittavat moduulit pois päältä.

2. Jenkins käynnistää Ubuntun shellscriptin, joka lataa githubista viimeisimmän sovelluksen version, joka sitten ladataan drupalin moduulit kansioon.

3. Kun drupalin kansio on päivitetty viimeisimmällä versiolla, Kirjautuu robot framework jälleen admin käyttäjäksi testiympäristöön, ja laittaa aiemmin sammutetut moduulit takaisin päälle. Alla Flowchart kyseisestä operaatiosta:

![Test enviroment build job](https://github.com/H8816/IIO12110-Qvantel-Project-Tests/blob/master/Test%20enviroment.png)

## Automatisoitu testaus

Jenkinsiin on tehty job vuorokausi testausta varten. Jenkinsin job suorittaa testiscriptin kerran vuorokaudessa, kello 07.00.