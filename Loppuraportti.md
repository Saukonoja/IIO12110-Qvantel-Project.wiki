# 1.	JOHDANTO	

Toteutettiin Qvantelin toimeksiannosta heidän määrämillään teknologioilla ja ominaisuuksilla verkkokauppa. Osapuolina toimivat Qvantel toimeksiantajana, JAMK-sidosryhmänä ja projektiryhmä toteuttajana. Tämän dokumentin tarkoitus on kuvata lyhyesti projektin tarkoitus, sen tulokset ja raportoida toteutuksen aikaiset ongelmat, onnistumiset ja oppimiset.

Qvantelin perspektiivistä valitut teknologiat ja toimeksianto ohjaavat projektiryhmää kohti osaamista niistä teknologioista ja palveluista, mitä Qvantel itse tuottaa ohjelmistoyrityksenä asiakkailleen. Tällöin projekti toimii eräänlaisena rekrytointikokeena tai tilaisuutena. Tämä tarkoittaa myös sitä, että projektista valmistuva järjestelmä ei mene käyttöön. Paremminkin projektin tuloksena syntyy rekrytointiin kelpaavia osaajia. 

# 2.	TEHTÄVÄ, TAVOITE, TULOKSET

## 2.1.	Yhteenveto projektin toteumasta

Toteutettavan verkkokaupan tuli pyöriä Drupal-sisällönhallintajärjestelmän päällä. Sisällön ja käyttäjädatan säilömiseen oli käytettävä Cassandra -tietokantaa. Palvelu oli oltava ajastetusti regressiotestattava Robot Frameworkia ja Jenkinsiä käyttäen. Viimeisenä komponenttina verkkokaupan palveluita ja tuotteita tuli kohdentaa käyttäjille sääntökonetta käyttäen. Projektia itseään tuli hallinnoida Atlassianin Jira -palvelua käyttäen.

Suunnitteluvaiheessa rajattiin käytettävät teknologiat, tuotteet ja palvelut, mutta ei tehty kooditason suunnitelmia, eikä kaavioita. Suunnitteluun kulunut aika käytettiin teknologioihin ja palveluihin tutustumiseen. Suunnitellut tuotteet (Drupal, Robot, Jenkins, Cassandra, AWS) olivat kaikki käytössä koko toteutusvaiheen. Pois käytöstä jäi geolocator-palvelu, jolla aiottiin saada selville käyttäjän sijainti laitteen IP-osoitteen perusteella. Tilalle tuli helppokäyttöisempi freegeoip-palvelu. 

Toteutunut järjestelmä, on Drupal -CMS:n päällä pyörivä projektiryhmän itse ohjelmoima drupal -moduuli, joka todentaa verkkokaupan perustoiminnallisuudet. Drupal käyttää omiin rakenteisiinsa ja toimintoihinsa sen pakettiin kuuluvaa MySql-tietokantaa. Itse tuote- ja käyttäjädata tallentuvat toimeksiantajan haluamaan Cassandra-tietokantaan. Käyttäjästä kerätyn datan ja käyttäjän tekemien valintojen perusteella verkkokauppa kohdentaa käyttäjälle erilaisia tuotteita erilaisissa järjestyksissä, sekä kohdentaa erilaisia mainoksia riippuen sijainnista ja käytettävästä laitteesta. Koko kokonaisuutta regressiotestataan ajastetusti Robotframeworkin ja Jenkinsin avulla. 

## 2.2.	 Projektin onnistuminen (suunnitelma vs. toteutuma)

Projekti toteutettiin scrumban-metodiikkaa käyttäen. Projekti jaettiin sprintteihin 0-3, pituudeltaan kaksi viikkoa. Toimeksiantajan haluamien featurejen perusteella kirjoitettiin user storyt, jotka projektiryhmä kirjoitti auki tehtäviksi taskeiksi backlogiin. User storyt sommiteltiin sprintteihin toimeksiantajan toivoman prioriteetin mukaisesti. 

Taskit jaettiin tehtäviksi osaamisen ja valitun aihealueen mukaan. Vastuualueet jaettiin oman mielenkiinnon mukaisesti. Janne otti vastuulleen Drupalin rakenteen ja sitä kautta verkkokaupan ulkoasun toteutuksen. Timolla oli mielenkiintoa Cassandra -tietokantaan, joten hän hoiti projektin läpi kaikki tietokantaa koskevat funktiot, taulurakenteet sekä datansyötön. Mikkoa kiehtoi testaus, joten hän hoiti projektin läpi testausympäristön pystytyksen, testien kirjoittamisen, niiden ajamisen ja testiraportoinnin. Aleksi hoiti projektileaderin roolissa projektirakenteen ylläpidon Jirassa, eli kirjoitti user storyt ja hallinnoi taskeja ja sprinttien toteutumista, tämän lisäksi hänen vastuullaan oli tilakoneen toteutus.

Sprintti 0 oli luonnollisesti varattu ympäristön pystytykseen kokonaisuudessaan. Tämä sisälsi AWS:ltä koneiden vuokraamisen, käytimme 3 kpl ubuntu 16.04 koneita. Pystytimme Cassandra -tietokannan, Drupal CMSn, Robot Frameworkin, Jenkinsin, lisäsimme oman Drupal -moduulimme ja yhdistimme siihen itse luonnostellun sääntökoneemme.  Tämän lisäksi projektin hallintaa varten toimeksiantajan tahdon mukaisesti käytimme Jiraa, johon projektirakenteen pystytys ja hallinnan opettelu tapahtui sprintissä 0. User storyjen ja taskien hallinta jatkui luonnollisesti kaikissa sprinteissä.

Sprintissä 1 luonnosteltiin ensimmäiset featuret, verkkokaupan selausominaisuudet, tuoteryhmät ja tuotteiden näyttäminen Cassandra -kannasta ja ensimmäiset kohdennetut mainokset. Sääntökone aloitettiin high-priority asiakkaiden määrittelyllä. 

Sprintissä 2 toteutettiin kielenvaihto venäjään niin drupalille kuin tuotteille, lisättiin ostoskori, tuotteiden lisääminen ja poistaminen UI:sta, sääntökoneen sääntöjen enablointi ja disablointi UI:sta. Toteutimme myös mainoksien kohdentamisen käyttöjärjestelmän ja lokaation perusteella, yhdistelmäsegmentoinnin sääntökoneelle ja tuotteiden esittelyjärjestyksen muutokset sääntökoneen perusteella. 

