# Démo SIEM — Elasticsearch + Kibana

Collecte et corrélation de **logs de sécurité** (brute force SSH, scans de
ports, beacon C2, injection SQL) avec Elasticsearch 8.13 et Kibana 8.13 —
**61 événements** prêts à analyser.

## Prérequis

- Docker 20.10+ et Docker Compose v2 (`docker compose version`)
- ~2 Go de RAM libres (Elasticsearch)

## Démarrage rapide

```bash
git clone https://github.com/Maminirina01cinthia/siem-demo.git
cd siem-demo
docker compose up -d
```

Attendre ~40 s (Kibana démarre après Elasticsearch).

## Injection des événements

```bash
curl -X POST "http://localhost:9200/_bulk" \
  -H "Content-Type: application/x-ndjson" \
  --data-binary @bulk.ndjson
```

Réponse attendue : `"errors": false`.

## Accès

| Service | URL |
|---|---|
| Kibana (Discover) | http://localhost:5601 |
| Elasticsearch | http://localhost:9200 |

## Analyser les événements dans Kibana

1. Ouvrir http://localhost:5601 (attente ~40 s au 1er lancement)
2. **Stack Management → Data Views → Create data view**
   - Name : `Événements de sécurité`
   - Index pattern : `logs-security.apmf*`
3. **Discover** → sélectionner la data view → 61 événements affichés

Colonnes utiles : `@timestamp`, `event.action`, `source.ip`,
`user.name`, `rule.name`, `event.severity`.

### Exemples de requêtes (KQL)

```
event.action : "ssh_failed_login"
source.ip : "185.220.101.42"
event.severity : >= 7
```

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `docker-compose.yml` | Elasticsearch + Kibana |
| `bulk.ndjson` | 61 événements de sécurité (index `logs-security.apmf`) |
| `dataview.id` | Identifiant de la data view (si recréation) |

## Commandes utiles

```bash
docker compose ps            # état
docker compose logs -f       # logs
docker compose down          # arrêter (les données persistent)
docker compose down -v       # arrêter + tout supprimer
```

## Dépannage

| Problème | Solution |
|---|---|
| Kibana ne démarre pas | `docker compose logs kibana` — Elasticsearch pas prêt : attendre |
| Bulk rejette les données | Vérifier que l'index existe : `curl localhost:9200/_cat/indices` |
| Port 9200/5601 occupé | Modifier `ports:` dans `docker-compose.yml` |
| Erreur disque (watermark) | Les seuils sont déjà à 97/98/99 % dans le compose |
| RAM insuffisante | Réduire `ES_JAVA_OPTS` à `-Xms256m -Xmx256m` |
