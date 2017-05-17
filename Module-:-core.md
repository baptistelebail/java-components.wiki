## i18n keys
`daeliin.application.init`

## SQL migrations
```sql
-- Schema
CREATE TABLE event_log (
    id VARCHAR(36) NOT NULL,
    creation_date DATETIME NOT NULL,
    description VARCHAR(255) NOT NULL
);

ALTER TABLE event_log ADD PRIMARY KEY (id);
CREATE INDEX idx_event_log_creation_date ON event_log (creation_date);

CREATE TABLE country(
    code VARCHAR(2) NOT NULL,
    name VARCHAR(255) NOT NULL,
    creation_date DATETIME NOT NULL
);

ALTER TABLE country ADD PRIMARY KEY (code);
CREATE INDEX idx_country_name ON country (name);
```