Sprintti 3 oli pituudeltaan vain puolikas, eli viikon mittainen. Sinä aikana esiteltiin toimeksiantajalle feature-valmis toteutus ja sovittiin toteutettava dokumentaatio. Viikko käytettiin bugikorjauksiin ja teknisen - ja loppudokumentaation kirjoittamiseen. 

Kaikki sprintit toteutuivat aikataulussa. Yksi user-story ei toteutunut ja toimeksiantajaa konsultoimalla, sen prioriteetti tiputettiin "jos on aikaa" -tyyppiseksi. User story jäi lopulta aikataulun ulkopuolelle ja jäi toteuttamatta (tästä lisää ongelmissa). 

Ulkopuolisia resursseja, joita projektiryhmä hyödynsi toteutuksessa, oli Qvantelin rahoitus AWS:n virtuaalikoneisiin, sekä Jira palveluun Atlassianilta. Tämän lisäksi Qvantel tarjosi henkilöstökonsultaatiota eri osa-alueilta. Joka sprintin päätteeksi pidetyissä palavereissa oli aina läsnä itse toimeksiantajan roolissa toimiva Heikki Paananen, Senior Test Manager, mutta osassa palavereissa olivat antamassa palautetta myös Sami Dadu, Business Transformation Strategist ja Ilkka Ruotanen, Product Manager. Paikalla kävi myös Qvantelin testitiimistä testaaja Jani Joensuu neuvomassa Robot Frameworkin käytössä.     

# 3.	ONGELMAT JA NIIDEN RATKAISUT

##3.1.	Ongelmat suunnittelussa

Ongelmia suunnitteluvaiheessa oli lähinnä vain hetkellisesti. Hetkellinen ongelma oli epävarmuus siitä, että kuka maksaa toimeksiantajan haluamien maksullisten palveluiden käytön. Ongelma kuitenkin ratkesi sillä, että Qvantelin puolelta suostuttiin rahoittamaan projektin kustannukset. 

Myös eri ohjelmien versioiden yhteensopivuus tuotti hetkellisesti ongelmia. Esimerkiksi Drupalin moduuleissa rajapinnat Cassandra -tietokantaan olivat vanhentuneita ja valmiin sääntökonemoduulin käyttö olisi edellyttänyt Drupalin vanhempien versioiden käyttöä. Ongelmat ratkaistiin kuitenkin tekemällä oma Cassandra -rajapinta sekä sääntökone ja hylättiin valmiit ratkaisut.

##3.2.	Ongelmat toteutuksessa

Toteutuksen aikana ongelmaksi muodostui lähinnä eräs tietty toimeksiantajan toivoma feature, jonka tuli seurata webstoren käyttäjän selausnopeutta sivulta sivulle Webstoren sisällä. Piti siis mitata sivulla vierailun kesto ja nopeiden sivunvaihtojen määrä, jolloin tietyn määrän jälkeen nopeita sivun vaihtoja käyttäjälle laukaistaisiin aputoiminto. Tästä onnistuttiin tekemään toimiva prototyyppi JAMKin Labranetin Student -palvelimelle, mutta sen implementointi Drupaliin aiheutti ensin päänvaivaa. Lopulta, kun se saatiin ajamaan Drupalin päällä, kävi ilmi, ettei kyseinen lähestymistapa toimi Drupalin kanssa sen rakenteesta johtuen. Ratkaisu ei siis toiminut luotettavasti. Toimeksiantajaa konsultoitiin ja kyseinen user story tiputettiin prioriteetissa "jos on aikaa" -tasolle. Lopulta ko. user story jäi aikataulun ulkopuolelle ja vaihtoehtoinen ratkaisu jäi toteuttamatta.

Toinen mainittava ongelma oli testausympäristössä testien ajamisen toteuttaminen. Ongelmaa ratkottiin pitkään omin voimin ja myös JAMKin henkilöstön avulla. Ongelma ratkesi lopulta ympäristön uudelleenasennuksella palvelimen root-käyttäjälle, ongelman ydin oli ilmeisesti käyttöoikeuksissa. 

##3.3.	Muut ongelmat tai toteutuneet riskit ja niiden käsittely

Riskianalyysissä määritellyistä riskeistä toteutui ainoastaan yksi, eli projektitiimin jäsenen sairastuminen. Se ei kuitenkaan lopulta aiheuttanut viivästymistä tai edes resurssien uudelleen ohjaamista. Sairastunut henkilö suoriutui tehtävistänsä sairastumisesta huolimatta hyvin.

# 4.	YHTEENVETO
## 4.1.	Keskeiset opit

###Janne Hakala:

Oppimiani asioita olivat erityisesti Drupal sekä PHP osaamisen syventäminen, koska käytännössä koko projektin ajan tein pelkästään asioita, jotka tapahtuvat Drupalin kautta ja tulevat näkyviin loppukäyttäjälle selaimeen. 
Mielestäni saavutin hyvin asettamani tavoitteet tälle kurssille. Vaikeimpia haasteita ja kauhua herättäviä asioita olivat Drupalin haltuun ottaminen ja sen hallitseminen, koska käytännössä Drupal oli yksinomaan minun vastuullani ja minun tuli osata käyttää sitä kaikista parhaiten, jotta kaikki halutut ominaisuudet saadaan toteutettua.
 
Vielä ennen vuoden vaihdetta yritin oppia Drupalista asioita YouTube –videoiden avulla, mutta ne olivat niin yleispäteviä, että ainut oikea vaihtoehto oli alkaa opiskella Drupalin virallista dokumentaatiota siitä, miten tietyt toiminnot tulee tehdä Drupaliin. Niin kuin jokaisessa uudessa asiassa on omat niksinsä, niin myös Drupalissa on poikkeuksena se, että Drupalin omia ratkaisuja on valtavat määrät. Enkä tarkoita, että ne olisivat huonosti alun perin tehtyjä, vaan sitä että niiden sisäistäminen oli erittäin haastavaa, koska minulla ei ollut ennalta mistään vastaavasta kokemusta.

