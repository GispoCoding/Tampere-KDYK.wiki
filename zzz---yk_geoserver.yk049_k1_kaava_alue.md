**NOTE: Not in the database model anymore**

Visualisointia varten tehty näkymä, joka yhdistää tietoja tauluista yk_yleiskaava.yleiskaava, yk_yleiskaava.yleismaarays ja yk_kuvaustekniikka.teema testiaineiston yleiskaavalle, jonka nro on yk049, joka on kartta 1:n teemalle, ja jonka teeman nimi on yk049_k1.

Sarake         |      Tyyppi       | Kuvaus
------------------------|-------------------|--------
id                     | uuid              | ID yk_yleiskaava.yleiskaava-taulusta      |
yk_nimi                | character varying |  Yleiskaavan nimi yk_yleiskaava.yleiskaava-taulusta      |
kaavan_ulkorajaus      | geometry(MultiPolygonZ,3878) | Geometria yk_yleiskaava.yleiskaava-taulusta       |
yk_vaihtoehtoinen_nimi | character varying |  yk_yleiskaava.yleiskaava-taulusta      |
yk_vireilletulopvm     | date              |  yk_yleiskaava.yleiskaava-taulusta      |
yk_voimaantulopvm      | date              |  yk_yleiskaava.yleiskaava-taulusta      |
yk_kumoamispvm         | date              |  yk_yleiskaava.yleiskaava-taulusta      |
nro                    | character varying |  yk_yleiskaava.yleiskaava-taulusta      |
ym_nimi                | character varying |  yk_yleiskaava.yleismaarays -taulusta      |
maaraysteksti          | character varying |  yk_yleiskaava.yleismaarays -taulusta      |
linkki                 | character varying |  yk_yleiskaava.yleismaarays -taulusta      |
teema                  | character varying |  Teeman nimi, yk049_k1, yk_kuvaustekniikka.teema -taulusta     |
