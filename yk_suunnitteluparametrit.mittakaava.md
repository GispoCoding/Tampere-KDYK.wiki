Mittakaava-taulu mahdollistaa esimerkiksi kaavan esittämisen haluttaessa vain tietyllä mittakaavavälillä.

Sarake            |  Tyyppi  | Kuvaus | Vaadittu
------------------------------|----------|--------|----------
id                           | uuid     | Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622. Voidaan QGIS:ssä antaa automaattisesti attribuuttilomake-toiminnon avulla.       | kyllä
oletus                       | smallint | Yleiskaavaan tai kaavaobjektiin liittyvä oletus-mittakaava       |
minimi                       | smallint | Yleiskaavaan tai kaavaobjektiin liittyvä minimi-mittakaava      |
maksimi                      | smallint | Yleiskaavaan tai kaavaobjektiin liittyvä maksimi-mittakaava       |
suunnittelijalle_tarkoitettu | boolean  | Arvo on tosi, jos mittakaava-taulun rivi on suunnittelijaa varten       |
id_yleiskaava                | uuid     | Vierasavain yk_yleiskaava.yleiskaava-tauluun, joka määrittelee yleiskaavan, johon mittakaava-taulun rivi liityy       |
id_kaavaobjekti_alue / id_kaavaobjekti_alue_taydentava / id_kaavaobjekti_viiva / id_kaavaobjekti_piste | uuid | Mahdollinen vierasavain yk_yleiskaava.kaavaobjekti_alue / kaavaobjekti_alue_taydentava / kaavaobjekti_viiva / kaavaobjekti_piste-tauluun, joka määrittelee kaavaobjektin, johon mittakaava-taulun rivi liityy