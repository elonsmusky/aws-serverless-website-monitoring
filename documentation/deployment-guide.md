
# Deployment Guide

## Overview

This guide describes how to deploy the AWS Serverless Website Monitoring and Incident Alerting System.

## Prerequisites

- Active AWS account
- Appropriate AWS IAM permissions
- Access to the AWS Management Console
- Valid email address
- Website URL to monitor

## Step 1: Configure Amazon SNS

1. Open the Amazon SNS console.
2. Create a Standard topic.
3. Name the topic website-uptime-alerts.
4. Create an email subscription.
5. Confirm the subscription through the confirmation email.

## Step 2: Configure AWS IAM

1. Create or identify a Lambda execution role.
2. Attach AWSLambdaBasicExecutionRole.
3. Create an inline policy named WebsiteMonitoringMetricsPolicy.
4. Allow the cloudwatch:PutMetricData action.
5. Restrict metric publishing to the WebsiteMonitoring namespace where appropriate.

## Step 3: Create the Lambda Function

1. Open the AWS Lambda console.
2. Create a function named website-uptime-monitor.
3. Select a supported Python runtime.
4. Configure the Lambda execution role.
5. Upload the Python source code.
6. Configure the website URL used by the source code.
7. Configure a timeout longer than the HTTP request timeout.
8. Deploy the function.

## Step 4: Test the Lambda Function

Create a test event named WebsiteUptimeTest.

Use an empty JSON object as the test event:

{}

Execute the function and verify:

- Successful execution
- HTTP status code 200 for a healthy website
- Website availability value of 1
- Website response time in milliseconds

## Step 5: Configure CloudWatch Metrics

Navigate to CloudWatch Metrics.

Locate the WebsiteMonitoring namespace.

Verify the following custom metrics:

- WebsiteAvailability
- ResponseTime

Confirm that the metrics contain recent data points.

## Step 6: Configure EventBridge Scheduler

1. Open Amazon EventBridge Scheduler.
2. Create a schedule named website-monitor-schedule.
3. Configure a recurring rate of five minutes.
4. Select the Lambda function as the target.
5. Configure Scheduler execution permissions.
6. Enable the schedule.
7. Verify recurring Lambda executions.

## Step 7: Create CloudWatch Alarm

Create an alarm named Website-Down-Alarm.

Configuration:

- Namespace: WebsiteMonitoring
- Metric: WebsiteAvailability
- Dimensions: Match the published metric exactly
- Statistic: Minimum
- Period: Five minutes
- Threshold: Less than 1
- Datapoints to alarm: 1 out of 1
- Missing data treatment: Missing
- Notification target: website-uptime-alerts

Verify that the alarm enters the OK state when healthy website metrics are received.

## Step 8: Create CloudWatch Dashboard

Create a dashboard named Website-Monitoring-Dashboard.

Add the following widgets:

- Website availability number widget
- Website response time number widget
- Availability history line graph
- Response time history line graph
- Incident alarm status widget
- System information text widget

Save the dashboard.

## Step 9: Validate the Deployment

Verify successful Lambda execution, recurring scheduled checks, metric publishing, dashboard updates and alarm evaluation.

Perform a controlled outage test and confirm that SNS delivers the expected notification.

## Deployment Complete

The monitoring infrastructure is ready for use once all validation tests have passed.
