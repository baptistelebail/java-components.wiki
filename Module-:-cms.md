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
ADD CONSTRAINT FK3dg5w3lcj1rltfw61qpja9s9g FOREIGN KEY (author_id) REFERENCES account (id);

ALTER TABLE news
ADD CONSTRAINT FK7xsabljsveigvl9qmr77bd67y FOREIGN KEY (article_id) REFERENCES article (id),
ADD CONSTRAINT FKjts1u7qhfki6ma2pxu13thvjg FOREIGN KEY (author_id) REFERENCES account (id);

ALTER TABLE comment
ADD CONSTRAINT FKrv3ioi1asorsx190lfsdnkw19 FOREIGN KEY (author_id) REFERENCES account (id);

-- Indexes
ALTER TABLE article
ADD PRIMARY KEY (id),
ADD UNIQUE KEY UK_h2h64v7pemnpk4whr1fq9mtut (uuid),
ADD KEY FK3dg5w3lcj1rltfw61qpja9s9g (author_id);

ALTER TABLE news
ADD PRIMARY KEY (id),
ADD UNIQUE KEY UK_qaph957ypwlirctcv0vsg46p0 (uuid),
ADD KEY FK7xsabljsveigvl9qmr77bd67y (article_id),
ADD KEY FKjts1u7qhfki6ma2pxu13thvjg (author_id);

ALTER TABLE comment
ADD PRIMARY KEY (id),
ADD UNIQUE KEY UK_b0o8pssjh8xdbpydjp5ualue9 (uuid),
ADD KEY FKrv3ioi1asorsx190lfsdnkw19 (author_id);
```