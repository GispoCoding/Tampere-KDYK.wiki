Taulun sidottu_kaavaobjekti avulla yhdistetään sidonnaisuuteen liittyvä kaavaobjekti tiettyyn sidonaisuus-taulun riviin. Mahdollistaa kaavaobjekti_alue / kaavaobjekti_alue_taydentava / kaavaobjekti_viiva / kaavaobjekti_piste-taulun ja sidonnaisuus-taulun väliset monen-suhde-moneen relaatiot.

Sarake         | Tyyppi | Kuvaus | Vaadittu
-----------------------|--------|--------|----------
id                    | uuid   | Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622. Voidaan QGIS:ssä antaa automaattisesti attribuuttilomake-toiminnon avulla.       | kyllä
id_kaavaobjekti_alue / id_kaavaobjekti_alue_taydentava / id_kaavaobjekti_viiva / id_kaavaobjekti_piste | uuid | Vierasavain taulun yk_yleiskaava.kaavaobjekti_alue / kaavaobjekti_alue_taydentava / kaavaobjekti_piste / kaavaobjekti_viiva-taulun riviin, johon tietyn sidonnaisuus-taulun rivi liityy. |