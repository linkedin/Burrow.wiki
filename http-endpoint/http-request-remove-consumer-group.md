### Name
Remove Consumer Group

### Usage
This endpoint removes the offsets for a single consumer group from a cluster. This is useful in the case where the topic list for a consumer has changed, and
Burrow believes the consumer is consuming topics that it no longer is. The consumer group will be removed, but it will automatically be repopulated if the
consumer is continuing to commit offsets.

### URL path
DELETE /v2/kafka/(cluster)/consumer/(group)

### Parameters
| Name | Format | Description |
| ---- | ------ | ----------- |
| cluster | string | The name of a Kafka cluster, as returned by the [[List Clusters|http-request-list-clusters]] request. |
| group | string | The name of a Kafka consumer group, as returned by the [[List Consumers|http-request-list-consumers]] request. |


### Response
The response is either a 404 if the consumer group is unknown, or a 200 otherwise:
```json
{
  "error": false,
  "message": "consumer group removed",
  "result": {},
  "request": {
    "uri": "/v2/kafka/clustername/consumer/groupname",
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

