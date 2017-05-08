
## 1 Johdanto

Tämä dokumentti on osana Jyväskylän ammattikorkeakoulun IIO12110-ohjelmistoprojektikurssia. Tämä dokumentti kuvaa projektin taustat, tavoitteet, tehtävät, resurssit ja organisaation.


## 1.1 Tausta ja lähtökohdat

Projekti kuuluu Jyväskylän Ammattikorkeakoulun IT-instituutin opintojakson IIO12110 toteutukseen. Projektin aihe oli valittavissa useiden eri toimeksiantajien tarjoamista vaihtoehdoista. Projekti toteutetaan Qvantel Business Solutions Oy:n toimeksiantona.


## 1.2 Tavoitteet ja tehtävät

Projektin tavoitteena on toteuttaa CMS pohjainen web-sivu, joka käyttää sisällön tuottamiseen sääntökonetta ja NoSQL-tietokantaan kerättävää dataa käyttäjän kiinnostuksenkohteista. Tavoitteena on myös automatisoida sivun testaus Robot Frameworkin avulla. Tavoitteena on myös testata tämänkaltaisen konseptin ymmärrettävyyttä insinööriopiskelijoilla.


## 1.3 Rajaus ja liittymät

CMS palveluksi rajataan Drupal, NoSQL kannaksi Cassandra. Testausyökaluksi rajataan Robot framework. Mahdollisesti käytetään myös Jenkins palvelua. Palvelu on oltava julkaistavissa pilveen.

## 1.4 Oikeudet

Kaikki oikeudet projektiin ja sen tuotoksiin kuuluvat Qvantel Business Solutions Oy:lle. 
Jyväskylän ammattikorkakoulu ja projektiryhmän jäsenet voivat käyttää Qvantel Business Solutions Oy:n rajaamaa materiaalia referenssinään.


## 1.5 Termit ja määritelmät
Projektiryhmä myöhemmin Ryhmä. Qvantel Business Solutions Oy myöhemmin Toimeksiantaja. Jyväskylän Ammattikorkeakoulun IT-instituutti Myöhemmin IT.

# 2. Projektiorganisaatio

## 2.1 Organisaation esittely

Projektiryhmä koostuu neljästä kolmannen vuoden opiskelijasta, jotka suorittavat IIO12110-opintojaksoa. Ryhmän jäsenet ovat Janne Hakala, Mikko Huuhka, Timo Saukonoja, Aleksi Tommila.     

## 2.2 Vastuut ja päätöksentekoprosessi

- Janne Hakala vastaa Drupalilla tehdyn sivuston ulkoasusta ja sisällön tuottamisesta 
Cassandra-kannasta ulospäin suuntautuvan rajapinnan avulla.

- Mikko Huuhka vastaa Drupal-järjestelmän käyttöönotosta ja avustaa rajapintojen tekemisessä Drupalin päässä.

- Timo Saukonoja vastaa Cassandra-kannan pystytyksestä ja käyttöönotosta ja sivuston dataa keräävän rajapinnan tekemisestä Cassandran päässä.

- Aleksi Tommila vastaa projektin johtamiseen liittyvistä toimista, kuten yhteydenpidosta johtoryhmään ja tehtävien jaosta. Aleksi vastaa myös testauksesta Robot frameworkin avulla.

Päätöksenteko suoritetaan demokraattisesti äänestämällä. Äänten ollessa tasan Aleksi Tommilan ääni ratkaisee.

# 3. Projektin ajalliset tavoitteet	

## 3.1 Osittaminen ja vaiheistus
Projekti ositetaan kolmeksi isommaksi etapiksi(milestone) joihin jokaiseen kuluu x määrä sprinttejä.

 - **Etappi 0**

Tarvittavat dokumentit valmiina. Drupal ja sillä tehty verkkokauppa pystyssä. Cassandra pystyssä ja sille on suunniteltu tarvittavat taulut. Robot framework pystyssä ja muutamia tarvittavia testejä valmiina.

