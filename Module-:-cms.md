## SQL migrations
```sql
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
  id bigint(20) NOT NULL,
  uuid varchar(255) DEFAULT NULL,
  content longtext NOT NULL,
  creation_date datetime DEFAULT NULL,
  source varchar(255) DEFAULT NULL,
  article_id bigint(20) NOT NULL,
  author_id bigint(20) NOT NULL
)
CREATE TABLE comment (
  id bigint(20) NOT NULL AUTO_INCREMENt,
  uuid varchar(255) DEFAULT NULL,
  content longtext NOT NULL,
  creation_date datetime DEFAULT NULL,
  author_id bigint(20) NOT NULL
);
```