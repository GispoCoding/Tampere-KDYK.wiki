Yleiskaavan perustiedot.

Sarake |             Tyyppi | Kuvaus | Vaadittu
--------------------------------|------------------------------|-----------|----------
id                             | uuid                         |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622         | kyllä |
muokkaaja                      | character varying            |  Henkilö, joka on luonut merkinnän tähän tauluun tai muokannut sitä         |          |
vireilletulopvm                | date                         |  Kaavan vireilletulopäivämäärä          |          |
kaavaaloitus_hyvaksymispvm                 | date                         |  Kaavan aloitus: hyväksymispäivämäärä         |          |
kaavaaloitus_nahtavillepvm                 | date                         |  Kaavan aloitus: nähtävilletulopäivämäärä         |          |
kaavaluonnos_hyvaksymispvm                 | date                         |  Kaavaluonnos: hyväksymispäivämäärä         |          |
kaavaluonnos_nahtavillepvm                 | date                         |  Kaavaluonnos: nähtävilletulopäivämäärä         |          |
kaavaaehdotus_hyvaksymispvm                 | date                         |  Kaavaehdotus: hyväksymispäivämäärä         |          |
kaavaaehdotus_nahtavillepvm                 | date                         |  Kaavaehdotus: nähtävilletulopäivämäärä         |          |
kaavatarkistettuehdotus_hyvaksymispvm                 | date                         |  Kaavan tarkistettu ehdotus: hyväksymispäivämäärä         |          |
kaavatarkistettuehdotus_nahtavillepvm                 | date                         |  Kaavan tarkistettu ehdotus: nähtävilletulopäivämäärä         |          |
hyvaksymispvm                 | date                         |  Kaavan hyväksymispäivämäärä         |          |
voimaantulopvm                 | date                         |           |          |
lainvoimapvm                 | date                         |  Päivämäärä, kun kaavasta on tullut lainvoimainen        |          |
kumoamispvm                    | date                         |  Kaavan mahdollinen kumoamispäivämäärä         |          |
keskeytyspvm                 | date                         |          |          |
version_alkamispvm             | date                         |  Version alkamispäiväämärä, [INSPIRE-direktiivistä](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10567)         |          |
version_loppumispvm            | date                         |  Version loppumispäivämäärä, [INSPIRE-direktiivistä](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10567)        |          |
nimi                           | character varying            |  Yleiskaavan nimi, esim. "Kantakaupungin yleiskaava 2017-2021"         | kyllä |
nro                            | character varying            |  Kaavan ykslöivä tunnus, esim. yk049         |          |
kaavan_ulkorajaus              | geometry(MultiPolygonZ,3878) |  Monikulmio (polygon) tai moniosainen monikulmio, joka määrittelee kaavan rajauksen eli alueellisen kattavuuden. Kolmiulotteiset ja myös moniosaiset geometriat ovat mahdollisia.         |          |
kuntakoodi                     | numeric(3,0)                 |  Kuntakoodi. Helpottaa yleiskaavojen kansallista yhteensopivuutta         |          |
id_kaavan_taso                 | uuid                         |  Vierasavain [INSPIRE-koodilistan LevelOfSpatialPlanValue-koodiin](http://inspire.ec.europa.eu/codelist/LevelOfSpatialPlanValue), joka ilmaisee kaavan tason         | kyllä |
id_kansallinen_prosessin_vaihe | uuid                         |  Vierasavain kanssallisen kaavoitusprosessin vaiheen ilmaisevaan koodiin. Ympäristöministeriö tekee työtä näiden määrittämiseksi         |          |
id_kansallinen_kaavatyyppi     | uuid                         |  Vierasavain [INSPIRE-koodilistan PlanTypeNameValue-koodiin](http://inspire.ec.europa.eu/codelist/PlanTypeNameValue/PlanTypeNameValue.fi.html), joka ilmaisee kansallisen kaavatyypin. Voidaan käyttää, kun Ympäristöministeriö on saanut määrittelyn valmiiksi         |          |
id_prosessin_vaihe             | uuid                         |  Vierasavain [INSPIRE-koodilistan ProcessStepGeneralValue-koodiin](http://inspire.ec.europa.eu/codelist/ProcessStepGeneralValue), joka ilmaisee kaavoitusprosessin vaiheen        |          |
id_kaavoitusprosessin_tila     | uuid              |    Vierasavain Tampereen kaupungin kaavoitusprosessin vaiheen ilmaisevaan koodiin.    |
viimeksi_muokattu     | trigger              |    Aiheuttaa version_alkamispvm-kentän päivityksen, kun käyttäjä päivittää taulun rivin tietoja    |