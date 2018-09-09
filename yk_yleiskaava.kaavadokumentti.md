
Kaavadokumentti vaaditaan INSPIRE-direktiivin mukaan eli tämä taulu vastaa [INSPIRE:n Official Documentation](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10574)-taulun vaatimuksiin.


Sarake              |      Tyyppi       | Kuvaus | Vaadittu
----------------------------------|-------------------|--------|----------
id                               | uuid              |   Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622     | kyllä
nimi                             | character varying |   Voidaan käyttää esim. yleiskaavan nimeä, jos taulun rivit halutaan erotella toisistaan     | kyllä
lyhenne                          | character varying |   Voidaan käyttää nimen lyhennettä     |
paivays                          | date              |   Voidaan käyttää tallentamaan luonti / muokkaus päivämäärä     |
spesifinen_referenssi            | character varying |   Voidaan käyttää antamaan viite kaavadokumentille     |
kartta_dokumentin_uri            | character varying |  [INSPIRE:n Official Documentation](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10574)-taulusta      |
selostus_dokumentin_uri          | character varying |   [INSPIRE:n Official Documentation](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10574)-taulusta     |
vaikutusarviointi_dokumentin_uri | character varying |  [INSPIRE:n Official Documentation](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action?objectDetailId=10574)-taulusta      |
id_yleiskaava                    | uuid              |   Vierasavain yk_yleiskaava.yleiskaava-tauluun, joka määrittelee yleiskaavan, johon kaavadokumentti-taulun rivi liityy     |