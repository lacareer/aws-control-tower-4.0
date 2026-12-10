<!-- Enable CT Backup and Policy -->
ou can enable backups for resources in your accounts that are enrolled in AWS Control Tower, either during landing zone setup or when you update your landing zone.

The enablement process has two main parts: first, enable backups for your landing zone (including creating the required accounts); then, enable backups for each registered OU that requires backups.

Folow the pdf doc to enable backup and backup policy and then deploy backup.yaml if you will like to test

The backup.yaml stack creates:
- A Customer Managed KMS key for EBS encryption
- An EC2 instance with an encrypted EBS volume
- A security group with no inbound access (for security)


# Summary of CT Backups and resources
# 1. Prerequisites (3 resources created in prerequisites)
Resource	                    Type	                          Purpose
Central Backup Account	      AWS::Organizations::Account	    Stores the central backup vault and cross-account copies
Backup Admin Account	        AWS::Organizations::Account	    Delegated admin — hosts BAM reports and monitoring S3 bucket
Multi-Region KMS Key	        AWS::KMS::Key	                  Encrypts backup data; must be MultiRegion=true with replicas in every governed region

# 2. Enable Backup (landing zone manifest update + per-OU baseline)
Step	                                        What Happens
Update LZ manifest	                          Set backup.enabled: true with centralBackup.accountId, backupAdmin.accountId, kmsKeyArn
CT auto-creates in Central Backup acct	      Central vault aws-controltower-central-backupvault-* in all governed regions
CT auto-creates in Backup Admin acct	        BAM report plans + S3 buckets for backup reports
EnableBaseline per OU	                        Each enrolled account gets: local vault, aws-controltower-BackupRole, 4 backup plans (hourly/daily/weekly/monthly)
Tag resources	                                Apply tags like aws-control-tower-backupdaily: true to resources you want backed up
Opt-in in Backup console	                    Toggle on resource types (EC2, RDS, DynamoDB, etc.) in AWS Backup → Settings → Service opt-in

# 3. Backup Plan Retention Matrix
Plan	    Schedule	    Local Vault	Central Vault (cross-account copy)
Hourly	  Every hour	  2 weeks	(no copy)
Daily	    Daily	        2 weeks	1 month
Weekly	  Weekly	      1 month	3 months
Monthly	  1st of month	3 months	3 months