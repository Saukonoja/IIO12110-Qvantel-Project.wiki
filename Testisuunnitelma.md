# Testisuunnitelma

### Tekijä
Mikko huuhka

### Materiaalinen luokittelu
Julkinen

### Dokumentin versio
0.31

## Esittely
Testattava tuote on verkkokauppa, jonka olennainen toimivuus tuotetaan sääntökoneen avulla. Sääntökone tuottaa materiaalia tiettyjen tapahtumien ollessa totta. Kaikki verkkokaupan sisältö tulee suoraan Cassandra tietokannasta. Verkkosivujen pohjalla toimii Drupal sisällönhallintajärjestelmä.

## Tavoitteet ja tehtävät

### Tavoitteet

Projektin tavoitteena on tuottaa toimiva ohjelmisto joka on myös testattu 3.3 mennessä. ohjelmistokehitys tapahtuu 3,5 sprintin aikana, joiden kesto on 2 viikkoa. Kunkin sprintin aikana testataan uusien ominaisuuksien toimivuus, ja ongelmista informoidaan kehittäjiä.

Projektin projektipäällikkönä toimii Aleksi Tommila, tuotekehittäjinä toimii Timo Saukonoja ja Janne Hakala, ja testauksesta vastaa Mikko Huuhka.

Työajan ulkopuolella oleva (16->) kommunikaatio ryhmän kesken hoidetaan Watsapin avulla, ja asiakkaan kanssa kommunikointi käyttäen Slack sovellusta.

Alkuperäinen suunnitelma oli käyttää atlassianin dokumentaationhallintaa, mutta koska se oli maksullinen, siirryimme käyttämään Githubin wikiä.

### Tehtävät

Ohjelmistolle tehdään automatisoitu regressiotestaus, joka testaa sovellusta automaattisesti kerran vuorokaudessa, jotta varmistutaan siitä että sovellus toimii oikein kaiken aikaa. Mikäli sovellus hajoaa tai ei mene testeistä läpi, katsotaan ongelma läpi, ja toimitaan tarvittavasti.

Testeistä tehdään loppuraportti, jossa ilmenee test stepein ilmoitetut testit, aikataulu sekä löydetyt bugit.


## Näkyvyysalue

### Yleisesti
Sivustoa testataan sen omassa testiympäristössä, jotta voidaan varmistaa ettei kehitys häiritse testaamistä millään lailla. Testit toteutetaan käyttäen Robot frameworkia, ja sen tarvittavia lisäkirjastoja. 

### Testaustavat

**feature 1. Kohdennetut tarjoukset**
_Testityökalu: Robot framework, Selenium2library_
* Tapaus : kun uusi käyttäjä tutkii samaa tuotekategoriaa sivustolla tarpeeksi, tarjoaa sääntökone hänelle tarjouksia.
* Testaus : Robot framework selaa sivustolla tietyn tuotekategorian tuotteita. selaaminen tehdään viiveen avulla, jotta voidaan demota käyttäjän oikeasti selaavan tiettyä sivua. Jokainen tuotekategoria testataan toimivuuden takaamiseksi. Testataan triggeröikö sääntökone käyttäjälle tarjouksen.
* Tulos : hyväksytty jos sääntökone tarjoaa tarjouksen x määrä tuotekategorian tutkimisen jälkeen, hylätty jos sääntökone ei tarjoa tarjousta.

**feature 2. Uusi käyttäjä rekisteröityy ja selaa webstorea**
_Testityökalu: Robot framework, selenium2library_
* Tapaus : Uusi käyttäjä pystyy rekisteröitymään webstoreen, ja pystyy selaamaan sisältöä sen jälkeen 
* Testaus : Robot framework luo tunnukset webstoreen, ja sen jälkeen testaa pystyykö käyttäjä kirjautumaan ja selaamaan sivustoa
* Tulos : Hyväksytty jos käyttjä pystyy rekisteröitymään, kirjautumaan sisään ja sen jälkeen selaamaan sisältöä sivustolla

