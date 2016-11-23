Tämä dokumentti on "elävä"-dokumentti, joka päivittyy jatkuvasti. Se on karkea vaatimusmäärittelydokumentin runko, jota voi käyttää projektien vaatimusmäärittelyn pohjana. Rakennetta saa ja pitää muokata! Tavoitteena on luoda dokumentti, joka yhdistää palvelumuotoilun ja ohjelmistosuunnittelun saumattomasti yhteen. Tekijä ei ota mitään vastuuta dokumentin sisällöstä.
## Dokumentin versio
0.15

## Materiaalinen luokittelu
julkinen

## Oikeudet
* Aleksi Tommila
* Mikko Huuhka
* Timo Saukonoja
* Janne Hakala

## Tilaaja
**Qvantel Business Solutions Oy**

Heikki Paananen

# Johdatus

## Esittely
Asiakkaamme Qvantel Business Solutions Oy antoi meille tehtäväksi rakentaa verkkopohjainen sovellus, joka pystyy tutkimaan verkkosivulla vierailevan käyttäjän käyttäytymistä verkkosivulla. Sovellus pystyy analysoimalla käyttäjän syötteitä luomaan erilaisia tapahtumia. Tämä voi tarkoittaa esimerkiksi alennusten antamista tuotteesta jota käyttäjä on katsellut jo jonkin aikaa. Sovellukselle pitää myös olla tehty testausautomaatio, joka varmistaa että sovellus toimii oikein kaiken aikaa. Ryhmämme ajatus projektista oli että helpoin tapa lähestyä kyseistä sääntökonetta ja sen toimintaa olisi tehdä verkkokauppa.

Projekti alkoi 5.10 jolloin ensimmäisen kerran tapasimme asiakkaan, ja tarkoitus aloittaa sovelluksen koodaaminen olisi kevätlukukauden alkaessa. Siihen asti projekti sisältää lähinnä dokumentaatioiden tekoa, sekä eri teknologioihin perehtymistä. Projektin pitäisi olla valmiina maaliskuun alussa. 



## Teknologiat
* Drupal Content management system
* Apache Cassandra database
* Ubuntu 16.04 Palvelin cassandra tietokannalle
* Ubuntu 16.04 Varmistuspalvelin toiselle tietokannalle
* Ubuntu 16.04 Palvelin johon tulee testausautomaatio, jenkins ja Drupal
* Jenkins Automation server
* Robot Framework

## Laitevaatimukset
* Sovellus rakennetaan asiakkaan hyväksymälle pilvialustalle
* Käyttöjärjestelmänä kaikissa palvelimissa toimii Ubuntu 16.04
* Cassandra tietokantojen minimi muistivaatimuksena 4Gb
* 2 eri Cassandra tietokantaa kahdella eri palvelimella palvelunlaadun takaamiseksi
* Erillinen palvelin jossa pyörivät Drupal CMS , Robot Framework sekä Jenkins, 2/4Gb RAMIA

## Saavutettavuus, Ylläpidettävyys ja Turvallisuus
Jotta voidaan varmistaa tietokannan toimivuus kaiken aikaa, pitää meillä olla data tallennettu useampaan paikkaan. Cassandra tietokanta toimii multi-node cluster periaattella, joka käytännössä tarkoittaa sitä että Sovelluksen data on tallennettu useammalle palvelimelle, jotka yhdessä valvovat että data on sama jokaisessa tietokannassa. Yhden tietokannan mennessä nurin, tallentaa toinen tietokanta datan itseensä, ja kaatuneen tietokannan tullessa takaisin toimintakuntoon, tallentaa se muuttuneen ja lisätyn datan toisesta tietokannasta omaansa.

Sivuston toimintaa valvoo robotframework, joka on automatisoitu testaamaan sivusto 2 kertaa päivässä. Sivuston ollessa alhaalla, tai virheen sattuessa, lähettää ohjelma meille sähköpostia. Tällöin voidaan reagoida mahdollisiin virhetilanteisiin mahdollisimman nopeasti.

