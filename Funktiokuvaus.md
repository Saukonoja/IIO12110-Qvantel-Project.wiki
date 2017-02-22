#Moduulit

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


     function add_to_cart(){}
     function phones_details(){}
     function pants_details(){}
     function jackets_details(){}
     function updateCounter(){}
     function admin_page(){}
     function change_rules_page($form, &$form_state){}
     function change_rules_page_submit($form, &form_state(){}
     function add_product_page($form, &$form_state){}
     function add_product_page_submit($form, &$form_state){}
     function update_product_page(){}
     function select_category(){}
     function update_product(){}
     function update_product_details_page($form, &$form_state){}
     function update_product_details_page_submit($form, &$form_state(){}
     function delete_product_page(){}
     function delete_product(){}

##cassieregister.module

     function cassieregister_menu(){}
     function cassieregister_block_info(){}
     function cassieregister_block_view($delta = ''){}
     function log_out(){}
     function cassieregister_login_page($form, &$form_state){}
     function cassieregister_login_page_submit($form, &$form_state){}
     function cassieregister_registration_page($form, &$form_state){}
     function cassieregister_registration_page_submit($form, &$form_state){}
     function change_labels(){}

##shoppingcart.module

     function shoppingcart_menu(){}
     function shoppingcart_block_info(){}
     function shoppingcart_block_view($delta = ''){}
     function bought_products(){}
     function cart_page(){}
     function delete_product_from_cart(){}
     function checkout(){}