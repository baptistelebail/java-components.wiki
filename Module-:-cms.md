## SQL migrations
```sql
CREATE TABLE IF NOT EXISTS article(
    id BIGINT NOT NULL AUTO_INCREMENT,
    author_id BIGINT NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    content TEXT NOT NULL,
    datetime_created DATETIME NOT NULL,
    datetime_published DATETIME,
    published BOOLEAN NOT NULL DEFAULT FALSE,
    PRIMARY KEY (id),
    FOREIGN KEY (author_id) REFERENCES user(id) 
);

CREATE TABLE IF NOT EXISTS post(
    id BIGINT NOT NULL AUTO_INCREMENT,
    datetime_created DATETIME NOT NULL,
    datetime_posted DATETIME,
    posted BOOLEAN NOT NULL DEFAULT FALSE,
    PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS news(
    id BIGINT NOT NULL AUTO_INCREMENT,
    author_id BIGINT NOT NULL,
    content TEXT NOT NULL,
    datetime_added DATETIME NOT NULL,
    post_id BIGINT NOT NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (post_id) REFERENCES post(id);
);

CREATE TABLE IF NOT EXISTS comment(
    id BIGINT NOT NULL AUTO_INCREMENT,
    author_id BIGINT NOT NULL,
    content TEXT NOT NULL,
    datetime_added DATETIME NOT NULL,
    article_id BIGINT,
    post_id BIGINT,
    PRIMARY KEY (id),
    FOREIGN KEY (author_id) REFERENCES user(id), 
    FOREIGN KEY (article_id) REFERENCES article(id), 
    FOREIGN KEY (post_id) REFERENCES post(id)
);

INSERT INTO permission(label) VALUES
('ROLE_MODERATOR'),    
```