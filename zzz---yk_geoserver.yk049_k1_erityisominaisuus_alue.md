**NOTE: Not in the database model anymore**

Visualisointia varten tehty näkymä, joka yhdistää tietoja tauluista yk_yleiskaava.kaavaobjekti_alue, yk_yleiskaava.kaavamaarays ja yk_kuvaustekniikka.teema testiaineiston aineistolle, jonka teema on yk049_k1 ja jonka alkup. taulun nimi on k1_erityisominaisuus_polygon.

Sarake         |      Tyyppi       | Kuvaus
-----------------------|-------------------|--------
id                    | uuid              | ID yk_yleiskaava.kaavaobjekti_alue-taulusta       |
ko_nimi               | character varying | Kaavaobjektin nimi yk_yleiskaava.kaavaobjekti_alue-taulusta      |
geom                  | geometry(MultiPolygonZ,3878)      |   Geometria yk_yleiskaava.kaavaobjekti_alue-taulusta     |
ko_voimaantulopvm     | date              |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
ko_kumoamispvm        | date              |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
alkup_taulun_nimi     | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
kayttotarkoitus_koodi | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
kayttotarkoitus_nimi  | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
karttamerkinta        | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
katuosoite            | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
leveys_m              | real              |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
pituus_km             | real              |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
yhdrak_palvelualue    | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
yhdrak_rakennusoikeus | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
mj_kp_laji            | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
mj_kp_tyyppi          | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
mj_kp_tyypintarkenne  | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
mj_kp_ajoitus         | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
mj_kp_tunnus          | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
kem_vyohykeleveys_km  | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
kem_kohde             | smallint          |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
puhd_saast_syy        | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
puhd_toimenpiteet     | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
puhd_saast_kuva       | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
puhd_selvitystarve    | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
referenssi            | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
lisatieto             | character varying |  yk_yleiskaava.kaavaobjekti_alue-taulusta      |
m_nimi                | character varying |  Kaavamääräyksen mahdollinen nimi yk_yleiskaava.kaavamaarays-taulusta      |
m_lyhenne             | character varying |  yk_yleiskaava.kaavamaarays-taulusta      |
maaraysteksti         | character varying |  Laillisesti sitova määräysteksti yk_yleiskaava.kaavamaarays-taulusta      |
m_kuvaus              | character varying |  yk_yleiskaava.kaavamaarays-taulusta      |
m_linkki              | character varying |  yk_yleiskaava.kaavamaarays-taulusta      |
m_huomio              | character varying |   yk_yleiskaava.kaavamaarays-taulusta     |
teema                 | character varying |   Teeman nimi, yk049_k1, yk_kuvaustekniikka.teema -taulusta   |
