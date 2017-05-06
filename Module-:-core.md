## SQL migrations
```sql
-- Schema
CREATE TABLE country(
    code VARCHAR(2) NOT NULL,
    name VARCHAR(255) NOT NULL,
    creation_date DATETIME NOT NULL
);

ALTER TABLE country ADD PRIMARY KEY (code);
ALTER TABLE country ADD INDEX idx_country_name (name);

CREATE TABLE event_log (
    id VARCHAR(36) NOT NULL,
    creation_date DATETIME NOT NULL,
    description_key VARCHAR(255) NOT NULL
);

ALTER TABLE event_log ADD PRIMARY KEY (id);
ALTER TABLE event_log ADD INDEX idx_event_log_creation_date (creation_date);

--- Data
INSERT INTO event_log(id, creation_date, description_key) VALUES
('IBAECZ0I', NOW(), 'daeliin.application.init');

```