# Amazon SNS Fundamentals and Hands-On Labs

Amazon Simple Notification Service (SNS) is a managed publish/subscribe messaging service. A publisher sends a message to an SNS topic, and SNS pushes a copy to each eligible subscription. This pattern decouples the publisher from the systems that act on the event.

## Learning path

| Lesson | What you will do |
| --- | --- |
| [SNS fundamentals](#definitions) | Learn topics, publishers, subscriptions, and fan-out |
| [Email notification lab](steps.md#email-notifications) | Create a Standard topic, confirm two email subscriptions, and publish a test message |
| [Project: EC2 CPU alert](project.md) | Configure CloudWatch to send an email through SNS when an alarm enters ALARM |
| [Points to remember](#points-to-remember) | Review delivery, retries, and permissions |

## Definitions

| Term | Definition |
| --- | --- |
| Publisher | An application, user, or AWS service that sends a message to a topic |
| Topic | A named communication channel identified by an Amazon Resource Name (ARN) |
| Endpoint | The destination address or resource, such as an email address or an HTTPS URL |
| Protocol | The delivery method selected for a subscription, such as Email or HTTPS |
| Subscription | A configuration that connects a topic to an endpoint and can define a message filter |
| Fan-out | Distribution of one published message to multiple independent subscriptions |
| Message attribute | Typed metadata that accompanies a message and can be used for filtering |

## Standard and FIFO topics

| Feature | Standard | FIFO |
| --- | --- | --- |
| Ordering | Best effort | Ordered within a message group with a compatible FIFO destination |
| Duplicate handling | Subscribers can receive duplicates | SNS deduplicates publishes within its deduplication window |
| Example use case | Infrastructure alerts and general event fan-out | Ordered inventory updates per product |

FIFO topic names end in `.fifo`. A FIFO publish always requires a message group ID. Supply a deduplication ID when content-based deduplication is disabled.

## SNS fan-out

A publisher sends one message to a topic. SNS delivers a copy to each confirmed email subscription that matches the message.

```mermaid
flowchart TD
    A["Publisher"] --> T["SNS alerts topic"]
    T --> O["Operations email"]
    T --> D["Developer email"]
```

| Use case | Example |
| --- | --- |
| Operations alert | CloudWatch alarm sends a notification to an administrator through SNS |
| Event fan-out | A deployment notification reaches multiple team email addresses |
| Serverless processing | A Standard topic invokes a Lambda function on publication |
| Object events | An S3 event notification publishes to a Standard topic |

## Points to remember

- Use a Standard topic for email. Each recipient must confirm the subscription before receiving published messages.
- A successful publish returns a message ID. Verify delivery independently at the endpoint.
- Filters belong to subscriptions. SNS can evaluate message attributes or a JSON message body, depending on the configured scope.
- A topic policy controls who can publish or subscribe.
- Delivery retries depend on the endpoint protocol.
- Design consumers to tolerate duplicate events. Store a stable event ID when processing the same event twice could cause unwanted side effects.

## AWS references

- [Create an SNS topic](https://docs.aws.amazon.com/sns/latest/dg/sns-create-topic.html)
- [Create a subscription](https://docs.aws.amazon.com/sns/latest/dg/sns-create-subscribe-endpoint-to-topic.html)
- [Publish a message](https://docs.aws.amazon.com/sns/latest/dg/sns-publishing.html)
- [FIFO delivery](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-delivery.html)
