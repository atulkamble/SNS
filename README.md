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

## Delivery protocols

Choose a protocol when creating a subscription. The protocol determines what you enter in the **Endpoint** field and how SNS delivers the message.

| Protocol | Endpoint | Example use |
| --- | --- | --- |
| Email (`email`) | Email address | Send a readable maintenance notice to a team inbox |
| Email-JSON (`email-json`) | Email address | Receive the message and SNS metadata as JSON in the email body |
| SMS (`sms`) | Phone number in international format | Send a short text alert to an on-call phone |
| HTTP or HTTPS (`http`, `https`) | Public webhook URL | Send a notification to a web application using an HTTP POST. Use HTTPS for encrypted transport. |
| AWS Lambda (`lambda`) | Lambda function ARN | Run a function when SNS publishes a message |
| Mobile push (`application`) | SNS platform endpoint ARN | Show a push notification on a registered app device |
| Amazon Data Firehose (`firehose`) | Delivery stream ARN | Send notifications to a stream for storage or analysis |

Email and Email-JSON recipients confirm through an email link. HTTP and HTTPS endpoints must handle the subscription confirmation request. For the [email lab](steps.md#email-notifications), choose **Email** and enter an address you control.

[View the AWS subscription protocol reference](https://docs.aws.amazon.com/sns/latest/api/API_Subscribe.html).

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
