# Amazon SNS Fundamentals and Hands-On Labs

Amazon Simple Notification Service (SNS) is a managed publish/subscribe messaging service. A publisher sends a message to an SNS topic, and SNS pushes a copy to each eligible subscription. This pattern decouples the publisher from the systems that act on the event.

## Learning path

| Lesson | What you will do |
| --- | --- |
| [SNS fundamentals](#definitions) | Learn topics, publishers, subscriptions, and fan-out |
| [Lab 1: Email notifications](steps.md#lab-1-email-notifications) | Create a Standard topic, confirm two email subscriptions, and publish a test message |
| [Lab 2: SNS to SQS fan-out](steps.md#lab-2-sns-to-sqs-fan-out) | Deliver one event to two queues and test subscription filtering |
| [Project: EC2 CPU alert](project.md) | Configure CloudWatch to send an email through SNS when an alarm enters ALARM |
| [Points to remember](#points-to-remember) | Review delivery, retries, and permissions |

## Definitions

| Term | Definition |
| --- | --- |
| Publisher | An application, user, or AWS service that sends a message to a topic |
| Topic | A named communication channel identified by an Amazon Resource Name (ARN) |
| Endpoint | The destination address or resource, such as an email address or an SQS queue ARN |
| Protocol | The delivery method selected for a subscription, such as Email or Amazon SQS |
| Subscription | A configuration that connects a topic to an endpoint and can define a filter or a dead-letter queue |
| Fan-out | Distribution of one published message to multiple independent subscriptions |
| Message attribute | Typed metadata that accompanies a message and can be used for filtering |
| Dead-letter queue (DLQ) | An SQS queue configured on a subscription to capture messages that SNS cannot deliver |

## Standard and FIFO topics

| Feature | Standard | FIFO |
| --- | --- | --- |
| Ordering | Best effort | Ordered within a message group when delivered to an SQS FIFO queue |
| Duplicate handling | Subscribers can receive duplicates | SNS deduplicates publishes within its deduplication window |
| Example destinations | Email, SMS, SQS, Lambda, HTTPS | SQS FIFO and SQS Standard queues |
| Example use case | Infrastructure alerts and general event fan-out | Ordered inventory updates per product |

FIFO topic names end in `.fifo`. A FIFO publish requires a message group ID and a deduplication ID unless content-based deduplication is enabled. A Standard queue subscribed to a FIFO topic still has Standard queue delivery semantics.

## SNS and SQS together

SNS pushes events to multiple subscribers. SQS buffers messages so workers can poll and process them at their own pace. Give each independent consumer its own queue when it needs a copy of every matching event.

```mermaid
flowchart TD
    P["Order service"] --> T["SNS orders topic"]
    T --> B["Billing queue"]
    T --> I["Inventory queue"]
    B --> BW["Billing worker"]
    I --> IW["Inventory worker"]
```

| Use case | Example |
| --- | --- |
| Operations alert | CloudWatch alarm sends a notification to an administrator through SNS |
| Event fan-out | An order event reaches separate billing and inventory queues |
| Serverless processing | A Standard topic invokes a Lambda function on publication |
| Object events | An S3 event notification publishes to a Standard topic |

## Points to remember

- Use a Standard topic for email. Each recipient must confirm the subscription before receiving published messages.
- A successful publish returns a message ID. Verify delivery independently at the endpoint.
- Filters belong to subscriptions. SNS can evaluate message attributes or a JSON message body, depending on the configured scope.
- A topic policy controls access to the topic. An SQS queue policy must allow SNS to send messages and can restrict access to the source topic ARN.
- Delivery retries depend on the endpoint protocol. An SNS subscription DLQ captures delivery failures. An SQS consumer DLQ captures messages the consumer repeatedly fails to process.
- Design consumers to tolerate duplicate events. Store a stable event ID when processing the same event twice could cause unwanted side effects.

## AWS references

- [Create an SNS topic](https://docs.aws.amazon.com/sns/latest/dg/sns-create-topic.html)
- [Create a subscription](https://docs.aws.amazon.com/sns/latest/dg/sns-create-subscribe-endpoint-to-topic.html)
- [Publish a message](https://docs.aws.amazon.com/sns/latest/dg/sns-publishing.html)
- [FIFO delivery](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-delivery.html)
