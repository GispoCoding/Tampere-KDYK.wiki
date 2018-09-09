Yleiskaavaan keskeisesti liittyvien muiden kaavojen linkitystiedot.

Sarake           |      Tyyppi       | Kuvaus | Vaadittu
----------------------------|-------------------|--------|----------
id                         | uuid              |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622      | kyllä
nimi                       | character varying | Liittyvän kaavan nimi       |
nro                        | character varying | Liittyvän kaavan nro       | kyllä
id_yleiskaava              | uuid              | Vierasavain yk_yleiskaava.yleiskaava-tauluun, joka määrittelee yleiskaavan, johon liittyva_kaava-taulun rivi liityy       |
id_kaavan_taso             | uuid              |  Vierasavain [INSPIRE-koodilistan LevelOfSpatialPlanValue-koodiin](http://inspire.ec.europa.eu/codelist/LevelOfSpatialPlanValue.fi.html), joka ilmaisee kaavan tason      |
id_kansallinen_kaavatyyppi | uuid              |  Vierasavain [INSPIRE-koodilistan PlanTypeNameValue-koodiin](http://inspire.ec.europa.eu/codelist/PlanTypeNameValue/PlanTypeNameValue.fi.html), joka ilmaisee kansallisen kaavatyypin. Voidaan käyttää, kun Ympäristöministeriö on saanut määrittelyn valmiiksi      |
linkki_data                | character varying |  Liittyvän kaavan linkki. Linkin tyypin mukainen data, voi olla esim. URI.      |
linkitys_tyyppi            | yk_prosessi.linkitys_tyyppi     |   Vaihtoehtoisia arvoja voidaan luoda lisää, mutta 9.9.2018 mahdolliset arvot: 'tre_selma', 'tre_donna', 'tre_facta', 'tre_vasara', 'tre_iris', 'tre_siiri', 'mml', 'mil', 'maakuntien_liitto', 'tukes', 'museovirasto', 'syke', 'like', 'luke'     |

