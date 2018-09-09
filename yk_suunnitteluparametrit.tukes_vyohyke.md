Taulun tukes_vyohyke (tukes = Turvallisuus- ja kemikaalivirasto) avulla on mahdollista tallentaa suunnitelutyön avuksi Tukes-vyöhykkeisiin liittyviä tietoja.

Sarake     |      Tyyppi       | Kuvaus | Vaadittu
---------------|-------------------|--------|----------
id            | uuid              |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622. Voidaan QGIS:ssä antaa automaattisesti attribuuttilomake-toiminnon avulla.      | kyllä
geom          | geometry (MultiPolygonZ)      | Tukes-vyöhykkeen geometria, joka voi olla moniosainen monikulmio. Kolmiulotteiset geometriat ovat mahdollisia.       |
nimi          | character varying | Tukes-vyöhykkeen nimi       |
kuvaus        | character varying | Tukes-vyöhykkeen kuvaus       |
linkki_data   | character varying | Voisi olla esim. URI.       |
id_yleiskaava | uuid              | Vierasavain yk_yleiskaava.yleiskaava-tauluun, joka määrittelee yleiskaavan, johon tukes_vyohyke-taulun rivi liityy       |
