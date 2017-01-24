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
ADD CONSTRAINT FK4pl4ktiq7hgfchxntsjyj4uco FOREIGN KEY (permission_id) REFERENCES permission (id),
ADD CONSTRAINT FKcd0ncle1mucnx6xouis6glo94 FOREIGN KEY (account_id) REFERENCES account (id);

-- Indexes
ALTER TABLE account
ADD PRIMARY KEY (id),
ADD UNIQUE KEY UK_q0uja26qgu1atulenwup9rxyr (email),
ADD UNIQUE KEY UK_gex1lmaqpg0ir5g1f5eftyaa1 (username),
ADD UNIQUE KEY UK_frnp5g2qs47uu764ln1rymxur (uuid);

ALTER TABLE permission
ADD PRIMARY KEY (id),
ADD UNIQUE KEY UK_aoqbnt5t16idntgpiba72acn2 (label),
ADD UNIQUE KEY UK_demnsbulyf6plpowb2cfn1gen (uuid);

ALTER TABLE account_permission
ADD PRIMARY KEY (id),
ADD UNIQUE KEY UK_k5xghwbps2yimmi8wy1sb4kif (uuid),
ADD KEY FKcd0ncle1mucnx6xouis6glo94 (account_id),
ADD KEY FK4pl4ktiq7hgfchxntsjyj4uco (permission_id);

-- Initial data
INSERT INTO account (id, uuid, email, enabled, password, signup_date, token, username) VALUES
(1, '39694106-6971-4279-a66a-d65cda25df02', 'admin@sample.com', true, '$2a$10$ggIHKT/gYkYk0Bt2yP4xvOybahPn7GfSwC0T3fYhCzrZ9ta9LAYt6', '2017-01-01 00:00:00', 'b5e655641f1d05a415d5ea30d4fd25dcd03ea4a187c5d121d221454c03770f9f98101c206878b25697a79c924149da6802af8e97fbed4999c0dd838577590d9e', 'admin');

INSERT INTO permission (id, uuid, label) VALUES
(1, '19694106-6971-4279-a66a-d65cda25df00', 'ADMIN'),
(2, '29694106-6971-4279-a66a-d65cda25df01', 'USER');

INSERT INTO account_permission (id, uuid, account_id, permission_id) VALUES
(1, '69694106-6971-4279-a66a-d65cda25df05', 1, 1);
```