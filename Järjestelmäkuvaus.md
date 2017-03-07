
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


## Tietokantakaavio

[Tietokannasta tarkemmin](Database model)

[Tietokantakaavio](http://i.imgur.com/setQLhh.png)

![Tietokantakaavio](http://i.imgur.com/setQLhh.png)

