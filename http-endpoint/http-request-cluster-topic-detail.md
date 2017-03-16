### Name
Cluster Topic Detail

### Usage
This endpoint returns the HEAD offsets for each partition in the specified topic, as retrieved from the brokers. Note that these brokers may be up to the number of seconds old specified by the broker-offsets configuration parameter.

### URL path
GET /v2/kafka/(cluster)/topic/(topic)

### Parameters
| Name | Format | Description |
| ---- | ------ | ----------- |
| cluster | string | The name of a Kafka cluster, as returned by the [[List Clusters|http-request-list-clusters]] request. |
| topic | string | The name of a Kafka topic consumed by the group, as returned by the [[List Consumer Topics|http-request-list-consumer-topics]] request. |


### Response
The response contains an `offsets` key whose value is a list of partition offsets:
```json
{
  "error": false,
  "message": "broker topic offsets returned",
  "offsets": [
    2290903,
    2898892,
    3902933,
    2328823
  ],
  "request": {
    "uri": "/v2/kafka/clustername/topic/topicname",
    "host": "responding.host.example.com",
    "cluster": "clustername",
    "group": "",
    "topic": "topicname",
  }
}
```

### Possible errors
* Cluster Not Found
  If an unknown cluster name is provided, a 404 error will be returned with a JSON response body.
* Topic Not Found
  If an unknown topic name is provided, a 404 error will be returned with a JSON response body.
* JSON Encoding Error
  If there is a failure encoding the JSON response, a 500 error will be returned with a JSON response body.

