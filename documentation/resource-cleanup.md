
# Resource Cleanup Guide

## Overview

This guide describes how to remove AWS resources associated with the Serverless Website Monitoring project to prevent unnecessary ongoing charges.

## Before Cleanup

- Save all implementation screenshots.
- Save the architecture diagram.
- Back up the Lambda Python source code.
- Back up IAM policy configuration.
- Complete GitHub documentation.
- Record the project demonstration video.

## Step 1: Disable EventBridge Scheduler

1. Open Amazon EventBridge Scheduler.
2. Locate website-monitor-schedule.
3. Disable the schedule.
4. Verify that scheduled monitoring has stopped.
5. Delete the schedule if no longer required.

## Step 2: Delete CloudWatch Alarm

1. Open Amazon CloudWatch.
2. Navigate to Alarms.
3. Select Website-Down-Alarm.
4. Delete the alarm.

## Step 3: Delete CloudWatch Dashboard

1. Navigate to CloudWatch Dashboards.
2. Select Website-Monitoring-Dashboard.
3. Delete the dashboard.

## Step 4: Delete Lambda Function

1. Open AWS Lambda.
2. Locate website-uptime-monitor.
3. Confirm that the Python source code has been backed up.
4. Delete the function.

## Step 5: Delete SNS Resources

1. Open Amazon SNS.
2. Locate website-uptime-alerts.
3. Delete the associated email subscription.
4. Delete the SNS topic.

## Step 6: Delete CloudWatch Logs

1. Open CloudWatch Logs.
2. Navigate to Log groups.
3. Locate /aws/lambda/website-uptime-monitor.
4. Save any required execution evidence.
5. Delete the log group if no longer needed.

## Step 7: Review IAM Resources

1. Open AWS IAM.
2. Identify the project-specific Lambda execution role.
3. Identify the EventBridge Scheduler execution role.
4. Verify that no other resources depend on these roles.
5. Delete project-specific roles and policies that are no longer required.

Do not delete shared IAM resources.

## Step 8: Review Custom Metrics

CloudWatch custom metrics cannot be manually deleted.

After metric publishing stops, historical metrics expire according to CloudWatch retention policies.

## Step 9: Verify AWS Billing

1. Open AWS Billing and Cost Management.
2. Review Cost Explorer.
3. Check charges associated with Lambda, CloudWatch, SNS and EventBridge.
4. Verify that project resources are no longer generating new usage.

Billing information may take time to update.

## Cleanup Checklist

- EventBridge schedule removed
- CloudWatch alarm removed
- CloudWatch dashboard removed
- Lambda function removed
- SNS subscription removed
- SNS topic removed
- CloudWatch log group removed
- Unused project-specific IAM roles removed
- AWS billing reviewed

## Conclusion

Proper resource cleanup demonstrates responsible cloud resource management and helps minimize unnecessary AWS expenses.
