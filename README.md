# Démo SIEM — Elasticsearch + Kibana

Collecte et corrélation de logs de sécurité (brute force SSH, scans de ports,
beacon C2, injection SQL) avec Elasticsearch 8.13 et Kibana 8.13.

## Lancer la démo

```bash
docker network create siem-net 2>/dev/null || true

docker run -d --name siem-es --network siem-net \
  -e discovery.type=single-node -e xpack.security.enabled=false \
  -e "ES_JAVA_OPTS=-Xms512m -Xmx512m" \
  -e cluster.routing.allocation.disk.watermark.low=97% \
  -e cluster.routing.allocation.disk.watermark.high=98% \
  -e cluster.routing.allocation.disk.watermark.flood_stage=99% \
  -p 9200:9200 docker.elastic.co/elasticsearch/elasticsearch:8.13.4

docker run -d --name siem-kibana --network siem-net \
  -e ELASTICSEARCH_HOSTS=http://siem-es:9200 -p 5601:5601 \
  docker.elastic.co/kibana/kibana:8.13.4
```

Attendre ~40 s que Kibana démarre, puis :

1. Ouvrir http://localhost:5601
2. Créer la data view `logs-security.apmf*` (pattern `logs-security.apmf*`)
3. Injecter les événements :
   ```bash
   curl -X POST "http://localhost:9200/_bulk" -H "Content-Type: application/x-ndjson" \
     --data-binary @bulk.ndjson
   ```
4. Discover affiche 61 événements de sécurité

## Contenu

- `bulk.ndjson` — 61 événements de sécurité (index `logs-security.apmf`)
- `dataview.id` — identifiant de la data view Kibana créée

## Fichiers de démonstration du portfolio

Les captures PNG utilisées dans le portfolio sont dans `../captures/`.