Kuten sanonta kuuluu: ”tekemällä oppii”, niin se päti myös tässä projektissa. Ei näitä asioita voi oppia muuta kuin itse naputtelemalla ja tekemällä virheitä tarpeeksi monta kertaa. Oma kehityskulkuni tämän koulun aikana on ollut koko ajan noususuhdanteinen ja näkisin, että tämä projekti oli valtavana ponnahduslautana suoraan työelämään, koska juuri samojen asioiden kanssa painitaan oikeissakin töissä. 

Projektin myötä käsitykseni projektityöskentelystä on parantunut ja osaan paremmin tehdä töitä ryhmän mukana sekä ottaa huomioon muiden heikkoudet sekä vahvuudet. Uskon olevani hyvä tiimipelaaja ja edistän positiivisesti ryhmän toimintaa. Autan ryhmääni halutun lopputuloksen saavuttamiseen sekä omalla työpanoksellani että olemalla aktiivisesti mukana ja heittelemällä omia parannusehdotuksia ja ideoita ilmoille.

Mielestäni projektityöskentely omalta kohdaltani onnistui parhaiten olemalla läsnä. Kokeilimme muutamia kertoja etäpäiviä, mutta näkisin että työteho kärsi tästä liikaa. Olemalla samassa tilassa toteuttamassa projektia on muut ryhmän jäsenet lähellä ja heiltä voi nopeasti pyytää apua tai kysyä, miten tämä ominaisuus haluttiin toteuttaa?

Kaiken kaikkiaan mielestäni projekti onnistui aluksi suunnitellulla tavalla ja mitään suuria riskejä ei missään vaiheessa projektia ilmaantunut. Kaikki projektiryhmän jäsenet hoitivat omat vastuualueensa kunnialla loppuun saakka ja uskon voivani sanoa kaikkien osapuolten puolesta, että lopputulos on halutunlainen.

###Mikko Huuhka:

Toimin projektissa testaajana. Minun testikokemukseni perustui projektin alkaessa lähinnä siihen mitä olin oppinut projekktitestauskurssilla, mutta syy valintaan oli yksinkertaisesti se että itseäni kiinnostaa tietoturva, ja tässä positiossa olisin luultavasti kaikkein lähinnä sitä samaa ajattelumallia kuin tietoturvahommissa. Asiakkaan pyynnöstä toteutin projektiin regressiotestauksen, jolla testattiin lisättyjen ominaisuuksien toiminta. Mietin kyllä että olisi mukavaa toteuttaa jos jonkinmoista testiä projektiin, mutta tiesin että aikaa ei olisi tarpeeksi. Olisin varsinkin halunnut toteuttaa projektiin myös tietoturvatestejä, mutta koska varsinainen testauspaino oli regressiotestauksessa, ja asiakas ei sellaista erikseen vaatinut, jäi se toteuttamatta.

Toimin pääosin Robot frameworkin parissa, jota pyöritettiin jenkins palvelimella. Apunani WebUI testauksessa oli Selenium2Library ja FakerLibrary. Asiakas pyysi meitä toteuttamaan ajastetun testauksen joka toteutettiin hyödyntämällä jenkinsin jobien ajastusta. Mietimme myös että olisimme liittäneet Jiran Jenkinsiin jolloin olisimme suoraan voineet tehdä issueita kun testit failaavat.

Tämä oli minulle ensimmäinen varsinainen projektikurssi, jossa hyödynnettiin ns. projektityökaluja, kuten JIRA. Mielestäni JIRA on erittäin tehokas työkalu projektin aikataulutukseen ja hallintaan. Aleksi vastasi JIRAN hallinnoinnista, joka mielestäni hoiti asian mallikkaasti. 

Pääosin työskentelimme koulun projektitilassa, mutta pidimme myös etäpäiviä joissa tuli huomattua kommunikoinnin helppous kun työskentelimme samassa tilassa. Kommunikointi ja tarvittavat muokkaukset toimivat huomattavasti nopeammin kun olimme samassa tilassa työskentelemässä kuin se että pidimme etäpäiviä ja kommunikoimme esimerkiksi slackin tai watsappin avulla. Huomasin myös miten tärkeää on kunnollinen testaus. Opin myös sen miksi erillinen testiympäristö on tärkeää. Yritimme aluksi toteuttaa testausta "varsinaiseen tuotteeseen", mikä aiheutti melkoisia ongelmia. Eteen tuli ongelmia sen takia koska koodi muuttui kokoajan, ja tuli huomattua että testatessa testit rupesivat failaamaan koska koodi oli muuttunut. Ei voinut olla varma milloin minä olin tehnyt virheen testiscriptiä kirjoittaessa ja milloin syy oli se että koodi oli muuttunut.

Mielestäni haastavaa projektissa oli se, että tietyn ominaisuuden kehitys ja testaus on vaikeaa mahduttaa samalle sprintille. Koska ominaisuuden koodaaminen voi viedä suuren osan sprintin ajasta, voi testausaika jäädä hyvin pienelleen. Robot framework tuotti myös ongelmia. Joskus sen käyttäytyminen oli outoa, koska tietyt testit eivät jostain syystä menneet läpi kuin 80% kerroista, mikä ihmetytti minua. Syy luultavammin testikohteessa.

Asiakas myös toimi mielestäni hienosti, ja tarjosi meille mahdollisimman paljon apua. Yhteyshenkilö Qvantelilta oli Heikki Paananen. Palaverien yhteydessä yleensä Heikki kysyi usein että tarvitaanko Qvantelin osaamista jossain tietyssä asiassa, Ja sieltä kävikin usein palavereissa muita henkilöitä katsomassa mitä olimme tehneet, ja he avustivat ja antoivat neuvoja miten toteuttaa asioita. Itseäni henkilökohtaisesti tuli Qvantelilta auttamaan testaushommissa Jani Joensuu, Joka oli toiminut Robot Frameworkin parissa. Hän kertoi minulle muutamia hyödyllisiä vinkkejä miten joitain asioita kannattaa tehdä.


###Timo Saukonoja:

Vastasin projektin aikana tietokannasta, sen suunnittelusta, toteutuksesta ja Cassandran ja Php:n välisestä rajapinnasta. Kokemusta Apache Cassandran käytöstä minulla oli ennen projektia n. 50 tuntia joten alkuun pääseminen sen kanssa ei tuottanut hankaluuksia. 

