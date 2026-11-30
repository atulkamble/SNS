# Amazon SNS Email Lab

Use an AWS account with permission to create SNS topics and subscriptions. Have an email address you control ready.

## Email notifications

1. In the AWS Console, choose a Region and open **Amazon SNS → Topics → Create topic**.
2. Select **Standard**, name the topic `cloudnautic-alerts`, and choose **Create topic**.
3. Open the topic and choose **Create subscription**. Set **Protocol** to **Email**, enter your email address under **Endpoint**, and choose **Create subscription**.
4. Open the confirmation email from AWS and choose **Confirm subscription**. To test fan-out, repeat steps 3 and 4 with a second address.
5. On the topic page, choose **Publish message**. Enter `SNS Lab Test` as the subject and `Hello from Amazon SNS.` as the message. Choose **Publish message**.
6. Check each confirmed inbox for the test email. If it is missing, check spam and verify the subscription is confirmed in SNS.

## Cleanup

When you finish, go to **SNS → Topics**, select `cloudnautic-alerts`, and delete it. Deleting the topic also removes its subscriptions.

Next, try the [EC2 CPU alert project](project.md).
