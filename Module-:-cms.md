## i18n keys

## SQL migrations
```sql
-- Schema
CREATE TABLE article(
    id VARCHAR(36) NOT NULL,
    creation_date DATETIME NOT NULL,
    author_id VARCHAR(36) NOT NULL,
    title VARCHAR(255) NOT NULL,
    url_friendly_title VARCHAR(255) NOT NULL,
    description VARCHAR(500) NOT NULL,
    content VARCHAR(5000),
    publication_date DATETIME,
    published BOOLEAN NOT NULL DEFAULT FALSE
);

ALTER TABLE article ADD PRIMARY KEY (id);
ALTER TABLE article ADD CONSTRAINT fk_article_account_id FOREIGN KEY (author_id) REFERENCES account (id);
ALTER TABLE article ADD INDEX idx_article_creation_date (creation_date);
ALTER TABLE article ADD INDEX idx_article_publication_date (publication_date);

CREATE TABLE news(
    id VARCHAR(36) NOT NULL,
    creation_date DATETIME NOT NULL,
    article_id VARCHAR(36) NOT NULL,
    author_id VARCHAR(36) NOT NULL,
    content VARCHAR(500) NOT NULL,
    source VARCHAR(500)
);

ALTER TABLE news ADD PRIMARY KEY (id);
ALTER TABLE news ADD CONSTRAINT fk_news_article_id FOREIGN KEY (article_id) REFERENCES article (id);
ALTER TABLE news ADD CONSTRAINT fk_news_account_id FOREIGN KEY (author_id) REFERENCES account (id);
```