Cassandran rajapintojen toteutukseen löytyy valmiita kirjastoja usealla eri kielellä ja yleensä niiden käyttö on helppoa, joten minulle tuli suurena yllätyksenä kun saatavilla olevien Php kirjastojen käyttöönotto osoittautui todella hankalaksi. Tämä ongelma oli myös kriittinen siinä mielessä, että Cassandra lukeutui toimeksiantajan vaatimiin teknologioihin. Ongelman ydin oli käyttämämme Datastax Php-Driver kirjaston asennus sillä se tarvitsi useita eri ajureita toimiakseen ja ohjeet olivat hyvin vajaavaiset. Sain kuitenkin rajapinnan toimimaan ja vieläpä Drupalissa asti ja tästä opittiin, että saatavilla olevat ohjeet eivät aina ole step by step ja josksu tietoa joutuu hankkimaan syvemmältä ja useammilta (jopa kahdeksalta) eri sivulta jotta päästään haluttuun lopputulokseen.

Tämä kappale on hieman tekninen, mutta kuvastaa erittäin hyvin mitä uutta oppia tuli tietokannoista. Projektin aikana opiskelin paljon eri saatavilla olleista lähteistä Cassandran tietokannan mallentamisesta, taulujen luomisesta ja siitä miten se tehdään oikein ja mahdollistaen tehokkaan lukemisen ja kirjoituksen kantaan. Tavallisesta SQL kantaa mallinnettaessa puhutaan normalisoinnista eli relaatioita ja avainpareja käyttäen pyritään minimoimaan saman datan tallentaminen useaan kertaan eri paikkoihin ja näin säästämään kovalevytilaa. Suurissa tietokannoissa tämä tarkoittaa monimutkaisia kyselyjä, jotka syövät laskentatehoa. Cassandrassa tämä ajattelu käännetään melkein täysin päälaelleen ja puhutaan denormalisoinnista. Tämä tarkoittaa, että sama data saa esiintyä niin monessa eri taulussa kuin on tarpeen tehokkaan kyselyn luomiseksi. Tämä malli vie huomattavasti SQL:ää enemmän kovalevytilaa, mutta säästää huomattavasti laskentatehoa.

Projektin aikana taulujen rakenne muuttui muutamaan otteeseen kun sivuston sisältö tarkentui ja esimerkiksi segmentointi muuttui, mutta tämä ei sinällään hidastanut tai hankaloittanut taulujen luonti on nopeaa ja kyselyyn laitetaan vain hieman tekstiä lisää. Yksi suurimpia haasteita taulujen suhteen oli perus CRUD rakenteen luominen verkkokaupalle. Cassandra mahdollistaa kyllä rivien päivittämisen, mutta ei rivien sisältämien avainkenttien päivittämistä. Silti tehokkaiden kyselyjen luomiseksi avainkenttinä täytyy käyttää jotain tunnistettavaa meidän tapauksessamme esimerkiksi tuotteissa avaimina kategoria ja tuotteen nimi. CRUD ratkaistiin siis siten, että mikäli avainkenttien tietoja täytyi päivittää koko rivi poistettiin ja tilalle luotiin uusi uusilla tiedoilla.

Hyväksi havaittuja toimintapoja olivat ainakin tiimityöskentely samassa tilassa ja sopiminen funktioiden ja muuttujien nimeämiskäytänteistä. Projektin aikana kokeilimme muutamia etäpäiviä, joista osa jäi tehottomammiksi, mutta muistan ainakin yhden etäpäivän jonka aikana projekti kulki hyvin eteenpäin ja kommunikaatio sujui aika miellyttävästi Slackilla. Mahdollisesti harjoittelemalla ja koordinoimalla etäpäivät paremmin, tehokkuus olisi voinut lähennellä samassa tilassa työskentelyä.

Opintojakso oli mielestäni järjestetty hyvin koulun puolesta. Opettajia oli riittävästi ja tukea sai tarvittaessa. Ainoana parannettavana asiana tulee mieleen tilojen venkslaaminen vuoden vaihteessa, mutta tiedän koulun tämän hetkisen tilan asian suhteen johon nähden tilatkin oli hoidettu mainiosti.

Toimeksiantaja toimi hienosti. Tehtävänanto oli selkeä, jättäen vapautta suunnitteluun. Ohjaus oli johdonmukaista, palaute selkeää ja yrityksen edustajat vaikuttivat aidosti kiinnostuneilta tuotoksestamme.

Kaikinpuolin mukava ja onnistunut projekti. Tällaisia vaan mahdollisimman paljon tuleville opiskelijoille.

###Aleksi Tommila:

Vastuullani oli  sääntökone, projektipäällikköys, projektinhallinta jiraa käyttäen, sekä lopulta epäonnistunut nopean selauksen seuranta ja aputoiminnon laukaisu. '

Sääntökone ei osottautunut lopulta monimutkaiseksi systeemiksi, joten kooditasolla en oppinut sen puolesta uutta. Sääntökoneen tarkoituksen puolesta sen sijaan opin konseptin segmentoinnista ja kuluttajaprofiloinnista. Luin aiheesta teoriaa ja otin kopin Qvantelin edustajien selityksestä miten verkkokaupassa tehdään kohdennusta segmentoinnilla. Koin aiheen erittäin mielenkiintoiseksi ja oli hauska päästä toteuttamaan sitä vaikkei verkkokaupan niukka laajuus ja käyttäjädatan vähyys sallinutkaan monimutkaista segmentointia.  

Nopean selauksen user-storyn taskeja toteuttaessani jouduin paneutumaan ajaxin, javascriptin, php:n ja html:n yhteistoimintaan, jossa opin koodin puolesta uutta. Sain user storyn toteutettua prototyyppinä labranetin student palvelimella, mutta prototyyppi ei lopulta soveltunut käytettäväksi drupalin kanssa. User story epäonnistui ja ko. feature jäi toteuttamatta mutta epäonnistumisenakin opin kuitenkin koodista ja miten scrum-tyyppisessä toteuttamismallissa tulisi reagoida tämänlaisiin ongelmiin.

