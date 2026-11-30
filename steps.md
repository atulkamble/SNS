# Amazon SNS Console Lab

Use a sandbox AWS account or role with permission to manage the lab resources. Choose one AWS Region and use it throughout. Use email addresses you control.

## Email notifications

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
