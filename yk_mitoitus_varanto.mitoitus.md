Taulu yk_mitoitus_varanto.mitoitus yhdistää kaavaobjektin siihen liittyviin mitoitus- ja varantotietoihin.

Sarake               |      Tyyppi       | Kuvaus | Vaadittu
------------------------------------|-------------------|--------|----------
id                                 | uuid              |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622. Voidaan QGIS:ssä antaa automaattisesti attribuuttilomake-toiminnon avulla.     | kyllä
mitoitus_referenssi                | character varying |  Jos kaavaobjektin mitoitustietoihin liittyy tietty viite, niin se voidaan antaa tässä      |
pinta_ala                          | real              |  Kaavaobjektiin liittyvän mitoitus-tiedon pinta_ala-saraketta käytetään ainakin yk_geoserver-skeeman näkymissä. Arvo voidaan laskea kaavaobjektin geometriasta automatisoidusti      |
id_kaavaobjekti_alue / id_kaavaobjekti_alue_taydentava / id_kaavaobjekti_viiva / id_kaavaobjekti_piste               | uuid              |  Vierasavain taulun yk_yleiskaava.kaavaobjekti_alue/alue_taydentava/piste/viiva-taulun riviin, johon tämä mitoitus-taulun rivi liityy. Voidaan QGIS:ssä antaa lista vaihtoehdoista attribuuttilomake-toiminnon avulla.       |
id_varanto_arvio                   | uuid              |  Vierasavain taulun yk_mitoitus_varanto.varanto_arvio-taulun riviin, johon tämä mitoitus-taulun rivi liityy. Voidaan QGIS:ssä antaa lista vaihtoehdoista attribuuttilomake-toiminnon avulla.      |
id_varanto_toteutunut              | uuid              |  Vierasavain taulun yk_mitoitus_varanto.varanto_toteutunut-taulun riviin, johon tämä mitoitus-taulun rivi liityy. Voidaan QGIS:ssä antaa lista vaihtoehdoista attribuuttilomake-toiminnon avulla.      |
id_vaestorakenne_arvio             | uuid              |  Vierasavain taulun yk_mitoitus_varanto.vaestorakenne_arvio-taulun riviin, johon tämä mitoitus-taulun rivi liityy. Voidaan QGIS:ssä antaa lista vaihtoehdoista attribuuttilomake-toiminnon avulla.      |
id_vaestorakenne_toteutunut        | uuid              |   Vierasavain taulun yk_mitoitus_varanto.vaestorakenne_toteutunut-taulun riviin, johon tämä mitoitus-taulun rivi liityy. Voidaan QGIS:ssä antaa lista vaihtoehdoista attribuuttilomake-toiminnon avulla.     |
id_asuntovaranto_kaytto_arvio      | uuid              |  Vierasavain taulun yk_mitoitus_varanto.asuntovaranto_kaytto_arvio-taulun riviin, johon tämä mitoitus-taulun rivi liityy. Voidaan QGIS:ssä antaa lista vaihtoehdoista attribuuttilomake-toiminnon avulla.      |
id_asuntovaranto_kaytto_toteutunut | uuid              |   Vierasavain taulun yk_mitoitus_varanto.asuntovaranto_kaytto_toteutunut-taulun riviin, johon tämä mitoitus-taulun rivi liityy. Voidaan QGIS:ssä antaa lista vaihtoehdoista attribuuttilomake-toiminnon avulla.     |
