# Amazon SNS Console Labs

Use a sandbox AWS account or role with permission to manage the lab resources. Choose one AWS Region and use it throughout. Use email addresses you control.

## Lab 1: Email notifications

1. Open **Amazon SNS → Topics → Create topic**.
2. Under **Details**, choose **Standard** and name the topic `cloudnautic-alerts`. Choose **Create topic**.
3. On the topic page, copy the **ARN**. Choose **Create subscription**.
4. Select **Email** as the protocol and enter your email address as the endpoint. Choose **Create subscription**.
5. Open the AWS confirmation email and choose **Confirm subscription**. Return to the SNS console and verify that the subscription is confirmed. Repeat for a second email address to demonstrate fan-out.
6. Open the topic and choose **Publish message**. Set **Subject** to `SNS Lab Test` and enter `This is a test notification from Amazon SNS.` as the message body. Choose **Publish message**.
7. Verify the subject and body in both inboxes. If the email is missing, check the spam folder, confirm the subscription status, and verify that you published to the same topic ARN after confirming.

### Optional CLI commands

Run these commands in Bash or AWS CloudShell. Set the Region and enter an email address you control. If you already created the topic in the console, reuse it and skip subscription creation for an address you already confirmed.

```bash
REGION=us-east-1
read -r -p 'Lab email address: ' EMAIL

TOPIC_ARN=$(aws sns create-topic --name cloudnautic-alerts \
  --region "$REGION" --query TopicArn --output text)

aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol email \
  --notification-endpoint "$EMAIL" --region "$REGION"
```

Confirm the subscription from your inbox before running the next commands.

```bash
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" --region "$REGION"

aws sns publish --topic-arn "$TOPIC_ARN" --subject 'SNS Lab Test' \
  --message 'This is a test notification from Amazon SNS.' --region "$REGION"
```

**Cleanup.** Delete the lab topic from **SNS → Topics**. Deleting the topic also removes its subscriptions.

## Lab 2: SNS to SQS fan-out

1. Create a Standard SNS topic called `orders-lab` and two Standard SQS queues called `orders-billing-lab` and `orders-inventory-lab` in the same account and Region.
2. In **Amazon SQS → Queues**, open each queue and choose **Subscribe to Amazon SNS topic** under **SNS subscriptions**. Select `orders-lab` and save. Verify that each queue's **Access policy** permits the SNS service principal to call `sqs:SendMessage` and restricts it to the `orders-lab` topic ARN using `aws:SourceArn`.
3. Publish `{"eventType":"OrderCreated","orderId":"1001"}` to the topic. In each queue, choose **Send and receive messages → Poll for messages**. Open the result and find your JSON in the SNS envelope's `Message` field. Delete the test messages after inspection.
4. In **SNS → Subscriptions**, edit the billing subscription. Under **Subscription filter policy**, enable filtering, select **Message body**, and enter the JSON policy below. Save the changes. Allow up to 15 minutes for the filter change to take effect.
5. Publish an `OrderCancelled` event with order ID `1002` and then an `OrderCreated` event with order ID `1003`, using the same JSON structure as in step 3. Verify that inventory receives both IDs and billing receives only `1003`. Use the order IDs to distinguish these from prior test messages.

```json
{
  "eventType": ["OrderCreated"]
}
```

If neither queue receives an event, check the subscription and the queue access policy. If only the filtered queue misses an expected match, check the filter scope and the case of the JSON field and value.

**Cleanup.** Delete the `orders-lab` topic and both lab queues.

## AWS references

- [Subscribe an SQS queue to SNS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-subscribe-queue-sns-topic.html)
- [SNS subscription filter policies](https://docs.aws.amazon.com/sns/latest/dg/sns-subscription-filter-policies.html)
