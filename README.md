# Learn Amazon SNS

Amazon Simple Notification Service (SNS) is an AWS messaging service. You publish a message to a topic, and SNS sends a copy to each confirmed email subscriber. Sending one message to several subscribers is called **fan-out**.

## Key terms

| Term | Meaning |
| --- | --- |
| Publisher | The person or application that sends a message |
| Topic | A named channel for messages, such as `team-notices` |
| Topic ARN | The full AWS identifier for the topic |
| Endpoint | The destination that receives the message, such as an email address |
| Subscription | The connection between a topic and an endpoint |
| Protocol | The delivery method for a subscription, such as Email |

## Topic types

- **Standard** is the topic type to choose for email notifications.
- **FIFO** means First In, First Out. It is used when messages in the same group need to stay in order.

## Example

Create a Standard topic named `team-notices` and subscribe two email addresses. After both recipients confirm, publish a maintenance announcement once. Each recipient receives a copy.

## Practice in the AWS Console

Follow the [SNS email lab](steps.md#email-notifications) to create a topic, confirm a subscription, publish a message, and clean up.

## Points to remember

- Confirm each email subscription before sending a test message.
- Check the inbox to verify delivery after publishing.
- Delete the practice topic when you finish. SNS also removes its subscriptions.
