# ELK-demo

# Security Log Monitoring Lab

A local Docker Compose lab that ships simulated attack logs through Filebeat to Elasticsearch, for searching in Kibana and connecting to Grafana.

```
logs/security.log -> Filebeat -> Elasticsearch -> Kibana / Grafana
```

## Stack

| Component | Version | Port |
|---|---|---|
| Elasticsearch | 8.14.1 | 9200 |
| Kibana | 8.14.1 | 5601 |
| Filebeat | 8.14.1 | - |
| Grafana Enterprise | latest | 3000 |

## Prerequisites

- Docker with the Compose plugin
- `docker-compose.yml` and `filebeat.yml` from this repository

## Run

```bash
git clone https://github.com/hrushikeshulawekar/ELK-demo.git
cd ELK-demo
mkdir -p logs
touch logs/security.log
docker compose up -d
docker compose ps
```

## Generate test events

Leave this running, and press Ctrl+C to stop.

```bash
while true; do
  echo "$(date) - IP: 192.168.1.50 - ATTACK: SQL-Injection-Attempt" >> logs/security.log
  sleep 2
  echo "$(date) - IP: 10.0.0.12 - ATTACK: XSS-Payload-Detected" >> logs/security.log
  sleep 2
done
```

## Kibana

Open http://localhost:5601, create a data view with index pattern `filebeat-*` and time field `@timestamp`, then view the events in Discover.

## Grafana

Open http://localhost:3000 (default login `admin` / `admin`) and add an Elasticsearch data source:

| Setting | Value |
|---|---|
| Name | elasticsearch |
| URL | http://elasticsearch:9200 |
| Default | On |
| Index | filebeat-* |
| Time field | @timestamp |

Click **Save & test**.

If an Elasticsearch data source already exists, list it and delete it first. Replace the password if you have changed it.

```bash
curl -s -u admin:admin http://localhost:3000/api/datasources | python3 -c '
import sys,json
for d in json.load(sys.stdin):
    print(d["name"], d["uid"], "DEFAULT:", d["isDefault"])
'

curl -X DELETE -u admin:admin \
  http://localhost:3000/api/datasources/uid/DATASOURCE_UID
```

## Stop

```bash
docker compose down
```

## Limitations

This is a lab, not a production setup. Elasticsearch security is disabled, ports are published on all host interfaces, and the events are simulated. Run it only on a trusted machine and network.

## Next steps

- Parse source IP and attack type into separate fields
- Build a Grafana dashboard
- Enable authentication and TLS
- Pin the Grafana version and add persistent volumes
