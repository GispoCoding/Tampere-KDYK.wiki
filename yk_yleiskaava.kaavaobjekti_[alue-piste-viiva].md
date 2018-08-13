
A planned land use object, e.g. in INSPIRE zoning element or supplementary regulation.

Column                  |           Type           | Description| Nullable | Default 
----------------------------------------- | -------------------------- | ----------- | ---------- | --------- 
id                                      | uuid                     | e.g. 0079e638-2bb0-ee48-a15d-e560e3720622         | not null | 
geom                                    | geometry (MultiPolygonZ / MultiLineStringZ / MultiPointZ, 3878) | Depending on the kaavaobjekti table this is either point, line or polygon, also multigeometries are possible          |          |
nimi                                    | character varying        | e.g. Lahdesjärvi-Lakalaiva or Tampereen Sähkölaitos Oy, Naistenlahden voimalaitos  |          |
muokkaaja                               | character varying        |  A table row editor        |          |
voimaantulopvm                          | date                     |  From INSPIRE         |          |
kumoamispvm                             | date                     |  From INSPIRE         |          |
version_alkamispvm                      | date                     |  From INSPIRE         |          |
version_loppumispvm                     | date                     |  From INSPIRE         |          |
nro                                     | character varying        |  A code identifying the object. May be used at least when importing existing data         |          |
aluevarauskohde                         | boolean                  |  If neither "aluevarauskohde" nor "taydentava_kaavamerkinta" is true then the object does not have relation with a "kaavamaarays" and the object does is not legally binding.         |          |
taydentava_kaavamerkinta                | boolean                  |  If neither "aluevarauskohde" nor "taydentava_kaavamerkinta" is true then the object does not have relation with a "kaavamaarays" and the object does is not legally binding.        |          |
kohde_periytyy_muualta                  | boolean                  |  From INSPIRE         |          |
kansallinen_laillinen_sitovuus          | character varying        |  From INSPIRE         |          |
alkup_taulun_nimi                       | character varying        |  Can be used for identifying the table in the original database when importing the existing data        |          |
id_yleiskaava                           | uuid                     |  Foreign key to yk_yleiskaava.yleiskaava         |          |
id_laillinen_sitovuus                   | uuid                     |  From INSPIRE. Foreign key.         |          |
id_prosessin_vaihe                      | uuid                     |  From INSPIRE. Foreign key.         |          |
id_kansallinen_prosessin_vaihe          | uuid                     |  From INSPIRE. Foreign key.         |          |
id_kaavakohteen_olemassaolo             | uuid                     |  From INSPIRE. Foreign key.         |          |
id_kansallisen_kaavakohteen_olemassaolo | uuid                     |  From INSPIRE. Foreign key.         |          |
kayttotarkoitus_koodi                         | character varying        |  A code corresponding the kayttotarkoitus_nimi column value and indicating land use type. May be used at least when importing existing data.          |          |
kayttotarkoitus_nimi                         | character varying        |  A name corresponding the kayttotarkoitus_koodi column value and indicating land use type. May be used at least when importing existing data.          |          |
karttamerkinta                          | character varying        |  A map marking. Can be shown in the map of the plan. May be used at least when importing existing data.          |          |
katuosoite                              | character varying        |  Address. May be used at least when importing existing data.         |          |
leveys_m                                | real                     |  Width in meters. May be used at least when importing existing data.         |          |
pituus_km                               | real                     |  Length in km. May be used at least when importing existing data.         |          |
yhdrak_palvelualue                      | character varying        |  Urban structure - service area. May be used at least when importing existing data.         |          |
yhdrak_rakennusoikeus                   | character varying        |  Urban structure - construction permission. May be used at least when importing existing data.         |          |
mj_kp_laji                              | character varying        |  Ancient monument, cultural heritage - class. May be used at least when importing existing data.         |          |
mj_kp_tyyppi                            | character varying        |  Ancient monument, cultural heritage - type. May be used at least when importing existing data.         |          |
mj_kp_tyypintarkenne                    | character varying        |  Ancient monument, cultural heritage - type specifier. May be used at least when importing existing data.         |          |
mj_kp_ajoitus                           | character varying        |  Ancient monument, cultural heritage - to give time in history. May be used at least when importing existing data.         |          |
mj_kp_tunnus                            | character varying        |  Ancient monument, cultural heritage - identifier. May be used at least when importing existing data.         |          |
kem_vyohykeleveys_km                    | character varying        |  Danger zone of a chemical plan object. May be used at least when importing existing data.         |          |
kem_kohde                               | smallint                 |  Chemical plan object identifier. May be used at least when importing existing data.         |          |
puhd_saast_syy                          | character varying        |  Reason why an object needs cleaning. May be used at least when importing existing data.         |          |
puhd_toimenpiteet                       | character varying        |  Actions done for cleaning. May be used at least when importing existing data.         |          |
puhd_saast_kuva                         | character varying        |  Description of the time the contamination has happened. May be used at least when importing existing data.         |          |
puhd_selvitystarve                      | character varying        |  Information if there is need for further research. May be used at least when importing existing data.         |          |
referenssi                              | character varying        |  A reference. May be used at least when importing existing data.         |          |
lisatieto                               | character varying        |  Additional notes and information. May be used at least when importing existing data.         |          |

