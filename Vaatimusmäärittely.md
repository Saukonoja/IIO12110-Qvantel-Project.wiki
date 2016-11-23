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

# Johdatus

## Esittely
Asiakkaamme Qvantel Solutions Oy antoi meille tehtäväksi rakentaa verkkopohjainen sovellus, joka pystyy tutkimaan verkkosivulla vierailevan käyttäjän käyttäytymistä verkkosivulla. Sovellus pystyy analysoimalla käyttäjän syötteitä luomaan erilaisia tapahtumia. Tämä voi tarkoittaa esimerkiksi alennusten antamista tuotteesta jota käyttäjä on katsellut jo jonkin aikaa. Sovellukselle pitää myös olla tehty testausautomaatio, joka varmistaa että sovellus toimii oikein kaiken aikaa. Ryhmämme ajatus projektista oli että helpoin tapa lähestyä kyseistä tilakonetta ja sen toimintaa olisi tehdä verkkokauppa.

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
* Sovellus rakennetaan halvimmalle mahdolliselle pilvialustalle
* Käyttöjärjestelmänä kaikissa palvelimissa toimii Ubuntu 16.04
* Cassandra tietokantojen minimi muistivaatimuksena 4Gb
* 2 eri Cassandra kantaa kahdella eri palvelimella palvelunlaadun takaamiseksi
* Erillinen palvelin jossa pyörivät Drupal CMS , Robot Framework sekä Jenkins, 2/4Gb RAMIA


## Toiminnaliset vaatimukset
* Sivusto on saavutettavissa
* Sisäänkirjautuminen toimii
* Käyttäjä huomaa tilakoneen luomat tapahtumat
* käyttäjä pystyy käyttämään verkkokauppaa sujuvasti


## Ei toiminnalliset vaatimukset
* Sivuston tulee sisältää toimiva tilakone, joka laukaisee tapahtumia viitaten tietokannasta saatuihin käyttäjän tietoihin.
* Tietokannat pysyvät jatkuvasti päällä
* Palvelimien suorituskyky on vakaa
* Ohjelman toimivuus varmistetaan robot framework testausautomaatiolla, ja testit menevät läpi

## Lyhyt tuotekuvaus
* [Esivaatimusmäärittely](https://github.com/Saukonoja/IIO12110-Qvantel-Project/wiki/Esivaatimusm%C3%A4%C3%A4rittely)
* [User stories](https://github.com/Saukonoja/IIO12110-Qvantel-Project/wiki/user-stories)

## Tilaaja
**Qvantel Business Solutions Oy**

Heikki Paananen

## Aikataulu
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

# Sidosryhmät ja asiakkaat
Tuote ei varsinaisesti mene asiakaskäyttöön, vaan se toimii oppimateriaalina.
## Sidosryhmät
* Qvantel Business Solutions Oy
* Jyvaskylan Ammattikorkeakoulu

