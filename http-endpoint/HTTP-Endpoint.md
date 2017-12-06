The HTTP Server in Burrow provides a convenient way to interact with both Burrow and the Kafka and Zookeeper clusters. Requests are simple HTTP calls (most of them are GET requests), and all responses are formatted as JSON.

## Error Responses

For bad requests, Burrow will return an appropriate HTTP status code in the 400 or 500 range. The response body will contain a JSON object with more detail on the particular error encountered:
```json
{
  "error": true,
  "message": "Detailed error message",
  "request": {
    "uri": "/path/to/request",
    "host": "responding.host.example.com",
  }
}
```

## Request Endpoints

The table below lists all of the supported HTTP requests and links to a detailed page on each one that shows the request and response formats.

| Request | Method | URL Format |
| ------- | ------ | ---------- |
| [[Healthcheck\|http-request-healthcheck]] | GET | /burrow/admin |
| [[List Clusters\|http-request-list-clusters]] | GET | /v3/kafka |
| [[Kafka Cluster Detail\|http-request-kafka-cluster-detail]] | GET | /v3/kafka/(cluster) |
| [[List Consumers\|http-request-list-consumers]] | GET | /v3/kafka/(cluster)/consumer |
| [[List Cluster Topics\|http-request-list-cluster-topics]] | GET | /v3/kafka/(cluster)/topic |
| [[Get Consumer Detail\|http-request-get-consumer-detail]] | GET | /v3/kafka/(cluster)/consumer/(group) |
| [[Consumer Group Status\|http-request-consumer-group-status]] | GET | /v3/kafka/(cluster)/consumer/(group)/status /v3/kafka/(cluster)/consumer/(group)/lag |
| [[Remove Consumer Group\|http-request-remove-consumer-group]] | DELETE | /v3/kafka/(cluster)/consumer/(group) |
| [[Get Topic Detail\|http-request-get-topic-detail]] | GET | /v3/kafka/(cluster)/topic/(topic) |
| [[Get General Config\|http-request-get-general-config]] | GET | /v3/config |
| [[List Cluster Modules\|http-request-list-cluster-modules]] | GET | /v3/config/cluster |
| [[Get Cluster Module Config\|http-request-get-cluster-module-config]] | GET | /v3/config/cluster/(name) |
| [[List Consumer Modules\|http-request-list-consumer-modules]] | GET | /v3/config/consumer |
| [[Get Consumer Module Config\|http-request-get-consumer-module-config]] | GET | /v3/config/consumer/(name) |
| [[List Notifier Modules\|http-request-list-notifier-modules]] | GET | /v3/config/notifier |
| [[Get Notifier Module Config\|http-request-get-notifier-module-config]] | GET | /v3/config/notifier/(name) |
| [[List Evaluator Modules\|http-request-list-evaluator-modules]] | GET | /v3/config/evaluator |
| [[Get Evaluator Module Config\|http-request-get-evaluator-module-config]] | GET | /v3/config/evaluator/(name) |
| [[List Storage Modules\|http-request-list-storage-modules]] | GET | /v3/config/storage |
| [[Get Storage Module Config\|http-request-get-storage-module-config]] | GET | /v3/config/storage/(name) |
| [[Get Log Level\|http-request-get-log-level]] | GET | /v3/admin/loglevel |
| [[Set Log Level\|http-request-set-log-level]] | POST | /v3/admin/loglevel |