**feature 3. Aputoiminto etsivälle asiakkaalle**
_Testityökalu : Robot framework, selenium2library_
* Tapaus : Käyttäjä selaa sivustoa nopeasti etsien jotain. Sääntökone tunnistaa käyttäjän tarvitsevan apua mitaten aikaa kauanko käyttäjä viipyy milläkin sivulla. Jos käyttäjä selaa sivuja nopeasti, tarjoaa sääntökone apua käyttäjälle
* Testaus : Robot framework selaa sivustoa ilman viivettä, jolloin sääntökoneen on tarkoitus laukaista tapahtuma, joka tarjoaa käyttäjälle tarvitsetko apua sisällön.
* Tulos :
 
**feature 4. Kohdennettu tuotteiden tarjonta lokaation mukaan**
_Testityökalu : Robot framework, selenium2library, proxy (https://whoer.net/webproxy)_
* Tapaus : Kun käyttäjä selaa sivustoa lokaatiosta suomi, tarjoaa sivusto käyttäjälle eri sisältöä kuin jos käyttäjä selaisi sivustoa lokaatiosta venäjä.
* Testaus : Robot framework kuljettaa liikenteen proxyn kautta sivustolle. Sivuston pitäisi tarjota eri sisältöä
* Tulos : Jos sisältö muuttuu lokaation muuttuessa, testi on hyväksytty.

**feature 4. Toimintojen kohdistaminen user agentin sisällön pohjalta**
_Testityökalu : Robot framework, Selenium2library_
* Tapaus : Käyttäjä tulee sivustolle desktopin sijaan kännykällä, sivuston sisältö muuttuu 
* Testaus : Muokataan user agent dataa, sivuston pitäisi tarjota eri sisältöä jos käyttöjärjestelmä muuttuu.
* Tulos : Jos sisältö muuttuu kun user agent data muuttuu, testi on hyväksytty

feature 5. Kohdennetetut toiminnot valitun kielen perusteella
_Testityökalu : Robot framework, Selenium2library_
* Tapaus : Käyttäjä on venäläinen, sivuston kieli ja tuotteiden hinta muuttuu.  
* Testaus : Kun kävijä tulee sivustolle, hän vaihtaa kielen. Robot framework tutkii löytyykö sivuilta Venäjän / Englannin kielisiä sanoja.
* Tulos : Testi on hyväksytty mikäli sivuston kieli muuttuu.

## Testausstrategia
Projektissa käytetään automatisoitua testausta, jolla varmistetaan tuotteen toimivuus. Testaukset on automatisoitu hyödyntäen jenkinsiä ja robot frameworkia. Regressiotestaus hoidetaan sprinttien yhteydessä, aina kunkin ominaisuuden tullessa valmiiksi.

## Testiaikataulu
Testit toteutetaan kehityksen yhteydessä. Kun jokin ominaisuus saadaan valmiiksi, lisätään uusi koodi githubiin josta se automaattisesti päivittyy testiympäristöön. Alla on listattu mitä ominaisuuksia on tarkoitus lisätä kullakin sprintillä:

| Sprint | Ominaisuus | testaus |
|----|----|----|
| sprint 0 | Ympäristön pystytys | Toteutunut |
| sprint 1 | High priority tarjonta | Toteutunut |
| sprint 1 | Kohdennetut mainokset | Toteutunut |
| sprint 1 | Rekisteröityminen | Toteutunut |
| Sprint 1 | Aputoiminto nopealle selaukselle | ei toteutunut |
| sprint 2 | Kielenvaihto | Toteutunut |
| Sprint 2 | Ostoskori | Toteutunut |
| Sprint 2 | Lokaatiopohjainen tarjonta | Toteutunut |
| Sprint 2 | User Agent pohjainen tarjonta | Toteutunut |
| Sprint 2 | Kielipohjainen tarjonta | Toteutunut |
| Sprint 2 | Rulemodule admin käyttäjälle | Toteutunut |

## Teknologiat

###Projektissa käytetyt teknologiat

* Cassandra tietokanta
* Drupal CMS
* Drupalin plugarit
* Amazon pilvipalvelin

###Testauksessa käytetyt teknologiat

* Jenkins koontipalvelin
* Robot framework
* Selenium2library
* Amazon pilvipalvelin
* JMeter