Kaikista eniten opin projektipäällikön roolissa projektin rakenteen ylläpitämisestä ja toteuttamismetodeista. Paneuduin Agilen teoriaan, etenkin scrumiin, kanbaniin ja scrumbaniin. Projektin ohella tehtiin yritysvierailuja, jossa pääsin kyselemään heidän toteutusmalleistaan esim Firstbeatilta ja Tiedolta. Sain myös erinomaista näkemystä Qvantelin tavasta toteuttaa ohjelmistoprojekteja. Syystä, että he toteuttavat projektinsa myös scrumbanilla, he halusivat meidän toteuttavan tämän projektin myös sitä käyttäen. Jiran projektirakenne oli siis 4 kahden viikon sprinttiä kanbanin backlogia ja user-storyjä käyttäen. Sain arvokasta kokemusta userstoryjen kirjoittamisesta toimeksiantajan kuvailemien haluttujen featurejen pohjalta ja jälleen user-storyjen purkamisesta teknisiksi taskeiksi. Taskit tuli taas pisteyttää, johon yhdessä palaverissa käytettiinkin planning pokeria, joka olikin erinoimaista kokemusta työmäärien arvioinnista. Taskien kuvaaminen, mitoittaminen ja delegointi oli mielenkiintoista ja kaiken kaikkiaan koko tästä kokemuksesta heräsi mielenkiinto pyrkiä uralla kohti product ownerin, scrum masterin, product managerin tai projektipäällikön rooleja.

Omasta mielestäni projektista opitut best practices ovat kaikien paikallaolo ja etätyön välttäminen jos mahdollista. Kommunikointi on nopeaa, vaivatonta ja viiveetöntä kaikkien ollessa samassa tilassa. Motivaatio työskentelyyn on omalta kohdaltani parempi ryhmän parissa työskennellessä. 

Testausta kannattaa olla paljon ja se kannattaa olla regressiivistä. Testauksen pohjalta huomattiin paljon bugeja, joita ei normikäytössä olisi mitä todennäköisimmin huomattu. Testiympäristö kannattaa olla myös erillinen tuotantoympäristöstä. Teimme testausta myös suoraan tuotantopalvelimelle, joka aiheutti paikoin melkoista kaaosta kehityksessä. 

Asiakkaan kanssa kannattaa pitää sprintin päätteeksi aina palaveri valmiiksi tulleen sprintin tuloksista ja alkavan sprintin tavoitteista. Sprintteihin kannattaa mitoittaa 1-2 user storya kertaa tiimin kehittäjien määrä. User storyjen pisteytys tulisi olla samaa kokoluokkaa ja isoja storyja kannattaa pilkkoa pienempiin. Asiakkaaseen kannattaa olla myös auki jokin kanava. Itse käytimme slackiä, joka tuntui toimivan hyvin. Kannattaa käyttää sitä, mikä on asiakkaalle itselleen kätevin.

## 4.2.	Itsearviointi

### 4.2.1.	Ryhmätyö

Ryhmätyössä otettiin vastuiden jakamisessa huomioon kaikkien omat mielenkiinnon kohteet. Vastuiden jako sujui käytännössä hyvin helposti, kaikilla oli eri kiinnostuksen kohteet joihin projektin eri osa-alueet jakautuivat tasaisesti. Projektin alussa tehty jako tuntui luontevalta koko projektin ajan, eikä siihen ollut tarvetta puuttua projektin kuluessa.

Koska kohdistimme projektin eri osa-alueet henkilöiden osaamisen ja kiinnostuksen mukaan, työt hoituivat hyvällä pöhinällä ja kiinnostuksella. Tästä syystä koemme, että erilaisuutta hyödynnettiin erinomaisesti.

#### Ongelmanratkaisu

Ongelmat viestinnässä vältettiin tekemällä yhdeksänkymmentäprosenttisesti töitä samassa tilassa ja kontaktoimalla toimeksiantajaa isommista ongelmista. Toimeksiantajan kanssa pidettiin palaveri jokaisen sprintin päätteksi, jossa katselmoitiin viimeisen sprintin aikana tehdyt tuotokset ja suunniteltiin seuraavan sprintin tavoitteet. Loput kymmenen prosenttia kommunikaatiosta tehtiin Slack ja WhatsApp palveluita käyttäen. Kommunikaatio oli projektin läpi ongelmatonta ja toimivaa.

Teknisiä ongelmia ratkaistiin ryhmänä ja paikoin myös käyttämällä JAMKista löytyvää ulkoista osaamista. Ryhmä onnistui kuitenkin käytännössä omin voimin ratkaisemaan kaikki koodiongelmat. Yhtä user storyä lukuunottamatta kaikki featuret tuli toteutettua omatoimisesti. Toimeksiantaja määritteli poisjääneen featuren minimaaliseksi prioriteetiksi, eikä kokenut sen olevan projektin mittakaavassa ongelma.

Kaikenkaikkiaan ongelmanratkaisu ryhmän kesken oli suoraviivaista ja tehokasta. Kaikki ongelmat saatiin ratkaistua tavalla tai toisella ja 95-prosenttisesti ryhmän sisällä. Lopputulos miellyttää sekä projektiryhmää että toimeksiantajaa. 

Ryhmän ongelmanratkaisukyvyn arvioisimme erinomaiseksi.

#### Työnjako ja tehtävien hallinta

Työt jaettiin vastuualuiden mukaisesti. Timolle Cassandra -kanta ja sitä koskevat funktiot. Jannelle Drupalin niksit ja UI:n toteutus. Mikolle testausympäristön pystytys, testien kirjoittaminen ja ajaminen ja Aleksille projektin rakenne (Jira) ja sääntökoneen toteutus. Tehtäviä hallinnoitiin Jiraan listattujen user storyjen ja taskien avulla. 

Työnjako tehtiin projektin alussa, eikä siihen tarvinnut puuttua projektin kulun aikana. Kaikki projektiryhmäläiset kantoivat vastuunsa omista osa-alueistaan erinomaisesti. Tämän lisäksi työmäärät jakautuivat melko tasaisesti koko ryhmälle. Kaikenkaikkiaan projektin koko oli sopiva nelihenkiselle ryhmälle. Kertaalleen koimme, että meillä on sprintissä tilaa, joten pyysimme toimeksiantajalta lisää tehtävää. 

