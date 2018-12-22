Kaavaobjektilla voi olla ei-laillisesti sitova tavoiteaika, joka voi olla hyödyllinen tieto suunnitteluvaiheessa.

Sarake         |      Tyyppi       | Kuvaus | Vaadittu
-----------------------|-------------------|--------|----------
id                    | uuid              | Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622. Voidaan QGIS:ssä antaa automaattisesti attribuuttilomake-toiminnon avulla.       | kyllä
pvm                   | date              | Tavoiteaika       |
kuvaus                | character varying | Kuvaus tavoiteajasta       |
id_kaavaobjekti_alue / id_kaavaobjekti_alue_taydentava / id_kaavaobjekti_viiva / id_kaavaobjekti_piste | uuid | Vierasavain yk_yleiskaava.kaavaobjekti_alue / kaavaobjekti_alue_taydentava / kaavaobjekti_viiva / kaavaobjekti_piste-tauluun, joka määrittelee kaavaobjektin, johon mittakaava-taulun rivi liityy |

