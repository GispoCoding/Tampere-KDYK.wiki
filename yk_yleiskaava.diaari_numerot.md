Diaarinumero on yleiskaavan virallinen diaariointinumero. Yleiskaavalla voi olla yksi tai useampia diaarinumeroita. Ensimmäinen diaarinumero päivitetään tietokantaan viimeistään kaavan tullessa vireille, mahdolliset muut diaarinumerot sitä mukaa kun niitä kaavalle lisätään. Diaarinumero TRE:4926/10.02.01/2014 päivitetään tietokantaan muodossa TRE+1404926 eli siten, että tietokantaan vietävän diaarinumeron numerosarja on aina seitsemän merkkiä pitkä ja alkaa vuosiluvun kahdella viimeisellä numerolla (esimerkissä 14), jonka jälkeen lisätään tarvittava määrä nollia, mikäli asian numero (esimerkissä nelinumeroinen 4926) on lyhyempi kuin viisi merkkiä. 

Sarake     |      Tyyppi       | Kuvaus | Vaadittu
---------------|-------------------|--------|----------
id            | uuid              |  Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622      | kyllä
nro           | character varying |  Diaarinumero      |
pvm           | date              |  Diaarinumeron luontipäivämäärä      |
id_yleiskaava | uuid              |  Vierasavain yk_yleiskaava.yleiskaava-tauluun, joka määrittelee yleiskaavan, johon diaari_numerot-taulun rivi liityy      |