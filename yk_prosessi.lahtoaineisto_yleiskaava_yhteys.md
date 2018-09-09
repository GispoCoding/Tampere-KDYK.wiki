Yhdistää lähtöaineiston kaavaobjektiin / yleiskaavaan. Tämä taulu tarvitaan, koska lähtöaineisto voi liittyä moneen kaavaobjektiin / yleiskaavaan ja kaavaobjektiin / yleiskaavaan voi liittyä useita lähtöaineistoja.

Sarake         | Tyyppi | Kuvaus | Vaadittu
-----------------------|--------|--------|----------
id                    | uuid   |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622.      | kyllä
id_lahtoaineisto        | uuid   |  Vierasavain taulun yk_prosessi.lahtoaineisto riviin, joka yhdistetään tiettyyn yk_yleiskaava.kaavaobjekti_alue/piste/viiva-taulun tai yk_yleiskaava.yleiskaava-taulun riviin id_kaavaobjekti_alue/piste/viiva tai id_yleiskaava -vierasavaimella     |
id_yleiskaava         | uuid   |   Vierasavain taulun yk_yleiskaava.yleiskaava-taulun riviin, joka yhdistetään tiettyyn yk_prosessi.lahtoaineisto-taulun riviin id_lahtoaineisto-vierasavaimella     |
id_kaavaobjekti_alue/viiva/piste  | uuid   |   Vierasavain taulun yk_yleiskaava.kaavaobjekti_alue/piste/viiva-taulun riviin, joka yhdistetään tiettyyn yk_prosessi.lahtoaineisto-taulun riviin id_lahtoaineisto-vierasavaimella     |