# Project: EC2 CPU Alert by Email

An operations team wants an email when a test server's average CPU usage goes above 70%. EC2 provides the CPU metric, CloudWatch evaluates it, and SNS sends the email.

## Set up the alert

1. Start with a running test EC2 instance and note its **Instance ID** and AWS Region.
2. In the same Region, follow the [SNS email lab](steps.md#email-notifications) with the topic name `server-cpu-alert`. Confirm your email and verify a test message arrives. Keep the topic for this project.
3. Open **CloudWatch → Alarms → All alarms → Create alarm**. Choose **Select metric → EC2 → Per-Instance Metrics**. Select `CPUUtilization` for your instance ID.
4. Set the statistic to **Average**, the period to **5 minutes**, and the threshold to **Greater than 70**. Use **1 out of 1** for the datapoints to alarm. Choose **Next**.
5. Under **Notification**, choose **In alarm** and select the existing `server-cpu-alert` topic. Choose **Next**, name the alarm `High-CPU-Alert`, review the settings, and create the alarm.

## Verify the result

When the test instance's average CPU crosses 70% for an evaluated five-minute period and the alarm enters `ALARM`, check **CloudWatch → Alarms → High-CPU-Alert → History** for the state change and check your inbox for the alert. The SNS test message in step 2 verifies email delivery while you wait for the alarm condition.

## Cleanup

Delete the CloudWatch alarm and the `server-cpu-alert` SNS topic. Terminate the EC2 instance if you created it for this project.
