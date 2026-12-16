
# Troubleshooting Guide

## Overview

This document records technical issues encountered during the implementation of the AWS Serverless Website Monitoring System.

## Issue 1: CloudWatch PutMetricData Access Denied

### Error

AccessDenied when calling the PutMetricData operation.

### Root Cause

The Lambda execution role did not have effective authorization to publish custom CloudWatch metrics.

### Resolution

- Reviewed the Lambda execution role.
- Reviewed the CloudWatch metric publishing policy.
- Corrected the cloudwatch:PutMetricData permissions.
- Executed the Lambda function again.

### Result

The Lambda function executed successfully and custom CloudWatch metrics were observed.

## Issue 2: Duplicate CloudWatch Alarm Actions

### Error

AlarmActions must not contain repeats.

### Root Cause

The alarm configuration contained duplicate notification actions.

### Resolution

- Reviewed the CloudWatch alarm notification configuration.
- Removed duplicate SNS notification actions.
- Submitted the alarm configuration again.

### Result

The CloudWatch alarm was successfully created.

## Issue 3: CloudWatch Alarm Showing Insufficient Data

### Symptoms

The website monitoring dashboard displayed an alarm state of INSUFFICIENT_DATA despite website availability metrics being visible.

### Troubleshooting

- Verified the EventBridge schedule was enabled.
- Reviewed the CloudWatch namespace.
- Inspected the alarm metric name.
- Checked the evaluation period.
- Reviewed the metric dimensions and missing data settings.

### Root Cause

The alarm details showed an incorrect metric name that did not match the expected WebsiteAvailability metric.

### Resolution

Configure the alarm to monitor the exact metric name, namespace and dimensions published by Lambda.

### Result

The dashboard subsequently displayed the alarm in the OK state.

## Issue 4: Lambda Handler Not Found

### Error

Runtime.HandlerNotFound

Handler lambda_handler missing on module lambda_function.

### Root Cause

The Python source code was accidentally replaced with an empty JSON test event.

### Resolution Procedure

- Attempt to recover the original source code.
- Check previously published Lambda versions.
- Restore the Python source code if necessary.
- Verify the lambda_handler function exists.
- Confirm the runtime handler is lambda_function.lambda_handler.
- Deploy the corrected source code.
- Execute a new test event.

### Validation

Confirm successful Lambda execution and verify that the existing CloudWatch metrics continue receiving data.

## Lessons Learned

- Verify IAM permissions before testing AWS services.
- Match CloudWatch metric names and dimensions exactly.
- Avoid duplicate notification actions.
- Keep test event JSON separate from application source code.
- Maintain source code backups using GitHub.
- Validate changes before deploying them.
