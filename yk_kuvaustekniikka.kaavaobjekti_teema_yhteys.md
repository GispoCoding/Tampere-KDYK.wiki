Yhdistää kaavaobjektin teemaan. Tämä taulu tarvitaan, koska kaavaobjekti voi liittyä moneen teemaan ja teemaan voi liittyä useita kaavaobjekteja.

Sarake      | Tyyppi | Kuvaus | Vaadittu
-----------------|--------|--------|----------
id              | uuid   |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622.      | kyllä
id_teema        | uuid   |  Vierasavain taulun yk_kuvaustekniikka.teema-taulun riviin, joka yhdistetään tiettyyn yk_yleiskaava.kaavaobjekti_alue/piste/viiva-taulun riviin id_kaavaobjekti_alue/piste/viiva-vierasavaimella      |
id_kaavaobjekti_alue/piste/viiva | uuid   |  Vierasavain taulun yk_yleiskaava.kaavaobjekti_alue/piste/viiva-taulun riviin, joka yhdistetään tiettyyn yk_kuvaustekniikka.teema-taulun riviin id_teema-vierasavaimella      |