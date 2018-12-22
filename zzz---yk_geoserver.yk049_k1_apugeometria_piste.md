
**NOTE: Not in the database model anymore**

Visualisointia varten tehty näkymä, joka yhdistää tietoja tauluista yk_kuvaustekniikka.apugeometria_piste ja yk_kuvaustekniikka.teema testiaineiston yleiskaavalle, jonka nro on yk049, joka on kartta 1:n teemalle, ja jonka teeman nimi on yk049_k1.

Sarake  |      Tyyppi       | Kuvaus
----------|-------------------|--------
id       | uuid              |  ID yk_kuvaustekniikka.apugeometria_piste-taulusta      |
geom     | geometry(PointZ,3878)     | Geometria yk_kuvaustekniikka.apugeometria_piste-taulusta     |
selitys  | character varying |   yk_kuvaustekniikka.apugeometria_piste-taulusta     |
rotaatio | real              |   yk_kuvaustekniikka.apugeometria_piste-taulusta     |
teema    | character varying |  Teeman nimi, yk049_k1, yk_kuvaustekniikka.teema -taulusta      |
