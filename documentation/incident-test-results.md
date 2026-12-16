
# Incident Test Results

## Testing Objectives

Validate the functionality of the automated website monitoring and incident alerting system.

## Test 1: Healthy Website Monitoring

### Test Target

https://example.com

### Observed Results

- Lambda execution: Successful
- HTTP status code: 200
- Website availability: 1
- Response time: 86.67 milliseconds

### Result

PASS

## Test 2: Custom Metric Publishing

### Objective

Verify that Lambda publishes monitoring metrics to CloudWatch.

### Observed Results

- WebsiteAvailability metric displayed.
- ResponseTime metric displayed.
- Historical monitoring data displayed.

### Result

PASS

## Test 3: Automated Monitoring

### Objective

Verify that EventBridge Scheduler is configured to invoke Lambda automatically.

### Observed Results

- EventBridge schedule created.
- Schedule status enabled.
- Lambda configured as the target.
- Recurring monitoring data observed.

### Result

Configuration verified. Scheduled invocation logs should be reviewed for full validation.

## Test 4: CloudWatch Alarm

### Objective

Verify that CloudWatch evaluates website availability metrics.

### Observed Results

- Website-Down-Alarm created.
- Alarm actions enabled.
- Alarm subsequently displayed an OK state.

### Result

PASS for healthy-state evaluation.

## Test 5: SNS Email Subscription

### Objective

Verify that the incident notification subscription is configured.

### Observed Results

- SNS topic created.
- Email subscription confirmed.

### Result

PASS for subscription confirmation.

## Test 6: Simulated Website Outage

### Objective

Verify that a controlled website failure triggers the CloudWatch alarm.

### Expected Results

- Website availability changes to 0.
- CloudWatch receives the failure metric.
- CloudWatch alarm enters the ALARM state.
- SNS delivers an incident notification.

### Actual Results

Pending verification.

## Test 7: Website Recovery

### Objective

Verify that the monitoring system detects website recovery.

### Expected Results

- Website availability returns to 1.
- CloudWatch receives a healthy metric.
- CloudWatch alarm returns to OK.
- Dashboard reflects the recovered website.

### Actual Results

Pending verification.

## Evidence

Implementation screenshots are available in the screenshots directory.

[View Project Screenshots](../screenshots/)

## Conclusion

Successful website monitoring, metric publishing, dashboard visualization, healthy alarm evaluation and SNS subscription confirmation were demonstrated.

Controlled outage and recovery testing must be verified before claiming full end-to-end incident alerting validation.
