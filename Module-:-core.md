## SQL migrations
```sql
-- Schema
CREATE TABLE event_log (
  `id` bigint(20) NOT NULL PRIMARY KEY AUTO_INCREMENT,
  `uuid` varchar(255) NOT NULL,
  `creation_date` datetime NOT NULL,
  `description_key` varchar(255) NOT NULL
);

-- Indexes
ALTER TABLE event_log
ADD UNIQUE KEY uk_event_log_uuid (uuid);
```