Osa-alueiden sisällä työt toteutettiin Jiraan kirjattujen user storyistä johdettujen taskien avulla. User storyt kirjoitettiin toimeksiantajan haluamien featureiden pohjalta, joista sitten pilkottiin eri taskit. Taskit assignattiin sen mukaan kenen osa-alueelle ne kuuluivat. Taskejä hallinnoitiin Scrumban-periaatteella, eli taski oli aina joko Backlogissa odottamassa, In-Progress, In-Testing tai Done statuksella.

Ryhmä arvioi kokonaisuudessaan työnjaon ja tehtävienhallinnan projektin kuluessa erinomaiseksi.  

#### Ryhmän oma työ 

Ryhmä toteutti omana työnään Drupalin ja Cassandra-kannan välisen rajapinnan, Drupalin päälle oman webstoremoduulin PHP:llä sekä sääntökoneen, omat tuotanto- ja testiympäristöt AWS:n virtuaalikoneille ja omat testitapaukset & skriptit. 

Kokonaisuudessaan projektissa tehty työ vaati ekstensiivistä PHP, Cassandra -query, ja RobotFramework testaussyntaksin osaamista. Ympäristöjen pystyttäminen ja käyttäminen vaati hyvää tuntemusta Linux -järjestelmistä ja toiminnasta. Paikoin vaadittiin myös JavaScript ja Ajax osaamista. Aivan uutena asiana mukaan tuli Jira, joka ei vaatinut teknistä osaamista, mutta vaati orientaatiota ja teoriaa projektinkulun seurannasta ja Agile -toteutusmalleista, etenkin Scrumbanista.

Kaiken kaikkiaan yhtä lukuunottamatta kaikki toimeksiantajan haluamat featuret tuli toteutettua aikataulun mukaisesti käyttäen toimeksiantajan haluamaa Scrumban mallia ja siihen tehtyä suunnitelmaa, arvioisimme ryhmän suoriutumisen erinomaiseksi. 

#### Tukiryhmätoiminta

Valmiiden palveluiden käyttöä ja Qvantelin henkilöstöltä tullutta ohjausta ja palautetta lukuunottamatta projektiin ei tullut tuki- tai sidosryhmistä muuta kuin virheenkorjausapua testiympäristön asennuksen kanssa. 

#### Resurssien hyödyntäminen

Projektiryhmän resursseina olivat Qvantelin rahoitus palveluiden käyttöön sekä heidän henkilöstöosaamisensa. Käytettävissä oli myös tottakai JAMKin henkilöstöosaaminen. Projektiryhmän jäsenet olivat itsessään resursseja. Esimerkiksi Timolla oli aikaisempaa osaamista Cassandra -tietokannasta ja koko ryhmälle oli PHP tuttu. Testausympäristöjä ja testitapauksia oli pystytetty juuri ennen projektin alkua eri opintojaksoilla, joten siitäkin oli kokemusta koko ryhmällä. 

Arvio: projektiryhmä hyödynsi erinomaisesti omaa osaamistaan, Qvantelin tarjoamia rahallisia - ja henkilöstöresursseja sekä JAMKin henkilöstöresursseja.  

#### Ohjaus ja sen käyttö

Ohjaajina toimivat JAMKin puolesta Pasi Manninen, Marko "narsu" Rintamäki, Paavo Nelimarkka ja Jouni Huotari. Narsu ja Jouni toimivat enablereina projektiryhmälle, eli kyselivät ongelmista ja esteistä ja tarjosivat apua sikäli, kun sitä tarvittaisiin. Pasi toimi kellomiehenä vahtimalla projektiryhmän tuntimääriä ja piiskaamalla tiimiä ruotuun. Paavo kutsuttiin avuksi testiympäristöjen pystytyksessä. 

Qvantelin puolelta toimeksiantajana ja projektiryhmän toimintaa ohjaavana kontaktina toimi Heikki Paananen. Osassa palavereissa oli läsnä myös Qvantelin henkilöstöstä Sami Dadu ja Ilkka Ruotanen antamassa palautetta ja ohjausta.

Muualta ohjausta ei projektiryhmä hyödyntänyt, lähinnä koska sitä ei tarvittu. Ryhmä toimi autonomisesti toimeksiantajan ohjeistuksella. Koska myöskään isompia ongelmia ei tullut toimeksiannon tai itse projektiryhmäläisten kesken, niin ohjaukseen ei tarvinnut tukeutua. 

Arvio: Ohjausta saatiin jatkuvasti Heikiltä ja siihen reagoitiin välittömästi. JAMKin puolelta sitä haettiin, kun sitä tarvittiin, mutta sen tarve oli lopulta vähäinen. 

#### Ryhmäprosessi

Ryhmä koostui neljästä henkilöstä, joista 2 ja 2 tunsivat toisensa. Toiset olivat ohjelmistotekniikan S1 - ja toiset S2 -ryhmästä. Alussa emme tunteneet sisarryhmäläisiämme, mutta se ei vaikeuttanut projektin aloittamista. Kommunikaatio toimi vaikkemme vielä tunteneet. Hyvin nopeasti projektin suunnitteluvaiheessa tulimme toisellemme tutuiksi ja vuoden alussa teimme töitä jo hyvin ryhmänä. Ryhmä ei tunnista mitään varsinaista klikki tai me-vaihetta, mutta toisilleen oudoista tuli hyvin nopeasti tehokas tiimi, joka pystyi avoimesti ja interaktiivisesti dialogiin toteutuksesta, suunnasta ja ongelmista.

Arvio: Kuin vettä vain!  

#### Kriisit ja niistä selviäminen 

Ryhmä ei törmännyt kriiseihin. Paikoin oli sairaudesta johtuvia poissaoloja, mutta ei mitään mikä olisi estänyt sprinttien toteutumisen ajallansa.

Arvio: Hyvä.

#### Oman työn kriittinen kehittäminen	

Työn kriittistä kehittämistä tapahtui ehkä eniten kooditasolla. Ryhmänä katselmoimme paikoin toisten ryhmäläisten koodia tai ratkaisimme koodiongelmia yhdessä. Tässä tapahtui koodiosaamisen kehitystä projektiryhmäläisen antaman palautteen / kritiikin perusteella. Missään nimessä kaikkea koodia ei katselmoitu kaikkien muiden projektiryhmäläisten toimesta tai edes kenenkään toisen projektiryhmäläisen toimesta. 

