# Jitsu Bulker, stream mode: an event is lost if Bulker dies while the database is unreachable

Bulker commits the Kafka offset of an event that it is still writing. If Bulker is killed at that moment, the event is
not in the database and is not read again.

Uses the official image `jitsucom/bulker:2.15.0-beta.159`, Kafka 4.2.1 and PostgreSQL 17.12. You need Docker with
Compose. All passwords are made up. Run the commands in this folder, on any operating system.

## 1. Start, and send three events

```sh
docker compose up --detach --wait
docker compose exec -T bulker curl -s -H "Authorization: Bearer synthetic" --data "@/events/1.json" "http://localhost:3042/post/pg?tableName=events"
docker compose exec -T bulker curl -s -H "Authorization: Bearer synthetic" --data "@/events/2.json" "http://localhost:3042/post/pg?tableName=events"
docker compose exec -T bulker curl -s -H "Authorization: Bearer synthetic" --data "@/events/3.json" "http://localhost:3042/post/pg?tableName=events"
```

Wait about 25 seconds. The table has three rows:

```sh
docker compose exec -T postgres psql -U postgres -c "SELECT id FROM events ORDER BY id"
```

## 2. Cut off the database and send a fourth event

```sh
docker network disconnect jitsu-repro_default jitsu-repro-postgres-1
docker compose exec -T bulker curl -s -H "Authorization: Bearer synthetic" --data "@/events/4.json" "http://localhost:3042/post/pg?tableName=events"
```

Wait about 12 seconds, then look at the consumer group:

```sh
docker compose exec -T kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group in.id.pg.m.stream.t.events
```

`CURRENT-OFFSET` is 4 and `LAG` is 0, although the fourth event cannot be in the database yet.

## 3. Kill Bulker, bring the database back, start Bulker again

```sh
docker compose kill bulker
docker network connect --ip 172.30.77.10 --alias postgres jitsu-repro_default jitsu-repro-postgres-1
docker compose start bulker
```

Wait about a minute and run the `SELECT` again. **`event-4` is missing**, and it is not in a retry or dead-letter topic.

## Control: the same without the kill

Start over with `docker compose down --volumes`. Repeat steps 1 and 2, then only run the `docker network connect` line.
`event-4` arrives.

## Clean up

```sh
docker compose down --volumes
```
