Metatietokortti, jonka muoto ja sisältö on [JHS 158 Paikkatietoaineistojen ja -palveluiden metatiedot -suosituksen](http://www.jhs-suositukset.fi/suomi/jhs158) mukainen. 

Sarake                |      Tyyppi       | Kuvaus | Vaadittu
--------------------------------------|-------------------|--------|----------
id                                   | uuid              | Uniikki ID tietokannassa, esim. 0079e638-2bb0-ee48-a15d-e560e3720622       | kyllä
metatiedon_tunnistamistiedot         | character varying | "Metatietoa metatietodokumentista ja metatietoelementtejä, joiden kautta siirrytään muihin metatieto-osioihin"      |
resurssin_tunnistamistiedot          | character varying | "Resurssin (tietoaineisto tai palvelu) yksilöivät metatiedot ja tietoa muun muassa resurssin sisällöstä ja käyttötarkoituksesta"       |
tietosisalto                         | character varying | "Tietoaineiston kohdeluettelon ja paikkatietojakauman tietosisällön kuvailu"       |
sovellusskeeman_tiedot               | character varying |  "Tietoaineiston sovellusskeeman kuvailu"      |
sijaintitiedon_esitystapatiedot      | character varying |  "Sijaintitietojen ominaispiirteiden kuvailu"      |
vertausjarjestelman_tiedot           | character varying |  "Sijaintitietojen vertausjärjestelmän kuvailu"      |
laatutiedot                          | character varying |  "Tietoaineiston mitattavien ja kuvailtavien laatutekijöiden kuvailu ja mitattavien laatutulosten raportointi"      |
esitystapaluettelon_tiedot           | character varying |  "Esitystapaluettelon, jossa on määritelty tietoaineiston visuaalinen kuvaustekniikka, kuvailu"      |
rajoitustiedot                       | character varying |  "Resurssin saanti- ja käyttörajoitukset, jotka perustuvat lakiin tai muihin ehtoihin"      |
jakelutiedot                         | character varying |  "Tietoaineiston jakelusta vastaavan tahon ja jakelutapojen kuvailu"      |
yllapitotiedot                       | character varying |  "Tietoaineiston ja metatiedon ylläpitoa koskevien tietojen kuvailu"      |
kattavuustiedot                      | character varying |  "Sijainnillisen ja ajallisen kattavuuden kuvailu"      |
viitetiedot_ja_vastuullinen_osapuoli | character varying |  "Resurssin standardinmukaiset viitetiedot, mukaan lukien vastuullisen osapuolen kuvailu"      |
id_yleiskaava                        | uuid              |  Vierasavain yk_yleiskaava.yleiskaava-tauluun, joka määrittelee yleiskaavan, johon metatietokortti-taulun rivi liityy      |