Ryhmä kokee kuitenkin, että projektiryhmän antama palaute ja kritiikki omasta toiminnasta ja työstä on kehittänyt jokaisen osaamista eteenpäin projektin kulun aikana.

Arvio: Hyvä.


### 4.2.2.	Suunnitelmallisuus (projektityöskentely) 

#### Suunnitelmat

Projektin suunnitteluvaiheessa syyslukukautena 2016 lähinnä palaveroitiin toimeksiantajan kanssa ja yritettiin ymmärtää toteutettavan järjestelmän kokonaiskuvaa. Mitä sen tulee tehdä, millä tekniikoilla, millä palveluilla, kuka maksaa, mitä vaihtoehtoja on, miten palvelut toimivat keskenänsä, mitä saadaan valmiiksi, mitä pitää tehdä itse jne. Tehtiin budjetointia ja selvitettiin yhteensopivia versioita tarvituista palveluista. 

Asiat, joita ei suunniteltu olivat kooditason arkkitehtuuri ja luokkakaaviot. Asiantuntijuus toimeksiantajan haluamista palveluista oli aivan liian heikkoa suunnitteluvaiheessa, että olisimme voineet suunnitella koodia. Emme edes osanneet siinä vaiheessa vielä hahmottaa millaista koodia, millä kielellä ja mitä pitäisi koodata. Nämä olivat kaikki asioita, jotka tulivat selväksi vasta ympäristön pystytyksen jälkeen, kun voitiin tökkiä sen toiminnallisuutta käytännössä.

Arvio: Hyvä.

#### Mitä tehty?

Tehtiin projektisuunnitelma, riskienhallintasuunnitelma, testaussuunnitelma, ajanseurantadokumentti (myöhemmin vaihdettu Toggl -palveluun), alustava vaatimusmäärittely, varsinainen vaatimusmäärittely, esisopimus ja varsinainen sopimus. 

Projektin rakenne suunniteltiin sprinteittäin Jiraan Scrumbania hyödyntäen. Sinne kirjoitettiin user storyt ja ne purettiin auki taskeiksi. Taskit assignattiin tiimin jäsenille sen mukaan kenen toimialueelle ne kuuluivat parhaiten. 

Arvio: Erinomainen.

#### Mitä käytetty/valvottu

Projektin arjessa valvottiin ja muokattiin lähinnä vain ajanseurantaa ja Jiran scrumbania. User storyjä tuli lisää, taskeja siirreltiin, assignattiin, merkattiin tehdyksi, siirreltiin sprintistä toiseen, sprinttejä completattiin, kirjattiin ja suoritettiin hyväksyntätestejä. Jira oli siis päivittäin käytössä.

Arvio: Erinomainen.
 
#### Mitä päivitetty ja miksi?

Riskienhallintasuunnitelma päivitettiin kertaalleen. Ajanseurantaa on päivitetty jatkuvasti Toggl -palvelussa. Jiraa päivitettiin lähes päivittäin, koska projektin hallinta toteutettiin Scrumbanina ja taskien elämänkaarta tuli päivittää päivittäin.

Arvio: Jiran osalta erinomainen, muutoin riittävä. 

#### Miten hyvin tehty?

Subjektiivinen käsite miten hyvin dokumentaatio on tehty. Kaikki tarvitut dokumentit on toteutettu ja ainakin toimeksiantaja on ollut tyytyväinen, eikä ohjaajiltakaan ole tullut huonoa palautetta laadusta tai laajuudesta. 

Arvio: ohjaajien ja toimeksiantajan palautteen perusteella hyvä.

#### Resurssien hallinta

Projektille tehtiin suunnitteluvaiheessa repositorio Githubiin, jossa on sittemmin ylläpidetty backuppeja tärkeistä filuista. Kaikki dokumentaatio tehtiin myös kyseisen repositorion Wikiin. 

Itse tuotanto suunniteltiin ja sijoitettiin AWS:n virtuaalipalvelimille. Qvantel suoritti koneiden maksun.  

Qvantelin ja JAMKin henkilöstöresursseihin oltiin yhteydessä Slackin kautta ja projektiryhmän kesken WhatsAppilla. 

Arvio: erinomainen.

#### Valvonta

Suunnittelussa ei otettu kantaa ohjaajien osallistumiseen ja valvontaan projektin kulun aikana. Ohjaajat toimivat omatoimisesti omien aikataulujensa mukaan. Paanasen kanssa sovimme, että joka sprintin päätteeksi pidettäisiin palaveri, missä katselmoitaisiin kuluneen sprintin saavutukset ja tulevan sprintin tavoitteet.

Arvio: erinomainen.

#### Toteutuminen

Suunnitelmat ovat kaikki toteutettu käytännössä yksi yhteen. Kaikki toimeksiantajan haluamat teknologiat ja palvelut olivat käytössä ja tehty ympäristö on alkuspeksien mukainen. 

Arvio: erinomainen.

#### Projektiprosessin dokumentointi

Muistiot palavereista ovat tiedostoina tallessa ja osin Slackissa, mutta niitä ei ole huolellisesti arkistoitu esim. Githubiin. Muu projektinkulku mm. tehdyt taskit, user storyt ja sprintit ovat kaikki nähtävissä Jirasta. 

Arvio: Jiran osalta erinomainen, muun prosessin dokumentaatio mm. muistiot välttävä.

#### Projektiprosessin hallinta

Suunniteltiin käytettävän Jiraa ja toteutuksessa käytettiin Jiraa. Koko Scrumbanin sprinttirakenne, user storyt, taskit ja hyväksyntätestit löytyvät sieltä.

Arvio: erinomainen. 

### 4.2.3.	Vuorovaikutus

#### Yhteydenpito sidosryhmiin

Sidosryhmät olivat Qvantel ja JAMK. Yhteydenpito sidosryhmiin tehtiin Slackin kautta ja säännöllisien palavereiden avulla. Palavereita pidettiin joka sprintti Paanasen kanssa ja JAMKin kanssa ohjaajat käväisivät projektitiloissa kyselemässä kuulumisia, minkä lisäksi satunnaisesti toteutettiin projektipäälliköiden palaveri. 

