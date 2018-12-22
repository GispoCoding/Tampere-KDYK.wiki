Visualisointeja SLD-tyylejä käyttäen tarpeellisia tauluja. Tiettyyn teemaan ja kaavaobjektiin liittyvä apugeometria.

Sarake         |      Tyyppi       | Kuvaus | Vaadittu
-----------------------|-------------------|--------|----------
id                    | uuid              | Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622.      | kyllä
geom                  | geometry (PolygonZ / LineStringZ / PointZ, 3878)      |  Riippuen apugeometriataulusta, tämä on joko piste-, viiva- tai monikulmio-geometria; Kolmiulotteiset geometriat ovat mahdollisia.       |
nimi                  | character varying | Apugeometrian nimi       |
selitys               | character varying | Apugeometrian nimeä tarkempi selitys     |
id_teema              | uuid              | Vierasavain yk_kuvaustekniikka.teema-taulun riviin, johon apugeometria liittyy     |
rotaatio              | real              | Voidaan kääntää, jos apugeometriaa on tarvetta kääntää      |
id_kaavaobjekti_alue / id_kaavaobjekti_alue_taydentava / id_kaavaobjekti_viiva / id_kaavaobjekti_piste  | uuid              | Vierasavain yk_yleiskaava.kaavaobjekti_alue / kaavaobjekti_alue_taydentava / kaavaobjekti_piste / kaavaobjekti_viiva-taulun riviin, johon apugeometria liittyy       |
