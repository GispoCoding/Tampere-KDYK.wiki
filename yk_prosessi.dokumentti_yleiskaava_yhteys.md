Yhdistää dokumentin kaavaobjektiin / yleiskaavaan. Tämä taulu tarvitaan, koska dokumentti voi liittyä moneen kaavaobjektiin /yleiskaavaan ja kaavaobjketiin / yleiskaavaan voi liittyä useita dokumentteja.

Sarake         | Tyyppi | Kuvaus | Vaadittu
-----------------------|--------|--------|----------
id                    | uuid   |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622.      | kyllä
id_dokumentti         | uuid   |  Vierasavain taulun yk_prosessi.dokumentti riviin, joka yhdistetään tiettyyn yk_yleiskaava.kaavaobjekti_alue / kaavaobjekti_alue_taydentava / kaavaobjekti_piste / kaavaobjekti_viiva-taulun tai yk_yleiskaava.yleiskaava-taulun riviin id_kaavaobjekti_alue / id_kaavaobjekti_alue_taydentava / id_kaavaobjekti_piste / id_kaavaobjekti_viiva tai id_yleiskaava -vierasavaimella     |
id_yleiskaava         | uuid   |   Vierasavain taulun yk_yleiskaava.yleiskaava-taulun riviin, joka yhdistetään tiettyyn yk_prosessi.dokumentti-taulun riviin id_dokumentti-vierasavaimella     |
id_kaavaobjekti_alue / id_kaavaobjekti_alue_taydentava / id_kaavaobjekti_viiva / id_kaavaobjekti_piste  | uuid   |   Vierasavain taulun yk_yleiskaava.kaavaobjekti_alue / kaavaobjekti_alue_taydentava / kaavaobjekti_piste / kaavaobjekti_viiva-taulun riviin, joka yhdistetään tiettyyn yk_prosessi.dokumentti-taulun riviin id_dokumentti-vierasavaimella     |


