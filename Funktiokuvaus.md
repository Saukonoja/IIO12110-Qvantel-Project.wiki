#Moduulit

##Kuvataan tarkemmin funktioiden toiminnallisuus.

##cassie.module


     function cassie_init(){}
Tässä funktiossa alustetaan käyttäjälle keksi ja tallennetaan tiedot käyttäjästä tietokantaan. Alustetaan myös sääntökone alkuarvoilla.  

     function cassie_menu(){}
Tässä funktiossa alustetaan tarvittavat sivut ja niiden polut sekä funktiot mitä kyseiset sivut käyttävät.

     function cassie_block_info(){}
Alustetaan mainoksille ja kielipainikkeille tarvittavat blokit sivustolle.

     function cassie_block_view($delta = ''){}
Kuvataan miltä blokit tulevat näyttämään, $delta -parametri määrittää Switch -casen avulla mikä blokki on kyseessä. 

     function select_language(){}
Toiminnallisuus kielen vaihtamiselle, kun lippua on painettu. Vaihdetaan myös Drupalin oletuskieli halutuksi.

     function get_cookie(){}
Tämä funktio palauttaa "location" -keksin arvon arrayna.

     function sortByPriceAsc($a, $b){}
Tämä funktio järjestää tuotteet hinnan mukaan nousevaan järjestykseen.

     function sortByPriceDesc($a, $b){}
Tämä funktio järjestää tuotteet hinnan mukaan laskevaan järjestykseen.

     function sortByCountry(){}
Tämä funktio järjestää tuotteet maantieteelliseen sijaintiisi perustuen.

     function sort_by_prio_and_location($array, $props){}
Tämä funktio järjestää tuotteet maantieteelliseen sijaintiin sekä tuotteen arvokkuusluokkaan perustuen.

     function get_products(){}
Tämä funktio palauttaa tuotteet tuotesivulle.

     function sortItems(){}
Järjestetään tuotteet, joko halvimmasta kalleimpaan tai kalleimmasta halvimpaan. 

     function getStringBetween(){}
Palauttaa User Agentista käyttöjärjestelmän kahden merkin välistä.

     function check_user_agent(){}
Tarkistaa mikä käyttöjärjestelmä käyttäjällä on laitteessaan. 

     function change_title($value_fi, $value_ru){}
Vaihtaa sivun otsikon kielen kääntämistä varten. Ottaa vastaan suomenkielisen nimen sekä venäjänkielisen nimen.

     function set_text($value_fi, $value_ru){}
Asettaa merkkijonon johonkin kohtaan tietyllä kielellä samoin kuin ylempi funktio.

     function phones_page(){}
Palauttaa kaikki puhelimet käyttäjän nähtäville.

     function pants_page(){}
Palauttaa kaikki housut käyttäjän nähtäville.

     function jackets_page(){}
Palauttaa kaikki takit käyttäjän nähtäville.

     function get_product_details(){}
Tämä funktio näyttää valitun tuotteen tarkemmat tiedot uudella sivulla, josta tuote voidaan myös lisätä ostoskoriin.

     function check_uuid(){}
Tarkistaa onko uuid jo asetettu Session -muuttujaan, jos ei niin luodaan uusi.

     function add_to_cart(){}
Tämä funktio lisää tuotteen ostoskoriin.

     function phones_details(){}
Funktio palauttaa puhelin -tuotteen tarkemmat tiedot.

     function pants_details(){}
Funktio palauttaa housut -tuotteen tarkemmat tiedot.

     function jackets_details(){}
Funktio palauttaa takki -tuotteen tarkemmat tiedot.

     function updateCounter(){}
Päivittää sivuilla vierailujen määrää tietokannassa.

     function admin_page(){}
Luodaan järjestelmän valvojan sivulle linkit muokkaussivuille. 

     function change_rules_page($form, &$form_state){}
