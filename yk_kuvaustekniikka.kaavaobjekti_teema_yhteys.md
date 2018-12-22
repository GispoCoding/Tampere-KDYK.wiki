Yhdistää kaavaobjektin teemaan. Tämä taulu tarvitaan, koska kaavaobjekti voi liittyä moneen teemaan ja teemaan voi liittyä useita kaavaobjekteja.

Sarake      | Tyyppi | Kuvaus | Vaadittu
-----------------|--------|--------|----------
id              | uuid   |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622.      | kyllä
id_teema        | uuid   |  Vierasavain taulun yk_kuvaustekniikka.teema-taulun riviin, joka yhdistetään tiettyyn yk_yleiskaava.kaavaobjekti_alue / kaavaobjekti_alue_taydentava / kaavaobjekti_piste / kaavaobjekti_viiva-taulun riviin id_kaavaobjekti_alue / id_kaavaobjekti_alue_taydentava / id_kaavaobjekti_piste / id_kaavaobjekti_viiva-vierasavaimella      |
id_kaavaobjekti_alue / id_kaavaobjekti_alue_taydentava / id_kaavaobjekti_piste / id_kaavaobjekti_viiva | uuid   |  Vierasavain taulun yk_yleiskaava.kaavaobjekti_alue / kaavaobjekti_alue_taydentava / kaavaobjekti_piste / kaavaobjekti_viiva-taulun riviin, joka yhdistetään tiettyyn yk_kuvaustekniikka.teema-taulun riviin id_teema-vierasavaimella      |