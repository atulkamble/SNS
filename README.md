# Amazon SNS for Beginners

Amazon Simple Notification Service (SNS) sends one message to multiple recipients. For example, when a deployment fails, your pipeline can publish one alert to SNS and both the DevOps and application teams can receive it by email.

## How SNS works

| Term | Meaning | Example |
| --- | --- | --- |
| Publisher | Who sends the message | A deployment pipeline |
| Topic | The channel the message is sent to | `deployment-alerts` |
| Endpoint | Where SNS sends the message | A DevOps team email address |
| Subscription | The link between the topic and the endpoint | DevOps email subscribed to `deployment-alerts` |
| Fan-out | One message goes to multiple subscribers | DevOps and application teams receive the same alert |

The **topic ARN** is the full identifier AWS uses to select the topic. For email notifications, choose a **Standard** topic. SNS also offers **FIFO** topics for workflows that need ordered messages within a message group.

## Where to use SNS

| Use case | What publishes the message | What the recipient receives |
| --- | --- | --- |
| High CPU on an EC2 instance | A CloudWatch alarm enters the alarm state | An operations email with the alarm name and reason |
| Failed deployment | A CI/CD pipeline publishes when a deployment fails | A team email with the application, environment, and pipeline run link |
| New file uploaded | An S3 bucket publishes an upload event | A data team email containing the bucket name and object key |

Use separate topics when different teams need different alerts. For example, subscribe the operations team to `server-alerts` and the data team to `upload-alerts`.

## Try it yourself

1. [Send an email from the SNS console](steps.md#email-notifications). Create a topic, subscribe an email address, and publish a test message.
2. [Send an EC2 CPU alert through SNS](project.md). Use CloudWatch to publish an alert automatically.

## Points to remember

- Choose **Standard** for email and confirm each address before publishing.
- A single publish can reach multiple confirmed recipients. Add a second email address to see fan-out in the lab.
- Verify delivery in the inbox after SNS accepts the message.
- In the CPU alert project, CloudWatch checks the metric and SNS delivers the notification.
