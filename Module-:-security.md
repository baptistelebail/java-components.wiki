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
CREATE INDEX idx_account_creation_date ON account (creation_date);

CREATE TABLE permission (
    id VARCHAR(36) NOT NULL,
    name VARCHAR(255) NOT NULL
);

ALTER TABLE permission ADD PRIMARY KEY (id);

CREATE TABLE account_permission (
    account_id VARCHAR(36) NOT NULL,
    permission_id VARCHAR(36) NOT NULL
);

ALTER TABLE account_permission ADD PRIMARY KEY (account_id, permission_id);
ALTER TABLE account_permission ADD CONSTRAINT fk_account_permission_account_id FOREIGN KEY (account_id) REFERENCES account (id);
ALTER TABLE account_permission ADD CONSTRAINT fk_account_permission_permission_id FOREIGN KEY (permission_id) REFERENCES permission (id);

-- Initial data
INSERT INTO permission(label) VALUES
('ADMIN'),
('USER'),
('MODERATOR');

INSERT INTO account(id, username, email, enabled, password, token, creation_date) VALUES
('BFKKNOMJ', 'admin', 'admin@daeliin.com', true, '$2a$10$ggIHKT/gYkYk0Bt2yP4xvOybahPn7GfSwC0T3fYhCzrZ9ta9LAYt6', 'b5e655641f1d05a415d5ea30d4fd25dcd03ea4a187c5d121d221454c03770f9f98101c206878b25697a79c924149da6802af8e97fbed4999c0dd838577590d9e', NOW());

INSERT INTO account_permission(account_id, permission_label) VALUES
('BFKKNOMJ', 'ADMIN');

```