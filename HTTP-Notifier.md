The HTTP notifier is used to send POST requests to an external endpoint, such as for a monitoring or notification system, on a specified interval whenever a consumer group is in a bad state. This notifier operates on all consumer groups in all clusters (excluding groups matched by the blacklist). Incidents of a consumer group going bad have a unique ID generated that is maintained until that group transitions back to a good state. This allows notification systems to handle incidents, rather than individual reports of consumer group status, if needed.

## Configuration
The configuration for the HTTP notifier is specified under a heading \[httpnotifier\]. This is where you configure the URL to connect to, as well as the templates to use for POST and DELETE request bodies. You can also specify extra fields that are provided to the template. An example HTTP notifier configuration looks like this:
```
[httpnotifier]
; HTTP request for opening alert
url=http://notification.server.example.com:9000/v1/alert
method=POST
template-post=config/default-http-post.tmpl

; HTTP request for closing alert
send-delete=true
url-delete=http://notification.server.example.com:9000/v1/alert
method-delete=DELETE
template-delete=config/default-http-delete.tmpl

; Other options
interval=60
extra=field1=custom information
extra=field2=special info to pass to template
post-threshold=2
timeout=5
keepalive=30
```

| Key | Value Type | Default Value | Description |
| --- | ---------- | ------------- | ----------- |
| url | url | (none) | The HTTP endpoint to connect to when opening alerts. |
| url-delete | url | same as url | The HTTP endpoint to connect to when closing alerts. When not specified, the value of `url` is used |
| interval | integer | (none) | The number of seconds between checking the consumer groups. This is also how often updates are sent to the HTTP endpoint. |
| extra | string=string | (none) | An extra field to be provided to the templates. The first string is the key, and the second is the value. They are separated by an = sign (no spaces). Multiple extra values can be provided. |
| post-threshold | int | 2 | The level at which to send HTTP notifier requests. 1, 2, 3 |
| method | http method | POST | HTTP method to use when opening alerts. |
| method-delete | http method | DELETE | HTTP method to use when closing alerts. |
| template-post | path to file | (none) | The location of the template to use for opening alerts. The path is relative to the directory Burrow is started in. |
| template-delete | path to file | (none) | The location of the template to use for closing alerts. If no template is provided, no closing requests are sent. The path is relative to the directory Burrow is started in. |
| timeout | integer | 0 | The number of seconds after which outbound HTTP requests will timeout. A value of zero means no timeout. |
| keepalive | integer | 0 | The number of seconds an outbound HTTP request will be kept open and reused for. A value of zero means no keepalive. |

## Request Templates
The request body that is sent is with each HTTP request is formatted according to the templates specified. A default template is provided as part of the Burrow distribution in the [[config/default-http-post.tmpl|Default-Template-for-HTTP-POST]] and [[config/default-http-delete.tmpl|Default-Template-for-HTTP-DELETE]] files. The template format is the standard [Golang text template](http://golang.org/pkg/text/template/). There are several good posts available on how to compose Golang templates:
* http://andlabs.lostsig.com/blog/2014/05/26/8/the-go-templates-post
* http://jan.newmarch.name/go/template/chapter-template.html
* http://golangtutorials.blogspot.com/2011/06/go-templates.html

The structure that is provided to the POST template is defined as follows:
```
struct {
    Cluster    string
    Group      string
    Id         string
    Extras     map[string]string
    Result     *ConsumerGroupStatus
    JsonEncode func(interface{}) string
}
```
The Extras field is a map of the extra keys provided in the configuration. The JsonEncode field is a special function which can be used to return the JSON encoding of any item passed to it within the template. It is called like this:
```
{{call .JsonEncode .Result.Partitions}}
```

The structure that is provided to the DELETE template is defined as follows:
```
struct {
    Cluster string
    Group   string
    Id      string
    Extras  map[string]string
}
```

Here are the structures that are used to build the ConsumerGroupStatus objects:
```
type ConsumerOffset struct {
    Offset     int64
    Timestamp  int64
    Lag        int64
}
type PartitionStatus struct {
    Topic      string
    Partition  int32
    Status     StatusConstant
    Start      ConsumerOffset
    End        ConsumerOffset
}
type ConsumerGroupStatus struct {
    Cluster    string
    Group      string
    Status     StatusConstant
    Complete   bool
    Partitions []*PartitionStatus
}
```

The StatusConstant type is an integer enum, and if you call the String() method on it (like {{.Status.String}}), you will get a text representation. You can also reference the integer values in the offsets_store.go file.

## Implementation
A timer is set up inside Burrow to fire every _interval_ seconds. When the timer fires, all consumer groups in all Kafka clusters are enumerated and the current status is requested for each group. For each group that is not in an OK state, a unique ID is generated (if it does not already exist) and a POST request is generated for that group. For each group that is in an OK state, a check is performed as to whether or not an ID exists for that group currently. If it does, the ID is removed (as the group has transitioned to OK). If the DELETE template is specified, a DELETE request is generated for that group.