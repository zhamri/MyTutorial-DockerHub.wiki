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

## Docker Compose File
docker-compose.prod.yml
```yml
version: "3.9"

services:
  zhamri-cms-api:
    image: zhamri/springboot-api:0.0.1
    container_name: springboot-api-prod
    ports:
      - "8080:8080"                          # host:container
    environment:
      SPRING_PROFILES_ACTIVE: prod

      # MySQL on Mac host (container -> host)
      # If your MySQL doesn't use SSL (common on local Mac):
      DB_URL: jdbc:mysql://host.docker.internal:3306/cmsdb?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
      # If you enable SSL later, switch to:
      # DB_URL: jdbc:mysql://host.docker.internal:3306/cmsdb?useSSL=true&requireSSL=true&serverTimezone=UTC

      DB_USERID: ${ZHAMRI_DB_USER}
      DB_PASSWORD: ${ZHAMRI_DB_PASSWORD}
      DB_DRIVER: com.mysql.cj.jdbc.Driver
      DB_DIALECT: org.hibernate.dialect.MySQLDialect
    env_file:
      - .env

    # Healthcheck (requires Actuator health exposed in prod)
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:8080/actuator/health | grep -q '\"status\":\"UP\"'"]
      interval: 10s
      timeout: 5s
      retries: 12

    restart: unless-stopped
```

## How to test
1. http://localhost:8080/zhamri
2. http://localhost:8080/users

## Reference:
1. https://hub.docker.com/r/zhamri/springboot-api