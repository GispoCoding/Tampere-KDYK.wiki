Yleiskaavaan liittyvän liikennejärjestelmäsuunnitelman linkitystiedot

Sarake      |      Tyyppi       | Kuvaus | Vaadittu
-----------------|-------------------|--------|----------
id              | uuid              |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622      | kyllä
nimi            | character varying |  Liikennejärjestelmäsuunnitelman nimi      |
nro             | character varying |  Liikennejärjestelmäsuunnitelman numero      | kyllä
id_yleiskaava   | uuid              |  Vierasavain yk_yleiskaava.yleiskaava-tauluun, joka määrittelee yleiskaavan, johon liikennejarjestelmasuunnnitelma-taulun rivi liityy      |
linkki_data     | character varying |  Linkin tyypin mukainen data, voisi olla esim. URI.      |
linkitys_tyyppi | yk_prosessi.linkitys_tyyppi      |  Vaihtoehtoisia arvoja voidaan luoda lisää, mutta 9.9.2018 mahdolliset arvot: 'tre_selma', 'tre_donna', 'tre_facta', 'tre_vasara', 'tre_iris', 'tre_siiri', 'mml', 'mil', 'maakuntien_liitto', 'tukes', 'museovirasto', 'syke', 'like', 'luke'      |