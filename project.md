# Project: EC2 CPU Alert with CloudWatch and SNS

Configure a CloudWatch alarm to notify an administrator by email when an EC2 instance enters the `ALARM` state. EC2 supplies the `CPUUtilization` metric, CloudWatch evaluates it, and SNS delivers the alarm notification.

## Prerequisites

- A running test EC2 instance with basic monitoring, or a new lab instance. Record the instance ID and Region.
- Permission to manage CloudWatch alarms and SNS topics in the test account.
- An email address you control. EC2, CloudWatch, and SNS usage can incur charges.

## 1. Create the notification topic

Follow the [email lab](steps.md#lab-1-email-notifications) using a Standard topic named `server-cpu-alert`. Confirm your email subscription and publish a test message to verify delivery before creating the alarm.

## 2. Create the CloudWatch alarm

1. In the same Region, open **CloudWatch → Alarms → All alarms → Create alarm**.
2. Choose **Select metric → EC2 → Per-Instance Metrics**. Find `CPUUtilization` for your instance ID and choose **Select metric**.
3. Set **Statistic** to **Average** and **Period** to **5 minutes** for EC2 basic monitoring.
4. Under **Conditions**, choose **Static**, set the threshold to **Greater than 70**, and use **1 out of 1** for **Datapoints to alarm**. Under additional configuration, set missing data to **Treat missing data as missing**. Choose **Next**.
5. Under **Notification**, select **In alarm**. Choose **Select an existing SNS topic** and pick `server-cpu-alert`. Choose **Next**.
6. Name the alarm `High-CPU-Alert`. Choose **Next**, review the settings, and choose **Create alarm**.

## 3. Test the notification path

After the lab alarm reaches `OK`, run this command in AWS CloudShell in the same Region.

```bash
aws cloudwatch set-alarm-state \
  --alarm-name High-CPU-Alert \
  --state-value ALARM \
  --state-reason 'SNS classroom notification test'
```

Check **CloudWatch → All alarms → High-CPU-Alert → History** for the state change and notification action. Check your inbox for the alarm email. CloudWatch can quickly restore the state based on real metric data, so use **History** to verify the test. This test exercises the alarm action and SNS delivery. To validate the CPU threshold, run a bounded CPU workload on the test instance and verify that the metric average exceeds 70% for an evaluated period.

## 4. Clean up

1. Delete `High-CPU-Alert` in CloudWatch.
2. Delete the `server-cpu-alert` topic in SNS.
3. Terminate the EC2 instance if you created it solely for this project.

## AWS references

- [Create a CloudWatch alarm for an EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-cloudwatch-createalarm.html)
- [Test alarm actions with set-alarm-state](https://docs.aws.amazon.com/cli/latest/reference/cloudwatch/set-alarm-state.html)