Arvio: vuorovaikutuksessa ei missään vaiheessa mitään ongelmia. Arvio erinomainen.

#### Tiedonhankinta (toimeksiantajalta tiedon saaminen)

Palavereissa käytiin läpi käytännössä kaikki suurempi tiedonvälitys. 

#### Haastattelut ja niiden valmistelu

Ei toteutettu mitään varsinaisia haastatteluita. Palaverit olivat avointa dialogia, mistä kirjoitettiin ylös vain muistiinpanot. 

#### Tiedottaminen

Tiedottaminen tehtiin Slackin kautta kaikille sidosryhmille. Ei ongelmia.

#### Erityiskohderyhmät

Ei erityiskohderyhmiä.

#### Muut kohteet ja mediat

Ei muita kohteita eikä medioita.

#### Johtoryhmätyöskentely

Projektiryhmä ei tunnusta tai hyödyntänyt mitään varsinaista johtoryhmää. Kaikki valmistautuminen, tavoitteihin pyrkimys ja läpivienti suunniteltiin ja tehtiin tasaväkisenä keskusteluna projektiryhmän ja toimeksiantajan kesken.

#### Tehtävän kehittäminen ja rajaukset

Projektiin tehtiin minimaalisia rajauksia alkuperäisestä toimeksiannosta teknologioiden toimintaperiaatteen selvittyä ympäristön pystytyksen jälkeen. Todettiin ettei Drupalin sisäistä tietokantaa voida kääntää Cassandra -kantaan rakentamatta koko Drupalia kokonaan uudestaan.

#### Miten tehty?

Palaverissa keskustellen.

#### Kenen esityksestä ja millä tiedoilla?

Projektiryhmän esityksestä ja perehtymällä Drupalin toimintaan. 

#### Tukiryhmätoiminta

Slackin kautta ja palavereissa. Nelimarkka ja Qvantelin testaaja olivat avustamassa spesifien ongelmien kanssa.

#### "Fiilis”

Fiilis ollut korkealla etenkin kevätlukukauden alusta asti, kun päästiin tekemään dokumentaation sijasta oikeita töitä. Kaikilla oli omat vastuut ja roolit ja Jirasta oli helppo ja mukava seurata tavoitteiden toteutumista aikataulussa. Toimeksiantajalta saatiin jatkuvasti hyvää palautetta, kiitosta ja lisää tehtävää. Kaiken kaikkiaan projekti toteutettiin erinomaisessa hengessä ja projektiryhmä toimi kuin hyvin öljytty kone. 

#### Toisten työkiireiden huomioiminen yhteydenpidossa

Menoista ja aikatauluista ilmoitettiin normaalisti Slackin tai WhatsAppin avulla palavereissa tai muutoin vain paikalla ollessa. Menot ja kiireet eivät aiheuttaneet ylimääräistä suunnitelmallisuutta, koska niitä ei oikeastaan ollut. 

#### Yhteydenpitovälineiden käyttö

Slack ja WhatsApp, muutoin palaverit.


### 4.2.4.	Asenne

#### Tehtävään

Projektiryhmä lähti innokkaalla asenteella hommaan mukaan. Jo ensimmäisessä palaverissa tuli ilmi, että kyse on perehdytyksestä Qvantelin toimintaan ja projektin tarkoitus on toimia kohti projektiryhmäläisten rekrytointia Qvantelille. Tämä oli erinomainen motivaation lähde, joka ei hiipunut matkan varrella.
 
#### Oppimiseen 

Asenne oppimista kohti on käytännössä täysin sama asia kuin asenne kohti tehtävää, sillä tehtävän toteuttaminen tottakai edellytti teknologioiden ja palveluiden opiskelua. Ihan samalla lämmöllä tehtiin suunnittelut ja opiskelut kuin itse toteutus.

#### Ongelmiin

Ongelmia ei oikeastaan esiintynyt.

#### Ote projektista sen eri vaiheissa

Paras pöhinä oli kevätlukukauden alussa, kun päästiin pystyttämään ympäristöjä. Suunnitteluvaiheessa fiilis oli korkealla toki, mutta suunnitteluun ja opiskeluun saatiin poltettua paljon vähemmän tunteja kuin itse toteutukseen. 

#### Palautehakuisuus

Palautetta haettiin ja saatiin, joka sprintin päätteeksi pidetyissä palavereissa toimeksiantajan kanssa. Palaute piti moraalia korkealla, koska se oli poikkeuksetta rakentavaa ja positiivista. 

### 4.2.5.	Tulos

#### Mitkä ovat projektin tulokset? 

Projektin tuloksena on Drupalin päällä pyörivä, Cassandra -tietokantaan asiakas - ja tuotetietoja tallentava, tilakoneella sisältöä ohjaava, Robot Frameworkilla ja Jenkinsillä automaatiotestattava verkkokauppa. 

#### Kuinka hyviä tuotokset ovat?

Toimeksiantajan palautteen perusteella erinomaisia!

#### Onko projektilla ”aineettomia” tuloksia?

Neljä kappaletta valmistuvia opiskelijoita, joilla on käsitys Qvantelin projektinhallinnasta ja toimialasta, jotka ovat sitä myötä erinomaisia kandidaatteja rekrytoinnille Qvantelin kehitystiimiin. 

#### Tulosten arvo organisaatiolle ja muille tahoille

Toimeksiantajan inputin perusteella, tarkoitus oli valmentaa projektiryhmää kohti rekrytointia ja se on saavutettu. Näkisimme, että projektiryhmä on onnistuneesti tuottanut arvoa Qvantelille ja varmasti hyvällä tuotoksellaan myös JAMKille. 

#### Jatkotoimenpiteet

Rekrytoituminen Qvantelille.

## 4.3.	Arvosanaehdotukset

Tiimin konsensus on, että koska kaikki kantoivat vastuunsa omista osa-alueistaan sekä tunneistaan ja, koska lopullinen tuotos on juuri se mitä suunniteltiin ja, mitä toimeksiantaja toivoi, niin ryhmän jokainen jäsen on ansainnut arvosanan 5. Projektia ei olisi paljon paremmin voinut toteuttaa.

