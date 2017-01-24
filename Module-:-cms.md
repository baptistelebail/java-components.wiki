## SQL migrations
```sql
-- Schema
CREATE TABLE article (
  id bigint(20) NOT NULL AUTO_INCREMENT,
  uuid varchar(255) DEFAULT NULL,
  content longtext NOT NULL,
  creation_date datetime DEFAULT NULL,
  description longtext NOT NULL,
  publication_date datetime DEFAULT NULL,
  published boolean NOT NULL,
  title varchar(255) NOT NULL,
  author_id bigint(20) NOT NULL,
  url_friendly_title varchar(255) NOT NULL
);    

CREATE TABLE news (
  id bigint(20) NOT NULL AUTO_INCREMENT,
  uuid varchar(255) DEFAULT NULL,
  content longtext NOT NULL,
  creation_date datetime DEFAULT NULL,
  source varchar(255) DEFAULT NULL,
  article_id bigint(20) NOT NULL,
  author_id bigint(20) NOT NULL
);

CREATE TABLE comment (
  id bigint(20) NOT NULL AUTO_INCREMENT,
  uuid varchar(255) DEFAULT NULL,
  content longtext NOT NULL,
  creation_date datetime DEFAULT NULL,
  author_id bigint(20) NOT NULL
);

-- Constraints
ALTER TABLE article 
ADD CONSTRAINT fk_article_author_id FOREIGN KEY (author_id) REFERENCES account (id);

ALTER TABLE news
ADD CONSTRAINT fk_news_article_id FOREIGN KEY (article_id) REFERENCES article (id),
ADD CONSTRAINT tk_news_author_id FOREIGN KEY (author_id) REFERENCES account (id);

ALTER TABLE comment
ADD CONSTRAINT fk_comment_author_id FOREIGN KEY (author_id) REFERENCES account (id);

-- Indexes
ALTER TABLE article
ADD PRIMARY KEY (id),
ADD UNIQUE KEY uk_article_uuid (uuid),
ADD KEY idx_article_author_id (author_id);

ALTER TABLE news
ADD PRIMARY KEY (id),
ADD UNIQUE KEY uk_news_uuid (uuid),
ADD KEY idx_news_article_id (article_id),
ADD KEY idx_news_author_id (author_id);

ALTER TABLE comment
ADD PRIMARY KEY (id),
ADD UNIQUE KEY uk_comment_uuid (uuid),
ADD KEY idx_comment_author_id (author_id);
```