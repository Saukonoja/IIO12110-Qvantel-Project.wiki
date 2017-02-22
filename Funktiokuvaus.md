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
