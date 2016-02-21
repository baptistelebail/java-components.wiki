## SQL migrations
```sql
CREATE TABLE  IF NOT EXISTS user(
    id BIGINT PRIMARY KEY AUTO_INCREMENT, 
    email VARCHAR(255) NOT NULL UNIQUE,
    username VARCHAR(255) NOT NULL UNIQUE, 
    password VARCHAR(255) NOT NULL,
    token VARCHAR(128) NOT NULL,
    signedup_date DATETIME,
    enabled BOOLEAN NOT NULL DEFAULT FALSE
); 

CREATE TABLE  IF NOT EXISTS permission(
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    label VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE user_permission(
    id BIGINT,
    user_id BIGINT NOT NULL,
    permission_id BIGINT NOT NULL,
    PRIMARY KEY(id),
    UNIQUE(user_id, permission_id),
    FOREIGN KEY (user_id) REFERENCES user(id),
    FOREIGN KEY (permission_id) REFERENCES permission(id)
);

INSERT INTO permission(label) VALUES
('ROLE_ADMIN'),    
('ROLE_USER'); 
```