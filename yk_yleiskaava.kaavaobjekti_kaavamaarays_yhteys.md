Connects zoning elements/supplementary regulations/other objects to the regulations. There can be many to many connections and therefore this table is needed.

Column      | Type | Description | Nullable | Default
-----------------|------|-----------|----------|---------
id              | uuid | e.g. 0079e638-2bb0-ee48-a15d-e560e3720622          | not null |
id_kaavaobjekti | uuid | Foreign key that identifies the zoning element/supplementary regulation/other object that is in relation with the regulation identified with the id_kaavamaarays foreign key       |          |
id_kaavamaarays | uuid | Foreign key that identifies the regulation that is in relation with the zoning element/supplementary regulation/other object identified with the id_kaavaobjekti foreign key          |          |
