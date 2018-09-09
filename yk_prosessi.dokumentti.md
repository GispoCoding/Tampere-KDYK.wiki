


Sarake           |      Tyyppi       | Kuvaus | Vaadittu
---------------------------|-------------------|--------|----------
id                        | uuid              | Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622       | kyllä
nimi                      | character varying | dokumentin nimi       |
tyyppi                    | yk_prosessi.dokumentti_tyyppi      |  Vaihtoehtoisia arvoja voidaan luoda lisää, mutta 9.9.2018 mahdolliset arvot: 'kaupunkiseudun_rakennesuunnitelma', 'ohjelma', 'oas', 'vat_tavoite', 'tiedotus', 'oas_palaute', 'kaavaluonnos_mielipide', 'kaavaehdotus_muistutus', 'kaavaehdotus_lausunto', 'kaavaehdotus_viranomaisneuvottelu', 'paatos', 'valitus_ho', 'valitus_kho', 'suunnitelma', 'selvitys', 'inventointi', 'visio', 'vaikutusarvio'      |
kuvaus                    | character varying |  Dokumentin kuvaus      |
inspire_paatos            | boolean           |  Arvo on tosi, jos dokumentti on INSPIRE-päätös     |
inspire_paatospvm         | date              |  INSPIRE-päätösdokumentin päivämäärä      |
inspire_paatos_referenssi | character varying |  Viite INSPIRE-päätösdokumentille      |
linkitys_tyyppi           | yk_prosessi.linkitys_tyyppi      | Vaihtoehtoisia arvoja voidaan luoda lisää, mutta 9.9.2018 mahdolliset arvot: 'tre_selma', 'tre_donna', 'tre_facta', 'tre_vasara', 'tre_iris', 'tre_siiri', 'mml', 'mil', 'maakuntien_liitto', 'tukes', 'museovirasto', 'syke', 'like', 'luke'       |
linkki_data               | character varying | Linkin tyypin mukainen data, voisi olla esim. URI.       |