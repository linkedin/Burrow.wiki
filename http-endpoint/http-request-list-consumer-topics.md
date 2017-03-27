### Name
List Consumer Topics

### Usage
This endpoint returns a list of the topics consumed by the specified consumer group in the specified Kafka cluster. Note that this may not be a complete list of topics - it is just the topics that Burrow is aware of from offset commits.

### URL path
GET /v2/kafka/(cluster)/consumer/(group)/topic

### Parameters
| Name | Format | Description |
| ---- | ------ | ----------- |
| cluster | string | The name of a Kafka cluster, as returned by the [[List Clusters|http-request-list-clusters]] request. |
| group | string | The name of a Kafka consumer group, as returned by the [[List Consumers|http-request-list-consumers]] request. |


### Response
The response contains a `topics` key whose value is a list of topic names:
```json
{
  "error": false,
  "message": "consumer topic list returned",
  "topics": [
    "topicA",
    "topicB"
  ],
  "request": {
    "uri": "/v2/kafka/clustername/consumer/groupname/topic",
    "host": "responding.host.example.com",
    "cluster": "clustername",
    "group": "groupname",
    "topic": "",
  }
}
```

### Possible errors
* Cluster Not Found
  If an unknown cluster name is provided, a 404 error will be returned with a JSON response body.
* Group Not Found
  If an unknown consumer group name is provided, a 404 error will be returned with a JSON response body.
* JSON Encoding Error
  If there is a failure encoding the JSON response, a 500 error will be returned with a JSON response body.

