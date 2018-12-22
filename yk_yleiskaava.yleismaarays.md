Tiettyyn yleiskaavaan liittyvä yleismääräys.

Sarake         |      Tyyppi       | Kuvaus | Vaadittu
-----------------------|-------------------|--------|----------
id                    | uuid              |   Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622     | kyllä
kaavamaarays_otsikko                  | character varying |   Voidaan käyttää, jos yleismääräys halutaan nimetä     | 
maaraysteksti         | character varying |   Laillisesti sitova määräyksen teksti     | 
lahde                 | character varying |   [INSPIRE-direktiivin LegislationCitation-taulusta](http://inspire-regadmin.jrc.ec.europa.eu/dataspecification/ScopeObjectDetail.action;jsessionid=F013E34AFF74FB743F446441269864CD?objectDetailId=9615)     | 
kaavamaarays_url      | character varying |   Voidaan käyttää, jos kaavamääräys löytyy jonkin URL-osoitteen kautta. Esimerkiksi: https://www.tampere.fi/asuminen-ja-ymparisto/kaavoitus/yleiskaavoitus/voimassa-olevat-yleiskaavat/kantakaupungin-yleiskaava-2040/kartta-1.html#yhdyskuntarakenne   | 
lisatieto                | character varying |  Voidaan käyttää, jos halutaan tallentaa lisätietoa määräykseen liityen      | 
id_yleiskaava         | uuid              |   Vierasavain yk_yleiskaava.yleiskaava-tauluun, joka määrittelee yleiskaavan, johon tämä yleismääräys-taulun rivi liityy     | 
