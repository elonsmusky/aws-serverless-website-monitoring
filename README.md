
# AWS Serverless Website Monitoring and Incident Alerting System

## Project Overview

This project demonstrates the design and implementation of an automated, serverless website monitoring and incident alerting system using Amazon Web Services (AWS).

The system is designed to automatically monitor website availability and response time every five minutes, publish custom monitoring metrics, visualize website performance, and send email notifications when availability failures are detected.

The project simulates a real-world cloud operations and infrastructure monitoring solution.

## Project Objectives

- Automate website health checks.
- Monitor website availability and response time.
- Publish custom CloudWatch metrics.
- Configure automated incident detection.
- Implement email notifications using Amazon SNS.
- Build a centralized monitoring dashboard.
- Implement IAM permissions for Lambda.
- Troubleshoot cloud infrastructure and application errors.

## Architecture Diagram

![Architecture Diagram](architecture/Architecture%20diagram.png)

## AWS Services Used

| Service | Purpose |
|---|---|
| AWS Lambda | Executes Python website health checks |
| Amazon EventBridge Scheduler | Automates monitoring every five minutes |
| Amazon CloudWatch Metrics | Stores website availability and response time |
| Amazon CloudWatch Alarms | Detects website availability failures |
| Amazon CloudWatch Dashboard | Visualizes website health and performance |
| Amazon SNS | Delivers incident email notifications |
| AWS IAM | Manages service permissions |
| CloudWatch Logs | Records Lambda execution results |

## How the System Works

1. EventBridge Scheduler invokes the Lambda function every five minutes.
2. Lambda sends an HTTP request to the monitored website.
3. The function measures website availability and response time.
4. Lambda publishes custom metrics to CloudWatch.
5. CloudWatch evaluates website availability against an alarm threshold.
6. When an availability failure triggers the alarm, SNS is configured to send an email notification.
7. The CloudWatch dashboard displays monitoring metrics and alarm status.

## System Configuration

- Monitoring target: https://example.com
- Monitoring frequency: Every five minutes
- AWS Region: US East (N. Virginia)
- Architecture: Serverless
- Programming language: Python
- Notification method: Email
- CloudWatch namespace: WebsiteMonitoring

## Custom Monitoring Metrics

| Metric | Description |
|---|---|
| WebsiteAvailability | 1 indicates online; 0 indicates unavailable |
| ResponseTime | Website response time in milliseconds |

## Incident Detection

The CloudWatch alarm is configured to detect website availability values below 1.

Alarm name: Website-Down-Alarm

- Statistic: Minimum
- Threshold: Less than 1
- Evaluation period: Five minutes
- Datapoints to alarm: 1 out of 1
- Notification service: Amazon SNS

## Monitoring Dashboard

The CloudWatch dashboard provides centralized visibility into:

- Current website availability
- Website response time
- Availability history
- Response time history
- Incident alarm status
- System configuration

## Project Screenshots

Implementation screenshots are available in the [screenshots directory](screenshots/).

These screenshots document the AWS resource configuration, Lambda execution, monitoring metrics, dashboard and alarm configuration.

## Observed Test Results

A successful website monitoring test produced the following results:

| Test | Result |
|---|---|
| Lambda execution | Successful |
| HTTP status code | 200 |
| Website availability | 1 |
| Website response time | 86.67 ms |
| Custom CloudWatch metrics | Observed |
| SNS subscription | Confirmed |
| EventBridge schedule | Enabled |
| CloudWatch dashboard | Configured |
| CloudWatch alarm | Observed in OK state |

End-to-end outage notification and recovery testing should be verified separately.

## Security

- IAM execution roles provide Lambda service permissions.
- CloudWatch metric publishing is authorized through an IAM policy.
- AWS credentials are not hardcoded into the application.
- Sensitive account information should be removed from public screenshots and source files.

## Challenges and Troubleshooting

During implementation, several issues were encountered:

- CloudWatch PutMetricData access denied.
- Duplicate CloudWatch alarm actions.
- CloudWatch alarm showing insufficient data.
- Lambda handler missing after an accidental source code change.

These issues provided hands-on experience with IAM permissions, metric configuration, alarm troubleshooting and Lambda debugging.

## Skills Demonstrated

- AWS cloud architecture
- Serverless computing
- Python scripting
- Cloud monitoring and observability
- Event-driven automation
- IAM permission management
- Incident detection
- Infrastructure troubleshooting
- Technical documentation

## Technical Documentation

- [Deployment Guide](documentation/deployment-guide.md)
- [Troubleshooting Guide](documentation/troubleshooting.md)
- [Incident Test Results](documentation/incident-test-results.md)
- [Resource Cleanup Guide](documentation/resource-cleanup.md)

## Future Improvements

- Monitor multiple websites.
- Add response time threshold alarms.
- Implement infrastructure as code using Terraform.
- Integrate Slack notifications.
- Calculate historical uptime percentages.
- Implement automated incident recovery workflows.

## Conclusion

This project demonstrates how AWS serverless services can be combined to build an automated website monitoring and incident alerting solution without managing dedicated servers.

The implementation provides practical experience in cloud operations, monitoring, automation, security and troubleshooting.

