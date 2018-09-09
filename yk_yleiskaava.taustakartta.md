Tarpeen kaavoitustyötä tehdessä ja kaavan julkaisuissa ja myös INSPIRE:n yleiskaavalle ja aluevarauskohteille vaatima [background Map](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10571).

Sarake          |      Tyyppi       | Kuvaus | Vaadittu
-------------------------|-------------------|--------|----------
id                      | uuid              | Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622.       | kyllä
nimi                    | character varying | Voidaan käyttää nimeämään taustakartta       |
lainvoimainen           | boolean           | Arvo on tosi, jos taustakartalla on oikeusvaikutus      |
taustakarttapvm         | date              | INSPIRE:n [background Map Date](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10571)       |
taustakartta_referenssi | character varying |  Voidaan käyttää antamaan viitetieto      |
rajapinta_uri           | character varying |  Voidaan käyttää, jos taustakartta on esimerkiksi WMS-rajapinnan kautta saatavilla      |
vain_suunnittelu        | boolean           |  Voidaan antaa tosi-arvo, jos taustakarttaa käytetään vain suunnitelun apuna eikä oikeusvaikutteisissa julkaisuissa      |
id_yleiskaava           | uuid              |  Vierasavain yk_yleiskaava.yleiskaava-tauluun, joka määrittelee yleiskaavan, johon taustakartta-taulun rivi liityy      |
