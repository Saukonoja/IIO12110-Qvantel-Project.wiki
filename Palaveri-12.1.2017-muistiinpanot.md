-Toteutetaan minimaalinen webstore, jolla voidaan demota annetut esimerkit 1-4.

-Annettujen esimerkkien pohjalta kirjoitetaan valmiit featureja (arvoa) tuottavat user storyt ja jaetaan ne sprintteihin

-Esimerkki 4 (määriteltävä tarkemmin) front endissä tapahtuvaa säännöstelyä ennen varsinaista sääntökonetta (matala prioriteetti)

-Punainen lanka oppia ymmärtämään cassandran ja perinteisten relaatiotietokantojen ero teoriassa ja käytössä. Ei tarvitse migratoida drupalia pois mysql:stä tai siirtää valmista verkkokaupan pohjaa Cassandraan, kunhan Cassandraa käytetään esimerkkien demoamiseen drupalin päällä.

-Sääntökoneessa otettava huomioon lokaatio (paikkakunta, maakunta, maa), kieli, user agent, sivujen vierailut, sivuilla/tuotekategoriassa vietetty aika 

-segmentoidaan sääntökoneella näytettävät tuotteet. Säännöt tutkivat useampia käyttäjän ominaisuuksia kokonaisuutena ja kohdentavat niiden perusteella tuotteita.

-Sääntökoneen kielelle tai frameworkille ei preferenssiä, saa vapaasti valita, mutta referoidaan Qvantelin omaa frameworkkia ja sääntökonetta vertailun vuoksi. 

esim:

kieli: venäjä + lokaatio: siperia

näytettävät tuotteet:

-adidas pöksyt

-adidas verkkatakki

-kultakorut

-karvalakki

kieli: venäjä + lokaatio: krimin niemimaa

näytettävät tuotteet:

-karvalakki

-kuulosuojaimet

-luotiliivit

-ak47