The HTTP Server in Burrow provides a convenient way to interact with both Burrow and the Kafka and Zookeeper clusters. Requests are simple HTTP calls (most of them are GET requests), and all responses are formatted as JSON.

##Error Responses
For bad requests, Burrow will return an appropriate HTTP status code in the 400 or 500 range. The response body will contain a JSON object with more detail on the particular error encountered:
```json
{
  "error": true,
  "message": "Detailed error message",
  "request": {
    "uri": "/path/to/request",
    "host": "responding.host.example.com",
    "cluster": "cluster name if used in request",
    "group": "group name if used in request",
    "topic": "topic name if used in request",
  }
}
```

##Request Endpoints
The table below lists all of the supported HTTP requests and links to a detailed page on each one that shows the request and response formats.

| Request | Method | URL Format |
| ------- | ------ | ---------- |
| [[Healthcheck|http-request-healthcheck]] | GET | /burrow/admin |
| [[List Clusters|http-request-list-clusters]] | GET | /v2/kafka |
| [[Kafka Cluster Detail|http-request-kafka-cluster-detail]] | GET | /v2/kafka/(cluster) |
| [[List Consumers|http-request-list-consumers]] | GET | /v2/kafka/(cluster)/consumer |
| [[Remove Consumer Group|http-request-remove-consumer-group]] | DELETE | /v2/kafka/(cluster)/consumer/(group) |
| [[List Consumer Topics|http-request-list-consumer-topics]] | GET | /v2/kafka/(cluster)/consumer/(group)/topic |
| [[Consumer Topic Detail|http-request-consumer-topic-detail]] | GET | /v2/kafka/(cluster)/consumer/(group)/topic/(topic) |
| [[Consumer Group Status|http-request-consumer-group-status]] | GET | /v2/kafka/(cluster)/consumer/(group)/status /v2/kafka/(cluster)/consumer/(group)/lag |
| [[List Cluster Topics|http-request-list-cluster-topics]] | GET | /v2/kafka/(cluster)/topic |
| [[Cluster Topic Detail|http-request-cluster-topic-detail]] | GET | /v2/kafka/(cluster)/topic/(topic) |
| [[List Clusters|http-request-list-clusters]] | GET | /v2/zookeeper |
