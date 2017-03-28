The email notifier is used to send out emails to a specified address whenever a consumer group is in a bad state. Multiple groups can be configured for a single email address, and the interval to check the status on (and send out emails on) is configurable per email address.

## Configuration
### SMTP Configuration
Before configuring any email notifiers, you must have the \[smtp\] section configured in your Burrow configuration file. This section specifies how to talk to your SMTP server for sending email, and what template to use for formatting the messages. A sample SMTP configuration looks like this:
```
[smtp]
server=mailserver.example.com
port=25a
auth-type=plain
username=emailuser
password=s3cur3!
from=burrow-noreply@example.com
template=config/default-email.tmpl
```

| Key | Value Type | Default Value | Description |
| --- | ---------- | ------------- | ----------- |
| server | hostname | (none) | The fully qualified domain name of the SMTP server to connect to |
| port | integer | 25 | The TCP port number to connect to the SMTP server on |
| auth-type | string | (none) | Authentication type to use. Must be blank (no auth), "plain" for plaintext username and password, or "crammd5" |
| username | string | (none) | The username to use for authentication |
| password | string | (none) | The password or shared secret to use for authentication |
| from | email address | (none) | The email address to send messages from |
| template | path to file | (none) | The location of the template to use for email messages. The path is relative to the directory Burrow is started in. |

### Email Notifier Configuration
Multiple email notifiers can be configured in the Burrow configuration file. Each notifier configuration resides in its own section. The notifier must be set to enable=true in order to be execute. The section heading specifies the email address to send notifications to (in the example below, notifications are sent to bofh@example.com). An example email notifier configuration looks like this:
```
[emailnotifier "bofh@example.com"]
group=local,critical-consumer-group
group=local,other-consumer-group
interval=60
enable=true
```

| Key | Value Type | Default Value | Description |
| --- | ---------- | ------------- | ----------- |
| group | string,string | (none) | Two strings, comma-separated (no spaces) which list the Kafka cluster name and consumer group to monitor. You can provide as many group keys as desired for each section. |
| interval | integer | (none) | The number of seconds between checking each consumer group. This is also how often an email is sent out when there is a problem. |
| enable | boolean | false | Boolean to enable/disable the email notifier. For the notifier to send emails enable has to be set to true. |
| threshold | integer | 0 | Notifications with [status](https://github.com/linkedin/Burrow/blob/9097d701ce1f5b09a4087c950b1a03c667aca7ab/protocol/protocol.go#L36-L44) below this will not be sent. |

## Email Templates
The email that is sent is formatted according to the template specified in the \[smtp\] configuration section. A default template is provided as part of the Burrow distribution in the [[config/default-email.tmpl|Default-Template-for-Email]] file. The template format is the standard [Golang text template](http://golang.org/pkg/text/template/). There are several good posts available on how to compose Golang templates:
* http://andlabs.lostsig.com/blog/2014/05/26/8/the-go-templates-post
* http://jan.newmarch.name/go/template/chapter-template.html
* http://golangtutorials.blogspot.com/2011/06/go-templates.html

The structure that is provided to the template is defined as follows:
```
struct {
    From       string
    To         string
    Results    []*ConsumerGroupStatus
}
```
And here are the structures that are used to build the ConsumerGroupStatus objects:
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
A timer is set up inside Burrow to fire every _interval_ seconds and check the listed consumer groups. The current status is requested for each group, and if any group in the list is not in an OK state, an email is sent out with the status of all groups. This means that the email can contain listings for both good and bad groups, but no email will be sent out if everything is OK.