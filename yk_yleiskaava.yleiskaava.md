A spatial plan with the core information.

Column             |             Type             | Description | Nullable | Default
--------------------------------|------------------------------|-----------|----------|---------
id                             | uuid                         |  e.g. 0079e638-2bb0-ee48-a15d-e560e3720622         | not null |
nimi                           | character varying            |  Name of the spatial plan         | not null |
kaavan_ulkorajaus              | geometry(MultiPolygonZ,3878) |  Polygon or multipolygon specifying the spatial plan extent         |          |
vaihtoehtoinen_nimi            | character varying            |  Alternative title, from INSPIRE         |          |
vireilletulopvm                | date                         |  From INSPIRE         |          |
voimaantulopvm                 | date                         |  Date when the plan has become legally binding         |          |
kumoamispvm                    | date                         |  From INSPIRE         |          |
version_alkamispvm             | date                         |  From INSPIRE         |          |
version_loppumispvm            | date                         |  From INSPIRE         |          |
muokkaaja                      | character varying            |  A table row editor         |          |
nro                            | character varying            |  A code identifying the spatial plan. May be used at least when importing existing data         |          |
oikeusvaikutus                 | boolean                      |  Indicates whether the spatial plan is legally binding         |          |
id_kaavan_taso                 | uuid                         |  From INSPIRE. Foreign key.         | not null |
id_kansallinen_prosessin_vaihe | uuid                         |  From INSPIRE. Foreign key.         |          |
kuntakoodi                     | numeric(3,0)                 |  Municipality code         |          |
id_prosessin_vaihe             | uuid                         |  From INSPIRE. Foreign key.         |          |
id_kansallinen_kaavatyyppi     | uuid                         |  From INSPIRE. Foreign key.         |          |
