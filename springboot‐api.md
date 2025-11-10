## Table `user`
```sql
CREATE TABLE user (
  user_id        BIGINT PRIMARY KEY AUTO_INCREMENT,
  email          VARCHAR(255) NOT NULL UNIQUE,
  password_hash  VARCHAR(255) NOT NULL,
  first_name     VARCHAR(100),
  last_name      VARCHAR(100),
  affiliation    VARCHAR(255),
  country        VARCHAR(100),
  category       VARCHAR(32)  NOT NULL DEFAULT 'other', -- student|academic|staff|other
  orcid          VARCHAR(50),
  is_email_verified BOOLEAN NOT NULL DEFAULT FALSE,
  created_at     TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at     TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CHECK (category IN ('student','academic','staff','other'))
) ENGINE=InnoDB;
```
## Reference:
1. https://hub.docker.com/r/zhamri/springboot-api