### Name
Consumer Topic Detail

### Usage
This endpoint returns the most recent offsets for each partition in the specified topic, as committed by the specified consumer group.

### URL path
GET /v2/kafka/(cluster)/consumer/(group)/topic/(topic)

### Parameters
| Name | Format | Description |
| ---- | ------ | ----------- |
| cluster | string | The name of a Kafka cluster, as returned by the [[List Clusters|http-request-list-clusters]] request. |
| group | string | The name of a Kafka consumer group, as returned by the [[List Consumers|http-request-list-consumers]] request. |
| topic | string | The name of a Kafka topic consumed by the group, as returned by the [[List Consumer Topics|http-request-list-consumer-topics]] request. |


### Response
The response contains an `offsets` key whose value is a list of partition offsets:
```json
{
  "error": false,
  "message": "consumer topic offsets returned",
  "offsets": [
    2290903,
    2898892,
    3902933,
    2328823
  ],
  "request": {
    "uri": "/v2/kafka/clustername/consumer/groupname/topic/topicname",
    "host": "responding.host.example.com",
    "cluster": "clustername",
    "group": "groupname",
    "topic": "topicname",
  }
}
```

### Possible errors
* Cluster Not Found
  If an unknown cluster name is provided, a 404 error will be returned with a JSON response body.
* Group Not Found
  If an unknown consumer group name is provided, a 404 error will be returned with a JSON response body.
* Topic Not Found
  If a topic name is provided that is not consumed by the group, a 404 error will be returned with a JSON response body.
* JSON Encoding Error
  If there is a failure encoding the JSON response, a 500 error will be returned with a JSON response body.

