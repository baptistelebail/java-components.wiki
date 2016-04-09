## SQL migrations
```sql
CREATE TABLE account(
    id BIGINT PRIMARY KEY AUTO_INCREMENT, 
    email VARCHAR(255) NOT NULL UNIQUE,
    username VARCHAR(255) NOT NULL UNIQUE, 
    password VARCHAR(255) NOT NULL,
    token VARCHAR(128) NOT NULL,
    signup_date DATETIME,
    enabled BOOLEAN NOT NULL DEFAULT FALSE
); 

CREATE TABLE user_(
    id BIGINT PRIMARY KEY AUTO_INCREMENT, 
    account_id BIGINT NOT NULL,
    UNIQUE(account_id),
    FOREIGN KEY (account_id) REFERENCES account(id)
);

CREATE TABLE permission(
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    label VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE account_permission(
    id BIGINT PRIMARY KEY,
    account_id BIGINT NOT NULL,
    permission_id BIGINT NOT NULL,
    UNIQUE(account_id, permission_id),
    FOREIGN KEY (account_id) REFERENCES account(id),
    FOREIGN KEY (permission_id) REFERENCES permission(id)
);

CREATE INDEX index_user_account_id ON user_(account_id);
CREATE INDEX index_accountpermission_account_id ON account_permission(account_id);
CREATE INDEX index_accountpermission_permission_id ON account_permission(permission_id);

INSERT INTO permission(label) VALUES
('ROLE_ADMIN'),
('ROLE_USER');
```