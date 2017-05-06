## i18n keys

## SQL migrations
```sql
-- Schema
CREATE TABLE account (
    id VARCHAR(36) NOT NULL,
    username VARCHAR(30) NOT NULL,
    email VARCHAR(255) NOT NULL,
    enabled BOOLEAN NOT NULL DEFAULT FALSE,
    password VARCHAR(255) NOT NULL,
    token VARCHAR(255) NOT NULL,
    creation_date DATETIME NOT NULL
);

ALTER TABLE account ADD PRIMARY KEY (id);
ALTER TABLE account ADD CONSTRAINT uk_account_username UNIQUE (username);
ALTER TABLE account ADD CONSTRAINT uk_account_email UNIQUE (email);
ALTER TABLE account ADD INDEX idx_account_creation_date (creation_date);

CREATE TABLE permission (
    label VARCHAR(255) NOT NULL
);

ALTER TABLE permission ADD PRIMARY KEY (label);

CREATE TABLE account_permission (
    account_id VARCHAR(36) NOT NULL,
    permission_label VARCHAR(255) NOT NULL
);

ALTER TABLE account_permission ADD PRIMARY KEY (account_id, permission_label);
ALTER TABLE account_permission ADD CONSTRAINT fk_account_permission_account_id FOREIGN KEY (account_id) REFERENCES account (id);
ALTER TABLE account_permission ADD CONSTRAINT fk_account_permission_permission_label FOREIGN KEY (permission_label) REFERENCES permission (label);

-- Initial data
INSERT INTO account (id, uuid, email, enabled, password, signup_date, token, username) VALUES
(1, UUID(), 'admin@sample.com', true, '$2a$10$ggIHKT/gYkYk0Bt2yP4xvOybahPn7GfSwC0T3fYhCzrZ9ta9LAYt6', '2017-01-01 00:00:00', 'b5e655641f1d05a415d5ea30d4fd25dcd03ea4a187c5d121d221454c03770f9f98101c206878b25697a79c924149da6802af8e97fbed4999c0dd838577590d9e', 'admin');

INSERT INTO permission (id, uuid, label) VALUES
(1, UUID(), 'ADMIN'),
(2, UUID(), 'USER');

INSERT INTO account_permission (id, uuid, account_id, permission_id) VALUES
(1, UUID(), 1, 1);
```