Lomake, jossa voidaan vaihtaa sääntökoneen sääntöjä päälle tai pois.

     function change_rules_page_submit($form, &form_state(){}
Lomakkeen lähettämisfunktio sääntöjen tallentamiseen.

     function add_product_page($form, &$form_state){}
Lomake, jossa voidaan lisätä uusi tuote verkkokauppaan.

     function add_product_page_submit($form, &$form_state){}
Lomakkeen lähettämisfunktio uuden tuotteen tallentamiseen.

     function select_category(){}
Funktio, jossa valitaan pudotusvalikosta haluttu kategoria, josta muokataan tuotetta tai poistetaan tuote.

     function update_product_page(){}
Tällä sivulla valitaan haluttu tuote, jota tullaan muokkaamaan.

     function update_product(){}
Siirtää muokkaussivulle klikkaamalla haluttua tuotetta.

     function update_product_details_page($form, &$form_state){}
Lomake tuotteen muokkaamista varten.

     function update_product_details_page_submit($form, &$form_state(){}
Lomakkeen lähettämisfunktio päivitetyn tuotteen tallentamiseen.

     function delete_product_page(){}
Tällä sivulla valitaan haluttu tuote poistettavaksi klikkaamalla haluttua tuotetta.

     function delete_product(){}
Poistaa valitun tuotteen tietokannasta.

##cassieregister.module

     function cassieregister_menu(){}
Alustaa cassieregister moduulin tarvitsemat linkit.

     function cassieregister_block_info(){}
Alustetaan blokki jossa näytetään kuka on kirjautunut sisään.

     function cassieregister_block_view($delta = ''){}
Kuvataan mitä blokin sisällä on.
 
 
     function log_out(){}
Funktio uloskirjautumiseen.
 
     function cassieregister_login_page($form, &$form_state){}
Kirjautumislomake verkkokauppaan.

     function cassieregister_login_page_submit($form, &$form_state){}
Kirjautumislomakkeen validointi, onko tiedot oikein.

     function cassieregister_registration_page($form, &$form_state){}
Rekisteröintilomake verkkokaupaan. 

     function cassieregister_registration_page_submit($form, &$form_state){}
Rekisteröintilomakkeen validointi, onko tiedot oikein.

     function change_labels(){}
Vaihdetaan kielen perusteella lomakkeiden ohjekenttien nimet suomeksi ja venäjäksi.


##shoppingcart.module

     function shoppingcart_menu(){}
Alustetaan ostoskorin tarvitsemat sivut.

     function shoppingcart_block_info(){}
Alustetaan ostoskoriblokki.

     function shoppingcart_block_view($delta = ''){}
Kuvataan miltä ostoskori tulee näyttämään ja lisätään siihen indexi, joka kasvaa sen mukaan montako tuotetta korissa on.

     function bought_products(){}
Funktio, joka palauttaa käyttäjän ostamat tuotteet, määrät ja kustannukset.

     function cart_page(){}
Funktio, joka palauttaa tällä hetkellä ostoskorissa olevat tuotteet, määrät ja hinnat.

     function delete_product_from_cart(){}
Funktio, joka poistaa valitun tuotteen ostoskorista.

     function checkout(){}
Funktio, jolla suoritetaan tuotteiden osto verkkokaupassa.

# Luokat

## Cassie.class.php

     public function connect()

Funktiossa määritetään Cassandra noden ip-osoite ja keyspacen nimi. Yhdistetään määritetyillä arvoilla Cassandraan.

     public function updateCounter($address)

Funktio päivittää laskuria joka laskeee eri sivujen käyntimääräät. Parametrina otetaan päivitettävän sivun osoite.

     public function getProducts($page_id)

Funktio palauttaa kaikki tuotteiden päivittämiseen tarvittavat tiedot yhdestä kategoriasta. Parametrina kategorian id.

     public function getProductsRu($page_id, $prio)

Funktio palauttaa oliotaulukon tietyn kategorian kaikista tuotteista venäjän kielisellä descriptionilla. Parametrina kategorian ja selaavan käyttäjä priority arvo (tuotteita näytetään vähemmän priority arvon ollessa eri).

     public function getProductsFi($page_id, $prio)

Funktio palauttaa oliotaulukon tietyn kategorian kaikista tuotteista suomen kielisellä descriptionilla. Parametrina kategorian ja selaavan käyttäjä priority arvo (tuotteita näytetään vähemmän priority arvon ollessa eri).

     public function getCategories()

Funktio palauttaa kaikki eri kategoriat. Käytetään dropdownlisteissä, jotka kysyvät kategoria valintaa.

	 public function insertUsersSegment($uuid, $language, $ip_address, $time_zone, $country, $region, $city, $os)

Funktio asettaa uuden rekisteröitymättömän käyttäjän tiedot tietokantaan. Parametrina id:nä käytettävä uuid, user_agentista ja geoip-apista saatavat tiedot.

     public function getProductInfo($category_id, $product_id)

Funktio palauttaa tietyn tuotteen kaikki loppukäyttäjälle esitettävät tiedot. Parametrina kategoria ja tuotteen nimi.

     public function promoteUser($uuid)

Funktio asettaa rekistreöitymättömän käyttäjän priority arvon false = true.

     public function updateVisits($uuid, $page_id)

Funktio päivittää rekisteröitymättömän käyttäjän vierailuja tietyllä sivulla. Parametrina id ja vieraillun sivun nimi.

     public function selectVisits($uuid)

Funktio palauttaa tietyn rekisteröitymättömän käyttäjän vierailujen määrän. Parametrina id.

     public function selectAd($ad_id)

Funktio palautaa linkin mainoskuvalle. Parametrina mainoksen id.

     public function checkForPromotion($uuid)

Funktio palauttaa summan käyttäjän kaikista vierailuista. Parametrina käyttäjän id.

     public function selectUserPriority($uuid)

Funktio palauttaa käytäjän priority arvon. Parametrina käyttäjän id.

     public function updateLanguage($uuid, $language)

Funktio päivittää rekisteröitymättömän käyttäjän kielitiedon. Parametreina id ja kieli.

     public function registerUser($username, $password, $firstname, $lastname, $email, $age)

Funktio lisää uuden rekisteröityvän käyttäjän tiedot tietokantaan.

     public function insertRegisteredInfo($username, $language, $ip_address, $time_zone, $country, $region, $city)

Funktio päivittää käyttäjän tietoja tietokantaan.

     public function updateRegisteredPriority($username, $high_priority)

Funktio päivittää rekisteröityneen käyttäjän priority arvon tietokantaan.

     public function testRegister($username, $password)

Funktio on tavallista rekisteröitymistä kevymepi käytetään debuggauksessa.

     public function testLogin($username, $password)

Funktio on kevennetty versio käyttäjänimen ja salasanan tarkistuksesta kirjautuessa. Hashaukset puuttuvat. Käytetään debuggauksessa.

     public function cartProduct($uuid, $product_id, $price, $image_link)

Funktio lisää tuotteen reskisteröitymättömän käyttäjän ostoskoriin. Parametreina tiedot tuotteesta.

     public function getCartProducts($uuid)

Funktio palauttaa rekisteröitymättömän käyttäjän ostoskorin sisällön. Parametrinä käyttäjän id.

     public function cartRegisteredProduct($username, $product_id, $price, $image_link)

Funktio lisää tuotteen rekisteröityneen käyttäjän ostoskoriin. Parametreina tiedot tuotteesta.

     public function getRegisteredCartProducts($username)

Funktio palauttaa rekisteröitymättömän käyttäjän ostoskorin sisällön. Parametrinä käyttäjän username.

     public function updateCheckout($uuid, $product_id, $amount, $price, $image_link)

Funktio lisää reskisteröitymättömän ostoskorin sisällön ostettujen tuotteiden tauluun ja tyhjentää ostoskoritaulun.

     public function updateRegisteredCheckout($username, $product_id, $amount, $price, $image_link)

Funktio lisää rekisteröityneen ostoskorin sisällön ostettujen tuotteiden tauluun ja tyhjentää ostoskoritaulun.

     public function removeProduct($uuid, $product_id)

Funktio poistaa tuotteen rekisteröitymättömän käyttäjän ostoskorista.

     public function removeRegisteredProduct($username, $product_id)

Funktio poistaa tuotteen rekisteröityneen käyttäjän käyttäjän ostoskorista.

     public function deleteCheckout($uuid, $product_id)

Funktio tyhjentää rekisteröitymättömän käyttäjän ostoskorin.

     public function deleteRegisteredCheckout($username, $product_id)

Funktio tyhjentää rekisteröityneen käyttäjän ostoskorin.

     public function addProduct($category_id, $product_id, $price, $amount, $description_fi, $description_ru, $image_link, $prio, $country_segment)

Funktio lisää uuden tuotteen tietokantaan.

     public function deleteProduct($category_id, $product_id)

Funktio poistaa tuotteen tietokannasta.

     public function updateProduct($category_id1, $product_id1, $category_id, $product_id, $price, $amount, $description_fi, $description_ru, $image_link, $prio, $country)

Funktio 'päivittää' tuotetta. Todellisuudessa se poistaa vanhan rivin ja luo uuden rivin uusilla tiedoilla.

     public function enableRule($rule_name)

Funktio asettaa sääntökoneen säännön voimaan.

     public function disableRule($rule_name)

Funktio kumoaa sääntökoneen säädön voimassaolon.

     public function getSettings()

Funktio palauttaa sääntökoneen sääntöjen tilan.

     public function getRule($rule_name)

Funktio palauttaa yksittäisen säännön tilan.

     public function getUserCountry($uuid)

Funktio palauttaa rekisteröitymättömän käyttäjän kotimaan.

     public function getUserAgent($uuid)

Funktio palauttaa rekisteröitymättömän käyttäjän user agentin sisällön.

     public function getAmount($uuid)

Funktio palauttaa rekisteröitymättömän käyttäjän ostoskorissa olevien tuotteiden määrän.

     public function getRegisteredAmount($username)

Funktio palauttaa rekisteröityneen käyttäjän ostoskorissa olevien tuotteiden määrän.

     public function checkIfUserExists($username)

Funktio palauttaa annetun parametrin mukaisten käyttäjänimien määrän(0 tai 1).

     public function getPurchases($username)

Funktio palauttaa rekisteröityneen käyttäjän ostetut tuotteet.

     public function getSingleProduct($category_id, $product_id)

Funktio palauttaa yksittäisen tuotteen kaikki tiedot.


## RuleEngine.class.php

     public function init($visits, $os, $location, $language)

Funktio palauttaa taulukon joka sisältää noudatettavat säännöt.

     public function SegmentTargeting($settings, $visits, $os, $location, $language)

Funktio palauttaa taulukon joka sisältää noudatettavat säännöt.

     public function getSettings()

Funktio palauttaa taulukon joka sisältää sääntöjen voimassaolotiedot.
