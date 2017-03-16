### Name
Kafka Cluster Detail

### Usage
This endpoint returns detailed information about a single cluster, specified in the URL. This will include a list of the brokers and zookeepers that Burrow is aware of.

### URL path
GET /v2/kafka/(cluster)

### Parameters
| Name | Format | Description |
| ---- | ------ | ----------- |
| cluster | string | The name of a Kafka cluster, as returned by the [[List Clusters|http-request-list-clusters]] request. |

### Response
The response contains a `cluster` key whose value is an object:
```json
{
  "error": false,
  "message": "cluster detail returned",
  "cluster": {
    "brokers": [
      "kafka01.example.com",
      "kafka02.example.com",
      "kafka03.example.com",
      "kafka04.example.com",
      "kafka05.example.com"
    ],
    "zookeepers": [
      "zkhost01.example.com",
      "zkhost02.example.com",
      "zkhost03.example.com",
    ],
    "broker_port": 10251,
    "zookeeper_port": 2181,
    "offsets_topic": "__consumer_offsets"
  },
  "request": {
    "uri": "/v2/kafka/clustername",
    "host": "responding.host.example.com",
    "cluster": "clustername",
    "group": "",
    "topic": "",
  }
}
```

### Possible errors
* Cluster Not Found
  If an unknown cluster name is provided, a 404 error will be returned with a JSON response body.
* JSON Encoding Error
  If there is a failure encoding the JSON response, a 500 error will be returned with a JSON response body.

