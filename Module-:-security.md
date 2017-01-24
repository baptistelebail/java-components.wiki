## SQL migrations
```sql
-- Schema
CREATE TABLE account (
  id bigint(20) NOT NULL AUTO_INCREMENT,
  uuid varchar(255) DEFAULT NULL,
  email varchar(255) NOT NULL,
  enabled boolean NOT NULL DEFAULT FALSE,
  password varchar(255) DEFAULT NULL,
  signup_date datetime DEFAULT NULL,
  token varchar(255) DEFAULT NULL,
  username varchar(30) NOT NULL
);

CREATE TABLE permission (
  id bigint(20) NOT NULL AUTO_INCREMENT,
  uuid varchar(255) DEFAULT NULL,
  label varchar(255) NOT NULL
);

CREATE TABLE account_permission (
  id bigint(20) NOT NULL AUTO_INCREMENT,
  uuid varchar(255) DEFAULT NULL,
  account_id bigint(20) NOT NULL,
  permission_id bigint(20) NOT NULL
);

-- Constraints
ALTER TABLE account_permission
ADD CONSTRAINT fk_account_permission_permission_id FOREIGN KEY (permission_id) REFERENCES permission (id),
ADD CONSTRAINT fk_account_permission_account_id FOREIGN KEY (account_id) REFERENCES account (id);

-- Indexes
ALTER TABLE account
ADD PRIMARY KEY (id),
ADD UNIQUE KEY uk_account_email (email),
ADD UNIQUE KEY uk_account_username (username),
ADD UNIQUE KEY uk_account_uuid (uuid);

ALTER TABLE permission
ADD PRIMARY KEY (id),
ADD UNIQUE KEY uk_permission_label (label),
ADD UNIQUE KEY uk_permission_uuid (uuid);

ALTER TABLE account_permission
ADD PRIMARY KEY (id),
ADD UNIQUE KEY uk_account_permission_uuid (uuid),
ADD KEY idx_account_permission_account_id (account_id),
ADD KEY idx_account_permission_permission_id (permission_id);

-- Initial data
INSERT INTO account (id, uuid, email, enabled, password, signup_date, token, username) VALUES
(1, '39694106-6971-4279-a66a-d65cda25df02', 'admin@sample.com', true, '$2a$10$ggIHKT/gYkYk0Bt2yP4xvOybahPn7GfSwC0T3fYhCzrZ9ta9LAYt6', '2017-01-01 00:00:00', 'b5e655641f1d05a415d5ea30d4fd25dcd03ea4a187c5d121d221454c03770f9f98101c206878b25697a79c924149da6802af8e97fbed4999c0dd838577590d9e', 'admin');

INSERT INTO permission (id, uuid, label) VALUES
(1, '19694106-6971-4279-a66a-d65cda25df00', 'ADMIN'),
(2, '29694106-6971-4279-a66a-d65cda25df01', 'USER');

INSERT INTO account_permission (id, uuid, account_id, permission_id) VALUES
(1, '69694106-6971-4279-a66a-d65cda25df05', 1, 1);
```