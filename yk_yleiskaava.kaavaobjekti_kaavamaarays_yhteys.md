Yhdistää kaavamääräykset kaavaobjekteihin. Tämä taulu tarvitaan, koska kaavamääräys voi liittyä moneen kaavaobjektiin ja kaavaobjketiin voi liittyä useita kaavamääräyksiä.

Sarake         | Tyyppi | Kuvaus | Vaadittu
-----------------------|--------|--------|----------
id                    | uuid   |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622.     | kyllä
id_kaavamaarays | uuid | Vierasavain taulun yk_yleiskaava.kaavamaarays riviin, joka yhdistetään tiettyyn yk_yleiskaava.kaavaobjekti_alue/piste/viiva-taulun riviin id_kaavaobjekti_alue/piste/viiva-vierasavaimella          |          
id_kaavaobjekti_alue/piste/viiva | uuid | Vierasavain taulun yk_yleiskaava.kaavaobjekti_alue/piste/viiva-taulun riviin, joka yhdistetään tiettyyn yk_yleiskaava.kaavamaarays-taulun riviin id_kaavamaarays-vierasavaimella | 