- **Etappi 1**

Drupal sivusto pystyy tuottamaan dataa Cassandra kantaan. Drupal sivusto generoi mainoksia kannasta tulevan datan perusteella. Robot Framework testaa mainosten näkyvyyttä yms. muuta tarpeellista.

- **Etappi 2**

Drupal sivusto tuottaa käyttäjäkohtaista dataa Cassandra kantaan. Sivustolle tuotetaan käyttäjäkohtaisia mainoksia sääntökoneen avulla. Sivusto testataan täysin Robot Frameworkilla.

# 4. Laadunvarmistus

Toimeksiantajan edustaja seuraa Ryhmän edistymistä erikseen sovittavien tapaamisten avulla. Tapaamisten aikana ohjataan, neuvotaan ja annetaan palautetta tarpeen mukaan.

## 4.1 Väli- ja lopputulosten hyväksymismenettely

Toimeksiantaja hyväksyy väli- ja lopputulokset erikseen sovittavien tapaamisten aikana.

## 4.2 Muutosten hallinta

Projektin tavoitteisiin tai toteutukseen liittyvistä muutoksista sovitaan erikseen sovittavien tapaamisten aikana.

## 4.3 Dokumentointi

Ryhmä vastaa teknisestä dokumentoinnista oman vastuualueensa osalta. 

## 4.4 Riskien hallinta

[Riskienhallintasuunnitelma](Riskienhallintasuunnitelma)

## 4.5 Katselmointikäytäntö

Johtoryhmä katselmoi haluamansa dokumentit ja tulokset erikseen sovittavien tapaamisten aikana.

## 4.6 Projektisuunnitelmaa täydentävät suunnitelmat

Projektiin kuuluvat täydentävät suunitelmat:

[Viestintäsuunnitelma](Viestintäsuunnitelma)

[Riskienhallintasuunnitelma](Riskienhallintasuunnitelma)

Testaussuunnitelma

Julkaisusuunnitelma


##4.7 Suunnitelmien tarkistus- ja päivitysajankohdat 

Kaikki suunnitelmat tarkistetaan ja tarvittaessa päivitetään 9.1.2017 ja uudestaan 1.2.2017

## 4.8 Projektin keskeyttämiskriteerit

Projekti keskeytetään mikäli 3/4 Ryhmän jäsenistä ovat kykenemättömiä jatkamaan projektin toteutusta.
Prjoektin keskeyttämisestä tulee **AINA** keskustella johtoryhmän kanssa.

# 5. Tiedonvälitys ja projektin etenemisen seuranta (viestintäsuunnitelma)

[Viestintäsuunnitelma](Viestintäsuunnitelma)

Toimeksiantaja seuraa projektin etenemistä erikseen sovittavien tapaamisten avulla.

# 6. Projektin päättyminen

Projekti päättyy 17.3.2017 mennessä. 

## 6.1 Lopputuotteen luovutus, käyttöönotto

Projektin päättyessä Ryhmä luovuttaa kaiken projektiin liittyvän materiaalin Toimeksiantajalle, Toimeksiantajan näin halutessa.

## 6.2 Projektin tuottaman aineiston taltiointi, arkistointi ja säilytysaika

Projektin aineisto taltioidaan Githubiin ja mahdollisuuksien mukaan Atlassianin Confluence palveluun. Aineistoa ei erikseen arkistoida ja se säilyy niin kauan kun Github on olemassa.

## 6.3 Projektin virallinen päättäminen

Projekti päättyy virallisesti maaliskuun 2017 loppuun mennessä.

## 6.4 Lopetustilaisuus

Lopetustilaisuudesta sovitaan erikseen.

## 6.5 Projektin loppuraportti

Ryhmä tuottaa projektista loppuraportin maaliskuun 2017 loppuun mennessä.
