Each row is a regulation for a spatial plan object or objects.

Column         |       Type        | Description | Nullable | Default
-----------------------|-------------------|-----------|----------|---------
id                    | uuid              | e.g. 0079e638-2bb0-ee48-a15d-e560e3720622          | not null |
nimi                  | character varying | Should be name for the regulation. May be used at least when importing existing data.          |          |
lyhenne               | character varying | Regulation name abbreviation. May be used at least when importing existing data.          |          |
maaraysteksti         | character varying | Regulation text. May be used at least when importing existing data.          |          |
kuvaus                | character varying | Description. May be used at least when importing existing data.          |          |
diaari_nro            | character varying | Diary number that is given in a planning process meeting          |          |
voimaantulopvm        | date              | Date entered into force. From INSPIRE          |          |
kumoamispvm           | date              | Date repealed. From INSPIRE          |          |
taso                  | character varying | Level. From INSPIRE          |          |
viite                 | character varying | Journal citation. From INSPIRE          |          |
paivays               | date              | Date. From INSPIRE         |          |
linkki                | character varying | Link. From INSPIRE          |          |
spesifinen_referenssi | character varying | Specific reference. From INSPIRE          |          |
kaavamaarays_url      | character varying | An URL where the regulation is described. May be used at least when importing existing data.          |          |
huomio                | character varying | A note. May be used at least when importing existing data.          |          |
