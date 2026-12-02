<!-- Enable CT Backup and Policy -->
ou can enable backups for resources in your accounts that are enrolled in AWS Control Tower, either during landing zone setup or when you update your landing zone.

The enablement process has two main parts: first, enable backups for your landing zone (including creating the required accounts); then, enable backups for each registered OU that requires backups.

Folow the pdf doc to enable backup and backup policy and then deploy backup.yaml if you will like to test

The backup.yaml stack creates:
- A Customer Managed KMS key for EBS encryption
- An EC2 instance with an encrypted EBS volume
- A security group with no inbound access (for security)
