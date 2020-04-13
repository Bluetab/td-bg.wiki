```yaml
version: "3.4"

services:
  postgres:
    image: postgres:9.6.10-alpine
    restart: always
    environment:
      POSTGRES_PASSWORD: postgres
      PGDATA: /var/lib/postgresql/data/pgdata
    ports:
      - "5432:5432/tcp"
    volumes:
      - "./data/postgres/data:/var/lib/postgresql/data"
    healthcheck:
      test: echo "SELECT 1" | psql --username postgres --quiet --no-align --tuples-only | grep -q 1 || exit 1
      interval: 60s
      timeout: 5s
      retries: 3
      start_period: 10s

  redis:
    image: library/redis:5.0-alpine
    command: redis-server --appendonly yes
    ports:
      - "6379:6379/tcp"
    volumes:
      - "/data"
    healthcheck:
      test: redis-cli -h localhost ping | grep -q PONG || exit 1
      interval: 60s
      timeout: 5s
      retries: 3
      start_period: 10s

  elastic:
    image: docker.elastic.co/elasticsearch/elasticsearch-oss:6.2.4
    environment:
      - cluster.name=truedat
      - bootstrap.memory_lock=true
    ports:
      - "9200:9200/tcp"
    volumes:
      - "./data/elastic/data:/usr/share/elasticsearch/data"
    ulimits:
      memlock:
        soft: -1
        hard: -1
      nofile:
        soft: 65536
        hard: 65536
    healthcheck:
      test: curl --silent http://localhost:9200/_cat/health?h=status | grep -q -E green\|yellow || exit 1
      interval: 60s
      timeout: 5s
      retries: 3
      start_period: 10s
```