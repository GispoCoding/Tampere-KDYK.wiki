Yhdistää yleismääräyksen teemaan. Tämä taulu tarvitaan, koska yleismääräys voi liittyä moneen teemaan ja teemaan voi liittyä useita yleismääräyksiä.

Sarake      | Tyyppi | Kuvaus | Vaadittu
-----------------|--------|--------|----------
id              | uuid   |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622.      | kyllä
id_yleismaarays | uuid   |  Vierasavain taulun yk_yleiskaava.yleismaarays-taulun riviin, joka yhdistetään tiettyyn yk_kuvaustekniikka.teema-taulun riviin id_teema-vierasavaimella      |
id_teema        | uuid   |  Vierasavain taulun yk_kuvaustekniikka.teema-taulun riviin, joka yhdistetään tiettyyn yk_yleiskaava.yleismaarays-taulun riviin id_yleismaarays-vierasavaimella      |
