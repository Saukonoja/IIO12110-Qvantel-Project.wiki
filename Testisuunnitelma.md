# Testisuunnitelma

### Tekijä
Mikko huuhka

### Materiaalinen luokittelu
Julkinen

### Dokumentin versio
0.1

## Esittely
Testattava tuote on verkkokauppa, jonka olennainen toimivuus tuotetaan sääntökoneen avulla. Sääntökone tuottaa materiaalia tiettyjen tapahtumien ollessa totta. Kaikki verkkokaupan sisältö tulee suoraan Cassandra tietokannasta. Verkkosivujen pohjalla toimii Drupal sisällönhallintajärjestelmä.

## Tavoitteet ja tehtävät

### Tavoitteet

Projektin tavoitteena on tuottaa toimiva ohjelmisto joka on myös testattu 3.3 mennessä. ohjelmistokehitys tapahtuu 3,5 sprintin aikana, joiden kesto on 2 viikkoa. Kunkin sprintin aikana testataan uusien ominaisuuksien toimivuus, ja ongelmista informoidaan kehittäjiä.

Projektin projektipäällikkönä toimii Aleksi Tommila, tuotekehittäjinä toimii Timo Saukonoja ja Janne Hakala, ja testauksesta vastaa Mikko Huuhka.

Työajan ulkopuolella oleva (16->) kommunikaatio ryhmän kesken hoidetaan Watsapin avulla, ja asiakkaan kanssa kommunikointi käyttäen Slack sovellusta.

Alkuperäinen suunnitelma oli käyttää atlassiania dokumentaationhallintaan, mutta koska se oli maksullinen, siirryimme käyttämään Githubin wikiä.

### Tehtävät

Ohjelmistolle tehdään automatisoitu regressiotestaus, joka testaa sovellusta automaattisesti kerran vuorokaudessa, jotta varmistutaan siitä että sovellus toimii oikein kaiken aikaa. Mikäli sovellus hajoaa tai ei mene testeistä läpi, lähettää se sähköpostia tiimille tilanteesta.

Testeistä tehdään raportointi, joka sisältää kunkin testikerran tiedot päivämäärästä, tuloksista ja tavoista. 


## Näkyvyysalue

### Yleisesti
tähän kerro kaikesta mitä testataan. ominaisuudet yms.

**feature 1. Kohdennetut tarjoukset**
_Testityökalu: Robot framework, Selenium2library_
* Tapaus : kun uusi käyttäjä tutkii samaa tuotekategoriaa sivustolla tarpeeksi, tarjoaa sääntökone hänelle tarjouksia.
* Testaus : Robot framework selaa sivustolla tietyn tuotekategorian tuotteita. jokainen tuotekategoria testataan toimivuuden takaamiseksi. Testataan triggeröikö sääntökone käyttäjälle tarjouksen.
* Tulos : hyväksytty jos sääntökone tarjoaa tarjouksen x määrä tuotekategorian tutkimisen jälkeen, hylätty jos sääntökone ei tarjoa tarjousta.

**feature 2. Kohdennetut tarjoukset**
_Testityökalu: Robot framework, selenium2library

feature 2. Uusi käyttäjä reikisteröityy ja selaa webstorea
feature 2. Aputoiminto etsivälle asiakkaalle
feature 3. Kohdennettu tuotteiden tarjonta lokaation mukaan
feature 4. Toimintojen kohdistaminen user agentin sisällön pohjalta
feature 5. Kohdennetetut toiminnot valitun kielen perusteella


### Testaustavat
Kerro tähän miten aiot minkäkin ominaisuuden testata, kerro myös miten aiot pitää tiimin ajantasalla virheiden suhteen yms.

## Testausstrategia
Projektissa käytetään automatisoitua testausta, jolla varmistetaan tuotteen toimivuus. Testaukset on automatisoitu hyödyntäen jenkinsiä ja robot frameworkia. Regressiotestaus hoidetaan sprinttien yhteydessä, aina kunkin ominaisuuden tullessa valmiiksi.

### Test cases

**High priority customer**
Tuotteessa pitäisi olla ominaisuus, jonka perusteella voidaan määrittää käyttäjästä high priority customer sivuston klikkauksien määrästä. Testataan ominaisuus niin, että robot framework selaa sivustoa niin kauan kunnes high priority customerin content tulee esiin. Pass jos content tulee esiin, fail jos ei.

### Automaatiotestaus
Automaatiotestaus 

### Regressiotestaus
Jokaisen sprintin yhteydessä, ominaisuuden tullessa valmiiksi testataan ohjelma bugien varalta. Varmistetaan että ominaisuus toimii oikein, ja että koko paketti pysyy kasassa vaikka tuotteeseen lisätään ominaisuuksia.

## Testiaikataulu
Testit suoritetaan jokaisen sprintin yhteydessä, aina ominaisuuden valmistuttua kehityksestä. Tavoitteena seurata seuraavaa aikataulua: 

| Sprint | Ominaisuus | tulos |
|----|----|----|
| sprint 1 | High priority customer | |
|sprint 1|||
||||
||||
||||
||||