## Kuormitus ja Operointi
Sovelluksen kuormitus on vähäistä. Vain silloin kuin sovellusta testataan robot frameworkilla tai kun sovellusta kehitetään ja kokeillaan uusia ominaisuuksia.


## Toiminnaliset vaatimukset
* Sivusto on saavutettavissa
* Sisäänkirjautuminen toimii
* Käyttäjä huomaa sääntökoneen luomat tapahtumat
* käyttäjä pystyy käyttämään verkkokauppaa sujuvasti


## Ei toiminnalliset vaatimukset
* Sivuston tulee sisältää toimiva sääntökone, joka laukaisee tapahtumia viitaten tietokannasta saatuihin käyttäjän tietoihin.
* Tietokannat pysyvät jatkuvasti päällä
* Palvelimien suorituskyky on vakaa
* Ohjelman toimivuus varmistetaan robot framework testausautomaatiolla, ja testit menevät läpi

## Esimerkkejä toiminnoista
* Käyttäjä katselee verkkokaupasta farkkuja. Sääntökone huomaa millaisia housuja käyttäjä on katsellut, ja antaa käyttäjälle ilmoituksen samantyylisistä housuista jotka ovat alennuksessa.
* Käyttäjä kirjautuu verkkokauppaan sisään, ja on maksanut palvelusta saadakseen premium-palvelua. Sääntökone tunnistaa käyttäjän, ja antaa kaikista tuotteista 10% alennuksen.
* Käyttäjä on kirjautunut palveluun, ja valinnut ammatikseen palomies. Sääntökone tunnistaa käyttäjän ammatin, ja tarjoaa tämän tuotekategorian tuotteita.


## Aikataulu
Ensi vuoden mahdollista tapaamisaikataulua on mahdoton sanoa vielä, koska meillä ei ole vielä tietoa miten kullakin ryhmän jäsenellä ensivuoden puolella on koulua.

| Tapaaminen | Aika |
|:----:|:----:|
| Esitapaaminen | 5.10.2016 Klo 14 |
| Tarkentava tapaaminen | 2.11.2016 Klo 15.30 |
| Tiimi tapaaminen | 9.11.2016 Klo 10.00 |
| Tiimi tapaaminen | 16.11.2016 Klo 10.00 |
| Tiimi tapaaminen | 23.11.2016 Klo 10.00 |
| Tarkistus tapaaminen Pasi Mannisen kanssa | 23.11.2016 Klo 14.30? |
| Tiimi tapaaminen | 30.11.2016  Klo 10.00 |
| Tiimi tapaaminen | 7.12.2016 Klo 10.00 |
| Tiimi tapaaminen | 14.12.2016 Klo 10.00 |
| Dokumentaatio ja suunnitelma valmis | 21.12.2016 |
| Sprint 0 - Toteutuksen alustus, virtuaalikoneet, ohjelmistot yms.. | 2.1.2017 - 8.1.2017 |
| Sprint 1 - Verkkokauppa pystyyn, cassandra ja dummy data, Robot framework | 9-11.1.2017 |
| Sprint 2 - Cassandra datankäsittely | 16.1.2017 -18.1.2017|
| Sprint 3 - RuleEngine early version | 23.1.2017 - 25.1.2017|
| Sprint 4 - Datan generoituminen verkkosivulle tietokannasta| 30.1.2017 - 1.2.2017 |
| Sprint 5 - Robot Framework ajastetut testaukset | 8.2.2017 - 10.2.2017|
| Sprint 6 - | 17.2.2017 - 19.2.2017|
| Sprint 7 - Lopullinen viimeistely | 26.2.2017 - 28.2.2017|
| Projekti valmis| 1.3.2017 |

# Sidosryhmät ja asiakkaat
Tuote ei varsinaisesti mene asiakaskäyttöön, vaan se toimii oppimateriaalina.
## Sidosryhmät
* Qvantel Business Solutions Oyn edustajat Heikki Paananen ja Sami Dadu
* Jyväskylän Ammattikorkeakoulun edustajat Marko Rintamäki ja Pasi Manninen

