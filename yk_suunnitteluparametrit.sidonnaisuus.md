Sidonnaisuus-taulu mahdollistaa kaavoitusprosessin aikaisten suunnitteluparametrien määrittelyn.

Sarake          |      Tyyppi       | Kuvaus | Vaadittu
-------------------------|-------------------|--------|----------
id                      | uuid              |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622. Voidaan QGIS:ssä antaa automaattisesti attribuuttilomake-toiminnon avulla.      | kyllä
tyyppi                  | character varying | Sidonnaisuuden tyyppi, joka määrittellään kaavoitusprosessin aikana       |
kuvaus                  | character varying | Sidonnaisuuden kuvaus       |
arvo                    | character varying | Sidonnaisuuden arvo tyypin mukaisesti       |
id_sidottu_kaavaobjekti | uuid              | Vierasavain yk_suunnitteluparametrit.sidottu_kaavaobjekti-tauluun, joka määrää kaavaobjektin, jota suunnitteluparametri sitoo       |
id_sitova_kaavaobjekti  | uuid              | Vierasavain yk_suunnitteluparametrit.sitova_kaavaobjekti-tauluun, joka määrää suunnitteluparametriin liittyvän sitovan kaavaobjektin      |
