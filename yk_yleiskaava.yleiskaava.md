Yleiskaavan perustiedot.

Sarake |             Tyyppi | Kuvaus | Vaadittu
--------------------------------|------------------------------|-----------|----------
id                             | uuid                         |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622         | kyllä |
nimi                           | character varying            |  Yleiskaavan nimi, esim. "Kantakaupungin yleiskaava 2017-2021"         | kyllä |
kaavan_ulkorajaus              | geometry(MultiPolygonZ,3878) |  Monikulmio (polygon) tai moniosainen monikulmio, joka määrittelee kaavan rajauksen eli alueellisen kattavuuden. Kolmiulotteiset ja myös moniosaiset geometriat ovat mahdollisia.         |          |
vaihtoehtoinen_nimi            | character varying            |  Vaihtoehtoinen nimi, [INSPIRE-direktiivistä](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10567)          |          |
vireilletulopvm                | date                         |  Kaavan vireilletulopäivämäärä, [INSPIRE-direktiivistä](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10567)          |          |
voimaantulopvm                 | date                         |  Päivämäärä, kun kaavasta on tullut lainvoimainen         |          |
kumoamispvm                    | date                         |  Kumoamispäivämäärä, [INSPIRE-direktiivistä](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10567)         |          |
version_alkamispvm             | date                         |  Version alkamispäiväämärä, [INSPIRE-direktiivistä](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10567)         |          |
version_loppumispvm            | date                         |  Version loppumispäivämäärä, [INSPIRE-direktiivistä](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10567)        |          |
muokkaaja                      | character varying            |  Henkilö, joka on luonut merkinnän tähän tauluun tai muokannut sitä         |          |
nro                            | character varying            |  Kaavan ykslöivä tunnus, esim. yk049         |          |
oikeusvaikutus                 | boolean                      |  Kaava on oikeusvaikutteinen, jos arvo on tosi         |          |
id_kaavan_taso                 | uuid                         |  Vierasavain [INSPIRE-koodilistan LevelOfSpatialPlanValue-koodiin](http://inspire.ec.europa.eu/codelist/LevelOfSpatialPlanValue.fi.html), joka ilmaisee kaavan tason         | kyllä |
id_kansallinen_prosessin_vaihe | uuid                         |  Vierasavain kanssallisen kaavoitusprosessin vaiheen ilmaisevaan koodiin. Ympäristöministeriö tekee työtä näiden määrittämiseksi         |          |
id_prosessin_vaihe             | uuid                         |  Vierasavain [INSPIRE-koodilistan ProcessStepGeneralValue-koodiin](http://inspire.ec.europa.eu/codelist/ProcessStepGeneralValue.fi.html), joka ilmaisee kaavoitusprosessin vaiheen        |          |
id_kaavoitusprosessin_tila     | uuid              |    Vierasavain Tampereen kaupungin kaavoitusprosessin vaiheen ilmaisevaan koodiin.    |
id_kansallinen_kaavatyyppi     | uuid                         |  Vierasavain [INSPIRE-koodilistan PlanTypeNameValue-koodiin](http://inspire.ec.europa.eu/codelist/PlanTypeNameValue/PlanTypeNameValue.fi.html), joka ilmaisee kansallisen kaavatyypin. Voidaan käyttää, kun Ympäristöministeriö on saanut määrittelyn valmiiksi         |          |
kuntakoodi                     | numeric(3,0)                 |  Kuntakoodi. Helpottaa yleiskaavojen kansallista yhteensopivuutta         |          |
