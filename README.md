# AWS Cloud Security Posture and Auto-Remediation Platform

Event-driven system that detects AWS misconfigurations, fixes them automatically, and sends
an AI-written (Amazon Bedrock) explanation by email.

## Architecture
```
AWS Config rules ---\                                    /--> S3: block public access
CloudTrail StopLogging --> EventBridge --> Lambda ------+--> EC2: revoke open SSH
GuardDuty (sev >= 7) --/        (remediator)            \--> CloudTrail: restart logging
                                     |--> Bedrock (summary) --> SNS --> Email
Security Hub (CIS 1.4.0) aggregates findings for the dashboard
```

## Prerequisites
- AWS account (use a sandbox), AWS CLI configured, Terraform >= 1.5
- Billing alarm set. Config, Security Hub and GuardDuty have free trials, then cost money.
- Bedrock model access enabled in the console (set `bedrock_model_id` to a model you have)

## Deploy
```bash
cd terraform
terraform init
terraform apply -var="alert_email=you@example.com"   # confirm the SNS email subscription
```
Tip: first run with `-var="dry_run=true"` to see alerts without changes.

## Demo
```bash
./scripts/trigger_misconfigs.sh   # makes bucket public, stops CloudTrail
# wait 2-10 minutes, check email
./scripts/verify_fixes.sh         # shows everything was fixed
```
Take before/after screenshots and record this as your demo video.

## Test the Lambda without waiting
Console > Lambda > cspm-remediator > Test, paste `events/config_s3_event.json`
(replace the resource ID).

## Cleanup (important)
```bash
cd terraform && terraform destroy -var="alert_email=you@example.com"
```

## Extend it (makes it stand out)
- Add Checkov/tfsec in GitHub Actions
- Add remediation for IAM users without MFA and unencrypted EBS
- Dashboard in Grafana/OpenSearch, Slack webhook, multi-account with AWS Organizations
- Record metrics: mean time to remediate (MTTR) before/after

## Resume bullets
- Built an event-driven AWS CSPM platform (Config, EventBridge, Lambda, Terraform) that auto-remediates public S3, open SSH, and disabled CloudTrail.
- Integrated Amazon Bedrock to generate plain-language incident summaries; mapped detections to MITRE ATT&CK and CIS AWS Foundations.
- Achieved remediation in under X minutes (fill in your measured number).
